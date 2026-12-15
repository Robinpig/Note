# MVCC: The Multiversion State Machine

## Introduction

etcd v3 不是“把全部数据加载进内存”的内存数据库。它把**用户 key 的 revision 代际索引**放在内存，把**每个 revision 的完整 `mvccpb.KeyValue`** 持久化在 backend 的 bbolt 文件中；尚未提交的 backend 写缓冲还会叠加在 bbolt 视图之上。内存占用主要由 key、revision 链表、索引和缓冲决定，而不是全部历史 value。

etcd v2 则是内存数据库：整个 store 由大锁保护，持久化主要依赖把内存状态序列化为快照。它的读写锁竞争明显，watch 又只保留固定长度的历史事件窗口；写请求较多或网络抖动时，窗口淘汰会迫使客户端重新全量拉取。v3 用 MVCC 同时解决了历史版本、多 key 事务和 watch 回放问题。

> [!NOTE]
> 本篇以 **etcd 3.7.4**（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`）为源码基线。跨模块的 `Propose → Raft → Apply → MVCC` 顺序见 [Core_Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)；这里只展开状态机内部的数据模型、事务与可见性边界。

## Components

MVCC 把一次键空间变更拆成四种职责：

| 组件 | 保存什么 | 不负责什么 |
| :--- | :--- | :--- |
| `store` | `currentRev`、`compactMainRev`、事务生命周期与 revision 分配 | Raft 日志复制、客户端等待 |
| `treeIndex` | 用户 key 到 revision 代际的 B-tree 索引，以及每个 key 的 generation / revision 链表 | 不保存完整历史 value，也不是磁盘指针表 |
| `backend` | bbolt 中的 revision → 完整 `mvccpb.KeyValue`，以及尚未提交的写缓冲 | 不替 Raft 决定提交顺序 |
| `watchableStore` | watcher 分组、最新事件发布、历史回放与 victim 重试 | 不改变 MVCC 的原子提交边界 |

用户数据位于 backend 的 `key` bucket：**磁盘 key 是 revision，磁盘 value 是完整的 `mvccpb.KeyValue`**。`meta` bucket 保存 compact、consistent index 等元数据；lease、alarm、member、auth 等模块也写入同一个 bbolt 文件，但使用各自的 bucket。

## Revision Model

![MVCC 版本轴](img/etcd-mvcc-revision.svg)

图读法：上半是版本怎么编号（一个 main 加一串 sub），下半是写到哪一步才算数（四个「提交」不是同一件事）。读路径与写路径共用同一根轴，所以历史读必须保存全局 revision，而不是某个 key 的 `ModRevision`。

一次原子事务只推进一次 main revision；同一事务中的多个变更使用 sub 排序：

```text
Raft entry  ──apply──>  MVCC write txn  ──>  main = currentRev + 1
                                          sub = 0, 1, 2, ...
