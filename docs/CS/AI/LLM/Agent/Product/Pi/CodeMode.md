## Introduction

Pi 的 **codemode** 是一套「让模型写 JavaScript、在沙箱里调用其它工具」的机制：模型不再逐条发工具调用，而是写一段脚本，脚本在 QuickJS（编译成 WebAssembly）的隔离 VM 里跑，唯一的能力是调用宿主注入的工具。它是 Pi 把「重」能力下沉成通用机制、再由内置扩展叠加的典型标本——核心在 `@earendil-works/pi-codemode` 包，Pi 自己的集成在 `coding-agent` 的内置 `codemode` 扩展。

本文事实基线为 **v1.10.0**（commit `23b38e60`，2026-12-11 发布）：12 个 workspace 包（agent / ai / chord / codemode / coding-agent / durable / env / evals / mcp / schema / telemetry / tui，全部 `version=1.10.0`；`pi-schema` 自 v1.5.0 起纳入）全部按该 tag 的真实源码核对，结论以源码为准、非以文档为准。codemode 在 v1.9 / v1.10 经历两次 breaking change——`api()` 查找与描述瘦身、pending namespaces——下文按现版写透。架构定位见 [Pi 的 Architecture 章节](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md?id=architecture)，工具暴露机制的对照见 [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) 的补偿面。

与 Harness 的对应：codemode 是「用代码替代 N 次工具调用」的补偿面——一次 `codemode` 调用替代 N 次 `read`/`bash`/`edit`，且脚本内的**嵌套工具调用结果不进入 LLM 上下文**，只有脚本的 `text()`/`image()` 输出与 `return` 值回到模型。

### Two-Layer Split

codemode 不是单点实现，而是「与宿主无关的沙箱内核」+「Pi 专属集成层」两段：

```dot
digraph codemode_layering {
  rankdir=TB;
  subgraph cluster_kernel{ label="pi-codemode（宿主无关内核，无 pi 依赖）"
    pkg [label="QuickJS WASM + 三类 Sandbox\nexecute()/start()/parseCodemodeSource\nRESERVED_GLOBALS"];
  }
  subgraph cluster_pi{ label="coding-agent 内置 codemode 扩展"
    ext [label="createCodemodeExtension() → registerTool('codemode', model-only, defaultActive:false)"];
    disc [label="注入 globals/tools\ndiscovery(api/searchTools/describeTool/describeNamespace)\n+ models.* + pending namespaces"];
    exec [label="executeCodemode(): 解析→预留 worker→建沙箱→跑→截断/落盘"];
  }
  pkg -> ext [label="被依赖"];
  ext -> disc [label="注入 globals"];
  exec -> pkg [label="new CodemodeSandbox(...)"];
  ext -> exec [label="懒加载 execute.lazy"];
}
```

要点：

- **内核 `pi-codemode` 不知道 Pi**：它只接收一组 `tools` / `globals`、一段源码、一个 `store`，跑完返回结果。包描述即为「Sandboxed JavaScript execution where the only capability is calling injected tools」，无 pi 依赖、可独立使用，把任意函数（远程 API、MCP server、应用服务）暴露给模型写的脚本。
- **Pi 集成层**做三件事：① 把会话里可调用的工具封装成 `CodemodeTool` 喂给沙箱；② 注入 Pi 专属的 discovery 与 model 全局；③ 把脚本输出截断、把 `store` 落盘成会话条目、把嵌套调用记成 `CodemodeNestedCall`。

## Sandboxes

`pi-codemode` 提供**同一 API、同一脚本环境、同一结果格式**，但按 VM 运行位置分三种驱动（`packages/codemode/src/index.ts` 集中导出）：

| Sandbox | VM 跑在哪 | 适用 |
| :--- | :--- | :--- |
| `CodemodeSandbox` | **worker 线程**（每次执行一个新 worker） | Node / Bun（默认） |
| `InlineCodemodeSandbox` | **调用线程**（无 worker 的运行时，也是 remote 的服务端） | Cloudflare Workers / Durable Objects / 浏览器 |
| `RemoteCodemodeSandbox` | **另一个 isolate**（经 RPC，通常是 Cloudflare Durable Object） | 让脚本永不阻塞调用方线程 |

三者共享同一个宿主基类——工具表、调用记录、输出、截止、abort 与结果解码全在基类，子类只用 `VmLauncher` 决定 VM 跑在哪（`packages/codemode/src/runtime/execution.ts`）：

```ts
/**
 * Tool table, defaults, and in-flight executions; the behavior every sandbox shares. Subclasses
 * only choose where the VM runs by passing a {@link VmLauncher}.
 *
 * The script sees `tools.<name>(args)` for every registered tool, `ALL_TOOLS`, the output helpers
 * `text`, `image`, `exit`, and `console.*`, `store`/`load`, and the configured globals; nothing
 * else (no timers, `fetch`, `process`, `require`, modules). Each `execute()` gets its own VM; the
 * sandbox only holds the tool table and defaults. `close()` aborts in-flight executions.
 */

export class CodemodeSandboxBase {
```

核心约束：脚本跑在 QuickJS WASM 里，**没有 Node、没有文件系统、没有网络、没有定时器、没有 `process`/`require`/模块系统**——唯一的「能力」就是调用注入的 `tools.<name>()`。真正停止 VM 由 launcher 负责：worker 类 `terminate()`、inline 类靠中断预算、remote 类在下一个交换点告知停止。

`CodemodeSandboxBaseOptions` 统一兜底：`timeoutMs`（默认 `300000` 即 5 分钟，含工具耗时）、`memoryLimitBytes`（超出在脚本内抛 `InternalError: out of memory`；默认仅受 wasm32 4 GiB 地址空间限制）。Pi 执行器把内存上限显式钉到 `256 * 1024 * 1024`。

## Script Environment

脚本被当作 **async 函数体**执行——顶层 `await` 与 `return` 都可用。VM 内可见的全局分两类。

**内核保留全局**（`packages/codemode/src/runtime/execution.ts`，脚本不能覆盖这些名字）：

```ts
const DEFAULT_TIMEOUT_MS = 300_000;
const IDENTIFIER = /^[A-Za-z_$][A-Za-z0-9_$]*$/;
const RESERVED_GLOBALS: ReadonlySet<string> = new Set([
	"tools",
	"ALL_TOOLS",
	"console",
	"text",
	"image",
	"exit",
	"globalThis",
	"store",
	"load",
]);
```

| 全局 | 作用 |
| :--- | :--- |
| `tools.<id>(args)` / `tools["<name>"]` | 调工具；`<id>` 是把非法标识符字符替换成 `_` 后的名字（`toCodemodeIdentifier`） |
| `ALL_TOOLS` | 已声明工具的目录（含 `description`） |
| `text(value)` / `image(...)` | 追加文本 / 图像输出（`image()` 同时存临时文件） |
| `exit()` | 提前结束脚本（`value: undefined`） |
| `store(k,v)` / `load(k)` | 跨 codemode 调用保持 JSON 值 |
| `console.log(...)` | 日志，归入 `<console_output>` 块 |

