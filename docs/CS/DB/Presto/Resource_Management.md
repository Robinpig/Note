# Resource Management

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## Three Gates

一个查询从提交到开跑，要过三道闸门。它们的顺序决定了你看到的现象：

| 闸门 | 卡住时客户端看到什么 | 谁在管 |
|---|---|---|
| 资源组准入 | 查询一直 `QUEUED` | `InternalResourceGroupManager` |
| 全局并发 / 排队上限 | 直接报 `Too many queries` | `QueryManagerConfig` |
| 节点内存不足 | `RUNNING` 但几乎不推进 | `ClusterMemoryPool` + 内存杀手 |

排障时先分清是哪一道：**排队 = 队列层，报错 = 上限层，卡住 = 内存层**。三者的处置完全不同，混在一起调只会越调越乱。

## Resource Group Tree

资源组是一棵树，从 root 往下分。每个组可配的属性只有几个，但组合起来能表达大部分多租户策略：

| 属性 | 语义 | 卡住时的表现 |
|---|---|---|
| `hardConcurrencyLimit` | 该组同时运行的查询数上限 | 超出的进队列 |
| `maxQueuedQueries` | 该组队列长度上限 | 超出直接拒绝 |
| `softMemoryLimit` | 该组已用 user memory 上限 | 超出后新查询排队，不杀已有 |
| `softCpuLimit` / `hardCpuLimit` | CPU 时间配额 | 超出后降速 / 拒绝 |
| `schedulingPolicy` | 队列内选谁先跑（默认 `FAIR`） | 影响同组内的公平性 |
| `schedulingWeight` | 同级组之间分资源时的权重 | 影响跨组公平性 |

三个"软硬"的区别必须记住：

- **soft 是"不再进新的"，hard 是"不许进"**。`softMemoryLimit` 超了只是排队，正在跑的查询不受影响——这正是它叫"软"的原因。
- **并发上限是硬的**。`hardConcurrencyLimit` 到了，第 N+1 个查询一定在队列里等，不会因为内存有空就放行。
- **queue 长度上限是保护**。`maxQueuedQueries` 满了就拒绝，避免队列本身成为内存泄漏源（每个排队查询都持有计划与元数据）。

## Scheduling Policies

队列里的顺序由策略决定，0.300 提供几种实现：

| 策略 | 选择逻辑 | 适合 |
|---|---|---|
| `fifo` | 先来先服务 | 简单可预测的批处理 |
| `fair`（默认） | 按权重在多个组间公平分配 | 多团队共享集群 |
| `weighted` | 按权重比例分配 | 需要明确配额的场景 |
| `query_priority` | 按查询优先级（session 属性） | 交互式与批处理混跑 |
| `tiered` | 分层队列（先高优先队列，空了再低优先） | 严格优先级业务 |

"公平"在资源组里是个可调的概念：`fair` 保证同一层级的组轮流拿到执行槽位，而不是"谁的查询多谁占得多"。这条对多租户很关键——否则一个团队提交 500 个查询，就能把别人的 5 个查询饿到超时。

## Cluster Memory View

单个节点的内存看 `MemoryPool`，整个集群的内存看 `ClusterMemoryPool`：

- 每个 worker 周期性把"我用了多少、配额多少、query 级的分布"上报给 coordinator；
- coordinator 汇总成集群视图，再据此做两件事：**给查询分配池**（`MemoryPoolAssignmentsRequest`）和**决定杀不杀**（`LowMemoryKiller`）；
- 还有一个 `ClusterMemoryLeakDetector`，专门盯"查询结束了但内存没释放"的情况。

这个"集中记账"的设计有个直接后果：**集群视图是近似的、有延迟的**。worker 上报有周期，所以 coordinator 看到的用量总是"几秒前"的。这就是为什么内存告警经常滞后于真实打满的时刻，也是为什么低内存杀手要等 5 分钟才动手——它必须确认这不是一次抖动。

![图 7. 准入、排队与内存三道闸门：读法——从上到下是查询的一生，任何一道闸门都会让它停住，但停住的样子不同](./img/presto-scheduling.svg)

## Global Limits

除了资源组，还有一组全局上限兜底：

| 配置 | 默认 | 作用 |
|---|---|---|
| `query.max-concurrent-queries` | 1000 | 集群同时运行的查询总数 |
| `query.max-queued-queries` | 5000 | 集群排队查询总数 |
| `query.max-run-time` | 未设（不限） | 查询总存活时间，超时被杀 |
| `query.max-execution-time` | 未设（不限） | 只计执行时间，不含排队 |
| `query.client.timeout` | 5 分钟 | coordinator 认为客户端失联的阈值 |

`max-run-time` 与 `max-execution-time` 的区别很实用：**排队很久的查询，run-time 早就超了，但它其实没跑多久**。要限制"实际计算资源占用"，用 execution-time；要限制"用户等待上限"，用 run-time。

`client.timeout` 那一行容易忽略：客户端（JDBC/CLI）如果 5 分钟不发心跳，coordinator 会认为它走了并取消查询。所以大批量导出时，客户端必须开 keep-alive，否则会出现"查询在服务端消失"的诡异现象。

## Retry

0.300 的查询重试只针对**通信失败**（coordinator 与 worker 失联、结果拉取中断），不是通用容错：

| 配置 | 默认 | 语义 |
|---|---|---|
| `per-query-retry-limit` | 未设（不重试） | 单个查询最多重试几次 |
| `per-query-retry-max-execution-time` | 5 分钟 | 执行时间超过它的查询不再重试 |
| `global-query-retry-failure-limit` | 150 | 5 分钟窗口内全集群失败次数上限 |
| `global-query-retry-failure-window` | 5 分钟 | 上面那个窗口 |

"5 分钟内允许重试"这条限制的用意是：**已经跑了很久的查询，重试的成本可能高于失败**。一个跑了 40 分钟的 ETL，就算重试成功，也等于把集群资源用两遍。同理，全局失败上限是防止"集群出问题 → 所有查询重试 → 压力翻倍 → 更出问题"的雪崩。

## Priority and Fairness

一个查询的"重要性"由三处决定，优先级从高到低：

1. **资源组**：它决定了这个查询在哪个池子里排队，以及池子的并发上限；
2. **队列策略**：同池内谁先跑（`query_priority` 时看 session 属性 `query_priority`）；
3. **split 调度**：进了执行阶段后，五级队列只按"已消耗 CPU"排序，不看查询身份。

第三点是个容易被误解的地方：**Presto 在执行阶段不做查询级公平调度**。一个已经开跑的大查询和新来的小查询，在 split 队列里是平等的，唯一的差异是"新来的 split 累计时间短，所以排在前面"。所以"重要查询要快"必须靠资源组隔离，不能指望执行期插队。

## Summary

- 三道闸门：资源组准入、全局并发/排队上限、节点内存；现象分别是排队、报错、卡住。
- 资源组用 soft/hard 两个维度表达"不杀已有、不进新的"，`maxQueuedQueries` 是队列自身的保护。
- 集群内存视图是近似且有延迟的，所以低内存判断必须等，不能立刻杀。
- `max-run-time` 管总时长，`max-execution-time` 管真实计算，两者不要混用。
- 执行阶段没有查询级公平调度，重要性只能靠资源组在准入时隔离。
