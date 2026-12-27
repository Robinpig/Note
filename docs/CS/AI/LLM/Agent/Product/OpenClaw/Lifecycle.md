## Introduction

[Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) 讲「怎么起来、怎么说话」，这一页讲**活着的时候怎么变**：配置改了怎么生效、连接上来的 node 与 session 归谁管、历史折叠之前怎么留一手。

三条线共享同一条工程原则：**变更先规划、后执行；执行前重校验，且不无限等待**。把这条原则记住，下面所有看起来零碎的阈值（300 ms、500 ms、30 s、9 个计数器）就都能串起来。

<div style="text-align: center;">

![](./img/openclaw-lifecycle.svg)

</div>

<p style="text-align: center;">图 1. Lifecycle 全景：左侧是一次重载从发现到执行的判定链，中间是活动量闸门与重启账本，右侧是三张运行期面孔，底部是压缩检查点为什么必须在折叠之前生成。</p>

## Config Reload

### Two Modes, Nine Actions

最容易混淆的一组概念先分清：

- **模式**（`gateway.reload.mode`）：类型上是 `GatewayReloadMode = "off" | "restart" | "hot" | "hybrid"`，但 **schema 只接受 `off` 与 `hybrid`**（`zod-schema.gateway.ts`）。`restart` / `hot` 是历史值，留着给 doctor 归一与配置迁移识别，现基线不再产生。
- **动作**：一条 diff 命中 policy 后产出的副作用，落在 `GatewayReloadPlan` 上，字段就是动作清单——`restartGateway`、`reloadHooks`、`reloadInternalHooks`、`refreshHooksPolicy`、`restartGmailWatcher`、`restartCron`、`reloadPlugins`、`disposeMcpRuntimes`、`reconcileTailscaleSandbox`，外加 `restartChannels` / `restartServices` / `restartChannelAccounts` 几个集合。

`resolveGatewayReloadSettings` 的实际逻辑短到可以背下来：

- `mode = cfg.gateway?.reload?.mode === "off" ? "off" : "hybrid"`；
- `debounceMs` 默认 **300 ms**。

所以「模式」只回答一个问题：**要不要响应实时编辑**。响应之后是热换还是重启，由 policy 表一处一处决定。

### Two Discovery Paths

- **文件侧**：目录/文件 watcher（`src/infra/directory-watch-host.ts` 起的工作线程体系）监测配置文件变化；
- **进程内 fast path**：经 Gateway RPC 写入的配置变更不等文件系统事件，自己写自己知道，立即进入重载流程。

两条路并存的原因很实际：fs 事件在容器、网络盘、大小写不敏感文件系统上都有可观测的延迟与丢失；而 Gateway 自己经手的写入完全没必要绕一圈。代价是**同一次变更可能被感知两次**，所以 debounce 与 plan 幂等（`isNoopGatewayReloadPlan`）必须存在。

### Classification: Dotted Paths Through a Policy Table

`config-diff` 把新旧配置递归拆成 dotted path，再按**前缀匹配**命中 policy（`config-reload-plan.ts`，23 KB）。规则分两段：`CORE_RELOAD_POLICIES` 在前（更具体），`DEFAULT_RELOAD_POLICIES` 在后（兜底）。抽几条代表性的：

| 前缀 | kind | 附带动作 |
| :--- | :--- | :--- |
| `gateway.remote`、`gateway.reload` | `none` | — 改重载自己的设置不需要重载 |
| `auth.*`（凭证路径）、`env.shellEnv`、`mcp.apps`、`secrets.egressProxy`、`gateway.portals` | `restart` | 凭证与沙箱边界变了，热换没有意义 |
| `tools.gatewayPolicy` | `restart` | 策略面变了要重建 |
| `env`、`env.vars.*` | `hot` | 环境变量可直接替换 |
| `gateway.http.endpoints`、`gateway.http.securityHeaders.*` | `hot` | 端点开关可原地生效 |
| `agents.defaults`、`models`、`cloudWorkers` | `hot` | 默认值与目录可热换 |
| `agents.entries` | `hot` | `refreshHooksPolicy` + `reloadInternalHooks` |
| `agents.entries.*.decisionModel`、`agents.defaults.decisionModel` | `hot` | 再加 `reloadPlugins` |
| `plugins.load`、`plugins.installs` | `hot` | `reloadPlugins` |
| `transcripts`、`cloudWorkers.profiles`、`talk.*.provider` | `hot` | `reloadPlugins` |
| `mcp`、`gateway.publicOrigin` | `hot` | `disposeMcpRuntimes` |
| `hooks.gmail` | `hot` | `restartGmailWatcher` + `reloadHooks` |
| `hooks.internal`、`agents.defaults.workspace` | `hot` | `reloadInternalHooks` |
| `cron` | `hot` | `restartCron` |
| `plugins`、`channels` | `hot` | `reloadPlugins`（channels 还带 `replaceChannelPlugins`）|
| `gateway`、`discovery`、`database` | `restart` | 监听面/发现/库引擎变了只能重启 |
| `meta`、`identity`、`wizard`、`logging`、`bindings`、`ui` 等 | `none` | 只记录，不改变运行时 |

