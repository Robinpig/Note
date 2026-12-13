# Compact

## Introduction

> [!NOTE]
> 本篇以 **etcd 3.7.4**（commit `2e8a5c99e4982c8d4c521be15364ea4c5c68a489`，Go 1.26）为源码基线。compact 回收的是 MVCC 历史版本，不是 Raft log snapshot，也不会直接缩小 bbolt 文件。

Compact（压缩）负责回收 [MVCC](/docs/CS/Framework/etcd/MVCC.md) 不断累积的历史版本占用的空间。etcd 保留每个 key 的完整修改历史，若不定期压缩，[boltdb](/docs/CS/Framework/etcd/boltdb.md) 的 db 文件会持续膨胀直至触发 `NOSPACE` alarm。压缩既可由客户端 API 人工发起，也可配置为自动周期/按版本执行。

从源码核实的关键点：

- **逻辑水位先推进，物理删除后完成**：接口先更新 `compactMainRev` 并把耗时任务放进 FIFO 队列；默认 RPC 返回时物理阶段可能仍在进行。
- **`physical=true` 只等待响应成员本地完成**：server 等待 `Physc` 后 force-commit backend，不等待所有 follower，也不执行 defrag。
- **删除记录不等于缩小文件**：删除的 page 进入 bbolt freelist 等待复用；要归还文件系统空间必须另行 defrag。
- **3.7 的 revision 已重构**：`revision{main,sub}` → `Revision{Main,Sub}`、`revToBytes` → `RevToBytes`，压缩代码使用 `BytesToRev` / `RevToBytes` 与 `schema.Key` bucket。

## Manifestation and Errors

先通过 `endpoint status` 取当前 revision，再发起压缩：

```shell
etcdctl endpoint status --write-out=json
etcdctl compact <revision>
```

服务端对压缩点有两种哨兵错误，定义在 `server/storage/mvcc/kvstore.go`：

```go
var (
	ErrCompacted = errors.New("mvcc: required revision has been compacted")
	ErrFutureRev = errors.New("mvcc: required revision is a future revision")
)
```

`rev <= compactMainRev` 返回 `ErrCompacted`，`rev > currentRev` 返回 `ErrFutureRev`。经 gRPC 错误映射后，两者都是 `codes.OutOfRange`：

```go
// api/v3rpc/rpctypes/error.go
ErrGRPCCompacted = status.Error(codes.OutOfRange, "etcdserver: mvcc: required revision has been compacted")
ErrGRPCFutureRev = status.Error(codes.OutOfRange, "etcdserver: mvcc: required revision is a future revision")
```

client-v3 分别暴露为 `rpctypes.ErrCompacted` 与 `rpctypes.ErrFutureRev`；排查时见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)。

## Compaction Phases

![compact 五阶段](img/etcd-compaction.svg)

图读法：左列五步必须按序发生，右列不是流程而是最容易被读错的五条边界。水位一推进读就被拒，但历史记录还在磁盘上；删掉的 page 进 freelist，文件要变小还得另做 defrag。

一次 compaction 跨越 Raft apply、逻辑水位、内存索引、backend 删除和完成标记：

1. **Apply and Advance Logical Watermark**：请求经 Raft 提交后 apply。`store.Compact` 在 `store.mu.Lock()` 内检查上次 compaction 是否完成，再由 `updateCompactRev` 在 `revMu` 下推进 `compactMainRev`、持久化 scheduled revision 并立即 `ForceCommit`。从这一刻起，早于该水位的读会被拒绝，即使历史记录尚未删完。
2. **Compact Tree Index**：FIFO scheduler 调用 `kvindex.Compact`，裁剪每个 key 不再需要的 revision 代际，计算出必须保留的 `keep` 集合，并删除只剩空 generation 的树节点。
3. **Delete Backend Revisions**：按 revision 顺序分批扫描 `key` bucket，删除不在 `keep` 中的记录。full nonfinal batch 解锁后显式 `ForceCommit`，再按配置让出执行时间。
4. **Mark Finished**：final short batch 写入 `finishedCompact` 后 `tx.Unlock()`，删除循环内没有显式 `ForceCommit`。`scheduleCompaction` 返回后关闭完成 channel `Physc`。
5. **Physical RPC Completion**：只有 `CompactionRequest.Physical=true` 时，server 才等待 `Physc`，随后在 backend exchange 锁保护下 `ForceCommit`，确保 finished 元数据落盘。

