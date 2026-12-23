## Introduction

本文是 AgentScopeJava 子树的「源码级实现原理」，逐行核对本地 `v2.0.4` 源码树（git tag `v2.0.4`，commit `0b6743b26`）。功能语义、API 与默认值已经在 [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)、[消息分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)、[工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)、[上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md) 与 [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md) 落地；本文只讲底层「怎么实现」——状态机、无状态化机制、事件流源头、消息聚合、工具并行保序、权限决策链、中间件组合、结构化输出、模型 SPI、Harness 装配与状态持久化。

文中代码块都是从 `v2.0.4` 源码原样摘取的片段：缩进归零，省略处显式标注，不把非连续代码拼成一段伪装成完整方法。**不标行号**，定位一律用「类名 + 方法名」——换版本重排后行号必然失效，方法名不会。

范围边界：本文不重述分册里的功能表格与 API 示例，只在对应段末尾点出「功能语义见 ×× 分册」。

## The Loop

### Loop At A Glance

先把一次 `call` 的骨架立起来，后面几节都是往里填细节：循环体在 `CallExecution` 里，`reasoning` 与 `acting` 各出现一次就是一轮，退出只有四条互斥的路。

<div style="text-align: center;">

![ReAct 主循环总览](./img/react-loop-overview.svg)

</div>

<p style="text-align: center;">
图 1. ReAct 主循环总览：左边是一次性拿到的作用域，中间是"推理 → 判断 → 工具 → 回灌 → 下一轮"的闭环，右边四条互斥收尾各自带一个 GenerateReason。
</p>

一轮迭代里有四处"读写"，位置比顺序更重要——写错地方就会变成跨会话污染或者丢结果：

| 步 | 读什么 | 写什么 | 谁包着它 |
| :--- | :--- | :--- | :--- |
| `reasoning(iter)` | `state.context` 里的历史 + 本轮输入 | `ReasoningContext`（流式累积），结束时 `buildFinalMessage()` | `onReasoning` 中间件链 |
| 判断 | 本轮 assistant 是否带 toolCalls、正文是否空白 | 不写 | 无 |
| `acting(iter)` | `extractPendingToolCalls` 从 context 里挑待执行的调用 | 每个结果一条 `ToolResultMsg` | `onActing` 中间件链 |
| 回灌 | 上一步的结果 | `state.contextMutable().add(...)`，然后 `iter + 1` | 无 |

两个容易搞混的点先说清：**上限检查在 `reasoning` 第一行**，不是在循环外（所以"超限"是推理入口的一条分支）；**循环判据是"还有没有未兑现的 toolUseId"**，不是某个布尔标志——这也是 `resumeAgent()` 能跳过 reasoning 直接 `acting(0)` 的原因。

### ReAct Loop State Machine


<div style="text-align: center;">

![ReAct 循环 · 一轮迭代](./img/react-loop-iterations.svg)

</div>


图 2. ReAct 循环 · 一轮迭代：主干五步全在 `CallExecution` 这个非静态内部类里跑，外层 `ReActAgent` 只提供 `toolkit` / `model` / `middlewares` 这些不可变配置。右侧七条出口不是异常处理的补丁，而是**一等的终止语义**：它们各自把 `GenerateReason` 写进 `AgentResultEvent`，调用方从结果里就能分辨「模型答完了」与「工具挂起了」。两个易忽略处：`resumeAgent()` 不走 reasoning，直接 `acting(0)` 补上次欠下的工具结果；循环回边不读布尔标志，只看 context 里是否还有 pending 的 `toolUseIds`。

`ReActAgent` 是 `AgentBase` 的子类，但真正的循环体不在顶层方法里，而在**非静态内部类 `CallExecution`**——类注释直接写明它「hosts the entire ReAct reasoning loop」，做成非静态内部类是为了让循环直接读外层 agent 的配置（`model` / `toolkit` / `middlewares`）与生命周期方法，实例由 `activateSlotForContext(RuntimeContext)` 按调用创建：

```java
/**
 * Per-call execution scope: holds the active {@code (userId, sessionId)} slot's mutable
 * {@link AgentState} + {@link PermissionEngine} + slot key, and hosts the entire ReAct
 * reasoning loop. Non-static inner class so the loop references the enclosing agent's
 * immutable config ({@code model}, {@code toolkit}, {@code middlewares}, …) and lifecycle
 * helpers directly. Built per-call by {@link #activateSlotForContext(RuntimeContext)}.
 */
final class CallExecution {
    // 省略若干常量与其余字段
    InterruptControl interruption = new InterruptControl();
    AgentState state;
    PermissionEngine permissionEngine;
    String slotKey;

    /** Store version observed when this call loaded state. Used for CAS on save. */
    long loadedVersion;

    /** Context size at load time; used by {@link ConflictPolicy#APPEND_MERGE}. */
    int loadedContextSize;
```

一份 per-call 状态里同时放 `state`、`permissionEngine`、`loadedVersion`、`loadedContextSize`，已经把「怎么恢复、怎么保存、冲突怎么判」都钉在调用作用域上了——这是后面 `Stateless Execution Engine` 与 `State Persistence` 两节的地基。

一轮迭代的阶段顺序（`CallExecution` 内，方法名即入口）：

