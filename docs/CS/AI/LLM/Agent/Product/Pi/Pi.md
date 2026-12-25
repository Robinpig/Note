> 版本基线：v1.10.0（commit `23b38e60`，2026-12-11 发布）。事实以 GitHub `earendil-works/pi` 该 tag 与本地 `E:/Projects/pi-1.10.0` 源码为准；12 个 workspace 包全部锁步 `1.10.0`。**历史沿革（v1.0.0 → v1.5.2 关键差异，保留）**：远程会话三包（`protocol`/`client`/`server`）已删除、新增 `env`（SSH 远程执行）与 `pi-schema`（无 eval 的 JSON Schema 校验）两包，workspace 包从 11 增至 **12**；运行模式四种（JSON 事件流转正）；技能体系切换到 Agent Skills 规范；工具参数校验 v1.5.0 起改走 pi-schema（TypeBox 超 JSON Schema 特性不再生效）。本文为 v1.5.2 全家族源码级重写、并逐版升到 v1.10.0 的枢纽，架构正文已并入下方 `## Architecture`（原独立 `Architecture.md` 已删除）。

## Introduction

Pi 是一个跑在终端里的 AI 编程 agent，口号是 **minimal, extensible agent harness that you can make your own**——把能力藏在基础操作里，而不是堆在界面上。默认只启用四个工具（`read` / `bash` / `edit` / `write`），sub-agent、plan mode 这类「重型」特性一概不带，需要就自己装包或写扩展。整仓 TypeScript（一个 Rust 边界库都没有——对比 OpenClaw 的 Rust 只做边界库，Pi 更纯；唯一例外是 `pi-env` 的 daemon 用 Rust），由 Earendil Works 维护，npm 包名 `@earendil-works/pi-coding-agent`。