```go
// server/storage/mvcc/kvstore.go
func (s *store) Compact(trace *traceutil.Trace, rev int64) (<-chan struct{}, error) {
	s.mu.Lock()
	prevCompactionCompleted := s.checkPrevCompactionCompleted()
	ch, prevCompactRev, err := s.updateCompactRev(rev)
	trace.Step("check and update compact revision")
	if err != nil {
		s.mu.Unlock()
		return ch, err
	}
	s.mu.Unlock()

	return s.compact(trace, rev, prevCompactRev, prevCompactionCompleted), nil
}
```

```go
// server/storage/mvcc/kvstore.go
func (s *store) updateCompactRev(rev int64) (<-chan struct{}, int64, error) {
	s.revMu.Lock()
	if rev <= s.compactMainRev {
		ch := make(chan struct{})
		f := schedule.NewJob("kvstore_updateCompactRev_compactBarrier", func(ctx context.Context) { s.compactBarrier(ctx, ch) })
		s.fifoSched.Schedule(f)
		s.revMu.Unlock()
		return ch, 0, ErrCompacted
	}
	if rev > s.currentRev {
		s.revMu.Unlock()
		return nil, 0, ErrFutureRev
	}
	compactMainRev := s.compactMainRev
	s.compactMainRev = rev

	SetScheduledCompact(s.b.BatchTx(), rev)
	// ensure that desired compaction is persisted
	// gofail: var compactBeforeCommitScheduledCompact struct{}
	s.b.ForceCommit()
	// gofail: var compactAfterCommitScheduledCompact struct{}

	s.revMu.Unlock()

	return nil, compactMainRev, nil
}
```

默认的非 physical RPC 只保证逻辑水位与调度完成，不保证 backend 删除和 finished 元数据已经提交。`compactMainRev` 同时也是 read 与 watch 判断历史是否可读的依据。

## Crash Recovery

恢复时同时读取 scheduled 与 finished 两个水位，并且**值和是否存在标记都必须一致**，才认为上次 compaction 已完成：

```go
// server/storage/mvcc/kvstore.go
func (s *store) checkPrevCompactionCompleted() bool {
    tx := s.b.ReadTx()
    tx.RLock()
    defer tx.RUnlock()
    scheduledCompact, scheduledCompactFound := UnsafeReadScheduledCompact(tx)
    finishedCompact, finishedCompactFound := UnsafeReadFinishedCompact(tx)
    return scheduledCompact == finishedCompact && scheduledCompactFound == finishedCompactFound
}
```

这组元数据还防止 revision 回退：如果最新记录是 tombstone，而进程在物理删除后、写 finished 水位前崩溃，重启后仅扫描剩余记录会得到偏小的 `currentRev`。restore 同时用 finished 与 scheduled 水位兜底：

```go
// server/storage/mvcc/kvstore.go
{
	s.revMu.Lock()
	s.currentRev = <-revc

	// keys in the range [compacted revision -N, compaction] might all be deleted due to compaction.
	// the correct revision should be set to compaction revision in the case, not the largest revision
	// we have seen.
	if s.currentRev < s.compactMainRev {
		s.currentRev = s.compactMainRev
	}

	// If the latest revision was a tombstone revision and etcd just compacted
	// it, but crashed right before persisting the FinishedCompactRevision,
	// then it would lead to revision decreasing in bbolt db file. In such
	// a scenario, we should adjust the current revision using the scheduled
	// compact revision on bootstrap when etcd gets started again.
	//
	// See https://github.com/etcd-io/etcd/issues/17780#issuecomment-2061900231
	if s.currentRev < scheduledCompact {
		s.currentRev = scheduledCompact
	}
	s.revMu.Unlock()
}
```

恢复时若 `scheduledCompact > finishedCompact`，会重新调度压缩，继续完成上次未完成的工作。physical RPC 在返回前额外 `ForceCommit`，正是为了降低“删除已发生、finished 尚未持久化”的崩溃窗口。

## Physical Compaction and Defrag

`CompactionRequest.Physical` 仍通过 Raft 进入 apply；apply 层只返回完成 channel，真正的等待与最终提交发生在 server RPC 路径：

