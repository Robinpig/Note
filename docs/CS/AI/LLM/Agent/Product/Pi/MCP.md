## Introduction

> 版本锚点：本文按 **v1.10.0**（commit `23b38e60`，2026-12-11 发布）源码核验；结论以源码为准。`client.ts` 在 v1.10.0 几乎重写，新增 2026-07-28 **stateless 协议修订**（`server/discover`、subscriptions、input requests），并修好了 v1.9.1 的 stdio 子进程残留问题——下文按现版写透，历史行为另行标注。

`pi-mcp` 是 Pi 自带的 **Model Context Protocol 客户端**：自己实现 JSON-RPC 2.0、五种 transport、OAuth 流程与结果裁剪，不依赖官方 MCP TypeScript SDK。但「完全自研」也不准确——OAuth 那一支明确标注改编自官方 SDK v1.29.0 的 `client/auth.ts`，去掉了 SDK/Zod 依赖并改用 WebCrypto 做 PKCE。

它只负责**连上 server、收发 JSON-RPC、把结果变成 Pi 能用的内容**；在 coding-agent 里以内置扩展 `createMcpExtension()` 接入，工具默认注册为 `mcp__<server>__<tool>` 且 `exposure: "codemode"`（模型工具声明里看不到，只能从脚本可达），详见 [CodeMode](/docs/CS/AI/LLM/Agent/Product/Pi/CodeMode.md)。协议本身见 [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)。

三个容易写错的点：① 客户端的 `initialize` **不可取消**（MCP 规范要求），其他请求可取消；② `McpTransport.send()` 拿到的是 `AbortSignal`，取消后**不得再派发**（例如 token 刷新后的重试）；③ 工具名不保证唯一——`a-b` 与 `a_b` 会清洗成同一个名字，需要冲突时追加 SHA-256 后缀。

## Protocol Layer

`protocol/jsonrpc.ts` 是纯函数层：JSON-RPC 2.0 的类型守卫（`isJsonRpcRequest` / `isJsonRpcResponse` / `isJsonRpcNotification`）、错误码表、解析与 `toError()`。所有 transport 共用一个 `McpTransport` 接口，`send()` 的第二个参数带可取消信号；监听器注册统一由抽象基类 `TransportEvents` 记账，`emitClose()` 保证每个 transport 最多触发一次 close。v1.10.0 为该接口补了两处与 stateless 修订相关的能力：`send()` 可带 HTTP headers，transport 用只读的 `sendsHeaders` 声明自己是否支持（`packages/mcp/src/transports/transport.ts`）：

```ts
export interface McpTransportSendOptions {
	/**
	 * Aborted once the sender no longer waits for a reply (the request was cancelled, timed out, answered,
	 * or the client closed). A transport must not dispatch the message after that, for example when
	 * retrying it after an authorization refresh. It does not undo a message already dispatched.
	 */
	signal?: AbortSignal;
	/** HTTP headers for this message (`Mcp-Param-*` of MCP 2026-07-28), for transports with `sendsHeaders`. */
	headers?: Record<string, string>;
}

export interface McpTransport {
	start(): Promise<void>;
	send(message: JsonRpcMessage, options?: McpTransportSendOptions): Promise<void>;
	close(): Promise<void>;
	onMessage(listener: McpTransportMessageListener): () => void;
	onError(listener: McpTransportErrorListener): () => void;
	onClose(listener: McpTransportCloseListener): () => void;
	/**
	 * Set by transports whose messages are HTTP requests, which send {@link McpTransportSendOptions.headers}.
	 * On MCP 2026-07-28, the client then also leaves out tools whose `x-mcp-header` annotations are invalid.
	 */
	readonly sendsHeaders?: boolean;
	/**
	 * The negotiated protocol version, for transports that send it with every message. Also called with
	 * `2026-07-28` before the first request of the stateless revision, which some transports carry
	 * differently (no session over HTTP).
	 */
	setProtocolVersion?(version: string): void;
}
```

`DEFAULT_MAX_MESSAGE_BYTES` 是 16 MiB。这里的取消语义很细：`AbortSignal` 在「请求被取消 / 超时 / 已收到回复 / 客户端关闭」时触发，transport 不能再派发消息（比如授权刷新后的重试），但它**不能撤销已经派发出去的消息**。

## Client and Correlation