```

- `revision` 在 **apply 阶段**分配，不在 API 或 Propose 阶段分配。
- 空 store 恢复后 `currentRev = 1`、`compactMainRev = -1`，因此第一次写得到 `(2, 0)`。
- 一个 Txn 修改 3 个 key，它们共享 main，sub 依次为 `0/1/2`；没有实际变更的 Txn 不推进 `currentRev`。
- `sub` 是存储层事务内顺序，不直接暴露在 `KeyValue.ModRevision` 中；后者只表示 main revision。

正常 revision 编码为 `main(8, big-endian) + '_' + sub(8, big-endian)`，共 17 字节；tombstone 在尾部追加 `'t'`，共 18 字节。编码细节见 [boltdb](/docs/CS/Framework/etcd/boltdb.md)。

## Revision, currentRev and resourceVersion

这些概念都带“版本”语义，但作用域不同：

| 概念 | 来源 | 准确含义 |
| :--- | :--- | :--- |
| `Revision{Main, Sub}` | MVCC 内部 | 对存储层变更全排序；同一 Main 的多个 Sub 属于一个原子事务 |
| `currentRev` | `store` | 最后一个已完成事务的 main revision；写事务的 `beginRev + 1` 是下一个 Main |
| `compactMainRev` | `store` | 当前可读取的历史下界；请求 revision 小于它才返回 `ErrCompacted` |
| `RangeRequest.Revision` | v3 API | 读取点，只使用 Main；`<= 0` 表示 newest，client-v3 对应 `WithRev` |
| `ResponseHeader.Revision` | v3 API | 请求执行时的 KV store revision；普通读返回读快照的 `currentRev`，不是被读取 key 的 `ModRevision` |
| `KeyValue.ModRevision` | `mvccpb.KeyValue` | 某个 key 最近一次修改的 Main；`CreateRevision` 与 `Version` 只描述该 key 当前 generation |
| `resourceVersion` | 上层抽象 | etcd v3 API 没有这个字段；若调用方这样命名，通常是在保存 etcd revision，不能直接等同于单个 key 的 `ModRevision` |

因此，历史读应保存**全局 revision**，而不是只保存某个 key 的 `ModRevision`。一个 key 的 `ModRevision` 可以作为全局时间轴上的一个 Main 使用，但它不表示该 key 创建时的 revision，也不表示整个 store 的当前 revision。watch 的 `StartRevision` 是 inclusive 的事件起点，同样使用 Main；progress 响应的 header 表示进度，后续事件 revision 更高。

API 到 MVCC 的映射是直接透传，响应 header 则来自 `RangeResult.Rev`：

```go
// server/etcdserver/txn/range.go
ro := mvcc.RangeOptions{
	Limit:          limit,
	Rev:            r.Revision,
	CountOnly:      r.CountOnly,
	FastKeysOnly:   r.KeysOnly && r.SortTarget != pb.RangeRequest_VALUE,
	WithTotalCount: withTotalCount,
}

rr, err := txnRead.Range(ctx, r.Key, mkGteRange(r.RangeEnd), ro)
if err != nil {
	return nil, err
}
```

```go
// server/etcdserver/txn/range.go
resp.Header.Revision = rr.Rev
resp.Count = int64(rr.Count)
resp.Kvs = make([]*mvccpb.KeyValue, len(rr.KVs))
```

`treeIndex` 与 backend 的分工也按这个时间轴展开：用户 key / 前缀查询先由内存 B-tree 选出 revision，再由 backend 按该 revision 取完整 `KeyValue`；watch 历史回放则直接按 backend 的 revision 区间扫描。backend 保存的是每个 revision 的完整值，不是相对上一版本的增量。apply 入口与配额检查见 [request](/docs/CS/Framework/etcd/request.md)。

> 版本基线：etcd 3.7.4（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`，Go 1.26）。以下片段均取自该 tag。

## Why MVCC Replaced v2

etcd v2 是整库大锁的内存数据库，读锁与写锁互相阻塞；watch 依赖滑动窗口，容量固定 1000，写多或网络抖动时事件丢失，client 只能全量拉取，进而产生 expensive request 甚至雪崩。3.7.4 已移除 v2 HTTP/active 数据面，但仍保留 `v2store`、`EventHistory` 与 snapshot 兼容代码；`EventHistory` 就是那个环形窗口：

```go
type EventHistory struct {
	Queue      eventQueue
	StartIndex uint64
	LastIndex  uint64
	rwl        sync.RWMutex
}
```

窗口容量由 `newWatchHub(1000)` 固定；`addEvent` 把新事件插进队列后更新 `StartIndex` / `LastIndex`，超出容量即淘汰最旧事件。v3 把历史版本落到 bbolt，watch 可以在**未被 compaction 截断的区间内**从指定 revision 回放到当前 revision，不再受固定 1000 条窗口限制；一旦起点早于 `compactMainRev`，仍会收到 compaction 错误。

## Revision and Bucket Key

`Revision` 是 `(Main, Sub)` 二元组；`BucketKey` 在它之上加一个 `tombstone` 标志。bbolt 的 key 就是编码后的 `BucketKey`：

