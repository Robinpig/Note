# Pi Model Resolution

## Introduction

用户给出的是一个字符串（`/model gpt-6.1-sol:high`、别名、部分 provider 名），模型层要把它变成「哪个 provider + 哪个 model id + 什么 thinking 级别 + 哪套鉴权」。这件事被拆成两个互不知晓的模块：`model-resolver.ts` 负责**文本到模型引用**，`provider-composer.ts` 负责**provider 实例的组装**。理解它们的分工，就理解了为什么换模型不会动会话、也为什么自定义 provider 能在不改动核心的情况下注入。

> 版本基线：v1.10.0（2026-12-11 发布，commit `23b38e60`），本地 `E:/Projects/pi-1.10.0`；本页结论以该版本源码为准。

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

### Model Rank and Label (v1.9.0)

v1.9.0 给 `Model` 基类加了两个字段，用来在「同名模型来自多个来源」时决定顺序和显示（`packages/ai/src/types.ts`）：

```ts
	/**
	 * Place among similar matches in model lists and fuzzy model lookups. Lower sorts first; unset is 0.
	 * One scale across all providers: lookups compare it between models of different providers.
	 * Providers set it to demote secondary entries, such as llama.cpp's cached copy of a preset's model file.
	 */
	rank?: number;
	/** Short note that model lists show next to the model and search, such as "preset" or "hf cache". */
	label?: string;
```

`rank` 是跨 provider 的统一量尺：值越低越靠前，未设为 0。模糊匹配 `bestFuzzyMatch()` 先按最低 rank 过滤，再在同档里优先别名（非日期版本）并取字典序最大者，避免同名 id 被目录顺序或 llama.cpp 的 draft 副本抢占：

```ts
/** Prefer aliases (`claude-sonnet-4-5`) over dated versions (`claude-sonnet-4-5-20250929`), then the latest. */
function bestFuzzyMatch(matches: readonly Model<Api>[]): Model<Api> | undefined {
	// A provider's rank goes first: "qwen3.8" must not pick llama.cpp's draft model over the preset using it.
	const lowestRank = Math.min(...matches.map((model) => model.rank ?? 0));
	const ranked = matches.filter((model) => (model.rank ?? 0) === lowestRank);
	const aliases = ranked.filter((model) => isAlias(model.id));
	return [...(aliases.length > 0 ? aliases : ranked)].sort((a, b) => b.id.localeCompare(a.id))[0];
}
```

模型搜索也按 rank 加权惩罚（`getModelSearchPenalty()` 返回 `rank * 5`），让更高质量的同名匹配先出现；`/model` 选择器则把 `label` 渲染成灰色后缀。llama.cpp 用这两个字段区分 preset / models-dir / HF cache / 缓存副本 / draft（见 [Interaction](/docs/CS/AI/LLM/Agent/Product/Pi/Interaction.md)），rank 依次 0/0/1/2/3。

**Why This Shape**：模糊搜索本来只看文本相似度，但「同名模型多个来源」时相似度打平，结果就由目录顺序决定——那会让 draft 或缓存副本盖过用户真正想用的 preset。把来源优先级编码进模型目录的 `rank`（而非在 UI 里特判 provider），让解析、搜索和列表三处共享同一套排序，且跨 provider 可比；`label` 只负责呈现，不参与选择，避免显示文案影响解析结果。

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

### Thinking Levels from the Chat Template (v1.10.0)

v1.10.0 起，llama.cpp 模型的可用思考级别不再靠静态能力声明，而是解析服务端 `/props` 里的 chat template（`extensions/llama/provider.ts` 的 `thinkingFromProps()`）。模板若渲染出多个 effort 级别，就用 `chat_template_kwargs` 映射每个级别；只有 `enable_thinking` 的模板给开/关两级；老服务器没报 effort 时回退到搜索模板文本：

