## Introduction

Skills（在源码里叫 commands）是 Claude Code 的**可复用提示词模板**——用户在项目里放一个 `SKILL.md`（带 YAML frontmatter），CLI 扫描注册后，模型通过 `SkillTool` 主动调用 `/skill-name`。Skill 不是独立的 agent——它在 Engine 的 turn 循环里以三种方式执行：**Inline**（最常见，skill prompt 直接作为 user message 追加到当前 turn）、**Forked**（`context: fork` 声明，独立 subagent 隔离执行）、**Remote Canonical**（`feature('EXPERIMENTAL_SKILL_SEARCH')` 守卫的 AKI/GCS 远程拉取，ant-only 实验）。

整个流程分四个阶段：**Discovery**（扫描多来源目录、解析 frontmatter、去重合并）→ **Listing**（skills 注入 system prompt 让模型知道有哪些）→ **Invocation**（SkillTool.validate + permissions + call 分派到三种路径）→ **Lifecycle**（hooks + invokedSkills tracking + compaction 存活）。

## Discovery：多来源扫描 + 合并

### 加载来源与优先级

`loadSkillsDir.ts` 里的 `LoadSkillsPath`（`SettingSource | 'plugin'` 联合枚举）覆盖 4 个本地 + 1 个插件 + 2 个动态来源：

| 来源 | 路径 | 说明 |
| :--- | :--- | :--- |
| `userSettings` | `~/.claude/skills/` | 用户全局 |
| `projectSettings` | `./.claude/skills/` | 项目级 |
| `plugin` | 插件目录 | `loadPluginSkills()` 从已装插件目录加载 |
| `managed` | `managedFilePath/.claude/skills/` | MDM 托管 |
| `bundled` | 内置 17 个 | `skills/bundled/index.ts` 硬编码（remember / verify / stuck / batch / debug / scheduleRemoteAgents 等） |
| `mcp` | MCP server listPrompts | 动态从连接的 MCP server 拉取 prompts（仅当 `cmd.type === 'prompt' && cmd.loadedFrom === 'mcp'` 时 SkillTool 才认） |
| `claudeai` | Claude.ai | 账号关联的远程 skills |

同名 skill 后者覆盖前者。`getFileIdentity()` 用 `realpath` 解析 symlink 做去重（避免同一个文件通过 symlink 被两个来源重复注册）。还有一个 `.gitignore` 检查和路径过滤（排除 gitignored 和 `node_modules` 等）。

### Frontmatter 解析

每个 SKILL.md 开头的 YAML frontmatter 通过 `frontmatterParser.ts` 解析，关键字段：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `name` | string | **必须**，slash 命令名（`/commit`） |
| `description` | string | 简短描述（model 看到 skill_listing 时的主要信息） |
| `when_to_use` | string | 更长的使用场景说明（也进 listing） |
| `model` | string | 执行时的模型覆盖（`resolveSkillModelOverride()` 处理） |
| `effort` | EffortValue | 0-2 或 low/medium/high 覆盖 |
| `context` | `'fork' \| 'inline'` | 执行模式（默认 inline） |
| `agent` | string | 指定 subagent type（fork 模式） |
| `paths` | string[] | 作用文件 glob 列表 |
| `progress_message` | string | 执行中的 UI 提示（MCP server 执行时特别有用） |
| `disableModelInvocation` | boolean | 为 true 时禁止被 SkillTool 调用（只允许手动 `/skill`） |
| `tool` / `tools` | string[] | 执行时强制注入的 allowedTools（覆盖 skill 内部 !command 声明） |

### PromptCommand 类型

解析结果最终归一成 `PromptCommand`（`types/command.ts`），是 SkillTool `validateInput` 和 `call` 的主要处理对象：

