## Introduction

这一页只拆 **`ai-cache` 在 v2.2.5 里的运行机制**：它怎样把 Redis 精确缓存、向量库语义检索、外部 embedding 三套 provider 拼成一条请求短路链路，流式响应又如何逐块解析并写回。字段手册与插件优先级在 [Plugin](/docs/CS/Framework/Higress/Plugin.md)，上游协议如何被 `ai-proxy` 改写见 [AI Proxy](/docs/CS/Framework/Higress/AI_Proxy.md)。

先给五条结论，后文逐条拆：

- **三套 provider 各自独立，至少配一个**：`cache` 只有 Redis 一个实现；`vector` 有 7 个向量库实现；`embedding` 有 8 个文本向量化实现。`Validate` 只在三者全空时报错，不会强制“语义缓存必须配 embedding”。
- **查找顺序固定是 Redis 先、向量库后**：配了 Redis 就先按 `前缀 + key` 精确查；命中直接用模板拼 200 返回，不转发上游。Redis miss 且 `enableSemanticCache` 为真时才做 embedding + 向量检索，且**只看 topK 的第一个结果**。
- **当前没有任何向量库实现 `StringQuerier`**：`performSimilaritySearch` 里“支持直接字符串查询”分支在 v2.2.5 是死路，实际总是走 `EmbeddingQuerier`，所以语义缓存必须配置 `embedding`，否则请求记错误日志后放行上游。
- **写缓存发生在响应最后一块**：非流式是把响应体拼完再取 `cacheValueFrom`；流式是把 SSE 按空行拆事件、累加 `delta.content`。一旦响应中出现 `tool_calls`，整条响应放弃写缓存。
- **默认阈值组合的方向与直觉相反**：`threshold` 默认 1000、`thresholdRelation` 默认 `lt`。而 `compare(relation, score, threshold)` 对 `lt` 返回 `score < 1000`，对余弦相似度（通常 0 到 1）而言是**几乎恒为真、几乎必命中**，并不是“永远不命中”。必须按向量库返回的是距离还是相似度重新配置。

<div style="text-align: center;">

![ai-cache 查找与写入流程](./img/higress-ai-cache-flow.svg)

</div>

<p style="text-align: center;">图 1. ai-cache 查找与写入流程：上半是请求头挂起与 body 提取 key，中间是 Redis→embedding→向量库的查找顺序，下半是响应逐块解析与四类易踩行为。</p>

## 一、配置与三套 provider

入口在 `plugins/wasm-go/extensions/ai-cache/main.go` 与 `config/config.go`。`parseConfig` 先 `FromJson` 再 `Validate`，最后 `Complete` 创建实例；注释明确说明**客户端初始化放在 `Complete` 而不是 `FromJson`**，因为解析配置阶段 Redis 未必可用。

### 1. cache（唯一实现：redis）

`cache/provider.go` 的 `providerInitializers` 只有 `redis`。关键默认值：

| 字段 | 源码行为 |
| --- | --- |
| `serviceName` | 必填；`serviceHost` 可选，用来拼 `FQDNCluster` |
| `servicePort` | 未显式配置时：`serviceName` 以 `.static` 结尾用 80，否则 6379 |
| `timeout` | 默认 10000ms |
| `cacheTTL` | 默认 0；`Set` 时 TTL 为 0 调 `client.Set`（不过期），大于 0 调 `SetEx`（单位秒） |
| `cacheKeyPrefix` | 默认常量 `higress-ai-cache:`（字段注释里写的 `higressAiCache:` 与实际值不一致） |
| `database` | 透传给 Redis 客户端 `WithDataBase` |

兼容旧配置：顶层存在 `redis` 对象时 `ConvertLegacyJson` 把它当 cache provider 解析，并额外从顶层取 `cacheTTL`。缓存 key 的最终形态是 `cacheKeyPrefix + key`，其中 `key` 由请求体提取。

### 2. vector（7 个实现）

`vector/provider.go` 注册 `dashvector`、`chroma`、`elasticsearch`、`milvus`、`pinecone`、`qdrant`、`weaviate`。公共默认值：`servicePort` 缺省 443、`topK` 缺省 1、`timeout` 缺省 10000ms、`threshold` 缺省 1000（注意 `json.Get("threshold").Float()` 为 0 也会被改写成 1000，**显式配 0 同样得到 1000**）、`thresholdRelation` 缺省 `lt`，只接受 `lt` / `lte` / `gt` / `gte`。

各实现的请求约定差异很大，排障时要按表对：

