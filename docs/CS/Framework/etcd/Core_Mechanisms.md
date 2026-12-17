# etcd Core Mechanisms

## Introduction

etcd 的源码很容易读成“很多模块各自完成一段工作”，但真正决定它语义的，是几条跨模块的不变量：**谁有权提出写入、日志以什么顺序提交、状态机何时可见、客户端何时收到结果、崩溃后从哪里继续**。单独看 Raft、MVCC 或 boltdb，都不足以回答“一次 Put 到底什么时候成功”。

本文以 **etcd 3.7.4** 为固定源码基线，贯通 `Propose → Raft → Apply → MVCC → Watch / Read → Recovery`。它不是启动教程，也不重复 Raft 算法本身；重点是把 [raft](/docs/CS/Framework/etcd/raft.md)、[MVCC](/docs/CS/Framework/etcd/MVCC.md)、[boltdb](/docs/CS/Framework/etcd/boltdb.md)、[watch](/docs/CS/Framework/etcd/watch.md)、[read](/docs/CS/Framework/etcd/read.md) 之间的边界接起来。启动与恢复的完整调用树见 [boot](/docs/CS/Framework/etcd/boot.md)，请求入口与限流细节见 [request](/docs/CS/Framework/etcd/request.md)。

> [!NOTE]
> 版本基线：etcd **3.7.4**（commit 2e8a5c99，Go 1.26），Raft 依赖 `go.etcd.io/raft/v3 v3.7.0`。以下片段均取自该 tag；3.5 资料中的 `server/etcdserver/raft.go:linearizableReadLoop`、`applyResult` 等路径或类型已经变化。

## Four Layers and Three Sequence Numbers

先把层次与序号分开。etcd 中至少有三套编号经常被混称为“版本”或“索引”，它们各自回答不同问题。

| 层 | 核心职责 | 关键状态 |
| :--- | :--- | :--- |
| API / server | 鉴权、参数检查、请求转发、注册结果等待者 | `InternalRaftRequest`、request ID |
| Raft | 对日志排序并复制到多数派 | term、log index、commit index |
| apply / state machine | 按日志顺序执行确定性的状态转换 | applied index、Auth / Quota / MVCC |
| MVCC / backend | 生成业务 revision，更新索引并物化历史 | `(main, sub)`、treeIndex、bbolt |
| watch / read | 从已物化状态提供事件流或快照 | watch ID、ReadIndex、snapshot revision |

| 序号 | 由谁生成 | 表示什么 | 不能代替什么 |
| :--- | :--- | :--- | :--- |
| Raft log index | Raft 日志 | 一条共识日志的位置 | 不是用户可见的业务 revision |
| MVCC revision | apply 阶段的 MVCC 写事务 | 一次原子键空间变更及其 sub 顺序 | 不是 WAL offset，也不是请求 ID |
| request ID | `EtcdServer.reqIDGen` | 把异步 apply 结果送回正确调用者 | 不参与共识排序，也不用于去重 |

一次事务可能只对应一个 Raft entry，却产生多个 `(main, sub)` revision；一个 Raft snapshot 又可以覆盖大量已经物化的 revision。**Raft index 相等不意味着 MVCC revision 相等，客户端请求到达顺序也不等于 Raft log 顺序。**

## End-to-End Invariants

理解 etcd 的最快方式，是先接受下面几条不变量，再看代码如何实现它们。

| 不变量 | 源码含义 | 常见误解 |
| :--- | :--- | :--- |
| 已提交不等于已 apply | commit index 可以领先 applied index | 收到 commit 就认为客户端已可读到 |
| 写响应等待 apply 结果 | 入口注册 waiter，apply 完成后按 request ID 唤醒 | `Propose` 返回就等于 Put 成功 |
| revision 在 apply 时分配 | `storeTxnWrite.beginRev = currentRev`，写入使用 `beginRev + 1` | 请求进入 server 时就生成 revision |
| 同一原子事务共享 main | 所有变更使用同一个 `beginRev + 1`，sub 为 `len(changes)` | 一个 Txn 每个 Put 都递增一次 revision |
| apply 必须按日志顺序 | FIFO 调度，且 `applyEntries` 检查 index 连续 | 不同写请求可以并发改 MVCC |
| 超时不等于未提交 | waiter 超时会被删除，已提交日志仍会 apply | 客户端超时后可以放心重试同一非幂等写 |
| 物化数据不要求每次 Put 立即 fsync | backend 有读缓冲与批量 bbolt 提交 | 每个 Put 返回前都单独提交一次 bbolt |
| 两类持久化服务不同目的 | WAL / snapshot 保存共识状态，backend 保存状态机结果 | 只有 WAL，或者只有 `snap/db` |

相关落点：`server/etcdserver/v3_server.go`、`server/etcdserver/server.go`、`server/etcdserver/apply/apply.go`、`server/storage/mvcc/kvstore_txn.go`、`server/storage/backend/batch_tx.go`。

## Write Path

### End-to-End Sequence

```sequence
Client->EtcdServer: Put / Txn
EtcdServer->EtcdServer: auth + apply-gap + MaxRequestBytes
EtcdServer->EtcdServer: Header.ID + waiter.Register
EtcdServer->Raft: Propose(InternalRaftRequest)
Raft->Raft: append + replicate + commit
Raft->EtcdServer: Ready(committed entries)
EtcdServer->ApplyQueue: unbuffered applyc
Raft->Transport: send messages / Save WAL
ApplyQueue->EtcdServer: applyAll in log order
EtcdServer->MVCC: Auth -> Quota -> Backend -> Txn
MVCC->MVCC: allocate (main, sub)
MVCC->treeIndex: update key generations
MVCC->Backend: UnsafeSeqPut + read buffer
MVCC->Watch: notify(rev, events)
MVCC->EtcdServer: txn End, currentRev++
EtcdServer->Client: trigger waiter by request ID
```

这张图强调逻辑依赖，不表示所有调用都在同一 goroutine 中严格串行。Raft 的副本发送、WAL 写入和 apply 调度之间存在流水线并行。

### Proposal Admission

`Put` 和写 `Txn` 最终都进入 `raftRequest → processInternalRaftRequestOnce`（`server/etcdserver/v3_server.go`）。入口按顺序完成：

1. 比较 `committedIndex` 与 `appliedIndex`，防止 apply 积压无限扩大；
2. 创建 `RequestHeader.ID`，写入认证用户名与 auth revision；
3. `proto.Marshal` 后检查 `MaxRequestBytes`；
4. 用 request ID 注册 waiter；
5. 创建带 `ReqTimeout()` 的 context，调用 `r.Propose`；
6. 等待 apply 结果、context 超时或 server 停止。

