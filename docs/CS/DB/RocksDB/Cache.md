> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

块缓存（block cache）是 RocksDB 里唯一「按字节计费」的共享资源：SST 的 data block、index block、filter block 被读出来之后都放在这里，命中与否直接决定一次点查是几十微秒还是几毫秒。

理解它只要回答三个问题：**一个条目按多少字节记账（charge）**、**满了淘汰谁（eviction）**、**有几层（tier）**。v11 的默认答案已经和大多数旧文档不同：默认实现是 **HyperClockCache（AutoHCC）**，而不是 LRU。

## The Default Is AutoHCC

`BlockBasedTableOptions::block_cache` 为 `nullptr` 时，`BlockBasedTableFactory` 内部会按「32 MB + 动态表」创建一个 HyperClockCache：

- 代码里直接构造 `HyperClockCacheOptions{size_t{32} << 20}`，注释原话是「Now using AutoHCC by default, with existing default size of 32MB」。
- 也就是说，**没配缓存 ≠ 没有缓存**，只是拿到一个 32 MB 的默认实例；多列族共享同一个 `BlockBasedTableOptions` 时它就是全库共用的那一份。

选它而不是 LRU 的理由是 CPU 效率：HCC 是 lock-free 的计数 CLOCK，在高并发下不会像 LRU 那样在「淘汰元数据」上产生争用；且它只需要很弱的分片就能扩展，因此**单个分片可以开得比 LRU 大得多**，从而减少「大块把分片挤爆」的抖动。

代价写在头文件的 caveats 里，三条都要认：

- **不是通用缓存**：只能用于 `BlockBasedTableOptions::block_cache`，别拿去当任意 KV 缓存。
- **优先级执行得更弱**：长扫描更容易把缓存稀释（除非扫描时 `fill_cache = false`）。
- **依赖匿名 mmap**（Linux/Windows 等），且命中率可能略高略低于 LRU——CLOCK 是「有界计数」的近似算法。

![图 1. 块缓存的两条路线与两层结构：读法——先看主缓存用 HCC 还是 LRU，再看容量是软上限，最后看有没有二级缓存与 blob 缓存](./img/rocksdb-cache.svg)

## HCC Knobs

| 选项 | 默认 | 含义 |
| :--- | :--- | :--- |
| `capacity` | 32 MB（内部默认时） | 目标容量，是**软上限**（除非开严格） |
| `estimated_entry_charge` | **0** | 0 = 用「动态增长表」的变体（推荐）；给正数则用定长表，预测不准会掉性能 |
| `min_avg_entry_charge` | 450 | `estimated_entry_charge == 0` 时承诺的平均 charge 下界，近似「未压缩块大小」 |
| `eviction_effort_cap` | 30 | 抖动时限制淘汰扫描的 CPU：允许略微超容量，换取不做全表扫描 |
| `num_shard_bits` | -1 | 自动选分片数（`2^n` 个 shard） |
| `strict_capacity_limit` | false | true 时插入失败而不是超容量 |
| `secondary_cache` | `nullptr` | 非易失二级层 |

两条容易被误读的语义：

- **charge 是「未压缩块大小」**，不是压缩后的磁盘字节。所以缓存实际内存占用 ≈ 逻辑数据量 ×（1 + 元数据），估算容量时不能按 SST 文件大小算。
- **`eviction_effort_cap` 不是容量参数**，它是「CPU 保护阀」：CLOCK 在全部条目被 pin 住时无法 O(1) 判断「无可淘汰」，会反复扫描；这个参数让它在扫到一定数量后放弃，宁可让内存超出 3~5%。

## LRU, If You Choose It

`LRUCacheOptions` 仍是受支持的路线，适合「需要更激进的优先级语义」或平台不支持匿名 mmap 的场景：

| 选项 | 默认 | 含义 |
| :--- | :--- | :--- |
| `high_pri_pool_ratio` | **0.5** | 一半容量留给「高优先级」条目（索引/过滤器、`fill_cache=false` 之外的热块） |
| `num_shard_bits` | -1 | 自动；LRU 的分片要更细，否则大块容易挤爆单分片 |
| `strict_capacity_limit` | false | 同上 |
| `memory_allocator` | `nullptr` | 自定义分配器（如 tiered 内存） |

一个版本断点：**旧 `NewClockCache()` 已 DEPRECATED**——老 Clock Cache 有未解决的 bug 被移除，这个 API 现在直接返回一个 LRU 实例做兼容。看到「Clock Cache」字样的老配置，实际跑的是 LRU。

## Two Tiers

v11 的缓存可以分两层：

