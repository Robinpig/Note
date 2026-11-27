## Introduction

Claude Code 的上下文压缩体系不是单一算法，而是**一套分层策略**：每 turn 前跑的 **Microcompact** 做轻量 tool_result 内容清理、token 接近阈值时的 **Auto-compact** 用 LLM 生成完整摘要、用户显式触发的 **Manual /compact** 支持自定义指令、**Partial compact** 允许围绕 pivotIndex 选择性压缩、API 413 错误兜底的 **Reactive compact**（feature-gated）、以及另一条平行策略 **Context Collapse**（90% commit / 95% blocking-spawn 两阶段）。外加 API 层原生的 **ContextManagement**（`clear_tool_uses` / `clear_thinking`）在服务端透明处理。

源码在 `services/compact/` 下（11 个文件），配合 `autoCompact.ts`（阈值与触发判定）、`compact.ts`（完整压缩流程）、`microCompact.ts`（轻量清理）和 `apiMicrocompact.ts`（API 层策略）。

## 为什么需要压缩

模型的 context window 是硬上限（Opus 200K、Sonnet 200K）。每个 turn 都会累积更多消息：tool_use/result、assistant text、thinking blocks。`autoCompact.ts` 的公式给出了自动压缩阈值：

```
effectiveWindow = getContextWindowForModel(model) - min(getMaxOutputTokensForModel(model), 20_000)
autoCompactThreshold = effectiveWindow - 13_000    // AUTOCOMPACT_BUFFER_TOKENS = 13,000
```

预留 20K token 给 summary 输出（"基于 p99.99 compact summary 输出 17,387 tokens"），再留 13K buffer 给"下一条 user prompt + system prompt 变化 + MCP tools 新增"——所以实际压缩触发点大约是 effectiveWindow 的 **93%**。

warning / error / blocking 三个更粗的警戒线（用于 UI 显示和硬拦截）：
- Warning：threshold - 20_000（`WARNING_THRESHOLD_BUFFER_TOKENS`）
- Error：threshold - 20_000（同 warning，常量相等但保持独立便于后续调优）
- Blocking limit：effectiveWindow - 3_000（`MANUAL_COMPACT_BUFFER_TOKENS`，超过就禁止继续发 prompt）

## 压缩策略全景

```text
                     ┌─────────────────────────────────────┐
                     │   每 turn 开始前，query() 调用        │
                     │   microcompactMessages()            │
                     └──────────┬──────────────────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
    Time-based MC       Cached MC         (legacy MC 已移除)
    间隙超阈值          用 cache_edits
    清 tool_result       不清本地消息
              │                 │
              └────────┬────────┘
                       │
                       ▼ autoCompactIfNeeded()
                       │
              ┌────────┴────────┐
              │                 │
    shouldAutoCompact?      NO → 跳过
    (token ≥ threshold)
              │
             YES
              │
     trySessionMemoryCompaction?
     ├── YES → 用 session memory 截断
     └── NO/FAIL
              │
              ▼
     compactConversation() ── LLM 生成完整摘要
              │
     Circuit breaker (连续 3 次失败放弃)
              │
              ▼ runPostCompactCleanup()

     ── 另一条平行策略（feature-gated）──
     Reactive compact: API 返回 413 prompt-too-long 时触发
     Context Collapse: 90% commit 粒度快照 / 95% blocking-spawn

     ── 用户显式触发 ──
     /compact → compactConversation(suppressFollowUpQuestions=false)
     partialCompactConversation(pivotIndex, direction)
```

## Microcompact：每 turn 都跑的轻量清理

**触发时机**：query() 在构造 normalizeMessagesForAPI 之前每 turn 都调 `microcompactMessages()`。

**不生成摘要、不调 LLM**——它只做一件事：把旧 tool_result 的 content 替换成 `'[Old tool result content cleared]'`，直接减 token 而不引入新内容。

### 三种子策略（按优先级短路）

**1. Time-based trigger**（`maybeTimeBasedMicrocompact()`）