当前基线的普通 apply-gap 阈值是 **5000**。`PriorityRequest` feature gate 默认关闭、Alpha；只有开启后，`LeaseRevoke` 才能把阈值放宽到 **10000**，其他请求不能享受这个例外（`server/etcdserver/v3_server.go`、`server/etcdserver/util.go`、`server/features/etcd_features.go`）。

> [!WARNING]
> 入口的 apply-gap 检查与 backend quota 不是同一个机制。前者限制“共识队列积压”，后者限制“状态机后端空间”。NOSPACE 甚至可能在 apply 阶段才被发现。

请求可以发给任意 member。若入口是 follower，Raft 节点会把 proposal 转发给 leader；etcd 的 peer 复制使用 `rafthttp` 的 HTTP stream 与独立 POST，不是 gRPC。底层 HTTP 协议版本取决于 RoundTripper 与 TLS 配置，不能把所有部署都固定描述为 HTTP/2。

### Timeout Semantics

`processInternalRaftRequestOnce` 的超时分支会调用 `s.w.Trigger(id, nil)` 清理 waiter，但这只是让本调用不再等待，**不会撤回已经进入 Raft 的日志**。

因此：

- 超时发生在 Propose 成功之前：请求可能根本没有形成 committed entry；
- 超时发生在 committed 之后、apply 完成之前：该写仍会执行；
- 超时发生在 apply 完成附近：数据可能已经可见，只是响应没有送达；
- 对 Put / DeleteRange 这类没有业务幂等键的操作，客户端重试可能产生重复效果。

判断“到底写没写”，应使用 revision、CreateRevision、ModRevision 或带 compare 的 Txn，而不是只看客户端错误。

### Orphaned Apply

apply 阶段会重新检查 request ID 是否仍有 waiter。若调用者已经超时：

- 有副作用的请求仍必须 apply，否则不同成员会出现状态分歧；
- 无人等待的无副作用请求可以跳过；
- 无人等待的写 Txn 可以跳过其内部 Range 的结果计算，但写操作不能跳过。

对应实现是 `needResult := w.IsRegistered(id)` 与 `SkipRangeExecution: !needResult && raftReq.Txn != nil`（`server/etcdserver/apply/apply.go`）。这说明 etcd 区分的是**执行语义**与**是否还需要生成客户端结果**。

## Raft Ready and Apply

### Ready Is a Pipeline Boundary

3.7.4 中，`raftNode` 消费外置 Raft 的 `Ready`，主路径位于 `server/etcdserver/raft.go`。真实顺序不能概括为“先落盘，再发消息，最后 apply”：

1. 先处理 `SoftState` 与 `ReadStates`；
2. 把 committed entries 和 snapshot 封装为 `toApply`；
3. 通过**无缓冲** `applyc` 投递，raft goroutine 会等到 apply 侧接走这个任务；
4. leader 发起副本消息发送，然后执行本地 snapshot / WAL `Save`；
5. follower 先完成本地 `Save`，再处理待发送消息；
6. 普通 follower 通过 `notifyc` 表示持久化阶段已完成；
7. 若包含 ConfChange，follower 还要再次阻塞，直到配置变更已 apply；
8. 调用 `Advance()`；ConfChange 额外发送 `raftAdvancedC`。

leader 的源码注释明确说明，本地磁盘写入可以与向 follower 复制并行（`raft.go`）。无缓冲 `applyc` 提供的是**任务交接的背压**，不是“apply 完成后才返回 Ready”。

### applyAll Order

`EtcdServer.applyAll` 的真实顺序尤其重要（`server/etcdserver/server.go`）：

```go
func (s *EtcdServer) applyAll(ep *etcdProgress, apply *toApply) {
	s.applySnapshot(ep, apply)
	s.applyEntries(ep, apply)
	backend.VerifyBackendConsistency(s.Backend(), s.Logger(), true, schema.AllBuckets...)

	proposalsApplied.Set(float64(ep.appliedi))
	s.applyWait.Trigger(ep.appliedi)

	// wait for the raft routine to finish the disk writes before triggering a
	// snapshot. or applied index might be greater than the last index in raft
	// storage, since the raft routine might be slower than toApply routine.
	<-apply.notifyc

	s.snapshotIfNeededAndCompactRaftLog(ep)
	select {
	// snapshot requested via send()
	case m := <-s.r.msgSnapC:
		merged := s.createMergedSnapshotMessage(m, ep.appliedt, ep.appliedi, ep.confState)
		s.sendMergedSnap(merged)
	default:
	}
}
```

这意味着：

- 非空 snapshot 路径会先等待 `notifyc`，确认快照与 WAL snapshot record 已持久化，再切换 backend；随后才执行 entries；
- 普通 entry 路径不等待本地 WAL，`applyEntries` 按 entry 顺序执行；
- 每批 apply 后校验 backend 的 write view 与 read view；
- applied index 先推进，线性读才可能被唤醒；
- 普通 entry 路径中，本地 WAL 的 `notifyc` 是在 apply 与 applyWait 之后才等待；非空 snapshot 路径已在 `applySnapshot` 内先消费该屏障；
- 等待持久化的主要目的，是保证创建 snapshot / 压缩 Raft log 时，applied index 不会超过 Raft storage 中已有的日志。

`applyEntries` 不允许日志跳跃：若首条待 apply entry 的 index **大于** `applied + 1` 就直接 panic；若小于等于 `applied + 1`，则切掉已经应用的重复前缀，只执行剩余 entries（`server/etcdserver/server.go`）。

### Backend Consistency Check

`VerifyBackendConsistency` 比较 backend 的 BatchTx 与 ReadTx 视图，不一致会触发 verify panic。它跳过被标记为 safe-range 的 bucket，因此传入 `AllBuckets` 并不等于逐项扫描所有大桶（`server/storage/backend/verify.go`、`server/etcdserver/server.go`）。

这是一道内部损坏防线，不是 MVCC 语义校验：它不会验证“某个 revision 是否合理”，也不会自动修复数据。

## State Machine Apply

当前基线的 apply 代码位于独立 `server/etcdserver/apply` 包。`apply.Apply` 先解析 `InternalRaftRequest`，再决定是否需要结果、是否需要执行；`UberApplier` 负责把请求分派给具体状态机操作。整个分派链的构造顺序是 Backend → Quota → Auth（内层到外层），Alarm 存在时再在最外层包 Capped / Corrupt，因此 **Corrupt 最外层、Backend 最内层**（`server/etcdserver/apply/uber_applier.go`）。

| 层 | 通用检查 / 具体操作 |
| :--- | :--- |
| `CorruptApplier` | CORRUPT 时短路所有操作 |
| `CappedApplier` | NOSPACE 时拒绝 Put、正成本 Txn、LeaseGrant |
| `AuthApplier` | 认证信息与权限检查 |
| `QuotaApplier` | 写前预算检查，并可能在后置检查返回 `ErrNoSpace` |
| `BackendApplier` | 调用 MVCC / lease / auth 等具体状态机 |

