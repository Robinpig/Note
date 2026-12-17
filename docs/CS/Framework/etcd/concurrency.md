# Concurrency Primitives

## Introduction

`go.etcd.io/etcd/client/v3/concurrency` 是基于 etcd 的**分布式原语库**，把"锁 / 选主 / 事务内存"这类靠 Lease + MVCC 版本号 + Txn 才能实现的机制封装成可直接用的 API。所有原语都建立在 [client](/docs/CS/Framework/etcd/client.md) 之上，并依赖一个核心概念 **Session**（背后是 Lease + keepalive）。

> 版本基线：etcd 3.7.4（commit 2e8a5c99，Go 1.26）。以下片段均取自该 tag（`client/v3/concurrency/`）。

从源码核实的几个反直觉点：

- **选项类型已导出**：3.7 里是 `STMOption` / `SessionOption`（大写），旧教程里的未导出 `stmOption` / `sessionOption` 会编译不过。
- **包里没有 Queue**：只有 `Session`、`Mutex`（含 `NewLocker`）、`STM`、`Election`，没有 `NewQueue`。
- **Session 默认 TTL 是 60 秒**：`const defaultSessionTTL = 60`，传 `<=0` 只会被 Warn 并沿用原值，想"永不过期"不能靠传 0。

## Session

Session 是所有原语的地基——一个绑定了 Lease 的会话，靠 keepalive 保活。`NewSession` 默认把 TTL 设为 `defaultSessionTTL`：

```go
const defaultSessionTTL = 60

// Session represents a lease kept alive for the lifetime of a client.
// Fault-tolerant applications may use sessions to reason about liveness.
type Session struct {
	client *v3.Client
	opts   *sessionOptions
	id     v3.LeaseID

	ctx    context.Context
	cancel context.CancelFunc
	donec  <-chan struct{}
}

// NewSession gets the leased session for a client.
func NewSession(client *v3.Client, opts ...SessionOption) (*Session, error) {
	lg := client.GetLogger()
	ops := &sessionOptions{ttl: defaultSessionTTL, ctx: client.Ctx()}
	for _, opt := range opts {
		opt(ops, lg)
	}

	id := ops.leaseID
	if id == v3.NoLease {
		resp, err := client.Grant(ops.ctx, int64(ops.ttl))
		if err != nil {
			return nil, err
		}
		id = resp.ID
	}

	ctx, cancel := context.WithCancel(ops.ctx)
	keepAlive, err := client.KeepAlive(ctx, id)
	if err != nil || keepAlive == nil {
		cancel()
		return nil, err
	}

	donec := make(chan struct{})
	s := &Session{client: client, opts: ops, id: id, ctx: ctx, cancel: cancel, donec: donec}

	// keep the lease alive until client error or cancelled context
	go func() {
		defer func() {
			close(donec)
			cancel()
		}()
		for range keepAlive {
			// eat messages until keep alive channel closes
		}
	}()

	return s, nil
}
```

要点：

- `WithTTL(ttl)` 设租约秒数；`WithLease(leaseID)` 复用已有租约；`WithContext(ctx)` 用自定义 ctx。
- `s.Lease()` 返回 `v3.LeaseID`，所有原语把 key 的租约设成它。
- `s.Done()` 不是网络断连信号，而是在 keepalive channel 关闭后由 goroutine 关闭：租约无法继续刷新、`Orphan()` 或底层 client 关闭都会到达这里。基于 Session 的锁、选主依赖租约到期删除 key，这是“崩溃不死锁”的关键。
- `s.Close()` 先 `Orphan()` 停止刷新，再用 `Revoke` 主动删除租约；`s.Orphan()` 只取消刷新并等待 `Done()`，不撤销租约，适用于连接状态不确定或转移租约所有权的场景。

> [!WARNING]
> 务必 `defer s.Close()`：Session 背后是 keepalive 流，不关会泄漏 goroutine 与租约。更要紧的是锁/选主的生命周期跟随 Session——若你手动 `Close()` 了 Session，对应锁立即释放，即使业务还没跑完。

