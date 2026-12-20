# Pi Auth and Images

> 版本基线：本文按 **v1.10.0**（commit `23b38e60`，2026-12-11 发布）源码核验；结论以源码为准。v1.7 的图像生成选项、v1.9 的 Google AI Ultra 登录与 Radius 成员资格变化已织入下文。

## Introduction

`pi-ai` 的鉴权不是「从环境变量读一个 key」这么短。它有一套 provider 中立的凭据契约（`CredentialStore` / `AuthResult`）、一套优先级明确的解析函数（`resolveProviderAuth`），以及一个把 OAuth 流程代码切出去按需加载的打包策略。图像生成则完全另一条支路：独立模型类型、独立 API 注册表、不复用 chat 的流式事件。理解两者有助于看清 `pi-ai` 的边界——它只定义契约与注册机制，持久化与交互由上层应用注入。

## Provider Auth Resolution

`auth/resolve.ts` 里最要紧的是注释定下的优先级：**已存凭据拥有 provider 所有权，只有什么都没存时才看环境变量；刷新失败或没有对应 handler 时不会静默回退到 env**。这条规则避免了「用户明确登录了 A 账号，token 过期后悄悄用环境变量里的 B 账号」这类事故：

```ts
/**
 * Auth resolution shared by all operations in a `Models` collection.
 * A stored credential owns the provider: ambient/env is consulted only when
 * nothing is stored. No silent env fallback after a failed refresh or for a
 * credential type without a matching handler.
 */
export function resolveProviderAuth(
	provider: { id: string; auth: ProviderAuth },
	credentials: CredentialStore,
	authContext: AuthContext,
	overrides?: AuthResolutionOverrides,
): Promise<AuthResult | undefined> {
	const signal = operationSignal(overrides?.signal);
	return raceWithAbortSignal(
		resolveProviderAuthWithSignal(provider, credentials, authContext, overrides, signal),
		signal,
	);
}
```

入口本身用 `raceWithAbortSignal` 包一层，因为刷新 token 可能触发网络交互；调用方取消时不等它自然结束。`overrides.apiKey` 若存在且 provider 支持 apiKey，会短路掉存储读取——这是 CLI 临时传 key 的路径。默认的最小 OAuth 有效期是五分钟，低于它就先刷新。

## Credential Store Contract

默认实现是内存 store，注释直言「应用负责注入持久化 store」。它以 `Provider.id` 为键、一 provider 一凭据，并用 promise 链按 provider 串行化写操作：

```ts
/**
 * Default in-memory credential store. Apps inject persistent stores.
 * Keyed by `Provider.id`, one credential per provider; see `CredentialStore`.
 * Writes are serialized per provider through a promise chain.
 */
export class InMemoryCredentialStore implements CredentialStore {
	private credentials = new Map<string, Credential>();
	private chains = new Map<string, Promise<unknown>>();

	/** Serialize tasks per provider id without releasing the chain before active work settles. */
	private enqueue<T>(providerId: string, task: () => Promise<T>, options?: AuthOperationOptions): Promise<T> {
		const signal = operationSignal(options?.signal);
		const previous = this.chains.get(providerId) ?? Promise.resolve();
		const queued = (async () => {
			await previous.catch(() => {});
			signal.throwIfAborted();
			return task();
		})();
		const tail = queued.catch(() => {});
		this.chains.set(providerId, tail);
```

`enqueue()` 里 `tail = queued.catch(() => {})` 的用意是让链在任务失败后继续走，同时 `queued` 本身保留原始错误抛给调用方。写入串行化是为了避免两个并发刷新拿到同一个旧 refresh token 后互相作废——上一环写完，下一环才读到新值。

## Environment Keys without Top-level Node Imports

`env-api-keys.ts` 顶部有一句「NEVER convert to top-level imports」——为了不破坏浏览器 / Vite 构建，`node:fs`、`node:os`、`node:path` 全部走动态 import，且只在检测到 Node/Bun 时预取：