连接后客户端持有 transport 与状态（`idle` / `connecting` / `connected` / `closed`）。每个请求分配递增数字 id，用 `pending: Map<id, PendingRequest>` 做响应关联；`onProgress` 存在时把 id 作为 `progressToken` 塞进 `_meta`。v1.10.0 的 `requestInternal` 多了两个参数——`allowConnecting`（连接握手阶段允许在未 connected 时发请求）与 `send`（携带 headers 和 `onId` 回调）；stateless 模式下还会先用 `withStatelessMeta()` 把协议版本/clientInfo/capabilities 注进 `_meta`。关键约束仍是 `initialize` 不可取消：

```ts
	private async requestInternal(
		method: string,
		params: Record<string, unknown> | undefined,
		options: McpRequestOptions,
		allowConnecting: boolean,
		send: { headers?: Record<string, string> | undefined; onId?: (id: JsonRpcId) => void } = {},
	): Promise<unknown> {
		const transport = this.requireTransport(allowConnecting);
		if (options.signal?.aborted) throw new McpAbortError();
		const id = this.nextRequestId++;
		send.onId?.(id);
		const { headers } = send;
		const progressToken = options.onProgress ? id : undefined;
		const metaParams = this.stateless ? withStatelessMeta(params, this.meta) : params;
		const requestParams =
			progressToken === undefined
				? metaParams
				: { ...metaParams, _meta: { ...(isObject(metaParams?._meta) ? metaParams._meta : {}), progressToken } };
		const message: JsonRpcRequest = {
			jsonrpc: "2.0",
			id,
			method,
			...(requestParams === undefined ? {} : { params: requestParams }),
		};
		return new Promise<unknown>((resolve, reject) => {
			const entry: PendingRequest = {
				resolve,
				reject,
				timeoutMs: options.timeoutMs ?? this.requestTimeoutMs(),
				timer: undefined,
				signal: options.signal,
				// The spec forbids cancelling `initialize`.
				onAbort: () =>
					this.cancelPending(
						id,
						new McpAbortError(),
						method !== "initialize",
						String(options.signal?.reason ?? "Aborted"),
					),
				sendController: new AbortController(),
				cancellable: method !== "initialize",
				onProgress: options.onProgress,
				progressToken,
			};
```

`handleMessage()` 按响应 / server 发起的请求 / notification 分派：响应找 `pending` 并结算；server 请求查 `requestHandlers`，未注册就回 `methodNotFound`；notification 走 `notifications/progress` 与 `notifications/cancelled` 后广播给监听器，stateless 下还有 `notifications/subscriptions` 的确认与结束。分页辅助 `listAll()` 会一路跟 `nextCursor`，但用 `Set` 检测重复 cursor（防 server 死循环），上限 `MAX_LIST_PAGES`，超限直接抛错。`callTool()` 的结果经过 `validateCallToolResult()` 校验后才返回——自研客户端仍有严格的结果形状检查。v1.10.0 把公开请求入口收敛成 `request<Result>()`（内部走 `requestConnected()`），stateless 结果的多轮问答就封装在这一层，见下文。

## Transports

| Transport | 适用 | 特点 |
| :--- | :--- | :--- |
| `stdio` | 本地子进程 | child_process 管道，换行分隔的 JSON-RPC |
| `pipe` | 显式传入的 duplex 流 | 与 stdio 共用分帧逻辑，但不自己 spawn |
| `lines` | 任意 `ReadableStream` / writer | 纯换行分帧，不绑定进程 |
| `streamable-http` | 远程 HTTP server | POST 请求 + SSE 回传，带 session id、断线重连、401 后刷新 token |
| `in-memory` | 测试 | 成对的 client/server 端，无 I/O |

`streamable-http` 的难度在 SSE：`consumeSseStream()` 自己解析 `data:` / `event:` / `id:` / `retry:`，兼容 CRLF / LF / 裸 CR 三种行结束，并对**未闭合事件的数据量**设上限，防止大量短 `data:` 行无限增大缓冲区：

```ts
		if (field === "data") {
			dataBytes += Buffer.byteLength(value) + (dataLines.length > 0 ? 1 : 0);
			if (dataBytes > maxEventBytes) throw new Error(`MCP SSE event exceeds ${maxEventBytes} bytes`);
			dataLines.push(value);
		} else if (field === "event") eventName = value;
		else if (field === "id" && !value.includes("\0")) {
			eventId = value;
			options.onId?.(value);
		} else if (field === "retry" && /^\d+$/.test(value)) options.onRetry?.(Number(value));
```

重连用指数退避（默认 1s 起、30s 上限、5 次），`onId` 收到 SSE `id` 用于恢复，`onRetry` 尊重服务端建议。401 时先走 `AuthProvider` 刷新再重放——这正是 `send()` 的 `signal` 存在的原因：一旦请求已结算，刷新后的重放必须放弃。

