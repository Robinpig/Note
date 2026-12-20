# Advisors

## Introduction

Advisor 是环绕一次模型调用的拦截器：在请求发给模型前改写 `ChatClientRequest`，在响应返回后改写 `ChatClientResponse`。它类比 MVC 的 `HandlerInterceptor` / WebFlux 的 `WebFilter`，但多了一层「链可被复制、循环可重入」的能力。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。接口在 `spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/api/`，链实现在同包的 `DefaultAroundAdvisorChain`。

三个要点：

- `Advisor` 继承 `Ordered`，**order 小的先处理请求、后处理响应**（栈式），同 order 顺序不保证。
- `BaseAdvisor` 把 `before()` / `after()` 同时适配到同步与流式两条路径；流式下 `after()` 只在 `finish reason` 出现时执行。
- 链的 `copy(after)` 会截取指定 advisor **之后**的剩余 advisor 形成新链——工具循环靠它实现「每轮只重跑内部 advisor」。

## Interface Hierarchy

```java
public interface Advisor extends Ordered {

    /**
     * Default order for chat-memory advisors. Placed before (outside)
     * {@link org.springframework.ai.chat.client.advisor.ToolCallingAdvisor#DEFAULT_ORDER}
     * so the memory advisor wraps the tool-call loop, and the {@code ToolCallingAdvisor}
     * manages its own intermediate conversation history.
     */
    int DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER = Ordered.HIGHEST_PRECEDENCE + 200;

    String getName();

}
```

同步与流式各有一个子接口，它们是两条独立的链（`DefaultAroundAdvisorChain` 内部维护两个 deque）：

```java
public interface CallAdvisor extends Advisor {

    ChatClientResponse adviseCall(ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain);

}
```

```java
public interface StreamAdvisor extends Advisor {

    Flux<ChatClientResponse> adviseStream(ChatClientRequest chatClientRequest, StreamAdvisorChain streamAdvisorChain);

}
```

`BaseAdvisor` 提供默认适配，自定义 advisor 通常只写 `before()` / `after()`：

```java
public interface BaseAdvisor extends CallAdvisor, StreamAdvisor {

    Scheduler DEFAULT_SCHEDULER = Schedulers.boundedElastic();

    @Override
    default ChatClientResponse adviseCall(ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain) {
        Assert.notNull(chatClientRequest, "chatClientRequest cannot be null");
        Assert.notNull(callAdvisorChain, "callAdvisorChain cannot be null");

        ChatClientRequest processedChatClientRequest = before(chatClientRequest, callAdvisorChain);
        ChatClientResponse chatClientResponse = callAdvisorChain.nextCall(processedChatClientRequest);
        return after(chatClientResponse, callAdvisorChain);
    }

    @Override
    default Flux<ChatClientResponse> adviseStream(ChatClientRequest chatClientRequest,
            StreamAdvisorChain streamAdvisorChain) {
        Assert.notNull(chatClientRequest, "chatClientRequest cannot be null");
        Assert.notNull(streamAdvisorChain, "streamAdvisorChain cannot be null");
        Assert.notNull(getScheduler(), "scheduler cannot be null");

        Flux<ChatClientResponse> chatClientResponseFlux = Mono.just(chatClientRequest)
            .publishOn(getScheduler())
            .map(request -> this.before(request, streamAdvisorChain))
            .flatMapMany(streamAdvisorChain::nextStream);

        return chatClientResponseFlux.map(response -> {
            if (AdvisorUtils.onFinishReason().test(response)) {
                response = after(response, streamAdvisorChain);
            }
            return response;
        }).onErrorResume(error -> Flux.error(new IllegalStateException("Stream processing failed", error)));
    }

    ChatClientRequest before(ChatClientRequest chatClientRequest, AdvisorChain advisorChain);

    ChatClientResponse after(ChatClientResponse chatClientResponse, AdvisorChain advisorChain);

    default Scheduler getScheduler() {
        return DEFAULT_SCHEDULER;
    }

}
```

## Chain Data Structure

构建链时按接口类型分流到两个 `ConcurrentLinkedDeque`，然后统一按 order 升序重排；执行时 `pop()` 取头部。因此**加入顺序不重要，order 才重要**。

```java
public Builder pushAll(List<? extends Advisor> advisors) {
    Assert.notNull(advisors, "the advisors must be non-null");
    Assert.noNullElements(advisors, "the advisors must not contain null elements");
    if (!CollectionUtils.isEmpty(advisors)) {
        List<CallAdvisor> callAroundAdvisorList = advisors.stream()
            .filter(a -> a instanceof CallAdvisor)
            .map(a -> (CallAdvisor) a)
            .toList();

        if (!CollectionUtils.isEmpty(callAroundAdvisorList)) {
            callAroundAdvisorList.forEach(this.callAdvisors::push);
        }

        List<StreamAdvisor> streamAroundAdvisorList = advisors.stream()
            .filter(a -> a instanceof StreamAdvisor)
            .map(a -> (StreamAdvisor) a)
            .toList();

        if (!CollectionUtils.isEmpty(streamAroundAdvisorList)) {
            streamAroundAdvisorList.forEach(this.streamAdvisors::push);
        }

        this.reOrder();
    }
    return this;
}

private void reOrder() {
    ArrayList<CallAdvisor> callAdvisors = new ArrayList<>(this.callAdvisors);
    OrderComparator.sort(callAdvisors);
    this.callAdvisors.clear();
    callAdvisors.forEach(this.callAdvisors::addLast);

    ArrayList<StreamAdvisor> streamAdvisors = new ArrayList<>(this.streamAdvisors);
    OrderComparator.sort(streamAdvisors);
    this.streamAdvisors.clear();
    streamAdvisors.forEach(this.streamAdvisors::addLast);
}
```

