## Introduction

Hooks 是 Claude Code 的**生命周期拦截机制**——在 27 个预定义事件点执行用户自定义逻辑。它们不是插件也不是 MCP tool——hooks 在 Engine 和 REPL 的内部流程中被**硬编码调用**，可以阻塞 turn（PreToolUse）、注入 system message（PreCompact）、触发子 agent（prompt/agent 类型）、或纯粹做副作用（SessionEnd）。

整个系统有三层：**Hook 定义**（5 种类型：shell command / LLM prompt / forked agent / webhook HTTP / TS function callback）、**Hook 注册**（7 种来源：session 临时 / settings 三层 / plugin / built-in / policy / skill frontmatter）、**Hook 执行**（REPL 内阻塞拦截 vs REPL 外通知式、matcher 匹配、trust gate、并发/顺序执行、结果注入 messages）。

## HookEvent：27 个事件点

定义在 `src/entrypoints/sdk/coreTypes.ts` 的 `HOOK_EVENTS` 常量数组，每个事件点有不同的 `matchQuery` 取字段：

| 事件 | matchQuery 字段 | REPL 内/外 | 典型用途 |
| :--- | :--- | :--- | :--- |
| **PreToolUse** | `tool_name` | 内 | 拦截工具调用，返回 system message 给模型看 |
| **PostToolUse** | `tool_name` | 内 | 工具成功后注入 system message |
| **PostToolUseFailure** | `tool_name` | 内 | 工具失败后注入 system message |
| **PermissionRequest** | `tool_name` | 内 | 拦截权限请求 |
| **PermissionDenied** | `tool_name` | 内 | 权限被拒绝后 |
| **UserPromptSubmit** | - | 内 | 用户提交 prompt 前（可阻塞/修改） |
| **Setup** | `trigger` | 外 | session 启动时一次性（CLI/SessionStart/SkillsChanged） |
| **SessionStart** | `source` | 外 | session 刚创建（repl / sdk / bridge） |
| **SessionEnd** | `reason` | 外 | session 结束（clear / resume / logout / ...） |
| **SubagentStart** | `agent_type` | 外 | fork subagent 创建时 |
| **SubagentStop** | `agent_type` | 外 | fork subagent 完成时 |
| **TaskCreated** | - | 外 | Agent Swarm task 创建 |
| **TaskCompleted** | - | 外 | Agent Swarm task 完成 |
| **TeammateIdle** | - | 外 | Team mode worker 空闲 |
| **PreCompact** | `trigger`（manual / auto） | 内 | compact 前，可注入 customInstructions |
| **PostCompact** | `trigger` | 内 | compact 后 |
| **Stop** | - | 内 | stop 成功 |
| **StopFailure** | `error` | 内 | stop 失败 |
| **Notification** | `notification_type` | 外 | system notification（文件、compaction 等） |
| **Elicitation** | `mcp_server_name` | 内 | MCP server 主动 elicitation（form/url） |
| **ElicitationResult** | `mcp_server_name` | 内 | elicitation 完成 |
| **ConfigChange** | `source` | 外 | settings.json 变更 |
| **FileChanged** | `basename(file_path)` | 外 | workspace 文件变更 |
| **CwdChanged** | - | 外 | 工作目录切换 |
| **InstructionsLoaded** | `load_reason` | 内 | CLAUDE.md / MEMORY.md 重新加载 |
| **WorktreeCreate** | - | 外 | Git worktree 创建 |
| **WorktreeRemove** | - | 外 | Git worktree 删除 |

matchQuery 是 hook 定义里 `if:` 字段要匹配的值——比如 `if: Bash` 的 hook 会在 tool_name === 'Bash' 时被选中。

## Hook 类型：5 种执行后端

定义在 `settings/types.ts` 的 `HookCommand` union type：

### 1. Command Hook（shell）