### Two-Phase Apply: Check Then Execute

`UberApplier.Apply` 分两阶段走完整条装饰器链，源码注释明确写了这个设计意图：

1. **Apply 阶段**：请求逐层往下传递（Corrupt → Capped → Auth → Quota → Backend），每层执行通用检查（认证、权限、配额、损坏）。这是装饰器模式的 `Apply(r, shouldApplyV3, dispatch)` 方法。
2. **Dispatch 阶段**：请求被 unpack 成具体操作（Put / DeleteRange / Txn / LeaseRevoke 等），然后逐层调用对应的具体方法（CorruptApplier.Put → CappedApplier.Put → ... → BackendApplier.Put）。这是 `dispatch(r, shouldApplyV3)` 方法内部用 switch 把请求类型映射到方法调用。

两阶段分开的好处是：第一阶段做**跨请求的通用检查**（比如 Auth 的管理员权限、Txn 的递归权限扫描），第二阶段做**单操作的业务语义**。每层装饰器可以只重写 Apply 或只重写 Put，另一阶段自动透传。

### CorruptApplier: Silent Rejection of All Operations

CorruptApplier 是最短的装饰器——**所有方法都直接返回 ErrCorrupt，绝不调用下层**。它的作用不是"拒绝某个操作"，而是**在数据损坏的集群上短路整条 apply 链**：一旦 CORRUPT Alarm 存在，Auth、Quota、Backend 都不会被执行。这样不需要在每层加 `if corrupt { return ErrCorrupt }` 的判断，优雅且不会在损坏状态下继续写 backend。

创建 Capped / Corrupt 的时机是 Alarm apply 本身：`Alarm(ar)` 在 activate/deactivate 后调 `restoreAlarms()`，它会根据 AlarmStore 里的当前状态动态增减装饰器层。这是 etcd 少数能在 apply 中途修改自身行为的路径（`server/etcdserver/apply/corrupt.go`、`server/etcdserver/apply/uber_applier.go`）。

### CappedApplier: Only Block Write-Increasing Operations

CappedApplier 比 CorruptApplier 更精细——它只拦截**会增加后端数据**的操作：

| 操作 | 行为 | 原因 |
| :--- | :--- | :--- |
| `Put` | 直接返回 `ErrNoSpace` | 新增 key |
| `LeaseGrant` | 直接返回 `ErrNoSpace` | 新 lease 可能 attach key |
| `Txn` | 先算 `q.Cost(r)`，> 0 才拒绝 | 事务里的 Put 增加后端，Range 不增加 |
| `DeleteRange` / `LeaseRevoke` / `Compaction` | **自动透传**（没重写方法） | 减少或不影响后端大小 |

这意味着 NOSPACE 集群**仍然可以删除 key、撤销 lease、执行 compaction、做 Range 查询**——这些操作有助于恢复空间配额，不是应该拒绝的"坏操作"。

### AuthApplier: Raft Entry Holds Credentials

AuthApplier 最容易被忽略的设计是**从 Raft entry 的 Header 里取 Username / AuthRevision**，而不是依赖 gRPC 连接上的认证上下文：

```go
aa.authInfo.Username = r.Header.Username
aa.authInfo.Revision = r.Header.AuthRevision
```

这是必要的——apply 可能在 leader 或任何 follower 上执行，必须靠 Raft log 里的 header 来恢复原始请求者身份。gRPC 层的认证只是第一层，直接构造 InternalRaftRequest 注入 WAL 能绕过它。

另一个关键设计是 **Apply 阶段加 `sync.Mutex`**：注释写得很清楚，`mu serializes Apply so that user isn't corrupted and so that serialized requests don't leak data from TOCTOU errors`。TOCTOU 是 "time-of-check to time-of-use"——如果认证检查和实际执行之间没有锁，并发请求可能导致权限检查时是 OK 的、执行时权限已变更（AuthDisable 或 RoleRevoke）。

Txn 的权限检查是**递归的**：先检查所有 Compare 的 key 是否有 Range 权限，然后分别扫描 Success 和 Failure 分支里的每个 RequestOp，遇到嵌套 Txn 就递归调 `checkTxnPermission`。任何一步权限不足都会拒绝整个事务。

LeaseRevoke 的授权也很特别——它不检查 DeleteRange 权限，而是**遍历 lease 下挂的所有 key，检查调用者对每个 key 是否有 Put 权限**（或已过期）。逻辑是："你能 put 这些 key，就能 revoke 它们"。

### v2 WAL Compatibility and Silent Drop

`apply.Apply` 在反序列化 InternalRaftRequest 失败时，会 fallback 尝试 legacy v2 Request：

- **metadata 请求**（`IsMetadataRequest()` 为 true）：静默丢弃，打一行 Info 日志。3.7.4 已移除 v2 HTTP 数据面，成员属性在启动前重新发布，集群版本由新成员维护。
- **非 metadata v2 请求**：直接 panic。这不是"老版本兼容"，而是 WAL 损坏的明确信号。
- **完全无法反序列化**：panic。任何不是预期两种形状的数据都是 WAL 损坏，不能静默丢弃。

“数据面移除”不等于“所有 v2store 代码消失”：`server/etcdserver/api/v2store` 仍保留，snapshot 兼容路径还会构造 v2 store 导出成员元数据。保留这些包不代表 `/v2/keys` 或长轮询 watch 仍在运行。

`applyEntryNormal` 在 `apply.Apply` 返回后按 request ID 触发 waiter。普通结果，以及已经存在 NOSPACE Alarm 时的结果，都在当前 apply goroutine 同步 Trigger；只有 `ErrNoSpace` 且尚无 NOSPACE Alarm 时才转入后台分支：先调用 `raftRequest(Alarm)`，待其返回后再 Trigger 原 waiter。因此这一分支的 waiter 唤醒只表示 Alarm 调用已经返回，不单独证明该 Alarm 调用成功，也不证明所有 follower 都已 apply。空 data 是 leader 在当前 term 确认时生成的 noop entry，用于推进 first-commit-in-term 与 lessor promotion，不修改用户键空间（`server/etcdserver/server.go`）。

### Quota Can Return an Error After Applying

`quotaApplierV3.Put` 的顺序是：

```go
func (a *quotaApplierV3) Put(p *pb.PutRequest) (*pb.PutResponse, *traceutil.Trace, error) {
	ok := a.q.Available(p)
	resp, trace, err := a.applierV3.Put(p)
	if err == nil && !ok {
		err = errors.ErrNoSpace
	}
	return resp, trace, err
}
```