## Mutex

`Mutex` 用 Txn 在前缀下创建带租约的 key，`createRevision` 最小且持有效租约者持锁。三个错误值必须区分：

```go
var (
	ErrLocked         = errors.New("mutex: Locked by another session")
	ErrSessionExpired = errors.New("mutex: session is expired")
	ErrLockReleased   = errors.New("mutex: lock has already been released")
)

type Mutex struct {
	s *Session

	pfx   string
	myKey string
	myRev int64
	hdr   *pb.ResponseHeader
}
```

`Lock` 尝试获取锁，失败则 `waitDeletes` 等前驱（revision 小于自己）的 key 被删；拿到后再 `Get` 一次确认 session key 仍在——不在就返回 `ErrSessionExpired`：

```go
func (m *Mutex) Lock(ctx context.Context) error {
	resp, err := m.tryAcquire(ctx)
	if err != nil {
		return err
	}
	// if no key on prefix / the minimum rev is key, already hold the lock
	ownerKey := resp.Responses[1].GetResponseRange().Kvs
	if len(ownerKey) == 0 || ownerKey[0].CreateRevision == m.myRev {
		m.hdr = resp.Header
		return nil
	}
	client := m.s.Client()
	// wait for deletion revisions prior to myKey
	werr := waitDeletes(ctx, client, m.pfx, m.myRev-1)
	if werr != nil {
		m.Unlock(client.Ctx())
		return werr
	}
	// make sure the session is not expired, and the owner key still exists.
	gresp, werr := client.Get(ctx, m.myKey)
	if werr != nil {
		m.Unlock(client.Ctx())
		return werr
	}
	if len(gresp.Kvs) == 0 { // is the session key lost?
		return ErrSessionExpired
	}
	m.hdr = gresp.Header
	return nil
}
```

`TryLock` 在已被他人持有时立即返回 `ErrLocked`（先删掉自己刚创建的 key）。`IsOwner()` 返回的不是单调递增的 fencing token，而是比较自己的 key 是否仍由原创建 revision 持有：

```go
// client/v3/concurrency/mutex.go
func (m *Mutex) IsOwner() v3.Cmp {
	return v3.Compare(v3.CreateRevision(m.myKey), "=", m.myRev)
}
```

`NewLocker` 把 Mutex 包成标准库 `sync.Locker`。

> [!WARNING]
> 锁的自动释放依赖租约保活。若持锁方长 GC / 网络分区导致 keepalive 没续上、租约过期，锁会被释放、另一客户端可能同时拿到。`IsOwner()` 只能验证“这个 key 仍属于本次 acquisition”，旧持有者无法凭它否决新持有者；外部资源仍需应用侧保存并校验更高版本的 token/revision。

## STM

STM（软件事务内存）把 etcd.md 里手写的 `If(mod("Alice")=v1).Then(...)` 封装成 `Get`/`Put` + 自动冲突重试。四种隔离级别是枚举常量，默认 `SerializableSnapshot`：

```go
type Isolation int

const (
	// SerializableSnapshot provides serializable isolation and also checks
	// for write conflicts.
	SerializableSnapshot Isolation = iota
	// Serializable reads within the same transaction attempt return data
	// from the revision of the first read.
	Serializable
	// RepeatableReads reads within the same transaction attempt always
	// return the same data.
	RepeatableReads
	// ReadCommitted reads keys from any committed revision.
	ReadCommitted
)
```

`STMOption` 的定义如下：

```go
// STMOption configures STM.
type STMOption func(*stmOptions)
```

`NewSTM` 的定义如下：

```go
// NewSTM initiates a new STM instance, using serializable snapshot isolation by default.
func NewSTM(c *v3.Client, apply func(STM) error, so ...STMOption) (*v3.TxnResponse, error) {
	opts := &stmOptions{ctx: c.Ctx()}
	for _, f := range so {
		f(opts)
	}
	if len(opts.prefetch) != 0 {
		f := apply
		apply = func(s STM) error {
			s.Get(opts.prefetch...)
			return f(s)
		}
	}
	return runSTM(mkSTM(c, opts), apply)
}
```

