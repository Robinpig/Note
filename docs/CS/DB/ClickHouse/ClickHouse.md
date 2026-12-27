## Introduction

[ClickHouse](https://clickhouse.com) 是面向 OLAP 的**列式**数据库，由 Yandex 开源。它把三件事做到极致：按列存储与压缩、向量化执行、按主键有序的不可变 part。代价同样明确——不提供事务、点查与小批量写入都不友好、join 能力有限。

因此理解 ClickHouse 的入口不是"它支持什么 SQL"，而是"**它假设你的查询长什么样**"：宽表窄取的大范围扫描。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS（源码 tag `v26.8.*-lts`）。

## Why It Is Fast

三个收益各自都有前提，缺一个就退化成"带列存格式的慢库"：

| 收益 | 机制 | 前提 |
| :--- | :--- | :--- |
| 少读 | 按列裁剪，只打开查询涉及的列文件 | 查询是宽表窄取，而不是 `SELECT *` |
| 能压 | 列内类型一致、值域有规律，LZ4 / ZSTD 才压得动 | 排序键选得对，相同前缀挨在一起 |
| 可并行 | 数据切成 block 向量化处理，按 part / granule 并行 | 查询是扫描型，而不是逐行点查 |

![图 1. 列存为什么快：少读、能压、可并行三条收益各自有前提，点查与高并发小查询反而是它最弱的场景。](./img/ch-mental-model.svg)

一次点查要解码整个 granule（默认 8192 行）才能拿到一行，所以它的"快"是扫描吞吐的快，不是单行延迟的快。把它当 KV 用，会得到一个查询打满所有核的体验——这是设计使然。

## Version Notes

ClickHouse 用日历版本号 `YY.M.P.B`，每年 3 月与 8 月各指定一个 LTS，支持一年：

| 版本线 | 状态 | 说明 |
| :--- | :--- | :--- |
| 26.8 LTS | **本文基线** | 2026-08 发布，支持到 2027-08 |
| 26.3 LTS | 上一个 LTS | 支持到 2027-03 |
| 26.9 / 26.10 / 26.11 | stable 线 | 支持最近三个 minor |
| 25.8 LTS | 已停止支持 | 2026-08 起不再有补丁 |

近几个版本的关键变化（与本文各分册直接相关）：25.8 引入轻量更新（`UPDATE ... SET ... WHERE` 走 patch part，beta）与轻量投影（projection 只存排序键与回表指针）；26.x 线持续调整聚合器与 join planner 的实现，**默认值发生过多处反转**（如异步插入相关设置），因此凡涉及默认值，务必按自己所用版本的 `system.settings` 核对，不要照抄旧文。

## Reading Path

| 想问的问题 | 该去的一页 |
| :--- | :--- |
| 一次查询在服务端怎么跑完？为什么它吃满核？ | [Architecture](/docs/CS/DB/ClickHouse/Architecture.md) |
| part / granule / mark 是什么？为什么小批插入会出事？ | [Storage Engine](/docs/CS/DB/ClickHouse/StorageEngine.md) |
| 该选哪个表引擎？Replacing 与 Aggregating 差在哪？ | [Table Engines](/docs/CS/DB/ClickHouse/TableEngines.md) |
| 跳过索引、投影、物化视图怎么选？ | [Indexing](/docs/CS/DB/ClickHouse/Indexing.md) |
| 副本怎么同步？Keeper 挂了呢？ | [Replication](/docs/CS/DB/ClickHouse/Replication.md) |
| 分片表怎么建？分布式聚合分几步？ | [Distributed](/docs/CS/DB/ClickHouse/Distributed.md) |
| 类型怎么选（LowCardinality / Nullable / JSON）？ | [Data Types](/docs/CS/DB/ClickHouse/DataTypes.md) |
| 线上慢了看哪张 system 表？怎么备份？ | [Operations](/docs/CS/DB/ClickHouse/Operations.md) |
| 和 Doris / Druid / Presto / DuckDB 怎么选？ | [Comparison](/docs/CS/DB/ClickHouse/Comparison.md) |

## Positioning

- **存算一体**：数据与计算同节点，扫描不经网络，单机性能极致；代价是扩缩容要搬数据。
- **单表聚合强**：`GROUP BY` + 大范围过滤是主场；多表复杂 join 与事务是短板。
- **高并发靠副本与分片**：单查询默认吃满核，QPS 上不去时加副本，而不是加线程。

与列式同类的横向对照（Doris / StarRocks 的 MPP、Druid 的实时摄取集群、Presto 的纯联邦、DuckDB 的进程内引擎）见 [Comparison](/docs/CS/DB/ClickHouse/Comparison.md)。

## Links

- [Database](/docs/CS/DB/DB.md)
- [Storage Format](/docs/CS/BigData/Storage_Format.md)
- [Doris](/docs/CS/DB/Doris/Doris.md)
- [Presto](/docs/CS/DB/Presto/Presto.md)

## References

- [ClickHouse Documentation](https://clickhouse.com/docs)
- [ClickHouse GitHub](https://github.com/ClickHouse/ClickHouse)
- [ClickHouse Release Notes](https://clickhouse.com/docs/whats-new/changelog)