也就是说，**导致后端超过配额的那次 Put 可能已经写入，但调用者收到 `ErrNoSpace`**。若此前没有 NOSPACE Alarm，`applyEntryNormal` 会在后台 goroutine 中先执行 Alarm 的 `raftRequest`，待其返回后再 `Trigger` 原 waiter；已有 NOSPACE Alarm 等分支则同步 Trigger。后台调用成功时，本地已 apply 该 Alarm entry，但其他成员未必已经 apply；调用失败时，原 Put 仍返回 `ErrNoSpace`，Alarm 是否提交需另行确认。成员进入 capped 状态的边界仍是 Alarm entry 在各成员 apply 完成（`server/etcdserver/apply/quota.go`、`server/etcdserver/server.go`、`server/etcdserver/apply/uber_applier.go`）。

这与“超时后写入不确定”一样，都是 etcd 错误语义中必须显式处理的边界。

## Alarm: The Cross-Layer Brake

Alarm 机制是 etcd 少数能**修改 apply 层自身行为**的路径。`restoreAlarms()` 把 CappedApplier / CorruptApplier 包到 base applier 外，但两者拦截范围不同：NOSPACE 只拒绝 Put、cost 大于 0 的 Txn 与 LeaseGrant；CORRUPT 对数据读写方法返回 `ErrCorrupt`。它不是"一个计数器"，而是按 Alarm 类型热插拔的断路开关。

`server/etcdserver/apply/capped.go` 的拒绝范围可以直接由方法覆盖看出来：

```go
func (a *applierV3Capped) Put(_ *pb.PutRequest) (*pb.PutResponse, *traceutil.Trace, error) {
	return nil, nil, errors.ErrNoSpace
}

func (a *applierV3Capped) Txn(r *pb.TxnRequest, skipRangeExecution bool) (*pb.TxnResponse, *traceutil.Trace, error) {
	if a.q.Cost(r) > 0 {
		return nil, nil, errors.ErrNoSpace
	}
	return a.applierV3.Txn(r, skipRangeExecution)
}

func (a *applierV3Capped) LeaseGrant(_ *pb.LeaseGrantRequest) (*pb.LeaseGrantResponse, error) {
	return nil, errors.ErrNoSpace
}
```

### Two Activation Paths, One Raft Destination

Alarm 触发有两个独立位置，但**都走 Raft apply 才最终生效**，不存在本地直接 Activate 的旁路：

| 触发位置 | 时机 | Put 是否已提交 | 典型源码 |
| :--- | :--- | :--- | :--- |
| **gRPC 层 quotaKVServer.check()** | Put 到达 gRPC 时，BackendQuota.Available 检查 | **否**——check 返回 false 直接拒绝，Raft 都没提 | `server/etcdserver/api/v3rpc/quota.go` |
| **apply 层 quotaApplierV3.Put** | Put 过了 Raft、Auth、Quota 检查，真正写入 backend buffer 后 | **可能是**——ok=false 时才把 err 改成 ErrNoSpace | `server/etcdserver/apply/quota.go` |

两层检查都调 `BackendQuota.Available(req)`，内部是 `be.Size() + cost(req) < maxBackendBytes`。那为什么两层都要？因为 gRPC check 用的是 check 时刻的 backend Size，并发 apply 可能让 Size 在 check 和 apply 之间突破阈值——**apply 层的 quota 是真正的边界**。

两种路径触发 Alarm 后都不会"直接调 alarmStore.Activate"：

- gRPC quota → `EtcdServer.Alarm(ctx, AlarmRequest{ACTIVATE, NOSPACE})` → `raftRequestOnce` 提 Raft
- apply quota → `s.GoAttach` goroutine → `raftRequest(AlarmRequest{ACTIVATE, NOSPACE})`，然后 Trigger waiter

apply 层 detect NoSpace 时额外有一个守护条件：如果 alarm 已存在（`len(s.alarmStore.Get(NOSPACE)) > 0`），直接 Trigger 不再发新的 Raft Alarm request。这避免了每次超配额都重复提 Alarm entry。

### CORRUPT Alarm: A Different Trigger Path

CORRUPT 的触发不在 quota 层，而在 `server/etcdserver/corrupt.go` 的 corruption checker：`HashKV` / `HashByRev` 的集群级哈希比对发现数据不一致时，调用 `triggerCorruptAlarm(memberID)`，再由 `GoAttach` goroutine 提交 `raftRequest`。

`VerifyBackendConsistency` 不是 Alarm 触发路径。它由 `ETCD_VERIFY=all` 或 `ETCD_VERIFY=assert` 启用，失败时直接 panic，用于调试 backend 读缓冲与写缓冲的一致性。

CORRUPT Alarm apply 后会热插 CorruptApplier；它对 Put、Range、DeleteRange、Txn、Compaction、LeaseGrant、LeaseRevoke 返回 `ErrCorrupt`，但不等同于 NOSPACE 的“保留释放空间操作”。**CORRUPT 表示数据损坏，NOSPACE 表示容量超限**，前者通常需要定位损坏成员并用 snapshot 恢复。

### Alarm Apply: The Decisive Step

AlarmRequest 作为 Raft entry 被 apply 时，执行链是 `UberApplier.dispatch` 匹配 `r.Alarm != nil` → `UberApplier.Alarm(ar)`：

```go
func (a *uberApplier) Alarm(ar *pb.AlarmRequest) (*pb.AlarmResponse, error) {
	resp, err := a.applyV3.Alarm(ar)

	if ar.Action == pb.AlarmRequest_ACTIVATE ||
		ar.Action == pb.AlarmRequest_DEACTIVATE {
		a.restoreAlarms()
	}
	return resp, err
}
```

`a.applyV3.Alarm(ar)` 最终落到 `server/etcdserver/apply/backend.go` 的 Alarm 处理：ACTIVATE 调 `alarmStore.Activate(memberID, alarmType)`，DEACTIVATE 调 `alarmStore.Deactivate(memberID, alarmType)`。Activate 内部用 `sync.Mutex` 保护，把 AlarmMember 写入 backend 的 Alarm bucket，同时加到内存 map。随后 `restoreAlarms()` 从 base applier 重新构造装饰器链，并按当前 Alarm 集合包上 Capped / Corrupt。

### AlarmStore: In-Memory Map + Persistent Bucket

AlarmStore 的结构非常简单：

```go
type AlarmStore struct {
	lg    *zap.Logger
	mu    sync.Mutex
	types map[pb.AlarmType]alarmSet

	be schema.AlarmBackend
}
```

**所有 Alarm 类型都持久化到 backend 的 Alarm bucket**——NOSPACE 和 CORRUPT 都一样。`AlarmMember` protobuf 同时用作 key 和 value（`MemberID` + `AlarmType` 唯一确定一条）。

Alarm 是**集群级状态**：follower 也会 apply 同一条 Alarm entry，各自更新 backend 与内存 map，再各自调用 `restoreAlarms()`。因此 `alarm disarm` 只需提交正常的 Raft AlarmRequest，同步后各成员都会解除对应装饰器，不要求运维逐节点手工执行。