`copy(after)` 是递归循环的支点：它拿到原链中该 advisor 的索引，只保留后面的部分构造新链。

```java
private DefaultAroundAdvisorChain copyAdvisorsAfter(List<? extends Advisor> advisors, Advisor after) {

    Assert.notNull(after, "The after advisor must not be null");
    Assert.notNull(advisors, "The advisors must not be null");

    int afterAdvisorIndex = advisors.indexOf(after);

    if (afterAdvisorIndex < 0) {
        throw new IllegalArgumentException("The specified advisor is not part of the chain: " + after.getName());
    }

    var remainingStreamAdvisors = advisors.subList(afterAdvisorIndex + 1, advisors.size());

    return DefaultAroundAdvisorChain.builder(this.getObservationRegistry())
        .observationConvention(this.observationConvention)
        .pushAll(remainingStreamAdvisors)
        .build();
}
```

## Order Map

2.1 的三个内置 order 常量不是随意取值，它们共同定义了「谁在工具循环外、谁在循环内」：

| 常量 | 值 | 位置 | 每次调用执行次数 |
| :-- | :-- | :-- | :-- |
| `Advisor.DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER` | `HIGHEST_PRECEDENCE + 200` | 工具循环**外** | 每个用户请求一次 |
| `ToolCallingAdvisor.DEFAULT_ORDER` | `HIGHEST_PRECEDENCE + 300` | 循环边界 | 循环本身 |
| `SessionMemoryAdvisor.DEFAULT_ORDER` | `HIGHEST_PRECEDENCE + 1000` | 工具循环**内** | 每轮一次 |
| `ChatModelCallAdvisor` / `ChatModelStreamAdvisor` | `LOWEST_PRECEDENCE` | 链尾 | 每轮一次 |

```java
public static final int DEFAULT_ORDER = Ordered.HIGHEST_PRECEDENCE + 300;
```

```java
	/**
	 * Default advisor order. Higher than
	 * {@link org.springframework.ai.chat.client.advisor.api.Advisor#DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER}
	 * (+200) so that memory advisors at their default order are placed outside this
	 * advisor and do not participate in each tool-call iteration.
	 */
```

> [!NOTE]
> 想让同一个 advisor 在 request 和 response 两端都「最先」是不可能的——链是栈式的。文档的建议是拆成两个 advisor，用不同 order 并通过 advisor context 共享状态。

## Context and Observability

`ChatClientRequest.context()` 是一个 `ConcurrentHashMap`，advisor 通过它传递跨 advisor 状态（例如 RAG 检索到的文档、会话 id、事件 id）。`ChatClientResponse.context()` 与之对应，`after()` 可以把数据搬到 `ChatResponse.metadata()` 暴露给调用方。

每个 advisor 的 `adviseCall()` / `adviseStream()` 都被包在 `AdvisorObservationDocumentation.AI_ADVISOR` observation 中，自动产出 span 并维持父子关系；流式路径还会从 Reactor context 取 `ObservationThreadLocalAccessor.KEY` 作为父 observation，而不是依赖当前线程的 HTTP span。详见 [Observability](/docs/CS/AI/LLM/LangTool/SpringAI/Observability.md)。

## Built-in Advisors

| 类别 | 代表实现 | 归属 |
| :-- | :-- | :-- |
| 记忆 | `SessionTurnAdvisor` / `SessionMemoryAdvisor` / `MessageChatMemoryAdvisor`（2.1 起弃用） | [Session](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md) |
| RAG | `RetrievalAugmentationAdvisor` / `QuestionAnswerAdvisor` | [RAG](/docs/CS/AI/LLM/LangTool/SpringAI/RAG.md) |
| 工具 | `ToolCallingAdvisor` / `ToolCallAdvisor` | [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md) |
| 防护 | `SafeGuardAdvisor` / `StructuredOutputValidationAdvisor` | [Structured Output](/docs/CS/AI/LLM/LangTool/SpringAI/StructuredOutput.md) |
| 调试 | `SimpleLoggerAdvisor` | 本页上文 |
| 模型终端 | `ChatModelCallAdvisor` / `ChatModelStreamAdvisor` | [Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md?id=architecture) |

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md)
- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [Session & Compaction](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md)
- [RAG](/docs/CS/AI/LLM/LangTool/SpringAI/RAG.md)
- [Observability](/docs/CS/AI/LLM/LangTool/SpringAI/Observability.md)

## References

- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/api/Advisor.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/api/BaseAdvisor.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/DefaultAroundAdvisorChain.java>
- <https://docs.spring.io/spring-ai/reference/api/advisors.html>
