## Introduction

这一页只拆 **`ai-security-guard` 在 v2.2.5 里的内容安全链路**：请求与响应各自怎样取文本、怎样分段、SSE 流式响应如何攒批、风险等级和分维度动作如何判定、拒绝响应有哪三种外壳、以及出错时何时 fail-open。插件字段速查仍在 [Plugin](/docs/CS/Framework/Higress/Plugin.md)；`ai-data-masking` 是另一个独立插件，不在本页范围。

先给六条结论：

- **默认什么都不审**：`checkRequest` 与 `checkResponse` 不配置时都是 false，请求头和响应头阶段直接 `DontReadRequestBody` / `DontReadResponseBody` 跳过，插件挂上去也不会拦截任何流量。
- **只有两种 action 真正生效**：`TextModerationPlus`（默认，只支持 `apiType=text_generation`）和 `MultiModalGuard` / `MultiModalGuardForBase64`（按 `apiType` 分 `text_generation`、`image_generation`、`mcp`、`embedding`，再按 `providerType` 分 `openai`、`qwen`、`comfyui`）。未知 action 在回调里只打 warning 后放行。
- **文本按长度分段、串行送检**：每段最多 1800 个字符（按 byte 下标 `content[contentIndex:contentIndex+1800]` 切），每段单独发一次阿里云内容安全请求，只有前一段判定通过才会继续下一段；任一段命中就立即拒绝。
- **流式响应不会被“转成非流式”**：`content-type` 含 `text/event-stream` 时调用 `NeedPauseStreamingResponse`，原始 SSE 块进 `BufferQueue`，攒批、送检通过后用 `InjectEncodedDataToFilterChain` 原样注入，拒绝时则注入 OpenAI 格式的拒绝 chunk；只有非流式才 `BufferResponseBody` 整包暂停。
- **`mask` 脱敏只在 MultiModalGuard 里有效，而且只对 `sensitiveData` 维度有效**：其他维度配了 `mask` 会被 `enforceMaskBoundary` 降级成 `block`；`TextModerationPlus` 的判定函数只返回通过 / 拒绝两种结果，没有 mask 分支，也没有 audit 只记录不拦截的分支。
- **出错默认 fail-open**：审核服务 HTTP 非 200、响应体 `Code != 200`、JSON 反序列化失败、请求发不出去、拒绝体构造失败，都会记 `safecheck_status=...error` 或 `build_fallback_pass` 后恢复请求 / 响应透传，而不是拦截。

<div style="text-align: center;">

![ai-security-guard 审核链路](./img/higress-ai-security-guard-flow.svg)

</div>

<p style="text-align: center;">图 1. ai-security-guard 审核链路：上层是配置入口与两段开关，中层是请求分段送检与响应流式攒批，下层是多模态维度动作优先级与拒绝响应格式。</p>

## 一、配置装配：action、apiType、providerType

