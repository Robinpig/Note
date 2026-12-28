## Introduction

这一页只拆 **`ai-token-ratelimit` 在 v2.2.5 里的限流实现**：配置怎么校验、9 种 key 来源怎么匹配、请求阶段多键 Lua 怎么检查、响应结束时又怎样用另一段 Lua 记账，以及“先放行、后记账”带来的并发与漏记边界。字段表仍看 [Plugin](/docs/CS/Framework/Higress/Plugin.md)；`ai-quota` 管总额配额、`cluster-key-rate-limit` 管请求次数，两者都不在本页范围。

先给六条结论：

- **`global_threshold` 与 `rule_items` 可以同时配置，规则是“全部命中的都评估、任一触发即拒绝”**：`collectMatchedRules` 按“全局规则在前、`rule_items` 数组顺序在后”汇总全部命中规则，一次多键 Lua 读完所有计数；拒绝时按这个顺序报告第一条 `current > threshold` 的规则，**不是**旧文档说的“命中第一条即停”或“两种模式互斥”。
- **请求阶段只读不预占**：检查条件是严格 `current > threshold`，`current == threshold` 仍放行；真正累加发生在响应流结束时。并发请求在计数尚未增长前可以一起通过，存在天然的 check-then-act 窗口。
- **token 只在响应流结束且有 usage 时才记账**：`tokenusage.GetTokenUsage` 从响应块里拿 `input + output`，只有 `endOfStream=true` 时才对请求阶段命中的每条规则 `INCRBY added`；流断开、上游不回 usage、被拒绝的请求都不会累加。
- **Redis key 带 `{rule_name}` hash tag**：`higress-token-ratelimit:{rule_name}:global_threshold:{window}` 与 `higress-token-ratelimit:{rule_name}:{limit_type}:{window}:{key}:{value}`；hash tag 让多键 Lua 在 Redis Cluster 落到同一 slot，但与旧版无 hash tag 的计数数据不兼容。
- **per 类型只接受 `*` 或 `regexp:...`**：`limit_by_per_header` / `per_param` / `per_consumer` / `per_cookie` 的 `limit_keys[].key` 填字面值会在配置解析阶段报错；要精确值请改用非 `per_` 变体。`limit_by_per_ip` 的限流键写在规则上（`from-header-<名>` / `from-remote-addr`），`limit_keys[].key` 填 IP 或 CIDR。
- **Redis 异常一律 fail-open**：`Eval` 同步失败直接 `ActionContinue`；回调里返回长度不匹配也只 `ResumeHttpRequest` 放行，不拦截请求。

<div style="text-align: center;">

![ai-token-ratelimit 两阶段限流](./img/higress-ai-token-ratelimit-flow.svg)

</div>

<p style="text-align: center;">图 1. ai-token-ratelimit 两阶段限流：上层是配置校验与 key 来源，中层是请求阶段多键只读检查与拒绝响应，下层是响应结束时按 usage 异步累加及并发边界。</p>

## 一、配置装配：必填、上限与窗口

`InitRedisClusterClient` 先执行：

- `redis` 对象必须存在，`redis.service_name` 非空；
- `service_port` 为 0 时：服务名以 `.static` 结尾默认 80，否则默认 6379；
- `timeout` 默认 1000ms，`username` / `password` / `database` 可选；构造 `wrapper.NewRedisClusterClient` 并同步 `Init`，`Init` 返回错误则整个配置解析失败（`Ready()` 为 false 只打日志）。

`ParseAiTokenRateLimitConfig` 再校验：

| 字段 | 规则 |
| --- | --- |
| `rule_name` | 必须存在；决定 Redis key 前缀与 hash tag |
| `global_threshold` | 与 `rule_items` 至少配一个，**可同时配**；四个时间字段任选其一，值必须为正整数，否则报错 |
| `rule_items` | 出现时不能为空数组、长度不得超过 `MaxRuleItems=10`；每条规则必须且只能按优先级识别一种 `limit_by_*` 类型，`limit_keys` 非空且每项有非空 `key` 与一个正整数时间档 |
| 重复规则 | `(limitType, key)` 相同的多条 `rule_item` 只打 warning，**仍会全部加入** `RuleItems` |
| `rejected_code` | 默认 429 |
| `rejected_msg` | 默认 `Too many requests` |

