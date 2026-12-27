> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

LSM 的写放大是被设计者主动接受的代价，读放大则是它必须偿还的债：同一个 user key 的多个版本散落在 memtable、若干 L0 文件和各层的 SST 里，一次点查理论上要碰到「mem + 每层一个文件」。

RocksDB 对付这件事的手段是三层过滤：**先用文件的 key range 排掉不可能命中的文件，再用 Bloom/索引排掉不可能命中的块，最后才真正读 data block 做二分**。理解读路径，就是理解这三个过滤器分别在哪一层生效、以及它们各自失效时会发生什么。

读有三种形态，代价差异很大：`Get`（单点）、`MultiGet`（批量点查，按文件归并 IO）、迭代器（顺序扫，靠 readahead 摊薄）。三者共用同一个查找骨架，但调优手段完全不同。

## Get: 查找顺序

一次 `Get` 的固定顺序是：

1. **pin `SuperVersion`**：拿到 `{mem, imm, current version}` 的原子快照，之后全程无锁。
2. **Active MemTable → Immutable MemTables**（新的在前）：memtable 内是有序结构，二分即可命中。
3. **L0 文件**：L0 的文件之间**区间重叠**，无法二分，只能按文件从新到旧逐个尝试。这是 L0 越多读越慢的直接原因，也是 `level0_file_num_compaction_trigger` 存在的意义。
4. **L1 及以下**：同一层内文件区间**互不重叠**，先用二分定位「可能包含该 key 的那个文件」，再进文件内部找。
5. **版本裁决**：文件里可能有多个版本（甚至只有删除标记），只有序号 ≤ 读快照序号的最新一条才算数；所以「找到 key」不等于「找到值」，`kTypeDeletion` 与 `kTypeSingleDeletion` 都表示「到此为止，返回 NotFound」。

![图 1. 读路径：读法——上半是「先内存后磁盘、L0 逐个试、Ln 二分」，下半是「进入单个 SST 之后的顺序」](./img/rocksdb-read-path.svg)

这条顺序有一个容易被忽视的后果：**读的耗时由「最深的命中位置」决定，而不是由「最新版本在哪」决定**。热 key 若只在最底层有数据，前四层全部白跑，每次都要付 Index/Bloom 的查询开销——这也是「热点数据不要被压实挤到底层」这类经验的由来。

## Inside One SST

进入一个 SST 之后，顺序是 `footer → index block →（二级索引）→ 过滤器 → data block`：

- **index block** 把每个 data block 的 last key 映射到偏移，二分得到目标块；`index_type` 默认 `kBinarySearch`。
- **分区索引**（`index_type = kTwoLevelIndexSearch`）把索引本身切成多个 block，适合超大 SST；此时 `partition_filters` 才可能生效，且要求 `cache_index_and_filter_blocks` 打开——否则过滤器不驻留缓存，分区没有意义。
- **过滤器**：`filter_policy` 默认 **`nullptr`，即默认不建 Bloom**。要开就用 `NewBloomFilterPolicy(bits_per_key, use_block_based_builder)`；`whole_key_filtering` 默认 true，`prefix_extractor` 为空时只能对整 key 做 filter。
- **data block**：`block_restart_interval` 默认 16 个 key 共享一段前缀、每 16 个留一个 restart point，块内查找 = 先在 restart 数组上二分、再线性扫 ≤16 条。

一套默认值决定了「读一次到底读几块」：

| 选项 | 默认 | 对读的影响 |
| :--- | :--- | :--- |
| `block_size` | 4 KiB | 块越大，单块比较越多、缓存粒度越粗 |
| `block_cache` | `nullptr` → 内部 32 MB AutoHCC | 没配缓存就是 32 MB，多 CF 时按 shard 分 |
| `cache_index_and_filter_blocks` | false | 索引/过滤器常驻堆内存，不占块缓存 |
| `pin_top_level_index_and_filter` | true | 二级索引的顶层常驻，免一次缓存查找 |
| `optimize_filters_for_hits` | false | 置 true 时最底层不建 filter，省空间但增加底部读 |
| `format_version` | 7 | 8 才有「每块只存一次公共前缀」（`optimize_key_common_prefix`） |

## Iterator and DBIter

迭代器看上去是「顺序读」，实际是「把 memtable + 所有 L0 文件 + 每层一个文件」的多个子迭代器合并成一条有序流：

- **内层**：`NewInternalIterator` 用 `MergeIteratorBuilder` 把各子迭代器组装成 `MergingIterator`；`MinHeap` 决定下一个最小 key，所以「合并」本身就是一次堆操作。
- **外层**：`DBIter` 负责三件事——**跳过旧版本**（序号大于快照的丢弃）、**跳过墓碑**（连同其覆盖的旧值一起丢）、**拼接 merge 链**（遇到 `kTypeMerge` 先缓存 operand，直到遇到 base value 再按 `MergeOperator` 反序求值，沿途的删除标记会截断链）。
- **方向**：正向靠 `Next`，反向靠 `Prev`。反向迭代在 LSM 上是昂贵操作（块内需从 restart 点重新定位），这也是很多系统只用正向扫的原因。

`ReadOptions` 里有几个直接影响读放大的开关：

