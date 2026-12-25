## Introduction

这一页讲 OpenClaw 的**执行内核**：一条消息在流式模型之间怎么被反复往返，直到它变成一句回答或一次放弃。

读这一页之前先记住一件事：OpenClaw 的执行内核是**两个循环套在一起**，而且它们分属不同的包。

- **内层是真正的 tool-call 循环**，位于 `packages/agent-core`，只认「消息数组 + 工具定义 + 流式函数」，不认识 OpenClaw 的任何业务概念；
- **外层是 run 的尝试（attempt）循环**，位于 `src/agents/embedded-agent-runner`（846 个文件），负责模型目录、凭证、重试预算、压缩决策、终局结算。

分工的意义在于：内层可以被任何宿主复用（同一份 `agent-loop.ts` 既跑嵌入式 agent，也跑子代理与命令行 runner），而所有「OpenClaw 才有」的策略——换模型、降载、记用量、判失败——都堆在外层。想改行为，先判断该改哪一层：改协议语义去内层，改策略阈值去外层。

它上游是 [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) 与 [Routing](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Routing.md)（决定「跑哪个 agent、什么会话键」），下游是 [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)（transcript 与用量落盘）。模型选择与失败分类在 [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)，本页只讲**拿到模型之后怎么跑**。

<div style="text-align: center;">

![](./img/openclaw-runtime.svg)

</div>

<p style="text-align: center;">图 1. Runtime 全景：一次 run 的骨架、三层预算、四条压缩路径：左列是外层 attempt 循环的六个阶段，中列是互不替代的三层预算，右列是工具面与污染，底带是压缩的四个触发点与失败分类。</p>

## 两层循环

### 内层：`runAgentLoop`

`packages/agent-core/src/agent-loop.ts`（28 KB）暴露两个入口：`runAgentLoop(prompts, context, config, emit, signal, streamFn, runtime)` 与 `runAgentLoopContinue(...)`。第二个入口的用途是「已有历史，只要再推一轮」，它不重新提交输入消息，因此不会重置重复计数。

它的循环体是 `runLoop`。每一轮做四件事：

1. 把 `context.messages` 经 `convertToLlm` 转成 provider 格式（anthropic 的 `tool_result` block、openai 的 `tool` 角色、gemini 的 `functionResponse` 都在这一步分化）；
2. 调 `streamFn` 拿流式事件，把 token 增量转成 `agent` 事件推给 `emit`；
3. 遇到 `tool_use`（或等价结构）就进 `executeToolCalls`，执行完把结果 push 回 `context.messages`；
4. 看 `stopReason`：还有工具就继续下一轮，没有就收尾。

关键点是**工具结果的回灌位置**。工具结果不是「旁路信息」，而是被写进消息数组成为下一轮输入的一部分，所以模型的下一轮推理里天然带着上一轮的执行后果。这个设计换来一个硬约束：上下文会随着工具调用线性增长——这正是后面「压缩」存在的理由。

### 外层：`runPreparedEmbeddedLoop`

`embedded-agent-runner/run-loop.ts` 里的 `runPreparedEmbeddedLoop(refresh, input)` 是外层。它不自己实现流式协议，而是围绕内层循环安排六件事：准备运行时、开 attempt、派发、结算终局、记用量、判是否需要重试。

两层之间靠一组**回调钩子**通信，`AgentLoopConfig` 定义了它们，这也是理解外层能力的索引：

| 钩子 | 作用 | 谁用 |
| :--- | :--- | :--- |
| `convertToLlm` | 内部消息 → provider 格式 | 必需 |
| `transformContext` | 每次请求前重写消息数组 | 压缩、注入 |
| `prepareNextTurn` | 下一轮换模型 / 换思考级别 | 凭证切换、failover |
| `shouldStopAfterTurn` | 提前结束 | 预算耗尽、终局判定 |
| `getSteeringMessages` / `getFollowUpMessages` | 取用户中途插话 | 队列消息、follow-up |
| `beforeToolCall` / `afterToolCall` | 工具执行前后拦截 | 权限、审批、观察 |
| `completesToolTurn` | 判断「这轮工具算不算收工」 | 终局工具调用 |
| `resolveDeferredTool` | 懒解析未在工具表里的名字 | tool-search、MCP |
| `toolRepeatGuard` / `toolRepeatState` / `onToolRepeat` | 重复调用防护 | 见下节 |
| `repetitionGuard` | 模型输出自我重复检测 | `"standard"` 或 `"aggressive"` |

