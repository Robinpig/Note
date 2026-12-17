# BoltDB

## Introduction

boltdb 指 etcd 数据目录下的 `member/snap/db` 文件。MVCC、lease、membership、auth 等结构化状态共享这一个 bbolt 文件，但它不是 etcd 自己实现的存储引擎：etcd v3.7.4 依赖 `go.etcd.io/bbolt v1.5.0`。bbolt 用 mmap 映射文件，在读写事务中访问 page，提交时写 dirty page 并按配置执行 `fdatasync`；核心数据结构是 B+ tree。

读路径除了访问 mmap，还会先查 etcd backend 的 read buffer。写操作也不是每个 Put 都单独提交一次磁盘事务：变更先进入 backend 批量写路径，达到阈值、到期或遇到需要立即提交的物理删除时，才调用 bbolt `Tx.Commit`。

> 版本基线：etcd **v3.7.4**（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`）与 bbolt **v1.5.0**。除明确标注为 v3.4.9 的历史片段外，下文源码均取自这两个版本。

## Page Structure

文件由若干 **page** 组成，但 page size 不固定为 4KiB。新建数据库时可由 `Options.PageSize` 指定，否则使用 OS page size；该值写入 meta。打开已有数据库时，bbolt 从 meta 读取 `pageSize`，`DB.page(id)` 也按这个值计算偏移。

page 只有四种 flag，不存在独立的“free page 类型”：

| 类型 | flag | 职责 |
| :--- | :--- | :--- |
| meta page | `0x04` | 保存 page size、root bucket、freelist pgid、高水位与 txid 等 |
| branch page | `0x01` | B+ tree 内部节点，保存索引 key 与子 page 引用 |
| leaf page | `0x02` | B+ tree 叶子节点，保存 key-value；顶层 bucket 也作为特殊 leaf entry |
| freelist page | `0x10` | 序列化空闲与 pending page ID |

flag 定义见 bbolt `internal/common/page.go`：

```go
const (
	BranchPageFlag   = 0x01
	LeafPageFlag     = 0x02
	MetaPageFlag     = 0x04
	FreelistPageFlag = 0x10
)
```

page header 中的 `overflow` 表示同一个逻辑 page 额外占用多少个连续 page；overflow page 是承载大节点或大 freelist 的连续空间，不是第五种页型。

文件最开头的 page 0 与 page 1 固定是 meta page，事务按 `txid % 2` 选择写入哪一个，另一个保留为上一份有效元数据。freelist page 的 pgid 由当前 meta 的 `freelist` 字段引用，**不固定紧跟 meta**。启用 freelist 持久化时，加载路径是 `meta.Freelist()` → 对应 page；禁用时 meta 使用 `PgidNoFreelist`，启动时扫描 B+ tree 可达 page 来重建空闲集合。

> [!NOTE]
> etcd 的 Linux backend 设置 `NoFreelistSync: true`，因此正常 Linux 部署不在每次 commit 时重写 freelist page，而是启动时重建。bbolt 自身的默认选项仍持久化 freelist；两者不要混为一谈。

逻辑上，顶层 bucket 的 root page 与 branch/leaf page 组成 B+ tree，支持按 key 有序查找。物理页可以因复制写入、复用和碎片而分散，不能把逻辑树画成固定的连续页布局。

## Bucket

![BoltDB 布局](img/etcd-boltdb-layout.svg)

图读法：左边是文件怎么排（meta / freelist / branch / leaf），右边是文件里装了哪些 bucket，底部是这些内容什么时候真正落盘。三件事常被混成一件：写进 bucket 不等于提交，提交也不等于落了 WAL。

bbolt 数据组织的核心概念是 bucket：每个 bucket 是一棵独立的 B+ tree，上层用它做命名空间隔离。bucket 的磁盘头保存 root pgid 与 sequence；小 bucket 还可以把根 leaf page 内联在 bucket 值中。

etcd v3.7.4 的 bucket 名与 `backend.Bucket` 定义集中在 `server/storage/schema/bucket.go`：

```go
var (
	keyBucketName   = []byte("key")
	metaBucketName  = []byte("meta")
	leaseBucketName = []byte("lease")
	alarmBucketName = []byte("alarm")

	clusterBucketName = []byte("cluster")

	membersBucketName        = []byte("members")
	membersRemovedBucketName = []byte("members_removed")

	authBucketName      = []byte("auth")
	authUsersBucketName = []byte("authUsers")
	authRolesBucketName = []byte("authRoles")

	testBucketName = []byte("test")
)
```

```go
var (
	Key     = backend.Bucket(bucket{id: 1, name: keyBucketName, safeRangeBucket: true})
	Meta    = backend.Bucket(bucket{id: 2, name: metaBucketName, safeRangeBucket: false})
	Lease   = backend.Bucket(bucket{id: 3, name: leaseBucketName, safeRangeBucket: false})
	Alarm   = backend.Bucket(bucket{id: 4, name: alarmBucketName, safeRangeBucket: false})
	Cluster = backend.Bucket(bucket{id: 5, name: clusterBucketName, safeRangeBucket: false})

	Members        = backend.Bucket(bucket{id: 10, name: membersBucketName, safeRangeBucket: false})
	MembersRemoved = backend.Bucket(bucket{id: 11, name: membersRemovedBucketName, safeRangeBucket: false})

	Auth      = backend.Bucket(bucket{id: 20, name: authBucketName, safeRangeBucket: false})
	AuthUsers = backend.Bucket(bucket{id: 21, name: authUsersBucketName, safeRangeBucket: false})
	AuthRoles = backend.Bucket(bucket{id: 22, name: authRolesBucketName, safeRangeBucket: false})

	Test = backend.Bucket(bucket{id: 100, name: testBucketName, safeRangeBucket: false})

	AllBuckets = []backend.Bucket{Key, Meta, Lease, Alarm, Cluster, Members, MembersRemoved, Auth, AuthUsers, AuthRoles}
)
```

| Bucket | 内容 |
| :--- | :--- |
| `Key` | MVCC 历史记录。key 是 revision 编码，value 是序列化后的 `mvccpb.KeyValue` |
| `Meta` | MVCC 元数据：已完成的 compaction revision、consistentIndex、confState、term 等 |
| `Lease` | [lease](/docs/CS/Framework/etcd/lease.md) 的 `LeaseID`、`TTL`、`RemainingTTL`；**不保存 attached key 列表** |
| `Cluster` / `Members` / `MembersRemoved` | 集群版本、成员与已移除成员记录 |
| `Auth` / `AuthUsers` / `AuthRoles` | [鉴权](/docs/CS/Framework/etcd/security.md) 的用户、角色、权限关系 |
| `Alarm` | NOSPACE 等集群告警记录 |

这些 bucket 由 mvcc、lessor、membership、auth 等模块共同写入同一个 `db` 文件，并不都属于 MVCC。`safeRangeBucket=true` 的 `Key` 允许 backend 执行安全范围扫描；其他 bucket 的无保护范围读会被拒绝。

### Lease Persistence and Recovery

lease bucket 的 key 是 8 字节 big-endian `LeaseID`，value 是 `leasepb.Lease`。持久化函数只填三个业务字段：

```go
func (l *Lease) persistTo(b backend.Backend) {
	lpb := leasepb.Lease{ID: int64(l.ID), TTL: l.ttl, RemainingTTL: l.remainingTTL}
	tx := b.BatchTx()
	tx.LockInsideApply()
	defer tx.Unlock()
	schema.MustUnsafePutLease(tx, &lpb)
}
```

attached keys 保存在内存的 `Lease.itemSet` 与 lessor 的全局 `itemMap` 中，`Attach` / `Detach` 修改这两个 map，不写 lease bucket。恢复时先由 `lessor.initAndRecover` 从 lease bucket 重建 lease，再扫描 MVCC `Key` bucket，用每条记录的 `kv.Lease` 与 tombstone 标记重建 `key → LeaseID`：

```go
func restoreChunk(lg *zap.Logger, kvc chan<- revKeyValue, keys, vals [][]byte, keyToLease map[string]lease.LeaseID) {
	for i, key := range keys {
		rkv := revKeyValue{key: key}

		kv := &mvccpb.KeyValue{}
		if err := proto.Unmarshal(vals[i], kv); err != nil {
			lg.Fatal("failed to unmarshal mvccpb.KeyValue", zap.Error(err))
		}
		rkv.kv = kv

		rkv.kstr = string(rkv.kv.Key)
		if isTombstone(key) {
			delete(keyToLease, rkv.kstr)
		} else if lid := lease.LeaseID(rkv.kv.Lease); lid != lease.NoLease {
			keyToLease[rkv.kstr] = lid
		} else {
			delete(keyToLease, rkv.kstr)
		}
		kvc <- rkv
	}
}
```

因此，lease bucket 不是 attached keys 的持久化清单；真正同时承担“历史值”和“lease 归属”两类恢复信息的是 MVCC `Key` bucket。

## Key Encoding

执行 `put hello world` 时，**bbolt 的 `Key` bucket 实际写入的 key 是 revision，不是用户 key**；value 才是序列化后的 `mvccpb.KeyValue`，用户 key `hello` 位于 value 内部。

v3.7.4 的 revision 由 `Main` 与 `Sub` 两部分组成（`server/storage/mvcc/revision.go`）：

```go
const (
	// revBytesLen is the byte length of a normal revision.
	// First 8 bytes is the revision.main in big-endian format. The 9th byte
	// is a '_'. The last 8 bytes is the revision.sub in big-endian format.
	revBytesLen = 8 + 1 + 8
	// markedRevBytesLen is the byte length of marked revision.
	// The first `revBytesLen` bytes represents a normal revision. The last
	// one byte is the mark.
	markedRevBytesLen      = revBytesLen + 1
	markBytePosition       = markedRevBytesLen - 1
	markTombstone     byte = 't'
)