**Pi 扩展注入的专属全局**（`packages/coding-agent/src/extensions/codemode/execute.ts` 的 `createDiscoveryGlobals` / `createModelGlobals`，作为 `globals` 传入沙箱；v1.9 起以 `api()` 为首选入口）：

| 全局 | 作用 |
| :--- | :--- |
| `await api(...)` | **首选**：`api(namespace)` 看签名、`api("tool.name")` 看完整文档、`api({query, namespace?})` 搜索；返回紧凑 TS 声明。点名仍在连接中的 namespace 会先等它（最多 1 分钟） |
| `await searchTools(query, { limit?, namespace? })` | 旧入口：找未列出的工具（如 MCP 工具），BM25 排序，返回名字与声明 |
| `await describeTool(name)` | 读某工具的完整声明 |
| `await describeNamespace(name)` | 读某 namespace 的长说明与工具清单 |
| `models.*` | 分类器与图像生成（`getModelsOfType` / `getAvailableOfType` / `getModelOfType` / `classify` / `generateImages` …），由会话的 `ctx.modelRegistry` 支撑；`generateImages()` 第三参 `{aspectRatio?, size?}`（v1.7 起）；关闭时根本不声明 |

`createDiscoveryGlobals` 在 v1.10 的签名是 `(tools, pending, options)`，目录携带 pending namespace 信息；查找一旦点名尚未就绪的 namespace，就先等待它的 `ready`。四个全局共享同一份目录，精确名/模糊名/搜索词之间由 `names.ts` 归一（`GitHub` / `mcp__github` / `github` 视为同一个名字）。

多文本项输出时每项以 `==> text N/M <==` 起始，`console` 日志集中在 `<console_output>` 块；失败时返回「保留部分输出的正常错误结果」+ `"Script error:"` + 错误文本。

## Discovery and `api()`（v1.9+）

v1.9 把「模型怎么知道有哪些工具可调」从「塞进 description」改成「脚本自己查」。discovery 独立成 `packages/codemode/src/discovery.ts` / `ranking.ts` / `names.ts` 三个模块，原先散在 `tool.ts` 里的声明渲染与名字归一也一并下沉。`DISCOVERY_GLOBALS` 从三个变成四个（`api` 是新增的首选）：

```ts
/** The discovery globals {@link discover} answers, called with spread arguments. */
export const DISCOVERY_GLOBALS = ["api", "searchTools", "describeTool", "describeNamespace"] as const;
```

四个全局共用同一份 `DiscoveryCatalog`（可调工具的声明 + 它们所属的 namespace），`discover()` 按名字分派：

```ts
export function discover(catalog: DiscoveryCatalog, global: DiscoveryGlobal, args: readonly unknown[]): unknown {
	switch (global) {
		case "api":
			return answerApi(catalog, args.flat());
		case "searchTools":
			return searchTools(catalog, args);
		case "describeTool":
			return describeTool(catalog, args[0]);
		case "describeNamespace":
			return describeNamespace(catalog, args[0]);
	}
}
```

`api(...)` 的每个参数可以是 namespace、工具名、`{ query, namespace?, limit? }` 搜索或 `{ namespace }`；`answerApi` 把它们交给 `Answer` 渲染成紧凑 TS——一行一个类型、参数注释用 `/* ... */`，列表里只给首句、按名字问才给全文，namespace 太大则退化为工具名索引：

```ts
/**
 * `api(...args)`: each argument is a namespace (its signatures, or an index of its tools when large), a tool by name
 * (its whole documentation), `{ query, namespace?, limit? }` (a search), `{ namespace }` (the namespace), or a string
 * that names nothing (a search for it). Names may be written in any spelling (see {@link looseName}).
 */
function answerApi(catalog: DiscoveryCatalog, args: readonly unknown[]): string {
	const answer = new Answer(catalog);
	for (const arg of args) {
		if (isObject(arg)) {
			const query = typeof arg.query === "string" ? arg.query.trim() : "";
			const namespace = typeof arg.namespace === "string" ? arg.namespace : undefined;
			const limit = typeof arg.limit === "number" && arg.limit > 0 ? Math.ceil(arg.limit) : API_SEARCH_LIMIT;
			if (query !== "") answer.search(query, namespace, limit);
			else if (namespace !== undefined) answer.namespace(namespace);
			else answer.line("// api() takes tool and namespace names, { query, namespace?, limit? } and { namespace }");
			continue;
		}
		// ... 字符串参数：先按 namespace 名匹配，再按工具名匹配，否则当作搜索词
	}
	return answer.text();
}
```

签名由 `signature()` 渲染：描述作为 `//` 注释，`tools.<id>(args: 输入类型): Promise<输出类型>;`，类型用 `TypeWriter` 渲染成一行 TypeScript（带 `title` 的对象抽成 `type X = {...}`），参数注意事项截断到 `NOTE_CHARS = 120`。

排序用 Okapi BM25（`k1=1.2`、`b=0.75`），name / namespace / text 分字段加权，覆盖词数优先于分数，精确名字查询排第一（`ranking.ts`）：

```ts
/**
 * Okapi BM25 (k1 1.2, b 0.75) over `text`, with the name and the namespace as separate fields: the names of the best
 * matches, best first; ties keep document order.
 * - A tool that matches more of the query's terms, in any field, ranks above one that matches fewer, whatever their
 *   scores: for `screenshot window`, a tool whose description has both words beats `window` whose name has one.
 * - A query term in the name scores more than any number of mentions in the text.
 * - A query that is exactly a tool's name, or its name after a `__`, ranks that tool first, before coverage.
 *
 * Only `text` is length-normalized, so a long name or long namespace instructions do not lower a tool's score.
 * Leave `namespaceText` out when every document shares one namespace: its words would then match every document.
 */
export function rankDocuments(query: string, documents: readonly SearchDocument[], limit: number): string[] {
```

名字归一收拢到 `names.ts`——`toCodemodeIdentifier` 把非法标识符字符换成 `_`，`comparableName` 忽略大小写与标点，`findToolNamed` 精确名优先否则唯一近似名；三者都是纯函数，内核与 Pi 集成层共用：

