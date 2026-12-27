> 版本基线：v2026.12.20（commit `23b5b23`）。本页事实取自本地源码 `E:/Projects/openclaw-2026.12.20`，路径相对仓库根。

## Introduction

这一页是 OpenClaw 的「外部形态」：用户从哪些入口进来（CLI 命令层 / TUI / 原生 app / Control UI / OpenAI 兼容 API）。入口全部连到 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) 的 18789 单端口；部署与托管（容器 / 平台 / Daemon；Fleet 已移除）在 [Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md)；其余没展开成独立页的子系统收在末尾的对照表里，作为 [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) 枢纽的补充索引。

<div style="text-align: center;">

![](./img/openclaw-clients.svg)

</div>

<p style="text-align: center;">图 1. Clients 全景：左侧是命令层的两目录三角色与两条进入路径（routed 快车道 / Commander action，共用同一 handler），中间是 TUI 的传输无关后端三实现，右侧是向导的「一份实现两个调用者」与敏感输入掩码，底部是入口矩阵与它各自连 Gateway 的方式。</p>

## Command Implementation Layer

命令层要先分清**三个目录三种角色**：`src/cli/program/` 是 Commander dispatcher（`register.*.ts` 声明 `.command()/.option()/.action()`），`src/commands/` 是**命令实现主体**（纯函数式 handler `(opts, runtime, deps?)`，**不 self-register**，没有 `registerXxxCommand` 这种东西），`src/tui/` 与 `src/wizard/` 则是客户端与向导。

关键设计是**两条进入路径共用同一实现**：Path A 的 `findRoutedCommand` 是热路径 fast lane，遍历 `cliCommandCatalog`，对带 route id 的 entry 直接到 `routedCommandDefinitions` 里按该 id 取出定义并传入 argv；Path B 是 Commander `.action()`。两条都 lazy-import **同一个** `src/commands/*` handler——**routed ≠ 独立实现**，只是预先解析 argv 的快车道。懒加载统一用 `createLazyRuntimeModule` 保启动时间。

`agent` 命令是最能体现「同一入口、两条执行形态」的例子。真正的 dispatcher 是 `agentCliCommand`（`src/commands/agent-via-gateway.ts`）：

- **`--local`**：先 `acquireEmbeddedAgentStateLock`（若 Gateway 已持有 state dir 则直接拒），再懒加载 agent、启动一次性 OTel diagnostics 与本地 audit writer，**同进程跑完整个 agent**。
- **默认走 Gateway**：`agentViaGatewayCommandWithTransientRetries` 的**退避阶梯是 `[1s, 2s, 5s, 10s, 15s]`**，然后 `callGateway({ method: "agent", …, idempotencyKey })` 配 spinner；**SIGINT / SIGTERM 桥通过 `chat.abort` 中止已被 accepted 的 Gateway run**；而 **transport loss 故意不 auto-retry**，提示用户自行检查双执行——这正是「等待不授予权限」那条原则在 CLI 侧的体现。
- 输入加固：`--message-file` 有 4 MiB 上限且走 fd-based symlink-safe 读取。

还有一处值得记的复用关系：`src/commands/models/` **既是 CLI handler，又是 claws 与 doctor 复用的校验库**——`inspectModelReference` 导出 `known | unknown-model | uncatalogued-provider | unknown-provider` 四态，`claws/application-plan.ts` 与 `flows/doctor-core-checks.ts` 都 import 它。

### First, Lay Out the Weights

| 目录 | 非测试文件 | 体积 | 角色 |
| :--- | :--- | :--- | :--- |
| `src/cli/` | 595 | 4.5 MB | 参数解析、输出模式、各子域 CLI 实现 |
| `src/commands/` | 752 | 5.9 MB | 命令实现主体（纯函数 handler） |
| `src/cli/program/` | 39 | — | Commander 声明层（`register.*.ts`） |
| `src/tui/` | 80 | 530 KB | 手写终端 UI |

单文件最大的几个也说明了重心：`exec-approvals-cli.ts` 48 KB、`run-main.ts` 46 KB、`mcp-cli.ts` 36 KB、`plugins-cli.runtime.ts` 32 KB。**入口 `run-main.ts` 就有 46 KB**——它不只是「解析参数然后转发」，还背着启动追踪、裸启动决策与退出码收口。

