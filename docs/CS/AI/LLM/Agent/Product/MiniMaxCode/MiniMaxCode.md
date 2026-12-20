## Introduction

MiniMax Code 是 MiniMax 开源的**终端编码 Agent**（CLI 核心，MIT 协议，TypeScript 单仓）。它把一个自然语言请求变成多轮「模型推理 → 工具执行 → 结果回填」的闭环：模型在同一轮里反复读文件、改代码、跑测试，由 Harness 负责拼装每轮输入、执行工具、持久化历史，并把跨轮状态交给 Session。仓库是 pnpm workspace 单仓，`packages/` 下有 16 个一方包，运行时主体是 `local-runtime-v2`，前端在 `tui`，Pi 系 agent 内核 vendored 在 `third_party/pi-mono`。

> 版本基线：v0.7.2（tag，commit `c6c7f28`；本地 `E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- **三个入口共用同一个进程内 runtime**：交互式 `mcode`、脚本用 `mcode exec`、编辑器接入的 `mcode acp` 都经 `CliService` 直接调本地 Application，**不走任何 HTTP/RPC 信封**，也不经过桌面端 HTTP 服务。
- **模型这一轮看到的工具描述被「版本租约」钉住**：插件中途更新不会把当前 Turn 的能力偷偷换成新版本——捕获视图与登记在途执行是同一个同步临界区，新版本只给后续 Turn 用。
- **工具返回 ≠ 结果已被确认**：结果必须先经 canonical history 的 durable mutation + 同 lane 回读，等到必需的状态投影完成才回 ack；进程若在提交前退出，磁盘文件与恢复出的历史可能对不上。
- **v2 沙箱默认只注册 macOS 一个后端**：`SandboxBackendId` 的类型字面量只有 `'srt-macos'`，Windows/Linux 默认不启用沙箱。
- **TUI 不是 React Ink**：渲染引擎是从 Pi fork 来的快照（`engine/`），产品代码只允许从 `public.ts` 导入。

## What MiniMax Code Is

它的边界可以这样划：

- **输入端**：三种 CLI 入口、会话配置、MCP 工具、插件与 Skill、`AGENTS.md` 之类的仓库指令、以及用户在任务中途的 steer 消息。
- **处理端**：`LocalAgentHost` 编排的 Turn——取租约栅栏、装配能力、准备环境、驱动 Pi 的模型-工具循环、收尾提交终态。跨轮状态由 Session 系统持有。
- **输出端**：模型回复、工具结果、运行时事件流（`mcode exec` 的 JSONL / ACP 的 sessionUpdate）、落盘的 canonical history 与可恢复会话。

三种前端形态的启动链路见 [入口与运行时](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Entrypoints.md)，协议与渲染实现见 [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md)；插件、Skill 与两套 hook 体系见 [插件系统](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/PluginSystem.md)；权限之外的 OS 级强制见 [沙箱](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Sandbox.md)。

为什么拆成这么多包？因为「让模型能干活」这件事被分成了几个**互相独立、各自有失败语义**的问题：能力何时生效（`agent-runtime` 的 Registry + `turn-capability-lifecycle`）、输入怎么塞进窗口（`context-manager` + compaction）、操作能不能执行（工具控制链 + 权限 + 沙箱）、结果算不算落定（committed-history writer）、子任务的结果算不算被用掉（background-task）。这些机制的详细实现分别在 [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)、[上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md)、[工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)、[历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md) 与 [多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md) 里展开。

## Architecture

### Layered Architecture

```dot
digraph MiniMaxCodeArch {
  rankdir=TB;
  node [shape=box, style=rounded];

  subgraph cluster_entry {
    label="入口层 / Frontends（三种形态，同一 runtime）";
    tui [label="mcode (TUI)\nPi TUI 引擎 fork"];
    exec [label="mcode exec\nheadless / JSONL"];
    acp [label="mcode acp\nAgent Client Protocol"];
  }

  subgraph cluster_cli {
    label="CLI 门面 / packages/tui + local-runtime-v2";
    program [label="createTuiProgram (commander)\n三条命令分发"];
    embed [label="createEmbeddedRuntimeHost()\nruntimeOwnerKind=tui / cliEmbedded"];
    svc [label="CliService\nin-process 直调 Application"];
  }

  subgraph cluster_host {
    label="Turn 编排 / LocalAgentHost（v2 核心）";
    lease [label="TurnController lease fence\n身份/signal/phase"];
    cap [label="turn capability lifecycle\n版本租约 + 临界区"];
    runner [label="PiTurnRunner\n每 Turn 新建 Agent/EventBridge"];
  }

  subgraph cluster_runtime {
    label="Agent 运行时 / agent-runtime + agent-core";
    reg [label="Registry\n扩展 SPI / 同步快照"];
    pi [label="pi-mono Agent loop\n(third_party vendored)"];
  }

  subgraph cluster_mech {
    label="横切机制 / 各自有提交语义";
    ctx [label="上下文压缩\n预算 / archiver / checkpoint"];
    tool [label="工具控制链\n去重 / 权限 / tool_ref"];
    hist [label="committed-history writer\ndurable + replay"];
    bg [label="background task\ndeliveredAt 消费闩锁"];
  }

  tui -> program;
  exec -> program;
  acp -> program;
  program -> embed [label="建 host 并 await ready"];
  embed -> svc [label="取 cliService"];
  svc -> lease [label="sendMessage → Turn"];
  lease -> cap [label="acquire/release"];
  cap -> reg [label="assembleTurn"];
  lease -> runner;
  runner -> pi [label="runTurn 驱动 loop"];
  runner -> ctx;
  runner -> tool;
  tool -> hist [label="提交结果"];
  runner -> bg [label="子任务"];
}
```

### One Host, Three Frontends

三种入口是同一条分发链的三个分支：`index.ts` 的 `main()` → `runTuiCli()` → `createTuiProgram()`（基于 `commander`）。根命令的 `.action()` 走交互式 TUI，子命令 `exec` 走 headless，`acp` 走 ACP server。三者都调用同一个 `createTuiRuntime()`，只把 `surface` 分别设为默认 / `headless` / `acp`。

```javascript
const program = applyInteractiveCliContract(
  new Command()
    .name('mcode')
    .description('Minimax Code — terminal coding agent')
    .version(options.version)
    .enablePositionalOptions(),
  { allowStartupEnvironmentSelection: options.allowStartupEnvironmentSelection },
).action((prompt: string | undefined, commandOptions: RawTuiInteractiveOptions) =>
  options.launchTui(withLane(resolveInteractiveLaunchRequest(prompt, commandOptions))),
);
// ...
const exec = program.command('exec').description('Run one prompt without starting the TUI');
// ...
const acp = applySystemPromptCliOptions(
  program
    .command('acp')
    .description('Run MiniMax Code as an Agent Client Protocol server over stdio'),
)
```

关键在于「嵌入式 runtime」这一步。`createEmbeddedRuntimeHost()` 构造本地 host，固定 `runtimeOwnerKind: 'tui'`、`runtimeMode: 'clean'`、`capabilityProfile: 'cli'`、`cliEmbedded: true`，等 `host.ready` 后断言 `cliService` 存在：

```javascript
const host = await factory({
  ...runtimeOptions,
  runtimeOwnerKind: 'tui',
  runtimeMode: 'clean',
  legacyOpencodeEnabled: false,
  enableLiveMcp: true,
  capabilityProfile: 'cli',
  isContextWindowUsageEnabled: () => true,
  capabilities: {
    ...runtimeOptions.capabilities,
    cliEmbedded: true,
  },
});
try {
  await host.ready;
  if (!host.cliService) {
    throw new Error('Minimax Code embedded Runtime does not expose CliService.');
  }
  await host.apiHost.ensureBuiltinAgents();
  return host as EmbeddedRuntimeHost;
}
```

而 `CliService` 自己就是「进程内 CLI 入口」的直白实现——一个持有 applications 的门面，没有 HTTP/RPC 包装：

```javascript
/** In-process CLI entry point: call local Application directly, without HTTP or RPC envelopes. */
export class CliService {
  constructor(private readonly options: CliServiceOptions) {}

