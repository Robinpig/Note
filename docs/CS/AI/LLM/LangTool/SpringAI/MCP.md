# MCP

## Introduction

Spring AI 同时是 MCP **客户端**（把外部 MCP Server 的工具接进本地 `ToolCallback` 列表）和 MCP **服务端**（把本地 `@Tool` 暴露给 Claude Desktop 等宿主）。2.1 里 MCP 工具与本地工具在 advisor 链看来没有区别——都走 [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md) 的同一条循环。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。代码在 `mcp/` 目录；自动配置在 `auto-configurations/mcp/`，starter 在 `starters/`。

三个要点：

- `SyncMcpToolCallbackProvider` / `AsyncMcpToolCallbackProvider` 实现 `ToolCallbackProvider`，会被 `ToolCallingAutoConfiguration` 收集进 resolver；**但 MCP provider 被排除在启动期 `listTools()` 之外**，避免过早初始化连接。
- 工具名前缀由 `McpToolNamePrefixGenerator` 生成，用于区分同名本地工具与远程工具；模型可能截断工具名，框架会打警告并提示用前缀生成器调整。
- 2.1 并存两套客户端 API：传统 `McpAsyncClient` / `McpSyncClient` 与 `modern/client/` 下的 `*ModernMcpClientScope`，后者带独立的 filter / name generator / change listener。

## Client Side: From MCP Tools to ToolCallback

provider 把多个 MCP server 的工具聚合成 Spring AI 的 `ToolCallback`，并做缓存与失效：

```java
public class AsyncMcpToolCallbackProvider implements ToolCallbackProvider, ApplicationListener<McpToolsChangedEvent> {

    private final McpToolFilter toolFilter;

    private final List<McpAsyncClient> mcpClients;

    private final McpToolNamePrefixGenerator toolNamePrefixGenerator;

    private final ToolContextToMcpMetaConverter toolContextToMcpMetaConverter;

    private final @Nullable ToolCallbackProvider modernToolCallbackProvider;

    private volatile boolean invalidateCache = true;

    private volatile List<ToolCallback> cachedToolCallbacks = List.of();
```

它监听 `McpToolsChangedEvent` 重新拉取工具列表，因此 server 侧工具变更不需要重启应用。

`ToolCallingAutoConfiguration` 明确把四类 provider 按名字排除，防止启动时调用 `getToolCallbacks()` 触发远端 `listTools()`：

```java
private static final boolean isMcpToolCallbackProvider(ResolvableType type) {
    if (MCP_TOOL_CALLBACK_PROVIDERS.contains(type.getType().getTypeName())) {
        return true;
    }
    var superType = type.getSuperType();
    return superType != ResolvableType.NONE && isMcpToolCallbackProvider(superType);
}
```

> [!NOTE]
> 1.x 的 `SpringBeanToolCallbackResolver` 允许裸 `Function` bean 通过 `toolNames(...)` 按名称解析；2.x 已移除，工具必须显式注册成 `ToolCallback` bean 或 `ToolCallbackProvider`。这一变化对 MCP 集成同样适用。

## Tool Name Collision

混合本地与远程工具时，名字冲突由 `ChatClient` 在合并 tools 时校验（`ToolCallingChatOptions.validateToolCallbacks`），重复会抛异常；但直接调 `ChatModel.call()` 或手写循环时**不会**自动校验，按名字解析时第一个 callback 会静默胜出——这是潜在的安全风险。

`DefaultToolCallingManager` 在找不到 callback 时给出的提示直接指向前缀生成器：

```java
private static final String POSSIBLE_LLM_TOOL_NAME_CHANGE_WARNING_START = "LLM may have adapted the tool name '";
private static final String POSSIBLE_LLM_TOOL_NAME_CHANGE_WARNING_END
        = "', especially if the name was truncated due to length limits. If this is the case, you can customize the prefixing and processing logic using McpToolNamePrefixGenerator";
```

## Server Side

把本地工具暴露为 MCP server 时，框架反向做同样的事：把 `MethodToolCallback` / `FunctionToolCallback` 注册成 MCP `Tool` 定义，由自动配置的 server 处理 `tools/list` 与 `tools/call`。传输层可选 stdio（桌面宿主）与 HTTP SSE / streamable HTTP（远程）；具体 starter 名称随 Boot 4 改版，以仓库 `starters/` 目录为准。

## Confirmation for MCP Tools

MCP 工具通常不能加 `@Tool(requiresConfirmation = true)` 注解，2.1 提供属性方式按**模型看到的名字（含前缀）**声明需要确认：

```properties
spring.ai.tools.confirmation.tools=prefix_delete_file,prefix_drop_table
```

确认策略叠加逻辑见 [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md?id=human-in-the-loop)：属性、`ToolCallConfirmationPolicy` bean 与工具元数据的 `requiresConfirmation` 是「或」关系，只有 `spring.ai.tools.confirmation.enabled=false` 能关掉元数据那一路。

## Links

- [MCP Protocol Overview](/docs/CS/AI/LLM/Protocol/MCP.md)
- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Tool Calling](/docs/CS/AI/LLM/LangTool/SpringAI/ToolCalling.md)
- [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)

## References

- <https://github.com/spring-projects/spring-ai/tree/v2.1.0/mcp>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/auto-configurations/models/tool/spring-ai-autoconfigure-model-tool/src/main/java/org/springframework/ai/model/tool/autoconfigure/ToolCallingAutoConfiguration.java>
- <https://docs.spring.io/spring-ai/reference/api/mcp/mcp-overview.html>
