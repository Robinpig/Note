## Introduction

cc-haha 是 [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) 开源的**本地优先跨平台桌面 AI Agent 工作台**，常被称作「桌面版 Claude Code」。它不是另写一套 agent 内核：CLI 引擎 `claude-haha` 复用了 Claude Code 的 harness，Electron 桌面外壳则把会话、项目、权限、Diff、Computer Use、远程访问与模型供应商配置收进一个 GUI，并通过本地 HTTP + WebSocket 服务与引擎交互。

> [!WARNING]
> cc-haha 基于泄露的 Claude Code 源码修复而来，其 README 自陈原始源码版权归 Anthropic 所有、仅供学习与研究用途。它**非 Anthropic 官方产品**，存在下架与版权追究风险，**不推荐用于生产环境或企业合规场景**。本家族笔记仅作技术架构记录。

版本口径不在这一节说，统一放在 [Source Baseline](#source-baseline)：这个家族是**双基线**——分册正文取证于 v0.7.7 快照，本页按 v0.9.6 复核过一遍。

几个反直觉的点：

- **桌面并没有把 `claude-haha` 当成自己的引擎子进程**。Electron 主进程先 spawn 一个合并的 `claude-sidecar` 二进制，由它按位置参数切到 `server` 模式；真正的 CLI 子进程是本地 server 内部按会话 spawn 的。
- **UI 与引擎之间不是 NDJSON 管道，而是 HTTP + WebSocket**。`stream-json` 只出现在 server 与 CLI 子进程之间；仓库里另一套 NDJSON spawn 属于独立的 remote code sessions 桥。
- **`src/server/server.ts` 是 `@generated stub` 占位，服务端却是真的**：入口在 `src/server/index.ts` 的 `startServer()`，Electron 侧 `serverRuntime.ts` 只管进程生死。
- **一个二进制扮演三种角色**：`server` / `cli` / `adapters` 共用同一可执行文件，动机是每个 `bun-compile` 二进制都带约 55MB 的 Bun runtime，分开打包会重复占 100MB+。
- **「每会话一个 CLI 子进程」从 v0.9.0 起不再是唯一形态**：接入 Antigravity CLI（ACP）后，会话运行时多了一条 ACP 分支，两条分支共用同一个本地 server。

## Source Baseline

这页要单独说清基线，是因为**家族现状与上游最新版已经差了 8 个版本**：多数分册写于 v0.7.7（2026-11-05），上游在 11-24 到 12-14 之间推了 v0.8.0、v0.9.0 与 v0.9.1–v0.9.6，最新 v0.9.6。硬把全家族一次性换到新版本既做不完也校不准，所以这里维护两条基线：

| 基线 | 本地路径 | 身份 | 用途 |
| :--- | :--- | :--- | :--- |
| 分册基线 v0.7.7 | `E:\Projects\cc-haha-0.7.7` | release 源码快照，**非 git 仓库** | 全部分册的源码引证 |
| 复核基线 v0.9.6 | `E:\Projects\cc-haha-0.9.6` | `git clone --depth 1 --branch v0.9.6`，commit `34e79af4` | 仅本页的架构结论与功能表 |
| 上游最新 | v0.9.6（2026-12-14） | GitHub Releases | 下次整册重写的目标版本 |

怎么确认那份快照真的就是 0.7.7，而不是随手拷来的工作副本——三条证据缺一不可：

- `desktop/package.json` 的 `version` 是 `0.7.7`，桌面端的版本号在这里落地
- `release-notes/` 目录里最新的文件是 `v0.7.7.md`，没有更晚的版本说明
- 根 `package.json` 的 `version` 是哨兵值 `999.0.0-local`，**不能**拿它判版本，这是本地开发占位

复核基线是 tag 克隆，`git log -1` 指向 `34e79af4036fe6c433a342b66017fdcacaafdd37`，与 GitHub Releases 里 v0.9.6 的发布时间对得上。

路径与取证口径，后文不再重复：

- 文中路径一律相对仓库根（`src/...`、`desktop/...`、`bin/...`），不写绝对路径也不写行号
- 代码片段为原文摘录，省略处标 `// ...`；跨版本没变的片段两个基线通用，变了的会在本节或正文标注
- 默认值优先取源码字段与常量，取不到才退回 release notes 或官网文档，这类间接来源统一在末尾 Not Verified 里点名

换基线时按三步走：先改本节的两张表与路径，再照下节 `Version Drift` 那张表的七行逐条回源码复查，最后**整册**重写受影响的分册——不要在一册里改半页，留下两种口径互相打脸。

## What cc-haha Is

把它按边界拆开看：

- **输入端**：桌面输入框、H5 远控与手机 App、八个 IM 平台、定时任务、语音输入、Computer Use 的屏幕与输入事件。
- **处理端**：一个本地 HTTP + WebSocket 服务；每个会话对应一条运行时（CLI 子进程，或 v0.9 起的 ACP 会话），运行时内跑 agentic loop、工具执行、权限判定、上下文压缩与记忆。
- **输出端**：流式消息经 WebSocket 投影到 UI、文件级 Diff、会话 JSONL 历史与本地 SQLite 索引、系统通知与移动端推送。

为什么需要「本地 server」这一层，而不是桌面直接驱动 CLI？因为桌面 UI、H5、手机、IM adapter 要**同时读写同一批会话与文件**，还需要多会话并发、断线重连、权限审批与定时任务；把这些能力收进一个常驻服务，客户端就退化为「连服务的视图」。这也是它与终端 Claude Code 最本质的差别：终端是单进程单会话，桌面是**一服务多客户端**。

## Architecture

### Layered Architecture

<div style="text-align: center;">

![](./img/cchaha-layers.svg)

</div>

<p style="text-align: center;">图 1. 分层与进程边界：A 客户端 → B 宿主 → C 合并 sidecar → D 本地 server → E 会话运行时，右栏是状态的三条去向。</p>

图上每一段都对应一段代码，值得按层记住的只有职责边界：

- **A 客户端**：五类入口，除「终端 `claude-haha`」之外都不持有引擎句柄，只持有 URL 与令牌。渲染进程、H5、手机与 IM adapter 一律直连 D 的 HTTP / WebSocket；只有窗口、终端、预览、宠物这类宿主能力才走 `channels.ts` 的 IPC。
- **B Electron 主进程**：管窗口、菜单、预览、端口复用、健康探测与重启；它不认识会话内容。
- **C 合并 sidecar**：一个二进制三种模式，靠第一个位置参数 `server` / `cli` / `adapters` 分流，剥掉 launcher-only 参数后才动态 import 对应模块树。
- **D 本地 server**：`Bun.serve` 绑 `127.0.0.1`，对外是 HTTP REST 与会话级 WebSocket（`/sdk/:sessionId`），对内是会话运行时工厂。
- **E 会话运行时**：每会话一条，互不共享内存；CLI 分支走 `stream-json`，ACP 分支走 Antigravity CLI。

右栏那三块是同一批状态的三条去向：`~/.claude/projects/*.jsonl` 是**真源**，SQLite 本地索引是**派生**（可重建、0.9.6 起还会按会话回退），而 `bridge/sessionRunner.ts` 那条 NDJSON 链路属于**另一个产品面**（remote code sessions），不要和桌面主链路混。

### The Launch Chain

从源码启动 CLI 时，`bin/claude-haha` 只是一层 Bun 启动壳：定位仓库根、按需加载 `.env`、把 `CALLER_DIR` 传下去，再 spawn 真正的入口 `src/entrypoints/cli.tsx`。

```javascript
const entrypoint =
  process.env.CLAUDE_CODE_FORCE_RECOVERY_CLI === '1'
    ? path.join(rootDir, 'src', 'localRecoveryCli.ts')
    : path.join(rootDir, 'src', 'entrypoints', 'cli.tsx')

const command = [
  process.execPath,
  '--feature=TRANSCRIPT_CLASSIFIER',
  '--feature=POWERSHELL_AUTO_MODE',
  ...envFileArgs,
  entrypoint,
  ...process.argv.slice(2),
]
const child = Bun.spawn(command, {
  cwd: rootDir,
  env: { ...process.env, CALLER_DIR: callerDir },
  stdin: 'inherit',
  stdout: 'inherit',
  stderr: 'inherit',
})
```

这段在 v0.7.7 里只开了一条 `--feature=TRANSCRIPT_CLASSIFIER`，v0.9.6 多出 `--feature=POWERSHELL_AUTO_MODE`——这是**用启动参数打开编译期特性**的典型手法，特性开关最终落在 `feature()` 分支上，也是本家族里大量 `@generated stub` 的成因。

桌面安装包走的是另一条：`desktop/sidecars/claude-sidecar.ts` 用一个位置参数选择模式，把 launcher-only 参数从 `process.argv` 里剥掉后才动态 import 对应模块树。

```typescript
const rawArgs = process.argv.slice(2)
const invocation = resolveSidecarInvocation(rawArgs)
if (!invocation.mode) {
  console.error('claude-sidecar: missing mode argument (expected "server", "cli" or "adapters")')
  process.exit(2)
}
// ...
  if (mode === 'server') {
    console.log(`[claude-sidecar] starting server mode (${process.platform}/${process.arch})`)
    const { startServer } = await import('../../src/server/index.ts')
    startServer()
  } else if (mode === 'cli') {
    await import('../../src/entrypoints/cli.tsx')
  }
```

先设 `process.env` / `process.argv`、再 await import，这个顺序不是风格问题：`src/server/index.ts`、`src/entrypoints/cli.tsx`、`adapters/*/index.ts` 的顶层代码都会立即读参数，顺序反了就等于换了一套配置。

### The Local Server And The Conversation Process

`ElectronServerRuntime` 生成 `server` 模式的启动计划并 spawn，URL 固定绑在 `127.0.0.1`：

```typescript
export function createServerPlan({
  desktopRoot,
  appRoot,
  port,
  bindHost = SERVER_BIND_HOST,
  h5DistDir = path.join(desktopRoot, 'dist'),
  env = process.env,
}: {
  desktopRoot: string
  appRoot: string
  port: number
  bindHost?: string
  h5DistDir?: string
  env?: NodeJS.ProcessEnv
}): SidecarPlan {
  return {
    command: resolveSidecarExecutable(desktopRoot),
    args: ['server', '--app-root', appRoot, '--host', bindHost, '--port', String(port)],
    env: buildSidecarEnv(withBundledRipgrepPath(env, desktopRoot), h5DistDir),
  }
}
```

这个函数在 v0.7.7 与 v0.9.6 逐字一致，只是所在文件从 `desktop/electron/services/` 挪到了 `sidecarManager.ts`；v0.9.6 的调用方还会把 Browser Use 桥地址塞进 `env`，这是新功能，不影响启动计划本身。

服务端 `startServer()` 用 `Bun.serve` 绑定端口；本地索引初始化被刻意排在 bind 之后，否则同步的 SQLite 打开会让宿主健康探测误判 sidecar 已死。

```typescript
  // Index startup runs after `Bun.serve` (see below), never before it. Opening
  // SQLite and scanning `source_files` happen before the first `await` inside
  // `localIndexCoordinator.start()`, so doing that here kept the port unbound
  // for the whole synchronous pass — every host probe then looked like a dead
  // sidecar (issue #1746). Requests that need the index still await it in the
  // `fetch` handler.
```

真正 spawn 会话运行时的是 `conversationService`（`src/server/services/conversationService.ts`），参数里双向 `stream-json` 与 `--include-partial-messages` 是桌面流式体验的关键：

```typescript
    return this.resolveCliArgs([
      '--print',
      '--agent-profile', agentProfile,
      '--verbose',
      '--sdk-url',
      sdkUrl,
      '--enable-auth-status',
      '--input-format',
      'stream-json',
      '--output-format',
      'stream-json',
      // Desktop chat depends on partial assistant deltas; without this the
      // server only sees the completed assistant message at turn end.
      '--include-partial-messages',
```

同一处还会按会话类型拼 `--resume` / `--session-id` / `--fork-session`，团队成员的会话再额外带 `--agent-id`、`--team-name`、`--parent-session-id`。所以「一个会话一个 CLI 子进程」这句话要读成：**一个会话一个进程，参数表决定它是新会话、恢复会话、分叉会话还是团队成员**。

v0.9.0 起同一层多了 ACP 分支：`src/server/services/antigravityAcp.ts` 以 `provider id = antigravity-acp`、`kind: 'acp'` 注册一条运行时，权限模式在两边做双向映射（`default` / `acceptEdits` / `auto` / `plan` 与 ACP 的 `default` / `accept-edits` / `auto` / `plan`）。它复用同一个 server，但启动对象是 Antigravity CLI 而不是 `claude-haha`。

### The Electron Shell

主进程与渲染进程之间是显式通道表，覆盖窗口、终端、宠物、预览、剪贴板、更新、迁移、主题与运行时令牌；会话内容本身不经过 IPC，而是渲染进程直连本地 server。

```typescript
export const ELECTRON_IPC_CHANNELS = {
  publicAccessGetStatus: 'desktop:public-access:get-status',
  // ...
  runtimeGetServerUrl: 'desktop:runtime:get-server-url',
  runtimeGetLocalAccessToken: 'desktop:runtime:get-local-access-token',
  runtimeGetPetAccessToken: 'desktop:runtime:get-pet-access-token',
  commandInvoke: 'desktop:command:invoke',
}
```

事件推送与内部中继分别由 `ELECTRON_EVENT_CHANNELS`、`ELECTRON_INTERNAL_CHANNELS` 定义，同样集中在 `desktop/electron/ipc/channels.ts`。这张表在 v0.7.7 与 v0.9.6 之间只是加减条目，没有换范式。

### Two Separate NDJSON Paths

`src/bridge/sessionRunner.ts` 也会 `spawn` 一个 CLI 并逐行解析 stdout，但它属于 remote code sessions 桥：调用方是 `bridgeMain.ts`，环境注入 `CLAUDE_CODE_SESSION_ACCESS_TOKEN` / `CLAUDE_CODE_USE_CCR_V2` / `CLAUDE_CODE_WORKER_EPOCH`，目标是远端 ingress，并通过 stdin 回写 `update_environment_variables` 刷新令牌。桌面工作台的 NDJSON 则在 server 与 CLI 子进程之间，且开了 `--sdk-url` 后主要经 SDK WebSocket 传递。

两条链路共享引擎，但**进程归属、认证与目标完全不同**，不能混为一谈。旧稿把 bridge 的 spawner 当成桌面引擎的 spawn、把 Electron 侧的进程管理器当成服务端实现，就是从这条线误读出来的，纠偏后的完整进程拓扑见 [RuntimeTopology](/docs/CS/AI/LLM/Agent/Product/CcHaha/RuntimeTopology.md)。

### Why This Shape

- **安装包体积**：server / cli / adapters 合并进一个 `bun-compile` 二进制，共用一份 Bun runtime；但为隔离崩溃与凭据，运行时仍是独立进程。
- **多端复用一份状态**：本地 HTTP + WebSocket 服务让桌面、H5、手机、IM 共享会话历史与文件系统，客户端只负责渲染与审批。
- **流式与会话隔离**：每个会话一条运行时，配合 `--include-partial-messages` 把增量投影到 WebSocket，中断、恢复、权限审批都能按会话切分。
- **启动健壮性**：Electron 侧只做端口复用、健康探测、启动超时不误杀与迁移期优雅停机；服务侧先 bind 再做重索引。
- **安全边界**：本地访问令牌、H5 访问策略、IPC payload 校验器各管一段，UI 不直接持有引擎 stdin。

## Version Drift: v0.7.7 → v0.9.6

<div style="text-align: center;">

![](./img/cchaha-version-drift.svg)

</div>

<p style="text-align: center;">图 2. 基线漂移：漂移集中在外壳与接入层，进程骨架的三条结论在 v0.9.6 仍然成立。</p>

这一轮复核得到的最重要结论是**骨架没动、外围全动**：三个角色合并一个二进制、一服务多客户端、两条 NDJSON 不混，这三条在 v0.9.6 逐条成立；变的是主题体系、会话运行时的种类、工具面与协议面。落到笔记里就是下面这张表，右列写清「这一页怎么处理」，免得读者以为全家族都已经换到新版：

| 维度 | v0.7.7（分册基线） | v0.9.6（复核基线） | 处理 |
| :--- | :--- | :--- | :--- |
| 主题 | `THEME_MODES` 六套：white / paper / warm-classic / celadon / dark / ink-blue | 收敛为 white + dark 两套，旧 id 由迁移代码映射 | 功能表已改；主题不是架构量，不影响分层结论 |
| 会话运行时 | 只有 CLI 子进程一种 | CLI 子进程 + ACP 会话（`antigravity-acp`）并存 | 架构正文已改成「两条运行时」 |
| 工具面 | Computer Use 走桌面截图与输入注入 | 追加内置 Browser Use：`browserUseService` + ACP 桥，桥地址注入 sidecar env | 功能表已加一行；ComputerUse 分册已并「Browser Use」一节（按 v0.9.6） |
| 上游协议 | 以 Anthropic / OpenAI 兼容为主 | 新增 Gemini、Vertex、Bedrock Converse、Azure OpenAI 四个双向翻译层 | 功能表已提；Models 分册已重写，协议面另列 Version Delta |
| 权限档位 | 类型 6 个取值：`acceptEdits` / `bypassPermissions` / `default` / `dontAsk` / `plan` + 门控的 `auto`；菜单可见 5 档 | 同 6 档，另加内部保留的 `bubble`；菜单仍 5 档 | 本页旧功能表写「5 档」漏了 `dontAsk` 这个类型；Permission 分册已把「6 档存在 / 5 档可选」辨清 |
| 本地索引 | 全量扫描建索引 | 复用已验证的只读摘要，坏数据按会话回退（release notes #2161 一类修复） | Persistence 分册待补「派生可回退」 |
| 启动器特性 | `--feature=TRANSCRIPT_CLASSIFIER` 一条 | 再加 `--feature=POWERSHELL_AUTO_MODE` | 已在启动链代码块体现 |

字体、图标、黑白主题这类改动不写进分册——它们不改变任何机制，只改变像素。

## Subsystem Map

分册按「先跑起来、再跑一轮、再看状态」的顺序读，全部取证于 v0.7.7；右列标了哪些需要跟着 v0.9.6 补：

| 分册 | 讲什么 | 基线状态 |
| :--- | :--- | :--- |
| [RuntimeTopology](/docs/CS/AI/LLM/Agent/Product/CcHaha/RuntimeTopology.md) | Electron、合并 sidecar、本地 server、CLI 子进程四层边界；为什么 `server.ts` 的 stub 不代表服务端不存在；一条请求从按下回车到上屏的九步路径 | v0.7.7，结论在 v0.9.6 成立；时序与时间常数按 v0.9.6 |
| [SidecarServer](/docs/CS/AI/LLM/Agent/Product/CcHaha/SidecarServer.md) | 本地 server 的四段门：特例、四档身份、CORS、能力面分派；六个令牌与控制面上锁 | v0.9.6 新立 |
| [StreamProtocol](/docs/CS/AI/LLM/Agent/Product/CcHaha/StreamProtocol.md) | 会话与 CLI 之间的线协议、stdin 控制消息与 stdout 保护 | v0.7.7；ACP 通道未纳入 |
| [Persistence](/docs/CS/AI/LLM/Agent/Product/CcHaha/Persistence.md) | 按会话 spawn 的参数、SDK WebSocket、transcript 落盘、凭证的三个落点与取 Key 顺序 | v0.7.7；索引口径待补；凭证一节按 v0.9.6 |
| [SessionLoop](/docs/CS/AI/LLM/Agent/Product/CcHaha/SessionLoop.md) | 一轮 turn 怎么走：异步生成器、退出看 `tool_use` 而非 `stop_reason`、stop hooks 与 token budget | v0.7.7 |
| [ContextCompaction](/docs/CS/AI/LLM/Agent/Product/CcHaha/ContextCompaction.md) | 阈值公式、rapid-refill breaker、prompt-too-long 恢复 | v0.7.7 |
| [MemoryContext](/docs/CS/AI/LLM/Agent/Product/CcHaha/MemoryContext.md) | 纯文件 auto memory：`MEMORY.md` 索引、四类 frontmatter、Sonnet 做召回、turn-end 抽取；团队记忆按 repo 同步 | v0.7.7；团队记忆一节按 v0.9.6 |
| [Tools](/docs/CS/AI/LLM/Agent/Product/CcHaha/Tools.md) | 工具契约、门控组装、并发编排 | v0.7.7 |
| [PermissionEngine](/docs/CS/AI/LLM/Agent/Product/CcHaha/PermissionEngine.md) | `allow` / `deny` / `ask` 判定顺序、控制请求、fail-closed 分支 | v0.7.7 |
| [AgentTeamsEngine](/docs/CS/AI/LLM/Agent/Product/CcHaha/AgentTeamsEngine.md) | 多 Agent 任务模型、进程内隔离与 VM 编排 | v0.7.7 |
| [Observability](/docs/CS/AI/LLM/Agent/Product/CcHaha/Observability.md) | 遥测、诊断、哪些模块是 `feature()` 门控占位 | v0.7.7 |
| [Models](/docs/CS/AI/LLM/Agent/Product/CcHaha/Models.md) | 预设目录、托管环境变量与账号登录、effort 与图像生成 | v0.7.7 重写；0.9 差异单列 |
| [Permission](/docs/CS/AI/LLM/Agent/Product/CcHaha/Permission.md) | 六档类型 / 五档可选、三条委派链与审批流 | v0.7.7；v0.9.6 复核结论不变 |
| [Proxy](/docs/CS/AI/LLM/Agent/Product/CcHaha/Proxy.md) | 协议翻译反向代理：七种 apiFormat 的分派、请求/流翻译、云认证与凭证边界 | v0.9.6 |
| [AgentTeams](/docs/CS/AI/LLM/Agent/Product/CcHaha/AgentTeams.md) | 团队工作台、Dynamic Workflow 与画布可视化 | v0.7.7 |
| [ComputerUse](/docs/CS/AI/LLM/Agent/Product/CcHaha/ComputerUse.md) | 桌面操作：原生 agent-desktop 与 Swift cu-helper；Browser Use 第二节 | v0.7.7 + Browser Use 按 v0.9.6 |
| [MCP_Skills](/docs/CS/AI/LLM/Agent/Product/CcHaha/MCP_Skills.md) | 可视化 MCP 管理器、Skill 市场与消费/供给两侧 | v0.7.7 |
| [ScheduledTasks](/docs/CS/AI/LLM/Agent/Product/CcHaha/ScheduledTasks.md) | REPL 调度器与自研 cron，两个独立引擎 | v0.7.7 |
| [RemoteAccess](/docs/CS/AI/LLM/Agent/Product/CcHaha/RemoteAccess.md) | H5 令牌与配对、本地信任模型；远程会话桥与 P2P 直连 | v0.7.7；桥与 P2P 按 v0.9.6 |
| [Integrations](/docs/CS/AI/LLM/Agent/Product/CcHaha/Integrations.md) | 八个 IM 平台与 H5 远控的接法 | v0.7.7；手机端 0.9 改动未纳入 |
| [Pets](/docs/CS/AI/LLM/Agent/Product/CcHaha/Pets.md) | 桌面宠物的窗体、动作与气泡点评 | v0.7.7 |
| [REPL](/docs/CS/AI/LLM/Agent/Product/CcHaha/REPL.md) | 统一命令队列与 drain 时机 | v0.7.7 |
| [Commands](/docs/CS/AI/LLM/Agent/Product/CcHaha/Commands.md) | 三种执行形态、七层来源合并、三道筛选、immediate 快车道与命令族 | v0.9.6 |
| [GenerativeTools](/docs/CS/AI/LLM/Agent/Product/CcHaha/GenerativeTools.md) | 自有生成工具的状态与图像生成 | v0.7.7 |
| [AssistantMode](/docs/CS/AI/LLM/Agent/Product/CcHaha/AssistantMode.md) | Kairos assistant 模式与 Brief 工具 | v0.7.7 |
| [Comparison](/docs/CS/AI/LLM/Agent/Product/CcHaha/Comparison.md) | cc-haha / Claude Code / Codex 三向对照 | v0.7.7 |

底层 agentic loop / hooks / memory / subagents / skills / MCP 机制与 Claude Code 同源，统一交叉链到 [ClaudeCode 家族](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md)，本家族不重写；其中 [Hooks](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Hooks.md) 与 [Subagents](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Subagents.md) 两册对应本家族最常被追问的两块。

## Coverage Boundary

27 册按「跑起来 → 跑一轮 → 看状态 → 接外部」四层铺开，主干能落地；但拿 v0.9.6 的 `src` 树反查，仍有**几块高体量代码没有独立页**，另有几处「有页但只写到一层」。这张表是覆盖边界，免得把「文件数」当成「全覆盖」。体量按非测试文件统计。`src/server/middleware/`、`h5AccessPolicy`、`localAccessAuth`、`publicAccess` 这一组「门」已收进 [SidecarServer](/docs/CS/AI/LLM/Agent/Product/CcHaha/SidecarServer.md)。

### 没有独立页的部分

| 代码块 | 体量 | 是什么 | 建议 |
| :--- | :--- | :--- | :--- |
| `src/ink/` | 100 / 19,998 | 终端 UI 渲染层：Ink 分支 + `termio` + `layout` | 并入 REPL 一节，不单立 |
| `src/tasks/` | 14 / 4,051 | 后台任务运行态：`LocalMainSessionTask` / `stopTask` | 并入 Tools 或 SessionLoop 一节 |
| `src/services/lsp/` | 8 / 2,494 | LSP 客户端、服务实例管理与被动诊断 | 可单立小节（代码理解面） |
| `src/services/PromptSuggestion/` | 3 / 1,838 | 预测式提示（`speculation` / `sdkPushSuggestion`） | 并入 REPL 一节 |
| `src/keybindings/` + `src/vim/` | 15 / 3,197 + 5 / 1,513 | 键位映射与 vim 模式 | 不单立 |
| `src/goals/` | 1 / 260 | goal 状态与「停止后是否继续」策略 | 不单立，并入 SessionLoop |

### 有页但只到一层

| 分册 | 已写到 | 未写到 |
| :--- | :--- | :--- |
| [RemoteAccess](/docs/CS/AI/LLM/Agent/Product/CcHaha/RemoteAccess.md) | H5 令牌与配对、本地信任模型、公网网关；远程会话桥与 P2P 直连（v0.9.6 补） | `replBridge.ts` 的 CCR v2 传输细节、bridge 的权限回调链 |
| [SidecarServer](/docs/CS/AI/LLM/Agent/Product/CcHaha/SidecarServer.md) | 四段门、四档身份、六个令牌、控制面上锁、对外网关的设备模型 | 隧道具体形态（`TunnelGateway` 的实现）、管理员令牌的签发与吊销策略 |
| [MemoryContext](/docs/CS/AI/LLM/Agent/Product/CcHaha/MemoryContext.md) | 文件式 auto memory、四类 frontmatter、turn-end 抽取；团队记忆同步（v0.9.6 补） | `MagicDocs`、`SessionMemory` 与 `contextCollapse` 的边界 |
| [Persistence](/docs/CS/AI/LLM/Agent/Product/CcHaha/Persistence.md) | transcript 落盘、spawn 参数、索引口径 | `traceCapture` 的 trace 索引库（`server/services/localIndex/traceDatabase`） |
| [Models](/docs/CS/AI/LLM/Agent/Product/CcHaha/Models.md) | 预设 → 托管环境变量 → 子进程 | 翻译层本体已单立 [Proxy](/docs/CS/AI/LLM/Agent/Product/CcHaha/Proxy.md) |
| [Tools](/docs/CS/AI/LLM/Agent/Product/CcHaha/Tools.md) | 工具契约、门控组装、并发编排 | 后台任务的运行态（`src/tasks`） |
| [Observability](/docs/CS/AI/LLM/Agent/Product/CcHaha/Observability.md) | 遥测、诊断、`feature()` 门控占位 | trace 捕获与索引（`traceCapture`） |

### 按既有口径不重写的

hooks 事件面（`PreToolUse` / `PostToolUse` / `PostToolUseFailure` / `SessionStart` / `UserPromptSubmit` / `Notification`）在 cc-haha 里是 `utils/hooks.ts`（5,044 行）加 `utils/hooks/` 下 18 个文件，与 Claude Code 同源，按上面那条口径委托给 [ClaudeCode/Hooks](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/Hooks.md)，不重复拆。

## Desktop Feature Map

完整功能地图见官方 [Desktop](https://cchaha.ai/en/desktop) 文档。日常高频能力：

| 能力 | 说明 |
| :--- | :--- |
| 多会话工作台 | 标签页、项目切换、终端入口、会话历史集中管理，Cmd+K 跨所有会话全局搜索 |
| Branch / Worktree 启动 | 选分支并决定用当前工作树或隔离 Worktree |
| 文件级 Diff review | 右侧面板列出本轮改动，逐文件语法高亮 diff，可整轮 undo |
| 内置浏览器预览 | WebContentsView + 沙箱 partition，带 cookie / 登录态 |
| 6 个权限取值，菜单可选 5 档 | 类型里 `dontAsk` 与其余五档并存，但菜单只见 5 项（`dontAsk` 无入口）；危险命令与追问都在 GUI 审批 |
| 可视化 MCP / SubAgent 管理器 | GUI 增删 MCP 服务器（stdio / http / sse，三档 scope）；GUI 创建调优 SubAgent |
| Skill 市场 | ClawHub / SkillHub 双源发现、预览、安装第三方 skill，安装前展示安全报告 |
| 双主题 | white / dark 两套（v0.8.0 起），可跟随系统明暗，旧六套主题配置自动迁移 |
| Computer Use | 截屏 / 点击 / 输入 / 控制桌面应用（需授权） |
| 内置 Browser Use | v0.9.0 起：Workspace 内置浏览器或接系统浏览器，导航、点击、输入、截图、检查 |
| Agent Teams | 桌面 UI 是引擎快照的实时可视化器；引擎侧另有 Dynamic Workflow（模型写 VM 编排脚本派生 subagent） |
| H5 远控 + IM | 手机浏览器扫码继续会话；接入微信 / 飞书 / 钉钉 / Telegram / WhatsApp / QQ / Slack / WeCom |
| 计划任务 | 8 步向导 + 自研 5 字段 cron，headless 执行并留运行日志 |
| 桌面宠物 | 常驻桌面的窗体宠物，跟随 agent 活动切换动作与气泡点评 |
| 供应商与用量 | 多协议接入（含 Gemini / Vertex / Bedrock / Azure 代理）、订阅用量监控与实时 token 速率（v0.9.x） |

## Installation

两种获取方式：

- **桌面安装包**：从 GitHub Releases 下载 macOS / Windows / Linux 安装包。未签名安装包会被系统拦截，需按官方安装指南放行（「Run anyway」）。
- **从源码启动 CLI**（用于调试底层引擎或本地开发）：

```bash
git clone https://github.com/NanmiCoder/cc-haha
cd cc-haha
bun install
cp .env.example .env
./bin/claude-haha
```

桌面端首次启动后，在 Settings 配置模型供应商、API Key 与默认模型，选择项目目录与 Git 分支即可开始使用多会话工作台。

## Common Issues

- **安装包被系统拦截**：未签名，按官方安装指南选择「Run anyway」放行。
- **连不上模型**：检查 Settings 里供应商 / API Key / 默认模型是否配置；本地模型确认 LM Studio / Ollama 已启动并暴露端口。
- **本地服务启动慢 / 提示仍在启动**：大索引重建时 `ElectronServerRuntime` 不会因启动超时杀掉 sidecar，点「重试」会继续探测同一个进程；源码里 `Bun.serve` 先 bind、索引后置就是为了避免健康探测误判。
- **ACP 会话起不来**：`antigravityAcp.ts` 的报错文案直接写着解法——先在服务器那台机器执行 `agy acp --login` 登录，再重试。
- **内核机制问题**（agentic loop / hooks / memory / subagents）：这些与 Claude Code 同源，先查 [ClaudeCode 家族](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) 对应分册。
- **找不到上下文检查工具**：`src/tools/CtxInspectTool/CtxInspectTool.ts` 在公开版是 `@generated stub`，由 `scan-missing-imports` 生成的 ant-internal `feature()` 占位，DCE 后不执行——cc-haha 无特有上下文工具。

## Not Verified

- ACP 会话与 CLI 会话**混跑**时的表现未实测：端口、令牌、内存与 Agent Teams 成员派发的相互影响只读了注册与映射代码，没跑并发。
- 「索引复用已验证只读摘要」一句来自 release notes 的措辞，`localIndexCoordinator` 里「已验证」的具体校验条件只读到注释级描述，未逐行确认。
- 四个上游翻译层只核到文件存在（`geminiEndpoint`、`geminiStreamToAnthropic`、`bedrockConverseToAnthropic`、`anthropicToBedrockConverse` 等），字段级等价性未逐段比对。
- 主题迁移的运行时效果未验证：只确认 `THEME_MODES` 已收敛为两项、旧 id 仍出现在迁移测试里。
- 图 1 里「五类入口共用一份状态」是按代码路径归纳的，H5 / 手机 / IM 在真机上的重连语义归 [Integrations](/docs/CS/AI/LLM/Agent/Product/CcHaha/Integrations.md) 与 [RemoteAccess](/docs/CS/AI/LLM/Agent/Product/CcHaha/RemoteAccess.md) 管，本页不重复取证。

## Links

- [ClaudeCode 家族](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md)
- [AI 总纲](/docs/CS/AI/AI.md)
- [LLM Agent 理论](/docs/CS/AI/LLM/Agent/Theory/Agent.md)
- [MCP 协议](/docs/CS/AI/LLM/Protocol/MCP.md)
- [Codex](/docs/CS/AI/Codex/Codex.md)
- [Agent 产品索引](/docs/CS/AI/LLM/Agent/README.md)

## References

- [cc-haha 官网](https://cchaha.ai/)
- [NanmiCoder/cc-haha GitHub](https://github.com/NanmiCoder/cc-haha)
- [cc-haha v0.9.6 release](https://github.com/NanmiCoder/cc-haha/releases/tag/v0.9.6)
- [cc-haha v0.8.0 release](https://github.com/NanmiCoder/cc-haha/releases/tag/v0.8.0)
- [cc-haha v0.7.7 release notes](https://github.com/NanmiCoder/cc-haha/blob/v0.7.7/release-notes/v0.7.7.md)
- [desktop/sidecars/claude-sidecar.ts](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/desktop/sidecars/claude-sidecar.ts)
- [src/server/index.ts](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/index.ts)
- [src/server/services/antigravityAcp.ts](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/services/antigravityAcp.ts)
