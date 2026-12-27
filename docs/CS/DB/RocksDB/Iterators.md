> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

`Iterator` 是 RocksDB 唯一对外的扫描接口，但它背后是两层完全不同的东西：

- **合并层**：`MergingIterator` 把 memtable、immutable、各层 SST 的子迭代器按**内部键**归并成一条有序流；
- **折叠层**：`DBIter` 吃这条内部键流，把同一用户键的多个版本、墓碑、合并算子折成「一个键一个值」。

用户拿到的 `Iterator` 是折叠层的产物。所以「迭代慢」不是一个问题，而是三件事：归并多少路、折叠要做多少判断、以及一次 `Seek` 到底允许读多少块。

![图 1. Iterator 的两层折叠与四道边界：读法——上层只解决「谁和谁归并」，下层解决「哪一版可见」，四道边界决定「一次扫描能碰多少数据」](./img/rocksdb-iterator.svg)

## Two Layers

### 合并层

`NewMergingIterator(comparator, children, n, arena, prefix_seek_mode)` 要求 `n >= 0`，并且**不做重复抑制**：同一个键出现在 K 个子迭代器里就会被吐出 K 次——去重是折叠层的责任。

实际构建走 `MergeIteratorBuilder`，它有两个互斥的加法：

| 接口 | 语义 |
| :--- | :--- |
| `AddIterator(point_iter)` | 只加点键迭代器 |
| `AddPointAndTombstoneIterator(point_iter, tombstone_iter, tombstone_iter_ptr)` | 点键 + 区间墓碑（`TruncatedRangeDelIterator`）一起挂上 |

区间墓碑这一路有个细节：`tombstone_iter_ptr` **只应由 `LevelIterator` 设置**。原因是 level 迭代器在切换到下一个 SST 时要更新自己持有的区间墓碑迭代器，而它拿到的地址就是合并迭代器内部存 `tombstone_iter` 的位置——`Finish()` 时才回填。如果只给了一个非 level 的点迭代器且没有区间墓碑，`Finish()` 会**直接把那个点迭代器返回**，不再多套一层归并。

另外两个开关值得记住：

- `GetArena()` 暴露合并迭代器自己的 arena，子迭代器从这里分配，避免每个文件一次堆分配；
- `Finish(db_iter)` 会把 memtable 区间墓碑的地址交给 DB 层，扫描过程中 memtable 刷新后能就地更新，不必重建整条归并链。

### 折叠层

`DBIter` 的职责写在它自己的头注释里：把 internal key（user key + seqno + type）转成合适的用户键。版本、墓碑、合并算子都在这一层处理。头文件给的例子很能说明问题——输入流里有：

```text
AAA / v3 / seq100
AAA / v2 / seq97
AAA / v1 / seq95
BBB / v1 / seq90
BBC / Delete / seq98
BBC / v1 / seq95
```

快照在 102 时它只暴露 `AAA=v3`、`BBB=v1`；快照在 96 时则暴露 `AAA=v1`、`BBB=v1`、`BBC=v1`。也就是说：**折叠层同时在做三件事**——挑出快照可见的最新版本、把 Delete 处理成「键消失」、把 Merge 向左找基底求值。

方向由成员 `direction_` 记录（`kForward` / `kReverse`）。正向扫描只需要「当前键」，反向扫描必须自己维护「上一个键」才能判断重复，所以同一个 DBIter 上正反切换是有成本的，长扫描不要来回掉头。

`DBIter::NewIter(env, read_options, ...)` 还接一个 `active_mem` 指针：非空时，扫描过程中可以按 `memtable_op_scan_flush_trigger` / `memtable_avg_op_scan_flush_trigger` 把这张 memtable 标记为待刷——这是「大扫描把 memtable 拖得太大」的一种对策。

## Four Boundaries

### Bounds：半开区间

