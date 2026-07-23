## 1. CAS Commit Marker 与锁边界

- [x] 1.1 在 `pkg/streaming/util/message/partial_update_cas.go` 增加只写 outer `_puc` 空 marker 的 CommitTxn helper，校验消息类型且不复制 PK、term 或 `readTS`。
- [x] 1.2 扩展现有 message 测试，覆盖 Insert body metadata 加密边界、CommitTxn 空 marker、错误消息类型和 marker/body 解码互不影响。
- [x] 1.3 调整 producer transaction helper，把 message group 是否包含本地 CAS 显式传递到 `commitTxn`，仅给新建的本地 CAS CommitTxn 添加 marker。
- [x] 1.4 保留已有 `TxnContext` 或 `ReplicateHeader` 的 transaction，不重新包装 replicated CAS message，并扩展 producer 测试覆盖单条 CAS Insert、普通单条 Insert 和 replicated CAS。
- [x] 1.5 重构 lock interceptor 的分类顺序：PChannel exclusive 使用 `glock.Lock`；本地 CAS CommitTxn 使用 `glock.RLock + vchannel.Lock` 且不 force-fail transaction；vchannel exclusive 使用 `glock.RLock + vchannel.Lock`；其他消息使用双读锁。
- [x] 1.6 扩展现有 lock interceptor 测试，验证统一的 `glock -> vchannel` 获取顺序、逆序释放、CAS 不触发 `FailTxnAtVChannel`、vchannel DDL 仍会终止旧 transaction。
- [x] 1.7 增加锁并发测试：同 vchannel CAS commit 等待在途普通 writer，不同 vchannel CAS 可并行，PChannel exclusive 操作等待全部 shared holder。

## 2. 通用 Transaction 生命周期收敛

- [x] 2.1 从 TimeTick builder 和 interceptor 删除 `CommitAdmissionHook`、partial-update Registry 参数及 admission 回调。
- [x] 2.2 删除 AckManager 中仅供旧方案使用的 `WaitUntilAllBeforeAcknowledged` API 和对应测试，保留既有 TimeTick watermark/ack 行为。
- [x] 2.3 重构 TimeTick CommitTxn 路径：`RequestCommitAndWait` 成功后调用 inner append；只有 WAL append 前的 admission reject 执行 `RejectCommit()`，其他结果执行 `CommitDone()` 并保持既有 inner error 传播，不改变 producer transport 重发语义。
- [x] 2.4 重写现有 TimeTick commit 测试，覆盖普通 commit 成功、admission reject、WAL append error 保持既有 transaction transition、`CommitDone`/`RejectCommit` 互斥以及 acker completion。
- [x] 2.5 保持 TxnManager 的 recovered session 获取、`RecoverDone` 和普通 CommitTxn 行为不变，不增加 CAS-specific recovery 分支。
- [x] 2.6 保持 replicated BeginTxn 的既有恢复行为，不为 partial update 修改 recovered session replacement 语义。
- [x] 2.7 保留 TxnManager 原有恢复测试，仅增加 `RejectCommit` 所需的 transaction completion 测试。
- [x] 2.8 保留 CAS transaction 遇到既有 `TxnExpired` 时返回 partial-update retryable error，普通 producer 和 CDC retry 行为不变。

## 3. Partial-update Interceptor 状态迁移

- [x] 3.1 将 partial-update builder 改为普通 `InterceptorBuilder`，每次 WAL open 直接创建包含当前 channel term、`pendingTxn`、`pkVersionIndex`、`collectionFenceIndex` 和 schema getter 的 interceptor。
- [x] 3.2 删除 process-wide `Registry`、term register/unregister、fallible partial-update build 和 `recoverTransactions` schema/PK reconstruction。
- [x] 3.3 若 `FallibleInterceptorBuilder` 及 wal adaptor 分支在删除 partial-update recovery 后没有其他生产使用者，删除该通用扩展及其仅有测试，避免保留无调用方的框架代码。
- [x] 3.4 保留并简化 runtime `pendingTxn`：记录是否观察到 BeginTxn，以及并发 body append 成功后的 CAS metadata、精确 PK、collection fence 和 cleanup registration；append 失败不得记录 write set。
- [x] 3.5 在 partial-update `DoAppend` 中增加 CommitTxn 分支，在调用 inner WAL append 前读取稳定 runtime write set并校验 marker/state 一致性。
- [x] 3.6 对本地 CAS CommitTxn 校验 observed term、read window、PK versions 和 collection fence；任何失败直接返回 typed error且不调用 inner append。
- [x] 3.7 对完整 replicated CommitTxn 跳过源 term/readTS proof并发布精确 write set；只观察到恢复尾部时保持提交并发布 vchannel 保守 fence。
- [x] 3.8 本地 CAS 缺少当前 lifecycle BeginTxn 时返回 retryable error；普通或 replicated incomplete transaction append 成功后发布 vchannel fence，其他完整 transaction 发布精确 PK/fence。
- [x] 3.9 保留非 transaction Insert/Delete、TruncateCollection、schema-less legacy Insert、DropCollection 和 idle TimeTick 的现有 PK/fence update、remove 和 retention advance 行为；CommitImport 不进入 proof。
- [x] 3.10 保证普通 Insert tracking 位于 shard interceptor 之后，schema version mismatch 继续返回既有 typed error，其他 schema/PK 提取失败保持 fail closed。
- [x] 3.11 删除 `reservation.go`、admission reservation 字段和相关测试；确认代码库不再引用 Registry、reservation、commit-admission hook 或 recovery reconstruction。

