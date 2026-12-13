# Lease: TTL and Expiration

## Introduction

Lease 是 client 与 etcd server 之间的 TTL 契约：key 挂到某个 lease 上，只要 lease 在有效期内就不被删除；client 靠 `KeepAlive` 续期，server 由 leader 负责淘汰过期 lease 并删除其关联 key。生命周期的主角是 `server/lease` 的 `Lessor`、最小堆与 500ms 主循环。

阅读实现时要先区分三个时间字段：`ttl` 是 Grant 时确定并写入 lease bucket 的名义 TTL；`expiry` 是 leader 在内存中维护的绝对到期点；`remainingTTL` 是 checkpoint 保存的剩余额度，值为 0 表示未设置，此时 `refresh` 和 `getRemainingTTL` 退回完整 `ttl`。续期只刷新 `expiry`，leader 切换与重启恢复则依赖 `remainingTTL`。

etcd 创建 Lessor 时会启动一个常驻 `runLoop` goroutine。它启动后先执行一轮，随后每 500ms 依次执行 `revokeExpiredLeases()` 与 `checkpointScheduledLeases()`：前者检查并投递过期 Lease，后者按独立 checkpoint 堆提交剩余 TTL。两者不是两个独立 goroutine；checkpoint 通过 `cp` 同步走 Raft 提案并等待 apply，期间这个 goroutine 不会并行做下一轮 expiration 检查。

四个从源码核验出来的反直觉点：

- **有两个同名 `Lessor` 接口**：`server/lease.Lessor` 是**进程内**能力（`Grant` / `Revoke` / `Attach` / `Renew` / `Promote` / `Demote` / `Lookup` 等）；`etcdserver.Lessor`（定义在 `v3_server.go`）才包含 `LeaseGrant` / `LeaseRevoke` / `LeaseRenew` / `LeaseTimeToLive` / `LeaseLeases` 这些 RPC 级方法。客户端接口又是另一层。
- **`Promote` 不在 leadership 回调里调**：它在 apply 到 leader 的 **noop entry** 时执行（`s.firstCommitInTerm.Notify()` 就在同一处），此时新 leader 才完成上个 term 所有 entry 的 apply 并真正接管 lease。
- **TTL 会被静默钳制**：`MaxLeaseTTL` 是导出常量 `9000000000`；`minLeaseTTL` 不是常量而是 `lessor` 的字段，由选举参数计算，申请短 TTL 实际拿到的可能更长且不报错。
- **checkpoint 生成与持久化是两个开关**：`LeaseCheckpoint` 默认 false，决定是否安装 checkpointer、是否产生周期性 checkpoint；而一旦 checkpoint 被 apply，cluster version ≥ 3.6 会自动持久化 `remainingTTL`，即使 `LeaseCheckpointPersist=false`。

## Version Baseline