它同时是 Harness 抽象的优秀标本：[Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 的「对模型能力缺口的补偿面」在 Pi 身上被拆成了可替换的层——会话树、压缩、工具、信任机制各自独立成篇；内部实现见下方 [Architecture](#architecture) 与 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md)，与 [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) 的 Loop/Tools/Memory/Harness 四构成对照阅读最清楚。

模型无关是卖点：内置目录覆盖各类 provider（Anthropic / OpenAI / Google / Bedrock / OpenRouter / 国产各家……），`/login` 选 provider、`/model` 选模型，凭证、目录、兼容端点都可自定义—详见 [Providers](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)。v1.10.0 目录有 44 个 provider（较 v1.5.2 新增 `google-ai-ultra`，需应用自己的 Google client、不在 `builtinProviders()` 内），`builtinProviders()` 仍实注册 43 个；v1.6.0 起默认模型陆续换成 GPT-6.2 Astra/Sol → v1.10.0 的 GPT-6.3 Astra。

## Installation

macOS / Linux 首选安装脚本（钉死所有依赖，之后 `pi update` 升级）：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

Windows 用 PowerShell：`powershell -c "irm https://pi.dev/install.ps1 | iex"`。也可以走 npm（不钉传递依赖，需 Node.js ≥ 22.19）：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Nix 用户装 flake（从源码构建）：`nix profile add github:earendil-works/pi/stable`，可用 tag 钉版本，升级走 `nix profile upgrade pi`（`pi update` 管不了 Nix 装的 Pi）。卸载：npm 装的就 `npm uninstall -g`，脚本装的再跑一次脚本选 Uninstall，Nix 装的 `nix profile remove pi`——三种方式都不动 `~/.pi/agent/` 下的配置、凭证、会话和已装包。

装完 `pi --version` 验证，`cd` 到工作目录跑 `pi` 即启动；首次使用按 Quickstart 走 `/login` → 选模型 → 派活。

## Run Modes

同一份 `AgentSession` 套不同 I/O 外壳（`resolveAppMode`：`--mode rpc/json` 优先，`--print` 或 stdio 非 TTY 落 print，否则 interactive）：

| 模式 | 触发 | 用途 |
| :--- | :--- | :--- |
| interactive | 终端直跑（默认全屏 TUI） | 人机交互 |
| print | `-p` / `--print`，或 stdin/stdout 被重定向 | 一次性任务、脚本 |
| json | `--mode json` | 单次运行的 JSONL 事件流 |
| rpc | `--mode rpc` | 控制一个独立 Pi 进程（stdin/stdout JSONL） |

JSON **不是独立模式**——它复用 `runPrintMode`，只是把 session 事件经 `toJsonEvent()` 序列化为 JSONL。另有 TypeScript SDK（`createAgentSession` 等）在应用内嵌 Pi。四种形态共享同一套 agent 与会话机制，详见下方 [Architecture](#architecture)。

## Architecture

Pi 的运行时正是 [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md)（Loop / Tools / Memory / Harness 四构成）与 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md)（对模型能力缺口的补偿面）在 TypeScript 工程里的具体实现。结论以代码为准、非以文档为准。

### Packages and Layering

根 `package.json` 是私有 monorepo 元包（版本 `0.0.3`，不随发布走），workspace 包各自锁步发布 `1.10.0`。共 **12 个包**（包职责较 v1.5.2 无增减；`codemode` 内部职责扩展见下）：

| 包 | npm 名 | 职责 | 内部依赖 |
| :--- | :--- | :--- | :--- |
| `telemetry` | @earendil-works/pi-telemetry | 厂商中立的遥测契约与类型化 schema（无 exporter / 无全局当前 span）— 见 [Telemetry](/docs/CS/AI/LLM/Agent/Product/Pi/Telemetry.md) | — |
| `schema` | @earendil-works/pi-schema | 无 eval 的 JSON Schema 校验（drafts 2020-12/7 编译成闭包）— 见 [Schema](/docs/CS/AI/LLM/Agent/Product/Pi/Schema.md) | — |
| `chord` | @earendil-works/chord | 跨进程对象 + 插件热替换的应用组合运行时（**非 service/rpc 分层**）— 见 [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) | — |
| `tui` | @earendil-works/pi-tui | 终端 UI：行级差分渲染、布局缓存、输入缓冲、编辑器 — 见 [TUI](/docs/CS/AI/LLM/Agent/Product/Pi/TUI.md) | — |
| `codemode` | @earendil-works/pi-codemode | 沙箱化 JavaScript 执行（QuickJS WASM；脚本用 `api(namespace)` / `api("tool.name")` 查找并调工具，另有 pending namespace）— 见 [CodeMode](/docs/CS/AI/LLM/Agent/Product/Pi/CodeMode.md) | — |
| `mcp` | @earendil-works/pi-mcp | 自研 JSON-RPC 的 Model Context Protocol 客户端（不依赖官方 SDK）— 见 [MCP](/docs/CS/AI/LLM/Agent/Product/Pi/MCP.md) | — |
| `ai` | @earendil-works/pi-ai | 统一多 Provider LLM API、模型发现、鉴权 | telemetry, schema |
| `agent` | @earendil-works/pi-agent-core | 通用 Agent 核心：传输抽象、状态管理（不含持久化 Harness） | ai |
| `durable` | @earendil-works/pi-durable | 持久化对话/任务/文档运行时，含实验性 Harness 与多后端存储 | chord, ai |
| `env` | @earendil-works/pi-env | 远程执行环境：SSH daemon + ExecutionEnv 客户端（服务 Durable） | chord, durable |
| `evals` | @earendil-works/pi-evals | 评测工具（不参与主构建链） | — |
| `coding-agent` | @earendil-works/pi-coding-agent | 交互式编码 Agent CLI，最终组装层 | agent, ai, codemode, mcp, tui |

> 历史沿革：v1.0.0 → v1.5.2 的关键差异：① `protocol`/`client`/`server`（CBOR 帧远程会话，实验性）已删除，远程执行改由 `env` 承担；② 新增 `pi-schema`（v1.5.0 起工具参数校验从 TypeBox 迁来）；③ `pi-ai` 现依赖 schema；④ coding-agent **不依赖 chord**（旧文写错）——直接从 `package.json` 的 dependencies 可核。v1.5.2 → v1.10.0 包边界与依赖图未再变化，变化发生在包内部（codemode 的 `api()` 查找与 pending namespace、tui 的长 transcript 行复用等）。

<div style="text-align: center;">

![](./img/pi-packages.svg)

</div>

<p style="text-align: center;">图 1. 12 个 workspace 包的三层结构：基础能力层六包互不依赖，能力/运行时层四包把原语装配成 agent，组装层只有 coding-agent；箭头只表示「谁提供原语」。</p>

要点：`agent`（pi-agent-core）是**纯轻量层**——只提供 Agent 循环、传输抽象与共享类型，不持有会话/工具/压缩/持久化 Harness，不依赖 chord；`coding-agent` 是唯一同时依赖全部五个基础能力包的组装层；`durable` 含实验性 Harness 但生产路径的 coding-agent 并不直接依赖它，`env` 同属这条支线。

### Two-Layer Collaboration Loop

生产路径 = `coding-agent/core` 的 `AgentSession`（外层：压缩/重试/排队/结算）驱动 `pi-agent-core` 的 `Agent`（内层 `runLoop`：生成→工具→回填）。旧文档的 `driveOperation` / `lane` / `reducer` 持久化状态机已随精简移除。内层 `runLoop` 的骨架：

```ts
	// Outer loop: continues when queued follow-up messages arrive after agent would stop
	while (true) {
		let hasMoreToolCalls = true;

		// Inner loop: process tool calls and steering messages
		while (hasMoreToolCalls || pendingMessages.length > 0) {
			let preparedMessages: AgentMessage[] = [];
			if (lastCompletedTurn) {
				const nextTurnSnapshot = await config.prepareNextTurn?.(lastCompletedTurn);
				if (nextTurnSnapshot) {
					currentContext = nextTurnSnapshot.context ?? currentContext;
					preparedMessages = nextTurnSnapshot.messages ?? [];
				}
				if (pendingMessages.length === 0) {
					pendingMessages = (await config.getSteeringMessages?.()) || [];
				}
				await emit({ type: "turn_start" });
			}
```

外层 `_runAgentPrompt` 在每次 `agent_end` 后按 `_handlePostAgentRun` 裁决：错误可重试 → 压缩命中 → 队列非空 → `_runBeforeSettleBoundary`（`agent_before_settle` 钩子），三者皆否才 `agent_settled`。完整的队列语义、工具批次并发/串行、`stopReason==="length"` 的整批判失败、无最大轮数保护等原理，见 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md) 专项。

### Tool Batches, Compaction and Context

一个 assistant 消息的多个 toolCall 组成 batch，默认 `Promise.all` 并发无上限，任一工具 `executionMode==="sequential"` 则整批串行；`tool_execution_end` 按完成顺序 emit、`ToolResultMessage` 按源顺序入历史。压缩由 `shouldCompact` 判定，阈值与投影细节见 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)：

