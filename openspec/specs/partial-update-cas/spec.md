# Partial Update CAS Specification

## Purpose

定义 streaming partial update 从 Proxy 查询快照到 StreamingNode CAS 提交的正确性边界、冲突检测、恢复语义和兼容范围。

## Requirements

### Requirement: Attempt-scoped read proof
Proxy MUST 为每次 partial update attempt 先解析全部目标 PChannel 的当前 term，再分配独立 `readTS`，并以该 `readTS` 执行查询和构造 CAS metadata。查询预处理完成后，实际发送给 QueryNode 的 `GuaranteeTimestamp` 和 `MvccTimestamp` MUST 都等于该 attempt 的 `readTS`。

#### Scenario: First attempt uses a fenced snapshot
- **WHEN** Proxy 开始处理一个 streaming partial update
- **THEN** Proxy MUST 按 `resolve terms -> allocate readTS -> query -> commit(term, readTS)` 的顺序执行
- **THEN** CAS metadata 中的 term 和 `readTS` MUST 来自同一个 attempt

#### Scenario: Retry rebuilds the read proof
- **WHEN** 一个 `REPLACE` partial update attempt 收到确定性 CAS retryable error
- **THEN** Proxy MUST 重新解析 term、分配新的 `readTS` 并重新查询和 merge
- **THEN** Proxy MUST NOT 复用上一次 attempt 的 term、`readTS` 或 merged row

### Requirement: Transactional CAS production
包含 partial-update CAS Insert 的本地 vchannel message group MUST 通过 transaction 提交，即使该 group 只有一条 Insert。Producer MUST 在对应的本地 `CommitTxn` 上附加不含敏感数据的 CAS marker，并 MUST 保留已经存在的 replicated transaction 边界。

#### Scenario: Single CAS insert is transactional
- **WHEN** 本地 producer 提交只包含一条 CAS Insert 的 message group
- **THEN** producer MUST 写入 BeginTxn、transaction body 和带 CAS marker 的 CommitTxn

#### Scenario: Replicated CAS transaction is not rewrapped
- **WHEN** producer 收到已经带 `TxnContext` 和 `ReplicateHeader` 的 CAS message
- **THEN** producer MUST 保留源 transaction context
- **THEN** producer MUST NOT 创建额外的本地 BeginTxn

#### Scenario: Marker carries no proof data
- **WHEN** CAS marker 被写入 CommitTxn 的 outer properties
- **THEN** marker value MUST NOT 包含 PK、term、`readTS` 或其他用户数据

### Requirement: Vchannel-serialized CAS admission
StreamingNode MUST 将本地 CAS `CommitTxn` 与同一 vchannel 的普通 DML、transaction commit、collection-wide mutation 和其他 CAS commit 串行化。锁定范围 MUST 覆盖 commit TimeTick 分配、CAS validation、CommitTxn WAL append、write-index publication 和 transaction completion。

#### Scenario: Earlier ordinary write is visible to admission
- **WHEN** 同一 vchannel 的普通写入先进入 append 临界区并修改目标 PK
- **WHEN** CAS CommitTxn 随后尝试获取该 vchannel 的 commit 临界区
- **THEN** CAS MUST 等待普通写入完成 WAL append 和 PK index publication
- **THEN** CAS validation MUST 观察到该普通写入

#### Scenario: Concurrent CAS commits on the same PK
- **WHEN** 两个 CAS transaction 使用相同 `readTS` 修改同一 vchannel 的同一 PK
- **THEN** 至多一个 CommitTxn SHALL 被写入 WAL
- **THEN** 另一个 transaction MUST 返回确定性 CAS conflict

#### Scenario: Different vchannels remain independent
- **WHEN** 两个 CAS transaction 属于同一 PChannel 的不同 vchannel
- **THEN** 系统 MUST NOT 使用 PChannel-exclusive CAS lock 强制它们互相等待

