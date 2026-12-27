## Introduction

一个 agent 每轮真正发给模型的 prompt，是「历史消息 + 工具清单 + 系统提示 + 记忆段落 + 检索结果」挑挑剪剪之后的产物。这件事在早期实现里散落在 runner 内部——组装、压缩、裁剪、注入各写一段 `if`。到了 v2026.12.20，它被抽成一个**可替换的引擎接口**：宿主（host）负责「跑不跑得动、在哪个相位调用」，引擎（plugin）负责「到底给模型看什么」。

这层抽象解决了三个真实问题：

- **同一份历史，不同 harness 要不同视图。** OpenClaw embedded runner 与 Codex app-server harness 对「本轮上下文」的理解不同，但都吃同一条 session transcript。
- **压缩策略是产品决策，不是内核决策。** 谁来压、压到什么预算、压完怎么轮换 transcript 文件，各引擎口径不同。
- **子代理派生要能带着上下文走。** parent 的上下文以哪种模式传给 child（`isolated` / `fork`），必须由引擎决定并能在失败时回滚。

模块在 `src/context-engine/`，30 个 `.ts`（非测试 21）。它不实现任何具体策略，实现的是**契约、选择、宿主兼容、隔离与失败处理**——具体堆法（切点、摘要、配额）在插件侧与 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的 compaction 运行时里。

<div style="text-align: center;">

![](./img/openclaw-context-engine.svg)

</div>

<p style="text-align: center;">图 1. ContextEngine 全景：左侧宿主能力矩阵与三种宿主，中间是引擎契约的必选三方法与其上八个可选钩子，右侧是装配预算、有界化、压缩委派与隔离四条失败路径，底部是运行时信封与选择回退。</p>

## Mental Model: Host and Engine

| 层 | 谁负责 | 关心的东西 |
| :--- | :--- | :--- |
| 宿主 host | OpenClaw 内核 | 这个操作在当前 harness 上能不能做？在哪个相位调用？超时与中断怎么传？ |
| 引擎 engine | 插件（可为内置默认） | 消息怎么选、怎么压、怎么注入、压缩后 transcript 落到哪个 target |

两层之间有四条硬接口：**操作枚举**（三个）、**宿主能力枚举**（七个）、**运行时信封**（`schemaVersion: 1`）、**兼容性断言**（缺能力直接抛，不降级猜）。

### Three Operations

`ContextEngineOperation = "agent-run" | "manual-compact" | "subagent-spawn"`。粒度高得有点反直觉——为什么不是「压缩」「装配」而是「一次 agent run」？因为**同一方法在不同操作下对宿主的要求不同**：`assemble` 在 `agent-run` 里可以用宿主侧的 prompt cache，在 `manual-compact` 里不需要；`compact` 在 `subagent-spawn` 里不允许长时间占住前台。引擎按操作申报能力需求，宿主按操作核对，比按方法名核对准确。

### Seven Host Capabilities

`ContextEngineHostCapability` 是一次闭集枚举：`bootstrap`、`assemble-before-prompt`、`after-turn`、`maintain`、`compact`、`runtime-llm-complete`、`thread-bootstrap-projection`。

前六个是「能在某个相位被叫到」，最后一个是「宿主愿意为 thread 场景另算一份 bootstrap 投影」——只有 Codex app-server harness 有。这个差别直接导致后面 `promptAuthority` 的分叉。

### Runtime Three States

`ContextEngineRuntimeMode = "normal" | "fallback" | "degraded"`。判定顺序写死在 `buildContextEngineRuntimeSettings`：

1. 有 `degradedReason` → `degraded`；
2. 否则有 `fallbackReason`，或 `requestedModel !== resolvedModel` → `fallback`；
3. 否则 `normal`。

第二条第后半句值得注意：**模型被悄悄换掉本身就是 fallback**，哪怕没人报错。原因码不靠错误对象携带，而是从字符串里正则匹配：

| 匹配 | 归一化结果 |
| :--- | :--- |
| `timeout` | `provider_timeout` |
| `rate` / `limit` / `429` | `rate_limited` |
| `overflow` / `context` / `pressure` | `context_overflow` |
| `runtime` | `runtime_unavailable` |
| `provider` / `primary` / `unavailable` | `provider_unavailable` |
| 其余非空 | `unknown` |