```ts
export function shouldCompact(contextTokens: number, contextWindow: number, settings: CompactionSettings): boolean {
	if (!settings.enabled) return false;
	return contextTokens > contextWindow - settings.reserveTokens;
}

export const DEFAULT_COMPACTION_SETTINGS: CompactionSettings = {
	enabled: true,
	reserveTokens: 16384,
	keepRecentTokens: 20000,
};
```

压缩只追加 checkpoint（`firstKeptEntryId`）不删历史 entry，摘要以 user 角色回注；`toolResult` 永不作切点。会话是 append-only 的 entry 日志树，分支只移 `leafId`——见 [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md)。工具全集与默认四件套见 [Tools](/docs/CS/AI/LLM/Agent/Product/Pi/Tools.md)。

### Extensions and Trust

`core/extensions/loader.ts` 用 jiti 即时加载 TS 扩展（本地扩展免编译）；内置扩展为 `codemode` / `mcp` / `tool-search`。非代码扩展点（Skills 两阶段加载、Prompt Templates、Themes、Pi Packages）见 [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)，事件总表见 [Events](/docs/CS/AI/LLM/Agent/Product/Pi/Events.md)。项目级扩展/技能/包只在 project trust 授予后加载，`project_trust` 事件可被用户级扩展接管——见 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)。codemode（QuickJS 脚本调工具）见 [CodeMode](/docs/CS/AI/LLM/Agent/Product/Pi/CodeMode.md)。