### Ordering Boundary, Not a Time Window

Raft 保证的是**按 log index 顺序 apply**，不是“Alarm 提案发出后，所有实时到达的写都被拒绝”。正确边界如下：

1. gRPC quota precheck 失败时，**当前这个请求**不会进入 Raft；但其他已经提交的 Put 仍可能排在 Alarm entry 之前并正常 apply。
2. apply quota 发现超限时，触发错误的 Put 已经执行；Alarm 是随后异步提出的新 entry。在 Alarm entry 提交并 apply 之前，其他写仍可能通过。
3. 同一个 committed 批次可以同时包含 Put 和其后的 Alarm。批次只是 etcd 一次交给 apply 的 entry 集合，不构成事务边界。
4. Alarm entry 自身 apply 完成后，`restoreAlarms()` 立即替换装饰器链；**同批次中 index 更大的 Put** 才会被 CappedApplier 拒绝，排在它前面的 Put 不受影响。
5. NOSPACE 也不是“整个集群只读”。CappedApplier 只拒绝 Put、cost 大于 0 的 Txn 与 LeaseGrant；DeleteRange、LeaseRevoke、compaction 和零成本 Txn 仍可执行。

因此排障时应区分三个时刻：请求被本地 precheck 拒绝、某次写在 apply 后置检查返回 `ErrNoSpace`、Alarm entry 在集群内 apply 完成。只有第三者建立稳定的后续写入边界。

### Bootstrap: Restore Alarms Before Apply

启动时先打开 backend 并恢复 AlarmStore，再构造 UberApplier；`restoreAlarms()` 会创建 Alarm bucket、读取已持久化的 AlarmMember 到内存 map，并确保 bucket 创建被提交。UberApplier 构造时还会基于恢复后的状态再调用一次 `restoreAlarms()`，热插拔 Capped / Corrupt 装饰器。所以节点在 NOSPACE 状态下崩溃后，重启仍会保持 capped，而不是自动接受新写入。

### Restore vs ForceNewCluster

`ForceNewCluster` 路径会把 HardState.Commit 提升到 `max(WAL Commit, consistentIndex)` 并丢弃未提交尾部，但**不会清除 Alarm bucket 内容**。如果节点之前处于 NOSPACE 状态，用 ForceNewCluster 启动后 AlarmStore 仍会恢复 NOSPACE Alarm，UberApplier 仍会包 CappedApplier。要解除必须显式执行 AlarmRequest{DEACTIVATE}。

### Alarm.GET: A Non-Guaranteed Read

AlarmRequest.GET 是特殊的——它不 modify 状态，只读 AlarmStore.Get()。但它仍然走 Raft apply 路径，所以是线性一致的（所有成员对当前 Alarm 集合的视图一致）。这和直接读本地 alarmStore 不同——后者可能在 follower 上落后。

### Summary of All Alarm Entry Points

| 类型 | 触发者 | 入口 | 效果 |
| :--- | :--- | :--- | :--- |
| NOSPACE | gRPC quota | quotaKVServer.check() → EtcdServer.Alarm → raftRequestOnce | Put 未提交，客户端直接收到 ErrNoSpace |
| NOSPACE | apply quota | quotaApplierV3 后置 check → server.go applyEntryNormal → GoAttach → raftRequest | Put 可能已写入 backend buffer |
| CORRUPT | HashKV / HashByRev | `server/etcdserver/corrupt.go` triggerCorruptAlarm → GoAttach → raftRequest | 通常意味着节点需要恢复 |
| DEACTIVATE | 运维 | etcdctl alarm disarm → EtcdServer.Alarm → raftRequestOnce | restoreAlarms 拆掉装饰器 |
| GET | 运维 | etcdctl alarm list → EtcdServer.Alarm → raftRequestOnce | 线性一致读取 |



## MVCC Commit Boundary

### Revision Allocation

MVCC 写事务在 apply 阶段创建：

```go
	tw := &storeTxnWrite{
		storeTxnCommon: storeTxnCommon{s, tx, 0, 0, trace},
		tx:             tx,
		beginRev:       s.currentRev,
		changes:        make([]*mvccpb.KeyValue, 0, 4),
	}
```

`put` 为本次事务内的变更分配 revision：

```go
	rev := tw.beginRev + 1
	c := rev
	oldLease := lease.NoLease

	// if the key exists before, use its previous created and
	// get its previous leaseID
	_, created, ver, err := tw.s.kvindex.Get(key, rev)
	if err == nil {
		c = created.Main
		oldLease = tw.s.le.GetLease(lease.LeaseItem{Key: string(key)})
		tw.trace.Step("get key's previous created_revision and leaseID")
	}
	ibytes := NewRevBytes()
	idxRev := Revision{Main: rev, Sub: int64(len(tw.changes))}
	ibytes = RevToBytes(idxRev, ibytes)
```

因此 revision 不是 API 层生成的，也不是 Raft index 的别名。一个事务中的所有变更共享 main，用 sub 保持确定性顺序（`server/storage/mvcc/kvstore_txn.go`）。

[treeIndex](/docs/CS/Framework/etcd/treeIndex.md) 保存的是用户 key 对应的 revision 代际信息，不是“指向磁盘 value 的指针”。真正 value 以序列化 `mvccpb.KeyValue` 存在 backend 的 `key` bucket 中，backend key 是 revision 编码。

### Memory Index, Buffer and bbolt

一次 put 依次完成：

1. 查询旧 key，保留 `CreateRevision`，递增 `Version`，处理 lease attach / detach；
2. 将 revision key 与 `KeyValue` value 写入 `UnsafeSeqPut`；
3. 更新 treeIndex；
4. 把变更追加到 `changes`；
5. 事务 `End` 时，若存在变更则递增 `currentRev`，随后解锁 backend batch transaction。

`UnsafeSeqPut` 同时更新 backend 写缓冲。BatchTx 解锁时，先把缓冲写回 ReadTx 的读缓冲；只有 pending 达到 batch limit 或存在 delete 时才立即 commit bbolt（`server/storage/backend/batch_tx.go`）。

这就是为什么“Put 成功”不要求每次调用都产生一次独立的 bbolt fsync：读路径会同时查看 bbolt 与读缓冲，逻辑可见性由 MVCC 锁与 revision 保证，磁盘持久化则按批次推进。

> [!IMPORTANT]
> delete 没有等价的缓冲读取语义，所以只要存在待提交删除，就必须立即 commit；否则下一条请求可能从 bbolt 读到旧数据，破坏 linearizability。源码在 `batch_tx.go` 明确解释了这一点。

### Watch Notify Before Txn End

watchable store 的 `End` 顺序是：