1. **推理** `reasoning(iter, ignoreMaxIters)`：用 `MiddlewareChain.build(... onReasoning ...)` 包住 `reasoningStream`，模型流逐 chunk 累积到 `ReasoningContext`，结束时 `buildFinalMessage()` 产出这一轮的 assistant 消息。
2. **推理消息回灌**：`state.contextMutable().add(eventMsg)`。
3. **工具** `acting(iter)`：`MessageUtils.extractPendingToolCalls(...)` 取待执行工具 → `actingStream` → `executeToolCalls` → `dispatchToolCalls` → `activeToolkit.callTools(...)`。
4. **工具结果回灌**：把每个结果写成 `ToolResultMsg` 再 `state.contextMutable().add(resultMsg)`。
5. **下一轮**：`return executeIteration(iter + 1)`。

上限检查就压在 `reasoning` 的第一行，所以「迭代超限」不是循环外的看门狗，而是推理入口的一条分支：

```java
private Mono<Msg> reasoning(int iter, boolean ignoreMaxIters) {
    // Check maxIters unless ignoreMaxIters is set
    if (!ignoreMaxIters && iter >= maxIters) {
        return summarizing();
    }

    ReasoningContext context = new ReasoningContext(getName());
```

**终止条件**（都在 `ReActAgent`）：

- 上限命中：`iter >= maxIters` → `summarizing()`；它给未完成的 pending tool 补 error 结果、发 `ExceedMaxItersEvent("", maxIters, maxIters)`，再单独调一次 summary 模型。
- 自然终止：`isFinished(Msg)` = 无 tool calls 且存在非空白 `TextBlock`，命中后以 `Mono.justOrEmpty(eventMsg)` 收尾。
- 其它提前返回：HITL 的 `isStopRequested()`、中间件 `RequestStopEvent`、工具挂起 `buildSuspendedMsg`、`returnDirect`、`PERMISSION_ASKING`、全部工具被拒 `emitAllToolsDeniedThroughMiddleware`。
- 空回复不会静默结束：注入 `buildEmptyResponseReminder()` 后回灌再循环。

「无工具调用且有正文」这条判定值得看源码，因为它是「模型答完了」的唯一判据，空串会被挡在外面：

```java
private boolean isFinished(Msg msg) {
    if (msg == null) {
        return true;
    }

    if (MessageUtils.hasToolCalls(msg)) {
        return false;
    }

    return msg.getContentBlocks(TextBlock.class).stream()
            .anyMatch(
                    textBlock ->
                            textBlock.getText() != null && !textBlock.getText().isBlank());
}
```

**迭代上限默认值**——一个易错点：`ReActAgent.Builder.maxIters` 的默认值是 **10**（`Builder` 里的字段声明 `int maxIters = 10;`）；框架另有一个 `ReactConfig.DEFAULT_MAX_ITERS = 20`，但它只被 `ReactConfig.defaults()` / `fromJson` 使用，而 `reactConfig` 字段建好之后只经 `getReactConfig()` 暴露给外部读取，循环读的是 `maxIters` 字段本身。**走 Builder 的默认上限是 10，不是 20**。功能语义见 [智能体分册 Builder 参数](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)。

### Stateless Execution Engine

「完全无状态」靠两点：per-call 可变状态放进 `CallExecution` 实例，Reactor Context 只存该实例的引用，不存可变状态本身。

- 写入用 `AgentBase` 的 `CALL_SCOPE_KEY`（`public static final String`，值 `io.agentscope.core.agent.AgentBase.callScope`）：`body.contextWrite(c -> c.put(CALL_SCOPE_KEY, scope))`。
- 读取用 `Mono.deferContextual(cv -> ...)` 从 Context 里取回 scope，再取其中的 `state` / `permissionEngine`；`RUNTIME_CONTEXT_KEY`、`EVENT_SINK_KEY` 同层。
- **并发保证**：实例级 `ConcurrentHashMap<String, AgentState> stateCache` 与 `slotVersions` 缓存状态与版本；`AgentBase.serializeOnKey` 让同 slot 的调用 FIFO 串行、异 slot 并发。类注释的原话是 "Calls sharing a (userId, sessionId) slot are serialized; distinct slots can execute concurrently"，`CALL_SCOPE_KEY` 的注释则说 "so concurrent calls on one instance never share mutable per-call state"。
- `toolkit` 共享且 "never copied and never mutated per call"——工具注册是构造期行为，运行期只读。

串行化的实现是「用一张 map 记每个 key 的队尾」，值得贴出来，因为它解释了「取消中间那个调用为什么不会让后来的插队」：

```java
private <T> Mono<T> serializeOnKey(Object key, Mono<T> action) {
    return Mono.defer(
            () -> {
                Sinks.Empty<Void> release = Sinks.empty();
                @SuppressWarnings("unchecked")
                Mono<Void>[] previous = new Mono[1];
                Mono<Void> tail =
                        callGates.compute(
                                key,
                                (k, existing) -> {
                                    previous[0] = existing == null ? Mono.empty() : existing;
                                    // A cancelled middle entry must continue waiting for its
                                    // predecessor. Otherwise
                                    // A -> B(cancelled) -> C could admit C while A still owns
                                    // the session state.
                                    return previous[0].then(release.asMono()).cache();
                                });
                tail.subscribe(
                        ignored -> {},
                        ignored -> callGates.remove(key, tail),
                        () -> callGates.remove(key, tail));
                return previous[0].then(action).doFinally(signal -> release.tryEmitEmpty());
            });
}
```