```go
type Revision struct {
	// Main is the main revision of a set of changes that happen atomically.
	Main int64
	// Sub is the sub revision of a change in a set of changes that happen
	// atomically. Each change has different increasing sub revision in that
	// set.
	Sub int64
}

func (a Revision) GreaterThan(b Revision) bool {
	if a.Main > b.Main {
		return true
	}
	if a.Main < b.Main {
		return false
	}
	return a.Sub > b.Sub
}
```

`BucketKey` 在 `Revision` 上增加删除标记：

```go
// BucketKey indicates modification of the key-value space.
// The set of changes that share same main revision changes the key-value space atomically.
type BucketKey struct {
	Revision
	tombstone bool
}
```

写入 backend 时按固定位置编码；普通 revision 为 17 字节，tombstone 再追加一个字节：

```go
func BucketKeyToBytes(rev BucketKey, bytes []byte) []byte {
	binary.BigEndian.PutUint64(bytes, uint64(rev.Main))
	bytes[8] = '_'
	binary.BigEndian.PutUint64(bytes[9:], uint64(rev.Sub))
	if rev.tombstone {
		switch len(bytes) {
		case revBytesLen:
			bytes = append(bytes, markTombstone)
		case markedRevBytesLen:
			bytes[markBytePosition] = markTombstone
		}
	}
	return bytes
}
```

- `CreateRevision` 在当前 generation 首次创建时确定，后续更新沿用。
- `ModRevision` 是最后一次修改的 main revision。
- `Version` 在同一 generation 内逐次递增；delete 后重新创建会从 1 开始。
- delete 事件的 `KeyValue` 只带 key 与修改 revision，不保留原 value；`PrevKv` 是否返回由请求选项决定。

## Read Path

`store.Read` 在打开读事务时快照 `firstRev = compactMainRev` 与 `rev = currentRev`。只读请求使用 `ConcurrentReadTx()` 复制读缓冲；写事务内部的读使用共享 buffer，避免额外复制。两种模式都从打开到 `End` 持有 `store.mu.RLock()`：

```go
// server/storage/mvcc/kvstore_txn.go
func (s *store) Read(mode ReadTxMode, trace *traceutil.Trace) TxnRead {
	s.mu.RLock()
	s.revMu.RLock()
	// For read-only workloads, we use shared buffer by copying transaction read buffer
	// for higher concurrency with ongoing blocking writes.
	// For write/write-read transactions, we use the shared buffer
	// rather than duplicating transaction read buffer to avoid transaction overhead.
	var tx backend.ReadTx
	if mode == ConcurrentReadTxMode {
		tx = s.b.ConcurrentReadTx()
	} else {
		tx = s.b.ReadTx()
	}

	tx.RLock() // RLock is no-op. concurrentReadTx does not need to be locked after it is created.
	firstRev, rev := s.compactMainRev, s.currentRev
	s.revMu.RUnlock()
	return newMetricsTxnRead(&storeTxnRead{storeTxnCommon{s, tx, firstRev, rev, trace}, tx})
}
```

读取分四步：

1. 请求 revision 大于快照 `currentRev` 时返回 `ErrFutureRev`；`rev <= 0` 先归一为快照 `currentRev`。
2. `rangeKeys` 用归一后的 revision 与**实时的 `tr.s.compactMainRev`** 比较；只有 `rev < compactMainRev` 才返回 `ErrCompacted`，等于 compaction 点仍可读。
3. `treeIndex` 按用户 key 范围和目标 revision 选出每个 key 对应的 revision，backend 再按 revision 取完整 value。
4. `RangeResult.Rev` 始终返回读事务打开时的 `curRev`，所以历史读的响应 header 也不等于请求 revision 或返回 key 的 `ModRevision`。

```go
// server/storage/mvcc/kvstore_txn.go（连续节选，截止到 compaction 检查）
func (tr *storeTxnCommon) Range(ctx context.Context, key, end []byte, ro RangeOptions) (r *RangeResult, err error) {
	return tr.rangeKeys(ctx, key, end, tr.Rev(), ro)
}

func (tr *storeTxnCommon) rangeKeys(ctx context.Context, key, end []byte, curRev int64, ro RangeOptions) (*RangeResult, error) {
	rev := ro.Rev
	if rev > curRev {
		return &RangeResult{KVs: nil, Count: -1, Rev: curRev}, ErrFutureRev
	}
	if rev <= 0 {
		rev = curRev
	}
	if rev < tr.s.compactMainRev {
		return &RangeResult{KVs: nil, Count: -1, Rev: 0}, ErrCompacted
	}
```

