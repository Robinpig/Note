## Introduction

[Spring AI](https://spring.io/projects/spring-ai) 是 Spring 生态的 LLM 应用框架：把模型调用、提示词、工具、会话记忆、检索与可观测性做成可替换的抽象，让 Java 应用像使用 `JdbcTemplate` 一样接入大模型。它遵循 Spring 的 POJO、依赖注入与自动配置习惯，而不是 LangChain 的 Java 移植。

> **版本基线：Spring AI 2.1.x（Maven Central 最新 2.1.1；本库源码级结论基于 `v2.1.0` tag，commit `53489c3`），配套 Spring Boot 4.2.1、Spring Framework 7.1.1、Jackson 3.1.9。** 1.1.x 是 Boot 3.5 的维护线，API 与配置前缀和 2.x 不兼容。本页是枢纽与快速对照，逐类源码分析、真实片段与迁移清单见下方 SpringAI 子树各页。

与 [LangChain4j](/docs/CS/AI/LLM/LangTool/LangChain4j.md) 的分工：LangChain4j 用 `AiServices` 动态代理把接口变成 Agent；Spring AI 2.x 把一条请求拆成**可组合的 advisor 链**，更接近 Spring AOP / WebFilter 的拦截器模型。从 1.x 升上来的读者先记住三个反直觉点：

- **工具循环不在 `ChatModel` 里，而在 `ChatClient` 的 `ToolCallingAdvisor` 里。** 直接 `chatModel.call(prompt)` 只把工具定义发给模型并返回带 tool call 的响应，**不会执行工具**。
- **`call()` / `stream()` 不调用模型**，它们只选择同步或流式并组装 advisor 链；真正发起调用发生在 `content()` / `chatResponse()` / `entity()` 等终端方法。
- **`ChatMemory` / `MessageChatMemoryAdvisor` 自 2.1.0 起弃用**（`@Deprecated(forRemoval = true)`），改用事件日志式的 `SessionService` 与 Session Advisors。

## Architecture

<div style="text-align: center;">

![Spring AI 2.1 ChatClient 请求管线与 Advisor 顺序](img/ai-2x-request-pipeline.svg)

</div>

<p style="text-align: center;">图 1. Spring AI 2.1 ChatClient 请求管线与 Advisor 顺序：入口方法、按 order 嵌套的 advisor 链、工具循环与会话记忆的层级，以及四条旁路依赖。</p>

Spring AI 2.1 的骨架是一条主链加四条旁路：应用只碰 `ChatClient`；`ChatClient` 把请求封装成 `ChatClientRequest` 交给 advisor 链；链尾由 `ChatModelCallAdvisor` / `ChatModelStreamAdvisor` 真正调用模型；工具循环、会话、RAG、可观测性全部以 advisor 或旁路组件的形式挂在链上。

| 概念 | 2.x 职责 |
| :-- | :-- |
| `ChatClient` | 面向应用的 fluent API 入口：prompt 模板、advisor 链、工具、结构化输出 |
| `ChatModel` | 可移植的模型调用抽象，各厂商一个实现（OpenAI、Anthropic、Ollama 等） |
| `ChatClientRequest` / `Advisor` | 请求上下文与拦截器接口；`CallAdvisor` / `StreamAdvisor` 分同步与流式 |
| `ChatOptions` | 模型参数（model、temperature、maxTokens…），运行时覆盖默认值 |
| `SessionService` | 2.x 会话存储：事件日志 + 压缩边界，取代 `ChatMemory` |
| `ToolCallback` / `ToolCallingManager` | 显式工具定义与执行循环、限额、人工确认 |
| `VectorStore` | 向量库统一抽象，供 RAG 检索；`EmbeddingModel` 负责向量化 |

## Request Pipeline

一次 `chatClient.prompt().user(...).call().content()` 的顺序是：

1. `prompt()` 创建 `DefaultChatClientRequestSpec`，收集消息、选项、默认 advisor、工具与 `context`。
2. `call()` / `stream()` 把 spec 转成 `ChatClientRequest`，按 order 组装 advisor 链，**此时还没有发请求**。
3. 终端方法触发链执行：`SessionTurnAdvisor`（+200）在工具循环外开启一轮；`ToolCallingAdvisor`（+300）执行工具循环；`SessionMemoryAdvisor`（+1000）在循环内读写当轮消息；`ChatModelCallAdvisor`（`LOWEST_PRECEDENCE`）调用模型。
4. 响应沿链反向返回，各 advisor 在返回阶段追加日志、指标、记忆写入或结果校验。

`ToolCallingAdvisor` 默认**每次请求都注册**，即使本次没有工具——目的是接住其他 advisor 在运行期动态注入的工具。关闭自动执行有两种方式：全局 `spring.ai.chat.client.tool-calling.enabled=false`，或单次 `.advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))`。

## Minimal Example

Boot 4 的 starter 命名改为 `spring-ai-starter-model-<provider>`，配置前缀去掉了 `.options` 段：

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      base-url: https://api.openai.com
      chat:
        model: gpt-4.1-mini
```

```java
@RestController
class ChatController {

    private final ChatClient chatClient;

    ChatController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/chat")
    String chat(@RequestParam String input) {
        return chatClient.prompt().user(input).call().content();
    }

    @GetMapping(value = "/chat/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    Flux<String> stream(@RequestParam String input) {
        return chatClient.prompt().user(input).stream().content();
    }
}
```

`ChatClient.Builder` 是 prototype Bean，自动配置已经挂上 `ObservationRegistry`、默认 advisor 与 customizer；多模型应用应注入不同的 `ChatModel` 再 `ChatClient.builder(model)`，或通过 `ChatClientBuilderConfigurer` 统一加默认配置，避免手工构造丢掉可观测性。

## Advisors

Advisor 是环绕模型调用的拦截器，可组合、可排序：

| Advisor | 作用 |
| :-- | :-- |
| `MessageChatMemoryAdvisor` | 1.x 记忆方案，2.1.0 起弃用 |
| `SessionTurnAdvisor` / `SessionMemoryAdvisor` | 2.x 会话方案：轮次边界与逐轮读写 |
| `ToolCallingAdvisor` | 工具循环，默认自动注册 |
| `QuestionAnswerAdvisor` / `RetrievalAugmentationAdvisor` | RAG 检索增强 |
| `SimpleLoggerAdvisor` | 请求 / 响应日志，调试用 |
| 自定义 `CallAdvisor` / `StreamAdvisor` | 限流、脱敏、审计、缓存、结果校验等横切逻辑 |

自定义 advisor 时要明确自己该在工具循环**内**还是**外**：order 大于 `ToolCallingAdvisor`（+300）的 advisor 会看到每一次模型往返，小于它的只看到整轮的首尾。链是可复制的（`copy(after)`），同一个 advisor 可以按配置进入不同子链。

## Tool Calling

工具执行由 2.x 的 advisor 链负责，步骤是：模型返回 tool call → `ToolCallingAdvisor` 调用 `ToolCallingManager` → 执行对应 `ToolCallback` → 结果包装为 `ToolResponseMessage` 再送回模型，直到没有新的 tool call。

```java
class WeatherTools {

    @Tool(description = "按城市查询当前天气")
    String currentWeather(@ToolParam(description = "城市名") String city) {
        return weatherApi.query(city);
    }
}

String answer = chatClient.prompt()
        .user("上海今天适合跑步吗")
        .tools(new WeatherTools())
        .call()
        .content();
```

2.x 的要点：

- 1.x 的裸 `Function` Bean + `toolNames(...)` 已不可用，`SpringBeanToolCallbackResolver` 被移除；必须显式提供 `ToolCallback` / `ToolCallbackProvider` Bean，或像上例一样在请求上挂工具对象。
- 2.1 新增 **人工确认（HITL）**：`@Tool(requiresConfirmation = true)` 或 `spring.ai.tools.confirmation.tools=...` 让工具调用先暂停，等待 `ToolCallDecisions` 恢复，甚至支持重启后恢复。
- 2.1 增加**限额**：单工具默认 40 次、单轮总计 150 次，超限按策略抛异常或把错误作为工具结果返回给模型。
- `returnDirect = true` 的工具结果直接作为最终回复，不再回到模型。

## Session and Compaction

2.x 用事件日志式 `SessionService` 取代 `ChatMemory`：

- 会话是 append-only 的事件流：用户消息、助手消息、工具调用与工具结果、压缩边界与摘要都作为事件保存。
- 压缩不删除历史，而是追加一条 boundary 事件与摘要；触发器有 `TurnCountTrigger` / `TokenCountTrigger`，策略有窗口压缩与模型摘要压缩。
- `SessionTurnAdvisor`（+200）在工具循环外管理"一轮"与压缩；`SessionMemoryAdvisor`（+1000）在循环内读写消息。
- system message 默认不入库（视为配置），需要存时显式 `spring.ai.session.allow-system-messages=true`。
- 同一 session 同时只允许一个进行中的调用，并发请求要自行做会话分片或排队。

## Structured Output

`.call().entity(Class)` 把模型输出转成 Java 对象，底层由 `BeanOutputConverter`（Jackson 3 反序列化 + 自动生成 JSON Schema 提示）承担；2.x 还支持 **provider 原生结构化输出**：

```java
record Movie(String title, int year, List<String> actors) {}

Movie movie = chatClient.prompt()
        .user("推荐一部诺兰的电影")
        .call()
        .entity(Movie.class, spec -> spec.useProviderStructuredOutput().validateSchema());
```

原生 schema 走厂商能力，通常比"提示里塞 JSON Schema"可靠，但并非所有模型都支持（如 Ollama 的 thinking 模型、OpenAI 顶层数组有已知限制）；模型拒答（refusal）与截断（`FinishReasonCategory.TRUNCATED`）要单独处理，不能只等反序列化异常。

## RAG

离线入库沿用 ETL 三段式：

```text
DocumentReader（PDF/HTML/Tika） → DocumentTransformer（TokenTextSplitter 切块） → DocumentWriter（VectorStore.write()）
```

`VectorStore` 的 `upsert` 是 replace-by-id 语义，重复入库不会产生重复向量；检索入口 `similaritySearch(SearchRequest)` 支持 metadata 过滤。应用侧挂 `QuestionAnswerAdvisor` 即为简化 RAG：查询改写 → 向量检索 → 上下文拼进 system prompt；需要模块化多阶段检索（查询改写、路由、重排、压缩）时用 `RetrievalAugmentationAdvisor`。整体架构见 [RAG](/docs/CS/AI/RAG.md) 与 [SpringAI RAG](/docs/CS/AI/LLM/LangTool/SpringAI/RAG.md)。

## MCP

Spring AI 2.x 同时提供 MCP 客户端与服务端两套 starter，传输层支持 stdio 与 HTTP SSE / Streamable HTTP 变体：

- **MCP Client**：接入任意 MCP Server，把远端工具注册进 `ToolCallbackProvider`，与本地 `@Tool` 工具无差别进入工具循环；工具名前缀用于避免不同 Server 重名。
- **MCP Server**：把 `MethodToolCallback` / `FunctionToolCallback` 注册成 MCP 工具定义，由自动配置的 Server 处理 `tools/list` 与 `tools/call`，供桌面宿主等 MCP Client 调用。
- 变更事件与工具列表缓存由 `ToolCallbackProvider` 处理，长连接场景注意工具刷新与超时。

协议本身见 [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)，源码级细节见 [SpringAI MCP](/docs/CS/AI/LLM/LangTool/SpringAI/MCP.md)。

## AutoConfiguration and Observability

2.x 把自动配置拆成 `auto-configurations/` 下的多组模块（models、advisors、mcp、tools、session 等），仍通过 `AutoConfiguration.imports` 注册：

| 属性前缀 | 作用 |
| :-- | :-- |
| `spring.ai.chat.client` | `ChatClient.Builder`、工具 advisor 开关与 order、内容日志 |
| `spring.ai.tools` | 工具限额、解析 fallback、确认策略、异常策略 |
| `spring.ai.session` | 会话 TTL、system message 开关、存储 |
| `spring.ai.<provider>.chat.*` | 模型名、temperature、base-url（2.x 不再有 `.options` 段） |

`ChatClientAutoConfiguration` 在 `ChatClient` 类存在时生效，注册 prototype 的 `ChatClient.Builder`，其构造依赖 `ChatClientBuilderConfigurer`、`ChatModel`、`ObservationRegistry` 与 `ObservationConvention`。Micrometer Observation 产出 `spring.ai.chat.client` / `spring.ai.chat.model` / tool 三层 metrics 与 spans；流式调用的父子 span 关系与内容日志开关（低基数 key、高基数 key 分离）见 [Observability](/docs/CS/AI/LLM/LangTool/SpringAI/Observability.md)。

## Migration Checklist

| 1.x 旧写法 | 2.1 写法 |
| :-- | :-- |
| `spring.ai.<provider>.chat.options.model` | `spring.ai.<provider>.chat.model` |
| `spring-ai-<provider>-starter` | `spring-ai-starter-model-<provider>` |
| `ChatMemory` / `MessageChatMemoryAdvisor` | `SessionService` + Session Advisors |
| 裸 `Function` Bean + `toolNames(...)` | 显式 `ToolCallback` / `ToolCallbackProvider` |
| `ChatClientCustomizer` | `ChatClientBuilderCustomizer` |
| `AdvisorParams.toolCallAdvisorAutoRegister(...)` | `toolCallingAdvisorAutoRegister(...)` |
| 工具循环以为在 `ChatModel` 内 | 循环在 `ToolCallingAdvisor`，直接调 `ChatModel` 不执行工具 |

完整对照与迁移步骤见 [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)。

## Links

- [Spring AI 源码深挖](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Spring AI ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md)
- [Spring AI Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [Spring AI Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [Spring AI 2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)
- [LLM 应用开发框架](/docs/CS/AI/LangTools.md)

## References

1. [Spring AI Reference](https://docs.spring.io/spring-ai/reference/)
2. [Spring AI (GitHub)](https://github.com/spring-projects/spring-ai)
3. [Spring AI 2.1.0 Release](https://github.com/spring-projects/spring-ai/releases/tag/v2.1.0)
4. [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents)