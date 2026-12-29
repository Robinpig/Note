## Introduction

这一页只拆 **`ai-quota` 在 v2.2.5 里的配额实现**：请求路径怎样分成 completion 与三个管理端点、进站余额检查与出站 token 扣减如何衔接、管理端点的鉴权与参数形态，以及“只查一次、结束时才扣”带来的并发与漏扣边界。字段速查看 [Plugin](/docs/CS/Framework/Higress/Plugin.md)；`ai-token-ratelimit` 是按窗口限速，不是总额配额，另见 [AI Token Ratelimit](/docs/CS/Framework/Higress/AI_Token_Ratelimit.md)。

先给七条结论：

- **只认 `x-mse-consumer` 请求头**：没有该头直接 401 `ai-quota.no_key`，空串 403 `ai-quota.unauthorized`；配额 key 为 `redis_key_prefix + consumer`（默认 `chat_quota:`）。
- **路径分三类**：固定前缀 `/v1/chat/completions` + `admin_path`（默认 `/quota`）下的 `/refresh`、`/delta`、裸路径分别对应刷新、增减、查询；其次才看 `enable_path_suffixes`（默认 `/v1/chat/completions`、`/v1/messages`）判定为 completion 请求；都不匹配则完全放行。
- **completion 请求不在进站扣费，只做一次余额检查**：Redis `GET` 报错、值为 null 或 `<= 0` 一律返回 **403** `Request denied by ai quota check, No quota left`；**Redis 查询失败也按无余额拒绝（fail-close）**，与 `ai-token-ratelimit` 的 fail-open 相反。
- **真正的扣减在响应结束时按 usage 做一次 `DECRBY`**：input、output 都拿到且 consumer 非空时 `total = input + output`，先置 `quotaDeducted=true` 再派发；同步派发失败会复位允许重试，异步 Redis 回调传 `nil`，Redis 侧执行错误无法感知。
- **只扣一次、可不扣、可扣成负数**：`quotaDeducted` 防重；流中断、上游不回 usage、被拒绝的请求都不扣；检查与扣减之间没有原子预占，高并发可同时通过并把余额扣成负值。
- **管理端点的请求体是表单，不是 JSON**：`/refresh` 用 `consumer=...&quota=整数` 做 `SET`（无 TTL、负数也接受），`/delta` 用 `consumer=...&value=整数`，正数 `INCRBY`、负数 `DECRBY`；查询端点只从 URL query 读 `consumer`，返回 `{"consumer":"X","quota":N}`，不存在与余额为 0 都返回 0。
- **与 `ai-statistics` 无运行时依赖**：README 与 `Plugin.md` 旧说法称需要 `ai-statistics` 提供 token 统计，源码实际通过外部 `pkg/tokenusage.GetTokenUsage` 自己解析响应 usage；插件自身不注册任何 metric，也没有审计属性。

<div style="text-align: center;">

![ai-quota 配额与扣减流程](./img/higress-ai-quota-flow.svg)

</div>

<p style="text-align: center;">图 1. ai-quota 配额与扣减流程：上层是路径识别与身份来源，中层是 completion 请求的进站余额检查、响应缓冲与流末扣减，下层是查询、刷新、增减三个管理端点。</p>

## 一、配置装配

`parseConfig` 校验与默认值：

| 字段 | 默认 / 校验 |
| --- | --- |
| `admin_consumer` | **必填**，缺失报 `missing admin_consumer in config`；所有管理端点要求 `x-mse-consumer` 等于它 |
| `admin_path` | 默认 `/quota`，实际管理路径固定加前缀 `/v1/chat/completions` + `admin_path` |
| `redis_key_prefix` | 默认 `chat_quota:`，最终 key 为 `前缀 + consumer` |
| `enable_path_suffixes` | 不配默认 `["/v1/chat/completions", "/v1/messages"]`；配了必须是数组，空白项会被丢弃；处理完为空数组报错；不是数组报错。**只影响 completion 请求识别，不影响管理接口** |
| `redis` | 对象必须存在；`service_name` 必填；`service_port` 为 0 时 `.static` 后缀默认 80，其余 6379；`timeout` 默认 1000ms；`username` / `password` / `database` 可选 |

配置阶段同步执行 `redisClient.Init(...)`，初始化错误会作为配置解析错误返回。结构体里还有一个 `credential2Name map[string]string` 与 `Consumer{Name,Credential}` 类型，但 `parseConfig` 里没有填充逻辑，属于未使用的遗留结构。