顺序即优先级：先命中先返回。`context_overflow` 排在 `runtime` 之前是有意的——「上下文撑爆」必须比「运行时不可用」更早被识别，否则诊断会指向错误的子系统。

## The Contract

引擎是一个普通对象，**只强制三个方法**：

| 方法 | 必选 | 语义 |
| :--- | :--- | :--- |
| `ingest` | ✓ | 单条消息进入引擎自己的账本 |
| `assemble` | ✓ | 按预算产出这一轮要给模型的消息数组 |
| `compact` | ✓ | 压缩，返回摘要与新的 transcript target |

可选钩子按相位排：

| 钩子 | 相位 | 用途 |
| :--- | :--- | :--- |
| `bootstrap` | session 首次进入 | 导入历史（`importedMessages`）或声明无需引导 |
| `ingestBatch` | 批量入账 | 回放 / 迁移时省掉 N 次调用 |
| `commitTurn` | 轮次提交 | 幂等推进 turn，返回 `committed` 或 `duplicate` |
| `afterTurn` | 一轮结束后 | 旁路维护（索引、摘要、去重） |
| `maintain` | 空闲期 | 重写 transcript，报告 `bytesFreed` / `rewrittenEntries` |
| `prepareSubagentSpawn` | 派生 child 前 | 返回 `{ rollback }`，失败即回滚 |
| `onSubagentEnded` | child 终结 | `deleted` / `completed` / `swept` / `released` |
| `dispose` | 关停 | 释放资源 |

契约校验在装载时一次做完（`describeResolvedContextEngineContractError`），失败文案把缺项逐条列出：

```
Context engine "<id>" factory returned an invalid ContextEngine: missing info, missing assemble().
```

必查 `info.id`、`info.name` 非空字符串，以及 `ingest` / `assemble` / `compact` 是函数。**工厂返回 `null` 也会被明确点名**（"factory returned null instead of a ContextEngine object"），不会被当成「可选引擎忽略」。

### Capability Self-Declaration in info

`ContextEngineInfo` 除了 id / name / version，还有一小组布尔与枚举，它们决定宿主怎么对待这个引擎：

| 字段 | 取值 | 含义 |
| :--- | :--- | :--- |
| `ownsCompaction` | boolean | 压缩由引擎自己管，宿主不要插手 |
| `activeTurnProjection` | `"tool-results"` | 当前轮只投工具结果，不投中间 assistant 文本 |
| `turnMaintenanceMode` | `"foreground"` / `"background"` | 维护占不占前台 |
| `transcriptSemantics.currentTurnFence` | `"before-current-turn-entry-v1"` | 切点必须落在本轮首条之前 |
| `transcriptSemantics.turnAdvancementIdempotency` | `"atomic-idempotent-v1"` | 配合 `commitTurn` 才算「可持久推进」 |
| `acceptedHostParams` | string[] | 只接受这些宿主参数，其余由宿主过滤掉 |
| `hostRequirements` | 按操作申报 | 缺能力即拒绝执行 |

`supportsContextEngineDurableTurnAdvancement` 的判定是**两个条件同时成立**：声明 `atomic-idempotent-v1` **且** 实现了 `commitTurn`。只声明不实现等于没有——这是防止插件靠改一个字符串骗到「持久推进」待遇。

### Host Param Filtering

引擎未必愿意收全量参数。`projectContextEngineHostParams` 维护一份宿主参数白名单：

`sessionKey` / `prompt` / `runtimeSettings` / `sessionTarget` / `runtimeContext` / `budget` / `abortSignal` / `onProgress`

若引擎申报了 `acceptedHostParams`，则**只保留它接受的宿主参数**；不在白名单里的键（插件自己的扩展字段）一律原样透传。两个例外：`compact` 的 `abortSignal` 永远保留——中断权不能因为引擎没申报就被拿掉。

## Host Compatibility

三个宿主常量是「能力矩阵」的实例：

| 宿主 | id | 能力 |
| :--- | :--- | :--- |
| `OPENCLAW_EMBEDDED_CONTEXT_ENGINE_HOST` | `openclaw-embedded` | bootstrap、assemble-before-prompt、after-turn、maintain、compact、runtime-llm-complete（**六个**） |
| `CODEX_APP_SERVER_CONTEXT_ENGINE_HOST` | `codex-app-server` | 上述六个 + `thread-bootstrap-projection`（**七个**） |
| `buildGenericCliContextEngineHostSupport` | `cli:<backendId>` | 默认只有 bootstrap、after-turn、maintain |

