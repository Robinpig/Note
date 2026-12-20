# AutoConfiguration

## Introduction

Spring AI 完全沿用 Spring Boot 的自动配置机制：`AutoConfiguration.imports` 声明配置类，starter 负责把依赖拉齐，`@ConditionalOn*` 决定何时生效。2.x 把自动配置拆成 `auto-configurations/` 下的多组模块（models / advisors / mcp / vector-stores / common），starter 名也随 Boot 4 大量改名。

> 版本基线：Spring AI 2.1.0（`v2.1.0`），Spring Boot 4.1 / Framework 7。配置类来自 `auto-configurations/models/chat/client/...`、`auto-configurations/models/tool/...`、`auto-configurations/models/session/...`。

三个要点：

- `ChatClient.Builder` 是 **prototype** bean，每次注入都是新实例；不要把它当单例持有配置状态。
- `ChatClientAutoConfiguration` 排在 `ToolCallingAutoConfiguration` **之后**（`@AutoConfiguration(after = ...)`），因为前者要注入后者产出的 `ToolCallingManager`。
- 多模型场景下手工 `ChatClient.builder(chatModel)` 会丢掉 observation 与 customizer；应走 `ChatClientBuilderConfigurer`。

## The Builder Bean

```java
@AutoConfiguration(after = ToolCallingAutoConfiguration.class)
@ConditionalOnClass(ChatClient.class)
@EnableConfigurationProperties(ChatClientBuilderProperties.class)
@ConditionalOnProperty(prefix = ChatClientBuilderProperties.CONFIG_PREFIX, name = "enabled", havingValue = "true",
        matchIfMissing = true)
public class ChatClientAutoConfiguration {
```

工具 advisor 的 builder 也由容器提供，并把配置属性带进去：

```java
@Bean
@ConditionalOnMissingBean
@ConditionalOnBean(ToolCallingManager.class)
ToolCallingAdvisor.Builder<?> toolCallingAdvisorBuilder(ChatClientBuilderProperties properties,
        ToolCallingManager toolCallingManager,
        ObjectProvider<ToolExecutionEligibilityChecker> toolExecutionEligibilityChecker) {
    var builder = ToolCallingAdvisor.builder()
        .toolCallingManager(toolCallingManager)
        .advisorOrder(properties.getToolCalling().getAdvisorOrder());

    toolExecutionEligibilityChecker.ifAvailable(builder::toolExecutionEligibilityChecker);

    return builder;
}
```

真正的 `ChatClient.Builder` bean 是 prototype，并把禁用工具自动注册转换成一个默认 advisor 参数：

```java
@Bean
@Scope("prototype")
@ConditionalOnMissingBean
ChatClient.Builder chatClientBuilder(ChatClientBuilderProperties properties,
        ChatClientBuilderConfigurer chatClientBuilderConfigurer, ChatModel chatModel,
        ObjectProvider<ObservationRegistry> observationRegistry,
        ObjectProvider<ChatClientObservationConvention> chatClientObservationConvention,
        ObjectProvider<AdvisorObservationConvention> advisorObservationConvention,
        ObjectProvider<ToolCallingAdvisor.Builder<?>> toolCallingAdvisorBuilder) {
    ChatClient.Builder builder = ChatClient.builder(chatModel,
            observationRegistry.getIfUnique(() -> ObservationRegistry.NOOP),
            chatClientObservationConvention.getIfUnique(), advisorObservationConvention.getIfUnique(),
            toolCallingAdvisorBuilder.getIfAvailable());
    if (!properties.getToolCalling().isEnabled()) {
        builder.defaultAdvisors(AdvisorParams.toolCallingAdvisorAutoRegister(false));
    }
    return chatClientBuilderConfigurer.configure(builder);
}
```

## Customizers

`ChatClientBuilderConfigurer` 依次应用两类 customizer；旧的 `ChatClientCustomizer` 自 2.0 起已弃用：

