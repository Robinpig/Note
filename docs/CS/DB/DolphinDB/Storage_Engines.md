# Storage Engines

> [!IMPORTANT]
> 本文以 DolphinDB **3.00.6** 为基线。

## One Engine per Database

引擎是**建库参数**，不是建表参数：

```dolphindb
db = database("dfs://tick", VALUE, 2026.01.01..2026.12.31, engine="TSDB")
```

一旦创建，**整库所有表共用这个引擎，且不可修改**。这一条决定了三件事：

- 同一集群可以并存多种引擎，但一个库只能一种；
- 选错引擎的唯一补救是建新库、迁数据、切写入；
- 不同引擎的表不能在同一张分布式表里混放，"读时换引擎"要在 SQL 层用 `loadTable` 显式切库。

## The Seven

| 引擎 | 存储形态 | 索引 | 写入特征 | 该选它的信号 |
| :-- | :-- | :-- | :-- | :-- |
| TSDB | PAX 行列混存，分级 Level File | sortColumns 稀疏索引 + zonemap | 追加写，按批排序刷盘 | 大多数时序：既要范围扫又要点查 |
| OLAP | 列式，一分区一列一文件 | 无 | 追加写，最简路径 | 只做大跨度扫描聚合，从不点查 |
| PKEY | 列式 + LSM，Merge-on-Write | 主键 + BloomFilter + zonemap | 追加 + 按主键更新 | 从 OLTP 主键表 CDC 进来做分析 |
| IMOLTP | 内存行存 | B+ 树主键 + 二级索引 | 随机读写、事务 | 高并发低延迟事务，数据装得进内存 |
| VECTORDB | 建在 TSDB 上的向量列 | Flat/PQ/IVF/IVFPQ/HNSW | 批量导入后建索引 | 相似向量检索、库内 RAG |
| TextDB | 全文索引 | 倒排/全文索引 | 文本批量导入 | 情绪分析、日志检索 |
| IOT | 面向海量点位 | 点位维度索引 | 超高基数点位写入 | 电网、车联网、工业设备 |

TSDB 与 OLAP 的分界只有一句：**你要不要"按 key 找一行"**。要，就 TSDB；不要，OLAP 更省（没有索引元数据，扫描路径最短）。

## TSDB: Balance

TSDB 是"折中引擎"——它同时要满足 OLAP 的扫描与 PKEY 的点查，代价是**索引元数据必须常驻内存**（zonemap + indexes），并且写入要经过"排序 → 压缩 → 落盘"三段。这条路径的细节见 [TSDB](/docs/CS/DB/DolphinDB/TSDB.md)。

## OLAP: Shortest Path

OLAP 是架构最简的引擎：**一个分区内的一列数据存一个文件**。没有索引、没有去重、没有 block 级元数据，所以：

| 优点 | 代价 |
| :-- | :-- |
| 扫描极快：顺序读列文件，压缩率高 | 不支持索引，点查等于全分区扫描 |
| 无元数据开销，分区数可以很多 | 不支持数据去重，重复写入就是重复数据 |
| 支持类型少，路径确定 | 不支持 array vector / columnar tuple / BLOB |

它适合"一次算一整段历史"的离线分析：查所有股票某时间段的成交额，OLAP 把相关列连续读一遍即可；换成 TSDB，反而要先读索引再跳 block。

## PKEY: Merge-on-Write

主键引擎解决的是"既要不重复，又要能改"的问题。三种主流方案里，DolphinDB 选了最贵但查询最省的一种：

| 方案 | 写入 | 查询 | 代表 |
| :-- | :-- | :-- | :-- |
| Copy-on-Write | 每次写都要合并冲突行，慢 | 查询不需去重，快 | Hudi、Delta Lake、DolphinDB **OLAP** |
| Merge-on-Read | 盲写，极快 | 查询要读多文件去重，无法用非主键索引 | ClickHouse、DolphinDB **TSDB** |
| Merge-on-Write | 写时更新 delete bitmap，牺牲写性能 | 查询直接按 bitmap 过滤，可用非主键索引 | Hologres、Doris 主键模型、DolphinDB **PKEY** |

PKEY 用 **LSM-Tree 顺序写**保证写入吞吐，再用 **delete bitmap** 把"去重"从读路径搬到写路径——于是查询时既能用主键定位，也能用 BloomFilter（大基数列点查，如订单号、身份证）与 zonemap（时间列范围查）过滤。

