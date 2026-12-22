## Introduction

AgentScope Java 把「Agent 与外部世界对话」这一个问题拆成了四个协议模块，统一放在 `agentscope-extensions-protocol` 父模块下：A2A（client 31 + server 23 个主源类）、AG-UI（55）、Chat Completions（12）、Agent Protocol（12），主源合计 133 类。它们是**同一台执行引擎的四个外壳**，不是四套实现：入站报文各自转成 `Msg` / `AgentEvent`，中间都走 `agent.streamEvents(...)`，出站各自再转回协议事件；差别全在边框上——谁监听端口、状态放哪、终态怎么表达、id 从哪来。

先记住四个判据，后面所有细节都挂在这四条上：

1. **A2A 是双向的**。它既有 server（导出自己）也有 client（`A2aAgent` 就是一个 `Agent`，可以像本地 agent 一样被别处调用），所以能拼出 agent 之间的调用链。
2. **AG-UI 是给前端看的**。它把内部事件流翻译成 UI 能渲染的 SSE，并且用一个「中断 → 前端处理 → resume」的回环把 HITL 做成协议的一部分。
3. **Chat Completions 最薄**。12 个类几乎全是 DTO 加两个转换器，目标只是让现成的 OpenAI 客户端能接进来，因此必须无状态。
4. **Agent Protocol 是自家的任务面**。REST + SSE，有落盘的任务记录与重放位点，也是四个模块里唯一自带自动装配的——不在 starters 目录里，`AutoConfiguration.imports` 就躺在模块自己的 resources 下。

一个容易踩的结构坑：前三个模块的包名都是 `io.agentscope.core.*`，看起来像 core 的一部分，实际 jar 在 `agentscope-extensions-protocol` 下。只有 Agent Protocol 老实用了 `io.agentscope.extensions.agentprotocol`。查依赖时别被包名骗了，这与 RAG 分册里 `io.agentscope.core.rag` 却在 extensions 是同一类陷阱。

![四种协议外壳](img/protocol-four-faces.svg)

## Where They Live

| 模块 | 主源 | 包 | 对外规范 | 谁真正监听端口 |
| :--- | :--- | :--- | :--- | :--- |
| `agentscope-extensions-a2a-client` | 31 | `io.agentscope.core.a2a.agent` | A2A（基于官方 `io.a2a` SDK） | 不监听，出站 |
| `agentscope-extensions-a2a-server` | 23 | `io.agentscope.core.a2a.server` | 同上，入站方向 | 不监听，只组装，端口交给宿主 Web |
| `agentscope-extensions-agui` | 55 | `io.agentscope.core.agui` | AG-UI Protocol | 不监听，controller 在 starter |
| `agentscope-extensions-chat-completions-web` | 12 | `io.agentscope.core.chat.completions` | OpenAI Chat Completions | 不监听，controller 在 starter |
| `agentscope-extensions-agent-protocol` | 12 | `io.agentscope.extensions.agentprotocol` | 自家 `/tasks` 面 | **自带** `@RestController` |

这张表的最后两列是本分册最该记住的结论：**协议模块只做转换与组装，不碰 servlet 容器**。唯一的例外是 Agent Protocol，它自己就是一套 Spring 组件，因此也没有 starter 可言。

## One Spine, Four Shells

四个外壳共用同一条主干，读源码时可以按这条线定位：

- 进：HTTP 报文 / WebSocket 帧 → 各自的反序列化模型（`RunAgentInput`、`Message`、`ChatCompletionsRequest`、`/tasks` 的 body）。
- 转：模型 → `List<Msg>`（AG-UI 用 `AguiMessageConverter`，Chat Completions 用 `ChatMessageConverter`，A2A 用 `MessageConvertUtil`），工具声明同步转成 `ToolSchema`。
- 跑：`agent.streamEvents(messages, options)` 或 `agent.stream(messages, options)`，回的是 `Flux<AgentEvent>`。
- 出：`AgentEvent` → 协议事件（AG-UI 走 17 个 converter，A2A 走 `ClientEventHandlerRouter` / `TaskUpdater`，Chat Completions 走 `ChatCompletionsStreamingAdapter`）。
- 终态：只有两类——正常完成（带 finish 原因）与错误。四家的差别只在错误怎么表达：AG-UI 是 `RUN_ERROR` 事件，A2A 是 task fail，Chat Completions 是 error chunk，Agent Protocol 是任务记录里的 error 字段。

