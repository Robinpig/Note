## Introduction

AgentScope Java 的输出模型是**消息（Msg）+ 事件（AgentEvent）双视图**：`call` 消费全部事件后还你一条完整 `Msg`，`streamEvents` 把执行过程逐事件交给你。本分册记录这两套类型的完整事实，以及与 harness 远程线格式、Service 持久事件、公共 SSE 的边界。这两套事件如何被追踪为 OpenTelemetry span、被 legacy hook 导出为 JSONL，见 [可观测性分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Observability.md)。

阅读顺序建议按「类型 → 约束 → 线上形态」三段走：先看两代事件体系（`## Two Event Generations` 到 `## ID Contract`），再看 `Msg` 与 `ContentBlock` 的结构和它们互相的合法性约束（`## Msg: One Class, Four Roles` 到 `## Immutability And Three Copy Traps`），最后看它怎么被压成 provider 的报文（`## Msg To Wire`）。只想写业务代码的读者可以直接跳到 `## Practical Recipes`。

本分册所有类名、字段名、枚举值均核对自本地 `v2.0.5` 源码树（`agentscope-core/src/main/java/io/agentscope/core/event/`、`.../message/`、`.../formatter/`、`agentscope-harness/.../subagent/protocol/`、`agentscope-service/`），与官方文档冲突处以源码为准。

## Two Event Generations

v2 里同时存在两套事件体系，**必须分清**：

| | v1 遗留 | v2 现行 |
| :--- | :--- | :--- |
| 类型 | `io.agentscope.core.agent.Event`（**类**，非接口） | `io.agentscope.core.event.AgentEvent`（**抽象类**） |
| 状态 | `@Deprecated(since = "2.0.0")`，全仓无任何类继承它 | 现行 |
| 类型鉴别 | `EventType` 枚举 6 值（`REASONING` / `TOOL_RESULT` / `HINT` / `AGENT_RESULT` / `SUMMARY` / `ALL`） | `AgentEventType` 枚举（31 值，一一对应 31 个事件子类） |
| 配套 | `EventSource` 是 **final class 不是枚举**（`agentKey/agentId/agentName/sessionId/parentSessionId/taskId/depth/path`） | `source` 字段直接挂在事件上（`/` 分隔路径，如 `main/researcher`） |
| 入口 | `stream(...)` 返回 `Flux<Event>` | `streamEvents(...)` 返回 `Flux<AgentEvent>` |

`AgentEvent` 基类只提供 `id` / `createdAt` / `source` / `metadata` 四样（`event/AgentEvent.java`），外加三个 metadata 键常量：`METADATA_TASK_ID = "taskId"`、`METADATA_PARENT_SESSION_ID = "parentSessionId"`、`METADATA_GENERATE_REASON = "generate_reason"`。

> 源码内部有一处过期注释：`Event.java` 的 javadoc 写「28 typed events」，而实际枚举值/子类是 **31 个**。以 `AgentEventType.java` 与 `@JsonSubTypes` 列表为准。

## Event Catalog

`event/` 包下共 **31 个具体事件类**（注册表就是 `AgentEvent.java` 上的 `@JsonSubTypes`），按功能分七组：

| 分组 | 事件类 |
| :--- | :--- |
| 生命周期 | `AgentStartEvent`、`AgentEndEvent`、`AgentResultEvent`、`ModelCallStartEvent`、`ModelCallEndEvent`、`ExceedMaxItersEvent` |
| 文本块 | `TextBlockStartEvent`、`TextBlockDeltaEvent`、`TextBlockEndEvent` |
| 思考块 | `ThinkingBlockStartEvent`、`ThinkingBlockDeltaEvent`、`ThinkingBlockEndEvent` |
| 工具调用 | `ToolCallStartEvent`、`ToolCallDeltaEvent`、`ToolCallEndEvent` |
| 工具结果 | `ToolResultStartEvent`、`ToolResultTextDeltaEvent`、`ToolResultDataDeltaEvent`、`ToolResultEndEvent` |
| 数据块 | `DataBlockStartEvent`、`DataBlockDeltaEvent`、`DataBlockEndEvent` |
| 中断与确认 | `RequestStopEvent`、`RequireUserConfirmEvent`、`RequireExternalExecutionEvent`、`UserConfirmResultEvent`、`ExternalExecutionResultEvent`、`AllToolsDeniedEvent` |
| 其他 | `HintBlockEvent`、`SubagentExposedEvent`、`CustomEvent` |