  listSessions(
    req: ListSessionsReq,
    ctx: ProcessLocalContext = {},
  ): Promise<ListSessionsResp> {
    return this.options.applications.session.query.listSessions(ctx, req);
  }
  // ...
}
```

三种前端形态各自的协议细节见 [入口与运行时](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Entrypoints.md) 与 [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md)。

### The Turn Is the Unit of Work

`LocalAgentHost.run()` 是一个「有序、fail-closed」的适配器。一个 Turn 从租约栅栏开始，到能力获取、环境准备、运行时装配、执行、收尾，能力租约严格包住整个 Turn：

```javascript
async run(input: AgentHostRunInput): Promise<AgentHostTurnOutcome> {
  const lease = captureAcceptedTurnLease(readUnknownProperty(input, 'lease'));
  const control = scopeTurnControl(this.dependencies, lease);
  let context = createBaseAgentEventContext({ lease });
  // ...
  try {
    // ...
    capabilityLease = turnCapabilities
      ? await observeAgentTurnSetupStage(
          this.dependencies.logger, setupLogContext, 'capability_acquisition',
          () => turnCapabilities.acquire({
            sessionId: acceptedInput.lease.sessionId,
            turnId: acceptedInput.lease.turnId,
            signal: acceptedInput.lease.signal,
          }),
        )
      : undefined;
    const prepared = await this.preflight.prepare(acceptedInput, capabilityLease?.capabilities);
    const assembly = await observeAgentTurnSetupStage(
      this.dependencies.logger, setupLogContext, 'runtime_assembly',
      () => capabilityLease?.capabilities
        ? this.dependencies.agentRuntimes.normal.assembleTurn(
            prepared.assemblyContext, capabilityLease.capabilities)
        : this.dependencies.agentRuntimes.normal.assembleTurn(prepared.assemblyContext),
    );
    // ... turn_start handlers ...
    return await this.execute({ ...acceptedInput, session: preflight.session }, { /* ... */ });
  } finally {
    capabilityLease?.release();
  }
}
```

一个 Session 可以跨多个 Turn，一个 Turn 内又可以有多轮模型请求。`PiTurnRunner` 的类注释直接点明它的复用边界：

```javascript
/**
 * `PiTurnRunner` — assemble pi-coding-agent's runtime for a single turn
 * and bridge its event stream into canonical `RuntimeEvent`s.
 *
 * `PiTurnRunner` is reusable across sessions, but every call to
 * {@link runTurn} constructs a fresh Agent, EventBridge, event queue and
 * history cursor. Per-turn state stays inside the turn object created by
 * `newTurn(...)`; the class only owns process-level defaults.
 */