generic CLI 那组默认值很有信息量：CLI 后端**不能**在 prompt 前装配、**不能**压缩——所以挂在 CLI 上的引擎只能做「入账 + 轮后维护」。想让 CLI 场景压缩，得引擎自己在 `afterTurn` 里做。

兼容性判定 `evaluateContextEngineHostSupport` 返回三态：无需申报（`ok: true`）、申报且满足、申报但缺能力（带 `missingCapabilities` 列表）。缺能力时 `assertContextEngineHostSupport` 抛的文案把「缺什么 / 要求什么 / 有什么」三段都写全，并允许引擎追加一句 `unsupportedMessage` 提示用户替代方案：

```
Context engine "x" cannot run operation "agent-run" on OpenClaw embedded runner.
Missing host capabilities: thread-bootstrap-projection. Required capabilities: ...
Host capabilities: ... <引擎自带的 unsupportedMessage>
```

**没有降级分支。** 不能让引擎「少用点能力也跑」，因为少用的那部分往往就是正确性保证（比如 fence 语义）。

## Budget: What This Turn Can Spend

`assemble` 收到两个预算来源，区分它们很关键：

| 参数 | 含义 |
| :--- | :--- |
| `tokenBudget` | 宿主估算的可用预算 |
| `budget.contextWindowTokens` | 模型窗口总量 |
| `budget.reserveTokens` | 留给输出的余量 |
| `budget.promptTokens` | 本轮 prompt 已占 |
| `budget.source` | `provider_context_usage`（provider 回报的真实用量）或 `transcript_estimate`（本地估算） |
| `budget.measuredTokens` | 真实用量（仅前者有值） |
| `budget.compactionDeclined` | 引擎上一轮是否拒绝过压缩 |

`promptTokens` 的来源决定信任度：provider 回报的 usage 是账实相符的，本地 `estimateTokens` 会随工具结果膨胀而失准。引擎可以据此选择激进或保守切点。

返回值 `AssembleResult.promptAuthority` 是两个值之一：

- `"assembled"` —— 我按预算装好了，宿主可以直接发；
- `"preassembly_may_overflow"` —— 我尽力了但可能超，宿主发出去前请自己再查一次。

第二个值是**免责声明而非失败**：引擎没有可靠 tokenizer 时（第三方模型、自研推理栈）只能这么报。宿主据此决定要不要走 preflight 压缩。

## Bounded Context

引擎再聪明也可能装多。宿主侧还有一道**字节级**闸门，配置项是 `agents.defaults.compaction.maxActiveTranscriptBytes`（`resolveMaxActiveTranscriptBytes`，非正数视为未设）。

`boundContextEngineAssembly` 做四件事：

1. 用 `selectBoundedContextStart` 从后往前找满足 `maxBytes`（和可选 `tokenBudget`）的最早起点 `cut`；
2. 保留 `messages.slice(cut)`，重算 `estimatedTokens`；
3. 把 `promptAuthority` 强制改写为 `"assembled"`——兜底之后必须是可发的；
4. 生成指纹：对 `[contextProjection, maxBytes, messages[cut-1], retained, systemPromptAddition]` 做 sha256，写成 `contextProjection = { mode: "thread_bootstrap", epoch: "bounded:<hash>", fingerprint }`。

指纹里塞进 `messages[cut-1]`（被切掉的那条）是设计要点：**同样的保留集、不同的切点，指纹必须不同**，否则 prompt cache 会把两份语义不同的上下文当成同一份。

字节估算用 `Buffer.byteLength(JSON.stringify(message))`，附件另计（`additionalBytes` 映射），token 折算按 `ceil(bytes/4)`。之所以同时算字节和 token：字节是硬上限（内存与传输），token 是软上限（模型窗口）。

被裁剪时宿主会在系统提示里插一句固定文案：

```ts
// src/context-engine/transcript-byte-limit.ts
export const BOUNDED_CONTEXT_NOTICE =
  "⚠️ Continuing with bounded recent context. Older history outside that window is omitted for this turn; resend any earlier details needed for your request. Full history remains saved.";
```