### Build and Configuration

- **构建顺序**（v1.10.0 实际，与 v1.5.2 一致）：`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`（`evals` 不参与主构建链）；另有 `build:offline` 用已有模型数据。
- **质量门禁**：Biome（lint/format）+ 原生 TypeScript 类型检查 + 一组结构检查（`check:pinned-deps` 钉版、`check:runtime-deps`、`check:ts-imports`、`check:entry-graphs` 入口图防分层破坏、`check:install-lock:coding-agent`、`check:browser-smoke`）；`npm run check` 改代码后必跑。引擎要求 Node ≥ 22.19。依赖钉版与 `--ignore-scripts` 是供应链硬化的核心（安装器用 `install-lock/` 钉传递依赖）。
- **数据/配置位置**：`~/.pi/agent/{settings.json,keybindings.json,mcp.json,models.json,auth.json,trust.json}`、会话仓库 `~/.pi/agent/sessions/`（JSONL）；项目侧 `.pi/{settings.json,mcp.json,extensions,skills,prompts,themes}`。格式升级经 `migrations.ts`。

## Subsystem Notes

**记忆机制总览**从 [Memory](/docs/CS/AI/LLM/Agent/Product/Pi/Memory.md) 入手：Pi 没有单一 memory 子系统，`memory` 字样几乎全是 `InMemory*` 反记忆实现；真正的"记住"由会话树、上下文投影、压缩摘要、上下文文件、扩展持久化 entry 五类载体分工完成，且生产路径**无跨会话长期记忆**。它是把 [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) / [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) / [Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md) 串成一个框架的总览页。

**Agent 主循环（原理）**从 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md) 入手：两层循环如何咬合、工具批次的并发/终止、steering/follow-up/abort 三种队列语义、为何没有最大轮数保护——这是理解其余机制的总钥匙。

**日常交互**从 [Interaction](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md) 入手：`@` 引用与图片粘贴、`!`/`!!` 两条 Shell 前缀（注意每条命令都是独立进程，旧文「持久化 Shell」已不成立）、可自定义的命名快捷键体系、七档思考级别与模型切换、steering/follow-up 两种排队语义。

**会话即数据**在 [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md)：会话是 JSONL 树，模型只见活跃分支；`/tree`（文件内移动）、`/fork`（早期消息建新会话）、`/clone`（复制当前分支）三种操作分工明确，离开分支时可带摘要迁移，`/export` / `/share` 负责出场。

**上下文与压缩**在 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)：AGENTS.md 层级与 override 语义、SYSTEM.md 两级优先、压缩的阈值公式（默认保留 16k 响应空间、20k 近期消息）、切割点规则与结构化摘要格式。

**扩展体系**在 [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)：Skill（Agent Skills 规范，两阶段加载）、Prompt Template（文件名即命令）、Pi Package（npm/git 分发 + peerDependencies 纪律）、TypeScript Extension（工具 exposure 五态、pending namespace、嵌套调用、`render()` 只读、生命周期纪律）四层由浅入深；末节 `## Resource Loading` 讲四层在哪汇合——reload 的五步、AGENTS.md 的层级与 worktree 遮蔽、trust 的两趟加载。

**装包机制**在 [Packages](/docs/CS/AI/LLM/Agent/Product/Pi/Packages.md)：`settings.packages` 是唯一真相源、三个 scope 三套安装根、**加载时按需装**且失败不拦启动、peer 依赖被故意关掉、`pi update` 的选项分工与 git 失败回滚、资源收集三态与同名冲突的六档 rank。