## Stdio Launcher and Process Cleanup (v1.9.1)

v1.9.1 修掉了一个真实部署事故：stdio server 进程退出后，它派的 wrapper（如 `npx` / `uvx`）或持有管道的子进程仍在，导致 `close()` 一直等 EOF 而挂起（约 2.5s 才放弃），Windows 上 `cmd.exe` shim 被 kill 后真正的 server 还留着。`stdio.ts` 现在的做法（`packages/mcp/src/transports/stdio.ts`）有三层：

- **进程组**：非 Windows 用 `detached: true` 让 server 独立成组，关闭时 `process.kill(-pid, signal)` 杀整组，wrapper 不留子进程；Windows 用 `taskkill /pid <pid> /T /F` 连子进程树一起杀。
- **退出钩子兜底**：`liveServers` 记录所有启动的 pid，`process.once("exit", killLiveServers)` 在宿主异常退出时补杀——Windows 上同步 `spawnSync("taskkill", ["/F", "/T", ...])` 并等它结束。源码注释点明为什么不挂在 `"exit"`：一个进程组会比组长活得久，子进程仍握着管道。
- **分级关闭**：先关 stdin 给 server `STDIN_CLOSE_GRACE_MS = 500` 的宽限期自主退出，再 SIGTERM，再 SIGKILL；SIGKILL 时连 stdout/stderr 一起 `destroy()`，否则握着管道的遗留进程会让 `close()` 永远等不到 `"close"`：

```ts
			timers.push(setTimeout(() => killProcessTree(child, "SIGKILL"), grace + closeTimeoutMs));
```

**Why This Shape**：stdio transport 的难点不在启动而在「收尾确定性」——server 是外部进程，Pi 不能假设它听话退出。进程组 + 退出钩子 + 强制管道销毁分别覆盖「正常关闭 / 宿主崩溃 / 顽固子进程」三种情形，缺一就会在真实世界挂住或残留进程。

## Stateless Protocol Revision (v1.10.0)

v1.10.0 的 `client.ts` 从约 620 行涨到近千行，主要是支持 MCP 的 **2026-07-28 stateless 修订**。它与旧修订最大的差别是**没有 initialize 握手**、用 `server/discover` 报告能力，且请求/结果都带一套 `io.modelcontextprotocol/*` 的 `_meta` 字段。协议版本常量（`packages/mcp/src/protocol/types.ts`）：

```ts
export const LATEST_PROTOCOL_VERSION = "2025-11-25";
export const SUPPORTED_PROTOCOL_VERSIONS = [LATEST_PROTOCOL_VERSION, "2025-06-18", "2025-03-26", "2024-11-05"] as const;
export type SupportedProtocolVersion = (typeof SUPPORTED_PROTOCOL_VERSIONS)[number];

export const STATELESS_PROTOCOL_VERSION = "2026-07-28";
export type McpProtocolMode = "auto" | typeof STATELESS_PROTOCOL_VERSION;
```

`connect()` 默认走 `initializeOrDiscover()`：**先按旧方式 `initialize`，只有 server 拒绝时才回退到 `server/discover`**，这样旧 revision 的 server 看到的和以前完全一样；显式配置 `protocol === STATELESS_PROTOCOL_VERSION` 则直接 `discover()`，不握手。回退逻辑与错误分类（`packages/mcp/src/client.ts`）：

```ts
	private async initializeOrDiscover(transport: McpTransport): Promise<InitializeResult> {
		try {
			return await this.initialize(transport);
		} catch (error) {
			const rejection = error instanceof StatelessInitializeError ? "stateless" : initializeRejection(error);
			if (rejection === undefined) throw error;
			const timeoutMs =
				rejection === "stateless"
					? this.connectTimeoutMs()
					: Math.min(this.connectTimeoutMs(), DISCOVER_AFTER_INITIALIZE_TIMEOUT_MS);
			try {
				return await this.discover(transport, timeoutMs);
			} catch (discoverError) {
				const answered = discoverError instanceof McpError;
				if (rejection === "stateless" && !answered && !isConnectionLost(discoverError)) throw discoverError;
				const message = rejection === "stateless" && answered ? discoverError.message : toError(error).message;
				throw new McpInitializeRejectedError(message, error, discoverError);
			}
		}
	}
```

**"auto" 模式先 initialize 再按需 discover** 是关键兼容策略：直接对旧 server 发 `server/discover` 会得到一个 `methodNotFound`，无法区分「老 server」与「临时故障」；反过来先 initialize 只多一次被拒请求，却对所有历史 revision 零侵入。

stateless 修订还有两个新机制：