| 类型 | 写入请求 | 查询请求 | 鉴权头 | Score 取值 |
| --- | --- | --- | --- | --- |
| `dashvector` | `POST /v1/collections/{id}/docs`，字段 `query` / `answer` | `POST /v1/collections/{id}/query` | `dashvector-auth-token` | `output[].score` |
| `chroma` | `POST /api/v1/collections/{id}/add`，`ids` 放问题、`documents` 放答案 | `POST /api/v1/collections/{id}/query`，include `distances` + `documents` | 无鉴权头 | `distances`（距离） |
| `elasticsearch` | `POST /{index}/_doc`，`embedding` / `question` / `answer` | `POST /{index}/_search`，knn 字段 `embedding`，排除 `_source.embedding` | `Authorization: ApiKey ...` 或 Basic（`esUsername`/`esPassword`） | `hits[]._score` |
| `milvus` | `POST /v2/vectordb/entities/insert`，`collectionName` + `data[{vector,question,answer}]` | `POST /v2/vectordb/entities/search` | `Bearer apiKey` | `data[].distance` |
| `pinecone` | `POST /vectors/upsert`，`id` 为随机 UUID、metadata 放 `question`/`answer`、`namespace` 取 `collectionID` | `POST /query` | `Api-Key` | `matches[].score` |
| `qdrant` | `PUT /collections/{id}/points`，point 的 payload 放 `question`/`answer`，id 为随机 UUID | `POST /collections/{id}/points/search` | `api-key` | `result[].score` |
| `weaviate` | `POST /v1/objects` | `POST /v1/graphql`（GraphQL 取 `data.Get.<collection>._additional.distance`） | `Bearer apiKey` | `_additional.distance` |

两个实现细节：

- **只有 DashVector 实现了 `EmbeddingUploader`**；其余实现只实现 `AnswerAndEmbeddingUploader`。写入时优先调后者，失败（且实现支持）才回退到普通 `UploadEmbedding`。
- Pinecone / Qdrant 每次写入生成新的随机 UUID，**没有按问题去重或更新**；重复请求命中缓存时不会再写，但语义命中且 `Answer` 为空时可能再次写入同问题的近邻记录。

### 3. embedding（8 个实现与默认模型）

`embedding/provider.go` 注册 `dashscope`、`openai`、`ollama`、`azure`、`cohere`、`huggingface`、`textin`、`xfyun`。`CreateProvider` 时各自补默认域名、端口与模型：

| 类型 | 默认模型 | 默认域名 / 端点要点 |
| --- | --- | --- |
| `dashscope` | `text-embedding-v2` | `dashscope.aliyuncs.com`，`/api/v1/services/embeddings/text-embedding/text-embedding` |
| `openai` | `text-embedding-3-small` | `api.openai.com`，`/v1/embeddings` |
| `ollama` | `llama3.2` | `localhost:11434`，`/api/embed` |
| `azure` | `text-embedding-ada-002` | `/openai/deployments/{model}/embeddings`，`api-key` 头 |
| `cohere` | `embed-english-v2.0` | `api.cohere.com`，`/v2/embed`，`Authorization: BEARER ...` |
| `huggingface` | `sentence-transformers/all-MiniLM-L6-v2` | `/pipeline/feature-extraction/{modelId}` |
| `textin` | 无模型默认 | 必填 `textinAppId`、`textinSecretCode`、`textinMatryoshkaDim` |
| `xfyun` | 无模型默认 | 必填 `apiKey`、`apiSecret`，按 HMAC-SHA256 生成请求鉴权串 |

**一个容易被忽略的实现细节**：除 Ollama 外，DashScope、OpenAI、Azure、Cohere、HuggingFace、TextIn、讯飞都把解析后的配置存进**包级全局变量**（如 `dashScopeConfig`、`openAIConfig`），而 `ValidateConfig()` 不接收参数，直接读全局变量。`InitConfig` 在每次解析 embedding 配置时覆盖这些全局值。若同一 Wasm VM 中存在多份 `ai-cache` 配置或规则级 override 反复重建，后解析的 API Key 会覆盖前者；是否真的共享取决于 Wasm 实例是否按插件配置隔离，见 Unverified。

## 二、请求阶段：先挂起，再查表

### 1. 请求头：决定读不读 body

`onHttpRequestHeaders` 的顺序：

1. `DisableReroute()`；
2. 请求头 `x-higress-skip-ai-cache: on` → 在 ctx 记 skip 标记，`DontReadRequestBody()` 并放行，这一条请求完全绕过缓存；
3. `content-type` 为空视为无 body，直接 Continue；
4. 不包含 `application/json` → 告警并 `DontReadRequestBody()`；
5. 否则 `SetRequestBodyBufferLimit(100MB)`、移除 `Accept-Encoding`，返回 `types.HeaderStopIteration`。