type Revision struct {
	// Main is the main revision of a set of changes that happen atomically.
	Main int64
	// Sub is the sub revision of a change in a set of changes that happen
	// atomically. Each change has different increasing sub revision in that
	// set.
	Sub int64
}
```

编码入口与 `BucketKey` 的转换如下：

```go
func RevToBytes(rev Revision, bytes []byte) []byte {
	return BucketKeyToBytes(newBucketKey(rev.Main, rev.Sub, false), bytes)
}

func BytesToRev(bytes []byte) Revision {
	return BytesToBucketKey(bytes).Revision
}

// BucketKey indicates modification of the key-value space.
// The set of changes that share same main revision changes the key-value space atomically.
type BucketKey struct {
	Revision
	tombstone bool
}

func newBucketKey(main, sub int64, isTombstone bool) BucketKey {
	return BucketKey{
		Revision: Revision{
			Main: main,
			Sub:  sub,
		},
		tombstone: isTombstone,
	}
}

func NewRevBytes() []byte {
	return make([]byte, revBytesLen, markedRevBytesLen)
}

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

普通 revision 是 **17 字节**：`Main(8, big-endian) + '_' + Sub(8, big-endian)`。`Main` 标识一次原子变更，`Sub` 区分同一次变更内的多个 key；一个 Txn 修改多个 key 时共享 `Main`，`Sub` 按变更顺序递增。

