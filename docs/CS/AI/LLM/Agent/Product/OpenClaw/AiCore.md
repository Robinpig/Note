## Introduction

`packages/ai` 228 个非测试源文件（`providers/` 81、`transports/` 87、`utils/` 24、`internal/` 13，其余在根上），配 `packages/llm-core` 14 个。它是**模型调用的全部实现**：从"我要哪个模型、带什么上下文"到"一条 SSE 字节流怎么变成 assistant 消息"。

它对外只暴露一个运行时：

```ts
const runtime = createLlmRuntime();
const stream = runtime.stream(model, context, options);
for await (const event of stream) { ... }
const message = await stream.result();
```

这个包的目录结构本身就是一张地图：

| 目录 | 职责 | 为什么单独成层 |
| :--- | :--- | :--- |
| `llm-core` | 类型契约：`Api`、`Model`、`Context`、事件、`StreamOptions` | 让 agent-core 与 transports 都依赖类型而不互相依赖 |
| 根目录 | 运行时装配：注册表、`stream`/`complete`、host、转录转换 | 唯一知道"哪个 api 对应哪个实现"的地方 |
| `transports/` | 协议实现：SSE 解帧、请求体构建、续传、缓存标记 | 按"线上协议"切，不按厂商切 |
| `providers/` | 厂商细节：参数映射、消息投影、能力契约 | 按"厂商"切，被 transports 复用 |

注意 `transports/` 与 `providers/` 是两个正交维度：`anthropic-payload-policy.ts` 在 transports，`anthropic-model-contract.ts` 在 providers。前者管"发出去的 HTTP 请求长什么样"，后者管"这个模型支持什么"。

## Mental Model

### Ten Known APIs, One Open String

```ts
export type KnownApi =
  | "openai-completions"
  | "mistral-conversations"
  | "openai-responses"
  | "azure-openai-responses"
  | "openai-chatgpt-responses"
  | "anthropic-messages"
  | "bedrock-converse-stream"
  | "google-generative-ai"
  | "google-interactions"
  | "google-vertex";

export type Api = KnownApi | (string & {});
```

`(string & {})` 不是偷懒：它让扩展可以注册自己的 api 名而不用改这个包，同时保留 `KnownApi` 的自动补全。代价是 `switch (api)` 永远不可能穷尽，所以注册表用 `Map` 而不是 `Record`。

### A Stream Is Three Pieces

```ts
export interface AssistantMessageEventStreamContract extends AsyncIterable<AssistantMessageEvent> {
  push(event: AssistantMessageEvent): void;
  end(result?: AssistantMessage): void;
  result(): Promise<AssistantMessage>;
}
```

`push` / `end` / `result` 的分工很关键：**事件流和最终结果是同一个对象的两面**。调用方可以只 `await result()` 不消费事件（`complete()` 就是这么实现的），也可以只消费事件不等结果。底层 `EventStream` 用 `isComplete` / `extractResult` 两个函数把"哪个事件代表结束"和"从哪个事件取结果"参数化。

事件只有 11 种，且严格成对：

```
start
text_start → text_delta* → text_end
thinking_start → thinking_delta* → thinking_end
toolcall_start → toolcall_delta* → toolcall_end
done(reason: stop|length|toolUse) | error(reason: aborted|error)
```

`done` 与 `error` 的 `reason` 是**受限子集**：`done` 不允许 `aborted`/`error`，`error` 不允许 `stop`/`length`/`toolUse`。这样消费端可以只看事件类型就决定走成功还是失败路径。

顺带一个实现细节：thinking 块的增量被记了账。

```ts
export function appendAssistantThinking(block: ThinkingContent, delta: string): void {
  const before = block.thinking;
  block.thinking += delta;
  thinkingAppends.set(block, { before, after: block.thinking, delta });
}
```

`readAssistantThinkingAppend(block, previous)` 只有在 `before === previous && after === block.thinking` 时才返回 delta——**被外部改过的块不会再被当成增量**。这防的是"同一块被两个消费者各拼一次"。

### `StreamOptions` Holds the Whole Policy Surface

```ts
export type Transport = "sse" | "websocket" | "websocket-cached" | "auto";

export interface StreamOptions {
  transport?: Transport;
  cacheRetention?: CacheRetention;           // none | short | long
  promptCacheTtl?: "30m" | "12h";
  cachePrewarm?: true;
  promptCacheKey?: string;
  onPayload?: (payload: unknown, model: Model) => MaybePromise<unknown>;
  onResponse?: (response: ProviderResponse, model: Model) => void | Promise<void>;
  onProviderWait?: (reason: "response" | "slot" | null) => void;
  onActiveResponse?: (control: {
    steer(messages: readonly UserMessage[]): Promise<boolean>;
    needsContinuation?: () => boolean;
  }) => (() => void) | void;
  asyncToolExecution?: boolean;
  /** @deprecated Ignored by built-in text transports; retries are owned by the host runner. */
  maxRetries?: number;
}
```