当最后一条 assistant 消息距今超过 GrowthBook 配置的 `gapThresholdMinutes` 时触发。间隙大意味着 server-side prompt cache 已经失效（通常 server 缓存有 1h 左右 TTL），所以"保留前缀命中率"不再成立，直接 content-clear 旧 tool_results 是纯收益。

清理集合 = compactableToolIds - 最近 `keepRecent` 条（floor at 1，避免 `slice(-0)` 语义陷阱清光所有）。清除顺序：按 API round 逆序（先清最早的）。

触发后还会：
- `resetMicrocompactState()` 清除 Cached-MC 的全局注册状态（刚 content-clear 的工具在 server 侧已不存在，cached-MC 下次运行会错误地 cache_edit 一个幽灵）
- `notifyCacheDeletion()` 告诉 prompt-cache-break-detection 这是合法下降，不是 break

**2. Cached microcompact**（`cachedMicrocompactPath()`，feature `CACHED_MICROCOMPACT`）

只在主线程（`isMainThreadSource()` 前缀匹配 `repl_main_thread`，含 output-style 变体）且模型支持时启用。核心差异：**不修改本地消息内容**，而是生成 `cache_edits` block 在 API 层追加。

内部状态（`CachedMCState`）跟踪：
- `toolOrder`：工具结果注册顺序
- `registeredTools`：已注册的 tool_use_id 集合
- `deletedRefs`：已标记删除的引用

GrowthBook 配置驱动：`triggerThreshold`（累积 tool result 数超此值触发）、`keepRecent`（保留最近 N 条的 tool result 内容完整）。

待删除列表通过 `consumePendingCacheEdits()` 取出去，API 层追加在合适的位置。Pin 机制让后续请求反复发送相同 cache_edits block 维持 cache 命中。

**3. Legacy MC**（已被移除）

旧路径直接在本地 mutate tool_result content，留下 "Legacy microcompact path removed" 注释；对于不支持 Cached MC 的构建（external builds、非主线程、不支持模型），microcompactMessages 直接返回原 messages——token 压力交给 autocompact。

### Compactable tools 集合

两个 Set，分开处理：

| 集合 | 成员 | 清理粒度 |
| :--- | :--- | :--- |
| `TOOLS_CLEARABLE_RESULTS` | Bash / PowerShell / Glob / Grep / WebFetch / WebSearch / FileRead | tool_result content 清空 |
| `TOOLS_CLEARABLE_USES` | FileEdit / FileWrite / NotebookEdit | tool_use 的 input 清空（保留 output，因为写操作的 tool_use input 常常巨大） |

### 熔断器和边界条件

- **子 agent 不跑 cached MC**：`isMainThreadSource(querySource)` 守卫，子 agent 的工具注册会污染全局 cachedMCState（`resetMicrocompactState()` 在 postCompactCleanup 里只清主线程）
- **Time-based 的 `gapMinutes` 检测**：`Date.now() - lastAssistant.timestamp`，需要 timestamp 可解析（否则 `Number.isFinite` 守卫 return null）
- **clear_at_least = max 1**：`Math.max(1, config.keepRecent)`，防止 `slice(-0)` 意外清空全部 tool_result

## Auto-compact：LLM 生成摘要的完整压缩

**触发链**：`query()` → `shouldAutoCompact(messages, model, querySource)` → `autoCompactIfNeeded()`

### shouldAutoCompact 守卫（全 return false 的条件）

| 条件 | 原因 |
| :--- | :--- |
| `querySource === 'session_memory' \|\| 'compact'` | 递归守卫——compact 自己是 forked agent，再触发 autocompact 会死锁 |
| `querySource === 'marble_origami'`（context-collapse 模式） | 与 context-collapse 的 commit-start 抢门，会在 90% 时挤掉 collapse 的粒度 |
| feature `REACTIVE_COMPACT` + GrowthBook gate `tengu_cobalt_raccoon` | 纯响应式模式 suppress proactive autocompact |
| feature `CONTEXT_COLLAPSE` + `isContextCollapseEnabled()` | collapse 是 context 管理的主路径，autocompact 只做 413 fallback |
| `DISABLE_AUTO_COMPACT` / `DISABLE_COMPACT` 环境变量 | 用户显式关闭 |
| settings.json `autoCompactEnabled: false` | 用户显式关闭 |