贯穿四者的唯一「缝」是 `RuntimeContext`：userId 与 sessionId 都从协议字段映射进来，之后由执行层消费。谁在这条缝上做了手脚，谁就会在实际使用中出现会话串味——下面 AG-UI 与 A2A 两节的差异正出在这里。

## A2A: Both Directions

### Client Side

`A2aAgent extends AgentBase`，意味着远端 agent 一经包装就拥有本地 agent 的全部接口（`call` / `stream` / `interrupt` / hooks）。它自己维护一份本地 `InMemoryMemory` 当消息缓冲，每次调用把缓冲整体发出去：

```java
@Override
protected Mono<Msg> doCall(List<Msg> msgs) {
    if (msgs != null && !msgs.isEmpty()) {
        msgs.forEach(memory::addMessage);
    }
    return Mono.using(this::startCall, this::execute, this::endCall)
            .doOnNext(this.memory::addMessage);
}
```

`Mono.using` 的形状说明每次 call 都是一个完整生命周期：`startCall` 解析 AgentCard 并建 A2A `Client`，`execute` 发消息，`endCall` 收尾。

五个必须知道的事实：

- **每次调用都重新解析 AgentCard**。`startCall` 里第一件事就是 `agentCardResolver.getAgentCard(getName())`，拿不到直接抛 `IllegalStateException`，错误信息里带 agent 名与 resolver 类名。没有卡缓存、没有退路：卡一失效，整个 agent 立即不可用。两种 resolver 是 `FixedAgentCardResolver`（构造时给定）与 `WellKnownAgentCardResolver`（默认探 `/.well-known/agent-card.json`）。
- **流式与否是两方协商的结果**，一边不满足就走非流式：客户端配置允许流式 **且** AgentCard 的 `capabilities().streaming()` 为真。
- **非流式请求却没收到终态，会被当成失败**，而不是「空回复」；流式通道在终态前关闭同样判失败，两条错误信息分别是 `A2A reply ended without a final response` 与 `A2A stream completed before final response`。这类「静默截断」在跨网络调用里很常见，作者选择显式报错。
- **它把远端当模型，不当会话**。发出去的 `Message` 由 `MessageConvertUtil.convertFromMsg(memory.getMessages())` 生成，只设 `parts` / `metadata` / `role`，**不设 `contextId`、也不设 `taskId`**。所以每次 call 在服务端都是一个全新 task，没有跨调用的 task 续传。想要多轮上下文，靠的是本地 memory 把历史整包重发——和 Chat Completions 的无状态思路一致。
- **中断有两段**：先 `handleInterrupt` 发 `cancelTask`，`endCall` 里若发现这次调用被取消过且拿到了 task id，再用一个 2 秒预算的 `boundedElastic` 任务去补一次取消并关 client；超时也会 `doFinally` 关闭，不等远端回应。

### Server Side

`AgentScopeA2aServer` 的类注释把边界写得很清楚：**它不监听端口、不导出端点，只负责把处理一次 A2A 请求所需的组件装配起来**（transport wrapper、AgentCard、registry service，可选 TaskStore / QueueManager / 推送通知）。真正的 HTTP 入口由宿主 Web 提供——Spring Boot 下是 starter 注册的 `A2aJsonRpcController` 与 `AgentCardController`，服务就绪后调 `postEndpointReady()` 触发注册中心上报。

请求进来后落到 `AgentScopeAgentExecutor.execute`：

```java
List<Msg> inputMessages = MessageConvertUtil.convertFromMessageToMsgs(context.getMessage());
AgentRequestOptions requestOptions = buildAgentRequestOptions(context);
Flux<AgentEvent> resultFlux = agentRunner.streamEvents(inputMessages, requestOptions);

Task task = context.getTask();
if (task == null) {
    task = newTask(context.getMessage());   // TaskState.SUBMITTED
}
if (isBlockRequest(context)) {
    processTaskBlocking(context, eventQueue, task, resultFlux);
} else {
    processTaskNonBlocking(context, eventQueue, task, resultFlux);
}
```

几个细节值得记：