三个值得单独说的：

- **`maxRetries` 已废弃**，注释写得很直白：内置文本传输不重试，重试归 host runner。传输层只管一次请求。
- **`onActiveResponse.steer()`**：一轮对话还没结束时就能插话。这是 steering 的传输层入口，agent-core 的检查点靠它落地。
- **`onPayload` 可以改请求体**：返回新对象即替换。插件、脱敏、签名都在这一层做。

<div style="text-align: center;">

![](./img/openclaw-ai-core.svg)

</div>

<p style="text-align: center;">图 1. AiCore 的四层：契约（llm-core）→ 注册与运行时 → 转录转换 → 四家传输；下带是三种互不相同的"缓存"、工具参数终态与成本记账。</p>

## Registration and Runtime

### The API Is Pinned at Registration

```ts
function wrapStream<TApi extends Api, TOptions extends StreamOptions>(
  api: TApi,
  stream: StreamFunction<TApi, TOptions>,
): ApiStreamFunction {
  return (model, context, options) => {
    if (model.api !== api) {
      throw new Error(`Mismatched api: ${model.api} expected ${api}`);
    }
    return stream(model as Model<TApi>, context, options as TOptions);
  };
}
```

注册表 `Map<api, provider>`，取用时按 `model.api` 查；查不到就 `No API provider registered for api: ${api}`。`wrapStream` 那道错配检查是为了防"注册了 anthropic 的实现，却拿 openai 的 model 调进来"——这类错误在类型上过得去（都是 `Model<Api>`），只有运行时能拦。

`registerApiProvider(provider, sourceId)` 的 `sourceId` 用来整批卸载：扩展卸载时 `unregisterApiProviders(sourceId)` 一次清掉自己注册的所有 api。没有 `sourceId` 的话，一个插件崩了就只能全量重建注册表。

### host: Injecting fetch, Clock and Crypto

`AiTransportHost` 是这个包能在**浏览器**里跑的原因。它把 `fetch`、`randomUUID`、`sha256` 之类宿主能力抽成接口，再用 AsyncLocalStorage 做成作用域：

```ts
const runtime = createNodeLlmRuntime(registry, { fetch: myFetch });
// 之后所有在该作用域内发起的请求都用 myFetch
```

浏览器没有 AsyncLocalStorage，所以有一条退路：

```ts
if (!supportsScopedAiTransportHosts()) {
  // retainUnscopedStreamLifetime：先把事件缓冲，等生产结束再放行
}
```

`retainUnscopedStreamLifetime` 做的事很朴素但必要：**在无法携带上下文的环境里，先把流里的事件夹住，保证每一步回调都在同一个 host 下执行，且流不会在 host 释放后被继续写**。代价是浏览器里多一份事件缓冲。

### Transcript Conversion: The Model Sees a Different Shape

`transformMessages` 是所有传输的公共前置。它做四件事：

1. **非视觉模型吞图**：`"(image omitted: model does not support images)"`，工具结果里的图另有一句 `"(tool image omitted: model does not support images)"`——两者分开，是因为用户会疑惑"我明明发了图"还是"工具截图怎么没了"。
2. **runtime context 消息投影**：把内部注入的上下文包进固定信封，并**同步平移 data range 偏移**（`RUNTIME_CONTEXT_HEADER.length + 1 + escape...`），否则压缩/裁剪按字节切片时会切错位置。
3. **失败轮次重放分类**（下节展开）。
4. **工具参数按 replay 预算裁剪**：`boundToolCallArgumentsForReplay`。

### Failed Turns: keep / marker / drop

```ts
export function resolveFailedAssistantReplay(
  message: AssistantTurnLike,
  options: { pairingAware: boolean },
): "keep" | "drop" | "marker";
```

三种结论：

- `keep`：这一轮里有 `toolCall` **且**调用方声明能处理配对（`pairingAware`），或者 `errorCode === REPETITIVE_OUTPUT_ERROR_CODE`。后者例外，因为那是被判"复读"而中止的，内容本身没坏。
- `marker`：有真实文本但没跑完 → 换成 `"[This turn failed before it completed. Do not redo its work without confirming with the user first.]"`。**保留"曾经试过"的事实，去掉半截内容**，防止模型看到半句话就接着往下编。
- `drop`：只有 fallback 文本（`"[assistant turn failed before producing content]"`）或空 → 整条扔掉。

