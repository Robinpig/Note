## Introduction

> 本文对应 `src/agents/tools/` 的 444 个 `.ts`（238 个非测试），以及分散在 `src/agents/` 下的工具策略族（`tool-policy*.ts` 十余个）与结果预算（`tool-result-limits.ts`、`agent-tool-source-execution-guard.ts`）。阈值以 v2026.12.20 源码为准。

Tool 是**模型唯一能真正「做事」的接口**：一个有名字、有 JSON schema、有执行函数的东西。它和另外两个概念常被混：

| | 谁决定用它 | 提供什么 |
| :--- | :--- | :--- |
| Tool | 模型在 turn 中自行发起（或代码模式里被调用） | 一次副作用 / 一次查询 |
| [Skill](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Skills.md) | 模型读了 SKILL.md 后照做 | 知识与流程，不新增能力 |
| [Plugin](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) | 宿主按激活策略加载 | 工具、渠道、provider 的**供给方** |

一句话记忆：**Plugin 供、Tool 做、Skill 教**。

`src/agents/tools/` 是**扁平目录**，没有子目录——238 个非测试文件平铺，命名即分类（`sessions-*`、`web-*`、`*generate-*`、`computer`/`terminal`…）。这不是偷懒，而是刻意的：工具之间没有层级依赖，扁平化让「新增一个工具」= 新增一个文件 + 一处注册。

## Mental Model: Definition, Policy, Execution

一次工具调用要穿过三层，每层都可能把它拦下：

```
定义（schema 与实现） → 策略（八步收窄出可见工具集） → 执行（预算、守卫、结果上限）
```

<div style="text-align: center;">

![](./img/openclaw-tools.svg)

</div>

<p style="text-align: center;">图 1. 工具的三层与八步策略链：左上按职责列出主要工具族；中间八步 allowlist 只做交集（越往下越窄）；右下是执行侧的三道预算（调用次数、结果字符数、结果占上下文比例）与并发安全标记。</p>

## Tool Families

| 族 | 代表 | 说明 |
| :--- | :--- | :--- |
| 会话与子代理 | `sessions` / `sessions_list` / `sessions_history` / `sessions_search` / `sessions_send` / `sessions_spawn` / `sessions_yield` / `session_status` / `session_project` / `subagents` / `agents_list` / `agents_wait` | 跨会话读写与派生，权限最强，策略最常被收窄 |
| 多模态生成 | `image_generate` / `video_generate` / `music_generate` / `tts` / `view_image` / `screen` / `Capture` | 走 [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md) 的 capability-provider 契约 |
| 外部信息 | `web_search` / `web_fetch` / `pdf` | 有独立预算与域名策略（`web-search-tool-policy.ts`） |
| 系统与执行 | `exec` / `terminal` / `computer` / `mobile_ui` / `nodes` / `gateway` / `openclaw` | 高副作用，必须过审批（见 [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md) 的八桶） |
| 知识与人设 | `skills_read` / `skills_search` / `skill_library` / `personal_instructions` / `structured_output` | 影响「模型知道什么」，不改系统状态 |
| 调度与协作 | `cron` / `progress_card` / `ask_user` / `suggest_task` / `presence` / `dashboard` / `portal` | 与 [Cron](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Cron.md)、前端交互耦合 |
| 平台杂项 | `message` / `transcripts` / `secrets` / `plugins` / `theme` / `github_*` / `decision_evaluate` / `create_goal` / `update_goal` / `get_goal` | 各自有专用策略文件 |

## Policy: Eight Steps of Intersection

`buildDefaultToolPolicyPipelineSteps` 给出的顺序是固定的八步，**每一步都只能让可见工具集变小，不能变大**：

| # | 来源 | 标签 |
| :--- | :--- | :--- |
| 1 | profile 策略 | `tools.profile (name)` |
| 2 | provider profile 策略 | `tools.byProvider.profile` |
| 3 | 全局 allow | `tools.allow` |
| 4 | 全局按 provider 的 allow | `tools.byProvider.allow` |
| 5 | 单 agent allow | `agents.<id>.tools.allow` |
| 6 | 单 agent 按 provider 的 allow | `agents.<id>.tools.byProvider.allow` |
| 7 | 会话组 allow | `group tools.allow` |
| 8 | 按发送者的 allow | `tools.toolsBySender` |