## 重复调用防护与沉默循环

模型陷入重复是最常见的「不报错但没进展」。OpenClaw 的处理方式很克制：**只拦重复，不猜意图**。

`tool-repeat-guard.ts` 只有两个阈值：

- `TOOL_REPEAT_NOTE_AT = 3`：同一调用第 3 次出现，注入一条提示（不是错误），让模型自己意识到；
- `TOOL_REPEAT_STOP_AT = 20`：第 20 次仍未改，判定 `tool_repeat_limit` 直接停。

判定用的键来自 `stableStringify`（参数稳定序列化）——参数顺序不同但语义相同视为同一个调用。而「同一个调用」的定义可以被工具自己调整：`ToolRepeatable` 支持 `dispatch` 形式，用 `targets` / `aliases` 声明哪些目标允许重复、哪些不允许，于是「读同一个文件 10 次」会被计数，而「读 10 个不同文件」不会。

`toolRepeatState` 上有一个容易忽略的细节：它**跨 `Agent.continue()` 的重试保留**。也就是说用户点了重试、或者外层重连，重复计数不清零——否则「重试一下绕过防护」就是一个现成的漏洞。只有新的用户输入（`commitInputMessages` 成功后）才 `resetToolRepeatState`。

另外两处防护针对模型输出本身：`repetition-guard.ts` 检测流式增量里的重复，`assistant-repetition-guard.ts` 针对整条助手消息；`AgentLoopConfig.repetitionGuard` 可以选 `standard` 或 `aggressive`，前者容忍一定重复，后者更早截断。这两者与工具重复是**三件独立的事**，不要混为一谈。

## run 的骨架与常量

一次 run 在外层的推进顺序（import 语义即顺序）：

1. `prepareEmbeddedRunRuntime` 装配运行时：模型目录、凭证、hook runner、会话上下文；
2. `beginRunAttempt` 开 attempt，同时用 `createRunRetryBudget` 取重试预算；
3. `prepareAndDispatchEmbeddedRunAttempt` 派发——这里才真正进内层循环；
4. 流式过程中通过 `recordRunModelProgress` 记录进度，供「是不是真的卡住了」判断；
5. 出问题走 `resolveRunFailoverDecision` + `createEmbeddedRunFailoverRetryController` 决定换模型还是换凭证还是直接失败；
6. 收尾 `settleEmbeddedRun` / `resolveEmbeddedRunTerminal`，再由 `prepareTerminalWithSettledTurnFinalization` 把「终局工具的结果」呈现给用户。

几个已核实的常量值得记住，它们决定了「能撑多久」：

| 常量 | 值 | 位置 | 含义 |
| :--- | :--- | :--- | :--- |
| `MAX_RUN_RETRY_ITERATIONS` | 160 | `run/helpers.ts` | 单次 run 的 attempt 迭代上限 |
| `MAX_PREPARED_RUNTIME_SUPERSEDED_RETRIES` | 独立小额 | run-loop | 运行时被新配置取代时的额外额度 |
| `SAFETY_MARGIN` | 1.2 | `sessions/context-token-pressure.ts` | token 估算留 20% 余量 |
| `MAX_COMPACTION_RESERVE_RATIO` | 0.25 | `agent-compaction-constants.ts` | 压缩预留最多占上下文预算四分之一 |

160 这个数字的读法是：**它不是「重试 160 次就能成功」的承诺**，而是防止某条路径在 failover 与 supersede 之间无限打转的硬闸。真正决定某次失败该不该重试的是 reason 分类（见 [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md) 的 17 种 `FAILOVER_REASONS`），预算只是兜底。

