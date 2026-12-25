> 版本基线：v2026.12.20（commit `23b5b23`，2026-12-24 发布；`package.json` 的 `version` 为 `2026.12.20`）。事实以 GitHub `openclaw/openclaw` 该 tag 与本地 `E:/Projects/openclaw-2026.12.20` 源码为准（`--depth 1 --filter=blob:none --sparse`，展开 `src` / `packages` / `apps` / `crates` / `ui`）。**旧版沿革（仅留档，不再作为基线）**：本页此前没有版本行，正文口径散落在 v2026.3.22–v2026.9.x 之间——`crates/` 只写两件、`packages/` 按六件举例、存储只有 SQLite。v2026.12.20 的结构差异集中在「一个契约两个引擎」「Rust 多了 iroh 通道」「扩展从几十个到 190 个」三处，完整清单见文末「相对旧基线的七处迁移」。二十八个专题页现已按本基线逐页重写并各配手绘图，正文断言以各页标注的源码证据为准；本页只保证**结构、入口与分工**的准确性。

## Introduction

**OpenClaw** 是一个跑在你自己电脑上、在你自己聊天软件里出现的 AI 助手。README 的原话是「Your assistant, on your devices, in your chats」：一个 Gateway 把助手送进 Discord、iMessage、Slack、Teams、Telegram、WhatsApp 以及另外二十多个渠道，同时提供 macOS / iOS / Android / Windows / Linux 五个原生客户端。同一个 Gateway 既能当**个人 claw**（独占一台机器），也能当**多人共享的 multiplayer claw**（一个 session 里坐着多个人类，带着各自的信用与历史）——两者的差别只有配置。

三件事决定了它的形状：

- **数据与控制权留在自己硬件上**。状态、记忆、凭证都在本机；模型与 agent harness（Claude、Codex、本地模型）是可替换的插件，换 provider 不动其它任何东西。
- **精简 core + 插件化**。core 里每多一个 tool、一句 prompt、一个配置键，都会对**每一次**模型请求「按调用征税」，所以可选能力一律下沉到插件、skills、channels、apps。这条纪律解释了为什么仓库里 `src/` 只有七十多个目录，而 `extensions/` 有 190 个。
- **可信 Gateway、不可信执行、策略由代码执行**。官方把这句写进了 README 的架构论点：Gateway 是唯一被信任的进程，agent 跑出来的东西默认不可信，边界靠代码而不是靠文档约定。

治理形态也值得记一笔：项目由独立的 **OpenClaw Foundation**（501(c)(3)）托管，没有付费层、没有托管服务；每日更新检查默认开启，会把版本与平台信息报给基金会的更新服务（`update.checkOnStart: false` 可关）。这条与「本地优先」并不矛盾——它报的是版本，不是内容。

项目改过几次名：**Warelay → Clawdbot → Moltbot → OpenClaw**，`VISION.md` 自己记着这段沿革。痕迹还在仓库历史里：v2026.3–v2026.4 的 tag 上 `packages/clawdbot`、`packages/moltbot` 还是真实目录，到 v2026.12.20 已经全部收拢成 `openclaw` 一个包名；`src/compat/` 则留着兼容层。

架构一句话：**Gateway 驱动 + 本地优先 + 多 agent 路由**。入站消息按来源（渠道、账户、联系人、群组）路由到互相隔离的 agent 工作区，人设、记忆、文件、上下文彼此不通。

另有一条贯穿全栈的主线：**run authority / live authority**——执行前认领权限，每个副作用前再校验一次。它出现在渠道准入、worker placement、会话写路径、压缩、审批、出站投递里，形态各异而内核同一；[Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md?id=九道校验) 页把这条主线串成一条九道关卡的链，是理解全篇最省力的入口。

## Scale: What the Source Tree Actually Contains

先给账本，因为后面的取舍都建立在这组数字上（统计口径：v2026.12.20 工作树，不含测试文件时另行标注）。

| 事实 | 数值 | 出处 |
| :--- | :--- | :--- |
| `src/` 顶层目录 | 78 | `src/` |
| `src/` 非测试 TS/TSX | 18,124 个文件、3,194,724 行 | 递归统计 |
| `src/gateway/` | 3,179 个非测试文件（含测试 6,142 个） | `src/gateway/` |
| `extensions/` | 190 个扩展目录 | `git ls-tree -d extensions/` |
| `packages/` | 25 个共享包 | `packages/` |
| `crates/` | 4 个 Rust 包 | `crates/` |
| `apps/` | 8 个目录（含 `.i18n`、`shared`） | `apps/` |
| `ui/` | 8,468 个文件 | `ui/` |
| 数据库 schema 版本 | state 42、agent 48 | `package.json` 的 `openclaw.schemaVersions` |

