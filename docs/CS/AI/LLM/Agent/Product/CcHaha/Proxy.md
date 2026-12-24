## Introduction

> 版本基线：v0.9.6（本地源码 `E:/Projects/cc-haha-0.9.6`），与 v0.7.7 的差异见 Version Delta。

cc-haha 内部只讲**一种**线协议：Anthropic Messages。CLI 子进程（Claude Code 内核）只会读 `ANTHROPIC_BASE_URL`，只会发 `/v1/messages` 形状的请求、只会解 `message_start` / `content_block_delta` 这类事件。而 20 条预设里绝大多数上游说的是别的语言——OpenAI Chat Completions、OpenAI Responses、Gemini `generateContent`、Bedrock Converse、Azure OpenAI。

**Proxy 就是那句翻译**：一个跑在 `127.0.0.1` 上的协议翻译反向代理，收 Anthropic 请求、说上游的语言、再把回答翻回 Anthropic。代码在 `src/server/proxy/`，`handler.ts` 头注释直接标明派生自 [cc-switch](https://github.com/farion1231/cc-switch)（MIT，原作者 Jason Young）。

与 [Models](/docs/CS/AI/LLM/Agent/Product/CcHaha/Models.md) 的分工：Models 管「选谁」（预设目录 + 托管环境变量），Proxy 管「怎么把话说成对方听得懂的」。看 Models 知道为什么 `ANTHROPIC_BASE_URL` 指向本地；看这一页知道本地那端做了什么。

## Where It Sits

<div style="text-align: center;">

![](./img/cchaha-proxy-pipeline.svg)

</div>

<p style="text-align: center;">图 1. 翻译流水线：CLI 只会说 Anthropic，代理负责四站转换；右侧是三条旁路，底部是凭证边界。</p>

链路的起点在 `providerRuntimeEnv.ts`：只要这个供应商需要代理（判据见下一节），就把它拼成一条本地地址，并把 CLI 手里的 Key 换成一个字面量：

```typescript
  const needsProxy = providerNeedsProxy(apiFormat, provider.supportsNestedToolResultMedia)
  const proxyPath = options?.proxyPath ?? '/proxy'
  const serverPort = options?.serverPort ?? 3456
  const baseUrl = needsProxy
    ? `http://127.0.0.1:${serverPort}${proxyPath}`
```

```typescript
  if (needsProxy) {
    return { ANTHROPIC_API_KEY: 'proxy-managed' }
  }
```

`proxy-managed` 是这套设计里最关键的一个细节：**真正的凭证留在服务端**，CLI 子进程手里只有一个占位符。子进程崩了、被读了环境变量，也拿不到上游 Key。

## Which Providers Need It

```typescript
export function providerNeedsProxy(
  apiFormat: ApiFormat,
  supportsNestedToolResultMedia?: boolean,
): boolean {
  return apiFormat !== 'anthropic' || supportsNestedToolResultMedia === false
}
```

两种情形：**格式不是 anthropic**（要翻译），或**格式是 anthropic 但供应商明确声明不支持嵌套的 tool-result 媒体**（要先把图片/文档从 `tool_result` 里提出来，否则会被上游静默丢掉——`transform/anthropicMediaHoist.ts`，255 行）。后一种不是翻译而是**改造**，也只在代理里做得到。

反过来，纯 anthropic 且支持嵌套媒体的供应商不经过代理，直连上游；如果它被硬指到代理路径，代理会明确拒绝：

```typescript
          message: providerId
            ? `Provider "${providerId}" uses anthropic format — proxy not needed`
            : 'Active provider uses anthropic format — proxy not needed',
```

## The Route

整个代理只认两个 POST 路径，别的一律 404：

```typescript
  const providerMatch = url.pathname.match(/^\/proxy\/providers\/([^/]+)\/v1\/messages$/)
  const providerId = providerMatch ? decodeURIComponent(providerMatch[1]!) : undefined
  const isActiveProxyPath = url.pathname === '/proxy/v1/messages'

  // Only handle POST /proxy/v1/messages or POST /proxy/providers/:providerId/v1/messages
  if (req.method !== 'POST' || (!isActiveProxyPath && !providerMatch)) {
```

- `/proxy/v1/messages` 走**当前激活**的供应商，CLI 用的就是这条。
- `/proxy/providers/:providerId/v1/messages` 指定某一条保存的供应商，给「临时试另一个供应商」和多会话各自绑定用。

响应体是 Anthropic 的错误形状（`type: 'error'` + `error.type`），不是 cc-haha 自己的 `{ error, message }`——因为对面是 Claude Code 内核，它只认前者。

## Choosing A Wire Format

拿到 provider 配置后，格式不是简单读一个字段，而是三层叠加：

1. **供应商级** `config.apiFormat`。
2. **模型级覆写** `resolveModelApiRule(config.modelApiFormats, body.model)`——有些网关把线格式绑在 URL 路径上，同一条供应商记录要服务 `/chat/completions`、`/messages`、`/responses` 三种路径，模型发错路径会被硬拒。`src/shared/modelApiFormats.ts` 的头注释把动机写得很清楚：

```typescript
 * OpenCode Go (`https://opencode.ai/zen/go/v1`) is the motivating case: a single
 * provider record serves `/chat/completions`, `/messages` and `/responses`, and
 * the gateway hard-rejects a model sent to the wrong one. A provider record only
 * carries one `apiFormat`, so presets declare ordered prefix rules here and the
 * proxy resolves the effective format from the model in the request body.
```

规则只列**例外**（必须走非默认端点的模型族），未命中就回落供应商自己的格式——「猜一个能力为正」比「老实走默认」更危险，注释原话是 `Guessing a positive capability for an unknown model would be worse than the safe default`。
3. **模型级换基址** `resolveModelApiBaseUrl(baseUrl, rule)`：规则可带 `baseUrl`，按 URL 引用解析（相对路径跟着用户填的 host 走）。

三层定完，分派就是一张平表（v0.9.6 的 `handleProxyRequest`）：

| `apiFormat` | 处理函数 | 上游形态 |
| :--- | :--- | :--- |
| `anthropic` | `handleAnthropicCompatible` | Messages 直通（必要时先做媒体提升） |
| `openai_chat` / `azure_openai` | `handleOpenaiChat` | `/v1/chat/completions` |
| `openai_responses` | `handleOpenaiResponses` | `/v1/responses` |
| `gemini` | `handleGemini`（`isVertex: false`） | `:generateContent` |
| `google_vertex` | `handleVertexAnthropic` 或 `handleGemini`（`isVertex: true`） | Vertex 的 Anthropic rawPredict 或 Gemini |
| `bedrock_converse` | `handleBedrockConverse` | Bedrock `Converse` / `ConverseStream` |

`google_vertex` 要再分一次岔：同一个 Vertex 端点既可能提供 Anthropic 的 rawPredict，也可能只提供 Gemini，由 `isVertexAnthropicTarget(upstreamBaseUrl, body.model)` 判。

## The Transform Layer

方向分两半，各自一套文件，都在 `src/server/proxy/` 下（行数为 v0.9.6，非测试）：

**请求方向 `transform/`**

| 文件 | 行数 | 作用 |
| :--- | :--- | :--- |
| `anthropicToOpenaiChat.ts` | 656 | Messages → Chat Completions：system、多段 content、tool_use/tool_result 都压成 message 数组 |
| `anthropicToOpenaiResponses.ts` | 362 | Messages → Responses：input items 形态，工具调用换成 `function_call` |
| `anthropicToGemini.ts` | 482 | Messages → `contents`：role 只有 user/model 两种，tool 变成 `functionCall` |
| `anthropicToBedrockConverse.ts` | 720 | Messages → Converse：唯一要处理 `toolUse` / `toolResult` 块与 `system` 数组的方言 |
| `geminiJsonSchema.ts` | 99 | 工具参数 schema 转 Google 方言（它只认 JSON Schema 的一个子集） |
| `requestCompatibility.ts` | 165 | 字段级降级：对方不认的字段摘掉、能等价替换的换掉，并抛 `RequestCompatibilityError` 让上层回 400 |
| `toolArguments.ts` / `usage.ts` / `billingHeader.ts` / `effort.ts` / `openaiReasoning.ts` | 25–123 | 参数拼装、用量归一、计费头、effort 传递、reasoning 字段对齐 |

**响应方向 `streaming/`**

| 文件 | 行数 | 作用 |
| :--- | :--- | :--- |
| `openaiChatStreamToAnthropic.ts` | 601 | Chat Completions 增量 → Anthropic 事件序列 |
| `openaiResponsesStreamToAnthropic.ts` | 612 | Responses 增量 → 同上（另有 80 行的 response 形态收尾） |
| `geminiStreamToAnthropic.ts` | 489 | Gemini `streamGenerateContent` → 同上 |
| `bedrockConverseToAnthropic.ts` | 606 | Bedrock `ConverseStream` 的二进制事件帧 → 同上 |

非流式另有四个 `*ToAnthropic` 整包转换（`openaiChatToAnthropic` 131、`openaiResponsesToAnthropic` 104 等）。**两套都要有**，因为 `body.stream` 是请求方说了算，代理不能假设。

翻译的难点不在文本，在四个地方：**工具调用**（Anthropic 的 `tool_use` 块 ↔ OpenAI 的 `tool_calls` ↔ Gemini 的 `functionCall` ↔ Converse 的 `toolUse`）、**工具结果**（`tool_result` 可能带图片/文档，而多数方言只允许纯文本）、**流式事件对齐**（上游没有「块开始/块结束」概念，得自己造 `message_start`、`content_block_start/delta/stop`、`message_stop`）、**用量与缓存**（input/output token 的字段名各家不同，缓存命中还要单独报）。

## The Response Path

流式回包统一设 `text/event-stream`，然后把上游增量喂给对应的 `*StreamToAnthropic`：

```typescript
  const anthropicStream = openaiChatStreamToAnthropic(observedBody, body.model)
```

两个保护：

- **空闲超时** `withStreamIdleTimeout`：上游连着但长时间不吐字节时主动断，避免会话永远挂在「生成中」。
- **客户端断开** 一律折成 **499**（`CLIENT_CLOSED_REQUEST_STATUS`），且区分「abort 引起的错误」与「真的上游出错」——前者不该记成故障。

错误语义按类型分流，`handleProxyRequest` 的 catch 里写死：

| 情形 | 状态码 | `error.type` |
| :--- | :--- | :--- |
| 上游返回策略拒绝 | 403 | `permission_error` |
| 请求与上游不兼容（`RequestCompatibilityError`） | 400 | `invalid_request_error` |
| 其它上游失败 | 502 | `api_error` |
| 客户端提前断开 | 499 | 空响应体 |

凭证类错误的响应体只读前 64KB（`MAX_CREDENTIAL_ERROR_BYTES`）——够解析错误信息，又不至于把一整页 HTML 灌进日志。

## Cloud Auth

`cloudAuth.ts`（433 行）处理三家云厂商的认证与路由头，头注释点了三套契约：

- **Google Vertex**：Express Mode API Key、OAuth2 Bearer、GCP Service Account JSON、ADC 四种。
- **AWS Bedrock**：Bedrock Bearer API Key，或用 `@smithy/signature-v4` 现算 SigV4。
- **Azure OpenAI / Azure AI Foundry**：`api-key` 头，或 Entra ID 的 Bearer。

这三家都不能只靠「一个 Key 塞进 `Authorization`」搞定，所以它是独立一层，而不是翻译器里的一个分支。

## Side Channels

代理不只有「进—翻—出」这条主线，还有三条旁路和一个降级形态：

- **`promptCacheKey.ts`（44 行）**：为 Responses 侧算缓存键（结合请求体与会话 id），让同一会话的重复前缀能被上游复用。
- **`upstreamHeaders.ts`（93 行）**：把预设声明的上游头合进去，支持 `sessionId` 占位替换——有些网关靠自定义头做路由或计费。
- **`protocolTrace.ts`（312 行）**：把一次上游调用（含解码后的请求/响应体，支持 gzip / deflate）记录到 trace 索引，供诊断面板回看。凭证错误的截断、abort 的错误标记（`markTraceErrorRecorded` / `wasTraceErrorRecorded`）都是为了避免同一错误被记两遍。
- **`standaloneProviderProxy.ts`（31 行）**：没有桌面 server 时（纯 CLI 模式）自带一个 loopback 的 `Bun.serve`，端口 `0` 让系统分配，只暴露 `/proxy/*` 与 `/health`。

头处理还有两处洁癖式细节：`HOP_BY_HOP_HEADERS` 整体剥掉（`Connection`、`Transfer-Encoding` 这类不该跨跳传播），`INTERNAL_CLIENT_HEADERS` 过滤（避免把 cc-haha 内部的客户端头原样透给上游）。

## Version Delta (v0.7.7 → v0.9.6)

这一层是 v0.9 系列改动最集中的地方，也是「外围全动」最硬的证据：

| 维度 | v0.7.7 | v0.9.6 |
| :--- | :--- | :--- |
| 供应商级 `apiFormat` | 3 种：`anthropic` / `openai_chat` / `openai_responses` | 7 种：再加 `gemini` / `google_vertex` / `bedrock_converse` / `azure_openai` |
| Gemini 的位置 | 只能作为**模型级**覆写（`ModelApiFormatSchema` 比 `ApiFormatSchema` 多一个 `gemini`） | 升级为供应商级格式，`ModelApiFormatSchema` 直接等于 `ApiFormatSchema` |
| `handler.ts` | 1,736 行，五个分派分支 | 2,719 行，含 `handleVertexAnthropic` 与 Azure 分支 |
| 云认证 | 无 | `cloudAuth.ts` 433 行（Vertex / Bedrock SigV4 / Azure Entra） |
| Bedrock 翻译 | 无 | `anthropicToBedrockConverse` 720 + `bedrockConverseToAnthropic` 606 |

`transform/` 与 `streaming/` 两个目录在 v0.7.7 就已存在（OpenAI 与 Gemini 在列），所以「新增四协议」准确的表述是：**供应商级格式从 3 种扩到 7 种，并补齐了 Bedrock 与 Vertex 的翻译与认证**——不是从零长出翻译层。

## Not Verified

- 四个 `*ToAnthropic` 转换器与四个 `*StreamToAnthropic` 的字段映射没有逐条核，本文只核了入口、规模与它们承担的职责。
- `promptCacheKey` 的具体算法（是否参与哈希、是否含系统提示）未读实现。
- `protocolTrace` 落库是否与 CLI 侧 `traceCapture` 同表，只看到它调用 trace 索引，未验证表结构。
- `handleVertexAnthropic` 与 Bedrock 两条 Anthropic 原生通道的差异（哪些模型走哪条）只看了分派条件，未核实际请求样例。
- 空闲超时的默认时长与可配置入口未确认。

## Links

- [CcHaha 主枢纽](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)
- [Models](/docs/CS/AI/LLM/Agent/Product/CcHaha/Models.md)
- [StreamProtocol](/docs/CS/AI/LLM/Agent/Product/CcHaha/StreamProtocol.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/CcHaha/Observability.md)

## References

- [handler.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/proxy/handler.ts)
- [cloudAuth.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/proxy/cloudAuth.ts)
- [standaloneProviderProxy.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/proxy/standaloneProviderProxy.ts)
- [modelApiFormats.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/shared/modelApiFormats.ts)
- [providerRuntimeEnv.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/services/providerRuntimeEnv.ts)
- [src/server/types/provider.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/types/provider.ts)
- [cc-switch（派生来源，MIT）](https://github.com/farion1231/cc-switch)