`config.Parse` 必填校验只有四项：`serviceName`、`servicePort`、`serviceHost`、`accessKey`、`secretKey`（后两项任一为空都报 `invalid AK/SK config`）。其余通过 `SetDefaultValues` 先铺默认值，再读用户显式字段覆盖。

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `action` | `TextModerationPlus` | 另两个值 `MultiModalGuard`、`MultiModalGuardForBase64`；`MultiModalGuardForBase64` 作为图片检查子 Action 发往内容安全服务 |
| `apiType` | `text_generation` | MultiModalGuard 下还支持 `image_generation`、`mcp`、`embedding`；TextModerationPlus 只处理 `text_generation`，其他 apiType 在响应侧会打 error 并放行 |
| `providerType` | `openai` | 仅 `image_generation` 分支使用，支持 `openai`、`qwen` |
| `checkRequest` / `checkResponse` | `false` | 任一为 false 就在对应阶段头回调里 `DontReadRequestBody` / `DontReadResponseBody` |
| `requestCheckService` | `llm_query_moderation` | MultiModalGuard 下默认是 `query_security_check`（文本输入）、`img_query_security_check`（图片输入） |
| `responseCheckService` | `llm_response_moderation` | MultiModalGuard 下默认是 `response_security_check` |
| `requestContentJsonPath` | `messages.@reverse.0.content` | `@reverse` 由 `resolveJsonPath` 转成具体下标供 sjson 修改 |
| `responseContentJsonPath` | `choices.0.message.content` | 非流式主路径 |
| `responseStreamContentJsonPath` | `choices.0.delta.content` | 流式主路径 |
| `responseContentFallbackJsonPaths` | `choices.0.message.content`、`content.#(type=="text")#.text` | 主路径取不到内容时依次尝试；与主路径重复的会被去重 |
| `responseStreamContentFallbackJsonPaths` | `choices.0.delta.content`、`delta.text` | 同上，用于流式 |
| `riskLevelBar` | `high` | 总风险阈值，等级 `max=4 / high=3 / medium=2 / low=1 / none=0`，敏感数据是 `s4..s1/s0` |
| `contentModerationLevelBar` 等分维度阈值 | 全部 `max`，`sensitiveDataLevelBar` 为 `S4` | 只对 `MultiModalGuard` 生效；非 MultiModalGuard 配了分维度动作字段会打 warning 并被忽略 |
| `riskAction` | `block` | 仅允许 `block` / `mask`，其他值解析失败 |
| `protocol` | 非 original | `protocol=original` 时拒绝响应返回原始 JSON 壳 |
| `openAIDenyResponseFormat` | `legacy` | 只允许 `legacy` / `structured`，且只允许全局配置——写在 `consumerRiskLevel` 里会报错 |
| `timeout` | `2000` ms | 调内容安全服务的超时 |
| `bufferLimit` | `1000` | 既用作流式队列触发阈值（按队列条目数），又用作单次送检文本的 rune 长度上限 |
| `denyCode` | `200` | 拒绝响应的 HTTP 状态码，源码常量 `DefaultDenyCode=200` |
| `denyMessage` | 空字符串（渲染时回退 `很抱歉，我无法回答您的问题`） | `ResolveDenyMessage` 兜底 |
| `RiskAction` 之外还有 `checkRequestImage` | false | 字段存在，本页未逐条追踪其全部使用点，见 Unverified |

三种按 consumer 维度覆盖的配置列表结构相同，`name` + `matchType`（`exact` / `prefix` / `regexp`，编译成 `Matcher`）：

- `consumerRequestCheckService`：按 consumer 覆盖 `requestCheckService`、`requestImageCheckService`；
- `consumerResponseCheckService`：覆盖 `responseCheckService`、`responseImageCheckService`；
- `consumerRiskLevel`：按 consumer 覆盖 `riskLevelBar`、六个分维度阈值、`riskAction`、六个分维度动作；**首条匹配即生效**（`getMatchedConsumerRiskRule` 顺序遍历后直接 return），不按“最具体匹配”。匹配不到的消费方使用全局值。

## 二、请求审核：取文本、分段、串行送检

`main.go` 在 `OnHttpRequestHeaders`：

1. 读取请求头 `x-mse-consumer` 存入 ctx（后续按 consumer 选检测服务与阈值）；
2. `ctx.DisableReroute()`；
3. `checkRequest=false` 时调用 `DontReadRequestBody` 并继续；否则等待 `OnHttpRequestBody`。

`TextModerationPlus`（以及 MultiModalGuard 的文本分支共用 `common/text` 逻辑）在 `HandleTextGenerationRequestBody`：

