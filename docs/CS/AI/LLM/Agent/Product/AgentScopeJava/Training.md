## Introduction

记忆让 agent"下次还记得"，技能让它"一次学会一批动作"，但这两者都不会让**模型本身变好**。训练回流补的是这一环：把线上真实请求的轨迹与评分，交回给训练侧，让下一版模型在这些请求上做得更好。

AgentScope Java 把它做成一条**影子流量（shadow traffic）**流水线：生产请求 100% 走生产模型，质量不受影响；被选中的请求再异步复制一份，换到训练模型上重跑一遍，收集这条轨迹的消息 id 与 reward，最后定期 commit 触发训练。

模块位置有个容易踩的坑：它的包名是 `io.agentscope.core.training`，但物理位置在 `agentscope-extensions-training`——**命名上是 core，发布上是扩展**。所以它不在默认依赖里，需要显式引入。

## Why Shadow Traffic

直接在线上把一部分请求切到训练模型，代价是那部分用户体验变差；把请求录下来事后回放，代价是拿不到训练侧的 msg_id（训练平面对每条消息有自己的编号）。影子流量的做法是**两条都走**：

- 生产调用照旧走生产模型，返回给用户的永远是它。
- 被选中的那一次，在 `PostCallEvent` 之后**另起一个 agent**，模型换成训练侧适配器，输入同一批消息，跑完整一轮。
- 这一轮的每一个模型响应都带一个 `response.getId()`，把它攒起来，连同 reward 一起提交——训练的正是这批 id 对应的输出。

代价是**被选中的请求会多花一次推理**（异步、在独立线程池里，不影响主链路延迟），以及训练侧必须与 OpenAI 协议兼容。收益是不牺牲线上质量就能持续产出训练数据。

## The Pipeline In One Picture

![训练回流：生产请求、影子轨迹与提交三条线](img/training-shadow-loop.svg)

图读法：左上到左上那条闭环是**生产路径**，永远走生产模型，训练对它完全透明。中间一条是**影子路径**，只在选择策略放行时启动。右侧是**提交路径**，两条：每条影子轨迹跑完立刻提交 feedback，以及一个独立的定时器周期性 commit 去触发训练。

三个箭头要分清楚：`feedback` 是"这条轨迹的奖励是多少"，`commit` 是"这批数据可以开始训了"，而 `msg_ids` 是前者的主语——**没有 msg_id，reward 就无主**。

## Four Objects

这套代码里最容易被混为一谈的是下面四个概念，先把它们钉死，后面所有代码都能对上：

| 概念 | 谁来定 | 含义 | 载体 |
| :--- | :--- | :--- | :--- |
| **Task** | `TaskIdGenerator` 自动生成，或调用方显式指定 | 一次用户请求的业务身份 | `task-{uuid}` |
| **Run** | `RunRegistry` 按 taskId 自增（`0`、`1`、`2`…） | 同一 Task 的第 N 次执行 | 与 taskId 组成 `RunExecutionContext` |
| **msg_id** | 训练侧返回，适配器自动抓取 | 这条轨迹里每次模型调用的编号 | `List<String>` |
| **reward** | 你的 `RewardCalculator` | 这次执行值多少分 | `double` |

类注释给的关系图很直观：

```
Task "task-001"
  ├─ Run "0" → msgIds=[msg-1, msg-2], reward=0.8
  ├─ Run "1" → msgIds=[msg-3, msg-4], reward=0.9
  └─ Run "2" → msgIds=[msg-5, msg-6], reward=0.85
```

**为什么要 Run 这一层**：同一个问题跑多次才有对比（换模型、换参数、重试、A/B）。`repeatTime` 就是控制"同一 Task 跑几遍"的旋钮，默认 `1`。

## Wiring: TrainingRunner 生命周期

```java
TrainingRunner runner = TrainingRunner.builder()
        .trinityEndpoint("http://localhost:8080")
        .modelName("/path/to/model")
        .selectionStrategy(SamplingRateStrategy.of(0.1))
        .rewardCalculator(agent -> 0.0)
        .commitIntervalSeconds(300)
        .build();
runner.start();
```

