# Pi Stream Normalization

## Introduction

> 版本锚点：本文按 **v1.10.0**（commit `23b38e60`，2026-12-11 发布）源码核验；结论以源码为准。`AssistantMessageEvent` 联合与 Anthropic / 消息转换片段两版一致，v1.6→v1.10 的变化集中在 API 面扩充（google-interactions / Google AI Ultra）、`onResponse` 覆盖语义、`Usage.imageOutput` 与图像生成选项——见文末 Corrections。

`pi-ai` 对接几十家模型 API，但 agent 核心只认一套事件类型。这套归一层集中在 `packages/ai/src/api/`：每个 API 适配器把 provider 原生的 SSE / 二进制流读成 `AssistantMessageEvent` 序列，同时把响应逐步累积到一个 `partial: AssistantMessage` 上。理解它的核心是抓住两点：**事件是生命周期语义（start/delta/end），不是数据快照**；**各家差异尽量在编译期与 provider 元数据里消化，不泄漏到核心**。

## The Unified Event Contract

`types.ts` 定义的 `AssistantMessageEvent` 是一个判别联合。除了 `start` / `done` / `error`，text、thinking、toolCall 三类块各有 start/delta/end 三段；`done` 与 `error` 都携带完整的 `AssistantMessage`（字段名分别是 `message` 与 `error`）：

```ts
export type AssistantMessageEvent =
	| { type: "start"; partial: AssistantMessage }
	| { type: "text_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "text_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "text_end"; contentIndex: number; content: string; partial: AssistantMessage }
	| { type: "thinking_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "thinking_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "thinking_end"; contentIndex: number; content: string; partial: AssistantMessage }
	| { type: "toolcall_start"; contentIndex: number; partial: AssistantMessage }
	| { type: "toolcall_delta"; contentIndex: number; delta: string; partial: AssistantMessage }
	| { type: "toolcall_end"; contentIndex: number; toolCall: ToolCall; partial: AssistantMessage }
	| {
			type: "done";
			reason: Extract<StopReason, "stop" | "length" | "toolUse" | "deferred">;
			message: AssistantMessage;
	  }
	| { type: "error"; reason: Extract<StopReason, "aborted" | "error">; error: AssistantMessage };
```

类型注释里有一条关键约束：**`partial` 是「截至当前累积的响应」这一共享可变对象，不是事件时刻的快照**。text/thinking 块在 `*_start` 时为空，只在 `*_delta` 里增长，权威结论是 `*_end`；redacted thinking 可能一出生就完整且没有 delta；`toolcall_start` 时的参数还是 provider 特有格式，真正的 JSON 更新在 `toolcall_delta`。把 `partial` 当成事件时刻的不可变快照是这一层最常见的误读。

## Provider Event Loop

以 Anthropic 适配器为例，它先把 SSE 字节流解成原生事件（`iterateSseMessages` → `iterateAnthropicEvents`，后者对 `sse.data` 做带修复的 JSON 解析），然后逐事件映射。映射代码体现了两个设计决策：

1. **映射状态不放在输出内容块上**：用一张 `openBlocks` Map 保存 provider 块索引到内容索引的关联和工具参数流解析器，避免临时状态泄漏进 `partial`。
2. **usage 在 `message_start` 就抓取**：即使流被中途 abort，输入 token 计数也不会丢：

```ts
			stream.push({ type: "start", partial: output });

			// Stream state per Anthropic block index, kept off the content blocks so it never reaches partials.
			const openBlocks = new Map<number, { contentIndex: number; arguments?: ToolCallArgumentsStream }>();
			const openBlock = (anthropicIndex: number) => {
				const open = openBlocks.get(anthropicIndex);
				return open === undefined ? undefined : { ...open, block: output.content[open.contentIndex]! };
			};

			for await (const event of iterateAnthropicEvents(response, options?.signal)) {
				await options?.onProviderStreamEvent?.(event, model);
				if (event.type === "message_start") {
					output.responseId = event.message.id;
```

块开始时，text / thinking / redacted_thinking / tool_use 分别 push 对应的 `*_start`；其中 redacted thinking 被替换成占位文本 `[Reasoning redacted]` 并保留签名，tool_use 的名字在 OAuth 会话里还要经过 `fromClaudeCodeName()` 反查：

```ts
					} else if (event.content_block.type === "redacted_thinking") {
						output.content.push({
							type: "thinking",
							thinking: "[Reasoning redacted]",
							thinkingSignature: event.content_block.data,
							redacted: true,
						});
						openBlocks.set(event.index, { contentIndex: output.content.length - 1 });
						stream.push({ type: "thinking_start", contentIndex: output.content.length - 1, partial: output });
					} else if (event.content_block.type === "tool_use") {
						output.content.push({
							type: "toolCall",
							id: event.content_block.id,
							name: isOAuth
								? fromClaudeCodeName(event.content_block.name, currentTools)
								: event.content_block.name,
							arguments: (event.content_block.input as Record<string, any>) ?? {},
						});
```

## Simple vs Raw Stream and Thinking Translation

`streamSimple()` 是给「不想处理 provider 细节」的调用方的入口。v1.10 把它改成一层薄包装：`streamSimple` 把空的 `settings` 交给 `streamSimpleWith`，后者先做鉴权断言，再按模型能力把统一的 thinking level 翻译成 provider 参数——**支持自适应思考的新模型用 effort 等级，老模型用 budget**。`anthropicMessagesStreams(settings)` 则用同一函数把持久 settings 应用到该 provider 的每个请求（settings 打底、单次 options 覆盖）：