```go
tw.s.mu.Lock()
tw.s.notify(rev, evs)
tw.TxnWrite.End()
tw.s.mu.Unlock()
```

`notify` 先于底层事务结束，但整个过程持有 watchable store 锁，确保异步事件发送检查 `currentRev` 时不会观察到“半完成”的 revision（`server/storage/mvcc/watchable_store_txn.go`）。这不是事件先于数据可见的漏洞，而是一组经过锁约束的发布动作。

## Transaction Atomicity

写 Txn 在 apply 状态机中执行，入口是 `server/etcdserver/txn/txn.go`：

1. 创建 read view；
2. 在 read view 上计算 compare path，并检查所选分支的请求；
3. 写事务结束 read view，创建 `kv.Write`；
4. 在同一 write transaction 中执行 Success 或 Failure 分支；
5. 所有变更共享 `beginRev + 1`，结束后统一 `currentRev++`。

写 apply 是串行的，因此 compare 与写入之间不会插入另一个已提交写事务。事务中的 Range 也能看到本事务此前的写入，因为 `storeTxnWrite.Range` 会在已有 changes 时使用 `beginRev + 1`（`server/storage/mvcc/kvstore_txn.go`）。

若写事务执行中发生错误，etcd 选择 panic，而不是返回“部分成功”：

- 部分写入可能已经进入 backend buffer；
- 静默忽略会破坏事务原子性；
- 不同成员若不对称 apply，会产生持久分歧。

这就是 `txn.go` 的 `lg.Panic("unexpected error during txn with writes")`。对 etcd 而言，**确定性状态机的崩溃比带着未知部分结果继续服务更安全**。

## Read Path

### Serializable vs Linearizable

`Range` 在 3.7 的入口是 `server/etcdserver/v3_server.go`：

- `Serializable=false`：先调用 `s.read.LinearizableReadNotify(ctx)`，再读本地 MVCC；
- `Serializable=true`：跳过 ReadIndex，直接读本地 MVCC；
- 只读 Txn 使用同样规则（`v3_server.go`）。

线性读不是“从 leader 读 value”，而是先确认一个 committed index，再等本地 applied index 追上，最后读本地状态机。串行读可能落后，但不会返回未提交数据。

### ReadIndex Batching

当前基线的线性读实现位于 `server/etcdserver/read/read.go`：

- `LinearizableReadNotify` 保存当前 notifier，并尽可能向 `waitC` 发信号；
- `LinearizableReadLoop` 替换 notifier，让一批并发读共享同一次 ReadIndex；
- `requestCurrentIndex` 发送带 8 字节 request ID 的 ReadIndex；
- 收到 `ReadState` 后忽略过期 request ID；
- 若 applied index 不足，等待 `ApplyWait(confirmedIndex)`；
- 最后一次性唤醒本轮 notifier 中的所有读。

对应源码：`server/etcdserver/read/read.go`。

3.7 还包含两个重试来源：**first commit in current term** 会重发 ReadIndex；`readIndexRetryTime` 到点也会重发。`requestIDs` 用 map 保存本轮所有已发送 ID，避免把旧响应当作当前结果。leader 变更或最终超时会通过 notifier 返回错误，不只是简单“交给客户端重试”。

### RangeStream

3.7 新增 `RangeStream`。默认仍是线性读，但流式响应有一个关键约束：若客户端没有显式指定 revision，第一次 Range 得到 `headerRev` 后，后续 chunk 会固定在该 revision（`server/etcdserver/v3_server.go`）。

```go
	count := int64(0)
	var headerRev int64
	for {
		resp, _, err := txn.Range(ctx, s.Logger(), s.KV(), r, false)
		if err != nil {
			return err
		}
		if headerRev == 0 {
			headerRev = resp.Header.Revision
			if r.Revision == 0 {
				r.Revision = headerRev
			}
		}
		count += int64(len(resp.Kvs))

		var nextKey []byte
		if resp.More {
			nextKey = append(bytes.Clone(resp.Kvs[len(resp.Kvs)-1].Key), '\x00')
		}
		out := &pb.RangeResponse{Kvs: resp.Kvs}
		done := !resp.More || count == totalLimit
		if done {
			out.Header = &pb.ResponseHeader{Revision: headerRev}
			out.More = resp.More
			out.Count = count
			if resp.More {
				remaining, cerr := txn.Count(ctx, s.Logger(), s.KV(), nextKey, r.RangeEnd, r.Revision)
				if cerr != nil {
					return cerr
				}
				out.Count += remaining
			}
		}
```

因此，流开始后提交的新写不会出现在后续 chunk 中。非最终 chunk 只携带 `Kvs`；稳定的 `Header.Revision`、累计 `Count` 与 `More` 只在最终 chunk 填充。`CountOnly` 则走一次 Range 并直接返回单个响应。普通流首批 chunk limit 为 10，之后根据前一批响应大小与 `MaxRequestBytes` 动态调整。它解决的是“大 Range 分批发送时快照漂移”，不是把 Range 变成 Watch。

## Watch Path

Watch 复用同一条 MVCC apply 链，不额外提出一条 Raft 写日志。写事务结束时，变更被转换为事件，`notify` 将事件投递给匹配的 synced watcher。

watch 的可靠性来自三类状态：

| 状态 | 含义 | 处理方式 |
| :--- | :--- | :--- |
| synced | 已追上当前 revision，等待新事件 | apply 时直接投递 |
| unsynced | 落后于当前 revision，需要历史回放 | 后台按 revision 范围扫描 backend |
| victim | 投递 channel 阻塞，事件暂时积压 | 保留批次并异步重试，不直接丢弃 |

历史回放由 `syncWatchersLoop` 驱动，默认每 100ms 检查一次；victim 重试由 `syncVictimsLoop` 驱动（`server/storage/mvcc/watchable_store.go`）。历史事件按 backend revision key 的范围扫描，再按 watcher 的 key / range 过滤；这一步依赖 revision 的有序物理布局，而不是用户前缀查询。

若 watcher 的起始 revision 已被 compaction 删除，watch 会被取消。正常事件响应通过 `CompactRevision` 指出可用的压缩水位；创建时直接给出负 `StartRevision` 的请求则在 `CancelReason` 中返回 `ErrCompacted`（`server/etcdserver/api/v3rpc/watch.go`）。客户端必须重新 List / Range 获取新快照，再从新 revision 开始 Watch，不能继续从旧游标盲重试。详见 [watch](/docs/CS/Framework/etcd/watch.md)。

## Lease Expiration Is Also a Write

lease 到期不是本地定时器直接从 backend 删除 key，而是一条需要共识的写路径：

