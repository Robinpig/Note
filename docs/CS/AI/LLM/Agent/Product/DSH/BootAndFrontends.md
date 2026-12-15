## Introduction

> [!NOTE]
>
> 版本基线：**v0.2.2-rc.3**（tag `dsh-v0.2.2-rc.3`，commit `38a6a5c`，2026-11-13 发布）。本页源码片段逐字取自该 tag，结论只对该版本成立。

DSH 的 Web、headless、SDK、ACP、Desktop 不是五套程序，而是**同一个 `dsh` launcher + 同一套 Cordis/Loader，叠加不同 profile patch** 得到的表示层。前端是薄壳：它把外部协议翻译成对同一棵插件树上 `ctx.agents` / `ctx.llm` / `ctx.sessions` 的调用，自己不含 agent 逻辑。

理解这一页只需回答三个问题：**一个命令行怎么变成五种形态**（profile 与 patch）、**前端怎么拿到状态与控制**（事件白名单与 remote 调用）、**桌面和 SDK 为什么不算新运行时**（同一棵插件树）。一句话主张：**五种形态共用一个 launcher 和一棵插件树，差异只压在 transport 层；前端是协议薄壳，不是第二套 agent 实现。**
## Mechanism at a Glance

![启动与前端 · 一个 launcher 四种表示层](img/launch-and-frontends.svg)

命令行选 profile → patch 叠加 → Loader 挂载 → host 核心 → gateway 推给四种表示层；前端的 remote 调用再回到 host。下面按这条链依次拆开。

## Profile Selection and Bundle Composition

先回答第一问：profile 怎样选 bundle、patch 按什么顺序叠加。

`dsh <name>` 是 `--profile <name>` 的语法糖（`plugin` 是保留名）；CLI 解析后按 mode 分发到 `runProfile`（`apps/cli/src/args.ts`、`apps/cli/src/bin.ts`）：

```ts
    const expanded = first !== undefined && !first.startsWith('-') && first !== 'plugin'
      ? ['--profile', ...argv]
      : argv
    program.parse(expanded, { from: 'user' })
```

```ts
  switch (invocation.mode) {
    case 'profile': {
      const { runProfile } = await import('./profile-boot.ts')
```

内置 profile 是一张 bundle 组合表（`packages/util/official-bundles/src/bundles.ts`）：

```ts
export const PROFILE_TEMPLATES: Record<string, ProfileTemplate> = {
  acp: { bundles: ['@deepseek-ai/dsh-base', '@deepseek-ai/dsh-acp-app'] },
  web: { bundles: ['@deepseek-ai/dsh-base', '@deepseek-ai/dsh-web-app'] },
  headless: { bundles: ['@deepseek-ai/dsh-base', '@deepseek-ai/dsh-headless'] },
  sdk: { bundles: ['@deepseek-ai/dsh-base', '@deepseek-ai/dsh-sdk-app'] },
  'sdk-minimal': { bundles: ['@deepseek-ai/dsh-sdk-minimal'] },
}
```

`dsh-base` 是 web/headless/sdk/acp 共享的第一层（模型适配器、工具、持久化、沙箱与审批策略、设置、凭证、遥测）；`sdk-minimal` 是刻意例外。层叠加顺序（`packages/boot/app-boot/src/profile-context.ts`）：

```ts
  const patches = structuredClone([
    ...readBundlePatches(binName, context, initialProfile),
    ...(initialProfile?.patches ?? loadOptionalPatches(binName, context.patchPath) ?? []),
    ...(loadOptionalPatches(binName, join(context.home, PROFILE_PATCH_FILENAME)) ?? []),
    ...context.overlays,
  ])
```

patch 按 id 定位后逐键覆盖（`target[key] = value`，其中 `config` 键整体替换），不做深合并。HMR 用三层开关控制：base 默认启用（仅配置重载），headless/sdk/acp 显式 `disabled: true`，web 另挂 `client-hmr`；是否挂 HMR 还决定插件安装能否即时生效（`plugin-manager.reload` 有 HMR 才走 `hmr.reconcileProfile`，否则重启时重组合）。

boot 驱动 Loader 挂载根 `cordis:include` 并等整棵树 settle 后审计激活（`packages/boot/app-boot/src/index.ts`）：