```ts
export const streamSimple: StreamFunction<"anthropic-messages", SimpleStreamOptions> = (model, context, options) =>
	streamSimpleWith(model, context, {}, options);

/** `stream` and `streamSimple` with `settings` applied to every request; a request's own options win. */
export function anthropicMessagesStreams(settings: AnthropicMessagesSettings): ProviderStreams {
	return {
		stream: (model: Model<"anthropic-messages">, context: TranscriptContext, options?: AnthropicOptions) =>
			stream(model, context, { ...settings, ...options }),
		streamSimple: (model: Model<"anthropic-messages">, context: TranscriptContext, options?: SimpleStreamOptions) =>
			streamSimpleWith(model, context, settings, options),
	};
}

function streamSimpleWith(
	model: Model<"anthropic-messages">,
	context: TranscriptContext,
	settings: AnthropicMessagesSettings,
	options?: SimpleStreamOptions,
): AssistantMessageEventStream {
	if (!getAnthropicFederation(model, options?.apiKey, options?.headers, options?.env)) {
		assertRequestAuth(model.provider, options?.apiKey, options?.headers);
	}

	const base = {
		...settings,
		...buildBaseOptions(model, context, options, options?.apiKey),
		toolChoice: options?.toolChoice,
	} satisfies AnthropicOptions;
	if (!options?.reasoning) {
		// ... thinkingEnabled:false 的分支
	}

	// For models with adaptive thinking: use an effort level.
	// For older models: use budget-based thinking.
	if (model.compat?.forceAdaptiveThinking === true) {
		const effort = mapThinkingLevelToEffort(model, options.reasoning);
```

这解释了为什么模型目录里要有 `thinkingLevelMap` / `compat` 元数据：它们把「七档思考级别」这类统一概念翻译成各家能接受的形态，因此适配器不需要为 thinking 写第二套事件语义。`settings` 这层（v1.10）让宿主能给同一 provider 配持久默认（如 baseUrl / headers / 思考偏好），而不必改写每次的 options。

## Compat and Message Transformation

`compat.ts` 是一个聚合再导出层：它把各家 `.lazy.ts` 入口、`env-api-keys.ts`、`images.ts`、内置 images provider 注册一起导出，并提供 `getModel` / `getModels` / `getProviders` 和 `registerApiProvider()`。`transform-messages.ts` 与各 API 文件里的 `convert*` 函数负责把统一的 `AgentMessage[]` 转成具体 provider 的 request body——包括把工具定义、system 消息、图片块、思考签名放到对方期待的位置。消息转换与流式归一是对称的两半：前者「进」，后者「出」。v1.10 的 `compat.ts` 只比 v1.5.2 多注册了一条 API 入口（`google-interactions`），聚合层的形状未变——各家差异仍被挡在适配器内部。

## Corrections

| 常见误述 / v1.5.2 旧结论 | v1.10.0 源码事实 |
| :--- | :--- |
| `partial` 是事件时刻的响应快照 | 它是共享的可变累积对象，`*_start` 时块为空，`*_end` 才是权威值 |
| 工具参数在 `toolcall_start` 就完整 | `toolcall_start` 时是 provider 特有格式，JSON 更新走 `toolcall_delta` |
| redacted thinking 会丢失 | 被替换成 `[Reasoning redacted]` 占位文本并保留签名与 `redacted` 标记 |
| 映射状态挂在输出 content block 上 | 用独立的 `openBlocks` Map，映射状态不进入 `partial` |
| usage 只能在流结束时统计 | `message_start` 就抓取输入/输出/缓存 token，中途 abort 也有输入计数；v1.10 的 `Usage` 还多了可选的 `imageOutput`（图像输出 token，是 `output` 的子集） |
| thinking 级别在所有模型都是同一参数 | `streamSimpleWith()` 按 `compat.forceAdaptiveThinking` 分流到 effort 或 budget |
| `streamSimple()` 的函数体就是鉴权 + thinking 分流（v1.5.2 旧片段） | v1.10 `streamSimple` 只是 `streamSimpleWith(model, context, {}, options)` 的薄包装；实际逻辑在 `streamSimpleWith`，多了 `settings` 打底层（`anthropicMessagesStreams(settings)` 复用它） |
| `onResponse` 只在首次成功响应、消费 body 前触发 | v1.10 明确：每个 HTTP 响应都触发（含错误响应与重试），成功响应在消费 body 前；覆盖范围依 provider/transport，有的只报部分响应或空 headers |
| API / 图像 / 鉴权集合固定（v1.5.2） | v1.10 `KnownApi` 增 `google-interactions`、`KnownProvider` 增 `google-ai-ultra`、`KnownImageApi` 增 `openrouter-chat-images`/`pi-image`；`ImagesOptions` 增 `aspectRatio` / `size` / `sessionId`（供 codemode `models.generateImages()` 透传） |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Model Resolution：模型解析与 provider 组合](/docs/CS/AI/LLM/Agent/Product/Pi/ModelResolution.md)
- [Auth and Images：鉴权与图像分支](/docs/CS/AI/LLM/Agent/Product/Pi/AuthAndImages.md)
- [AgentLoop：agent 主循环](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md)

## References

- [统一事件类型（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/types.ts)
- [Anthropic Messages 适配器（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/api/anthropic-messages.ts)
- [OpenAI Completions 适配器（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/api/openai-completions.ts)
- [消息转换（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/api/transform-messages.ts)
- [Compat 聚合层（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/compat.ts)