### autoCompactIfNeeded 优先顺序

1. **Session Memory Compaction**（轻量本地压缩，`trySessionMemoryCompaction()`）——用 session memory 截断历史 messages 并注入 MEMORY.md 摘要。阈值配置 `{ minTokens: 10_000, minTextBlockMessages: 5, maxTokens: 40_000 }`（可通过 GrowthBook `tengu_sm_compact_config` 远程覆盖）
2. **compactConversation()**（LLM 完整摘要）——session memory 失败时才走到这里
3. **Circuit breaker**：连续失败累计在 `tracking.consecutiveFailures`，≥ 3 时跳过（日志里有一条 BQ 2026-03-10 的数据：1279 个 session 连续 50+ 次失败，多的到 3272，浪费 ~250K API calls/day）

### compactConversation 内部流程

**完整消息数组 → boundaryMarker + summaryMessages + 重注入的 attachments**：

1. PreCompact hooks（`executePreCompactHooks()`）——用户可以通过 hook 注入 customInstructions
2. 清理前：`stripImagesFromMessages()` 把 image/document content 替换成 `'[image]' / '[document]'` 标记，防止摘要请求本身 prompt-too-long（"尤其是 CCD sessions 用户频繁贴图"）；`stripReinjectedAttachments()` 过滤 skill_discovery/skill_listing（会被 post-compact 重新注入）
3. 调 LLM 生成摘要（两种路径二选一）：
   - **Prompt cache sharing 优先**（`promptCacheSharingEnabled` 默认 true）：`runForkedAgent(maxTurns=1)` 复用主线程的 prompt cache prefix。注释说 2026-01 实验：false 路径 cache miss 率 98%，~0.76% 的 fleet cache_creation tokens。**重要：fork 里不设 maxOutputTokensOverride**，否则会通过 Math.min 改变 budget_tokens 从而 invalidating cache
   - **Streaming fallback**：`queryModelWithStreaming({ systemPrompt: 'You are a helpful AI assistant...', thinkingConfig: disabled })`，maxOutputTokens 取 COMPACT_MAX_OUTPUT_TOKENS 与模型 max 的较小值；GrowthBook `tengu_compact_streaming_retry` 开启时最多重试 2 次（`MAX_COMPACT_STREAMING_RETRIES`）
4. **Prompt-too-long 重试循环**：`compactConversation` 和 `partialCompactConversation` 都有 `for(;;)` 循环——如果 summary 返回以 `PROMPT_TOO_LONG_ERROR_MESSAGE` 开头，调 `truncateHeadForPTLRetry()` 丢弃最老的 API round groups（tokenGap 精确计算或 20% fallback），最多重试 3 次。注释里有 CC-1180 issue 参考
5. 压缩完成后清理 `readFileState.clear()` 和 `loadedNestedMemoryPaths.clear()`（**不**清 sentSkillNames——~4K tokens 成本换 marginal benefit）
6. 重注入 attachments（异步并行）：
   - **File history attachments**（`POST_COMPACT_MAX_FILES_TO_RESTORE = 5` 个文件，`POST_COMPACT_MAX_TOKENS_PER_FILE = 5_000`）——最近访问过的文件通过 FileReadTool 重新引入，避免模型重复读取
   - **Async agent attachments**——跨 agent 协作上下文
   - **Plan / Plan mode / Skill attachments**——按当前状态注入
   - **Delta attachments**（`getDeferredToolsDeltaAttachment` / `getAgentListingDeltaAttachment` / `getMcpInstructionsDeltaAttachment`）——工具/agent/MCP 服务器的 schema 和描述
