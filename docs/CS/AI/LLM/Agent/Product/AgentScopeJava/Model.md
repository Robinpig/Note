## Introduction

模型层回答一个问题：一个 `"dashscope:qwen-plus"` 这样的字符串，是怎么变成一次带追踪、带重试、带报文翻译的流式调用的。

`core/model` 是 AgentScope Java 里唯一直接和模型 API 说话的包。它对外只暴露两个类型：`Model`（调用契约）和 `ModelRegistry`（按 id 造实例）。其余都在内部：`Formatter` 负责报文翻译，`HttpTransport` 负责出网，`ExecutionConfig` 负责超时与重试，`ModelContextWindows` 负责窗口大小。

它容易被误解成"薄薄一层 HTTP 封装"，实际有三处不显然的设计：

- **`ChatModelBase.stream()` 是 `final`**。所有厂商实现都被迫经过 `TracerRegistry`，追踪不靠约定靠编译期。
- **能力位是 4 个 default 方法**，默认值全是"不支持"。写新 provider 时如果不显式打开，Agent 会自动降级到兼容路径——不报错，只是请求形状变了。
- **注册表有四层解析顺序和一套缓存身份规则**，而官方文档站只讲了"显式 builder"和"Spring Boot 配置"两条路，没讲这层。

`Execution.md` 讲的是 Agent 执行循环里的超时、失败转移与模型降级；这篇只讲模型对象本身。两者的交点是 `ExecutionConfig`，本文只讲它的字段与消费点，不重复降级策略。

> [!NOTE]
> 版本基线：`agentscope-ai/agentscope-java` tag **`v2.0.5`**（commit `5df96ea7`，2026-11-14 发布，最新稳定 GA；`v2.1.0-beta2` 是 beta 不计）。`core/model` 包在 `v2.0.4` → `v2.0.5` 之间从 40 个类变成 41 个：**新增 `FinishReasons`**，另有 7 个既有文件有改动（`Model` / `ChatModelBase` / `ModelRegistry` / `ModelUtils` / `ExecutionConfig` / `ModelContextWindows` / `transport/JdkHttpTransport`），其余逐字节相同。本文所有片段取自 `v2.0.5`，遵循全库硬规则：贴真实片段、不带行号。

<div style="text-align: center;">

![](./img/model-resolution-path.svg)

</div>

<p style="text-align: center;">图 1. 模型解析路径：左边五步是真实调用顺序——modelId 整串交给 provider 判前缀、注册表决定找谁、provider 装配实例、ChatModelBase 包追踪壳、Formatter 翻译后由 transport 出网；右边两栏是这条路上最容易被忽略的默认值。</p>

下文按这张图自上而下展开：先看类型（图 1 的左半），再看注册表（第二步），再看装配（第三步），最后校准官方文档站的说法。

## The Object Model

模型层对外只有两样东西：调用契约与报文翻译。先把「有哪些类型」讲清楚，再看注册表怎么把它们造出来。

### The Three Contracts

模型层只有三个接口，但类型参数和默认方法决定了扩展的成本。

#### Model

`Model` 接口只有两个必须实现的方法，加上四个"能力查询"的 default 方法。这个设计的意图写在了 javadoc 里：未知模型应当走保守路径，而不是发一个厂商可能不认的参数。

```java
public interface Model {
    Flux<ChatResponse> stream(List<Msg> messages, List<ToolSchema> tools, GenerateOptions options);

    String getModelName();

    default boolean supportsNativeStructuredOutput() { return false; }

    default boolean supportsNativeStructuredOutputWithTools() {
        return supportsNativeStructuredOutput();
    }

    default boolean supportsToolChoiceSpecific() { return false; }

    default int getContextWindowSize() { return 0; }
}
```

`supportsNativeStructuredOutputWithTools()` 的默认实现是"委托前者"，而它的 javadoc 记录了一个真实踩过的坑：部分 OpenAI 兼容厂商会优先满足 `response_format` 约束，直接吐结构化 JSON，**跳过工具调用整个 ReAct 循环**。所以这两个标志位必须能分开设置。

#### ChatModelBase

抽象基类只做两件事：给四个能力位提供 `protected` setter，以及把 `stream` 焊死成带追踪的壳。

```java
@Override
public final Flux<ChatResponse> stream(
        List<Msg> messages, List<ToolSchema> tools, GenerateOptions options) {
    return TracerRegistry.get()
            .callModel(this, messages, tools, options, () -> doStream(messages, tools, options));
}

protected abstract Flux<ChatResponse> doStream(
        List<Msg> messages, List<ToolSchema> tools, GenerateOptions options);
```

能力位在基类里是装箱的 `Boolean` 字段而不是 `boolean`，语义是"三态"：未设置时回落到接口默认值（`false` / `0`），设置过就以设置为准。`supportsNativeStructuredOutputWithTools()` 的三态回落尤其要注意——只有在完全没设置时才委托给 `supportsNativeStructuredOutput()`，一旦显式设成 `false`，即使 `nativeStructuredOutput` 是 `true` 也不会被覆盖。

#### Formatter

