# AI Statistics

> `ai-statistics` 是 Higress AI 网关的观测插件：在一次 LLM 调用里同时产出 **metric、log、trace span** 三类信号。它不改写请求或响应，不做限流和配额，也不写 Redis；所有数字都在请求路径上由插件自己解析、自己结算。

## Introduction

很多读者会把 `ai-statistics` 当成 `ai-quota`、`ai-token-ratelimit` 的“数据源”。源码说明这不是事实：三个插件都依赖同一个共享库 `github.com/higress-group/wasm-go/pkg/tokenusage` 解析响应里的 usage，但彼此之间没有运行时调用关系。`ai-statistics` 的产出只进入 Proxy-Wasm 的指标、日志和 span 三条通道。

它的另一处反直觉在于：**插件并不依赖用户配置 `attributes` 才统计 token**。只要请求没有被路径或 content-type 闸门跳过，`writeMetric` 就会在响应结束时执行，token 指标来自 `tokenusage.GetTokenUsage` 写入上下文的用量；`attributes` 决定的是“额外记录哪些日志/span 字段”，以及为了取这些字段是否要缓冲请求体或流式响应体。

本页按“入口闸门 → 请求阶段 → 响应分流 → 流式事件重组 → token 合并 → 属性提取 → 指标结算”的顺序拆解源码，重点讲清默认值、缓冲开关的推导规则、流式观测的边界和指标命名带来的基数问题。

## 一、插件注册与处理阶段

`init()` 里通过 `wrapper.SetCtx("ai-statistics", ...)` 注册了五个回调和一个内存重建上限：

| 回调 | 源码函数 | 职责 |
|---|---|---|
| 请求头 | `onHttpRequestHeaders` | 路径闸门、记录 route/cluster/api、会话 ID、开始时间、span kind |
| 请求体 | `onHttpRequestBody` | 提取 model、统计 `chat_round`、处理请求体属性并写一次日志 |
| 响应头 | `onHttpResponseHeaders` | content-type 闸门、决定是否缓冲响应体、处理响应头属性 |
| 流式响应体 | `onHttpStreamingBody` | 记录首 token 耗时、帧重组 SSE、处理 usage 与流内错误、流结束结算 |
| 响应体 | `onHttpResponseBody` | 非流式路径：解析 usage、提取属性、写日志与指标 |

`WithRebuildMaxMemBytes` 把 Wasm VM 重建阈值设为 `200 MiB`，而请求体缓冲上限 `max_request_body_bytes` 的允许范围是 `(0, 200 MiB]`、默认 `100 MiB`。两者取同一个数不是巧合：请求体缓冲会被复制进 VM，超过 200 MiB 的缓冲无法在单次 VM 生命周期内容纳，因此配置层直接把上限钉在重建阈值上。

一个容易忽略的选择是：`onHttpResponseHeaders` 只在 content-type 不含 `text/event-stream` 时才调用 `ctx.BufferResponseBody()`；SSE 响应永远走流式回调，而不是先整体缓冲。

## 二、入口闸门：路径与 content-type

### 2.1 路径后缀

`isPathEnabled` 会先去掉 `:path` 里的 query string，再用 `strings.HasSuffix` 逐个匹配 `enable_path_suffixes`。规则有三层：

- 若 `enable_path_suffixes` 为空，**所有路径都启用**。
- 配置了 `"*"`，解析时直接把列表清空，等价于所有路径。
- 同时启用 `use_default_attributes` 或 `use_default_response_attributes` 且**没有显式配置** `enable_path_suffixes` 时，默认后缀是 `/completions` 与 `/messages`。

第三条最值得注意：默认属性模式并不是“全路径生效”，它只在 OpenAI completions 与 Anthropic messages 风格路径上生效；而不用默认属性、又不写后缀时反而是全路径。路径不匹配时插件设置 `skip_processing`，并同时调用 `DontReadRequestBody()` 与 `DontReadResponseBody()`，后续阶段直接放行，不产生任何观测数据。

### 2.2 content-type

`isContentTypeEnabled` 用 `strings.Contains` 对响应 `content-type` 做子串匹配。列表为空（或配置了 `"*"`）表示所有类型都启用。不匹配时同样设置 `skip_processing` 并停止读取响应体。由于判断发生在响应头阶段，请求阶段已经记录的信息不会产生最终指标与日志。

## 三、请求阶段：路由、模型与轮次