```ts
export function toCodemodeIdentifier(name: string): string {
	let identifier = "";
	for (const char of name) {
		const valid = identifier === "" ? /^[A-Za-z_$]$/.test(char) : /^[A-Za-z0-9_$]$/.test(char);
		identifier += valid ? char : "_";
	}
	return identifier === "" ? "_" : identifier;
}

export function comparableName(name: string): string {
	return name.toLowerCase().replace(/[^a-z0-9]/g, "");
}

export function findToolNamed<T extends { readonly name: string }>(tools: readonly T[], name: string): T | undefined {
	const exact = tools.find((tool) => tool.name === name);
	if (exact !== undefined) return exact;
	const wanted = comparableName(name);
	const close = tools.filter((tool) => comparableName(tool.name) === wanted);
	return close.length === 1 ? close[0] : undefined;
}
```

**Why This Shape**：描述固定不变 + 工具清单按需 `api()` 查询，把「每次请求都重复声明所有工具」的成本挪到「脚本真正需要时的一次查找」，既稳住 provider 的 prompt 缓存前缀，又让工具多到几百个时仍可用；紧凑 TS 声明对模型而言比原始 JSON Schema 更熟悉、更省 token。`names.ts` 的三种归一让模型用自然写法（`GitHub` / `mcp__github` / `github`）都能命中，不必精确记住 `mcp__<server>__<tool>` 的拼写。

## Source Format and Constrained Sampling

脚本首行可带选项（替换成空行以保持后续行号不变，便于堆栈对齐）：

```js
// @options: {"max_output_tokens": 10000, "timeout_ms": 60000}
const src = await tools.read({ path: "package.json" });
text(JSON.parse(src).name);
```

选项只支持 `max_output_tokens` 与 `timeout_ms`。解析逻辑（`packages/codemode/src/source.ts`）对空输入、非法 JSON、未知字段、无代码的选项行、错位的选项行都抛 `CodemodeSourceError`：

```ts
export function parseCodemodeSource(input: string): ParsedCodemodeSource {
	if (input.trim() === "") {
		throw new CodemodeSourceError(
			'Expected JavaScript source text (non-empty). Provide JS only, optionally with a first line `// @options: {"max_output_tokens": 1000}`.',
		);
	}
	const lines = input.split("\n");
	const misplaced = lines.findIndex(
		(line, index) => index > 0 && line.trimStart().startsWith(CODEMODE_OPTIONS_PREFIX),
	);
	if (misplaced !== -1) {
		throw new CodemodeSourceError(
			`The ${CODEMODE_OPTIONS_PREFIX} line must be the first line of the input; found one on line ${misplaced + 1}`,
		);
	}
	const newline = input.indexOf("\n");
	const firstLine = lines[0].replace(/\r$/, "");
	const trimmed = firstLine.trimStart();
	if (!trimmed.startsWith(CODEMODE_OPTIONS_PREFIX)) return { code: input, options: {} };
	const code = newline === -1 ? "" : input.slice(newline);
	if (code.trim() === "") {
		throw new CodemodeSourceError("The @options line must be followed by JavaScript source on subsequent lines");
	}
	return { code, options: parseOptions(trimmed.slice(CODEMODE_OPTIONS_PREFIX.length).trim()) };
}
```

同一文件还导出一条 **Lark 语法**，供支持 grammar 约束采样的 provider 用——它只固定选项行的形状，真正的 JSON 与代码仍由 `parseCodemodeSource` 校验：

```ts
/**
 * Lark grammar for providers with grammar-constrained tool input. It only fixes the shape of the
 * options line; the options JSON and the code are checked by {@link parseCodemodeSource}.
 */
export const CODEMODE_SOURCE_GRAMMAR = String.raw`
start: options_source | plain_source
options_source: OPTIONS_LINE NEWLINE SOURCE
plain_source: SOURCE

OPTIONS_LINE: /[ \t]*\/\/ @options:[^\r\n]*/
NEWLINE: /\r?\n/
SOURCE: /[\s\S]+/
`;
```

## Tool Definition and Constrained Sampling

内置扩展把 `codemode` 注册为 `model-only` 工具（对模型不可见、由扩展按需激活），并把 Lark grammar 挂到 `constrainedSampling`——让能力强的模型**直接产出原始 JS 而非 JSON 转义字符串**。v1.10 的 `description` 已不再动态渲染工具声明，而是固定且**全会话一致**的 `describeScripts()`（只有是否暴露 `models` 两种变体）；`reachesTools` 也从「从脚本源码猜词」改成恒为 `[]`（理由见下一节）。源码（`packages/coding-agent/src/extensions/codemode/tool.ts`）：

```ts
export function createCodemodeToolDefinition(
	options: CodemodeToolOptions = {},
): ToolDefinition<typeof codemodeSchema, CodemodeToolDetails | undefined> {
	return {
		name: CODEMODE_TOOL_NAME,
		label: CODEMODE_TOOL_NAME,
		description: describeScripts(options.models === true),
		promptSnippet: codemodeToolSystemPromptContribution.snippet,
		promptGuidelines: [...codemodeToolSystemPromptContribution.guidelines],
		parameters: codemodeSchema,
		// Scripts must not start other scripts.
		exposure: "model-only",
		prepareLoadout: (loadout) => prepareCodemodeLoadout(loadout, options),
		// A script waits for the tools it calls through pending namespaces itself, so nothing has to be registered
		// before it starts.
		reachesTools: () => [],
		// Capable models write the script as raw text instead of a JSON-escaped string.
		constrainedSampling: { type: "grammar", variants: { openai_lark: CODEMODE_SOURCE_GRAMMAR } },
		// The sandbox (worker, QuickJS wasm) loads on the first call, not at startup.
		execute: async (toolCallId, params, signal, onUpdate, ctx) =>
			(await loadCodemodeExecutor()).executeCodemode(toolCallId, params, signal, onUpdate, ctx, options),
		...codemodeRenderers,
	};
}
```

`describeScripts()` 只把固定描述 `CODEMODE_DESCRIPTION`（见上节，约 v1.5.2 的三分之一长）加上一个「出错时去看 `docs/codemode.md`」的文档路径；工具与 namespace 清单搬进了 system prompt 的 `codemode` section：

```ts
/** The fixed part of the description; the details live in {@link CODEMODE_DOCS_PATH}. */
function describeScripts(models: boolean): string {
	const reference = `When a script does not work as described: ${CODEMODE_DOCS_PATH}.`;
	return models
		? `${CODEMODE_DESCRIPTION}\n\`models\`: classifiers and image generation, described in the same file. ${reference}`
		: `${CODEMODE_DESCRIPTION}\n${reference}`;
}
```

`createCodemodeExtension()` 在注册时给 `defaultActive: false`——默认不激活，需 `--tools` / `defaultTools` 设置 / `setActiveTools()` 激活；MCP 扩展在「MCP 工具只能从脚本可达」时也会自动激活它。扩展在 `before_agent_start` 里调用 `createCodemodeSection(...)` 把 section 写进 `systemPromptOptions.sections["codemode"]`，并把 pending namespace 一起传进去。

## Tool Bridging and Nested Calls

脚本调 `tools.<name>()` **不是**在 VM 内直接执行工具。执行器把每个可调用工具包成 `CodemodeTool`，其 `execute` 走**会话 agent loop 的工具管线** `ctx.executeTool()`（`packages/coding-agent/src/extensions/codemode/execute.ts`）：

v1.10 把「记录一次嵌套调用」抽成 `rows`（`start` 建 running 行、`run` 真跑工具、`fail` 记录失败），普通工具与 pending namespace 工具共用它——pending 调用等待期间就已经显示成 running 行：

```ts
	const callable = ctx ? getCodemodeCallableTools(ctx.tools) : [];
	// ALL_TOOLS entries carry the declaration.
	const guidelines = options.getToolGuidelines?.();
	const samples = new Map(
		callable.map((tool) => [tool.name, renderToolSample(toCodemodeDeclaration(tool, guidelines?.get(tool.name)))]),
	);
	const rows: NestedRows = {
		start: (name, args) => {
			const record: CodemodeNestedCall = { id: `${toolCallId}/?`, name, args: previewArgs(args), status: "running" };
			calls.push(record);
			publish();
			return { record, startedAt: performance.now() };
		},
		run: async ({ record, startedAt: rowStartedAt }, tool, args, callSignal) => {
			// Only tools from ctx.tools are callable, so ctx is set here.
			if (!ctx) throw new Error("Tool calls need a session");
			record.name = tool.name;
			const outcome = await ctx.executeTool(tool.name, args, { signal: callSignal });
			record.id = outcome.toolCall.id;
			record.durationMs = performance.now() - rowStartedAt;
			if (outcome.isError) {
				record.status = callSignal.aborted ? "cancelled" : "error";
				record.error = truncateText(textOf(outcome.result) || `Tool "${tool.name}" failed`, ERROR_PREVIEW_CHARS);
			} else {
				record.status = "ok";
			}
			publish();
			return toScriptValue(tool, outcome);
		},
		fail: ({ record, startedAt: rowStartedAt }, error, callSignal) => {
			// ... 记录失败状态与耗时
		},
	};
	const sandboxTools: CodemodeTool[] = callable.map((tool) => ({
		name: tool.name,
		description: samples.get(tool.name),
		execute: (args, { signal: callSignal }) => rows.run(rows.start(tool.name, args), tool, args, callSignal),
	}));
	const pending = createPendingCalls(ctx, options, rows);
