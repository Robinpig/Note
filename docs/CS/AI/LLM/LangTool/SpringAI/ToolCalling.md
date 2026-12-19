# Tool Calling

## Introduction

Spring AI 2.x 的工具调用已经从 `ChatModel` 内部搬到 `ChatClient` 的 advisor 链中：`ToolCallingAdvisor` 自己驱动「模型返回 tool call → 执行工具 → 结果回填 → 再问模型」的循环。模型只负责**请求**工具，真正的执行权始终在应用侧。

> 版本基线：Spring AI 2.1.0（`v2.1.0`）。实现位于 `spring-ai-client-chat` 的 `ToolCallingAdvisor` 与 `spring-ai-model` 的 `DefaultToolCallingManager`。

三个必须先纠正的认知：

- **直接调 `ChatModel.call()` 不会执行工具。** 1.x 的 per-model 内部循环已被移除；2.x 必须用 `ChatClient`（或自己驱动 `ToolCallingManager.executeToolCalls()`）。
- **`ToolCallingAdvisor` 默认总是自动注册**，即使本次请求没有声明任何工具——为了接住其他 advisor 在运行时动态注入的工具。链上最多只能有一个 `ToolAdvisor`，多注册直接抛 `IllegalStateException`。
- **确认（human-in-the-loop）是「暂停循环」而非「终止」**：整批工具调用一个都不执行，响应里带上待决策的 key；应用用 `ToolCallDecisions` 恢复后继续。

## The Recursive Loop

`adviseCall()` 的主循环里，每一轮都用 `callAdvisorChain.copy(this).nextCall(...)` 调用**本 advisor 之后**的 advisor，这样 memory / RAG 等可以观察到每一轮，而工具 advisor 自身不会重入。

```java
ChatOptions options = chatClientRequest.prompt().getOptions();
if (!(options instanceof ToolCallingChatOptions toolCallingChatOptions)) {
    // No tool calling options - skip the tool calling advisor
    return callAdvisorChain.nextCall(chatClientRequest);
}

chatClientRequest = this.doInitializeLoop(chatClientRequest, callAdvisorChain);

var instructions = chatClientRequest.prompt().getInstructions();
// Always the complete history for this turn, independent of what
// doGetNextInstructionsForToolCall trims `instructions` down to for forwarding
// to the rest of the chain (e.g. for a memory advisor nested inside the loop
// that doesn't itself de-duplicate). This is what the ToolCallingManager sees,
// so trimming the forwarded prompt never hides earlier rounds from its tool
// call limit counting.
var fullTurnHistory = instructions;
```

```java
do {
    // Before Call
    var processedChatClientRequest = ChatClientRequest.builder()
        .prompt(new Prompt(instructions, toolCallingChatOptions))
        .context(chatClientRequest.context())
        .build();

    processedChatClientRequest = this.doBeforeCall(processedChatClientRequest, callAdvisorChain);

    toolCallingChatOptions = (ToolCallingChatOptions) processedChatClientRequest.prompt().getOptions();

    chatClientResponse = callAdvisorChain.copy(this).nextCall(processedChatClientRequest);

    chatClientResponse = this.doAfterCall(chatClientResponse, callAdvisorChain);

    // After Call
    ChatResponse chatResponse = chatClientResponse.chatResponse();
    usageAccumulator.addRoundResponse(chatResponse);
    isToolCall = this.toolExecutionEligibilityChecker.isToolCallResponse(chatResponse);

    if (isToolCall) {
        Assert.notNull(chatResponse, "redundant check that should never fail, but here to help NullAway");

        ToolExecutionResult toolExecutionResult;
        try {
            toolExecutionResult = this.toolCallingManager
                .executeToolCalls(new Prompt(fullTurnHistory, toolCallingChatOptions), chatResponse);
        }
        catch (ToolCallLimitExceededException ex) {
            // Return the breach as a single generation - directly to the
            // application client instead of looping back to the LLM.
            chatClientResponse = chatClientResponse.mutate()
                .chatResponse(ChatResponse.builder()
                    .from(chatResponse)
                    .generations(List.of(ex.buildGeneration()))
                    .build())
                .build();
            break;
        }
        catch (ToolCallConfirmationRequiredException ex) {
            chatClientResponse = paused(chatClientResponse, chatResponse, ex);
            break;
        }

        fullTurnHistory = toolExecutionResult.conversationHistory();

        if (toolExecutionResult.returnDirect()) {
            // Return tool execution result directly to the application client
            // instead of returning it to the LLM.
            chatClientResponse = chatClientResponse.mutate()
                .chatResponse(ChatResponse.builder()
                    .from(chatResponse)
                    .generations(ToolExecutionResult.buildGenerations(toolExecutionResult))
                    .build())
                .build();
            break;
        }

        instructions = this.doGetNextInstructionsForToolCall(processedChatClientRequest, chatClientResponse,
                toolExecutionResult);
    }

}
while (isToolCall); // loop until no tool calls are present

chatClientResponse = usageAccumulator.applyAccumulatedUsage(chatClientResponse);
return this.doFinalizeLoop(chatClientResponse, callAdvisorChain);
```

