# Pi Auth and Images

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

订阅型 provider（Anthropic、OpenAI Codex/ChatGPT、GitHub Copilot、OpenRouter、Kimi Coding、Meta、xAI、Radius）的 OAuth 流程不在主入口静态导入。`lazy-oauth.ts` 用字面量动态 import 注册 loader，注释解释了为什么必须是字面量：**esbuild 的 splitting / Chord worker base 只能跟随字面量动态 import 拆 chunk；变量 specifier 会退化成从 pi-ai 自己的文件加载**：

```ts
export function registerLazyOAuthFlows(): void {
	registerBundledOAuthFlowLoaders({
		anthropic: async () => (await import("./auth/oauth/anthropic.ts")).anthropicOAuth,
		openaiCodex: async () => (await import("./auth/oauth/openai-codex.ts")).openaiCodexOAuth,
		openaiChatGPT: async () => (await import("./auth/oauth/openai-chatgpt.ts")).openaiChatGPTOAuth,
		githubCopilot: async () => (await import("./auth/oauth/github-copilot.ts")).githubCopilotOAuth,
		openrouter: async () => (await import("./auth/oauth/openrouter.ts")).openRouterOAuth,
		kimiCoding: async () => (await import("./auth/oauth/kimi-coding.ts")).kimiCodingOAuth,
```

浏览器构建明确**不得**导入这个模块——这些 flow 是 Node-only。这与 [MCP](/docs/CS/AI/LLM/Agent/Product/Pi/MCP.md) 里「PKCE 走 WebCrypto」形成对比：MCP 客户端刻意保持跨运行时，模型 OAuth 则用了 Node 特性换取打包体积。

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

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| token 刷新失败就退回环境变量里的 key | 已存凭据拥有 provider；刷新失败或无 handler 时不静默 env fallback |
| `CredentialStore` 是 pi-ai 提供的一个持久化实现 | 它只是契约；默认实现是内存 store，持久化由应用注入 |
| env key 模块可以随意加 `import "node:fs"` | 顶部 import 会破坏浏览器/Vite 构建，必须动态导入且仅在 Node/Bun 预取 |
| OAuth flow 全部打进主 bundle | 通过字面量动态 import 拆成按需 chunk；浏览器构建禁止导入该注册模块 |
| 图像生成复用 chat 的流式事件 | 独立 `ImageModel` / API 注册表，一次性返回，无 delta 生命周期 |
| 同一个 credential store 能被并发刷新 | `InMemoryCredentialStore` 按 provider 用 promise 链串行化写操作 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Providers：Provider 与模型目录](/docs/CS/AI/LLM/Agent/Product/Pi/Providers.md)
- [Stream Normalization：流式事件归一](/docs/CS/AI/LLM/Agent/Product/Pi/StreamNormalization.md)
- [Model Resolution：模型解析与 provider 组合](/docs/CS/AI/LLM/Agent/Product/Pi/ModelResolution.md)
- [MCP：MCP 客户端](/docs/CS/AI/LLM/Agent/Product/Pi/MCP.md)

## References

- [Provider 鉴权解析（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/ai/src/auth/resolve.ts)
- [凭据存储契约与内存实现（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/ai/src/auth/credential-store.ts)
- [环境变量 API key（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/ai/src/env-api-keys.ts)
- [惰性 OAuth flow（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/ai/src/lazy-oauth.ts)
- [图像 API 注册表（v1.5.2）](https://github.com/earendil-works/pi/blob/v1.5.2/packages/ai/src/images-api-registry.ts)
