## Introduction

Tool System 是 Claude Code 的"手"——模型不能直接读写文件或执行 shell，它只能返回带 `tool_use` content block 的响应，然后 Engine 执行对应工具、把结果塞进下一轮消息。整个系统围绕三个对象展开：`Tool` 接口定义单个工具的契约、`ToolUseContext` 是工具执行时的"巨型上下文"（包含 tools 注册表、cwd、AppState 访问、agentId、abortController 等约 30 个字段）、`runTools()` 是执行编排器（并发安全分批 + 权限检查 + context 回写）。

## Tool 接口

每个工具是一个实现 `Tool` 接口的对象，必填字段：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `name` | `string` | 工具名（也是 LLM tool schema 里的 name） |
| `aliases` | `string[]` | 可选别名 |
| `inputSchema` | `z.ZodType` | Zod v4 schema，用于参数校验 |
| `description` | `string` | 拼进 system prompt 里的工具描述 |
| `execute` | `(input, ctx) => Promise<ToolResult>` | 执行逻辑 |

可选但常用的字段：

| 字段 | 说明 |
| :--- | :--- |
| `isConcurrencySafe(input)` | 声明该工具调用是否可以并发执行，Engine 据此分批 |
| `descriptionForModel` | 给模型看的描述（与给用户看的 `description` 分离） |
| `progress` | 长任务用的 progress 回调类型（Bash、Agent、Skill 等） |
| `toolUseNotification` | 工具执行开始时的通知 |
| `renderToolUse` | Ink UI 层的工具执行中渲染组件 |

`ToolResult<T>` 返回结构可以包含三项：`data`（主结果，最终变成 tool_result content block）、`newMessages`（额外追加的 user/assistant/system messages，比如文件快照、提示信息）、`contextModifier`（`(ctx) => ctx`，用于回写 ToolUseContext）。

## ToolUseContext：巨型上下文对象

`ToolUseContext` 是所有工具共享的执行上下文，约 30 个字段，按来源分三类：

**Engine 在构造时注入**：
- `abortController`：任务中止信号
- `readFileState`：FileStateCache，文件读取 LRU（避免重复读）
- `getAppState / setAppState`：REPL 的 AppStore 访问；subagent 走 `createSubagentContext` 时会换成 no-op 版本
- `messages`：当前全部消息数组

**REPL 层注入（交互式才存在）**：
- `setToolJSX`：更新工具执行中 UI 组件
- `requestPrompt`：请求交互式 prompt（权限审批）
- `appendSystemMessage`：追加 UI-only 系统消息
- `addNotification` / `sendOSNotification`

**运行时动态追加**：
- `agentId` / `agentType`：subagent 才存在，由 `forkSubagent` 注入
- `toolUseId`：当前 tool_use block 的 UUID
- `loadedNestedMemoryPaths`：已注入的 CLAUDE.md 路径集合（去重用）
- `contentReplacementState`：多 agent 间共享的 tool result budget 状态

关键设计：**每个 subagent 通过 `createSubagentContext()` 创建自己的 ToolUseContext clone，FileStateCache 可选共享**。fork 子 agent 默认 clone parent 的 cache（节省内存），cache-sharing forks 需要显式传递同一个引用。

## 工具注册表与装配

`getTools()` 在 `tools.ts` 里装配全部工具——内置工具（`getBuiltInTools()`）+ MCP 动态工具（MCP client 连接后追加）+ Plugin 工具。工具集合在一次 session 启动时固定，但 MCP client 可以在运行中增减，触发 `refreshTools()` 回调。

引擎在 system prompt 里拼入每个工具的 schema（name + description + JSON schema），模型据此选择和构造 tool_use。

## 40+ 工具分类

按执行语义分 6 组：

**文件系统**：`FileReadTool`（读文件，支持图片/PDF/Notebook 解析）、`FileWriteTool`（覆盖写）、`FileEditTool`（string replace 局部修改，走 `sedEditParser` 校验避免歧义）、`GlobTool`（文件模式匹配，底层 `glob` 库）、`GrepTool`（ripgrep 调用，结果带上下文）、`EnterWorktreeTool` / `ExitWorktreeTool`（Git worktree 隔离执行）

**Shell 执行**：`BashTool`（类 Unix，安全检查在 `bashPermissions.ts` + `bashSecurity.ts`，危险命令识别 + `destructiveCommandWarning`）、`PowerShellTool`（Windows 并行实现）、`REPLTool`（Python/Node 交互式解释器）。两者都有 `modeValidation`（在 plan 模式拦截破坏性命令）和 `readOnlyValidation`（只读模式拦截写操作）

**Agent 与协作**：`AgentTool`（派生子 agent，prompt / fork / in-process 三种模式）、`TaskCreateTool` / `TaskUpdateTool` / `TaskStopTool` / `TaskListTool`（任务生命周期）、`TeamCreateTool` / `TeamDeleteTool`（Team backend 管理）、`SendMessageTool`（跨 agent mailbox）、`AskUserQuestionTool`（请求用户输入）

**Web 与外部**：`WebSearchTool`（联网搜索，MCP 接入可替换）、`WebFetchTool`（URL 抓取，有 `preapproved` 列表跳过权限检查）

**MCP 与 LSP**：`MCPTool`（MCP server tool invocation，走 `services/mcp/client.ts`）、`ListMcpResourcesTool` / `ReadMcpResourceTool`（MCP 资源读取）、`McpAuthTool`（MCP OAuth 流程）、`LSPTool`（LSP server 调用，`LSPServerManager` 管理生命周期）