⚠️ Continuing with bounded recent context. Older history outside that window is omitted for this turn; resend any earlier details needed for your request. Full history remains saved.

这句话把三件事说清：只影响本轮、需要什么请重发、历史没丢。**用户不会因为看到「上下文变短」而怀疑数据丢失**。

## Compaction: Delegation, Identity Check, Watchdog

默认引擎的 `compact` 不自己实现压缩，而是 `delegateCompactionToRuntime` 交给 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的 `compactEmbeddedAgentSessionOnDemand`。委派前先做**身份核对** `assertCompactionSessionIdentity`——压缩会轮换 transcript 文件，压错 session 等于毁掉别人历史：

- `agentId` / `sessionId` / `sessionKey` 三者与 `sessionTarget` 申报的值冲突 → 抛；
- `sessionKey` 解析出的 agentId 与 target 不一致 → 抛；
- 两项错误文案分别是 `successor target conflicts with the caller session identity` 与 `successor session key conflicts with its agent identity`。

压缩原因 `ContextEngineCompactionReason` 五值：`manual` / `preflight` / `overflow` / `budget` / `timeout`。前两个是主动，后三个是守不住了的被动。

**看门狗**：`compactionWatchdogs` 是以 `abortSignal` 为键的 WeakMap（见 [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md) 里说的「身份标签」用法）。委派时读出 `{ reset, deadlineAt }` 两个回调传给压缩运行时——`compactionTimeoutReset` 让「有进展就续命」，`compactionDeadlineAt` 给出硬截止。用 WeakMap 而不用普通 Map，是为了 signal 被回收时表项自动消失，不会攒一堆死条目。

### The Compatibility Shim for Compaction Results

`CompactResult.result` 里有 `sessionTarget`（typed：agentId / sessionId / sessionKey / storePath / threadId）和 `sessionFile`（**已标 deprecated**）。`resolveCompactionSuccessorTranscript` 同时读两者：

```
sessionId  ←   result.sessionTarget.sessionId  ??  result.sessionId
sessionFile ←  result.result.sessionFile
```

注释说得很直白：v2026.6.x 及更早发布的第三方引擎只认 `sessionFile`。所以宿主**两种都要能读**，但新代码只写 typed target。这是「契约演进但老插件不炸」的标准做法——读双写一。

## Isolation and Failure

### Quarantine Records

引擎连续失败要能被暂时踢出，且这个「踢出」必须跨进程、可观测、可清理。`quarantine-health.ts` 用 plugin-state 的 runtime health store：

| 项 | 值 |
| :--- | :--- |
| ownerId | `core:context-engine-quarantine-health` |
| namespace | `runtime-quarantines` |
| maxEntries | **64** |
| pick | `earliest`（超限时先扔最早的） |
| 主键 | `JSON.stringify([engineId, processId])` |
| 记录字段 | `engineId`、`owner?`、`operation`、`reason`、`failedAt` |

```ts
// src/context-engine/quarantine-health.ts
const storeOptions = {
  ownerId: "core:context-engine-quarantine-health" as const,
  namespace: "runtime-quarantines",
  maxEntries: 64,
};
```

按 `engineId + processId` 做键是必要的：同一个引擎在 A 进程崩了，不该连累 B 进程的实例。`clearPersistedContextEngineQuarantineForProcess` 带 `{ kind: "context-engine", engineId }` 过滤，只清本进程的账。

### Aborts

`contextEngineAbortSignal` 做结构式取值（不信任 `instanceof`），拿到已 aborted 的 signal 时**直接抛** `abortSignal.reason`（非 Error 则包成 AbortError）。`isContextEngineAbortRejection` 则沿 `error.cause` 链最多走一圈去认领「这确实是我中断引起的」，带 `seen` 集合防环。

为什么这么绕：插件的 rejection 常常是「abort 原因被包了三层」。不认领就会被当成真失败上一轮报警——**中断不该触发隔离**。

## Subagent Integration

两个子代理钩子把上下文层和 [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md) 接起来：