### Three Cross-Cutting Mechanisms

**其一，启动被切成可计时的阶段。** `run-main.ts` 里所有重活都过 `startupTrace.measure(<阶段名>, ...)`，阶段名是稳定的（`gateway-run-imports`、`gateway-run-parse`），所以「CLI 启动慢」可以直接定位到某一段 import。与之配套的是 banner 策略：

```ts
const startupPolicy = resolveCliStartupPolicyForArgv({
  argv,
  commandPath,
  jsonOutputMode: hasJsonOutputFlag(argv),
});
if (!startupPolicy.hideBanner) {
  emitCliBanner(VERSION, { argv });
}
```

`--json` 会同时改两件事：**不出 banner**、输出结构化——因为机器消费者不该在 stdout 里看到 ASCII 图。

**其二，退出码只有一处收口。** Commander 的默认行为是直接 `process.exit()`，这里关掉了它：

```ts
program.exitOverride((err) => {
  process.exitCode = typeof err.exitCode === "number" ? err.exitCode : 1;
  throw err;
});
// 外层解析处
} catch (error) {
  if (!isCommanderParseExit(error)) {
    throw error;
  }
  reportLauncherUsageError(error.exitCode);
  process.exitCode = error.exitCode;
}
```

`exitOverride` 把「退出」变成「抛错」，于是**退出码必须来自 error 对象**，任何 handler 都能自己带 `exitCode`；解析期的用法错误另走 `reportLauncherUsageError()` 打用法提示。一个细节：`--help` / `--version` 也走这条路，所以代码里专门判了 `isHelpOrVersionInvocation && error.exitCode === 0`——**帮助不是失败**。

**其三，机器可读输出按子域各写一份判定，不做统一开关。** `program/subcli-descriptors.ts` 顶部一口气 import 了八个 `output-mode` 模块（`cron-cli`、`devices`、`gateway-cli`、`models`、`nodes-cli`、`proxy`、`skills`、`system`），再加一个通用的 `hasMachineOutputOption(argv)`。这不是偷懒，而是因为各子域接受的形式不同：`models` 有 `--plain` 与 `--status --json` 两种（`isModelsPlainMachineOutput` / `isModelsStatusJsonOutput`），`cron` 只认自己的 flag。

同一文件里还有一个**只在源码检出**才生效的门：`isPrivateQaCliEnabled()` 为真、且包根同时存在 `.git` 或 `pnpm-workspace.yaml` 与 `dist/plugin-sdk/qa-lab.js` 时，才动态加载私有 QA 子 CLI；否则抛 `Private QA CLI is only available from an OpenClaw source checkout.`——**把内部工具锁在开发环境**，发布产物里既没有入口也没有代码。

## TUI

TUI 是**手写组件式**终端 UI，框架是 `@earendil-works/pi-tui`——**不是 Ink/React，也不是 blessed**。组件类包括 `ChatLog extends Container`、assistant-message、tool-execution、question-prompt、filterable-select-list、custom-editor、hyperlink-markdown、osc8-hyperlinks（终端超链接）。

`TuiBackend` 契约是「传输无关的后端契约」，三个实现各自对应一种形态：

- **injected**：测试与 system-agent 用；
- **EmbeddedTuiBackend**：local 模式，启动整个 TUI 生命周期之前先拿 canonical state lock，若 Gateway 已运行则拒——这就是 VISION.md 里「个人安装独占」的**每台机器、无 daemon 形态**；
- **GatewayChatClient**：WebSocket + 设备身份 + edge auth + 协议版本协商，与原生 app 共用 `chat.send` / `sessions.subscribe` 广播面，对应**共享 Gateway 形态**。

`openclaw tui` 别名 `terminal` / `chat`，`--local` 与 `--url/--token` 互斥。重连由 `resolveGatewayDisconnectState` 分类，`tui-last-session.ts` 记忆上一次会话。

## Setup Wizard

