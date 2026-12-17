# TreeIndex

## Introduction

`treeIndex` 是 etcd v3 进程内的键索引模块：它用 Google 的 [btree](https://github.com/google/btree) 内存 B-tree 保存用户 key，并把每个 key 映射到多代 revision 信息。真正的 value 不在树里，而是由 backend 按 revision 保存完整 `mvccpb.KeyValue`；`treeIndex` 不是磁盘 value 的指针表。

> [!NOTE]
> 版本基线：etcd 3.7.4（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`，Go 1.26）。以下片段均取自该 tag。

几个从源码核实出来的反直觉点：

- **btree 在 3.7 已泛型化**：类型是 `*btree.BTree[*keyIndex]`，比较器是一个闭包 `aki.Less(bki)`，不再是非泛型的 `btree.BTree` 加 `Item` 接口。
- **revision 类型已大写导出**：3.7 里是 `Revision{Main, Sub}`、`RevToBytes`，旧的 `revision{main, sub}` / `revToBytes` 在 3.7 主仓库已不存在。
- **`Get` 不解释 `atRev == 0`**：MVCC 事务必须先把请求 revision 归一为 `currentRev`，再调用索引。
- **compaction 会删树节点**：`treeIndex.Compact` 不仅裁剪 generation，还会在 key 只剩空 generation 时执行 `ti.tree.Delete(keyi)`。

## In-Memory B-Tree

`treeIndex` 的结构定义在 `server/storage/mvcc/index.go`。注意锁、泛型树与 logger 三个字段——`Put` 写时持写锁、`Get` 读时持读锁，树本身不是并发安全的：

```go
type treeIndex struct {
	sync.RWMutex
	tree *btree.BTree[*keyIndex]
	lg   *zap.Logger
}

func newTreeIndex(lg *zap.Logger) index {
	return &treeIndex{
		tree: btree.New(32, func(aki *keyIndex, bki *keyIndex) bool {
			return aki.Less(bki)
		}),
		lg: lg,
	}
}
```

`btree.New` 的第一个参数 32 是节点的最小度（min degree），决定每个节点的关键字范围；第二个参数是泛型比较闭包。树里存的是 `*keyIndex`，即"一个用户 key 对应一个节点"，节点内部再挂多代 revision 链。

## Put and Get

`Put` 的逻辑很薄：先造一个只含 key 的探针 `keyi`，树里没有就 `put` 出新节点并插入，有就在原节点上 `put`。真正的版本追加在 `keyIndex.put` 里完成：

```go
func (ti *treeIndex) Put(key []byte, rev Revision) {
	keyi := &keyIndex{key: key}

	ti.Lock()
	defer ti.Unlock()
	okeyi, ok := ti.tree.Get(keyi)
	if !ok {
		keyi.put(ti.lg, rev.Main, rev.Sub)
		ti.tree.ReplaceOrInsert(keyi)
		return
	}
	okeyi.put(ti.lg, rev.Main, rev.Sub)
}
```

`Get` 只加读锁，然后转给 `unsafeGet`——后者用同一个探针取节点，命中则调 `keyi.get`，未命中返回 `ErrRevisionNotFound`：

```go
func (ti *treeIndex) Get(key []byte, atRev int64) (modified, created Revision, ver int64, err error) {
	ti.RLock()
	defer ti.RUnlock()
	return ti.unsafeGet(key, atRev)
}

func (ti *treeIndex) unsafeGet(key []byte, atRev int64) (modified, created Revision, ver int64, err error) {
	keyi := &keyIndex{key: key}
	if keyi = ti.keyIndex(keyi); keyi == nil {
		return Revision{}, Revision{}, 0, ErrRevisionNotFound
	}
	return keyi.get(ti.lg, atRev)
}
```

## Revision Normalization

`keyIndex.get` 只按给定 `atRev` 查找 generation 与 revision，没有 `atRev == 0` 的特判：

```go
func (ki *keyIndex) get(lg *zap.Logger, atRev int64) (modified, created Revision, ver int64, err error) {
	if ki.isEmpty() {
		lg.Panic(
			"'get' got an unexpected empty keyIndex",
			zap.String("key", string(ki.key)),
		)
	}
	g := ki.findGeneration(atRev)
	if g.isEmpty() {
		return Revision{}, Revision{}, 0, ErrRevisionNotFound
	}

	n := g.walk(func(rev Revision) bool { return rev.Main > atRev })
	if n != -1 {
		return g.revs[n], g.created, g.ver - int64(len(g.revs)-n-1), nil
	}

	return Revision{}, Revision{}, 0, ErrRevisionNotFound
}
```

因此直接调用 `treeIndex.Get(key, 0)` 不会表示“读最新”。`server/storage/mvcc/index_test.go` 的 `TestIndexGet` 也明确固定了这一行为：`atRev == 0` 返回 `ErrRevisionNotFound`。

归一化发生在 MVCC 事务层。`rangeKeys` 先把 `ro.Rev <= 0` 改成读事务快照的 `curRev`，再检查 compaction 下界并调用索引：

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

这里的 compaction 检查读取实时 `tr.s.compactMainRev`，不是事务打开时保存的 `tr.firstRev`；但正常 `store.Compact` 与读事务生命周期通过 `store.mu` 互斥，详见 MVCC 的读路径说明。

## Revisions and Range

范围查询的入口是 `Revisions`：精确查（`end==nil`）直接返回单个 revision；范围查走 `unsafeVisit` 按 key 升序遍历 B-tree，对每个命中的 `keyIndex` 取指定 revision：

```go
func (ti *treeIndex) Revisions(key, end []byte, atRev int64, limit int, withTotalCount bool) (revs []Revision, totalCount int) {
	ti.RLock()
	defer ti.RUnlock()

	if end == nil {
		rev, _, _, err := ti.unsafeGet(key, atRev)
		if err != nil {
			return nil, 0
		}
		return []Revision{rev}, 1
	}
	ti.unsafeVisit(key, end, func(ki *keyIndex) bool {
		reachedLimit := limit > 0 && len(revs) >= limit
		if reachedLimit && !withTotalCount {
			return false
		}
		if rev, _, _, err := ki.get(ti.lg, atRev); err == nil {
			if !reachedLimit {
				revs = append(revs, rev)
			}
			totalCount++
		}
		return true
	})
	return revs, totalCount
}
```

`limit` 与 `withTotalCount` 是 3.7 的签名——即使达到 limit，`withTotalCount=true` 仍会继续数完总数，这正是 `Range` 请求既要分页又要返回 `count` 的实现方式。

## keyIndex and Generations

树里的每个节点是 `keyIndex`：一个 key、最后修改的 `modified`、以及若干代 `generation`：

```go
type keyIndex struct {
	key         []byte
	modified    Revision // the main rev of the last modification
	generations []generation
}
```

```go
// generation contains multiple revisions of a key.
type generation struct {
	ver     int64
	created Revision // when the generation is created (put in first revision).
	revs    []Revision
}
```

删除会在当前代末尾追加 tombstone revision，再新建一个空代。之后重新 put 同名 key 会进入新代，`created` 重新设置，`ver` 从 1 开始：

```go
// tombstone puts a revision, pointing to a tombstone, to the keyIndex.
// It also creates a new empty generation in the keyIndex.
// It returns ErrRevisionNotFound when tombstone on an empty generation.
func (ki *keyIndex) tombstone(lg *zap.Logger, main int64, sub int64) error {
	if ki.isEmpty() {
		lg.Panic(
			"'tombstone' got an unexpected empty keyIndex",
			zap.String("key", string(ki.key)),
		)
	}
	if ki.generations[len(ki.generations)-1].isEmpty() {
		return ErrRevisionNotFound
	}
	ki.put(lg, main, sub)
	ki.generations = append(ki.generations, generation{})
	keysGauge.Dec()
	return nil
}
```

`findGeneration` 还负责“删除后尚未重建”的空档：如果目标 revision 落在某个 tombstone 之后、下一代创建之前，返回空 generation，`get` 最终返回 `ErrRevisionNotFound`。

## Index Compaction

`treeIndex.Compact` 返回 backend 删除时使用的 `keep` 集合，同时修改内存索引。它先浅克隆 B-tree 结构，再逐个 key 在 `treeIndex` 写锁内裁剪共享的 `keyIndex`；若该 key 已空，则从真实树中删除节点：

```go
func (ti *treeIndex) Compact(rev int64) map[Revision]struct{} {
	available := make(map[Revision]struct{})
	ti.lg.Info("compact tree index", zap.Int64("revision", rev))
	ti.Lock()
	clone := ti.tree.Clone()
	ti.Unlock()

	clone.Ascend(func(keyi *keyIndex) bool {
		// Lock is needed here to prevent modification to the keyIndex while
		// compaction is going on or revision added to empty before deletion
		ti.Lock()
		keyi.compact(ti.lg, rev, available)
		if keyi.isEmpty() {
			_, ok := ti.tree.Delete(keyi)
			if !ok {
				ti.lg.Panic("failed to delete during compaction")
			}
		}
		ti.Unlock()
		return true
	})
	return available
}
```

`Clone()` 复制的是 B-tree 结构，不是深拷贝所有 `keyIndex`。遍历期间每个节点仍可能与写路径共享，所以修改和删除都必须放在 `ti.Lock()` 内；这也避免了“compaction 把节点裁空后、写路径恰好又向该节点追加 revision”的竞态。

`doCompact` 先定位包含 compaction 点、或创建于 compaction 点之后的 generation，再从新到旧找到第一个 `Main <= atRev` 的 revision，把它加入 `available`：

```go
func (ki *keyIndex) doCompact(atRev int64, available map[Revision]struct{}) (genIdx int, revIndex int) {
	// walk until reaching the first revision smaller or equal to "atRev",
	// and add the revision to the available map
	f := func(rev Revision) bool {
		if rev.Main <= atRev {
			available[rev] = struct{}{}
			return false
		}
		return true
	}

	genIdx, g := 0, &ki.generations[0]
	// find first generation includes atRev or created after atRev
	for genIdx < len(ki.generations)-1 {
		if tomb := g.revs[len(g.revs)-1].Main; tomb >= atRev {
			break
		}
		genIdx++
		g = &ki.generations[genIdx]
	}

	revIndex = g.walk(f)

	return genIdx, revIndex
}
```

`compact` 随后裁剪选中 generation 的 `revs`，并丢弃它之前的全部 generation：

```go
func (ki *keyIndex) compact(lg *zap.Logger, atRev int64, available map[Revision]struct{}) {
	if ki.isEmpty() {
		lg.Panic(
			"'compact' got an unexpected empty keyIndex",
			zap.String("key", string(ki.key)),
		)
	}

	genIdx, revIndex := ki.doCompact(atRev, available)

	g := &ki.generations[genIdx]
	if !g.isEmpty() {
		// remove the previous contents.
		if revIndex != -1 {
			g.revs = g.revs[revIndex:]
		}
	}

	// remove the previous generations.
	ki.generations = ki.generations[genIdx:]
}
```

保留规则可以归纳为：

- 每个 key 保留不早于 compaction 点的最新状态；选中的 generation 从 `revIndex` 开始保留，更早 generation 全部丢弃。
- `g.created` 与 `g.ver` 不因裁剪重置，所以历史读的版本号仍由 `g.ver - 剩余尾部数量` 正确计算。
- compaction 点恰好等于 tombstone 时，`compact` 保留该 tombstone；compaction 点超过最后 tombstone 后，只剩空 generation，`treeIndex.Compact` 删除整个 key 节点。
- compaction 点落在“已删除、尚未 recreate”的区间时，旧 generation 被删除，创建晚于 compaction 点的新 generation 保留；读 compaction 点仍正确返回 not found。

`keep` 与 `compact` 使用同一个 `doCompact`，但不修改索引；唯一关键差异是：当 compaction 点恰好是 tombstone 时，`keep` 从 `available` 删除该 tombstone，以保持与旧版本 compaction hash 兼容：

```go
func (ki *keyIndex) keep(atRev int64, available map[Revision]struct{}) {
	if ki.isEmpty() {
		return
	}

	genIdx, revIndex := ki.doCompact(atRev, available)
	g := &ki.generations[genIdx]
	if !g.isEmpty() {
		// If the given `atRev` is a tombstone, we need to skip it.
		//
		// Note that this s different from the `compact` function which
		// keeps tombstone in such case. We need to stay consistent with
		// existing versions, ensuring they always generate the same hash
		// values.
		if revIndex == len(g.revs)-1 && genIdx != len(ki.generations)-1 {
			delete(available, g.revs[revIndex])
		}
	}
}
```

## Restore Semantics

启动或 snapshot 恢复时，etcd 按 revision 顺序扫描 backend 并重建 `keyIndex`。若 compaction 已抹掉创建记录，最早 surviving record 可能是普通 put，也可能是 tombstone，两者恢复语义不同。

普通 put 使用 record 中保存的原始 `CreateRevision` / `Version`，但 `revs` 只从 surviving modified revision 开始：

```go
func (ki *keyIndex) restore(lg *zap.Logger, created, modified Revision, ver int64) {
	if len(ki.generations) != 0 {
		lg.Panic(
			"'restore' got an unexpected non-empty generations",
			zap.Int("generations-size", len(ki.generations)),
		)
	}

	ki.modified = modified
	g := generation{created: created, ver: ver, revs: []Revision{modified}}
	ki.generations = append(ki.generations, g)
	keysGauge.Inc()
}
```

若最早 surviving record 是 tombstone，原始创建 revision 已不可知，因此 created 置零、ver 设为 1，并追加一个空 generation 供未来 recreate：

```go
// restoreTombstone is used to restore a tombstone revision, which is the only
// revision so far for a key. We don't know the creating revision (i.e. already
// compacted) of the key, so set it empty.
func (ki *keyIndex) restoreTombstone(lg *zap.Logger, main, sub int64) {
	ki.restore(lg, Revision{}, Revision{main, sub}, 1)
	ki.generations = append(ki.generations, generation{})
	keysGauge.Dec()
}
```

因此 tombstone-only restored key 在 tombstone revision 及其后都返回 `ErrRevisionNotFound`，但未来 put 可以正常开启新 generation；后续 compaction 超过该 tombstone 后，这个 restored 节点也会被删除。普通 put restored key 则保留原始创建/版本元数据，不会因为 compaction 把中间 revision 裁掉而把 Version 重置为 1。

## Collaboration with Other Components

- 写路径：API 经 Raft propose / commit / apply 后，MVCC 在 apply 阶段分配 revision，backend buffer 与 treeIndex 同步更新，事务 `End` 推进 `currentRev`。
- 读路径：treeIndex 定位 revision，backend 读缓冲或 bbolt 取完整 value；历史读按 generation 选择状态。
- watch：最新事件来自 apply 的 changes；落后 watcher 的历史回放按 backend revision 区间扫描并过滤 key / range，而不是用 treeIndex 逐 key 找历史。
- 前缀查询：用户 key 的 B-tree 负责高效定位 key 与 revision；backend 按 revision 排序服务历史区间扫描与 watch 回放。
- compaction：treeIndex 先裁剪索引并产生 `keep`，backend 再删除不在 `keep` 中的 revision 记录；两个阶段必须按此顺序协作。

## Links

- [Core_Mechanisms（跨层主链与 revision 边界）](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [MVCC](/docs/CS/Framework/etcd/MVCC.md)
- [boltdb](/docs/CS/Framework/etcd/boltdb.md)
- [cluster](/docs/CS/Framework/etcd/cluster.md)
- [compact](/docs/CS/Framework/etcd/compact.md)
- [watch（历史回放与事件发布）](/docs/CS/Framework/etcd/watch.md)

## References

1. [etcd v3.7.4 源码（server/storage/mvcc/index.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/index.go)
2. [etcd v3.7.4 源码（server/storage/mvcc/key_index.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/key_index.go)
3. [etcd v3.7.4 源码（server/storage/mvcc/kvstore_txn.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore_txn.go)
4. [etcd v3.7.4 源码（server/storage/mvcc/kvstore.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore.go)
5. [etcd v3.7.4 测试（server/storage/mvcc/index_test.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/index_test.go)
6. [etcd v3.7.4 测试（server/storage/mvcc/key_index_test.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/key_index_test.go)
7. [google/btree — 泛型 B-tree for Go](https://github.com/google/btree)

