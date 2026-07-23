## Context

Partial update 继续采用 Proxy read-merge-write：Proxy 先解析所有目标 PChannel term，再分配 attempt-scoped `readTS`，按该时间戳查询并 merge，最后把 `observedPchannelTerm` 和 `readTS` 随 Insert body 发送到 StreamingNode。

当前实现为了让 CAS 校验与版本索引发布原子化，在 TimeTick interceptor 中加入 `CommitAdmissionHook`，并通过 Registry、前序 acker wait 和按 PK reservation 协调 partial-update interceptor。该方案可以表达正确性，但有三个结构性成本：

- partial update 的规则进入通用 TimeTick/transaction commit 机制；
- 同一份 per-term 状态需要通过 PChannel Registry 在 interceptor 之间共享；
- WAL recovery 必须从未完成 transaction 中恢复 schema 和精确 PK，否则不能安全继续 commit。

现有 lock interceptor 已经位于 TimeTick、shard 和 partial-update interceptor 外层。只要本地 CAS `CommitTxn` 获取 vchannel 写锁，该锁就能覆盖 commit TimeTick 分配、CAS 校验、WAL append、索引发布和 transaction state transition。普通 DML 使用同一 vchannel 的读锁，因此写锁天然提供所需的 publication fence。

目标 interceptor 顺序保持为：

```text
redo -> lock -> replicate -> timetick -> shard -> partialupdate -> WAL
```

## Goals / Non-Goals

**Goals:**

- 使用现有 vchannel RW lock 串行化同一 vchannel 的 CAS commit 与所有写入。
- 保证 CAS reject 不写入 `CommitTxn`，不调用 `CommitDone()`，且不会发布 PK/fence index。
- 保留 Proxy 的 `terms -> readTS -> query -> commit` attempt fence 和现有 retry 行为。
- 每个 WAL term 使用独立、内存内的 PK version index 和 collection fence index。
- 删除 partial-update 专用 commit hook、publication wait、reservation、Registry 和 recovery reconstruction。
- 保持普通和 replicated transaction 的既有恢复语义，只在 write set 不完整时对 CAS 发布保守 fence。
- 保持 replication、schema mismatch、cluster encryption 和既有客户端 API 语义。

**Non-Goals:**

- 不提供跨 vchannel 或跨 collection 原子性。
- AutoID partial update 只支持保留已有 PK 的 update-only 语义。
- 不保证 partial update 与 Import、RestoreSnapshot 或 backfill 并发执行时的正确性。
- 不为这些独立可见性流程增加 fence 或 persistent gate。
- 不改变现有 resumable producer 对 BeginTxn、transaction body 和 CommitTxn 的 transport
  重发语义，也不提供 transaction-level exactly-once 或 idempotency token。
- 不对相对更新的确定性 CAS conflict 执行自动重试。
- 不改变 PK version index 的 TTL、capacity 和 fail-closed retention 策略。

## Decisions

### 1. 使用 vchannel 写锁作为 CAS 原子边界

lock interceptor 根据消息类型选择以下锁：

| 消息 | 锁 |
|---|---|
| 普通 DML、transaction body、普通 `CommitTxn` | `glock.RLock + vchannel.RLock` |
| 本地 CAS `CommitTxn` | `glock.RLock + vchannel.Lock` |
| vchannel exclusive DDL | `glock.RLock + vchannel.Lock` |
| PChannel exclusive DDL | `glock.Lock` |

所有非 PChannel-exclusive 路径统一先获取 `glock`，再获取 vchannel lock，并按相反顺序释放。CAS commit 是专用分支，不能复用 exclusive DDL 的 transaction force-fail 行为，否则会终止正在提交的 CAS transaction 本身。

本地 CAS commit 的完整临界区为：

```text
acquire glock.RLock + vchannel.Lock
  -> replicate validation
  -> allocate commitTS
  -> RequestCommitAndWait
  -> partial-update CAS verify
  -> append CommitTxn
  -> publish PK/fence index
  -> CommitDone or RejectCommit
release vchannel.Lock + glock.RLock
```