```ts
function thinkingFromProps(props: LlamaServerProps): LlamaThinking {
	const levels = props.chat_template_caps?.reasoning_effort_levels ?? [];
	if (EFFORT_LEVELS.some((level) => levels.includes(level))) {
		// `off: null` would hide off, so a template without a "none" level leaves off unmapped.
		const thinkingLevelMap: ThinkingLevelMap = levels.includes("none") ? { off: "none" } : {};
		for (const level of EFFORT_LEVELS) thinkingLevelMap[level] = levels.includes(level) ? level : null;
		return {
			reasoning: true,
			thinkingLevelMap,
			compat: { supportsReasoningEffort: false, thinkingFormat: "chat-template", chatTemplateKwargs: EFFORT_KWARGS },
		};
	}
	if (props.chat_template?.includes("enable_thinking")) {
		return {
			reasoning: true,
			thinkingLevelMap: { off: "off", minimal: null, low: null, medium: "medium", high: null, xhigh: null },
			compat: { supportsReasoningEffort: false, thinkingFormat: "qwen-chat-template" },
		};
	}
	return NO_THINKING;
}
```

关键点：`EFFORT_KWARGS` 用 `enable_thinking: {$var: "thinking.enabled"}` + `reasoning_effort: {$var: "thinking.effort"}`——`enable_thinking` 显式打开思考，因此即使服务端/preset 把 `reasoning` 设为 off，级别仍能生效；而 llama.cpp 顶层的 `reasoning_effort` 只能关、不能开。级别映射里不支持的档位记为 `null`（`thinkingLevelMap` 的「不支持」语义），`off` 只有模板自己渲染出 `"none"` 档才映射。目录里的旧条目走 `storedThinking()` 直接读已存的 thinking 字段，不重新探测。

**Why This Shape**：本地模型的思考能力写在 chat template 里，服务端的能力声明常缺失或过时；把 template 当权威来源，能让 `/thinking` 提供的档位与实际可发送的参数一致。用 `thinkingLevelMap` 承接探测结果，复用了 provider-composer 已有的「Pi 级别 → provider 值」映射机制，无需为 llama.cpp 另造一套思考级别系统。

## The Runtime: Strings to Requests

前面的解析与组合都是纯函数，真正被 agent 长期持有的是 `ModelRuntime`（`core/model-runtime.ts`，1,087 行）。它一个类同时扮演两个角色：**实现 `Models` 接口**（目录、鉴权、流式、图像、分类、deferred）与**做 agent 的唯一模型闸门**（`stream` / `completeSimple` / `generateImages` / `classify` 全走它）。所以「换模型不动机器」不是约定，而是结构：agent 手里只有一个 runtime 引用。

### Five Sources, One Provider Set

provider 的实例不是从一张表读出来的，是**每次重建时按五处来源叠出来的**（`providerIds()` 取并集、`composeProvider()` 逐个合成）：

| 来源 | 字段 | 说明 |
| :--- | :--- | :--- |
| pi-ai 内置目录 | `defaultBuiltins` | `builtinProviders()` + 单独的 `google-ai-ultra`（需应用自带 client） |
| 半径网关重写 | `builtins` | `models.json` 里 `oauth: "radius"` 且带 `baseUrl` 的 provider 会被替换成 `radiusProvider()`，网关地址去掉 `/v1` 尾巴 |
| 原生注册 | `nativeExtensionProviders` | 扩展直接给出完整 `Provider` 对象 |
| 配置文件覆盖 | `config` | `models.json` 的 provider 覆盖，交给 `composeModelProvider()` |
| 扩展配置 | `extensionProviders` | 扩展只给 `ProviderConfigInput`，同样走合成 |

`composeProvider()` 里有一条容易被忽略的短路：**没有任何覆盖时原样返回内置对象**（注释："use the builtin untouched so its auth/login/stream behavior is exact"）。合成过程抛错不炸启动，错误记进 `compositionErrors` 并退回归属 base——provider 列表照旧可用，坏配置只让那一家退回内置实现。

