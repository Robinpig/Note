> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

写路径是 RocksDB 全部性能故事的起点，也是它给出三个承诺的地方：**持久性**（WAL）、**吞吐**（组提交）、**自保**（写停顿）。这三件事都发生在同一段代码 `DBImpl::WriteImpl` 里，而且顺序不能随意调换。

先把结论放在前面：一次写只会做「入队 → 一次日志追加 → 一次内存插入 → 发布序号」，真正的重活（flush、compaction、备份）全在后台。前台线程之所以能扛住高并发，是因为它几乎不碰锁——把等待和重写都推给了别人。

## Write Path Step by Step

`DBImpl::WriteImpl` 的骨架在 v11.14.0 里没变，六步依次是：

1. **`PreprocessWrite`**：处理 `WriteBufferManager` 触发的 flush、`flush_scheduler` 里排队的列族 flush、必要的 WAL 轮转（`SwitchWAL`），以及最关键的 `DelayWrite`——**写停顿的等待发生在写 WAL 之前**，所以被限速的写不会污染日志。
2. **`EnterAsBatchGroupLeader`**：当前线程进 `WriteThread` 队列；要么成为 leader，要么被前面的 leader 吸收。
3. **`WriteGroupToWAL`**：整组的 batch 合并成一次日志追加；组内有 `sync=true` 的写时，一次 `fsync` 覆盖全组。
4. **pre-release 回调**：WAL 已落地、memtable 尚未插入的窗口，事务与两阶段提交在这里拿到提交点。
5. **`WriteBatchInternal::InsertInto`**：逐条插入各自列族的 memtable；`two_write_queues` 打开时这一步可与其他线程并发。
6. **`ExitAsBatchGroupLeader`**：leader 替 follower 完成回调、发布序号、唤醒等待者。

![图 1. 一次 Write 的六步：读法——第 3 步（WAL）必须在第 5 步（memtable）之前，中间的第 4 步是事务拿到提交点的位置](./img/rocksdb-write-pipeline.svg)

**WAL 先于 memtable 不是风格问题**：memtable 是可丢的内存结构，WAL 是不可丢的磁盘记录。反过来写，就会在「日志未落地、数据已可见」的瞬间崩溃后留下无法恢复的状态。

序号的分配也在这条路上：一个 batch 内的记录共享一段递增区间；相对的，读侧可见性看的是 `GetLastPublishedSequence()` 而不是「最后写入的序号」——两者的差别正是 prepared transaction 的生存空间（见 [Transactions](/docs/CS/DB/RocksDB/Transactions.md)）。

## Group Commit and WriteOptions

组提交把多个并发小写攒成一次日志 IO，这是 RocksDB 在小写场景下吞吐远高于「一写一 fsync」的根本原因。合并规模有硬上限：`max_write_batch_group_size_bytes` 默认 **1 MB**；并且当 leader 自身小于该值的 1/8 时，只允许再吸收大约同样体量的 follower——这条细节保证「小写高并发能攒批」而「单条大写不会把别人的写拖成一坨」。

`WriteOptions` 决定单次写的持久性与延迟契约：

| 字段 | 默认 | 语义与代价 |
| :--- | :--- | :--- |
| `sync` | `false` | 不做 `WritableFile::Sync`。进程崩溃不丢，整机掉电会丢未刷盘的日志尾部 |
| `disableWAL` | `false` | 关日志换吞吐。Backup 依赖 WAL 备份未 flush 的 memtable，关 WAL 就必须先 flush |
| `no_slowdown` | `false` | 置 true 时遇停顿**立即返回** `Status::Incomplete("Write stall")`，不等待 |
| `low_pri` | `false` | 走独立低优先级限速通道（默认 1 MB/s），适合后台导入不挤前台 |
| `ignore_missing_column_families` | `false` | batch 里含不存在的 CF 时是否报错 |
| `memtable_insert_hint_per_batch` | `false` | 每个 batch 取一次 skiplist 插入提示，顺序写同一段 key 空间时省开销 |

`sync=false` 给的是**进程级**持久性而非掉电级：这在实际部署里通常够用（机器崩溃远多于进程崩溃），但跨可用区的强一致必须靠 `sync=true` 或上层复制。

## MemTable and Flush

memtable 是 `MemTable`，底层有序结构由 `MemTableRep` 提供，默认 `SkipListFactory`——**只有 skiplist 支持并发写**，换成别的实现等于放弃第 5 步的并行性。内存来自 `ConcurrentArena`，所以分配不需要全局锁。

一个命名陷阱：**v11 里没有 `ImmutableMemTable` 这个类**（只有 `ImmutableMemTableOptions`）。所谓「immutable memtable」指的是已经封存、挂进 `MemTableList` 等待 flush 的 `MemTable` 对象。

