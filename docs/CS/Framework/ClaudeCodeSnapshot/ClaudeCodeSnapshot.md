## Introduction

Claude Code 是 Anthropic 的终端 CLI，让 Claude 模型在本地会话中读写文件、执行 shell、搜索代码库、管理 Git、调用 MCP 工具、派生子 agent，以及通过 Bridge 协议与 IDE（VS Code、JetBrains）对接。

本模块基于 2026-03-31 通过 npm sourcemap 泄露的 TypeScript 源码快照（约 1,900 文件、512K 行）深挖其**运行时机制**，不做产品使用指南。快照语言 TypeScript、运行时 Bun（含 `bun:bundle` 死代码消除）、终端 UI 是 React + Ink。


## Architecture

Claude Code 的架构可以归纳为**一个查询引擎 + 两组注册表 + 三层横切**：

1. **查询引擎**（`QueryEngine.ts` + `query.ts`）是核心：持有会话状态，驱动"LLM 流式响应 → 工具调用 → 工具结果 → 再喂回 LLM"的循环，直到模型返回终态。它处理流式解析、思考模式（extended thinking）、上下文压缩（compaction）、重试与 fallback、token budget、以及权限拒答后的恢复。
2. **工具注册表**（`Tool.ts` 类型 + `tools/` 目录下 40+ 个工具）和**命令注册表**（`commands/` 目录下 50+ 条斜杠命令）是两组并列的能力注入点。两者结构相似——每个条目自定义 schema、执行逻辑、UI 组件——但工具由模型主动触发，命令由用户手动触发。
3. **横切层**分三层：权限系统拦截每次工具调用（permission mode + 规则 + 交互式审批）；系统提示词组装覆盖 default / custom / agent / append 四个优先级；Feature Flag 用 Bun 的 `bun:bundle` 在构建期裁剪整段代码。

外部集成通过**服务层**（`services/`）和 **Bridge** 完成：服务层封装了 MCP 客户端管理、OAuth 流程、LSP server 生命周期、analytics（GrowthBook feature flag + OTel 追踪）、压缩（compaction）、以及 Anthropic API 客户端；Bridge（`bridge/`）用 WebSocket + JWT 把 REPL 会话暴露给 IDE 扩展。

### 请求生命周期（简化）

```text
  main.tsx (Commander.js CLI, 启动并行 prefetch)
       │
       ▼
  REPL.tsx (Ink/React 渲染循环)
       │
       ▼
  query.ts / QueryEngine.submitMessage()
       │
       ├── fetchSystemPromptParts()  ← systemPrompt + userContext + systemContext
       ├── normalizeMessagesForAPI()
       │
       ▼
  Anthropic API (streaming)
       │
       ├── text_delta ──▶ 追加到 assistant message
       ├── thinking_delta ──▶ 渲染思考块
       └── tool_use ──▶ runTools()
              │
              ├── partitionToolCalls() ── 按 isConcurrencySafe 分批
              ├── canUseTool() ── 权限检查（拦截点）
              ├── tool.execute() ── 工具执行（并发或串行）
              └── 结果推回 messages ── 继续下一轮 API 调用
                    │
                    ▼
              模型返回终态（stop / end_turn）
```

### 并发模型

**工具执行的并发不是统一开关，而是每个工具自己声明。** `isConcurrencySafe(input)` 返回 true 的工具会被分批并发执行（`runToolsConcurrently`），串行安全边界由工具实现自己判断（只读类工具如 `Glob`、`Grep`、`FileRead` 返回 true，写操作如 `FileWrite`、`Bash`、`Agent` 通常返回 false）。并发上限由环境变量 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 控制，默认 10。

跨 agent 层并发走另外两条路：
- **Agent Swarm**（`utils/swarm/`）：子 agent 在独立 backend 中运行（tmux pane、iTerm2 tab、InProcess 或 Pane backend），通过 mailbox 消息传递协作，协调器（Coordinator）用 Team 模式管理生命周期。
- **Forked Agent**（`tools/AgentTool/forkSubagent.ts` + `utils/forkedAgent.ts`）：主 agent 派生子 agent，继承父上下文（`ToolUseContext` clone + `FileStateCache` clone），模型可选，系统提示词可叠加或替换。

### 系统提示词组装优先级

`buildEffectiveSystemPrompt()` 按以下优先级组装：

0. **Override**（最高，完全替换）—— SDK 调用方显式传入
1. **Coordinator prompt** —— Coordinator 模式激活时
2. **Agent prompt** —— 主线程 agent 定义（built-in 替换 default，custom agent 追加）
3. **Custom prompt** —— `--system-prompt` CLI 参数
4. **Default prompt** —— `constants/prompts.ts` 构建（工具描述 + 系统指令 + 上下文）

