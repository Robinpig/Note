## Introduction

> 版本基线：v0.9.6（本地源码 `E:/Projects/cc-haha-0.9.6`）。`src/commands/` 非测试文件 214 个、27,753 行。

`/` 开头的那一行，在 cc-haha 里不是「文本快捷方式」，而是一张**带类型、带来源、带可用性判定的注册表**一次查表的结果。它有三种执行形态（展开成提示词、直接跑本地逻辑、渲染一块终端 UI）、五类来源（内置、skill、plugin、workflow、MCP）、三道筛选（身份 / 开关 / 隐藏），还有一条**绕过队列**的快车道。

一个反直觉点先说清：**斜杠命令与 skill 是同一套东西的两个入口**。`loadedFrom: 'skills'` 的命令和 `/xxx` 打出来的那条，在类型上是同一个 `Command`，只是来源不同。

## Three Execution Forms

命令的类型是三个分支的并集，`src/types/command.ts`：

```typescript
export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand)
```

| 形态 | 实现 | 干什么 | 典型 |
| :--- | :--- | :--- | :--- |
| `prompt` | `getPromptForCommand(args, ctx)` 返回 `ContentBlockParam[]` | 把命令「展开」成注入对话的内容，模型接着干活 | `/review`、skill 型命令 |
| `local` | `load()` 懒加载 `{ call }` | 纯本地副作用，不产生对话内容 | `/clear`、`/compact` |
| `local-jsx` | `load()` 懒加载 `{ call }`，签名带 `onDone` | 渲染一块 Ink UI，用户可以交互 | `/config`、`/doctor`、`/plugin` |

`local` 与 `local-jsx` 都刻意做成 `load: () => Promise<...>`——**懒加载**。头注释写的是「defers loading heavy dependencies until the command is invoked」，这对一个把 Playwright、云 SDK、签名库都打进同一二进制的项目是必须的。

## The Base Fields

`CommandBase` 里有几个字段决定「这条命令什么时候可见、怎么被调用」：

```typescript
export type CommandBase = {
  availability?: CommandAvailability[]
  description: string
  isEnabled?: () => boolean
  isHidden?: boolean
  name: string
  aliases?: string[]
  isMcp?: boolean
  argumentHint?: string
  whenToUse?: string
  disableModelInvocation?: boolean
  userInvocable?: boolean
  loadedFrom?: 'commands_DEPRECATED' | 'skills' | 'plugin' | 'managed' | 'bundled' | 'mcp'
  kind?: 'workflow'
  immediate?: boolean
  isSensitive?: boolean
  userFacingName?: () => string
}
```

三个容易混淆的字段，源码自己给了划分：

- **`availability`** 管「谁配用」：`claude-ai`（订阅用户）或 `console`（直连 API Key）。静态身份判定。
- **`isEnabled()`** 管「现在开没开」：GrowthBook 门控、平台、环境变量。
- **`isHidden`** 管「露不露脸」：不显示在补全与帮助里，但**打得出来**。

`disableModelInvocation` / `userInvocable` 是另一个方向的两面：前者禁止模型主动调用这条命令，后者决定用户能不能敲 `/name`。有些 skill 只给模型用，靠的就是这两个字段。

## How The Registry Is Built

`getCommands(cwd)` 是唯一入口，底下先按来源合并，顺序是**从窄到宽**（后者越像「内置」）：

```typescript
  return [
    ...bundledSkills,
    ...builtinPluginSkills,
    ...skillDirCommands,
    ...workflowCommands,
    ...pluginCommands,
    ...pluginSkills,
    ...COMMANDS(),
  ]
```

- `bundledSkills` / `builtinPluginSkills`：随包自带。
- `skillDirCommands`：用户与项目技能目录里扫出来的。
- `workflowCommands`：Dynamic Workflow 转成的命令（带 `kind: 'workflow'` 徽标）。
- `pluginCommands` / `pluginSkills`：插件提供的命令与技能。
- `COMMANDS()`：手写的内置命令表，`src/commands.ts` 791 行，逐个静态 import。

合并之后再**筛**，而且筛选每次调用都重跑：

```typescript
  const baseCommands = allCommands.filter(
    _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
  )
```