```ts
    await ctx.plugin(Loader)
    await prepare?.(ctx)
    stage = 'plugin tree failed to load'
    await mountRootInclude(ctx, absoluteConfigPath, patches, bareModuleBaseUrl, binName)
    await ctx.get('loader')?.await()
    if (ctx.get('loader') === undefined) return ctx
    await auditStartupEntries(ctx, binName)
```

## Web: Remote Events and Session Follow

接着回答第二问：前端如何拿到事件流、控制又落在哪里。

host 侧把 Cordis 事件（含 `api-session/*`）压入一个队列，通过 typert-gateway 的 `$events` 流推给 browser（`packages/api/remotes/src/index.ts`、`packages/api/gateway/src/index.ts`）：

```ts
  private async *openRemoteEvents(payload, signal, peer) {
    // ... validate empty args, resolve remoteEvents registration
    const client: RemoteEventClient = { peer, id: clientId, queue: new RemoteEventQueue(), signal: lifetime, ... }
    this.remoteEventClients.set(clientId, client)
    try {
      yield { ...REMOTE_EVENT_STREAM_READY, clientId, host: registration.host }
      yield* client.queue.iterate(lifetime)
    } finally {
      this.removeRemoteEventClient(client)
    }
  }
```

前端可见事件是显式白名单（`packages/api/remotes/src/remote-events.ts`），每项声明分派模式与资源访问——这是"前端只读"的类型层保证：

```ts
export const API_REMOTE_FORWARDED_EVENTS = [
  { event: 'agent-preset/selected', mode: 'emit' },
  { event: 'approval/request', mode: 'waterfall' },
  { event: 'api-session/activity', mode: 'emit', resources: { session: (sessionId): SessionId => sessionId } },
  // ...
] as const satisfies readonly TypertForwardableEventEntry[]
```

client 侧 `pumpEvents` 只读帧 → 在本地 Cordis 上 `parallel`/`waterfall` 派发，没有 agent 实例、没有 prompt 组装（`packages/api/gateway/src/client/remote-events.ts`）。真正的控制在 host 侧 session-controller：

```ts
        if (request.mode === 'steer') agent.steer(message)
        else agent.followup(message)
```

durable log 与 live 帧接成一条 seq 轴（`packages/api/session-controller/src/client/transport.ts`）：`SessionEventStream.follow()` 先收 `snapshot`（durable 基线）、再收 `entry`（durable 追加）与 `assistant-stream`（client-only 瞬时帧，走 notification、**不推进 durable cursor**）；`follows: (l,r) => r === l + 1` 强制 seq 连续，断流由 `RemoteJournalStream.readPage` 补洞。

WebSocket upgrade 的注册要等 `appReady`——重启中的 Host 不接受流（`packages/api/gateway/src/index.ts`）。

## SDK and ACP: stdio Presentation Adapters

再回答表示层：SDK 与 ACP 怎样把 stdio 变成协议信道。

SDK server 把 stdin 接进 JSON-RPC transport，`initialize` 是 readiness 边界——等到整棵 Loader 树稳定才宣告就绪（`packages/sdk/server/src/index.ts`）：

```ts
    if (method === 'initialize') {
      await ctx.get('loader')?.await()
    }
    const result = await server.handleRequest(method, params)
    if (method === 'shutdown') {
      setImmediate(() => { void disposeAndExit() })
    }
```

`session/event` → `session.event` 通知就是 SDK 的 session follow（`packages/sdk/server/src/server.ts`）：

```ts
    this.disposers.push(ctx.on('session/event', (session, event) => {
      const payload: SessionEventNotification = { sessionId: String(session.id), event }
      this.transport.notify('session.event', payload)
    }))
```

ACP server 用 `AgentSideConnection` 注册标准 ACP v1 方法，走 stdio NDJSON（`packages/acp/acp/src/index.ts`）：

```ts
  const app = createAcpAgentApp({ name: 'deepseek-harness-acp' })
    .onRequest(methods.agent.initialize, ({ params }) => implementation.initialize(params))
    .onRequest(methods.agent.session.new, ({ params, signal }) => implementation.newSession(params, signal))
    .onRequest(methods.agent.session.prompt, ({ params, signal }) => implementation.prompt(params, signal))
    .onNotification(methods.agent.session.cancel, ({ params }) => implementation.cancel(params))
```

stdout 是协议信道，不是日志——任何 stdout logger 都会破坏 JSON-RPC/NDJSON 帧。