四个时间档写死在 `timeWindows` map：`token_per_second=1`、`token_per_minute=60`、`token_per_hour=3600`、`token_per_day=86400`。`parseGlobalThreshold` 与 `createConfigItemFromRate` 都是 `for range` 遍历这个 map，**如果同一个对象里同时写了多个时间档，最终取哪一个是不确定的**（map 迭代顺序随机），配置时只写一个。

`parseLimitRuleItem` 的类型判定有固定顺序：`limit_by_header` → `limit_by_param` → `limit_by_cookie` → `limit_by_per_header` → `limit_by_per_param` → `limit_by_per_cookie` → `limit_by_consumer` → `limit_by_per_consumer` → `limit_by_per_ip`；后命中的会覆盖前面已设置的 `limitType` 与 `Key`。`limit_by_consumer` / `limit_by_per_consumer` 的配置值不参与判断，`Key` 被强制设为 `x-mse-consumer`。

`initConfigItems` 对不同类型的要求：

- 非 per 的 header / param / consumer / cookie：`key` 按精确字面值处理（`ConfigType=exact`）；
- `limit_by_per_header` / `per_param` / `per_consumer` / `per_cookie`：`key == "*"` 记 `AllType`，`strings.HasPrefix(key, "regexp:")` 记 `RegexpType` 并编译正则，其他字面值**直接报错**并提示改用非 per 变体；
- `limit_by_per_ip`：`key` 用 `util.ParseIPNet` 解析成 `iptree.IPTree`，支持单 IP 与 CIDR（例如 `0.0.0.0/0` 作兜底）。

## 二、匹配：一次请求会命中哪些规则

`onHttpRequestHeaders` 先 `ctx.DisableReroute()`，再调 `collectMatchedRules`：

1. 有 `global_threshold` 就追加一条 `MatchedRule`：key 为 `fmt.Sprintf(AiTokenGlobalRateLimitFormat, ruleName, window)`；
2. 按数组顺序遍历每个 `rule_item`，调 `hitRateRuleItem`，命中则追加一条 `MatchedRule`，key 为 `fmt.Sprintf(AiTokenRateLimitFormat, ruleName, limitType, window, ruleKey, value)`；
3. 返回全部命中规则；为空时直接 `ActionContinue`，不发起任何 Redis 调用。

`hitRateRuleItem` 的取值规则：

| 类型 | 取的值 | 匹配 `limit_keys` 的方式 |
| --- | --- | --- |
| `limit_by_header` / `limit_by_per_header` | 请求头 `rule.Key` 的值，读不到则无命中 | 非 per 比 `item.Key == val`；per 类型按 `configItems` 顺序找第一条 `*` 或正则匹配项 |
| `limit_by_param` / `limit_by_per_param` | `url.Parse(ctx.Path())` 后解析 query，取 `query[rule.Key][0]`；不存在无命中 | 同上 |
| `limit_by_consumer` / `limit_by_per_consumer` | 请求头 `x-mse-consumer` | 同上 |
| `limit_by_cookie` / `limit_by_per_cookie` | 解析 `cookie` 请求头，按 `;` 拆、`TrimSpace` 后按第一个 `=` 拆、取 `key` 对应的值；不做 URL 解码 | 同上 |
| `limit_by_per_ip` | `from-header-<名>` 取该请求头值并 `TrimSpace` 后按逗号取第一段；`from-remote-addr` 取 Envoy 属性 `source.address`；再由 `util.ParseIP` 去掉 IPv4 端口或 IPv6 方括号后 `net.ParseIP` | 遍历 `configItems` 顺序，第一个包含该 IP 的 `IpNet` 生效（顺序敏感，兜底 CIDR 放最后） |

per 类型的 `findMatchingItem` 循环里还保留了一句 `if item.Key == key { return &item }`，所以如果配置能造出与动态值相等的 `item.Key` 也会命中；但 `initConfigItems` 已经拦掉了 per 类型的字面值 `key`，实际只可能通过 `*` / `regexp` 命中。

每个命中规则都转成 `MatchedRule{key, count, window}` 存进 `ctx` 的 `LimitRedisContext`，供响应阶段复用。**匹配不涉及模型、路径或路由名**，同一个插件配置下不同模型共用计数，除非配置里按请求头 / 参数把模型名拆成不同限流值。

## 三、请求阶段：多键只读检查

有命中规则时，把全部 key 与 `(threshold, window)` 对组织成一次 `EVAL`：

