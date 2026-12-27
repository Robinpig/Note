> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

LSM 的写放大是「整条记录重写」的结果。当 value 很大（几 KB 到几 MB）而 key 更新频繁时，这个代价会失控：改一个 1 KB 的元数据字段，却要把 1 MB 的 value 连同 SST 一起重写一遍。

BlobDB（integrated BlobDB）的解法是**键值分离**：SST 里只留 key 和一个 12 字节左右的 `BlobIndex`（文件号 + 偏移 + 长度），真正的 value 追加写到独立的 blob 文件里。这样压实只搬小记录，大 value 原地不动。

代价同样清晰：**一次点查多一次寻址**，且 blob 文件里的旧值要靠垃圾回收（GC）单独清理，空间回收不再由压实顺带完成。

## Write Layout

写入时按 `min_blob_size` 分流：

- `value.size() >= min_blob_size`：追加写到当前 blob 文件，SST 里存 `BlobIndex` 类型的记录（内部 ValueType `kTypeBlobIndex = 0x11`）。
- 否则照常写进 SST。

blob 文件写满 `blob_file_size` 就封存（seal），并在 MANIFEST 的 `BlobFileAddition` 里登记。一个 blob 文件的元数据包括总大小、总 blob 数、以及**垃圾字节计数**——后者是 GC 决策的唯一依据。

`BlobIndex` 本身很小，但它是「间接层」：读的时候必须先拿到 SST 记录，再跳到 blob 文件。因此**读延迟多了一跳**，这对「小 value 也能容忍」的场景是纯损失，所以 `min_blob_size` 必须按实际 value 分布设。

![图 1. 键值分离：读法——左边 SST 只留 key + BlobIndex，右边 blob 文件追加存 value；压实只重写左边的指针，右边的值原地不动](./img/rocksdb-blob.svg)

## Defaults

| 选项 | 默认 | 含义 |
| :--- | :--- | :--- |
| `enable_blob_files` | **false** | 总开关，默认关闭 |
| `min_blob_size` | **0** | 开了就全部分离；实际使用必须设成有意义的阈值 |
| `blob_file_size` | 256 MB | 单个 blob 文件上限 |
| `blob_compression_type` | `kNoCompression` | blob 独立压缩，与 SST 的算法互不影响 |
| `blob_file_starting_level` | 0 | 从哪一层开始把 value 抽到 blob（>0 时 L0~该层仍存内联值，换取「短命大 value 不被反复抽」） |
| `enable_blob_garbage_collection` | **false** | GC 总开关，默认关闭 |
| `blob_garbage_collection_age_cutoff` | 0.25 | 只有「最老 blob 已进入最旧 25% 文件」的 blob 文件才有资格被 GC |
| `blob_garbage_collection_force_threshold` | 1.0 | 合格文件的总垃圾率超过它就强制触发 GC |
| `blob_cache` | `nullptr` | 独立的 blob 缓存；可与块缓存共用，但 blob 的缓存价值更低 |
| `prepopulate_blob_cache` | `kDisable` | flush 时预热 blob 缓存 |
| `enable_blob_direct_write` | **false** | 写入路径直接把大 value 落 blob（实验性） |

两个默认值最容易踩：**`enable_blob_garbage_collection` 默认是 false**（开了 BlobDB 也不会自动回收垃圾），以及 `min_blob_size = 0`（不改就等于「所有 value 都分离」，小 value 场景会显著变慢）。

## Read Path

读一个大 value 的路径是：SST → `BlobIndex` → 检查 `blob_cache` → 未命中则读 blob 文件对应区间 → 按 `blob_compression_type` 解压。

迭代器场景有专门的优化：`ReadOptions::allow_unprepared_value` 配合 `Iterator::PrepareValue()` 可以**惰性加载大 value**——只有真正需要时才去读 blob 文件。这对「扫 key 做过滤、不关心 value」的分析型读非常有效。

`MultiGet` 在 BlobDB 下会按 blob 文件归并读取（同文件的多个 blob 一次 IO 取回），这是批量点查仍然能保持吞吐的原因。

## Garbage Collection

blob 的垃圾来自「同一个 key 的旧 value 被新版本覆盖」。SST 被压实后旧指针消失，但 blob 文件里的字节还在，只有 GC 能回收。

GC 的两段判定：

1. **资格**：blob 文件的「最老 blob 年龄」必须落在 `blob_garbage_collection_age_cutoff` 之内（默认 0.25，即只有最旧 25% 的文件有资格）。这条是为了避免「刚写就回收」的抖动。
2. **触发**：所有合格文件的总垃圾率超过 `blob_garbage_collection_force_threshold`（默认 1.0，等于 100%，即几乎不主动触发）才真正压实。