```ts
// NEVER convert to top-level imports - breaks browser/Vite builds
let _existsSync: typeof import("node:fs").existsSync | null = null;
let _homedir: typeof import("node:os").homedir | null = null;
let _join: typeof import("node:path").join | null = null;

type DynamicImport = (specifier: string) => Promise<unknown>;

const dynamicImport: DynamicImport = (specifier) => import(specifier);
const NODE_FS_SPECIFIER = "node:" + "fs";
const NODE_OS_SPECIFIER = "node:" + "os";
const NODE_PATH_SPECIFIER = "node:" + "path";

// Eagerly load in Node.js/Bun environment only
if (typeof process !== "undefined" && (process.versions?.node || process.versions?.bun)) {
```

检测 ADC 凭据文件时还有个小心机：异步 import 竞态导致 `_existsSync` 还没就绪时返回 false **但不缓存**，下次调用再试；只有确定在浏览器里才永久缓存 false。

## Lazy OAuth Flow Loading

订阅型 provider（Anthropic、OpenAI Codex/ChatGPT、GitHub Copilot、Google AI Ultra、OpenRouter、Kimi Coding、Meta、xAI、Radius）的 OAuth 流程不在主入口静态导入。`lazy-oauth.ts` 用字面量动态 import 注册 loader，注释解释了为什么必须是字面量：**esbuild 的 splitting / Chord worker base 只能跟随字面量动态 import 拆 chunk；变量 specifier 会退化成从 pi-ai 自己的文件加载**。v1.10.0 的 loader 表比 v1.5.2 多了两项：`googleAiUltra`（v1.9.0 新增，需要一个宿主自带 OAuth client 作参数）和 `radius` 的参数化注册（v1.9.1 起传成员资格/网关选项）：

```ts
export function registerLazyOAuthFlows(): void {
	registerBundledOAuthFlowLoaders({
		anthropic: async () => (await import("./auth/oauth/anthropic.ts")).anthropicOAuth,
		openaiCodex: async () => (await import("./auth/oauth/openai-codex.ts")).openaiCodexOAuth,
		openaiChatGPT: async () => (await import("./auth/oauth/openai-chatgpt.ts")).openaiChatGPTOAuth,
		githubCopilot: async () => (await import("./auth/oauth/github-copilot.ts")).githubCopilotOAuth,
		googleAiUltra: async (client) =>
			(await import("./auth/oauth/google-ai-ultra.ts")).createGoogleAiUltraOAuth(client),
		openrouter: async () => (await import("./auth/oauth/openrouter.ts")).openRouterOAuth,
		kimiCoding: async () => (await import("./auth/oauth/kimi-coding.ts")).kimiCodingOAuth,
		// ...
		radius: async (options) => (await import("./auth/oauth/radius.ts")).createRadiusOAuth(options),
	});
}
```

浏览器构建明确**不得**导入这个模块——这些 flow 是 Node-only。这与 [MCP](/docs/CS/AI/LLM/Agent/Product/Pi/MCP.md) 里「PKCE 走 WebCrypto」形成对比：MCP 客户端刻意保持跨运行时，模型 OAuth 则用了 Node 特性换取打包体积。

**Google AI Ultra 登录（v1.9.0）** 尤其特殊：它不是 Pi 打包好的通用 client，而是 Google 专门批给 Pi 的 `Desktop app` OAuth client（`PI_GOOGLE_AI_ULTRA_CLIENT` 在 `coding-agent/src/core/client-identity.ts`，client secret 按 RFC 8252 公开），因此 `google-ai-ultra` Provider 不进 `builtinProviders()`（见 [Providers](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)）；fork 必须注册自己的 client 才能用。`lazyOAuth` 的 loader 收到这个 client 参数后才惰性加载 Node-only 的 flow 代码。Radius 登录则从「固定网关」升级为按 memberships 选择网关/账户（`radiusProvider` 的 `gateway` 选项），loader 因此也改成接 `(options)` 参数。这两处是 v1.5.2 笔记里没有的分支。

## Images: A Separate API Registry

