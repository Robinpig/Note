## Introduction

这一页只拆一个插件：**`ai-proxy` 在 v2.2.5 里到底怎样把 OpenAI、Anthropic、Gemini 等不同厂商的请求收成同一条 Wasm 处理链路。** 配置字段的文档口径在 [Plugin](/docs/CS/Framework/Higress/Plugin.md)，控制台侧的 AI 路由定位在 [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)；本页不重抄字段手册，只按源码顺序讲清“一次请求经过哪些回调、在哪个节点被改写、失败时谁来接手”。

先给五条结论，后文逐条拆：

- **`ai-proxy` 不是靠大量 `if provider == xxx` 分流，而是“能力接口”分派**：`Provider` 只有 `GetProviderType()` 一个基础方法，其余能力全由可选接口（`RequestHeadersHandler`、`RequestBodyHandler`、`StreamingEventHandler`、`TransformResponseBodyHandler` 等）在运行时类型断言。38 个 provider（37 个厂商 + 内部 `generic`）由 `providerInitializers` map 注册。
- **`capabilities` 是“ApiName → 真实路径”的映射表，不是“跳过转换”的开关**：多数 provider 在请求头阶段调用 `OverwriteRequestPathHeaderByCapability`；`IsSupportedAPI` 还用它判断 `/v1/messages` 是否能原生直发。是否改写 body 取决于 `protocol` 与 provider 实现了哪个接口。
- **Claude Messages 入口有自动改道**：`protocol` 非 `original`、请求 `/v1/messages` 且目标 provider 不支持原生 Anthropic（Bedrock 例外）时，`main.go` 把路径改成 `/v1/chat/completions`、apiName 改成 ChatCompletion，并在 ctx 打 `needClaudeResponseConversion`，请求体转 OpenAI、响应流再转回 Claude。
- **只有“有 body handler”或错误诊断时才会缓冲 body**：其余场景直接 `DontReadRequestBody` / `DontReadResponseBody` 透传；但一旦读请求体，上限硬编码 100MB，超限直接 413 `request_payload_too_large`。
- **`failover` 的状态不在插件内存里，而在 Envoy 的 SharedData 中**：所有 token 池、失败计数、冷却时间戳、健康检查端点、租约都以 `providerType-providerID-` 前缀做 shared key，更新用 CAS（最多重试 10 次）；配置每次更新先 `resetSharedData()`，并且只有抢到租约的 Wasm VM 才做健康检查。

<div style="text-align: center;">

![ai-proxy 请求链路与故障转移](./img/higress-ai-proxy-flow.svg)

</div>

<p style="text-align: center;">图 1. ai-proxy 请求链路与故障转移：上半是四段回调与 ApiName 分诊，下半是 SharedData 的 token 池、租约与重试边界。</p>

## 一、配置装配：activeProvider 决定这一次挂谁

入口在 `plugins/wasm-go/extensions/ai-proxy/config/config.go` 与 `main.go`。`PluginConfig` 里同时保留了两种 provider 形态：

| 字段 | 行为 |
| --- | --- |
| `providers` + `activeProviderId` | `Complete` 遍历 `providers`，用 `GetId()` 与 `activeProviderId` 匹配出 `activeProviderConfig`；`Validate` 也只校验这一个 active provider |
| 旧式单对象 `provider` | 直接作为唯一 provider 并设为 active，属于向后兼容路径 |
| `override` 规则 | `ParseOverrideConfig` 先把全局 `PluginConfig` 整体拷贝给规则，再 `FromJson → Validate → Complete`；等于“全局为底、规则字段覆盖后重新建 provider” |

`Complete` 的顺序值得记住：若没有 active provider 则 `activeProvider=nil`；否则先在 `providerInitializers` 里按 `type` 找注册项，调 `CreateProvider(*activeProviderConfig)`，最后 `providerConfig.SetApiTokensFailover(activeProvider)`。因此**配置更新不只是换字段，还会初始化 / 重置 failover 的共享状态与定时器**——后文第五节会解释这对热更新意味着什么。