**代码执行（codemode）**在 [CodeMode](/docs/CS/AI/LLM/Agent/Product/Pi/CodeMode.md)：模型写 JS、在 QuickJS WASM 沙箱里调工具的机制——沙箱内核（三类 Sandbox）/ 脚本环境全局 / 工具桥接与嵌套调用 / 声明 loadout（on·only）/ 执行器链路 / 确定性重放 start()。

**工具系统**在 [Tools](/docs/CS/AI/LLM/Agent/Product/Pi/Tools.md)：默认四件套与只读集的真实实现与限制、工厂、共享截断（行+字节双上限）与并发锁、可插拔 `operations` 如何成为远程执行接缝。

**Provider 与模型目录**在 [Providers](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)：`pi-ai` 与 `coding-agent` 的包边界、v1.10.0 目录 44 个 Provider（`builtinProviders()` 实注册 43）、目录三重生成与五层刷新、订阅 OAuth 与 pi-virtual 路由、faux 测试桩纠正。

**扩展事件 / 钩子总表**在 [Events](/docs/CS/AI/LLM/Agent/Product/Pi/Events.md)：`pi.on()` 全部事件按 A–J 分类、handler 六种组合模式、真实事件名 `tool_call`/`tool_result` 与嵌套调用的贯穿。

**远程执行环境**在 [Env](/docs/CS/AI/LLM/Agent/Product/Pi/Env.md)：`pi-env` 经 SSH 部署内容寻址（SHA-256）的 daemon、`RemoteExecutionEnv` RPC 客户端（句柄/分块/流式 exec）、零转发的安全姿态，以及它如何作为工具 `operations` 的远端后端。

**持久化 Agent 框架**在 [Durable](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md)：`pi-durable` 的四层可替换架构（Storage 多后端 → Session 单变更线内核 → Harness → Tasks/Docs/Env）、三个 BUILTIN_TASKS、`ExecutionEnv` 抽象，以及为何生产 `coding-agent` 暂未采用其 Harness。

**信任与隔离**在 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)：Pi 无内置权限系统，project trust 管加载（决策链七级、`trust.json`、非交互模式行为），隔离靠四种外部环境（Docker 两类 / OpenShell / Gondolin）。

**五个基础能力包**（本次补齐，均在枢纽 Packages 表挂入口）：[Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) 是跨进程对象 + 插件热替换运行时、`pi-durable` 的底座——注意它没有 `service/` / `rpc/` 目录，facet 只声明不执行；[Schema](/docs/CS/AI/LLM/Agent/Product/Pi/Schema.md) 把 JSON Schema 编成闭包做到无 eval，是工具参数校验的落点（TypeBox 超集特性已失效）；[TUI](/docs/CS/AI/LLM/Agent/Product/Pi/TUI.md) 用行级字符串比较做差分渲染，变化滚出可视区即全量重绘，v1.9.1+v1.10.0 复用屏幕上方未变行让 5 万行 transcript 一帧约 8ms；[MCP](/docs/CS/AI/LLM/Agent/Product/Pi/MCP.md) 自研 JSON-RPC + 四 transport，只有 OAuth 改编自官方 SDK；[Telemetry](/docs/CS/AI/LLM/Agent/Product/Pi/Telemetry.md) 是厂商中立契约 + 内存参考，schema 只做编译期类型、运行时零校验。

**Chord 为什么拆成三册**：它在源码里是 87,329 行（`packages/chord/src`，全仓最大包），旧文档只有 177 行——31 节设计文档里只覆盖了 contracts / facets / links / delta / derive / admission / reload。三册按「运行时 / 存储 / 跨进程」切开，共用同一份 `docs/design.md`：[Chord Runtime](/docs/CS/AI/LLM/Agent/Product/Pi/ChordRuntime.md) 讲三种角色（client / server / worker）、地址是算出来的而不是写出来的、一次 hold 的三个检查点、reload 是逐 host 推出而非重启；[Chord Store](/docs/CS/AI/LLM/Agent/Product/Pi/ChordStore.md) 讲文档与事务——一次 delta 提交约三条语句、迁移按访问触发、read index 的 skip test 为什么能只测一个读；[Chord Remote](/docs/CS/AI/LLM/Agent/Product/Pi/ChordRemote.md) 讲 link / hold / wire 三层与 job 如何活过调用结束与 reload。概念本身仍在 [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md)。