图像生成走独立的 `ImageModel<ImageApi>` 与 `AssistantImages`，不共享 chat 的事件流。`images-api-registry.ts` 用一张 `Map<api, provider>` 注册，包装函数会校验 `model.api` 与注册时声明的 api 一致：

```ts
const imagesApiProviderRegistry = new Map<string, RegisteredImagesApiProvider>();

function wrapGenerateImages<TOptions extends ImagesOptions>(
	api: ImageApi,
	generateImages: ImagesFunction<TOptions>,
): ImagesApiFunction {
	return (model, context, options) => {
		if (model.api !== api) {
			throw new Error(`Mismatched api: ${model.api} expected ${api}`);
		}
		return generateImages(model, context, options as TOptions);
	};
}
```

`sourceId` 记录了 provider 来源，用于内置注册与用户/扩展注册的覆盖判定。图像调用是一次性 `Promise<AssistantImages>`，没有 `start/delta/end` 生命周期——这是它与 chat 支路最根本的形态差异，也解释了为什么 provider 组合里的扩展钩子只对 chat 模型生效。

## Image Generation Options (v1.7.0)

v1.7.0 给图像支路补上了生成参数：`models.generateImages()` 可以在第三参传 `{ aspectRatio, size }`，这两个字段是**跨 Provider 中立**的，原样下发给具体图像 API（`packages/ai/src/types.ts`，v1.10.0 原文）：

```ts
export interface ImagesOptions extends ProviderRequestOptions<ImageModel<ImageApi>> {
	/** Desired aspect ratio, e.g. `"1:1"`, `"16:9"`, `"4:3"`, `"9:16"`. Sent to the provider unchanged; supported values depend on the model. */
	aspectRatio?: string;
	/** Desired resolution, e.g. `"1K"`, `"2K"`, `"4K"`. Sent to the provider unchanged; supported values depend on the model. */
	size?: string;
```

各图像 API 自己决定如何映射：`openrouter-images.ts` 把 `aspectRatio` 映射成 `aspect_ratio`、`size` 映射成 `resolution`；`openrouter-chat-images.ts` 则用 `image_size`；Pi 自己的 `pi-image.ts`（Radius 走这条）把两个字段连同 `sessionId`/`metadata` 原样写进 wire body：

```ts
	const wireOptions: PiImageRequest["options"] = {
		...(options?.aspectRatio !== undefined ? { aspectRatio: options.aspectRatio } : {}),
		...(options?.size !== undefined ? { size: options.size } : {}),
		...(options?.sessionId !== undefined ? { sessionId: options.sessionId } : {}),
		...(options?.metadata !== undefined ? { metadata: options.metadata } : {}),
	};
```

codemode 脚本里的 `models.generateImages()` 也支持这两个选项（v1.7.0 起）：`coding-agent/src/extensions/codemode/execute.ts` 对第三参做严格校验——只认 `aspectRatio` / `size`，未知键直接报错以防止把 `apiKey` 之类的请求字段误传进去：

```ts
type CodemodeImagesOptions = Pick<ImagesOptions, "aspectRatio" | "size">;

const IMAGES_OPTION_KEYS = new Set(["aspectRatio", "size"]);

/** Validate optional generation options from a script; unknown keys throw, so typos and request fields such as `apiKey` never pass silently. */
function checkImagesOptions(options: unknown): CodemodeImagesOptions | undefined {
	if (options === undefined || options === null) return undefined;
	const fail = (problem: string) =>
		new Error(
			`models.generateImages() ${problem}. Expected options: { aspectRatio?, size? }. See "Generate images" in ${CODEMODE_DOCS_PATH}.`,
		);
	if (typeof options !== "object" || Array.isArray(options)) {
		throw fail(`expects an options object as its third argument, got ${describeValue(options)}`);
	}
	const record = options as Record<string, unknown>;
	const unknownKey = Object.keys(record).find((key) => !IMAGES_OPTION_KEYS.has(key));
	if (unknownKey !== undefined) throw fail(`does not accept options.${unknownKey}`);
```