| 项 | 值 |
| :--- | :--- |
| 源码基线 | **etcd 3.7.4**，tag `v3.7.4`，commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489` |
| Go 版本声明 | `.go-version` 为 `1.26.11` |
| `MaxLeaseTTL`（最大 TTL） | `9000000000` 秒（`server/lease/lessor.go`，**导出常量**） |
| `minLeaseTTL`（最小 TTL） | **不是常量**，是 `lessor` 结构体字段；先做整数除法 `(3*ElectionTicks)/2`，再乘 `heartbeat`，最后向上取整到秒 |
| 默认 heartbeat / election timeout | `100ms` / `1000ms`，即默认 `ElectionTicks=10` |
| checkpoint 默认间隔 | `defaultLeaseCheckpointInterval = 5 * time.Minute`，仅当配置为 0 时使用 |
| 淘汰主循环周期 | 500ms |

以下源码片段均取自上述 tag；相关 feature gate 的默认值统一在 `Checkpoint and Feature Gates` 核对。

```shell
$ etcdctl lease grant 600
$ etcdctl lease timetolive 326975935f48f814 --keys
```

当 Lease server 收到 client 创建一个有效期 600 秒的 Lease 请求后，请求经 Raft 同步，再由 Apply 模块调用 `Lessor.Grant`。`Grant` 创建 `Lease`、按需把 TTL 钳制到 `minLeaseTTL`，将其插入 `leaseMap` 并持久化到 bbolt 的 Lease bucket；primary lessor 还会把它注册到过期堆并按条件调度 checkpoint。响应中的 TTL 是钳制后的实际值。Put 时指定 `--lease`，MVCC 通过 Lessor 的 `Attach` 方法把 key 关联到 Lease 的 `itemSet`。

### Renew

为了防止 Lease 被淘汰，你需要定期发送 LeaseKeepAlive 请求给 etcd server 续期 Lease，本质是更新 Lease 的 `expiry`。客户端侧对应 [lease.go](https://pkg.go.dev/go.etcd.io/etcd/client/v3) 里的 `KeepAlive`（常驻流）与 `KeepAliveOnce`（一次续期语义，内部可重试可恢复的 RPC 错误）。

普通续期不提交 Raft：leader 本地调用 `lessor.Renew` 刷新 `expiry`，follower 通过 peer 上的 lease HTTP 接口转发给 leader。例外是 lease 已带有 checkpoint 的 `remainingTTL` 时，leader 会先通过 Raft 提交一个 `Remaining_TTL=0` 的 checkpoint，再刷新本地 `expiry`；这样 follower 也不会继续保留旧剩余额度。完整路径见 `Checkpoint and Feature Gates`。

## Expiration Discovery

过期 Lease 的发现由 Lessor 的 `runLoop` 负责：它从最小堆检查过期项，把批次发送到 `expiredC`；server 侧再通过 Raft 发起撤销，而不是由 `runLoop` 直接删除 backend 中的 key。候选发现、重试间隔、heap 复杂度与最终删除路径在 `Expiration: Min-Heap and Run Loop` 展开。

## Lease Read-Only Query and Management

服务端生命周期之外，客户端 `client/v3/lease.go` 的 `Lease` 接口还提供只读查询。它们不修改 lease 或 TTL：

| API | 返回与用途 |
| :--- | :--- |
| `TimeToLive(ctx, id, opts...)` | 剩余 TTL、Grant 时确定的 `GrantedTTL`，以及可选的关联 key；leader 路径把剩余 duration 截断为整秒 |
| `Leases(ctx)` | 当前 lease ID 列表，对应 `etcdctl lease list` |

`WithAttachedKeys()` 把 `LeaseTimeToLiveRequest.keys` 设为 true，etcdctl 对应 `etcdctl lease timetolive <id> --keys`。server 找不到 lease 时，gRPC 接入层返回 `TTL=-1`；过期候选已发现但 revoke 尚未完成时，查询可能短暂得到非正数，因此 `TTL` 不是精确绝对到期时间。`GrantedTTL` 来自 `Lease.TTL()`，普通 Renew 不修改它。

关联 key 查询常用于排查“哪个 lease 还挂着 key”，[troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md) 的 NOSPACE 排查常需要定位大 key 归属的 lease。`KeepAliveOnce` 属于续期而非只读操作；即使 `KeepAlive` 流因 `ErrKeepAliveHalted` 中断，它仍可独立发起续期。

## Two Lessor Interfaces

进程内接口管的是「lease 对象 + 它挂了哪些 item + primary 状态」：

```go
type Lessor interface {
	// SetRangeDeleter lets the lessor create TxnDeletes to the store.
	// Lessor deletes the items in the revoked or expired lease by creating
	// new TxnDeletes.
	SetRangeDeleter(rd RangeDeleter)

	SetCheckpointer(cp Checkpointer)

	// Grant grants a lease that expires at least after TTL seconds.
	Grant(id LeaseID, ttl int64) (*Lease, error)
	// Revoke revokes a lease with given ID. The item attached to the
	// given lease will be removed. If the ID does not exist, an error
	// will be returned.
	Revoke(id LeaseID) error

	// Checkpoint applies the remainingTTL of a lease. The remainingTTL is used in Promote to set
	// the expiry of leases to less than the full TTL when possible.
	Checkpoint(id LeaseID, remainingTTL int64) error

	// Attach attaches given leaseItem to the lease with given LeaseID.
	// If the lease does not exist, an error will be returned.
	Attach(id LeaseID, items []LeaseItem) error

	// GetLease returns LeaseID for given item.
	// If no lease found, NoLease value will be returned.
	GetLease(item LeaseItem) LeaseID

	// Detach detaches given leaseItem from the lease with given LeaseID.
	// If the lease does not exist, an error will be returned.
	Detach(id LeaseID, items []LeaseItem) error

	// Promote promotes the lessor to be the primary lessor. Primary lessor manages
	// the expiration and renew of leases.
	// Newly promoted lessor renew the TTL of all lease to extend + previous TTL.
	Promote(extend time.Duration)

	// Demote demotes the lessor from being the primary lessor.
	Demote()

	// Renew renews a lease with given ID. It returns the renewed TTL. If the ID does not exist,
	// an error will be returned.
	Renew(id LeaseID) (int64, error)

	// Lookup gives the lease at a given lease id, if any
	Lookup(id LeaseID) *Lease

	// Leases lists all leases.
	Leases() []*Lease

	// ExpiredLeasesC returns a chan that is used to receive expired leases.
	ExpiredLeasesC() <-chan []*Lease

	// Recover recovers the lessor state from the given backend and RangeDeleter.
	Recover(b backend.Backend, rd RangeDeleter)

	// Stop stops the lessor for managing leases. The behavior of calling Stop multiple
	// times is undefined.
	Stop()
}
```

RPC 级接口则是另一组方法；gRPC 接入层 `LeaseServer` 持有的是它，不是上面那个：

```go
type Lessor interface {
	// LeaseGrant sends LeaseGrant request to raft and toApply it after committed.
	LeaseGrant(ctx context.Context, r *pb.LeaseGrantRequest) (*pb.LeaseGrantResponse, error)
	// LeaseRevoke sends LeaseRevoke request to raft and toApply it after committed.
	LeaseRevoke(ctx context.Context, r *pb.LeaseRevokeRequest) (*pb.LeaseRevokeResponse, error)

	// LeaseRenew renews the lease with given ID. The renewed TTL is returned. Or an error
	// is returned.
	LeaseRenew(ctx context.Context, id lease.LeaseID) (int64, error)

	// LeaseTimeToLive retrieves lease information.
	LeaseTimeToLive(ctx context.Context, r *pb.LeaseTimeToLiveRequest) (*pb.LeaseTimeToLiveResponse, error)

	// LeaseLeases lists all leases.
	LeaseLeases(ctx context.Context, r *pb.LeaseLeasesRequest) (*pb.LeaseLeasesResponse, error)
}
```

```go
type LeaseServer struct {
	lg  *zap.Logger
	hdr header
	le  etcdserver.Lessor
	pb.UnsafeLeaseServer
}
```

`LeaseKeepAlive` 没有单独的 EtcdServer 方法：它是 gRPC 双向流，`leaseKeepAlive` 循环调用 `s.le.LeaseRenew`。`LeaseGrant` 在接入层还被 `quotaLeaseServer` 装饰，先过配额检查，见 [request](/docs/CS/Framework/etcd/request.md)。`LeaseCheckpoint` 也不是客户端 API，它是内部 `InternalRaftRequest`，由 checkpointer 提案、apply 层调用 `Lessor.Checkpoint`。

## Grant, Attach and Renew

![lease 生命周期](img/etcd-lease-ttl.svg)

图读法：左列是一条租约的完整一生 —— Grant 过 Raft 且 TTL 被钳制，落库后只由 primary 入堆；Put 侧 Attach 挂 key，client 侧 KeepAlive 只刷 `expiry`；过期由 500ms 主循环发现，再经 Raft 撤约才删 key。

`Grant` 检查 ID 与 TTL 上限，把 TTL 钳到 `minLeaseTTL`，写入内存 map 与 bbolt 的 `lease` bucket，并在 primary lessor 上注册到过期堆：

```go
// NoLease is a special LeaseID representing the absence of a lease.
const NoLease = LeaseID(0)