- `STM` 接口方法：`Get(keys ...string) string`、`Put(key, val string, opts...)`、`Del(key)`、`Rev(key string) int64`。`Rev` 返回所选 key 的 `ModRevision`，key 不存在时返回 0，不是事务快照的全局 revision。
- 选项：`WithIsolation(lvl)`、`WithAbortContext(ctx)`、`WithPrefetch(keys...)`。`WithPrefetch` 会在每次 attempt 的 `apply` 前先读这些 key，减少逐 key 往返；它不是跨 attempt 的缓存。
- 实现是乐观并发：读写攒在 readSet / writeSet，提交时把 readSet 各 key 的 revision 作为 `v3.Cmp` 放进 Txn；默认 `SerializableSnapshot` 还检查 write-set 在首个读 revision 之后是否被修改。失败后 `runSTM` 清空集合并重新执行 `apply`，没有固定重试上限，只能由 abort context 终止。
- `Serializable` 会把后续读固定到首个读的 revision；`RepeatableReads` 缓存已读 key；`ReadCommitted` 不提交冲突比较，隔离语义最弱。

```go
// client/v3/concurrency/stm.go
func (s *stm) Rev(key string) int64 {
	if resp := s.fetch(key); resp != nil && len(resp.Kvs) != 0 {
		return resp.Kvs[0].ModRevision
	}
	return 0
}
```

> [!NOTE]
> [compact](/docs/CS/Framework/etcd/compact.md) 的风险来自“用于读快照的历史 revision 已不可用”，主要影响固定 revision 的 serializable STM；默认比较当前 `ModRevision` 并不意味着每个冲突比较都变成历史读。

## Election

`Election` 与 Mutex 同源：leader 是 `pfx` 下 `createRevision` 最小的带租约 key。`Campaign` 创建带 Session 租约的 key，非最小者阻塞等前驱：

```go
// client/v3/concurrency/election.go
func NewElection(s *Session, pfx string) *Election {
	return &Election{session: s, keyPrefix: pfx + "/"}
}
```

`Campaign` 创建或复用 leader key：

```go
// Campaign puts a value as eligible for the election on the prefix
// key.
// Multiple sessions can participate in the election for the
// same prefix, but only one can be the leader at a time.
//
// If the context is 'context.TODO()/context.Background()', the Campaign
// will continue to be blocked for other keys to be deleted, unless server
// returns a non-recoverable error (e.g. ErrCompacted).
// Otherwise, until the context is not cancelled or timed-out, Campaign
// will continue to be blocked until it becomes the leader.
func (e *Election) Campaign(ctx context.Context, val string) error {
	s := e.session
	client := e.session.Client()

	k := fmt.Sprintf("%s%x", e.keyPrefix, s.Lease())
	txn := client.Txn(ctx).If(v3.Compare(v3.CreateRevision(k), "=", 0))
	txn = txn.Then(v3.OpPut(k, val, v3.WithLease(s.Lease())))
	txn = txn.Else(v3.OpGet(k))
	resp, err := txn.Commit()
	if err != nil {
		return err
	}
	e.leaderKey, e.leaderRev, e.leaderSession = k, resp.Header.Revision, s
	if !resp.Succeeded {
		kv := resp.Responses[0].GetResponseRange().Kvs[0]
		e.leaderRev = kv.CreateRevision
		if string(kv.Value) != val {
			if err = e.Proclaim(ctx, val); err != nil {
				e.Resign(ctx)
				return err
			}
		}
	}

	err = waitDeletes(ctx, client, e.keyPrefix, e.leaderRev-1)
	if err != nil {
		// clean up in case of context cancel
		select {
		case <-ctx.Done():
			e.Resign(client.Ctx())
		default:
			e.leaderSession = nil
		}
		return err
	}
	e.hdr = resp.Header

	return nil
}
```