`src/wizard/` 用 `@clack/prompts` 做终端实现，但**同一份 wizard 同时服务两个调用者**：CLI `openclaw onboard` / `setup --wizard`，以及 **Gateway 的 `wizard` server method**（Control UI 与远端 UI 驱动的就是它）。这避免了「终端一套向导、Web 一套向导」的双实现漂移。

`WizardPrompter` 抽象出 `select / multiselect / text / confirm / note / outro`，**敏感输入 masked**，让 secret 永不进 scrollback；导航支持 back/forward。步骤顺序是：风险确认与 telemetry 同意 → config snapshot / merge-base 保留已有 roster → 可选 migration import → model auth → gateway config → memory import → search setup → 官方插件安装 → app 推荐 → 推理验证 → finalize（可直接拉起 TUI）。

其中 `plugin-capability-consent.ts` 是插件 capability consent 的**唯一 UI 契约**：把 `WizardPrompter` 适配成 `PluginCapabilityConsentHandler`，渲染成 note 后要求**显式 confirm（默认 false）**，拒绝即 `prompter.cancel` 结束 setup，接受才返回 `{ reviewToken }`；消费者横跨终端 wizard、Gateway-backed setup 与普通 commands。

顺带澄清一个命名陷阱：`src/interactive/` **不是终端相关的**——它是跨渠道**交互消息 payload 归一**（buttons / question presentations / approval ids / model-picker actions），消费者是 outbound 与渠道 presentation 代码，也就是 IM 里那些按钮的 schema 层。

## Clients and Interfaces

- **原生 app**：Swift 为主（macOS / iOS / Android 等），经 `GatewayChannelActor` 连 Gateway；端点解析支持 local / remote（ssh tunnel / direct）与 Tailscale 发现。
- **Control UI**：与 Gateway 同端口挂载，**活状态不走 HTTP 轮询，走同端口 WS RPC**。
- **OpenAI 兼容 API**：`/v1/models`、`/v1/chat/completions`、`/v1/responses`、`/v1/embeddings`——**默认关闭**；开启后 OpenClaw 作为 provider 服务端被调用，请求经进程内 run 与 WS chat 路共享同一执行器（不是另立 executor），SSE 推增量。
- **其他入口**：watchOS 走有界 HTTPS 轮询（不能用通用 WS）；MCP loopback 是独立的 ephemeral 127.0.0.1 listener。

## Peripheral Subsystems

| 子系统 | 一句话 |
| :--- | :--- |
| Cron | command（纯 exec，不启动 agent）与 agent（真触发一次 run）两类 payload；执行权绑定 admitted run + 一次性消息动作权。完整机制（含任务账本判活）见 [Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md) |
| Boards / Canvas | widget 落 per-agent SQLite，pinned widget 需显式 grant；`show_widget` 工具是内容生产端。canvas 文档服务走**主端口 18789**（node-capability auth 门后），18790 sandbox 只服务 `/mcp-app-sandbox` |
| Flows | **不是业务工作流**，是安装与诊断的流程编排（channel onboarding + doctor 健康自检） |
| meeting-bot / talk | 会议机器人（agent / bidi / transcribe 三模式，CDP 驱动真实浏览器入会）与语音交互（唤醒名 ≤2 词、语音 turn 有界上下文 32）；语音是 Channels 之外的另一 I/O 模态，见 [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md) |
| Routing | 纯函数入站路由（无 I/O）：九档 binding 优先级 + `matchedBy` 溯源；读顶层 `cfg.bindings` |
| Model catalog / plugin-state | 模型清单 = manifest + remote overlay（merge-key 冲突整条丢弃）；插件数据落 `plugin_state_entries` + `plugin_blob_entries` 两表（专用 worker 同步事务，journal 是表上 append 约定非独立表，`core:` 前缀保留是 core/plugin 边界） |
| session-cards / projects | 进度卡落 per-agent `session_progress_cards`，项目注册表落共享 state `projects` 表 |
| pairing | 两套不相关的配对：渠道 DM 配对（8 位码、1h TTL、每 account 上限 3）与设备配对（join code burn-once + 10min bootstrap token + setup payload 带 TLS 指纹）；细节见 [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) |

