## Introduction

`MergeTree` 是 ClickHouse 的核心存储引擎：数据按 `ORDER BY` 排序、切成不可变的 part、后台合并收敛。它常被归入 LSM 谱系，但取向相反——**为读优化**：写入产生的 part 立刻是有序的，合并的目的不是把写缓冲刷成有序文件，而是把许多有序文件并成更少、更大的有序文件。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

![图 1. MergeTree 的三层结构：表按分区切目录、一次插入产出一个 part、part 内每 8192 行一个 granule，读的时候靠 mark 一级级跳过。](./img/ch-mergetree-parts.svg)

## Table, Partition, Part, Granule

| 层级 | 是什么 | 谁决定 |
| :--- | :--- | :--- |
| 表 | 逻辑单位 | `CREATE TABLE` |
| partition | 目录级隔离，可整体 `DROP PARTITION` | `PARTITION BY` |
| part | 一次插入生成的一批有序数据，不可变 | 每次 `INSERT` |
| granule | 索引粒度，默认 8192 行 | `index_granularity` |

part 内部**每个列一个文件**（`col.bin`），另有一个标记文件（`col.mrk`）记录每个 granule 在列文件里的偏移。这就是列裁剪能生效的物理原因：不查的列，文件根本不会被打开。

`index_granularity` 默认 **8192**：主键索引里每 8192 行才存一条"第一行的主键值"，因此索引极小、可以全部常驻内存。代价也很直接——**稀疏索引只能定位到 granule，不能定位到行**，点查必须解码整个 granule 才能取到目标行。这是"点查慢"的机制来源，不是配置问题。

分区键与排序键是两件不同的事：分区决定目录（可以整块裁掉），排序键决定 part 内顺序（可以二分定位 granule）。把分区键当索引用，或者分区粒度过细（比如按小时分区导致几十万个分区），都会让元数据开销压过收益。

## Write Path

一次 `INSERT` 的路径：

1. 客户端数据按 block 进入服务端，`max_insert_block_size`（默认约百万行）决定单块大小；
2. 每个 block 按排序键排序后写成临时 part；
3. part 落盘（同时写 WAL，用于崩溃后恢复未提交的 part）；
4. 提交元数据，part 对查询可见。

关键点：**一次插入就是一个 part**。插入 1000 次得到 1000 个 part，后台合并再慢慢收敛。所以小批插入在 ClickHouse 里代价极高——不是"写慢一点"，而是"制造大量待合并文件，拖慢所有查询"。

两层保护阈值：

| 设置 | 默认 | 行为 |
| :--- | :--- | :--- |
| `parts_to_delay_insert` | 150 | part 数超限后**降速**插入（人为 sleep） |
| `parts_to_throw_insert` | 300 | 超限后直接**拒绝**插入，报 `Too many parts` |

正确解法是批量（客户端攒批）或异步插入合并，而不是把阈值调高——调高只是把"插入被拒"换成"查询被拖垮"。

## Merge

后台合并按大小分层进行（先并小的、再并大的），合并时逐 granule 归并有序流、写出新的列文件。它不阻塞读，但吃 IO 与 CPU，所以：

- 合并跟不上时，`system.parts` 里 `active` part 数上升，查询要开的文件变多；
- `system.merges` 能看到正在跑哪些合并、进度多少；
- 合并策略（如 `Simple` / `TTL` 相关规则）与 `merge_tree` 的 `max_bytes_to_merge_at_max_space_in_pool` 一起决定"大 part 还能不能继续合并"。

与 LSM 的一个关键差异：**ClickHouse 没有"原地更新"**。`ALTER TABLE ... UPDATE/DELETE` 是 mutation——重写受影响的 part，代价与"整表重写一遍"量级相当（26.x 的轻量更新走 patch part，仍在 beta 演进）。因此需要更新语义时，应优先用 `ReplacingMergeTree` + 查询期去重或 `FINAL`，而不是靠 mutation。

## TTL and Compression

- **TTL** 按行表达式或分区规则淘汰数据，淘汰发生在合并期，所以"设置了 TTL 但磁盘没降"通常是在等下一次合并。
- **压缩**按列配置 codec：`CODEC(ZSTD(3))` 之类的写法作用到具体列；默认 codec 为 LZ4（快、比率一般），冷数据列换 ZSTD 通常能显著省盘。
- **编码**与压缩是两层：`Delta` / `DoubleDelta` / `Gorilla` 针对时间序列与浮点，`LowCardinality` 把字典编码做在类型层（见 [Data Types](/docs/CS/DB/ClickHouse/DataTypes.md)）。

## What to Look at When It Is Slow

| 现象 | 看什么 | 含义 |
| :--- | :--- | :--- |
| `read_rows` 远大于结果行数 | `system.query_log`、`EXPLAIN indexes = 1` | 排序键或分区键没被用上 |
| 每次查询都读很多 part | `system.parts`（active 数）、`system.merges` | 合并跟不上或插入太碎 |
| 单查询内存爆掉 | `system.query_log.memory_usage` | 聚合基数过高、join 未下推 |
| TTL 不生效 | `system.parts` 的 `delete_ttl_info` | 等合并；或 TTL 表达式不满足 |

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Table Engines](/docs/CS/DB/ClickHouse/TableEngines.md)
- [Indexing](/docs/CS/DB/ClickHouse/Indexing.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

- [ClickHouse MergeTree Engine](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree)
- [ClickHouse system.parts](https://clickhouse.com/docs/operations/system-tables/parts)