1. 用 `gjson.GetBytes(body, config.RequestContentJsonPath).String()` 取文本（默认请求最后一条 message 的 `content`）；字符串为空直接 `ActionContinue`；
2. 生成 20 个十六进制字符的 `sessionID`（`GenerateHexID(20)` 生成 10 字节随机数转 hex），同一请求的多段共用；
3. `singleCall` 每次按 `contentIndex + 1800` 截一段；**这里用的是 byte 索引**，中文多字节字符可能被截在字符边界中间，见 Unverified；
4. 对每段调 `common.GenerateRequestForText` 构造阿里云内容安全请求并发 `Post`；
5. 回调校验 `statusCode == 200` 且响应 JSON 里 `Code == 200`，再 `json.Unmarshal` 成 `cfg.Response`；
6. `IsRiskLevelAcceptable` 为 true 且还有剩余文本时递归 `singleCall()`；全部通过后写 `safecheck_status="request pass"` 并 `ResumeHttpRequest()`；
7. 任意一段不通过则 `SendDenyResponse` 直接拒绝、`DontReadResponseBody`、计数器 `ai_sec_request_deny +1`，不转发上游；`safecheck_status` 写成源码拼写 **`reqeust deny`**（不是笔误转述，源码就是 `reqeust deny`，消费日志的规则要按此匹配）。

同步 `Post` 返回错误（发不出去）时 `MarkGuardrailRequestError` 并 `ResumeHttpRequest`，走 fail-open。请求阶段返回 `ActionPause` 等异步回调。

### 阿里云内容安全请求怎么签

`lvwang/common/request_builder.go` 实现 `ACS3-HMAC-SHA256`：

- 方法固定 `POST`，路径 `/`，`x-acs-version: 2022-03-02`，`x-acs-action` 为 `TextModerationPlus`（文本）或 `MultiModalGuardForBase64`（图片 base64）；
- `x-acs-date` 用当前 UTC 时间按 RFC3339 格式化，`x-acs-signature-nonce` 是随机 UUID；
- 查询串里只放 `Service`（检测服务名，如 `llm_query_moderation`）；
- 文本请求体是 `application/x-www-form-urlencoded`，字段 `ServiceParameters` 是一段 JSON 字符串 `{content, sessionId, requestFrom:"CIPFrom/AIGateway"}`；图片请求则 `ServiceParameters` 带 `imageUrls`，base64 图片放表单字段 `ImageBase64Str`；
- 规范化请求串顺序为 `method\ncanonicalUri\ncanonicalQueryString\ncanonicalHeaders\nsignedHeaders\nsha256(body)`，参与签名的头是 `host`、`content-type` 与所有 `x-acs-*`（小写排序）；所以 `content-type` 和请求体必须参与签名，改字段要同步重算 body 长度与 `x-acs-content-sha256`；
- 签名是 `hex(HMAC-SHA256(SK, "ACS3-HMAC-SHA256\n" + sha256(canonicalRequest)))`，`Authorization` 格式 `ACS3-HMAC-SHA256 Credential=<AK>,SignedHeaders=<...>,Signature=<...>`；配了 `securityToken` 时追加头 `x-acs-security-token`。

图片分支由 `image/openai.go`、`image/qwen.go` 以及多模态文本里提取出的 `image_url` 共用，分别决定传 `imgUrl` 还是拆出 `imgBase64` 走 `ImageBase64Str`。

## 三、响应审核：整包 vs 流式攒批

### 1. 响应头分叉

`HandleTextGenerationResponseHeader`：

- 读响应 `content-type`；初始化四个 ctx 状态：`end_of_stream_received=false`、`during_call=false`、`risk_detected=false`、`response_start_time`，以及两个去重后的 fallback 路径表；
- 若 `content-type` 包含 `text/event-stream`：`NeedPauseStreamingResponse()` 并返回 `Continue`，后续走 `OnHttpStreamingResponseBody`；
- 否则 `BufferResponseBody()` 并返回 `HeaderStopIteration`，后续走 `OnHttpResponseBody`。

`main.go` 的 `onHttpResponseHeaders` 还在更外层先判 `:status`：**状态非 200 且 `apiType != embedding` 时跳过整个响应审核**；embedding 特意放行非 200，因为要检查错误体里的 `error.message`。

### 2. 非流式响应

