## Introduction

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

这一页是 OpenClaw 的**记忆与上下文引擎**：agent 靠什么记住事、记忆怎么在会话之间固化、以及「压缩上下文」这件事实时住谁。它与 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的分工是——那页讲每轮 prompt 怎么拼、token 预算怎么决策，这一页讲记忆文件与 context engine 两个可插拔面；与 [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) 的分工是——记忆事件落共享 state DB 的插件状态表，不走 per-agent transcript。

> 记忆的通用模型（分类、读写路径、隔离与生命周期）见 [Agent 理论 · Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md)。

先纠正一个高频误解：**memory 不是 `src/memory/` 一个单例 slot**。该目录只有 **7 个非测试文件**（且全是底座，不含引擎）；真正的 slot 选择逻辑在 `src/plugins/`，host 能力在 `src/memory-host-sdk/`，engine 注册表在 `src/context-engine/`——三层各有主人。

三个目录的分量差得很远，这个落差本身说明「记忆」被拆得有多细：

| 目录 | 非测试 `.ts` | 管什么 |
| :--- | :--- | :--- |
| `src/memory/` | 7 | 记忆文件来源账本与路径 helper（`memory-artifact-provenance*.ts` 五个 + `memory-artifact-copy` / `-identity` / `-path` + `root-memory-files`） |
| `src/memory-host-sdk/` | 12 | dreaming 调度、事件流、四个反向桥 |
| `src/context-engine/` | 18 | engine 注册表、legacy delegate、host 能力协商、隔离 |
| `packages/memory-host-sdk/` | 94（300 KB） | 真正的 SDK：十张表、切块、嵌入、identity |

<div style="text-align: center;">

![](./img/openclaw-memory.svg)

</div>

<p style="text-align: center;">图 1. Memory 全景：左侧是 slot / host SDK / context engine 三层分工，中间是记忆文件与 provenance 哈希链，右侧是 dreaming 三阶段与它们的门槛，底部是事件流落点与 watchdog 的真实身份。</p>

## Memory Slots and Host SDK

记忆能力按「slot 选择 → host 能力 → engine 注册」三层分工：

| 层 | 位置 | 职责 |
| :--- | :--- | :--- |
| slot 选择与注册 | `src/plugins/`（`memory-state.ts` / `memory-runtime.ts` / `registry-registrars-memory.ts` / `loader-shared.ts`，调用点 `config-normalization-shared.ts` 的 `resolveSlotSelection("memory", config?.slots?.memory)`） | 配置键 `plugins.slots.memory`；只有 `manifest.kind === "memory"` 的插件能注册 memory surface；slot 可置 `"none"` 关闭；sidecar 授权 |
| host 能力（给插件用） | `src/memory-host-sdk/` 12 个非测试文件：`dreaming.ts`（456 行）+ `dreaming-report-types.ts` + event 流（`event-store.ts` / `event-types.ts` / `events.ts` / `event-export.ts`），另加 4 个 62–132 字节的反向桥（`engine-storage` / `secret` / `status` / `multimodal`）把 `packages/memory-host-sdk` 的 subpath 转回进程内 | dreaming 三阶段调度与记忆事件流归本册；SDK 面（十张表、切块、嵌入、identity）见 [MemoryHostSdk](/docs/CS/AI/LLM/Agent/Product/OpenClaw/MemoryHostSdk.md) |
| engine 注册表 + 桥 | `src/context-engine/` | context engine 的注册 / 解析 / 兼容性 / 隔离，以及到内建 compact 的 delegate 桥 |

`src/memory/` 本身只剩两件事，且都是**底座**而非引擎：