## 二、入口：路径识别与身份校验

`onHttpRequestHeaders` 的执行顺序：

1. `ctx.DisableReroute()`；
2. 读 `x-mse-consumer`：读取失败 → `deniedNoKeyAuthData()` 返回 **401**，detail `ai-quota.no_key`，body `Request denied by ai quota check. No Key Authentication information found.`；为空串 → `deniedUnauthorizedConsumer()` 返回 **403**，detail `ai-quota.unauthorized`；
3. `getOperationMode(path, adminPath, enablePathSuffixes)` 判定模式并写入 ctx 的 `chatMode` / `adminMode` / `consumer`：
   - 先拼 `fullAdminPath := "/v1/chat/completions" + adminPath`，按 `strings.HasSuffix` 依次匹配 `fullAdminPath+"/refresh"` → `ChatModeAdmin/AdminModeRefresh`，`fullAdminPath+"/delta"` → `AdminModeDelta`，`fullAdminPath` → `AdminModeQuery`；
   - 再按 `enable_path_suffixes` 顺序匹配，任一 `HasSuffix` → `ChatModeCompletion`；
   - 都不命中 → `ChatModeNone`，请求头阶段直接 `ActionContinue`。

所有判断都是**后缀匹配**，不校验路径前缀：例如 `/anything/v1/chat/completions/quota` 也会被当作管理端点；`/v1/messages` 下没有对应的管理路径（管理路径硬编码了 `/v1/chat/completions` 前缀）。

## 三、Completion 请求：进站查余额，出站扣 token

### 1. 请求头阶段：查余额（只读）

`chatMode == ChatModeCompletion` 时：

1. `ctx.DontReadRequestBody()`，不读请求体；
2. 对 `redis_key_prefix + consumer` 发起 `GET`；
3. 回调逻辑：
   - `response.Error() != nil` → `isDenied = true`；
   - `response.IsNull()` → `isDenied = true`；
   - `response.Integer() <= 0` → `isDenied = true`（非整数或字符串值经 `Integer()` 解析为 0，同样拒绝）；
   - `isDenied` 时调用 `util.SendResponse(403, "ai-quota.noquota", "text/plain", "Request denied by ai quota check, No quota left")` 直接结束请求，不转发上游；
   - 否则 `proxywasm.ResumeHttpRequest()` 放行；
4. 函数返回 `types.HeaderStopAllIterationAndWatermark` 等异步回调。

这里有三个源码细节：

- **Redis 出错按无额度拒绝**（fail-close），没有降级放行分支；
- 发起 `GET` 的同步返回值没有检查，只固定返回等待停迭代的 action——如果 wrapper 同步派发失败且不触发回调，请求可能停在暂停状态，见 Unverified；
- 进站**不做任何扣减或预占**，只比较当前余额是否 `> 0`。

### 2. 响应头：按是否流式决定缓冲

`onHttpResponseHeaders`：

- `chatMode` 不存在或不是 completion → `DontReadResponseBody()`，直接透传；
- completion 时读响应 `content-type`：
  - 不包含 `text/event-stream`（不区分大小写）→ `ctx.BufferResponseBody()` 整包缓冲，后续走 `onHttpResponseBody`；
  - 包含 `text/event-stream` → 不调用暂停接口，流式块继续流向客户端并由 `onHttpStreamingResponseBody` 逐块观察；
- 两种情况都返回 `ActionContinue`。

### 3. 响应处理：processResponseUsage

`onHttpStreamingResponseBody` 对每块调用 `processResponseUsage(ctx, config, data, endOfStream)` 后原样返回 `data`；`onHttpResponseBody` 在整包缓冲后调用 `processResponseUsage(ctx, config, data, true)` 并返回 `ActionContinue`。逻辑：

1. 若 ctx 的 `quotaDeducted` 已为 true → 直接返回（整条请求只扣一次）；
2. `chatMode` 不是 completion → 返回；
3. 调 `tokenusage.GetTokenUsage(ctx, data)`；若 `usage.TotalToken > 0`，把 `InputToken` / `OutputToken` 存到 ctx 对应键（多个块时后出现的 usage 覆盖前者）；
4. `!endOfStream` → 返回，等流结束；
5. 取 `input`、`output`（类型必须为 `int64`）与 `consumer`（非空），任一不满足 → 返回，不扣减；
6. `totalToken := int(input + output)`；
7. **先** `ctx.SetContext("quotaDeducted", true)`，再调 `config.redisClient.DecrBy(key, totalToken, nil)`；
8. 若同步 `DecrBy` 返回错误：把 `quotaDeducted` 复位为 false 并打 error 日志，允许同一请求后续回调再试；回调传的是 `nil`，Redis 侧执行报错（比如类型不是整数）不会回传到插件，状态保持已扣。