// MaxLeaseTTL is the maximum lease TTL value
const MaxLeaseTTL = 9000000000
```

```go
func (le *lessor) Grant(id LeaseID, ttl int64) (*Lease, error) {
	if id == NoLease {
		return nil, ErrLeaseNotFound
	}

	if ttl > MaxLeaseTTL {
		return nil, ErrLeaseTTLTooLarge
	}

	// TODO: when lessor is under high load, it should give out lease
	// with longer TTL to reduce renew load.
	l := NewLease(id, ttl)

	le.mu.Lock()
	defer le.mu.Unlock()

	if _, ok := le.leaseMap[id]; ok {
		return nil, ErrLeaseExists
	}

	if l.ttl < le.minLeaseTTL {
		l.ttl = le.minLeaseTTL
	}

	if le.isPrimary() {
		l.refresh(0)
	} else {
		l.forever()
	}

	le.leaseMap[id] = l
	l.persistTo(le.b)

	leaseTotalTTLs.Observe(float64(l.ttl))
	leaseGranted.Inc()

	if le.isPrimary() {
		item := &LeaseWithTime{id: l.ID, time: l.expiry}
		le.leaseExpiredNotifier.RegisterOrUpdate(item)
		le.scheduleCheckpointIfNeeded(l)
	}

	return l, nil
}
```

`minLeaseTTL` 来自 `ServerConfig` 的构造，其中 `heartbeat = TickMs * time.Millisecond`：

```go
	minTTL := time.Duration((3*cfg.ElectionTicks)/2) * heartbeat

	// always recover lessor before kv. When we recover the mvcc.KV it will reattach keys to its leases.
	// If we recover mvcc.KV first, it will attach the keys to the wrong lessor before it recovers.
	srv.lessor = lease.NewLessor(srv.Logger(), srv.be, srv.cluster, lease.LessorConfig{
		MinLeaseTTL:                int64(math.Ceil(minTTL.Seconds())),
		CheckpointInterval:         cfg.LeaseCheckpointInterval,
		CheckpointPersist:          cfg.ServerFeatureGate.Enabled(features.LeaseCheckpointPersist),
		ExpiredLeasesRetryInterval: srv.Cfg.ReqTimeout(),
	})
```

`(3*cfg.ElectionTicks)/2` 是整数除法，奇数 tick 数会先截断，再乘 heartbeat，最后 `math.Ceil` 向上取整到秒；不是先算浮点 `1.5 × ElectionTicks`。embed 默认 `ElectionTicks=10`、`heartbeat=100ms`，因此最小 TTL 为 `ceil(15 × 100ms)=2s`。同一份配置也把 `ReqTimeout()` 传给过期重试间隔，后文的 3s 与 7s 差异正来自这里。

attach 发生在写事务里（`storeTxnWrite.put` 在 lease 变化时调 `Detach` / `Attach`），`lessor.Attach` 把 `LeaseItem` 同时记进 lease 自己的 `itemSet` 和全局 `itemMap`：

```go
func (le *lessor) Attach(id LeaseID, items []LeaseItem) error {
	le.mu.Lock()
	defer le.mu.Unlock()

	l := le.leaseMap[id]
	if l == nil {
		return ErrLeaseNotFound
	}

	l.mu.Lock()
	for _, it := range items {
		l.itemSet[it] = struct{}{}
		le.itemMap[it] = id
	}
	l.mu.Unlock()
	return nil
}
```

`FastLeaseKeepAlive` 在 3.7.4 是 beta、默认开启。leader 收到续期时，只有内存里查不到 lease 才等待 applied index，避免「正在创建中的 lease」被误判为不存在：

```go
		// This change aims to make lease renewal faster under high server load
		// while preserving correctness. If a lease is not found, it might still be in
		// the process of being created. We must wait for the applied index to advance
		// to verify whether the lease truly does not exist.
		if s.FeatureEnabled(features.FastLeaseKeepAlive) {
			le := s.lessor.Lookup(id)
			if le == nil {
				if err := s.waitAppliedIndex(); err != nil {
					return 0, err
				}
			}
		} else {
			if err := s.waitAppliedIndex(); err != nil {
				return 0, err
			}
		}

		if err := s.checkLeaseRenew(ctx, id); err != nil {
			return 0, err
		}

		ttl, err := s.lessor.Renew(id)
```

命中内存的 lease 因此少一次 applied-index 等待；查不到时仍等待，超时上限为 `applyTimeout=1s`。这只是跳过特定同步点，不保证端到端延迟必然降低：调度、认证、leader 状态、checkpoint 清空与网络转发仍会影响结果。follower 不走这段 leader 本地快路径，而是把续期转发给 leader。

## Expiration: Min-Heap and Run Loop

当前实现用最小堆按过期时间排序。`LeaseExpiredNotifier` 用 map + heap 保证一个 lease 只有一个过期条目；`LeaseWithTime.index` 随 heap 的 `Swap` / `Push` 更新，`Pop` 后置为 -1：

```go
// LeaseWithTime contains lease object with a time.
// For the lessor's lease heap, time identifies the lease expiration time.
// For the lessor's lease checkpoint heap, the time identifies the next lease checkpoint time.
type LeaseWithTime struct {
	id    LeaseID
	time  time.Time
	index int
}

type LeaseQueue []*LeaseWithTime

func (pq LeaseQueue) Len() int { return len(pq) }

func (pq LeaseQueue) Less(i, j int) bool {
	return pq[i].time.Before(pq[j].time)
}

func (pq LeaseQueue) Swap(i, j int) {
	pq[i], pq[j] = pq[j], pq[i]
	pq[i].index = i
	pq[j].index = j
}

func (pq *LeaseQueue) Push(x any) {
	n := len(*pq)
	item := x.(*LeaseWithTime)
	item.index = n
	*pq = append(*pq, item)
}