## Desktop: Electron Host Running a Web Profile

最后回答桌面形态：Electron 为什么只是 web profile 的一层壳。

Electron 主进程 spawn `dsh-desktop-host/lib/index.js`，host 用 `runProfile({ profile: 'desktop' })` 拉起的**仍是 web-app 那棵插件图**（`apps/desktop/src/host-process.ts`、`apps/desktop-host/src/index.ts`）：

```ts
  const application = runProfile({
    environment: loadLayeredEnv('dsh'),
    profile: 'desktop',
    resolvedProfile: { profile, installAnchor },
    patchFiles: [],
    args: ['--no-open', '--host', '127.0.0.1', '--port', '0'],
  })
```

ready 后把认证 URL 与 boot injections 通过 IPC 回传 Electron；浏览器加载的还是同一个 SPA 入口 `AppWebEntry`，Desktop 只是多一道 boot gate（`apps/web/src/main.ts`）。CLI 的 `rejectElectronProfile` 显式拒绝 `dsh --profile desktop`——管理 desktop 插件要走 Electron 内置 CLI 转发。

## Common Misconceptions

| 容易以为 | 源码事实 |
| --- | --- |
| browser client 里有 `ctx.agents` | 没有；`create/steer/followup` 全在 host 侧 `api/session-controller`，前端只发 typed remote 调用 |
| `sdk-minimal` 是更薄的 sdk | 它是唯一不叠 `dsh-base` 的单 bundle profile，自带一整棵显式最小树 |
| Python SDK 有独立运行器 | 没有；`runtime-bootstrap.mjs` 直接 import Node CLI 的 `runCli`，只是多传 `--profile sdk` |
| stdout 可以打日志 | SDK / ACP 下 stdout 是协议信道，任何 stdout logger 都会破坏 JSON-RPC / NDJSON 帧 |

## Why This Shape

前面回答"是什么"，这一节回答"为什么只能这样"。每条都是一次取舍。

1. **前端是协议薄壳**：Web、SDK、ACP、Desktop 共用同一棵插件树，差异压在 transport 层。代价是协议适配要逐种实现；收益是 agent 逻辑只有一份，browser client 甚至没有 `ctx.agents`。
2. **profile 与 preset 正交**：profile 决定进程叠哪些 bundle（进程轴），agent preset 决定会话内挂哪棵 agent realm（会话轴）。代价是要区分两套组合语义；收益是同一 Web 进程能服务不同 preset 的会话，无需重启。
3. **patch 逐键覆盖、`config` 整体替换**：每层只声明自己拥有的完整值。代价是 override 一个键也要重述整段 `config`；收益是可预测、可审计，装配结果可用 `--dump-config` 直接检查。
4. **前端可见事件白名单**：每项声明分派模式与资源访问。代价是新增事件要显式登记；收益是"前端只读"由类型层保证，而不是靠运行时约定。

## Corrections

> [!WARNING]
>
> `sdk-minimal` 是唯一不叠 `dsh-base` 的 profile，自带一整棵显式最小树，不是更薄的 sdk。Python SDK 没有独立运行器，`runtime-bootstrap.mjs` 直接 import Node CLI 的 `runCli`，客户端只是多传 `--profile sdk`。另外 stdout 在 SDK / ACP 下是协议信道，任何 stdout logger 都会破坏帧。

## Links

- [DSH 主入口](/docs/CS/AI/LLM/Agent/Product/DSH/DSH.md)
- [DSH Cordis 微内核](/docs/CS/AI/LLM/Agent/Product/DSH/Cordis.md)
- [DSH Session & Persistence](/docs/CS/AI/LLM/Agent/Product/DSH/SessionPersistence.md)
- [DSH Agent Loop](/docs/CS/AI/LLM/Agent/Product/DSH/AgentLoop.md)
- [Agent Client Protocol](/docs/CS/AI/LLM/Protocol/MCP.md)

## References

1. [deepseek-ai/deepseek-harness（v0.2.2-rc.3）apps/cli](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.2.2-rc.3/apps/cli)
2. [架构文档 — Profiles and bundles / Application launch / Desktop](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/architecture.md)
3. [packages/boot/app-boot](https://github.com/deepseek-ai/deepseek-harness/tree/dsh-v0.2.2-rc.3/packages/boot/app-boot)
