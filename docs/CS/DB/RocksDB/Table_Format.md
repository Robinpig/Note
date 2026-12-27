> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 磁盘上唯一的数据文件是 SST（sorted string table），默认实现是 `BlockBasedTable`：把 key 按块切分、每块独立压缩、块尾带校验、文件末尾放索引与过滤器，再以 footer 收口。理解它的价值在于：**读放大、缓存命中、压缩效果、乃至磁盘占用，全部由这几个块的布局决定**。

`format_version` 是理解这张表的钥匙：它不是一个「格式号」，而是**兼容性契约**——写入时按它选编码，读取时按 footer 里记的版本解析。所以调它只影响**新写的表**，存量表不受影响。

## File Layout

一个 SST 从尾往前读，结构是：

```
[data block 0][data block 1]...[filter block][index block][properties][metaindex][footer]
```

- **data blocks**：按 `block_size`（默认 4 KiB，允许 ±`block_size_deviation`=10% 漂移以对齐 key 边界）切分，块内 key 共享前缀、每 `block_restart_interval`（16）条留一个 restart point。
- **filter block**：可选。`filter_policy` 默认为 `nullptr`，**默认不建 Bloom**；开了之后按 `filter_policy` 的类型决定是全 key 还是前缀。
- **index block**：把每个 data block 的 last key 映射到偏移。`index_type` 默认 `kBinarySearch`，可选 `kHashSearch`、`kTwoLevelIndexSearch`（分区索引）、`kBinarySearchWithFirstKey`。
- **properties / metaindex**：`TableProperties` 存了 key/value 数量、压缩算法名、创建时间等，是 `sst_dump` 与列族级统计的来源。
- **footer**：固定长度、记录各块偏移与 magic，且**自带校验**（format_version ≥ 6 起）。

![图 1. SST 布局：读法——从 footer 出发拿到 index，再定位 data block；filter 与 properties 都是可选旁路](./img/rocksdb-sst-layout.svg)

这套布局的因果很直接：**块是压缩与校验的单位，也是缓存的单位**。块越大，压缩率越好、索引越省，但单次读的无效字节越多；块越小则相反。`block_size = 4 KiB` 是「接近页大小 + 压缩率尚可」的折中。

## Block Internals

data block 内部的编码是三件事的组合：

| 机制 | 参数 | 作用 |
| :--- | :--- | :--- |
| 前缀共享 | `block_restart_interval = 16` | 每 16 条 key 只存一次完整 key，其余存「与上一条的公共前缀长度 + 后缀」 |
| restart points | 同上 | 每 16 条记一个偏移，块内查找先在这些点上二分，再线性扫 ≤16 条 |
| 块级校验 | `checksum`（默认 **`kXXH3`**） | 每块一个校验值；`kCRC32c`/`kxxHash`/`kxxHash64` 可换 |

代价要看清：`block_restart_interval` 越大，压缩率越好、但块内线性扫描越长；且**块内不能二分到单条 key**，只能二分到 restart 组。这也是「点查在块内的常数开销」的来源。

`data_block_index_type` 默认 `kDataBlockBinarySearch`；换成 `kDataBlockBinaryAndHash` 会在块内额外建哈希索引（装载率 `data_block_hash_table_util_ratio = 0.75`），适合「块内 key 多、点查密集」的场景，代价是块变大。

## Index Search Strategies

v11 在索引块上多了一层选择：`index_block_search_type` 决定**块内如何在 restart 之间找 key**。

| 取值 | 做法 | 适用 |
| :--- | :--- | :--- |
| `kBinary`（**默认**） | restart 数组上二分 | 通用，行为最可预期 |
| `kInterpolation` | 按 key 的数值/字典序**插值**直接估位置 | 整数 key、均匀分布（如自增 ID、时间戳）收益最大 |
| `kAuto` | 按写时统计的均匀性自动判断 | 想省心又要收益：`uniform_cv_threshold` 生效 |

`uniform_cv_threshold` 默认 **-1**，含义是「不做均匀性判定、一律按不均匀处理」；只有显式设成正数（变异系数阈值）时，`kAuto` 才会对「足够均匀」的块启用插值。三者的关系可以一句话概括：**插值是拿「key 分布均匀」这个假设换掉 O(log n) 的比较，假设不成立就会比二分更慢，所以默认不开**。

## format_version

v11.14.0 里默认仍是 **7**，最高支持 **8**。每一版增加的能力都能对应到具体的兼容边界：

| 版本 | 引入的能力 | 可被谁读 |
| :--- | :--- | :--- |
| 3 | index block 的 key 编码改进 | ≥ 5.15 |
| 4 | index block 的 value 编码改进（配合 `index_block_restart_interval > 1` 省索引） | ≥ 5.16 |
| 5 | 更快更准的 Bloom（full/partitioned filter 换 schema） | ≥ 6.6 |
| 6 | footer 与 checksum 对齐，SST 数据错位也能被校验出来 | ≥ 8.6 |
| 7 | 自定义压缩算法（`CompressionManager` + 非内置 `CompatibilityName`），`TableProperties.compression_name` 格式变化 | ≥ 10.4 |
| 8 | `optimize_key_common_prefix`、`super_block_alignment_size` 等索引编码改进，为后续特性预留 | ≥ 11.10 |

两个操作要点：

- 设成比 `kLatestSupportedFormatVersion`（8）更大的值会直接被拒（`InvalidArgument`），`DB::Open` 与 `SetOptions` 都会报。
- **默认值只在充分灰度后才升级**（官方口径：约 6 个月、多次 release 验证），目的是保证「降级/回滚」路径干净。所以「默认仍是 7」不是落后，而是保守策略。