| 选项 | 语义 |
| :--- | :--- |
| `iterate_lower_bound` | **闭**区间下界；反向迭代越过它就 `Valid()==false` |
| `iterate_upper_bound` | **开**区间上界；上界值本身不会被返回；非空时 `SeekToLast()` 定位到小于上界的第一个键 |

两个 bound 都有两条附加约束：

- 有 `prefix_extractor` 时，`Seek` 目标与 `iterate_lower_bound` **必须同前缀**，否则前缀域外的次序没有保证；
- 开了用户定义时间戳时，两个 bound 都指向**不含时间戳的 key**。

### Prefix：三种 seek 模式的取舍

| 模式 | 行为 |
| :--- | :--- |
| `total_order_seek = true` | 强制全序 seek，放弃前缀过滤 |
| `auto_prefix_mode = true` | 默认按全序，但能证明「结果不变」时切到前缀模式 |
| `prefix_same_as_start = true` | 只在前缀内迭代，边界依赖**可变的** `prefix_extractor` |

`auto_prefix_mode` 有一个官方承认的 BUG：当 `iterate_upper_bound` 的前缀与 seek key 不同时，靠 `IsSameLengthImmediateSuccessor` + `SliceTransform::FullLengthEnabled` 推断前缀模式，会让「短于完整前缀」的键被漏掉——而这些键在全序模式下本来会出现。

v9.7.0 加了 `prefix_seek_opt_in_only`，官方预期它将来变成默认。打开后语义收紧成：

- 只有设了 `prefix_same_as_start` 或 `auto_prefix_mode` 才用前缀 seek；
- 反过来，这两个开关现在**允许**在 `total_order_seek = true` 时也做前缀过滤。

### Read tier：能看见哪几层

| 取值 | 可见数据 |
| :--- | :--- |
| `kReadAllTier`（默认） | memtable、块缓存、OS 缓存、磁盘 |
| `kBlockCacheTier` | memtable + 块缓存，不触发磁盘读 |
| `kPersistedTier` | 只看已持久化数据 |
| `kMemtableTier` | 只看 memtable |

`kMemtableTier` 是「调试 / 内部用」的层级，它的副作用正是 11.14 修掉的一个数据丢失 bug：这类迭代器曾能在 `min_tombstones_for_range_conversion` 打开时插入区间墓碑，把只存在于 SST 的活键删掉。修复后的规则是：**读路径的区间墓碑转换只对 `kReadAllTier` 生效**。

### Table filter：整表跳过

`ReadOptions::table_filter` 是「按表属性决定这张表要不要扫」的回调，只影响迭代器、不影响点查。它与墓碑转换有一个硬冲突：当列族的 `min_tombstones_for_range_conversion` 非零时，**读写库上创建迭代器会直接返回 `InvalidArgument`**——因为一个全域可见的迭代器可能把点墓碑转成区间墓碑，而另一个迭代器若按表属性跳过了带墓碑的那张表，就会以为删除不再生效。

## Readahead and Async

迭代器的 IO 也不是一问一答：

- `adaptive_readahead`：连续读超过两次就启自动预读，从 8 KB 起翻倍、上限受 `max_auto_readahead_size` 约束；每跨到一个新文件，预读又从 8 KB 重来。
- `auto_readahead_size`（默认 true）：只在**有块缓存**且设了 `iterate_upper_bound` 或 `prefix_same_as_start` 时生效；它会把预读裁到上界内、或裁到同前缀内，避免把无关块拉进来。限制是只服务正向扫描，一旦出现反向扫描就内部关闭且不再自动打开。
- `async_io`：`MultiGet` 读 direct-IO 文件的数据块走 `FSRandomAccessFile::ReadAsync`，每块单独对齐、不再与相邻读合并；v11.14.0 起这些异步字节也按 `rate_limiter_priority` 计入 `rate_limiter`，且「文件系统接受请求」时就记账。

其余几个易忽略的读取开关：