`HandleTextGenerationResponseBody`：

- `content-type` 含 `event-stream` 时，用 `ExtractMessageFromStreamingBody` 按 `\n\n` 拆 SSE 事件后拼 `delta.content`，取不到再走 `autoExtractStreamingResponseFromSSE`；否则取 `choices.0.message.content`，取不到再按 fallback 路径依次试（`content.#(type=="text")#.text` 这类数组结果会被拼接成字符串）；
- 内容为空则 `ActionContinue` 放行；
- 非空则按 1800 byte 分段串行审核，与请求阶段同构；全部通过时 `safecheck_status="response pass"` 并 `ResumeHttpResponse()`；命中则 `SendDenyResponse` 返回拒绝响应。

### 3. 流式响应：按 SSE 事件入队，按队列阈值或流结束触发

`HandleTextGenerationStreamingResponseBody` 是这一页最绕的一段，按源码顺序拆：

1. 若 `risk_detected` 已为 true（已经拒绝过），只在 `endOfStream` 时 `ResumeHttpResponse()`，否则直接返回空切片丢弃后续上游 chunk；
2. 否则把本块 `data` 先 `wrapper.UnifySSEChunk`（统一不同换行/换块形态），按空行拆分为 SSE 事件，**保留每段末尾 `\n\n` 分隔符**（最后一段只有原块本来带尾部空行时才补），逐段 `ctx.PushBuffer`；
3. 设 `end_of_stream_received = endOfStream`；
4. 若当前没有在飞请求（`during_call=false`）就调 `singleCall`。

`singleCall` 的触发条件是 **`BufferQueueSize() >= bufferLimit` 或 `end_of_stream_received`**：注意前者统计的是队列里 SSE 块的数量（默认 1000 块），不是字数；后者保证流结束时残留内容一定被送检。满足后：

- 从队列头循环 `PopBuffer`，把弹出的原始块另存进局部 `bufferQueue`（用于通过时原样注入）；
- 对每块按 `responseStreamContentJsonPath` 取文本，取不到则 `autoExtractStreamingResponseContent`（兼容裸 JSON 与 `data:` 行，多行 `data:` 用 `\n` 拼，`[DONE]` 直接跳过）；
- 累加文本，直到累计 rune 数 ≥ `bufferLimit`（默认 1000）为止——所以一次送检通常包含多个 SSE 块，最多约 1000 个字符；
- 文本仍为空时替换成字面量 `[empty content]` 再送检，源码注释解释是兼容 `reasoning_content` 或 toolcall 这类某块没有 `content` 的流；
- 置 `during_call=true`，用当前 `responseCheckService` 发请求，记录一个 response 阶段的 submission event。

回调：

- **通过**：`CompleteGuardrailSubmissionEvent(..., pass)`、写日志；把 `bufferQueue` 里保存的原始 SSE 块拼起来 `proxywasm.InjectEncodedDataToFilterChain(bytes.Join(bufferQueue...), endStream)`；`endStream = end_of_stream_received && BufferQueueSize()==0`；清空 `bufferQueue`，若未到流结束则 `during_call=false` 再 `singleCall()` 处理下一批；返回值仍是空切片，因为数据已经手动注入；
- **拒绝**：`BuildOpenAIDenyData(config, response, consumer, true)` 生成两个 SSE chunk（内容为 denyMessage + `finish_reason=stop` 的结束 chunk，structured 模式还带 `x_higress_guardrail`）追加 `data: [DONE]`，`InjectEncodedDataToFilterChain(jsonData, true)` 直接结束流；置 `risk_detected=true`；计数器 `ai_sec_response_deny +1`；`safecheck_status="response deny"`；之后上游再来的块都被丢弃；
- **拒绝体构造失败**：fail-open 注入原缓冲、置 `safecheck_status="build_fallback_pass"`、计数器 `ai_sec_response_deny_buildfail +1`、仍写 riskLabel / riskWords；如果流没结束就继续处理下一批；
- **审核服务出错 / 非 200 / 解析失败**：`MarkGuardrailResponseError` 记 `response error`；只有 `end_of_stream_received` 时才 `ResumeHttpResponse()`，并清 `during_call=false`——**注意这条错误分支没有把 `bufferQueue` 注入过滤链**，见 Unverified。