<div style="text-align: center;">

![无状态执行 · per-call 作用域与 slot 串行](./img/call-scope-slots.svg)

</div>


图 3. 无状态执行 · per-call 作用域与 slot 串行：把「无状态」拆成两个可检验的性质——左列是**per-call 可变状态不外泄**，右列是**同槽不交叉**。左列的四层包装说明作用域是订阅出来的：没有订阅就没有 `CallExecution`，于是「惰性执行」「冷流多订阅」「实例复用」三者并不矛盾。右列提醒一个部署级边界：slot 串行只保证同 `(userId, sessionId)` 的调用不交错，不保证多副本之间的顺序——跨副本排序是 session log 的 CAS 与 `ConflictPolicy` 的职责。

## Entry And Control

### call And streamEvents Are One Core

- 共同私有方法 `buildAgentStream(List<Msg>, RuntimeContext, Function<List<Msg>, Mono<Msg>>)`，方法注释写明 "Single implementation shared by both `call()` (via `callInternal`) and `streamEvents()`"。
- `call()` 收敛成 `Mono<Msg>`：`callInternal` 过滤 `AgentResultEvent` 后取最后一条；`streamEvents()` 直接订阅同一 `Flux<AgentEvent>`。过滤器本身就是全部差异：

```java
@Override
protected Mono<Msg> callInternal(
        List<Msg> msgs, RuntimeContext context, Function<List<Msg>, Mono<Msg>> doCallFn) {
    return buildAgentStream(msgs, context, doCallFn)
            .filter(e -> e instanceof AgentResultEvent)
            .cast(AgentResultEvent.class)
            .map(AgentResultEvent::getResult)
            .takeLast(1)
            .next();
}
```

- **`observe()` 不是执行核**：`doObserve` 仅把消息追加进 `getAgentState().contextMutable()`，不触发 ReAct 循环、不产生事件、不走 `buildAgentStream`。
- **订阅惰性**：`Flux.create` 的 sink lambda 只在订阅时运行；`runLifecycle = Mono.using(this::acquireExecution, ..., this::releaseExecution)`；`doCall` 用 `Mono.deferContextual`；`MiddlewareChain.build` 只组装 `Function`，`.apply(...)` 在装配期执行，但 `core` 仍是惰性 `Flux.create`。**订阅前什么都不执行。**

### Execution Control: AgentRun

- 单次执行句柄 `AgentRun<T>`，类注释是 "A single-use, lazy execution handle"；创建入口 `prepareRun` / `prepareCall` → `AgentRun.create(agentId, source)`。
- 状态机是公开枚举，`isTerminal()` 把「结束」定义为三值而非五值：

```java
/** Execution state. QUEUED includes setup before admission to the core lifecycle. */
public enum Status {
    CREATED,
    QUEUED,
    RUNNING,
    COMPLETED,
    FAILED,
    CANCELLED;

    /** Whether no further execution can start through this handle. */
    public boolean isTerminal() {
        return this == COMPLETED || this == FAILED || this == CANCELLED;
    }
}
```

- 单订阅保护用 CAS，第二次订阅直接报错；排队也可能在订阅时就被取消：

```java
private Flux<T> subscribeOnce() {
    if (!subscribed.compareAndSet(false, true)) {
        return Flux.error(new IllegalStateException("AgentRun permits one subscription"));
    }
    if (!control.queue()) {
        return Flux.error(new CancellationException("Agent run cancelled before subscription"));
    }
```

- `runId` 在字段初始化时生成（`UUID.randomUUID().toString()`），底层 `RunControl` 持有 `InterruptControl`、`Sinks.Empty<Void> cancellation` 与 `queue / start / cancel / interrupt / finish` 状态机。
- **取消传播**：`RunControl.cancel()` → `cancellation.tryEmitEmpty()`；`guard()` 用 `takeUntilOther(cancellation.asMono())` 截断上游并抛 `CancellationException`；`buildAgentStream` 的 `sink.onCancel(lifecycleDisposable)` 与工具流的 `sink.onCancel(toolCallsDisposable)` 把取消一路传到 model `Flux` / 工具 `Mono`。
- **协作中断**：`interrupt(Msg)` → `control.interrupt(USER, msg)`，未启动时退化为 `cancel()`；`InterruptControl.trigger` 置 `AtomicBoolean flag`，该实例在 `beforeAgentExecution` 挂到 `scope.interruption`，由 `checkInterrupted()` 在 reasoning 开始、streaming 每个 chunk、进 acting 前检查，抛 `InterruptedException` → `handleInterrupt` 补 error tool_result 并存盘。功能语义见 [智能体分册执行控制](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)。

## The Data Path

### Event Stream Source

- 真正 emit 事件的是 **`FluxSink`**，不是 `Sinks.Many`：`buildAgentStream` 用 `Flux.create` 拿 `FluxSink<AgentEvent>`，溢出策略是 `FluxSink.OverflowStrategy.BUFFER`：