- `prepareSubagentSpawn({ parentSessionKey, childSessionKey, contextMode, …ttlMs })` → `{ rollback }`。`contextMode` 二值：`isolated`（child 从空开始）或 `fork`（继承 parent 视图）。返回的 `rollback` 在 spawn 管线任一相位失败时被调用——这就是 SubAgent 那册 `cleanupOnFailure` 里「回滚 context engine」的具体落点。
- `onSubagentEnded({ childSessionKey, reason })`，`reason` 四值 `deleted` / `completed` / `swept` / `released`。四种来源必须区分：`swept` 是超时被扫掉，`released` 是主动放槽，两者都要清理但审计含义不同。

`ttlMs` 的存在说明 fork 出来的上下文视图是**有寿命的临时物**，不是长期副本。

## Selection and Fallback

`resolveEffectiveContextEngineId(config, registry)` 走四步：

1. 读 `plugins.slots.contextEngine`；空或等于默认槽位 id → 直接返回默认（`defaultSlotIdForKey("contextEngine")`）；
2. 选中 id 在 registry 里没有 owner（`getSelectedContextEngineOwner` 为 null）→ 回默认；
3. 有 owner 且能解析出 pluginId → 用 `resolveSelectedContextEnginePluginIdFromConfig` 校验插件是否启用，通过才用，否则回默认；
4. 否则把 id 当 pluginId 直接查 `resolveEnableState`。

四步都失败就回默认——**不抛错**。上下文装配属于「没有它就跑不动」的路径，选择失败必须退化到内置实现，而不是让整个 agent 起不来。

## Where the Memory Section Enters

`delegate.ts` 里还有一段容易被忽略的职责：把记忆段落渲染成 `systemPromptAddition`。`buildMemorySystemPromptAddition` 优先复用 `getActivePreparedMemoryPromptSection()` 里已备好的段落（避免同一轮重复检索），没有才现算；`prepareMemorySystemPromptAddition` 则是异步预取版本。

也就是说，模型看到的「记忆」不是记忆子系统直接塞进 prompt 的，而是**经上下文引擎组装、以 `systemPromptAddition` 形式进入**。这解释了 [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md) 里为什么检索与注入是两条独立路径。

## Corrections

| 旧页断言 | 现基线（v2026.12.20） |
| :--- | :--- |
| 「`src/context-engine/` 30 个文件」（未区分测试） | 30 个 `.ts`，**非测试 21**；契约与判定集中在其中十余个文件，其余是测试与 fixture |
| 未提隔离表容量与 owner | `quarantine-health.ts` 的 store 是 `ownerId = "core:context-engine-quarantine-health"`、`namespace = "runtime-quarantines"`、`maxEntries = 64`、超限策略 `earliest` |
| 未给 `BOUNDED_CONTEXT_NOTICE` 原文 | 常量在 `transcript-byte-limit.ts`，是导出值；宿主插进系统提示的正是这条字符串本身 |
| 未区分「引擎免责」与「宿主硬闸」 | `preassembly_may_overflow` 是引擎声明，`boundContextEngineAssembly` 之后 `promptAuthority` 被强制为 `"assembled"`，两者不是同一层 |

## 读这一册要记住的三件事

1. **契约只有三个必选方法**，其余全是相位钩子；能力靠 `info` 自述，自述了要能兑现（`commitTurn` 与 `atomic-idempotent-v1` 必须成对）。
2. **两处兜底，性质不同**：`preassembly_may_overflow` 是引擎的免责声明，字节级 `boundContextEngineAssembly` 才是宿主的硬闸；只有在后者之后 `promptAuthority` 才被强制为 `assembled`。
3. **失败一律不猜**：缺宿主能力就抛、压缩身份冲突就抛、中断要认领、连续失败进隔离且按进程分账。上下文层出错的代价是「模型看到错的东西」，比直接报错危险得多。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md)
- [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md) / [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## References

- [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic Messages API: prompt caching（`assemble` 复用缓存窗口的前提）](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI Codex（`codex-app-server` 宿主对应的上游实现说明）](https://github.com/openai/codex)
- [Node.js `WeakMap`（看门狗按 `AbortSignal` 索引而不泄漏的理由）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)
- [WHATWG DOM: `AbortSignal` 与 abort reason（中断认领的语义基础）](https://dom.spec.whatwg.org/#interface-abortsignal)
- [OWASP: Logging and monitoring（隔离记录作为可观测证据）](https://owasp.org/www-project-top-ten/)