关键区别是：`FirstRev()` 返回打开事务时的快照，但 `rangeKeys` 没有用它做 compaction 判断，而是每次读取 `tr.s.compactMainRev`。与此同时，公开的 `store.Compact` 在推进水位前获取 `store.mu.Lock()`，读事务直到 `End` 都持有 `store.mu.RLock()`，所以正常 compaction 会等待已打开的读事务结束，而不是在一个长读事务中途推进水位。不能把“字段读取是实时的”误解为“长读期间水位可以任意变化”；准确实现同时包含字段选择与锁调度两层。

backend 的 `UnsafeRange` 先查写缓冲，未命中再查 bbolt，并合并结果；单 key 查询强制 `limit = 1`，避免缓冲与磁盘中的同一记录重复：

```go
// server/storage/backend/read_tx.go
func (baseReadTx *baseReadTx) UnsafeRange(bucketType Bucket, key, endKey []byte, limit int64) ([][]byte, [][]byte) {
	if endKey == nil {
		// forbid duplicates for single keys
		limit = 1
	}
	if limit <= 0 {
		limit = math.MaxInt64
	}
	if limit > 1 && !bucketType.IsSafeRangeBucket() {
		panic("do not use unsafeRange on non-keys bucket")
	}
	keys, vals := baseReadTx.buf.Range(bucketType, key, endKey, limit)
	if int64(len(keys)) == limit {
		return keys, vals
	}

	// find/cache bucket
	bn := bucketType.ID()
	baseReadTx.txMu.RLock()
	bucket, ok := baseReadTx.buckets[bn]
	baseReadTx.txMu.RUnlock()
	lockHeld := false
	if !ok {
		baseReadTx.txMu.Lock()
		lockHeld = true
		bucket = baseReadTx.tx.Bucket(bucketType.Name())
		baseReadTx.buckets[bn] = bucket
	}

	// ignore missing bucket since may have been created in this batch
	if bucket == nil {
		if lockHeld {
			baseReadTx.txMu.Unlock()
		}
		return keys, vals
	}
	if !lockHeld {
		baseReadTx.txMu.Lock()
	}
	c := bucket.Cursor()
	baseReadTx.txMu.Unlock()

	k2, v2 := unsafeRange(c, key, endKey, limit-int64(len(keys)))
	return append(k2, keys...), append(v2, vals...)
}
```

`concurrentReadTx` 的 `RLock` 是空操作，`RUnlock` 通过 `txWg.Done()` 释放对旧 bbolt read transaction 的引用；复制 buffer 让它不必长期持有共享 `readTx.mu`：

```go
// server/storage/backend/read_tx.go
type concurrentReadTx struct {
	baseReadTx
}

func (rt *concurrentReadTx) Lock()   {}
func (rt *concurrentReadTx) Unlock() {}

// RLock is no-op. concurrentReadTx does not need to be locked after it is created.
func (rt *concurrentReadTx) RLock() {}

// RUnlock signals the end of concurrentReadTx.
func (rt *concurrentReadTx) RUnlock() { rt.txWg.Done() }
```

```go
// server/storage/mvcc/kvstore_txn.go
func (tr *storeTxnRead) End() {
	tr.tx.RUnlock() // RUnlock signals the end of concurrentReadTx.
	tr.s.mu.RUnlock()
}
```

这里有两个容易混淆的“范围扫描”：**用户 key / 前缀查询**由 treeIndex 定位；**watch 历史回放**按 backend 的 revision 区间扫描。后者不是因为 revision 排序就能直接回答任意用户前缀查询。

## Write Path

写事务固定 `beginRev = currentRev`，并在 apply 路径锁住 backend batchTx：