```java
Function<AgentInput, Flux<AgentEvent>> core =
        input ->
                Flux.<AgentEvent>create(
                        sink -> {
                            sink.next(new AgentStartEvent(null, replyId, getName()));
                            // 省略：把 EVENT_SINK_KEY / RUNTIME_CONTEXT_KEY 写进 Context，
                            // 订阅 runLifecycle，完成时发 AgentResultEvent、doFinally 发 AgentEndEvent
                            sink.onCancel(lifecycleDisposable);
                        },
                        FluxSink.OverflowStrategy.BUFFER);
```

- 事件发布统一走 `CallExecution.publishEvent`：绑定了 sink 就写 sink，否则走外部 emitter（子 Agent 场景）——所以同一个事件类型有两条出口，但只有一个入口：

```java
private void publishEvent(AgentEvent event) {
    FluxSink<AgentEvent> sink = eventSink;
    if (sink != null) {
        sink.next(event);
    } else if (externalEventEmitter != null) {
        externalEventEmitter.emit(event);
    }
}
```

- `AgentEventEmitter` 是给工具侧的函数式接口，实现就是 `sink::next`；其注释写明 "the underlying FluxSink.next is thread-safe"，这是工具能并发发事件的前提。这些 `AgentEvent` 既是 `call` 的消费源，也是可观测性的接入点——它们如何被追踪为 OpenTelemetry span、被 legacy hook 导出为 JSONL，见 [可观测性分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md)。
- **背压与多订阅者**：`BUFFER` = 无界缓冲，不丢事件、不向下游传导背压。`Flux.create` 是冷流、非多播，每次订阅独立 sink（源码注释 "each subscription gets its own event sink and lifecycle execution"）；`AgentStartEvent` / `AgentEndEvent` / `AgentResultEvent` 都写进订阅专属 sink。事件类型枚举 `AgentEventType` 共 **31** 值，功能语义见 [消息分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)。

### Message Aggregation

两层，别混：

1. **增量块 → 单条 reasoning `Msg`**：`ReasoningContext` 用三个累加器 `TextAccumulator` / `ThinkingAccumulator` / `ToolCallsAccumulator` 把 chunk 聚合成 `AssistantMessage`。拼装顺序是 thinking → text → tool calls，全空则返回 `null`（不是空消息）：

```java
public Msg buildFinalMessage() {
    List<ContentBlock> blocks = new ArrayList<>();

    // Add thinking content if present
    if (thinkingAcc.hasContent()) {
        blocks.add(thinkingAcc.buildAggregated());
    }

    // Add text content if present
    if (textAcc.hasContent()) {
        blocks.add(textAcc.buildAggregated());
    }

    // Add all tool calls
    List<ToolUseBlock> toolCalls = toolCallsAcc.buildAllToolCalls();
    blocks.addAll(toolCalls);

    // If no content at all, return null
    if (blocks.isEmpty()) {
        return null;
    }
```

`ToolCallsAccumulator` 按 tool-call key 分桶累加 `args` 与 `rawContent`——流式下同一个调用的参数是分片到达的。

2. **call 的最终 `Msg`**：从 `AgentResultEvent.getResult` 取（即 `callInternal` 里的过滤），不是把 delta 事件重拼；该事件在 lifecycle 完成时发出，紧接 `doFinally` 发 `AgentEndEvent`。
3. `ContentBlock` 是 **sealed class**（注意：不是抽象类，`sealed` 已限制继承），`permits` 9 个 final 子类，Jackson 按 `type` 字段多态序列化：

```java
public sealed class ContentBlock implements State
        permits TextBlock,
                ImageBlock,
                AudioBlock,
                VideoBlock,
                ThinkingBlock,
                ToolUseBlock,
                ToolResultBlock,
                HintBlock,
                DataBlock {}
```

## Tools And Permission

### Tool Execution Chain


<div style="text-align: center;">

![工具批量执行](./img/tool-batch-concurrency.svg)

</div>


图 4. 工具批量执行：分区的动机不是「更快」，而是「快且可预期」——连续安全工具进 `mergeSequential`（并发但保序），不安全工具独占串行槽，外层 `Flux.concat` 按 chunk 顺序串起，再配合按 index 配对，最终「结果顺序 = 请求顺序」。下排四层基础设施是 **per-tool** 的，批量层只叠加并发控制，所以超时 / 重试 / 优雅关闭对每个工具独立生效，一个工具超时不会连坐整批。

- **注册** `Toolkit.registerTool(Object)`：对象是 `AgentTool` 直接注册；否则 `getDeclaredMethods()` + `isAnnotationPresent(Tool.class)` 反射扫描 → `ReflectiveFunctionTool`（`ToolBase` 子类）→ `toolRegistry.registerTool`；MCP 工具走独立路径。
- **schema 生成** `ToolSchemaGenerator.generateParameterSchema`：只收带 `@ToolParam` 的参数，类型 schema 交给 `JsonSchemaUtils.generateSchemaFromType`。
- **并行还是串行**由 `ToolkitConfig.Builder.parallel`（默认 **true**）决定；分区逻辑本身就是「连续 safe 段攒成一批」：