```typescript
type PromptCommand = CommandBase & {
  type: 'prompt'       // ← SkillTool 只认这个
  contentLength: number
  argNames?: string[]
  model?: ModelAlias
  effort?: EffortValue
  context?: 'fork' | 'inline'
  agent?: string
  getPromptForCommand?: (args: string, ctx?: ToolUseContext) => Promise<string>
  hooks?: HooksSettings
  frontmatterKeys?: Record<string, unknown>  // 保留扩展字段
}
```

`disableModelInvocation: true` 是个关键守卫——有些 skill 只适合人类手动触发（比如危险的运维操作），模型主动调用会被 `validateInput` 拒绝。

## Listing：System Prompt 注入

模型通过 `skill_listing` section 知道有哪些可用 skills，位置在 default system prompt 的工具描述之后。`buildSkillListing()` 做的事：

1. 对每个 skill 取 `name + description + whenToUse` 三段
2. 估算 token 预算（`estimateSkillFrontmatterTokens()` 只算 frontmatter 字段，**不全量加载 skill 内容**——skill 内容按需注入）
3. 超过 token 预算时截断，优先保留 `bundled` 和 `projectSettings` 来源的 skills
4. 输出 XML 块：
   ```xml
   <skill_listing>
     <skill><name>commit</name><description>Write a commit message</description>
     <when_to_use>Use when you want to commit changes</when_to_use></skill>
     ...
   </skill_listing>
   ```

**不全量加载是关键设计**——100 个 skill 如果每个 10KB 内容就是 1M 字节 ≈ 250K token，远超大多数模型的 context window。skill 内容只有在真正被调用时才通过 `SkillTool.call()` 注入。

## Invocation：SkillTool 三阶段

### validateInput：前置校验链

```text
  1. 去掉开头 / （兼容用户手动输入格式）
  2. feature('EXPERIMENTAL_SKILL_SEARCH') + USER_TYPE=ant
     └── stripCanonicalPrefix('_canonical_<slug>') → 远程 skill lookup
  3. getAllCommands(context) ── 本地 bundled + 项目 + MCP skills 合并
  4. findCommand(normalizedCommandName, commands)
     └── 未找到 → errorCode=2 "Unknown skill"
  5. disableModelInvocation 检测
     └── 为 true → errorCode=4 "cannot be used with SkillTool"
  6. type !== 'prompt' 检测
     └── errorCode=5 "not a prompt-based skill"
  7. 全部通过 → result=true
```

### checkPermissions：规则 + allowlist + safe-properties

```text
  denyRules 匹配 → deny（带 rule 元数据）
       │
  远程 canonical skill → allow（ant-only，内容是 curated 不是用户 author）
       │
  allowRules 匹配 → allow
       │
  skillHasOnlySafeProperties(commandObj)？
       ├── YES → allow（自动放行）
       └── NO  → ask（默认弹 prompt + suggestions）
                 suggestions: exact rule + prefix rule (name:*)
```

**Safe Properties Allowlist**（`SAFE_SKILL_PROPERTIES` Set）：只把那些"纯声明字段"列进去——`name / description / model / effort / source / paths / whenToUse` 等。任何不在 allowlist 里的字段有 meaningful value → 不自动放行，要求用户审批。这是"默认拒绝，显式允许"的安全设计——未来新加的字段默认进 permission gate，直到手动加进 allowlist。

Rule 匹配支持两种格式：
- **Exact**：`commit` → 只匹配 `/commit`
- **Prefix with `:*`**：`review:*` → 匹配任何 `review-*`（如 `review-pr`）

### call：三条分支

```text
  远程 canonical (_canonical_ 前缀)? ── YES → executeRemoteSkill()
       │ NO
  command.context === 'fork'? ── YES → executeForkedSkill()
       │ NO
  processPromptSlashCommand() → inline（最常见）
```

#### Inline 路径（最常见）

`processPromptSlashCommand()` 做的事：