```

因此 `tool_call` / `tool_result` 钩子、参数校验、权限检查在嵌套调用上**与模型直接调用完全一样生效**（钩子与权限扩展见 [Extensions](/docs/CS/AI/LLM/Agent/Product/Pi/Extensions.md)）。`toScriptValue` 决定脚本拿到什么（同文件，未变）：

```ts
function toScriptValue(tool: AgentTool<any>, outcome: AgentToolCallOutcome): unknown {
	const { result } = outcome;
	if (tool.outputSchema && result.structuredContent !== undefined) return result.structuredContent;
	const text = textOf(result);
	if (outcome.isError) throw new Error(text || `Tool "${tool.name}" failed`);
	return text;
}
```

- 声明了 `outputSchema` 的工具 → 解析为 `structuredContent`（**即使报错但带了 structuredContent 也如此**，例如 MCP 的 `isError` 结果，须检查其字段）；
- 其它工具 → 所有 `type:"text"` 块拼成一个字符串；
- 失败 / 被阻断 / 参数无效 → 以携带错误文本的 `Error` reject。

**嵌套结果绝不进 LLM 上下文**：嵌套调用在 agent loop 里照常发事件（记为有界 `CodemodeNestedCall`，供 HTML 导出与摘要），但模型侧看不到「脚本调了哪些工具」，只看到脚本输出。脚本结束仍在跑的调用会被取消（`signal` 随脚本结束 abort）。可调工具集 = 会话里除 `codemode` 自身外的全部工具（`getCodemodeCallableTools` 过滤掉自身，即「脚本不得再起脚本」）。v1.10 起 `reachesTools` 恒为 `[]`——脚本自己等待尚未注册的工具，详见下一节 Pending Namespaces。

## Pending Namespaces（v1.10 breaking change）

这是 v1.6→v1.10 里 codemode 最大的 breaking change：**工具可以在脚本开始后才注册**（典型是 MCP server 首次连接/重连/登录后拿到工具清单），而脚本不必等到它们出现才能启动。机制由三部分组成：扩展声明 pending namespace、执行器为点名它的调用/查找挂等待、system prompt 的 section 把它标成 connecting。

**① 扩展 API**：`types.ts` 新增 `PendingNamespace`——一个 `ToolNamespace` 加一个「不再 pending 时 settle」的 `ready`（工具注册完则 resolve，连不上则 reject 带原因）：

```typescript
/**
 * A namespace whose tools are still coming, such as the tools of an MCP server that is still connecting
 * (see {@link ExtensionAPI.registerPendingNamespace}).
 */
export interface PendingNamespace {
	namespace: ToolNamespace;
	/**
	 * Settles when the namespace stops being pending: resolves once its tools are registered, rejects with why they
	 * will not come (a server that failed to connect).
	 */
	ready: Promise<void>;
}
```

`ExtensionAPI` 增两个方法：`registerPendingNamespace(namespace: ToolNamespace, ready: Promise<unknown>): void` 与 `getPendingNamespaces(): PendingNamespace[]`。`loader.ts` 用一个 `Map` 实现——登记后 `ready` settle 即从表里删除该条目：

```typescript
		registerPendingNamespace(namespace: ToolNamespace, ready: Promise<unknown>) {
			assertActive();
			const entry: PendingNamespace = { namespace, ready: ready.then(() => undefined) };
			runtime.pendingNamespaces.set(namespace.name, entry);
			// A later declaration of the name replaced this one; its end is the later one's. Readers see a failure.
			const end = () => {
				if (runtime.pendingNamespaces.get(namespace.name) === entry)
					runtime.pendingNamespaces.delete(namespace.name);
			};
			entry.ready.then(end, end);
		},

		getPendingNamespaces() {
			assertActive();
			return [...runtime.pendingNamespaces.values()];
		},
```

**② `reachesTools` 返回空**：`ToolDefinition.reachesTools` 原本是「这个工具调用可能 reach 哪些工具」的声明（`"all"` 或输入里的名字），MCP 扩展据此在 `tool_call` handler 里把未注册的工具补注册完。v1.10 把契约改了——**会自己等 pending namespace 的工具（codemode）返回 `[]`**：

```typescript
	/**
	 * For tools that reach other tools (such as `codemode`, which calls them, and `tool_search`, which
	 * loads them): which tools a call with `input` may reach. `"all"`, or the words of the input that
	 * may name them, where a word refers to a tool or namespace whose name it contains, so words may
	 * over-match. Extensions that register tools late, such as MCP servers that are still connecting,
	 * use it from their `tool_call` handler to finish registering those tools before the call runs.
	 * A tool that waits for pending namespaces ({@link ExtensionAPI.getPendingNamespaces}) itself, as
	 * `codemode` does, returns `[]`.
	 */
	reachesTools?: (input: Record<string, unknown>) => "all" | readonly string[];