| 选项 | 默认 | 含义 |
| :--- | :--- | :--- |
| `write_buffer_size` | 64 MB | 单个 memtable 上限，到点封存并 flush |
| `max_write_buffer_number` | 2 | mem + imm 总数上限，撞上即停写 |
| `min_write_buffer_number_to_merge` | 1 | flush 前先在内存里合并几个 memtable，换更少的 L0 文件 |
| `max_write_buffer_size_to_maintain` | 0 | 保留旧 memtable 内存复用，减少分配抖动 |
| `db_write_buffer_size` | 0 | 跨列族的 memtable 总量上限 |
| `write_buffer_manager` | `nullptr` | 与上一项二选一，设置后优先生效，可 `allow_stall` |

flush 的产物是一批 L0 的 SST，同时产生一条 `VersionEdit` 落 MANIFEST、安装新 `SuperVersion`。L0 堆积会立刻变成压实压力与写停顿，两者是同一件事的两端（见 [Compaction](/docs/CS/DB/RocksDB/Compaction.md)）。

## WAL

WAL 文件名为 `<db>/%06llu.log`，归档后搬到 `<db>/archive/%06llu.log`。物理格式是**分块记录流**：块大小 32768 字节，普通记录头 7 字节、可回收记录头 11 字节；跨块的记录会被切分成 `First/Middle/Last` 片段，块尾剩余空间用 `kZeroType` 填充。

参数上有四个坑：

- **`WAL_ttl_seconds` 与 `WAL_size_limit_MB`** 只作用于**归档**的 WAL；两者都为 0 时，作废日志直接删除、不做归档保留。字段名后缀是 `_MB` 不是 `_bytes`。
- **`max_total_wal_size`** 设为 0 时按 `Σ(write_buffer_size × max_write_buffer_number) × 4` 动态计算，且**只在列族数 > 1 时生效**。它的作用是：某个 CF 长期不写、memtable 不满，其 WAL 无法释放，超过总量就强制 flush 那些 stale 的 CF 来回收日志。
- `manual_wal_flush = false`：置 true 时日志写入不立即下发到文件系统，由 `FlushWAL()` 控制，用持久性窗口换吞吐。
- `bytes_per_sync` **不适用于 WAL**，要平滑 fsync 抖动得用 `wal_bytes_per_sync`；`strict_bytes_per_sync` 则把两者都变成强制行为。

一致性校验有两条路：`track_and_verify_wals_in_manifest`（把每个 WAL 事件写进 `VersionEdit`）与其 EXPERIMENTAL 替代者 `track_and_verify_wals`（只跟踪已关闭的 WAL，`SyncWAL()`/`sync=true` 不计入，也不支持 Secondary Instance）。日志复用由 `recycle_log_file_num` 与 EXPERIMENTAL 的 `async_wal_precreate` 控制，两者在参数清洗时互斥。

11.9 起 `TransactionLogIterator` **更名为 `WalIterator`**（头文件 `wal_iterator.h`），旧名仍可用；它迭代的就是 WAL 本身，与 `TransactionDB` 无关。11.14 修掉了 `recycle_log_file_num > 0` 时旧 WAL 被复用又截断、导致已 ack 的 `sync` 写丢失的竞态。

## SuperVersion and MANIFEST

写路径每次 flush/compaction 之后要落两件事：

- `VersionSet::LogAndApply` 把 `VersionEdit` 应用为新 `Version`、持久化到 MANIFEST、安装新 `SuperVersion`。它**会中途释放 DB mutex**，并要求无并发调用——这是「flush 与 compaction 必须串行化到同一临界区」的根因。
- `SuperVersion` = `{cfd, mem, imm, current, mutable_cf_options, version_number, write_stall_condition}`。读侧拿到它就不会看到半个新版本，且线程本地命中时连引用计数都不做。

MANIFEST 自身的管理在 11.x 有语义变化：`max_manifest_file_size` 名义默认 1 GB，但已从硬上限改成**自动调优的下限**——实际滚动大小取 `max(该值, 估计压缩后大小 × (1 + max_manifest_space_amp_pct/100))`，后者默认 500。文件名 `MANIFEST-%06llu`，`CURRENT` 只存当前 MANIFEST 名。`VersionEdit` 的 tag 里带 `kTagSafeIgnoreMask` 位的记录，遇到不认识的版本会被安全忽略，这是前向兼容的实现。

11.13 新增 `track_options_file_number_in_manifest`：把 OPTIONS 文件号也提交进 MANIFEST，列族的创建/删除与配置快照一次提交；崩溃后「没有 commit 的更新 OPTIONS 文件」会被忽略。默认关闭，属于灰度项。

## Write Stall

