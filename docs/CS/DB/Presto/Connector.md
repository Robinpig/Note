# Connector

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## What a Connector Must Answer

Presto 自己不存数据，所以"一个源能不能查"完全等价于"这个源的 connector 能不能回答四个问题"：

| 问题 | 接口 | 调用时机 | 答错的后果 |
|---|---|---|---|
| 这个库有什么表、什么列、统计信息多少？ | `ConnectorMetadata` | 解析与优化阶段（coordinator） | 优化器瞎猜，join 顺序与广播判断失真 |
| 这段谓词能压下去吗？剩多少要我算？ | `getTableLayouts` + `Constraint` | 优化阶段 | 扫描量放大，全表读 |
| 这次扫描能切成几片？ | `ConnectorSplitManager` + `ConnectorSplitSource` | 调度阶段（split 是调度单位） | 并行度不足或严重倾斜 |
| 每片怎么产数据？ | `ConnectorPageSource` | 执行阶段（worker） | 内存暴涨、GC 抖动 |

关键的分工：**前两个问题只在 coordinator 回答一次，后两个问题在 worker 上反复回答**。所以 connector 的元数据调用要快（它挡在优化器前面），而 page source 的代码要省（它在热路径上）。

![图 6. 扫描的 SPI 时序：读法——注意 `Constraint` 自上而下越来越窄，最终落到 page source 上只剩"读哪些字节"](./img/presto-connector.svg)

## Constraint, Not Expression

一个容易误会的点：Presto 下推的不是原始 SQL 表达式，而是一个 **`Constraint<ColumnHandle>`**，内部是 `TupleDomain` ——"列 → 取值范围"的摘要：

```java
public class Constraint<T>
{
    private final TupleDomain<T> summary;
    private final Optional<Predicate<Map<T, NullableValue>>> predicate;
    private final Optional<List<T>> predicateInputs;
```

这个设计的好处是**下推是纯数据、可序列化、可合并**：

- `summary` 是列级的域（如 `dt BETWEEN '2026-12-01' AND '2026-12-07'`），connector 可以直接拿它做分区裁剪；
- `predicate` 是复杂谓词的函数式表示，只能在同一进程内用（不能跨节点传）；
- 两者合并后剩下的部分，通过 `ConnectorTableLayoutResult.remainingFilter` 交回给 Presto 在算子里执行。

于是下推的边界很清楚：**能用域表达的压给源端，剩下的回 Presto**。这也解释了为什么 `WHERE f(x) > 0` 这类函数谓词经常压不下去——它没法变成列域。

同一份 `Constraint` 还会传给 `getTableStatistics`，让 connector 在"已知会被过滤"的前提下给出更准的行数估计。这是 CBO 与下推之间的连接点。

## Splits Decide Parallelism

`ConnectorSplitSource.getNextBatch(partitionHandle, maxSize)` 是拉模式的分页枚举：

```java
CompletableFuture<ConnectorSplitBatch> getNextBatch(ConnectorPartitionHandle partitionHandle, int maxSize);
boolean isFinished();
```

这里有两个必须理解的后果：

1. **split 是并行度的唯一来源**。一个 stage 能起多少 driver，上限是 split 数。10 个 worker、100 个 split → 最多 100 个并发 driver；10 个 worker、3 个 split → 只有 3 个 driver 在跑，剩下 7 个 worker 闲着。
2. **split 粒度直接决定长尾**。切太粗（一个 1GB 文件一个 split），最慢那个 split 决定查询时间；切太细（每个 split 几十毫秒），调度开销与元数据压力上来了。

各 connector 的切法差异很大，这也是选型时要看的：

| 源 | split 单位 | 并行度上限由什么决定 |
|---|---|---|
| Hive / S3 | 文件（或文件的一段） | 文件数 × 可切分数 |
| Iceberg / Hudi | 文件 / 文件组（按分区与 sort 顺序聚簇） | 活跃文件数 |
| Kafka | partition | topic 的分区数（**上限很硬**） |
| MySQL / JDBC | 按主键范围或按节点切分 | 表大小与切分列的选择性 |