调用时把校验后的选项、`signal` 和 `sessionId` 一起交给 `models.generateImages()`，并统计脚本生成但未 `image()` 展示的图片块：

```ts
		"models.generateImages": (args, { signal }) => {
			const [, , rawOptions] = args as unknown[];
			return runModelCall(
				"models.generateImages",
				"image",
				args as unknown[],
				(context) => ({ context: checkImagesContext(context), options: checkImagesOptions(rawOptions) }),
				async (resolved, { context, options }) => {
					const result = await models.generateImages(resolved, context, {
						...options,
						signal,
						...(sessionId ? { sessionId } : {}),
					});
					addGeneratedImages(result.output.filter((block) => block.type === "image").length);
					return result;
```

**Why This Shape**：生成参数放在 `ImagesOptions` 而不是塞进 `ImagesContext`，是因为比例/分辨率是**这一次生成的意图**，与输入内容无关；用字符串而非枚举，是为了让新模型的新取值（`4K` 之类）无需改 SDK 就能透传。codemode 侧宁可严格报错也不静默丢弃未知键，是因为脚本里的一个拼写错误（写成 `imageSize`）原本会被忽略、生成出的图却不是想要的尺寸——在一次性、无 delta、无法中途纠正的图像调用里，这种错误只能在发起前拦住。Radius 的图像模型（`RADIUS_IMAGE_MODELS`）走 `pi-image` 支路，因而同样受益于这两个选项。

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| token 刷新失败就退回环境变量里的 key | 已存凭据拥有 provider；刷新失败或无 handler 时不静默 env fallback |
| `CredentialStore` 是 pi-ai 提供的一个持久化实现 | 它只是契约；默认实现是内存 store，持久化由应用注入 |
| env key 模块可以随意加 `import "node:fs"` | 顶部 import 会破坏浏览器/Vite 构建，必须动态导入且仅在 Node/Bun 预取 |
| OAuth flow 全部打进主 bundle | 通过字面量动态 import 拆成按需 chunk；浏览器构建禁止导入该注册模块 |
| 图像生成复用 chat 的流式事件 | 独立 `ImageModel` / API 注册表，一次性返回，无 delta 生命周期 |
| 同一个 credential store 能被并发刷新 | `InMemoryCredentialStore` 按 provider 用 promise 链串行化写操作 |
| 图像生成的比例/分辨率是 Provider 专属字段 | `aspectRatio` / `size` 是 v1.7.0 起 `ImagesOptions` 的中立字段，各 API 自行映射到 `aspect_ratio` / `image_size` / `resolution` 等 |
| codemode 脚本能传任意图像请求字段 | `checkImagesOptions()` 只认 `aspectRatio` / `size`，未知键直接报错 |
| Google AI Ultra 用 Pi 内置 OAuth client 自动登录 | 需宿主自带 Google `Desktop app` client 作参数，不进 `builtinProviders()`；fork 必须注册自己的 client |
| Radius 登录网关固定不变 | v1.9.1 起 `radiusProvider` 按 memberships/网关选项参数化，OAuth loader 改为接 `(options)` |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Stream Normalization：流式事件归一](/docs/CS/AI/LLM/Agent/Product/Pi/StreamNormalization.md)
- [Model Resolution：模型解析与 provider 组合](/docs/CS/AI/LLM/Agent/Product/Pi/ModelResolution.md)
- [MCP：MCP 客户端](/docs/CS/AI/LLM/Agent/Product/Pi/MCP.md)

## References

- [Provider 鉴权解析（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/auth/resolve.ts)
- [凭据存储契约与内存实现（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/auth/credential-store.ts)
- [环境变量 API key（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/env-api-keys.ts)
- [惰性 OAuth flow（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/lazy-oauth.ts)
- [Google AI Ultra 登录（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/auth/oauth/google-ai-ultra.ts)
- [图像 API 注册表（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/images-api-registry.ts)
- [图像生成选项 ImagesOptions（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/types.ts)
- [pi-image 图像支路（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/ai/src/api/pi-image.ts)
- [codemode 图像调用校验（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/extensions/codemode/execute.ts)