```go
// server/etcdserver/v3_server.go
if r.Physical && result != nil && result.Physc != nil {
	<-result.Physc
	// The compaction is done deleting keys; the hash is now settled
	// but the data is not necessarily committed. If there's a crash,
	// the hash may revert to a hash prior to compaction completing
	// if the compaction resumes. Force the finished compaction to
	// commit so it won't resume following a crash.
	//
	// `applySnapshot` sets a new backend instance, so we need to acquire the bemu lock.
	s.bemu.RLock()
	s.be.ForceCommit()
	s.bemu.RUnlock()
	trace.Step("physically toApply compaction")
}
```

client-v3 用 `WithCompactPhysical()` 打开该选项：

```go
// client/v3/compact_op.go
// WithCompactPhysical makes Compact wait until all compacted entries are
// removed from the etcd server's storage.
func WithCompactPhysical() CompactOption {
	return func(op *CompactOp) { op.physical = true }
}
```

因此 `physical=true` 的准确语义是：**处理该 RPC 的成员已完成本地物理删除，并 force-commit backend**。它不表示所有 follower 已完成本地压缩，也不表示文件系统空间已经收缩。

这里的 “physical” 不等于 defrag：

| 操作 | 删除历史记录 | 把空闲页还给文件系统、缩小 db 文件 |
| :--- | :---: | :---: |
| MVCC compact | 是 | 否 |
| defrag | 否，只重建已有数据 | 是 |

compact 删除的 bbolt 页进入 freelist，供后续写入复用；文件大小通常保持不变，也不保证缩小。需要缩小磁盘占用时另行执行 defrag，并逐节点评估其锁与重写数据库的影响。

## The Compaction Pipeline

请求进入后：KV Server 把 Compact 打包成提案交给 Raft；提交后 apply 模块调 MVCC 的 `Compact`。核心是 `scheduleCompaction`：先用内存索引算出需保留的 revision 集合 `keep`，再分批扫描 backend 的 `key` bucket 删除不在 `keep` 中的条目：

```go
// server/storage/mvcc/kvstore_compaction.go
func (s *store) scheduleCompaction(compactMainRev, prevCompactRev int64) (KeyValueHash, error) {
	totalStart := time.Now()
	keep := s.kvindex.Compact(compactMainRev)
	indexCompactionPauseMs.Observe(float64(time.Since(totalStart) / time.Millisecond))

	totalStart = time.Now()
	defer func() { dbCompactionTotalMs.Observe(float64(time.Since(totalStart) / time.Millisecond)) }()
	keyCompactions := 0
	defer func() { dbCompactionKeysCounter.Add(float64(keyCompactions)) }()
	defer func() { dbCompactionLast.Set(float64(time.Now().Unix())) }()

	end := make([]byte, 8)
	binary.BigEndian.PutUint64(end, uint64(compactMainRev+1))

	batchNum := s.cfg.CompactionBatchLimit
	h := newKVHasher(prevCompactRev, compactMainRev, keep)
	last := make([]byte, 8+1+8)
	for {
		var rev Revision

		start := time.Now()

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

		if len(keys) < batchNum {
			// gofail: var compactBeforeSetFinishedCompact struct{}
			UnsafeSetFinishedCompact(tx, compactMainRev)
			tx.Unlock()
			dbCompactionPauseMs.Observe(float64(time.Since(start) / time.Millisecond))
			// gofail: var compactAfterSetFinishedCompact struct{}
			hash := h.Hash()
			size, sizeInUse := s.b.Size(), s.b.SizeInUse()
			s.lg.Info(
				"finished scheduled compaction",
				zap.Int64("compact-revision", compactMainRev),
				zap.Duration("took", time.Since(totalStart)),
				zap.Int("number-of-keys-compacted", keyCompactions),
				zap.Uint32("hash", hash.Hash),
				zap.Int64("current-db-size-bytes", size),
				zap.String("current-db-size", humanize.Bytes(uint64(size))),
				zap.Int64("current-db-size-in-use-bytes", sizeInUse),
				zap.String("current-db-size-in-use", humanize.Bytes(uint64(sizeInUse))),
			)
			return hash, nil
		}

		tx.Unlock()
		// update last
		last = RevToBytes(Revision{Main: rev.Main, Sub: rev.Sub + 1}, last)
		// Immediately commit the compaction deletes instead of letting them accumulate in the write buffer
		// gofail: var compactBeforeCommitBatch struct{}
		s.b.ForceCommit()
		// gofail: var compactAfterCommitBatch struct{}
		dbCompactionPauseMs.Observe(float64(time.Since(start) / time.Millisecond))

		select {
		case <-time.After(s.cfg.CompactionSleepInterval):
		case <-s.stopc:
			return KeyValueHash{}, fmt.Errorf("interrupted due to stop signal")
		}
	}
}
```

