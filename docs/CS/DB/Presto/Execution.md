# Execution

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## Four Levels

执行侧的对象是四层嵌套的，先认清各自的"一个"是什么：

| 层 | 一个实例是什么 | 数量由谁决定 |
|---|---|---|
| Query | 一次提交的 SQL | 客户端 |
| Stage | 一个 fragment 的逻辑分组 | 计划的 exchange 边界 |
| Task | 一个 stage 在一个 worker 上的分片 | 该 stage 的调度策略（固定并发 / 按源分区 / 按桶） |
| Driver | 一条算子链的实例 | 该 task 内的 split 数与并发上限 |
| Operator | 算子链上的一个算子实例 | 计划 |

真正消耗 CPU 的只有 driver。task 是资源与状态的容器，stage 是调度单位，query 是状态机——它们都不直接干活。

## Pipeline × Lifespan

0.300 的 `SqlTaskExecution` 开头有一段注释，把 driver 的两个正交维度讲得很清楚（原文照录关键几行）：

```
// For each driver in a task, it belong to a pipeline and a driver life cycle.
// * All drivers in the same pipeline has the same shape.
// * All drivers in the same driver life cycle are responsible for processing a group of data.
//   (e.g. all rows that fall in bucket 42)
```

两个维度必须分开理解：

- **pipeline（形状）**：同一个 pipeline 里的 driver，算子链完全一样，因为它们由同一组 `OperatorFactory` 造出来。所以"这个 task 有几个 pipeline"等于"这个 fragment 里有几条独立的算子链"。
- **lifespan（数据分组）**：同一个生命周期里的 driver 处理同一批数据。分组语义来自执行策略——grouped 时按 join 分区/bucket 分组，ungrouped 时整 task 一个生命周期。

注释里给出的算子形状例子很典型：`PartitionedOutput → LookupJoin → LookupJoin → TableScan` 与 `HashBuild ← ExchangeSrc` 是两个 pipeline，前者需要"每个 bucket 一组"，后者只需要一份全局 build。

![图 4. 执行阶梯与五级队列：读法——左边是对象嵌套，右边是同一个队列里 split 如何按累计 CPU 时间下沉](./img/presto-execution.svg)

这条区分解释了一个常见困惑：为什么 `task_concurrency` 调大有时没用？因为它限制的是**同时跑的 driver 数**，而如果计划里只有一个 pipeline、一个 lifespan，可切出的 driver 数本身就少，调并发只是空转。

## The Driver Loop

driver 的核心循环是 `processFor(Duration)`，逻辑可以压缩成三步：

```java
// if the driver is blocked we don't need to continue
SettableFuture<?> blockedFuture = driverBlockedFuture.get();
if (!blockedFuture.isDone()) {
    return blockedFuture;
}

long maxRuntime = duration.roundTo(TimeUnit.NANOSECONDS);
...
    long start = System.nanoTime();
    do {
        ListenableFuture<?> future = processInternal(operationTimer);
        if (!future.isDone()) {
            return updateDriverBlockedFuture(future);
        }
    }
    while (System.nanoTime() - start < maxRuntime && !isFinishedInternal());
```

三个要点：

1. **先查阻塞**。driver 上一次被阻塞（下游不拉、内存不足、等 exchange），这一轮直接返回那个 future，一个算子都不碰。这是"零成本等待"。
2. **按时间片跑**。一次调度最多占用 `maxRuntime`，到点必须让出线程，否则一个 driver 能霸占 CPU 把同一 worker 上其它查询饿死。
3. **阻塞即记录**。`processInternal` 返回未完成的 future 时，把它存成新的 `driverBlockedFuture`，下一轮由它决定要不要继续。

`processInternal` 之后还会记两件事：`drivingOperator` 的状态（是否 `isBlocked()`、是否在等内存、是否在等可回收内存），以及本次消耗的 CPU 时间——后者正是喂给 split 优先队列的输入。

## The Split Queue

调度器不是简单的 FIFO。0.300 用的是五级队列，核心常量：

```java
static final int[] LEVEL_THRESHOLD_SECONDS = {0, 1, 10, 60, 300};
static final long LEVEL_CONTRIBUTION_CAP = SECONDS.toNanos(30);
```

含义：按 split **累计被调度的 CPU 时间**分 5 档（<1 秒、<10 秒、<60 秒、<300 秒、≥300 秒）。新 split 从第 0 档进；跑得越久，越往下沉。

真正让这个设计成立的是三个机制：