## 四、风险判定：总阈值 vs 分维度动作

`EvaluateRisk` 按 `action` 分两条路径。

### 1. TextModerationPlus：只比总风险等级

只比较 `LevelToInt(data.RiskLevel) < LevelToInt(config.GetRiskLevelBar(consumer))`，小于阈值放行，否则 `RiskBlock`。没有分维度判定，也不返回 `RiskMask`；**尽管配置里能写 `riskAction=mask`，在 TextModerationPlus 路径下它不参与判定**。

### 2. MultiModalGuard：顶层闸门 + 逐 Detail

`evaluateRiskMultiModal` 顺序：

1. 顶层兼容闸门：`RiskLevel >= contentModerationLevelBar` 或 `AttackLevel >= promptAttackLevelBar` → 直接 `RiskBlock`；
2. 遍历 `data.Detail[]`，每个 Detail 有 `Type`、`Level`、`Suggestion` 等字段：
   - **阈值**：按 `Type` 选对应分维度阈值，默认全是 `max`（最严格），敏感数据默认 `S4`；`detailExceedsThreshold` 用 `>=` 比较，未知 `Type` 恒为 false；
   - **动作** `ResolveRiskActionByType` 按五级优先级解析：`consumer 分维度` → `consumer 全局 riskAction` → `全局分维度`（如 `sensitiveDataAction`）→ `全局 riskAction` → 默认 `block`；
   - **mask 边界**：`enforceMaskBoundary` 规定 `mask` 只在 `detail.Type == "sensitiveData"` 时保留，其他维度即使配置成 `mask` 也降级为 `block` 并打 warning；
   - **是否拦截**：动作是 `block` 时超阈值就返回 `RiskBlock`；动作是 `mask` 时只有 `detail.Suggestion != "mask"` 才可能拦，只有 `Suggestion == "mask"` 且超阈值才标记 `hasMask=true`；循环里出现任何 block 直接短路；
3. 循环结束有 `hasMask` 返回 `RiskMask`，否则 `RiskPass`。

### 3. Mask 如何真正改文本

只有 MultiModalGuard 会消费 `RiskMask`：

- `ExtractDesensitization(data)` 在 `Detail[]` 里找第一条 `Type=sensitiveData && Suggestion=mask`，取 `Result[0].Ext.Desensitization` 作为替换文本；为空则走拒绝兜底；
- `utils.ReplaceJsonFieldTextContent` 处理两种 content 形态：
  - **字符串 content**：sjson 直接覆盖；覆盖后若值没变且 body 字节完全相同会返回错误，交给调用方转拒绝；
  - **数组 content（多模态）**：只改 `type=="text"` 的项，`image_url` 等原样保留；只有一个文本项时全部塞进该项；多个文本项按原始文本 rune 数占比把脱敏文本切开分给各项，最后一项吃掉剩余部分（比例计算是整数除法，总长 0 时按项数均分）；
- 请求阶段替换成功则用新 body 继续送上游；响应阶段替换后注入回客户端；替换报错或脱敏文本为空时按 `SendFallbackDenyResponse` 拒绝（带空 `blockedDetails`）。

## 五、拒绝响应长什么样

`SendDenyResponse` 三个分支：