```java
public ChatClient.Builder configure(ChatClient.Builder builder) {
    applyCustomizers(builder);
    return builder;
}

@SuppressWarnings("removal")
private void applyCustomizers(ChatClient.Builder builder) {
    if (this.customizers != null) {
        for (ChatClientCustomizer customizer : this.customizers) {
            customizer.customize(builder);
        }
    }
    if (this.builderCustomizers != null) {
        for (ChatClientBuilderCustomizer customizer : this.builderCustomizers) {
            customizer.customize(builder);
        }
    }
}
```

多模型 / 多端点时正确做法：

```java
ChatClient.Builder builder = ChatClient.builder(chatModel,
        observationRegistry.getIfUnique(() -> ObservationRegistry.NOOP),
        chatClientObservationConvention.getIfUnique(),
        advisorObservationConvention.getIfUnique(),
        toolCallingAdvisorBuilder.getIfAvailable());

return configurer.configure(builder).build();
```

## Tool AutoConfiguration

`ToolCallingAutoConfiguration` 产出三个核心 bean：`ToolCallbackResolver`、`ToolExecutionExceptionProcessor`、`ToolCallingManager`。注意 MCP 的 provider 被显式排除在启动期 `listTools()` 之外：

```java
private static final Set<String> MCP_TOOL_CALLBACK_PROVIDERS = Set.of(
        "org.springframework.ai.mcp.SyncMcpToolCallbackProvider",
        "org.springframework.ai.mcp.AsyncMcpToolCallbackProvider",
        "org.springframework.ai.mcp.modern.client.SyncModernMcpToolCallbackProvider",
        "org.springframework.ai.mcp.modern.client.AsyncModernMcpToolCallbackProvider");
```

工具调用限额由属性映射到 builder，`-1` 表示取消该项限制：

```java
Integer maxCallsPerToolDefault = limits.getMaxCallsPerToolDefault();
if (maxCallsPerToolDefault != null) {
    if (maxCallsPerToolDefault == UNLIMITED) {
        builder.unlimitedCallsPerTool();
    }
    else {
        builder.maxCallsPerTool(maxCallsPerToolDefault);
    }
}
```

## Property Prefixes at a Glance

| 前缀 | 配置类 | 作用 |
| :-- | :-- | :-- |
| `spring.ai.chat.client` | `ChatClientBuilderProperties` | 启用 builder、工具 advisor 开关与 order、内容日志 |
| `spring.ai.tools` | `ToolCallingProperties` | 限额、解析 fallback、确认策略、异常策略 |
| `spring.ai.session` | `SessionServiceProperties` | 会话 TTL、system message 开关、存储 |
| `spring.ai.<provider>.chat.*` | 各模型自动配置 | 模型名、temperature、base-url（**2.x 去掉了 `.options` 段**） |

> [!WARNING]
> 1.x 的常见写法 `spring.ai.ollama.chat.options.model` 在 2.x 变成 `spring.ai.ollama.chat.model`。从旧教程复制配置前先核对属性前缀，否则会被静默忽略或报未知属性。

## Starter Naming (Boot 4)

Boot 4 把 web starter 改名为 `spring-boot-starter-webmvc`，AI starter 也改成 `spring-ai-starter-model-<provider>` / `spring-ai-starter-vector-store-<provider>` / `spring-ai-starter-mcp-*` 这种结构（见仓库 `starters/` 目录）。旧 `spring-ai-<provider>-starter` 名称不要照抄到 2.x。

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [ChatClient](/docs/CS/AI/LLM/LangTool/SpringAI/ChatClient.md)
- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [Observability](/docs/CS/AI/LLM/LangTool/SpringAI/Observability.md)
- [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)

## References

- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/auto-configurations/models/chat/client/spring-ai-autoconfigure-model-chat-client/src/main/java/org/springframework/ai/model/chat/client/autoconfigure/ChatClientAutoConfiguration.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/auto-configurations/models/tool/spring-ai-autoconfigure-model-tool/src/main/java/org/springframework/ai/model/tool/autoconfigure/ToolCallingAutoConfiguration.java>
- <https://docs.spring.io/spring-ai/reference/getting-started.html>