func (pq *LeaseQueue) Pop() any {
	old := *pq
	n := len(old)
	item := old[n-1]
	item.index = -1 // for safety
	*pq = old[0 : n-1]
	return item
}

// LeaseExpiredNotifier is a queue used to notify lessor to revoke expired lease.
// Only save one item for a lease, `Register` will update time of the corresponding lease.
type LeaseExpiredNotifier struct {
	m     map[LeaseID]*LeaseWithTime
	queue LeaseQueue
}

func newLeaseExpiredNotifier() *LeaseExpiredNotifier {
	return &LeaseExpiredNotifier{
		m:     make(map[LeaseID]*LeaseWithTime),
		queue: make(LeaseQueue, 0),
	}
}

func (mq *LeaseExpiredNotifier) Init() {
	heap.Init(&mq.queue)
	mq.m = make(map[LeaseID]*LeaseWithTime)
	for _, item := range mq.queue {
		mq.m[item.id] = item
	}
}

func (mq *LeaseExpiredNotifier) RegisterOrUpdate(item *LeaseWithTime) {
	if old, ok := mq.m[item.id]; ok {
		old.time = item.time
		heap.Fix(&mq.queue, old.index)
	} else {
		heap.Push(&mq.queue, item)
		mq.m[item.id] = item
	}
}

func (mq *LeaseExpiredNotifier) Unregister() *LeaseWithTime {
	item := heap.Pop(&mq.queue).(*LeaseWithTime)
	delete(mq.m, item.id)
	return item
}

func (mq *LeaseExpiredNotifier) Peek() *LeaseWithTime {
	if mq.Len() == 0 {
		return nil
	}
	return mq.queue[0]
}

func (mq *LeaseExpiredNotifier) Len() int {
	return len(mq.m)
}
```

主循环每 500ms 依次做淘汰检查与 checkpoint 检查；淘汰只在 primary lessor 上进行，并做了速率限制（每轮最多 `leaseRevokeRate / 2`）：

```go
func (le *lessor) runLoop() {
	defer close(le.doneC)

	delayTicker := time.NewTicker(500 * time.Millisecond)
	defer delayTicker.Stop()

	for {
		le.revokeExpiredLeases()
		le.checkpointScheduledLeases()

		select {
		case <-delayTicker.C:
		case <-le.stopC:
			return
		}
	}
}

// revokeExpiredLeases finds all leases past their expiry and sends them to expired channel for
// to be revoked.
func (le *lessor) revokeExpiredLeases() {
	var ls []*Lease

	// rate limit
	revokeLimit := le.leaseRevokeRate / 2

	le.mu.RLock()
	if le.isPrimary() {
		ls = le.findExpiredLeases(revokeLimit)
	}
	le.mu.RUnlock()

	if len(ls) != 0 {
		select {
		case <-le.stopC:
			return
		case le.expiredC <- ls:
		default:
			// the receiver of expiredC is probably busy handling
			// other stuff
			// let's try this next time after 500ms
		}
	}
}
```

`expireExists` 并非整体 O(1)，只有堆顶 `Peek` 是 O(1)：

```go
func (le *lessor) expireExists() (l *Lease, next bool) {
	if le.leaseExpiredNotifier.Len() == 0 {
		return nil, false
	}

	item := le.leaseExpiredNotifier.Peek()
	l = le.leaseMap[item.id]
	if l == nil {
		// lease has expired or been revoked
		// no need to revoke (nothing is expiry)
		le.leaseExpiredNotifier.Unregister() // O(log N)
		return nil, true
	}
	now := time.Now()
	if now.Before(item.time) /* item.time: expiration time */ {
		// Candidate expirations are caught up, reinsert this item
		// and no need to revoke (nothing is expiry)
		return nil, false
	}

	// recheck if revoke is complete after retry interval
	item.time = now.Add(le.expiredLeaseRetryInterval)
	le.leaseExpiredNotifier.RegisterOrUpdate(item)
	return l, false
}
```

| `expireExists` 分支 | 实际操作 | 复杂度 |
| :--- | :--- | :--- |
| 堆为空 | 直接返回 | O(1) |
| 堆顶尚未到期 | `Peek` 后结束本轮 | O(1) |
| 堆顶对应 lease 已不存在 | `heap.Pop` 删除 stale 项并删 map 项 | O(logN) |
| 堆顶已到期且 lease 仍存在 | 更新时间后 `heap.Fix` 重新入堆 | O(logN) |

`findExpiredLeases` 会继续处理 stale 项，并在返回候选前再次调用 `l.expired()`。设本轮最多返回 K 个 lease、清理 S 个 stale 项、堆中条目总数为 N，则堆操作部分是 `O((K+S)logN)`；只有“下一次到期项还未到”的快速检查是 O(1)，最坏仍可能达到 `O(NlogN)`。

stale 项不是 revoke 时立即删除的：`Revoke` 从 `leaseMap` 移除 lease，但过期堆里的条目要等它升到堆顶才由 `Unregister` 清理。续期与 `Promote` 通过 map 找到原条目后 `heap.Fix`，不会为同一 lease 增加重复过期项；`Demote` 则直接重建 notifier，清空全部条目。

### Retry Interval and Revoke Path

过期候选会把堆项时间推到 `expiredLeaseRetryInterval` 之后，等待 `EtcdServer` 从 `ExpiredLeasesC()` 收到批次后发起 `LeaseRevoke`。这个 interval 是**同一过期 lease 的重新通知间隔**，不是 TTL，也不是精确删除延迟。

`3s` 只是 lessor 的 fallback：

```go
	if expiredLeaseRetryInterval == 0 {
		expiredLeaseRetryInterval = defaultExpiredleaseRetryInterval
	}