```

这解释了上一节的 `reachesTools: () => []`：不是「codemode 调不到工具」，而是「等待的职责已下沉进脚本执行器」，所以无需再向 MCP 预告会用到哪些名字。`hasReachingTool()` 仍用 `tool.reachesTools` 是否存在来判定能否 reach（`[]` 也是 truthy），MCP 的自动激活逻辑不变。

**③ 执行器等待**：`createPendingCalls` 在脚本启动时快照 pending 集合，注册每个 `ready` 的成功/失败结局；对点名 pending namespace 的调用与查找挂一个最多 `PENDING_WAIT_MS = 60_000`（1 分钟）的等待；工具按 `{namespace}__<rest>` 的名字规则由 `findToolNamed` 找到后调用：

```typescript
/** How long a call, or a lookup, waits for a pending namespace's tools. */
const PENDING_WAIT_MS = 60_000;

/** Waits until each of `entries` stopped being pending, `PENDING_WAIT_MS` at most. Rejects when `signal` aborts. */
async function waitForPending(entries: readonly PendingNamespace[], signal: AbortSignal): Promise<void> {
	if (entries.length === 0) return;
	let timer: NodeJS.Timeout | undefined;
	const capped = Promise.race([
		Promise.allSettled(entries.map((entry) => entry.ready)),
		new Promise<void>((resolve) => {
			timer = setTimeout(resolve, PENDING_WAIT_MS);
		}),
	]);
	try {
		await raceWithAbortSignal(capped, signal);
	} finally {
		clearTimeout(timer);
	}
}
```

`createDiscoveryGlobals` 对点名 pending namespace 的 `api()` / `describeTool()` / `describeNamespace()` 调用先 `await pending.waitFor(...)` 再查目录（`namedNamespaces` 判定点名了谁），而**跨 namespace 的 `searchTools()` 不等待**——只用现有工具作答，并在结果里列出「still connecting」的 namespace。沙箱执行时把 `pendingNamespaces` / `executePending` 一并传进去（见 Execution Pipeline 的沙箱构造片段）。

**④ MCP 侧声明**：MCP 扩展在首次连接、重连、登录重连且该 server 有「不声明给模型的工具」时调 `declarePending`，把 server 的 namespace 登记为 pending（`ready` 在失败 / 需登录时 reject 带原因）：

```typescript
		const declarePending = (server: McpServer, attempt: Promise<unknown>) => {
			if (!hasIndirectTools(server.entry)) return;
			const ready = attempt.then(() => {
				const connection = server.connection;
				if (connection?.state === "failed") throw new Error(firstLine(connection.error ?? "unknown error"));
				if (connection?.state === "needs-auth") {
					throw new Error(`it needs a sign-in (/mcp login ${server.entry.name})`);
				}
			});
			pi.registerPendingNamespace(serverNamespace(server.entry), ready);
		};
		/** A reconnect is pending like a first connect while the server has no tools registered, such as after a failure. */
		const declarePendingReconnect = (server: McpServer, attempt: Promise<unknown>) => {
			if ((serverTools.get(server.entry.name)?.size ?? 0) === 0) declarePending(server, attempt);
		};
```

`createCodemodeSection` 把这些 pending namespace 合并进 section 的 namespace 列表并置 `pending: true`；`codemodeSection` 把「无工具且 pending」的 namespace 显示为 `connecting: its tools are not listed yet; a call to one by name waits for it`（`PENDING_NOTE`）。

**Why This Shape**：连接延迟从「阻塞首轮 prompt」挪到「只有真正点名的调用才付等待成本」——首轮请求不再等所有 MCP server 连完（大幅降低冷启动延迟），而模型在 section 里看得到哪些 namespace 还在连、可以决定先做别的。此前 `reachesTools` 是一套各扩展自己实现的启发式正则，漏词就漏注册；改成 `[]` + `ready` promise 后，等待逻辑只有一处、成功/失败/超时三种结局都能精确表达，且脚本与 `tool_search` / 资源工具各自等待、互不拖累。代价是脚本里点名 pending 工具时可能等最多 1 分钟——这是刻意的超时上限，防止坏 server 挂住整个脚本。

## MCP as a Built-in Extension

需要先纠正一个常见误述：源码与 CHANGELOG 里**没有「native MCP support」这个字面说法**，真相是 **MCP 以内置扩展 `createMcpExtension()` 一等接入**，客户端自带 JSON-RPC（`packages/mcp/src/protocol/jsonrpc.ts`）与多种 transport，**不依赖官方 MCP SDK**。工具注册为 `mcp__<server>__<tool>`，默认 `exposure:"codemode"`（对模型不可见，只从脚可达），脚本用 `api()` 发现它们（旧入口 `searchTools()` / `describeNamespace()` 仍保留）。v1.10 的头部注释已改写为 pending namespace 语义（`packages/coding-agent/src/extensions/mcp/index.ts`）：

```ts
/**
 * Built-in MCP integration.
 *
 * Connects the servers from `mcp.json` and the servers extensions register with
 * `pi.registerMcpServer()` when a session starts, and servers registered later right away. A server
 * in `mcp.json` takes precedence over a registered server of the same name. Connections run in the
 * background: the first prompt waits only for servers with `direct` tools. A server with tools not
 * declared to the model is a pending namespace (`pi.registerPendingNamespace()`) until its first
 * connect ends: a codemode script's call to one of its tools waits for it, and `tool_search` and
 * the resource tools wait for every server. Tools are registered as `mcp__<server>__<tool>`. By
 * default (`"exposure": "codemode"`) the tools are only callable from codemode scripts, which keeps
 * MCP tools out of the model's tool declarations: the prompt lists each server as a namespace in
 * the `codemode` section (as connecting until its tools are there), or in the `mcp_servers` section
 * while codemode cannot list it (it failed, or needs a sign-in), and scripts look up its tools with
 * `api()`. The codemode tool is activated for that unless `autoEnableCodemode` is false.
 * `"deferred"` declares the tools to the model once the `tool_search` tool loads them, and
 * activates `tool_search` instead of codemode. `"exposure": "direct"` declares them to the model
 * right away, and `"hidden"` makes them unreachable. `toolExposure` overrides the exposure of
 * single tools. Servers with resources are reached through Codex's `list_mcp_resources`,
 * `list_mcp_resource_templates`, and `read_mcp_resource` tools (resources.ts).
```

（以上为 `mcp/index.ts` 头部注释的连续片段。）

MCP 的 `codemode` exposure 在工具层映射到 `deferred`（只在 `codemode` section 里留一个 namespace、不声明具体工具，由脚本按需发现），差别只在激活哪个发现工具（`packages/coding-agent/src/extensions/mcp/tools.ts`）：

```ts
/**
 * Tool exposure of an MCP exposure. `codemode` and `deferred` both leave tools undeclared, with only
 * their namespace in the `codemode` section; they differ only in which tool the MCP extension
 * activates to reach them.
 */