三个退出条件：**没有 tool call**、**超限**、**需要人工确认或 `returnDirect`**。默认执行资格检查只看 `chatResponse.hasToolCalls()`；.provider 若用不同 finish reason，可通过 `ToolExecutionEligibilityChecker` 覆盖。

### History vs Forwarded Prompt

循环内部维护两份历史：`fullTurnHistory` 给 `ToolCallingManager` 用于计数与回填，转发给下游 advisor 的 `instructions` 可被裁剪。当 `conversationHistoryEnabled=false`（链上已有下游 `MemoryAdvisor` 时自动关闭），每轮只发 system message + 最后一条消息：

```java
protected List<Message> doGetNextInstructionsForToolCall(ChatClientRequest chatClientRequest,
        ChatClientResponse chatClientResponse, ToolExecutionResult toolExecutionResult) {

    if (!this.conversationHistoryEnabled) {
        List<Message> history = toolExecutionResult.conversationHistory();
        if (history.isEmpty()) {
            return history;
        }
        return List.of(chatClientRequest.prompt().getSystemMessage(), history.get(history.size() - 1));
    }

    return toolExecutionResult.conversationHistory();
}
```

## Registration and Order

`DefaultChatClientRequestSpec.buildAdvisorChain()` 在每次 `call()` / `stream()` 时做三件事：

```java
private void autoRegisterToolCallingAdvisor() {

    boolean autoRegisterDisabled = Boolean.FALSE
        .equals(this.advisorParams.get(ChatClientAttributes.TOOL_CALLING_ADVISOR_AUTO_REGISTER.getKey()));
    if (autoRegisterDisabled) {
        return;
    }

    boolean hasToolCallingAdvisor = this.advisors.stream().anyMatch(a -> a instanceof ToolAdvisor);
    if (hasToolCallingAdvisor) {
        return;
    }

    int configuredOrder = this.toolCallingAdvisorBuilder.getAdvisorOrder();

    boolean hasDownstreamMemoryAdvisor = this.advisors.stream()
        .anyMatch(a -> a instanceof MemoryAdvisor && a.getOrder() > configuredOrder);

    this.advisors.add(this.toolCallingAdvisorBuilder.copy()
        .conversationHistoryEnabled(!hasDownstreamMemoryAdvisor)
        .build());
}

private void validateSingleToolAdvisor() {
    List<Advisor> toolAdvisors = this.advisors.stream().filter(a -> a instanceof ToolAdvisor).toList();
    if (toolAdvisors.size() > 1) {
        String names = String.join(", ",
                toolAdvisors.stream().map(a -> a.getName() + " (order=" + a.getOrder() + ")").toList());
        throw new IllegalStateException("At most one ToolAdvisor is allowed in the advisor chain, but found "
                + toolAdvisors.size() + ": [" + names + "]");
    }
}
```