这里必须区分两种批次：

- **full nonfinal batch**：`len(keys) == batchNum`，走循环末尾的 `tx.Unlock()`，随后显式 `s.b.ForceCommit()`，再等待 `CompactionSleepInterval` 或停止信号。
- **final short batch**：`len(keys) < batchNum`，写入 `finishedCompact` 后只 `tx.Unlock()` 并返回；删除循环内没有显式 `ForceCommit`。

“final 没有显式 ForceCommit”不等于“final 一定未提交”：`batchTxBuffered.Unlock()` 在 pending delete 非零或达到 batch limit 时仍可能自动 commit；physical RPC 返回前还会再 force-commit 一次。`batchNum` 对应 `--compaction-batch-limit`，用于限制单批删除量；`newKVHasher` 计算一致性哈希，供 [monitoring](/docs/CS/Framework/etcd/monitoring.md) 的 compact hash 校验使用。

## keyIndex Compaction

`keep` 集合来自 `treeIndex.Compact`。它遍历每个 `keyIndex` 调 `compact`：`doCompact` 从最新往回走（`generation.walk` 是降序），把“不晚于 `atRev` 的最大 revision”放进 `available`；`compact` 再裁剪选中的 generation 并丢弃更早 generation。若 key 最终只剩空 generation，`treeIndex.Compact` 会从 B-tree 删除该节点。

用于哈希兼容的 `keep` 不修改索引，只复用 `doCompact` 的结果；当 compaction 点恰好是 tombstone 时，它从 `available` 删除该 tombstone：

```go
// server/storage/mvcc/key_index.go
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

所以索引裁剪与 backend 删除不是同一件事：`compact` 必须保留 compaction 点可见的状态，`keep` 则决定哪些 revision 记录继续留在 backend 并参与哈希。generation 的完整保留规则与 restore 语义见 treeIndex 文档。

## Effects on Revision, Watch and Long Reads

### Revision and Range

compaction 不分配新 revision，也不会让 `currentRev` 回退；它推进 `compactMainRev`，缩小可读取的历史区间。`rangeKeys` 只在归一后的请求 revision **小于** `compactMainRev` 时返回 `ErrCompacted`，等于 compaction 点仍可读。响应 header 仍返回读事务打开时的 `currentRev`，不是 compaction revision。

### Watch

落后 watcher 的最小 revision 小于 `compactMainRev` 时，服务端发送 `CompactRevision` 并将其移出 watcher group：

```go
// server/storage/mvcc/watcher_group.go
func (wg *watcherGroup) chooseAll(curRev, compactRev int64) int64 {
	minRev := int64(math.MaxInt64)
	for w := range wg.watchers {
		if w.minRev > curRev {
			// after network partition, possibly choosing future revision watcher from restore operation
			// with watch key "proxy-namespace__lostleader" and revision "math.MaxInt64 - 2"
			// do not panic when such watcher had been moved from "synced" watcher during restore operation
			if !w.restore {
				panic(fmt.Errorf("watcher minimum revision %d should not exceed current revision %d", w.minRev, curRev))
			}

			// mark 'restore' done, since it's chosen
			w.restore = false
		}
		if w.minRev < compactRev {
			select {
			case w.ch <- WatchResponse{WatchID: w.id, CompactRevision: compactRev}:
				w.compacted = true
				wg.delete(w)
			default:
				// retry next time
			}
			continue
		}
		if minRev > w.minRev {
			minRev = w.minRev
		}
	}
	return minRev
}
```

client-v3 把带 `CompactRevision` 的响应映射为 `ErrCompacted`。客户端必须从新的 compaction 点重新拉取状态，再建立 watch；不能假设所有历史都永久可回放。起点恰好等于 `compactMainRev` 不会命中上述 `< compactRev` 的取消条件。

### Long Read Transactions

这里有两层不同的交互：

- `store.Read` 从打开到 `End` 持有 `store.mu.RLock()`；公开的 `store.Compact` 在推进逻辑水位前获取 `store.mu.Lock()`。因此正常 compaction 会等待已打开的长读事务结束，不会在其期间推进水位。但 `rangeKeys` 的 compaction 检查仍读取实时 `tr.s.compactMainRev`，不是事务快照 `tr.firstRev`。
- 逻辑水位推进后，backend 物理删除在后台进行。`ConcurrentReadTx` 复制 read buffer，并通过 `txWg` 保留旧 bbolt read transaction；共享 buffer 的读事务则长期持有 `readTx.RLock`，可能延迟 buffer writeback / commit。对 revision 不低于 compaction 点的读，保留的 `keep` 记录与 backend 快照共同保证可读取。

依赖旧 revision 的长事务或 STM 重试，在 compaction 超过其 read revision 后可能持续得到 `ErrCompacted`，需要重新读取并建立新快照，而不是无限重试同一个旧 revision。

## Auto Compaction

生产应配置自动压缩，避免人工介入：

```shell
--auto-compaction-mode=periodic --auto-compaction-retention=1h
# 或
--auto-compaction-mode=revision --auto-compaction-retention=1000
```

两种模式的实际触发时机与直觉不同（详见 [troubleshooting](/docs/CS/Framework/etcd/troubleshooting.md)）：

- `revision` 模式按数量保留，检查周期固定为 5 分钟，每次尝试压到 `最新 revision - retention`；目标 `<= 0` 或与上次成功值相同时跳过，**不是**达到阈值就立即压缩。
- `periodic` 模式每 `min(period, 1h)/10` 采样一次 revision，失败时也按该间隔重试；**首次压缩发生在完整 period 之后**。成功后的 compact interval 是 `min(period, 1h)`，不是永远按 1/10 period 压缩。设 `10h` 表示首次 10 小时后尝试，此后每 1 小时尝试；设 `10m` 表示首次 10 分钟后尝试，此后每 10 分钟尝试。

```go
// server/etcdserver/api/v3compactor/periodic.go
// if given compaction period x is <1-hour, compact every x duration.
// (e.g. --auto-compaction-mode 'periodic' --auto-compaction-retention='10m', then compact every 10-minute)
// if given compaction period x is >1-hour, compact every hour.
// (e.g. --auto-compaction-mode 'periodic' --auto-compaction-retention='2h', then compact every 1-hour)
func (pc *Periodic) getCompactInterval() time.Duration {
	itv := pc.period
	if itv > time.Hour {
		itv = time.Hour
	}
	return itv
}