`HeaderStopIteration` 的含义是：**请求头先扣住不发给上游，等 body 阶段查完缓存**。命中就本地返回 200；miss 才 `ResumeHttpRequest()` 把请求放出去。

### 2. 请求体：提取 cache key

`onHttpRequestBody` 先用 `bodyJson.Get("stream").Bool()` 判断是否流式，把 `stream` 记进 ctx（源码 TODO 注明尚未按各 LLM 厂商细化判断）。然后按 `cacheKeyStrategy` 取 key：

| 策略 | 取值方式 |
| --- | --- |
| `lastQuestion`（默认） | 用 `cacheKeyFrom` 这个 gjson 路径取，默认 `messages.@reverse.0.content`（最后一条消息的 content） |
| `allQuestions` | 遍历 `messages`，只拼接 `role == "user"` 的 `content`，用 `\n` 连接；system / assistant 消息不参与 |
| `disabled` | 直接 `DontReadResponseBody()` 并放行 |

未知策略、空 key 也都放弃缓存。成功则把 key 写入 ctx，调用 `CheckCacheForKey(key, ctx, c, log, stream, true)`；只要没返回错误，就返回 `types.ActionPause` 挂起请求，等待异步查找回调决定“返回缓存”还是 `ResumeHttpRequest()`。

## 三、查找链：Redis 精确命中优先，语义检索只取 top1

`core.go` 的 `CheckCacheForKey`：

1. 配置了 cache provider → `GET 前缀 + key`；
2. 回调里若没有错误且值非空 → `processCacheHit`：
   - 清掉 ctx 里的 `cacheKey`（后续响应不会再尝试写缓存）；
   - 写 AI 日志属性 `cache_status=hit`；
   - `SendHttpResponseWithDetail(200, "ai-cache.hit", ...)`：流式请求用 `streamResponseTemplate`、非流式用 `responseTemplate`，`content-type` 分别为 `text/event-stream; charset=utf-8` 与 `application/json; charset=utf-8`；
   - 缓存值先用 `strconv.Quote` 转义再去掉两端引号，然后 `fmt.Sprintf(template, escaped)` 填入模板。默认模板里 `id` / `model` 都是 `"from-cache"`，usage 三项为 0；`ai-cache.hit` 只是 Envoy 的 response detail，不在响应体里。
3. 如果缓存值是空白字符串，`processCacheHit` 只告警然后 `ResumeHttpRequest()`，等于按 miss 放行；
4. GET 失败或 miss：若 `useSimilaritySearch && EnableSemanticCache` 为真则 `performSimilaritySearch`，否则 `ResumeHttpRequest()`。

`performSimilaritySearch` 先看向量 provider 是否实现 `StringQuerier`——v2.2.5 里**没有任何实现**，所以直接走到 `EmbeddingQuerier`：

- 没有 embedding provider → 记错误并返回，回调里 `ResumeHttpRequest()`；
- `GetEmbedding(key)` 成功后把 `[]float64` 存进 ctx 的 `cacheKeyEmbedding`；
- `QueryEmbedding` 返回结果后 `handleQueryResults` 只取 `results[0]`，用 `compare(thresholdRelation, score, threshold)` 判断；
- 过阈值且 `Answer != ""`：先 `cacheResponse` 把该答案写回 Redis（若配了 Redis），再直接 `processCacheHit` 返回；
- 过阈值但 `Answer == ""`：若配了 Redis，改用相似问题的 `Text` 作为 key 再查一次精确缓存（`useSimilaritySearch=false`，不再递归语义检索）；没配 Redis 则直接放行上游；
- 不过阈值、无结果、任何错误：`ResumeHttpRequest()` 放行上游，**失败时静默降级为透传**。

这里有两个和文档直觉不同的点：

- `EnableSemanticCache` 的缺省值不是无条件 true：字段不存在时，如果**没有 vector provider 就置 false**，有 vector 才置 true；字段存在则用它自己的 bool。
- 配置了 vector 但没配 embedding 时，`Validate` 不报错，运行时每次请求在 `performEmbeddingQuery` 记一条“no embedding provider configured”错误后放行上游——缓存静默失效，只能从日志发现。

## 四、响应阶段：逐块解析、累积文本、最后一块落库

### 1. 响应头记账

`onHttpResponseHeaders` 三件事：

