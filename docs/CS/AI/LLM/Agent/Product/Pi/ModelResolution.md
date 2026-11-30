# Pi Model Resolution

## Introduction

用户给出的是一个字符串（`/model gpt-6.1-sol:high`、别名、部分 provider 名），模型层要把它变成「哪个 provider + 哪个 model id + 什么 thinking 级别 + 哪套鉴权」。这件事被拆成两个互不知晓的模块：`model-resolver.ts` 负责**文本到模型引用**，`provider-composer.ts` 负责**provider 实例的组装**。理解它们的分工，就理解了为什么换模型不会动会话、也为什么自定义 provider 能在不改动核心的情况下注入。

## Resolving a Model Reference

`resolveModelReference()` 先按可选 provider 约束缩小候选池，再依次尝试精确选择、模糊匹配、thinking 后缀拆分。值得注意的是失败时返回的不只是 `not-found`，还带一个 `target` 描述「最接近的 provider 有哪些模型、去掉后缀后的 id 是什么」——这是给 CLI 报错提示用的：

```ts
export function resolveModelReference(
	request: ModelReferenceRequest,
	models: readonly Model<Api>[],
	usable: (provider: string) => boolean,
): ModelReferenceResult {
	const text = request.text.trim();
	if (!text) return { status: "not-found" };
	const constraint = request.provider?.toLowerCase();
	const pool = constraint ? models.filter((model) => model.provider.toLowerCase() === constraint) : models;
	const result = resolveText(text, request, pool, usable);
	if (result.status !== "not-found") return result;

	const split = splitProviderPrefix(text, pool);
	const anchor = constraint ? pool[0] : pool.find((model) => model.provider === split?.provider);
	if (!anchor) return result;
	const modelText = split?.modelText ?? text;
	const suffix = request.thinkingSuffix === "none" ? undefined : splitThinkingSuffix(modelText);
	return {
		status: "not-found",
		target: {
			provider: anchor.provider,
			providerModels: [anchor, ...pool.filter((model) => model.provider === anchor.provider && model !== anchor)],
			modelText,
			modelId: suffix?.base ?? modelText,
			thinkingLevel: suffix?.thinkingLevel,
		},
	};
}
```

`resolveText()` 的递归顺序有一条硬规则：**thinking 后缀只有在内层解析没有警告时才生效**。如果模型 id 本身已经模糊或可疑，就丢掉后缀级别而不是把不确定性叠加到 thinking 设置上。`strict` 模式更进一步——非法后缀被当作 id 的一部分保留并直接失败，绝不静默解析成另一个模型：

```ts
	if (request.thinkingSuffix === "none") return { status: "not-found" };
	const thinking = splitThinkingSuffix(text);
	if (thinking) {
		const inner = resolveText(thinking.base, request, pool, usable);
		if (inner.status === "not-found") return inner;
		// Only use this thinking level if no warning from inner recursion
		return { ...inner, thinkingLevel: inner.warning ? undefined : thinking.thinkingLevel };
	}
	// Keep an invalid suffix as part of the id and fail, rather than resolve a different model
	if (request.thinkingSuffix === "strict") return { status: "not-found" };
```

## Provider Composition

`composeModelProvider()` 把四处来源叠成一个 provider。源码注释明确写了层次顺序：`models.json` 的 modelOverrides 是用户可配的最顶层，应用在自定义模型 upsert、扩展模型替换、旧 OAuth 投影之后：

```ts
	const getAllModels = (): AnyModel[] => {
		let models = applyExtension(
			providerId,
			applyModelsJson(providerId, getAllProviderModels(base), config),
			currentExtension(),
		);
		if (extensionOAuthCredential && extension?.oauth?.modifyModels) {
			// The extension hook is chat-only; other model types pass through untouched.
			models = [
				...extension.oauth.modifyModels(
					models.filter((model) => isModelType(model, "chat")),
					extensionOAuthCredential,
				),
				...models.filter((model) => !isModelType(model, "chat")),
			];
		}
		return models.map((model) => {
			const override = config?.modelOverrides?.[model.id];
			return override && isModelType(model, "chat") ? applyModelOverride(model, override) : model;
		});
	};
	// Validate eagerly so registration/reload reports structural errors immediately.
	getAllModels();
```

三个反直觉点：

1. 扩展的 `oauth.modifyModels` 钩子**只作用于 chat 模型**，images 等其他模型类型原样穿过；`modelOverrides` 同样只改 chat。
2. 组合函数立刻调用一次 `getAllModels()` 做**结构性校验**，让注册/热重载阶段就能报错，而不是等到第一次请求模型时才炸。
3. 鉴权是组合的硬门槛：apiKey 与 OAuth 都没有就直接抛错，不存在「匿名 provider」。

流式实现的选择也体现了同样的分层优先级——扩展自定义 `streamSimple` 优先、其次是 base provider 支持的 api、最后才查全局 api 注册表；并且用 `lazyStream()` 把选择推迟到真正调用时：

```ts
	const streamWith = (
		model: Model<Api>,
		context: TranscriptContext,
		options: StreamOptions | undefined,
		simple: boolean,
	): AssistantMessageEventStream =>
		lazyStream(
			model,
			async () => {
				if (extension?.streamSimple && model.api === extension.api) {
					return extension.streamSimple(model, context, options as SimpleStreamOptions);
				}
				if (base && supportsBaseApi(model)) {
					return simple
						? base.streamSimple(model, context, options as SimpleStreamOptions)
						: base.stream(model, context, options);
				}
				const api = getApiProvider(model.api);
				if (!api) throw new Error(`No API provider registered for api: ${model.api}`);
```

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| `/model` 参数是简单的 `provider/id` 查表 | 还支持别名、provider 前缀拆分、模糊匹配与 thinking 后缀，失败时返回带 `target` 的建议信息 |
| thinking 后缀总能覆盖到解析出的模型上 | 内层解析带 warning 时后缀级别被丢弃；strict 模式下非法后缀直接失败 |
| `modelOverrides` 是最先应用的配置层 | 它在自定义模型 upsert、扩展替换、OAuth 投影之后才应用，是用户可配的最顶层 |
| 扩展 OAuth 钩子能改所有模型 | `modifyModels` 与 `modelOverrides` 都只作用于 chat 模型，其他类型穿过不变 |
| provider 可以没有鉴权先注册着 | apiKey 与 OAuth 都缺失时 `composeModelProvider()` 直接抛错 |
| 流式实现在组合时就被固定 | 用 `lazyStream()` 延迟到调用时按「扩展 → base → 全局注册表」顺序选择 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Configuration：设置优先级与持久化](/docs/CS/AI/LLM/Agent/Product/Pi/Configuration.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Stream Normalization：流式事件归一](/docs/CS/AI/LLM/Agent/Product/Pi/StreamNormalization.md)
- [Auth and Images：鉴权与图像分支](/docs/CS/AI/LLM/Agent/Product/Pi/AuthAndImages.md)

## References

- [模型解析（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/model-resolver.ts)
- [Provider 组合（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/provider-composer.ts)
- [模型注册表（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/src/core/model-registry.ts)
- [模型配置（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/docs/models-configuration.md)
