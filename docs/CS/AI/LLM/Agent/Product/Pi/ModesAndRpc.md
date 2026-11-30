# Pi Modes and RPC

## Introduction

同一个 coding-agent 内核有四种外壳：交互式 TUI、一次性 print、结构化 json、以及给外部程序驱动的 rpc。它们不是四套独立实现，而是共享 `AgentSession` 与 `AgentSessionServices`，只在入口、事件编码和「谁发指令」上分叉。理解这条分叉，需要先看清两件事：`resolveAppMode()` 如何决定用哪个壳，以及 SDK 工厂如何把 cwd 绑定的依赖装进一个会话。

## Mode Selection

`main.ts` 的裁决顺序是硬编码的：显式 `--mode rpc` / `--mode json` 优先；否则只要 print 标志为真、或 stdin/stdout 任一不是 TTY，就落到 print；只有双端都是 TTY 才进交互式。`json` 模式并非独立执行路径，它只是把 print 的输出格式设为 json：

```ts
function resolveAppMode(parsed: Args, stdinIsTTY: boolean, stdoutIsTTY: boolean): AppMode {
	if (parsed.mode === "rpc") {
		return "rpc";
	}
	if (parsed.mode === "json") {
		return "json";
	}
	if (parsed.print || !stdinIsTTY || !stdoutIsTTY) {
		return "print";
	}
	return "interactive";
}

function toPrintOutputMode(appMode: AppMode): Exclude<Mode, "rpc"> {
	return appMode === "json" ? "json" : "text";
```

`rpc-entry.ts` 本身极薄——只是把进程名改成 `<app>-rpc`、注入两个环境变量、屏蔽 `process.emitWarning`、配置 HTTP dispatcher，然后调用 `main(["--mode", "rpc", ...argv])`。真正的 rpc 逻辑都在 `modes/rpc/` 下，入口不承载协议。

## SDK Session Factory

`core/sdk.ts` 的 `createAgentSession()` 是所有模式的公共装配点。它按 cwd 解析路径，创建或复用 `ModelRuntime`、`SettingsManager`、`SessionManager`、`ResourceLoader`，然后才构造会话：

```ts
export async function createAgentSession(options: CreateAgentSessionOptions = {}): Promise<CreateAgentSessionResult> {
	const cwd = resolvePath(options.cwd ?? options.sessionManager?.getCwd() ?? process.cwd());
	const agentDir = options.agentDir ? resolvePath(options.agentDir) : getDefaultAgentDir();
	let resourceLoader = options.resourceLoader;

	const authPath = options.agentDir ? join(agentDir, "auth.json") : undefined;
	const modelsPath = options.agentDir ? join(agentDir, "models.json") : undefined;
	const modelRuntime = options.modelRuntime ?? (await ModelRuntime.create({ authPath, modelsPath }));

	const settingsManager = options.settingsManager ?? SettingsManager.create(cwd, agentDir);
	const sessionManager = options.sessionManager ?? SessionManager.create(cwd, getDefaultSessionDir(cwd, agentDir));

	if (!resourceLoader) {
		resourceLoader = new DefaultResourceLoader({ cwd, agentDir, settingsManager });
		await resourceLoader.reload();
		time("resourceLoader.reload");
	}
```

关键点：**SDK 位于 `core/sdk.ts` 而非包根 `src/sdk.ts`**；根 `src/rpc-entry.ts` 只是 argv 入口。装配顺序也有讲究——`ResourceLoader.reload()` 在会话构造前完成，因此扩展、技能、提示模板在会话第一次 prompt 之前就已就绪。

## Strict JSONL Framing

rpc 通道逐行收发 JSON。这里刻意**不用** Node 的 `readline`：因为 readline 会把 U+2028 / U+2029 也当行分隔符，而这两个字符在 JSON 字符串里是合法的，用它会导致分帧错误。实现自己按 `\n` 切分并用 `StringDecoder` 处理跨 chunk 的多字节字符：