1. lessor 每 500ms 扫描过期 lease，仅 primary 把待撤销批次发送到 `expiredC`；
2. server 再次确认 leadership，以容量 16 的 channel 限制并发撤销；
3. 每个 `LeaseRevoke` 封装为 `InternalRaftRequest`，走 waiter + Propose + apply；
4. apply 分派到 `Lessor.Revoke`，在一个 MVCC 写事务中排序 key 并逐项 `DeleteRange`；
5. 删除 lease 元数据并结束事务，生成 DELETE watch 事件。

源码落点：`server/lease/lessor.go`、`server/etcdserver/server.go`、`server/etcdserver/apply/backend.go`。3.7 的 `LeaseCheckpoint` 与 `LeaseCheckpointPersist` 默认均为 false；启用 `LeaseCheckpoint` 后，checkpoint 同样通过 Raft 传播 remaining TTL，但 checkpoint 本身不删除 key，也不增加 MVCC revision。

这解释了一个看似矛盾的现象：TTL 已过后才提交的 Put 仍可能成功，但随后被撤销；同一 key 上，普通 Put 与 LeaseRevoke 的最终顺序由 Raft log 顺序决定，而不是客户端调用时间。

## Persistence and Recovery

### WAL and Backend Are Different Stores

| 存储 | 保存内容 | 恢复时回答的问题 |
| :--- | :--- | : |
| WAL | metadata、Raft entries、HardState、snapshot record | 集群身份、term、commit、日志从哪里续接 |
| Raft snapshot | ConfState、applied index / term、状态机快照载荷 | 从哪里截断旧日志并恢复状态机 |
| backend `snap/db` | 已物化 KV、lease、auth、member、meta 等 | 本地状态机实际恢复到哪里 |
| consistent index | backend meta bucket 中已提交事务对应的 Raft index | 哪些 WAL entry 不需要再次 apply |

WAL `Save` 并不是每次调用都无条件 fsync：只有 `raft.MustSync` 或 segment cut 等路径触发同步；`UnsafeNoFsync` 还会跳过 fdatasync（`server/storage/wal/wal.go`）。因此“调用 Save 返回”与“这一段数据已经克服所有断电窗口”不能简单画等号。

### Snapshot Barrier

本地落盘 snapshot（`toDisk`）的持久化顺序有严格约束（`server/etcdserver/server.go`）：

1. 先 `KV().Commit()`，把 consistent index 等元数据提交到 backend；
2. 创建 Raft snapshot；
3. `SaveSnap` 通过 `WriteAndSyncFile` 写入并 fsync 快照文件；该路径本身不 fsync snap 目录。目录 fsync 属于接收 leader DB snapshot 的 `SaveDBFrom` 路径；
4. 将 snapshot record 写入 WAL；
5. 释放 WAL 中可删除的旧日志。

`toDisk=false` 的内存 snapshot 只创建 Raft snapshot，不执行上述 backend Commit、SaveSnap、WAL record 与 Release。落盘路径保证 backend 的 `consistent_index >= snapshot.index`。接收 leader 的 DB snapshot 时，还必须先把临时文件 fsync、rename 并 fsync 目录，再处理对应 Raft 消息；这与本地 `.snap` 文件的保存路径不同（`server/etcdserver/api/snap/snapshotter.go`、`server/etcdserver/api/snap/db.go`）。

### Consistent Index

apply 前，server 设置 `ConsistentApplyingIndex`。backend 真正 commit 前，hook 调用 `UnsafeSave`，把 consistent index 与 term 写入 meta bucket（`server/etcdserver/server.go`、`server/storage/hooks.go`、`server/storage/schema/cindex.go`）。

这里必须区分：

- 内存 consistent index 已前进；
- 该 index 已随 bbolt 事务持久化。

只有后者能在重启时用于跳过已物化的 WAL entry。未提交的 bbolt 事务丢失 consistent index 后，相关 WAL entry 会重新 apply。

### Bootstrap Choice

启动顺序不能简化成“先读 WAL，再选 backend”（`server/etcdserver/bootstrap.go`）：

1. `bootstrapBackend` 先打开现有 backend，恢复其 consistent index；
2. `recoverSnapshot` 读取 WAL 中的 snapshot records，并构造供 Raft 使用的 snapshot 元数据；
3. `RecoverSnapshotBackend` 比较 snapshot index 与 backend consistent index：前者小于等于后者时保留现有 backend，更大时关闭旧 backend并打开 `.snap.db`；
4. backend 选择完成后，`bootstrapWALFromSnapshot` 才打开 WAL 并 `ReadAll`；
5. apply 时仅对 index 大于 consistent index 的 entry 执行 v3 状态机，避免重复物化。

`ForceNewCluster` 是例外：它会把 HardState.Commit 提升到 `max(WAL Commit, consistentIndex)`，丢弃未提交尾部，并强制提交配置变更 entries（`server/etcdserver/bootstrap.go`）。

MVCC restore 则从 backend 重建 treeIndex、恢复 lease 关联，并用 finished / scheduled compact revision 修正 `currentRev`，防止最新 revision 是 tombstone 且已被压缩时出现 revision 回退（`server/storage/mvcc/kvstore.go`）。

## Compaction and Recovery

Compaction 请求本身经 Raft 提交，apply 调用 `store.Compact`。它分为逻辑水位与物理回收两个阶段。

### Logical Waterline

`updateCompactRev` 在 `revMu` 下：

1. 拒绝小于等于 `compactMainRev` 的请求；
2. 拒绝大于 `currentRev` 的 future revision；
3. 更新内存 `compactMainRev`；
4. 将 scheduled compact revision 写入 backend；
5. `ForceCommit`，确保“准备压缩到哪”先持久化。

从这一刻起，低于水位的读会得到 `ErrCompacted`，但物理删除可能仍在后台进行（`server/storage/mvcc/kvstore.go`）。

### Physical Reclamation

FIFO 中的 compaction job 先压缩 treeIndex 的 keyIndex，再分批扫描 backend revision key，删除不在 keep set 中的历史。每批结束按需 `ForceCommit` 并让出调度；最后写入 finished compact revision（`server/storage/mvcc/kvstore_compaction.go`）。

scheduled 与 finished 是一对恢复锚点，但**存在性也必须一致**：

- 两个值都存在且 `scheduled == finished`：上次 compaction 已完成；
- 两个值都存在且 `scheduled > finished`：上次 compaction 未完成，重启后继续；
- 只有一个值存在：同样视为未完成；
- 扫描不到更高 revision 时，用 finished / scheduled 水位防止 `currentRev` 回退。

`checkPrevCompactionCompleted` 同时比较值和 `found` 标志；restore 则在 `scheduledCompact > compactMainRev` 时重新调度压缩（`server/storage/mvcc/kvstore.go`）。

3.7 的 `CompactionRequest.Physical` 还允许调用者等待物理阶段完成；完成后 server 会 `ForceCommit`，避免 finished compaction 在崩溃后回退并重复执行（`server/etcdserver/v3_server.go`）。