**模式切换与辅助**：`EnterPlanModeTool` / `ExitPlanModeTool`（plan 模式）、`SkillTool`（执行 skill 工作流）、`CronCreateTool` / `CronDeleteTool` / `CronListTool`（定时触发）、`SleepTool`（主动等待，proactive 模式用）、`SyntheticOutputTool`（结构化输出）、`ToolSearchTool`（延迟发现工具）、`ConfigTool`（settings.json 读写）、`TodoWriteTool`（任务列表管理）

## 权限检查点

每个工具在 `execute()` 被调用前，Engine 会对每个 tool_use block 调一次 `canUseTool(tool, input, ctx, assistantMsg, toolUseID)`。这个函数不是工具实现的一部分，而是注入的拦截器——走 `Permission_System` 三层判定链（规则匹配 → classifier → hooks → UI 审批），最终返回 `{ behavior, justification, skipPermissionDialog }`。

工具也可以在 execute 内部二次检查——比如 Bash 工具对 `rm -rf /` 这类命令硬拦截，即使 bypassPermissions 模式也不认。这层是 `bashSecurity.ts` / `powershellSecurity.ts` 里的 `isDestructiveCommand` + `destructiveCommandWarning` 机制。

## 执行结果与 ToolResult

工具 `execute()` 返回 `ToolResult<T>`，Engine 把它转成 tool_result content block 追加到 messages。`newMessages` 字段可以让工具注入额外消息——比如 FileWrite 完成后 push 一条包含 git diff 的 system message，Agent 完成后 push sidechain transcript 摘要。`contextModifier` 是 Engine 串行执行批次结束后回写 ToolUseContext 的钩子，Bash 工具用来记录已执行命令历史，FileRead 用来更新 FileStateCache。

## Checkpointing：文件快照与回滚

Claude 编辑文件**之前**自动 snapshot 当前内容，用户按 `Esc` 两次或调用 `/rewind`（alias `/checkpoint`）即可回滚到任意快照点。这层独立于 git——文件级细粒度，而且恢复时**跳过 symlinked 和 hard-linked 文件**（防止误操作跨目录/跨系统的符号链接）。

### 工作流程

`fileHistory.ts` 维护 `FileHistoryState = { snapshots: FileHistorySnapshot[], trackedFiles: Set<string>, snapshotSequence }`。两个核心函数由 FileEdit/FileWrite 工具在合适时机调用：

**`fileHistoryTrackEdit(path, messageId)`**：编辑前调用。备份当前内容到 `~/.claude/projects/<hash>/file-history/` 下，命名格式 `{contentHash}@vN`（版本号单调递增）。Phase 1 检查最近快照是否已追踪过该文件（避免重复备份同一版本），Phase 2 异步 IO 创建备份，Phase 3 把 FileHistoryBackup（`{ backupFileName, version, backupTime }`）commit 进 state。

**`fileHistoryMakeSnapshot(messageId)`**：每个 assistant message 后调用。Phase 1 capture 最近快照内容，Phase 2 对所有 tracked files 检查 mtime/stat 变化 → 有变化才创建新版本备份 → 无变化直接继承旧 backup（省 IO）。Phase 3 commit 新快照到 state。`MAX_SNAPSHOTS = 100`，超出时只保留最后 100 个。

### Rewind：回到指定快照点

`/rewind` 打开消息选择器让用户挑要回到的 messageId，然后 `fileHistoryRewind(messageId)` 执行：

1. `findLast` 在 snapshots 里定位目标快照
2. `applySnapshot()` 遍历所有 tracked files：
   - target backup 存在且磁盘内容不同 → 从备份 copyFile 恢复，保留 mode
   - target backup 为 null（文件当时不存在）→ unlink 删除
   - ENOENT 跳过（文件早已不在，无操作）
3. 回滚失败不影响 session messages——`fileHistoryRewind` **不修改 FileHistoryState**，只是纯 filesystem side-effect

`fileHistoryGetDiffStats(messageId)` 是 dry-run 版本——返回如果回滚会改变哪些文件（`filesChanged[]` + insertions/deletions 计数），UI 上展示给用户确认。

### 启用与禁用

- 交互式 CLI 默认启用：`getGlobalConfig().fileCheckpointingEnabled !== false`
- SDK 默认禁用（**opt-in**）：需要 `CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING` env 显式开启
- 全局禁用：`CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING` env 或 `settings.json` 里 `fileCheckpointingEnabled: false`

### 注意事项

- 快照不覆盖 **远程系统操作**（数据库、API 调用、部署）——这些靠权限模式和权限规则控制
- 快照在 session resume 后仍可用——通过 `recordFileHistorySnapshot()` 写入 session storage JSONL
- symlink / hardlink 跳过是 `restoreBackup()` 里 `copyFile()` 调用自然生效的——Node `copyFile` 会跟随 symlink 拷贝目标文件，恢复时反而把 symlink 指向的真实文件改写了。正式跳过逻辑在后续版本（当前 snapshot 是较早版本，symlink 恢复可能有风险）

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Permission_System](/docs/CS/Framework/ClaudeCodeSnapshot/Permission_System.md)
- [System_Prompt](/docs/CS/Framework/ClaudeCodeSnapshot/System_Prompt.md)

## References

- [Anthropic Tool Use](https://docs.anthropic.com/en/docs/tool-use/overview)
- [Zod v4](https://zod.dev/)