- ctx 有 skip 标记 → 写 `cache_status=skip`，`DontReadResponseBody()`，不改响应；
- ctx 有 `cacheKey` → 立即写 `cache_status=miss`（在真正拿到响应、写缓存之前就记成 miss，即使上游报错也是 miss）；
- 响应 `content-type` 含 `text/event-stream` → 记 stream 标记；否则 `SetResponseBodyBufferLimit(100MB)`。

注意它**不检查状态码**，上游 4xx / 5xx 响应也会进入后续解析流程；如果错误 JSON 里没有 `cacheValueFrom` 对应的 value，最后一块解析失败，不会写缓存。

### 2. 块级解析

`onHttpResponseBody` 由 `ProcessStreamingResponseBodyBy` 注册，同时处理流式与非流式（非流式的整包 buffered 响应以最后一块送入）。一进函数：

- ctx 已有 `toolCalls` 或 `errorPartialMessage` 标记 → 原样返回 chunk；
- ctx 没有 cache key（skip、disabled、空 key）→ 原样返回；
- 非最后一块：
  - 非流式：把 raw chunk 追加到 ctx 的 `cacheContent`（`[]byte`）；
  - 流式：先 `unifySSEChunk` 把 `\r\n` / `\r` 统一成 `\n`，按 `\n\n` 拆 SSE 事件，逐个 `processSSEMessage`；末尾没有以 `\n\n` 结尾的不完整片段存进 `partialMessage`，留给下一个 chunk 拼接；
  - 任一步失败 → 在 ctx 记 `errorPartialMessage`，后续所有块直接透传，不再写缓存。

`processSSEMessage` 的细节：

- 每个事件只取第一个以 `data:` 开头的行，`data:` 之后内容（`message[5:]`）用 gjson 解析；
- 遇到 `[DONE]` 只在当前事件循环里 `break`，把循环前已解析的 content 留到循环后统一合并——源码注释说明这是为了修“最后一段 content 与 `[DONE]` 在同一 buffer 时被早 return 丢掉”的问题；
- 若 `cacheToolCallsFrom`（默认 `choices.0.delta.content.tool_calls`）字段存在，就在 ctx 记 `toolCalls`；
- 读取 `cacheStreamValueFrom`（默认 `choices.0.delta.content`）拼接到 ctx 的 `cacheContent` 字符串；既没内容也没遇到 `[DONE]` 就保持 ctx 不变。

### 3. 最后一块：取 value、写 Redis、写向量库

- 非流式：把已累积的 `[]byte` 与最后 chunk 拼成完整 body，gjson 取 `cacheValueFrom`（默认 `choices.0.message.content`）；空白则报错、跳过写缓存。
- 流式：拼上 `partialMessage` 与最后 chunk，要求最后消息以 `\n\n` 结尾（否则报错跳过）；去掉尾部 `\n\n` 后调 `processSSEMessage` 取累积值；若仍为空则回退 ctx 里的 `cacheContent` 字符串，避免把 `[DONE]` 这样的尾部 chunk 写成空缓存。
- 取到 value 后：
  1. `cacheResponse`：若配了 Redis 且 value 非空白，`SET 前缀+key`；
  2. `uploadEmbeddingAndAnswer`：**只有 ctx 里存在 `cacheKeyEmbedding` 时才会执行**——也就是本次请求确实走过 embedding 查询（Redis 精确 miss 后做了语义检索）才写向量库；直接用 Redis 命中的请求不会写向量库。若 vector 实现了 `AnswerAndEmbeddingUploader` 就同时上传问题、向量、答案；失败且实现了 `EmbeddingUploader` 才回退只传问题与向量（只有 DashVector 有该回退路径）。

因为流式写入依赖流结束时 ctx 里保存的文本，**客户端中途断开会拿不到最后一块，`isLastChunk` 为 false，这条响应不会写缓存**；同理，响应含 `tool_calls` 时 ctx 的 `toolCalls` 标记会让后续块全部跳过写入。

## 五、容易误读的源码点