## Start-Delta-End Triples

块类型靠「起-增-终」三事件表达，但**不是所有块都是三件套**：

| 内容类型 | Start | Delta | End | 形态 |
| :--- | :--- | :--- | :--- | :--- |
| 文本 | `TextBlockStartEvent` | `TextBlockDeltaEvent` | `TextBlockEndEvent` | 三件套 |
| 思考 | `ThinkingBlockStartEvent` | `ThinkingBlockDeltaEvent` | `ThinkingBlockEndEvent` | 三件套 |
| 工具调用 | `ToolCallStartEvent` | `ToolCallDeltaEvent` | `ToolCallEndEvent` | 三件套 |
| 工具结果 | `ToolResultStartEvent` | `ToolResultTextDeltaEvent` + `ToolResultDataDeltaEvent` | `ToolResultEndEvent` | **四件套（两个 delta 变体）** |
| 数据块 | `DataBlockStartEvent` | `DataBlockDeltaEvent` | `DataBlockEndEvent` | 三件套 |
| 提示 | — | — | — | **单事件** `HintBlockEvent`，不流式 |

两个容易踩的细节：

1. **增量字段统一叫 `delta`**（`String`），唯一例外是 `ToolResultDataDeltaEvent` 用 **`data`**（`ContentBlock`）。源码里**不存在** `textDelta` / `argumentsDelta` 这类名字——`ToolCallDeltaEvent` 语义上是参数增量，字段名仍叫 `delta`。
2. **`HintBlockEvent` 明确不流式**（`HintBlockEvent` 类注释）：「Unlike text/thinking blocks, hint blocks are not streamed — the full content is available at creation time」，团队消息、后台工具结果、用户中断都走它。

## ID Contract

五个 ID **全不在 `AgentEvent` 基类上**，而是各子类自己持有：

| ID | 定义位置 | 作用 |
| :--- | :--- | :--- |
| `replyId` | 各子类私有字段（约 20 处），基类没有 | 一次「回复/turn」的关联键，同一 reply 内所有事件共享 |
| `blockId` | `TextBlock*` / `ThinkingBlock*` / `DataBlock*` / `HintBlockEvent` | reply 内定位一个内容块的生命周期 |
| `toolCallId` | `ToolCall*` / `ToolResult*` | 把工具调用与其结果配对 |
| `sessionId` | 仅 `AgentStartEvent` 与 `SubagentExposedEvent` | **不是**通用事件字段 |
| `runId` | **不在事件包**，在 `agent/AgentRun.java` | 单次执行的稳定 ID，不属事件体系 |

**从事件流拿完整 `Msg` 的正规入口是 `AgentResultEvent`**（`event/AgentResultEvent.java`，直接携带整个 `Msg`，`call()` 与 `streamEvents()` 两条路径都发它，位于 `AgentEndEvent` 之前）——不需要自己回放 delta 拼消息。

`agent/accumulator/` 包**不是** Msg 重建器：`ContentAccumulator` / `TextAccumulator` / `ThinkingAccumulator` / `ToolCallsAccumulator` 的粒度是 **ContentBlock**（把模型流式 chunk 聚合成单个块），服务的是 v1 `stream()` 路径。全仓 grep `MsgAccumulator` **零命中**——这个名字不存在。

## Msg: One Class, Four Roles

`Msg` 是**唯一**的消息类，四个角色是它的子类（`implements State`，可被状态后端直接持久化）：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `id` | `String` | builder 里默认 `UUID.randomUUID()`；重放/去重都以它为键 |
| `name` | `String` | 可选，多 agent 场景标识说话者 |
| `role` | `MsgRole` | `USER` / `ASSISTANT` / `SYSTEM` / `TOOL` 四值 |
| `content` | `List<ContentBlock>` | 构造时过滤 null 并 `toList()`，**永远不为 null、永远不可变** |
| `metadata` | `Map<String,Object>` | 构造时逐项丢掉 key 或 value 为 null 的条目 |
| `timestamp` | `String` | 格式 `yyyy-MM-dd HH:mm:ss.SSS`，系统时区 |
| `usage` | `ChatUsage` | 本条消息那次模型调用的 token 统计（对齐 Python 的 `Msg.usage`） |

