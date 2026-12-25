## Introduction

分区把一张表在物理上切成若干段，但对外仍是一张表。它带来的收益只有两条，而且都很具体：**查的时候能整段跳过**，**清的时候能整段丢掉**。除此之外的期待（加快点查、扩展写入、替代分库分表）基本都是误会。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2`（`sql/sql_partition.cc`、`sql/partition_info.cc`） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10）；MyISAM 分区在 8.0 已不再支持 |
| 核实日期 | 2026-10-08 |

## Mental Model

![图 1. 分区的三步判断：上半是按什么切（RANGE/LIST/HASH/KEY），中间是同一条查询在三种条件下的裁剪结果（命中、函数不匹配、与分区键无关），下半是写 DDL 时会直接报错的两条硬约束。](img/mysql-partition.svg)

读法：先定切法，再拿实际查询去验裁剪，最后用两条硬约束回验 DDL。**顺序不能反**——先建表再想查询，通常会发现最热的查询条件根本对不上分区键。

一句必须先说清的话：**分区在单实例内，不解决容量与写入扩展**。跨实例扩展是分库分表的事，见 [ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md) 与 [Shard](/docs/CS/DB/Concept/Shard.md)。分区只让「大表」在运维上变得可管理。

## Partition Types

| 方式 | 切分依据 | 典型场景 | 注意 |
| :--- | :-- | :-- | :-- |
| `RANGE` | 列值落在哪个区间 | 时间表按月/天切 | 区间必须连续且不重叠，`MAXVALUE` 兜底 |
| `RANGE COLUMNS` | 直接比较列值（支持多列） | 时间表首选 | 不套函数，裁剪最稳 |
| `LIST` | 列值属于哪个枚举集合 | 按区域、按租户分组 | 未列出的值直接插入失败 |
| `LIST COLUMNS` | 同上，按列值直接比较 | 多列组合分组 | — |
| `HASH` | `MOD(hash, N)` | 想均摊、无明显区间语义 | 增加分区数要 `REORGANIZE`，代价大 |
| `KEY` | 引擎内部 hash | 分区键类型不便做算术时 | 与 `HASH` 的差别只是 hash 函数由引擎选 |

`RANGE COLUMNS` 与 `RANGE` 的差别值得单独记：`RANGE (TO_DAYS(dt))` 把列包进了函数，查询条件必须**同样**以 `TO_DAYS(dt)` 的形式出现才可能裁剪；而 `RANGE COLUMNS(dt)` 直接比较 `dt`，`WHERE dt >= '2026-01-01'` 就能对上。这就是「优先 `COLUMNS`」的实际理由。

子分区（`SUBPARTITION`）是在每个分区内再按 `HASH`/`KEY` 切一层，只用于「单个分区还是太大」的情形，不改变查询模式。

## Partition Pruning

裁剪是分区唯一影响查询性能的机制：优化器根据 `WHERE` 推断「哪些分区不可能有匹配行」，直接从执行计划里去掉。

| 条件 | 是否裁剪 | 原因 |
| :--- | :-- | :-- |
| `WHERE dt = '2026-05-01'`（分区键 `RANGE COLUMNS(dt)`） | 是 | 条件直接约束分区列 |
| `WHERE dt BETWEEN '2026-05-01' AND '2026-05-31'` | 是，命中相邻若干分区 | 区间落在已知分区边界内 |
| `WHERE YEAR(dt) = 2026`（分区表达式 `TO_DAYS(dt)`） | 否 | 左侧被函数包裹，与分区表达式不匹配 |
| `WHERE id = 42`（分区键是 `dt`） | 否 | 与分区键无关，所有分区都得查 |

`EXPLAIN` 的 `partitions` 列会列出实际访问的分区；只要这一列写的是全部分区，就说明裁剪没生效——先改条件，别急着加索引。

## Hard Constraints

两条约束在 `CREATE TABLE` 时就会报错，不是运行时才发现的：

1. **每个唯一键（含主键）都必须包含分区列**。唯一性只能在单个分区内被引擎保证，所以分区列必须是唯一键的一部分。于是「自增主键 + 按时间分区」只能写成 `PRIMARY KEY (id, dt)`。
2. **分区表不支持外键，也不支持 `FULLTEXT` 索引**。InnoDB 单表分区数上限是 **8192**。

第一条的连带影响最容易被低估：把主键从 `(id)` 改成 `(id, dt)` 会让所有按 `id` 单列做的等值查询失去「唯一」语义，二级索引与回表的代价也跟着变。这是建模阶段的决定，不是上线后能随手改的。

## Operations

分区真正的日常价值在运维侧：

| 操作 | 用途 | 代价 |
| :--- | :-- | :-- |
| `ALTER TABLE t DROP PARTITION p2025_01` | 整段删除历史数据 | 秒级，远快于 `DELETE` |
| `ALTER TABLE t EXCHANGE PARTITION p WITH TABLE t_arch` | 把分区与一张独立表互换 | 需要结构完全一致，用于归档 |
| `ALTER TABLE t REORGANIZE PARTITION pmax INTO (...)` | 拆分/合并区间，给未来腾出新分区 | 重建数据，大表要排窗口 |
| `ALTER TABLE t ADD PARTITION (...)` | 追加新分区 | 轻量，但 `MAXVALUE` 分区必须先拆掉 |
| `SELECT * FROM information_schema.partitions` | 查看分区与行数估算 | 行数是估算值，不是精确值 |

滚动归档的标准做法是「提前建好未来若干个月的分区 + 到期 `DROP PARTITION`」，让删除成本从「扫表删行」变成「摘掉一个物理段」。这也是分区在日志类、流水类表上最常见的用法。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [B-Tree](/docs/CS/DB/MySQL/B-Tree.md)
- [Tablespace](/docs/CS/DB/MySQL/tablespace.md)
- [Optimization](/docs/CS/DB/MySQL/Optimization.md)
- [ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md)

## References

1. [MySQL 9.7 Reference Manual: Partitioning](https://dev.mysql.com/doc/refman/9.7/en/partitioning.html)
2. [MySQL 9.7 Reference Manual: Partition Pruning](https://dev.mysql.com/doc/refman/9.7/en/partitioning-pruning.html)
3. [MySQL 9.7 Reference Manual: Partitioning Limitations Relating to Keys and Unique Keys](https://dev.mysql.com/doc/refman/9.7/en/partitioning-limitations-partitioning-keys-unique-keys.html)
4. [MySQL 9.7 Reference Manual: EXCHANGE PARTITION](https://dev.mysql.com/doc/refman/9.7/en/partitioning-management-exchange.html)