虚拟模型（`pi-virtual` 路由）是第六个来源但形态不同：它挂在 provider 名下，由 `recomposeProvider()` 用 `withVirtualModels()` 把真实模型与虚拟条目拼成一个 provider。`getPhysicalModel()` 会剔掉虚拟条目——凡是「要发真实请求」的地方都只认 physical。

### Snapshot, Generations and Availability

`ModelRuntime` 对外读的是一份 **snapshot**（`all` / `available` / `configuredProviders` / `storedProviders` / `auth`）。同步读走它（`getAvailableSnapshot()`），异步读走 `getAvailable()`。

刷新用**代数（generation）**解决乱序：每次整轮刷新 `++availabilityRefreshSeq`，同时把每个 provider 的单家序号也推进一格；刷新返回时若 `seq !== availabilityRefreshSeq` 就直接丢弃——一次较早开始、较晚返回的整轮刷新不会覆盖新结果。单家刷新（`refreshProviderAvailability`）先 `++availabilityRefreshSeq` 作废在飞的整轮，再比 `providerAvailabilitySeq`，只把自己那一家合进 snapshot（保留其它 provider 的可用模型）。

错误只有一格：`availabilityError` 由最新一轮写入，`getError()` 读它。所以 "为什么模型列表空着" 的排查顺序是 `getError()` → `getProviderAuthStatus()` → `compositionErrors`，而不是翻日志。

`getProviderAuthStatus()` 还编码了一个真实 bug 的修复（注释引 #12164）：**存储里存在凭证不等于已配置**——`!command` 形式的 key 解析失败时 `configured` 为 false 但 `source` 仍是 `"stored"`，这样 UI 能区分「没有凭证」和「凭证坏了」。

### Credentials: One Lane per Provider

凭证写操作按 provider **串行**（`enqueueCredentialOperation`）：前一个操作的 `tail` 作为下一个的前驱，abort 只在真正开跑前生效。写完必须同步一次本地状态（重合成 provider → 单家目录刷新 → 重算 snapshot → 单家可用性刷新）；同步失败抛 `CredentialSynchronizationError`，消息是 "Credential X committed for Y, but local synchronization failed"——**远端已提交、本地未同步**是一个必须被显式表达的中间态，不能变成「登录失败」。

`settleCredentialWrites()` 是退出前的收尾：后台目录刷新可能正在轮换 OAuth token，不等它就可能丢掉刚换到的 refresh token。

### prepareRequest: Where a Call Actually Gets Its Identity

所有模型调用最终汇到 `prepareRequest()`，它做四件事，顺序不可换：

1. **查 provider**：不在目录里就 `ModelsError("provider")`。
2. **解鉴权**：`getAuth(model, {apiKey, env, signal})`，没结果就是 `ModelsError("auth")`——这是「未配置 provider」的唯一出口。
3. **改模型而不改目录**：`resolution.auth.baseUrl` 存在时**复制一份 model 带上 baseUrl**，原对象不动。所以同一模型能因凭证不同打到不同端点。
4. **合请求头**：`getOpenCodeSessionHeaders()` → `resolution.auth.headers` → 调用方 `headers` → `transformHeaders`，四层右覆盖；`env` 同理合并。

`stream()` 把这些包进 `lazyStream()`：**鉴权与请求头的解析推迟到流真正被消费时**，构造流不产生任何 I/O，也不锁死 provider 实例——这正好配合 reload 与凭证轮换。

### Switching Models Does Not Migrate Anything

这是最常见的误解。`setModel()` 的全部动作是：`checkAuth()` 校验 → `agent.state.model = model` → **追加一条 `model_change` entry** → 按 `per-model 覆盖 > 全局默认 > 当前级别 > DEFAULT` 选 thinking → `setThinkingLevel()`（内部再 `clampThinkingLevel()` 到新模型支持的档）→ 发 `model_select` 事件。`persist: true` 才顺带写全局默认模型。