- `KEYS = [key1, ..., keyN]`；
- `ARGV = [threshold1, window1, threshold2, window2, ...]`；
- 脚本 `MultiKeyRequestPhaseScript` 对每个 key 执行 `GET` 与 `TTL`：
  - key 不存在 → 返回 `{threshold, 0, window}`；
  - key 存在且 `TTL < 0`（没有过期时间，异常状态）→ 把 `ttl` 当 `window` 返回；
  - 否则返回 `{threshold, tonumber(current), ttl}`。

Go 回调按 `MatchedRule` 顺序逐条检查，**第一个 `current > threshold` 的规则立即拒绝**：

- `ctx.SetUserAttribute("token_ratelimit_status", "limited")` 并 `WriteUserAttributeToLogWithKey(wrapper.AILogKey)`；
- `rejected` 调用 `proxywasm.SendHttpResponseWithDetail(cfg.RejectedCode, "ai-token-ratelimit.rejected", headers, []byte(cfg.RejectedMsg), -1)`；
- 响应头里带 `X-TokenRateLimit-Reset: <ttl 秒>`；
- 计数器名固定拼成 `route.<route>.upstream.<cluster>.model.none.consumer.<consumer>.metric.token_ratelimit_count`，其中 `route` / `cluster` 来自 Envoy 属性，`consumer` 来自请求头 `x-mse-consumer`，`model` 段**硬编码为 `none`**；
- 计算 `LimitContext{count: threshold, remaining: threshold-current, reset: ttl}`，`remaining` 在超限场景下是负数。

没有触发则 `proxywasm.ResumeHttpRequest()`。

控制流上有两个细节：

- 回调若发现 Redis 返回数组长度不等于 `n`，或某个子数组长度不等于 3，只打 error 并 `ResumeHttpRequest()`——**放行，不拦截**；
- 同步 `Eval` 调用本身返回错误时直接 `return types.ActionContinue`（同样放行）。正常发起后返回 `types.HeaderStopAllIterationAndWatermark` 等异步回调恢复请求——用的是停止迭代加水印的 action，不是 `ActionPause`。

## 四、响应阶段：流结束才累加 token

插件只注册了 `HandleHttpStreamingResponseBody`（`OnHttpStreamingBody`），没有 `ProcessResponseBody`：

1. 每个响应块先调 `tokenusage.GetTokenUsage(ctx, data)`；若 `usage.TotalToken > 0`，把 `InputToken` / `OutputToken` 分别存到 ctx 的 `tokenusage.CtxKeyInputToken` / `CtxKeyOutputToken`。多个块里只要出现过 usage 就覆盖保存；
2. **非 `endOfStream` 的块原样返回 `data`**，不暂停响应、不等待审核；
3. 到 `endOfStream=true` 时：
   - 取 `input` / `output` 两个 ctx 值，任一为 `nil` 或类型不是 `int64` → 直接返回 `data`，本次不累计；
   - 取 `LimitRedisContext`，为 `nil` 或规则为空 → 跳过累计（例如无规则命中、或请求阶段没走 Redis 分支）；
   - `added = inputToken + outputToken`；
   - 对请求阶段命中的每条规则组装 `KEYS = [key...]`、`ARGV = [threshold1, window1, added, threshold2, window2, added, ...]`，发起 `Eval(MultiKeyResponsePhaseScript, ...)`；
4. 响应脚本 `MultiKeyResponsePhaseScript` 对每个 key：
   - `current = tonumber(GET or "0")`；
   - **只有 `current <= threshold` 才 `INCRBY key added`**；
   - 若 `current == added`（即这是一个新键，刚才的 incr 结果恰好等于 added）→ `EXPIRE key window`；
   - 否则取 `TTL`，若 `TTL < 0` 再补一次 `EXPIRE key window`；
   - 若请求进来时 `current` 已大于阈值，该 key 跳过累加，保持原值到自然过期；
5. 返回值是 `#KEYS`；Redis 回包只在 debug 日志记录，`Eval` 失败只打 error 日志，不影响已发出的响应。

因此有几个结果需要明确：

- **被拒绝的请求不会进入响应阶段**，不消耗 token；流中途断开、客户端取消、上游不返回 usage 字段的响应同样不计费；
- **记账发生在响应已经流向客户端之后**，Lua 回调是异步的，客户端收完响应时 Redis 计数可能尚未更新；
- 请求阶段只判断 `current > threshold` 且不预占，**阈值检查与记账之间没有原子性**：高并发下 N 个请求都可能在存量计数低于阈值时通过，然后各自把计数加上去；这是“先放行、后结算”的设计后果，不是 Redis Lua 原子性的问题。