```text
backend key 排序：[(Main=2, Sub=0)] [(Main=2, Sub=1)] [(Main=3, Sub=0)]
value 中的用户 key：       A                 B                 A
```

所以 backend 是**按全局 revision 排序**，不是按用户 key 聚簇。同一用户 key 的历史版本通常并不物理相邻；按 revision 区间的顺序扫描、compaction 与 watch 历史回放才直接利用这种布局。

> [!TIP]
> **两类排序服务两类查询。** 用户前缀查询先由 treeIndex 按用户 key 做 B-tree 区间定位，再点查 backend；`[startRev, endRev)` 历史扫描则直接利用 backend 的全局 revision 顺序。把“同一 key 的版本物理相邻”或“`--prefix` 直接扫 revision key”当作原因，都会把两层索引的职责弄反。

### Tombstone Marker

删除 key 时，etcd 不做物理擦除，而是在新的 revision 上写一条 tombstone：value 只包含用户 key，backend key 是带尾部标记的 revision。实现位于 `server/storage/mvcc/kvstore_txn.go`：

```go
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

墓碑字节追加在普通 revision 的尾部：

| backend key | 长度 | 布局 |
| :--- | :--- | :--- |
| 普通 revision | **17 字节** | `Main(8) + '_' + Sub(8)` |
| tombstone | **18 字节** | `Main(8) + '_' + Sub(8) + 't'` |

```go
// isTombstone checks whether the revision bytes is a tombstone.
func isTombstone(b []byte) bool {
	return len(b) == markedRevBytesLen && b[markBytePosition] == markTombstone
}
```

delete 使用 `UnsafeSeqPut` 写的是**逻辑墓碑**，不是 bbolt 的物理删除；只有 compaction 等流程才按物理 keep set 调用 backend 的 `UnsafeDelete`。读历史版本时，treeIndex 选出目标 `(Main, Sub)`，`rangeKeys` 再用 17 字节普通 revision 点读对应 value；不会把 18 字节 tombstone 当作普通版本读取。

## Read/Write Path

### Put

写路径的 `storeTxnWrite.put` 位于 `server/storage/mvcc/kvstore_txn.go`。`Sub` 取当前 txn 已写入的变更数；更新已有 key 时保留原 `CreateRevision` 与 version，同时构造完整的新 `mvccpb.KeyValue`：

```go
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

这里有几个边界：

- `UnsafeSeqPut` 同时修改当前 bbolt 可写事务中的 bucket，并写入 backend 写缓冲；`kvindex.Put` 更新内存索引。
- `Main = beginRev + 1` 是同一次原子 txn 的主版本；`Sub = len(changes)` 区分 txn 内第几个变更。
- 每次 put 都序列化完整 `KeyValue`，不是增量；删除则只序列化 `Key`。
- lease 改变时先 `Detach` 旧 lease，再 `Attach` 新 lease；lease 未变时直接返回。

### Read

普通点查与范围查先由 `kvindex.Revisions` 在内存 [treeIndex](/docs/CS/Framework/etcd/treeIndex.md) 中按用户 key 定位并选出 revision pair，然后对每个 pair 调用 backend 的 `UnsafeRange` 点读。backend 再合并 read buffer 与 bbolt 当前只读事务的结果：

```go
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
	if ro.CountOnly {
		total := tr.s.kvindex.CountRevisions(key, end, rev)
		tr.trace.Step("count revisions from in-memory index tree")
		return &RangeResult{KVs: nil, Count: total, Rev: curRev}, nil
	}

	if ro.FastKeysOnly {
		keys, modifies, creates, versions, total := tr.s.kvindex.Range(key, end, rev, int(ro.Limit), ro.WithTotalCount)
		tr.trace.Step("keys only range from in-memory index tree")
		if len(keys) == 0 {
			return &RangeResult{KVs: nil, Count: 0, Rev: curRev}, nil
		}
		kvs := make([]*mvccpb.KeyValue, len(keys))
		for i := range len(kvs) {
			kvs[i] = &mvccpb.KeyValue{
				Key:            keys[i],
				ModRevision:    modifies[i].Main,
				CreateRevision: creates[i].Main,
				Version:        versions[i],
			}
		}
		return &RangeResult{KVs: kvs, Count: total, Rev: curRev}, nil
	}

	revpairs, total := tr.s.kvindex.Revisions(key, end, rev, int(ro.Limit), ro.WithTotalCount)
	tr.trace.Step("range keys from in-memory index tree")
	if len(revpairs) == 0 {
		return &RangeResult{KVs: nil, Count: total, Rev: curRev}, nil
	}

	cappedEntriesCount := sliceCapWithLimit(int(ro.Limit), revpairs)

	kvs := make([]*mvccpb.KeyValue, cappedEntriesCount)
	revBytes := NewRevBytes()
	for i, revpair := range revpairs[:len(kvs)] {
		select {
		case <-ctx.Done():
			return nil, fmt.Errorf("rangeKeys: context cancelled: %w", ctx.Err())
		default:
		}

		revBytes = RevToBytes(revpair, revBytes)
		_, vs := tr.tx.UnsafeRange(schema.Key, revBytes, nil, 0)
		if len(vs) != 1 {
			tr.s.lg.Fatal(
				"range failed to find revision pair",
				zap.Int64("revision-main", revpair.Main),
				zap.Int64("revision-sub", revpair.Sub),
				zap.Int64("revision-current", curRev),
				zap.Int64("range-option-rev", ro.Rev),
				zap.Int64("range-option-limit", ro.Limit),
				zap.Binary("key", key),
				zap.Binary("end", end),
				zap.Int("len-revpairs", len(revpairs)),
				zap.Int("len-values", len(vs)),
			)
		}
		kv := &mvccpb.KeyValue{}
		if err := proto.Unmarshal(vs[0], kv); err != nil {
			tr.s.lg.Fatal(
				"failed to unmarshal mvccpb.KeyValue",
				zap.Error(err),
			)
		}
		kvs[i] = kv
	}
	tr.trace.Step("range keys from bolt db")
	return &RangeResult{KVs: kvs, Count: total, Rev: curRev}, nil
}
```