```java
// Parallel mode with concurrency-safe partitioning: contiguous runs of safe tools execute
// concurrently (output order preserved via mergeSequential); unsafe tools (or unknown
// legacy AgentTools we cannot inspect) form their own serial slots so two invocations
// that share state never overlap.
List<Flux<ToolResultBlock>> chunks = new ArrayList<>();
List<Mono<ToolResultBlock>> safeBatch = new ArrayList<>();
for (ToolUseBlock toolCall : toolCalls) {
    Mono<ToolResultBlock> mono = executeWithInfrastructure(...);
    if (isConcurrencySafe(toolCall, requestConfig)) {
        safeBatch.add(mono);
    } else {
        if (!safeBatch.isEmpty()) {
            chunks.add(Flux.mergeSequential(safeBatch));
            safeBatch = new ArrayList<>();
        }
        chunks.add(mono.flux());
    }
}
if (!safeBatch.isEmpty()) {
    chunks.add(Flux.mergeSequential(safeBatch));
}
return Flux.concat(chunks).collectList();
```

- **结果顺序保证**：`mergeSequential` 保序 + `collectList`；`ReActAgent.dispatchToolCalls` 把结果按 index 与 tool id 配对，再按**原 `toolCalls` 顺序** `concatMap` 重组。
- **单工具异常**用 `onErrorResume` → `ToolResultBlock.error`，不中断整批。功能语义见 [工具分册 MCP 与工具组](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)。

### Permission Decision Chain


<div style="text-align: center;">

![权限六闸门](./img/permission-six-gates.svg)

</div>


图 5. 权限六闸门：这是条**短路链**，读懂三件事就够。① 第 3 步「工具自带检查」的位置决定了 BYPASS 不是后门——工具显式返回 `DENY` / `ASK` 时根本走不到第 5 步；② 第 6 步默认是 `ASK`，`DONT_ASK` 只是把它翻成 `DENY`，不是另一套独立策略；③ 出厂默认（`isTrivial()` 为 true）压根不启用引擎，等于只有第 3 步在跑，这也解释了「开箱即用时规则与五模式为何不生效」。右侧三个终态里只有 `ALLOW` 会真正进工具执行，另外两个都落成 context 里的一条结果。

- `PermissionBehavior` 4 值：`ALLOW` / `DENY` / `ASK` / **`PASSTHROUGH`**（工具把决策踢回引擎做规则匹配）；`PermissionMode` 5 值 `DEFAULT/ACCEPT_EDITS/EXPLORE/BYPASS/DONT_ASK`，默认 `DEFAULT`。
- **六步决策**（`PermissionEngine.checkPermission`）的源码形状就是「两段方法 + 一个回调」：前两步是纯规则短路，第三步把控制权交给工具，只有工具返回 `PASSTHROUGH`（或什么都不返回）才继续走第 4-6 步：

```java
public Mono<PermissionDecision> checkPermission(ToolBase tool, Map<String, Object> toolInput) {
    Objects.requireNonNull(tool, "tool must not be null");
    Map<String, Object> input = toolInput == null ? Map.of() : toolInput;

    // 1. Deny rules (highest priority)
    PermissionDecision denyDecision = checkDenyRules(tool, input);
    if (denyDecision != null) {
        return Mono.just(denyDecision);
    }

    // 2. Ask rules
    PermissionDecision askDecision = checkAskRules(tool, input);
    if (askDecision != null) {
        return Mono.just(askDecision.withSuggestedRules(tool.generateSuggestions(input)));
    }

    // 3. Tool-specific check (bypass-immune)
    return toolCheckPermissions(tool, input)
            .flatMap(
                    toolDecision -> {
                        if (toolDecision.getBehavior() == PermissionBehavior.DENY) {
                            return Mono.just(toolDecision);
                        }
                        ...
                        return continueAfterToolCheck(tool, input);
                    })
            .switchIfEmpty(Mono.defer(() -> continueAfterToolCheck(tool, input)));
}
```

后三步在 `continueAfterToolCheck` 里，BYPASS 只是 `allow 规则` 之后的兜底：

```java
private Mono<PermissionDecision> continueAfterToolCheck(
        ToolBase tool, Map<String, Object> input) {
    // 4. Allow rules
    PermissionDecision allowDecision = checkAllowRules(tool, input);
    if (allowDecision != null) {
        return Mono.just(allowDecision);
    }

    // 5. BYPASS fallback
    if (context.getMode() == PermissionMode.BYPASS) {
        return Mono.just(
                PermissionDecision.builder()
                        .behavior(PermissionBehavior.ALLOW)
                        .message("Permission granted for " + tool.getName() + " (bypass mode)")
                        .decisionReason("Bypass mode allows all operations")
                        .build());
    }

    // 6. Default (ASK, or DENY under DONT_ASK)
    ...
}
```