## 4. Wiring、Proxy 与兼容边界

- [x] 4.1 更新 WAL manager interceptor wiring，直接构造无参数 TimeTick builder 和无 Registry 的 partial-update builder，保持 `redo -> lock -> replicate -> timetick -> shard -> partialupdate` 顺序。
- [x] 4.2 更新 WAL manager 和 opener 测试，验证每个 WAL open 获得独立 partial-update state，WAL close 后 state 不再被共享 Registry 持有。
- [x] 4.3 审计 Proxy 首次 attempt 和 retry，确认始终执行 `resolve terms -> allocate readTS -> query -> commit`，且 query 预处理后两个 MVCC timestamp 都固定为 attempt `readTS`；缺失部分补实现和回归测试。
- [x] 4.4 保留 retry payload 恢复、function output 重算、MutationResult 计数刷新和 storage cost 累加，并覆盖冲突后第二次 query 观察新行的场景。
- [x] 4.5 支持 AutoID partial update 保留已有 PK，并拒绝包含不存在 PK 的请求；保留跨 vchannel mixed-error 不自动误重试以及 `ARRAY_APPEND`/`ARRAY_REMOVE` conflict 的 non-retriable client projection；不增加 RestoreSnapshot gate。
- [x] 4.6 审计 replication 路径，确认 CAS CommitTxn marker 随源 properties 重放，但 secondary 不执行源 CAS proof；确认 duplicate Begin 的 TxnBuffer reset 与 checkpoint-on-commit 语义不变。
- [x] 4.7 更新 `docs/design-docs/design_docs/20260601-partial-update-optimistic-lock-design.md`，删除 commit hook、publication wait、reservation 和 recovery reconstruction 描述，改为 vchannel lock 与 incomplete-transaction fence 方案。
- [x] 4.8 删除 pack 后补写 CAS metadata 的 fallback API；Proxy repack 必须通过 builder 在 encryption 前写入 metadata，缺失 marker 时直接返回 internal error。

## 5. Correctness 回归测试

- [x] 5.1 在执行每一轮新的 Go test 前运行 `/reset-milvus`，然后加载 `source ~/.profile && source scripts/setenv.sh`。
- [x] 5.2 在现有 partial-update interceptor 测试中覆盖两个相同 `readTS`、相同 PK 的并发 CAS，断言只有一个 CommitTxn 到达 fake WAL，另一个确定性 reject。
- [x] 5.3 增加普通 writer 先持有 vchannel read lock并阻塞 WAL append、CAS 随后提交的测试，断言 CAS 等待 writer 的 PK publication 后检测冲突。
- [x] 5.4 增加相反顺序测试：CAS 先获得 vchannel write lock时，后续普通 writer 只能在 CAS commit/index publication 后执行，验证 logical order 一致。
- [x] 5.5 覆盖 CAS marker 缺失、marker 无 runtime metadata、term mismatch、PK conflict、collection fence conflict、read window expiry、capacity incomplete 和 WAL append error 的本地 transaction transition。
- [x] 5.6 覆盖普通 transaction 和 replicated transaction 的多 body 并发 append、commit publication、rollback、expiration、recovered ordinary commit fence、local CAS reject 和 replicated tail commit。
- [x] 5.7 覆盖 schema-less legacy Insert fence、Truncate fence、DropCollection 全量 vchannel state 和 byte budget cleanup、schema mismatch typed error和 WAL close state release。
- [x] 5.8 覆盖 Proxy `REPLACE` retry、相对更新 non-retriable conflict、跨 vchannel mixed outcome 和 AutoID reject。

## 6. 验证与收尾

- [x] 6.1 运行 message、lock、txn、timetick、partialupdate、producer、replicate、walmanager 和 proxy 的定向测试，统一使用 `-tags dynamic,test -gcflags="all=-N -l" -race -count=1` 和完整 Go package path。
- [x] 6.2 对改动包生成 coverage profile，补齐所有新增 if/switch/error/cleanup 分支，使新增和修改逻辑覆盖率达到 99% 以上。
- [x] 6.3 运行 `rg` 确认生产代码中不存在 `CommitAdmissionHook`、`WaitUntilAllBeforeAcknowledged`、partial-update `Registry`、`admissionReservations`、`recoverTransactions` 和孤立的 fallible builder 引用。
- [x] 6.4 运行 `gofmt`/`goimports` 后执行 `make verifiers`；如涉及生成文件则按仓库生成流程更新，禁止手工编辑 generated files。
- [x] 6.5 按 verification gate 手工追踪 term mismatch、普通写冲突、recovered transaction、CDC replay、relative-update conflict 和 mixed vchannel failure 六条真实错误链；transport ambiguous outcome 明确继承现有 transaction 语义，不作为本变更的 exactly-once 保证。
- [x] 6.6 对最终 diff 执行 adversarial self-review，确认未新增公开 RPC、请求/响应 proto、配置、持久化格式或 backfill/AutoID 支持范围；记录有意新增的 non-retriable client error 和仍未验证的性能假设。
- [x] 6.7 运行 `openspec validate simplify-partial-update-cas-with-vchannel-lock --strict`，确认 proposal、design、spec 和 tasks 与最终实现一致。
