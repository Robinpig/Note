> [!IMPORTANT]
> 本篇的下推边界与 MPP 参数取 **TiDB v26.9.0 / TiFlash v26.9.0** 源码，行为对照官方文档 **v8.5 LTS**。

## Introduction

「下推」在 TiDB 里不是一种优化技巧，而是**架构的必然**：数据散在成百上千个 TiKV/TiFlash 节点上，SQL 层若把每一行都拉上来，网络先崩。所以 TiDB 的分布式执行是一套**计算搬家**的机制——把算子送到数据所在的地方，只把结果拉回来。

它有两种形态，容易混淆但机制完全不同：

- **Coprocessor（DAG）**：一个请求服务一个 Region，在 Region 内跑一串算子，结果回到 TiDB 汇总。TiKV 与 TiFlash 都支持；
- **MPP**：TiFlash 独有，多个节点之间可以按 shuffle key 交换数据，join/聚合能在存储层内完成，不需要回到 TiDB。

本页讲清两件事：**一个 cop 请求长什么样、能下推到哪一步**；以及 MPP 与 DAG 在数据交换上的本质差别。

## Coprocessor Request

一个 cop 请求的组成非常「窄」，这是它高效的原因：

| 组成 | 内容 |
| :--- | :--- |
| Region 定位 | `region_id` + `epoch`（防止 Region 已经分裂/合并） |
| Key 范围 | `ranges`（同一 Region 内的若干区间，受 `rangesPerTask = 25000` 限制再切） |
| DAG | 一串 executor（自底向上：扫描 → 过滤 → 聚合 → TopN → Limit） |
| 快照 | `start_ts`（MVCC 读的时间戳）与 `isolation_level` |
| 选项 | 是否流式返回、是否允许 batch、优先级、是否带执行统计 |

DAG 是**算子树而不是 SQL**：TiDB 优化器在生成 cop task 时就把表达式编译成 protobuf 里的 `Expr` 节点（列引用、常量、比较、算术、部分函数），TiKV 侧用向量化表达式求值。这也解释了为什么「TiKV 不支持某个函数」会直接导致回退——不是运行时才发现，而是编译期就没有对应的 `Expr` 实现。

**一个 cop 请求永远不跨 Region**。这条约束带来两个结果：

- 并行度的上限由 Region 数量决定：小表只有一个 Region 时，最悲观的情况是单线程扫；
- 「按 Region 切任务」的成本直接体现在 `rangesPerTask` 与 `CopNextMaxBackoff` 上（见 [TiDB_Server](/docs/CS/DB/TiDB/TiDB_Server.md)）：大范围扫描会切成几千个任务，退避与重试随之上升。

## What Can Be Pushed Down

下推能力是一条**按算子类型分层的清单**，越往上越难：

| 层 | 算子 | TiKV | TiFlash |
| :--- | :--- | :--- | :--- |
| 扫描 | TableScan / IndexScan / PartitionTableScan | ✅ | ✅（列扫） |
| 过滤 | Selection（含大部分标量函数） | ✅ | ✅ |
| 限流 | Limit / TopN | ✅ | ✅ |
| 聚合 | 可分解聚合（`COUNT`/`SUM`/`MIN`/`MAX`、部分 `GROUP BY`） | ✅（HashAgg / StreamAgg） | ✅ |
| 连接 | HashJoin / IndexJoin | ❌（回 TiDB） | ✅（MPP 下） |
| 窗口 / 复杂子查询 | Window、相关子查询 | ❌ | 部分支持 |

判断下推是否发生的唯一可靠方法是 `EXPLAIN`：算子后标 `cop[tikv]` / `cop[tiflash]` 表示落了存储层，标 `root` 表示回 SQL 层。**不能靠「看起来简单」推断**——同一个 `WHERE` 里的函数，`LOWER()` 能下推、某个自定义函数可能不能。

## Batch Cop and MPP

三种「批量」模式经常被混为一谈，实际差别在**谁负责切分与汇总**：

| 模式 | 请求粒度 | 跨 Region | 数据交换 | 变量 |
| :--- | :--- | :--- | :--- | :--- |
| 普通 cop | 单 Region | 否 | 无（TiDB 汇总） | — |
| BatchCop | 多 Region 一批 | 是（同 TiFlash 节点内） | 无 | `tidb_allow_batch_cop` 默认 **1** |
| MPP | 多节点、多 Region | 是 | **Exchange（跨节点 shuffle）** | `tidb_allow_mpp` 默认 **ON** |

