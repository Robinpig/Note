## Introduction

> 版本基线：v0.7.7（本地源码 `E:/Projects/cc-haha-0.7.7`），v0.9.6 差异见文末 Version Delta。

cc-haha 的核心卖点之一是 **BYO 模型（Bring Your Own Model）**：不锁定任何厂商。模型清单与供应商由**服务端配置驱动**，不是硬编码在客户端——客户端 `modelsApi` 只负责向本地服务端要列表、当前项、目录与 effort 等级，真正决定「这一轮用谁的模型」的是服务端的 provider 配置和它注入给 CLI 子进程的环境变量。

这条链与 [OpenCode](/docs/CS/AI/LLM/Agent/Product/OpenCode/OpenCode.md) / [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md) 的「模型无关」路线一致，区别只在 cc-haha 另建了一层**预设目录**（20 条内置预设）与四种账号登录，把「填一堆环境变量」简化成选一个下拉项。

## The API Surface

客户端能做的事很窄，`modelsApi` 的六个方法就是全部：

```ts
export const modelsApi = {
  list() {
    return api.get<ModelsResponse>('/api/models')
  },

  /** Models one built-in OAuth provider's account offers, whether or not it is the active provider. */
  catalog(providerId: string, options?: { forceRefresh?: boolean }) {
    const refresh = options?.forceRefresh ? '&refresh=true' : ''
    return api.get<ModelCatalogResponse>(`/api/models/catalog?provider=${encodeURIComponent(providerId)}${refresh}`)
  },

  getCurrent() {
    return api.get<CurrentModelResponse>('/api/models/current')
  },

  setCurrent(modelId: string) {
    return api.put<{ ok: true; model: string }>('/api/models/current', { modelId })
  },

  getEffort() {
    return api.get<EffortResponse>('/api/effort')
  },

  setEffort(level: EffortLevel) {
    return api.put<{ ok: true; level: EffortLevel }>('/api/effort', { level })
  },
}
```

服务端侧一个入口分三路，`/api/models` 与 `/api/effort` 共用一个 handler：

```typescript
    const resource = segments[1] // 'models' | 'effort'
    const sub = segments[2] // 'current' | undefined

    // ── /api/effort ───────────────────────────────────────────────────
    if (resource === 'effort') {
      return await handleEffort(req)
    }

    // ── /api/models/* ─────────────────────────────────────────────────
    switch (sub) {
      case undefined:
        // GET /api/models — 优先从激活的 Provider 读取模型列表
        if (req.method !== 'GET') throw methodNotAllowed(req.method)
        return await handleModelsList()

      case 'current':
        return await handleCurrentModel(req)

      case 'catalog':
```

`catalog` 这一路只对**账号型供应商**有意义（Claude / ChatGPT / Grok / DeepSeek 的登录态能列出账号里真实可用的模型）；普通预设供应商的模型清单来自预设的 `defaultModels`。

## The Preset Catalog

供应商不是散落的常量，而是一份 JSON 配置：`src/server/config/providerPresets.json`。v0.7.7 共 20 条，按用途分四类：

| 类别 | 预设 id | 说明 |
| :--- | :--- | :--- |
| 官方账号 | `official` | Claude Official，`needsApiKey: false`，走 OAuth 登录态 |
| 国内厂商 | `deepseek`、`zhipuglm`、`kimi`、`minimax` | 直连厂商的 Anthropic 兼容端点 |
| 中转 / 聚合 | `jiekouai`、`shengsuanyun`、`xuanshuapi`、`fennoai`、`qiniuai`、`aruhub`、`modelflare`、`atlascloud`、`apismart`、`opencode-go`、`openrouter`、`magpie` | 第三方中转或聚合网关，多为 OpenAI / Anthropic 兼容 |
| 本地与自定义 | `lmstudio`、`ollama`、`custom` | 本机端点零费用；`custom` 填任意兼容地址 |

一条预设长这样（`deepseek`，原文摘录）：

```json
{
  "id": "deepseek",
  "name": "DeepSeek",
  "baseUrl": "https://api.deepseek.com/anthropic",
  "apiFormat": "anthropic",
  "defaultModels": {
    "main": "deepseek-flash[1m]",
    "fable": "deepseek-flash[1m]",
    "haiku": "deepseek-flash[1m]",
    "sonnet": "deepseek-flash[1m]",
    "opus": "deepseek-flash[1m]"
  },
  "needsApiKey": true,
  "websiteUrl": "https://platform.deepseek.com",
  "apiKeyUrl": "https://platform.deepseek.com/api_keys",
  "authStrategy": "auth_token",
  "defaultEnv": {},
  "modelContextWindows": {
    "deepseek-flash[1m]": 1000000,
    "deepseek-v4-pro[1m]": 1000000,
    "deepseek-chat": 1000000
  }
}
```

