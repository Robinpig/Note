> [!IMPORTANT]
> 本篇的统计信息参数与默认值取 **TiDB v26.9.0** 源码（`pkg/sessionctx/vardef`、`pkg/statistics`），行为对照官方文档 **v8.5 LTS**。

## Introduction

优化器的输入只有三样：**SQL 的形状、统计信息、代价模型的常数**。前两样决定「有几种可选计划」，第三样决定「选哪个」。所以「同一个查询昨天快今天慢」几乎总能在统计信息里找到原因，而不是执行器退化。

TiDB 的统计信息设计有一个前提：**统计信息也是 KV**。直方图、TopN、CMS 都存放在 TiKV 的 `mysql.stats_*` 表里，读取时按需加载进内存缓存。这带来两个真实后果：统计信息本身会占内存与 I/O；`ANALYZE` 是一次实打实的大范围扫表。

本页按「采集 → 存储 → 使用 → 自动维护 → 计划复用」的顺序走，最后落到「为什么选了这条计划」的判断方法。

## Three Kinds of Statistics

| 结构 | 回答什么问题 | 默认参数 |
| :--- | :--- | :--- |
| **等深直方图**（Histogram） | `col > 100` 这类范围谓词命中多少行 | 桶数 `tidb_analyze_default_num_buckets` = **256** |
| **TopN** | 高频值的精确行数（如 `status = 'paid'`） | `tidb_analyze_default_num_topn` = **100**（上限 100000，0 关闭） |
| **CMSketch**（Count-Min Sketch） | 等值谓词的近似基数（统计信息版本 1 使用） | 版本 1 才有；版本 2 用直方图 + TopN 覆盖 |

**统计信息版本 2 是默认值**（`DefTiDBAnalyzeVersion = 2`）。版本 2 的核心变化是**去掉了 CMSketch**：等值估算改成「TopN 命中就用精确值，否则用直方图的桶内均值」。这个改动的工程动机是 CMSketch 的哈希冲突会给「不存在的值」估出一个非零行数，导致 `WHERE id = 999999` 这类查询错误地走索引。

版本相关的实践判断：**升级后不要立刻切回版本 1**。版本 1 与版本 2 的统计信息结构不兼容，切换需要重新 `ANALYZE`；而版本 2 在倾斜列上的估算误差通常更小。

## Auto Analyze

自动统计是默认开启的后台任务，触发条件写得很直白：

| 变量 | 默认 | 含义 |
| :--- | :--- | :--- |
| `tidb_auto_analyze_ratio` | **0.5** | 修改行数 / 总行数 > 该比例时触发 |
| `tidb_auto_analyze_start_time` | `00:00 +0000` | 时间窗口起点（UTC 口径） |
| `tidb_auto_analyze_end_time` | `23:59 +0000` | 时间窗口终点 |
| `tidb_auto_analyze_concurrency` | **3** | 同时进行的 auto analyze 任务数 |
| `stats-lease`（配置） | 3 s | 统计信息缓存的刷新节奏，也影响「修改行数」的持久化频率 |

几条容易踩的边界：

- **小表不自动分析**：行数低于 1000 的表不触发，因为全表扫的成本比误差损失更小；
- **比例是「修改行数 / 总行数」而不是「绝对行数」**：一张 1 亿行的表改 1000 万行才触发（10% < 50%），而一张 1 万行的表改 5001 行就触发；
- **时间窗口是 UTC**：设置在业务低峰的本地时间要换算，这是最常见的配置错误；
- **`tidb_auto_analyze_ratio` 调到很低会引发「analyze 风暴」**：大表频繁全扫，CPU 与 I/O 双高，且统计信息反复变化会让计划抖动。

## Plan Selection

代价模型的核心是三个估算，任何一个错了都会选错计划：

1. **基数估算（cardinality）**：谓词过滤后剩多少行。依赖直方图的桶边界与 TopN；
2. **算子代价**：扫描代价（按 Region 数与行数）、网络代价（跨 TiKV 传输的行数 × 行宽）、CPU 代价（表达式求值）；
3. **join 顺序与算法**：小结果集用 `IndexJoin`，大表 join 用 `HashJoin`，两侧都有序时 `MergeJoin` 可能更优。

「为什么没走索引」的排查顺序应该是固定的：