### 3.1 名称与维度

- `route` 与 `cluster` 分别取 Proxy-Wasm 属性 `route_name`、`cluster_name`，取不到时记为 `-`。
- `api` 同样从 `route_name` 按 `@` 切分，至少有 3 段时取前 3 段拼回；**成功时用 `api` 覆盖 `route`**，否则保留原始 `route_name`。所以指标里的 `route` 段不一定是完整路由名，而是“三段式 API 名”。
- 插件调用 `ctx.DisableReroute()`，避免后续插件或路由变更让本次请求的观测维度漂移。
- consumer 取请求头 `x-mse-consumer`，缺失时在写指标阶段回退为字符串 `none`；它不由本插件生成，而由认证类插件注入。

### 3.2 会话 ID

`extractSessionId` 先看用户配置的 `session_id_header`，没有命中再按顺序尝试四个默认头：

1. `x-openclaw-session-key`
2. `x-clawdbot-session-key`
3. `x-moltbot-session-key`
4. `x-agent-session`

取到后写入 user attribute `session_id`，供访问日志关联同一会话的多轮请求。

### 3.3 模型提取与 Gemini 回退

请求体始终会被缓冲，目的只有一个：取 `model` 字段支撑指标与日志。插件在请求头阶段调用 `SetRequestBodyBufferLimit(config.maxRequestBodyBytes)`，但**不会**因此要求 `attributes` 里配置了请求体来源。

取值顺序是：

1. 请求体 JSON 的 `model` 字段；
2. 若没有且路径包含 `generateContent` 或 `streamGenerateContent`，用正则 `^.*/(?P<api_version>[^/]+)/models/(?P<model>[^:]+):\w+Content$` 从**去掉 query 后**的路径里取模型名（因此 `streamGenerateContent?alt=sse` 不会因 `$` 锚点失配）；
3. 仍然没有，记为 `UNKNOWN`。

结果同时写入上下文键 `tokenusage.CtxKeyRequestModel` 和 span 属性 `gen_ai.request.model`。请求模型和响应 usage 里的模型是两份数据：指标优先用 usage 返回的模型，usage 缺失时才回退到这里的请求模型，这个回退保证**失败请求也能按模型计数**。

### 3.4 对话轮数

`chat_round` 统计请求里的 user 轮数：

- OpenAI / Claude 风格：`messages` 数组里 `role == "user"` 的条数；
- Gemini 风格：`contents` 数组里没有 `role` 或 `role == "user"` 的条数。

该值通过 `SetUserAttribute` 进入日志。请求体可读时，请求结束前还会调用 `debugLogAiLog` 并写一次 `wrapper.AILogKey`，使请求体阶段提取的属性在访问日志中可见。

## 四、响应阶段：两条路径与 fail-open

### 4.1 非流式

`onHttpResponseBody` 在响应结束时：

1. 记 `llm_service_duration = now - requestStartTime`；
2. 记 `response_type = normal`；
3. 从响应体按 `id`、`response.id`、`responseId`、`message.id` 依次取 `chat_id`；
4. 未禁用 usage 时调用 `tokenusage.GetTokenUsage(ctx, body)`，`TotalToken > 0` 才写四个 span 属性（`gen_ai.model_name`、`gen_ai.usage.input_tokens`、`output_tokens`、`total_tokens`），并把非空的 `input_token_details` / `output_token_details` 写进上下文；
5. 处理 `response_body` 来源的属性，写日志，最后 `writeMetric`。

### 4.2 流式与首 token

流式回调每次收到一块数据时：

- 先用 `response_type = stream` 标记路径；
- 从**原始 chunk** 里取 `chat_id`（`id`、`response.id`、`responseId`、`message.id`），这一步不依赖 SSE 帧完整性；
- 第一次进入回调时记录 `llm_first_token_duration = now - requestStartTime`。这里的“首 token”实际是**首个响应体 chunk 到达**的时间，不是解析出第一个可见 token 的时间；
- 若配置要求缓冲流式体，把原始数据追加进 `streamingBodyBuffer`；
- 统计 `llm_service_duration` 与日志/指标都推迟到 `endOfStream == true`。

流式回调采用**命名返回值 + 局部 recover** 的 fail-open 设计：返回值预先设为原始 `data`，观测逻辑里的 panic 被捕获后只记一条错误日志，原始响应字节仍原样透传。源码注释专门说明不能依赖 wrapper 层的 recover——那一层在响应体作用域恢复时会跳过 `ReplaceHttpResponseBody`，等于把响应内容丢掉。