结论很直接：**二十八个专题页不是「全部」，而是 78 个目录里的二十八个切面**。枢纽页的职责不是把它们拼成全景，而是说清哪些是主干、哪些是分支、哪些还没人写。

## Architecture Map

下图是 v2026.12.20 的总架构。读法：自上而下是主链路（入口 → Gateway 控制平面 → 路由 → 执行内核），执行层右侧是工具面，再往下是落地（执行位置与存储），最底部是横切层。

<div style="text-align: center;">

![](./img/openclaw-architecture.svg)

</div>

<p style="text-align: center;">图 1. OpenClaw v2026.12.20 总架构：五层一条链，横切只插点不阻断。</p>

三条读图提示：

- **Gateway 不是执行者**。它负责接入、路由、授权与广播；模型在它下游的 `packages/agent-core` 里跑，位置可以是本机进程内，也可以是远端 worker（后者带 placement 与 turn claim）。
- **工具调用是闭环**。执行层里那对左右箭头就是 `tool_use` 出去、`tool_result` 回来；上下文拼装与压缩挂在这条闭环上，所以压缩失败会直接表现为「工具结果进不来」。
- **两个引擎共享一个契约**。存储层不是在 Gateway 里写 SQL，而是所有写路径都经过同一套 schema 契约与准入，engine 只决定落到哪个数据库。

## Tech Stack and Monorepo Layout

pnpm workspace 组织，根包就是主运行时（构建到 `dist/`）：

| 层 | 形态 | 目录 | 职责 |
| :--- | :--- | :--- | :--- |
| 主运行时 | TypeScript | `src/`（78 个顶层目录） | Gateway、CLI、agents、channels、routing、state、plugins、首启与热重载 |
| 共享核心库 | TypeScript | `packages/`（25 个） | `agent-core`（循环）、`ai`/`llm-core`（provider 与流式）、`gateway-protocol`/`gateway-client`、`plugin-sdk`、`model-catalog-core`、`context`/`memory` 一侧的 `memory-host-sdk`、`media-*`、`net-policy`、`worker-runtime` 等 |
| 扩展 | TypeScript | `extensions/`（190 个） | 模型 provider、聊天渠道、工具与能力（browser / canvas / deep-research）、诊断（otel / prometheus）、身份（OpenClaw ID、vault、onepassword） |
| 原生客户端 | Swift / SwiftUI 为主 | `apps/`（8 个目录） | `macos`、`ios`、`android`、`linux`、`macos-mlx-tts`、`swabble`、`shared`、`.i18n`；README 宣称五端，但 **Windows 壳在本仓 `apps/` 下没有独立目录**，别按 README 反推目录 |
| Rust 组件 | Rust | `crates/`（4 个） | `openclaw-node-host`（远端 node 宿主）、`openclaw-gateway-client`（WS 客户端库）、`openclaw-iroh-node` / `openclaw-iroh-ffi`（P2P 通道） |
| 控制界面 | TypeScript | `ui/`（8,468 个文件） | Web Control UI，与 Gateway 共享状态、同端口挂载 |

技术栈结论要按 2026 年底的形态重写：**TypeScript 编排核心仍是中枢，Swift 负责五端原生体验，Rust 从「一件边界库」变成「两件边界事」**——一是远端 node 宿主，二是 iroh P2P 通道。iroh 那两个 crate 是 napi-rs 绑定（`openclaw-iroh-node`，Rust 1.93，引入约 260 个 crate），因此它们跑在独立 workflow 里，不进共享的 crates CI。

## Startup Chain

启动链分两层，且**launcher 不等于 runtime**：

`openclaw.mjs` 只做运行时准入——`node:sqlite` 能力探测、Node 版本下限（24.16 / 26.1，安全底线另算 24.24 / 26.15.1）、Bun 下限（1.4.4）以及 compile-cache 的重启；真正的逻辑在 `dist/entry.js`。版本下限写在 `node-version.mjs` 里，是把「运行时契约」当代码而非文档来实现的典型做法。

Gateway 自身起来是五步（`src/gateway/server-start.ts`，默认端口就写死在 `startGatewayServerCore(port = 18789)` 的形参默认值里）：