func (pc *Periodic) getRetentions() int {
	return int(pc.period/pc.getRetryInterval()) + 1
}

const retryDivisor = 10

func (pc *Periodic) getRetryInterval() time.Duration {
	itv := pc.period
	if itv > time.Hour {
		itv = time.Hour
	}
	return itv / retryDivisor
}
```

自动压缩构造的 `CompactionRequest` 只设置 revision，`Physical` 默认为 false；因此自动压缩只等待逻辑压缩调度完成，不等待 backend 的本地物理删除完成。

## Links

- [Core_Mechanisms（compaction 的持久化与恢复顺序）](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [concurrency（STM readSet 受历史压缩影响）](/docs/CS/Framework/etcd/concurrency.md)
- [etcd](/docs/CS/Framework/etcd/etcd.md)
- [treeIndex（generation 裁剪与 keep 集合）](/docs/CS/Framework/etcd/treeIndex.md)
- [tuning（--auto-compaction-mode / --quota-backend-bytes）](/docs/CS/Framework/etcd/tuning.md)

## References

1. [etcd v3.7.4 源码（server/storage/mvcc/kvstore_compaction.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore_compaction.go)
2. [etcd v3.7.4 源码（server/storage/mvcc/key_index.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/key_index.go)
3. [etcd v3.7.4 源码（server/storage/mvcc/kvstore.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/kvstore.go)
4. [etcd v3.7.4 源码（server/etcdserver/v3_server.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/v3_server.go)
5. [etcd v3.7.4 源码（server/storage/backend/batch_tx.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/backend/batch_tx.go)
6. [etcd v3.7.4 源码（server/etcdserver/api/v3compactor/periodic.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/etcdserver/api/v3compactor/periodic.go)
7. [etcd v3.7.4 源码（server/storage/mvcc/watcher_group.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/server/storage/mvcc/watcher_group.go)
8. [etcd v3.7.4 API（api/etcdserverpb/rpc.proto）](https://github.com/etcd-io/etcd/blob/v3.7.4/api/etcdserverpb/rpc.proto)
9. [etcd v3.7.4 客户端（client/v3/compact_op.go）](https://github.com/etcd-io/etcd/blob/v3.7.4/client/v3/compact_op.go)
10. [etcd Documentation - Maintenance](https://etcd.io/docs/v3.7/op-guide/maintenance/)