- **blocking 由调用方决定**：显式流式请求一律非阻塞；否则看 `configuration.blocking()`，缺省按阻塞处理。阻塞路径 `blockLast()` 等到流结束，非阻塞路径把事件推给 `EventQueue` 后立即返回，客户端靠 `tasks/get` 或推送通知取后续。
- **身份从 `message.metadata` 里捞**：键是 `userId` 与 `sessionId`，取不到就是空串。这是 A2A 没有标准字段的妥协，属于本实现的自定义约定。
- **每个 task 一个 agent 实例**。`BaseReActAgentRunner` 用 `taskId` 做键把新建的 `ReActAgent` 缓存起来，重复 taskId 直接抛错，`stop(taskId)` 就是取出并 `interrupt()`。这样取消一个任务能精确打到对应实例，而不是靠全局开关。
- **`AgentRequestOptions` 里的 userId/sessionId 默认没人消费**。`streamEvents` 只透传消息，没有构造 `RuntimeContext`。也就是说这两个字段是留给自定义 `AgentRunner` 的接口，默认实现下**不参与会话隔离**——多租户场景要自己写 runner。

## AG-UI: The Event Shell

AG-UI 的输入是一个 `RunAgentInput`（`threadId`、`runId`、`messages`、`tools`、`state`、`forwardedProps`、可选的 `resume[]`），输出是 `Flux<AguiEvent>`。事件层用 sealed interface 加 record 表达，共 32 个 record（含 `Interrupt`）、27 个 `AguiEventType` 常量，覆盖文本、工具调用、状态快照与增量、推理（`REASONING_*`）、步骤（`STEP_*`）、活动（`ACTIVITY_*`）以及 `RUN_STARTED` / `RUN_FINISHED` / `RUN_ERROR`。

**agent id 有五级来源**，顺序即优先级：

```java
// 1. URL path variable has highest priority
if (pathAgentId != null && !pathAgentId.isEmpty()) { return pathAgentId; }
// 2. Check HTTP header
if (headerAgentId != null && !headerAgentId.isEmpty()) { return headerAgentId; }
// 3. Check forwardedProps for agentId
// 4. Use config default
// 5. Fall back to "default"
```

**threadId 就是 sessionId**。处理器构造 `RuntimeContext` 时固定 `.sessionId(threadId)`，因此同一个 agent 实例在不同 thread 之间天然隔离，同一个 thread 的多轮对话自然续上——这是 AG-UI 相对另外三个协议最省事的地方，会话键不用猜。

**事件转换是策略表**，不是 if-else。`AgentEventConverterRegistry` 用 `LinkedHashMap` 注册 9 个内置 converter（生命周期、权限确认、外部执行、文本块、思考块、工具调用、工具结果、用量、自定义），内置先注册、自定义后注册，未匹配的落 `RawAgentEventConverter`，再由 `AguiEventEnricher` 补公共字段。所以扩展一种新事件类型 = 实现一个 `AgentEventConverter` 并注册进去。

**一个 thread 同时只能有一个活跃 run**，这是硬契约：

```java
activeRunsByThread.putIfAbsent(input.getThreadId(), input.getRunId());
```

占不到就返回带有 `AGUI_INTERRUPT_CONTRACT_ERROR` 的契约错误事件。收尾时 `finishRun` 是幂等的，并且刻意挂在 `doOnComplete` / `doOnError` 而不仅是 `doFinally`——源码注释解释了原因：`doFinally` 在终态传播之后才跑，而「收集完上一轮事件、立刻在同一 thread 发起下一轮」是最常见的 resume 用法，会把还没清掉的活跃标记当成冲突。

**中断与恢复是协议的一部分**。中断原因只有两种对外值：`tool_call`（工具被策略拦住、需要人工裁决）与 `input_required`（需要补充结构化输入），另外用 metadata 区分 `permission_confirm` 这种更细的 AgentScope 内部分支，并携带 `toolName` / `toolInput` / `toolContent` / `replyId` 供前端渲染审批界面。前端处理完后，在同一个 thread 的下一轮请求里带回官方 `resume[]`，`AguiResumeCoordinator` 把它翻译成 RuntimeContext 上的中断恢复项一并注入。

**`serverSideMemory` 决定消息取哪一段**。开关打开时只从 `messages` 里抽最后一条用户消息，历史由服务端状态负责；关闭时整段历史都当输入。这个开关配合 threadId 的会话语义，构成了「前端无状态」与「服务端有状态」两种接法的分水岭。