| 观点 | 源码事实 |
| --- | --- |
| 默认阈值 1000 + `lt` 让余弦相似度“永不命中” | `compare` 对 `lt` 是 `score < threshold`。余弦分数在 0~1 时 `score < 1000` 恒真，实际是**几乎必命中**；只有改成 `gt` 而阈值仍是 1000 才会永不命中。使用前必须按库的分数语义配 `threshold` 与 `thresholdRelation` |
| `vector` 配了就有语义缓存 | 语义检索只走 `EmbeddingQuerier`，没有 embedding provider 时每次请求报错后透传；`StringQuerier` 在 v2.2.5 无实现 |
| 只要配置了 `cache` 和 `vector`，命中时先查向量库 | 先精确查 Redis；Redis 命中直接返回，不调用 embedding 也不查向量库，更不会再做向量写入 |
| 缓存写入一定发生在每个响应 | 只有走到响应最后一块、value 非空、没有 `toolCalls` / 解析错误标记才写；流式断流或工具调用响应不写 |
| 语义缓存会把每条请求都写入向量库 | 只有本次涉及 embedding 查询（即走了语义检索）才有 `cacheKeyEmbedding`，也才会触发向量写入 |
| `allQuestions` 会把整段对话都算进 key | 只拼 `role == "user"` 的 `content`，system / assistant 及多模态分段内容不单独处理 |
| `cache_status=miss` 只在缓存未命中且请求成功时出现 | 只要 ctx 有 cache key，`onHttpResponseHeaders` 一收到响应就记为 miss，不看状态码也不看最后是否成功写入 |
| `cacheKeyPrefix` 默认是 `higressAiCache:` | 源码常量是 `higress-ai-cache:`；字段注释里的旧写法不是运行时值 |

## 六、排障表

| 现象 | 源码原因 | 处理 |
| --- | --- | --- |
| 配了 vector + embedding，语义缓存从不命中 | 默认 `threshold=1000` + `lt` 时反而几乎总命中；若配了 `gt` 又保留 1000 则永不过阈值 | 明确配置 `threshold` 与 `thresholdRelation`，并按向量库返回的是 score 还是 distance 选方向 |
| 日志报“no embedding provider configured”，但请求正常 | 只配了 vector 没配 embedding，`Validate` 不拦截 | 补 `embedding` 配置，或不要开语义缓存 |
| Redis 单个 key 查到了，向量库没有新数据 | 向量写入只在本次做过 embedding 查询时发生 | 预期行为；要预热向量库需先让请求走语义检索路径 |
| 流式响应没有进缓存 | 响应中出现 `tool_calls`、解析事件失败、流没有以空行结尾或客户端断流 | 查响应体是否工具调用；确认上游 SSE 以 `\n\n` 结束 |
| 改了 embedding API Key，老配置不生效 | 7 个 embedding 实现的配置存包级全局变量，`InitConfig` 互相覆盖 | 避免同 VM 内多份 `ai-cache` 配不同 key；升级时全量重载插件配置 |
| 缓存永不写入 Redis | `cacheTTL < 0` 被 `Validate` 拦；`serviceName` 为空；或用了 `cacheKeyStrategy=disabled` | 检查配置与请求体格式（必须 `application/json`） |
| 调试期想临时绕过缓存 | 请求头 `x-higress-skip-ai-cache: on` | 该请求既跳过查找也不写响应，`cache_status=skip` |

## Unverified

- `github.com/higress-group/wasm-go` 的 `SetRequestBodyBufferLimit`、`SetResponseBodyBufferLimit`、`HeaderStopIteration`、`ActionPause`、`ResumeHttpRequest`、`SendHttpResponseWithDetail` 的底层生命周期由 wrapper SDK 与 proxy-wasm 决定，本页只按插件调用顺序描述；`SendHttpResponseWithDetail` 的 detail 字符串是否出现在 Envoy 访问日志或指标中未实测。
- `ProcessStreamingResponseBodyBy` 对非流式 buffered 响应是否始终以“单块且 isLastChunk=true”送达，依赖 wrapper 实现；本页结论基于插件按该假设编写的分支，未在独立网关抓包验证。
- embedding 配置的包级全局变量在同一 Wasm VM 多份配置之间是否确实互相覆盖，取决于 Wasm 实例是按 `WasmPlugin` 还是按路由配置隔离；静态源码只能确认变量作用域为包级，未做多配置并发实验。
- 各向量库的 `score` / `distance` 语义来自插件解析字段的方式，并未逐个对照 7 家向量数据库的最新 API 文档；例如 Elasticsearch knn 的 `_score`、Milvus `distance` 与 Weaviate `distance` 的大小方向需要在部署时按实际度量确认。
- 插件只从请求体 `stream` 字段判断流式，对非 OpenAI 协议（如 Gemini 的 `streamGenerateContent`）是否能正确选择流式模板未核实；代码注释本身也标了这是待支持项。
- 上游错误响应若恰好包含可解析的 `cacheValueFrom` 字段是否会被写入缓存，本页只从代码确认“不检查状态码”；未构造错误响应实测。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [AI Proxy](/docs/CS/Framework/Higress/AI_Proxy.md)
- [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)

## References

- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-cache/main.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-cache/core.go`、`util.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-cache/config/config.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-cache/cache/provider.go`、`redis.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-cache/vector/provider.go` 及七个向量库实现
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-cache/embedding/provider.go` 及各 embedding 实现