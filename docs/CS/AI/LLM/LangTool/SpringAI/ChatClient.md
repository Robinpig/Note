# ChatClient

## Introduction

`ChatClient` 是 Spring AI 面向应用的唯一 fluent 入口：用它组装 Prompt、挂 advisor、注册工具、选同步或流式执行，最后把结果取成文本、`ChatResponse` 或 Java 对象。它是 [ChatModel](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md?id=architecture) 之上的门面，本身不持有会话状态。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。本节代码来自 `spring-ai-client-chat` 与 `auto-configurations/models/chat/client/spring-ai-autoconfigure-model-chat-client`。

三个容易踩的点：

- `prompt()` 每次都从默认 spec **克隆**一个新 `DefaultChatClientRequestSpec`，不会就地修改 client 默认值。
- `call()` / `stream()` 只是选择执行模式并构建 advisor 链，**不触发模型调用**；终端方法才触发。
- options 是「模型默认 options → builder customizer → 请求级覆盖」逐层 `mutate()` 合并出来的，不是简单替换。

## The Four Stages

 fluent API 实际分四段：`prompt()` → spec 配置 → `call()` / `stream()` → 终端提取。

```java
chatClient.prompt()                        // 1. 创建 spec
    .system("You are a helpful assistant.")
    .user(u -> u.text("What's the weather?").param("city", "Shanghai"))
    .advisors(a -> a.advisors(new SimpleLoggerAdvisor()))
    .tools(new WeatherTools())
    .options(o -> o.temperature(0.4))      // 2. 配置
    .call()                                // 3. 选同步 + 建链
    .content();                            // 4. 真正执行并取文本
```

`DefaultChatClient` 的 `prompt()` 重载说明了「克隆」而非复用：

```java
@Override
public ChatClientRequestSpec prompt() {
    return new DefaultChatClientRequestSpec(this.defaultChatClientRequest);
}

@Override
public ChatClientRequestSpec prompt(Prompt prompt) {
    Assert.notNull(prompt, "prompt cannot be null");

    DefaultChatClientRequestSpec spec = new DefaultChatClientRequestSpec(this.defaultChatClientRequest);

    // Messages
    if (prompt.getInstructions() != null) {
        spec.messages(prompt.getInstructions());
    }

    // ChatOptions
    if (prompt.getOptions() != null) {
        ChatOptions.Builder<?> requestOptionsBuilder = prompt.getOptions().mutate();
        if (spec.getOptionsCustomizer() != null) {
            spec.getOptionsCustomizer().combineWith(requestOptionsBuilder);
        }
        else {
            spec.options(requestOptionsBuilder);
        }
    }

    return spec;
}
```

## Request Assembly

`DefaultChatClientUtils.toChatClientRequest()` 决定消息顺序与模板渲染：**system 在前、显式 messages 居中、user 在最后**；工具列表与 tool context 只有 options 是 `ToolCallingChatOptions` 时才写入，并且会先做重名校验。

```java
// System Text => First in the list
String processedSystemText = inputRequest.getSystemText();
if (StringUtils.hasText(processedSystemText)) {
    if (!CollectionUtils.isEmpty(inputRequest.getSystemParams())) {
        processedSystemText = PromptTemplate.builder()
            .template(processedSystemText)
            .variables(inputRequest.getSystemParams())
            .renderer(inputRequest.getTemplateRenderer())
            .build()
            .render();
    }
    processedMessages.add(SystemMessage.builder()
        .text(processedSystemText)
        .metadata(inputRequest.getSystemMetadata())
        .build());
}

// Messages => In the middle of the list
if (!CollectionUtils.isEmpty(inputRequest.getMessages())) {
    processedMessages.addAll(inputRequest.getMessages());
}

// User Text => Last in the list
String processedUserText = inputRequest.getUserText();
```

```java
ChatOptions.Builder<?> builder = inputRequest.getChatModel().getOptions().mutate();
if (inputRequest.getOptionsCustomizer() != null) {
    builder = builder.combineWith(inputRequest.getOptionsCustomizer());
}

if (builder instanceof ToolCallingChatOptions.Builder<?> tbuilder) {

    List<ToolCallback> toolCallbacks = new ArrayList<>(inputRequest.getToolCallbacks());
    for (var provider : inputRequest.getToolCallbackProviders()) {
        toolCallbacks.addAll(java.util.List.of(provider.getToolCallbacks()));
    }

    if (!toolCallbacks.isEmpty()) {
        ToolCallingChatOptions.validateToolCallbacks(toolCallbacks);
        tbuilder.toolCallbacks(toolCallbacks);
    }

    if (!inputRequest.getToolContext().isEmpty()) {
        tbuilder.toolContext(inputRequest.getToolContext());
    }

}

ChatOptions processedChatOptions = builder.build();
```