### 多态靠 role 判别，不靠类名

```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, include = JsonTypeInfo.As.EXISTING_PROPERTY,
        property = "role", visible = true, defaultImpl = Msg.class)
@JsonSubTypes({
    @JsonSubTypes.Type(value = UserMessage.class, name = "USER"),
    @JsonSubTypes.Type(value = AssistantMessage.class, name = "ASSISTANT"),
    @JsonSubTypes.Type(value = SystemMessage.class, name = "SYSTEM"),
    @JsonSubTypes.Type(value = ToolResultMessage.class, name = "TOOL"),
})
```

三个细节值得记：

- `EXISTING_PROPERTY` 而不是 `PROPERTY`——JSON 里**没有**额外的类型字段，`role` 自己兼作判别器，所以报文不会多一层 `{"@type":...}`。
- `defaultImpl = Msg.class`：未知 role 值不报错，退化成一个基类 `Msg`（这正是向后兼容老数据的办法）。
- `visible = true`：`role` 既用于分派也照常反序列化进字段，不会因为当判别器用而丢失。

四个子类都是 `final`，并带一套便捷构造器（`new UserMessage("text")`、`new AssistantMessage(block...)`），省掉 `Msg.builder().role(...)` 的样板；`ToolResultMessage` 另有 `(toolCallId, toolName, resultText)` 这种面向工具结果的构造器。

### 角色决定内容：构造时就会拒绝

`Msg` 构造器的最后一步是 `validateRoleContent`，**不合法的块直接抛 `IllegalArgumentException`**，不是等到发请求才失败：

```java
case USER -> {
    for (ContentBlock block : content) {
        if (!(block instanceof TextBlock || block instanceof DataBlock
                || block instanceof ImageBlock || block instanceof AudioBlock
                || block instanceof VideoBlock)) {
            throw new IllegalArgumentException(
                    "USER message may only contain text/data/image/audio/video blocks, got "
                            + block.getClass().getSimpleName());
        }
    }
}
case SYSTEM -> { /* 只允许 TextBlock */ }
case ASSISTANT, TOOL -> { /* 不限制；TOOL 为兼容保留 */ }
```

三档约束要背下来：

| 角色 | 允许的块 | 常见误用 |
| :--- | :--- | :--- |
| `USER` | text / data / image / audio / video | 往用户消息里塞 `ThinkingBlock` 或 `ToolResultBlock` → 构造即抛 |
| `SYSTEM` | **仅** text | 想给系统提示配图，只能拆成一条 SYSTEM + 一条 USER |
| `ASSISTANT` / `TOOL` | 不限制 | `TOOL` 本应只放 `ToolResultBlock`，但源码为兼容不校验，全靠调用方自觉 |

这条约束是最容易被忽略的一处：`Msg.builder()` 的默认 role 是 `USER`，所以**忘了写 `.role(ASSISTANT)` 时，带 thinking 块的消息会在 build 阶段就炸**。

### builder() 还是 builderForRole()

- `Msg.builder()` 永远产出**基类 `Msg`**，`role` 默认为 `USER`。
- `Msg.builderForRole(role)` 按角色分派到子类 builder，`build()` 被协变覆写，因此声明的静态类型仍是 `Msg.Builder`、运行时拿到的却是 `UserMessage` 等具体类型。
- 子类 builder 的 `role(...)` 被覆写成**抛 `UnsupportedOperationException`**（"role is fixed to USER; use Msg.builder() to set role"）——角色在构造期就被钉死。

什么时候需要子类型？只有在 `instanceof` 分支或想用子类便捷构造器时。**序列化不依赖子类型**（判别器是 `role` 字段），所以普通业务代码用 `builder()` 就够了。

## ContentBlock: Nine Kinds

`ContentBlock` 是 **sealed class**（不是 `abstract class`），`permits` 恰好 9 个 `final` 子类，JSON 判别器 `"type"` 映射九个别名：

```java
public sealed class ContentBlock implements State
        permits TextBlock, ImageBlock, AudioBlock, VideoBlock,
                 ThinkingBlock, ToolUseBlock, ToolResultBlock,
                 HintBlock, DataBlock {}
```