`providers` 列表里其余 provider 只参与校验前的解析，不创建实例；所以 `Validate: 只校验 active provider` 不是遗漏，而是与运行时一致。

## 二、请求头阶段：先存现场、再分诊、最后才决定读不读 body

### 1. 现场保存与重入识别

`onHttpRequestHeader` 开头做三件事：

- `activeProvider == nil` 时直接 `DontReadRequestBody` + Continue，插件退化成透明旁路；
- `initContext` 把原始 `:authority` / `:path` 存进 ctx，并用 `x-higress-fallback-from` 区分首跳与 internal_redirect 重入：**只有首跳**才清掉外部伪造的 `X-HI-ORIGINAL-AUTH` 并把当前 `Authorization` 写入 ctx 的 `original_auth`；`defer saveContextsToHeaders` 再把 ctx 里的原值写回 `x-hi-original-*` 请求头传给上游；
- 设置 `DisableReroute()`，阻止后续再触发插件路由回环。

这套“原值放 ctx + 占位头写回”的设计，是后面 `basePath` / `providerDomain` 覆盖 `:authority`、`:path` 之后仍能拿原始路径做匹配的前提。

### 2. 路径到 ApiName 的两轮匹配

`getApiName(path)` 先查精确后缀表 `pathSuffixToApiName`，再走 `pathPatternToApiName` 的正则模板：

- 后缀表覆盖 OpenAI 风格 `/v1/chat/completions`、`/v1/completions`、`/v1/embeddings`、`/v1/images/*`、`/v1/audio/*`、`/v1/responses`、`/v1/videos` 等，以及 Anthropic `/v1/messages`、`/v1/messages/count_tokens`、`/v1/complete`，Cohere `/v1/rerank`、Qwen `/v1/reranks`；
- 正则模板负责带资源 ID 的路径：batch / file / video / fine-tuning 子资源，以及 Gemini 的 `generateContent` / `streamGenerateContent`。

找不到返回空串，后续直接 `DontReadRequestBody` + `DontReadResponseBody`，原样透传。

`protocol` 只有 `openai`（默认）与 `original` 两种合法值，其它值在 `ProviderConfig.Validate` 报错。当 `protocol=original` 且 provider 实现 `ApiNameHandler` 时，provider 的 `GetApiName(path.Path)` 会覆盖上表结果——原生产商自定义入口走这条。

### 3. Claude 自动改道

当 apiName 为 `anthropic/v1/messages`，但当前 provider 的 `IsSupportedAPI(AnthropicMessages)` 为 false（`isSupportedAPI` 仅 Bedrock 对 AnthropicMessages 特判为 true）时：

- 请求 `:path` 被替换为 `/v1/chat/completions`，apiName 改为 ChatCompletion；
- ctx 打标 `needClaudeResponseConversion=true`；
- 请求体在 body 阶段按 Claude→OpenAI 转换，响应体 / 响应流再逆向转回 Claude。

这条自动改道只对 `/v1/messages` 生效；`/v1/messages/count_tokens` 等路径按各自 ApiName 走默认分派。

### 4. 体量守卫与头体交接

继续往下，`onHttpRequestHeader` 的检查顺序是：

1. 移除 `Accept-Encoding`（避免上游压缩后插件无法解析 body）；
2. 有 body handler 时扫描 `Content-Length`（含重复头），超过 `defaultMaxBodyBytes = 100 * 1024 * 1024` 直接返回 413 `request_payload_too_large` + `ActionPause`；
3. provider 实现 `RequestHeadersHandler` 时选 token（`SetApiTokenInUse` / `SetAvailableApiTokens` 写 ctx）、把原 host/path 存 ctx，再调 `OnRequestHeaders`；出错只告警并继续；
4. 若“有 body 且 provider 实现 `RequestBodyHandler`”，不在此刻 Replace 头，而是清掉 `Content-Length`、`SetRequestBodyBufferLimit(100MB)`，返回 `types.HeaderStopIteration`——**把 header 改动推迟到 `OnRequestBody` 一起提交**；否则 `DontReadRequestBody` + Continue，不读请求体。