1. `installGatewayDatabaseEngine`——先定数据库引擎（sqlite 还是 postgres），后面所有服务都建在这个选择上；
2. `createGatewayKernel`——建内核，并把 early runtime 与 request runtime 都延后，避免启动期就拉起重活；
3. `createGatewayHttpTransport`——把 HTTP、WS RPC、Control UI 挂到同一端口，按配置决定是否暴露 Tailscale 入口；
4. `finishGatewayStartup`——挂完服务、跑就绪检查；
5. `schedulePostReadyWorkRelease`——就绪之后才放行后台活（cron、索引预热、插件补挂）。

这条顺序解释了一个常见困惑：**为什么 Gateway 已经「在线」，某些能力却还是空的**——它们属于第 5 步。

## Data Plane: One Contract, Two Engines

旧口径里「全库只有 SQLite」在 v2026.12.20 已经不成立。`package.json` 的 `openclaw` 块现在写着：

```json
{
  "databaseEngines": ["sqlite", "postgres"],
  "postgresFamilies": ["state", "agent", "workboard", "logbook", "team-reports"],
  "schemaVersions": { "state": 42, "agent": 48 }
}
```

关键在于它**不是一个契约两套实现**，而是**一个契约两个引擎**：契约在 `src/infra/database-engine/`（`StoreSchema` / `PostgresSchemaFragment`），状态库与 agent 库各自有 engine 装配点（`src/state/openclaw-state-db-engine.ts`、`openclaw-agent-db-engine.ts`），同一个文件里既能 `import type { DatabaseSync } from "node:sqlite"`，也能拿 `PostgresSqlConnection`；Postgres 一侧另有 catalog 校验与索引序迁移（`postgres-catalog.ts`、`postgres-index-ordering.ts`、`postgres-schema.ts`）。

写路径的纪律没变，只是多了引擎维度：

- **读走投影，写走分层**。会话行、cron 表、模板表都有明确的投影读入口（`session-row-projection`、`server-cron.projection`、`templates/provenance-read`），读失败要能被单独观测，不能让启动跟着挂。
- **写要过 commit guard**。热重载期间任何写都要重校验 owner 是否换代（`deferHookWake` 里那段 `commitGuard` 就是范式）。
- **agent 库另有一层准入**。`agent-database-admission` 会在库还没检查完时抛 `AgentDatabaseAdmissionError`，拒绝理由 `agent-database-inspection-pending` 会被一路 rethrow（`src/channels/session.ts`），而不是降级成「先写进去再说」。
- **Postgres 还引入「保留锚」概念**。`src/agents/agent-create-retained-postgres.ts` 在创建 agent 前后校验「保留的 Postgres 锚」是否与初始记录一致，不一致就拒绝创建——这是双引擎带来的新失败面。

另有一层文件级存储在 `src/storage/`（`locations`、`keys`、`marker`、`encryption`、`provider`），管的是凭证与二进制资产的位置、密钥与加密，和数据库是两套东西，别混。

## Routing: Nine Tiers and a Pure Function

路由仍然是纯函数，位置在 `src/routing/resolve-route.ts`（约 20KB 的核心 + `session-key.ts` + `binding-scope.ts` + `peer-kind-match.ts`）。输入的只有信封与配置里的 `bindings`，输出是 `agentId` / `sessionKey` / `mainSessionKey` / `lastRoutePolicy`，以及一个**九值闭集**的 `matchedBy`：

```
binding.peer → binding.peer.parent → binding.peer.wildcard → binding.guild+roles
→ binding.guild → binding.team → binding.account → binding.channel → default
```

按序短路，第一个命中就定 agent。三个细节值得记住：

- **binding 的匹配面比渠道多**：`channel`、`account`、`peer`（kind + id）、`guildId`、`teamId`、`roles`，`binding.guild+roles` 就是「同一服务器里按角色分流」的那一档。
- **求值结果按配置对象缓存**。`WeakMap<OpenClawConfig, EvaluatedBindingsCache>` 按 channel / channel+account 建索引，上限 2000 个键——换配置就自然失效，不用手工清缓存。
- **主 DM 有 owner pin**。`resolvePinnedMainDmRouteSessionKey` 在发送者不是被钉住的 owner 时，强制保住当前 turn 的路由不再改写主 DM 的 lastRoute——这是「别人不能把你的主对话顶掉」的实现方式。

## How to Read the Subsystem Notes