几个字段值得单独说：

- **`defaultModels` 是角色映射，不是模型清单**：`main` / `fable` / `haiku` / `sonnet` / `opus` 对应引擎内部的五个角色位，同一个模型可以填满五个位（DeepSeek 就是这样），也可以像官方预设那样按角色分派不同型号。
- **`modelContextWindows`** 是这套设计的隐形关键：引擎据此算压缩阈值，模型名后缀 `[1m]` 只是给人看的。
- **`apiFormat`** 决定走哪种报文形态，v0.7.7 已支持四种：`anthropic`、`openai_chat`、`openai_responses`、`gemini`。
- **`authStrategy`** 与 `defaultEnv` 决定凭证怎么落到环境变量里（`auth_token` 走 `ANTHROPIC_AUTH_TOKEN`，API key 型走 `ANTHROPIC_API_KEY`）。

## From Preset To Process

预设本身不参与请求——它要变成**环境变量**才会生效。这条转换链是 Models 这一层真正的中枢：

<div style="text-align: center;">

![](./img/cchaha-model-path.svg)

</div>

<p style="text-align: center;">图 1. 模型配置的四站：预设 JSON → 保存的 provider → 托管环境变量 → CLI 子进程。</p>

第一站到第二站由用户操作触发：在 Settings 里选预设、填 API Key，落成一条保存的 provider。第二站到第三站是 `providerService.getProviderRuntimeEnv(providerId)`，它把 `baseUrl` / 凭证 / 角色映射 / 上下文窗口翻成一批受管环境变量；`conversationService` 在 spawn CLI 子进程时把这批变量并进 `env`：

```typescript
      env = await this.providerService.getProviderRuntimeEnv(session.providerId)
```

受管变量的白名单在 `providerRuntimeEnv.ts` 里写死，凡不在名单里的变量不会被 provider 覆盖——这是「切供应商不吃掉用户自定义环境」的边界：

```typescript
export const MANAGED_PROVIDER_ENV_KEYS = [
  'ANTHROPIC_BASE_URL',
  'ANTHROPIC_API_KEY',
  'ANTHROPIC_AUTH_TOKEN',
  'ENABLE_TOOL_SEARCH',
  'CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS',
  'ANTHROPIC_MODEL',
  'ANTHROPIC_DEFAULT_FABLE_MODEL',
  // ...
  'ANTHROPIC_DEFAULT_HAIKU_MODEL',
  'ANTHROPIC_DEFAULT_SONNET_MODEL',
  'ANTHROPIC_DEFAULT_OPUS_MODEL',
  'CLAUDE_CODE_AUTO_COMPACT_WINDOW',
  // ...
]
```

第四站是引擎：CLI 子进程只认 `ANTHROPIC_BASE_URL` 这类标准变量，**它并不知道「预设」这个概念**。所以「换供应商」在运行时等价于「换一个 URL + 一套凭证 + 一套模型名映射」，不需要重启本地 server，只影响新 spawn 的会话进程；已跑着的会话沿用启动时的 env。

## Account Login

四条账号登录链路各自一个 API 文件，对应四种「不填 API Key 也能用」的情形：

| 账号 | 文件 | 用途 |
| :--- | :--- | :--- |
| Claude | `api/haha-oauth.ts` | 官方订阅登录，`official` 预设 |
| ChatGPT | `api/haha-openai-oauth.ts` | OpenAI 官方账号，配合 `openai_responses` |
| Grok | `api/haha-grok-oauth.ts` | Grok 官方账号 |
| DeepSeek | `api/haha-deepseek-oauth.ts` | DeepSeek 账号型供应商，走保存 provider 路径而非 catalog 逻辑 |

登录态的价值不只是「省一个 Key」：只有账号型供应商能通过 `/api/models/catalog` 拉到**账号真实可用**的模型清单与上下文窗口，普通预设只能读配置文件里写死的那份。

## Effort Levels

模型层还暴露一个与 Anthropic「思考预算」对应的概念：**effort 等级**，通过 `/api/effort` 读可用列表与当前值。五档在 `src/utils/effort.ts` 里定死：

```typescript
export const EFFORT_LEVELS = [
  'low',
  'medium',
  'high',
  'xhigh',
  'max',
] as const satisfies readonly EffortLevel[]
```