### 5. 选 token：两种模式

- `failover.enabled=true`：`SetApiTokenInUse` 改走 `GetGlobalRandomToken()`，从 shared data 里的全局可用 token 列表随机取一个；
- 否则 `GetOrSetTokenWithContext`：对带状态的 API（`Responses`、`Files`、`Batches`、`FineTuningJobs` 及其 retrieve/events/checkpoints/cancel/resume 等）且请求头带 `x-mse-consumer` 时，用 **FNV-1a hash(consumer) % len(apiTokens)** 做 consumer affinity 固定选 key；其余请求随机选。0 个 token 返回空串，1 个直接返回。

## 三、请求体阶段：三层转换按能力分派

`onHttpRequestBody` 的骨架是：

1. 若 `retryOnFailure.enabled`，先把当前 body 存进 ctx（`CtxRequestBody`）——这是后面同步重发能复用的唯一原始副本；
2. `ReplaceByCustomSettings(body)`：按配置的 `name/value/mode/overwrite` 做参数级模板替换；
3. 若 provider 是 OpenAI 协议且不是 `generic`，且 apiName 为 ChatCompletion / Completion，调 `normalizeOpenAiRequestBody`：`stream=true` 且缺少 `stream_options.include_usage` 时补 `true`（除非 `disableStreamUsageStats`）；
4. 调 `providerConfig.handleRequestBody`，出错走 `util.ErrorHandler("ai-proxy.proc_req_body_failed", ...)` 并 Continue。

`handleRequestBody` 内部按顺序完成：

| 步骤 | 机制 |
| --- | --- |
| 首字节超时 | `firstByteTimeout != 0` 且判定为流式 API 时，写请求头 `x-envoy-upstream-rq-first-byte-timeout-ms` |
| `protocol=original` | 立即 Continue，**不做任何 body 改写**（但仍可能被前一阶段改路径） |
| Claude 标记 | 先读原 `thinking.type`（缺省视作 disabled）与 `thinking.budget_tokens` 存 ctx，再 `ConvertClaudeRequestToOpenAIWithOptions` |
| 上下文整理 | `contextCleanupCommands` 清理历史消息；`mergeConsecutiveMessages` 合并连续同角色消息；非 Azure provider 把 `developer` role 改成 `system` |
| 内部字段剥离 | 走 Claude 改道且目标非 Bedrock / Claude 时，删掉 `claude_thinking`、`claude_output_config`、`claude_anthropic_beta` 以及消息内 `reasoning` / `reasoning_signature` 等内部字段 |
| 分派转换 | `TransformRequestBody` → 否则 `TransformRequestBodyHeaders`（同时改 path 与 header，如 Gemini）→ 否则默认转换：只做 `modelMapping`，用 gjson/sjson 原地替换 model；multipart 走单独的表单提取与重写 |
| 流式请求 | 默认转换在 `stream` 为真时写 `Accept: text/event-stream` 并在 ctx 记 `isStreaming` |
| 外挂上下文 | ChatCompletion 且配置了 `context` 时，`contextCache.GetContextFromFile` 成功返回 `ActionPause`，等异步拉取纯文本文件并插入消息后再继续 |

### 路径拼接与穿越保护

`handleRequestHeaders` 里有两层路径处理，容易混淆：

- `basePath`：仅在 `basePathHandling == "removePrefix"` 时 `TrimPrefix` 掉前缀；`== "prepend"` 时调 `pkg/pathutil` 的 `SafeJoin` / `ValidateWithin` 做目录穿越检查，越界直接 400 `ai-proxy.path_traversal`；
- `providerBasePath`：在 provider transform 之后再拼，如果路径尚未以该前缀开头则加上；非空 `providerDomain` 还会覆盖 `:authority`。

源码里还有一处显式 workaround：**不少 provider 的 `TransformRequestHeaders` 会无条件覆盖 path，没有判断 `IsOriginal()`**。因此当 `protocol=original` 且走了 removePrefix 时，代码在 provider transform 之后强制把去掉前缀的路径恢复回来，注释里列出了 OpenAI、vLLM、ZhipuAI、Moonshot、DeepSeek、Azure、Ollama、Claude、Groq、Grok、Baidu 等 24+ 个实现。