几个设计判断值得注意：

- **`hooks.gmail` 有两个动作**，因为 Gmail 是「后台 watcher + 钩子」的组合，重启 watcher 不会自动重读钩子定义；
- **`channels` 走 `replaceChannelPlugins`**，说明渠道插件的替换是整组替换而非增量 patch——渠道插件持有路由与账户绑定，半新半旧会打架；
- **`mcp` 变更要 dispose 运行时**，因为 MCP 是长连接会话，配置变了旧连接就是脏的。

### Merge: Restart Absorbs Hot

多个 key 同时改时，plan 是按「最重者胜」合并的：任一 key 要 restart，整个 plan 就 restart；hot 不会把 restart 降级。这不是保守，而是顺序问题——如果先热换一部分再重启，重启后那部分又会按新配置重建一遍，等于白折腾还可能留下中间态。

`isNoopGatewayReloadPlan` 存在的意义是过滤「看起来改了、实际什么也不用做」的情况（只动 `none` 类前缀），避免为了改一行 `logging.level` 去重启整个进程。

### Gating on Activity, Not on a Clock

热重载最怕打断正在跑的活。OpenClaw 的做法是数活跃量（`server-reload-active-work.ts`）：

| 计数器 | 含义 |
| :--- | :--- |
| `queueSize` | 排队中的操作 |
| `pendingReplies` | 已收请求未回复 |
| `rootRequests` | Gateway 入站请求 |
| `embeddedRuns` | 嵌入式 run |
| `agentRuns` | 已准入 agent run |
| `acpRuns` | ACP turn |
| `mediaRuns` | 媒体生成 |
| `cronRuns` | 定时任务执行 |
| `backgroundExecSessions` | 后台 shell 会话 |

九个计数器任一非零，就认为「还有活」，重载先等一轮：轮询间隔 `500 ms`，超过 `30 s` 打告警，之后**仍然执行**。

这条最后半句是整套机制的核心取舍：**不无限等待活跃工作**。因为等待没有上界——一个卡住的 run 可以让新配置永远上不了线，那比「中断几个 run」糟糕得多。想等更久可以调 deferral 预算（`restart-budget`），但默认值就是「30 秒后我说了算」。

### Restart Sentinels

需要重启时，先往 state DB 写一条重启意图（`gateway_restart_sentinel` 表，CAS 写入），再让进程退出。进程回来后第一件事是读这条记录，判断「上次那次重启是不是正常完成」。

CAS 而非裸写的理由是并发：可能有两个重载同时判定需要重启（例如配置连续两次变更），必须有一个明确的赢家，否则「我重启是为了哪次变更」就说不清。

### Layering of the Reload Code

`server-reload-*.ts` 是一组按「变化强度」切开的实现：

| 文件 | 体量 | 负责 |
| :--- | :--- | :--- |
| `server-reload-hot.ts` | 28 KB | 原地换装：服务、渠道、钩子、cron |
| `server-reload-managed.ts` | 18 KB | 受管配置的合并与落地 |
| `server-reload-managed-secrets.ts` | 21 KB | 密钥面重载 |
| `server-reload-restart.ts` | 10 KB | 重启路径与 sentinel 交互 |
| `server-plugin-reload.ts` | 31 KB | 插件代际替换（含 drain、quarantine、cleanup）|
| `server-reload-active-work.ts` | 6 KB | 上面那九个计数器与等待 |