export function toToolExposure(exposure: McpExposure): ToolExposure {
	return exposure === "codemode" ? "deferred" : exposure;
}
```

`autoEnableCodemode`（默认 `true`）在有 `codemode` server 连接时自动激活 codemode 工具，否则只告警（同 `mcp/index.ts` 的 `ensureDiscoveryActive`）：

```ts
			const needsCodemode = exposures.has("codemode");
			const needsToolSearch = exposures.has("deferred");
			if (!needsCodemode && !needsToolSearch) return;
			// Only a tool of these names that declares `reachesTools` can reach MCP tools; another
			// extension's tool of the same name without it is never activated.
			const tools = pi.getAllTools();
			const hasReachingTool = (name: string) => tools.some((tool) => tool.name === name && tool.reachesTools);
			const hasCodemode = hasReachingTool(CODEMODE_TOOL_NAME);
			const hasToolSearch = hasReachingTool(TOOL_SEARCH_TOOL_NAME);
			const active = pi.getActiveTools();
			const activate: string[] = [];
			if (needsCodemode && hasCodemode && autoEnableCodemode && !active.includes(CODEMODE_TOOL_NAME)) {
				activate.push(CODEMODE_TOOL_NAME);
			}
			if (needsToolSearch && hasToolSearch && !active.includes(TOOL_SEARCH_TOOL_NAME)) {
				activate.push(TOOL_SEARCH_TOOL_NAME);
			}
			if (activate.length > 0) pi.setActiveTools([...active, ...activate]);
```

协议层见 [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)。

## Tool Declarations and Loadout

v1.9 之后可调用工具的声明清单不再进 `description`，而是由 `createCodemodeSection(tools, pending, active, mode, budget)` 写进 system prompt 的 `codemode` section（扩展在 `before_agent_start` 里写 `systemPromptOptions.sections["codemode"]`，pi 只在 section 变化时追加）。`createCodemodeDescription` / `DEFAULT_CODEMODE_INLINE_BUDGET` 这两个符号在 v1.10 已不存在。section 的组装（`tool.ts`）：

```ts
export function createCodemodeSection(
	tools: readonly ToolInfo[],
	pending: readonly PendingNamespace[],
	active: ReadonlySet<string>,
	mode: CodemodeMode,
	budget: number,
): string | undefined {
	const hidden = (tool: ToolInfo) => mode === "only" && tool.exposure === "direct" && active.has(tool.name);
	const listed = tools.filter((tool) => tool.exposure === "codemode" || tool.exposure === "deferred" || hidden(tool));
	const namespaces = new Map<string, DiscoveryNamespace>(
		listed.flatMap((tool) => (tool.namespace ? [[tool.namespace.name, tool.namespace] as const] : [])),
	);
	for (const { namespace } of pending) {
		namespaces.set(namespace.name, { ...(namespaces.get(namespace.name) ?? namespace), pending: true });
	}
	return codemodeSection(
		{
			tools: listed
				.filter((tool) => tool.exposure !== "deferred")
				.map((tool) => ({
					...toCodemodeDeclaration(tool, tool.promptGuidelines),
					namespace: tool.namespace?.name,
				})),
			namespaces: [...namespaces.values()],
		},
		budget,
		new Set(listed.filter(hidden).map((tool) => tool.name)),
	);
}
```

`codemodeSection`（`discovery.ts`）先列无 namespace 的工具名，再每个 namespace 一行（名字 + 描述，描述按 `NAMESPACE_LINES_CHARS = 4096` 总量均匀缩短），然后在 `budget` 内放得下声明的放声明（`selectDeclarations` 逐轮给每组放最便宜的，每个 namespace 都先被代表一轮）；放不下的工具只留名字。`deferred` 工具不列名、但其 namespace 仍列出；pending 且无工具的 namespace 标成 connecting。

`prepareCodemodeLoadout`（`tool.ts`）按 `codemode.mode` 决定声明侧的处置——这是 Codex `exec` 工具模式的翻版：

| `codemode.mode` | 行为 |
| :--- | :--- |
| `on`（默认） | 已声明给模型且「解析结果不是纯文本」的工具，其说明补一句「脚本如何调它、解析成什么」（`describeScriptCall`）；section 只列没有 `direct` exposure 的可调用工具 |
| `only` | 请求里隐藏活跃 `direct` 工具的声明（只藏上次 section 列出的那些），section 把它们连同声明一起列出、无视预算 |

```ts
function prepareCodemodeLoadout(loadout: ToolLoadout, options: CodemodeToolOptions): ToolLoadoutChanges {
	const mode = options.getMode?.() ?? SETTINGS_DEFAULTS.codemode.mode;
	const callable = new Set(getCodemodeCallableTools(loadout.callable).map((tool) => tool.name));
	const declared = loadout.declared.filter((tool) => callable.has(tool.name));
	if (mode === "only") {
		const listed = options.getListedTools?.();
		return {
			hiddenDeclarations: declared
				.filter((tool) => loadout.getExposure(tool.name) === "direct" && (listed?.has(tool.name) ?? true))
				.map((tool) => tool.name),
		};
	}
	return {
		descriptions: Object.fromEntries(
			declared.flatMap((tool) => {
				const description = describeScriptCall(tool);
				return description === undefined ? [] : [[tool.name, description]];
			}),
		),
	};
}
```

两种模式都**按 exposure 而非按活跃集**列工具，所以 `tool_search` 后加载的工具不会改变 section、避免击穿缓存前缀。预算来自 `codemode.inlineBudget`（`token ≈ 字符/4`），**v1.10 默认从 3000 改成 0**——默认只有 namespace 与工具名，声明要靠脚本 `api()` 按需查；把它调大可让 section 内联更多声明。

## Execution Pipeline

`codemode` 工具激活后，模型的一次调用进入 `executeCodemode`（`packages/coding-agent/src/extensions/codemode/execute.ts`，经 `execute.lazy.ts` 懒加载，沙箱首次调用才装载）：

```sequence
Title: executeCodemode 执行链路

participant M as 模型(tool_call: codemode)
participant E as executeCodemode
participant P as parseCodemodeSource
participant W as reserveCodemodeWorker
participant S as CodemodeSandbox(worker+QuickJS)
participant T as 嵌套工具(ctx.executeTool)
participant O as formatOutput/truncate/spill