- **bypass-immune 的真相**：工具 `checkPermissions` 在第 3 步先于 BYPASS 兜底执行；工具返回 `DENY`，或返回 decisionReason 含 `"safety"` 的 `ASK`，都直接 `return`，根本进不到 `continueAfterToolCheck` 的 BYPASS 分支。`ToolBase` 默认 `checkPermissions` 返回 `passthrough`，所以**只有工具未 override（或返回 `PASSTHROUGH`）时 BYPASS 才生效**。
- **危险路径** `ToolBase.isDangerousPath`（大小写不敏感匹配 + `toRealPath()` 解符号链接再查）；常量 `ToolDangerousPathConstants`：`DEFAULT_DANGEROUS_FILES` 22 项（`.gitconfig` / `.bashrc` / `.env*` / `.ssh/config` 等）、`DEFAULT_DANGEROUS_DIRECTORIES` 4 项（`.git/.vscode/.idea/.ssh`）、`DANGEROUS_COMMANDS` 11 项（`rm -rf` / `chmod 777` 等）。
- **规则 DSL**：无统一 parser。`PermissionRule` 是 record（tool_name / rule_content / behavior / source）；`ruleContent` 的语义由 `tool.matchRule(content, input)` 解释，`ToolBase` 默认实现是 `return ruleContent == null`（即只有工具名级规则命中）。功能语义见 [工具分册权限](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)。

## Middleware

### Middleware Composition


<div style="text-align: center;">

![中间件组合](./img/middleware-onion.svg)

</div>


图 6. 中间件组合：4 个洋葱钩子加 1 个转换钩子，`order()` 默认 1、大者在外、同级稳定；`call()` 与 `streamEvents()` 共用 `onAgent` 链且只包一次。这节的源码级完整展开——链构造、四个钩子的全部调用点、`RequestStopEvent` 控制通道、per-call 状态的订阅纪律、内置 18 个实现的真实层序——已独立成册，见 [Middleware 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Middleware.md)。

本节只留执行内核视角的两条。**链是从后往前折出来的**，第一个中间件成最外层：

```java
Function<I, Flux<AgentEvent>> chain = core;
for (int i = middlewares.size() - 1; i >= 0; i--) {
    MiddlewareBase mw = middlewares.get(i);
    Function<I, Flux<AgentEvent>> next = chain;
    chain = input -> method.apply(mw, agent, ctx, input, next);
}
return chain;
```

**after 的严格逆序来自 Reactor 终止信号由内向外传播**，不是框架维护了一个 after 栈——写中间件时别假设存在对称的收尾调用。功能语义见 [工具分册中间件](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)。

## Model Layer

### Structured Output

- 分发 `doStructuredCall(msgs, targetClass, schemaDesc)`：`JsonSchemaUtils.generateSchemaFromClass` / `generateSchemaFromJsonNode` 生成 schema，再判 `Model.supportsNativeStructuredOutput()`。
- **native 路径**：`ResponseFormat.jsonSchema(...)` 直传，模型返回 JSON 后 `wrapNativeStructuredResult` 用 `fromJson(text, Object.class)` 写入 metadata `_structured_output`。**解析失败只 `log.warn` 原样返回，不抛错、不重试**。
- **fallback 路径**：注入 `generate_response` 合成工具，`ToolValidator.validateInput` 校验 schema；校验失败作为错误 `ToolResultBlock` 回灌，下一轮 reasoning 自然看到错误 → 由 ReAct 循环再试（不是独立的重试组件）。
- **最终类型转换** `Msg.getStructuredData(Class<T>)` 走 Jackson `convertValue`；没有「结构化输出专用重试次数」这类配置，`StructuredOutputReminder` 枚举在源码中无使用点（changelog 标 "No longer needed"）。功能语义见 [智能体分册结构化输出](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)。

### Model Failover And SPI

本节只讲执行循环侧的失败转移：重试怎么触发、什么时候必须放弃、fallback 在哪一刻切换。模型对象本身怎么被 `ModelRegistry` 造出来、四个能力位如何改变请求形状、`HttpTransport` 的五个超时默认值（含「`backoffMultiplier` 实际不生效」这条校准），见 [模型分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Model.md)，本篇不重复。

- **配置**：`ModelConfig(DEFAULT_MAX_RETRIES = 3)`；`ExecutionConfig.MODEL_DEFAULTS` 为 `timeout 5min` / `maxAttempts 3` / `initialBackoff 2s` / `maxBackoff 30s` / `backoffMultiplier 2.0`，`RETRYABLE_ERRORS` 判 429 / 5xx / `TimeoutException` / `IOException`；`TOOL_DEFAULTS` 是 `maxAttempts(1)`，即工具默认不重试。
- **retry**：`ModelUtils.applyTimeoutAndRetry` 用 Reactor `Retry.backoff(maxAttempts-1, initialBackoff).maxBackoff(...).jitter(0.5).filter(retryOn)` + `retryWhen`；工具侧 `ToolExecutor.applyRetry` 同构。
- **fallback**：`modelForCall()` 返回一个匿名 `Model` 包装，用 `Flux.defer` 把「同步建连失败」也变成流上的错误信号，再用 `switchOnFirst` 在**第一个错误信号**上整体切换：

```java
AtomicReference<Model> activeModel = new AtomicReference<>(model);
return new Model() {
    @Override
    public Flux<ChatResponse> stream(
            List<Msg> messages, List<ToolSchema> tools, GenerateOptions options) {
        // Route synchronous model setup failures through the same first-signal fallback.
        Flux<ChatResponse> primaryFlux =
                Flux.defer(() -> model.stream(messages, tools, options));
        return primaryFlux.switchOnFirst(
                (signal, flux) -> {
                    if (signal.isOnError()) {
                        Throwable error = signal.getThrowable();
                        activeModel.set(fallbackModel);
                        ...
                        notifyFailover(failoverListener, model, error);
                        return fallbackModel.stream(messages, tools, options);
                    }
                    return flux;
                });
    }
```

