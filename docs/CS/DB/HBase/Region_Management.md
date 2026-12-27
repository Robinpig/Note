## Introduction

Region 是 HBase 分布式与负载均衡的单位，它的分裂与合并直接决定集群是否均衡、是否出现碎 Region。本页讲默认 `SteppingSplitPolicy` 的设计意图、七种分裂策略的语义，以及 Normalizer 对过碎 / 过大 Region 的自动收拾。分裂流程的细节（RS 本地完成、子 Region 先开在父节点）见 [Architecture](/docs/CS/DB/HBase/Architecture.md)，前缀切分策略与 [RowKey Design](/docs/CS/DB/HBase/RowKey_Design.md) 配套。

![图 1. 分裂的五个动作：RS 判定超限后建两个引用父文件的子 Region，写 meta 再上报 Master，代价是读放大暂时翻倍。](./img/hbase-region-split.svg)

## Region Splitting and Merge

默认分裂策略 `SteppingSplitPolicy` 的源码语义很能说明设计意图：当这个 RegionServer 上该表**只有一个 Region** 时，用 2× MemStore flush 阈值判定分裂，否则退回 `hbase.hregion.max.filesize`（10 GB）——让新表能快速铺开到集群，又不会一下子生成一堆小 Region。配合 `hbase.regionserver.regionSplitLimit`（默认 1000）为 RS 级分裂上限。

`hbase.hregion.max.filesize` 的两种判定方式：任一 Store 超限即分裂，或整个 Region 的文件求和超限（`hbase.hregion.split.overallfiles`，默认 `true`）。策略可换，全部挂在 `hbase.regionserver.regionSplitPolicy` 下：

| 策略 | 语义 |
| :--- | :--- |
| `SteppingSplitPolicy` | **默认**，见上 |
| `ConstantSizeRegionSplitPolicy` | 固定阈值，到点就切，Region 少时切得太早 |
| `IncreasingToUpperBoundRegionSplitPolicy` | 阈值随 RS 上的 Region 数递增，1.x 时代默认 |
| `KeyPrefixRegionSplitPolicy` | 按 RowKey 前缀长度切，保证同前缀的数据不劈进两个 Region——与 RowKey 前缀设计配套 |
| `DelimitedKeyPrefixRegionSplitPolicy` | 在指定分隔符处切，适合「实体:子键」型 key |
| `BusyRegionSplitPolicy` | 按繁忙度切热点 Region，配合热点治理 |
| `DisabledRegionSplitPolicy` | 关闭自动分裂，**且连手工分裂也一并拦下** |

分裂流程见 [Architecture](/docs/CS/DB/HBase/Architecture.md) 一节：RS 本地完成、子 Region 先开在父 Region 所在节点、写回 `hbase:meta` 后才上报 Master。反方向的**在线合并**（`merge_region`）用来收拾预分裂过碎或删除导致的碎 Region，由 RegionNormalizer 自动化（见 [Architecture](/docs/CS/DB/HBase/Architecture.md) 一节）。

## Why Split Is Cheap and Why It Still Costs

分裂几乎不搬数据，因为两个子 Region 只是**引用**父 Region 的 HFile：磁盘上的字节没有增加，元数据里多了一条边界。这解释了两件事：

- 分裂本身很快，不会出现"分裂把集群 IO 打满"；
- 分裂之后的一段时间里，**读放大反而变大**：两个子 Region 各自持有的文件集合仍覆盖整个父区间，读任何一个子 Region 都要扫描与自己无关的那部分数据，直到各自的 compaction 把区间外的数据清出去。

在线合并（`merge_region`）是反方向的操作，但它要**先 close 参与的 Region** 再重新 open，属于"短时不可用"的操作，适合收拾预分裂过度或大量删除留下的碎 Region，不适合当日常手段。RegionNormalizer 把这件事自动化：先算计划（按读请求量与大地区的偏差），再执行 merge / split，是否启用取决于 `hbase.normalizer.period` 与集群的实际不均衡程度。

一条经验判据：**Region 数是管理单位，不是性能单位**。几百到几千个 Region 对 meta 与 Master 都是可控的；上万小 Region 带来的主要开销是分配、心跳与 meta 扫描，而不是吞吐。

## Links

- [HBase](/docs/CS/DB/HBase/HBase.md)
- [Architecture](/docs/CS/DB/HBase/Architecture.md)
- [RowKey Design](/docs/CS/DB/HBase/RowKey_Design.md)

## References

1. [Apache HBase Reference Guide](https://hbase.apache.org/book.html)