因此“前缀查询直接扫 revision key”是错误的：`key/end` 先作用于按用户 key 排序的 B-tree，backend 只收到精确 revision key。`FastKeysOnly` 甚至不需要读取 value，`CountOnly` 只访问索引计数。

### Visibility Boundary

`storeTxnWrite.End` 在存在变更时先增加 `currentRev`，再解锁 backend batch tx；`revMu` 阻止新的读事务在这个窗口打开：

```go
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

这个边界保证 MVCC 可见性与 backend read buffer 一致，但不表示每次 txn 都完成 bbolt 磁盘提交；批量 commit 的条件见后文。

## keyIndex Generations

`keyIndex` 是内存索引节点，一个用户 key 对应一个 `keyIndex`。generation 表示 key 从创建到删除的生命周期；tombstone 在当前代末尾追加一个 revision，并创建新的空代：

```go
type keyIndex struct {
	key         []byte
	modified    Revision // the main rev of the last modification
	generations []generation
}
```

`tombstone` 复用 `put` 把删除版本写入当前代，然后追加空代；对已经为空的代再删除会返回 `ErrRevisionNotFound`：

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

`generation` 保存本代创建 revision、版本计数与 revision 列表；`walk` 从最新版本向前遍历，`compact` 和 `get` 都借此寻找目标 revision：

```go
// generation contains multiple revisions of a key.
type generation struct {
	ver     int64
	created Revision // when the generation is created (put in first revision).
	revs    []Revision
}

func (g *generation) isEmpty() bool { return g == nil || len(g.revs) == 0 }

// walk walks through the revisions in the generation in descending order.
// It passes the revision to the given function.
// walk returns until: 1. it finishes walking all pairs 2. the function returns false.
// walk returns the position at where it stopped. If it stopped after
// finishing walking, -1 will be returned.
func (g *generation) walk(f func(rev Revision) bool) int {
	l := len(g.revs)
	for i := range g.revs {
		ok := f(g.revs[l-i-1])
		if !ok {
			return l - i - 1
		}
	}
	return -1
}
```

删除后再创建同名 key 会进入新 generation，`version` 从新代重新计数。`treeIndex` 本身是以 32 为阶的 Google B-tree，按用户 key 排序；`keyIndex.generations` 才保存同一 key 的各代版本。

### Compaction and Keep

v3.7.4 的 `compact` 负责裁剪内存索引；`keep` 负责为 compaction 的**物理删除**计算应保留的 backend revision 集合。两者都调用 `doCompact`，但对“压缩点恰好是 tombstone”的处理不同：

```go
// compact compacts a keyIndex by removing the versions with smaller or equal
// revision than the given atRev except the largest one.
// If a generation becomes empty during compaction, it will be removed.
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

// keep finds the revision to be kept if compact is called at given atRev.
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

物理 compaction 随后按全局 revision 范围扫描 `Key` bucket。每个 batch 在 `LockOutsideApply` 内删除不在 keep set 中的记录：

```go
		tx := s.b.BatchTx()
		tx.LockOutsideApply()
		// gofail: var compactAfterAcquiredBatchTxLock struct{}
		keys, values := tx.UnsafeRange(schema.Key, last, end, int64(batchNum))
		for i := range keys {
			rev = BytesToRev(keys[i])
			if _, ok := keep[rev]; !ok {
				tx.UnsafeDelete(schema.Key, keys[i])
				keyCompactions++
			}
			h.WriteKeyValue(keys[i], values[i])
		}
```

不足一个 batch 时，先写入 `FinishedCompact` 再解锁，随后计算 hash、记录日志并返回：

```go
		if len(keys) < batchNum {
			// gofail: var compactBeforeSetFinishedCompact struct{}
			UnsafeSetFinishedCompact(tx, compactMainRev)
			tx.Unlock()
```

达到 batch 上限时则先解锁、推进游标，再显式 `ForceCommit`：

```go
		tx.Unlock()
		// update last
		last = RevToBytes(Revision{Main: rev.Main, Sub: rev.Sub + 1}, last)
		// Immediately commit the compaction deletes instead of letting them accumulate in the write buffer
		// gofail: var compactBeforeCommitBatch struct{}
		s.b.ForceCommit()
```

因此索引压缩与磁盘删除是同一 compaction 流程中的两个步骤，但不是“每个 key 一次 commit”：物理删除本身会让 `batchTxBuffered.Unlock` 触发 commit，非最终 batch 还会显式 `ForceCommit`，确保 compaction 删除不在写缓冲里继续累积。

## Version Differences

v3.4.9 的 revision 与 keyIndex 类型有助于理解演进，但直接照搬压缩行为会得到过时结论：

| 主题 | v3.4.9 | v3.7.4 |
| :--- | :--- | :--- |
| revision 类型 | 未导出的 `revision{main, sub}` | 导出的 `Revision{Main, Sub}`，并提供 `RevToBytes` / `BytesToRev` |
| backend key 类型 | 普通 revision 与 tombstone 两套编码函数 | `BucketKey` 统一封装 `Revision` 与 tombstone 标记 |
| `keyIndex.modified` | `revision` | `Revision` |
| `keyIndex.compact` | 对单个 tombstone 做额外删除并跳过 generation | 只调用 `doCompact` 并裁剪 generation / revs |
| tombstone 保留策略 | 混在 `compact` 中 | `keep` 为物理删除计算 keep set 时跳过特定 tombstone；`compact` 保持原行为以兼容既有 hash |