- 代理对象把 `getModelName()` / `supportsNativeStructuredOutput()` / `getContextWindowSize()` 转发给 `activeModel.get()`——**切换后这些能力查询的结果会跟着变**。无 `fallbackModel` 时原样返回主模型；`FailoverListener` 抛的异常被就地吞掉只记日志。
- **Formatter 不聚合 chunk**：`Formatter` 接口只有 `format` / `parseResponse` / `applyOptions` / `applyTools` / `applyToolChoice`；流式 chunk 聚合在 `agent/accumulator` 包（见上文 Message Aggregation）。
- **SPI**：`ModelRegistry` + `ModelProvider` 接口 + `META-INF/services/io.agentscope.core.model.spi.ModelProvider`（每个扩展模块一个文件：dashscope / anthropic / gemini / ollama / openai，其中 openai 模块含 DeepSeek / Kimi / GLM / MiniMax），`ServiceLoader.load(ModelProvider.class)` 自动发现。
- **解析链**：`model("dashscope:qwen-plus")` 把**完整** modelId 交给 Provider 的 `supports(modelId)` 正则匹配，`create` 时再自己 `substring(PREFIX.length())` 剥前缀；`ModelRegistry` 本身**不按冒号 split**。功能语义见 [智能体分册模型容错](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)。

## Assembly And Persistence

### Harness Composition

- `HarnessAgent implements Agent, AutoCloseable`，**组合**非继承 `ReActAgent`：内部持 `private final ReActAgent delegate`；builder 内持 `ReActAgent.Builder inner`，`build()` 末尾 `inner.build()` → `new HarnessAgent(delegate, ...)`。
- `build()` 各阶段注入（顺序即执行顺序，具体类名与开关见 [HarnessAgent 分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/HarnessAgent.md)）：

| 阶段 | 注入内容 |
| :--- | :--- |
| 校验 | 三种 filesystem spec 互斥校验、`resolveDefaultWorkspace`、`resolvedAgentId` |
| DistributedStore 自动接线 | `stateStore` / `baseStore` / `snapshotSpec` / `executionGuard` / `messageBus` / `asyncToolRegistry` |
| 默认 stateStore | `new JsonFileAgentStateStore(defaultStateDir(resolvedAgentId))` → `inner.stateStore(...)` |
| Sandbox 集成 | `SessionSandboxStateStore` / `SandboxManager` / `SandboxLifecycleMiddleware`；`filesystem` 换 `SandboxBackedFilesystem` |
| WorkspaceManager | `workspaceFactoryFn`（`BakedContextFilesystem` + `NamespaceFactory`） |
| MessageBus 默认 | `WorkspaceMessageBus(filesystem, ".agentscope/bus")` |
| Middlewares | sandbox / `MemoryFlushMiddleware` / `InboxMiddleware` / `DynamicSubagentsMiddleware` / `SubagentsMiddleware` / `AsyncToolMiddleware` |
| Toolkit（memory/fs/shell 工具） | `MemorySearchTool` 等注册 |
| Plan mode | 计划模式中间件 |
| workspace/tools.json | MCP 注册 + `ToolFilter.apply` 过滤 |
| Skills | `composeSkillRepositories(...)` + 可写仓库 + `skill_manage` 自学习 |
| 构建内层 | `inner.toolkit(agentToolkit); ReActAgent delegate = inner.build();` |

