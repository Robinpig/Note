## Introduction

中间件是 AgentScope Java 唯一的横切扩展面：预算、追踪、压缩、记忆、技能、沙箱借还、异步工具这些能力都不进 ReAct 主循环，而是挂在 `MiddlewareBase` 的少数几个 hook 上。它与 [Python 版中间件](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md) 同名但不同构——Python 是 7 个 hook（6 洋葱 + 1 转换）靠反射探测覆写，Java 是 **5 个 hook（4 洋葱 + 1 转换）**靠接口 default 方法与显式 `order()`。

> [!NOTE]
> 版本基线：`agentscope-ai/agentscope-java` tag **`v2.0.5`**（commit `5df96ea7`，2026-11-14 发布，最新稳定 GA；`v2.1.0-beta2` 是 beta 不计）。`agentscope-core/.../middleware/` 包在 `v2.0.4` 与 `v2.0.5` 之间**八个文件逐字节相同**（`MiddlewareBase` / `MiddlewareChain` / 四个 Input record / 两个内置中间件），`ReActAgent.java` 则有实质变化。本文所有片段取自 `v2.0.5`，遵循全库硬规则：贴真实片段、不带行号。子树其余分册的功能面与默认值见 [工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)、[执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)、[HarnessAgent 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/HarnessAgent.md)。

![中间件组合](img/middleware-onion.svg)

图读法：只分清两类钩子就够了。四个洋葱钩子的 before 由外向内、after 随终止信号由内向外；`onSystemPrompt` 是顺序映射字符串，不包住任何东西。图中 order 大者在外——想「最后看到结果」的中间件反而要给自己更小的 order。

## The Five Hooks

`MiddlewareBase` 是**接口**不是抽象类，5 个 hook 加一个 `order()` 全部有 default 实现，且 default 一律是把输入原样交给 `next`——子类只覆写关心的钩子，不必写空实现，也没有 Python 版那种「覆写没覆写」的反射探测。

`order()` 文档把语义钉死：数值越大越靠外层，同级保持 builder 注册顺序，默认 1：

```java
    /**
     * Returns this middleware's execution order.
     *
     * <p>A larger number means a higher priority and places the middleware closer to the outside
     * of the onion chain: for example, {@code 2} runs before {@code 1}, and {@code 0} runs after
     * {@code 1}. Middlewares with the same order retain their builder registration order. The
     * default value is {@code 1}.
     *
     * @return the execution order; higher values execute first before delegating to {@code next}
     */
    default int order() {
        return 1;
    }
```

一个典型的洋葱钩子（`onAgent`）——注意 `next` 是 `Function<输入, Flux<AgentEvent>>`，前置逻辑写在 `apply` 之前，后置逻辑只能挂到返回的 `Flux` 上：

```java
    default Flux<AgentEvent> onAgent(
            Agent agent,
            RuntimeContext ctx,
            AgentInput input,
            Function<AgentInput, Flux<AgentEvent>> next) {
        return next.apply(input);
    }
```

五个钩子按拦截点分两组：

| 钩子 | 模式 | 拦截点 | 输入类型 |
| :--- | :--- | :--- | :--- |
| `onAgent` | 洋葱 | 整次调用（含结构化输出、所有重载） | `AgentInput` |
| `onReasoning` | 洋葱 | 每轮「模型调用 + 流式解析」 | `ReasoningInput` |
| `onActing` | 洋葱 | 一批工具调用的执行 | `ActingInput` |
| `onModelCall` | 洋葱 | 底层模型 API 调用（正常轮与 summary 轮都走） | `ModelCallInput` |
| `onSystemPrompt` | 转换 | system prompt 字符串，按 order 顺序串行改写 | `String` |

四个输入都是 **Java `record`**，不可变。要改输入只能 `new` 一个新 record 传给 `next`——这是 Java 版与 Python 版「改副本」最本质的差别：

```java
public record AgentInput(List<Msg> msgs) {}
```

```java
public record ReasoningInput(List<Msg> messages, List<ToolSchema> tools, GenerateOptions options) {}
```

```java
public record ActingInput(List<ToolUseBlock> toolCalls) {}
```

`ModelCallInput` 多一个 compact constructor，把 null 工具列表规整成空列表，让下游中间件不必判空：

```java
public record ModelCallInput(
        List<Msg> messages, List<ToolSchema> tools, GenerateOptions options, Model model) {

    public ModelCallInput {
        tools = tools == null ? List.of() : tools;
    }
}
```