1. `getPromptForCommand(name, args)`：取 skill prompt 内容
   - 内置 skill（bundled）：硬编码字符串
   - 项目/用户 skill：读 SKILL.md + 做 shell expansion（`!command`）和 arg substitution（`$ARGUMENTS` / `$1`, `$2`）
2. 注册 hooks（`registerSkillHooks()`）：skill 可以声明 hooks，在 skill 执行期间生效
3. `addInvokedSkill(name, path, transformedContent, agentId)`：记录 invocation 供 compaction 存活
4. 返回 `shouldQuery + messages + allowedTools + model + effort`
5. SkillTool.call() 把 messages 用 `tagMessagesWithToolUseID()` 标记为 transient（不永久存 transcript），加上 `contextModifier`（动态覆盖 ToolUseContext.allowedTools 和 model/effort），返回 ToolResult

**Shell expansion**：skill prompt 里的 `!command` 会在 skill 加载时作为 shell 命令执行（由 `promptShellExecution.ts` 处理），结果替换进 prompt。**Arg substitution**：`$ARGUMENTS` 替换成用户传的 args（SkillTool inputSchema 里的 `args` 字段），`$1`, `$2` 按位置替换。

#### Forked 路径（`context: fork`）

`executeForkedSkill()` 把 skill 放到**独立 subagent**里执行：

1. `prepareForkedCommandContext()`：clone ToolUseContext → 注入 skill prompt 作为 user message → clone FileStateCache（默认共享）
2. `runAgent({ agentDefinition, promptMessages, model, availableTools })`：独立 QueryEngine 实例、独立 messages 数组、独立 token budget
3. fork 的 agent 可以有自己的 model override（skill frontmatter `model` 字段）和 effort level
4. fork 执行期间的 tool_use/result 通过 progress 事件回传给 parent agent UI
5. 执行完毕后 `extractResultText()` 把子 agent 的最终输出抽成文本，通过 tool_result 块返回给主 agent
6. `clearInvokedSkillsForAgent(agentId)`：清理 subagent 独有的 invokedSkills 状态

fork 的关键是**隔离**：skill prompt 里的指令不会污染主 agent 的 system prompt，子 agent 自己的 tool_use 不会进主 agent 的 messages 数组，直到最终结果被 tool_result 块追加回去。

#### Remote Canonical 路径（ant-only 实验）

`executeRemoteSkill()`（`feature('EXPERIMENTAL_SKILL_SEARCH')` 守卫）：

1. 从 `discoveredRemoteSkillNames` 会话状态取 `{ slug, url }`（由前置 DiscoverSkills step 拉取，`getDiscoveredRemoteSkill(slug)`）
2. `loadRemoteSkill(slug, url)`：从 AKI/GCS fetch SKILL.md，带本地缓存（`cacheHit`, `latencyMs` telemetry）
3. 解析 frontmatter → 去头 → prepend `Base directory for this skill: <dir>` header → 替换 `${CLAUDE_SKILL_DIR}` / `${CLAUDE_SESSION_ID}`
4. `addInvokedSkill(name, path, finalContent, agentId)`：让 skill 内容在 compaction 后存活
5. **直接注入**（`createUserMessage({ content: finalContent, isMeta: true })`）——不走 `processPromptSlashCommand()`，因为远程 skill 是"curated declarative markdown"，没有 `!command` / `$ARGUMENTS` expansion

## Lifecycle：Hooks + Invocation Tracking

### Skill Hooks

skill 可以在 frontmatter `hooks:` 里声明：
- `skill-loaded`（在 skill 内容加载完成时触发）
- `skill-start` / `skill-end`（fork 模式的 subagent 开始/结束时触发）
- `before-skill-context-modifier`（修改 context 前）

hooks 注册走 `registerSkillHooks()`，执行走 `executeSkillHooks()`。

### Invoked Skills Tracking（Compaction 存活）