```

正常 `EtcdServer` 会传入非零的 `Cfg.ReqTimeout()`：

```go
func (c *ServerConfig) ReqTimeout() time.Duration {
	// 5s for queue waiting, computation and disk IO delay
	// + 2 * election timeout for possible leader election
	return 5*time.Second + 2*time.Duration(c.ElectionTicks*int(c.TickMs))*time.Millisecond
}
```

embed 默认 `ElectionTicks=10`、`TickMs=100`，所以正常服务器默认是 `5s + 2 × 1s = 7s`，不是固定 3s；修改 heartbeat / election timeout 会同步改变它。

`expiredC` 是容量 16 的缓冲 channel，发送采用非阻塞 `select`；接收端繁忙时整批候选被丢弃，但堆项已经移到重试时间之后，后续轮次不会立即重复投递。server 再次确认 leadership 后，以 `maxPendingRevokes=16` 并行调用 `LeaseRevoke`，请求仍经 Raft 提交并在 apply 中删除 key。`Revoke` 先排序 key 再删除，保证各成员 backend hash 一致：

```go
	keys := l.Keys()
	sort.StringSlice(keys).Sort()
	for _, key := range keys {
		txn.DeleteRange([]byte(key), nil)
	}
```

lease 记录删除与 KV 删除在同一个 backend 事务中完成；`runLoop` 本身不直接操作 MVCC store。

## LeaseRevoke Overload Admission

`PriorityRequest` 不改变 Raft 日志顺序，也不重新排列 apply 队列。它只在提案前放宽 `LeaseRevoke` 的 overload admission：

```go
func exceedsRequestLimit(appliedIndex, committedIndex uint64, r *pb.InternalRaftRequest, enablePriority bool) bool {
	if committedIndex <= appliedIndex+maxNormalGap {
		return false
	}
	if enablePriority && isPriorityRequest(r) {
		if committedIndex <= appliedIndex+maxPriorityGap {
			return false
		}
	}
	return true
}

func isPriorityRequest(r *pb.InternalRaftRequest) bool {
	return r != nil && r.LeaseRevoke != nil
}
```

`maxNormalGap=5000`，`maxPriorityGap=2*maxNormalGap=10000`。因此普通请求在 `committed-applied > 5000` 时被拒绝；开启 gate 后，`LeaseRevoke` 可以继续准入到 gap 10000（含边界），超过 10000 仍返回 `ErrTooManyRequests`。准入通过后，提案、commit 与 apply 仍按既有顺序处理。更完整的写路径见 [request](/docs/CS/Framework/etcd/request.md)。

## Leader Transition: Promote and Demote

`Promote(extend)` 先建立新的 `demotec` 成为 primary，再以当前时间为基准刷新所有 lease：`Lease.refresh` 使用最近 checkpoint 的 `remainingTTL`（未设置则用完整 `ttl`），并加上 `extend`。因此 leader 切换不是把停机前的绝对 deadline 原样接续，而是重新计算 `now + remainingTTL + extend`。随后重新注册过期堆并按需调度 checkpoint。

当 lease 数达到 `leaseRevokeRate` 时，`Promote` 还会排序并按每秒 `3/4 × leaseRevokeRate` 的目标错峰，避免同一秒集中过期占满撤销配额。`Demote()` 则把所有 lease 设为 `forever()`，清空 checkpoint / 过期堆：

```go
func (le *lessor) Promote(extend time.Duration) {
	le.mu.Lock()
	defer le.mu.Unlock()

	le.demotec = make(chan struct{})

	// refresh the expiries of all leases.
	for _, l := range le.leaseMap {
		l.refresh(extend)
		item := &LeaseWithTime{id: l.ID, time: l.expiry}
		le.leaseExpiredNotifier.RegisterOrUpdate(item)
		le.scheduleCheckpointIfNeeded(l)
	}

	if len(le.leaseMap) < le.leaseRevokeRate {
		// no possibility of lease pile-up
		return
	}

	// adjust expiries in case of overlap
	leases := le.unsafeLeases()
	sort.Sort(leasesByExpiry(leases))

	baseWindow := leases[0].Remaining()
	nextWindow := baseWindow + time.Second
	expires := 0
	// have fewer expires than the total revoke rate so piled up leases
	// don't consume the entire revoke limit
	targetExpiresPerSecond := (3 * le.leaseRevokeRate) / 4
	for _, l := range leases {
		remaining := l.Remaining()
		if remaining > nextWindow {
			baseWindow = remaining
			nextWindow = baseWindow + time.Second
			expires = 1
			continue
		}
		expires++
		if expires <= targetExpiresPerSecond {
			continue
		}
		rateDelay := float64(time.Second) * (float64(expires) / float64(targetExpiresPerSecond))
		// If leases are extended by n seconds, leases n seconds ahead of the
		// base window should be extended by only one second.
		rateDelay -= float64(remaining - baseWindow)
		delay := time.Duration(rateDelay)
		nextWindow = baseWindow + delay
		l.refresh(delay + extend)
		item := &LeaseWithTime{id: l.ID, time: l.expiry}
		le.leaseExpiredNotifier.RegisterOrUpdate(item)
		le.scheduleCheckpointIfNeeded(l)
	}
}

func (le *lessor) Demote() {
	le.mu.Lock()
	defer le.mu.Unlock()

	// set the expiries of all leases to forever
	for _, l := range le.leaseMap {
		l.forever()
	}

	le.clearScheduledLeasesCheckpoints()
	le.clearLeaseExpiredNotifier()

	if le.demotec != nil {
		close(le.demotec)
		le.demotec = nil
	}
}
```

调用点不在 `raftReadyHandler.updateLeadership`（那里只调 `Demote` / `compactor.Pause` / `Resume`），而是 apply 空 entry 时：

```go
	// raft state machine may generate noop entry when leader confirmation.
	// skip it in advance to avoid some potential bug in the future
	if len(e.Data) == 0 {
		s.firstCommitInTerm.Notify()

		// promote lessor when the local member is leader and finished
		// applying all entries from the last term.
		if s.isLeader() {
			s.lessor.Promote(s.Cfg.ElectionTimeout())
		}
		return
	}