普通写入持有同一 vchannel 的读锁直到其 WAL append 和索引发布全部完成。因此 CAS 拿到写锁时，不存在已分配较早 TimeTick、但尚未完成 PK/fence publication 的同 vchannel 写入；不再需要 `WaitUntilAllBeforeAcknowledged`。

该方案会让同一 vchannel 的 CAS commit 彼此串行，即使 PK 不相交。临界区只覆盖 commit，不覆盖 Proxy query、merge 或 transaction body append；不同 vchannel 仍可并行。相比按 PK reservation，这个粒度更粗，但直接复用现有锁语义，状态和失败清理显著更少。

**备选方案：** 保留 commit-admission hook 和按 PK reservation。该方案允许同一 vchannel 不同 PK 的 CAS commit 并行，但需要额外处理 publication wait、reservation 生命周期、recovery state 和跨 interceptor ownership，因此不采用。

### 2. 复用 `_puc` marker 标识本地 CAS CommitTxn

CAS metadata 仍只存在 Insert body 的 `MsgBase.Properties["_puc"]` 中，并受现有 payload encryption 保护。外层 message property 的空值 `_puc` 只作为控制 marker，不包含 PK、term 或 `readTS`。

Producer 在发现一个本地 message group 含 CAS Insert 时：

1. 即使 group 只有一条消息，也使用 transaction；
2. 在新建的 `CommitTxn` 上设置空 `_puc` marker；
3. 不覆盖已有 `TxnContext` 或 `ReplicateHeader`；
4. replicated transaction 保留源消息和源 transaction 边界，不重新包装。

lock interceptor 仅在 `MessageTypeCommitTxn`、存在 `_puc` marker 且没有 `ReplicateHeader` 时选择 CAS 写锁。Insert body 上的 marker 不改变 body append 的共享锁行为。

Partial-update interceptor 必须双向校验 marker 与 runtime state：

- 本地 transaction 已记录 CAS metadata，但 commit 缺少 marker时，返回 unrecoverable internal error；
- commit 带 marker，但 transaction 没有 CAS metadata 或 PK write set 时，同样 fail closed；
- replicated commit 不使用源集群的 term/readTS 做本地 CAS，但成功 append 后仍发布其重放 body 的 PK/fence write set。

**备选方案：** 新增 CommitTxn proto 字段或 partial-update 专用 message。现有 properties marker 已足够完成 lock dispatch，新增 wire schema 没有必要。

### 3. Partial-update interceptor 直接拥有 per-term 状态

每次 WAL open 构造一个普通 partial-update interceptor，直接持有：

```text
channel term
pendingTxn map
pkVersionIndex
collectionFenceIndex
ShardManager schema getter
```

不再创建 process-wide Registry，也不再实现 fallible builder。WAL close 后 interceptor 对象及其 map/heap 一并释放。

Transaction body 成功 append 后，interceptor 在 `pendingTxn[txnID]` 中记录：

- CAS metadata；
- Insert/Delete 的精确 PK；
- 必要时的 collection fence；
- TxnSession cleanup callback 注册状态。

同一 transaction 的 body 可并发 append，因此 `pendingTxn` 仍需要 mutex。PK index 和 fence index 继续保留各自的并发保护，因为不同 vchannel 的读锁允许并发写入。

处理 `CommitTxn` 时：

1. 从 runtime `pendingTxn` 取得稳定 write set；`RequestCommitAndWait` 已保证 body 不再 in flight。
2. 对本地 CAS 校验当前 WAL term、read window、collection fence 和每个 PK 的 last write TS。
3. 校验失败时直接返回，不调用 inner append。
4. append 成功后，使用 CommitTxn TimeTick 原子发布 transaction 的 PK/fence write set。
5. 无论成功、reject 或 append error，最终清理 `pendingTxn`；rollback 和 expiration 继续通过 TxnSession cleanup 清理。

非 transaction 写入仍在自身 WAL append 成功后、返回外层 interceptor 前更新 PK/fence index。因为 lock interceptor 最外层持锁，publication 一定发生在锁释放前。

