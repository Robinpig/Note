# Architecture

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## Two Roles, Nothing Else

Presto 集群里只有两种进程角色：

| 角色 | 干的事 | 不干的事 | 挂了会怎样 |
|---|---|---|---|
| Coordinator | 接收 SQL、优化、切分 stage、派 split、汇总结果、维护元数据缓存 | 不读业务数据（小结果集除外） | 全集群不可用，正在跑的查询全部失败 |
| Worker | 执行 task：拉数据、跑算子、做 exchange | 不解析 SQL、不做优化、不做调度决策 | 它上面的 task 失败，stage 重调度或查询失败 |

角色由配置项决定（`coordinator=true` / `coordinator=false`），同一个二进制两种身份。生产上 coordinator 通常单独一台、worker 一池，因为两者的资源画像完全不同：coordinator 吃 CPU 与 GC（优化大 SQL），worker 吃内存与网络。

这条"只有两种角色"的约束很值钱：**没有元数据服务、没有调度服务、没有 ZooKeeper**。所有协调都收敛到 coordinator 内存里，所以 Presto 的可用性上限就是 coordinator 的可用性——它是整套系统里唯一的单点。

## Module Layout in 0.300

0.300 做了一次模块搬家，读源码前必须先认清这件事：

| 模块 | 装什么 | 读它的理由 |
|---|---|---|
| `presto-main-base` | 引擎核心：`execution`（查询/阶段/任务/调度）、`operator`、`memory`、`spiller`、`sql/planner`、`connector` 框架、`metadata` | 绝大部分机制都在这里 |
| `presto-main` | 服务装配：HTTP 资源、节点发现、catalog 装配、启动器 | 想知道"请求从哪个 URL 进来"来这里 |
| `presto-spi` | connector SPI、`NodeState`、类型与连接器契约 | 写 connector 只依赖它 |
| `presto-common` | `Page` / `Block` / 类型系统等公共底座 | 理解列式内存表示 |

`presto-main-base` 里除了执行相关包，还有几个独立子包值得记住：`catalogserver`（catalog 服务化）、`statusservice`、`resourcemanager`、`storage`、`ttl`、`index`、`cost`。它们的存在说明 Presto 正在把"coordinator 大单体"里的部分职责拆成可独立演进的服务。

## Discovery

worker 不知道自己在哪个查询里，也不知道别的 worker 在哪。它只做一件事：**定期往 coordinator 的心跳接口上报自己**（节点 id、HTTP 地址、角色、可用内存、是否 shutdown）。

coordinator 侧维护一张节点表，节点状态只有四种：`ACTIVE`、`INACTIVE`、`SHUTTING_DOWN`、`DECOMMISSIONED`。状态跃迁靠心跳超时与 worker 主动声明：

- 心跳停了 → `INACTIVE`，调度器不再往上派新 split；
- worker 主动 shutdown → `SHUTTING_DOWN`，等它上面的 task 跑完再摘；
- 运维摘机器 → `DECOMMISSIONED`。

这张表是**调度的唯一数据源**：`NodeScheduler` 选节点、`DynamicSplitPlacementPolicy` 决定 split 落在哪、`ExchangeClient` 找上游，全部读它。所以"worker 加进来了但查询没变快"，第一步永远是看这张表里新节点是不是 `ACTIVE`、以及它的可用内存被记成了多少。

## HTTP Protocol

节点之间只有 HTTP，接口分成三类：

| 方向 | 干什么 | 特点 |
|---|---|---|
| coordinator → worker | 创建 task、追加 split、宣告 no-more-splits、取消 task | 每个 task 一个 URL 资源，幂等重试 |
| worker → worker | exchange 拉页面（下游主动拉上游） | 拉模式，天然形成背压 |
| client → coordinator | 提交查询、拉结果、取消、查状态 | 结果是分页令牌式拉取，不推送 |

两条设计后果：

1. **拉模式决定背压**。上游把结果写进输出缓冲，下游按自己的节奏来拉；缓冲满了上游就被"阻塞"（`Operator.isBlocked()` 返回未完成的 future），算子链自然停下。Presto 没有独立的流控机制，流控就是"缓冲区满"。
2. **task 资源幂等**。同一个 task 被重复创建是安全的，因为 task id 全局唯一、创建是幂等覆盖。这是 coordinator 重试派发的底气。