| 机制 | 作用 |
|---|---|
| 每档一个 `PriorityQueue`，档内按优先级排 | 短任务先跑，交互式查询的体感延迟显著下降 |
| 选档时按"该档已调度时间的加权"比较 | 低档位被服务更多次，但不是独占；高档位仍会被取到，不会被饿死 |
| 单次贡献上限 30 秒（`LEVEL_CONTRIBUTION_CAP`） | 一个超长 split 不会把某个档位的累计时间推到失衡，避免队列永久偏斜 |

`level_time_multiplier`（默认 1.0）是这套机制的旋钮：调小 → 更偏向短任务；调大 → 更公平，长任务更快被提到。

这套设计解决的是 Presto 最经典的问题——**长尾**。一个 10 分钟的 split 与一万个 100ms 的 split 混在一个 FIFO 里，所有短查询都要等那个大 split 跑完。五级队列让短查询插队，同时保证大 split 只能被延后、不能被饿死。

## Concurrency Knobs

| 配置 / 会话属性 | 默认 | 管什么 | 调错的后果 |
|---|---|---|---|
| `task_concurrency` | 16 | 单个 task 同时跑的 driver 数 | 太小 CPU 打不满；太大上下文切换与内存竞争 |
| `min_drivers_per_task` | 3 | 每个 task 至少保底的并发 | 太小大 task 排队；太大挤压小 task |
| `max_drivers_per_task` | 无上限 | 单个 task 并发上限 | 一般不用动 |
| `task.max-worker-threads` | CPU 核数 × 2 | worker 上跑 driver 的线程数 | 是整机上限，所有 task 共享 |
| `split_concurrency_adjustment_interval` | 100ms | 按繁忙度调整并发的周期 | 调大反应迟钝，调小抖动 |

`task.max-worker-threads` 是全机总闸门：**所有查询的所有 driver 抢同一批线程**。所以"单个查询跑不满 CPU"和"集群 CPU 打满"可以同时成立——前者被 `task_concurrency` 限，后者被总线程数限。

## Schedulers

stage 怎么摊成 task，由 stage 的类型决定：

| 调度器 | 用在哪种 stage | 并发由什么决定 |
|---|---|---|
| `FixedCountScheduler` | 源 stage（直接读 connector） | 一个固定数（并行度配置） |
| `SourcePartitionedScheduler` | 需要按源分区的 stage（如 broadcast join 的 build 侧只跑一份） | 上游 split 的分区数 |
| `DynamicSplitPlacementPolicy` | 决定单个 split 落在哪个节点 | 节点负载、网络拓扑、数据本地性 |

再往上是**执行策略**（会话属性 `execution_policy`）：

| 策略 | 行为 | 适用 |
|---|---|---|
| `all-at-once` | 所有 stage 同时起 | 小查询，延迟最低 |
| `phased` | 按 section 分批起，前一批完成再起下一批 | 资源紧张时避免全量占内存 |
| `adaptive-phased` | 按资源情况自适应选择 | 混合负载的默认推荐 |

phased 的意义在于：一个 20 个 stage 的大查询如果全量启动，会在瞬间把所有 worker 的内存占满，把并发的小查询全挤死。分批启动是"用延迟换稳定性"。

## Backpressure

执行侧的流控没有独立组件，全靠三处缓冲满：

| 位置 | 缓冲 | 满了会怎样 |
|---|---|---|
| 算子间 | 隐式（算子自身的 `isBlocked`） | 上游算子停止被调用 |
| 本地 exchange | `max_local_exchange_buffer_size`（默认 32MB） | 上游 sink 阻塞 |
| 跨节点 exchange | `sink.max-buffer-size`（默认 32MB） | 输出缓冲满，下游不拉则上游停 |

压力沿着 `输出缓冲 → 上游 driver → 上游 task → 上游 stage → table scan` 一路顶回去，所以**最慢的那个下游决定了整条链的速度**。诊断"某个 stage 很慢"时，先看它的下游是不是不拉，而不是先怀疑它自己。

另有一个兜底：`interrupt_runaway_splits_timeout`（默认 600 秒）会中断跑太久且不让出的 split，防止单个 split 永久占住线程。

## Summary

- driver 是唯一真正消耗 CPU 的实体，task / stage / query 都是容器与状态机。
- driver 按"时间片 + 阻塞即让出"调度，`processFor` 先查阻塞再决定要不要干活。
- split 用五级队列按累计 CPU 时间分档，短任务优先、长任务下沉但不饿死。
- 并发有三层闸门：单 task（`task_concurrency`）、全机线程（`task.max-worker-threads`）、stage 调度策略。
- 流控就是"缓冲满 → 算子阻塞"，压力会一路顶到最上游的 scan。