为什么要区分 `marker` 和 `drop`？因为一条空失败在历史里毫无信息量，而一条"写了三段就断了"的记录有价值——它解释了为什么用户会重问。

## Four Transports

### completions: Everything Starts With SSE Framing

```ts
export function* decodeSseFrames<T>(...)
export async function* iterateSseFrames<T>(...)
```

`data: {...}` 逐行拼、遇到空行派发。这一层还负责三件"脏活"：

- **usage 兼容**：有些兼容端点不在流里给 usage，`supportsUsageInStreaming` 之类的 compat 开关决定要不要在末尾补一次计数请求；
- **工具调用增量拼接**：`coerceTransportToolCallArguments` 把字符串/对象两种形态统一成对象，失败则落到终态错误码。

```ts
const MALFORMED_TOOL_CALL_TERMINAL_ERROR_CODE = "malformed_tool_call_arguments";
const EMPTY_TOOL_RESULT_TEXT = "(no output)";
```

`"(no output)"` 是空工具结果的占位——**不能发空字符串**，很多端点会把空 content 当非法请求。

- **协作让出**：流解析是 CPU 密集的，所以有明确的让出预算：

```ts
const MODEL_STREAM_COOPERATIVE_YIELD_INTERVAL_MS = 6;
const MODEL_STREAM_COOPERATIVE_YIELD_BUDGET = 64;
const MODEL_STREAM_START_WORK = 8;
```

每处理 6ms 或 64 个事件就让出一次事件循环，避免一条高速流把主线程堵死（UI 直接卡住的那种）。

### responses: Continuation Is a Lease, Not a Cache

这是整个包最反直觉的一块。OpenAI Responses 支持 `previous_response_id`，但**上一轮的 response id 只能被消费一次**——两个并发请求都用它，服务端状态就分叉了。所以这里实现的是 claim/commit 语义：

```ts
export function claimOpenAIResponsesHttpContinuation(params): ... {
  const previous = httpContinuationEntries.get(key);
  if (previous?.kind === "claimed") {
    return undefined;           // 已经有人在用了，这轮走全量
  }
  ...
  httpContinuationEntries.set(key, { kind: "claimed", sessionId, owner });
  return { request: continuationRequest, fullRequest, commit };
}
```

三个常量把这份"租约表"的边界写死：

```ts
const HTTP_CONTINUATION_IDLE_TTL_MS = 90 * 60 * 1000;
const MAX_HTTP_CONTINUATION_READY_ENTRIES = 1000;
const MAX_HTTP_CONTINUATION_RETAINED_BYTES = 64 * 1024 * 1024;
```

90 分钟没人用就过期、最多 1000 条、最多留 64 MiB。**这是内存里的会话态，不是缓存响应**：它存的是"上一轮请求指纹 + 响应 items"，用来算这一轮能不能只发增量。

`store: false` 的请求直接跳过续传：

```ts
if (entry?.kind !== "ready" || entry.state.lastRequest.store === false || params.request.store === false) {
  return undefined;
}
```

因为服务端没存，`previous_response_id` 无意义——这时 `fullRequest` 才是唯一正确选择。`read`（判断能不能续）和 `claim`（占住）分开，是因为中间可能夹一次 `restoreRequest`（从落盘恢复上一轮状态）。

### anthropic: Only Four Prompt-Cache Breakpoints

```ts
const ANTHROPIC_CACHE_CONTROL_LIMIT = 4;
```

这是 Anthropic 的硬约束：一条请求里 `cache_control` 标记最多 4 处。所以这里不能"每块都标"，必须**选出 4 个最值钱的位置**：通常是 system 尾部、最近若干轮 user 边界、以及工具定义尾。

还有两处工程细节：

- **system blocks 复用**：`normalizedSystemBlocks` 与 `sessionSharedSystemBlocks` 用 WeakMap/WeakSet 缓存"同一 session 的同一份 system 前缀"，避免每轮重算导致缓存命中失效——**缓存命中的前提是前缀字节完全一致**，任何重排都会让命中率归零。
- **`ANTHROPIC_PUBLIC` 与 `ANTHROPIC_VERTEX` 的能力分叉**：同一个 `anthropic-messages` api，直连和 Vertex 上的可用能力不同（`isDirectAnthropicModel`、`supportsAnthropicServerSideFallback`），payload policy 按 endpoint class 而不是模型名判断。

### google: Two APIs Side by Side