7. 执行 sessionStart hooks（`processSessionStartHooks('compact')`）
8. 创建 boundaryMarker（`createCompactBoundaryMessage(compactMode, preCompactTokenCount, lastMessageUuid)`）——system message，包含 compactMetadata（auto/manual、preCompactTokenCount、preservedSegment anchorUuid）
9. summaryMessages：单条 user message，content 是 `getCompactUserSummaryMessage(summary, suppressFollowUpQuestions, transcriptPath)` 生成的摘要文本
10. **Session metadata 重追加**（`reAppendSessionMetadata()`）——自定义 session title/tag 必须维持在 transcript 尾部 16KB 窗口内，否则 `--resume` 显示 auto-generated title
11. PostCompact hooks（`executePostCompactHooks()`）

### StreamCompactSummary 的细节

- compact LLM 调用的 system prompt 被简化成 `'You are a helpful AI assistant tasked with summarizing conversations.'`，thinking disabled
- 只给 `FileReadTool`（启用 tool search 时加 `ToolSearchTool` + MCP tools）——**不允许工具修改**，`createCompactCanUseTool()` 强制 deny
- **Keep-alive**：远程 session（IDE Bridge）场景下 compact API 可能跑 5-10 秒没消息流动，WebSocket 会因 idle timeout 被断。每 30 秒发 `sendSessionActivitySignal()` + 重 emit `'compacting'` status 保持活跃

## Partial compact：围绕 pivotIndex 的选择性压缩

`partialCompactConversation(allMessages, pivotIndex, context, direction)` 支持两个方向：

| 方向 | messagesToSummarize | messagesToKeep | Prompt Cache 影响 |
| :--- | :--- | :--- | :--- |
| `up_to`（默认） | 前半部分 slice(0, pivotIndex) | 后半部分 slice(pivotIndex)，**过滤**旧 boundary + summary | Invalidated（summary 在 kept 前） |
| `from` | 后半部分 slice(pivotIndex) | 前半部分 slice(0, pivotIndex)，**保留**旧 boundary + summary | 保留（summary 在 kept 后） |

关键实现：
- `up_to` 方向的 keep 必须 strip 旧 boundary 和 compact summary（因为新 summary 在 keep 前面，旧的 `findLastCompactBoundaryIndex` backward scan 会错误地以旧 boundary 为锚）
- Boundary 的 `preservedSegment` 注解——`up_to` 的 anchorUuid 是最后一条 summary message；`from` 的 anchorUuid 是 boundary 自己。transcript loader 用这个 patch head→anchor 链
- 支持 `userFeedback`（用户附加的上下文）和 GrowthBook 注入的 hookInstructions 合并成 compactInstructions

## API Context Management：服务端原生压缩

`apiMicrocompact.ts` 定义了直接在 API 请求里传的 `ContextManagementConfig`（通过 `getAPIContextManagement()` 生成），由 Anthropic API 原生 context management 处理：

### clear_tool_uses_20250919

| 参数 | 说明 |
| :--- | :--- |
| `trigger.input_tokens` | 超过此 input_tokens 阈值触发（默认 180_000） |
| `clear_at_least.input_tokens` | 至少清理这么多 tokens（默认 trigger - keepTarget = 140_000） |
| `clear_tool_inputs` | 这些工具的 tool_result content 清空（shell、glob、grep、FileRead、WebFetch、WebSearch） |
| `exclude_tools` | 这些工具的 tool_use input 清空（FileEdit、FileWrite、NotebookEdit） |

### clear_thinking_20251015

辅助策略：清理旧 assistant turn 的 thinking blocks。参数 `keep: 'all' | { type: 'thinking_turns', value: N }`。

当 gap 超过 1h（time-based MC 已触发）且 `clearAllThinking = true` 时，`keep.value = 1`（API schema 要求 ≥ 1，omitting 会 fallback 到模型默认值 "all"）。

## Reactive compact 与 Context Collapse（feature-gated）

`autoCompact.ts` 和 `postCompactCleanup.ts` 里有完整的守卫逻辑，但这两个模块的实际代码在快照里没有（被 Bun 裁剪）。设计意图：

