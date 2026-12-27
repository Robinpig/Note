> [!IMPORTANT]
> 本篇接口与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

过滤器回答一个只有两种答案的问题：「这个 SST 里**可能**有我要的键吗？」答「没有」时省下一次读盘；答「可能有」时仍然要读——所以过滤器从不减少正确性，只减少无效 IO。

本篇把两件事放在一起讲，因为它们共用同一套机制：**整键过滤**（point lookup）与**前缀过滤**（prefix seek）。两者的过滤器由同一个 `FilterPolicy` 生成，区别只在「喂进去的是整个 user key 还是它的前缀」；而前缀过滤能不能生效，又取决于迭代器有没有被允许走前缀优化。只配了过滤器却没配前缀提取器，或者配了提取器却用了 `total_order_seek`，都是最常见的「配了没效果」。

![图 1. 过滤器的构建与使用：读法——写侧按层决定用 Bloom 还是 Ribbon 生成位图/带状矩阵并切分区，读侧先查顶层索引再查分区过滤器，只有前缀语义成立时才拿前缀去查](./img/rocksdb-filter.svg)

## Bloom and Ribbon

两种内置策略，一方省 CPU，一方省内存：

| 维度 | Bloom | Ribbon |
| :--- | :--- | :--- |
| 空间 | 10 bits/key ≈ 0.95% 误判 | 同误判率约 7 bits/key，省 ~30% |
| 查询耗时 | 基线 | 相近 |
| 构建 CPU | 基线 | **3–4 倍** |
| 构建临时空间 | 基线 | **约 3 倍** |
| 建议层位 | LSM 上层（查询热） | 下层（数据多、活得久） |

「省 30% 空间」在深层是实打实的账：最底层常占总量的八九成，过滤器又按每键位数计价，30% 的过滤器体积直接换算成块缓存压力。上层的过滤器查询频次高、文件小，省下来的空间不够抵消多花的 CPU——所以 Ribbon 不是全局替换，而是**按层混用**。

`bloom_before_level` 就是这条分界线的旋钮：

| 值 | 行为 |
| :--- | :--- |
| `0`（默认） | 只有 flush 用 Bloom；flush 被视作 level **−1** |
| `1` | L0 也用 Bloom（含 flush），其余层 Ribbon |
| `-1` | 一律 Ribbon |
| `INT_MAX` | 一律 Bloom |

它是 **mutable** 的，直接改运行时配置即可：

```text
db->SetOptions({{"table_factory.filter_policy.bloom_before_level", "3"}});
```

L0 特殊对待的原因很具体：L0 文件互相重叠，一次 miss 要查好几个文件，Bloom 的查询速度在这里最值钱；而 L0 的文件数少、存活短，Ribbon 省下的空间几乎无感。

`v11.14.0` 有一个容易忽略的接口变化：`NewBloomFilterPolicy(bits_per_key, use_block_based_builder)` 的第二个参数已经**被忽略**（形参名直接写成 `IGNORED_use_block_based_builder`）。块内过滤器（block-based filter）不再是可选形态——只有整文件过滤器和分区过滤器两种。老的「每块一个小过滤器」配置升级后会静默变成整文件过滤器，读性能与内存占用都会变。

## Compatibility

过滤器能不能被读，靠的是 `FilterPolicy::CompatibilityName()`，不是 `Name()`：

- 内置 Bloom 与 Ribbon 共享同一个兼容族名，所以**可以互读对方的过滤器**——这就是「同一批 SST 里混着两种过滤器」可行的原因。
- Ribbon 需要 RocksDB **≥ 6.15**。更老的版本读到 Ribbon 过滤器时**当作没有过滤器**处理：不会报错，只是退化成全读，直到某次压实重建过滤器为止。跨版本混部时这是「性能悄悄变差」的经典来源。
- 包装类（wrapper）必须把 `CompatibilityName()` 委托给被包装的策略，否则自己构造的过滤器别人读不了。

## Partitioned Filters

过滤器随文件线性增长，最大的 SST 会有几 MB 的过滤器，一次性读进来就是长尾。分区过滤把它切成固定大小的块：

| 选项 | 默认 | 说明 |
| :--- | :--- | :--- |
| `partition_filters` | false | 打开后过滤器按 `metadata_block_size` 切块 |
| `metadata_block_size` | 4096 | 每个分区的大小 |
| `cache_index_and_filter_blocks` | false | 置 true 时索引/过滤器也走块缓存 |
| `pin_top_level_index_and_filter` | true | 顶层索引常驻，避免每次多一跳 |
| `format_version` | 7 | ≥5 才支持整文件/分区过滤器布局 |

分区的收益是**可缓存粒度**：命中只需读一个 4 KB 分区，而不是整个几 MB 过滤器。但代价多了一跳间接寻址——顶层索引要先定位分区号，所以 `pin_top_level_index_and_filter` 默认打开：顶层索引很小，钉住它能把「多一跳」的成本压到接近零。