## 五、SSE 帧重组：为什么不能直接对 chunk 解析

Proxy-Wasm 每次回调给到的字节块是**任意切分**的，一个完整 SSE 事件可能横跨两次回调，也可能一次回调里包含多个事件。旧式做法直接对每个 chunk 跑 `gjson`，会在以下场景失效：usage 字段被拆到两个 chunk、流内错误事件只出现在中间块、`data:` 前缀被截断。`sseFramer` 因此成为请求级对象，存放在上下文键 `sseFramer` 中，只在流式路径使用。

它的关键约束：

- 按原始字节识别事件分隔符（兼容 `\n\n`、`\r\n\r\n` 等组合），只有分隔符跨回调时才保留最多 3 字节的匹配状态；
- 未完成事件尾部上限 `maxIncompleteSSEEventBytes = 1 MiB`；超过上限后进入 `RESYNC`，丢弃内容直到下一个分隔符，并计入 `overflowCount`，流结束时汇总成一条 debug 日志；
- 对每个完整事件调用 `wrapper.UnifySSEChunk` 归一化后返回；
- `frameCallback` 是只读观察者，不改写回调数据，也不阻塞下游响应；
- 流结束时 `framer.drain()` 会丢弃没有终止分隔符的残尾——残尾不完整，无法可靠解析。

拿到完整事件后，循环里做两件事：

1. 未设置 `disable_openai_usage` 时调用 `processTokenUsageEvent(ctx, event)`；
2. 若此前未发现流内错误且 `isErrorResponse(event)` 为真，把 `hasStreamError` 置为真，整个流只标一次。

### 5.1 token usage 的事件合并

`processTokenUsageEvent` 的核心语义是“**覆盖、不累加**”：

- 标量字段（input/output/total/model）由 `tokenusage.GetTokenUsage` 决定：本事件显式给出就用新值，否则沿用上下文里已有的值，事件之间绝不求和。
- 明细表（`input_token_details`、`output_token_details`）采用“**字段出现才替换**”策略。调用前先快照上下文里的旧表；调用后用 `wrapper.GetValueFromBody` 探测本事件是否包含任意明细路径（源码维护了 `inputTokenDetailsProbePaths` 与 `outputTokenDetailsProbePaths`，与共享库读取的路径一一对应）。只有检测到字段出现，才接受新表；没出现则保留旧表，并把有效表回写上下文与 user attribute 两层。

为什么要回写两层？因为共享库每次调用都会生成新的明细 map 并无条件写入 user attribute 层；如果某个携带 usage 的事件没有明细字段，不回写就会用空 map 把之前记录的明细抹掉。

当 `usage.TotalToken > 0` 时，流式路径会重复写四个 span 属性，语义是**按 key 后写覆盖**，最终由最后一个完整 usage 事件决定 span 内容；同时立刻写一次 `AILogKey`，让流式 usage 在访问日志里及时可见。

### 5.2 流内错误识别

`isErrorResponse` 的判定优先级：

1. 有 body 且去掉空白后以 `data: ` 开头：按 `\n\n` 切事件，逐个去掉 `data: ` 前缀后检查 `error` 字段；
2. 有 body 但不是 SSE 前缀：直接对整个 body 检查 `error`；
3. body 为空：回退读响应头 `:status`，状态码 `>= 400` 才算错误。

`hasErrorField` 只认**非 null 且非空字符串**的 `error` 字段——源码注释点出部分 Anthropic 流在成功时也会发 `{"error":""}`，不做这条过滤会误报失败。流式最终 `writeMetric` 时传入的 body 优先使用累积的流式缓冲（如果开启了缓冲），这样被切分到多个 chunk 的错误事件也能被发现；但帧级检查已经在每个事件上兜了一层。

## 六、属性系统：来源、内建键与三去向

### 6.1 两种默认属性集

`parseConfig` 的属性来源有三选一：

- `use_default_attributes`：`messages` 全量请求体 + 九个内建键（`question`、`system`、`answer`、`reasoning`、`tool_calls`、`reasoning_tokens`、`cached_tokens`、`input_token_details`、`output_token_details`）；
- `use_default_response_attributes`：轻量模式，只包含四个 token 明细键（`reasoning_tokens`、`cached_tokens`、`input_token_details`、`output_token_details`），不缓冲请求体里的大字段，也不缓冲流式响应体；
- 都没有：解析用户 `attributes` 数组。