### 4. TimeTick 只保留通用 transaction transition

删除 `CommitAdmissionHook` 及其 builder 参数。TimeTick interceptor 对 `CommitTxn` 的职责收敛为：

1. 分配 commit TimeTick；
2. 获取 TxnSession 并执行 `RequestCommitAndWait`；
3. 把 TxnSession 放入 context 后调用 inner append；
4. inner append 返回明确的 admission reject 时调用 `RejectCommit()`；
5. 其他结果调用 `CommitDone()`，inner append error 继续向外层传播。

`RejectCommit()` 只覆盖能够证明 CommitTxn 尚未进入 WAL append 的 admission reject，例如 partial-update CAS conflict、term mismatch 或 malformed metadata。WAL append error 不能证明 CommitTxn 未持久化；其他没有显式标记为 admission reject 的 inner error 也保持既有通用语义。因此这些路径调用 `CommitDone()`，partial-update write set 仍只在 inner append 明确成功后发布。该局部状态迁移不改变 resumable producer 的 transport 重发策略，也不保证 inner append error 原样到达 Proxy。

### 5. 保持 transaction 恢复语义并发布保守 fence

新 term 的 partial-update index 从空状态开始。`terms -> readTS -> query` 保证新 attempt 的查询发生在当前 term 被观察之后，因此不需要恢复旧 term 的已提交 PK history。唯一危险的是：旧 lifecycle 已写入 body、但未写入 CommitTxn 的 transaction 在 Proxy 查询后继续 commit，而新的 runtime `pendingTxn` 没有完整 write set。

TxnManager 保持现有恢复行为。Partial-update interceptor 只根据当前 lifecycle 是否观察到 BeginTxn 判断 write set 是否完整：

- 本地 CAS 没有观察到 BeginTxn 时缺少完整 proof，CommitTxn 返回 partial-update retryable error；
- 普通或 replicated transaction 没有观察到 BeginTxn 时仍按原语义提交；
- 这类 CommitTxn append 成功后发布 `incompleteTxnFence[vchannel] = commitTS`；
- CAS 如果 `readTS` 早于该 fence，必须回到 Proxy 重新查询；
- CDC 完整重放 Begin 和全部 body 时仍发布精确 PK/fence index，只重放尾部时使用保守 fence。

因此 partial-update builder 不读取 `InitialRecoverSnapshot.TxnBuffer`，也不查询历史 schema，不修改 `recoveredSessions`、`RecoverDone` 或普通 transaction commit 行为。

**备选方案：** 从 TxnBuffer 恢复所有普通和 replicated transaction 的精确 PK。该方案要求历史 schema 永久可查询，并扩大 WAL availability 的失败面，因此不采用。

### 6. 保留完整 write coverage 和 collection fence

写覆盖规则不变：

- Delete 直接提取 PK；
- CAS Insert 使用 metadata 中的 primary key field ID；
- 普通 Insert 在 shard interceptor 完成 schema validation 后，从 ShardManager schema 提取 PK；
- 合法 schema-less legacy Insert 使用 collection fence；
- `TruncateCollection` 更新 collection fence；
- `DropCollection` 成功后释放目标 vchannel 的 PK map、heap、共享 byte budget、
  incomplete-transaction fence 和 collection fence；
- Import、RestoreSnapshot 和 backfill 并发暂不覆盖，也不增加额外 gate。

partial-update interceptor 继续位于 shard 之后，确保实时普通 Insert 的 schema mismatch 先保留既有 typed error 语义。

### 7. 保持 Proxy retry 和错误边界

Proxy 的首次 attempt 和每次 retry 都保持：

```text
resolve terms -> allocate readTS -> query(readTS) -> merge -> commit(term, readTS)
```

Insert repack 必须通过 message builder 在 encryption 和 `BuildMutable()` 前写入 CAS
body metadata。pack 完成后的检查只验证 marker、attempt vchannel snapshot 和消息大小；
marker 缺失表示内部 invariant 被破坏，Proxy 直接返回 internal error，不重写已构造消息。