```

这套生命周期、租约与终态确认的完整顺序见 [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)。

## Version Evolution

官方技术博客 [MiniMax Code Is Open Source: Inside the Harness Behind a Coding Agent](https://code.minimax.io/docs/techblog/minimax-code-harness) 写于 v0.4.12 开源时（2026-09-18），本文以 v0.7.2 源码为准。博客描述的机制方向仍成立，但实现类/常量名不少已细化——例如「revisioned capability view」实际是 `AgentHostTurnCapabilityView`，「version lease」实际由 `AgentHostTurnCapabilityLifecycle` 与 `PluginCapabilityGenerationRegistry` 共同实现，「local footprint measurer」实际是 `createLocalContextFootprintMeasurer`。凡本文给出的标识符都经 v0.7.2 源码核实。

## Links

- [入口与运行时](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Entrypoints.md)
- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [上下文压缩](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ContextCompaction.md)
- [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)
- [历史提交](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/HistoryCommit.md)

## References

- [MiniMax Code Is Open Source: Inside the Harness Behind a Coding Agent](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [MiniMax-AI/minimax-code (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/tree/v0.7.2)
- [packages/tui/src/cli/program.ts](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/cli/program.ts)
- [packages/tui/src/runtime/embedded-host.ts](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/runtime/embedded-host.ts)
- [packages/local-runtime-v2/src/local/cli-service.ts](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/local/cli-service.ts)
- [packages/local-runtime-v2/src/service/turn-system/agent-host/local-agent-host.ts](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/turn-system/agent-host/local-agent-host.ts)