最终总是在末尾追加 `appendSystemPrompt`（除非 override）。Memory mechanics prompt 在 SDK 调用方显式开启 `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` 时注入。

## Source Layout

快照的目录职责表（按依赖层级从上到下）：

| 层级 | 目录 | 职责 | 依赖方向 |
| :--- | :--- | :--- | :--- |
| **Entry** | `main.tsx`、`entrypoints/` | Commander.js CLI、初始化 prefetch、启动 REPL | 向下依赖全部 |
| **Core** | `QueryEngine.ts`、`query.ts`、`Tool.ts`、`tools.ts` | 查询引擎、工具注册表类型、工具装配 | 依赖 Core + Services |
| **Tools** | `tools/<Name>/` | 40+ 工具实现（每工具自含 schema + prompt + 执行 + UI） | 依赖 Core + Utils |
| **Commands** | `commands/` | 50+ 斜杠命令实现 | 依赖 Core + Utils |
| **Services** | `services/` | MCP、OAuth、LSP、Analytics、Compaction、API 客户端、工具执行编排 | 依赖 Utils |
| **Bridge** | `bridge/` | IDE 集成 WebSocket 协议、会话 runner、权限回调 | 依赖 Core + Services |
| **Permission** | `utils/permissions/` + `hooks/toolPermission/` + `components/permissions/` | 权限模式、规则解析、交互式审批 UI | 依赖 Core + Components |
| **Agent** | `tools/AgentTool/` + `utils/swarm/` + `coordinator/` | 子 agent 派生、Team backend、协调模式 | 依赖 Core + Bridge |
| **State** | `state/` + `utils/settings/` | AppState (React store)、settings.json 读写与校验 | 几乎独立 |
| **Ink** | `ink/` + `components/` | React/Ink 终端渲染层 | 几乎独立 |
| **Utils** | `utils/`、`context/`、`constants/` | 共享类型、上下文收集、常量 | 被所有层依赖 |

关键顶层文件职责：
- `QueryEngine.ts`（~46K）：类封装的查询生命周期，持有 mutableMessages、permissionDenials、totalUsage，`submitMessage()` 每次起一个新 turn。
- `Tool.ts`（~29K）：定义 `Tool` 接口、`ToolUseContext` 上下文对象、`ToolResult` 返回结构、progress 类型全集。
- `query.ts`：函数式的查询主循环（与 QueryEngine 并行存在，可能是过渡产物）。
- `main.tsx`：启动侧效——并行触发 MDM raw read 和 macOS keychain prefetch，然后初始化 GrowthBook → bootstrap API → 进入 REPL 渲染。

## Feature Flag 死代码消除

`import { feature } from 'bun:bundle'` 配合 Bun bundler 在构建期裁剪代码，这是 Claude Code 架构中最不常见的设计决策。`feature('XXX')` 在非开启构建里被替换为常量 `false`，紧随其后的 `if` 分支整个被删掉，import 也不会进最终 bundle。

主要 flag 和它们守卫的功能：

| Flag | 守卫 | 说明 |
| :--- | :--- | :--- |
| `COORDINATOR_MODE` | coordinator 模块、Bridge 消息扩展 | Team 协作协调器 |
| `KAIROS` | proactive 模块、Assistant session 启动流 | 主动模式 / 助手模式 |
| `PROACTIVE` | proactive 触发与执行 | Agent 自主后台运行 |
| `TRANSCRIPT_CLASSIFIER` | Auto mode 权限判定 | 自动模式分类器 |
| `HISTORY_SNIP` | snip compact 模块、SDK snip replay | 历史对话剪切视图 |
| `REACTIVE_COMPACT` | reactiveCompact 模块 | 响应式压缩 |
| `CONTEXT_COLLAPSE` | contextCollapse 模块 | 上下文折叠 |
| `EXPERIMENTAL_SKILL_SEARCH` | skill 搜索预取 | 技能发现 |
| `BRIDGE_MODE` | Bridge 独立进程 | 远程控制 |
| `DAEMON` | daemon 模式 | 后台常驻 |
| `VOICE_MODE` | voice 命令与 stream STT | 语音输入 |
| `AGENT_TRIGGERS` | Agent 触发执行 | Agent 主动启动 |
| `MONITOR_TOOL` | Monitor 工具 | 监控 |

## How to Read This Subtree

```text
             枢纽 ─────┬─ Engine ──── System_Prompt
                       ├─ Tool_System
                       ├─ Skills
                       ├─ Hooks
                       ├─ Permission_System
                       ├─ Agent_Swarm
                       ├─ Compaction
                       ├─ Bridge
                       └─ MCP_and_Services
```