注释解释了为什么不在 memoize 里筛：「availability 与 isEnabled 每次都要新鲜算，这样 `/login` 改了登录态能立刻生效」——所以缓存的是**加载**（`loadAllCommands`，按 cwd memoize），不是**可见性**。

还有一层「动态技能」：模型在操作文件过程中临时发现的技能（`getDynamicSkills()`），会插在**插件技能之后、内置命令之前**，同名的不覆盖已有项。缓存的清理也因此有个坑，`clearCommandMemoizationCaches` 的注释专门写了：

```typescript
  // getSkillIndex in skillSearch/localSearch.ts is a separate memoization layer
  // built ON TOP of getSkillToolCommands/getCommands. Clearing only the inner
  // caches is a no-op for the outer — lodash memoize returns the cached result
  // without ever reaching the cleared inners. Must clear it explicitly.
```

也就是说：**清内层缓存对外层是无操作**，少清一层就会出现「列表没变」。

## Dispatch: Queue Or Fast Lane

键入 `/foo` 之后有两条路，分岔点在 `immediate`：

**常规路径**（`screens/REPL.tsx`）：按 name、alias、`getCommandName()` 三选一匹配，然后交给统一命令队列——它和普通消息走同一个队列，所以「模型正在跑时敲 `/compact`」会被排到当前轮之后。队列本身见 [REPL](/docs/CS/AI/LLM/Agent/Product/CcHaha/REPL.md)。

**快车道**（`utils/handlePromptSubmit.ts`）：标了 `immediate` 的 `local-jsx` 命令，在模型正忙时也能立刻执行：

```typescript
    const immediateCommand = commands.find(
      cmd =>
        cmd.immediate &&
        isCommandEnabled(cmd) &&
        (cmd.name === commandName ||
          cmd.aliases?.includes(commandName) ||
          getCommandName(cmd) === commandName),
    )

    if (
      immediateCommand &&
      immediateCommand.type === 'local-jsx' &&
      (queryGuard.isActive || isExternalLoading)
    ) {
```

这条快车道的存在理由是产品性的：模型在跑 20 分钟的构建时，用户还想看 `/config`、改主题、开 `/doctor`——这些不碰对话状态的操作不该被队列挡住。执行结果不走聊天气泡，而是走 notification（`priority: 'immediate'`）。

同一段代码还有一条边界：来自远程桥的消息 `skipSlashCommands` 被置真——**CCR 客户端发来的斜杠命令按纯文本处理**，不在本地展开。远程控制面见 [RemoteAccess](/docs/CS/AI/LLM/Agent/Product/CcHaha/RemoteAccess.md)。

<div style="text-align: center;">

![命令注册与调度](./img/cchaha-command-dispatch.svg)

</div>

<p style="text-align: center;">图 1. 一次 /foo 的旅程：左边是键入之后的四次分岔——查表、两条调度通道、三道筛、按形态分派；右上是注册表七层合并顺序与动态技能的插入位，右下是两个缓存与本图相关的易错点。</p>

## What A Command Returns

`local` 与 `local-jsx` 的结果是三种之一：