`Formatter<TReq, TResp, TParams>` 是报文翻译层，三个类型参数分别是"厂商请求消息""厂商响应对象""厂商请求参数 builder"。

```java
public interface Formatter<TReq, TResp, TParams> {
    List<TReq> format(List<Msg> msgs);
    default List<TReq> format(List<Msg> msgs, GenerateOptions options) { return format(msgs); }
    ChatResponse parseResponse(TResp response, Instant startTime);
    void applyOptions(TParams paramsBuilder, GenerateOptions options, GenerateOptions defaultOptions);
    void applyTools(TParams paramsBuilder, List<ToolSchema> tools);
    default void applyTools(TParams b, List<ToolSchema> tools, String baseUrl, String modelName) {
        applyTools(b, tools);
    }
    default void applyToolChoice(TParams paramsBuilder, ToolChoice toolChoice) { }
    default void applyToolChoice(TParams b, ToolChoice c, String baseUrl, String modelName) {
        applyToolChoice(b, c);
    }
}
```

两个"带 `baseUrl` / `modelName`"的重载是整个接口里最有信息量的部分：它们的用途是让同一个 Formatter 在**同一份 wire 协议、不同托管方**之间做兼容裁剪——比如去掉某些代理网关不认的 `strict` 字段，或者在不支持命名 `tool_choice` 的端点上优雅降级。这就是为什么它能同时服务官方端点和第三方兼容端点，而不需要两份 Formatter。

`AbstractBaseFormatter` 提供六个厂商共享的那部分：从 `Msg` 里抽 `TextBlock`（过滤 `ThinkingBlock`）、检测媒体块、拼 role label、共享一个 `ObjectMapper`。

### Credential Layer

`core/credential` 只有 6 个类，其中 3 个是厂商凭证（`DeepSeekCredential`、`KimiCredential`、`XAICredential`），实际是"预置 apiKey + baseUrl + modelName 的便捷装配器"，不是鉴权框架。

`CredentialBase` 的接口暴露了一个**尚未落地**的能力：

```java
public abstract class CredentialBase {
    public abstract Class<? extends ChatModelBase> getChatModelClass();

    public Mono<List<ModelCard>> listModels() {
        return Mono.error(new UnsupportedOperationException(
                "listModels is not implemented yet; concrete model discovery is provided by a "
                        + "future ChatModelBase.listModels hook"));
    }
}
```

配套的 `ModelCard` 是 `record(modelName, displayName, contextSize)`，javadoc 直接写它是 "a minimal placeholder so `CredentialBase#listModels()` has a return type"。

这一点必须和文档站对齐着看，因为文档站画的是相反的图（见本文末尾的 Doc-Site Calibration 一节）：源码里 **`ChatModelBase implements Model`，与 `CredentialBase` 没有任何继承关系**，唯一的联系是 `getChatModelClass()` 这个从凭证到模型类的**单向映射**。

## Resolution And Caching

一个 `dashscope:qwen-plus` 字符串变成实例，逻辑全在这里：四层解析顺序、三态缓存策略、并发与失败语义。

### Model Registry

`ModelRegistry` 是纯静态状态的单例（511 行，全部 `static`），承担"字符串 → 模型实例"的全部职责。

#### Resolution Order

解析顺序在 javadoc 里只有一行，但落地时每一层都有边界：

```java
public static Model resolve(String modelId, ModelCreationContext context) {
    String trimmed = modelId.trim();
    Model named = namedModels.get(trimmed);
    if (named != null) {
        return named;
    }

    ModelCacheKey cacheKey = cacheKey(trimmed, context);
    if (cacheKey == null) {
        return create(trimmed, context);
    }
    // 同 key 并发首次解析共享一次创建；失败不写缓存
}

private static Model create(String trimmed, ModelCreationContext context) {
    ProviderEntry entry = findMatchingUserEntry(trimmed);
    ModelProvider provider = entry == null ? findServiceProvider(trimmed, context) : null;
    // entry 优先于 SPI；两者都没有就抛 IllegalArgumentException
}
```

四层依次是：

1. **`namedModels`**：`register(name, model)` 注册的实例，精确字符串命中，**不参与缓存**，永远返回同一个对象。
2. **缓存**：仅当缓存身份规则允许（下一节）。
3. **`userFactories`**：`registerFactory(regex, factory)` 注册的正则工厂。`Pattern.matches` 对**完整 modelId** 生效，且**最新注册者优先**（内部是 `add(0, ...)`）。
4. **SPI providers**：`ServiceLoader` 发现 `META-INF/services/io.agentscope.core.model.spi.ModelProvider`，先试 context classloader 再试注册表自身的 classloader，去重后**第一个 `supports` 命中的胜出**，若多于一个命中只 `log.warn` 然后继续用第一个。

`registerFactory` 的驱逐顺序藏着一个并发细节：

```java
userFactories.add(0, new ProviderEntry(pattern, factory));
resolvedCache.keySet().removeIf(key -> pattern.matcher(key.modelId()).matches());
```

注释解释了为什么必须先 add 再 evict：`resolve` 是"先发布缓存条目、再查 factory"，所以一个并发跑到 `add` 之前、已按旧 factory 创建并发布缓存的解析，会在 `evict` 这一步被清掉；反过来先 evict 再 add 就会漏掉这个竞态窗口。被驱逐的实例**不会被关闭**——注册表不拥有它们。