三个必须知道的细节：

- **交集语义**：`attachToolAllowlistIntersection` / `readToolAllowlistIntersection` 是实现层的关键词。写「取并集」的人会得到「越配越多」的安全事故——第 5 步配了 `sessions_send`，不会因为第 3 步没写而被放开。
- **插件工具的特殊条目**：`DEFAULT_PLUGIN_TOOLS_ALLOWLIST_ENTRY = "__openclaw_default_plugin_tools__"` 是一个占位符，表示「插件默认工具集」，避免每装一个插件就要改一遍 allowlist。
- **未知名字只警告不生效**：`analyzeAllowlistByToolType` 会把 allowlist 拆成「核心工具 / 插件工具 / 未知」三堆。未知项会进 `unknownAllowlist` 并产生一次去重警告（`MAX_TOOL_POLICY_WARNING_CACHE = 256`），**不会**因此放行任何工具。这是「拼错工具名」和「工具被移除」两种情况的统一处理。

此外还有一组按场景独立的策略文件，说明「同一批工具在不同上下文里可见性不同」：`sandbox-tool-policy.ts`（沙箱内）、`scheduled-tool-policy.ts`（Cron 触发）、`trusted-tool-policy.ts`（可信插件）、`harness/prompt-tool-policy.ts`（不同 harness 的 prompt 侧）、`cli-runner/prepare-tool-policy.ts`（CLI 后端）。

## Execution: Three Budgets

| 预算 | 常量 | 值 | 触发后的行为 |
| :--- | :--- | :--- | :--- |
| 调用次数（agent 级） | `Agent tool-call budget` 守卫 | 由运行期注入 | 抛 `Agent tool-call budget exhausted`，本轮中止 |
| 调用次数（code mode） | `DEFAULT_HEADLESS_TOOL_CALLS` | 5 | 超限即 `code mode headless tool budget exceeded (5)` |
| 单次结果字符数 | `DEFAULT_MAX_LIVE_TOOL_RESULT_CHARS` | 16,000 | 截断后再进上下文 |
| 大上下文放宽 | `LARGE_CONTEXT_*` / `XL_CONTEXT_*` | 32,000 / 64,000（阈值 100k / 200k tokens） | 仅在上下文窗口足够大时放宽 |
| 结果占上下文比例 | `MAX_TOOL_RESULT_CONTEXT_SHARE` | 0.3 | `min(上下文 × 0.3 × 4 字符, 硬上限)` |

`tool-result-limits.ts` 里的五个常量是这一节的依据，足够短，直接读完：

```ts
// src/agents/tool-result-limits.ts
const MAX_TOOL_RESULT_CONTEXT_SHARE = 0.3;
export const DEFAULT_MAX_LIVE_TOOL_RESULT_CHARS = 16_000;
const LARGE_CONTEXT_MAX_LIVE_TOOL_RESULT_CHARS = 32_000;
const XL_CONTEXT_MAX_LIVE_TOOL_RESULT_CHARS = 64_000;
const LARGE_CONTEXT_TOOL_RESULT_TOKENS = 100_000;
const XL_CONTEXT_TOOL_RESULT_TOKENS = 200_000;
```

注意「两档放宽」的判定用的是**上下文窗口 token 数**（`tokens >= XL_CONTEXT_TOOL_RESULT_TOKENS`），不是「当前已用 token」。所以同一个工具在 128k 窗口的模型上永远拿 16k 上限，在 200k 以上窗口才拿到 64k——它先看模型有多大，再看这次用了多少。

这里有两条设计判断值得记住：

