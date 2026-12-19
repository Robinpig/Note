## Introduction

MiniMax Code 有两套名字相近但**完全不同的 hook 体系**：一套是 `agent-runtime` 的扩展 SPI（`HOOK_NAMES`，含 `turn_start`/`turn_end` 等），另一套是产品级 Plugin Hook（`PLUGIN_HOOK_EVENTS`，含 `SessionStart`/`PreToolUse`/`PostToolUse` 等）。把它们混为一谈是读这套代码最容易踩的坑。插件安装/仓库/MCP/Skill 的实体管理在 `local-runtime-v2/service/plugin-system`，TUI 侧只是一层薄应用门面。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- 产品级 `PLUGIN_HOOK_EVENTS` 里**没有** `turn_end`；`turn_end` 只存在于扩展 SPI 的 `HOOK_NAMES`。
- 扩展通过 owner-scoped 接口注册能力：只能在自己 `init()` 窗口内调 `registerTool` 等，**借别人的 API 或事后保存引用都不可行**。
- `skillsExtension` 只注入 `<available_skills>` 目录与可选 reminder，**不注册 `skill` 工具**——工具由 host 持有。

## Two Hook Namespaces

扩展 SPI 的 `HOOK_NAMES`（`agent-runtime/src/types.ts`）是 pi 步级事件：`turn_start` / `turn_end` / `on_history_changed` / `before_llm_call` / `on_llm_call_prepared` / `after_llm_call` / `before_tool_call` / `after_tool_call` / `on_step_end`。`Registry.assembleTurn()` 用 `HOOK_MAPPINGS` 把它们映射到 `PiTurnHooks` 字段（区分 `context` / `tool-context` 适配），并给每个 hook 包上本 Turn 的 `ctx` 闭包——见 [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)。

产品级 Plugin Hook 定义在 `agent-modules/plugin-hooks/src/contracts.ts`：

```typescript
export const PLUGIN_HOOK_EVENTS = [
  'SessionStart', 'SessionEnd', 'UserPromptSubmit', 'PreToolUse',
  'PermissionRequest', 'PostToolUse', 'SubagentStart', 'SubagentStop',
  'Stop', 'PreCompact', 'PostCompact',
] as const;
```

它由 `PluginHookRunner` 解析文档、`PluginHookCoordinator` 调度，`mergePluginHookDecisions()` 合并决策。`agent-tools/src/plugin-hooks` 只负责把 hook 投影到 transcript 与处理 vendor tool response。这两套体系在 [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md) 的 before 链里汇合：SPI 的 `beforeToolCallHook` 与插件的 `PreToolUse` 都在链上，但优先级不同。

## Owner-Scoped Registration

`Registry.createExtensionApi(loaded)` 给每个扩展一个独立的 `ExtensionAPI` facade。`registerTool` / `contributeSystemPrompt` / `contributeUserPromptPrefix` / `registerReminderProvider` / `on(event)` 都先 `assertActiveOwner`：只有在 `activeLoaded === 该扩展` 的 `init()` 窗口里才允许注册，且贡献写进 owner 自己的数组。工厂返回的 `AgentRuntime` 故意收窄类型，不暴露 SPI 方法。

这带来一个实际后果：插件不能保存 `pi` 引用到以后再用，也不能替别的扩展注册工具——所有能力贡献都必须集中在 `init()` 内完成。

## Plugin System and Skills

`local-runtime-v2/service/plugin-system` 是插件实体管理的核心：`PluginSystem` 持有 `PluginCapabilityGenerationRegistry`、`PluginMcpRuntime`、官方仓库 reconciler、本地目录 watcher（`LocalPluginDirectoryWatcher`）与 skill 读取器（`readPluginSkill` 解析 frontmatter）。TUI 侧的 `McodePluginApplication.catalog/install/remove/setEnabled/refresh` 经 `McodePluginRuntimeAccess` 调这些能力，计数字段是 `appCount / mcpServerCount / skillCount / agentCount?`。

Skill 的扫描从 `assets/skills` 目录开始，`getBuiltinSkillsDirCandidates()` 依次尝试多个候选路径；`SKILL.md` 是技能文件，`listLocalBuiltinSkills` / `listLocalBuiltinSkillsForAgent` 合并全局与 agent 专属技能。`skillsExtension` 把 `<available_skills>` 目录通过 `contributeSystemPrompt` 注入，并可选注册 skill-match reminder。

这也解释了为什么 Skill 的正文一旦加载就跨轮占上下文——它由 system prompt contribution 进入，受 [上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md) 管理，而不是一次性工具返回。

## MCP as a Plugin Capability

插件带来的 MCP server 在 v2 里走 `PluginCapabilityGenerationRegistry` 的代际租约：插件更新时旧代标记 retired，但**仍存活到所有持有旧能力视图的 Turn 释放**才 `close()`。这与 [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md) 的 `AgentHostTurnCapabilityLifecycle` 是同一套版本钉住机制的两半。

## Links

- [插件系统](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/PluginSystem.md)
- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)
- [上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [agent-runtime/src/types.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-runtime/src/types.ts)
- [agent-modules/plugin-hooks/src/contracts.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-modules/plugin-hooks/src/contracts.ts)
- [local-runtime-v2/src/service/plugin-system/plugin-system.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/plugin-system/plugin-system.ts)
- [agent-extension/src/skills.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/agent-extension/src/skills.ts)