```

这个 noop 同时触发 [read](/docs/CS/Framework/etcd/read.md) 的 `FirstCommitInTermNotify`——新 leader 在本 term 首次提交前既不能答线性读，也不能真正接管 lease。

## Checkpoint and Feature Gates

checkpoint 的作用是让 leader 把 lease 的剩余 TTL 经 Raft 同步给其他成员，使新 leader 在 `Promote` 时不必总是按完整 TTL 重新计算。它减少 leader 切换带来的额外续期，但保存的是剩余额度快照，不是停机前仍在走的绝对 deadline。

### Feature Gate Defaults

3.7.4 的相关 gate 默认值如下：

| gate | 默认 | 级别 | 实际作用 |
| :--- | :--- | :--- | :--- |
| `LeaseCheckpoint` | false | alpha | 安装 checkpointer，启用周期性 checkpoint 的调度与 Raft 提交 |
| `LeaseCheckpointPersist` | false | alpha | 强制持久化 `remainingTTL`；cluster version ≥ 3.6 时即使它为 false 也会持久化 |
| `FastLeaseKeepAlive` | **true** | beta | leader 续期命中内存 lease 时跳过 applied-index 等待，不保证端到端延迟必然降低 |
| `PriorityRequest` | false | alpha | 只把 `LeaseRevoke` 的 overload admission gap 从 5000 放宽到 10000，不重排 Raft / apply |

源码默认表为：

```go
var DefaultEtcdServerFeatureGates = map[featuregate.Feature]featuregate.FeatureSpec{
	StopGRPCServiceOnDefrag:      {Default: false, PreRelease: featuregate.Alpha},
	InitialCorruptCheck:          {Default: false, PreRelease: featuregate.Alpha},
	CompactHashCheck:             {Default: false, PreRelease: featuregate.Alpha},
	TxnModeWriteWithSharedBuffer: {Default: true, PreRelease: featuregate.Beta},
	LeaseCheckpoint:              {Default: false, PreRelease: featuregate.Alpha},
	LeaseCheckpointPersist:       {Default: false, PreRelease: featuregate.Alpha},
	SetMemberLocalAddr:           {Default: false, PreRelease: featuregate.Alpha},
	FastLeaseKeepAlive:           {Default: true, PreRelease: featuregate.Beta},
	PriorityRequest:              {Default: false, PreRelease: featuregate.Alpha},
}
```

因此不能把「checkpoint 功能存在」或「v3.6+ 自动持久化」写成「周期性 checkpoint 默认开启」。默认配置下 `LeaseCheckpoint=false`，`SetCheckpointer` 不会被调用，`scheduleCheckpointIfNeeded` 也会因 `cp==nil` 直接返回。

### Checkpoint Heap and Raft Path

`lessor` 有独立的 `leaseCheckpointHeap LeaseQueue`，与 `leaseExpiredNotifier` 不是同一个堆。这里没有按 lease ID 去重的 map；`scheduleCheckpointIfNeeded` 在 checkpointer 已安装且剩余额度大于 checkpoint interval 时直接 `heap.Push`：

```go
func (le *lessor) scheduleCheckpointIfNeeded(lease *Lease) {
	if le.cp == nil {
		return
	}

	if lease.getRemainingTTL() > int64(le.checkpointInterval.Seconds()) {
		if le.lg != nil {
			le.lg.Debug("Scheduling lease checkpoint",
				zap.Int64("leaseID", int64(lease.ID)),
				zap.Duration("intervalSeconds", le.checkpointInterval),
			)
		}
		heap.Push(&le.leaseCheckpointHeap, &LeaseWithTime{
			id:   lease.ID,
			time: time.Now().Add(le.checkpointInterval),
		})
	}
}

func (le *lessor) findDueScheduledCheckpoints(checkpointLimit int) []*pb.LeaseCheckpoint {
	if le.cp == nil {
		return nil
	}

	now := time.Now()
	var cps []*pb.LeaseCheckpoint
	for le.leaseCheckpointHeap.Len() > 0 && len(cps) < checkpointLimit {
		lt := le.leaseCheckpointHeap[0]
		if lt.time.After(now) /* lt.time: next checkpoint time */ {
			return cps
		}
		heap.Pop(&le.leaseCheckpointHeap)
		var l *Lease
		var ok bool
		if l, ok = le.leaseMap[lt.id]; !ok {
			continue
		}
		if !now.Before(l.expiry) {
			continue
		}
		remainingTTL := int64(math.Ceil(l.expiry.Sub(now).Seconds()))
		if remainingTTL >= l.ttl {
			continue
		}
		if le.lg != nil {
			le.lg.Debug("Checkpointing lease",
				zap.Int64("leaseID", int64(lt.id)),
				zap.Int64("remainingTTL", remainingTTL),
			)
		}
		cps = append(cps, &pb.LeaseCheckpoint{ID: int64(lt.id), Remaining_TTL: remainingTTL})
	}
	return cps
}
```

到期项被 `heap.Pop` 后，如果 lease 已删除、已经过期，或当前剩余 TTL 已等于完整 TTL（例如刚续期），就跳过而不提交。重复或失效的 checkpoint 项因此是 lazy cleanup，不会在 Renew / Revoke 时立即从堆中删掉。

`checkpointScheduledLeases` 由主循环调用，外层限制每轮 `leaseCheckpointRate/2` 次 Raft 提交，内层 `maxLeaseCheckpointBatchSize` 限制每个请求的 checkpoint 条数；不足一个 batch 就结束本轮：

```go
func (le *lessor) checkpointScheduledLeases() {
	// rate limit
	for i := 0; i < leaseCheckpointRate/2; i++ {
		var cps []*pb.LeaseCheckpoint

		le.mu.Lock()
		if le.isPrimary() {
			cps = le.findDueScheduledCheckpoints(maxLeaseCheckpointBatchSize)
		}
		le.mu.Unlock()

		if len(cps) != 0 {
			if err := le.cp(context.Background(), &pb.LeaseCheckpointRequest{Checkpoints: cps}); err != nil {
				return
			}
		}
		if len(cps) < maxLeaseCheckpointBatchSize {
			return
		}
	}
}
```

`LeaseCheckpoint` gate 开启后，`EtcdServer` 安装的 checkpointer 会先确认 leadership，再把 checkpoint 包装成内部 Raft 请求：

```go
	if srv.FeatureEnabled(features.LeaseCheckpoint) {
		// setting checkpointer enables lease checkpoint feature.
		srv.lessor.SetCheckpointer(func(ctx context.Context, cp *pb.LeaseCheckpointRequest) error {
			if !srv.ensureLeadership() {
				srv.lg.Warn("Ignore the checkpoint request because current member isn't a leader",
					zap.Uint64("local-member-id", uint64(srv.MemberID())))
				return lease.ErrNotPrimary
			}

			srv.raftRequest(ctx, &pb.InternalRaftRequest{LeaseCheckpoint: cp})
			return nil
		})
	}