1. **每个请求带元数据**：`withStatelessMeta()` 把 `protocolVersion` / `clientInfo` / `clientCapabilities` / `logLevel` 注进 `_meta`，键用 `io.modelcontextprotocol/` 前缀（`packages/mcp/src/protocol/stateless.ts`）——因为无握手，server 只能从每请求元数据获知客户端身份。

```ts
export function withStatelessMeta(
	params: Record<string, unknown> | undefined,
	meta: StatelessRequestMeta,
): Record<string, unknown> {
	return {
		...params,
		_meta: {
			...(isObject(params?._meta) ? params._meta : {}),
			"io.modelcontextprotocol/protocolVersion": meta.protocolVersion,
			"io.modelcontextprotocol/clientInfo": meta.clientInfo,
			"io.modelcontextprotocol/clientCapabilities": meta.clientCapabilities,
			...(meta.logLevel === undefined ? {} : { "io.modelcontextprotocol/logLevel": meta.logLevel }),
		},
	};
}
```

2. **多轮结果 + 订阅**：stateless 结果按 `resultType` 分 `complete` / `input_required` / 扩展自定义三种。`requestConnected()` 遇到 `input_required` 会调用本地注册的 `requestHandlers` 回答 server 的提问（仅 `tools/call` / `resources/read` / `prompts/get` 允许），把答案塞回 params 后作为**新的 JSON-RPC 请求**重发，最多 `MAX_INPUT_ROUNDS = 16` 轮；`listen()` 则发起一个无限期的 `subscriptions/listen` 请求，返回一个 `McpSubscription`（`notifications` 确认过滤器、`closed` promise、`close()`），server 用结果或 `notifications/cancelled` 结束订阅。相关类型与惩罚常量见 `protocol/stateless.ts` 与 `protocol/types.ts`。

**Why This Shape**：无状态修订把「握手时的协商」摊到「每请求的元数据」，换来的是 HTTP 无会话下的水平扩展；代价是客户端要能处理 server 反过来要输入、以及长连接订阅这两种旧修订没有的形态。Pi 把它们封装进 `requestConnected()` / `listen()`，对上层工具调用保持同一套 `request()` 接口——扩展几乎无感。

## OAuth

`oauth/flow.ts` 的文件头把来源讲得很清楚：

```ts
/*
 * Adapted from modelcontextprotocol/typescript-sdk v1.29.0 src/client/auth.ts.
 * Copyright (c) 2024 Anthropic, PBC. Licensed under MIT; see THIRD_PARTY_NOTICES/.
 * Modified to remove SDK/Zod dependencies and use WebCrypto for PKCE.
 */
```

`OAuthClientProvider` 是宿主实现的接口，包本身不碰浏览器跳转与持久化：宿主提供 `redirectUrl`、`clientMetadata`、`tokens()` / `saveTokens()`、`saveCodeVerifier()` / `codeVerifier()`、`redirectToAuthorization()`，可选 `clientMetadataDocument()` 用 CIMD（Client ID Metadata Document）代替动态注册，`invalidateCredentials()` 分类清除 client / tokens / verifier / discovery。发现阶段解析 `WWW-Authenticate`、AS metadata 与 resource 选择，并校验 issuer 一致性。PKCE 用 WebCrypto 生成，因此没有 Zod、没有 SDK、浏览器和 Node 都能跑。

## Naming and Schemas

工具名规则固定在 `naming.ts`，同时服务于模型工具声明和 codemode 脚本调用：

```ts
export function createMcpToolName(
	server: string,
	tool: string,
	isTaken: (name: string) => boolean = () => false,
): string {
	const name = `mcp__${server}__${tool}`.replace(/[^A-Za-z0-9_]/g, "_");
	if (name.length <= MAX_TOOL_NAME_LENGTH && !isTaken(name)) return name;
	const hash = createHash("sha256").update(`${server}\0${tool}`).digest("hex").slice(0, 8);
	return `${name.slice(0, MAX_TOOL_NAME_LENGTH - hash.length - 1)}_${hash}`;
}
```

provider 对工具名的限制是 64 字符 `[A-Za-z0-9_-]`；非字母数字下划线一律变 `_`（与 Codex 一致），超长或撞名就截短并附 8 位 SHA-256 后缀。`mcpNamespace(server)` 把 server 名的 `-` 换成 `_`——所以配置里同时出现 `foo-bar` 和 `foo_bar` 会共享命名空间，属于配置错误。