这一组笔记按「控制面 → 执行内核 → 消息与存储 → 扩展与边界」四层展开，另有安全与观测两页横切，共二十八册。**读之前先记住口径**：二十册全部已按 v2026.12.20 源码重写，每册标注自己的证据来源（文件、常量、目录规模）；凡与本页冲突处，以子册为准，因为子册才是逐文件核对过的那一层。

**控制面**从 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) 入手：单端口同时承载 HTTP、WS RPC 与 Control UI，两阶段启动（control-plane 预载、runtime-plane 挂载）是后面所有子系统的挂载时钟。Gateway 活着时怎么变——配置热重载、node registry、session sharing、compaction checkpoint、`chat.abort`——在 [Lifecycle](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Lifecycle.md)。用户从哪进来在 [Clients](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Clients.md)（命令层三个目录三种角色、TUI 的三实现后端、一份向导两个调用者）；Gateway 被谁托管在 [Deployment](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Deployment.md)（三套平台守护、事务性安装、自适应堆 2048–8192 MiB、hosted-stop；**Fleet 在 v2026.12.20 已移除**）；远程节点怎么挂上来在 [NodeHost](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NodeHost.md)（`node-host` 238 文件、byte-pipe-v1、四道输出预算）。

**执行内核**五页。核心是 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)：所谓 provider 的 tool-call 循环其实不在 provider 里，真正的循环在 `packages/agent-core`（`agent-loop.ts`、`agent-loop-tool-execution.ts`、`agent-loop-steering.ts`）。长在内核之上的四块各自成页：记忆在 [Memory](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Memory.md)、子代理在 [SubAgent](/docs/CS/AI/LLM/Agent/Product/OpenClaw/SubAgent.md)、**这一轮到底给模型看什么**在 [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)（三操作 × 七宿主能力、字节级兜底与压缩委派）、后台工作在 [Process](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Process.md)。

**消息与存储**三页。[Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) 讲核心机制层（`src/channels/` 只有 538 个文件，具体渠道全在 `extensions/`）；[Storage](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Storage.md) 讲落盘，但它的「全 SQLite」前提需按上文「两个引擎」一节修正后阅读。落在两者之间的是 [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)：key 的三段语法、storeKey 与 requestKey 的区别、三道读窗口（1000 条 / 400 条 / 字节闸）、维护与淘汰（pin 硬豁免）、投递代际栅栏。

**扩展与边界**四页，另有调度一页。[Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)（control-plane / runtime-plane、两个激活 planner、Claw 包的 plan → consent → apply）、[Integrations](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Integrations.md)（ACP 与 MCP 的层级互补）、[Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md)（生成走 capability-provider 契约，不走 streamText）。调度与自动化在 [Cron](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Cron.md)：六种 schedule kind、四类 payload、三个槽位 + 三个重启时间戳、默认 8 / 上限 16 的并发额度；同一个 cron 配置块里**时间表之外的侧翼**在 [Automation](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Automation.md)：四条进路与两级闸、五级整体替换的投递链、出站 SSRF 闸门（缺省即拦内网）、三条保留期。另一个 I/O 模态在 [Voice](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Voice.md)：听（原生识别 / 转写 WS）、想（会话所有权）、说（TTS 三条正交轴）是三条独立链路。能力供给的两侧是 [Skills](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Skills.md)（上下文注入，六类来源）与 [Tools](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Tools.md)（八步 allowlist 只做交集、结果 30% 上限）。设备那一端在 [NativeApps](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NativeApps.md)：同一个 App 既是 UI 客户端又是 `role: node`，配对三径与权限五态都在那里。多人共用一个 Gateway 时的那套收窄规则在 [Multiplayer](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Multiplayer.md)：角色只设上限、权限靠交集、归因与授权分两条线。会话里的可视化面板在 [Boards](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Boards.md)：布局只存位置、能力可用性永远是「声明 ∧ 授权」。

**横切**两页。[Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md) 是 run/live authority 那条线的家；[Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) 收日志诊断、LLM 流量旁路（抓的是 pre-TLS 明文，不是 MITM）、轨迹导出与数据库快照。

## What Moved Since the Old Baseline

七处迁移，按影响面从大到小：

