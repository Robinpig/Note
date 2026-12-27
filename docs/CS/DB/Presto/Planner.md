# Planner

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## Five Steps

一条 SQL 变成可执行计划，走的是一条固定的单向流水线：

| 步骤 | 主要类 | 产出 | 出错时的表象 |
|---|---|---|---|
| 解析 | `SqlParser` | AST | 语法错误 |
| 语义分析 | `StatementAnalyzer` / `Analysis` | 带解析信息的 AST + 表达式类型 | 表/列不存在、类型不匹配 |
| 逻辑计划 | `LogicalPlanner` | `PlanNode` 树（Join/Filter/Aggregation/TableScan） | 计划里出现不该有的 Scan |
| 优化 | `PlanOptimizers`（含 CBO） | 改写后的 `PlanNode` 树 | join 顺序差、广播错、下推缺失 |
| 切分 | `PlanFragmenter` | `PlanFragment` 树 + 分区方案 | stage 数暴涨、exchange 过多 |

前两步只在 coordinator 做一次，后三步是 Presto 真正"聪明"的地方，也是大部分性能问题的现场。

![图 3. 计划流水线：读法——五个框是单向的，任何"计划不对"的问题都先定位它停在哪一步之后](./img/presto-plan.svg)

## Rule-Based Optimization

优化器骨架是 `IterativeOptimizer`：一个"规则库 + 迭代到不动点"的引擎。

它的工作方式像一个反复扫描的重写系统：

1. 把整棵 `PlanNode` 树切成若干"可匹配单元"；
2. 用 `RuleIndex` 按节点类型取出候选规则（而不是遍历全部规则）；
3. 每条规则尝试改写，得到一个更优的等价计划就替换；
4. 有改写发生就再扫一遍，直到没有规则能改（或达到迭代上限）。

`PlanOptimizers` 里登记的规则是分组的，顺序有意义：先做**下推类**（谓词、投影、limit 往下推），再做**去冗余类**（删多余投影与未用输出），最后做**分布式相关**（`AddExchanges` 插入 exchange、决定分区方式）。顺序错了会出现"本来能下推的谓词被投影挡住"。

这一层的价值在体感上是：`SELECT * FROM t WHERE dt='2026-12-01'` 里那个 `dt` 条件能不能落进 `TableScanNode` 的约束里。落进去了，connector 才会把它变成分区裁剪或源端过滤；没落进去，就是全表扫。

## Cost-Based Optimization

规则改写只保证"等价且看起来更好"，真正决定 join 顺序与分发方式的是代价模型：

| 组件 | 职责 |
|---|---|
| `StatsCalculator` | 为每个 `PlanNode` 推算输出行数、数据量、NDV |
| `CostCalculator` | 把统计信息折算成 CPU / 内存 / 网络代价 |
| `ReorderJoins` | 枚举 join 顺序，按代价选最优组合 |

统计信息来自两处：**connector 提供的表级统计**（Hive 的 `numRows`、`totalSize`、列级 NDV 与 min/max），以及**运行时推算**（过滤选择率、join 的选择率模型）。

这里有一个必须知道的现实：**统计信息缺失时，CBO 会自动退化成规则式决策**。Hive 表没跑过 `ANALYZE` 时，`numRows` 是猜的，join 顺序与广播判断随之失真。所以"Presto 计划不好"最常见的根因不是优化器弱，是 metastore 里没有统计。

## Join Distribution

join 的物理形态只有两种，选择逻辑集中在 `AddExchanges`：

| 形态 | 触发条件 | 代价 | 风险 |
|---|---|---|---|
| Broadcast | build 侧小于 `join_max_broadcast_table_size`（默认 100MB） | 小表复制到每个 probe 节点 | 估大了 → 网络风暴；估小了 → 广播大表 |
| Partitioned | 两侧按 join key 重分布 | 两侧都要 shuffle | 数据倾斜时单点长尾 |

0.300 默认 `size_based_join_distribution_type_enabled=true`，也就是**按统计信息自动选**，而不是靠人写 hint。同一批开关里还有两个值得记的：`colocated_joins_enabled`（分桶表同分布时省掉 shuffle）、`join_spilling_enabled`（build 侧装不下时落盘而不是直接 OOM）。

"广播阈值 100MB"是个经验值，不是物理上限。真正决定成败的是**每节点可用内存**：100MB 的表广播到 50 个节点是 5GB 网络流量，而每个节点的 build 侧哈希表可能膨胀到原数据的 2~3 倍。

## Dynamic Filtering

静态统计只能给出"大概"，动态过滤给的是"确切"。机制是：build 侧边算边把**运行时才知道的约束**（min/max、distinct 值集合）回推给 probe 侧的扫描。

0.300 里这条链路分层很清晰：

| 场景 | 走哪条路 | 默认边界 |
|---|---|---|
| 同一个 fragment 内（build 与 probe 在同一 task） | 直接内存传递 | 立即生效 |
| 跨 stage（build 在更早的 stage） | `DynamicFilterService` 收集后下发 | 最多等 `distributed_dynamic_filter_max_wait_time`（默认 2 秒），单次最大 1MB |
| 推给 connector 的扫描 | `TableScanDynamicFilter` | 由 connector 决定是否支持 |

这里的设计取舍很值得体会：**跨 stage 的动态过滤是有预算的优化**。等 2 秒还不来就放弃，因为再等下去，省下的扫描时间还不如等待的时间。同理，单 driver 的动态过滤体积上限是 10KB（`dynamic_filtering_max_per_driver_size`），超了就丢弃——过滤条件本身不能变成新的内存负担。

## Fragments and Partitioning

优化完的计划还是一棵单机语义的树，`PlanFragmenter` 负责把它切开：

- **切点 = exchange**。出现跨节点数据交换的地方就是一个 fragment 边界；
- **每个 fragment 有自己的分区方案**：输出侧是"按什么分区写到下游"，输入侧是"从上游按什么分区读"；
- **stage 的类型**由此决定：源 stage（读 connector）、固定并发 stage（`FixedCountScheduler`）、按源分区的 stage（`SourcePartitionedScheduler`，用于 join 的 build 侧只跑一份）。

一个常被忽略的后果：**fragment 数不等于 stage 数**。同一个 fragment 会在每个 task 上实例化，stage 是"逻辑分组"，task 是"物理实例"。看到执行计划里 stage 很多，先确认它们是 fragment 多，还是同一个 fragment 被切成了多个 task。

## CTE 与物化

0.300 对 CTE 做了两件实事：

- `cte_materialization_strategy`：决定 `WITH` 子句是内联展开还是物化成临时结果；
- `enhanced_cte_scheduling_enabled`（默认开）：让物化后的 CTE 只算一次，多个消费者共享；
- `cte_filter_and_projection_pushdown_enabled`（默认开）：把消费者侧的过滤与投影压进 CTE 的生产端。

这三条合起来解决的是"一个 CTE 被引用五次，扫五遍源表"的老问题。代价是物化结果要占内存或落盘，所以策略选择本质上还是内存预算问题。

## Summary

- 五步单向流水线；"计划不对"先定位停在哪一步之后。
- 规则优化是"规则库 + 迭代到不动点"，规则顺序有意义，下推必须早于去冗余。
- 真正的物理决策（join 顺序、广播还是重分布）靠 CBO，而 CBO 的上限由 metastore 里有没有统计信息决定。
- 动态过滤分三档，跨 stage 那一档有 2 秒 / 1MB 的硬预算。
- fragment 由 exchange 切出来，stage 是逻辑分组，task 才是物理实例。
