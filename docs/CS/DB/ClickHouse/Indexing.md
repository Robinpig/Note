## Introduction

ClickHouse 的索引不是"B+ 树"，而是**三级裁剪**：分区裁目录、主键裁 granule 区间、跳过索引再排除块。理解这三刀的粒度，才能判断"为什么加了索引还是不生效"。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

![图 1. 三级裁剪：分区、主键、跳过索引各砍一刀，越往下粒度越细也越贵；跳过索引只能排除整块 granule。](./img/ch-indexing.svg)

## Partition Pruning

`PARTITION BY` 决定数据落在哪个目录，也决定"能否整块跳过"。判据很简单：过滤条件里是否出现分区键的**可裁剪表达式**（按 `toYYYYMM(ts)` 分区时，`WHERE ts >= ...` 能被裁剪，而包在外层的自定义函数通常不能）。

代价方面要记住一个量级：分区数过多时，每次查询都要打开大量目录与元数据，**分区本身就变成索引开销**。按月/按天分区是常见选择，按小时分区只在数据量极大且查询严格按小时时才成立。

## Primary Key Pruning

`ORDER BY` 即主键（`PRIMARY KEY` 可单列指定，但必须是 `ORDER BY` 的前缀）。因为索引只记录每 `index_granularity`（默认 8192）行的第一行主键，所以主键裁剪的粒度是**granule**：

- 条件命中的 granule 必须整块读进来，再在块内逐行过滤；
- 因此"高选择性的点查"在这里最吃亏——读 1 行也要解 8192 行的列数据；
- 反过来，"范围扫描 + 聚合"最占便宜——读进来的数据几乎全用得上。

排序键的列序就是优先级顺序：把"等值过滤的列"放前面、"范围过滤的列"放后面、"低基数的分组列"可以放最后（还能提升压缩）。把 `datetime` 放第一位看起来很自然，但如果查询总是按租户过滤，那就是在浪费主键。

## Skip Indexes

跳过索引挂在列上（`INDEX idx_name col TYPE minmax GRANULARITY n`），在 granule 块级别记录摘要，查询时用于排除整块：

| 类型 | 记录什么 | 擅长 | 不擅长 |
| :--- | :--- | :--- | :--- |
| `minmax` | 块内最小 / 最大值 | 连续写入的时间列、单调 id | 随机分布、多峰分布 |
| `set(N)` | 块内取值集合（上限 N） | 低基数列的等值过滤 | 高基数列（集合会被截断） |
| `bloom_filter` | 位图，等值判断 | 高基数等值（如 trace_id） | 范围过滤、前缀匹配 |
| `ngrambf_v1` | 字符 n-gram 位图 | 子串匹配（`LIKE '%xx%'`） | 短串、分词语义 |
| `tokenbf_v1` | 按分隔符分词的位图 | 日志里的关键词 | 中文等无分隔符文本 |

三条实践结论：

1. **跳过索引只能排除整块**。条件值在块内散布时，几乎砍不掉任何东西，加了只是多占空间；
2. **有假阳性、没有假阴性**。判断"不在"可信，判断"在"仍要读块；
3. **文本索引用近似结构**，召回率必须用自己的语料验证，不能照抄别人的 `ngram` 参数。

## Projections

投影（projection）在表内保存"按另一种排序键组织的数据副本"，规划器检测到查询能从投影获益时自动切换，SQL 不用改：

- **完整投影**：复制全部列，只换排序方式，适合"同一张表两种查询模式"；
- **轻量投影**（25.8+）：只存排序键 + 回表指针，省空间，代价是回表多一次读。

投影的优点是对应用透明，缺点是写入放大（一份数据两套排序）与元数据复杂度上升。什么时候用投影、什么时候直接把排序键改对——判据是"两种查询模式是否都高频"，如果只有一种，改排序键更划算。

## Materialized View

物化视图不是索引，而是"写入时触发的聚合管道"：源表插入的 block 会被视图的查询处理，结果写入目标表。所以：

- 它**只对写入之后的数据生效**，历史数据要单独回填（`INSERT INTO ... SELECT`）；
- 改动源表结构不会自动传播，视图与目标表都要同步 `ALTER`；
- 高频维度组合适合做多个物化视图（空间换时间），低频组合用查询现算更省。

## How to Verify

不要凭感觉加索引，用官方给的三个工具：

| 工具 | 看什么 |
| :--- | :--- |
| `EXPLAIN indexes = 1` | 每一级裁剪掉了多少 part / granule，是否用了跳过索引 |
| `system.query_log` | `read_rows` / `read_bytes` 与结果行数的比值 |
| `system.parts` | active part 数与每 part 行数，判断合并是否跟上 |

判据是**读放大比**：`read_rows / 结果行数` 在几十以内属于正常，上千说明裁剪基本没生效，此时应该改排序键或分区键，而不是继续加索引。

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Storage Engine](/docs/CS/DB/ClickHouse/StorageEngine.md)
- [Table Engines](/docs/CS/DB/ClickHouse/TableEngines.md)

## References

- [ClickHouse Skip Indexes](https://clickhouse.com/docs/optimize/skipping-indexes)
- [ClickHouse Projections](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree#projections)