```go
// server/storage/mvcc/kvstore_txn.go
func (s *store) Write(trace *traceutil.Trace) TxnWrite {
	s.mu.RLock()
	tx := s.b.BatchTx()
	tx.LockInsideApply()
	tw := &storeTxnWrite{
		storeTxnCommon: storeTxnCommon{s, tx, 0, 0, trace},
		tx:             tx,
		beginRev:       s.currentRev,
		changes:        make([]*mvccpb.KeyValue, 0, 4),
	}
	return newMetricsTxnWrite(tw)
}
```

`Put` 返回 `beginRev + 1`，实际变更在 `put` 中完成：旧 key 通过索引取回 `CreateRevision` / `Version` 与旧 lease，新 revision 使用 `(beginRev+1, len(changes))`，完整 `KeyValue` 序列化后写入 `schema.Key`，再更新 treeIndex 和 lease 关联：

```go
// server/storage/mvcc/kvstore_txn.go
func (tw *storeTxnWrite) Put(key, value []byte, lease lease.LeaseID) int64 {
	tw.put(key, value, lease)
	return tw.beginRev + 1
}
```

```go
// server/storage/mvcc/kvstore_txn.go
func (tw *storeTxnWrite) put(key, value []byte, leaseID lease.LeaseID) {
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

	ver = ver + 1
	kv := &mvccpb.KeyValue{
		Key:            key,
		Value:          value,
		CreateRevision: c,
		ModRevision:    rev,
		Version:        ver,
		Lease:          int64(leaseID),
	}

	d, err := proto.Marshal(kv)
	if err != nil {
		tw.storeTxnCommon.s.lg.Fatal(
			"failed to marshal mvccpb.KeyValue",
			zap.Error(err),
		)
	}

	tw.trace.Step("marshal mvccpb.KeyValue")
	tw.tx.UnsafeSeqPut(schema.Key, ibytes, d)
	tw.s.kvindex.Put(key, idxRev)
	tw.changes = append(tw.changes, kv)
	tw.trace.Step("store kv pair into bolt db")

	if oldLease == leaseID {
		tw.trace.Step("attach lease to kv pair")
		return
	}

	if oldLease != lease.NoLease {
		if tw.s.le == nil {
			panic("no lessor to detach lease")
		}
		err = tw.s.le.Detach(oldLease, []lease.LeaseItem{{Key: string(key)}})
		if err != nil {
			tw.storeTxnCommon.s.lg.Error(
				"failed to detach old lease from a key",
				zap.Error(err),
			)
		}
	}
	if leaseID != lease.NoLease {
		if tw.s.le == nil {
			panic("no lessor to attach lease")
		}
		err = tw.s.le.Attach(leaseID, []lease.LeaseItem{{Key: string(key)}})
		if err != nil {
			panic("unexpected error from lease Attach")
		}
	}
	tw.trace.Step("attach lease to kv pair")
}
```

delete 使用带 tombstone 标记的 revision key，value 只序列化 `Key`；随后调用 `kvindex.Tombstone` 开启新的 generation，并解除旧 lease：

```go
// server/storage/mvcc/kvstore_txn.go
func (tw *storeTxnWrite) delete(key []byte) {
	ibytes := NewRevBytes()
	idxRev := newBucketKey(tw.beginRev+1, int64(len(tw.changes)), true)
	ibytes = BucketKeyToBytes(idxRev, ibytes)

	kv := &mvccpb.KeyValue{Key: key}

	d, err := proto.Marshal(kv)
	if err != nil {
		tw.storeTxnCommon.s.lg.Fatal(
			"failed to marshal mvccpb.KeyValue",
			zap.Error(err),
		)
	}

	tw.tx.UnsafeSeqPut(schema.Key, ibytes, d)
	err = tw.s.kvindex.Tombstone(key, idxRev.Revision)
	if err != nil {
		tw.storeTxnCommon.s.lg.Fatal(
			"failed to tombstone an existing key",
			zap.String("key", string(key)),
			zap.Error(err),
		)
	}
	tw.changes = append(tw.changes, kv)

	item := lease.LeaseItem{Key: string(key)}
	leaseID := tw.s.le.GetLease(item)

	if leaseID != lease.NoLease {
		err = tw.s.le.Detach(leaseID, []lease.LeaseItem{item})
		if err != nil {
			tw.storeTxnCommon.s.lg.Error(
				"failed to detach old lease from a key",
				zap.Error(err),
			)
		}
	}
}
```