## Chat Completions: The Thin Shell

12 个主源类，职责几乎是纯数据搬运：`ChatCompletionsRequest` / `ChatMessage` / `ChatChoice` / `OpenAITool` / `ToolCall` / `ChatCompletionsChunk` 这些报文对象，加 `ChatMessageConverter`（报文 ↔ `Msg`）、`OpenAIToolConverter`（OpenAI tools → `ToolSchema`）、`ChatCompletionsResponseBuilder`（`Msg` → 响应，负责 `finish_reason` 与 `usage`）、`ChatCompletionsStreamingAdapter`（`AgentEvent` → chunk）。没有会话、没有任务、没有存储。

流式的核心是用 `StreamOptions` 指定只要两类事件并开增量：

```java
StreamOptions options = StreamOptions.builder()
        .eventTypes(EventType.REASONING, EventType.TOOL_RESULT)
        .incremental(true)
        .build();
```

增量模式带来一个必须处理的重复问题：agent 既会发文本增量（`isLast=false`），又会发一条累计的最终事件（`isLast=true`），后者会把整段文本再发一遍。适配器的做法是**只要见过增量，就把最后那条 REASONING 的文本剔掉，但保留其中的工具调用与 finish 原因**：

```java
if (event.getType() == EventType.REASONING
        && event.isLast()
        && hasSeenIncrementalReasoning.get()) {
    return convertEventToChunksWithoutText(event, requestId, model);
}
```

`finish_reason` 只有两种取值：出现过工具调用是 `tool_calls`，否则 `stop`。这决定了客户端要不要进入「执行工具再回传」的循环。

讲清它的边界比讲清实现更重要：**它是无状态接口，但默认装配下的 agent 不是无状态的**。`ChatCompletionsController` 通过 `ObjectProvider<ReActAgent>.getObject()` 取 agent，注释称「每请求一个 prototype 实例」，而 core 那个 `ReActAgent` bean 是单例（枢纽里已核过：只有 Nacos 那条路径是 prototype）。所以「无状态」在默认配置里靠的是客户端每次把完整 `messages` 发上来，而不是靠新建实例。要真做每请求隔离，得自己定义一个 prototype 作用域的 `ReActAgent` bean。

## Agent Protocol: The Task Face

这是四个模块里唯一「自带 Web 组件」的：`AgentProtocolController` 是 `@RestController`，`AgentProtocolAutoConfiguration` 通过模块自己的 `AutoConfiguration.imports` 生效，开关是 `agentscope.agent-protocol.enabled`，默认 **false**。

端点集比另外三家更像任务系统：

| 方法 | 路径 | 语义 |
| :--- | :--- | :--- |
| `POST` | `/tasks` | 提交，body 需 `task_id`，可带 `agent_id` / `input` / `context` |
| `GET` | `/tasks/{taskId}` | 快照：状态、结果、错误、待确认项 |
| `GET` | `/tasks/{taskId}/wait` | 阻塞至终态，`timeout_seconds` 默认 7200 |
| `POST` | `/tasks/{taskId}/cancel` | 请求取消 |
| `GET` | `/tasks/{taskId}/events` | SSE，支持 `from_seq` 与 `Last-Event-ID` 重连重放 |
| `POST` | `/tasks/{taskId}/resume` | 提交人工裁决，恢复被 HITL 拦住的任务 |

三个设计选择值得单列：

- **任务记录落在工作区里，而不是新造一张表**。`WorkspaceProtocolTaskRepository` 把任务写在 `taskStorePath` 下，用 `agents/_agentscope_protocol/tasks/` 这条路径，所有任务共用 `_tasks` 一个 session 桶。好处是复用了工作区与状态存储的持久化语义，坏处是任务量一大就把单个 session 撑起来。
- **调用方上下文被命名空间化**。`context.attributes` 整张 map 挂到 RuntimeContext 的 `agentprotocol.context.attributes` 键下，这样调用方无法用一个同名 key 顶掉框架自己的键；框架还会拒绝覆盖 `agentId` 与 `outboundAddress`。想平铺成顶层键得显式用 `RuntimeContextCustomizer.flatten(...)`。
- **并发靠 bean 作用域解决**。自动配置的注释写得很直白：并发执行任务时要把 `HarnessAgent` bean 注册成 `@Scope("prototype")`，让每个任务拿到自己的实例；如果不能改作用域，就把单例配成 `checkRunning(false)` 并自行保证安全。默认工厂在没有自定义 `AgentFactory` 时会解析容器里唯一的 `HarnessAgent` 给所有任务用。