M->>E: code(原始 JS 字符串)
E->>P: parseCodemodeSource(code)
P-->>E: {code, options:{timeout_ms, max_output_tokens}}
E->>W: reserveCodemodeWorker(signal, timeout) 进程级 worker 槽位
W-->>E: 预留成功/release 回调
E->>S: new CodemodeSandbox({tools,globals,memoryLimit:256MB,wasm,workerUrl})
E->>S: sandbox.execute(code,{signal,store,pendingNamespaces,executePending})
alt 脚本点名 pending namespace 的 api()/调用
  S->>S: waitForPending(ready, 至多 60s) → findToolNamed
end
alt 脚本调 tools.<name>(args)
  S->>T: sandboxTool.execute → ctx.executeTool(name,args,{signal})
  T-->>S: outcome → toScriptValue(structuredContent|text|Error)
end
S-->>E: CodemodeResult{ok,value,output,calls,storeWrites}
E->>O: formatOutput→truncateOutput(budget=max_output_tokens*4)
O->>O: 超预算头尾截断 + spillOutput 写临时文件
E->>E: 成功→appendEntry('codemode-store',{set,delete})
E-->>M: content(头尾)+details{calls,fullOutputPath?}
```

沙箱构造真实代码（同文件）——注意内存上限、`wasm` 与 `workerUrl` 都由宿主注入：

```ts
		sandbox = new CodemodeSandbox({
			tools: sandboxTools,
			globals: [
				...createDiscoveryGlobals(callable, pending, options),
				...(options.models && ctx
					? createModelGlobals(
							ctx.modelRegistry,
							toolCallId,
							ctx.sessionManager.getSessionId(),
							calls,
							publish,
							addModelUsage,
							addGeneratedImages,
						)
					: []),
			],
			timeoutMs: Math.max(1, Math.round(deadline - waitedMs)),
			memoryLimitBytes: CODEMODE_MEMORY_LIMIT_BYTES,
			wasm: loadQuickJSWasm(getQuickJSWasmPath()),
			workerUrl: getCodemodeWorkerSpecifier(),
			acquireWorker: () => {
				if (!reserved) throw new Error("The script already settled");
				// From here the sandbox releases the slot when the worker actually exits.
				reserved = false;
				return releaseCodemodeWorker;
			},
		});
		const store = ctx ? readCodemodeStore(ctx.sessionManager.getBranch()) : {};
		result = await sandbox.execute(code, {
			signal,
			store,
			pendingNamespaces: pending.names,
			executePending: pending.execute,
		});
```

对比 v1.5.2：`createDiscoveryGlobals(callable, samples, options)` 的第二参从工具样本表换成 pending 快照 `pending`；`execute()` 多传了 `pendingNamespaces` / `executePending`——VM 遇到点名 pending namespace 的工具调用时把调用交给宿主 `executePending` 去等待/寻址。`createModelGlobals` 多了一个 `sessionId` 参数（把会话 id 透传给 `models.classify` / `generateImages`）。

关键细节：

- **worker 槽位**：`reserveCodemodeWorker` 先按到达顺序预留进程级并发容量（默认 2，可由 `PI_CODEMODE_MAX_WORKERS` 调），等待也计入脚本截止；`signal` abort 直接返回 `"aborted"` 且脚本不启动，防止大量并发把机器打满。v1.10 另加 `CODEMODE_WORKER_WAIT_MS = 60_000` 上限：所有 worker 都被「等另一个 codemode 的脚本」占住时（进程内 subagent 自调用），最多等 60 秒就失败，避免互相死锁。
- **大输出**：合并文本超预算（默认 `10000×4=40000` 字符）时保留头尾各半、中间提示截断了多少，并把完整文本写临时文件（`writeOutputFile("pi-codemode", ".txt", text)`），结果的 `details.fullOutputPath` 告诉模型去哪读全文。
- **`store` 落盘**：执行前 `readCodemodeStore(branch)` 遍历分支上所有 `customType === "codemode-store"` 的条目，从根到当前依次 `delete` 后 `set`，构建成 `Map` 传进 VM；成功后 `appendEntry(CODEMODE_STORE_ENTRY_TYPE, {set, delete})` 追加为新条目——于是**每个分支只看到自己路径上写的值**，符合分支敏感原则。

## Result Shape and Errors

`CodemodeResult`（`packages/codemode/src/types.ts`）是一个判别联合，失败也保留到出错点为止的 `output`：

```ts
export type CodemodeResult =
	| {
			ok: true;
			value: unknown;
			output: CodemodeOutputItem[];
			calls: CodemodeCall[];
			storeWrites: CodemodeStoreWrites;
			during?: CodemodeDuring;
	  }
	| {
			ok: false;
			error: CodemodeError;
			output: CodemodeOutputItem[];
			calls: CodemodeCall[];
			during?: CodemodeDuring;
	  };
```

- `output`：有序项 `{type:"text",text,console?}` 或 `{type:"image",data(base64),mimeType}`；
- `calls`：`{name,status,durationMs}[]`，status 为 `ok`/`error`/`cancelled`；
- `storeWrites`：仅成功执行报告 `{set, delete}`；
- `during`：仅 `start()` 确定性运行里脚本自己结束时，VM 正在处理的那个结果（`seq` 与已发出的调用数 `issued`）；
- 脚本失败**永不 reject**：`execute()` 把失败包成 `{ok:false}`。

错误分四类（`CodemodeErrorKind`）：`script`（抛错/解析失败）、`timeout`（截止到期或 inline 用尽 interrupt budget）、`aborted`（调用方 signal 或沙箱关闭）、`sandbox`（VM/传输在脚本控制之外失败，如 wasm trap、缺 worker 文件、remote 挂掉）。

## Timeout, Cancellation, and Memory

- **取消**：顶层 `signal` 透传进 `sandbox.execute` 与每个嵌套 `ctx.executeTool`；执行后仍 `"running"` 的调用统一改标 `"cancelled"`；`finally` 里 `sandbox.close()`。
- **超时**：`@options timeout_ms` 覆盖单次截止；执行器把 `timeoutMs` 设为 `Math.max(1, Math.round(deadline - waitedMs))`（扣掉等 worker 的时间），不传则回落沙箱默认 `300000`ms；到期即 `finish({kind:"timeout"})`。
- **内存**：Pi 钉 `256 MiB`；沙箱默认仅受 wasm32 4 GiB 限制。
- **interrupt budget**：仅 `InlineCodemodeSandbox`（调用线程上跑）需要——QuickJS 同步执行时宿主的定时器与 abort 都跑不起来，改用轮询计数中断（`packages/codemode/src/runtime/inline.ts`）：

```ts
 * Solution: an interrupt budget. QuickJS polls its interrupt handler periodically while a script
 * runs; this launcher counts the polls across the whole execution and interrupts the script once
 * the count passes the budget. The execution then fails with `kind: "timeout"`. The deadline and
 * abort signal still work whenever the script waits on a tool, since the event loop runs then.
 *
 * The rate of polls depends on the code and the machine. Measured with a tight loop: about 50,000
 * per second of CPU on an Apple M-series laptop and about 10,000 per second on Cloudflare Durable
 * Objects (October 2026). The default of 100,000 allows roughly 2 to 10 seconds of uninterrupted
 * computation; keep it well below the platform's own CPU limit, because hitting that limit resets
 * a Durable Object instead of failing one script.