### Requirement: Atomic CAS admission boundary
CAS validation MUST 在 CommitTxn 写入 WAL 之前执行。CommitTxn append 成功后，transaction 的 PK 和 collection fence MUST 在释放 vchannel commit lock 前发布。只有明确发生在 WAL append 前的 admission reject MUST reject transaction；其他 append error MUST 保持既有 TxnSession completion 语义。本规范不改变 resumable producer 对 BeginTxn、transaction body 或 CommitTxn 的 transport 重发行为，也不提供 transaction-level exactly-once。

#### Scenario: CAS validation rejects commit
- **WHEN** term、read window、PK version 或 collection fence validation 失败
- **THEN** CommitTxn MUST NOT 写入 WAL
- **THEN** TxnSession MUST NOT 进入 committed 状态
- **THEN** transaction write set MUST NOT 发布到 PK/fence index

#### Scenario: WAL append error preserves the existing transaction transition
- **WHEN** CAS validation 成功但 CommitTxn WAL append 返回错误
- **THEN** TxnSession MUST 执行既有 `CommitDone()` 状态迁移，不能把非 admission error 误判为确定性 reject
- **THEN** transaction write set MUST NOT 发布到 PK/fence index
- **THEN** 后续 producer transport 重发和最终客户端 outcome 不在本规范的 exactly-once 保证范围内

#### Scenario: Successful CAS publishes before unlock
- **WHEN** CAS CommitTxn 成功写入 WAL
- **THEN** StreamingNode MUST 使用 CommitTxn TimeTick 发布 transaction 的 PK/fence write set
- **THEN** publication MUST 在同一 vchannel 的后续 writer 获得锁之前完成

### Requirement: Marker and runtime state consistency
StreamingNode MUST 对 CAS marker 与 runtime transaction state 做 fail-closed 校验，不能把不完整的 CAS transaction 当作普通 transaction 提交。

#### Scenario: Runtime CAS metadata without commit marker
- **WHEN** 本地 transaction body 已记录 CAS metadata，但 CommitTxn 缺少 CAS marker
- **THEN** StreamingNode MUST 拒绝 CommitTxn
- **THEN** StreamingNode MUST NOT 以共享 commit 路径写入该 transaction

#### Scenario: Commit marker without CAS write set
- **WHEN** 本地 CommitTxn 带 CAS marker，但 runtime transaction 没有合法 CAS metadata 或 PK write set
- **THEN** StreamingNode MUST 返回 unrecoverable internal error
- **THEN** CommitTxn MUST NOT 写入 WAL

### Requirement: Per-term conflict indexes
每个可用 WAL term MUST 拥有独立的 `PK -> lastCommitTS` index 和 collection fence index。StreamingNode MUST 比较 metadata 中的 observed term 与当前 WAL term，并 MUST 在 term 不匹配时拒绝旧 attempt。

#### Scenario: Channel ownership changes after query
- **WHEN** Proxy 在 term A 下完成查询，但 CommitTxn 到达 term B 的 WAL owner
- **THEN** StreamingNode MUST 返回 partial-update retryable term mismatch
- **THEN** term B MUST NOT 复用 term A 的 PK/fence index

#### Scenario: New term starts without warm-up
- **WHEN** 新 WAL term 已成功打开并对外可用
- **THEN** partial-update index MUST 从该 term 的空状态开始
- **THEN** 系统 MUST NOT 等待固定 warm-up window 才接受具有当前 term 和有效 `readTS` 的 CAS

#### Scenario: WAL closes
- **WHEN** 一个 PChannel WAL term 被关闭或迁移
- **THEN** 该 interceptor 持有的 PK map、expiration heap、fence map 和 pending transaction state MUST 可被释放

### Requirement: Complete write coverage
StreamingNode MUST 将所有已支持且会改变 logical row data 的 VChannel WAL 写入纳入 PK version 或 collection fence proof，并 MUST 在 shard schema validation 之后追踪普通 Insert。

#### Scenario: Exact PK writes update the version index
- **WHEN** 普通 Insert、Delete 或 committed transaction 包含可提取的 Int64 或 VarChar PK
- **THEN** StreamingNode MUST 以 logical commit TimeTick 更新每个 PK 的 last write TS