| 字段 | 默认 | 用途 |
| :--- | :--- | :--- |
| `snapshot` | `nullptr` | 空则隐含「读最新已发布序号」 |
| `verify_checksums` | true | 每次读块都校验，可关掉换吞吐（仅在信任介质时） |
| `fill_cache` | true | 扫描型读建议置 false，避免污染块缓存 |
| `iterate_upper_bound` | `nullptr` | 前缀/范围扫描必给，能省掉大量越界 seek |
| `total_order_seek` | false | 置 true 时忽略前缀 Bloom，退化为全序查找 |
| `prefix_same_as_start` | false | 前缀迭代：保证前缀不变，可用 prefix Bloom |
| `auto_prefix_mode` | false | 自动判断能否用前缀 seek，推荐替代手工 prefix 模式 |
| `tailing` | false | 追尾模式，用于「只读新写入」的流式消费 |
| `async_io` | false | 走异步 IO 读完整个文件的块，利于大范围扫描 |
| `table_filter` | `nullptr` | v11.9 起改为指针，可在文件级做裁剪 |

## MultiGet

`MultiGet` 不是「循环调用 Get」，而是**先按 key 定位到文件、再按文件聚合成批**：同一文件的多个 key 共用一次 Index/Bloom 查询，data block 读取可以并发（`ReadOptions::async_io` 或 IO 线程池）。命中同一块的多个 key 在一次块读里解出，这是批量点查比逐条点查快数倍的原因。

它的代价是**排序与归并**：跨文件的 key 需要重新组织，结果顺序与输入顺序一致由库负责，但内部会做一次分组。因此 `MultiGet` 的甜点区是「同一批 key 密集落在少数文件上」，如果 key 完全随机散落在整个 key 空间，收益会退化到接近逐条读。

## 观测读放大

判断「读慢在哪一层」靠计数器，不是靠猜。`PerfContext`（`get_perf_level() >= kEnableCount` 时生效）提供了最直接的证据：

| 计数器 | 含义 | 什么时候看 |
| :--- | :--- | :--- |
| `block_cache_hit_count` | 块缓存命中次数 | 命中率低说明缓存不够或工作集太大 |
| `bloom_filter_useful` | Bloom 挡掉的查询次数 | 接近 0 说明 Bloom 没起作用或没开 |
| `internal_key_skipped_count` | 被跳过的旧版本数 | 高说明版本多、压实不及时 |
| `internal_delete_skipped_count` | 被跳过的删除标记数 | 高说明墓碑堆积，考虑 `CompactRange` 或调 `periodic_compaction_seconds` |
| `seek_on_memtable_count` / `next_on_memtable_count` | memtable 上的定位与遍历次数 | 判断热数据是否真的在内存 |
| `get_read_bytes` / `iter_read_bytes` | 实际读出的字节 | 与逻辑数据量对比即读放大倍数 |
| `user_key_comparison_count` | 比较次数 | 定位比较器/前缀配置是否合理 |

另外 `Statistics::getTickerCount(BLOCK_CACHE_MISS)` 与 `rocksdb.block.cache.*` 属性、`DB::GetProperty("rocksdb.estimate-num-keys")` 组合起来，可以粗算「一次点查平均碰了几个文件」。

## 11.9–11.14 的读侧变化

- **11.9**：`ReadOptions::table_filter` 从对象改为指针；新增 `CoroDB` 与 `read_io_executor_threads`（默认 1），把异步读的线程池纳入配置。
- **11.10**：`format_version = 8` 引入 key 公共前缀优化，块内不再重复存前缀。
- **11.11**：新增 `MultiGetEntityLazy`、异步读统计 API；外部表可用 DB 分配的 global seqno，读外部 SST 不再受限。
- **11.14**：`CompactRangeOptions::skip_missing_blob_files` 让 blob 文件缺失时读不直接报错；`SstFileMetaData` 增加 `db_ownership_start_time` 与 `data_file_provenance`，便于判断某文件是本地产生还是外部摄入；主库 `GetSnapshot()` 在常见路径上不再抢 DB mutex，长迭代的视图获取成本下降。

## Pitfalls

- **默认没有 Bloom**：`filter_policy` 是 `nullptr`，不开 Bloom 时点查必须真读 index + data block，`bloom_filter_useful` 恒为 0 不代表配置错误，而是根本没建。
- **L0 是线性扫描**：L0 文件数直接乘在读延迟上；`level0_slowdown_writes_trigger` 保护的是写，读的保护只能靠及时压实。
- **反向迭代与 `Prev` 在大 SST 上很贵**，能用正向范围扫就不要反向。
- `total_order_seek = true` 会关掉前缀 Bloom 的捷径，前缀查询场景下这是性能自杀。
- 扫描时 `fill_cache = true` 会把一次性数据塞满块缓存，把热数据挤出去。
- 二级索引与 `partition_filters` 必须成对考虑 `cache_index_and_filter_blocks`，否则过滤器进不了缓存、分区反而增加查找层级。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

1. [Wiki: Iterator](https://github.com/facebook/rocksdb/wiki/Iterator)
2. [Wiki: RocksDB Bloom Filter](https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter)
3. [Wiki: Block Cache](https://github.com/facebook/rocksdb/wiki/Block-Cache)
4. [Wiki: Performance Benchmarks](https://github.com/facebook/rocksdb/wiki/Performance-Benchmarks)
5. [Source: include/rocksdb/perf_context.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/perf_context.h)
6. [Source: db/memtable.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/memtable.cc)