## 四、响应阶段：错误先给 failover，成功才谈流式转换

### 1. 响应头

`onHttpResponseHeaders` 先判断 `!wrapper.IsResponseFromUpstream()` 或 `activeProvider==nil`：是则 `DontReadResponseBody` + Continue，不处理本地生成的响应。

正常上游响应看 `:status`：

- **非 200（或读取失败）**：调 `providerConfig.OnRequestFailed(activeProvider, ctx, tokenInUse, tokens, status)`；若它返回 Continue 且配置了 `logUpstreamErrorResponseBody`、状态码 ≥ 400，则记 `upstream_error_response_status` 并 `BufferResponseBody`（上限 64KB），在 `onHttpResponseBody` 只打一条 `[upstream_error_response]` 告警日志——请求体/响应体各截断 16KB、换行转义、非 UTF-8 替换，**不做格式转换**；
- **200**：重置当前 token 的连续失败计数，然后 `TransformResponseHeaders`（provider 未实现时 `DefaultTransformResponseHeaders`：original 模式 `DontReadResponseBody`，否则删 `Content-Length`）；
- 若 provider 实现 `TransformResponseBodyHandler` / `StreamingResponseBodyHandler` / `StreamingEventHandler`，或 ctx 有 `needClaudeResponseConversion`，进入 `checkStream`：响应 `Content-Type` 含 `text/event-stream` 则流式读，否则 `BufferResponseBody`（100MB 上限）；
- 其余情况 `DontReadResponseBody`，响应直通。

### 2. 流式响应：两级转换器

`onStreamingResponseBody` 的优先级：

1. provider 实现 `StreamingResponseBodyHandler`：整块交给 `OnStreamingResponseBody(ctx, apiName, chunk, isLastChunk)`；
2. 否则若实现 `StreamingEventHandler`：`ExtractStreamingEvents(ctx, chunk)` 把 chunk 拆成 SSE 事件，逐事件调 `OnStreamingEvent`；返回 nil 或空则保留原始 `RawEvent`，非空用输出事件的 `ToHttpString()` 拼；`IsEndData()` 的事件原样写出；
3. 之后若开启 `promoteThinkingOnEmpty`，做流式 thinking 剥离 / 缓冲，最后 chunk 把缓存的 reasoning flush 成 content；
4. 若有 `needClaudeResponseConversion`，用保存在 ctx 的 `claudeConverter`（`*provider.ClaudeToOpenAIConverter`）跨 chunk 把 OpenAI 流式响应转回 Claude 事件格式。

没有自定义 handler 但需要 Claude 转换或 thinking 提升时，同样先 `ExtractStreamingEvents` 重组事件再处理。

### 3. 非流式响应体

`onHttpResponseBody` 顺序更短：`TransformResponseBodyHandler.TransformResponseBody` → `PromoteThinkingOnEmptyResponse` → 需要时 `ConvertOpenAIResponseToClaude` → `provider.ReplaceResponseBody` 写回。

## 五、failover 与 retry：SharedData、租约与换 key 重发

### 1. 共享状态与 CAS

`failover` 和 `retry` 的字段都在 `ProviderConfig` 里，但运行状态全部落在 `proxywasm` 的 SharedData（跨 Wasm VM 共享，作用域是当前 Envoy 进程内的共享数据槽）。key 统一由 `initVariable` 拼成 `providerType-providerID-<name>`，包括：

| key 后缀 | 存什么 |
| --- | --- |
| `apiTokens` / `unavailableApiTokens` | 全局可用 / 不可用 token 列表 |
| `apiTokenRequestFailureCount` / `apiTokenRequestSuccessCount` | token → 失败 / 成功计数 |
| `apiTokenUnavailableSince` | token → 被摘除时间戳（冷却恢复用） |
| `requestHostAndPath` | 最后一次失败请求的 `host / path / cluster`，给健康检查复用 |
| `vmLease` | `Lease{vmID, timestamp}` 单 VM 租约 |