| 条件 | 返回体 |
| --- | --- |
| `protocol=original` | `{code, denyMessage, blockedDetails:[{type,level}]}`，`content-type: application/json`，状态码 `denyCode` |
| 非 original 且 `legacy` | OpenAI `chat.completion` 外壳，`choices[0].message.content` 是一段 JSON 字符串，里面包着 `{code, denyMessage, blockedDetails}`；流式则是两个 `chat.completion.chunk` + `data: [DONE]` |
| 非 original 且 `structured` | OpenAI 外壳，`choices[0].x_higress_guardrail` 放 `{code, denyMessage(必填), blockedDetails}` 对象；`code` 取 `denyCode` 而不是内容安全服务的返回码；流式末尾 chunk 同样挂 `x_higress_guardrail` |

- 模型名固定 `from-security-guard`；`id` 是 `chatcmpl-` + 29 位随机字母数字；`created` 用当前秒级时间戳（注释说明 openai-python 要求该字段非空）；
- `finish_reason` 固定 `"stop"` 而不是 `content_filter`（源码注释说明是为了兼容 LangChain / LiteLLM / SDK 把 stop 当正常结束；拦截信号放在 `x_higress_guardrail` 或 content 里）；
- `blockedDetails` 来自 `GetUnacceptableDetail`：再次按维度动作和阈值过滤 Detail；如果按维度没筛出任何项但顶层 `RiskLevel` / `AttackLevel` 超阈值，会补一条合成 Detail（`type=contentModeration` 或 `promptAttack`，level 取顶层等级），保证真实拦截时数组不为空；
- `denyMessage` 为空时用 `ResolveDenyMessage` 回退 `很抱歉，我无法回答您的问题`；
- `denyCode` 默认 200，所以用 HTTP 状态码区分“正常回答”和“安全拒绝”会漏判，要看响应体模板或 `x_higress_guardrail` / 审计字段。

## 六、审计字段、日志与计数器

每段送检都会在 ctx 上追加一条 `GuardrailSubmissionEvent`（`safecheck_requests` 数组）：`phase`（request / response）、`modality`（text / image / mcp）、`result`（pass / deny / mask / error），成功时从响应体 `RequestId` 补 `requestId`；同时维护 `safecheck_request_ids`（全部有效 RequestId）和 `safecheck_request_id`（最后一个）。`WriteGuardrailLog` 把当前 user attributes 写入 `wrapper.AILogKey`。

关键 user attribute：

| 字段 | 说明 |
| --- | --- |
| `safecheck_request_rt` / `safecheck_response_rt` | 从请求开始或响应头开始到判定 / 出错的毫秒耗时 |
| `safecheck_status` | 请求阶段：`request pass`、`reqeust deny`（源码拼写）、`request error`；响应阶段：`response pass`、`response deny`、`response error`、`build_fallback_pass` |
| `safecheck_riskLabel` / `safecheck_riskWords` | 取 `data.Result[0]` 的 `Label` / `RiskWords`，只有存在 Result 时才写 |

计数器通过 `IncrementCounter` 动态 `DefineCounterMetric`：`ai_sec_request_deny`、`ai_sec_response_deny`、`ai_sec_response_deny_buildfail`。

## 七、容易误读的源码点