- `ResumeElection(s, pfx, leaderKey, leaderRev)` 从已知 leader 信息恢复。
- `Proclaim(ctx, val)`：leader 不重新选举就公告新值。
- `Resign(ctx)`：删掉自己的 leader key，触发新一轮选举。
- `Leader(ctx)` 查当前 leader；`Observe(ctx)` 返回按序观察 leader 变更的 channel。
- `Key()` / `Rev()` / `Header()` 暴露 leader key、revision 与 header。

leader 崩溃 → 租约过期 → key 删 → 其余候选者中 createRevision 最小者上位。`Campaign` 内部用 `v3.Compare(v3.CreateRevision(leaderKey), "=", leaderRev)` 保证只有自己能 `Proclaim`/`Resign`。

## Cooperation with Client Retry Semantics

[client](/docs/CS/Framework/etcd/client.md) 里讲明：写 RPC 使用 `nonRepeatable`，连接建立后不会自动重放，仅在连接尚未建立时窄重试。`Lock`/`Campaign`/`STM` 提交底层都是 Txn/Put，因此：

- 应用拿到连接建立后的 `Unavailable` **不要盲目重放** `Lock`/`Campaign`——客户端无法区分“请求没到”和“已提交但响应丢了”。
- `Campaign` 与 `Lock` 的重入语义不同：重复 `Campaign` 会复用相同 lease key，重复 `Lock` 可能创建新的候选 key；调用方必须按各原语的恢复规则处理，而不是套统一 retry wrapper。
- 正确做法是依赖 Session 租约自动释放、检查已创建的 key，并让业务操作保持幂等。

## Pitfall List

> [!WARNING]
> 以下几条都是"照旧文档抄下来就跑不对"的点，均对照 3.7.4 源码核实。

1. **`so ...stmOption` 编译不过** —— 当前导出类型是 `STMOption`，Session 对应的是 `SessionOption`。
2. **`Rev()` 返回 key 的 `ModRevision`** —— 类型是 `int64`，不存在时返回 0；它不是事务快照 revision。
3. **Session 默认 TTL 60 秒** —— `WithTTL(0)` 只会被 Warn 并保留当前值；想真不失效要传极大值并容忍 `MaxLeaseTTL` 上限。
4. **别只判断 `ErrLocked`** —— `ErrSessionExpired`（Session 失效）与 `ErrLockReleased`（锁已释放）走不同分支，笼统 retry 会做错误的事务补偿。
5. **defer 顺序有语义差别** —— `defer s.Close()` 与 `defer m.Unlock(ctx)` 的顺序决定谁先执行；先 `Close` 后 `Unlock` 会拿到 `ErrLockReleased`。
6. **自动释放 ≠ 绝对互斥** —— 长 GC / 分区导致租约过期时锁会消失；`IsOwner()` 不是 fencing token，外部资源仍需应用侧版本校验。
7. **别在 `Lock`/`Campaign` 失败点无脑重试** —— 连接建立后的写 RPC 不自动重放（见上节）。
8. **三个旧构造函数已 Deprecated** —— `NewSTMRepeatable` / `NewSTMSerializable` / `NewSTMReadCommitted` 仍能编译，新代码用 `NewSTM` + `WithIsolation`。
9. **包里没有 Queue** —— 需要队列就基于 `Election` 或 `Mutex` + 前缀自建。

## Links

- [lease](/docs/CS/Framework/etcd/lease.md)
- [MVCC](/docs/CS/Framework/etcd/MVCC.md)
- [etcd](/docs/CS/Framework/etcd/etcd.md)

## References

1. [etcd v3.7.4 源码（client/v3/concurrency/session.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/concurrency/session.go)
2. [etcd v3.7.4 源码（client/v3/concurrency/mutex.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/concurrency/mutex.go)
3. [etcd v3.7.4 源码（client/v3/concurrency/stm.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/concurrency/stm.go)
4. [etcd v3.7.4 源码（client/v3/concurrency/election.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/concurrency/election.go)