SN 的 term mismatch、PK/fence conflict、read window expiry、capacity incomplete 和 recovered CAS runtime proof 不完整都转换为确定性的 partial-update retryable error。Proxy 只对可以安全重建的 `REPLACE` 自动重试，并在 retry 前恢复原始 payload、重新生成 function output、刷新结果计数和累计 storage cost。

包含 `ARRAY_APPEND` 或 `ARRAY_REMOVE` 的相对更新不在 Proxy 内自动重试，最终冲突投影为 `ErrCollectionPartialUpdateConflict` 且 `Retriable=false`。跨 vchannel 请求仍可能部分提交，协议不声称 request-level 原子性。

BeginTxn、transaction body 或 CommitTxn 发送后的 transport failure 沿用现有 resumable
producer 语义，消息可能在 producer 内部重发，最终 request outcome 可能不确定。本变更
不提供 transaction-level exactly-once，也不保证原始 transport error 到达 Proxy。

## Risks / Trade-offs

- [同一 vchannel 的 CAS commit 被粗粒度串行化] -> 只锁 commit 临界区；通过并发测试和 benchmark 观察高竞争 vchannel 的 append latency。
- [WAL append 变慢会延长 vchannel 写锁持有时间] -> 普通 query/merge 不持锁，且不同 vchannel 不受影响；保留锁等待和 append latency 指标用于定位。
- [Commit marker 与 body metadata 不一致] -> partial-update interceptor 双向验证并 fail closed，不允许降级成普通 transaction。
- [恢复事务 write set 不完整] -> 普通和 replicated transaction 保持原提交语义，并用 vchannel fence 保守覆盖无法枚举的写入。
- [保守 fence 增加无关 PK 冲突] -> 只影响与不完整恢复事务 commit 并发的旧 readTS；Proxy retry 后的新 readTS 可越过 fence。
- [schema-less legacy Insert 只能使用 collection 粒度冲突] -> 保持现有兼容路径，代价是该 collection 上更多 CAS retry，而不是漏检冲突。

本轮验证覆盖了并发正确性、错误投影、race 和新增代码覆盖率，但没有执行生产规模 benchmark。以下性能判断仍是待验证假设：同一 vchannel 的 CAS commit 排队不会造成不可接受的 p99 append latency；慢 WAL append 持有写锁时，对同 vchannel 普通 DML 的阻塞可控；全量 DML PK 提取、heap 更新以及默认 5M capacity 的 CPU 和内存成本在目标写入速率下可接受。发布前应分别压测低冲突、高冲突和慢 WAL 场景，并记录锁等待时间、commit latency、普通 DML throughput、index entry 数和 capacity miss。

## Migration Plan

1. 先修改 lock 和 TimeTick 的 commit 边界，并保持 TxnManager 恢复语义不变。
2. 再将 partial-update interceptor 迁移到直接持有 per-term state，删除 hook、Registry、reservation 和 recovery reconstruction。
3. 修改 producer 为 CAS CommitTxn 附加 marker，并验证本地、普通和 replicated transaction 路径。
4. 运行 Proxy、StreamingNode WAL、producer 和 replication 的定向测试及代码检查。
5. 更新现有 optimistic-lock design doc，使其描述 vchannel lock 方案。

该特性没有新增 RPC、请求/响应 proto、配置开关或持久化 schema migration，也没有扩大 backfill 支持范围。AutoID partial update 仅增加保留已有 PK 的 update-only 语义，不改变普通 AutoID upsert。为表达相对更新冲突不可重试，代码新增了客户端可见的 `ErrCollectionPartialUpdateConflict`，并增加了跨包 wiring 所需的 Go helper；这是有意的错误语义和实现边界变化，不是新的服务接口。回滚到旧代码会恢复旧 admission 实现；若整体移除 CAS，则 partial update 会重新暴露 lost-update 风险。

## Open Questions

- 默认 30 秒 TTL 和 5M PK capacity 是否足以覆盖目标生产写入速率，继续由后续压测决定。
- Import、RestoreSnapshot、backfill 等独立数据可见性事件如何与 partial update 协调，继续作为独立设计处理。