```

正常成功路径上 `raftRequest` 等待请求 apply 后返回；所有成员都在 apply 层逐条调用 `Lessor.Checkpoint`：

```go
func (a *applierV3backend) LeaseCheckpoint(lc *pb.LeaseCheckpointRequest) (*pb.LeaseCheckpointResponse, error) {
	for _, c := range lc.Checkpoints {
		err := a.options.Lessor.Checkpoint(lease.LeaseID(c.ID), c.Remaining_TTL)
		if err != nil {
			return &pb.LeaseCheckpointResponse{Header: a.newHeader()}, err
		}
	}
	return &pb.LeaseCheckpointResponse{Header: a.newHeader()}, nil
}
```

要注意上述 checkpointer 回调没有把 `raftRequest` 的 error 返回给 lessor，而是直接返回 nil；所以不能仅凭 `cp` 返回 nil 推断 checkpoint 一定提交成功。

`Checkpoint` 只更新 `remainingTTL`，不直接改变 leader 当前的 `expiry`；是否写 backend 由 `shouldPersistCheckpoints` 决定，primary 还会调度下一次 checkpoint：

```go
func (le *lessor) Checkpoint(id LeaseID, remainingTTL int64) error {
	le.mu.Lock()
	defer le.mu.Unlock()

	if l, ok := le.leaseMap[id]; ok {
		// when checkpointing, we only update the remainingTTL, Promote is responsible for applying this to lease expiry
		l.remainingTTL = remainingTTL
		if le.shouldPersistCheckpoints() {
			l.persistTo(le.b)
		}
		if le.isPrimary() {
			// schedule the next checkpoint as needed
			le.scheduleCheckpointIfNeeded(l)
		}
	}
	return nil
}

func (le *lessor) shouldPersistCheckpoints() bool {
	cv := le.cluster.Version()
	return le.checkpointPersist || (cv != nil && greaterOrEqual(*cv, version.V3_6))
}
```

### Renewal Clearing

Renew 发现已有 `remainingTTL` 且 checkpointer 已安装时，会先提交 `Remaining_TTL=0`，让所有成员退回完整 TTL 语义：

```go
	// Clear remaining TTL when we renew if it is set
	clearRemainingTTL := le.cp != nil && l.remainingTTL > 0

	le.mu.RUnlock()
	if l.expired() {
		select {
		// A expired lease might be pending for revoking or going through
		// quorum to be revoked. To be accurate, renew request must wait for the
		// deletion to complete.
		case <-l.revokec:
			return -1, ErrLeaseNotFound
		// The expired lease might fail to be revoked if the primary changes.
		// The caller will retry on ErrNotPrimary.
		case <-demotec:
			return -1, ErrNotPrimary
		case <-le.stopC:
			return -1, ErrNotPrimary
		}
	}

	// gofail: var beforeCheckpointInLeaseRenew struct{}

	// Clear remaining TTL when we renew if it is set
	// By applying a RAFT entry only when the remainingTTL is already set, we limit the number
	// of RAFT entries written per lease to a max of 2 per checkpoint interval.
	if clearRemainingTTL {
		if err := le.cp(context.Background(), &pb.LeaseCheckpointRequest{Checkpoints: []*pb.LeaseCheckpoint{{ID: int64(l.ID), Remaining_TTL: 0}}}); err != nil {
			return -1, err
		}
	}
```

清空 checkpoint 后，leader 再刷新 `expiry` 并更新过期堆。`Remaining_TTL=0` 表示「未设置」，`getRemainingTTL()` 会退回完整 `ttl`；这也把普通续期重新变成「每次续期重置完整 TTL」。旧 checkpoint 堆项不会立即删除，而是在到期时由 `findDueScheduledCheckpoints` 跳过；apply `Checkpoint(0)` 时，primary 会按完整 TTL 是否大于 interval 再安排下一次 checkpoint。

### Recovery and Persistence

lease bucket 保存 ID、TTL 与 `RemainingTTL`：

```go
func (l *Lease) persistTo(b backend.Backend) {
	lpb := leasepb.Lease{ID: int64(l.ID), TTL: l.ttl, RemainingTTL: l.remainingTTL}
	tx := b.BatchTx()
	tx.LockInsideApply()
	defer tx.Unlock()
	schema.MustUnsafePutLease(tx, &lpb)
}
```

启动恢复时先重建 lessor，再让 MVCC 恢复 key 与 lease 的关联。恢复出的 lease 先把 `expiry` 设为 `forever`，并读回 `remainingTTL`；真正的到期时间要等 `Promote` 才计算：

```go
func (le *lessor) initAndRecover() {
	tx := le.b.BatchTx()

	tx.LockOutsideApply()
	schema.UnsafeCreateLeaseBucket(tx)
	lpbs := schema.MustUnsafeGetAllLeases(tx)
	tx.Unlock()
	for _, lpb := range lpbs {
		ID := LeaseID(lpb.ID)
		if lpb.TTL < le.minLeaseTTL {
			lpb.TTL = le.minLeaseTTL
		}
		le.leaseMap[ID] = &Lease{
			ID:  ID,
			ttl: lpb.TTL,
			// itemSet will be filled in when recover key-value pairs
			// set expiry to forever, refresh when promoted
			itemSet:      make(map[LeaseItem]struct{}),
			expiry:       forever,
			revokec:      make(chan struct{}),
			remainingTTL: lpb.RemainingTTL,
		}
	}
	le.leaseExpiredNotifier.Init()
	heap.Init(&le.leaseCheckpointHeap)

	le.b.ForceCommit()
}
```

lease bucket 不保存 attached-key 列表；MVCC 恢复扫描 revision 记录时重建 `keyToLease`，再逐个重新 `Attach`：

```go
	for key, lid := range keyToLease {
		if s.le == nil {
			tx.RUnlock()
			panic("no lessor to attach lease")
		}
		err := s.le.Attach(lid, []lease.LeaseItem{{Key: key}})
		if err != nil {
			s.lg.Error(
				"failed to attach a lease",
				zap.String("lease-id", fmt.Sprintf("%016x", lid)),
				zap.Error(err),
			)
		}
	}