v3.4.9 的 `compact` 在保留最后一个版本后，还会删除“恰好只剩一个 tombstone”的非末代，并跳到下一代：

```go
// compact compacts a keyIndex by removing the versions with smaller or equal
// revision than the given atRev except the largest one (If the largest one is
// a tombstone, it will not be kept).
// If a generation becomes empty during compaction, it will be removed.
func (ki *keyIndex) compact(lg *zap.Logger, atRev int64, available map[revision]struct{}) {
	if ki.isEmpty() {
		if lg != nil {
			lg.Panic(
				"'compact' got an unexpected empty keyIndex",
				zap.String("key", string(ki.key)),
			)
		} else {
			plog.Panicf("store.keyindex: unexpected compact on empty keyIndex %s", string(ki.key))
		}
	}

	genIdx, revIndex := ki.doCompact(atRev, available)

	g := &ki.generations[genIdx]
	if !g.isEmpty() {
		// remove the previous contents.
		if revIndex != -1 {
			g.revs = g.revs[revIndex:]
		}
		// remove any tombstone
		if len(g.revs) == 1 && genIdx != len(ki.generations)-1 {
			delete(available, g.revs[0])
			genIdx++
		}
	}

	// remove the previous generations.
	ki.generations = ki.generations[genIdx:]
}
```

当前版本把“索引压缩保留 tombstone”和“物理删除 keep set 可跳过 tombstone”拆开，避免改变既有版本生成的 hash。

## Backend Batching

etcd backend 默认每 **10000 个 pending operation** 或每 **100ms** 提交一次 bbolt 可写事务。注意这不是“每个 MVCC txn 一个 bbolt commit”，而是 backend 在多个写请求之间批量提交：

```go
var (
	defaultBatchLimit    = 10000
	defaultBatchInterval = 100 * time.Millisecond

	defragLimit = 10000

	// InitialMmapSize is the initial size of the mmapped region. Setting this larger than
	// the potential max db size can prevent writer from blocking reader.
	// This only works for linux.
	InitialMmapSize = uint64(10 * 1024 * 1024 * 1024)

	// minSnapshotWarningTimeout is the minimum threshold to trigger a long running snapshot warning.
	minSnapshotWarningTimeout = 30 * time.Second
)
```

一次 `UnsafeSeqPut` 同时经过两层：`batchTx` 修改当前 bbolt `Tx` 中的 bucket，`buf` 记录尚未提交的写，供 read buffer 合并：

```go
func (t *batchTxBuffered) UnsafeSeqPut(bucket Bucket, key []byte, value []byte) {
	t.batchTx.UnsafeSeqPut(bucket, key, value)
	t.buf.putSeq(bucket, key, value)
}
```

`Unlock` 先把写缓冲写回 read buffer，再判断是否达到批量阈值；只要存在 pending 物理删除，就立即 commit：

```go
func (t *batchTxBuffered) Unlock() {
	if t.pending != 0 {
		t.backend.readTx.Lock() // blocks txReadBuffer for writing.
		// gofail: var beforeWritebackBuf struct{}
		t.buf.writeback(&t.backend.readTx.buf)
		// gofail: var afterWritebackBuf struct{}
		t.backend.readTx.Unlock()
		// We commit the transaction when the number of pending operations
		// reaches the configured limit(batchLimit) to prevent it from
		// becoming excessively large.
		//
		// But we also need to commit the transaction immediately if there
		// is any pending deleting operation, otherwise etcd might run into
		// a situation that it haven't finished committing the data into backend
		// storage (note: etcd periodically commits the bbolt transactions
		// instead of on each request) when it applies next request. Accordingly,
		// etcd may still read the stale data from bbolt when processing next
		// request. So it breaks the linearizability.
		//
		// Note we don't need to commit the transaction for put requests if
		// it doesn't exceed the batch limit, because there is a buffer on top
		// of the bbolt. Each time when etcd reads data from backend storage,
		// it will read data from both bbolt and the buffer. But there is no
		// such a buffer for delete requests.
		//
		// Please also refer to
		// https://github.com/etcd-io/etcd/pull/17119#issuecomment-1857547158
		if t.pending >= t.backend.batchLimit || t.pendingDeleteOperations > 0 {
			t.commit(false)
		}
	}
	t.batchTx.Unlock()
}
```

这里的 `pendingDeleteOperations` 来自 backend 的 `UnsafeDelete` / `UnsafeDeleteBucket`，不是 MVCC 的逻辑 delete。逻辑 delete 仍走 `UnsafeSeqPut` 写 tombstone，因此能像 put 一样被 read buffer 看到；物理 delete 没有对应的墓碑缓冲，若不先 commit，下一请求可能从未提交的 bbolt 读事务读到旧值，破坏线性一致性。

提交时 backend 会重置 read buffer，并等待仍在使用旧只读 bbolt 事务的 in-flight read 结束后异步 Rollback，再开启新的只读事务：

```go
func (t *batchTxBuffered) unsafeCommit(stop bool) {
	if t.backend.hooks != nil {
		// gofail: var commitBeforePreCommitHook struct{}
		t.backend.hooks.OnPreCommitUnsafe(t)
		// gofail: var commitAfterPreCommitHook struct{}
	}

	if t.backend.readTx.tx != nil {
		// wait all store read transactions using the current boltdb tx to finish,
		// then close the boltdb tx
		go func(tx *bolt.Tx, wg *sync.WaitGroup) {
			wg.Wait()
			if err := tx.Rollback(); err != nil {
				t.backend.lg.Fatal("failed to rollback tx", zap.Error(err))
			}
		}(t.backend.readTx.tx, t.backend.readTx.txWg)
		t.backend.readTx.reset()
	}

	t.batchTx.commit(stop)
	t.pendingDeleteOperations = 0

	if !stop {
		t.backend.readTx.tx = t.backend.begin(false)
	}
}
```