`addInvokedSkill(name, path, content, agentId)` 把 skill 内容和路径注册到 session state。**这是为了 compaction**——Compact 时所有 tool_result 和旧 messages 都被 summary 替换，但 invoked skill 的完整内容被 `createSkillAttachmentIfNeeded()` 重新注入 summary 之后的 messages 里，模型不会"忘记"之前用过的 skill 是什么。

关键设计：
- `postCompactCleanup()` 里**不清理** `sentSkillNames` 和 invoked skills——`~4K tokens` 的 skill listing 重建成本不值得
- skill 内容本身（不是 listing）通过 `getDeferredSkillAttachment()` 重新 attach
- 这让"skill 执行完被 compaction 替换，主 agent 下一轮又想起来再用"这种场景不会出现 skill 内容丢失

### Skill Permission Request UI

`components/permissions/SkillPermissionRequest/SkillPermissionRequest.tsx` 是 Skill 专属的权限审批 UI——区别于通用 BashPermissionRequest 的"危险命令"提示，Skill 审批会展示 skill 的 frontmatter description、whenToUse、allowedTools 等元数据，让用户更好判断是否放行。

## Telemetry

每次 invocation 都打 `tengu_skill_tool_invocation` 事件，关键字段：

| 字段 | 说明 | 分栏 |
| :--- | :--- | :--- |
| `_PROTO_skill_name` | 原始 skill name | BQ privileged column（所有用户可见） |
| `command_name` | sanitized name（bundled/official 保留原名，custom 统一 'custom'） | 脱敏 variant |
| `execution_context` | `inline` / `forked` / `remote` | 执行路径 |
| `invocation_trigger` | `claude-proactive`（模型主动）/ `nested-skill`（skill 里又调 skill） | - |
| `query_depth` | agent 嵌套深度 | - |
| `was_discovered` / `is_remote` / `remote_cache_hit` / `remote_load_latency_ms` | 远程 skill 专属 | - |
| `_PROTO_plugin_name` / `_PROTO_marketplace_name` | 插件 skill 字段 | PII-tagged BQ column |

## MCP Skills

MCP server 可以通过 `listPrompts()` 暴露 prompt-based skills。在 SkillTool 里只认 `cmd.type === 'prompt' && cmd.loadedFrom === 'mcp'`——纯 MCP prompts 不能被模型直接"猜名"触发，必须显式作为 MCP skill 暴露。这是为了防止模型偶然猜对 `mcp__server__prompt__xxx` 格式而绕过 SkillTool 的权限审批链。

## 三条执行路径的选择总结

| 路径 | 触发条件 | 隔离 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **Inline**（默认） | `context !== 'fork'` | 无 | 绝大多数 skill——skill prompt 作为 user message 注入当前 turn |
| **Forked** | frontmatter `context: fork` | 独立 QueryEngine + 独立 messages | 复杂 skill（如 review-pr，自己内部会跑多轮推理） |
| **Remote Canonical** | `feature('EXPERIMENTAL_SKILL_SEARCH')` + `_canonical_` 前缀 | 无（直接 inject） | ant-only 实验，官方 curate 的远程 skill |

**为什么 Fork 需要独立 QueryEngine**：有些 skill prompt 非常长（包含 10KB+ 的指令和示例），执行过程里会调用 Bash/Grep/Agent 等工具，再根据中间结果继续推理——这在一个 turn 里完成不现实。fork 让它拥有自己独立的 turn 循环和 token budget，主 agent 只需等待最终结果。

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)
- [Compaction](/docs/CS/Framework/ClaudeCodeSnapshot/Compaction.md)
- [Agent_Swarm](/docs/CS/Framework/ClaudeCodeSnapshot/Agent_Swarm.md)
- [MCP_and_Services](/docs/CS/Framework/ClaudeCodeSnapshot/MCP_and_Services.md)

## References

- [Claude Code Skills Documentation](https://docs.anthropic.com/en/docs/claude-code/skills)
- [Claude Code Slash Commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands)