所有列表与 map 的修改都是“读 → 改 → 带 CAS 写回”，CAS mismatch 最多重试 `casMaxRetries = 10` 次。

### 2. 判失败、摘 token 与恢复

`handleUnavailableApiToken`：当 `failureCount + 1 >= failureThreshold`（默认 3）：

- 从 `apiTokens` 移除、加入 `unavailableApiTokens`；
- 清零失败计数；
- 配了 `cooldownDuration` 则写 `unavailableSince = now`；
- `setHealthCheckEndpoint` 从 Envoy 属性取 `cluster_name`，连同 ctx 里的原 host/path 写进 `requestHostAndPath`。

恢复有两条独立路径，**不需要同时配**（`Validate` 要求 `healthCheckModel` 与 `cooldownDuration` 至少一个非空）：

- **冷却恢复**：定时 tick 里对每个不可用 token 看 `now - unavailableSince >= cooldownDuration`，到点就移回可用列表、清时间戳与失败计数；
- **主动探活**：`healthCheckModel` 非空时，对仍不可用的 token，用 `generateRequestHeadersAndBody` 取上次请求的 cluster/host/path 和 chat completion body，经 `transformRequestHeadersAndBody` 用当前待测 token 重新签名，通过独立的 `wrapper.NewClusterClient` 发 POST `https://<:authority><:path>`，超时 `healthCheckTimeout`（默认 5000ms）；返回 200 才调 `handleAvailableApiToken`。

`failoverOnStatus` 默认 `["4.*","5.*"]`，用正则匹配状态码字符串。

### 3. 单 VM 租约

`SetApiTokensFailover` 在启用时生成 `vmID` 并 `wrapper.RegisterTickFunc(healthCheckInterval, ...)`。每次 tick 只有在 `tryAcquireOrRenewLease(vmID)` 为真时才做恢复与健康检查：

- SharedData 里没有租约 → 用 CAS 写入自己 + 当前时间；
- 租约持有者就是自己 → 续期写回；
- 租约时间戳距今超过 60s → 抢占，改写为自己；
- 否则什么也不做，等过期。

也就是说，多副本时每个网关 Pod 可能各有多个 Wasm VM，但**同一个 provider 的健康检查只有拿到租约的那个 VM 执行**；健康检查发出的请求数与不可用 token 数成正比，不随副本数线性放大。

### 4. 配置热更新的副作用

`SetApiTokensFailover` 每次被调用第一句就是 `resetSharedData()`：把租约、token 列表、失败/成功计数、不可用时间戳、健康检查端点全部写空。这意味着**只要 `ai-proxy` 的 WasmPlugin 配置或 override 规则发生更新，所有 token 的 failover 状态会归零重来**——刚被判死的 token 也会立刻回到可用池，所有 Pod 重新竞争租约。排障时看到“改完配置后坏 key 又被用了一次”属于预期行为。

### 5. retryOnFailure：换 token 同步重发

`OnRequestFailed` 里，若 `retryOnFailure.enabled` 且状态码命中 `retryOnStatus`（默认 `["4.*","5.*"]`），调 `retryFailedRequest`：

1. 新建 `wrapper.NewClusterClient(wrapper.RouteCluster{})`；
2. 把 `apiTokens` 列表里刚失败的 token 移除，随机选一个剩余 token（`GetRandomToken`）；
3. 用 ctx 里保存的原 body、原 `content-type: application/json`、原 `:authority` / `:path` 重新走一遍 `transformRequestHeadersAndBody`，在回调里重建 header/body 变换；
4. 重试成功（200）时，用同一套 provider 响应转换函数把重试响应头/体变换后 `proxywasm.SendHttpResponse(200, ...)` 直接回给客户端；仍失败则 `retryCount` 递增，未超过 `maxRetries`（默认 1）继续，超过则 `ResumeHttpResponse` 让原失败响应继续返回；
5. 首次触发时返回 `types.HeaderStopAllIterationAndWatermark`，让 Envoy 水位停在响应头阶段，等异步重试结果。