三条实践约束：

- **主键必须包含所有分区字段**，否则同一主键会落到不同分区，唯一性无法跨分区保证；
- 主键列**有序的放前面**（时间、自增 ID），存储上会连续，范围查才快；
- 索引按需建：`indexes={"BuyNo": "bloomfilter"}` 是显式声明，不建就没有。

写入侧的内存由 `PKEYCacheEngineSize`（默认 1GB）管：写满一半开始刷盘，写满上限时**写入线程被阻塞**；极端情况下会再分配一块同尺寸内存，因此实际占用可达该值的 2 倍。

## IMOLTP: Memory Row Store

IMOLTP 是纯内存行存引擎，入口是 `oltp://` 而不是 `dfs://`：

```dolphindb
db = database("oltp://trade", VALUE, 1..8)
```

它的组件是教科书式的 OLTP 配方：

| 组件 | 作用 |
| :-- | :-- |
| 行存表 | 按行连续，点更新只改一行 |
| B+ 树主键索引 + 二级索引 | 高频点查与范围查 |
| 事务（默认 **snapshot isolation**） | 读不阻塞写，写冲突按快照判定 |
| WAL + checkpoint | 崩溃恢复的数据来源 |
| 并行恢复 | 重启时多线程回放，缩短恢复时间 |

边界很硬：**数据集必须装进内存**。它是"热数据事务层"，不是"大数据分析层"——需要分析时把数据同步到 TSDB 库，而不是指望 IMOLTP 扛扫描。

## VECTORDB: On Top of TSDB

VECTORDB 不是独立存储，而是 **TSDB 库上的向量索引能力**：建库必须 `engine="TSDB"`，建表时用 `indexes` 参数声明向量列、索引类型与维度，且只能为一列 `FLOAT[]` 建索引、所有向量维度必须一致、`keepDuplicates` 必须为 `ALL`。

五种索引的取舍（Flat 精确、PQ 省内存、IVF 聚类剪枝、IVFPQ 两者结合、HNSW 图导航）见 [Vector_and_AI](/docs/CS/DB/DolphinDB/Vector_and_AI.md)。

## TextDB and IOT

这两套是 3.x 新增的场景化引擎，定位比前五套窄：

- **TextDB**：面向全文检索的库内搜索，金融侧用于市场情绪分析、信息过滤，物联网侧用于海量日志的实时搜索与分析；
- **IOT**：面向"点位极多、单点数据量小"的物联网负载（电网、车联网、工业制造），把点位维度当一等公民，减少超高基数带来的元数据压力。

它们与 TSDB 的关系是"同一套 SQL 与分布式调度下的不同物理布局"，不是另一套产品。

## Compression

压缩是**列级可选**的，不是全局开关。可选算法与适用面：

| 算法 | 适用 | 说明 |
| :-- | :-- | :-- |
| LZ4 | 通用默认 | 速度快，压缩比中等 |
| zstd | 追求压缩比 | CPU 换空间 |
| delta / delta-of-delta | 时间列、单调递增整数 | 时序的经典编码 |
| chimp | 小数位不超过三位的 DOUBLE | 浮点按位模式差分 |
| SYMBOL 字典 | 低基数文本列 | 存字典 ID，不存字符串 |

实践口径：金融行情整体压缩率常见 4:1–10:1，落盘体积约为原始 CSV 的 20%–30%；**压缩算法选错不会报错，只会让查询解压变慢**，所以时间列务必用 delta 类编码。

![图 3. 七套引擎的定位与共同底座：读法——先按写入模式选引擎，再看它与 SQL/分布式层的公共边界](./img/dolphindb-engines.svg)

## Summary

- 引擎是建库参数、整库共用、不可修改；选错只能迁库。
- TSDB 折中，OLAP 最短路径，PKEY 用 Merge-on-Write 换查询，IMOLTP 全内存行存，VECTORDB 建在 TSDB 上，TextDB/IOT 是场景化引擎。
- PKEY 的主键必须含全部分区字段，主键列有序前置，索引要显式声明。
- IMOLTP 的硬边界是"装得进内存"，它是事务层不是分析层。
- 压缩是列级可选，时间列用 delta 类编码，错选只慢不报错。