## Object Graph

一个查询在内存里是这样长出来的：

```
SqlQueryExecution          一次查询，持有 QueryStateMachine
 └─ SqlStageExecution ×N   stage 树，持有 StageState + StageScheduler
     └─ SqlTask ×M         一个 stage 在一个 worker 上的一个分片
         └─ Driver ×K      一条算子链的实例（真正在跑的东西）
             └─ Operator…  scan / filter / join / agg / exchange
```

四层的职责分工很清楚：**query 管状态与生命周期，stage 管调度策略，task 管"我这台机器上的资源与输出缓冲"，driver 管"这一批数据怎么流过算子"**。

对应的状态机也是四套，粒度不同：

| 状态机 | 关键状态 | 迁移由谁驱动 |
|---|---|---|
| `QueryState` | `QUEUED` → `PLANNING` → `STARTING` → `RUNNING` → `FINISHING` → `FINISHED` / `FAILED` | coordinator 的查询管理器 |
| `StageState` | `PLANNED` → `SCHEDULING` → `SCHEDULED` → `RUNNING` → `FINISHED` | `StageScheduler` 的 `schedule()` 循环 |
| `TaskState` | `RUNNING` → `FLUSHING` → `FINISHED` / `FAILED` / `CANCELED` | task 自身与 coordinator 的指令 |
| driver | 阻塞 / 让步 / 完成 | `TaskExecutor` 的调度循环 |

排障时看状态停在哪个格子，比看日志有用得多：`PLANNING` 卡住是优化器或元数据慢；`SCHEDULING` 卡住是 split 拿不到（连接器慢）或没有可用节点；`RUNNING` 但不动是 driver 全被阻塞（下游不拉、内存不足、等 exchange）。

![图 2. 协调者与工作者的进程形状：读法——注意所有箭头都是 HTTP，且 catalog 元数据只在 coordinator 侧](./img/presto-architecture.svg)

## Exchange

stage 之间的边界就是 exchange。上游 stage 的最后一个算子是输出缓冲，下游 stage 的第一个算子是 `ExchangeOperator`，它内部是 `ExchangeClient`：

- 上游把页面写进**分区输出缓冲**，按分区键 hash 到不同下游节点；
- 下游的 `ExchangeClient` 为每个上游维护一个 HTTP 客户端，**主动拉**；
- 拉回来的页面进本地队列，队列满则 `isBlocked()` 变成未完成 future，`ExchangeOperator` 停止向上游要数据。

这种"下游拉、上游阻塞"的链条会一路传到最上游的 table scan，于是**整条流水线的速度由最慢的那个下游决定**。这也是为什么"一个 stage 慢"经常表现为"整条链都慢"：不是都慢，是都被顶住了。

缓冲大小由 `sink.max-buffer-size` 控制（默认 32MB，按分区切分）。调大能吸收抖动，代价是内存占用与失败后重算更多。

## Coordinated Failure Handling

Presto 的失败处理分两级，靠配置决定有多"能扛"：

| 层次 | 机制 | 边界 |
|---|---|---|
| task 级 | task 失败后 stage 重新调度剩余 split | 已完成的 split 结果保留，不整体重算 |
| query 级 | 通信类失败可重试整个查询（`per-query-retry-limit`） | 只对**通信失败**生效，且执行时间超过 5 分钟不再重试 |

这意味着 Presto 默认**不是**容错执行引擎：worker 崩溃通常会让正在跑的查询失败，而不是无缝接管。要"节点挂了查询继续"的能力，需要的是容错执行（把中间结果持久化到外部存储）——0.300 的核心包里没有这条链路，它是独立扩展能力。

## Summary

- 两种角色、只有 HTTP、没有外部协调服务，可用性上限等于 coordinator 的可用性。
- 0.300 把引擎核心搬到 `presto-main-base`，`presto-main` 只剩服务装配。
- 节点表是调度的唯一数据源，节点状态决定 split 能不能落到它上面。
- 流控靠"缓冲满 → 算子阻塞"这条链，压力会一路顶到最上游的 scan。
- 失败处理是"task 重调度 + 通信失败重试"，不是通用容错执行。