需要注意源码与文档口径的一处差异：**`retryOnFailure` 的代码里没有显式判断“是否流式请求”**。`isNotStreamingResponse` 辅助函数在 `failover.go` 定义后没有任何调用点；重试的触发口径是响应头阶段返回非 200，此时 SSE 尚未开始。文档写“仅支持非流式”可能指重试只覆盖响应头失败、不覆盖流中途失败，但是否还有插件外部限制，见 Unverified。

## 六、容易误读的源码点

| 观点 | 源码事实 |
| --- | --- |
| `capabilities` 配了就绕过重写直接透传 | `capabilities` 是 `ApiName → path` 映射；provider 用它覆盖 `:path`，`IsSupportedAPI` 用它判断是否能原生处理 `/v1/messages`。是否转换 body 仍看 `protocol` 与 provider 实现的接口 |
| `failover` 必须配 `healthCheckModel` | `Validate` 只要求 `healthCheckModel` 或 `cooldownDuration` 二者至少一个；只配冷却时间就不发探活请求 |
| `failover` 摘 token 靠失败状态码计数在插件本地 | 计数在 SharedData 中跨 VM 共享，CAS 写回；每个成功 200 会调用 `ResetApiTokenRequestFailureCount` 清零 |
| 每次请求都会读 body | 只有 provider 实现 `RequestBodyHandler` 才 `StopIteration` 读 body；否则 `DontReadRequestBody`。`onHttpRequestBody` 读上限 100MB 是硬编码常量 |
| `providerBasePath` / `basePath` 是一回事 | `basePath` 可 removePrefix / prepend，prepend 走安全路径校验；`providerBasePath` 仅在前缀缺失时简单拼接；`providerDomain` 单独覆盖 `:authority` |
| `failover` 与 `retryOnFailure` 都换 token | `failover` 是长期健康管理（失败计数、冷却、探活、共享状态）；`retryOnFailure` 是单请求同步重发，且从当前请求看到的 `apiTokens` 列表里换一个 token |

## Unverified

- `github.com/higress-group/wasm-go`（wrapper SDK）与 `proxy-wasm-go-sdk` 不在主仓，`SetCtx` / `ParseOverrideConfig` / `RegisterTickFunc` / `HeaderStopIteration` / `HeaderStopAllIterationAndWatermark` / `SendHttpResponse` / `ResumeHttpResponse` 在底层 proxy-wasm 的具体语义，依赖上游实现，本页只按插件源码调用方式描述。
- `SharedData` 的跨 Wasm VM 共享范围（是单 Worker 线程内的 Wasm 实例组，还是同 Envoy 进程内全部 VM）取决于 Wasm SDK 的 host 实现；本页按插件注释与键前缀设计写成“跨 VM 共享”，未在独立集群中做多副本实验验证。
- 健康检查请求 `https://<:authority><:path>` 走 `wrapper.NewClusterClient(TargetCluster{Cluster: ...})` 的 URI 拼接与证书校验行为不可在主仓核实；`healthCheckClient` 是包级变量，多 provider 并发时是否互相覆盖同一客户端也取决于 wrapper 对 cluster client 的复用语义。
- `contextCache` 的异步文件拉取超时、失败重试与插入消息格式本页只确认了 `ActionPause` 与调用入口，未展开 `provider/context.go` 全部逻辑。
- `provider.ProviderConfig` 的后半字段（`basePath`、`customSettings` 的完整映射矩阵、`reasoningContentMode`、`promptCacheRetention`、`bedrockPromptCachePointPositions` 等）本页只在与流程相关处提及，未逐个做默认值核对；以 `config.go` 与各 provider 实现为准。
- 文档站口径与源码的 `retryOnFailure` 流式限制差异（见第五节第 5 点）未在真实网关上复现确认；本页只确认 `isNotStreamingResponse` 在主仓无调用点。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)

## References

- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-proxy/main.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-proxy/config/config.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-proxy/provider/provider.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-proxy/provider/failover.go`、`retry.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-proxy/provider/openai.go`、`claude.go`、`context.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-proxy/util/http.go`、`pkg/pathutil`