因此在 completion 模式下：

- 余额扣减发生在响应已经完整交给客户端之后（流式是最后一块到达之后），是异步补写；
- 没有 usage（例如上游协议不返回 usage 字段）、流未正常结束、请求被进站 403 拒绝，都不会扣余额；
- 只有一次扣减由 `quotaDeducted` 标记；测试覆盖了重复调用只扣一次、同步派发失败可重试。
- **检查与扣减分离且无预占**：进站只检查 `quota > 0`，响应结束才 `DECRBY`，并发请求可以同时通过检查，最终余额可以被扣成负数；下一请求看到 `<= 0` 才会被拒。

## 四、管理端点

三个端点都要求 `x-mse-consumer == admin_consumer`，否则 403 `Request denied by ai quota check. Unauthorized admin consumer.`；管理请求不受 `enable_path_suffixes` 影响，且管理端点自身不检查、也不扣减 consumer 配额。

### 1. 查询 quota（`GET` 裸路径）

`getOperationMode` 命中 `AdminModeQuery` 时直接调 `queryQuota`：

- 使用 `url.ParseQuery` 风格从 URL query 读 `consumer`，为空 → 403 `consumer can't be empty.`；
- 对 `redis_key_prefix + queryConsumer` 发起 `GET`：
  - 回调 `Error() != nil` → 503 `redis error:<err>`，detail `ai-quota.error`；
  - 回调 `IsNull()` → `quota = 0`；
  - 否则 `quota = response.Integer()`；
  - 成功用 `json.Marshal` 返回 `{"consumer":"X","quota":N}`，状态 200，content-type `application/json`，detail `ai-quota.queryquota`；
- 同步派发失败 → 503；
- 成功派发后返回 `ActionPause` 等 Redis 回调。请求体不读，参数只认 query string。

因为不存在的 key 与余额为 0 都返回 0，无法据此区分“未配置配额”和“已用完”。

### 2. 刷新 quota（`POST .../quota/refresh`）

请求头阶段命中 `AdminModeRefresh` 时，`ctx.BufferRequestBody()` 并返回 `types.HeaderStopIteration`，等 `onHttpRequestBody` 拿到整包 body 后调 `refreshQuota`：

- 回看 `chatMode` / `adminMode` / `consumer`，`adminMode` 匹配 refresh 才进入；
- 先校验 `adminConsumer == config.AdminConsumer`，不匹配 403（注意这里先 `SendResponse` 再返回 `ActionContinue`）；
- **body 按 `url.ParseQuery(body)` 解析**，要求 `Content-Type: application/x-www-form-urlencoded` 语义，例如 `consumer=consumer1&quota=10000`；JSON body 解析不出参数会落到 403；
- `consumer` 为空或 `quota` 不是整数 `Atoi` 失败 → 403 `consumer can't be empty and quota must be integer.`；
- 调 `redisClient.Set(prefix+queryConsumer, quota, callback)`：
  - 回调 `Error() != nil` → 503；
  - 回调成功 → 200，detail `ai-quota.refreshquota`，body `refresh quota successful`；
  - 同步 `Set` 返回错误 → 503，但拼错误消息时引用了 `Atoi` 的 `err`（此时必为 nil），日志/响应体里会是 `redis error:<nil>` 而不是真实错误——这是源码里的笔误；
- 同步派发成功返回 `ActionPause`。

`SET` 不带过期时间，写入后长期有效；`quota` 为负数也会被写入。

### 3. 增减 quota（`POST .../quota/delta`）

同样通过 `BufferRequestBody + HeaderStopIteration` 在 body 阶段解析表单：`consumer=consumer1&value=100`。

- `value, err := strconv.Atoi(values["value"])`；`consumer` 为空或 `err != nil` → 403 `consumer can't be empty and value must be integer.`；
- `value >= 0` → `IncrBy(prefix+queryConsumer, value, cb)`；
- `value < 0` → `DecrBy(prefix+queryConsumer, 0-value, cb)`；
- 回调错误 → 503 `redis error:<err>`；成功 → 200，detail `ai-quota.deltaquota`，body `delta quota successful`；
- 同步派发失败 → 503；成功返回 `ActionPause`。