`google-generative-ai` 与 `google-interactions` 是两个不同的 KnownApi，各有自己的请求构建与流消费（`google-stream.ts` / `google-interactions.ts` / `google-thinking-level.ts`）。另有 `clean-for-gemini.ts` 专门洗消息——Gemini 对历史消息的角色交替与空块比 OpenAI 严格得多。

`google-video-slots.ts` 里有个小机制值得一提：视频内容先放**占位槽**，请求前再 `materializeGoogleVideoSlots` 实体化。因为 Gemini 的视频输入需要先上传拿 URI，而构建请求时还不知道 URI。

## Three Kinds of "Cache" That Are Not the Same Thing

| 名字 | 存在哪 | 解决什么 | 关键常量 |
| :--- | :--- | :--- | :--- |
| prompt cache | 厂商侧（前缀哈希） | 重复前缀的计费与延迟 | `ANTHROPIC_CACHE_CONTROL_LIMIT = 4`，`promptCacheTtl: "30m" \| "12h"` |
| response continuation | 本进程内存 | 少发历史，只发增量 | TTL 90 分钟 / 1000 条 / 64 MiB |
| `websocket-cached` transport | 连接本身 | 省 TLS 与握手 | `Transport = "sse" \| "websocket" \| "websocket-cached" \| "auto"` |

把它们混为一谈会导致很典型的误判："我开了缓存为什么还是慢"——prompt cache 省的是 token 计费与前缀计算，websocket-cached 省的是建连，continuation 省的是上传历史。三者可以同时开，也各自独立失效。

## Tool Calls: Three Shapes That Must Be Unified

1. **参数形态**：流里是字符串片段，请求里是 JSON 对象。`coerceTransportToolCallArguments` + `parseTerminalToolCallArguments` 负责收口，失败给终态错误码而不是抛异常——因为"模型生成了坏 JSON"是正常业务，不是程序 bug。
2. **ID 形态**：`openai-responses-tool-call-id-shape.ts` 单独成文件，因为不同端点对 tool_call id 的长度/字符集要求不同，重放历史时必须按目标端点重塑。
3. **空结果形态**：`"(no output)"`。三处都统一，才能让"模型看到的历史"和"下一轮请求"对得上。

## Usage and Cost

`llm-core/usage-cost.ts` 把 token 数与 `Model.cost`（`RawModelCostConfig`，支持 `tieredPricing`）算成钱。它和 `agent-core` 的分工是：**这里只算，不记账**。谁累计、谁落库、谁在超预算时中止，都在上层。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| `Api` 是封闭枚举 | `KnownApi \| (string & {})`，扩展可注册自己的 api 名 |
| 传输层会自己重试 | `maxRetries` 已废弃，注释明确"重试归 host runner" |
| `complete()` 是另一条代码路径 | 它就是 `stream().result()` |
| 事件流的 `done` 可能带 `aborted` | `done.reason` 只允许 `stop`/`length`/`toolUse`，`aborted` 走 `error` |
| 续传等于缓存响应 | 是**租约**：`claimed` 状态下第二个请求拿不到，只能走全量 |
| 续传表无限增长 | 90 分钟 TTL + 1000 条 + 64 MiB 三重上限 |
| Anthropic 缓存标记随便打 | 上限 4 个（`ANTHROPIC_CACHE_CONTROL_LIMIT`） |
| 失败轮次一律丢弃 | 三态：`keep` / `marker`（换成"别重做"提示）/ `drop` |
| 空工具结果发空字符串 | 统一成 `"(no output)"` |
| 坏 JSON 参数会抛异常 | 归为终态错误码 `malformed_tool_call_arguments` |
| 流解析可以一路同步跑完 | 每 6ms / 64 事件让出一次事件循环 |

## 读这一册要记住的三件事
1. **契约先行**：`llm-core` 只有类型与事件流原语；`Api` 开放、`Model` 带 compat 分支、`StreamOptions` 承载全部策略开关（transport / cacheRetention / onPayload / steer）。
2. **注册即绑定**：`Map<api, provider>` + `wrapStream` 的 model.api 校验 + `sourceId` 批量卸载；host 用 AsyncLocalStorage 注入能力，浏览器退化为缓冲。
3. **传输按协议切、厂商细节按厂商切**：SSE 解帧与让出预算在 transports，能力契约与消息投影在 providers；三种"缓存"各管一段，别互相替代。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Models](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Models.md)
- [ModelCatalog](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ModelCatalog.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [AgentCore](/docs/CS/AI/LLM/Agent/Product/OpenClaw/AgentCore.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [Anthropic prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI Responses API](https://platform.openai.com/docs/api-reference/responses)
