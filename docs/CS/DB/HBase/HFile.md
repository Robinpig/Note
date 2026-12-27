## Introduction

HFile 是 HBase 在 HDFS 上的落地格式：不可变、按 key 有序、块式存储，血统可追到 Bigtable 论文的 SSTable 与 Hadoop TFile。读放大、缓存效率、压缩比、乃至"标签能不能用来做脱敏"，最终都由这个文件格式决定。

> [!IMPORTANT]
> 基线：HBase 3.0.0 与 2.6.x 双线对照；文件格式口径以 v3 为准（2.0 起只能写 v3）。

![图 1. HFile v3 段布局：读取从尾部 Trailer 开始，靠 Block Index 定位块、靠 Bloom 决定是否打开文件，Tags 让元信息随 Cell 落盘。](./img/hbase-hfile-layout.svg)

## Two-Level Index

HFile 不是"一堆有序 Cell 的平面文件"，而是"块 + 两级索引 + 若干附加段"：

| 段 | 是否常驻内存 | 作用 |
| :--- | :--- | :--- |
| Trailer | 读一次 | 固定长度，记录各段偏移与格式版本，是读取的第一站 |
| FileInfo / Meta | 是（load-on-open） | 列族元信息、最大 sequence id、Bloom 参数 |
| Root Index | 是（load-on-open） | 顶层索引，指向 Block Index 的块 |
| Block Index | 按需，可整体缓存 | 每块的起始 key 与偏移，二分定位 |
| Bloom Chunks | 按需 | 行级过滤，避免打开无关文件 |
| Data Blocks | 按需（走 BlockCache） | 真正存 Cell 的块 |

所以一次 seek 是**三级跳跃**：内存里的 Root Index → Block Index 定位到块 → 读块（命中 BlockCache 则不打 HDFS）。把索引块挤出缓存，等于每次读都多一次 HDFS 往返——这才是 `hfile.block.cache.size` 设成 0 时延迟暴涨的真实原因，而不是"数据没缓存"这么笼统。

索引布局也有取舍：**interleaved** 把索引条目与数据块混排，省内存但只能顺序扫；**compound** 把索引独立成块、可整体缓存。选择的前提是"索引能不能装进缓存"，与新旧无关。

## Cell Encoding and Block Encoding

块内每个 Cell 是一条 KeyValue 记录：`keyLen + valueLen + rowLen + row + familyLen + family + qualifierLen + qualifier + timestamp + type`。key 的前缀高度重复，于是出现了两种完全不同的"压缩"：

- **`COMPRESSION`**（none / gz / lz4 / snappy / zstd）：整块压缩，每块独立，随机读时只解目标块。压的是 value 与 key 的实际字节。
- **`DATA_BLOCK_ENCODING`**（none / prefix / diff / fast_diff / row_index）：只压 key 的前缀重复，块内仍需逐条解码。默认 `none`，与 `COMPRESSION` 是**正交的两层**，可以同时开。

`BLOCKSIZE` 默认 64KB。块越大：索引条目越少、内存越省、顺序扫越划算；块越大也意味着单次 miss 要解更多无关 Cell、随机读放大更严重。这是 HBase 调优里少数几个必须二选一的参数。

## Tags: the v3 Divide

v3 的唯一硬增量是 **per-cell Tags**，它把原本只能放在列族级或行级的信息下沉到 Cell：

- **cell 级 TTL**：同一行的不同列可以有不同存活时间；
- **Visibility Labels**：标签表达式参与鉴权，读权限判定精确到 Cell；
- **MOB 引用**：大 value 落到独立 MOB 文件，Cell 里只存指针，避免大对象挤占 BlockCache。

连带后果常被忽略：**标签是文件格式的一部分**，所以"事后给存量数据打标签做脱敏"必须重写文件；反过来，只要写入时带了标签，读路径就能在归并阶段直接过滤，不需要外挂逻辑。

版本上还有两条硬事实：v2 于 0.92 引入 inline blocks；**2.0 起只能写 v3、v2 只读**，把 `hfile.format.version` 设成 2 会让 RegionServer 起不来。

## What to Look at When It Hurts

| 现象 | 先看什么 | 判断依据 |
| :--- | :--- | :--- |
| 随机读延迟高 | 索引是否常驻、`BLOCKSIZE` 是否过大 | 索引 miss 会直接暴露成 HDFS 读 |
| 扫描吞吐低 | `COMPRESSION` 与 `DATA_BLOCK_ENCODING` 是否都关着 | 都关就等于全量 IO，没有解码成本可谈 |
| 块内解码成为热点 | 是否开了前缀编码却仍把块设得很大 | 编码越强，块内逐条解码越贵，块要相应变小 |
| 升级后 RegionServer 起不来 | `hfile.format.version` | 只能是 3 |

排查工具是 `hbase hfile`：既能文本化内容，也能打印块统计（块数、平均块大小、Bloom 覆盖率），比盲调参数可靠。写路径如何产生这些文件见 [Write Path](/docs/CS/DB/HBase/Write_Path.md)，读路径如何逐文件过滤见 [Read Path](/docs/CS/DB/HBase/Read_Path.md)。

## Links

- [HBase](/docs/CS/DB/HBase/HBase.md)
- [Data Model](/docs/CS/DB/HBase/Data_Model.md)
- [Write Path](/docs/CS/DB/HBase/Write_Path.md)
- [Read Path](/docs/CS/DB/HBase/Read_Path.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

1. [Apache HBase Reference Guide](https://hbase.apache.org/book.html)
2. [Bigtable: A Distributed Storage System for Structured Data](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
3. [Apache HBase Source (branch-3.0)](https://github.com/apache/hbase/tree/branch-3.0)