## 三层预算

运行时里并行存在三种「钱」，任何一层花完都直接终局，且**互不折算**：

- **次数预算**：attempt 迭代上限 160。它在 `beginRunAttempt` 时建立，同一 run 内共享。
- **token 预算**：以 `contextTokenBudget` 为基数。预留量取 `min(声明预留, 预算 × 0.25)`（`resolveEffectiveCompactionReserveTokens`），估算时再乘 1.2 的安全余量。注意估算对象不止对话消息：工具 schema、图片、JSON 载荷、系统提示都计入。
- **时间预算**：限流等待有 deadline（`withProviderRateLimitRetryDeadline`），压缩有 safety timeout。超时不是「再等等」，而是被分类成 `timeout` 进入失败处理。

三者互不折算这件事很容易被违反：例如「反正还有 100 次重试，就多等一会儿限流」——但时间预算已经到点了；或者「token 还够，多塞几个工具」——但工具 schema 本身在吃掉预算。写新策略时先问：我动的是哪一层，另外两层会不会因此被击穿。

## 工具面

工具的「给不给」和「怎么执行」是两件事，OpenClaw 把它们分开放在两个位置：

**装配**在 `src/agents` 侧（`agent-tools.assembly` 与 `tools/` 444 个文件）。装配决定这次 run 的 attempt-local catalog：内置工具按 agent/profile 选，插件工具按 `capabilities: ["tools"]` 贡献，channel 工具按渠道注册，外部 MCP 工具按 session 懒解析。装配完还要过 surface 裁剪、schema 投影与隔离（不兼容 schema 进 quarantine）、policy gating。

**执行**在内层 `executeToolCalls`：

- 先 `beforeToolBatch` 准入（校验 + intervention 短路）；
- 按 `toolExecution` 或单工具的 `executionMode` 决定整批串行还是并行；
- 并行的 prepare 一起做，但 **commit 保持源序**——审计与事件顺序必须可复现，不能因为并发完成次序而抖动；
- 每个调用 `prepareToolCallEntry`：发 `tool_execution_start` → `beforeToolCall` 拦截 → abort 早退 → 执行 → 源序 finalize 回灌。

当工具数量膨胀到几十上百个时，装配会把一部分工具藏到「发现」后面：`tool-search-runtime` 先让模型搜工具名再加载，`code-mode` 把多次工具调用写成一段代码只走一次往返。这两条都是**省 token 的手段**，不是安全手段——权限仍由 policy pipeline 与审批决定，见 [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)。

### 截断先于压缩

`tool-result-truncation.ts`（40 KB）提供 `estimateToolResultReductionPotential`：在决定压缩上下文之前，先算「单靠截断工具结果能省多少字符」。

这个顺序不能反。折叠一次上下文要花一次模型摘要调用（真金白银 + 延迟 + 可能失败），而截断是纯本地操作。所以正确顺序是：**先截断（便宜、无损语义）→ 再看省下来的够不够 → 不够才折叠（贵、有损）**。反过来做的后果是：为了一条 200 KB 的日志，白烧一次摘要，还丢了上下文细节。

## 压缩

压缩是这一页最容易写错的部分，因为它有**四个触发点、一份失败分类**，四者共享同一个决策函数族但入口不同。

四个触发点：

| 触发 | 文件 | 时机 |
| :--- | :--- | :--- |
| 预防式（preemptive） | `preemptive-compaction.ts`（15 KB） | prompt 之前，按预算先判定 |
| 请求边界（request boundary） | `request-boundary-compaction.ts`（20 KB） | 每次发请求前重算压力，顺带利用 prompt cache 空闲窗口 |
| 溢出（overflow） | `run/overflow-compaction.*` | provider 回 `context_overflow` 后补救 |
| 手动 | `command/cli-compaction.ts`、`gateway/server-methods/sessions-compact.ts` | 用户敲 `/compact` |