`start()` 做两件事，都值得注意：

```java
AgentBase.addSystemHook(router);   // 全局钩子，不是中间件
startCommitScheduler();            // 独立 daemon 线程，定时 commit
```

- **它是 Hook 而不是 Middleware**。`TrainingRouter implements Hook`，用 `AgentBase.addSystemHook(...)` 挂到**所有 agent** 上——所以训练是进程级开关，不跟单个 agent 实例绑定。这是 core 的 legacy hook 面（见 [可观测性分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md) 的 Legacy Hook System 一节），不是 harness 的新中间件面。
- `priority()` 返回 `500`，注释写明「Low priority, runs after business logic」——训练永远最后跑，不干扰业务钩子。

`stop()` 的顺序也刻意：先 `shutdown()` 定时器并等 10 秒，再 `commit().block()` 做**最后一次提交**，最后才摘钩子。意思是"停止训练"不该把已经攒下的轨迹丢掉。

## The Hook: TrainingRouter

### PreCall 存输入，PostCall 决策

两个事件各干一件事：

```java
if (event instanceof PreCallEvent) {
    // 只保存输入，不做任何修改：让请求照常执行
    callInputs.put(agentId, event.getInputMessages());
} else if (event instanceof PostCallEvent) {
    // 拿到最终输出后再判断要不要训练
}
```

`PreCallEvent` 阶段**完全不改请求**（注释：「No modifications, let request execute normally」）。这是影子流量成立的前提——生产路径必须和行为无关，否则"开了训练"和"没开训练"的响应会不一样。

### 递归防护

克隆出来的 shadow agent 名字是 `原名 + "-shadow"`，而 hook 是挂在所有 agent 上的，所以必须自己挡自己：

```java
if (agentName != null && agentName.contains("-shadow")) {
    return Mono.empty();   // 防止影子 agent 再触发一次训练
}
```

这条检查用的是 `contains` 而不是 `equals`——任何名字里带 `-shadow` 的 agent 都会被跳过。副作用是：**你自己给 agent 取的名字里也不要带 `-shadow`**，否则它永远不会被采样。

### 多 Run：repeatTime 与 RunRegistry

```java
for (int i = 0; i < repeatTime; i++) {
    String currentRunId = RunRegistry.allocateRunId(taskId);
    RunExecutionContext currentContext = RunExecutionContext.create(taskId, currentRunId);
    boolean isLastRun = (i == repeatTime - 1);
    runShadowAgent(...)
            .subscribeOn(asyncScheduler)
            .doFinally(signal -> { if (isLastRun) RunRegistry.cleanup(taskId); })
            .subscribe(null, error -> logger.error("Shadow agent failed", error));
}
```

- 每次循环都 `allocateRunId`，得到 `0`、`1`、`2`…
- **清理只挂在最后一次**：前面几次的 `doFinally` 不清计数器，否则 runId 会从 0 重新开始，把同一个 Task 的不同 Run 混成一条。
- 整个循环是 fire-and-forget：`subscribe` 的错误处理只记日志，**影子失败绝不影响生产响应**。

## Selection Strategies

选择策略是一个函数式接口，返回的不是 boolean 而是 `SelectionDecision`：

```java
SelectionDecision shouldSelect(
        Agent agent, List<Msg> inputMessages, Msg outputMessage, ContextView reactorContext);
```

`SelectionDecision` 除了 `shouldTrain` 还带三样东西：`reason`（为什么选/不选，写日志用）、`labels`（给训练数据分类）、`metadata`（**可以携带 `taskId`**——这是"调用方想自己管任务 id"的唯一入口）。

### SamplingRateStrategy

```java
if (random.nextDouble() < sampleRate) {
    return SelectionDecision.accept("sampling-rate", "sampled");
}
return SelectionDecision.reject("not-sampled");
```

`priority()` 是 `200`，注释说明它「typically used as fallback strategy」——按比例兜底，不做业务判断。构造时校验 `[0,1]` 区间。

### ExplicitMarkingStrategy

只在调用方显式标记时训练，标记走 Reactor Context 传播：

