# Observability

## Introduction

Spring AI 用 Micrometer Observation 而不是自己造埋点：每次 ChatClient 调用、每个 advisor、每个模型调用、每次工具执行都是一个 `Observation`，可同时产出 span 与 metric。2.1 的关键改进是**流式链路的父子关系不再依赖当前线程**——它显式从 Reactor context 恢复父 observation。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。相关代码在 `spring-ai-client-chat/.../observation`、`spring-ai-model/.../chat/observation`、`spring-ai-model/.../tool/observation`。

三个要点：

- `ChatClient` observation 包住**整条 advisor 链**；每个 advisor 又各有一层 observation，因此能看到「哪一步慢」。
- 默认**不记录 prompt 与 completion 文本**；要打开必须显式配置且框架会打敏感信息警告。
- 命令式与响应式混用有已知限制：streaming 只走 Reactor，non-streaming 只走 Servlet；工具执行是阻塞的，可能造成 ChatClient span 与 tool span 不连续。

## Observation Layers

一次 `.prompt().call().content()` 至少产生三层嵌套 observation：

```java
ChatClientObservationContext observationContext = ChatClientObservationContext.builder()
    .request(chatClientRequest)
    .advisors(advisorChain.getCallAdvisors())
    .stream(false)
    .format(outputFormat)
    .build();

var observation = ChatClientObservationDocumentation.AI_CHAT_CLIENT.observation(this.observationConvention,
        DEFAULT_CHAT_CLIENT_OBSERVATION_CONVENTION, () -> observationContext, this.observationRegistry);

var chatClientResponse = observation.observe(() -> {
    // Apply the advisor chain that terminates with the ChatModelCallAdvisor.
    var response = advisorChain.nextCall(chatClientRequest);
    observationContext.setResponse(response);
    return response;
});
```

advisor 层在 `DefaultAroundAdvisorChain.nextCall()` 中：

```java
var observationContext = AdvisorObservationContext.builder()
    .advisorName(advisor.getName())
    .chatClientRequest(chatClientRequest)
    .order(advisor.getOrder())
    .build();

return AdvisorObservationDocumentation.AI_ADVISOR
    .observation(this.observationConvention, DEFAULT_OBSERVATION_CONVENTION, () -> observationContext,
            this.observationRegistry)
    .observe(() -> {
        var chatClientResponse = advisor.adviseCall(chatClientRequest, this);
        observationContext.setChatClientResponse(chatClientResponse);
        return chatClientResponse;
    });
```

工具层在 `DefaultToolCallingManager.executeToolCall()` 中，并且把 tool call 参数与结果放进 observation context（但默认有 filter 控制是否暴露）：

```java
ToolCallingObservationContext observationContext = ToolCallingObservationContext.builder()
    .toolDefinition(toolCallback.getToolDefinition())
    .toolMetadata(toolCallback.getToolMetadata())
    .toolCallId(toolCall.id())
    .toolType(toolCall.type())
    .toolCallArguments(finalToolInputArguments)
    .build();

String toolCallResult = ToolCallingObservationDocumentation.TOOL_CALL
    .observation(this.observationConvention, DEFAULT_OBSERVATION_CONVENTION, () -> observationContext,
            this.observationRegistry)
    .parentObservation(parent)
    .observe(() -> { ... });
```

## Stream Parenting

流式路径显式处理父 observation：先从 Reactor context 取，再短暂 openScope 启动子 observation，最后 `contextWrite` 把子 observation 写回 Reactor context。

```java
Observation parentObservation = contextView.getOrDefault(ObservationThreadLocalAccessor.KEY, null);
observation.parentObservation(parentObservation);
// Briefly make the parent observation current while starting this one, so
// Micrometer tracing derives the span's parent from the parent observation
// rather than from whatever scope happens to be open on the current thread
// (e.g. the servlet HTTP span). This keeps span parenting correct without relying
// on automatic context propagation.
try (Observation.Scope ignored = parentObservation != null ? parentObservation.openScope()
        : Observation.Scope.NOOP) {
    observation.start();
}

// @formatter:off
Flux<ChatClientResponse> chatClientResponse = Flux.defer(() -> advisor.adviseStream(chatClientRequest, this)
            .doOnError(observation::error)
            .doFinally(s -> observation.stop())
            .contextWrite(ctx -> ctx.put(ObservationThreadLocalAccessor.KEY, observation)));
// @formatter:on
```

工具执行侧同理：流式模式用 `ToolCallReactiveContextHolder` 传递父 observation，阻塞模式回退到当前线程：

```java
Observation parent = ToolCallReactiveContextHolder.getContext()
    .getOrDefault(ObservationThreadLocalAccessor.KEY, this.observationRegistry.getCurrentObservation());
```

## Keys and Concern Keys

`ChatClientObservationDocumentation` 把 key 分成低基数与高基数两类，低基数适合做 metric tag，高基数适合做 span tag：

```java
public enum LowCardinalityKeyNames implements KeyName {
    SPRING_AI_KIND {
        @Override
        public String asString() { return "spring.ai.kind"; }
    },
    STREAM {
        @Override
        public String asString() { return "spring.ai.chat.client.stream"; }
    }
}
```

```java
public enum HighCardinalityKeyNames implements KeyName {
    CHAT_CLIENT_ADVISORS {
        @Override
        public String asString() { return "spring.ai.chat.client.advisors"; }
    },
    CHAT_CLIENT_CONVERSATION_ID {
        @Override
        public String asString() { return "spring.ai.chat.client.conversation.id"; }
    },
    CHAT_CLIENT_TOOL_NAMES {
        @Override
        public String asString() { return "spring.ai.chat.client.tool.names"; }
    }
}
```

## Enabling Content Logging

默认 `logPrompt=false` / `logCompletion=false` / tool `includeContent=false`。自动配置在三处都打了警告：

```java
private static void logPromptContentWarning() {
    logger.warn(
            "You have enabled logging out the ChatClient prompt content with the risk of exposing sensitive or private information. Please, be careful!");
}
```

```properties
spring.ai.chat.client.observations.log-prompt=true
spring.ai.chat.client.observations.log-completion=true
spring.ai.tools.observations.include-content=true
management.tracing.sampling.probability=1.0
management.endpoints.web.exposure.include=health,metrics,prometheus
```

> [!WARNING]
> 1.1.x 曾修过一个安全问题（CVE-2026-59337）：模型返回空或不完整响应时，包含用户输入的 prompt 被以 WARN 级别打印。2.1 里内容日志必须显式开启，生产环境建议保持关闭或用脱敏 handler。

## Known Limitations

参考文档明确列出：

- Streaming 只通过 Reactive stack 支持，命令式应用要流式需引入 `spring-boot-starter-webflux`。
- Non-streaming 只通过 Servlet stack 支持，响应式应用需引入 Servlet starter 并接受阻塞。
- 工具调用是命令式的，可能让 ChatClient span 与 tool span 不连续（前者保持未完成）。
- 内置 advisor 对普通调用做阻塞操作、对 stream 做非阻塞操作；scheduler 可在各 advisor builder 上配置。

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)
- [Micrometer Tracing](/docs/CS/Framework/Spring_Boot/actuator.md)

## References

- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/observation/ChatClientObservationDocumentation.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/DefaultAroundAdvisorChain.java>
- <https://docs.spring.io/spring-ai/reference/observability/index.html>