- `memory-artifact-provenance.ts` —— 记忆文件写来源账本。对 `MEMORY.md` / `USER.md` / `memory/*.md` 做相对路径归一，显式排除 `memory/dreaming/` 与 `memory/.dreams/`；用 `createCorePluginStateKeyedStore` 挂在 ownerId `"core:memory-artifact-provenance"` + namespace `"workspace-files"`，上限 50,000 条。防伪靠 **hash chain**：`recordMemoryArtifactWriteProvenance` 返回 rollback 闭包，`originClass: "agent"` 只有当前记录的 `fileHash === sha256(contentBefore)` 才成立，否则降级为 `"untrusted"`——**记忆是不是 agent 自己写的，要拿前一条内容验签**。
- `root-memory-files.ts` —— 规范 `MEMORY.md` 与遗留 `memory.md` 的路径 helper，repair 目录 `.openclaw-repair/root-memory`，resolve 拒绝 symlink。

日常形态上，记忆是**纯文本 Markdown 优先**：`memory/YYYY-MM-DD.md` 是追加式每日日志（会话启动时自动加载今天与昨天），`MEMORY.md` 存放提炼后的长期事实。没有向量数据库，检索就是读文件。

单槽机制：`plugins.slots.memory` 同刻仅一个 memory 插件生效（默认 `memory-core`）。当 slot 选的不是 `memory-core` 而 dreaming 仍启用时，bundled `memory-core` 作为 **AuthorizedDreamingSidecar** 加载做 consolidation（两个插件都必须 `manifest.kind === "memory"`），但 **slot-owner 的 facts 被剥掉**，防 sidecar 借用 runtime / recall grants。

还有一处边界值得单独记——`engine-storage.ts` 整份文件只有一行：

```ts
export type { MemoryProviderStatus } from "../../packages/memory-host-sdk/src/engine-storage.js";
```

**它连实现都没有，只转发一个类型**。这正是「host SDK 不给插件存储」的证据：宿主侧只承认「插件能报一个状态」，不接受「插件把存储交给宿主」。四个反向桥（`engine-storage` / `secret` / `status` / `multimodal`）都是这个形态——`src/` 里的名字是给进程内消费者用的入口，真身在 `packages/`。

## Dreaming

dreaming 是**会话之间的记忆固化**，由 managed cron 触发（默认 `"0 3 * * *"` 每日，cron 名 `"Memory Dreaming Promotion"`，带 system-event marker；legacy 的 light/REM cron 名保留兼容）。三阶段各有分工：

| 阶段 | lookback / 门槛 | 执行预算 |
| :--- | :--- | :--- |
| `light` | lookback 2d，dedupe similarity 0.9 | fast / cheap |
| `deep` | `minScore 0.75`、`minRecallCount 3`、`minUniqueQueries 3`、recency half-life 14d、maxAge 30d | balanced / medium |
| `rem` | pattern-strength 0.75 | slow / expensive |

deep 的门槛是**校准过的**而非拍脑袋——注释原文对比 "durable facts score 0.750-0.756 vs filler 0.489-0.549"，阈值正卡在两类分布的间隙里。deep 阶段另有 recovery 线：health 低于 0.35 触发，auto-write 需 confidence ≥ 0.97。

主导出 `resolveMemoryDreamingPluginId` 读 slot（默认 `"memory-core"`），`resolveMemoryDreamingWorkspaces` 枚举所有 agent workspace 并按 `resolveWorkspaceStateIdentity` 去重——**每个 workspace 各做一次 dreaming**，不是全局一把梭。

## Memory Event Stream

recall / promotion / dream 四类事件（`memory.recall.recorded` / `memory.recall.skipped` / `memory.promotion.applied` / `memory.dream.completed`）构成记忆事件流。两个容易踩的点：

- **不是专用表**：落在共享 state DB 的 `plugin_state_entries`（namespace `"memory-host.events"`、pluginId `"memory-core"`），序列 journal + cursor namespace `"memory-host.event-cursors"`——journal 是表上的 append 约定，不是独立表，机制见 [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)。
- **每 workspace 一个逻辑分区**：key 前缀 `sha256(workspaceKey)[:24] + ":event:"`。

保留与上限：10,000 events / 1,000 cursors；每 event JSON 上限 8 KiB、10 items、2 KiB texts；写前过 zod discriminated-union 校验 + UTF8-safe 截断。消费面是 plugin-sdk 的 `memory-host-events.ts`；`serializeMemoryHostEventExport` 导出时间序 JSONL，上限 1 MiB。旧 workspace 的 `memory/.dreams/events.jsonl` 只留给 doctor 迁移发现。