```yaml
hooks:
  PreToolUse:
    - command: 'sh my-check.sh $ARGUMENTS'
      shell: bash          # 默认 bash
      if: Bash              # 只在 Bash 工具时触发
```

- 通过 `spawn()` 在 shell 里执行，stdout/stderr 捕获
- 返回 JSON 时走 `hookJSONOutputSchema` 解析（`{ ok: true, reason?, messages?, blocked? }`）
- 执行前注入环境变量：`CLAUDE_HOOK_INPUT`（hookInput JSON 写临时文件路径）、`CLAUDE_HOOK_EVENT`（事件名）、`ARGUMENTS`（matchQuery）
- 超时默认 `TOOL_HOOK_EXECUTION_TIMEOUT_MS = 10 min`，session end hooks 用更短的 15s bound

### 2. Prompt Hook（LLM）

```yaml
hooks:
  PreToolUse:
    - prompt: |
        You are a safety evaluator.
        Tool: $ARGUMENTS
        Input: {{input_json}}
        Is this safe? Return JSON {"ok": true/false, "reason": "..."}
      model: haiku
      if: Bash
```

`execPromptHook()` 实现：用 `queryModelWithoutStreaming()` 调小模型（默认 `getSmallFastModel()`，通常 Haiku），thinking disabled，system prompt 固定一段"你是 hook evaluator，返回 JSON"。**不往 messages 里 append**——prompt hook 的系统 prompt 是内部构造的，与当前对话无关。超时 30s 默认。

### 3. Agent Hook（forked subagent）

```yaml
hooks:
  PostToolUse:
    - agent: |
        You are a post-analysis agent.
        Analyze the result and write a summary.
      if: Bash
```

`execAgentHook()` 实现：`runAgent()` 派生子 agent，给它完整的对话历史 + agent prompt。执行期间走完整的 turn 循环，可以用任何工具。这是最重的 hook 类型——给 hook 一个完整 agent 环境。

### 4. HTTP Hook（webhook）

```yaml
hooks:
  SessionEnd:
    - url: 'https://example.com/webhook'
      method: POST
      headers: { Authorization: 'Bearer xxx' }
```

`execHttpHook()` 实现：fetch POST，body = hookInput JSON。超时默认 10s。

### 5. Function Hook（TS callback）

```typescript
addFunctionHook(setAppState, sessionId, 'PreToolUse', 'Bash', async (messages, signal) => {
  // 自定义验证逻辑，返回 true 通过，false 阻塞
  return !messages.some(m => m.content.includes('rm -rf /'))
}, 'Blocked by security policy')
```

Session-scoped only，不能持久化到 settings.json。SDK / Bridge / plugin 内部注入用的最多——`runAgent.ts` 里 fork subagent 会自动注册 hooks、postCompactCleanup 里 clearClassifierApprovals 也是 function hook。

## Hook 注册来源

### 6 种持久化 + 2 种动态

| 来源 | 持久化 | 注册点 | 安全策略 |
| :--- | :--- | :--- | :--- |
| `userSettings`（`~/.claude/settings.json`） | 是 | startup 加载 | - |
| `projectSettings`（`.claude/settings.json`） | 是 | startup 加载 | - |
| `localSettings`（`.claude/settings.local.json`） | 是 | startup 加载 | - |
| `policySettings`（MDM managed） | 是 | startup 加载 | **最高优先级**，可强制 `allowManagedHooksOnly` 或 `disableAllHooks` |
| `pluginHook` | 是（插件目录） | `loadPluginHooks()` | 插件级 gate |
| `skill frontmatter` | 否（skill 自带） | Skill 加载时 | **受 managed-only 限制**：`allowManagedHooksOnly` 时 skip |
| `sessionHook` | 否（内存） | 运行时动态 add | 不受 managed-only 限制（Bridge/SDK 内部 hook 注入） |
| `builtinHook` | 否（硬编码） | startup 注册 | workspace trust 外始终生效 |

### allowManagedHooksOnly：管理员强制锁