这也解释了「开了 BlobDB 空间不降」的常见抱怨：**默认阈值太保守**。把 `force_threshold` 调到 0.3~0.5、`age_cutoff` 调大，GC 才会真正跑起来。

GC 的实现是一次特殊的压实：重写 SST（丢弃指向垃圾的 `BlobIndex`）并把仍然存活的 blob 搬到新 blob 文件。它与普通压实共享后台线程，因此**必须计入 `max_background_jobs` 的预算**。11.14 起 BlobDB 支持远端压实（`use_separate_remote_compaction_pool`），可以把这部分搬移移出本地线程池。

## FIFO + BlobDB

FIFO 风格与键值分离是天然搭配（时序数据、日志、指标），因为 FIFO 只按时间淘汰、不做层级搬移，正好避开「大 value 被反复重写」的问题。

11.x 为此加了两个旋钮：`max_data_files_size`（SST + blob 的合计上限，优先于 `max_table_files_size`）与 `use_kv_ratio_compaction`（按观测到的 SST/blob 大小比例反推目标文件大小，生成均匀文件，便于可预测的裁剪）。这对「按容量」而非「按时间」管理的 FIFO 场景是实质性改进。

## Direct Write (Experimental)

`enable_blob_direct_write` 是 v11 的新实验特性：**写入时直接落 blob 文件**，WAL 与 memtable 里只留 `BlobIndex` 引用，不再「先写 memtable、flush 时再抽 value」。

它的限制是硬编码在实现里的（v1 范围刻意做小）：

- 只支持有序的单 memtable writer；不支持无序写、pipeline、`two_write_queues`、`allow_concurrent_memtable_write`。
- 崩溃恢复只认「已经被 flush/SST 发布到 MANIFEST」的 blob 文件；活动中的直写 blob 文件**无法通过 WAL 重放恢复**。
- 与 MemPurge、用户自定义时间戳不兼容；Checkpoint/Backup 需要先 flush 直写状态，否则可能返回 `NotSupported`。
- `SstFileManager` 的空间上限对它变成**软限制**：封存时已落盘的字节不会被删，写会在 `SpaceLimit` 后台错误处停下。

这套限制的直接后果是：**直写适合「大 value、低更新、能接受较长恢复窗口」的场景**，而不是通用默认。

## 11.9–11.14 的变化

- **11.10**：宽列实体（wide-column）的列值可落 blob 文件，`min_blob_size` 对列值同样生效。
- **11.12**：`CompactionOptionsFIFO::max_data_files_size` 与 `use_kv_ratio_compaction` 上线，FIFO 首次支持按 SST+blob 合计容量裁剪。
- **11.14**：BlobDB 支持远端压实；`CompactRangeOptions::skip_missing_blob_files`（默认 false）用于离线修复「blob 文件已不在 MANIFEST 但 SST 仍引用」的破损库，FIFO 与 legacy BlobDB 不支持该选项；直写路径修掉了三个会在并发 flush 下丢数据/卡库的缺陷。

## When to Use

| 场景 | 建议 |
| :--- | :--- |
| value 普遍 < 1 KB | 不开，分离只会增加一次寻址 |
| value 几 KB~几 MB，且更新频繁 | 开 `min_blob_size`（如 4 KB），并 **同时开 GC** |
| 时序/日志型、大 value、很少更新 | FIFO + BlobDB，GC 可低频 |
| 需要严格「空间即时回收」 | 不适合：GC 是后台异步的，回收时机不由写决定 |
| 需要跨版本兼容的存量库 | 谨慎：`kTypeBlobIndex` 与 blob 文件在 MANIFEST 里都是新增记录类型 |

## Pitfalls

- 只开 `enable_blob_files` 不开 GC：blob 文件只增不减，空间放大失控。
- `min_blob_size = 0`：连 100 字节的 value 也走 blob，读延迟与文件数一起涨。
- 忽略 `blob_file_starting_level`：短命大 value 在 L0/L1 被反复抽成 blob 又立刻变垃圾，得不偿失。
- 把 `blob_cache` 与块缓存设成同一份且不做优先级：blob 会把 SST 的热块挤出去。
- 在直写模式下依赖「WAL 重放恢复全部数据」：活动直写文件的 blob 不在恢复范围内。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

1. [Wiki: BlobDB](https://github.com/facebook/rocksdb/wiki/BlobDB)
2. [Blog: Integrated BlobDB](http://rocksdb.org/blog/2021/05/26/integrated-blob-db.html)
3. [Source: include/rocksdb/advanced_options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/advanced_options.h)
4. [Source: db/blob/blob_file_gc.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/blob/blob_file_gc.cc)
5. [HISTORY.md @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/HISTORY.md)