九个块的**关键字段**（其余是 builder 便利方法）：

| 块 | `type` | 关键字段 | 用来装什么 |
| :--- | :--- | :--- | :--- |
| `TextBlock` | `text` | `text`（null 归一为空串） | 普通文本；`toString()` 直接返回文本 |
| `ThinkingBlock` | `thinking` | `thinking`、`metadata` | 模型推理内容；`metadata` 里放 `reasoningDetails` |
| `ToolUseBlock` | `tool_use` | `id`、`name`、`input`、`content`、`state`、`metadata` | 模型发起的工具调用；`content` 存流式期间的原始 JSON 片段 |
| `ToolResultBlock` | `tool_result` | `id`、`name`、`output`（**是 `List<ContentBlock>`**）、`state`、`metadata` | 工具执行结果，可嵌套文本/图片/数据 |
| `ImageBlock` | `image` | `source`、`minPixels`、`maxPixels` | 图片；像素上下限用于按分辨率估 token |
| `AudioBlock` | `audio` | `source` | 音频 |
| `VideoBlock` | `video` | `source`、`fps`、`maxFrames`、`minPixels`、`maxPixels`、`totalPixels` | 视频，帧率与帧数会参与 token 估算 |
| `DataBlock` | `data` | `source`、`id`、`name` | 统一承载 image/audio/video 的通用二进制块 |
| `HintBlock` | `hint` | `id`、`hint`、`source` | 给模型的提示（如 RAG 召回的 `<retrieved_knowledge>`、团队消息） |

两个结构性事实：

- **`ToolResultBlock.output` 是块列表而不是字符串**，所以一次工具结果里可以既回文本又回图片；`state` 为 `INTERRUPTED` / `DENIED` 时同样是这个类型，靠状态区分而非换类。
- **`DataBlock` 与 `ImageBlock` 并存**：前者是新的统一形态，后者是历史形态，`Msg` 的 USER 校验两者都放行——这是迁移期的兼容窗口，不是重复设计。

### Source: 媒体地址的两种形态

所有媒体块的 `source` 都是 `Source`（抽象基类，`type` 判别器）：

| 子类 | `type` | 字段 |
| :--- | :--- | :--- |
| `URLSource` | `url` | `url`、`mimeType` |
| `Base64Source` | `base64` | `mediaType`、`data` |

注意 `URLSource` 的 JSON 字段名是 `mime_type`（下划线）而 Java 属性是 `mimeType`——手写报文时容易错。

### 四个块级元数据常量

| 常量 | 所在类 | 含义 |
| :--- | :--- | :--- |
| `METADATA_REASONING_DETAILS = "reasoningDetails"` | `ThinkingBlock` | 厂商返回的推理明细（如加密的 reasoning content） |
| `METADATA_THOUGHT_SIGNATURE = "thoughtSignature"` | `ToolUseBlock` | Gemini 一类需要回传的思考签名 |
| `METADATA_MALFORMED_ARGUMENTS = "malformedArguments"` | `ToolUseBlock` | 模型吐出坏 JSON 时把原文留档，便于重试或报错 |
| `METADATA_SUSPENDED = "agentscope_suspended"` | `ToolResultBlock` | 标记该结果处于「挂起等外部执行」状态（配合 `isSuspended()`） |

## Immutability And Three Copy Traps

`Msg` 号称不可变，但有三个反直觉的地方：

**① `with*` 返回的是基类 `Msg`，子类型会丢。**

```java
public Msg withMetadata(Map<String, Object> newMetadata) {
    return new Msg(this.id, this.name, this.role, this.content, newMetadata, ...);
}
```

`withGenerateReason` / `withContent` / `withMetadata` 三个方法都 `new Msg(...)`。所以对一条 `AssistantMessage` 调用 `withGenerateReason(...)` 之后，`instanceof AssistantMessage` 变 `false`——序列化不受影响（判别器是 `role`），但任何靠子类型分支的代码会走错。

**② `getMetadata()` 返回的是内部可变 map，且永不为 null。**

构造器里 `this.metadata = new HashMap<>()` 然后逐项拷贝，所以 javadoc 写的「or null if not set」不成立；同时返回的是同一个实例，调用方改它等于改消息本身。

**③ `getChatUsage()` 是「读方法」，但会回写。**