```ts
/**
 * Attach an LF-only JSONL reader to a stream.
 *
 * This intentionally does not use Node readline. Readline splits on additional
 * Unicode separators that are valid inside JSON strings and therefore does not
 * implement strict JSONL framing.
 */
export function attachJsonlLineReader(stream: Readable, onLine: (line: string) => void): () => void {
	const decoder = new StringDecoder("utf8");
	let buffer = "";

	const emitLine = (line: string) => {
		onLine(line.endsWith("\r") ? line.slice(0, -1) : line);
	};
```

只剥掉行尾 `\r`（兼容 CRLF 客户端），不剥别的。

## Extension UI over RPC

扩展可以在 TUI 里弹确认框、选择器、输入框。在 rpc 模式下，这些 UI 被桥接成 `extension_ui_request` 消息发给客户端，等待 `extension_ui_response`。`createDialogPromise()` 用 UUID 关联请求与回复，并同时处理两个「不回复」的路径——客户端取消 signal 与超时——两者都返回默认值而不是挂死 promise：

```ts
			const onAbort = () => {
				cleanup();
				resolve(defaultValue);
			};
			opts?.signal?.addEventListener("abort", onAbort, { once: true });

			if (opts?.timeout) {
				timeoutId = setTimeout(() => {
					cleanup();
					resolve(defaultValue);
				}, opts.timeout);
			}

			pendingExtensionRequests.set(id, {
				resolve: (response: RpcExtensionUIResponse) => {
					cleanup();
					resolve(parseResponse(response));
				},
				reject,
			});
			output({ type: "extension_ui_request", id, ...request } as RpcExtensionUIRequest);
```

`pendingExtensionRequests` 是 request id → resolve/reject 的映射；`cleanup()` 同时清定时器、摘 abort 监听、删映射，保证请求只被结算一次。这意味着一个不实现 UI 协议的 rpc 客户端会让扩展对话框静默降级为默认值——扩展代码不需要为 rpc 模式写分支。

## Commands and Skills

slash 命令、技能、提示模板都通过 `DefaultResourceLoader` 在装配阶段发现，然后注册进会话。它们与扩展体系的四层关系在 [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md) 已有综述；实现层的分工是：`slash-commands.ts` 管命令注册与解析、`skills.ts` 管 Agent Skills 规范的发现与两阶段加载、`prompt-templates.ts` 让文件名直接成为命令名。system prompt 的组装落点在 `system-prompt.ts`，与 [Context](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md) 描述的 AGENTS.md / SYSTEM.md 层级相接。

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| 四种模式是四套独立实现 | 共享 `AgentSession` + services，只在入口与事件编码处分叉 |
| `json` 是独立的执行引擎 | 它是 print 输出格式为 json 的变体（`toPrintOutputMode`） |
| 非 TTY 也能进交互式 TUI | stdin 或 stdout 任一非 TTY 就落到 print |
| SDK 在包根 `src/sdk.ts` | 实际在 `src/core/sdk.ts`；根 `src/rpc-entry.ts` 只做 argv 入口与环境变量注入 |
| rpc 分帧用 Node `readline` | 刻意自实现 LF-only 分帧，因为 readline 会误切 U+2028/U+2029 |
| 扩展 UI 在 rpc 下会报错 | 转成 `extension_ui_request`，超时或取消都返回默认值，静默降级 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Session Runtime：会话运行时与压缩](/docs/CS/AI/LLM/Agent/Product/Pi/SessionRuntime.md)
- [Extensions：扩展体系](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)
- [Interaction：日常交互](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md)
- [Context：上下文与压缩策略](/docs/CS/AI/LLM/Agent/Product/Pi/Context.md)

## References

- [模式裁决（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/main.ts)
- [RPC 入口（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/rpc-entry.ts)
- [RPC 模式（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/modes/rpc/rpc-mode.ts)
- [JSONL 分帧（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/modes/rpc/jsonl.ts)
- [SDK 工厂（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/sdk.ts)