因此可以把状态分成三层理解：

1. 当前 bbolt 可写事务中的 bucket 变更；
2. `batchTxBuffered.buf` 中尚未提交的写；
3. commit 后重建的 `readTx.buf` 与 bbolt 只读事务，供并发读合并。

### Periodic Commit

backend 的后台 goroutine 按 `batchInterval` 醒来；只有 pending 非零才提交，避免空事务：

```go
func (b *backend) run() {
	defer close(b.donec)
	t := time.NewTimer(b.batchInterval)
	defer t.Stop()
	for {
		select {
		case <-t.C:
		case <-b.stopc:
			b.batchTx.CommitAndStop()
			return
		}
		if b.batchTx.safePending() != 0 {
			b.batchTx.Commit()
		}
		t.Reset(b.batchInterval)
	}
}
```

## bbolt Commit

bbolt v1.5.0 的 `Tx.Commit` 是 COW 提交：先重排与溢出内存节点到 dirty page，再处理 freelist，写数据页并同步，最后写 meta 并同步。核心顺序如下：

```go
	// Rebalance nodes which have had deletions.
	var startTime = time.Now()
	tx.root.rebalance()
	if tx.stats.GetRebalance() > 0 {
		tx.stats.IncRebalanceTime(time.Since(startTime))
	}

	opgid := tx.meta.Pgid()

	// spill data onto dirty pages.
	startTime = time.Now()
	if err = tx.root.spill(); err != nil {
		lg.Errorf("spilling data onto dirty pages failed: %v", err)
		tx.rollback()
		return err
	}
	tx.stats.IncSpillTime(time.Since(startTime))

	// Free the old root bucket.
	tx.meta.RootBucket().SetRootPage(tx.root.RootPage())

	// Free the old freelist because commit writes out a fresh freelist.
	if tx.meta.Freelist() != common.PgidNoFreelist {
		tx.db.freelist.Free(tx.meta.Txid(), tx.db.page(tx.meta.Freelist()))
	}

	if !tx.db.NoFreelistSync {
		err = tx.commitFreelist()
		if err != nil {
			lg.Errorf("committing freelist failed: %v", err)
			return err
		}
	} else {
		tx.meta.SetFreelist(common.PgidNoFreelist)
	}
```

数据页与 meta 的写入由同一个 `Commit` 依次调用：

```go
	// Write dirty pages to disk.
	startTime = time.Now()
	if err = tx.write(); err != nil {
		lg.Errorf("writing data failed: %v", err)
		tx.rollback()
		return err
	}
```

```go
	// Write meta to disk.
	if err = tx.writeMeta(); err != nil {
		lg.Errorf("writeMeta failed: %v", err)
		tx.rollback()
		return err
	}
	tx.stats.IncWriteTime(time.Since(startTime))

	// Finalize the transaction.
	tx.close()

	// Execute commit handlers now that the locks have been removed.
	for _, fn := range tx.commitHandlers {
		fn()
	}

	return nil
}
```

`tx.write` 在写完 dirty page 后执行第一次 `fdatasync`：

```go
	// Ignore file sync if flag is set on DB.
	if !tx.db.NoSync || common.IgnoreNoSync {
		// gofail: var beforeSyncDataPages struct{}
		if err := fdatasync(tx.db); err != nil {
			lg.Errorf("[GOOS: %s, GOARCH: %s] fdatasync failed: %w", runtime.GOOS, runtime.GOARCH, err)
			return err
		}
	}
```

`tx.writeMeta` 写入 `txid % 2` 对应的 meta page 后执行第二次 `fdatasync`：

```go
	// Write the meta page to file.
	tx.db.metalock.Lock()
	if _, err := tx.db.ops.writeAt(buf, int64(p.Id())*int64(tx.db.pageSize)); err != nil {
		tx.db.metalock.Unlock()
		lg.Errorf("writeAt failed, pgid: %d, pageSize: %d, error: %v", p.Id(), tx.db.pageSize, err)
		return err
	}
	tx.db.metalock.Unlock()
	if !tx.db.NoSync || common.IgnoreNoSync {
		// gofail: var beforeSyncMetaPage struct{}
		if err := fdatasync(tx.db); err != nil {
			lg.Errorf("[GOOS: %s, GOARCH: %s] fdatasync failed: %w", runtime.GOOS, runtime.GOARCH, err)
			return err
		}
	}
```

顺序可概括为：

`rebalance → spill → freelist rewrite → dirty pages write → data fdatasync → meta write → meta fdatasync`

数据页先持久化、meta 后持久化，保证已提交 meta 不会指向尚未落盘的数据页。etcd 默认没有开启 `UnsafeNoFsync`，所以正常路径有两次 `fdatasync`；文件高水位增长时，`grow` 还可能按 `NoGrowSync` 配置执行一次 `file.Sync`。Linux 的 `NoFreelistSync: true` 只跳过 freelist rewrite，不跳过上述数据与 meta 同步。

### Long Readers and Pending Pages

bbolt 的 writer 不必等待每个 reader 关闭，因为节点通过 COW 写到新 page。旧 reader 仍可能访问的 page 会进入 `pending`，只有不再被任何 open read tx 需要时才能回到可分配 freelist：