#### Scenario: Ordinary Insert obtains only PK schema data
- **WHEN** partial-update tracking 处理已通过 shard schema validation 的普通 Insert
- **THEN** ShardManager MUST 返回不可变的 PK field ID 和 data type
- **THEN** tracking MUST NOT 为每个 Insert chunk clone 完整 collection schema

#### Scenario: Wide mutation updates collection fence
- **WHEN** `TruncateCollection` 或合法 schema-less legacy Insert 成功追加
- **THEN** StreamingNode MUST 更新受影响 vchannel 和 collection 的 fence TS

#### Scenario: Schema version mismatch keeps its typed error
- **WHEN** 实时普通 Insert 携带已过期的 schema version
- **THEN** shard validation MUST 先返回既有 schema-version-mismatch error
- **THEN** partial-update tracking MUST NOT 将其改写为 generic unrecoverable error

#### Scenario: Collection is dropped
- **WHEN** DropCollection 成功追加
- **THEN** StreamingNode MUST 删除该 vchannel 的 PK map、expiration heap、retention、遗漏写入状态和 incomplete transaction fence
- **THEN** StreamingNode MUST 归还对应 PK byte budget，并删除该 vchannel 和 collection 的 fence entry
- **THEN** 后续 TimeTick MUST NOT 再遍历已删除的 vchannel state

#### Scenario: Collection drop append fails
- **WHEN** DropCollection append 失败
- **THEN** StreamingNode MUST 保留该 vchannel 的全部 partial-update proof state

### Requirement: Bounded fail-closed retention
PK version index MUST 使用有界 TTL 和 PChannel 级字节预算，并按 vchannel 隔离 map、heap、retention 和遗漏写入状态。无法证明 `readTS` 之后没有遗漏写入时 MUST 拒绝对应 vchannel 的 CAS。淘汰 MUST 是增量的，且 idle TimeTick MUST 能推进 retention。

#### Scenario: Read window is too old
- **WHEN** `readTS` 早于 retained history 或 read-to-commit 物理时间超过 TTL
- **THEN** StreamingNode MUST 返回 partial-update retryable error

#### Scenario: Byte budget omits a committed write
- **WHEN** 新 distinct PK 无法获得字节预算，导致一个已提交写入未被记录
- **THEN** StreamingNode MUST fail closed 拒绝该 vchannel 上所有仍可能与遗漏写入重叠的 CAS read window
- **THEN** 其他 vchannel 的 CAS proof MUST NOT 因该遗漏状态直接失败
- **THEN** 普通写入 MUST 继续可用

#### Scenario: Incomplete window expires while idle
- **WHEN** 最后一个遗漏写入已退出 TTL window 且没有新的 DML
- **THEN** 后续 TimeTick MUST 允许 index 清理遗漏状态并恢复 CAS availability

### Requirement: Recovered transactions preserve existing commit semantics
TxnManager MUST 保持既有 WAL transaction recovery 行为。Partial-update tracking MUST NOT 要求从 TxnBuffer 重建 PK，也 MUST NOT 拒绝普通或 replicated recovered transaction。StreamingNode MUST 用当前 interceptor lifecycle 是否观察到 BeginTxn 判断 runtime write set 是否完整。

#### Scenario: Recovered ordinary transaction commits without a complete write set
- **WHEN** 普通 recovered transaction 的 CommitTxn 到达，但当前 partial-update interceptor 没有观察到其 BeginTxn
- **THEN** CommitTxn MUST 按既有 transaction 语义提交
- **THEN** append 成功后 StreamingNode MUST 使用 commitTS 发布该 vchannel 的 incomplete-transaction fence

#### Scenario: Recovered local CAS lacks runtime proof
- **WHEN** 本地 CAS CommitTxn 到达，但当前 partial-update interceptor 没有观察到其 BeginTxn 或完整 write set
- **THEN** CommitTxn MUST NOT 到达 WAL backend
- **THEN** StreamingNode MUST 返回 partial-update retryable error
- **THEN** Proxy MUST 从 term resolution 和 query 开始重建 attempt