1. **结果上限是「比例的 30%」而不是固定值**。固定值在 8k 上下文模型上会撑爆、在 1M 上下文模型上又太保守；`min(比例, 硬上限)` 同时防两侧。
2. **两种「预算耗尽」不是一回事**。agent 级预算耗尽意味着「这次任务做不完」，应该让模型给出已完成的结论；code mode 的 5 次是**代码模式单段**的限额，耗尽只是要「续一段」。混为一谈会让模型在代码模式下过早放弃。

## Concurrency and Source Guards

- **并发安全标记**：MCP 服务器可以声明 `--parallel`（`mcp-cli.ts`），表示「这个 server 的工具可并发调用」；worker 侧的上限由协议常量 `WORKER_PROTOCOL_MAX_CONCURRENT_TOOLS` 约束。没有这个标记就串行——因为绝大多数工具带副作用。
- **来源守卫**：`agent-tool-source-execution-guard.ts` 用 `Symbol.for("openclaw.agentToolSourceExecutionGuard")` 把「这个工具来自哪个源」绑在工具对象上。子代理继承工具时，`copyAgentToolSourceExecutionGuard` 会复制守卫——**继承的是同一份授权来源，不是「重新授权」**。这与 `inheritedToolPolicyVersion = 1` 是同一套机制的两面：信封记策略版本，守卫记来源。

## Seams with Other Subsystems

| 接缝 | 谁负责 | 注意 |
| :--- | :--- | :--- |
| 工具可见性 | 本页的八步策略 | 与子代理信封共同生效，取更窄者 |
| 审批与权限 | [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md) | `exec` / `computer` 类走审批桶，不是「有工具就能用」 |
| 结果进上下文 | [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md) | 结果被截断后仍要计入窗口预算 |
| 媒体工具 | [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md) | 生成类工具有独立超时与配额 |
| 定时任务里的工具 | [Cron](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Cron.md) | `toolsAllow` 由任务声明，再与 agent 策略取交集 |

## Corrections

| 旧口径 | v2026.12.20 | 依据 |
| :--- | :--- | :--- |
| 「工具策略就是一个 allow / deny 列表」 | 八步链，每步只收窄，未知项只告警 | `tool-policy-pipeline.ts` |
| 「工具结果不截断」 | 单次结果 ≤ 16k 字符（大窗口 32k / 64k），且不超过上下文 30% | `tool-result-limits.ts` |
| 「工具目录按域分子目录」 | `src/agents/tools/` 是扁平目录，238 个非测试文件 | 目录结构 |
| 「MCP 工具默认并发」 | 需显式 `--parallel` 声明并发安全 | `mcp-cli.ts` |
| 「子代理重新授权工具」 | 继承的是来源守卫 + 策略版本，取更窄者 | `agent-tool-source-execution-guard.ts` |
| 「结果上限是单一常量」 | `tool-result-limits.ts` 实有五个：0.3 比例、16k 默认、32k / 64k 两档放宽，阈值 100k / 200k **窗口 token** | 源码全文 |
| 放宽档位的触发条件 | 看的是**上下文窗口大小**，不是当前已用 token；128k 窗口拿不到 64k 档 | `Math.floor(contextWindowTokens)` |

## 读这一册要记住的三件事

1. **看不见某个工具，先查八步链**，而不是查工具是否注册。绝大多数「工具不生效」是第 3–6 步的交集把它剪掉了。
2. **两种预算耗尽要分开处理**：agent 级该收尾，code mode 该续段。
3. **结果的 30% 是上限不是目标**。工具应该自己先裁剪（分页、摘要、只回必要字段），把「截断」当兜底而不是常态。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) / [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Skills](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Skills.md) / [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md) / [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) / [Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md)

## References

- [Model Context Protocol: Tools（工具 schema 与调用契约的上游规范）](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
- [OpenAI function calling 指南（schema 投影与严格模式的前提）](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic tool use 文档（`tool_use` / `tool_result` 的配对约束）](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [JSON Schema: `additionalProperties` 与严格校验（quarantine 的判定依据）](https://json-schema.org/understanding-json-schema/reference/object)
- [OWASP: Authorization（八步 allowlist 只做交集的安全含义）](https://owasp.org/www-project-top-ten/)