1. `EXPLAIN` 看 `estRows` 与实际行数差多少 → 差一个量级就是统计信息问题；
2. `SHOW STATS_HEALTHY` 看健康度 → 低于 50% 应手动 `ANALYZE`；
3. 看是否有隐式类型转换（`varchar` 列与数字比较会让索引失效）；
4. 看是否被 hint 或 `tidb_isolation_read_engines` 限制住；
5. 最后才怀疑代价模型常数。

![图 1. 统计信息的生命周期：读法——左侧是 ANALYZE 采集（直方图/TopN），中间是存进 TiKV 的 `mysql.stats_*` 与内存缓存，右侧是优化器按基数与代价选计划；下方是 auto analyze 的触发条件（修改比例、时间窗口、表大小）](./img/tidb-stats.svg)

## Plan Cache and Binding

计划缓存与统计信息有一个微妙的相互作用：**缓存计划不会因为统计信息更新而失效**。缓存键包含 schema 版本，但**不包含统计信息版本**——所以「刚 ANALYZE 完，为什么计划还是旧的」是正常现象，刷新方式是新开连接或 `SET @@session.tidb_prepared_plan_cache_size = 0` 后重连。

要固定计划时有三条路，强度递增：

| 手段 | 作用域 | 特点 |
| :--- | :--- | :--- |
| Hint（`/*+ USE_INDEX(t, idx) */`） | 单条语句 | 灵活，但要求写 SQL 的人清楚索引 |
| 执行计划绑定（`CREATE [GLOBAL] BINDING`） | 语句模板 | 不需要改 SQL，可按 session/global 生效 |
| 资源组 + 限流 | 整个会话 | 不固定计划，只限制代价 |

绑定的正确用法是**「先证明计划 A 优于计划 B，再绑定 A」**：用 `EXPLAIN ANALYZE` 对比实际耗时与行数，而不是凭执行计划的美观判断。

## Statistics on Partitions

分区表的统计信息是「全局 + 分区」两层：

- 分区级统计在每次 `ANALYZE` 时采集；
- 全局统计（`global stats`）由分区统计**推导**（`pkg/statistics/handle/globalstats`），不是重新扫全表——所以分区很多时全局统计的误差会累积；
- 动态裁剪（`tidb_partition_prune_mode = dynamic`）下，优化器必须用全局统计，否则估算会严重偏低。

一条实用规则：**分区数超过几百个时，全局统计的准确性会明显下降**，此时应该优先按分区键过滤（让裁剪生效），而不是依赖全局统计做跨分区估算。

## Symptom to Cause

| 现象 | 机制原因 | 处理 |
| :--- | :--- | :--- |
| 计划突然从 IndexScan 变 TableFullScan | 统计信息过期，或数据分布漂移 | `ANALYZE TABLE`，检查 `tidb_auto_analyze_ratio` |
| `estRows` 与 `actRows` 差 100 倍 | 直方图桶数不足、或 TopN 没覆盖高频值 | 提高 `num_buckets`，确认倾斜列在 TopN 里 |
| 同样 SQL 参数不同性能差很多 | 计划缓存绑定了不适用的计划 | `tidb_ignore_plan_cache` 对照，或改用绑定 |
| auto analyze 引发 CPU 尖刺 | 比例阈值过低、或时间窗口没设 | 调 `tidb_auto_analyze_ratio` 与窗口 |
| 统计信息加载慢、内存高 | 统计信息体积大（列多、表多） | `tidb_stats_cache_mem_quota` 限制缓存，接受回退到伪统计 |
| 分区表估算偏低 | 全局统计误差累积 | 用分区裁剪，减少跨分区估算 |

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [TiDB_Server](/docs/CS/DB/TiDB/TiDB_Server.md)
- [Coprocessor_And_MPP](/docs/CS/DB/TiDB/Coprocessor_And_MPP.md)
- [DDL](/docs/CS/DB/TiDB/DDL.md)
- [MySQL Optimizer](/docs/CS/DB/MySQL/Optimizer.md)

## References

- [常规统计信息](https://docs.pingcap.com/zh/tidb/v8.5/statistics/)
- [控制执行计划](https://docs.pingcap.com/zh/tidb/v8.5/control-execution-plan)
- [SQL 优化流程](https://docs.pingcap.com/zh/tidb/v8.5/sql-optimization-concepts/)
- https://github.com/pingcap/tidb/tree/v26.9.0/pkg/statistics