```java
Msg response = agent.call(msg)
        .contextWrite(TrainingContext.mark("high-quality", "production"))
        .block();
```

`TrainingContext.REACTOR_KEY = "agentscope.training.marker"`，写入的是 `TrainingAnnotation`（`enabled` / `taskId` / `labels` / `metadata` / `timestamp`）。三个细节：

- **默认 TTL 一分钟**（`create()` 给 `Duration.ofMinutes(1)`）。标记只对"接下来这一小段时间内的调用"有效，避免一个误标记一直生效。
- 过期不是丢弃，而是**明确拒绝**并给出 `explicit-marking-expired`，日志里有 age 与 ttl 对照。
- `priority()` 是 `10`，比采样高——**显式标记优先于按比例采样**。

用 `contextWrite` 而不是 ThreadLocal 的原因在类注释里：标记需要跨越线程边界（Reactor 会切线程），Reactor Context 是唯一能跟着数据流走的地方。

### 组合

接口有 `priority()`，「多个策略组合时优先级高的先执行」。源码里只给了两个具体策略，组合器需要自己实现——按 `priority()` 排序后短路（`ExplicitMarking` 先问，未命中再看 `SamplingRate`）是与现有默认值一致的组合方式。

## Data Collection: TrinityModelAdapter

采集不是"读 agent 的记忆"，而是**在模型响应上挂钩子**：

```java
public class TrinityModelAdapter extends ChatModelBase {
    private final OpenAIChatModel delegate;
    private final RunExecutionContext executionContext;

    protected Flux<ChatResponse> doStream(...) {
        return delegate.stream(messages, tools, options)
                .doOnNext(response -> {
                    String msgId = response.getId();
                    if (msgId != null && !msgId.isEmpty()) {
                        executionContext.addMsgId(msgId);
                    }
                });
    }
}
```

三个事实值得单独记：

- **它是组合而不是继承改造**：Trinity 的 Chat API 与 OpenAI 完全兼容，所以直接包一个 `OpenAIChatModel`，只在出站响应上抓 id。
- **`stream(false)` 是硬编码的**：Trinity 不支持流式，构建 delegate 时强制关闭。因此影子轨迹是**非流式**跑完的——它与生产路径在这一点上不同，reward 计算要意识到这个差异。
- 抓的是 `response.getId()`，即**训练侧**的消息编号，不是 core 的 `Msg` id。这两套 id 不能混用。

`RunExecutionContext` 用 `CopyOnWriteArrayList` 存 `msgIds` 与 `msgs`，`getMsgIds()` 返回副本——尽管当前执行是同步的，作者按"将来可能并发"写的。

## Reward: 唯一需要你实现的部分

```java
public interface RewardCalculator {
    /** @return Reward value (typically between -1 and 1) */
    double calculate(Agent agent);
}
```

参数是**跑完的影子 agent**，所以你能看到它的完整状态：最终输出、用过的工具、迭代次数。默认示例是 `agent -> 0.0`——即"不评分"，这基本等于只产数据不产信号，实际使用必须自己实现。

三种常见取法（都只需要 `Agent`，不需要额外上下文）：

- **规则型**：结果是否包含期望字段、工具调用是否成功、是否触发了兜底分支。
- **对比型**：与生产模型的输出做一致性比较（影子与生产都跑过同一输入，这是影子流量独有的优势）。
- **外部信号型**：把 agent 的执行结果交给下游评测服务（例如把结果作为 `JevClient` 的输入，见 [模型分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Model.md) 之外的决策模型线），再把分数填回来。

注意 `agent` 参数是**影子 agent 实例**，不是生产实例；不要在里面读取依赖生产会话的状态。

## Commit: 什么时候触发训练

提交分两条时间线：

- **即时**：每条影子轨迹跑完就 `feedback(taskId, runId, msgIds, reward)`，落一行训练样本。
- **周期**：`commitIntervalSeconds`（默认 300 秒）到点就 `commit()`，告诉训练侧"这批可以训了"。