## 五、容易误读的源码点

| 观点 | 源码事实 |
| --- | --- |
| `global_threshold` 与 `rule_items` 互斥，只能二选一 | 两者可同时配置；`collectMatchedRules` 先放全局规则，再按数组顺序放所有命中的 `rule_item`，一次多键 Lua 全量评估 |
| 多条 `rule_items` 命中第一条即停 | 源码遍历全部 `RuleItems` 并追加所有命中项；拒绝时只是按顺序取第一条触发的规则报告，其余规则仍参与了读检查 |
| 请求通过就扣减 token | 请求阶段只做 `GET` 与 `TTL` 检查，没有任何写入；token 累加只在响应流结束且拿到 usage 时通过另一段 Lua 完成 |
| 阈值判断是 `current >= threshold` | 源码是 `current > threshold`，等于阈值仍放行；响应阶段又按 `current <= threshold` 继续累加，因此最后一次通过的请求可以把计数一次性推高到远超阈值 |
| 被拒绝的请求也会计入 token | 拒绝直接返回 HTTP 响应，不走响应流回调；不计入 |
| Redis 故障时会 fail-close 拦截 | 同步 `Eval` 失败走 `ActionContinue`；回调数组长度异常只 `ResumeHttpRequest`；响应阶段 `Eval` 失败只打日志，全程 fail-open |
| 四个时间档可以同时配在一个对象里按最严生效 | 配置解析用 `for range` 遍历 map，只返回第一个找到的时间字段；同一对象写多个时间档取哪个不确定 |
| per 类型的 `limit_keys[].key` 可以直接写精确名字 | 解析阶段只接受 `*` 或 `regexp:...`，字面值报错并提示改用非 per 变体；精确匹配要用 `limit_by_header` 等非 per 类型 |
| 逐值型规则只有一个正则能匹配 | 按 `configItems` 数组顺序取第一条命中的 `*` 或正则；`per_ip` 同理按顺序取第一个包含该 IP 的 CIDR |
| Redis key 是旧版“规则名 + 类型 + 窗口 + key 名 + 值”无 hash tag | v2.2.5 已改成 `higress-token-ratelimit:{rule_name}:...`，`{rule_name}` 是 Redis Cluster hash tag；旧计数器不兼容 |
| `limit_keys` 支持任意正则不需要前缀 | 必须写 `regexp:` 前缀；不带前缀的字面值在 per 类型直接报配置错误，带 `regexp:` 编译失败也会报错 |

## Unverified

- 插件只注册了 `ProcessStreamingResponseBody`，没有注册 `ProcessResponseBody`；非流式上游响应（普通 `application/json`）是否也会进入该回调取决于外部 `wasm-go` wrapper 的分发逻辑，本机无该 module 源码，无法静态确认；若不会进入，则非流式响应不会计 token，需实际运行核对。
- `tokenusage.GetTokenUsage` 的解析细节（支持哪些协议字段、是否从请求体估算 prompt token、流式里何时给出 usage）在外部 module `github.com/higress-group/wasm-go/pkg/tokenusage` 中，本地不可见；本页只确认其调用方式与 ctx 键。
- 响应阶段累加的异步 `Eval` 与 Envoy 响应结束 / 连接关闭的先后关系未验证；客户端收到完整响应立即关闭连接时该异步写 Redis 是否一定被执行，取决于 wrapper 的调度，需实测。
- `HeaderStopAllIterationAndWatermark` 与后续插件（如 `ai-quota` 750、`ai-cache` 800）的交互：被限流拒绝后是否还会继续执行后续插件，取决于 wasm 调度层；本页只确认它返回该 action 并在回调里 `ResumeHttpRequest` 或直接发送 HTTP 响应。
- `limit_by_per_ip` 的 `from-remote-addr` 在 IPv6 或带端口的 `source.address` 上由 `util.ParseIP` 截取，边界形态（如 `[::1]:1234`）只按字符串切分逻辑推演，未在真实 Envoy 上核对。
- 配置解析里 `InitRedisClusterClient` 同步 `Init` 失败返回错误是否阻断整个插件加载取决于 wrapper 对 `ParseConfig` 错误处理；本页按 Go 返回值语义确认会返回错误，未实测网关侧表现。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [AI Cache](/docs/CS/Framework/Higress/AI_Cache.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)

## References

- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-token-ratelimit/main.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-token-ratelimit/config/config.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-token-ratelimit/util/utils.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-token-ratelimit/README.md`