`value_length_limit` 的默认值随模式变化：普通模式 `32000`，默认全量属性模式在用户未显式配置时 `10 MiB`，轻量模式未显式配置时 `4000`。截断策略是保留**前半段 + ` [truncated] ` + 后半段**，而不是只留开头。`map[string]int64` 类型的明细值会先 `json.Marshal` 成字符串再参与截断。

### 6.2 来源与缓冲开关

属性项支持六种 `value_source`，`FixedValue` 阶段在请求头回调里处理，`RequestHeader`、`ResponseHeader`、`RequestBody`、`ResponseBody`、`ResponseStreamingBody` 分别在对应阶段处理。`value` 对 header 类是头名，对 body 类是 gjson 路径；`rule` 只允许空、`first`、`replace`、`append`，用于流式 body 的取值策略。

缓冲开关不是显式配置，而是**从属性列表推导**：

- 任一属性 `value_source == request_body`，或内建键的默认来源包含 `request_body`，置 `shouldBufferRequestBody`；
- 任一属性 `value_source == response_streaming_body`，置 `shouldBufferStreamingBody`；
- 内建键不写 `value_source` 时按默认来源匹配：`question` / `system` 来自请求体；`answer` / `tool_calls` / `reasoning` 来自流式或非流式响应体；四个 token 明细键在响应阶段处理但**不要求缓冲响应体**（它们来自上下文而非 body）。

源码用 `needsBodyBuffering` 单独区分了“响应阶段处理”和“需要缓冲 body”：只有 `answer`、`tool_calls`、`reasoning` 会真正触发流式缓冲，token 明细键不会。

### 6.3 上游协议兼容回退

内建键在用户配置的 `value` 取不到值时，会走 `getBuiltinAttributeFallback`，把方案层面的协议差异抹平：

- `question`：OpenAI / Claude 用 `messages.@reverse.0.content`；
- `system`：Claude `/v1/messages` 的顶层 `system` 字段；
- `answer`：非流式 OpenAI `choices.0.message.content`、Claude `content.0.text`；流式 OpenAI `choices.0.delta.content`、Claude `delta.text`；
- `tool_calls`：OpenAI 非流式 `choices.0.message.tool_calls`、流式 `choices.0.delta.tool_calls`；Claude 流式要跟踪 `content_block.type/id/name/input` 与 `delta.partial_json`，用 `StreamingToolCallsBuffer` 按 `index` 拼接；
- `reasoning`：`choices.0.message.reasoning_content` / `choices.0.delta.reasoning_content`；
- token 明细：从上下文取 `tokenusage` 算好的值。

属性提取的优先级是：用户 `value` 路径 → 内建回退 → `default_value`。只有取到非空值才继续往下走；`apply_to_log` 为真时写入 user attribute，若同时 `as_separate_log_field` 为真，则把值序列化为 JSON 后写进 filter state 的独立键；`apply_to_span` 为真时写 span 属性，`trace_span_key` 可替换 span 上的键名。`model`、`input_token`、`output_token`、`total_token` 四个键还会额外写回上下文，供 `writeMetric` 使用。

## 七、指标结算与基数陷阱

### 7.1 命名格式

`generateMetricName` 的格式固定为：

```
route.<route>.upstream.<cluster>.model.<model>.consumer.<consumer>.metric.<metricName>
```

这意味着四个维度是**拼进指标名**的，不是 Prometheus label（经 Envoy 导出后点号通常转为下划线）。每个 route × cluster × model × consumer 组合都会在进程内 `counterMetrics` map 里占用一个独立 counter 并创建对应时间序列；高基数模型名、携带任意 consumer 值（缺失时统一为 `none`）会直接放大时序数量。`incrementCounter` 只在增量非零时定义并累加，第一次遇到某组合时惰性调用 `proxywasm.DefineCounterMetric`。

### 7.2 八个 counter

| 指标后缀 | 来源 | 说明 |
|---|---|---|
| `input_token` | usage | input token 数 |
| `output_token` | usage | output token 数 |
| `total_token` | usage | total token 数 |
| `llm_first_token_duration` | 流式首块 | 累加每请求 TTFT（毫秒） |
| `llm_stream_duration_count` | 流式 | 流式请求计数，与 TTFT 搭配求平均 |
| `llm_service_duration` | 请求开始到结束 | 累加总耗时 |
| `llm_duration_count` | 所有正常结算请求 | 总请求计数，求平均耗时 |
| `llm_failure_count` | 错误判定 | 失败请求计数 |