关闭方式有两种：全局 `spring.ai.chat.client.tool-calling.enabled=false`，或单次 `.advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))`。关掉之后工具定义仍会发给模型，但响应中的 tool call 不会自动执行，需要自己调 `ToolCallingManager.executeToolCalls(prompt, chatResponse)` 并用 `ToolExecutionResult.conversationHistory()` 构造下一轮 Prompt。

order 决定「哪些 advisor 在循环内」：只有 order **大于** `ToolCallingAdvisor` 的 advisor 会被 `copy(this)` 保留、每轮重跑。默认 `DEFAULT_ORDER = HIGHEST_PRECEDENCE + 300`。相关配置：

```java
private int advisorOrder = ToolCallingAdvisor.DEFAULT_ORDER;
```

```properties
spring.ai.chat.client.tool-calling.enabled=true
spring.ai.chat.client.tool-calling.advisor-order=-2147483348
```

## Tool Abstraction and Execution

`ToolCallback` 是工具的最小契约：`ToolDefinition`（name / description / JSON schema）+ `ToolMetadata`（如 `returnDirect`）+ `call(input, context)`。内置实现有 `MethodToolCallback`（`@Tool` 方法）、`FunctionToolCallback`（lambda）以及 MCP 的 callback。

`DefaultToolCallingManager.doExecuteToolCalls()` 挑选第一个含 tool call 的 generation，执行后构造新的会话历史。默认限额与解析策略：

```java
public static final int DEFAULT_MAX_CALLS_PER_TOOL = 40;

public static final int DEFAULT_MAX_TOTAL_TOOL_CALLS = 150;
```

```java
/**
 * Whether a call to a tool that is not part of the request's tool callbacks may still
 * be executed by resolving it through the ToolCallbackResolver. When
 * false (the default), the tools attached to the request are the only tools
 * that can be executed.
 */
private final boolean resolutionFallbackEnabled;
```

执行单个工具时，超限、拒绝、`returnDirect` 与异常处理的顺序很关键：

```java
ToolCallDecision decision = (decisions != null) ? decisions.decisionOn(toolCallKeys.get(i)) : null;
if (decision != null && !decision.allowed()) {
    // A denied call does not run; the model receives the decision's message
    toolResponses
        .add(new ToolResponseMessage.ToolResponse(toolCall.id(), toolName, decision.denyMessage()));
    denied = true;
    continue;
}

totalToolCallCount++;
int toolCallCount = toolCallCounts.merge(toolName, 1, Integer::sum);

ToolCallLimits.Breach limitBreach = this.toolCallLimits.check(toolName, toolCallCount, totalToolCallCount);
if (limitBreach != null) {
    toolResponses.add(new ToolResponseMessage.ToolResponse(toolCall.id(), toolName, limitBreach.message()));

    if (this.toolCallLimits.onLimitExceeded() == ToolCallLimitBehavior.THROW) {
        ToolResponseMessage partialToolResponseMessage = ToolResponseMessage.builder()
            .responses(toolResponses)
            .build();
        List<Message> partialConversationHistory = buildConversationHistoryAfterToolExecution(
                prompt.getInstructions(), assistantMessage, partialToolResponseMessage);
        ToolExecutionResult partialToolExecutionResult = ToolExecutionResult.builder()
            .conversationHistory(partialConversationHistory)
            .returnDirect(Objects.requireNonNullElse(returnDirect, false))
            .build();
        throw new ToolCallLimitExceededException(limitBreach.toolName(), limitBreach.limit(),
                partialToolExecutionResult);
    }

    // ToolCallLimitBehavior.RETURN_ERROR_RESPONSE: skip invoking this tool
    // call but keep processing the rest of the batch.
    continue;
}
```

```java
if (returnDirect == null) {
    returnDirect = toolCallback.getToolMetadata().returnDirect();
}
else {
    returnDirect = returnDirect && toolCallback.getToolMetadata().returnDirect();
}
```

