## Introduction

`mcode` 有三种前端形态：交互式 TUI、无头 `exec`、ACP server `acp`。它们不是三套引擎，而是同一个 in-process runtime 的三种「表面」（surface）。这篇讲三种形态各自的协议与渲染实现，共用的入口分发与 embedded host 见 [入口与运行时](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Entrypoints.md)。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- TUI 渲染引擎是从 Pi fork 的快照（上游 `@earendil-works/pi-tui` 0.84.2），**不是 React Ink**，产品代码只允许从 `engine/public.ts` 导入。
- `packages/code-acp` 只是个 48 行的 launcher，不含任何 ACP 协议实现——实现在 `tui/src/acp`。
- `mcode exec` 的结构化输出有稳定契约（`schemaVersion: 1`、`type: 'exec.result'`），`--output-schema` 用 Ajv 校验。

## TUI: A Forked Pi Engine

`src/index.ts` 的 `main()` 配置 dataDir、执行 prefix 更新，然后动态 `import('./cli/main.js')` → `runTuiCli` → `createTuiProgram`。默认 action 经 `launchTui()` 创建 runtime（`surface: 'tui'`）并 `createTuiApp(...)` 后 `start()`。目录分工：`application/` 是 turn 协调与交互 turn 交付，`host/` 是本机能力（键位、设置、剪贴板、外部编辑器、transcript 导出），`tui/` 是前端组合（controller + state/store + shell/transcript/renderer）。

引擎的 provenance 写在 `engine/UPSTREAM.md`：

```markdown
# MCode TUI Engine fork baseline

- Upstream repository: https://github.com/earendil-works/pi.git
- Upstream source: `packages/tui/src`
- Upstream ref: `main`
- Upstream commit: `836aee6d38f60428ab6bd2679f93dce43a55dab3`
- Upstream package version: `0.84.2`

The engine is compiled by the MCode package and is the only terminal/input/render foundation used by
the product startup path. Product code may only import `public.ts`; direct imports into
implementation files are forbidden.
```

`McodeInteractiveRenderer` 在 `TuiMainScreen`（regular）与 `TuiAltScreen`（fullscreen）间切换，用 `createActiveTuiReference` 的 Proxy 让已持有的 UI 引用切换后仍指向当前 renderer。子 Agent 的任务面板按 session 树收集，见 [多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md)。

## Headless: A Stable Contract

`mcode exec` 的 stdin 提交：`--input -` 时 `readTuiStdinToEnd()` 用 `process.stdin` 的 async iterator 读完所有 chunk 再 `Buffer.concat(...).toString('utf8')`。`--input-format json` 接受 JSON 字符串或 `{prompt: string}` 对象。`--permission ask` 在 headless 被拒绝。

输出契约 `ExecResult` 是稳定的：

```typescript
/** Stable public result emitted by mcode exec. */
export interface ExecResult {
  readonly schemaVersion: 1;
  readonly type: 'exec.result';
  readonly runId: string;
  readonly sessionId: string;
  readonly turnId: string;
  readonly status: ExecResultStatus;
  readonly output?: unknown;
  readonly error?: ExecError;
  readonly model?: ExecModelIdentity;
  readonly usage?: ExecTokenUsage;
  readonly usageSource?: ExecUsageSource;
  readonly usageIncomplete?: boolean;
  readonly durationMs: number;
}
```

`--output-format` 支持 `text | json | stream-json`：`stream-json` 由 `createHeadlessOutputEncoder()` 逐行 `JSON.stringify(event) + '\n'`，事件序列是 `exec.started / session.started|resumed / turn.started / item.started|updated|completed / turn.completed / turn.failed / exec.completed`，每条带 `schemaVersion/sequence/timestampMs/runId/sessionId/turnId`。`--output-schema` 用 Ajv 校验答案，`validateExecOutput()` 区分 `empty / invalid_json / schema_mismatch`。这套事件投影是 [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md) 里「输出端」的具体形态。

## ACP: A Thin Launcher Over a Real Server

`packages/code-acp/acp.js` 的全部职责是选 `/mcode` bin 并 spawn：

```javascript
// Thin launcher: run the `mcode` bin of @minimax-ai/code with the given args.
// Exists because @minimax-ai/code ships two bins, so `npx @minimax-ai/code acp`
// cannot pick one.
const pkgPath = require.resolve('@minimax-ai/code/package.json');
const pkg = JSON.parse(readFileSync(pkgPath, 'utf8'));
const bin = typeof pkg.bin === 'string' ? pkg.bin : pkg.bin?.mcode;
const entry = resolve(dirname(pkgPath), bin);
const child = spawn(process.execPath, [entry, ...process.argv.slice(2)], {
  stdio: 'inherit', windowsHide: true,
});
```

真正的协议实现在 `tui/src/acp`。`serveTuiAcpStdio()` 用 `acp.ndJsonStream()` 建流并连接 Agent：

```typescript
export async function serveTuiAcpStdio(options: ServeTuiAcpStdioOptions): Promise<void> {
  const stream = acp.ndJsonStream(Writable.toWeb(options.output), Readable.toWeb(options.input));
  const connection = createTuiAcpAgent({
    runtime: options.runtime,
    version: options.version,
  }).connect(stream);
  const close = () => connection.close(options.signal?.reason);
  options.signal?.addEventListener('abort', close, { once: true });
  if (options.signal?.aborted) close();
  try { await connection.closed; }
  finally { options.signal?.removeEventListener('abort', close); }
}
```

`createTuiAcpAgent` 在 `initialize` 里声明能力：`loadSession: true`、MCP `http/sse`、prompt 侧 `image: true, audio: false, embeddedContext: false`、session 侧 `list/fork/resume/close`，agentInfo.name 为 `'minimax-code'`：

```typescript
return {
  protocolVersion: acp.PROTOCOL_VERSION,
  agentCapabilities: {
    loadSession: true,
    mcpCapabilities: { http: true, sse: true },
    promptCapabilities: { image: true, audio: false, embeddedContext: false },
    sessionCapabilities: { list: {}, fork: {}, resume: {}, close: {} },
  },
  agentInfo: {
    name: 'minimax-code',
    title: 'MiniMax Code',
    version: options.version,
  },
  _meta: {
    'minimax-code/extensions': {
      version: TUI_ACP_EXTENSION_VERSION,
      methods: [...extensionCapabilities.methods],
      notifications: [...extensionCapabilities.notifications],
    },
  },
};
```

已实现的方法覆盖 `initialize` / `authenticate` / `session.new|list|fork|load|resume|close|setMode|setConfigOption|prompt` 与 `session.cancel` 通知。prompt 走与 TUI 相同的 `executeTuiInteractiveTurn` + `TuiRunCoordinator`，用 `TuiAcpUpdateProjector` 把运行时事件投影成 ACP sessionUpdate。依赖固定为 `@agentclientprotocol/sdk` 1.3.0；自定义扩展走 `_meta['minimax-code/extensions']`，`TUI_ACP_EXTENSION_VERSION = 1` 是产品扩展版本号，不要与 ACP 协议版本混淆。

## Links

- [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md)
- [入口与运行时](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Entrypoints.md)
- [多 Agent](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/SubAgents.md)
- [插件系统](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/PluginSystem.md)
- [沙箱](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Sandbox.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [packages/code-acp/acp.js (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/code-acp/acp.js)
- [tui/src/tui/engine/UPSTREAM.md (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/tui/engine/UPSTREAM.md)
- [tui/src/headless/contract.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/headless/contract.ts)
- [tui/src/acp/agent.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/acp/agent.ts)
- [tui/src/acp/stdio.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/tui/src/acp/stdio.ts)
