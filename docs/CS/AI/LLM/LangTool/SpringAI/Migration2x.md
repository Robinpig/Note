# 2.x Migration

## Introduction

这一页专门记录 **1.x → 2.x 的破坏性变化**，用于纠偏：网上大量 Spring AI 教程与旧笔记（包括本库的 [Spring AI 概览](/docs/CS/Framework/Spring/AI.md)）写于 1.0 / 1.1 时代，直接照抄会在 2.1 上静默失效或编译不过。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）vs 1.1.x。2.x 需要 Spring Boot 4 / Framework 7；Boot 3.x 用户只能留在 1.1.x 维护线。

## Corrections at a Glance

| 旧说法（1.x） | 2.1 实际情况 | 证据 |
| :-- | :-- | :-- |
| 工具循环在 `ChatModel` 内部 | 循环在 `ToolCallingAdvisor`，`ChatModel` 只返回 tool call | 源码 `ToolCallingAdvisor` javadoc：`Recursive Advisor that disables the internal tool execution flow and instead implements the tool calling loop as part of the advisor chain` |
| 直接调 `chatModel.call()` 会自动执行工具 | **不会**，工具定义被发出但响应中的调用不执行 | 官方文档 Tool Calling 页明确说明 1.x per-model loop 已移除 |
| 裸 `Function` bean + `toolNames(...)` 可用 | `SpringBeanToolCallbackResolver` 已移除，必须显式 `ToolCallback` bean | 官方 tools 文档；自动配置只收集 `ToolCallback` / `ToolCallbackProvider` |
| `ChatMemory` / `MessageChatMemoryAdvisor` 是记忆方案 | 自 2.1.0 起 `@Deprecated(since = "2.1.0", forRemoval = true)`，改用 session advisors | 源码注解 + 官方 advisors 文档 |
| `MessageChatMemoryAdvisor` 在工具循环外 | 新 `SessionMemoryAdvisor` 默认在循环**内**（order `+1000`），`SessionTurnAdvisor` 在循环外（`+200`） | 两个类的 `DEFAULT_ORDER` 常量 |
| `spring.ai.<provider>.chat.options.model` | 属性去掉 `.options` 段：`spring.ai.<provider>.chat.model` | 2.x 升级说明 / 自动配置属性类 |
| `spring-ai-<provider>-starter` | `spring-ai-starter-model-<provider>` / `spring-ai-starter-vector-store-*` | 仓库 `starters/` 目录与 Maven 坐标 |
| `ChatClientCustomizer` | `@Deprecated(since = "2.0.0", forRemoval = true)`，用 `ChatClientBuilderCustomizer` | `ChatClientBuilderConfigurer` 源码注解 |
| `AdvisorParams.toolCallAdvisorAutoRegister(...)` | 改名 `toolCallingAdvisorAutoRegister(...)` | `AdvisorParams` 源码中旧方法带 `@Deprecated(since = "2.0.0")` |

## What Replaced What

### Tool Loop

1.x 的 `ChatModel` 在内部反复调用自己直到没有 tool call；2.x 把它提到 advisor 链，使 memory / observability / retry 能与循环按 order 组合。结果：

- 用 `ChatClient` → 默认自动注册 `ToolCallingAdvisor`，循环自动执行。
- 直接 `ChatModel.call()` → 只拿到模型响应，需自己 `ToolCallingManager.executeToolCalls()`。
- `AdvisorParams.toolCallingAdvisorAutoRegister(false)` 或 `spring.ai.chat.client.tool-calling.enabled=false` 可关闭自动执行。

详见 [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)。

### Memory

`ChatMemory` + `MessageWindowChatMemory` 被事件日志式 `SessionService` 取代：

- `SessionService` / `SessionRepository` / `SessionEvent`；
- 压缩不删历史，追加 boundary + 摘要；
- system message 默认不入库（它是配置）；
- 一个 session 同时只允许一个调用。

详见 [Session & Compaction](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md)。

### Advisors

API 名称在 1.0 演进中已定稿为 `CallAdvisor` / `StreamAdvisor` / `ChatClientRequest` / `ChatClientResponse`（更早的 `RequestAdvisor` / `ResponseAdvisor` / `CallAroundAdvisor` / `AdvisedRequest` 都已不存在）。2.x 新增的是**链的可复制性**与 **`ToolAdvisor` marker interface**：链上最多一个 `ToolAdvisor`。

详见 [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)。

## What Is New in 2.1

- **Tool call confirmation（HITL）**：`@Tool(requiresConfirmation = true)` / `spring.ai.tools.confirmation.tools`，暂停后可用 `ToolCallDecisions` 恢复，甚至重启应用后恢复。
- **Tool call limits**：单工具默认 40 次、单轮总计 150 次，超限抛异常或返回错误响应给模型。
- **Session compaction**：`TurnCountTrigger` / `TokenCountTrigger` + `WindowCompactionStrategy`，支持模型摘要与异步压缩。
- **Provider-native structured output**：`entity(..., spec -> spec.useProviderStructuredOutput().validateSchema())`，但 Ollama thinking 模型与 OpenAI 顶层数组有已知限制。
- **`FinishReasonCategory`**：把各家 finish reason 归一成 `COMPLETED` / `TRUNCATED` / `TOOL_CALL` / `FILTERED` / `OTHER` / `UNSPECIFIED`。
- **Jackson 3**：`tools.jackson`，与 Boot 4 一致。

## Practical Migration Checklist

1. 确认 Boot 版本：Boot 3.x 继续用 1.1.x，别混用。
2. 全局替换配置前缀里的 `.options`。
3. 把裸 `Function` bean 改成 `@Bean ToolCallback ...` 或 `FunctionToolCallback.builder(...)`。
4. 把 `ChatMemory` 换成 `SessionService` + `SessionAdvisors`，并显式传 session id。
5. 检查自定义 advisor 的 order：是否需要进工具循环（`order > ToolCallingAdvisor order`）。
6. 多模型应用改用 `ChatClientBuilderConfigurer`，避免手工 `ChatClient.builder(model)` 丢掉观测。
7. 跑一次链路追踪，确认 tool span 与 chat span 的父子关系符合预期。

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [Session & Compaction](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md)
- [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)
- [LangChain4j](/docs/CS/AI/LLM/LangTool/LangChain4j.md)

## References

- <https://github.com/spring-projects/spring-ai/releases/tag/v2.1.0>
- <https://docs.spring.io/spring-ai/reference/api/tools.html>
- <https://docs.spring.io/spring-ai/reference/api/advisors.html>
- <https://docs.spring.io/spring-ai/reference/api/chatclient.html>
