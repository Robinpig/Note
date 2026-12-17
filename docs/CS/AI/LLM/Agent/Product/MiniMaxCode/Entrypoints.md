## Introduction

`mcode`、`mcode exec`、`mcode acp` 表面上三个命令，实际是同一条 CLI 分发树的三个分支，最终落到**同一个进程内 runtime**。这一篇讲从敲下命令到拿到 `CliService` 的这段启动链路——为什么它刻意不走 HTTP/RPC、什么是 embedded host、以及 CliService 到底是个什么东西。三种前端形态各自的协议细节见 [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md)。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- 真正的 CLI 构建入口是 `packages/tui/src/cli/program.ts`，`index.ts` 只是先做 dataDir/prefix 更新再动态 import。
- `createEmbeddedRuntimeHost()` 里有一道硬闸：`MAVIS_LOCAL_RUNTIME_V2_FORCE_LEGACY=1` 会直接抛错——**legacy fallback 被显式禁用**。
- `CliService` 只是一个持有 applications 的门面，注释写明「call local Application directly, without HTTP or RPC envelopes」。

## The Dispatch Tree

`runTuiCli()` 用 `createTuiProgram()` 建一个 `commander` 程序。根命令 `.action()` 走交互式，子命令 `exec` / `acp` 各自绑定 runner。三条分支共用一个 `createTuiRuntime()`，只把 `surface` 设为默认 / `headless` / `acp`：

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

program.hook('preAction', (_program, actionCommand) => {
  rejectUnsupportedSystemPromptOptions(actionCommand);
  activeLane = (options.resolveLane ?? resolveTuiManagedBackendLane)(
    program.opts<{ lane?: string }>().lane,
  );
});
```

`preAction` hook 还承担一件容易被忽略的事：解析 `lane`（后端通道选择），并把它注入所有后续 request。此外还有 `init` 子命令——它把 `/init` 作为 initialPrompt 传给交互式 TUI，让 Runtime init Skill 生成 `AGENTS.md`。

## The Embedded Host

`createEmbeddedRuntimeHost()` 是「CLI 与运行时之间的桥」。它固定了一组产品级配置，再等 host ready：

```javascript
export async function createEmbeddedRuntimeHost(
  options: EmbeddedRuntimeHostOptions,
  factory: EmbeddedRuntimeHostFactory = createLocalRuntimeHostV2,
): Promise<EmbeddedRuntimeHost> {
  if (process.env.MAVIS_LOCAL_RUNTIME_V2_FORCE_LEGACY === '1') {
    throw new Error(
      'Minimax Code embedded Runtime requires the local-runtime-v2 front door; legacy fallback is disabled.',
    );
  }
  const { productCapabilities, ...runtimeOptions } = options;
  const configGetter = runtimeOptions.configGetter ?? getDefaultLocalRuntimeConfig;
  const host = await factory({
    ...runtimeOptions,
    reviewPromptDir: runtimeOptions.reviewPromptDir ?? resolveTuiReviewPromptDir(),
    configGetter: () =>
      projectEmbeddedRuntimeConfig(
        configGetter(),
        resolveMcodeBuildIdentity(),
        productCapabilities?.mcodeTools === true,
      ),
    runtimeOwnerKind: 'tui',
    runtimeMode: 'clean',
    legacyOpencodeEnabled: false,
    enableLiveMcp: true,
    capabilityProfile: 'cli',
    isContextWindowUsageEnabled: () => true,
    capabilities: { ...runtimeOptions.capabilities, cliEmbedded: true },
  });
  // ... await host.ready; assert host.cliService; ensureBuiltinAgents() ...
}
```

注意 `productCapabilities.mcodeTools`：TUI 拥有 Matrix 工具能力，但不暴露桌面端的 Memory 关系体验，所以产品天花板在 embedded host 里投影，而不是交给用户配置。`legacyOpencodeEnabled: false` 也说明老 opencode 兼容层在这条路径上被关掉。

`runtimeOwnerKind: 'tui'` + `cliEmbedded: true` 这两个标记还有个作用：`isV2RuntimeOwner()` 靠它们判定 host 拥有 V2 runtime，后续 `TuiRuntimeAdapter` 才能正当地持有它。

## How CliService Is Obtained

`local-runtime-v2` 的 `createLocalRuntimeHostV2()` → `initializeOwnerRuntime()` → `createStartedHost()` 在 owner runtime 存在时创建 CliService：

```typescript
function createStartedHost(
  v1: V1CreatedLocalRuntimeHost,
  ownerRuntime: InitializedOwnerRuntime | undefined,
  ready: Promise<void>,
): CreatedLocalRuntimeHost {
  const cliService = ownerRuntime ? createCliService(ownerRuntime.services) : undefined;
  return {
    ...v1,
    ...(ownerRuntime ? { application: ownerRuntime.services.application } : {}),
    ...(cliService ? { cliService } : {}),
    apiHost: v1.apiHost,
    ready,
    // ...
  };
}
```

`createCliService()` 就是 `new CliService(options)`。CliService 自己是个极薄的门面：

```typescript
/** In-process CLI entry point: call local Application directly, without HTTP or RPC envelopes. */
export class CliService {
  constructor(private readonly options: CliServiceOptions) {}

  listSessions(req: ListSessionsReq, ctx: ProcessLocalContext = {}): Promise<ListSessionsResp> {
    return this.options.applications.session.query.listSessions(ctx, req);
  }
  // createSession / configureSessionMcpServers / getSession / sendMessage / watchEvents ...
}
```

方法覆盖 session 查询与生命周期、`sendMessage` / `resumeSession` / `abortSession` / `steerSession`、`watchEvents` 以及 `requireCapability()` 能力探测。它是三种前端形态真正共享的东西——TUI 经 `TuiRuntimeAdapter` 持有一个，headless 与 ACP 的 runtime 也各自拿到一个。

从 `CliService.sendMessage` 往后就进入 [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md) 描述的 `LocalAgentHost.run()` 了。

## Links

- [入口与运行时](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Entrypoints.md)
- [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md)
- [Session 与 Turn](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SessionAndTurn.md)
- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [插件系统](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/PluginSystem.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [packages/tui/src/cli/program.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/cli/program.ts)
- [packages/tui/src/runtime/embedded-host.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/runtime/embedded-host.ts)
- [packages/local-runtime-v2/src/local/cli-service.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/local/cli-service.ts)
- [packages/local-runtime-v2/src/runtime.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/runtime.ts)