## Chain Construction

洋葱链由 `MiddlewareChain.build` 统一构造。它**从后往前**把函数包起来：最后一个中间件先包住 `core`，列表第一个成为最外层；中间件列表为空时直接返回 `core`，零开销：

```java
    public static <I> Function<I, Flux<AgentEvent>> build(
            List<? extends MiddlewareBase> middlewares,
            Agent agent,
            RuntimeContext ctx,
            MiddlewareMethod<I> method,
            Function<I, Flux<AgentEvent>> core) {
        if (middlewares == null || middlewares.isEmpty()) {
            return core;
        }
        Function<I, Flux<AgentEvent>> chain = core;
        for (int i = middlewares.size() - 1; i >= 0; i--) {
            MiddlewareBase mw = middlewares.get(i);
            Function<I, Flux<AgentEvent>> next = chain;
            chain = input -> method.apply(mw, agent, ctx, input, next);
        }
        return chain;
    }
```

排序发生在 `ReActAgent.Builder.build()`，`List.sort` 是稳定排序，所以同 order 的中间件维持注册顺序：

```java
            // List.sort is stable: middlewares with equal order retain their registration order.
            middlewares.sort(Comparator.comparingInt(MiddlewareBase::order).reversed());
```

这行排序的位置本身带着信息：它紧跟在 `if (!skillRepositories.isEmpty() && dynamicSkillsEnabled)` 自动装 `DynamicSkillMiddleware` 之后、`new ReActAgent(...)` 之前。也就是说**内核自带的动态技能中间件是在排序前最后被 add 的**，而它用的是默认 order 1——稳定排序下它落在所有 order=1 的中间件**最内层**。harness 想让 `HarnessSkillMiddleware` 接管，只能显式把内核那条关掉（`dynamicSkillsEnabled(false)`），靠调 order 是压不下去的。