## Index and Filter Options

| 选项 | 默认 | 说明 |
| :--- | :--- | :--- |
| `index_type` | `kBinarySearch` | `kHashSearch` 需要前缀提取器；`kTwoLevelIndexSearch` 是分区索引 |
| `index_block_restart_interval` | 1 | 索引块内不共享前缀（索引 key 本身短且离散） |
| `partition_filters` | false | **必须配合 `kTwoLevelIndexSearch`**；且只有过滤器进缓存才有收益 |
| `cache_index_and_filter_blocks` | false | 置 true 让索引/过滤器走块缓存，适合超大索引 |
| `pin_top_level_index_and_filter` | true | 二级索引的顶层常驻，省一次缓存查找 |
| `metadata_block_size` | 4096 | 分区索引/过滤器的元数据块大小 |
| `whole_key_filtering` | true | 对整 key 建 filter，前缀过滤另配 `prefix_extractor` |
| `optimize_filters_for_hits` | false | 最底层不建 filter，省空间、增底部读 |
| `block_cache` | `nullptr` → 内部 32 MB | 显式给 `Cache` 时才走自定义容量；**不能用 `SetOptions` 替换**，只能 `Cache::SetCapacity()` |
| `no_block_cache` | false | 与 `block_cache` 互斥的简化开关 |
| `prepopulate_block_cache` | `kFlushOnly` | flush 产出的块预热进缓存 |

这套默认值的组合有一个反直觉的结果：**默认配置下既没有 Bloom，也没有分区索引**。开分区索引却不缓存过滤器，等于把「一次读一个索引块」变成「一次读多个索引块 + 每次重建过滤器」。

## Compression

`compression` 的默认在 v11 是 **LZ4（编译支持时），否则 Snappy**——这是相对旧文档「默认 Snappy」的一处漂移。可选项与用法：

- `compression_per_level` 按层指定算法（空则统一用 `compression`），常见做法是 L0/L1 用 LZ4 求快，深层用 ZSTD 求省。
- `bottommost_compression`（默认禁用）只在**有文件的最底层**换算法；`num_levels = 1` 时行为未定义。
- `compression_opts` 控制窗口、level、strategy；`max_dict_bytes` 与 `zstd_max_train_bytes` 决定是否为每块训练字典——大 value 场景下字典能显著提升压缩率。
- WAL 也能压：`wal_compression` 默认 `kNoCompression`，支持 ZSTD（流式适配有限制）。

压缩不是「开着就好」：**不可压缩的数据会走「检测到不可压 → 回退为不压缩」的路径**，所以别为了「省 CPU」把 `compression` 设成 `kNoCompression`，那反而丢掉了自动回退。

## Inspecting a Table

`ldb`/`sst_dump` 是最直接的手段：

| 手段 | 看什么 |
| :--- | :--- |
| `sst_dump --file=xxx.sst --command=scan` | 逐条 key/value 与内部键、ValueType |
| `sst_dump --command=raw` | footer、各块偏移、块大小、压缩算法、filter/index 类型 |
| `sst_dump --show_properties` | `TableProperties`：条目数、原始/压缩大小、创建时间、压缩名 |
| `ldb --db=<path> --hex --get=...` | 验证某 key 能否读出 |
| `DB::GetApproximateSizes` | 估算区间大小（用于容量判断） |

## 11.9–11.14 的表格式变化

- **11.10**：`format_version = 8` 上线，`optimize_key_common_prefix` 让块内公共前缀只存一次；外部表可携带 DB 分配的 global seqno。
- **11.11**：CRC32C checksum 支持 handoff（外部表沿用原校验值），减少摄入时的重算。
- **11.12**：`FullExternalTableFactory` 支持「完全外部」表；`creation_time` 语义改名 `oldest_ancestor_time`。
- **11.14**：`IndexFactory` 取代 `use_udi_as_primary_index`/`fail_if_no_udi_on_open`，`index_mode` 成为唯一入口；format 8 的索引编码能力（含 `super_block_alignment_size`）成为正式语义。

## Pitfalls

- 以为「默认有 Bloom」：`filter_policy` 是 `nullptr`，需要显式 `NewBloomFilterPolicy`。
- 把 `partition_filters = true` 单独打开：没有 `kTwoLevelIndexSearch` 时不生效。
- 用 `SetOptions` 想换 `block_cache`：文档明确不建议，容器指针的换手不安全，正确做法是 `Cache::SetCapacity()`。
- 给随机 key（如 UUID/hash）开 `kInterpolation`：插值假设失效，比二分更慢；这种场景让 `kAuto` 保持「判为不均匀」才是对的。
- 忽略 `format_version` 的**降级风险**：写到 8 之后再回滚到 11.10 之前的版本会读不了。
- 为省索引把 `index_block_restart_interval` 调大：索引 key 短且相邻性差，收益极小、解析成本上升。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

1. [Wiki: RocksDB BlockBasedTable Format](https://github.com/facebook/rocksdb/wiki/Rocksdb-BlockBasedTable-Format)
2. [Wiki: RocksDB Bloom Filter](https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter)
3. [Wiki: Partitioned Index Filters](https://github.com/facebook/rocksdb/wiki/Partitioned-Index-Filters)
4. [Wiki: Compression](https://github.com/facebook/rocksdb/wiki/Compression)
5. [Source: include/rocksdb/table.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/table.h)
6. [Source: table/block_based/block_based_table_factory.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/table/block_based/block_based_table_factory.cc)
