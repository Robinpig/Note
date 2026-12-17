## Introduction

Engine 是 Claude Code 的心脏——它驱动每一次 turn：组装系统提示词 → 发送消息 → 解析流式响应 → 执行工具 → 把结果推回消息列表 → 再发下一轮请求。所有会话状态（messages、file cache、token usage）都在这里持久化，跨 turn 存活。

Engine 有两套并行实现：`QueryEngine.ts`（类封装，头less / SDK 路径使用）和 `query.ts`（函数式，REPL 主循环使用）。两者核心循环同构，前者把后者的关键步骤封进 `submitMessage()` 生成器。本页先讲 `submitMessage()` 因为它的代码路径更清晰，再回到 REPL 主循环。

## QueryEngine 主循环

`submitMessage(prompt)` 是一个 async generator，每次 yield 一个 `SDKMessage`（user / assistant / tool_result / progress / status）。内部状态全存在实例字段上：

```typescript
export class QueryEngine {
  private mutableMessages: Message[]
  private readFileState: FileStateCache
  private permissionDenials: SDKPermissionDenial[]
  private totalUsage: NonNullableUsage
  private discoveredSkillNames: Set<string>
  private loadedNestedMemoryPaths: Set<string>
}
```

核心步骤按顺序走：

**1. Fetch prompt parts（并行三件套）**

`fetchSystemPromptParts()` 用 `Promise.all` 同时拿 defaultSystemPrompt、userContext、systemContext，避免了 `constants/prompts.ts` 和 `context.ts` 这两个高层依赖互相 import 的循环。

```typescript
const [defaultSystemPrompt, userContext, systemContext] = await Promise.all([
  customSystemPrompt !== undefined
    ? Promise.resolve([])
    : getSystemPrompt(tools, mainLoopModel, additionalWorkingDirectories, mcpClients),
  getUserContext(),
  customSystemPrompt !== undefined ? Promise.resolve({}) : getSystemContext(),
])
```

custom prompt 一旦传入 default prompt 和 systemContext 就全跳过——这是"完全替换而非叠加"语义。

**2. 组装最终 systemPrompt**

顺序是 custom/default → memory mechanics（可选，SDK 且 `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` 开启时注入）→ appendSystemPrompt。Coordinator 模式和 agent prompt 的 replace/append 逻辑在 `buildEffectiveSystemPrompt()` 里处理（见 [System_Prompt](/docs/CS/Framework/ClaudeCodeSnapshot/System_Prompt.md)）。

**3. 构造 CanUseTool 包装器**

原始 `canUseTool` 函数被包一层，用于追踪 permission denial——每当返回 behavior 不是 `'allow'`，就记录到 `permissionDenials` 数组，最终通过 SDK status 报给调用方。

**4. 调用 query() 主循环**

把上面准备好的 systemPrompt、userContext、canUseTool、toolUseContext 一起塞进 `query()`，后者负责真正的 API 调用 + 工具执行循环。query() 结束后，QueryEngine 把所有新消息 append 到 `mutableMessages`，并 flush transcript。

## query() 内部循环

query.ts 是一个 generator 函数，核心循环长这样：

```typescript
while (true) {
  // 1. 把 normalized messages + systemPrompt 发给 Anthropic API
  const stream = await apiClient.messages.stream({ system: systemPrompt, messages, tools })

  // 2. 处理流式事件
  for await (const event of stream) {
    if (event.type === 'content_block_delta') {
      // text_delta → 追加到当前 assistant message
      // thinking_delta → 追加到 thinking block
    }
    if (event.type === 'content_block_start') {
      // content_block.type === 'tool_use' → 收集 toolUse blocks
    }
  }

  // 3. 判断终态
  if (response.stop_reason === 'end_turn' || 'max_tokens' || 'stop_sequence') break

  // 4. 有 tool_use blocks → 执行
  if (toolUseBlocks.length > 0) {
    const toolResults = []
    for await (const update of runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)) {
      toolResults.push(update.message)
    }
    messages.push(...assistantToolUses, ...toolResults)
    continue  // 回到循环顶部，把新消息发给 API
  }
}
```

### runTools：按并发安全分批执行

`runTools()` 不会盲目并发——它先调用 `partitionToolCalls()` 对每个 toolUse block 跑 `tool.isConcurrencySafe(parsedInput)`，按结果分成两批：
- 同批所有块都是 concurrencySafe → 用 `runToolsConcurrently()` 并发跑（上限 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`，默认 10）
- 否则 → 用 `runToolsSerially()` 串行跑

串行批中每个工具执行完可能返回 `contextModifier`——一个 `(context) => context` 函数，用于回写 `ToolUseContext`（比如更新 file state cache 或追加已打开文件列表）。并发批执行时先收集所有 modifier，等批次全部完成后**按顺序依次应用**，避免并发回写的竞争。

### StreamingToolExecutor

`services/tools/StreamingToolExecutor.ts` 处理工具内部的流式输出——Bash 实时 stdout/stderr、Agent 子进程输出、以及 LSP 诊断更新。工具可以通过 progress 事件把长任务的增量输出推到 UI，而不是等到结束才一次性返回。

## 上下文压缩（Compaction）

压缩在三个时机触发：
1. **Auto compact**（`services/compact/autoCompact.ts`）：token 数量接近 context window 时自动触发，模型返回压缩摘要替换历史消息
2. **Context collapse**（`feature('CONTEXT_COLLAPSE')` 守卫）：更激进的折叠，用模型总结但保留完整 tool result 引用
3. **Manual compact**（`/compact` 命令）：用户显式触发

压缩后的 messages 里原来的消息被替换成一条 `SystemCompactBoundaryMessage` + 压缩摘要，`normalizeMessagesForAPI()` 在发 API 前会过滤掉 compact boundary 本身，只保留有效消息。

## 重试与 Fallback

`services/api/withRetry.ts` 定义了可重试错误分类（`categorizeRetryableAPIError`）：
- 429 (rate limit)、5xx、网络超时 → 指数退避重试（最多 3 次）
- 401 / 403 → 直接中断，让 UI 提示重新认证
- 400 prompt too long → 触发 compact 后重试一次

模型 fallback 在 `models.ts` 里配置——主模型返回特定错误时切换到 fallbackModel 重跑。

## Cost Tracking

`cost-tracker.ts` 和 `services/api/logging.ts` 负责追踪每次 turn 的 token usage（input + output）和累计成本。QueryEngine.config 里的 `maxBudgetUsd` 和 `taskBudget.total` 是硬上限——超过就停止后续 turn 并返回预算超限状态。

## QueryEngine vs query()：两套循环的关系

QueryEngine 是 SDK/headless 友好的封装——它把 `mutableMessages`、totalUsage、permissionDenials 都包在实例里，外部调用方只管 `submitMessage()` 拿 generator。query() 是函数式的、更贴近 REPL 主循环的实现——消息数组和上下文作为参数传入和返回，被 REPL.tsx 用 hooks 驱动。

快照里两套代码同时存在且同构，推断是过渡状态——QueryEngine 是抽出来要被 REPL 最终替换掉的抽象层。

## Links

- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)
- [Permission_System](/docs/CS/Framework/ClaudeCodeSnapshot/Permission_System.md)
- [System_Prompt](/docs/CS/Framework/ClaudeCodeSnapshot/System_Prompt.md)
- [Agent_Swarm](/docs/CS/Framework/ClaudeCodeSnapshot/Agent_Swarm.md)

## References

- [Anthropic Messages API](https://docs.anthropic.com/en/api/messages)
- [Ink Documentation](https://github.com/vadimdemedes/ink#readme)