## Context Engine Registry

`src/context-engine/` 管的是「谁来实现 compact / assemble」这件事本身。接口 `ContextEngine` 有八个槽：`bootstrap? / maintain? / ingest / ingestBatch? / afterTurn? / commitTurn? / assemble / compact`——**压缩只是其中一槽**，上下文维护是完整生命周期。

- **slot 选择**：`plugins.slots.contextEngine` + `defaultSlotIdForKey("contextEngine")` fallback。全库 slot 恰有 `{memory, contextEngine}` 两个，不存在通用 provider slot。
- **legacy 引擎**（`legacy.ts`）：`ingest` no-op（SessionManager 已持久化）、`assemble` pass-through（attempt 管线）、`compact = delegateCompactionToRuntime`——保留为 canonical delegate 身份，让 host 知道 runtime 拥有 watchdog。`registerLegacyContextEngine()` 支持 `allowSameOwnerRefresh` 供测试 / bootstrap 重注册；`ensureContextEnginesInitialized()` 在 boot 时保证 legacy fallback slot 存在。
- **quarantine**：失败引擎进 `quarantine-health.ts` 隔离，不拖垮主链路。
- **host 能力协商**（`host-compat.ts`）：host 声明能力集（`OPENCLAW_EMBEDDED_CONTEXT_ENGINE_HOST = [bootstrap, assemble-before-prompt, after-turn, maintain, compact, runtime-llm-complete]`；Codex app-server 追加 `thread-bootstrap-projection`；generic CLI 默认只 `[bootstrap, after-turn, maintain]`），engine 自己按 operation 声明 `hostRequirements[operation].requiredCapabilities`，`evaluateContextEngineHostSupport` 做差集、不匹配即抛诊断错误。`supportsContextEngineDurableTurnAdvancement` 门控在 `turnAdvancementIdempotency === "atomic-idempotent-v1"` + `commitTurn` 存在。

**delegate 桥**（`delegate.ts`）让第三方引擎复用内建 compact：`delegateCompactionToRuntime` 懒加载 `embedded-agent-runner/compact.runtime.js` → `compactEmbeddedAgentSessionOnDemand`——与 `/compact` 和 overflow recovery 同一通路；`compactionTarget` knob 被故意忽略以保 legacy 行为。记忆 system prompt 也走这座桥（`buildMemorySystemPromptAddition`），让第三方引擎得到同样的记忆指导。

## Compaction Watchdog

`compaction-watchdog.ts` 的名字最容易误导——**它不是计时器，是身份标签**。本体是挂在 `Symbol.for("openclaw.runtimeCompactionDelegates")` 上的 **process-global WeakSet**，标记哪个 `compact` 函数是 canonical runtime delegate（注释："ownership must survive registry projection proxies and duplicate dist chunks"）。导出 `markRuntimeCompactionDelegate` / `inheritRuntimeCompactionDelegate` / `bindContextEngineCompaction` / `isRuntimeCompactionDelegate` 四个函数，全是打标签与认标签。

真正的超时在 `src/agents/embedded-agent-runner/compaction-safety-timeout.ts`：`compactContextEngineWithSafetyTimeout` 对 delegate 保留 native runtime 的**进度感知 watchdog**（`resetTimeout` 经 `runtimeContext.compactionTimeoutReset` 传递）并 race caller abort；非 delegate 受 host 边界 `EMBEDDED_COMPACTION_TIMEOUT_MS` 约束，防挂起的插件 compact 拖住 turn。