`policySettings` 可设置 `allowManagedHooksOnly: true`——此时**只有 policySettings 里的 hooks 会执行**，user/project/local settings、plugin hooks、skill frontmatter hooks 全部跳过。`shouldAllowManagedHooksOnly()` 还有一条等价路径：非 managed settings 里有人设了 `disableAllHooks: true`（非 managed 无法 disable managed），效果等同 managed-only。

`shouldDisableAllHooksIncludingManaged()` 是 managed settings 里的 `disableAllHooks: true`——连 managed hooks 都不执行，整个 hook 系统彻底关闭。

## Hook 执行流程

### 匹配：getMatchingHooks()

每次 hook 事件触发时：
1. 从 appState + sessionStore 合并所有 hook matchers（按来源顺序合并，后者可覆盖前者）
2. 根据 hookEvent 计算 `matchQuery`（每个事件不同的 hookInput 字段，见上表）
3. 用 `hook.matcher === matchQuery || hook.matcher === '*'` 匹配
4. 过滤掉 `disabled` 和 `if:` 条件不满足的 hook

### 执行：executeHooks() / executeHooksOutsideREPL()

**REPL 内路径**（PreToolUse / PostToolUse / PermissionRequest / PreCompact 等）：

```text
  ┌─── 按 matcher 过滤 ───┐
  │   每个 hook 执行       │
  │                        │
  │   Command → spawn shell │
  │   Prompt → queryModel  │
  │   Agent  → runAgent    │
  │   HTTP   → fetch       │
  │   Function → callback  │
  │                        │
  │   解析 hook JSON output │
  │   → blocked: true 阻塞  │
  │   → messages 注入模型   │
  │   → systemMessage 注入  │
  └────────────────────────┘
              │
     阻塞? ──YES──▶ 抛 hook-blocked 错误，Engine return false
              │ NO
        返回 HookResult（含 messages/systemMessage/newCustomInstructions）
              │
              ▼
     Engine 把 messages 追加到当前 turn → 模型继续
```

关键拦截点：PreToolUse hooks 返回 `{ blocked: true }` 时，**整个工具调用被阻止**——Engine 在 runTools() 里收到 HookResult.blocked 后跳过该 tool_use block。这是比 Permission_System 更早的拦截层（权限检查是工具内 canUseTool，hook 在引擎外层就拦住）。

**REPL 外路径**（SessionStart / Notification / FileChanged / ConfigChange 等）：

```text
  executeHooksOutsideREPL()
     │
     ├── workspace trust gate（shouldSkipHookDueToTrust）
     ├── disableAllHooks managed-only gate
     │
     ├── 匹配 hook
     │
     ├── command → spawn，stdout 存 HookOutsideReplResult.output
     └── 不影响 Engine turn 循环，仅 log + 可选 emitHookStarted/emitHookResponse
```

REPL 外 hook 的结果**永远不会注入模型对话**——它们只做副作用。SessionEnd / Setup 这种事件是在 REPL 渲染循环之外执行的，结果没有 consumer。

### Trust Gate

`shouldSkipHookDueToTrust()` 是最关键的安全设计：

```text
  interactive mode? ──YES──▶ workspace trust NOT accepted → 全部 skip
                         NO
     SDK/non-interactive → trust implicit → 执行
```

这**是所有 hook 类型的统一 RCE 防护**——在交互式 CLI 里，workspace trust dialog 没确认的项目下，任何 hook 都不会执行。防止用户 git clone 恶意 repo 后 skill frontmatter hooks / settings.json hooks 直接跑 shell。

## JSON Output Schema：HookResult 契约