`tidb_allow_batch_cop` 的取值语义值得记：`0` 关闭、`1` 仅对 TiFlash 开启、`2` 对所有引擎开启。默认 `1` 是权衡结果——TiKV 的 cop 请求本身已经足够细粒度，批量收益小；TiFlash 上批量能显著减少 RPC 次数。

![图 1. DAG 与 MPP 的数据交换差别：读法——上半部分是 DAG（每个 Region 各算各的，结果全部回 TiDB 汇总）；下半部分是 MPP（TiFlash 节点之间用 ExchangeSender/Receiver 按 hash key 重分布后再算）](./img/tidb-mpp.svg)

## MPP Exchange Types

MPP 的本质是**「谁需要什么数据」的显式声明**，由 Exchange 的四种模式表达：

| 模式 | 语义 | 典型场景 |
| :--- | :--- | :--- |
| `HashPartition` | 按 key 的 hash 分片到各节点 | hash join 的 build/probe 侧、`GROUP BY` |
| `Broadcast` | 全量复制到每个节点 | 小表 join 大表（broadcast join） |
| `PassThrough` | 原样传给指定节点 | 单点汇总、`ORDER BY ... LIMIT` 的最终归并 |
| `SinglePartition` | 全部发到一个节点 | 最终聚合（`MPP Gather`） |

一条 MPP 计划的形状通常是：`ExchangeSender(HashPartition) → 本地 HashAgg/Join → ExchangeReceiver → 最终 ExchangeSender(PassThrough/SinglePartition) → Gather`。`EXPLAIN` 里看到 `ExchangeSender` 与 `ExchangeReceiver` 就说明真的走了 MPP；只看到 `cop[tiflash]` 说明还是表扫描模式。

**MPP 不是无条件更好**。两个反例值得记住：

- 参与 join 的两侧数据都很大时，`HashPartition` 的网络开销可能超过收益，优化器会算出「不如下推扫描 + TiDB 层 join」；
- 结果集极小的查询（例如 `COUNT(*)` 于小表）走 MPP 反而多两次 exchange，代价模型会倾向普通 cop。

## TiFlash Threads and Concurrency

TiFlash 上的并发由两层控制：**节点级线程数**与**查询级并行度**。

| 项 | 默认 | 说明 |
| :--- | :--- | :--- |
| `tidb_max_tiflash_threads` | **-1**（自动） | 单个 MPP 查询在 TiFlash 上的最大线程数，-1 表示按核数自动 |
| `tiflash_mpp_task_concurrency`（TiFlash 侧配置） | 按部署 | 单个 TiFlash 节点同时处理的 MPP 任务数 |

实践口径：**大查询少并发、小查询多并发**。把 `max_tiflash_threads` 调小能让一条重查询不独占节点，代价是它自己更慢；调大则相反。真正的隔离手段是资源管控的 RU 限流（见 [Memory_And_Resource_Control](/docs/CS/DB/TiDB/Memory_And_Resource_Control.md)），而不是靠调线程数。

## Pushdown Anti-Patterns

| 写法 | 后果 | 更优做法 |
| :--- | :--- | :--- |
| `WHERE f(col) = ?`（`f` 不可下推） | 全表拉到 TiDB 过滤 | 改写成可下推表达式，或加生成列 |
| `SELECT * FROM big ORDER BY c LIMIT 10` 无索引 | 全表扫 + TiDB 排序 | 建索引，让 TopN 下推 |
| 小表 join 大表但用 `HashJoin` | 大表全部 shuffle | 用 broadcast（小表 `Broadcast`）或 `IndexJoin` |
| 单 Region 表上并行扫描 | 并行度被 Region 数量钉死 | 拆表/分区，或用 bucket 提高读并行 |
| 跨库 join 发生在 SQL 层 | 中间结果巨大 | 预聚合 + 物化，或把 join key 设计成同分布 |

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [TiDB_Server](/docs/CS/DB/TiDB/TiDB_Server.md)
- [TiFlash](/docs/CS/DB/TiDB/TiFlash.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [Statistics_And_Optimizer](/docs/CS/DB/TiDB/Statistics_And_Optimizer.md)

## References

- [TiFlash MPP 模式](https://docs.pingcap.com/zh/tidb/v8.5/use-tiflash-mpp-mode/)
- [Coprocessor 简介](https://docs.pingcap.com/zh/tidb/v8.5/coprocessor)
- [下推计算与执行计划](https://docs.pingcap.com/zh/tidb/v8.5/explain-walkthrough)
- https://github.com/tikv/tikv/blob/v8.5.8/components/tipb