**从用户行为下探到实现层**：[Session Runtime](/docs/CS/AI/LLM/Agent/Product/Pi/SessionRuntime.md) 补上会话装配与压缩实现——runtime 持有「session + cwd-bound services」整体替换，压缩是纯函数、结果作为 compaction entry 追加；[Configuration](/docs/CS/AI/LLM/Agent/Product/Pi/Configuration.md) 讲 global/project 双层设置、未信任项目整层失效、「只写改动字段」的并发安全持久化，以及启动期五个幂等修补（判据是「目标是否存在」，不是版本号）；[Model Resolution](/docs/CS/AI/LLM/Agent/Product/Pi/ModelResolution.md) 把用户给的字符串变成 provider + model + thinking 级别，并与扩展注入的 provider 组合；[Modes and RPC](/docs/CS/AI/LLM/Agent/Product/Pi/ModesAndRpc.md) 讲四种外壳如何共享一个内核、严格 JSONL 分帧为何不用 readline、以及扩展 UI 怎样桥接给外部客户端。

**再往下一层是协议与生态**：[Stream Normalization](/docs/CS/AI/LLM/Agent/Product/Pi/StreamNormalization.md) 把几十家 provider 的原生流归一成 `AssistantMessageEvent`，`partial` 是共享累积对象而非快照；[Auth and Images](/docs/CS/AI/LLM/Agent/Product/Pi/AuthAndImages.md) 讲凭据所有权、按 provider 串行化的刷新，以及图像生成那条完全独立的 API 支路；[Evals](/docs/CS/AI/LLM/Agent/Product/Pi/Evals.md) 是架在 `vitest-evals` 上的文档增益评测，只有 `*.docs.eval.ts` 走两臂配对；[Experimental Apps](/docs/CS/AI/LLM/Agent/Product/Pi/ExperimentalApps.md) 记录 `apps/` 下的应用线——**p4 是实装**（一个人一个 Pi：supervisor + server + 一会话一 worker，base/plugin/data 三层，OS 用户即信任边界，三个壳只是页面容器），p2 是自托管的实验 UI（README 自标 "will be gone soon"），p3 已在 v1.10.0 删除、只留历史引用。

## One Request, End To End

前面每一节各讲一层。把层串起来看，一次用户输入只经过七个位置，顺序固定，退化路径也固定：

<div style="text-align: center;">

![](./img/pi-request-trace.svg)

</div>

<p style="text-align: center;">图 2. 一行输入的一生：七段链路与一条回边。读法见下文三段。</p>

**第一段（1→2）是本地判断**。`InteractiveMode.prompt()` 先查 slash 命令表——命中就是本地动作，`/compact`、`/export`、`/share`、`/model` 都在这里就结束了，一个 token 都不发给模型；只有没命中的才组装成 user 消息交给 `AgentSession.prompt()`。这条分界决定了很多「为什么它不花 token」的问题，也决定了 `/` 开头的输入为什么不能当普通文本发。

**第二段（3→5）是核心循环**，属于 `pi-agent-core`，它不知道压缩、不知道重试、不知道会话文件在哪。`prepareNextTurn` 把新消息并入历史、注入待发的 steering，`provider stream` 边生成边发事件（TUI 因此能流式重绘），模型吐出的同一批 `toolCall` 并发执行、结果按序回填成 `toolResult`。工具**失败**在这里不抛给用户：错误文本进消息，让模型自己决定下一步；只有中止信号才截断整批。这是「agent 能自己修错」和「工具报错刷屏」的分水岭。

**第三段（6→7）是外壳的裁决**，也是全书最重要的一个接缝。内层 `agent_end` 只代表这一轮跑完，`AgentSession._handlePostAgentRun()` 要做唯一一次裁决：错误可重试 → 退避后重跑；压缩命中 → 压完再跑；队列非空 → `continue()`；三者皆否 → 过 `agent_before_settle` 钩子，返回 false 才 `agent_settled`。右侧那条回边画的不是新请求，而是「让内层再跑一轮」——历史只有一份，所以压缩与重试永远不会切进半截生成里。细节见 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md)。