```go
func (t *shared) ReleasePendingPages() {
	// Free all pending pages prior to the earliest open transaction.
	sort.Sort(txIDx(t.readonlyTXIDs))
	minid := common.Txid(math.MaxUint64)
	if len(t.readonlyTXIDs) > 0 {
		minid = t.readonlyTXIDs[0]
	}
	if minid > 0 {
		t.release(minid - 1)
	}
	// Release unused txid extents.
	for _, tid := range t.readonlyTXIDs {
		t.releaseRange(minid, tid-1)
		minid = tid + 1
	}
	t.releaseRange(minid, common.Txid(math.MaxUint64))
	// Any page both allocated and freed in an extent is safe to release.
}
```

长读事务因此会 pin 住旧 page，延迟回收；持续写入又找不到足够的可复用页时，bbolt 会推进高水位并扩展文件。这解释了为什么读事务持续时间、backend batch interval 与 db 文件增长会相互影响。

## Freelist

`freelist` 是 bbolt 的空闲页管理器，记录哪些 page 当前空闲可复用。**bbolt 不会自动缩小文件**：MVCC 与 [compact](/docs/CS/Framework/etcd/compact.md) 删除条目后，旧 page 进入 pending 或 freelist 等待复用，但文件大小不会因此自动缩小。

meta 通过 `freelist` 字段保存 freelist page 的 pgid；它不固定为 page 2。`PgidNoFreelist` 表示当前 meta 没有持久化 freelist：

```go
type Meta struct {
	magic    uint32
	version  uint32
	pageSize uint32
	flags    uint32
	root     InBucket
	freelist Pgid
	pgid     Pgid
	txid     Txid
	checksum uint64
}
```

加载时，有持久化 freelist 就从 meta 指向的 page 读取；没有则扫描 B+ tree 可达 page，反推出空闲页：

```go
// loadFreelist reads the freelist if it is synced, or reconstructs it
// by scanning the DB if it is not synced. It assumes there are no
// concurrent accesses being made to the freelist.
func (db *DB) loadFreelist() {
	db.freelistLoad.Do(func() {
		db.freelist = newFreelist(db.FreelistType)
		if !db.hasSyncedFreelist() {
			// Reconstruct free list by scanning the DB.
			db.freelist.Init(db.freepages())
		} else {
			// Read free list from freelist page.
			db.freelist.Read(db.page(db.meta().Freelist()))
		}
		if db.stats != nil {
			db.stats.FreePageN = db.freelist.FreeCount()
		}
	})
}
```

### Map and Array

bbolt 库自身的 `DefaultOptions` 使用 `FreelistArrayType`；etcd server/embed 的默认值经过 `parseBackendFreelistType` 转换为 `FreelistMapType`，只有显式配置 `array` 才使用 array：

```go
func parseBackendFreelistType(freelistType string) bolt.FreelistType {
	if freelistType == freelistArrayType {
		return bolt.FreelistArrayType
	}

	return bolt.FreelistMapType
}
```

Linux backend 默认设置如下，因而正常 etcd Linux 部署跳过每次 commit 的 freelist 持久化，把成本转移到启动时的扫描重建：

```go
var boltOpenOptions = &bolt.Options{
	MmapFlags:      syscall.MAP_POPULATE,
	NoFreelistSync: true,
}
```

array freelist 保存排序后的 page ID 切片，分配连续 `n` 页时顺序扫描，最坏代价随空闲页数量增长。map freelist 则按**连续 span 大小**分组：`freemaps[n]` 是大小为 `n` 的起始 pgid 集合，`forwardMap` / `backwardMap` 维护 span 边界。请求大小精确命中时走快速路径；没有精确匹配时再遍历不同 span 大小的桶：

```go
func (f *hashMap) Allocate(txid common.Txid, n int) common.Pgid {
	if n == 0 {
		return 0
	}

	// if we have a exact size match just return short path
	if bm, ok := f.freemaps[uint64(n)]; ok {
		for pid := range bm {
			// remove the span
			f.delSpan(pid, uint64(n))

			f.allocs[pid] = txid

			for i := common.Pgid(0); i < common.Pgid(n); i++ {
				delete(f.cache, pid+i)
			}
			return pid
		}
	}

	// lookup the map to find larger span
	for size, bm := range f.freemaps {
		if size < uint64(n) {
			continue
		}

		for pid := range bm {
			// remove the initial
			f.delSpan(pid, size)

			f.allocs[pid] = txid

			remain := size - uint64(n)

			// add remain span
			f.addSpan(pid+common.Pgid(n), remain)

			for i := common.Pgid(0); i < common.Pgid(n); i++ {
				delete(f.cache, pid+i)
			}
			return pid
		}
	}

	return 0
}
```

因此不能笼统说“freelist 查找都是 O(N)”：array 的线性扫描、map 的精确大小快速路径、map 在缺乏合适 span 时遍历 size 桶，是不同成本模型。持久化 freelist 时还要把 free 与 pending ID 合并、排序并序列化，成本仍可能随空闲/pending 页数量增长；`NoFreelistSync` 消除的是每次 commit 的这部分写入，而不是 freelist 的内存维护与 pending 管理。

### Reclaiming Space

在常规 etcd 运维中，重新获得文件系统空间的主要方式是 **defrag**：把仍可达的数据复制进同目录的临时数据库，关闭旧库后 `rename` 替换，再按原 options reopen。它会锁 batch tx、数据库与 read tx，复制期间阻塞该节点的 backend 访问，所以应逐台、低峰执行。NOSPACE 的完整处置见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)。

## Snapshot and Defrag

### Snapshot

backend `Snapshot` 先强制提交当前 batch tx，再在 `b.mu.RLock` 保护下开启一个 bbolt 只读事务。这样 snapshot 对应已提交状态，且后续 writer 可以继续 COW：