```

## Deterministic Execution

`CodemodeSandboxBase.start()` 用于「宿主控制工具应答、可重放」的场景（如 durable code mode）：相同 fingerprint + 相同 `startedAt`/`seed`/tools/`store` + 相同 `seq` 顺序 → 任何 VM 产生相同调用与输出，可在重启后重放（`packages/codemode/src/runtime/execution.ts`）：

```ts
	/**
	 * Run `code` deterministically, with the caller answering its calls: the same script, start time, seed, tools,
	 * globals, and store, answered with the same results in the same `seq` order, makes the same calls with the same
	 * arguments and produces the same output, on any VM with the same fingerprint. A host can therefore replay it
	 * after a restart. The VM runs in UTC, its clock reads `startedAt` and then the `now` of the result being
	 * processed, its randomness comes from `seed`, and `WeakRef` and `FinalizationRegistry` do not exist.
	 *
	 * The sandbox's own tools and globals are not used: the run declares its own, and every call goes to
	 * `options.onCall`. Never rejects for script failures; abort through `options.signal` to end the run with an
	 * error the script cannot catch.
	 */
	start(code: string, options: CodemodeRunOptions): CodemodeRun {
```

- `onStarted(fingerprint)` 在脚本运行前、任何调用前给出指纹（引擎版本、prelude 哈希、limits）；
- `deliver(seq, now, id, outcome)`：结果编号 `1,2,...` 无缺号，VM 严格按序应用（乱序到达先缓存等缺号），校验 `seq` 只此一次、`now` 必须有限、`id` 必须是正在等待的调用；拒绝在脚本里变成携带 `properties` 的 `Error`（`name`/`message`/`stack` 被忽略）。

## Safety Boundary

安全模型是「**最小能力**」：VM 里没有任何宿主资源通道，唯一对外动作是调用注入的工具。

- 沙箱本身**不提供**文件系统/网络/进程——脚本能读文件、跑命令，是因为 `read`/`bash` 等工具被显式注入，而非 VM 自带。
- 工具的权限检查、钩子、确认框在嵌套调用上完全复用；想让 codemode 跑在真隔离里，须把底层工具接去容器 / OpenShell 等（见 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)）。
- exposure 约束：`direct` 与 `codemode`/`deferred` 工具可达，`model-only` 与 `hidden` 不可被脚本调；`codemode` 自身永远从脚本可达集里剔除。

## Codex exec Compatibility

内置 `codemode` 工具**兼容 Codex 的 `exec` 工具**，`codemode.mode` 语义对应 Codex 的工具模式（`on` / `only`）。大结果同样写 JSON 临时文件、嵌套调用同样不进上下文——这是 Pi 选「脚本化工具编排」而非「堆 sub-agent」路线的一环，也是它与 Codex 在「代码执行」维度上对标的接口。

## Corrections

| 常见误述 / v1.5.2 旧结论 | v1.10.0 源码事实 |
| :--- | :--- |
| `codemode` 的 `description` 随可调用工具动态改写、把声明内联进去 | v1.9 起 `description: describeScripts(...)` 固定全会话一致；工具与 namespace 清单搬进 system prompt 的 `codemode` section |
| `createCodemodeDescription()` / `getScriptReach()` / `DEFAULT_CODEMODE_INLINE_BUDGET` 是核心符号 | v1.10 源码已无这三个符号：描述来自 `discovery.ts` 的 `CODEMODE_DESCRIPTION`，`reachesTools: () => []`，预算走 `settings.codemode.inlineBudget` |
| 脚本只能调用「脚本开始前已注册」的工具，MCP 靠 `reachesTools` 正则从脚本词猜要补注册哪个 server | v1.10 用 pending namespace：`registerPendingNamespace` + `ready`，脚本执行器自己等待点名的 namespace（最多 1 分钟）；`reachesTools` 恒为 `[]` |
| discovery 全局只有 `searchTools` / `describeTool` / `describeNamespace` | v1.9 起 `DISCOVERY_GLOBALS = ["api","searchTools","describeTool","describeNamespace"]`，`api()` 是首选入口，搜索用 Okapi BM25（k1=1.2, b=0.75） |
| `codemode.inlineBudget` 默认 3000，section 默认内联大量声明 | v1.10 默认改为 **0**：默认只列 namespace 与工具名，声明靠脚本 `api()` 按需查 |
| MCP 工具只能靠 `searchTools()` / `describeNamespace()` 发现 | 首选 `api(namespace)` / `api("tool.name")` / `api({query,namespace?})`，返回紧凑 TS 声明；旧入口仍保留兼容 |
| `models.generateImages()` 只有两参 | v1.7 起第三参 `{aspectRatio?, size?}`，未知键抛错（Radius / OpenRouter 图像模型） |

## Links

- [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Tools：工具系统](/docs/CS/AI/LLM/Agent/Product/Pi/Tools.md)
- [Durable：可重放执行](/docs/CS/AI/LLM/Agent/Product/Pi/Durable.md)
- [Events：事件流](/docs/CS/AI/LLM/Agent/Product/Pi/Events.md)

## References

- [earendil-works/pi 仓库（v1.10.0）](https://github.com/earendil-works/pi/tree/v1.10.0)
- [pi-codemode 源码入口](https://github.com/earendil-works/pi/blob/v1.10.0/packages/codemode/src/index.ts)
- [pi-codemode 共享执行基类](https://github.com/earendil-works/pi/blob/v1.10.0/packages/codemode/src/runtime/execution.ts)
- [pi-codemode discovery（api/搜索/命名）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/codemode/src/discovery.ts)
- [pi-codemode ranking（Okapi BM25）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/codemode/src/ranking.ts)
- [pi-codemode names（标识符/名字归一）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/codemode/src/names.ts)
- [codemode 工具定义](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/extensions/codemode/tool.ts)
- [codemode 执行器（pending namespaces）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/extensions/codemode/execute.ts)
- [PendingNamespace 类型与 ExtensionAPI](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/extensions/types.ts)
- [registerPendingNamespace 实现（loader）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/extensions/loader.ts)
- [内置 MCP 扩展](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/extensions/mcp/index.ts)