#### Cache Identity

缓存键不是 `modelId` 一个维度，而是一套刻意的保守规则：

```java
private static ModelCacheKey cacheKey(String modelId, ModelCreationContext context) {
    if (context.isEmpty()) {
        return new ModelCacheKey(modelId, "legacy");
    }
    if (context.getCachePolicy() == CachePolicy.DISABLED
            || context.getCachePolicy() == CachePolicy.DEFAULT) {
        return null;
    }
    String cacheId = context.getCacheId();
    if (cacheId != null) {
        return new ModelCacheKey(modelId, "explicit:" + cacheId);
    }
    if (context.hasOpaqueCacheInputs()) {
        throw new IllegalArgumentException(
                "ModelCreationContext cachePolicy(ENABLED) with options or components "
                        + "requires an explicit cacheId");
    }
    return new ModelCacheKey(modelId, "standard:" + standardContextFingerprint(context));
}
```

四条规则合起来是一句话：**只有能被安全比较的上下文才允许进缓存**。

- 空上下文 → 只按 `modelId` 缓存，保持旧行为。
- 非空上下文 + `DEFAULT`/`DISABLED` → **根本不缓存**。这是默认值，所以"带 per-request 上下文"天然不复用实例。
- `ENABLED` + 显式 `cacheId` → 以 `cacheId` 为准，适用复杂上下文。
- `ENABLED` 但带 `options`/`components` 且没给 `cacheId` → **直接抛错**，而不是猜。理由是这些对象不透明，深比较或 `hashCode()` 都不可靠。

标准指纹只拼五个 provider 中立字段：`apiKeySha256`、`baseUrl`、`endpointPath`、`stream`、`enableThinking`。注释明确说：**API key 永不明文进键**，但这个摘要不是安全边界，只是避免日志和 heap dump 里意外出现明文。

#### Concurrency And Failure

并发语义由 `ConcurrentHashMap<ModelCacheKey, CompletableFuture<Model>>` 承载，配一把只用于"发布 + 依赖登记"的 `creationLock`——**factory 创建和 `join` 都在锁外**，所以慢 provider 不会阻塞其他模型解析。

三条行为值得记住：

- **同键并发首解析共享一次创建**，后来者 `awaitCached` 等同一个 future。
- **失败不入缓存**：`resolvedCache.remove(cacheKey, pending)` 后 `completeExceptionally`，等待者看到这个错误，**后来的调用者会重新尝试创建**。
- **递归解析检测**：`awaitCached` 沿 "creator → 正在等谁" 的链走，如果发现当前线程就是链条上的创建者，直接抛 `IllegalStateException("Recursive resolution of model id while it is being created")`，把死锁变成可诊断的异常。

另外两个辅助方法值得知道：`canResolve(modelId[, ctx])` 不创建实例只判断能否解析；`reset()` 清空 named / factories / cache 并 `reloadProviders()`（把 `serviceProviders` 置空，下次按当前 classloader 重新发现），主要给测试用。

## Wiring To Vendors

注册表负责找谁，这一节负责装成什么形状：十个内置 provider 的匹配规则，以及四个兼容厂商如何共用同一份 OpenAI wire。

### Provider Matrix

`extensions-model` 下每个模块都注册一个 `ModelProvider`，`providerId` 是对外可见的名字。十个内置 provider 的匹配规则与自动装配参数：

| providerId | 匹配 pattern | 凭证来源 | baseUrl |
| :--- | :--- | :--- | :--- |
| `openai` | `openai:.+` | `OPENAI_API_KEY` | 默认 `https://api.openai.com/v1` |
| `openai-official` | `openai-official:.+` | `OPENAI_API_KEY` | 取 `OPENAI_BASE_URL`，**无默认**（空则用 SDK 自带） |
| `deepseek` | `deepseek:.+` | `DEEPSEEK_API_KEY` | `https://api.deepseek.com` |
| `dashscope` | `dashscope:.+` 或裸 `qwen.+` | `DASHSCOPE_API_KEY` | `https://dashscope.aliyuncs.com` |
| `glm` | `glm:.+` | `GLM_API_KEY` 或 `ZHIPUAI_API_KEY` | `https://open.bigmodel.cn/api/paas/v4` |
| `kimi` | `kimi:.+` | `MOONSHOT_API_KEY` 或 `KIMI_API_KEY` | `https://api.moonshot.cn/v1` |
| `minimax` | `minimax:.+` | `MINIMAX_API_KEY` | `https://api.minimaxi.com/v1` |
| `anthropic` | `anthropic:.+` | `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN` | 独立 wire |
| `gemini` | `gemini:.+` | `GEMINI_API_KEY` | 独立 wire |
| `ollama` | `ollama:.+` | 无（本地） | `OLLAMA_BASE_URL`，默认 `http://localhost:11434` |

`dashscope` 是唯一允许省略前缀的 provider：裸 `qwen-plus` 也能命中，因为 pattern 是 `dashscope:.+` **或** `qwen.+`。