落盘在第 7 格才算完：新条目按 `parentId` 追加进会话文件，会话树因此天然可分叉（见 [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md)）；「打断」不是杀进程，是插一条 steering 消息（见 [Interaction](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md)）。

**读这条链路最有用的一句**：想加「重试换模型」「按成本提前压缩」「多一步审批」，都该动第 6 格；想改提示词、工具集、上下文，动第 3 格之前的装配；改内层循环几乎总是错的选择，因为它被设计成无状态。

## Coverage Boundary

本子树 31 册、按「跑起来 → 跑一轮 → 看状态 → 接外部 → 换实现」铺开。拿 v1.10.0 的 `packages/` 与 `apps/` 树反查，广度到模块面闭合，**原先登记的三处机制空白已全部补上**；`dot` 图已全部换成手绘 SVG（全树 15 张，`check_dot` 归零）。

| 原登记缺口（v1.10.0） | 体量 | 补在哪 |
| :--- | :--- | :--- |
| `coding-agent/src/core/model-runtime.ts` | 1,087 行 | [ModelResolution](/docs/CS/AI/LLM/Agent/Product/Pi/ModelResolution.md) 新增 `## The Runtime: Strings to Requests`：五处 provider 来源、snapshot 与刷新代数、凭证串行化、`prepareRequest` 四步、以及「换模型不迁移历史」 |
| `src/migrations.ts` + `src/config.ts` | 315 + 697 行 | [Configuration](/docs/CS/AI/LLM/Agent/Product/Pi/Configuration.md) 新增 `## Startup Repairs`（五个幂等修补，判据是「目标是否存在」而非版本号）与 `## Paths and Identity`（名字来自包清单、路径禁止缓存） |
| `apps/p4`、`apps/p4-mac`、`apps/p4-windows` | 36 万行 TS + Swift + C# | [ExperimentalApps](/docs/CS/AI/LLM/Agent/Product/Pi/ExperimentalApps.md) 新增 `## p4: One Pi per Person`：base/plugin/data 三层分工、命令与四类目录、OS 用户即信任边界、on-demand worker、30 余个内建插件与三个壳的现状 |

Chord 原本是第四处：87,329 行源码对 177 行文档，现已拆成 [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) + 运行时 / 存储 / 跨进程三册，各配一张图。

已补上的六处（留档以免重复开题）：装包生命周期 → [Packages](/docs/CS/AI/LLM/Agent/Product/Pi/Packages.md)；HTML 导出与 `/share` → [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) 的 `### Export` / `### Share`；资源发现与合并 → [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md) 的 `## Resource Loading`；模型运行时 → 本节第一行；启动修补与路径 → 本节第二行；p4 三端 → 本节第三行。

剩下两条纵切缺口（不分册，但要贯穿多页）：

- **失败面**：错误如何分类（可重试 / 不可重试 / 中止）、重试退避的实际上限、工具失败的三种归宿（回填给模型 / 抛给用户 / 终止本轮）散在 AgentLoop 与 Tools 里，没有汇总页。
- **版本边界**：本子树事实按 v1.10.0，但仓库已有 **v1.11.0**（tag `968e9384`）未复核；每页头部应逐步统一成「按 v1.10.0 核，未复核 v1.11.0」。

## Trade-offs