```go
func (b *backend) Snapshot() Snapshot {
	b.batchTx.Commit()

	b.mu.RLock()
	defer b.mu.RUnlock()
	tx, err := b.db.Begin(false)
	if err != nil {
		b.lg.Fatal("failed to begin tx", zap.Error(err))
	}

	stopc, donec := make(chan struct{}), make(chan struct{})
	dbBytes := tx.Size()
	go func() {
		defer close(donec)
		// sendRateBytes is based on transferring snapshot data over a 1 gigabit/s connection
		// assuming a min tcp throughput of 100MB/s.
		var sendRateBytes int64 = 100 * 1024 * 1024
		warningTimeout := time.Duration(int64((float64(dbBytes) / float64(sendRateBytes)) * float64(time.Second)))
		if warningTimeout < minSnapshotWarningTimeout {
			warningTimeout = minSnapshotWarningTimeout
		}
		start := time.Now()
		ticker := time.NewTicker(warningTimeout)
		defer ticker.Stop()
		for {
			select {
			case <-ticker.C:
				b.lg.Warn(
					"snapshotting taking too long to transfer",
					zap.Duration("taking", time.Since(start)),
					zap.Int64("bytes", dbBytes),
					zap.String("size", humanize.Bytes(uint64(dbBytes))),
				)

			case <-stopc:
				snapshotTransferSec.Observe(time.Since(start).Seconds())
				return
			}
		}
	}()

	return &snapshot{tx, stopc, donec}
}
```

`Snapshot.Close` 停止告警 goroutine，并 Rollback 只读事务：

```go
func (s *snapshot) Close() error {
	close(s.stopc)
	<-s.donec
	return s.Tx.Rollback()
}
```

snapshot 不是把文件直接改名或复制当前 mmap；它持有 bbolt 的一致性只读视图，`WriteTo` 从这个 tx 读取数据。长期不关闭 snapshot 会延长旧 page 的 pin 时间。

### Defrag

`defrag` 的事务生命周期比 snapshot 更重：

1. `LockOutsideApply` 锁 batch tx，随后锁 `b.mu` 与 `b.readTx`，阻止新的 backend 写读。
2. 在数据库同目录创建 `db.tmp.*`，用原 Linux options 打开临时库。
3. `unsafeCommit(true)` 提交并停止旧可写事务，清空旧 read tx；`defragdb` 从旧库只读 tx 逐 bucket 复制到临时库可写 tx，每超过 `defragLimit=10000` 条就提交一次临时库，复制时使用 `FillPercent=0.9`。
4. 关闭旧库和临时库，`os.Rename` 用临时文件替换原 db。
5. 用原 `b.bopts` reopen，重建 backend 可写事务与只读 read tx。

复制失败时删除临时文件并恢复旧事务；rename 或 reopen 失败会走 Fatal。defrag 不会改变 etcd 的 MVCC 语义，它只是重新紧凑化 bbolt 文件并替换 backend 持有的数据库实例。

## Links

- [Core_Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [MVCC](/docs/CS/Framework/etcd/MVCC.md)
- [cluster](/docs/CS/Framework/etcd/cluster.md)
- [read](/docs/CS/Framework/etcd/read.md)
- [tuning](/docs/CS/Framework/etcd/tuning.md)
- [watch](/docs/CS/Framework/etcd/watch.md)

## References

1. [etcd v3.7.4 go.mod（bbolt v1.5.0 依赖）](https://github.com/etcd-io/etcd/blob/v3.7.4/go.mod)
2. [etcd v3.7.4：revision 与 tombstone 编码](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/revision.go)
3. [etcd v3.7.4：MVCC 读写事务](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore_txn.go)
4. [etcd v3.7.4：treeIndex 与 keyIndex](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/key_index.go)
5. [etcd v3.7.4：backend bucket 定义](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/schema/bucket.go)
6. [etcd v3.7.4：lease 持久化](https://github.com/etcd-io/etcd/blob/v3.7.4/server/lease/lease.go)
7. [etcd v3.7.4：MVCC 恢复](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore.go)
8. [etcd v3.7.4：backend 生命周期、Snapshot 与 Defrag](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/backend.go)
9. [etcd v3.7.4：backend 批量事务与写缓冲](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/batch_tx.go)
10. [etcd v3.7.4：backend 读缓冲](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/read_tx.go)
11. [etcd v3.7.4：Linux bbolt options](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/config_linux.go)
12. [etcd v3.7.4：backend freelist 配置解析](https://github.com/etcd-io/etcd/blob/v3.7.4/server/embed/config.go)
13. [etcd v3.4.9：历史 keyIndex 实现](https://github.com/etcd-io/etcd/blob/v3.4.9/mvcc/key_index.go)
14. [bbolt v1.5.0：page flag 与 page header](https://github.com/etcd-io/bbolt/blob/v1.5.0/internal/common/page.go)
15. [bbolt v1.5.0：meta 结构](https://github.com/etcd-io/bbolt/blob/v1.5.0/internal/common/meta.go)
16. [bbolt v1.5.0：数据库打开、分配与 freelist 加载](https://github.com/etcd-io/bbolt/blob/v1.5.0/db.go)
17. [bbolt v1.5.0：事务提交与落盘顺序](https://github.com/etcd-io/bbolt/blob/v1.5.0/tx.go)
18. [bbolt v1.5.0：hashmap freelist](https://github.com/etcd-io/bbolt/blob/v1.5.0/internal/freelist/hashmap.go)
19. [bbolt v1.5.0：freelist pending page 管理](https://github.com/etcd-io/bbolt/blob/v1.5.0/internal/freelist/shared.go)