所有 provider 的 `create` 都是同一套顺序：`context.getApiKey()` 优先，回落到环境变量，**两者都没有就抛 `IllegalStateException`**；`modelName` 从 id 里剥掉前缀；`stream` 默认 `true`。异常在 `ModelRegistry.create` 里被包成 `IllegalArgumentException("Failed to create model for id: ...")`，所以"少配一个环境变量"的表现是解析期报错，不是请求期 401。

上面那张表只讲了"怎么匹配、从哪拿凭证"。真正决定**请求形状**的是另一组字段，按 provider 逐个核对如下（前两列是编译期就确定的默认，窗口一列是运行时会不会自己查表）：

| providerId | 模型类 / wire | native 结构化输出 | 命名 `tool_choice` | 窗口大小来源 |
| :--- | :--- | :--- | :--- | :--- |
| `openai` | `OpenAIChatModel`／Chat Completions | **true**（未显式设置时默认开） | 仅默认 baseUrl 上为 true | 查 `ModelContextWindows.OPENAI` |
| `openai-official` | `OpenAIResponsesChatModel`／Responses API | **true + withTools 也 true**（`applyNativeStructuredOutputDefaults()`） | 恒 true | **不查表**，只认显式 `contextWindowSize` |
| `dashscope` | `DashScopeChatModel` | builder 可覆盖；不覆盖则回落接口默认 **false** | `!enableThinking`——**开思考就没有命名 tool_choice** | 只认显式选项 |
| `deepseek` / `glm` / `kimi` / `minimax` | 共用 `OpenAIChatModel` | **false**（显式关，走合成 `generate_response`） | 仅默认 baseUrl 上为 true | 查各自前缀表 |
| `anthropic` | `AnthropicChatModel`／独立 wire | 默认 false | 恒 true | 只认显式选项 |
| `gemini` | `GeminiChatModel`／独立 wire | 默认 false | 恒 true | 只认显式选项 |
| `ollama` | `OllamaChatModel` | 默认 **true**，但 withTools 默认 **false** | 恒 true | 只认显式选项 |

两处值得单独记：