> [!NOTE]
> `returnDirect` 是**与运算**：只有当整批调用里的每个工具都声明 direct，且没有调用被拒绝，结果才直接返回给应用。任一工具为 false 就回到模型。

## Human-in-the-Loop

`@Tool(requiresConfirmation = true)` 或 `spring.ai.tools.confirmation.tools` 可以让某工具的调用需要人工批准。策略是「叠加」而非「覆盖」：属性与 `ToolCallConfirmationPolicy` bean 用 `or` 合并，只有显式 `spring.ai.tools.confirmation.enabled=false` 才能忽略工具自身的 `requiresConfirmation`。

暂停时**整批 tool call 都不执行**，并把待决策 key 放进响应 metadata：

```java
private static ChatClientResponse paused(ChatClientResponse response, ChatResponse chatResponse,
        ToolCallConfirmationRequiredException ex) {
    return response.mutate()
        .chatResponse(ChatResponse.builder()
            .from(chatResponse)
            .metadata(ToolCallDecisions.AWAITING_DECISION_METADATA_KEY, ex.getToolCallIds())
            .build())
        .build();
}
```

恢复调用 `executeToolCalls(prompt, chatResponse, decisions)`；`checkDecisions` 强制这一批的每个 tool call 都有决策，且允许的调用必须能在 prompt 携带的 callbacks 中找到——防止暂停期间工具列表变化带来的越权执行。

流式侧暂停时，模型回复的文本已经发出，最后一个 chunk 只带 tool call 部分与待决策 key，便于 UI 展示后等待批准。

## Configuration Summary

| 属性 | 默认 | 说明 |
| :-- | :-- | :-- |
| `spring.ai.chat.client.tool-calling.enabled` | `true` | 是否自动注册 advisor |
| `spring.ai.chat.client.tool-calling.advisor-order` | `HIGHEST_PRECEDENCE + 300` | 决定哪些 advisor 在循环内 |
| `spring.ai.tools.limits.max-calls-per-tool-default` | `40` | 单工具每轮调用上限，`-1` 取消 |
| `spring.ai.tools.limits.max-total-tool-calls` | `150` | 每轮总调用上限，`-1` 取消 |
| `spring.ai.tools.limits.on-limit-exceeded` | `THROW` | 或 `RETURN_ERROR_RESPONSE` |
| `spring.ai.tools.resolution.fallback.enabled` | `false` | 是否允许按名字解析请求外的工具 |
| `spring.ai.tools.confirmation.enabled` | `true` | 是否尊重 `requiresConfirmation` |
| `spring.ai.tools.throw-exception-on-error` | `false` | 工具异常抛给调用方还是回灌给模型 |

## Links

- [Spring AI Hub](/docs/CS/AI/LLM/LangTool/SpringAI/SpringAI.md)
- [Advisors](/docs/CS/AI/LLM/LangTool/SpringAI/Advisors.md)
- [Session & Compaction](/docs/CS/AI/LLM/LangTool/SpringAI/Session.md)
- [MCP](/docs/CS/AI/LLM/LangTool/SpringAI/MCP.md)
- [AutoConfiguration](/docs/CS/AI/LLM/LangTool/SpringAI/AutoConfiguration.md)
- [2.x Migration](/docs/CS/AI/LLM/LangTool/SpringAI/Migration2x.md)

## References

- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/client/advisor/ToolCallingAdvisor.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/spring-ai-model/src/main/java/org/springframework/ai/model/tool/DefaultToolCallingManager.java>
- <https://github.com/spring-projects/spring-ai/blob/v2.1.0/auto-configurations/models/tool/spring-ai-autoconfigure-model-tool/src/main/java/org/springframework/ai/model/tool/autoconfigure/ToolCallingAutoConfiguration.java>
- <https://docs.spring.io/spring-ai/reference/api/tools.html>