#### Scenario: CAS read predates an incomplete transaction commit
- **WHEN** CAS `readTS` 小于同 vchannel 的 incomplete-transaction fence
- **THEN** StreamingNode MUST 返回 partial-update retryable error

#### Scenario: CDC resumes a recovered transaction
- **WHEN** secondary 收到完整的 BeginTxn 和全部 body
- **THEN** StreamingNode MUST 发布精确 PK/fence write set
- **WHEN** secondary 只继续 body suffix 或 CommitTxn
- **THEN** transaction MUST 保持既有提交语义，并在成功后发布 vchannel incomplete-transaction fence

### Requirement: Retry and client error semantics
Proxy SHALL 只对确定性 CAS abort 自动重试可安全重建的 `REPLACE` partial update；非幂等相对更新的最终 CAS conflict MUST 对客户端显示为 non-retriable。现有 producer 可能在 transport failure 后重发 transaction message；该 ambiguous-outcome 和 transaction-level idempotency 问题不在本规范范围内。

#### Scenario: Replace update conflicts
- **WHEN** `REPLACE` partial update 收到确定性 CAS retryable error且未超过 retry budget
- **THEN** Proxy MUST 恢复原始 request payload、重新生成 function fields、重新查询并重建结果计数

#### Scenario: Relative update conflicts
- **WHEN** 包含 `ARRAY_APPEND` 或 `ARRAY_REMOVE` 的 partial update 收到 CAS conflict
- **THEN** Proxy MUST NOT 自动重放整个请求
- **THEN** 最终客户端 status MUST 为 `ErrCollectionPartialUpdateConflict` 且 `Retriable=false`

#### Scenario: Mixed vchannel failures do not become a CAS retry
- **WHEN** 一个跨 vchannel 请求同时包含确定性 CAS reject 和 timeout 或 unknown append outcome
- **THEN** Proxy MUST NOT 把整个请求当作确定性 CAS abort 自动重试

### Requirement: Compatibility boundaries
该能力 MUST 不新增公开 RPC、partial-update 专用 WAL message type、配置开关、明文 CAS proof 或 restore gate。AutoID partial update MUST 只更新 query snapshot 中已存在的 PK，并保留该 PK。Import、RestoreSnapshot、backfill 等独立数据可见性流程与 partial update 的并发执行不在当前正确性保证范围内。

#### Scenario: Cluster encryption is enabled
- **WHEN** partial update DML payload 被 cluster encryption 加密
- **THEN** PK、term 和 `readTS` MUST 只存在于加密 payload 边界内
- **THEN** outer message properties MUST 只包含空 CAS marker

#### Scenario: Packed CAS insert is missing its marker
- **WHEN** Proxy repack 返回的 partial update Insert 缺少 builder 阶段应写入的 CAS marker
- **THEN** Proxy MUST 在 WAL append 前返回 internal error
- **THEN** Proxy MUST NOT 通过重写已构造或已加密的 message body 补写 CAS metadata

#### Scenario: AutoID partial update targets existing rows
- **WHEN** collection 启用 AutoID、请求使用 partial update，且 query snapshot 包含全部请求 PK
- **THEN** Proxy MUST 保留请求 PK 作为 merged Insert 的 PK
- **THEN** Delete、Insert 和 CAS MUST 使用相同 PK 路由
- **THEN** 普通非 partial AutoID upsert MUST 继续生成新 PK

#### Scenario: AutoID partial update contains a missing PK
- **WHEN** collection 启用 AutoID 且 query snapshot 缺少任意请求 PK
- **THEN** Proxy MUST 在 WAL append 前拒绝整个请求

#### Scenario: Unsupported visibility operation overlaps partial update
- **WHEN** Import、RestoreSnapshot 或 backfill 与 partial update 并发执行
- **THEN** 本规范不保证该 partial update 的 read-merge-write 结果
- **THEN** 当前实现 MUST NOT 为这些操作增加 persistent gate 或 CommitImport fence