插件重载单独成一组文件不是偶然：它要处理 **能力所有权变更**——某个插件持有 HTTP 路由或渠道账户时，替换代际意味着旧代际必须先 drain（停止接新活、把在途的做完），再交出新所有权。`server-plugin-reload-quarantine.ts` 是失败隔离：新代际加载失败时旧代际不能直接被丢，否则能力会短暂消失。

## Node Registry

**node-registry 是活连接 roster**：纯内存 Map，没有 node 表。可持久身份在设备配对表族里（`device_identities` / `device_auth_tokens` / `device_bootstrap_tokens`），需要时经投影回读。

这个设计把「谁在线」和「谁被信任过」分开：前者每秒都在变，不值得落盘；后者是安全事实，必须持久且可撤销。

两条细节值得记住：

- **declared caps 受 per-session ceiling 压制**。node 自报的能力不是最终能力——一次会话能用到多少，由会话侧的上限裁剪。否则一个 node 声称「我能跑任意 shell」，就会绕过会话策略。
- **node 可 host worker，但 node 注册 ≠ worker placement**。后者是 durable 表里的调度事实（见 [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) 的 worker placement）。把这两件事混起来会导致「node 掉线 → worker 记录被误删」。
- **invoke 结果精确匹配到最近签发的 invoke**（TTL + grace，terminal 即忘）。没有这条，一个迟到的旧 invoke 结果会被当成新 invoke 的应答——典型的串话 bug。

## Session Services

`session-sharing` 是 session-scoped 请求的**授权与可见性 owner**，方法集分两类：

- **agent-run-start 类**：`agent`、`chat.send`、`message.action`、`sessions.dispatch`、`talk.*`、`tools.invoke`、`wake` 等——这类调用会真正启动一次 run；
- **visibility-authorized 类**：只读或只观察。

一处**刻意保留的不便**：admin 旁路对 agent-run 授权与 progress-card 绑定**不给**。管理员可以看很多，但不能借 admin 身份替别人跑 run。这条限制在实现上表现为「admin 身份不等于 actor 身份」——授权判定要用调用者身份，而不是管理员权限。

`chat.abort` 的取消顺序（`auto-reply/reply/abort-operation.ts`，27 KB）按依赖从内到外：

1. 采集目标：session key、exec request 身份、subagent 控制范围；
2. 停 session controller（让它不再接新输入）；
3. `killAllControlledSubagentRuns` 级联终止受控子代理；
4. `retireSessionMcpRuntime` 回收本会话的 MCP 运行时（长连接）；
5. 收尾通知（stopped subagents notice）。

顺序不能反。先杀子代理再停 controller，controller 会在中间又拉起新的子代理；先回收 MCP 再杀子代理，子代理手里的工具会突然消失并抛错。

## Compaction Checkpoint

这是 `src/agents/sessions/compaction/checkpoint.ts`（36 KB）干的事，也是最容易被误解的一处：**它产出的是「折叠的输入」，不是折叠的产物**。

折叠（compaction）是有损的。一旦摘要漏掉「下一步该做什么」，后面整段 run 都会在错误前提上推进。所以 OpenClaw 在折叠**之前**先让模型写一份固定结构的简报：

```
Goal · Pending asks · In progress · Next · Done
Decisions · Constraints · Exact identifiers · Unverified
```

九段小节是硬编码的 `CHECKPOINT_SECTIONS`，其余四个预算常量也同住这个文件：

```ts
// src/agents/sessions/compaction/checkpoint.ts
export const CHECKPOINT_BUDGET_TOKENS = 6_000;
const CHECKPOINT_TOLERANCE = 1.5;
const QUOTE_MAX_TOKENS = 2_000;
const QUOTES_MAX_TOKENS = 16_000;
```

预算 6,000 token 与容忍度 1.5 的关系值得算一遍：`Math.floor(budgetTokens * CHECKPOINT_TOLERANCE)` 才是允许的实际上限——即约 9,000 token。之所以留一个 1.5 的宽松系数，是因为检查点是**提示词模板**而不是协议帧：小节数固定，但每节写多长由模型决定，卡死在 6,000 会让「Exact identifiers」这种必须抄全的小节被硬截断。宁可多给它一半，也不要截断标识符。

