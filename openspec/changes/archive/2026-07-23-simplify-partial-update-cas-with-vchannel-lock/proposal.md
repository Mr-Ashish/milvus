## Why

当前 partial update CAS 把校验挂在 TimeTick transaction commit 流程中，并额外引入跨 interceptor Registry、前序 acker 等待、admission reservation 和恢复期精确 PK 重建。该结构把 partial update 的并发控制扩散到通用事务与 TimeTick 机制，恢复路径也可能因为历史 schema 不可用而阻止 PChannel 启动，需要收敛到现有 vchannel 锁能够直接表达的原子边界。

## What Changes

- 让本地 CAS `CommitTxn` 在 lock interceptor 中获取 `glock.RLock + vchannel.Lock`，并在该锁覆盖范围内完成 TimeTick 分配、CAS 校验、WAL append 和 PK/fence index 发布。
- 将 CAS 校验和提交后索引发布保留在 partial-update interceptor；TimeTick interceptor 只负责通用 transaction state transition，只有 WAL append 前的 admission reject 调用 `RejectCommit()`，其他 inner error 保持既有 `CommitDone()` 状态迁移并继续向外层传播。
- Proxy repack 在 builder 阶段、encryption 之前写入 CAS body metadata；pack 后只验证 marker 和消息大小，缺失 marker 时返回 internal error，不重写已构造消息。
- Producer 在本地 CAS transaction 的 `CommitTxn` 上复用现有 `_puc` 空 marker，使 lock interceptor 能在进入内层 interceptor 前选择写锁；不新增 RPC、message type 或敏感 metadata。
- 删除 `Registry`、`CommitAdmissionHook`、前序 acker publication wait、admission reservation、恢复期 schema/PK 精确重建和 fallible partial-update builder。
- 每个 WAL term 由单个 partial-update interceptor 直接持有 runtime `pendingTxn`、`pkVersionIndex` 和 `collectionFenceIndex`；普通 DML 继续在 append 成功后更新索引。
- 保持 TxnManager 的既有恢复语义；partial-update interceptor 用当前 lifecycle 是否观察到 BeginTxn 判断 write set 完整性，本地 CAS proof 不完整时重试，普通或 replicated transaction 提交后发布 vchannel 保守 fence。
- 统一 lock interceptor 的锁顺序：vchannel exclusive 操作也先获取 `glock.RLock`，再获取 `vchannel.Lock`；PChannel exclusive 操作继续只获取 `glock.Lock`。
- 当 runtime transaction 已记录 CAS metadata、但 `CommitTxn` 缺少 CAS marker 时 fail closed，避免错误退化为共享锁提交。
- 保持既有边界：AutoID partial update 只更新 query snapshot 中已存在的 PK，Import、RestoreSnapshot 和 backfill 并发暂不纳入正确性保证，相对更新冲突返回 non-retriable client error。
- 不改变现有 resumable producer 对 BeginTxn、transaction body 和 CommitTxn 的 transport 重发语义，也不提供 transaction-level exactly-once。

## Capabilities

### New Capabilities

- `partial-update-cas`: 定义 Proxy attempt fence、StreamingNode vchannel-serialized CAS、per-term write index、恢复事务保守 fence 与冲突重试语义。

### Modified Capabilities

无。

## Impact

- StreamingNode WAL interceptor 链：`lock`、`timetick`、`partialupdate` 及 builder wiring；TxnManager 恢复语义保持不变。
- Streaming producer transaction commit marker 和 CAS `TxnExpired` 投影。
- Proxy partial update retry 路径保持现有 `terms -> readTS -> query -> commit` 协议，不新增 RPC 或修改请求/响应 proto；相对更新冲突继续投影为 non-retriable typed error。
- 删除 partial-update admission reservation 与 recovery reconstruction 相关代码和测试，并更新 partial update optimistic lock 设计文档。
- 不新增配置项、外部 RPC、WAL message type、依赖或持久化格式。