```java
commitScheduler = Executors.newSingleThreadScheduledExecutor(r -> {
    Thread thread = new Thread(r, "training-commit-scheduler");
    thread.setDaemon(true);          // 守护线程，不阻止 JVM 退出
    return thread;
});
commitScheduler.scheduleAtFixedRate(() -> commit().block(), interval, interval, SECONDS);
```

- `commitIntervalSeconds <= 0` 时**不建定时器**（日志明确写 `Commit scheduler disabled`），只能手动 `runner.commit()`。
- 定时任务里 `commit().block()` 阻塞在调度线程上——单线程定时器，因此不会并发提交。
- `commit` 请求体是 `{task_id, run_id, time_threshold}`，全为空表示"按你自己的策略决定"；返回 `StatusResponse{status, message}`，`isSuccess()` 判定 `"success"`。

## 三个真实约束

读源码能直接看到的限制，动手前先确认：

1. **只能克隆 `ReActAgent`**。`AgentCloner.cloneWithModel` 对其他类型直接抛 `UnsupportedOperationException`，且克隆靠**反射读私有字段**（`sysPrompt` / `toolkit` / `maxIters` / 两个 `ExecutionConfig` / `ToolExecutionContext`）——字段改名就会静默退化成 `null`（`extractField` 捕获 `NoSuchFieldException` 后返回 null 并 warn，而不是报错）。用 `HarnessAgent` 时尤其要确认这层包装是否被支持。
2. **`callInputs` 以 `agentId` 为键**。`PreCall` 写入、`PostCall` 取走，中间没有请求 id 参与。同一个 agent 被并发调用两次时，后一次会覆盖前一次的输入——这是读源码可见的并发风险，本轮未在测试中验证其实际后果。
3. **影子执行是阻塞的**。`shadowAgent.call(inputs).block()` 跑在 `shadowPoolSize`（默认 10）的 boundedElastic 上，队列容量默认 1000。采样率高 + 影子慢时，任务会在队列里堆，而队列满之后的行为未在源码中显式处理。

## Not Verified

1. **训练侧协议细节**：`/feedback` 与 `/commit` 的完整响应字段、幂等性、去重规则都在服务端，本轮只看到客户端 DTO。
2. **`statusResponse.isSuccess()` 未被检查**：`feedback` / `commit` 只看 HTTP 状态码，响应体里的 `status` 字段没有参与判定——服务端返回 200 + `status=failed` 会被当成成功。
3. **`TrainingContext` 与策略的组合器**：模块内没有把多个策略按 `priority()` 组合起来的实现类，只有两个具体策略；「显式优先于采样」是按各自 `priority()` 的值推出来的，不是读到的组合代码。

顺带记一个已核实的小事实：`TrainingConfig.enableAutoCommit` 在整个模块里**只有定义与 getter，没有任何读取点**——建定时器的唯一条件是 `commitIntervalSeconds > 0`，所以这个开关目前是空转的。

## Links

- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：子系统总览与阅读顺序
- [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)：`ReActAgent` 的构造参数，克隆逻辑逐个对应
- [模型分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Model.md)：`ChatModelBase` 与 `OpenAIChatModel`，适配器包的就是它
- [可观测性分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md)：Legacy Hook System，训练挂在这一面
- [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)：`PreCall` / `PostCall` 在 agent 流里的位置
- [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md)：对照读——一个沉淀上下文，一个沉淀训练信号

## References

- [AgentScope Java v2.0.5 — training/runner/TrainingRunner.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-extensions/agentscope-extensions-training/src/main/java/io/agentscope/core/training/runner/TrainingRunner.java)
- [AgentScope Java v2.0.5 — training/runner/TrainingRouter.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-extensions/agentscope-extensions-training/src/main/java/io/agentscope/core/training/runner/TrainingRouter.java)
- [AgentScope Java v2.0.5 — training/backend/TrinityModelAdapter.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-extensions/agentscope-extensions-training/src/main/java/io/agentscope/core/training/backend/TrinityModelAdapter.java)
- [AgentScope Java v2.0.5 — training/strategy/](https://github.com/agentscope-ai/agentscope-java/tree/v2.0.5/agentscope-extensions/agentscope-extensions-training/src/main/java/io/agentscope/core/training/strategy)