> Builder setter（`model` / `workspace` / `filesystem` / `memory` / `subagent` / `skillRepository`）只暂存配置，最终在 `build()` 注入内层——`toolkit(...)` 的注释直接写着 "Don't push to inner yet"。功能语义见 [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 与 [技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md)。

### State Persistence And Recovery

- **没有名为 `checkpoint` 的类或配置**。持久化触发点在每次调用成功后 `saveStateToSession`，失败走 `saveStateAfterCallFailure`；没有 `stateStore` 时它是空操作：

```java
private Mono<Void> saveStateToSession(CallExecution scope) {
    if (stateStore == null) {
        return Mono.empty();
    }
    SlotRef ref = SlotRef.parse(scope.slotKey);
    AgentState toSave = scope.state;
    return Mono.<Void>fromRunnable(
                    () -> {
                        long newVersion =
                                persistAgentStateCas(
                                        ref.userId,
                                        ref.sessionId,
                                        scope.slotKey,
                                        toSave,
                                        scope.loadedVersion,
                                        scope.loadedContextSize);
                        if (newVersion != AgentStateStore.UNVERSIONED) {
                            scope.loadedVersion = newVersion;
                        }
                    })
            .subscribeOn(Schedulers.boundedElastic());
```

注意 `loadedVersion` / `loadedContextSize` 两个字段的作用：它们让「保存」变成一次带前置版本与前置长度的 CAS，而不是覆盖写。

- `AgentState` 的字段就是全部持久化内容（Jackson 整对象 pretty JSON，`toJson` / `fromJsonString`）：

```java
public final class AgentState implements State {

    private final String sessionId;
    private final String userId;
    private String summary;
    private final List<Msg> context;
    private String replyId;
    private int curIter;
    private boolean shutdownInterrupted;
    private PermissionContextState permissionContext;
    private final ToolContextState toolContext;
    private final TaskContextState tasksContext;
    private final PlanModeContextState planModeContext;
```

- **恢复**：`loadOrCreateAgentStateForSlot` → `stateStore.getVersioned` → 缺失则 `LegacyStateLoader`（一次性兼容，不直接迁移原数据；后续保存自动用新格式）。`JsonFileAgentStateStore` 默认根 `~/.agentscope/state`，路径由 `(userId, sessionId)` 经 `safeSegment + normalizeUser`（`null` 映射 `__anon__`）算出。
- **冲突策略** `ConflictPolicy` 三值 `OVERWRITE / FAIL / APPEND_MERGE`，由 `persistAgentStateCas` 按策略处理。
- **跨副本**：Redis / JDBC / Mongo / PG / COS / OSS 各实现 `BaseStore`，版本 CAS 用 Lua 或读 `.version` 比较（`RedisStateVersionSupport` / `OssBaseStore`）；service 侧 `SessionEventLog` 用 seq 唯一约束 + `MAX_SEQ_RETRIES = 16` 冲突重试。
- ⚠️ **源码校准**：官方文档站描述的 `commits` / `blobs` / `exports` / `inbox` 四目录 Session Log，以及 `WorkspaceSessionLogStore` / `JournalSessionLog` / `AtomicSessionStorage` / `SessionMigration` / `SessionLogExporter` / `SessionRecorder` / `SessionEventCodecRegistry` 等类名，在 v2.0.4 主源码（`core` / `harness` / `extensions` / `service`）中**未落地**——core 里甚至没有 `session/` 包。v2.0.4 真实持久化是上面的 `AgentStateStore`（`JsonFile` / Redis / JDBC / Mongo / PG / COS / OSS）与 harness 的 `TranscriptStore` / `SessionTranscriptWriter`（append-only JSONL）。[会话分册 Compat Session Tree 段](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md) 写的 `.log.jsonl` + `TranscriptStore` 才是源码事实；其附录的 `commits/blobs/exports/inbox` 来自文档站逻辑对象模型，应以本文与 Compat Session Tree 段为准。**注意别过度推论**：会话**事件流**本身是落地的，只是落在 `agentscope-service`（`SessionEventLog` + `DataSessionApiController`），与这批未落地的类名不是一回事，见 [会话分册 Session API 段](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md?id=session-api)。

## Defaults At A Glance

散在各节里的默认值收成一张表——排查"为什么转了三轮就停"「为什么工具没重试」时先查这里：

| 项目 | 默认值 | 出处 |
| :--- | :--- | :--- |
| ReAct 最大迭代 | **10** | `ReActAgent.Builder.maxIters`（`ReactConfig.DEFAULT_MAX_ITERS = 20` 不被循环读取） |
| 工具并行 | **true** | `ToolkitConfig.Builder.parallel` |
| 中间件顺序 | `order()` = 1，大者在外，同级稳定 | `MiddlewareBase` |
| 模型重试次数 | 3 | `ModelConfig.DEFAULT_MAX_RETRIES` |
| 模型调用超时 / 退避 | 5min / 3 次 / 初始 2s / 上限 30s / 倍数 2.0 | `ExecutionConfig.MODEL_DEFAULTS` |
| 工具重试 | **1 次，即不重试** | `ExecutionConfig.TOOL_DEFAULTS` |
| 权限默认模式 | `DEFAULT`；第 6 步兜底行为 `ASK` | `PermissionMode` |
| 默认 stateStore | `JsonFileAgentStateStore(defaultStateDir(agentId))` | `HarnessAgent.Builder.build()` |
| 默认 MessageBus | `WorkspaceMessageBus(filesystem, ".agentscope/bus")` | 同上 |

## Links

- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)
- [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)
- [消息分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)
- [工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)
- [上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md)
- [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)
- [协议分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Protocol.md)：`streamEvents` 的四种对外出口，AG-UI 直接消费同一份 `AgentEvent`
- [训练分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Training.md)：`PreCallEvent` / `PostCallEvent` 的另一个用法——在回合末尾复制一份执行、换模型重跑

## References

- [AgentScope Java 执行（Agent）](https://java.agentscope.io/v2/zh/docs/building-blocks/agent)
- [AgentScope Java 消息与事件](https://java.agentscope.io/v2/zh/docs/building-blocks/message-and-event)
- [AgentScope Java 中间件](https://java.agentscope.io/v2/zh/docs/building-blocks/middleware)
- [AgentScope Java 模型](https://java.agentscope.io/v2/zh/docs/building-blocks/model)
- [agentscope-java v2.0.4 — core/ReActAgent.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.4/agentscope-core/src/main/java/io/agentscope/core/ReActAgent.java)
- [agentscope-java v2.0.4 — core/permission/PermissionEngine.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.4/agentscope-core/src/main/java/io/agentscope/core/permission/PermissionEngine.java)