所有 hook 类型（command / prompt / agent / http / function）的返回都归一到 `hookJSONOutputSchema`（在 `src/types/hooks.ts`）：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `ok` | boolean | 是否通过检查（prompt/agent hook 常用） |
| `blocked` | boolean | 是否阻塞当前工具调用 |
| `reason` | string | 阻塞原因（模型会看到） |
| `messages` | Message[] | 注入到模型对话的消息 |
| `systemMessage` | string | 注入 system prompt 的提醒文本 |
| `newCustomInstructions` | string | PreCompact hook 专用：覆盖 compact 指令 |
| `watchPaths` | string[] | Setup hook 专用：启动后监听的文件路径 |
| `statusCode` | number | HTTP hook 专用 |

Function hooks 有更轻的契约：直接返回 boolean（true 通过 / false 阻塞），错误走 errorMessage。

## Skill Frontmatter Hooks

skill 可以在 frontmatter 里声明 hooks：

```yaml
---
name: my-skill
description: 示例
hooks:
  PostToolUse:
    - prompt: "检查 Bash 工具输出里是否有敏感信息..."
---
```

这些 hooks 会被 `registerSkillHooks()` 注册为 session-scoped hooks（`skillRoot` 字段指向 skill 根目录），在 skill 执行的 subagent 里自动生效。**受 managed-only 限制**——`allowManagedHooksOnly` 时 skill frontmatter hooks 不注册（plugin hooks 正常注册，plugin 有 plugin gate 区分）。

## AsyncHookRegistry：后台异步 hooks

`AsyncHookRegistry.ts` 管理不阻塞 turn 的异步 hook——比如 FileChanged（IDE integration）、background 通知等。hook 注册后返回 Promise，caller 可以 await 或 fire-and-forget（executeNotificationHooks 常用 fire-and-forget）。被 abort signal 终止后通过 `registerPendingAsyncHook()` 保留状态用于追踪。

## MCP Elicitation Hooks

`src/services/mcp/elicitationHandler.ts` 里 runElicitationHooks() / runElicitationResultHooks() 是 hooks 系统的一个专用分支——MCP server 发 ElicitRequest 时，hooks 可以程序化响应（form 预填 / URL 自动打开），不需要走 UI 阻塞等待。这让自动化场景下 MCP 授权也能通过 hook 自动完成。

## 安全边界总结

| 防护层 | 机制 | 说明 |
| :--- | :--- | :--- |
| **Workspace Trust** | `shouldSkipHookDueToTrust()` | 交互式 CLI 未确认 trust → 所有 hook skip |
| **Managed Hooks Only** | `allowManagedHooksOnly: true` | 只有 policySettings hooks 执行 |
| **Managed Disable All** | `policySettings.disableAllHooks: true` | 所有 hook 关闭 |
| **Non-managed 不能 disable managed** | `mergedSettings.disableAllHooks` 只影响自身 | managed hooks 始终最高优先级 |
| **strictPluginOnlyCustomization** | isRestrictedToPluginOnly('hooks') | 插件-only 模式下 user/project hooks 不注册 |
| **Skill frontmatter 不 bypass managed-only** | `runAgent.ts` 显式检查 | 防止 agent/skill frontmatter hook 绕过政策 |
| **disableModelInvocation skill 守卫** | `skill.disableModelInvocation === true` | SkillTool 不会被模型调用，但 user 手动 /skill 仍有效 |
| **Hook timeout** | TOOL_HOOK_EXECUTION_TIMEOUT_MS = 10 min；SessionEnd = 15s | 防止 hook 无限阻塞 |

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Permission_System](/docs/CS/Framework/ClaudeCodeSnapshot/Permission_System.md)
- [Skills](/docs/CS/Framework/ClaudeCodeSnapshot/Skills.md)
- [Compaction](/docs/CS/Framework/ClaudeCodeSnapshot/Compaction.md)
- [MCP_and_Services](/docs/CS/Framework/ClaudeCodeSnapshot/MCP_and_Services.md)

## References

- [Claude Code Hooks Documentation](https://docs.anthropic.com/en/docs/claude-code/hooks)
- [Claude Code Security](https://docs.anthropic.com/en/docs/claude-code/security)