注意 `xhigh` 是 cc-haha 在运行时档位之上加的一档（`type EffortLevel = RuntimeEffortLevel | 'xhigh'`），并不是所有模型都支持——`available` 由服务端按当前模型算，客户端只照着渲染。

## Image Generation

聊天内可直接生成 / 编辑图像：登录 ChatGPT 或 Grok 即用，或接入任意 OpenAI 兼容 Images API。图像生成的供应商与文本模型**分开配置**，同样经受管环境变量下发（`IMAGE_GENERATION_*` 那一组键），所以「用 Claude 写代码、用别的模型画图」是支持的组合。

## Local Models

本地模型经 LM Studio / Ollama 暴露的端点接入；需本机已启动对应服务并配置端口。这带来**零 API 费用 + 数据不出本机**的双重收益，与 cc-haha 的 local-first 定位一致。两条预设的差别只在默认端口与 `/v1` 路径形态，接错端口是这里最常见的故障。

## Version Delta (v0.7.7 → v0.9.6)

按枢纽页 [Version Drift](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md) 的口径，这一层在 v0.9 系列有三处变化，本页只做增量标注、不重写正文：

| 变化 | v0.7.7 | v0.9.6 | 说明 |
| :--- | :--- | :--- | :--- |
| 预设数量 | 20 条 | 22 条，新增 `modelgo`、`codeduo`（Code Duo） | 结构不变，仍是 JSON 驱动 |
| 上游转译层 | 只有 Gemini（`anthropicToGemini` / `geminiStreamToAnthropic`） | 追加 Bedrock Converse 与 Vertex / Azure 端点适配 | 预设的 `apiFormat` 没变，变的是「协议→Anthropic」的翻译面变宽了 |
| 上下文窗口 | 预设里写死 `modelContextWindows` | Grok 官方模型改为按模型覆盖，登录态下可手改上限 | 窗口来源从「配置唯一」变成「配置 + 账号目录 + 手动覆盖」 |
| 快速模式 | — | `/fast [on\|off]` 与设置项，切到不支持的模型会降级提醒 | 属模型选择面的新交互，不影响预设机制 |

一句话概括：**模型层的骨架（预设 → 托管 env → 子进程）在两版之间没有动，动的是预设条目、协议翻译面与窗口来源。**

## Not Verified

- `getProviderRuntimeEnv` 的完整键表只核到 `MANAGED_PROVIDER_ENV_KEYS` 白名单与几个调用点，逐键的取值规则（尤其 `*_SUPPORTED_CAPABILITIES` 的编码）未逐条确认。
- effort 的运行时值域没法核：`src/entrypoints/sdk/runtimeTypes.ts` 在快照里是个 71 字节的空 stub（「Local recovery stub」），所以「`xhigh` 是追加档」只能由 `EffortLevel = RuntimeEffortLevel | 'xhigh'` 这个联合类型推断，未对运行时真值域验证。
- 20 条预设只逐条读了 `id` / `name` / `apiFormat` / `baseUrl` 形态，`defaultEnv` 里各中转商的特殊变量未逐个核对。
- 「`catalog` 只对账号型供应商有意义」是按 `resolveActiveProvider` 与 DeepSeek 账号分支归纳的，未对四个 OAuth provider 全部走一遍。
- 图像生成的供应商与文本模型可分离，依据是环境变量分组（`IMAGE_GENERATION_*`），未做端到端实测。

## Links

- [CcHaha 主枢纽](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)
- [Permission](/docs/CS/AI/LLM/Agent/Product/CcHaha/Permission.md)
- [Comparison](/docs/CS/AI/LLM/Agent/Product/CcHaha/Comparison.md)

## References

- [cc-haha 文档：Connect a model](https://cchaha.ai/en/start/models)
- [desktop/src/api/models.ts](https://github.com/NanmiCoder/cc-haha/blob/v0.7.7/desktop/src/api/models.ts)
- [src/server/api/models.ts](https://github.com/NanmiCoder/cc-haha/blob/v0.7.7/src/server/api/models.ts)
- [src/server/config/providerPresets.json](https://github.com/NanmiCoder/cc-haha/blob/v0.7.7/src/server/config/providerPresets.json)
- [src/server/services/providerRuntimeEnv.ts](https://github.com/NanmiCoder/cc-haha/blob/v0.7.7/src/server/services/providerRuntimeEnv.ts)
- [src/utils/effort.ts](https://github.com/NanmiCoder/cc-haha/blob/v0.7.7/src/utils/effort.ts)