| 迁移 | 旧口径 | v2026.12.20 | 落在哪 |
| :--- | :--- | :--- | :--- |
| 存储 | 只有 SQLite | `sqlite` 与 `postgres` 双引擎、Postgres 五族、schema state 42 / agent 48 | `src/state/`、`src/infra/database-engine/` |
| 远端通道 | Rust 两件（node-host、gateway-client） | 四件，新增 `openclaw-iroh-node` / `openclaw-iroh-ffi`（iroh P2P，独立 CI） | `crates/` |
| 扩展面 | 几十个渠道与 provider | 190 个扩展：渠道侧扩到 Teams、Google Chat、LINE、Matrix、Nostr、IRC、SMS；provider 侧数十家（anthropic / openai / bedrock / google / deepseek / qwen / moonshot / ollama …）；另有身份、诊断、检索 | `extensions/` |
| 交付面 | 终端 + 少数原生壳 | 五端原生 + Control UI 的公开会话卡与分享（`control-ui-public-session-*`、`control-ui-share.ts`） | `apps/`、`ui/`、`src/gateway/` |
| 记忆 | 单一 memory 实现 | 宿主抽成 `memory-host-sdk`，后端插件化成 `memory-core` / `memory-lancedb` / `memory-wiki` | `packages/memory-host-sdk`、`extensions/memory-*` |
| 会议与实时语音 | 无 | `src/meeting-bot` + `google-meet` / `zoom-meetings` / `teams-meetings` / `facetime`；`src/realtime-transcription`、`src/talk`、`src/tts`、`voice-call` | `src/`、`extensions/` |
| 外部 agent 互操作 | ACP 单一入口 | ACP 之外并列 A2A：`src/acp`、`packages/acp-core`、`extensions/a2a`、`extensions/acpx` | 三处 |

另外三处「小而关键」的新面孔：**`BOOT.md` 开机自检**（`src/gateway/boot.ts` 读工作区里的 BOOT.md 跑一次 agent，无事则回静默 token）、**`proxy-capture`**（把 LLM 流量旁路抓成可回放样本）、**OpenClaw ID**（`packages/openclaw-id-protocol` 仍是 v1-draft，设备身份走 Ed25519，`src/cli/id-cli-rebind.ts` 是重绑定入口）。

## Coverage Boundary

**本页负责**：版本基线、定位与设计哲学、规模账本、总架构图、单仓分层、启动链、存储契约、路由九档、二十八册导读、七处迁移。

**本页不负责**（也还没人写）：`src/` 里以下目录尚无专页——`boards`、`canvas`、`decisions`、`flows`、`hooks`、`model-catalog` / `model-picker`、`projects`、`proxy-capture`、`secrets`、`session-cards`、`snapshot`、`system-agent`、`transcripts`、`worker`。另外几块已有专页覆盖但**没有独立成册**：`link-understanding` / `web-fetch` / `web-search`、`meeting-bot`、`realtime-transcription` / `talk` / `tts`、`music-generation` / `video-generation`——它们都在 Media、Process、Clients 三页的对照表里出现，需要深挖时再单独开册。

已完成的重写顺序按「主干优先」：P0 九册（Gateway / Storage / Routing / Models / Channels / Runtime / Plugins / Lifecycle / Security），P1 十册（Memory / SubAgent / ContextEngine / Sessions / Media / Integrations / Observability / Clients / Deployment / NodeHost），P2 已完成 Cron、Voice、Skills、Tools、NativeApps、Multiplayer、Boards、Automation 八册。仍未成册的只剩「Process 之外的剩余项」这一类零散目录。

## Links

- [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)
- [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md) / [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md)
- [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md) / [CcHaha](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)
- [TypeScript](/docs/CS/TypeScript/TypeScript.md) / [Nodejs](/docs/CS/front-end/Nodejs.md)

## References

- [OpenClaw 仓库 README（v2026.12.20）](https://github.com/openclaw/openclaw/blob/v2026.12.20/README.md)
- [OpenClaw VISION.md（改名沿革与定位）](https://github.com/openclaw/openclaw/blob/v2026.12.20/VISION.md)
- [OpenClaw CHANGELOG（按 release 分文件）](https://github.com/openclaw/openclaw/tree/v2026.12.20/CHANGELOG)
- [OpenClaw 官方文档](https://docs.openclaw.ai)
- [Why OpenClaw（可信 Gateway 架构论点）](https://docs.openclaw.ai/start/why-openclaw)
- [ClawHub 官方文档](https://docs.openclaw.ai/clawhub)
- [openclaw/clawhub 仓库](https://github.com/openclaw/clawhub)
- [Agent Client Protocol 官方站](https://agentclientprotocol.com/)
- [深入理解 OpenClaw 技术架构与实现原理（上）](https://developer.aliyun.com/article/1717849)
- [深入理解 OpenClaw 技术架构与实现原理（下）](https://developer.aliyun.com/article/1719929)