`INCRBY` / `DECRBY` 在 key 不存在时会从 0 开始创建：正向 delta 会直接创建额度，负向 delta 会直接创建负余额（不拒绝）。

## 五、容易误读的源码点

| 观点 | 源码事实 |
| --- | --- |
| 请求进来先扣额度，再调上游 | 进站只 `GET` 判断 `quota > 0`，不预占也不扣；响应结束（流式最后一块 / 非流式缓冲完）才 `DECRBY input+output` |
| 余额耗尽前最后一个请求不会把余额扣成负数 | 检查只要求 `> 0`，扣减按实际用量，可以一次把余额扣成负数；并发下多个请求可同时通过检查 |
| 管理端点支持 JSON body | `/refresh` 与 `/delta` 都用 `url.ParseQuery(body)`，只认表单格式；`/quota` 查询只读 URL query 参数 |
| 管理路径可以挂在 `/v1/messages` 下 | 管理路径硬编码前缀 `/v1/chat/completions` + `admin_path`，`/v1/messages` 只在 `enable_path_suffixes` 中影响 completion 判定 |
| Redis 出错时放行请求 | completion 进站 `GET` 报错直接按无余额返回 403（fail-close）；查询端点 Redis 报错返回 503 |
| 需要配 `ai-statistics` 才能扣减 token | 源码直接调用 `pkg/tokenusage.GetTokenUsage` 解析响应 usage，不依赖 `ai-statistics` 或其他插件注入数据；插件自身也不上报 metric |
| 刷新 quota 的 `SET` 会带过期时间 | `Set(key, quota, cb)` 没有 TTL，永久写入；负数也会写入 |
| `/delta` 在 key 不存在时会报错 | Redis `INCRBY` / `DECRBY` 自动以 0 初始化，正数创建正余额，负数直接创建负余额 |
| 响应扣减失败会返回错误给客户端 | 响应已经返回，`DecrBy` 的异步回调为 `nil`；只有同步派发失败会复位标记并打日志，Redis 侧执行失败不可见 |
| 非流式响应不缓冲也能扣减 | 响应头对 `content-type` 不含 `text/event-stream` 的 completion 响应调用 `BufferResponseBody()`，在 `onHttpResponseBody` 中传 `endOfStream=true` 处理 |

## Unverified

- 非流式 completion 响应在响应头调用 `BufferResponseBody()` 但返回的是 `ActionContinue` 而不是 `HeaderStopIteration`；该写法在外部 `wasm-go` wrapper 里是否会真正缓冲并在 `onHttpResponseBody` 抛出，本机无 wrapper 源码，只从代码与单测（`TestOnHttpResponseHeadersSkipsNonCompletionBody` 只测了跳过路径）确认调用意图。
- 进站 `config.redisClient.Get(...)` 的同步返回值被丢弃，固定返回 `HeaderStopAllIterationAndWatermark`；若同步派发失败且回调未触发，请求是否会一直等待、或由 wrapper 超时恢复，无法静态确认。
- `tokenusage.GetTokenUsage` 支持哪些协议、是否在流式中等到带 usage 的最后一块才返回 `TotalToken > 0`，属外部 module 行为；本页只确认调用点与 ctx 键。
- `DecrBy` 异步回调为 `nil` 时，wrapper 若 Redis 返回错误（比如 key 类型不是整数）是否只打日志不遍历回调，无法从本仓确认；按代码看 `quotaDeducted` 保持 true，不会重试。
- `onHttpRequestBody` 只处理 `chatMode` 为 `Admin` 的 refresh / delta，若请求经过其他会读 body 的插件顺序或 body 超过缓冲区大小，行为取决于 Envoy 与 wrapper 的 body buffer 限制，未实测。
- 管理请求的 `admin_consumer` 校验依赖认证插件把 consumer 名写入请求头 `x-mse-consumer`；具体由哪个认证插件注入、以及路由上是否暴露管理路径，需要部署侧配置确认。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [AI Token Ratelimit](/docs/CS/Framework/Higress/AI_Token_Ratelimit.md)
- [Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)

## References

- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-quota/main.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-quota/util/http.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-quota/main_test.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-quota/README.md`