预防式与边界式的区别值得说清：预防式是「我预判这次请求会超」；边界式是「请求就要发了，最后一道检查」。前者可以提前腾出空间让工具调用有地方写，后者只能保证这一发不炸。而缓存空闲压缩是边界式的一个副作用优化——既然 prompt cache 已经冷了，那就顺手把历史折一次，不必等到下一次冷。

压缩失败不抛异常，而是**分类**（`compact-reasons.ts`）。分类表是这一节最该背下来的东西：

| 分类 | 含义 | 是否良性 |
| :--- | :--- | :--- |
| `below_threshold` | 没到阈值，不需要压 | 是 |
| `already_compacted` | 刚压过，重复触发 | 是 |
| `no_compactable_entries` | 找不到可折叠的条目 | 视为良性跳过 |
| `unshrinkable_request` | 单条消息超过目标，折不动 | 否 |
| `deferred_background` | 让位给后台任务 | 否 |
| `live_context_still_exceeds_target` | 折完仍然超 | 否 |
| `transcript_persistence_failed` | 折叠结果没写进 transcript | 否 |
| `summary_failed` | 摘要调用本身失败 | 否 |
| `timeout` | 超过 safety timeout | 否 |
| `auth_failed` | 摘要用的模型凭证不可用 | 否 |
| `provider_error_4xx` / `provider_error_5xx` | 摘要 provider 报错（4xx 认 400/401/403/429，5xx 认 500/502/503/504） | 否 |
| `transcript_mutation_conflict` | 并发写冲突 | 否 |
| `unknown` | 兜底 | 否 |

两个判定函数要分清：`isBenignCompactionSkipReason` **只认** `below_threshold` 与 `already_compacted`；`isBenignCompactionSkipResult` 额外认 `no_compactable_entries`。所以「有没有可折的东西」在 reason 层算失败、在 result 层算跳过——这不是不一致，而是两个层次的语义不同：前者要告诉调用方「这次压缩尝试成功了但没做事」，后者要决定「要不要报警」。

`transcript_mutation_conflict` 的处理值得单独记：并发写同一个 transcript 时，折叠结果可能写不进去。这时**不重试**，而是提示用户稍后再敲 `/compact`，由 `isSqliteTranscriptMutationConflict` 判定。理由很简单——重试会和并发写撞得更狠，而用户手动重来一次是零成本。

还有两个容易踩的坑：`deferredBackground` 表示这次让给后台压缩，调度上要保证后台真的会跑；`deferBoundaryMaintenanceOnce` 是「边界维护推迟一次」的一次性开关，如果它被反复 defer，就退化成永不压缩。

## 相对旧页的修正

| 旧页断言 | 现基线（v2026.12.20） |
| :--- | :--- |
| 「循环防护：未知工具重复 10 次、critical 20、全局熔断 30」 | `tool-repeat-guard.ts` 只有 `NOTE_AT = 3` 与 `STOP_AT = 20` 两个阈值，判定码 `tool_repeat_limit`；无「全局熔断 30」 |
| 「多检测器（参数 churn / 无进度轮询 / ping-pong）」 | 现基线只有重复防护（工具重复 + 输出重复，三处独立实现），未见 churn/ping-pong 检测器 |
| 「循环位于 packages/agent-core」 | 正确，但**外层** attempt 循环在 `src/agents/embedded-agent-runner`（846 文件），两层分属不同包 |
| 未提重复计数跨重试保留 | `toolRepeatState` 明确跨 `Agent.continue()` 保留，仅新用户输入才重置 |

## 往下读

本页只到「一次 run 怎么跑完」。长在这套内核之上的东西各自成页：

- 上下文怎么选出「该带哪些历史」→ ContextEngine（待写）
- 历史怎么被折叠成摘要、摘要怎么续接 → Sessions（待写）
- 模型怎么被选、失败了怎么换 → [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)
- 工具从哪来、插件怎么贡献 → [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- 权限与审批在哪拦 → [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- transcript 与用量落到哪 → [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