- **上手快但需自己配置**：安装一条命令，但不像 [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) / [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md) 那样开箱带 Plan mode、子 agent、审批框——这些在 Pi 里要么装包要么写扩展。
- **透明度高**：每次读了哪个文件、跑了什么命令、改了哪几行都可见，没有子 agent 黑盒，契合 plan-act-verify 工作法。
- **会话是树**：从任意消息分叉试不同方案，实验成本低；分支摘要让「换路子」不丢上下文。
- **轻量提示词、上下文干净**：系统提示和工具定义精简，部分评测中同任务比重型 harness 省 token——但这依赖模型与任务，不是任何 workload 都更省。
- **长会话强**：单会话可承载数百轮，压缩策略与替换实现都能用扩展换掉。
- **短板**：无内置审批与沙箱（安全靠外部环境，见 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)）、无跨会话持久记忆、深度定制要写 TypeScript、生态规模不及 [MCP](/docs/CS/AI/LLM/Protocol/MCP.md) 成熟阵营；四个默认工具是刻意的极简设计而非缺失。

适合想自己掌控 harness 形态、需要在同一会话切换多家模型、重视上下文干净与 token 效率、愿意锻造工作流的用户；不适合追求一站式开箱、依赖消息平台网关、或要求内置审批流的企业场景。

## Common Issues

| 问题 | 回答 |
| :--- | :--- |
| 会话太多会不会卡？ | 不会。会话是 `~/.pi/agent/sessions/` 下的 JSONL 文件，卡顿主要来自模型响应速度，与会话数量无关 |
| Shell 里 `cd` / `export` 为什么不保留？ | 每条命令都是独立的非交互 shell 进程（`bash -c`）。要跨命令复现状态，用 `shellCommandPrefix` 在每条命令前垫 setup，详见 [Interaction](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md) |
| 换模型后会话还在吗？ | 在。会话记录与模型相互独立，同一会话内随时切换模型不丢内容 |
| 打开陌生仓库要注意什么？ | 触发 project trust 时先看清它要加载什么（扩展/技能/MCP 都能执行代码）；文件夹里的 `AGENTS.md` 等指令一律按不可信输入对待，详见 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md) |
| 能用 Pi 联网搜索吗？ | 不内置。可以 bash 里 `curl`，或装社区搜索包（Tavily / Grok） |
| 想加能力从哪入手？ | 从最弱的机制开始：指令 → 模板 → Skill → Package → Extension，选型表见 [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md) |

## Links

- [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) / [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) — Pi 对应的两个抽象层
- [Codex](/docs/CS/AI/LLM/Agent/Product/Codex/Codex.md) / [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) / [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md) — 同层产品对照
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md) — Pi 内置 MCP 客户端的外部协议面
- [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md) — agent 主循环原理专项
- [Packages](/docs/CS/AI/LLM/Agent/Product/Pi/Packages.md) — 装包生命周期：源解析、安装根、按需装、更新与回滚
- [Session](/docs/CS/AI/LLM/Agent/Product/Pi/Session.md) — 会话树、分支，以及 `### Export` / `### Share` 两条出场路径
- [Chord / Schema / TUI / MCP / Telemetry](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) — 五个基础能力包的分册入口（从 Chord 互链可达其余四篇）
- [Chord Runtime / Chord Store / Chord Remote](/docs/CS/AI/LLM/Agent/Product/Pi/ChordRuntime.md) — Chord 的三册深挖：角色与地址 / 文档与事务 / link 与 job
- [SessionRuntime / Configuration / ModelResolution / ModesAndRpc](/docs/CS/AI/LLM/Agent/Product/Pi/SessionRuntime.md) — 实现层四册（互链可达）；从其中的 StreamNormalization 再进协议与生态四册（StreamNormalization / AuthAndImages / Evals / ExperimentalApps）

## References

- [earendil-works/pi 仓库（v1.10.0）](https://github.com/earendil-works/pi/tree/v1.10.0)
- [Pi 官方文档](https://pi.dev/docs) / [Pi package gallery](https://pi.dev/packages) / [Pi 模型目录](https://pi.dev/models)
- [pi/packages/agent/src/agent-loop.ts](https://github.com/earendil-works/pi/blob/v1.10.0/packages/agent/src/agent-loop.ts) — 两层协作循环的核心
- [PI 系列（三）：扩展能力与选型指南](https://mp.weixin.qq.com/s/Rv0a2_7dzSSWJeTOXKQiLA)
- [Pi 中文文档](https://pi-doc.com)