注意链是**函数组合**，不是预先跑一遍。`build(...)` 返回 `Function<I, Flux<AgentEvent>>`，真正的 hook 调用要等 `.apply(input)` 那一刻才发生；而 `.apply` 调用点本身也可能在 `Flux.defer` / `flatMap` 等惰性算子内部。这个区别决定了一个常见坑：**把 per-call 状态写在中间件实例字段里是错的**，因为实例是 builder 级共享、多次调用复用；状态要么放进 `RuntimeContext`/`AgentState`，要么放进订阅时新建的局部对象（见 [State and Subscription Discipline](#state-and-subscription-discipline)）。

唯一的转换器钩子 `onSystemPrompt` 不走这条链。`applySystemPromptMiddlewares` 先用反射检查是否真的有中间件覆写了它——没有就原样返回，避免为一条空流水线付 `Mono` 的代价；有才用 `flatMap` 串行接力，每个中间件拿到上一个的输出：

```java
    private Mono<String> applySystemPromptMiddlewares(String prompt, RuntimeContext ctx) {
        if (middlewares.isEmpty()) {
            return Mono.just(prompt);
        }
        boolean hasOverride = false;
        for (MiddlewareBase mw : middlewares) {
            try {
                if (mw.getClass()
                                .getMethod(
                                        "onSystemPrompt",
                                        Agent.class,
                                        RuntimeContext.class,
                                        String.class)
                                .getDeclaringClass()
                        != MiddlewareBase.class) {
                    hasOverride = true;
                    break;
                }
            } catch (NoSuchMethodException ignored) {
                hasOverride = true;
                break;
            }
        }
        if (!hasOverride) {
            return Mono.just(prompt);
        }
        Mono<String> result = Mono.just(prompt);
        for (MiddlewareBase mw : middlewares) {
            result = result.flatMap(p -> mw.onSystemPrompt(this, ctx, p));
        }
        return result;
    }
```

> [!NOTE]
> 这条反射是**中间件分派路径上唯一的一处**——整个 `ReActAgent` 里也只有它一处 `getMethod`；core 其余几处反射都在 trace 导出（`JsonlTraceExporter`）与 HTTP transport 里，与中间件无关。它和 Python 版 `is_implemented()` 的目的也不同：Python 用反射把中间件**分派**到 7 个列表，Java 的反射只是为了**短路**空流水线；真正的分发靠接口 default 方法天然「都实现」。这是读两版源码时最容易误判的一处。

## Where Each Hook Fires

四个洋葱钩子在 `ReActAgent` 里各自就地 `build(...).apply(...)`，没有统一调度器。下表是 `v2.0.5` 源码里全部调用点：

| 钩子 | 调用点 | 频率 | 备注 |
| :--- | :--- | :--- | :--- |
| `onAgent` | `buildAgentStream` | 每次调用恰好一次 | `call()` 与 `streamEvents()` 共用此核 |
| `onReasoning` | 每轮推理 | 每轮一次 | 包住模型调用与流式解析 |
| `onModelCall` | 模型调用包装器 | 每轮一次 | summary 轮另有一处 |
| `onActing` | 工具批执行 | 每批一次 | 全部工具被拒时另有一处 |
| `onSystemPrompt` | `seedSystemMsg` | 每次调用一次 | 串行转换 |

`onAgent` 的关键在于 `call()` 与 `streamEvents()` 共用同一个 `buildAgentStream`，因此 `callInternal` 从 `AgentResultEvent` 取最终 `Msg`，不会再包一层 `onAgent`——源码注释明确写了「直接调 `runLifecycle` 而不是 `call()`，避免 `onAgent` 链被套两次」：

```java
        Function<AgentInput, Flux<AgentEvent>> core =
                input ->
                        Flux.<AgentEvent>create(
                                sink -> {
                                    sink.next(new AgentStartEvent(null, replyId, getName()));
                                    reactor.util.context.Context subscriberCtx =
                                            reactor.util.context.Context.of(sink.contextView());

                                    // Call runLifecycle directly — NOT call() — to avoid the
                                    // onAgent chain being applied a second time.
                                    Mono<Msg> lifecycle = runLifecycle(input.msgs(), doCallFn);
                                    if (context != null) {
                                        lifecycle =
                                                lifecycle.contextWrite(
                                                        c -> c.put(RUNTIME_CONTEXT_KEY, context));
                                    }
                                    // ...
                                },
                                FluxSink.OverflowStrategy.BUFFER);
        return MiddlewareChain.build(middlewares, this, context, MiddlewareBase::onAgent, core)
                .apply(new AgentInput(msgs == null ? List.of() : msgs));
```

`onModelCall` 有两处调用点：正常轮用 `modelCallStream`，压缩/摘要用 `summaryStream`。两处都把文本增量收集起来，用于一件很重要的事——**中间件对 `TextBlockDeltaEvent` 的变换会反映进最终回复消息**，因为聚合器读的是中间件处理之后的流：

```java
            StringBuilder transformedText = new StringBuilder();
            AtomicBoolean sawTransformedTextDelta = new AtomicBoolean(false);
            return MiddlewareChain.build(
                            middlewares,
                            ReActAgent.this,
                            rc,
                            MiddlewareBase::onModelCall,
                            modelCallCore)
                    .apply(new ModelCallInput(messages, tools, options, modelForCall()))
                    .doOnNext(
                            event -> {
                                if (event instanceof TextBlockDeltaEvent textDelta) {
                                    sawTransformedTextDelta.set(true);
                                    if (textDelta.getDelta() != null) {
                                        transformedText.append(textDelta.getDelta());
                                    }
                                }
                            })
                    .doOnTerminate(
                            () -> {
                                if (sawTransformedTextDelta.get()
                                        || !context.getAccumulatedText().isEmpty()) {
                                    context.replaceAccumulatedText(transformedText.toString());
                                }
                            });
        // ...
```

`onActing` 也有两处：正常批与「全部工具被拒」。后者的 `core` 只发一个 `AllToolsDeniedEvent`，目的就是**给中间件一个发 `RequestStopEvent` 的机会**——这是中间件能改变控制流的地方：

```java
        /**
         * Build an onActing middleware chain that emits {@link AllToolsDeniedEvent}, giving
         * middlewares the opportunity to emit a {@link RequestStopEvent}. If a stop is requested,
         * the agent returns immediately; otherwise it continues to the next iteration.
         */
        private Mono<Msg> emitAllToolsDeniedThroughMiddleware(
                List<ToolUseBlock> deniedToolCalls, int iter) {
            AtomicReference<RequestStopEvent> stopRef = new AtomicReference<>();

            Function<ActingInput, Flux<AgentEvent>> core =
                    ai -> Flux.just(new AllToolsDeniedEvent(ai.toolCalls()));

            Flux<AgentEvent> stream =
                    MiddlewareChain.build(
                                    middlewares,
                                    ReActAgent.this,
                                    rc,
                                    MiddlewareBase::onActing,
                                    core)
                            .apply(new ActingInput(deniedToolCalls));
            // ...
```

## Control Flow Through Events

中间件不能调用「停」方法，只能往事件流里塞 `RequestStopEvent`。`onReasoning` 在外层捕获它，终止信号一到就把推理消息先写进 `AgentState`（保证下次调用能从 pending 工具恢复），再把它作为 `generateReason` 带回：

```java
                                // ...
                                .then(
                                        Mono.defer(
                                                () -> {
                                                    Msg finalMsg =
                                                            attemptContext
                                                                    .get()
                                                                    .buildFinalMessage();
                                                    RequestStopEvent rs =
                                                            stopRequested.get();
                                                    if (rs != null && finalMsg != null) {
                                                        // Persist the reasoning message
                                                        // before
                                                        // returning so the next call can
                                                        // resume
                                                        // from pending tool calls.
                                                        state.contextMutable()
                                                                .add(finalMsg);
                                                        return Mono.just(
                                                                finalMsg.withGenerateReason(
                                                                        rs
                                                                                .getGenerateReason()));
                                                    }
                                                    return Mono.justOrEmpty(finalMsg);
                                                }));
```

`onActing` 用同一套 `AtomicReference` 捕获，只是命中后直接结束整次调用。由此得出一条实操规则：**中间件要影响循环，就发事件，不要试图改 `next` 的输入去骗核心**；输入是 record，改了也是传下去的副本而非原地生效。

## State and Subscription Discipline

两个 core 内置中间件把「状态放哪」这件事演示得很清楚。

`FinalAnswerFilterMiddleware` 只暴露最后一轮推理的文本：文本事件先缓存，一旦看到本轮有工具调用就丢弃缓存，否则在 `ModelCallEndEvent` 前一次性放出。它把状态放在 `RoundState` 里，并用 `Flux.defer` 让**每次订阅新建一个**——而不是放在中间件实例字段：

```java
    @Override
    public Flux<AgentEvent> onReasoning(
            Agent agent,
            RuntimeContext ctx,
            ReasoningInput input,
            Function<ReasoningInput, Flux<AgentEvent>> next) {
        return Flux.defer(
                () -> {
                    RoundState state = new RoundState();
                    return next.apply(input)
                            .concatMap(state::handle)
                            .doFinally(signal -> state.clear());
                });
    }
```

`RoundState` 用 `replyId` 区分轮次，保证压缩、重试带来的交错事件不会串台：

```java
        private Flux<AgentEvent> handle(AgentEvent event) {
            if (event instanceof ModelCallStartEvent start) {
                replyId = start.getReplyId();
                toolCallSeen = false;
                bufferedTextEvents.clear();
                return Flux.just(event);
            }

            if (isTextBlockEvent(event)) {
                if (isCurrentReply(event) && !toolCallSeen) {
                    bufferedTextEvents.add(event);
                    return Flux.empty();
                }
                if (isCurrentReply(event)) {
                    return Flux.empty();
                }
                return Flux.just(event);
            }
            // ...
```

`TaskReminderMiddleware` 演示另一件事：因为输入是 record，它只能 `new` 一个新 `ReasoningInput`，把 reminder 作为一条带 `METADATA_SYNTHETIC` 标记的 `Msg` 追加进去，**不写进 `AgentState.context`**——所以 reminder 不会被持久化、压缩或召回，每轮重新注入：

```java
        List<Msg> messages =
                input.messages() != null ? new ArrayList<>(input.messages()) : new ArrayList<>();
        messages.add(reminder);
        return next.apply(new ReasoningInput(messages, input.tools(), input.options()));
```

至于「after 为什么严格逆序」：框架只显式编排 before，`next.apply(input)` 之后的逻辑是中间件自己挂到返回 `Flux` 上的 `.doOnComplete` / `.doFinally`。Reactor 的终止信号由内向外传播，所以最内层的 after 先跑。**这是终止信号传播的必然结果，不是框架维护了一个 after 栈**——写中间件时不要假设存在对称的收尾调用，也不要把 after 当成 finally 用（取消订阅时 `doFinally` 会跑，`doOnComplete` 不会）：

```java
        return next.apply(input)
                .doOnComplete(() -> logPostCall(agent, ctx))
                .doOnError(
                        e ->
                                log.info(
                                        "[{}] ERROR | {}: {}",
                                        name,
                                        e.getClass().getSimpleName(),
                                        e.getMessage()));
```

## Built-in Middleware

core 自带两个，但**都不是默认开启的**：`FinalAnswerFilterMiddleware` 在 main 代码里零引用，只能自己 `middleware(...)` 挂上去（它把文本事件先缓存，本轮一旦出现工具调用就丢弃缓存，否则在 `ModelCallEndEvent` 前一次性放出）；`TaskReminderMiddleware` 由 `taskListEnabled` 触发——builder 上那个开关的注释写着 Default OFF——并随 `todo_write` 工具一起装，每轮推理前注入 `<system-reminder>` 任务列表，注释里拿 opencode「把最新列表留在工具输出里」当反例。

拿另一种提醒做对照，能看清「瞬时」与「持久」的分界：空最终回复后的那条纠正提醒是**写进 `AgentState.context`** 的，注释明说它像 `SubagentsMiddleware` 的任务投递提醒一样留在会话状态里，所以后续轮次还看得见；`TaskReminderMiddleware` 的待办提醒则每轮重新注入、不落盘——同一个「<system-reminder> 提醒」形状，一个进状态，一个不进。

harness 侧的实现统一标记 **`HarnessRuntimeMiddleware extends MiddlewareBase`**，javadoc 写明这些实例归框架所有，`fromAgent(...)` 不应复制：

```java
/**
 * Marker for middleware installed by harness runtime wiring.
 *
 * <p>These instances are framework-owned and should not be copied by {@code fromAgent(...)}.
 */
public interface HarnessRuntimeMiddleware extends MiddlewareBase {}
```

`agentscope-harness/.../agent/middleware/` 目录有 20 个文件，但真正的 `MiddlewareBase` 实现只有 **18 个**；另两个是标记接口 `HarnessRuntimeMiddleware` 和数据类 `SubagentEntry`。按职责分组：

| 分组 | 实现 |
| :--- | :--- |
| 上下文与压缩 | `CompactionMiddleware`（`onReasoning`）、`ToolResultEvictionMiddleware`（超大工具结果卸载到文件系统）、`WorkspaceContextMiddleware`（`onSystemPrompt` 注入 AGENTS.md / MEMORY.md / knowledge） |
| 记忆 | `MemoryFlushMiddleware`（`onAgent` 的 `doOnComplete` 里后台抽取事实，fire-and-forget）、`MemoryMaintenanceMiddleware`（周期维护：过期日文件归档 + LLM 合并） |
| 技能 | `HarnessSkillMiddleware`（`onSystemPrompt` 渲染 `<available_skills>`）、`SkillUsageMiddleware`（技能调用计数，只记 `created_by="agent"` / `"agent-draft"`）、`SkillCuratorMiddleware`（call 结束后调度 curator，单线程守护 Executor，不阻塞 agent loop） |
| 子 Agent 与团队 | `SubagentsMiddleware`（默认模式造 `AgentSpawnTool` + `DefaultAgentManager`）、`DynamicSubagentsMiddleware`（每轮推理重新解析子 agent 集合）、`TeamsMiddleware`（注入 AgentTeams 上下文 + 角色裁剪的 `TeamTool`）、`SubagentEntry`（数据类） |
| 输入与信箱 | `AtPathExpansionMiddleware`（展开用户消息里的 `@path`，追加 `<attached_file>`）、`InboxMiddleware`（每轮推理前 drain 信箱，以 `HintBlock` 注入）、`AsyncToolMiddleware`（acting 超时的工具转后台，占位结果 + 完成推送 inbox） |
| 运行时与沙箱 | `HarnessRuntimeMiddleware`（标记）、`SandboxLifecycleMiddleware`（`Mono.using` / `Flux.using` 借还沙箱会话）、`TranscriptMiddleware`（每次 call 结束持久化 transcript，独立于 memory flush） |
| 可观测与规划 | `AgentTraceMiddleware`（INFO 摘要 / DEBUG 详单）、`PlanModeMiddleware`（`onActing` 上的只读闸门 + `onSystemPrompt` 注入计划态说明） |

core 侧另有内核自带的 `DynamicSkillMiddleware`（`core/skill/` 包，不在 harness 目录下，也不计入上面这 18 个），但**不要把它读成已废弃**——见下节。

### Hook Coverage

把 18 个实现按「覆写哪个钩子」重排一次，比按职责分组更能看出这层的形状：

| 钩子 | 覆写它的 harness 中间件 | 数量 |
| :--- | :--- | :--- |
| `onAgent` | `AgentTrace` / `AtPathExpansion` / `MemoryFlush` / `MemoryMaintenance` / `SkillCurator` / `Subagents` / `Teams` / `Transcript` | 8 |
| `onReasoning` | `AgentTrace` / `Compaction` / `DynamicSubagents` / `Inbox` / `Subagents` / `Teams` / `ToolResultEviction` | 7 |
| `onActing` | `AgentTrace` / `AsyncTool` / `PlanMode` / `SkillUsage` | 4 |
| `onSystemPrompt` | `HarnessSkill` / `PlanMode` / `WorkspaceContext` | 3 |
| `onModelCall` | **一个都没有** | 0 |

三点推论：

1. **`onModelCall` 在 harness 层完全空置**。想做「逐次模型调用」的改写（脱敏、格式规整、token 统计），harness 不给你现成搭车点，只能自己写中间件挂上去——而它恰好是唯一能改动 `TextBlockDeltaEvent` 并让改动静默写回最终回复的钩子。
2. `AgentTraceMiddleware` 是唯一同时跨 `onAgent` / `onReasoning` / `onActing` 三层的，所以它看到的是三层嵌套的时间线，不是单一视图。
3. `SandboxLifecycleMiddleware` **一个钩子都不覆写**。它不需要挂链：`HarnessAgent` 在自己的 `Mono.using` / `Flux.using` 里直接调 `acquireForCall` / `releaseForCall`，它只是个「被调用的能力对象」，恰好实现了 `HarnessRuntimeMiddleware` 标记以便被 `fromAgent()` 排除。

### Who Owns Skill Loading

技能装载在 2.0.x 有**三个参与者**，很容易互相误认，值得单独摆清楚：

| 组件 | 位置 | 状态 | 行为 |
| :--- | :--- | :--- | :--- |
| `SkillBox` | `core/skill/` | 类注释写明「Since 2.0.0, intended for internal use only；建议改用 `AgentSkillRepository`」 | **这才是被降级的那个**：老的工具装箱方式，只在配了 `SkillBox` 时才被 `configureSkillBox` 用上 |
| `DynamicSkillMiddleware` | `core/skill/` | **没有 `@Deprecated`**，仍是 vanilla `ReActAgent` 的默认行为 | `dynamicSkillsEnabled`（默认 true）+ 有仓库时自动安装，每次 `call()` 在 `onSystemPrompt` 按仓库重建技能清单，用内容摘要派生的签名缓存临时目录 |
| `HarnessSkillMiddleware` | `harness/agent/middleware/` | 活代码，`implements HarnessRuntimeMiddleware` | harness 场景的接管者；`disableDynamicSkills` 时走 `frozen(...)` 冻结版 |

关键在**它们不是替代关系，而是二选一**：`HarnessAgent.build()` 挂完 `HarnessSkillMiddleware` 立刻调 `inner.dynamicSkillsEnabled(false)`。Builder 上那个开关的注释说得很直白——置 false 是给「外部编排器想挂自己的实现，或退回静态 `SkillBox`」用的。真让两条同时开着，system prompt 上会叠两份技能清单。

`DynamicSubagentsMiddleware` 的**加载是三源合并**（javadoc 的 override 语义）：**Layer 1（override）** 走 `filesystem.glob("*.md", "subagents")` + 逐文件 read，后端的 `NamespaceFactory` 透明生效，每个用户看到自己那份覆盖；**Layer 2（base）** 走 `AgentSpecLoader.loadFromDirectory` 读本地磁盘上的 `subagents/`；**第三源**是程序化声明（builder 里的 `subagents(...)`），与前两者的同名项合并时覆盖 Layer 1。所以「动态」优先于「本地磁盘」，而代码里声明的又压过动态扫描结果。

有一条值得单独记的**证伪**：这 20 个类里**没有任何一个覆写 `order()`**，全用默认 1。也就是说 harness 中间件的层序不是靠 order 排出来的，而是完全靠 `HarnessAgent.Builder.build()` 里 append 的先后——[HarnessAgent 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/HarnessAgent.md) 那张 17 行装配表（含 18 个实现）才是真实层序。谁若按「order 越大越外层」去推断内置中间件顺序，会得到错的答案。

各中间件的专属机制散在对应 owner 分册，本篇不重述：`OtelTracingMiddleware` 的 span 与基数控制见 [可观测性分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md)，`SandboxLifecycleMiddleware` 的借还语义见 [沙箱分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Sandbox.md)，记忆两中间件与后台调度见 [记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)，技能相关见 [技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md)。

## Why This Shape

- **接口 + default 转发，而不是抽象类 + 抽象钩子**：新增一个 hook 不会破坏所有既有实现；代价是「覆写没覆写」无法从类型系统看出，于是 `onSystemPrompt` 只能靠反射短路——这恰好是 Python 版用 `is_implemented()` 解决的问题，两版用了相反的取舍。
- **输入是不可变 record**：中间件可以替换输入但改不了别人的输入，避免了 Python 版「拿到的只是副本、改了不影响实际调用」那类隐性契约；代价是每次注入都要复制消息列表（见 `TaskReminderMiddleware` 的 `new ArrayList`）。
- **链是函数组合而非对象注册**：四个钩子复用同一个 `MiddlewareChain.build`，核心逻辑只需关心自己的 `Function`；代价是生命周期藏在 `Flux` 的惰性里，per-call 状态必须靠 `Flux.defer` 或 `RuntimeContext` 显式管理。
- **控制流走事件而非返回值**：`RequestStopEvent` 让中间件无需持有 agent 的循环句柄就能叫停，且叫停前会先持久化推理消息；代价是可以叫停却不能改写决策，`on_check_permission` 这类 Python 版钩子在 Java 侧没有对等物（权限走 [工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md) 的决策链）。
- **plan mode 不复用 `PermissionMode.EXPLORE`**：`PlanModeMiddleware` 的类注释说明了原因——权限模式在 `PermissionEngine` 构造时就被**不可变快照**了，运行时切不了，而 plan mode 必须能动态进出。所以它自己在 `onActing` 上做闸门，并维护一份 `ALWAYS_ALLOWED` 白名单（`plan_enter` / `plan_write` / `plan_exit` / `todo_write` / `agent_spawn` / `agent_send` / `agent_list` / `task_output` / `task_list`）——**是白名单放行，不是一刀切全禁**。

## Not Verified

1. **v2.1.0-beta 线的 middleware 变化**：`v2.1.0-beta2`（2026-12-07）是 beta，未纳入本文基线；其是否新增 hook 或改变 `order()` 语义本轮未核。
2. **内置 18 个是否在某版本覆写过 `order()`**：`v2.0.5` 与 `v2.0.4` 两个 tag 各 20 个文件里**都是 0 个覆写**；更早的 tag 未逐个回溯。
3. **`onModelCall` 文本回写的边界**：`MiddlewareBase` 的 javadoc 已经承诺「对 `TextBlockDeltaEvent` 的变换会反映进最终回复，包括 native structured-output 解析」；但 `nativeResponseFormat` 与 `soTool`（按调用注入的 `generate_response` 工具）两条路径下「何时算最终文本」的完整时序仍未逐例验证。
4. **控制流的并发面**：多个中间件同时发 `RequestStopEvent` 时只取第一个（`compareAndSet(null, rs)`），哪个先到取决于订阅顺序，未做实测。

## Links

- [AgentScope Java 枢纽](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)
- [Tool](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md) / [Execution](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md) / [Observability](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md)
- [服务](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md)：`ToolConfirmationMiddleware` 在托管侧的持久票据与跨副本续接
- [团队](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Team.md) / [训练](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Training.md)：两处**不在**中间件面上的横切能力——一个挂 `TeamsMiddleware` 但靠静态表桥接，一个直接走 legacy hook（`AgentBase.addSystemHook`）
- [AgentScope Python 版中间件](/docs/CS/AI/LLM/Agent/Product/AgentScope/Middleware.md)

## References

- [AgentScope Java v2.0.5 — core/middleware/MiddlewareBase.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-core/src/main/java/io/agentscope/core/middleware/MiddlewareBase.java)
- [AgentScope Java v2.0.5 — core/middleware/MiddlewareChain.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-core/src/main/java/io/agentscope/core/middleware/MiddlewareChain.java)
- [AgentScope Java v2.0.5 — core/ReActAgent.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-core/src/main/java/io/agentscope/core/ReActAgent.java)
- [AgentScope Java v2.0.5 — harness/agent/middleware/](https://github.com/agentscope-ai/agentscope-java/tree/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/middleware)