```java
public ChatUsage getChatUsage() {
    if (this.usage != null) return this.usage;          // 新路径：字段直读
    Object metaUsage = metadata.get(MessageMetadataKeys.CHAT_USAGE);
    if (metaUsage instanceof Map) { ... metadata.put(MessageMetadataKeys.CHAT_USAGE, chatUsage); }
}
```

老数据把 usage 放在 metadata 里（`_chat_usage`），首次读取时反序列化成 `ChatUsage` 并**塞回 metadata 做缓存**。因此这个方法不是纯读，在多线程共享一条 `Msg` 时需要注意；新代码应该用 builder 的 `.usage(...)`，走字段直读那条分支。

## Msg To Wire

`Msg` 是框架内部形态，发给模型前必须由 **`Formatter`** 翻译成厂商报文——这是「一套消息模型支持十家 provider」的全部秘密所在：

![Msg 的三种形态与两道判别器](img/message-msg-to-wire.svg)

图读法：横着一行是同一个消息的三次变形，`role` 与 `content[].type` 两道判别器一路跟着走——所以框架从不需要往报文里塞 `@type` 之类的额外字段。实线出站、虚线回程：`parseResponse` 把厂商响应收成 `ChatResponse`，再由 `AgentResultEvent` 携着整条 `Msg` 回到调用方。下半张是构造期的硬约束与三个反直觉点。


```java
public interface Formatter<TReq, TResp, TParams> {
    List<TReq> format(List<Msg> msgs);                          // Msg → 厂商请求消息
    default List<TReq> format(List<Msg> msgs, GenerateOptions o) { return format(msgs); }
    ChatResponse parseResponse(TResp response, Instant startTime);  // 厂商响应 → ChatResponse
    void applyOptions(TParams b, GenerateOptions o, GenerateOptions def);
    void applyTools(TParams b, List<ToolSchema> tools);
    void applyToolChoice(TParams b, ToolChoice toolChoice);      // 默认空实现
}
```

三个类型参数就是「这家的请求消息 / 响应对象 / 参数 builder」——例如 DashScope 是 `Message` / `GenerationResult` / `GenerationParam`，OpenAI 是 `ChatCompletionMessageParam` / `ChatCompletion` / `ChatCompletionCreateParams.Builder`。

两个设计细节在源码里能直接读到：

- **`format` 有带 `GenerateOptions` 的重载，默认实现忽略 options**。注释原文：「Providers that derive request fields from both message metadata and generation options should override this method」。也就是说，当某个 provider 需要「把 metadata 里的 `_cache_control` 编进请求」这类能力时，才覆写它。
- **`applyTools` / `applyToolChoice` 各有一个带 `baseUrl` + `modelName` 的重载**，用于「同一个 Formatter 服务多家兼容 API 时按 endpoint 探测能力」。典型用途是：某些兼容端点不接受 `strict` 字段，就在探测后把它删掉；不支持 `tool_choice` 的端点静默降级为空实现。

这两个重载解释了为什么 `ChatModelBase.stream()` 是 `final`（见 [模型分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Model.md)）：所有 provider 都必须走 `format → HTTP → parseResponse` 这条唯一通路，追踪、训练侧的 `msg_id` 采集、重试闸门才能挂在框架而不是各家 SDK 上。

## Metadata Keys: 9 + 6

两处常量类，**别找错地方**：

`MessageMetadataKeys.java` **9 个**（前缀多为下划线，属于「框架内部约定」）：

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `BYPASS_MULTIAGENT_HISTORY_MERGE` | `_bypass_multiagent_history_merge` | 跳过子 agent 历史合并 |
| `STRUCTURED_OUTPUT` | `_structured_output` | 结构化输出载荷；`Msg.getStructuredData(...)` 读的就是它 |
| `STRUCTURED_OUTPUT_REMINDER` | `_structured_output_reminder` | 结构化输出重试时注入的提醒文本 |
| `STRUCTURED_OUTPUT_REMINDER_TYPE` | `_structured_output_reminder_type` | 上面那条提醒的种类 |
| `SUMMARY_FAILED` | `_summary_failed` | 摘要失败标记（压缩链路降级时置位） |
| `CHAT_USAGE` | `_chat_usage` | 老位置的 token 统计，见上一节的回写行为 |
| `OUTPUT_LIMIT_REACHED` | `_output_limit_reached` | 触达输出长度上限 |
| `CACHE_CONTROL` | `_cache_control` | 提示缓存控制，由 Formatter 编进请求 |
| `TOOL_RETURN_DIRECT` | `_tool_return_direct` | 对应 `@Tool(returnDirect=true)` 的直接返回 |