**入门读 Engine**：[Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md) 回答了最核心的问题——"一次模型调用 + 若干工具调用是怎么串起来的"。读完就理解了 `QueryEngine.submitMessage()` 里 turn 循环的每一跳、`runTools` 如何按 `isConcurrencySafe` 分批。

**扩展能力看 Tool_System**：[Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md) 把 40+ 工具按类别分组，重点是 `Tool` 接口的必填字段、`ToolUseContext` 这个"巨型上下文对象"里每一项的来源、以及工具执行过程中 `contextModifier` 的回写语义。

**可复用工作流看 Skills**：[Skills](/docs/CS/Framework/ClaudeCodeSnapshot/Skills.md) 覆盖四个阶段——多来源 Discovery（bundled 17 个 + 用户/项目/插件/MCP 动态）、System Prompt listing（不全量加载内容）、SkillTool 三阶段（validate → permissions → call 分派 inline / forked / remote canonical 三条路径）、Lifecycle（hooks + invokedSkills 让 skill 内容在 compaction 后存活）。

**生命周期拦截看 Hooks**：[Hooks](/docs/CS/Framework/ClaudeCodeSnapshot/Hooks.md) 覆盖 27 个 HookEvent（PreToolUse / PostToolUse / SessionStart / PreCompact / Elicitation 等）、5 种 hook 类型（command shell / prompt LLM / agent forked / http webhook / function TS callback）、7+2 注册来源（settings 三层 + policy + plugin + skill frontmatter + session runtime + builtin）、以及 REPL 内阻塞拦截 vs REPL 外通知式两条执行路径。安全核心是 workspace trust gate + allowManagedHooksOnly + disableAllHooks managed-only 三件套。

**安全边界看 Permission_System**：[Permission_System](/docs/CS/Framework/ClaudeCodeSnapshot/Permission_System.md) 讲清了六个权限模式（default / plan / acceptEdits / bypassPermissions / dontAsk / auto）、规则的三层来源（userSettings / projectSettings / localSettings）、以及 `canUseTool` 这个被 `runTools` 每次调用的拦截函数内部做了什么检查。

**多 agent 协调看 Agent_Swarm**：[Agent_Swarm](/docs/CS/Framework/ClaudeCodeSnapshot/Agent_Swarm.md) 是 Claude Code 与其它 agent 框架差异最大的部分——Team backend 四种实现（tmux / iTerm2 / InProcess / Pane）、mailbox 消息传递、leader permission bridge、以及 spawn 时 MCP server 如何合并。

**上下文管理看 Compaction**：[Compaction](/docs/CS/Framework/ClaudeCodeSnapshot/Compaction.md) 串起 6 层压缩策略——每 turn 前的 Microcompact（time-based / cached 子路径）、token 阈值触发的 Auto-compact（含熔断器和 prompt-too-long 重试）、显式 `/compact`、围绕 pivotIndex 的 Partial compact、API 层原生 ContextManagement、以及 feature-gated 的 Reactive compact 和 Context Collapse。

**IDE 集成看 Bridge**：[Bridge](/docs/CS/Framework/ClaudeCodeSnapshot/Bridge.md) 覆盖 WebSocket 协议的消息类型（SDKMessage / ControlRequest）、JWT 认证流程、IDE 到 CLI 的会话 runner 生命周期、以及 `bridgeMessaging.ts` 里 `isEligibleBridgeMessage` 这条"哪些消息需要转发给 IDE"的判定链。

**MCP 与服务集成看 MCP_and_Services**：[MCP_and_Services](/docs/CS/Framework/ClaudeCodeSnapshot/MCP_and_Services.md) 覆盖 7 scope 配置来源、7 种 transport（含 SDK 自定义 SdkControlTransport）、OAuth 2.1 + PKCE + Cross-App Access 扩展、Server 主动 Elicitation、以及 Claude Code 独有的 Channel 权限中继（Telegram/Discord/iMessage 通道 race 权限 prompt）。

**系统指令看 System_Prompt**：[System_Prompt](/docs/CS/Framework/ClaudeCodeSnapshot/System_Prompt.md) 追 `getSystemPrompt()` 的组装路径——工具描述怎么拼进来、MCP client 描述怎么注入、agent prompt 在什么条件下 replace vs append、以及 GrowthBook 特性开关如何影响 prompt 片段。

## Links

- [Ink](https://github.com/vadimdemedes/ink)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)
- [Agent Theory](/docs/CS/AI/LLM/Agent/Theory/Agent.md)

## References

- [Claude Code on Anthropic](https://www.anthropic.com/claude-code)
- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [Chaofan Shou (@Fried_rice) 泄露公告](https://x.com/Fried_rice/status/2038894956459290963)
- [Bun Dead Code Elimination](https://bun.sh/docs/bundler/compile-to-single-file#dead-code-elimination)
- [Ink Documentation](https://github.com/vadimdemedes/ink#readme)