`format_version` 与过滤器的关系值得单独记一句：≥5 才写整文件过滤器（RocksDB 5.x 之前的旧文件是块内过滤器）。所以「过滤器没生效」有时根本不是配置问题，而是文件太老。

## Whole Key vs Prefix

`whole_key_filtering` 默认 **true**：每个键都进整键过滤器。前缀过滤是额外的一层：

| 选项 | 位置 | 默认 | 作用 |
| :--- | :--- | :--- | :--- |
| `prefix_extractor` | `ColumnFamilyOptions` | nullptr | 定义「前缀是什么」，是前缀过滤的**前提** |
| `memtable_prefix_bloom_size_ratio` | 高级选项 | 0.0 | 给 memtable 建前缀布隆，值是「写缓冲的多少比例」 |
| `memtable_whole_key_filtering` | 高级选项 | false | memtable 用整键而不是前缀 |

memtable 过滤器默认是**关闭**的（比值为 0），这点常被误解：LSM 的过滤器活在 SST 上，memtable 是跳表 + 内存查找，只有「一次 seek 要连续查多个 memtable」的场景（多列族、多 memtable、读多写少）才值得开。

## Prefix Seek

前缀优化只有在**语义允许**时才成立，因为「只返回同前缀的键」是一种更强的承诺。三个旋钮配合使用：

| 旋钮 | 默认 | 语义 |
| :--- | :--- | :--- |
| `total_order_seek` | false | true = 全序 seek，放弃一切前缀优化 |
| `auto_prefix_mode` | false | 允许 RocksDB 按 seek key 与上界**自行推断**能否走前缀 |
| `prefix_same_as_start` | false | 保证迭代器只用同一个前缀 |
| `prefix_seek_opt_in_only` | false | true 时等价于每个迭代器都设 `total_order_seek=true`，只有上面两项能重新拿回前缀优化 |

关键在于 `auto_prefix_mode` 与 `iterate_upper_bound` 的联动：

- `auto_prefix_mode=true` 时，RocksDB 用**上界与 seek key 的比较**判断「是否整段迭代都落在同一前缀内」，从而放心地套用前缀过滤。
- `auto_prefix_mode=false` 时，上界只在与 seek key 同前缀时才有效；一旦上界越出前缀范围，返回的键**未定义**——这和「没有上界」等价。

这就是为什么前缀查询要成对写：既给 `prefix_extractor`，又给同一个前缀的上界。少了任一条件，过滤器都用不上。

## Filter Decisions in Compaction

过滤器在压实里不只是「读时加速」，还是「写时判决」。`CompactionIterator` 会把每个键交给过滤器，拿到五种裁决之一（`kKeep` / `kRemove` / `kChangeValue` / `kRemoveAndSkipUntil` / `kPurge`），细节见 [CompactionIterator](/docs/CS/DB/RocksDB/CompactionIterator.md)。这里只需记住支配关系：**过滤器只在「这个键在更下层不可能存在」时才有权删除它**，而这个前提由压实层级与快照共同保证。

## Memory Accounting

`optimize_filters_for_memory` 默认 **true**：在构建时按可用内存预算裁减位数，用一点误判率换内存。它常被当成「自适应优化开关」而忽略，实际效果是**位数字段会比你配的值更小**——所以配 10 bits 后实测误判率高于 0.95% 是正常现象，不是实现有 bug。

`optimize_filters_for_hits` 默认 **false**：打开后最底层文件不建过滤器——理由是「查到最底层说明键基本不存在，过滤器只会一直答 miss，不如省下这几 MB」。它只适合「读多、而且大部分 miss」的场景；一旦查询真的命中底层，每次都要全读，会明显变慢。

## Pitfalls

- **配了 `filter_policy` 却没配 `prefix_extractor`**：整键过滤照常工作，前缀过滤完全不会发生。
- **`Seek(prefix)` 不带 `prefix_same_as_start`**：迭代器可能越出前缀，此时返回的键是**未定义**的，不是「只有同前缀」。
- **`SetOptions` 改 `bloom_before_level` 期望立刻生效**：它影响的是**新写**的文件，老文件要等压实重建过滤器。
- **`partition_filters` 与 `pin_top_level_index_and_filter` 一起关**：每次查询都要多读一层索引，小过滤器场景反而更慢。
- **`optimize_filters_for_memory` 与「精确误判率」同时要求**：两者冲突，要精确控制就把它关掉。

## Links

- [Table_Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Read_Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Iterators](/docs/CS/DB/RocksDB/Iterators.md)
- [Cache](/docs/CS/DB/RocksDB/Cache.md)
- [CompactionIterator](/docs/CS/DB/RocksDB/CompactionIterator.md)
- [Hash_MemTable](/docs/CS/DB/RocksDB/Hash_MemTable.md)

## References

- 源码：`include/rocksdb/filter_policy.h`、`table/block_based/filter_policy.cc`、`include/rocksdb/table.h`、`include/rocksdb/options.h`（v11.14.0）
- Wiki: RocksDB Wiki → https://github.com/facebook/rocksdb/wiki
