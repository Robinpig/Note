## Introduction

Permission System 是 Claude Code 的安全闸门——每次工具调用都会被拦截、判定、然后执行或拒绝。系统分三层：权限模式（PermissionMode）控制默认行为，权限规则（PermissionRule）做精细粒度匹配，交互式审批（PermissionRequest）处理不确定场景。Agent Swarm 和 Bridge 各有自己的权限传递链，但都归一到同一个 `canUseTool()` 拦截器。

## 六层权限模式

源码定义在 `types/permissions.ts`，分外部可见和内部扩展两组：

**外部可见 6 种**（`ExternalPermissionMode`）：

| 模式 | 语义 | 说明 |
| :--- | :--- | :--- |
| `auto` | 分类器自动判定放行/拦截，拦截仍弹 prompt | **v2.1.283+ 交互式 CLI 默认起始模式**（之前 feature-gated，现在产品级默认） |
| `default` | 每个工具调用都弹 prompt | 用户逐次审批 |
| `plan` | 只读工具放行，写操作全拦 | Plan 模式，模型可以探索但不能修改 |
| `acceptEdits` | FileEdit / FileWrite 自动放行，其它仍拦 | "Accept edits"快捷模式 |
| `bypassPermissions` | 所有工具自动放行 | 高风险，适合受信任的自动化场景 |
| `dontAsk` | 所有工具自动拒绝 | 严格只读 |

**`auto` 模式**：后台 classifier（`permission classifier`）对每个 tool_use 返回 `{ behavior: 'allow' | 'deny' | 'ask' }`——大部分工具自动放行，只对识别为高风险的操作（`rm -rf /`、`chmod 777 /`、SSH 密钥等）弹 prompt。相比 `default` 的每次都问，auto 的体验接近 `bypassPermissions` 但安全线更高。源码里 auto 模式的判定链在 `canUseTool()` 最前——先跑 classifier 看结果，结果不确定时才走后续规则匹配。GrowthBook `tengu_antelope` 开关控制是否默认进入 auto 模式（rollout 期用）。

模式可在运行中切换，CLI 用 `--permission-mode` 指定，UI 用 `PermissionDialog` 切换。Plan 模式退出后会恢复进入前的模式（`prePlanMode` 字段存在 `ToolPermissionContext` 里）。

## ToolPermissionContext：运行时权限状态

`ToolUseContext` 里挂着一个 `ToolPermissionContext` 对象，字段包括：

- `mode`：当前模式
- `alwaysAllowRules / alwaysDenyRules / alwaysAskRules`：规则集，每类都是 `{ [source]: PermissionRule[] }`
- `additionalWorkingDirectories`：额外允许操作的目录（相对路径）
- `isBypassPermissionsModeAvailable`：当前会话是否允许进入 bypass 模式（MDM 策略可能禁用）
- `prePlanMode`：进入 plan 模式前的模式值，用于退出时恢复

规则有 8 种来源（`PermissionRuleSource`）：`userSettings` / `projectSettings` / `localSettings` / `flagSettings` / `policySettings` / `cliArg` / `command` / `session`。判定时按规则集分组（alwaysAllow / alwaysDeny / alwaysAsk），组内规则全部匹配到才算命中。

## canUseTool 拦截链

每次工具调用前 Engine 调 `canUseTool(tool, input, ctx, assistantMsg, toolUseID)`，返回 `PermissionResult = { behavior, justification, skipPermissionDialog, ... }`。

内部判定顺序：

```text
  1. 规则匹配
     ├── alwaysAllowRules 命中 → allow
     ├── alwaysDenyRules 命中 → deny（justify: "policy match"）
     └── 其它规则 → 继续

  2. classifier + hooks
     ├── classifier 自动判定（auto 模式）
     ├── session hooks（pre_tool_use）
     └── policy limits（组织策略）

  3. mode 判定
     ├── bypassPermissions / dontAsk / acceptEdits（部分放行） → 按 mode
     └── default / plan → 继续

  4. 交互式审批（UI prompt，阻塞直到用户选）
     ├── PermissionDialog（通用）
     └── 工具定制 PermissionRequest（BashPermissionRequest、FileEditPermissionRequest、SkillPermissionRequest 等）
```

特殊短路：`bypassPermissionsKillswitch`（紧急关闭 bypass 的 kill switch，存在 MDM 策略层）、`denialTracking`（连续 N 次拒绝后自动降级到 prompting，给分类器更多学习样本）。

## Agent Swarm 权限传递

子 agent 的权限不独立——leader 桥接自己的权限上下文：

- `leaderPermissionBridge.ts` 在 Team spawn 时把 leader 的 PermissionRule 集同步给每个 worker
- worker 调用 `canUseTool` 时实际走的是 leader 的判定链（通过 mailbox 发 `permission_request` → leader 回复 `permission_response`）
- worker 自己的 `ToolPermissionContext.mode` 仍有值，但规则集从 leader 同步过来
- coordinator worker 有额外的 `awaitAutomatedChecksBeforeDialog` 标志——拦截时先等 classifier 和 hooks 跑完再弹 UI，避免 coordinator 主循环被 worker 的 prompt 阻塞

## Bridge 权限回调

Bridge 模式下（IDE 集成），权限请求走 IDE 返回通道：

- `bridgePermissionCallbacks.ts` 定义 `onPermissionRequest(tool, input, resolve, reject)` 回调
- IDE 扩展收到回调后弹出审批 UI，用户决定后调 `resolve(decision)`
- `PermissionDialog` 在 Bridge 模式下变成等待 `permission_response` 消息的阻塞点，而不是在 CLI 内渲染 prompt

## 与 hooks 的交互

权限检查是 hooks 系统的**后置拦截**（`post_tool_use` 之前）——session hooks 的 `pre_tool_use` 可以在权限判定前就介入（比如记录审计日志、拦截特定命令），权限检查再做第二层。两者都失败 → deny 优先。

## 权限规则持久化

规则存三层：用户级（`~/.claude/settings.json`）、项目级（`./.claude/settings.json`）、本地级（`./.claude/settings.local.json`）。MDM 下发的策略（`policySettings`）优先级最高，CLI 参数（`cliArg`）次之，用户手动规则最低。判定冲突时按"deny 优先于 allow"处理。

## Links

- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)
- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Bridge](/docs/CS/Framework/ClaudeCodeSnapshot/Bridge.md)

## References

- [OWASP Top 10 for LLM Apps](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Anthropic Claude Code Security](https://docs.anthropic.com/en/docs/claude-code/security)