### 7.3 结算细节

- **失败先于 usage**：`llm_failure_count` 在检查 usage 前就累计，因此没有 usage 的错误响应也能被计入；而且它**不受 `disable_openai_usage` 影响**，即使关掉 usage 统计仍会报失败信号。
- **失败只算一次**：非流式靠 `isErrorResponse(body)`；流式靠每个 SSE 事件累积的 `hasStreamError`，在流结束时消费一次。
- **usage 缺失则跳过 token 与耗时指标**：如果 `model`、`input_token`、`output_token`、`total_token` 四个 user attribute 任何一个不存在，直接返回，后续耗时指标也不会写入；`disable_openai_usage` 为真时同样到此返回。
- **耗时指标有前置**：只有 `llm_first_token_duration` 存在时才写 TTFT 与流式计数；只有 `llm_service_duration` 存在时才写服务耗时与总计数。非流式响应不会产生 TTFT。
- **模型回退**：usage 没写 `model` 时用请求模型；仍为空则指标名为 `-`。
- **类型安全**：`convertToUInt` 接受 `float32/float64/int32/int64/uint32/uint64`，浮点值直接截断取整；类型不符时记日志并跳过对应指标。

> [!NOTE]
> 指标统计的是“累计值”（counter），耗时类指标也是把毫秒数当 counter 累加，平均值需要配合对应的 `*_count` 用 PromQL 做 `rate(sum)/rate(count)` 计算。这与直接把耗时记成 Histogram 的方案不同，无法从这些指标得到 P99 一类分位数。

## 八、与管控插件的边界

| 关注点 | `ai-statistics` | `ai-token-ratelimit` / `ai-quota` |
|---|---|---|
| usage 解析 | 调 `pkg/tokenusage` | 同样调 `pkg/tokenusage` |
| 输出目标 | Envoy counter、访问日志、span | Redis 计数 / 配额键 |
| 是否互相读取 | 否 | 否 |
| 失败行为 | 观测 panic fail-open，响应原样透传 | 各自按 fail-open / fail-close 处理 |

因此“装了 `ai-quota` 就必须装 `ai-statistics`”不成立；`ai-statistics` 也不是 quota 用量或限流窗口的数据来源。官方文档里“需配合 `ai-proxy`”的表述应理解为：`ai-proxy` 负责把各家上游响应归一成 OpenAI/Claude 等格式，`tokenusage` 能识别的路径才更完整；`ai-statistics` 自身并不检查 `ai-proxy` 是否安装。

## Unverified

- `wrapper.UnifySSEChunk` 对事件字符串的具体归一化规则（如是否补全 `data:` 前缀、处理注释行与多行 data）不在本插件源码内，本文只确认了它在帧边界确定后被调用。
- `wrapper.GetValueFromBody` 对“路径出现”的判定细节（例如字段值为 null 时是否算出现）由外部 wrapper 实现，本文按源码意图描述为字段出现即替换。
- `wrapper.MarshalStr` 对字符串以外类型的序列化行为未在本地源码核对。
- Envoy 将带点号的 counter 名导出为 Prometheus 指标时的字符替换规则（通常 `.` → `_`）属于 Envoy 侧行为，未在本仓库验证。
- `onHttpStreamingBody` 中流式 usage 事件的 span 属性更新与 ARMS/Langfuse 等追踪后端的最终呈现依赖外部 trace 导出器配置，源码只证明写入了 filter state 的 `trace_span_tag.` 前缀属性。
- `debugLogAiLog` 的日志 debug 开关判定依赖 wrapper 的日志级别实现，未逐行展开。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [AI Token Ratelimit](/docs/CS/Framework/Higress/AI_Token_Ratelimit.md)
- [AI Quota](/docs/CS/Framework/Higress/AI_Quota.md)

## References

- <higress-2.2.5>：plugins/wasm-go/extensions/ai-statistics/main.go
- <higress-2.2.5>：plugins/wasm-go/extensions/ai-statistics/sse_framer.go
- <higress-2.2.5>：plugins/wasm-go/extensions/ai-statistics/README.md