## Introduction

System Prompt 是 Claude Code 告诉模型"你是谁、能做什么、该怎么做"的全部文本。它不是一个常量——每一次 API 调用前都会动态组装，至少有四个来源（default / custom / agent / append）按优先级叠加，外加 MCP client 描述、工具 schema、内存指令、coordinator 上下文等条件片段。整个组装流程由 `fetchSystemPromptParts()` + `buildEffectiveSystemPrompt()` 串联，配合 `context.ts` 的 userContext/systemContext 和 `constants/prompts.ts` 的 prompt 模板。

## 组装优先级

`buildEffectiveSystemPrompt()` 按以下顺序判定：

| 优先级 | 来源 | 条件 | 行为 |
| :--- | :--- | :--- | :--- |
| 0 | Override | SDK 调用方显式传入 | 完全替换，其它 prompt 全部跳过 |
| 1 | Coordinator prompt | `COORDINATOR_MODE` flag + `CLAUDE_CODE_COORDINATOR_MODE` env 激活 | 替换 default，追加 append |
| 2 | Agent prompt | `mainThreadAgentDefinition` 存在 | built-in 替换 default；custom agent 追加到 default 之后 |
| 3 | Custom prompt | `--system-prompt` CLI 或 SDK 配置 | 替换 default，追加 append |
| 4 | Default prompt | 以上都没有 | `getSystemPrompt()` 构建 |

最后总是追加 `appendSystemPrompt`（除非 override）。Memory mechanics prompt 在 SDK + `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` 时额外注入。

## Default Prompt 构建

`getSystemPrompt(tools, model, additionalWorkingDirectories, mcpClients)` 分模块拼接：

1. **Core instruction**：硬编码的 Claude Code 身份声明和任务描述
2. **Tool descriptions**：遍历 tools 数组，把每个工具的 name + description + JSON schema 拼成一段。Engine 用这组描述 + Zod schema 生成 LLM tool schema
3. **Model-specific guidance**：根据当前 model（`getMainLoopModel()`）注入模型特性提示（extended thinking 的使用建议、输出格式约束等）
4. **MCP server descriptions**：遍历 mcpClients，每个 server 的 name + 可用 resources/tools 拼入 prompt
5. **Safety instructions**：危险命令识别、`DESTRUCTIVE_COMMAND_WARNING` 文本、权限模式说明
6. **Environment details**：cwd、git 状态、additionalWorkingDirectories

User context 走单独通道（`userContext: { [k: string]: string }`），作为 API `messages[].user` 的开头注入，不进 system prompt。System context 同理。

## Output Style Instructions

用户可以在 `.claude/output-styles/` 下放 Markdown 文件声明**持久化输出格式约束**——模型的每次响应都要遵守。`loadOutputStylesDir.ts` 扫描两个目录：

- 项目级 `.claude/output-styles/*.md`（覆盖同名 user 级）
- 用户级 `~/.claude/output-styles/*.md`

每个文件的 frontmatter 声明 `name / description / keep-coding-instructions`（boolean），文件正文是"输出格式指令"。多个 styles 同时存在时按某种优先级合并（`getOutputStyleDirStyles()` memoize 结果）。

Output style 指令被拼进 default prompt 的 **Tool descriptions 之后、Safety instructions 之前**——在模型已经知道自己能做什么的基础上，再告诉它"输出要长什么样"。不同于 memory（CLAUDE.md / MEMORY.md），output style 的语义是**输出格式约束**而非领域知识注入。

## Commit/PR Attribution Lines

Claude Code 自动在 git commit 和 PR 的 body 里加 attribution 行。`getAttributionTexts()`（`utils/attribution.ts`）生成：

- **Commit**：`Co-Authored-By: {modelName} <noreply@anthropic.com>`——model 名从 `getMainLoopModel()` 动态取值，内部 repo 用真实 codename，外部 fallback 到 "Claude Opus 4.6"
- **PR**：一段 markdown 链接，指向 Claude Code 产品页（`PRODUCT_URL` 常量，源码里动态注入）

Settings 可关闭：
- `includeGitInstructions: false`（`gitSettings.ts`）——彻底移除 git/commit 指令片段
- `attribution.commit` / `attribution.pr`（覆盖默认文本）

**远程模式特殊处理**：`clientType === 'remote'` 时 attribution 文本变成 session URL（`getRemoteSessionUrl()`），方便用户点链接回到 origin session。Internal undercover 环境返回空字符串。

## Agent Prompt：Replace vs Append 的边界

built-in agent（generalPurpose / plan / verification / explore）用 `getSystemPrompt({ toolUseContext })` 返回**替换**型 prompt——模型完全进入 agent 角色，默认 Claude Code 的指令被抹掉。

custom agent（用户定义的 `.md`）用 `getSystemPrompt()` 返回**追加**型 prompt——`isBuiltInAgent()` 返回 false 时，agent prompt 被 append 到 default prompt 之后，default 里的工具指令、安全规则都保留。

这个边界是有意设计：built-in agent 是产品级角色（有自己完整的 system prompt），custom agent 是用户工作流（在 Claude Code 之上追加领域指令）。

## Coordinator + Proactive 的特殊叠加

Coordinator 模式下 `getCoordinatorSystemPrompt()` 返回协调器指令（拆解任务、调度 worker、收集中间结果）。Proactive 模式（`PROACTIVE` 或 `KAIROS` feature flag 守卫）下 agent prompt 也改成追加型——proactive 的 default prompt 是 lean 版本，agent 追加自己的领域指令在上面，而不是替换。

## appendSystemPrompt 的使用场景

这个字段在多处被设置：
- SDK 调用方：追加领域特定约束
- Agent Tool：fork 子 agent 时追加 `DEFAULT_AGENT_PROMPT` + env details（`enhanceSystemPromptWithEnvDetails`）
- Bridge：IDE 注入的上下文描述
- User MCP server：`mcpInstructionsDelta` 把服务器上的 `claude_instructions.md` 内容追加进来

## Memory Mechanics Prompt

SDK 调用方可以通过 `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` 显式开启 memory 机制——这告诉 Claude 要在指定路径读写 MEMORY.md 文件。开启时 `loadMemoryPrompt()` 把完整的 memory 使用指令（Write 工具怎么用、Edit 工具怎么用、MEMORY.md 文件名、loading 时机）注入到 system prompt。这是 SDK 场景下的显式 opt-in——CLI 模式下 memory 由 `/memory` 命令和 `memdir/` 子系统管理，不需要额外指令。

## System Context 与 User Context

`context.ts` 的两个函数返回 API `user` message 开头注入的 context 字典：

**User context**（`getUserContext()`）：cwd、git root、home、platform、shell、user、os version、env 白名单变量、toolUse budget 剩余等。内容动态可变——每次 turn 都会重新生成。

**System context**（`getSystemContext()`）：mcp client 列表、model 信息、permission mode 等。custom prompt 传入时整个跳过。

Engine 最后用 `prependUserContext(user, messages)` 和 `appendSystemContext(system, messages)` 把这两份字典拼到 API messages 的开头/结尾。

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)
- [Agent_Swarm](/docs/CS/Framework/ClaudeCodeSnapshot/Agent_Swarm.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

- [Anthropic System Prompt Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
- [Claude Code System Prompt Analysis](https://www.anthropic.com/news/claude-3-5-sonnet)