所以：

- **历史不迁移**。每条 assistant 消息自带 `provider` / `model`，旧轮次仍归旧模型，`/model` 之后再压缩也不会把旧消息算成新模型的。
- **没有自动跨 provider 回退**。虚拟模型路由失败会抛，物理模型无凭证会抛；「换一家重试」是外层 `_handlePostAgentRun` 的重试策略决定的（见 [AgentLoop](/docs/CS/AI/LLM/Agent/Product/Pi/AgentLoop.md)），不是模型层的兜底。
- **树导航会补记选择**。`_recordModelSelection()` 只在「分支隐含的模型与当前不同、且其中至少一个是虚拟模型」时补一条 `model_change`（原因写在注释里：响应只会记物理模型，拿物理选择去比会在每次 prompt 时重复记录）。

<div style="text-align: center;">

![](./img/pi-model-runtime.svg)

</div>

<p style="text-align: center;">图 1. ModelRuntime 的两副面孔：左边把五处来源叠成一份 provider 目录并维护 snapshot，右边是所有模型调用的唯一闸门。</p>

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| `/model` 参数是简单的 `provider/id` 查表 | 还支持别名、provider 前缀拆分、模糊匹配与 thinking 后缀，失败时返回带 `target` 的建议信息 |
| thinking 后缀总能覆盖到解析出的模型上 | 内层解析带 warning 时后缀级别被丢弃；strict 模式下非法后缀直接失败 |
| `modelOverrides` 是最先应用的配置层 | 它在自定义模型 upsert、扩展替换、OAuth 投影之后才应用，是用户可配的最顶层 |
| 扩展 OAuth 钩子能改所有模型 | `modifyModels` 与 `modelOverrides` 都只作用于 chat 模型，其他类型穿过不变 |
| provider 可以没有鉴权先注册着 | apiKey 与 OAuth 都缺失时 `composeModelProvider()` 直接抛错 |
| 流式实现在组合时就被固定 | 用 `lazyStream()` 延迟到调用时按「扩展 → base → 全局注册表」顺序选择 |
| 同名模型的匹配顺序由目录顺序决定 | v1.9.0 起按 `rank` 排序、别名优先；搜索用 `getModelSearchPenalty()` 加权 |
| llama.cpp 思考级别来自静态能力声明 | v1.10.0 从 chat template 探测 effort 级别并生成 `thinkingLevelMap` |
| 换模型会把会话历史迁到新模型上 | 只追加一条 `model_change` entry；每条 assistant 消息自带 provider/model，历史归属不变 |
| 模型调用失败会自动换一家重试 | 模型层没有跨 provider 回退：无凭证就 `ModelsError("auth")`，虚拟路由失败直接抛 |
| 凭证写入成功即表示可用 | 写入后还要重合成 + 单家刷新；同步失败抛 `CredentialSynchronizationError`（远端已提交、本地未同步） |
| 存在凭证就等于已配置 | `!command` 解析失败时 `configured=false` 但 `source="stored"`，两者要分开显示 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Configuration：设置优先级与持久化](/docs/CS/AI/LLM/Agent/Product/Pi/Configuration.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Stream Normalization：流式事件归一](/docs/CS/AI/LLM/Agent/Product/Pi/StreamNormalization.md)
- [Auth and Images：鉴权与图像分支](/docs/CS/AI/LLM/Agent/Product/Pi/AuthAndImages.md)

## References

- [模型解析（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/model-resolver.ts)
- [模型运行时（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/model-runtime.ts) — 目录、snapshot、凭证串行化、`prepareRequest`
- [会话模型切换（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/agent-session.ts) — `setModel` / `_recordModelSelection`
- [Provider 组合（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/provider-composer.ts)
- [模型注册表（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/model-registry.ts)
- [模型配置（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/models-configuration.md)
- [llama.cpp provider（思考级别探测，v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/extensions/llama/provider.ts)