最终 request 的 `context` 是一个新的 `ConcurrentHashMap`，这就是 advisor 之间传状态的载体：

```java
Builder promptBuilder = Prompt.builder().messages(processedMessages).chatOptions(processedChatOptions);
return ChatClientRequest.builder()
    .prompt(promptBuilder.build())
    .context(new ConcurrentHashMap<>(inputRequest.getAdvisorParams()))
    .build();
```

## Terminal Methods

`call()` 返回一个 `DefaultCallResponseSpec`，其中 `content()` / `chatResponse()` / `chatClientResponse()` / `entity()` 都会走同一个 `doGetObservableChatClientResponse()`：

```java
private ChatClientResponse doGetObservableChatClientResponse(ChatClientRequest chatClientRequest,
        BaseAdvisorChain advisorChain) {

    String outputFormat = (String) chatClientRequest.context()
        .getOrDefault(ChatClientAttributes.OUTPUT_FORMAT.getKey(), null);

    ChatClientObservationContext observationContext = ChatClientObservationContext.builder()
        .request(chatClientRequest)
        .advisors(advisorChain.getCallAdvisors())
        .stream(false)
        .format(outputFormat)
        .build();

    var observation = ChatClientObservationDocumentation.AI_CHAT_CLIENT.observation(this.observationConvention,
            DEFAULT_CHAT_CLIENT_OBSERVATION_CONVENTION, () -> observationContext, this.observationRegistry);

    // CHECKSTYLE:OFF
    var chatClientResponse = observation.observe(() -> {
        // Apply the advisor chain that terminates with the ChatModelCallAdvisor.
        var response = advisorChain.nextCall(chatClientRequest);
        observationContext.setResponse(response);
        return response;
    });
    // CHECKSTYLE:ON
    return chatClientResponse != null ? chatClientResponse : ChatClientResponse.builder().build();
}
```

`entity()` 走 `StructuredOutputValidationAdvisor` 时会在现有链上 `mutate().push(...)` 出一个新链，而不是改原链：

```java
if (spec.isValidated()) {
    var validationAdvisor = StructuredOutputValidationAdvisor.builder()
        .outputJsonSchema(converter.getJsonSchema())
        .build();
    return this.advisorChain.mutate().push(validationAdvisor).build();
}
return this.advisorChain;
```

流式侧 `stream()` 的终端方法返回 `Flux<String>` / `Flux<ChatResponse>` / `Flux<ChatClientResponse>`，没有直接的 `entity()`；要结构化输出得自己聚合后交给 converter，见 [Structured Output](/docs/CS/AI/LLM/LangTool/SpringAI/StructuredOutput.md)。

## Defaults and Overrides

`ChatClient.Builder` 上的 `defaultXxx()` 设置会被拷贝进每次请求，请求级同名方法再覆盖：

| Builder 默认值 | 请求级覆盖 | 备注 |
| :-- | :-- | :-- |
| `defaultSystem` / `defaultUser` | `.system(...)` / `.user(...)` | 请求级不会删除默认消息，而是追加 |
| `defaultOptions` | `.options(...)` | 通过 `ChatOptions.Builder.combineWith` 合并 |
| `defaultAdvisors` | `.advisors(...)` | 请求级 advisor 追加到默认列表 |
| `defaultTools` | `.tools(...)` | 请求级工具**追加**，不替换默认工具 |
| `defaultToolContext` | `.toolContext(...)` | 注入给工具的 `ToolContext` |
| `defaultTemplateRenderer` | `.templateRenderer(...)` | 默认 `StTemplateRenderer` |

`mutate()` 可以基于现有 client 或 request 派生新 builder，复制全部默认设置。

> [!WARNING]
> 直接用 `ChatClient.create(chatModel)` / `ChatClient.builder(chatModel)` 会绕过 Boot 自动配置的 `ChatClient.Builder`，因此丢掉 observation registry 与所有 `ChatClientBuilderCustomizer`。多模型场景请用 `ChatClientBuilderConfigurer`，见 [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)。

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)
- [Structured Output](/docs/CS/AI/LLM/LangTool/SpringAI/StructuredOutput.md)
- [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)

## References

- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClient.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/DefaultChatClientUtils.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/AdvisorParams.java>
- <https://docs.spring.io/spring-ai/reference/api/chatclient.html>