- **主缓存**：`PrimaryCacheType::kCacheTypeLRU` 或 `kCacheTypeHCC`。
- **二级缓存**：`SecondaryCache`，放 NVM、远端或压缩后的块；准入策略由 `TieredAdmissionPolicy` 决定：

| 策略 | 行为 |
| :--- | :--- |
| `kAdmPolicyAuto` | 由实现自动选（默认思路） |
| `kAdmPolicyPlaceholder` | 首次插入只放占位符，第二次命中才真正放进二级层（防一次性数据） |
| `kAdmPolicyAllowCacheHits` | 在 placeholder 基础上，主缓存命中过的条目也强制晋升 |

两层结构的意义是「用便宜的介质兜住冷块」：主缓存命中率下降时，二级层把「回表读 SST」变成「读一次 NVM」，代价是晋升/降级本身的 IO 与判定开销。

blob 缓存是第三条独立的线：`blob_cache` 默认 `nullptr`，可以与块缓存共用同一个 `Cache` 对象；共用时要用 `Cache::Priority` 把 blob 标成低优先级，否则一次大 value 扫描会把 SST 热块全挤掉（见 [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)）。

## Operating the Cache

| 动作 | 正确做法 | 错误做法 |
| :--- | :--- | :--- |
| 调容量 | `Cache::SetCapacity()` | `SetOptions` 换 `block_cache` 指针（头文件明确不建议） |
| 关缓存 | `no_block_cache = true` | 把 `capacity` 设 0 |
| 扫描不污染 | `ReadOptions::fill_cache = false` | 靠 LRU 的优先级硬扛 |
| 预热 | `prepopulate_block_cache = kFlushOnly` | 手工逐块读 |
| 观测 | `rocksdb.block.cache.*` 属性 + `BLOCK_CACHE_HIT/MISS` ticker | 只看 `BLOCK_CACHE_BYTES_READ` |

`SetCapacity` 是运行时唯一安全的调整方式，因为它只改容量、不换容器；换容器会牵扯到所有持有 `Cache*` 的表工厂与正在进行的读。

## Sizing

容量估算的顺序应该是：

1. **工作集**：真正被反复访问的块有多大（用 `BLOCK_CACHE_HIT` 命中率反推，而不是猜）。
2. **索引与过滤器**：`cache_index_and_filter_blocks = true` 时它们也占缓存；`pin_top_level_index_and_filter = true` 让顶层常驻，容量要留出这部分。
3. **memtable 预算**：`write_buffer_size × max_write_buffer_number × 列族数` 是另一块内存，缓存不能把总内存吃满（见 [Column_Families](/docs/CS/DB/RocksDB/Column_Families.md)）。

经验值：块缓存通常给「可用内存的 1/3 ~ 1/2」，剩下留给 memtable 与操作系统页缓存；开了 `use_direct_reads` 时可以把更多给块缓存，因为不再有页缓存的双份开销。

## 11.x 的变化

- **11.9**：`ReadOptions::table_filter` 改为指针，文件级裁剪发生在读块之前，减少无谓的缓存填充。
- **11.10**：`format_version = 8` 的公共前缀优化让同样的数据占用更少的块，间接提升缓存有效容量。
- **11.14**：宽列实体列值可落 blob，`blob_cache` 的重要性上升；`MultiGetEntityLazy` 支持整批共享一次 SuperVersion pin 并合并 blob 读，减少缓存往返。

## Pitfalls

- 以为「默认 LRU」：v11 默认是 AutoHCC，按 LRU 的调参经验（细碎分片、强优先级）直接用会不匹配。
- 按 SST 文件大小估算缓存：charge 是未压缩块大小，实际占用更大。
- 把 `strict_capacity_limit` 当「省内存」开关：它会让插入失败，表现为读变慢而不是内存变少。
- 与 `WriteBufferManager` 同时给缓存记账却不理解叠加：`charge` 会被放大，淘汰比预期更早发生。
- 共用一份缓存给块与 blob 却不设优先级：一次大 value 扫描就能把热块清空。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)
- [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md)

## References

1. [Wiki: Block Cache](https://github.com/facebook/rocksdb/wiki/Block-Cache)
2. [Wiki: HyperClockCache](https://github.com/facebook/rocksdb/wiki/HyperClockCache)
3. [Wiki: Secondary Cache](https://github.com/facebook/rocksdb/wiki/Secondary-Cache)
4. [Source: include/rocksdb/cache.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/cache.h)
5. [Source: table/block_based/block_based_table_factory.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/table/block_based/block_based_table_factory.cc)