```

`shouldPersistCheckpoints` 的条件是 `checkpointPersist || clusterVersion >= 3.6`：v3.6+ 即使 `LeaseCheckpointPersist=false` 也会在 checkpoint apply 时写 backend；v3.5 或版本未知时只有显式 gate 才写。`server/embed/config.go` 中「只开 LeaseCheckpoint、不开 Persist」的 Warn 只检查两个 gate，不能据此否定 v3.6+ 的运行时自动持久化；反过来，单独开启 `LeaseCheckpointPersist` 会在 `Validate()` 直接报错。

checkpoint 间隔由 `LeaseCheckpointInterval` 配置，为 0 时 fallback 到 `defaultLeaseCheckpointInterval=5m`；TTL 不大于 interval 的 lease 不会进入 checkpoint 堆。恢复后如果没有有效 checkpoint，`Promote` 会使用完整 TTL；有 checkpoint 时使用最近一次剩余额度，从而降低切换或重启造成的 TTL 重置。

### Cooperation with Naming

[naming（服务发现）](/docs/CS/Framework/etcd/naming.md) 里 endpoint 注册可以 `clientv3.WithLease(leaseID)`——把业务实例地址挂到一个 lease 上。实例进程挂了、lease 不再续期，endpoint 自动从 etcd 消失，消费方 Watch 到 Delete 摘掉实例。这里 lease 同时充当了「服务健康检查」：lease 活着 = 实例活着。

## Common Pitfalls

- `LeaseTimeToLive` / `LeaseKeepAlive` 不在 `server/lease.Lessor` 接口里；它们在 `etcdserver.Lessor` 与 gRPC 接入层，按层找接口才不会扑空。
- 过期重试间隔不是固定 3s：3s 只是 lessor fallback，正常 `EtcdServer` 传 `ReqTimeout()`，embed 默认约 7s。
- 别把 `minLeaseTTL` 当常量，也不要把公式写成未截断的浮点乘法：它是运行时字段，先做整数除法 `(3*ElectionTicks)/2`，再乘 heartbeat 并向上取整到秒。
- `expireExists` 不是整体 O(1)：只有堆顶检查是 O(1)，续期 / 重试的 `heap.Fix` 与 stale 项的 `heap.Pop` 都是 O(logN)。
- checkpoint 生成默认关闭，但 v3.6+ 的 checkpoint 持久化自动开启；`embed.Config` / `ServerConfig` 没有 `EnableLeaseCheckpoint` 字段，应使用 `LeaseCheckpoint` feature gate，且 `LeaseCheckpointPersist` 不能单独开。
- `PriorityRequest` 只放宽 `LeaseRevoke` 的提案前 overload admission，不改变 Raft / apply 排序。
- `FastLeaseKeepAlive` 默认开启只表示命中内存的续期跳过 applied-index 等待，不能据此断言端到端延迟必然更低。
- `MaxLeaseTTL` 是导出常量 `9000000000`；TTL 超限在 `Grant` 报 `ErrLeaseTTLTooLarge`，过短则静默钳制。
- lease 活着 ≠ key 活着：lease 表达的是过期删除关系，不阻止显式 Delete，也不保证 key 已成功创建。

## Links

- [etcd Core Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [MVCC: The Multiversion State Machine](/docs/CS/Framework/etcd/MVCC.md)
- [etcd in Comparison: ZooKeeper, Nacos and Consul](/docs/CS/Framework/etcd/compare.md)
- [Concurrency Primitives](/docs/CS/Framework/etcd/concurrency.md)
- [etcd](/docs/CS/Framework/etcd/etcd.md)
- [etcd clientv3: Connection Management, Retry and Authentication](/docs/CS/Framework/etcd/client.md)

## References

1. [etcd v3.7.4 源码（server/lease/lessor.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/lease/lessor.go)
2. [etcd v3.7.4 源码（server/lease/lease.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/lease/lease.go)
3. [etcd v3.7.4 源码（server/lease/lease_queue.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/lease/lease_queue.go)
4. [etcd v3.7.4 源码（server/features/etcd_features.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/features/etcd_features.go)
5. [etcd v3.7.4 源码（server/config/config.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/config/config.go)
6. [etcd v3.7.4 源码（server/embed/config.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/config.go)
7. [etcd v3.7.4 源码（server/embed/etcd.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/etcd.go)
8. [etcd v3.7.4 源码（server/etcdserver/server.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/server.go)
9. [etcd v3.7.4 源码（server/etcdserver/v3_server.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/v3_server.go)
10. [etcd v3.7.4 源码（server/etcdserver/util.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/util.go)
11. [etcd v3.7.4 源码（server/etcdserver/apply/backend.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/apply/backend.go)
12. [etcd v3.7.4 源码（server/etcdserver/api/v3rpc/lease.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v3rpc/lease.go)
13. [etcd v3.7.4 源码（server/etcdserver/api/v3rpc/quota.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v3rpc/quota.go)
14. [etcd v3.7.4 源码（client/v3/lease.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/lease.go)
15. [etcd v3.7.4 源码（client/v3/op.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/op.go)