`Msg.java` **6 个**（前缀 `agentscope_`）：

| 常量 | 值 |
| :--- | :--- |
| `METADATA_GENERATE_REASON` | `agentscope_generate_reason` |
| `METADATA_CONFIRM_RESULTS` | `agentscope_confirm_results` |
| `METADATA_CONFIRM_REQUEST_REPLY_ID` | `agentscope_confirm_request_reply_id` |
| `METADATA_EXTERNAL_EXECUTION_REQUEST_REPLY_ID` | `agentscope_external_execution_request_reply_id` |
| `METADATA_SYNTHETIC` | `agentscope_synthetic` |
| `METADATA_REMINDER_KIND` | `agentscope_reminder_kind` |

其中 `SYNTHETIC` + `REMINDER_KIND` 这一对最值得懂：框架注入的提醒（如 `TaskReminderMiddleware` 的 todo 提醒）**只临时拼进本轮推理输入、不写进 `AgentState.context`**；万一被下游看到（记忆抽取、压缩、RAG 召回），靠这个标记识别并跳过。写自定义中间件时如果注入消息，务必打上它，否则你的提醒会被当成用户真实输入沉淀进长期记忆。

## Three Event Views

![消息与事件双视图](img/message-dual-view.svg)

图读法：上半张说明「一条执行核、两种消费方式」——`call` 也不是自己拼消息，它订阅同一份事件流，只是取走 `AgentResultEvent` 携带的整条 `Msg`；`streamEvents` 则把同一批事件原样交给你，所以两条路径不存在「两套真相」。下半张三格是最容易混淆的地方：Agent 层的 `AgentEvent` 是实时通知，到达 ≠ 已提交日志；harness 的 `RemoteAgentEvent` 是为过网设计的扁平 DTO，未知事件统一塞进 `payload`；Service 层的 `SessionEventDto` 才带 `seq` 与持久化语义。

同一份执行事实在三层有三种表示，互不等价：

**① Agent 层 `AgentEvent`**（agentscope-core）——`streamEvents()` 的实时通知，适合展示当前请求。实时到达**不代表**对应日志已提交。

**② Harness 层远程线格式**（`agentscope-harness/.../subagent/protocol/`）——远程子 Agent 过网用：

- `RemoteAgentEvent` 是扁平 DTO（`seq/type/taskId/agentId/text/toolCallId/toolName/toolInput/pendingConfirms/status/error/eventType/payload`），其中 `payload` 承载**完整序列化的 `AgentEvent`**。
- `RemoteEventType` 11 值：`RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR`、`TEXT_DELTA`、`THINKING_DELTA`、`TOOL_CALL_START`、`TOOL_CALL_END`、`TOOL_RESULT`、`REQUIRE_CONFIRM`、`STATUS`、`AGENT_EVENT`。没有专属 wire 类型的事件走 `AGENT_EVENT`，原事件完整序列化在 `payload` 里——不认识该字段的旧客户端仍读扁平字段。

**③ Service 层持久事件**（agentscope-service，跨两个子模块）：

- `service-common`：`SessionEventDto`（record，`id/sessionId/seq/type/payload/processedAt/createdAt`）、`SessionEventTypes`（约 30 个事件名常量，含 `event_start` / `event_delta` 这类**只流式不落库**的）、`SessionEventEntity`（JPA）、`SessionEventLog`（append-only，seq 冲突重试）。
- `service-dataplane`：`SessionEventMapper` 把 harness 的 `AgentEvent` 映射成持久事件类型 + payload；`SessionEventPreviewBus` 是进程内 `event_start`/`event_delta` 预览总线，**从不落库**。
- **SSE 出口**在 `DataSessionApiController.java`：`GET /{id}/events/stream`，帧由 `ServerSentEvent` 构造器逐个拼出（`.id(seq)` / `.event(dto.type())` / `.data(json)`）。