```typescript
export type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

`compact` 这一支说明 `/compact` 不是「发一句话让模型压缩」，而是**直接返回压缩结果对象**，由上层替换会话状态——与 [ContextCompaction](/docs/CS/AI/LLM/Agent/Product/CcHaha/ContextCompaction.md) 里那套阈值机制是同一条链的两端。

`local-jsx` 的 `onDone(result, options)` 还能控制三件事：`display`（`skip` / `system` / `user`）、`shouldQuery`（命令结束后是否把消息发给模型）、`metaMessages`（插进上下文但界面不显示的消息）。

## The Command Families

按职责粗分（括号里是 v0.9.6 的实现体量，非测试）：

| 族 | 代表 | 说明 |
| :--- | :--- | :--- |
| 会话与上下文 | `/clear`、`/compact`、`/resume`、`/rename`、`/context`、`/cost`、`/ctx_viz` | 管这一轮与这一场 |
| 配置与诊断 | `/config`、`/doctor`、`/statusline`、`/terminalSetup`（531 行）、`/keybindings`、`/release-notes`、`/break-cache` | 改本地状态，多数是 `local-jsx` |
| 模型与账号 | `/login`、`/logout`、`/install-github-app`、`/install-slack-app` | 与 [Models](/docs/CS/AI/LLM/Agent/Product/CcHaha/Models.md) 的四条 OAuth 链路对接 |
| 扩展面 | `/plugin`（`ManagePlugins.tsx` 2,215 行 + 另外四个 UI 文件）、`/mcp`、`/ide`（646 行）、`/skills` | 命令里体量最大的一族，本质是「用命令打开一个管理器」 |
| 代码协作 | `/review`、`/security-review`、`/commit`、`/commit-push-pr`、`/autofix-pr`、`/pr_comments`、`/init`、`/init-verifiers` | 把 Git / PR 流程收成一条命令 |
| 编排与团队 | `/team`、`/ultraplan`（471 行）、`/advisor`（109 行）、`/goal` | 与 [AgentTeams](/docs/CS/AI/LLM/Agent/Product/CcHaha/AgentTeams.md) 同源 |
| 数据与回顾 | `/insights`（**3,200 行，单文件最大**）、`/thinkback`（554 行）、`/backfill-sessions` | 用量与历史回看 |
| 形态切换 | `/desktop`、`/mobile`、`/bridge`（509 行）、`/brief`、`/btw` | 换入口或换交互形态 |

`/insights` 一个文件 3,200 行，比很多子系统的服务端还长——它是「把一段时间的会话读出来做统计与叙事」的完整管线，而不是一个开关。

## Command vs Skill

两者的字段高度重叠（`whenToUse`、`version`、`disableModelInvocation`、`paths`、`effort`、`context`），因为**命令是 skill 的另一种调用面**：

- `loadedFrom: 'skills'` 的命令，其 `getPromptForCommand` 就是 skill 的提示词展开。
- `context: 'inline' | 'fork'` 决定展开在当前对话，还是**丢给子 agent 跑**（fork 时有独立上下文与 token 预算，`agent` 字段指定用哪种 agent 类型）。
- `paths` 让 skill 只在模型碰到匹配文件后才可见——这是「按需浮现」而不是「常驻提示词」。

区分口径：**用户在对话里敲的是命令，模型自己选的是工具**。命令走注册表与队列，工具走 [Tools](/docs/CS/AI/LLM/Agent/Product/CcHaha/Tools.md) 的契约与权限链；skill 同时提供两个面，所以两边都能看到它。

## Not Verified

- 214 个文件里包含各命令目录下的 Ink UI 组件，**不等于 214 条命令**；本文没有给出准确的命令条数（`COMMANDS()` 表未逐条清点）。
- 哪些命令是 cc-haha 自有、哪些是 Claude Code 同源，只按命令名与用途做了初步分组，**未与上游逐条比对**；`/insights`、`/ultraplan`、`/advisor`、`/thinkback` 这类怀疑是自有项，未在 release notes 里逐版确认。
- `meetsAvailabilityRequirement` 里 `claude-ai` / `console` 之外的判定分支只看到一个 `isFirstPartyAnthropicBaseUrl()` 的补充条件，完整规则未读完。
- `isSensitive` 参数的脱敏发生在哪一层（提交前改写还是写 transcript 时）未追。
- `immediate` 命令在「模型忙」与「空闲」两条路径下的结果展示差异，只核了忙时的 notification 分支。

## Links

- [CcHaha 主枢纽](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)
- [REPL](/docs/CS/AI/LLM/Agent/Product/CcHaha/REPL.md)
- [Tools](/docs/CS/AI/LLM/Agent/Product/CcHaha/Tools.md)
- [MCP_Skills](/docs/CS/AI/LLM/Agent/Product/CcHaha/MCP_Skills.md)
- [ClaudeCode/Extensions](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Extensions.md)

## References

- [src/types/command.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/types/command.ts)
- [src/commands.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/commands.ts)
- [src/utils/handlePromptSubmit.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/utils/handlePromptSubmit.ts)
- [src/screens/REPL.tsx（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/screens/REPL.tsx)
- [src/commands/insights.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/commands/insights.ts)