- **`dashscope` 的命名 `tool_choice` 与思考模式互斥**——`supportsToolChoiceSpecific()` 的实现就是 `!Boolean.TRUE.equals(enableThinking)`。同一个模型开不开 `enableThinking`，会让结构化输出第三步走硬约束还是走注入提示，这是"结构化输出突然退化成提示词重试"最常见的原因。
- **只有 `openai` 与兼容四家会自己查窗口表**，其余六家不查：它们的 `getContextWindowSize()` 恒为 `0`，压缩阈值直接落到 160k 兜底（见 [Context Window Discovery](#context-window-discovery)）。

### One Wire, Many Formatters

`deepseek` / `glm` / `kimi` / `minimax` 四家没有自己的 HTTP 客户端和模型类，也不是独立模块——它们在 `agentscope-extensions-model-openai` 的 `compat/` 包下，每家只有三个文件：`XxxFormatter`、`XxxMultiAgentFormatter`、`XxxModelProvider`（4 × 3 = 12 个文件）。装配时统一走 `OpenAIChatModel`：

```java
OpenAIChatModel.Builder builder =
        OpenAIChatModel.builder().apiKey(apiKey).modelName(modelName).stream(stream)
                .baseUrl(baseUrl)
                .endpointPath(endpointPath)
                .formatter(new DeepSeekFormatter())
                .nativeStructuredOutput(false)
                .supportsToolChoiceSpecific(DEFAULT_BASE_URL.equals(baseUrl))
                .contextWindowSize(
                        ModelContextWindows.lookup(modelName, ModelContextWindows.DEEPSEEK));
```

这段是"兼容厂商该怎么接"的样板，三个决定值得抄：

- **`nativeStructuredOutput(false)`**：兼容端点对 `response_format` + `json_schema` 的支持参差，默认关掉，走合成的 `generate_response` 工具。
- **`supportsToolChoiceSpecific` 只在官方 baseUrl 上开**：自建代理常常不认命名的 `tool_choice`。
- **`contextWindowSize` 查本地表**：兼容端点的 `/models` 不返回窗口大小，只能靠 `ModelContextWindows` 前缀表兜。

另外，`ModelCreationContext` 里放入自定义 `Formatter` 组件会**压过** provider 的默认 Formatter（各家 javadoc 都写了这条），所以想用 MultiAgent 形态只需要换一个组件，不用改 provider。

对比 `openai` 与 `openai-official` 两个 provider，差异是**wire 协议**而不是厂商：

- `openai` → Chat Completions，`nativeStructuredOutput(true)`，构造器里塞 `OpenAIChatFormatter`。
- `openai-official` → 官方 SDK 的 Responses API（`OpenAIResponsesChatModel` + `ResponseCreateParams`，依赖 `openai-java` 包），builder 的 `applyNativeStructuredOutputDefaults()` 把两个标志位**都设成 `true`**，并且**不做窗口查表**——只接受显式 `contextWindowSize` 选项。

最后一条是有代价的：不显式传窗口大小，`getContextWindowSize()` 就是 `0`，压缩中间件会退回 160k 兜底（见 [Context Window Discovery](#context-window-discovery)）。

`dashscope` 是唯一还要多一层判定的：同一家 API 下有多模态与纯文本两套端点，`EndpointType` 枚举（`AUTO` / `TEXT` / `MULTIMODAL`）可以显式覆盖按模型名自动探测的结果。`anthropic`、`gemini`、`ollama` 则各有独立客户端与报文结构，不复用 OpenAI wire。

把这一节的十家厂商压成一张协议栈，也就看清了扩展边界——十条路只有两层是各家自己的，其余六层共享：

<div style="text-align: center;">

![](./img/model-stack-layers.svg)

</div>

<p style="text-align: center;">图 2. 模型层协议栈：六层里只有第 3 层（Provider 选模型类、开能力位）与第 5 层（Formatter 定报文形状、按端点裁剪）随厂商变；解析缓存、追踪、出网与重试全部共享。所以「新增一家厂商 = 写一个 Formatter + 写一个 Provider」。</p>

## Per-Request Shape

一次请求长什么样取决于三件事：`GenerateOptions` 里放了什么、四个能力位怎么开、模型窗口知不知道。三者叠加才决定最终报文。

### Generation Options

`GenerateOptions`（903 行）是模型层最大的值对象，一次请求的所有可调项都在这里。按用途分四组：

- **连接**：`apiKey` / `baseUrl` / `endpointPath` / `modelName` / `stream` / `executionConfig`
- **采样**：`temperature` / `topP` / `topK` / `maxTokens` / `maxCompletionTokens` / `seed` / `frequencyPenalty` / `presencePenalty`
- **推理**：`thinkingBudget` / `reasoningEffort` / `cacheControl` / `parallelToolCalls`
- **协议扩展**：`toolChoice` / `responseFormat` / `additionalHeaders` / `additionalBodyParams` / `additionalQueryParams`

合并语义是 `GenerateOptions.mergeOptions(primary, fallback)`：**primary 优先，逐字段回退**。这个方向很关键——per-request 传进来的选项永远压过 provider 默认值和 agent 级配置。

`ToolChoice` 是 sealed interface，四个 record 穷尽所有可能：

```java
public sealed interface ToolChoice
        permits ToolChoice.Auto, ToolChoice.None, ToolChoice.Required, ToolChoice.Specific {
    record Specific(String toolName) implements ToolChoice {
        public Specific {
            if (toolName == null || toolName.isBlank()) {
                throw new IllegalArgumentException("toolName must not be blank");
            }
        }
    }
}
```

`ResponseFormat` 三型 `text()` / `jsonObject()` / `jsonSchema(JsonSchema)`，序列化成 `type` + `json_schema`；`JsonSchema` 带 `strict`，这也是兼容厂商最容易不认的字段之一（所以才需要 Formatter 的 provider 探测重载去裁掉它）。

### Capability Flags And Structured Output

四个能力位不是文档里的注脚，它们直接改变 `ReActAgent` 发出的请求形状。按消费顺序：

1. **有没有工具在场 + `supportsNativeStructuredOutputWithTools()`** → 决定用原生 `response_format(json_schema)`，还是合成一个 `generate_response` 工具让模型"调工具"来产出结构化结果。
2. **模型是否自愿调了这个工具** → 没调就进强制路径。
3. **`supportsToolChoiceSpecific()`** → `true` 发硬约束 `tool_choice: {type: function, function: {name: generate_response}}`；`false` 退回注入一条提示消息（`StructuredOutputReminder.PROMPT`）。
4. **强制次数上限 3**。超过之后 `log.warn` 然后**不带结构化数据地结束**这一轮，不会无限重试。

`ReActAgent` 自己的 `supportsToolChoiceSpecific()` 是 `model` 与 `fallbackModel` 的**合取**：只要降级链上有一个不认命名 `tool_choice`，整体就走提示词路径，避免主模型成功、降级时 400。

`StructuredOutputReminder` 两个值分别是 `TOOL_CHOICE`（默认，第二轮才硬约束）和 `PROMPT`（legacy，注入提醒消息重试）。前者更省 token，后者兼容性更好。

### Context Window Discovery

`ModelContextWindows` 维护 8 张前缀表（`DASHSCOPE` / `OPENAI` / `DEEPSEEK` / `GLM` / `MINIMAX` / `KIMI` / `ANTHROPIC` / `GEMINI`），查表逻辑是"小写前缀匹配、最长前缀优先、无命中返回 0"：

```java
public static int lookup(String modelName, Map<String, Integer> knownModels) {
    String lower = modelName.toLowerCase();
    int bestLen = 0;
    int bestValue = 0;
    for (Map.Entry<String, Integer> entry : knownModels.entrySet()) {
        String prefix = entry.getKey();
        if (lower.startsWith(prefix) && prefix.length() > bestLen) {
            bestLen = prefix.length();
            bestValue = entry.getValue();
        }
    }
    return bestValue;
}
```

这解释了为什么 `ModelContextWindows` 必须**按厂商分开传表**：前缀是跨厂商会撞的（同一个 `claude-` 前缀在别的表里没有意义），而 `lookup` 本身不带厂商信息。

窗口大小的唯一实际消费者是压缩中间件。`CompactionMiddleware.resolveEffectiveConfig()` 的分支值得完整记住：

- `triggerTokens` 显式配了 → 用它，不做任何推导。
- `triggerTokens == 0` 且 `contextWindow > 0` → `contextWindow - reserved`（默认保留 20k）；结果为非正数时取 `max(1, contextWindow / 2)` 并 warn。
- `triggerTokens == 0` 且 `contextWindow == 0`（模型没报窗口）→ **`CompactionConfig.FALLBACK_TRIGGER_TOKENS`，即 160_000**。
- `keepTokens == -1` 且窗口未知 → 有效保留量算成 `0`，实现回落到 `keepMessages`（默认 20 条）。

所以"给模型配上准确的 `contextWindowSize`"不是可选项：配错或漏配，压缩要么过早触发（浪费摘要调用），要么在 160k 之后才动（对 32k 窗口的模型已经来不及）。压缩本身的策略在 [Context.md](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md) 展开。

## Wire, Faults, And Usage

报文交给谁发、发不出去怎么判定、回来了带什么账——这是模型层的最后一公里。

### Transport Layer

出网被抽成 `HttpTransport` SPI，两个实现：`JdkHttpTransport`（默认，基于 `java.net.http`）和 `OkHttpTransport`。选择由 `HttpTransportFactory` 管：`getDefault()` 懒建 JDK 实现并登记 JVM shutdown hook 清理，`setDefault` / `register` 可以替换或托管自定义实现。DashScope 的 builder 有一条约定：**只设 `proxy()` 时自动切到 OkHttp**，因为 JDK 客户端配代理更啰嗦。

`HttpTransportConfig` 的四个超时默认值，是整个模型层最容易踩的一组数字：

| 参数 | 默认值 | 语义 |
| :--- | :--- | :--- |
| `connectTimeout` | 30s | 建连 |
| `readTimeout` | 5min | 单次读 |
| `responseTimeout` | 5min | 请求开始到**首个流式分片** |
| `streamIdleTimeout` | 5min | **分片之间的空闲** |
| `writeTimeout` | 30s | 写请求体 |

`streamIdleTimeout` 是长思考模型的实际约束：模型在 reasoning 阶段几十秒不吐 token 是正常的，但连续 5 分钟没有任何分片就会判超时。要跑更长的思考，调这个而不是 `readTimeout`。

另有整套 WebSocket 传输（`WebSocketTransport` / `JdkWebSocketTransport` / `OkHttpWebSocketTransport` / `WebSocketConnection` / `WebSocketTransportConfig`），面向双向流式与实时场景，与 HTTP 路径共用同一套配置风格。

异常分三层：`ModelException`（带 `modelName` / `provider`，用于包装超时等语义错误）、`ModelHttpException`（可空 `statusCode`，`isRetryableHttpStatus()` 判 429/5xx）、`HttpTransportException`（`isRetryable()` 同样看 429/5xx）。分三层的理由是重试判定要能区分"厂商返回了错误码"和"连接层失败"。

### Timeout And Retry

超时与重试的配置对象是 `ExecutionConfig`，六个字段：`timeout` / `maxAttempts` / `initialBackoff` / `maxBackoff` / `backoffMultiplier` / `retryOn`。

两套标准预设：

```java
public static final ExecutionConfig MODEL_DEFAULTS =
        builder()
                .timeout(Duration.ofMinutes(5))
                .maxAttempts(3)
                .initialBackoff(Duration.ofSeconds(2))
                .maxBackoff(Duration.ofSeconds(30))
                .backoffMultiplier(2.0)
                .retryOn(RETRYABLE_ERRORS)
                .build();

public static final ExecutionConfig TOOL_DEFAULTS =
        builder().timeout(Duration.ofMinutes(5)).maxAttempts(1).build();
```

`MODEL_DEFAULTS` 的退避被刻意调高（2s 起、30s 封顶），javadoc 给的理由是高并发场景下的 429。`TOOL_DEFAULTS` 只有一次尝试——**工具不自动重试**，因为工具调用可能带副作用，重放比失败更危险。

优先级链是 `per-request > agent-level > component-defaults > system-defaults`，由 `ExecutionConfig.mergeConfigs(primary, fallback)` 逐参数回退实现。`Toolkit.callTools` 用的是 `agentExecutionConfig` 叠 `toolkit config` 叠 `TOOL_DEFAULTS`；模型侧则由 `ModelUtils.ensureDefaultExecutionConfig` 在 options 为 `null` 或 `executionConfig` 为 `null` 时补 `MODEL_DEFAULTS`。

#### Error Classification

`isRetryableError` 的顺序决定了什么算"可重试"：

```java
private static boolean isRetryableError(Throwable error) {
    if (error instanceof HttpTransportException hte) {
        return hte.isRetryable();
    }
    if (error instanceof ModelHttpException mhe && mhe.getStatusCode() != null) {
        return mhe.isRetryableHttpStatus();
    }
    if (error instanceof TimeoutException) {
        return true;
    }
    if (error instanceof IOException) {
        return true;
    }
    Throwable cause = error.getCause();
    if (cause != null && cause != error) {
        return isRetryableError(cause);
    }
    return false;
}
```

两个边界容易被误读：

- **`ModelHttpException` 没有 `statusCode` 时必须继续往下走**，不能当成永久性客户端错误。代码注释点出了对应的 issue：流式传输失败被包成 `OpenAIException` 时没有状态码，若在这里判死，会把可重试的网络故障变成直接失败。
- **未知错误默认不重试**。javadoc 的原话是 "to avoid hiding issues"，宁可把不认识的错误抛给上层，也不静默重试。

#### The Retry Gate

最值得单独讲的一段：重试只在"还没有吐出可见内容"之前发生。

```java
responseFlux =
        Flux.defer(() -> {
            AtomicBoolean emittedVisibleContent = new AtomicBoolean(false);
            return source.doOnNext(response -> {
                        if (hasVisibleContent(response)) {
                            emittedVisibleContent.set(true);
                        }
                    })
                    .retryWhen(Retry.backoff(retryCount, effectiveInitialBackoff)
                            .maxBackoff(effectiveMaxBackoff)
                            .jitter(0.5)
                            .filter(error -> {
                                if (emittedVisibleContent.get()) {
                                    if (effectiveRetryOn.test(error)) {
                                        LOG.warn("Skipping retry of retryable error because "
                                                + "visible content was already emitted ...");
                                    }
                                    return false;
                                }
                                return effectiveRetryOn.test(error);
                            }));
        });
```

三个实现细节：

- **标志位建在 `defer` 里**，所以每次订阅（每次模型调用）拿到全新的标志位，但在同一次调用的多次重试尝试之间保持——这正是"本次调用是否已经出过内容"的语义。
- **"可见内容"的判定是 `content` 列表非空**，包含文本、thinking、工具调用增量。也就是说**思考块也算可见内容**：一旦开始流式思考，后面再失败也不会重订阅。
- **跳过重试是 `warn` 而不是静默**：这是排查"为什么没有自动重试"的第一个线索。

不这样做的后果注释写得很直白：重订阅会重发请求，下游会看到"半截响应 + 重试响应"拼在一起的重复内容。

`retryCount = maxAttempts - 1`；当 `initialBackoff` / `maxBackoff` / `retryOn` 为 `null` 时，`ModelUtils` 自己还有一层兜底（1s / 10s / 任意错误），但这层在正常路径上不会生效——`MODEL_DEFAULTS` 已经把三个值都填了。

**一个已知的配置空转**：`backoffMultiplier` 在 `core` 里只有 getter 和 merge 逻辑，没有任何消费者。实际退避倍率由 Reactor 的 `Retry.backoff` 固定为 2 倍，指数上限靠 `maxBackoff`。所以设 `backoffMultiplier(3.0)` 不会有任何效果，需要更慢的退避只能直接调 `initialBackoff` / `maxBackoff`。

### Usage Accounting

`ChatResponse` 是流的最小单元：`id` / `content(List<ContentBlock>)` / `usage(ChatUsage)` / `metadata(Map<String, Object>)` / `finishReason(String)`。流式响应里**只有最后一帧带 `usage`**，中间帧只有增量内容，这是各家 API 的共性。

`ChatUsage` 的字段覆盖了目前主流计费维度：`inputTokens` / `outputTokens` / `cachedTokens` / `cacheCreationTokens` / `reasoningTokens` / `toolUsePromptTokens` / `totalTokens`，以及 `time`（`double`，**单位是秒**，由 `parseResponse` 用 `Instant startTime` 算出）。注意 `time` 是本地测得的墙钟时间，不是厂商返回的耗时。

`finishReason` 是自由字符串，各家写法不统一（`stop` / `length` / `MAX_TOKENS` / `tool_calls` / `incomplete`），所以有一个专门的解释器：

```java
public static boolean indicatesOutputLimit(
        String finishReason, Map<String, Object> responseMetadata) {
    if ("length".equalsIgnoreCase(finishReason)
            || "max_tokens".equalsIgnoreCase(finishReason)) {
        return true;
    }
    if (!"incomplete".equalsIgnoreCase(finishReason)) {
        return false;
    }
    String incompleteReason = Objects.toString(
            responseMetadata == null ? null
                    : responseMetadata.get("openai.response.incomplete_reason"), null);
    return "max_output_tokens".equalsIgnoreCase(incompleteReason);
}
```

`FinishReasons` 是 v2.0.5 新增的类（v2.0.4 没有），消费方是 `ConversationCompactor`（判断压缩摘要是否被截断）和 `MemoryConsolidator`（判断记忆合并输出是否被截断）。设计上有一处值得学的克制：**缺失或无法识别的 `finishReason` 一律不算截断**，宁可漏判也不误判——误判会触发无意义的重试，而漏判只是让摘要短一点。

## Calibration And Extension

官方文档站有几处与源码不符，新增厂商也有固定套路；放最后一节，作为读完再动手的核对清单。

### Doc-Site Calibration

官方文档站 `building-blocks/model.md` 有几处和源码不一致，整理成对照表，避免照着文档写出跑不通的代码：

| 文档站说法 | 源码事实 |
| :--- | :--- |
| 树形图画成 `CredentialBase └── ChatModelBase` 继承关系 | `ChatModelBase implements Model`，与 `CredentialBase` **无继承关系**；只有 `getChatModelClass()` 单向映射 |
| "从一个凭证出发，可以通过 `listModels()` 获取该提供商支持的模型列表" | `CredentialBase.listModels()` 默认 `Mono.error(UnsupportedOperationException)`，`ModelCard` 是占位 record，注释写明等未来的 `ChatModelBase.listModels` hook |
| 只讲"显式 builder"和"Spring Boot 配置"两条路 | 真正的主干是 `ModelRegistry` 的四层解析 + 三态 `CachePolicy` + "失败不缓存"，文档未提 |
| 未提能力位 | 四个 `default` 方法默认"不支持"，直接决定结构化输出走原生还是合成工具、强制调用走 `tool_choice` 还是提示词 |
| 未提窗口发现 | `ModelContextWindows` 8 张前缀表 + 未命中返回 0 → 压缩退回 160k 兜底；`openai-official` 不查表 |

文档站与源码**一致**的部分也顺便确认过：6 个 artifact 的模块表、SPI 自动发现、`provider:model` 字符串用法、各 provider 的环境变量名、2.0.5 起的两个默认模型名（`claude-sonnet-5-5`、`gemini-3.8-flash`）、`agentscope.<provider>.*` 的配置形态。

### Adding A Provider

新增一家厂商的最小路径（以"兼容 OpenAI wire"为前提）：

1. **写 Formatter**：继承 `AbstractBaseFormatter`，实现 `format` / `parseResponse` / `applyOptions` / `applyTools`。若该厂商有不认的字段（`strict`、命名 `tool_choice`、`parallel_tool_calls`），覆盖带 `baseUrl` 的重载做裁剪。
2. **写 `ModelProvider`**：`providerId()` 返回前缀名，`supports()` 用 `Pattern.matches` 对完整 id，`create()` 里按"context 优先、环境变量兜底"取 key，并显式设置四个能力位与 `contextWindowSize`。
3. **注册 SPI**：`META-INF/services/io.agentscope.core.model.spi.ModelProvider` 写全类名。多个 provider 同时命中只会 warn 并使用第一个，所以 pattern 要尽量窄。
4. **补窗口表**：往 `ModelContextWindows` 加一张表，或用 `contextWindowSize` 选项显式传入。**不要留给默认值 0**，否则压缩阈值会落到 160k。
5. **决定重试语义**：如果厂商对 429 的语义特殊（比如返回 200 + 错误体），在 `create` 里包一层让它抛 `ModelException` 并带上可重试标记，别让未知异常落到"默认不重试"分支。

## Not Verified

以下三处是本册写得最用力、但也最需要你自己复核的地方：

1. **能力位矩阵是"默认值快照"**：表里的 true/false 来自 v2.0.5 各类的默认与 provider 显式设置，**没有逐家在真实端点上打过请求验证**。厂商侧随时可能改变 `json_schema` 支持范围，跑之前建议用最小请求实测一次。
2. **`dashscope` 的 `enableThinking` 与命名 `tool_choice` 互斥**只从 `supportsToolChoiceSpecific()` 的实现读到，未验证"开思考 + 结构化输出"在同一请求里是否真的全部退化为提示词路径（中间还有 `ReActAgent` 对 primary/fallback 取合取这一步）。
3. **`backoffMultiplier` 是空转配置**的结论基于全包 grep（只有 getter 与 merge），未排除框架外（如 Spring Boot 自动配置）有消费者；若你在 starter 里见过它生效，请以实测为准。

## Links

- [`Execution.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)：Agent 执行循环、超时预算与模型失败转移
- [`Context.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md)：上下文窗口、压缩触发与保留策略
- [`Memory.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)：`MemoryConsolidator` 如何消费 `FinishReasons` 判断摘要截断
- [`Message.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Message.md)：`Msg` 与 `ContentBlock`，Formatter 的输入输出
- [`Tool.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md)：`ToolSchema` 的生产端与 `Toolkit` 的执行侧重试
- [`AgentScopeJava.md`](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：本子系统总览与阅读顺序
- [Spring Boot 装配](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md?id=spring-boot-auto-configuration)：`BuilderCustomizer` 是模型 starter 唯一的扩展点

## References

- AgentScope Java v2.0.5 源码：`agentscope-core/src/main/java/io/agentscope/core/model/`（`Model`、`ChatModelBase`、`ModelRegistry`、`GenerateOptions`、`ExecutionConfig`、`ModelContextWindows`、`FinishReasons`、`transport/`）
- AgentScope Java v2.0.5 源码：`agentscope-extensions/agentscope-extensions-model/`（`openai`、`openai-official`、`dashscope`、`anthropic`、`gemini`、`ollama`）
- AgentScope 文档站：<https://java.agentscope.io/v2/zh/docs/building-blocks/model>
- Reactor 参考文档，`Retry.backoff`：<https://projectreactor.io/docs/core/release/api/reactor/util/retry/Retry.html>