其中两段最值得解释：

- **`Exact identifiers`**：逼模型把路径、id、函数名原样抄下来。折叠最大的伤害就是「Renamed it to something plausible」，标识符一旦被改写，恢复就变成了猜。
- **`Unverified`**：把「我猜的」和「我看到的」分开。没有这一段，摘要会把推测写成事实，而后续 run 无法分辨。

检查点之后还有一道**恢复引导**（`RECOVERY_FOOTER`）：告诉模型「更早的消息与工具输出已归档在本会话，要取精确细节请用 `sessions_search`，再用 `sessions_history(includeTools: true)` 定位，不要猜」。

这段引导有两个克制之处：

- 只有 `sessions_search` 与 `sessions_history` **两个工具都在位**时才追加（`hasCheckpointRecoveryTools`）；
- **不许为了塞引导而挤掉检查点本身**（`withCheckpointRecovery` 里 `fits` 校验，注释写得很明确：never displace the checkpoint to fit it）。

也就是说：**检查点优先级高于恢复指引**。引导丢了只是不方便，检查点丢了就是上下文断裂。

## Corrections

| 旧页断言 | 现基线（v2026.12.20） |
| :--- | :--- |
| 「六个 live 计数器」 | **九个**：多出 `rootRequests`、`mediaRuns`、`cronRuns`（按 `createGatewayActiveWorkSnapshot().counts` 字段数） |
| 「chokidar awaitWriteFinish stability 200 ms，watcher 重建最多 3 次」 | 现基线文件监听走 `src/infra/directory-watch-host.ts` 工作线程体系，未再使用该 chokidar 选项；debounce 实际默认 **300 ms** |
| 「compaction checkpoints：caps 25/session、64 MiB leaf、128 MiB retained，identity-only 捕获」 | 未能复现这些常量；实际核查到的是检查点**提示词**结构：9 段、6,000 token 预算、容忍度 1.5、引文上限 2,000/16,000 |
| 「reload 前 blocker：poll 500 ms、30 s warn 后仍执行」 | 正确，且计数器是九个 |
| 「auth 凭据轮换是 restart 的热例外」 | 方向正确：`auth.*` 在 `CORE_RELOAD_POLICIES` 里是 `restart`，`canHotReloadGatewayAuthCredentials` 是另一条独立判定 |

## 读这一册要记住的三件事

1. **模式只两档（`off` / `hybrid`），动作有九种**。`restart` / `hot` 是历史值，只留给 doctor 与迁移识别；实际「热换还是重启」由 policy 表按 dotted path 逐条决定，且 restart 会吸收 hot。
2. **停等用活动量判断，不用时钟**。九个计数器（`queueSize` / `pendingReplies` / `rootRequests` / `embeddedRuns` / `agentRuns` / `acpRuns` / `mediaRuns` / `cronRuns` / `backgroundExecSessions`）任一非零就先等一轮，500 ms 轮询、30 s 告警后**仍然执行**——等待无上界是比中断更糟的故障。
3. **检查点产出的是「折叠的输入」**。九段硬结构 + 6,000 token 预算（容忍 1.5 倍）在折叠之前生成，`Exact identifiers` 与 `Unverified` 两段是防「摘要把猜测写成事实」的关键；恢复引导可以丢，检查点不能丢。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) / [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md)

## References

- [Kubernetes: Liveness, Readiness and Startup Probes（「先排空再替换」的对照设计）](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [SRE Book: Handling Overload（活动量闸门与有界等待）](https://sre.google/sre-book/handling-overload/)
- [SQLite: Transaction 与 CAS 语义（sentinel 的写入前提）](https://sqlite.org/lang_transaction.html)
- [SQLite STRICT Tables（`gateway_restart_sentinel` 所在 state 库的声明方式）](https://sqlite.org/stricttables.html)
- [chokidar 文档（旧页提到的 `awaitWriteFinish` 与现基线工作线程 watcher 的差别）](https://github.com/paulmillr/chokidar)
- [Anthropic: Effective context engineering for AI agents（折叠前写简报的动机）](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