## Deployment and Daemon

部署与托管形态（原生 / 容器 / Daemon）已独立成页：[Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md)。那页与这一页是「用户从哪进来 / Gateway 被谁托管」的分工。**Fleet 在 v2026.12.20 已移除**：`src/fleet/` 目录不存在，只剩 `fleet_cells` 一张 schema 兼容保留表，无代码再往里写。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核，没有发现需要推翻的断言；补的是**源码锚点与缺口**：

| 项 | 处理 |
| :--- | :--- |
| 全页无代码块 | 补三处：启动策略与 banner、`exitOverride` + `isCommanderParseExit` 的退出码收口、八份 `output-mode` 与私有 QA 门 |
| 缺分量口径 | 新增 `src/cli` 595 / 4.5 MB、`src/commands` 752 / 5.9 MB、`src/cli/program` 39 文件、`src/tui` 80 / 530 KB |
| 缺文件级证据 | 补 `agent-via-gateway.ts` 的退避阶梯 `[1s, 2s, 5s, 10s, 15s]`、`--message-file` 的 4 MiB 上限出处 `register.agent-turn.ts` |

一处需要读者留意的措辞调整：原文「两条进入路径共用同一实现」保持不变，但要补一句边界——**共用的是 `src/commands/*` 的 handler，不是 Commander 的声明**；routed 快车道根本不建 Commander 对象，所以它拿不到 `.option()` 的默认值与校验，argv 解析是它自己做的。

## 读这一册要记住的三件事

1. **三个目录三种角色。** `cli/program/` 只声明、`commands/` 只实现、`tui/` 与 `wizard/` 是客户端；handler 不自我注册，注册表在声明层。
2. **退出码只有一处收口。** `exitOverride` 把退出变成抛错，退出码来自 error 对象；用法错误另走 `reportLauncherUsageError()`，`--help` / `--version` 的 0 是被显式区分的。
3. **机器可读输出不是全局开关。** 八个子域各有一份 `output-mode` 判定，`--json` 同时抑制 banner；写脚本时要按子域查它认哪个 flag。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md) / [Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) / [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md)
- [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) / [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [TypeScript](/docs/CS/TypeScript/TypeScript.md) / [Nodejs](/docs/CS/front-end/Nodejs.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/cli/run-main.ts` | 入口：`startupTrace.measure`、`resolveCliStartupPolicyForArgv`、`program.exitOverride`、`isCommanderParseExit`、`reportLauncherUsageError` |
| `src/cli/program/subcli-descriptors.ts` | 八份 `output-mode` import、`hasMachineOutputOption`、`isPrivateQaCliEnabled` 的源码检出三重门 |
| `src/cli/program/register.agent-turn.ts` | `--message-file <path>` 的 4 MiB 上限写在 option 描述里 |
| `src/commands/agent-via-gateway.ts` | `GATEWAY_TRANSIENT_CONNECT_RETRY_DELAYS_MS = [1_000, 2_000, 5_000, 10_000, 15_000]`、`--message` 与 `--message-file` 互斥校验 |
| `src/commands/models/` | `inspectModelReference` 四态，被 `claws/application-plan.ts`、`flows/doctor-core-checks.ts` 复用 |
| `src/tui/` | `TuiBackend` 三实现（injected / `EmbeddedTuiBackend` / `GatewayChatClient`），框架 `@earendil-works/pi-tui` |
| `src/wizard/` | `WizardPrompter` 抽象与 `plugin-capability-consent.ts` 的唯一 UI 契约 |
| `src/cli/program/register.*.ts` | Commander 声明层，共 39 文件，最大 `register.message.ts` / `register.status-health-sessions.ts` |

## References

- [Commander.js（`program.exitOverride` 与 `isCommanderParseExit` 的上游语义）](https://github.com/tj/commander.js)
- [Node.js CLI 选项（`--max-old-space-size`、`NODE_OPTIONS` 的合法面）](https://nodejs.org/api/cli.html)
- [Node.js `process.argv`（子命令解析的原始输入）](https://nodejs.org/api/process.html#processargv)
- [OpenClaw 官方文档：CLI 与 TUI 形态](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/cli)