Kafka 那一行值得单独记住：**分区数就是并行度天花板**，加 worker 不会让一个 6 分区的 topic 查得更快。

`ConnectorSplit` 还能声明"我只能在自己所在的节点读"（本地性约束），调度器会优先把 driver 放到那个节点。这在 HDFS 场景下很重要，在网络存储上则基本无效。

## Pages and Blocks

`ConnectorPageSource` 的契约只有三个方法：

```java
Page getNextPage();
boolean isFinished();
long getCompletedBytes();
```

`Page` 是一批行的**列式**表示：不是一个 `List<Row>`，而是若干个 `Block`，每个 `Block` 是一列的一段值。

| Block 类型 | 内存形态 | 什么时候出现 |
|---|---|---|
| `LongArrayBlock` | 定长 8 字节数组 + null 位图 | bigint、timestamp（部分） |
| `Int128ArrayBlock` | 16 字节数组 + null 位图 | decimal、ipaddress |
| `VariableWidthBlock` | 偏移数组 + 连续字节区 | varchar、varbinary |
| `DictionaryBlock` | 字典 + 索引 | 低基数列、过滤后的切片 |
| `RunLengthEncodedBlock` | 单值 + 重复次数 | 常量列、`count(*)` 的补充列 |
| `LazyBlock` | 延迟加载 | 延迟物化，避免无用解码 |

三个由这个设计推出的结论：

1. **算子按列处理，不按行**。同一批数据上，`sum(x)` 只需要读一列，其它列根本不碰。
2. **`DictionaryBlock` 让"过滤后不拷贝"成为可能**。过滤只是生成索引数组，原始数据不动。
3. **序列化成本与列数相关**。宽表（几百列）在 exchange 上的开销主要来自列数，不是行数——这是"SELECT * 很贵"的真实原因。

## Pushdown Levels

把下推按"省了多少"排序，实践中最该关注的顺序是：

| 层次 | 手段 | 省什么 | 谁实现 |
|---|---|---|---|
| 分区裁剪 | `Constraint` 里的分区列域 | 整个分区不读 | connector |
| 文件/分片裁剪 | 统计信息（min/max、bloom）跳过文件 | 整个文件不读 | connector |
| 列裁剪 | 只读被用到的列 | 列存上省 IO 与解压 | connector + 计划 |
| 源端过滤 | 把谓词交给源执行（如 JDBC `WHERE`） | 传输量 | connector |
| 动态过滤 | `TableScanDynamicFilter` | 运行时才知道的域 | connector + 引擎 |
| 引擎侧过滤 | Presto 自己的 `FilterOperator` | 不省 IO | 引擎 |

从上到下越来越"便宜"，也越来越多余。**一个查询慢，先确认前四层有没有生效，再谈引擎侧优化**。

## Transaction and Lifecycle

connector 有事务语义，但很轻：`ConnectorTransactionHandle` 只在 coordinator 侧维护，worker 上通过序列化的 handle 使用。主要用途是：

- 保证一次查询内元数据快照一致（读隔离）；
- 让写操作（`CREATE TABLE AS`、`INSERT`）在提交时原子生效；
- 支持 `ConnectorMetadata.beginTransaction` / `commit` / `rollback` 三段式。

**没有跨 connector 的事务**。一条 SQL join 了 Hive 与 MySQL，两边各读各的快照，Presto 不提供跨源一致性。这是"联邦查询"的固有代价，选型时必须接受。

## Summary

- connector 要回答四个问题：元数据、下推、split、page；前两个在 coordinator，后两个在 worker。
- 下推的载体是 `Constraint<TupleDomain>`，能表达成列域的才压得下去，其余回引擎。
- split 数是并行度的唯一来源，Kafka 这类源的分区数就是硬天花板。
- `Page` 是列式块，算子按列处理，宽表的序列化成本由列数决定。
- connector 有轻事务、没有跨源事务，联邦查询的代价必须提前认。