这与 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的压缩决策是**两种触发**：`shouldPreemptivelyCompactBeforePrompt` 是 before-prompt 的 **token 预算**决策；watchdog 是 during-compact 的 **wall-clock 执行超时归属**。桥接点在 `run/compaction-runtime.ts` 与 `compact.queued-execution.ts` 调 `bindContextEngineCompaction`。另外 context engine 的每轮维护任务在任务账本里的身份是 `runtime:"acp", taskKind:"context_engine_turn_maintenance"`，见 [Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md)。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | 实际 |
| :--- | :--- |
| `src/memory/` 只有两个非测试文件 | **7 个**：provenance 被拆成 `-provenance` / `-provenance-store` / `-provenance-inspection` 三个，另有 `memory-artifact-copy` / `-identity` / `-path` 与 `root-memory-files` |
| `src/memory-host-sdk/` 10 个文件、`dreaming.ts` 707 行 | **12 个**非测试文件、`dreaming.ts` **456 行**（另有 `dreaming-report-types.ts`） |
| `engine-storage.ts` 两行、带 "runtime storage belongs to the memory plugin" 注释 | 该文件**只有一行类型转发**，没有注释。结论（宿主不保管插件存储）成立，但依据是文件的形状——只 export 一个 `MemoryProviderStatus` 类型——而不是注释原文 |
| 未给 `context-engine/` 与 `packages/memory-host-sdk` 分量 | 18 个非测试文件 / 94 个（300 KB） |

## 读这一册要记住的三件事

1. **`src/memory/` 不是引擎，是底座。** slot 在 `src/plugins/`、host 能力在 `src/memory-host-sdk/`、注册表在 `src/context-engine/`；去找「记忆怎么实现」不该进 `src/memory/`。
2. **证明「记忆是 agent 自己写的」靠哈希链。** `originClass: "agent"` 只在 `fileHash === sha256(contentBefore)` 时成立，否则降级 `untrusted`——来源账本验的是前一条内容，不是写入者自述。
3. **watchdog 不是计时器。** `compaction-watchdog.ts` 是 `Symbol.for("openclaw.runtimeCompactionDelegates")` 上的 process-global WeakSet，只负责「谁是 canonical delegate」；真正的超时在 `compaction-safety-timeout.ts`。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) / [Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) / [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/memory/memory-artifact-provenance.ts` / `-store.ts` / `-inspection.ts` | 来源账本、`ownerId "core:memory-artifact-provenance"`、namespace `"workspace-files"`、50,000 条上限、hash chain 验签 |
| `src/memory/root-memory-files.ts` | `MEMORY.md` 与遗留 `memory.md` 的路径 helper、`.openclaw-repair/root-memory` |
| `src/memory-host-sdk/dreaming.ts`（456 行）/ `dreaming-report-types.ts` | 三阶段调度与门槛 |
| `src/memory-host-sdk/event-store.ts` / `event-types.ts` / `events.ts` / `event-export.ts` | 四类事件、`plugin_state_entries` 上的 journal 与 cursor、10,000 / 1,000 上限 |
| `src/memory-host-sdk/engine-storage.ts` / `secret.ts` / `status.ts` / `multimodal.ts` | 四个一行式反向桥 |
| `src/context-engine/legacy.ts` / `delegate.ts` | `delegateCompactionToRuntime` 与 `/compact`、overflow recovery 同通路 |
| `src/context-engine/host-compat.ts` | `OPENCLAW_EMBEDDED_CONTEXT_ENGINE_HOST` 六个能力、`evaluateContextEngineHostSupport` 差集判定 |
| `src/context-engine/compaction-watchdog.ts` | WeakSet 打标签的四个导出函数 |
| `src/agents/embedded-agent-runner/compaction-safety-timeout.ts` | `compactContextEngineWithSafetyTimeout`、`EMBEDDED_COMPACTION_TIMEOUT_MS` |
| `packages/memory-host-sdk/src/`（94 个非测试文件 / 300 KB） | 十张表、切块、嵌入、identity |

## References

- [SQLite FTS5（记忆全文检索的索引形态）](https://sqlite.org/fts5.html)
- [SQLite：Write-Ahead Logging（写入与读取并发的前提）](https://sqlite.org/wal.html)
- [sqlite-vec（向量近邻的扩展实现）](https://github.com/asg017/sqlite-vec)
- [OpenClaw 官方文档：记忆与上下文（对外口径）](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/concepts)