写停顿是 RocksDB 最常见的故障形态，也是它的自保机制：**后台跟不上前台时，宁可让写变慢或停住，也不让内存与 L0 无限膨胀**。

判定函数是 `ColumnFamilyData::GetWriteStallConditionAndCause`，顺序固定，先命中先生效：

| 序 | 归因 | 条件 | 动作 |
| :--- | :--- | :--- | :--- |
| 1 | memtable 积压 | imm 数 ≥ `max_write_buffer_number` | **stop** |
| 2 | L0 文件数 | ≥ `level0_stop_writes_trigger`（36） | **stop** |
| 3 | 待压实字节 | ≥ `hard_pending_compaction_bytes_limit`（256 GiB） | **stop** |
| 4 | memtable 积压 | `max_write_buffer_number > 3` 且 imm ≥ max-1 | delay |
| 5 | L0 文件数 | ≥ `level0_slowdown_writes_trigger`（20） | delay |
| 6 | 待压实字节 | ≥ `soft_pending_compaction_bytes_limit`（64 GiB） | delay |

![图 2. 写停顿的六级判定：读法——自上而下先命中先生效；前三项直接停写，后三项只减速](./img/rocksdb-stall-ladder.svg)

两点容易忽略：**第 2、3、5、6 项都以「自动压实开启」为前提**，关掉自动压实不是消除停写，而是把风险挪回 memtable；**判定按列族做，限速由全实例共享的 `WriteController` 执行**——一个冷列族积压，所有热列族一起变慢。

delay 的执行者是 `WriteController`：默认 32 MB/s，每 1 ms 补充 credit，最小延迟也是 1 ms；`delayed_write_rate = 0` 时优先取 rate limiter 的速率，没有 limiter 则落到 16 MB/s。`low_pri` 的写走另一条 1 MB/s 的独立通道。定位时先看 `rocksdb.stall-micros` 与 `WriteStallInfo` 事件，确认是哪个 CF、哪一级触发的，再决定加后台线程还是调阈值。

## 11.9–11.14 的写侧变化

- **11.9**：压缩自动跳过（`CompressionOptions::auto_skip`）取代 `CreateAutoSkipCompressionManager()`；`CoroDB` 与 `read_io_executor_threads` 把异步读的线程池也纳入配置。
- **11.12**：`WriteBufferManager` 支持按策略刷「最旧列族」或「最大列族」（`WriteBufferFlushPolicy`），并可跨 DB 批量刷最大者；`IngestExternalFileOptions::write_global_seqno` 删除。
- **11.13**：`max_bgerror_resume_count <= 0` 时压实/flush 的可重试 IO 错误不再静默重试，升级为**硬后台错误**，写会停到 `DB::Resume()` 被调用。
- **11.14**：主库 `GetSnapshot()`/`ReleaseSnapshot()` 在常见路径不再抢 DB mutex（列表拆 16 个 per-CPU shard），长事务读视图的代价下降；新增 `mutex_hold_log_threshold_us`（默认 0，关闭）可在 `kAll` 统计级别下采样记录长持有的 DB mutex；`use_separate_remote_compaction_pool` 把远端压实放到独立线程池。

## Pitfalls

- `disableWAL` 只适合「数据能从别处完整重建」的批量导入；配 Backup/Checkpoint 使用时必须先 flush。
- `no_slowdown = true` 会让写快速失败而不是排队，业务侧必须自己实现重试或降级，否则表现为「偶发写失败」。
- 列族很多时核算 `db_write_buffer_size` 与 `max_total_wal_size`，否则「某个 CF 长期不写」会长期占着 WAL。
- `Options::parallelism` 这个字段不存在；要加并发只有 `DBOptions::IncreaseParallelism()` 与 `max_background_jobs`。
- `max_background_compactions` / `max_background_flushes` 已 DEPRECATED（默认 `-1`），仍会按「两者之和」换算成 `max_background_jobs`；两套参数混用会让实际线程数不符合预期，统一用 `max_background_jobs`。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Recovery](/docs/CS/DB/RocksDB/Recovery.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [Transactions](/docs/CS/DB/RocksDB/Transactions.md)

## References

1. [Wiki: Write Stalls](https://github.com/facebook/rocksdb/wiki/Write-Stalls)
2. [Wiki: MemTable](https://github.com/facebook/rocksdb/wiki/MemTable)
3. [Wiki: MANIFEST](https://github.com/facebook/rocksdb/wiki/MANIFEST)
4. [Wiki: Low Priority Write](https://github.com/facebook/rocksdb/wiki/Low-Priority-Write)
5. [Source: db/db_impl/db_impl_write.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/db_impl/db_impl_write.cc)
6. [Source: db/column_family.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/column_family.cc)