`input-schema.ts` 把 server 返回的 JSON Schema 转成三种用途：`toInputSchema()` 保留原 schema 给 provider，`flattenUnionBranches()` 把 `anyOf` / `$ref` 的候选分支摊平用于工具搜索排序，`forTool()` / `forModel()` 做 provider 侧裁剪。`output-limit.ts` 则处理「MCP 工具返回一大坨文本」：上限 20 KiB，从中间切开保留首尾，把全文存到文件并把路径告诉模型：

```ts
export const MCP_OUTPUT_MAX_BYTES = 20 * 1024;

function truncateMiddle(text: string, maxBytes: number): MiddleTruncation | undefined {
	const buf = Buffer.from(text, "utf-8");
	if (buf.length <= maxBytes) return undefined;
	// Continuation bytes (10xxxxxx) are not character starts.
	const isBoundary = (index: number) => index >= buf.length || (buf[index] & 0xc0) !== 0x80;
	let headEnd = Math.floor(maxBytes / 2);
	while (headEnd > 0 && !isBoundary(headEnd)) headEnd--;
	let tailStart = buf.length - (maxBytes - Math.floor(maxBytes / 2));
	while (tailStart < buf.length && !isBoundary(tailStart)) tailStart++;
	const head = buf.subarray(0, headEnd).toString("utf-8");
	const tail = buf.subarray(tailStart).toString("utf-8");
	const removedChars = Array.from(buf.subarray(headEnd, tailStart).toString("utf-8")).length;
	// A final newline ends the last line instead of starting another.
	const lines = text.split("\n").length - (text.endsWith("\n") ? 1 : 0);
	return { content: `${head}…${removedChars} chars truncated…${tail}`, totalBytes: buf.length, totalLines: lines };
}
```

切点按 UTF-8 字节边界回退 / 前进，不会切出半个汉字；图片块不受截断影响，原样跟在文本块后面。

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| 直接用官方 MCP TypeScript SDK | JSON-RPC / transport / 结果校验自研；只有 OAuth 明确改编自官方 SDK v1.29.0 的 `client/auth.ts`（去 Zod、改 WebCrypto PKCE） |
| `initialize` 和普通请求一样可取消 | 规范禁止；源码用 `cancellable: method !== "initialize"` 显式关掉 |
| transport 拿到取消信号后可以随便重试 | 信号一旦触发就不得再派发；它也不撤销已发出的消息 |
| 工具名 `mcp__<server>__<tool>` 唯一且不限长 | provider 限 64 字符；非法字符清洗后可能撞名，冲突或超长追加 8 位 hash |
| 长输出直接截断给模型 | 20 KiB 中间截断，保留首尾、报告总行数与估算 token，并可保存全文供模型用 `offset/limit` 读取 |
| Pi 把 MCP 工具直接列进模型工具声明 | 默认是 `exposure: "codemode"`（deferred），只从脚本可达；只有显式 `direct` 才直接暴露 |
| MCP 永远靠 `initialize` 握手 | v1.10.0 支持 2026-07-28 stateless 修订：先试 `initialize`，被拒才回退 `server/discover`；无握手时能力靠每请求 `_meta` 传递 |
| stateless 请求/结果是一次性的 | `requestConnected()` 把 `input_required` 结果用本地 handler 回答后重发，最多 16 轮；另有 `listen()` 长订阅 |
| `McpTransport` 只传 JSON-RPC 消息 | v1.10.0 的 `send()` 可带 headers，transport 用 `sendsHeaders` 声明；用于 `Mcp-Param-*` 与工具头注解校验 |
| stdio server 退出后 Pi 总能干净收尾 | v1.9.1 前 wrapper/子进程残留会导致 `close()` 挂起；现用进程组 + 退出钩子 + SIGKILL 时销毁管道兜底 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [CodeMode：脚本调工具](/docs/CS/AI/LLM/Agent/Product/Pi/CodeMode.md)
- [Extensions：扩展体系](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)
- [Tools：默认工具集](/docs/CS/AI/LLM/Agent/Product/Pi/Tools.md)
- [MCP 协议](/docs/CS/AI/LLM/Protocol/MCP.md)
- [Security：信任与隔离](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)

## References

- [pi-mcp README（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/README.md)
- [McpClient（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/client.ts)
- [JSON-RPC 协议层（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/protocol/jsonrpc.ts)
- [Stateless 协议规则（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/protocol/stateless.ts)
- [协议版本与类型（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/protocol/types.ts)
- [Transport 契约（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/transports/transport.ts)
- [Stdio transport 与进程清理（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/transports/stdio.ts)
- [Streamable HTTP transport（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/transports/streamable-http.ts)
- [OAuth flow（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/oauth/flow.ts)
- [工具命名与输出裁剪（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/mcp/src/naming.ts)