整个事务的变更先累积在 `changes`，供 watch 在提交边界发布事件；空事务不会推进 `currentRev`。

## Commit Boundary

“提交”在 etcd 中至少有四层，不能混用：

| 边界 | 含义 | 保证 |
| :--- | :--- | :--- |
| Raft commit | entry 已被多数派复制，获得全局顺序 | 尚不代表本地状态机已应用 |
| MVCC `TxnWrite.End` | 解锁 backend 写事务并推进 `currentRev` | 同事务变更在本地对外原子可见 |
| backend batch commit | bbolt write transaction 真正提交 | 决定 backend 的持久状态；不等于 Raft WAL sync |
| Raft WAL sync | Raft log 在本地持久化 | 保证已提交日志可恢复；与 bbolt 提交是不同文件、不同阶段 |

普通 put 进入 backend 写缓冲，达到 batch limit 或后台 batch interval 到期才提交 bbolt。**只要本批存在 delete，就必须在解锁时提交**，否则后续请求可能从 bbolt 读到 stale value，破坏线性一致性。put 有覆盖在 bbolt 之上的读缓冲，delete 没有等价的安全读取路径。

```go
// server/storage/mvcc/kvstore_txn.go
func (tw *storeTxnWrite) End() {
	// only update index if the txn modifies the mvcc state.
	if len(tw.changes) != 0 {
		// hold revMu lock to prevent new read txns from opening until writeback.
		tw.s.revMu.Lock()
		tw.s.currentRev++
	}
	tw.tx.Unlock()
	if len(tw.changes) != 0 {
		tw.s.revMu.Unlock()
	}
	tw.s.mu.RUnlock()
}
```

watchable store 在底层 `TxnWrite.End()` **之前**调用 `notify`，并在整个过程中持有 watchable store 锁，避免异步发布方看到 revision 已推进但 watcher 状态尚未准备好的半完成状态：

```go
// server/storage/mvcc/watchable_store_txn.go
func (tw *watchableStoreTxnWrite) End() {
	changes := tw.Changes()
	if len(changes) == 0 {
		tw.TxnWrite.End()
		return
	}

	rev := tw.Rev() + 1
	evs := make([]*mvccpb.Event, len(changes))
	for i, change := range changes {
		evs[i] = &mvccpb.Event{Kv: changes[i]}
		if change.CreateRevision == 0 {
			evs[i].Type = mvccpb.Event_DELETE
			evs[i].Kv.ModRevision = rev
		} else {
			evs[i].Type = mvccpb.Event_PUT
		}
	}

	// end write txn under watchable store lock so the updates are visible
	// when asynchronous event posting checks the current store revision
	tw.s.mu.Lock()
	tw.s.notify(rev, evs)
	tw.TxnWrite.End()
	tw.s.mu.Unlock()
}
```

因此，watch 事件的产生与 MVCC 可见性属于同一个原子边界，但网络发送可以滞后；发送阻塞由 victim 机制处理，不回滚写事务。

## Restore

启动或恢复 backend 时，etcd 从 `key` bucket 按 revision 顺序扫描，解析完整 `mvccpb.KeyValue` 重建 treeIndex，并恢复 key 与 lease 的关联。历史 value 不是“相对上一版本的增量”，每个 revision 都保存独立完整的值。

恢复同时读取 finished / scheduled compact revision：

- `finishedCompact` 恢复逻辑压缩水位；若扫描到的最大 revision 更小，`currentRev` 不能低于它。
- 若上次在删除最新 tombstone 后、写入 finished 水位前崩溃，`scheduledCompact` 防止 revision 回退。
- `scheduledCompact > finishedCompact` 时重新调度压缩，继续完成上次未完成的工作。

## Put Example