另有两个旁支：AG-UI 协议适配器在 `io.agentscope.core.agui.adapter.strategy`（11 个 `*EventConverter` + `AguiEventEncoder`）；aistio 子模块有 Level-2 的 `io.agentscope.extensions.aistio.model.SessionEvent`（镜像 ASDP protobuf）。

**没有名为 `ServiceEvent` 的类**（全仓零命中）——service 层的对应物就是上面这套 `SessionEventDto` / `SessionEventTypes` / `SessionEventEntity` / `SessionEventLog`。

## Practical Recipes

**① 拿最终消息：认 `AgentResultEvent`，不要自己拼块。**

```java
agent.streamEvents(msg)
     .filter(AgentResultEvent.class::isInstance)
     .cast(AgentResultEvent.class)
     .map(AgentResultEvent::getMsg)     // 完整 Msg，已含 usage 与 generateReason
     .blockFirst();
```

`call()` 内部做的也是这件事。只有在做「逐字打字机效果」时才需要消费 `TextBlockDeltaEvent`，且**结束时仍应以 `AgentResultEvent` 的消息为准**（delta 拼接可能漏掉被截断或重写的内容）。

**② 按类型取块：用 `Msg` 上的泛型查询方法，别自己 `instanceof` 遍历。**

```java
List<ToolUseBlock> calls = msg.getContentBlocks(ToolUseBlock.class);
ToolResultBlock first  = msg.getFirstContentBlock(ToolResultBlock.class);
boolean hasImage       = msg.hasContentBlocks(ImageBlock.class);
String text            = msg.getTextContent();   // 只取 TextBlock，换行拼接
```

**③ 构造多模态用户消息：注意 USER 的白名单。**

```java
Msg vision = UserMessage.builder()
        .content(
                TextBlock.builder().text("这张图里是什么？").build(),
                ImageBlock.builder()
                        .source(URLSource.builder().url("https://example.com/a.png")
                                .mimeType("image/png").build())
                        .build())
        .build();
```

若这条消息要带 `ThinkingBlock`（例如把上一轮的思考回灌），必须让它成为 `ASSISTANT`——`USER` 白名单里没有 thinking，构造期就会抛。

## Not Verified

1. **`minPixels` / `maxPixels` / `fps` / `maxFrames` 的实际生效点**：这些字段在块上存在，但按分辨率/帧数折算 token 的具体公式在各 provider 的 Formatter 与 `MediaUtils` 里，本轮未逐家核对。
2. **`SUMMARY_FAILED` 的写入方**：常量与语义清楚（压缩降级标记），但本轮未追到全部置位点，只在压缩链路见过读取。
3. **`ToolResultBlock.state` 的五值流转**：`RUNNING` 为默认、`SUCCESS`/`ERROR`/`INTERRUPTED`/`DENIED` 由工具执行层与 HITL 分别写入，跨中间件的完整状态机见 [工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)，本册只到类型层面。

## Links

- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)
- [智能体分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Agent.md)：`call` / `streamEvents` 两条入口的全部重载
- [模型分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Model.md)：`ChatModelBase.stream()` 为何 `final`、`Formatter` 如何被各 provider 实现
- [工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)：`ToolUseBlock` / `ToolResultBlock` 的状态机与权限闸门
- [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)：这 31 个事件在 ReAct 循环里的产生顺序
- [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)：`Msg` 作为 `State` 被持久化时的分段与版本
- [训练分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Training.md)：`Msg` 的另一种用途——影子轨迹的输入与 reward 计算的材料
- [AgentScope（Python 版）](/docs/CS/AI/LLM/Agent/Product/AgentScope/AgentScope.md)

## References

- [AgentScope Java v2.0.5 — message/Msg.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-core/src/main/java/io/agentscope/core/message/Msg.java)
- [AgentScope Java v2.0.5 — message/ContentBlock.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-core/src/main/java/io/agentscope/core/message/ContentBlock.java)
- [AgentScope Java v2.0.5 — formatter/Formatter.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-core/src/main/java/io/agentscope/core/formatter/Formatter.java)
- [AgentScope Java 消息与事件](https://java.agentscope.io/v2/zh/docs/building-blocks/message-and-event)
- [AgentScope Java 子 Agent（流式转发与 source 标记）](https://java.agentscope.io/v2/zh/docs/harness/subagent)