- `pin_data`：迭代器活着期间把读过的块钉在内存里；
- `background_purge_on_iterator_cleanup`：迭代器析构时把要删的过期文件丢到后台队列删；
- `max_skippable_internal_keys`：默认 0，表示永不因为「跳过的内部键太多」而让 seek 失败。

## Tombstone Conversion

`min_tombstones_for_range_conversion`（v11.2.0 引入，属于 `AdvancedColumnFamilyOptions`）是一个「用写换读」的选项：设为非零 N 后，正向或反向迭代遇到 **N 个及以上连续的点墓碑**，就把它们转成一条区间墓碑写进 mutable memtable，后续读就能吃到区间墓碑的优化。

它的限制必须一起记：

- 与 `table_filter` 冲突（见上一节），与 prefix filter、用户定义时间戳也有额外限制；
- 它是**动态选项**：关掉之后，已经写进 memtable 或 SST 的区间墓碑仍然存在，所以不能指望「关掉就回到从前」；
- 11.14.0 修了两个数据丢失问题：`kMemtableTier` 迭代器误插区间墓碑（现只允许 `kReadAllTier`），以及外部文件摄入期间迭代器把摄入键周围的删除转成区间墓碑、反而删掉刚摄入的数据。

## 11.x 的变化

- **11.2**：`min_tombstones_for_range_conversion` 出现，把「连续点删」压成「一条区间删」。
- **11.5**：`use_direct_io_for_compaction_reads` 上线；同时修了 `OptimizeForCompactionTableRead` 在 Posix 上忽略基类实现的问题，使返回的 `FileOptions::use_direct_reads` 与 `DBOptions` 一致。
- **11.6**：修 `RandomAccessFileReader::ReadAsync` 在「已对齐 direct-IO + 调用方自带缓冲」时把空指针交给下层异步读的 bug——表现是 direct-IO 库上异步预取的迭代器偶发失败。
- **11.9**：`SubmitReadAsync` 改为返回「是否真的走了异步」，并新增 `FILE_SUBMIT_ASYNC_READ_FALLBACK` 计数。
- **11.14**：`MultiGet` 的 direct-IO 数据块改走异步读；异步读开始计入限速；`kMemtableTier` 与摄入两处墓碑转换的数据丢失问题被修掉。

## Pitfalls

- 以为 `MergingIterator` 会去重：它不去重，去重靠 DBIter。
- 给 `NewMergingIterator` 传负数 `n`，或在 builder 上混用两种 `Add*`：前者违反前置条件，后者语义未定义。
- 有 `prefix_extractor` 却让 `iterate_lower_bound` 与 seek key 前缀不一致：前缀域外次序无保证。
- 指望 `auto_prefix_mode` 在上界跨前缀时仍然正确：短键会被漏掉，这是已知 BUG。
- 用 `kMemtableTier` 做长扫描：它看不到 SST，且历史上会误插区间墓碑。
- 开了 `min_tombstones_for_range_conversion` 还想用 `table_filter`：迭代器创建会直接报 `InvalidArgument`。
- 长扫描里反复正反切换方向：DBIter 要重建反向所需的状态，延迟尖刺明显。
- 只调 `max_auto_readahead_size` 却不设 `iterate_upper_bound` / `prefix_same_as_start`：`auto_readahead_size` 根本不生效。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Snapshots and MVCC](/docs/CS/DB/RocksDB/Snapshots_And_MVCC.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Merge Operator](/docs/CS/DB/RocksDB/Merge_Operator.md)
- [User-Defined Timestamps](/docs/CS/DB/RocksDB/User_Defined_Timestamps.md)

## References

1. [Wiki: Iterator](https://github.com/facebook/rocksdb/wiki/Iterator)
2. [Wiki: Prefix Seek](https://github.com/facebook/rocksdb/wiki/Prefix-Seek)
3. [Source: table/merging_iterator.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/table/merging_iterator.h)
4. [Source: db/db_iter.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/db_iter.h)
5. [Source: include/rocksdb/options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
