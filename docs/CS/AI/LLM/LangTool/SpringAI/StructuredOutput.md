# Structured Output

## Introduction

`.call().entity(Class)` 把模型输出转成 Java 对象。Spring AI 2.1 里它不再只是「提示词里塞 JSON Schema + Jackson 反序列化」——还可以把 schema 作为 provider 原生 API 约束发送，并在响应回来后按 schema 校验、失败自动重试。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。实现横跨 `spring-ai-model` 的 `converter/`、`spring-ai-client-chat` 的 `DefaultChatClient` 与 `StructuredOutputValidationAdvisor`。

三个要点：

- 默认走**提示词模式**：`BeanOutputConverter.getFormat()` 把 JSON Schema 拼进 user message；原生模式默认关闭。
- 原生模式有厂商坑：Ollama 的 thinking 模型可能返回纯文本，OpenAI Structured Outputs 不接受顶层数组 schema。
- `entity()` 的 schema 校验不是 converter 的责任，而是临时 `mutate().push(StructuredOutputValidationAdvisor)` 出一个新 advisor 链来完成。

## The Two Paths

`DefaultChatClient.DefaultCallResponseSpec.doResponseEntity()` 先把格式与 schema 放进 request context：

```java
this.request.context().put(ChatClientAttributes.OUTPUT_FORMAT.getKey(), outputConverter.getFormat());

if (Boolean.TRUE
    .equals(this.request.context().get(ChatClientAttributes.STRUCTURED_OUTPUT_NATIVE.getKey()))) {
    this.request.context()
        .put(ChatClientAttributes.STRUCTURED_OUTPUT_SCHEMA.getKey(), outputConverter.getJsonSchema());
}
```

链尾的 `ChatModelCallAdvisor.augmentWithFormatInstructions()` 决定 schema 去哪里：

```java
String outputFormat = (String) chatClientRequest.context().get(ChatClientAttributes.OUTPUT_FORMAT.getKey());

String outputSchema = (String) chatClientRequest.context()
    .get(ChatClientAttributes.STRUCTURED_OUTPUT_SCHEMA.getKey());

if (!StringUtils.hasText(outputFormat) && !StringUtils.hasText(outputSchema)) {
    return chatClientRequest;
}

boolean usesNativeStructuredOutput = chatClientRequest.context()
    .containsKey(ChatClientAttributes.STRUCTURED_OUTPUT_NATIVE.getKey());

if (usesNativeStructuredOutput && StringUtils.hasText(outputSchema) && chatClientRequest.prompt()
    .getOptions() instanceof StructuredOutputChatOptions structuredOutputChatOptions) {

    var augmentedOptions = structuredOutputChatOptions.mutate().outputSchema(outputSchema).build();
    Prompt augmentedPrompt = chatClientRequest.prompt().mutate().chatOptions(augmentedOptions).build();

    return ChatClientRequest.builder().prompt(augmentedPrompt).context(chatClientRequest.context()).build();
}

Prompt augmentedPrompt = chatClientRequest.prompt()
    .augmentUserMessage(userMessage -> userMessage.mutate()
        .text(userMessage.getText() + System.lineSeparator() + outputFormat)
        .build());

return ChatClientRequest.builder().prompt(augmentedPrompt).context(chatClientRequest.context()).build();
```

也就是说：

| 模式 | schema 去向 | 适用场景 |
| :-- | :-- | :-- |
| 默认（提示词） | 追加到 user message 文本 | 跨厂商可移植、模型自由度高 |
| `useProviderStructuredOutput()` | `StructuredOutputChatOptions.outputSchema` | provider 支持 API 级约束时更可靠 |

## BeanOutputConverter

`BeanOutputConverter` 在构造时就生成 schema 并配置 Jackson 3 的 `JsonMapper`（`tools.jackson`，Boot 4 这一代）：

```java
private BeanOutputConverter(Type type, @Nullable JsonMapper jsonMapper, @Nullable ResponseTextCleaner textCleaner) {
    Objects.requireNonNull(type, "Type cannot be null;");
    this.type = type;
    this.jsonMapper = jsonMapper != null ? jsonMapper : getJsonMapper();
    this.textCleaner = textCleaner != null ? textCleaner : createDefaultTextCleaner();
    this.jsonSchema = Objects.requireNonNull(generateSchema(), "JSON schema cannot be null");
}
```

默认文本清理器组合了四种 cleaner，专门对付模型爱输出的 markdown 代码块与思考标签：

```java
private static ResponseTextCleaner createDefaultTextCleaner() {
    return CompositeResponseTextCleaner.builder()
        .addCleaner(new WhitespaceCleaner())
        .addCleaner(new ThinkingTagCleaner())
        .addCleaner(new MarkdownCodeBlockCleaner())
        .addCleaner(new WhitespaceCleaner()) // Final trim after all cleanups
        .build();
}
```

```java
@Override
public T convert(String text) {
    // Clean the text using the configured text cleaner
    text = this.textCleaner.clean(text);

    return (T) this.jsonMapper.readValue(text, this.jsonMapper.constructType(this.type));
}
```

`JsonMapper` 默认关闭 `FAIL_ON_UNKNOWN_PROPERTIES`，避免模型多吐一个字段就整条反序列化失败：

```java
protected JsonMapper getJsonMapper() {
    return JsonMapper.builder()
        .addModules(JacksonUtils.instantiateAvailableModules())
        .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
        .build();
}
```

## Enabling Native Mode and Validation

单次调用用 `EntityParamSpec`：

```java
Movie movie = chatClient.prompt()
    .user("推荐一部诺兰的电影")
    .call()
    .entity(Movie.class, spec -> spec
        .useProviderStructuredOutput()
        .validateSchema());
```

`AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT` 可以对某个 client 全局打开。源码注释列了两类限制（大意）：Ollama 带 thinking 模式的模型（如 `qwen3:8b`）可能返回纯文本而非 JSON，导致反序列化失败；OpenAI Structured Outputs API 不接受顶层数组 schema，请求 `List<T>` 会失败，应把列表包进容器 record，或退回默认的提示词模式。

`validateSchema()` 打开时，`DefaultChatClient` 临时把 `StructuredOutputValidationAdvisor` 压入链：

```java
if (spec.isValidated()) {
    var validationAdvisor = StructuredOutputValidationAdvisor.builder()
        .outputJsonSchema(converter.getJsonSchema())
        .build();
    return this.advisorChain.mutate().push(validationAdvisor).build();
}
return this.advisorChain;
```

因为链的 `mutate()` 保留了原 advisor 并按 order 重排，这个 validation advisor 会按自己的 order 落到合适位置，而不是简单追加到末尾。

## Guardrail Refusals

2.1 对「模型拒绝回答」做了专门处理：`entity()` 遇到 `GuardrailRefusal` 不再尝试反序列化（那样只会报格式错），而是抛 `GuardrailRefusalException`；`chatResponse()` / `content()` 则把 refusal 原样交给调用方。

```java
if (GuardrailRefusal.isRefusal(chatResponse)) {
    // The refusal is not the requested output: converting it would fail as
    // malformed, and returning null would hide that the turn was refused.
    throw new GuardrailRefusalException(chatClientResponse);
}
```

## Links

- [ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md)
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [Observability](/docs/CS/AI/LLM/LangTool/SpringAI/Observability.md)
- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)

## References

- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-model/src/main/java/org/springframework/ai/converter/BeanOutputConverter.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/AdvisorParams.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/ChatModelCallAdvisor.java>
- <https://docs.spring.io/spring-ai/reference/api/structured-output.html>