普通 Put 响应的 `ResponseHeader.Revision` 是请求执行时的 store revision；返回 `KeyValue` 的 `CreateRevision` / `ModRevision` / `Version` 分别记录当前 generation 的创建、最近修改与修改次数。delete 事件只携带 key 与 `ModRevision`，不携带原 value 或 Version；同名 key 重新创建后 Version 从 1 开始。

<div style="text-align: center;">

![put](img/put-server.png)

</div>

<p style="text-align: center;">Fig.1. put</p>

一次 `put hello world` 的顺序是：

1. gRPC `KVServer` 完成鉴权、请求大小与配额检查，注册 request ID 对应的 waiter，然后向 Raft Propose。
2. Raft 将 entry 复制到多数派并提交；本节点按日志顺序 apply。
3. MVCC 此时才分配 `(main, sub)`，更新 backend 缓冲与 treeIndex，记录 `changes`。
4. watchable `End` 在锁内先 `notify`，再调用底层 `End` 推进 `currentRev`；随后返回 apply 路径并唤醒 waiter。
5. backend 按批处理策略提交；WAL / Raft 持久化与 snapshot 安全边界由上层协调。

NOSPACE 的一个关键细节是：quota applier 先执行 Put，再根据入口空间预算返回 `ErrNoSpace`，所以触发配额的写可能已经生效；NOSPACE Alarm 本身也要经 Raft apply，成员才进入拒绝后续写入的状态。请求超时同样只清理 waiter，不撤回已提交 entry。详细入口、限流和告警顺序见 [request](/docs/CS/Framework/etcd/request.md) 与 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)。

## Quota, Alarm and Compaction


bbolt 只有一个 `key` bucket 承载所有用户数据，etcd 不做分片。配额常量定义了软默认与建议上限：

```go
const (
	// DefaultQuotaBytes is the number of bytes the backend Size may
	// consume before exceeding the space quota.
	DefaultQuotaBytes = int64(2 * 1024 * 1024 * 1024) // 2GB
	// MaxQuotaBytes is the maximum number of bytes suggested for a backend
	// quota. A larger quota may lead to degraded performance.
	MaxQuotaBytes = int64(8 * 1024 * 1024 * 1024) // 8GB
)
```

超限不是单纯拒绝请求：接入层 `qa.check` 会发一条 `NOSPACE` alarm，经 Raft 同步并持久化；apply 路径每条命令都会检查告警并拒绝写入。因此**调大 `quota-backend-bytes` 不会立即恢复写入**，必须 `etcdctl alarm disarm`，详见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)。

compact 负责回收历史版本：它把过期 revision 从 `treeIndex` 与 bbolt 中裁掉，但只是把空间标记为 Free 供后续复用，**不会缩小 db 文件**；要真正回收磁盘得跑 defrag，它会重写整个 db，对服务影响较大，不建议在生产频繁执行。配额设为 `0` 走 2GB 默认，设为负数则禁用配额，可能让 db 失控。


## Links

- [compact（历史版本回收）](/docs/CS/Framework/etcd/compact.md)
- [lease（Put 时的 Attach / Detach）](/docs/CS/Framework/etcd/lease.md)
- [treeIndex（用户 key 与 revision 代际索引）](/docs/CS/Framework/etcd/treeIndex.md)
- [watch（事件发布、历史回放与 victim）](/docs/CS/Framework/etcd/watch.md)
- [raft（提案、提交与日志持久化）](/docs/CS/Framework/etcd/raft.md)
- [tuning（backend 配额与压缩参数）](/docs/CS/Framework/etcd/tuning.md)

## References


1. [etcd v3.7.4 源码（server/storage/mvcc/revision.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/revision.go)
2. [etcd v3.7.4 源码（server/storage/mvcc/index.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/index.go)
3. [etcd v3.7.4 源码（server/storage/mvcc/kvstore.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore.go)
4. [etcd v3.7.4 源码（server/storage/mvcc/kvstore_txn.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore_txn.go)
5. [etcd v3.7.4 源码（server/storage/backend/read_tx.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/read_tx.go)
6. [etcd v3.7.4 源码（server/storage/quota.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/quota.go)