另外它把 `@ConditionalOnBean` 放在 `@Bean` 方法上而不是类上，注释解释了原因：类级条件在自动配置阶段可能早于用户 bean 注册而被误判。这类细节在别的 starter 里也能看到。

## Calibration

文档站这四个协议是有专页的（`integration/protocol/{a2a,agui,agent-protocol}.md` 加 `integration/ecosystem/chat-completions-web.md`），覆盖面比 Spring Boot 那部分好得多，但仍有三处需要按源码纠正：

| 文档说法 | 源码事实 |
| :--- | :--- |
| a2a.md 让 Spring Boot 用户引 `agentscope-spring-boot-starter-a2a-server` | 实际构件是 `agentscope-a2a-spring-boot-starter`（后缀式命名，全系一致） |
| 同一页写「详见快速开始」 | 快速开始没有 Spring Boot 一节，装配细则只在枢纽的 `Spring Boot Auto-Configuration` |
| protocol/overview 把 Agent Protocol 归到 agentprotocol.ai 规范 | 实现是自家 `ProtocolTaskRepository` 加 `/tasks` 端点集，没有该规范的 threads/runs 概念，别按外部规范预期字段 |
| chat-completions-web 页让读者「自行写 Controller」暴露 SSE | 官方已有 `agentscope-chat-completions-web-starter`：自带 `ChatCompletionsController`、`ChatCompletionsStreamingService`，路径由 `agentscope.chat-completions.base-path` 配（默认 `/v1/chat/completions`），文档一字未提 |
| A2A 页没提客户端的失败模型 | `A2aAgent` 每次调用重拉 AgentCard、非流式无终态即失败、取消有 2 秒预算，三条都影响线上行为 |

还有一处是文档写对了但容易被误读的：AG-UI 说「同一个 agent 实例在不同 thread 之间保持会话隔离」。成立前提是 agent 支持多 session（2.0 的 `ReActAgent` 支持），隔离由会话状态层完成，而不是 adapter 做了复制。默认单例 bean 下这句话依然成立，但要是你自己把 agent 状态写在字段上，隔离就没了。

## When To Use It

- **别的系统要按任务调度你的 agent**（提交、等结果、断线重连、人工审批）→ Agent Protocol。它的 `/tasks` + `/wait` + `/events` + `/resume` 正好覆盖这条链路，代价是端点落在根路径且只支持 `HarnessAgent`。
- **要给前端实时渲染过程**（思考块、工具调用、步骤、活动）→ AG-UI。事件粒度最细，还自带 interrupt/resume 的 HITL 契约。
- **要和外部 agent 系统互操作**，或者把远端 agent 当本地用 → A2A。注意它是「把远端当模型」的语义，多轮上下文由本地 memory 重发。
- **只想让现成的 OpenAI 客户端接进来**（换 base URL 就能用）→ Chat Completions。它最省事，也最不保留 AgentScope 的能力：无工具审批、无中断、无会话。
- 只是内部服务之间传事件、不需要协议兼容 → 直接用 `agent.streamEvents` 与自己的 DTO，四个外壳都不必引入。

## Links

- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：子系统总览与十一条线阅读顺序
- [Spring Boot 装配](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md?id=spring-boot-auto-configuration)：四个协议对应的 starter 与触发条件
- [执行分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)：`streamEvents` 的事件模型与一轮迭代
- [接入分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Channel.md)：另一类「入站」——聊天平台消息，与协议面的分工
- [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)：`RuntimeContext` 的 sessionId 如何进入状态层
- [AgentScope（Python 版）](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md)

## References

- [A2A 协议规范](https://a2aproject.github.io/A2A/)
- [AG-UI Protocol](https://github.com/ag-ui-protocol/ag-ui)
- [AgentScope Java 协议概览](https://java.agentscope.io/v2/zh/integration/protocol/overview)
- [AgentScope Java AG-UI 集成](https://java.agentscope.io/v2/zh/integration/protocol/agui)
- [AgentScope Java Agent Protocol](https://java.agentscope.io/v2/zh/integration/protocol/agent-protocol)