**Reactive compact**（`feature('REACTIVE_COMPACT')`）：
- 只在 API 返回 413 prompt-too-long 时触发，不做 proactive 压缩
- GrowthBook gate `tengu_cobalt_raccoon` 开启时，`shouldAutoCompact()` return false 抑制所有 proactive autocompact
- 这让 API 成为触发者，压缩精确发生在真正超限时

**Context Collapse**（`feature('CONTEXT_COLLAPSE')`）：
- 两阶段门控：**90% commit**（生成细粒度快照，上下文正常继续）→ **95% blocking-spawn**（强制 spawn 新 turn，commit 快照 + 新 prompt）
- `resetContextCollapse()` 在 postCompactCleanup 里只对主线程调——子 agent 共享模块级状态，reset 会破坏主线程的 committed log
- Context Collapse 与 autocompact 互斥：`shouldAutoCompact()` 检测 `isContextCollapseEnabled()` 后 return false，因为 autocompact 在 ~93% 触发点会挤掉 collapse 在 90% 的粒度快照

## groupMessagesByApiRound：API round 分组

压缩的 prompt-too-long 重试（`truncateHeadForPTLRetry`）需要能"丢掉最早 N 轮 API 请求"而不是 N 条消息。分组规则（`grouping.ts`）：

```
边界 = 新 assistant message（不同 message.id 与上一条）
     && current 非空
```

Streaming 时 API 可能 yield 多个 assistant chunk 共享同一个 id——同一 id 的所有消息（含 interleaved 的 tool_result）都在同一组。注释里的例子：`[tu_A(id=X), result_A, tu_B(id=X)]` → 同一组。

Malformed conversation（dangling tool_use 截断）由后续 compact agent 的 `ensureToolResultPairing` 修复，不在分组层做防御。

## postCompactCleanup：压缩后清理

`runPostCompactCleanup(querySource)` 是所有压缩路径共用的清理函数，做的事：

| 清理项 | 说明 |
| :--- | :--- |
| `resetMicrocompactState()` | Cached MC 全局注册状态清空 |
| `resetContextCollapse()` | 只对主线程（`isMainThreadCompact`）——子 agent 共享上下文 |
| `getUserContext.cache.clear()` + `resetGetMemoryFilesCache()` | getUserContext 的 memoized 层需要清，否则 next turn 命中缓存导致 arm 的 InstructionsLoaded hook 不触发 |
| `clearSystemPromptSections()` / `clearClassifierApprovals()` / `clearSpeculativeChecks()` | 各类 tracking 状态清零 |
| `clearSessionMessagesCache()` | transcript 摘要缓存清零 |

**不清理**：sentSkillNames（~4K tokens）、invoked skills（需要跨 compact 存活以在后续 attachment 里保留完整 skill text）。

## 压缩后消息结构（buildPostCompactMessages 统一排序）

```text
[boundaryMarker]                      ← systemCompactBoundary, 带 preCompactTokenCount + preservedSegment 注解
  [summaryMessages]                   ← 单条 user message, content = getCompactUserSummaryMessage()
  [messagesToKeep]                    ← （仅 partial compact）保留的原始消息
  [file history attachments]          ← 最近访问过的文件通过 FileReadTool 重新引入
  [async agent attachments]            ← 跨 agent 协作上下文
  [plan / plan mode / skill]          ← 按当前状态注入
  [delta attachments]                 ← 工具 schema / agent listing / MCP instructions
  [sessionStart hookResults]          ← processSessionStartHooks('compact')
```

Engine 在 `normalizeMessagesForAPI()` 前过滤掉 `SystemCompactBoundaryMessage`，boundary 本身不发给模型，但 `messagesToKeep`、summary 和 attachments 都会。

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)

## References

- [Anthropic Context Management](https://docs.anthropic.com/en/docs/build-with-claude/context-management)
- [API Reference: Context Management](https://docs.anthropic.com/en/api/messages)