Compaction 删除的是历史版本，不等于 defrag 立即缩小数据库文件。完整操作对比见 [compact](/docs/CS/Framework/etcd/compact.md)。

## Failure Matrix

| 故障 / 观察 | 实际语义 | 判断与处置 |
| :--- | :--- | :--- |
| 客户端 Put 超时 | 可能未提交，也可能已提交但响应丢失 | 用 revision / compare Txn 读回确认，避免盲目非幂等重试 |
| commit 领先 apply | 日志已共识，状态机尚未物化 | 看 apply lag、慢盘与昂贵 apply；积压超过 5000 会拒绝新提案 |
| leader 变更 | proposal 可能被丢弃，ReadIndex 会重发或报错 | 区分“提案前失败”与“提交后未知” |
| Put 返回 NOSPACE | 触发配额的写可能已经 apply；NOSPACE Alarm 本身也要经 Raft | 检查实际键值，确认各 member 已 apply alarm，disarm 后再恢复写入 |
| 本地 WAL 慢 | apply 与副本发送形成背压 | `notifyc` 是 snapshot 前置屏障，不是每次 apply 的前置条件 |
| watch channel 满 | watcher 转 victim，事件保留重试 | 不要假设 server 丢事件；检查客户端消费与 compaction |
| watch 收到 compacted | 起始 revision 已不可回放 | 重新 Range / List，再从新 revision Watch |
| WAL 已提交、backend 未提交 | consistent index 不会越过未持久化事务 | 重启后重放相应 WAL entry |
| compaction 中崩溃 | scheduled / finished 描述中断位置 | 重启后继续压缩，并用 scheduled 防止 revision 回退 |
| backend 索引查不到 revision | 内存索引与物化数据不一致 | server Fatal；这是损坏，不是普通 miss |
| apply 写 Txn 出错 | 可能已有部分变更进入执行 | panic，避免成员间非对称状态 |

更完整的指标、告警与处置见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md) 与 [monitoring](/docs/CS/Framework/etcd/monitoring.md)。

## 3.7 Counterintuitive Points

1. **revision 在 apply 才分配。** API 层只负责构造请求，Raft 只负责对 entry 排序。
2. **committed 与 applied 是两个水位。** 线性读等待 applied，不是等待 commit。
3. **`applyAll` 先 apply、先 trigger applyWait，再等待 WAL `notifyc`。** 该等待主要用于 snapshot 与 Raft log compaction 安全。
4. **`Ready` 不是“全部处理完”的批。** 它包含可并行推进的消息、持久化与 apply 工作。
5. **请求超时不会取消已提交写入。** waiter 消失只意味着结果不再需要返回。
6. **NOSPACE 的那一次 Put 可能已写入。** quota applier 先 apply，再根据入口预算结果返回错误；Alarm 经共识 apply 后才开始拒绝后续写入。
7. **一个 Txn 只递增一次 main revision。** 多 key 变化靠 sub 排序。
8. **Put 不必每次立即提交 bbolt。** 读缓冲保证可见性；delete 则必须立即提交。
9. **watch notify 早于底层 Txn End。** watchable store 锁约束了发布顺序。
10. **lease 到期删除也是 Raft 写。** TTL 与 Put 的最终顺序由日志决定。
11. **Compaction 的逻辑水位先于物理删除。** scheduled revision 还要先持久化。
12. **WAL Save 不等于无条件 fsync。** `MustSync`、segment cut 与 `UnsafeNoFsync` 决定真实持久边界。
13. **RangeStream 的后续 chunk 不漂移。** 未指定 revision 时，首批响应会固定整个流的快照。
14. **PriorityRequest 默认关闭。** 只有显式开启后，LeaseRevoke 才获得 10000 的 apply-gap 宽限。
15. **Raft peer 不是 gRPC。** 客户端 API 使用 gRPC，成员复制使用 rafthttp 的 HTTP stream 与独立 POST。

## Source Map

| 主题 | 3.7 源码 |
| :--- | :--- |
| Put / Txn / Range / RangeStream / 提案入口 | `server/etcdserver/v3_server.go` |
| Ready 消费与角色差异 | `server/etcdserver/raft.go` |
| applyAll / applyEntries / waiter 触发 | `server/etcdserver/server.go` |
| apply 分派与 waiter 裁剪 | `server/etcdserver/apply/apply.go`、`uber_applier.go`、`quota.go` |
| Txn compare / 分支 / 原子 revision | `server/etcdserver/txn/txn.go`、`put.go` |
| MVCC read / write / revision | `server/storage/mvcc/kvstore_txn.go` |
| watch 发布与历史同步 | `server/storage/mvcc/watchable_store_txn.go`、`watchable_store.go` |
| backend 批量提交与 delete 边界 | `server/storage/backend/batch_tx.go` |
| ReadIndex 批量与重试 | `server/etcdserver/read/read.go` |
| lease 扫描与撤销 | `server/lease/lessor.go`、`server/etcdserver/server.go` |
| WAL / snapshot / consistent index | `server/storage/wal/wal.go`、`server/etcdserver/bootstrap.go`、`server/storage/schema/cindex.go` |
| compaction / restore | `server/storage/mvcc/kvstore.go`、`kvstore_compaction.go` |

## Links

- [cluster](/docs/CS/Framework/etcd/cluster.md)
- [concurrency](/docs/CS/Framework/etcd/concurrency.md)
- [net](/docs/CS/Framework/etcd/net.md)
- [client](/docs/CS/Framework/etcd/client.md)

## References

- [etcd v3.7.4 - EtcdServer API and proposal path](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/v3_server.go)
- [etcd v3.7.4 - raftNode Ready processing](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/raft.go)
- [etcd v3.7.4 - EtcdServer apply pipeline](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/server.go)
- [etcd v3.7.4 - apply dispatcher](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/apply/apply.go)
- [etcd v3.7.4 - quota applier](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/apply/quota.go)
- [etcd v3.7.4 - transaction execution](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/txn/txn.go)
- [etcd v3.7.4 - MVCC transaction implementation](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore_txn.go)
- [etcd v3.7.4 - watch transaction publication](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/watchable_store_txn.go)
- [etcd v3.7.4 - watch synchronization](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/watchable_store.go)
- [etcd v3.7.4 - backend batch transaction](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/batch_tx.go)
- [etcd v3.7.4 - linearizable read loop](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/read/read.go)
- [etcd v3.7.4 - lessor](https://github.com/etcd-io/etcd/blob/v3.7.4/server/lease/lessor.go)
- [etcd v3.7.4 - WAL implementation](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/wal/wal.go)
- [etcd v3.7.4 - bootstrap recovery](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/bootstrap.go)
- [etcd v3.7.4 - MVCC compaction and restore](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore.go)
- [etcd v3.7.4 - physical compaction](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore_compaction.go)