| 观点 | 源码事实 |
| --- | --- |
| 插件只有“检查 + 拒绝”，不支持脱敏 | v2.2.5 的 `riskAction` 与六个分维度动作都支持 `mask`；但只有 MultiModalGuard 会返回 `RiskMask` 并执行替换，且 `mask` 只对 `sensitiveData` 维度有效，其他维度配置 `mask` 会被降级为 `block`；TextModerationPlus 路径不消费 `riskAction=mask` |
| 有 block / mask / audit 三种处置 | 源码里没有 audit 动作；只有 block / mask 两种配置值，处置结果（pass / mask / block）与是否拦截在三层里各算一次 |
| 开启 `checkResponse` 会把流式响应变成非流式 | 对 `text/event-stream` 调用的是 `NeedPauseStreamingResponse` + `InjectEncodedDataToFilterChain`，仍然是逐块 SSE；只有非流式才整包 `BufferResponseBody` + `HeaderStopIteration` |
| 默认 `denyMessage` 是“阿里云内容安全的建议回答” | `DefaultDenyMessage` 是 `很抱歉，我无法回答您的问题`；`ResolveDenyMessage` 在配置为空时回退到它 |
| 流式每次攒满 1000 个字符才触发送检 | 外层触发看 `BufferQueueSize() >= bufferLimit`，即**队列里 SSE 块的数量**达到 1000 或流结束；一次拼文本时再以累计 rune 数 ≥ bufferLimit 截断，两处阈值是同一个配置但单位不同 |
| 请求阶段按 1800 个字符切段 | 切法是 `content[contentIndex:contentIndex+1800]` 的 byte 下标切片，不是 rune 切片；多字节字符可能落在一段边界被切开 |
| 多模态文本脱敏时整个 content 数组被替换 | `ReplaceJsonFieldTextContent` 只改 `type=="text"` 的项并保留 `image_url` 等项；多个文本项按原长度比例拆分脱敏文本，最后一段吃剩余 |
| 审核服务返回错误会被拦截（fail-close） | 请求和响应两侧在发送失败、HTTP 非 200、`Code != 200`、反序列化失败、拒绝体构造失败时都走恢复 / 透传的 fail-open 分支，只记 `error` 或 `build_fallback_pass` |
| `openAIDenyResponseFormat` 可以按 consumer 配 | 在 `consumerRiskLevel` 里写该字段会被 `Parse` 直接拒绝（报 `must be configured at plugin global scope`） |

## Unverified

- 流式响应审核出错分支（`MarkGuardrailResponseError`）里没有把已 `Pop` 出的 `bufferQueue` 注入回过滤链，只清 `during_call` 并等流结束时 `ResumeHttpResponse`；这些块是否会在 Envoy 缓冲区里被后续重放或直接丢失，源码层面无法确认，需要在真实网关抓包验证。
- `singleCall` 外层触发用 `BufferQueueSize()` 计数、内层用 rune 长度截断，`BufferQueueSize()` 的 SDK 实现（是“块数”还是“字节数”）来自外部 `wasm-go` wrapper，本机无该 module 源码；本页按调用名 `PushBuffer` / `PopBuffer` 与队列语义推定为块数。
- `checkRequestImage` 字段在配置结构体中存在，但本页未逐条追踪 `MultiModalGuard` 图片路径里它的全部使用条件；图片分支中 `openai.go` / `qwen.go` 对 `image_url`、base64 数据的提取细节也仅按 `GenerateRequestForImage` 的入参确认。
- `mcp`（`lvwang/multi_modal_guard/mcp`）与 `embedding` 分支的请求体提取、流式 MCP 事件攒批和错误体 `error.message` 检查未在本页展开；本页只确认它们按 `apiType` 分发以及接口存在。
- 顶层闸门用 `contentModerationLevelBar` / `promptAttackLevelBar` 判 `RiskLevel` / `AttackLevel`，而 `Detail` 维度判定与 `GetUnacceptableDetail` 的兜底合成使用同一组阈值；阿里云内容安全实际返回中 `RiskLevel` 与 `Detail[].Level` 的取值分布未在真实响应上核对。
- `config.Parse` 对 `consumerRequestCheckService` / `consumerResponseCheckService` / `consumerRiskLevel` 的 `regexp` 用 `regexp.MustCompile`，非法正则会在解析配置时 panic 还是被 wrapper 捕获转错误，取决于 wasm-go 的 `ParseConfig` 恢复机制，未验证。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)
- [AI Proxy](/docs/CS/Framework/Higress/AI_Proxy.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)

## References

- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-security-guard/main.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-security-guard/config/config.go`、`config/ai_log.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-security-guard/lvwang/text_moderation_plus/handler.go`、`lvwang/text_moderation_plus/text/openai.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-security-guard/lvwang/common/text/openai.go`、`lvwang/common/request_builder.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-security-guard/lvwang/multi_modal_guard/handler.go`、`lvwang/multi_modal_guard/text/openai.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-security-guard/utils/utils.go`