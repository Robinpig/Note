## Introduction

这一页只拆 **`ai-load-balancer` 在 v2.2.5 里的五种选路策略**：两个 cluster 策略怎么改请求头、三个 endpoint 策略怎么在读 body 后覆盖上游主机、Redis Lua 和进程内指标各自算的是什么。字段速查与插件优先级仍在 [Plugin](/docs/CS/Framework/Higress/Plugin.md)，模型级负载均衡与集群级 `higress.io/load-balance` 注解的边界见该页的 NOTE。

先给五条结论，后文逐条拆：

- **入口只有两层**：`lb_type` 缺省是 `endpoint`，可选 `endpoint_metrics` / `global_least_request` / `prefix_cache`；`lb_type=cluster` 可选 `cluster_metrics` / `cluster_hash`。cluster 策略只往请求头写 `cluster_header`（默认 `x-higress-target-cluster`）并由上游路由按头选服务；endpoint 策略在读请求体后调用 `proxywasm.SetUpstreamOverrideHost(host)` 直接覆盖上游主机地址。
- **endpoint 策略必须先返回 `HeaderStopIteration`**：因为要等 `OnRequestBody` 拿到 `model`（`endpoint_metrics`）或 `messages`（`prefix_cache`）才能算；`endpoint_metrics` 的响应侧还直接 `DontReadResponseBody()`，不读响应体。
- **`endpoint_metrics` 的默认 `metric_policy=default` 是移植自 gateway-api-inference-extension 的过滤树，且本插件把 `Critical` 写死为 true**：因此“可丢弃请求 / 资源不足直接 drop”分支在插件里永远走不到；所有请求都按 critical 路径走 LoRA 亲和与最少排队 / KV 过滤。
- **`total_rate_limit` 与 `endpoint_metrics.rate_limit` 方向不同**：`endpoint_metrics` 的 `rate_limit` 是**进程内滑动窗口的占比阈值**，默认 1.0 时 `currentRate > 1.0` 恒不成立、永远不会溢出；要真正限速必须配小于 1 的值（或配合下游默认 LB 限制）。`cluster_metrics` 的 `rate_limit` 是按请求占比选择候选服务的过滤条件。
- **两个 Redis endpoint 策略共用同一个 hash key 格式**：`global_least_request` 与 `prefix_cache` 都用 `higress:global_least_request_table:{route}:{cluster}` 记录在途计数；`prefix_cache` 额外用哈希链 key 存“前缀 → host”映射。请求结束时都在 `HandleHttpStreamDone` 里 `HINCRBY -1`，请求中途取消或没走到结束回调就不会回减。

<div style="text-align: center;">

![ai-load-balancer 五种策略](./img/higress-ai-lb-policies.svg)

</div>

<p style="text-align: center;">图 1. ai-load-balancer 五种策略：上层是 cluster 改头与 endpoint 覆盖主机两条入口，中层是 vLLM 指标过滤与进程内滑动窗口，下层是 Redis Lua 选主与 cluster_metrics 统计口径。</p>

## 一、入口分发与两种输出方式

`main.go` 的 `parseConfig`：

| 配置 | 实例化 | 失败表现 |
| --- | --- | --- |
| `lb_type` 为空 | 当作 `endpoint` | — |
| `lb_policy=endpoint_metrics` 或兼容名 `metrics_based` | `endpoint_metrics.NewMetricsEndpointLoadBalancer` | 无错误路径；配置缺失走默认值 |
| `lb_policy=global_least_request` | 需 `serviceFQDN` 与 `servicePort` 非空，否则报 `invalid redis service config` | 插件配置解析失败 |
| `lb_policy=prefix_cache` | 同上校验 Redis 配置 | 插件配置解析失败 |
| `lb_policy=cluster_metrics` | 需 `service_list` 非空，`mode` 不校验 | 未知 `mode` 不报错，运行时随机选 service |
| `lb_policy=cluster_hash` | `clusters` 必须非空数组、每项 `cluster` 非空、`weight > 0` 且权重和恰好 100 | 校验失败 |
| 其它 `lb_policy` | 报 `lb_policy ... is not supported` | 插件配置解析失败；`endpoint` 分支的报错字符串拼写为 `lb_psolicy` |

所有策略都实现了同一个 `LoadBalancer` 接口的六个回调：`HandleHttpRequestHeaders`、`HandleHttpRequestBody`、`HandleHttpResponseHeaders`、`HandleHttpStreamingResponseBody`、`HandleHttpResponseBody`、`HandleHttpStreamDone`。一个请求走完之后才在 `HandleHttpStreamDone` 里做计数回收。

- **cluster 策略**：在请求头阶段直接 `ReplaceHttpRequestHeader(cluster_header, service)` 并返回 `Continue`，把决定权交给上层按该请求头路由到对应 cluster；不改上游具体主机。
- **endpoint 策略**：三个策略的请求头回调都固定返回 `types.HeaderStopIteration`，等 `HandleHttpRequestBody` 拿 body 后调用 `proxywasm.SetUpstreamOverrideHost([]byte(host))` 再 `ResumeHttpRequest()`（JSON body 处理中返回 `ActionPause` 时）或 `Continue`。

## 二、endpoint_metrics：vLLM 指标解析与过滤树

### 1. 数据获取与回退

`HandleHttpRequestBody` 里：

1. 从 body 取 `model`，不存在就 `Continue`——此时没有任何 `SetUpstreamOverrideHost`，交由 Envoy 默认 LB 兜底；
2. `proxywasm.GetUpstreamHosts()` 取全部主机，过滤 `health_status == "Healthy"`，取每台主机信息里的 `metrics` 字段（Prometheus 文本）；
3. 对每台主机用 `expfmt.TextParser` 解析，再交给 `vllm.PromToPodMetrics`：
   - `vllm:num_requests_running` → `RunningQueueSize`
   - `vllm:num_requests_waiting` → `WaitingQueueSize`
   - `vllm:gpu_cache_usage_perc` → `KVCacheUsagePercent`
   - `vllm:lora_requests_info` → 取多条 series 中 gauge 值（时间戳）最大的最新一条，从标签 `running_lora_adapters`（逗号分隔）与 `max_lora` 解析 `ActiveModels` / `MaxActiveModels`；
4. 只要任一主机在某个必需指标上解析报错，`GetScheduler` 返回错误，`HandleHttpRequestBody` 直接 `Continue` 回退默认 LB——**指标缺失时不是“按 0 处理”，而是整次调度跳过**。

### 2. 三种 metric_policy

`metric_policy` 缺省为 `default`（常量，非空时按 `least` / `most` 走自定义指标）。`target_metric` 非空时，`PromToPodMetrics` 只读该指标的 gauge 值放进 `UserSelectedMetric`，不再填充默认的排队 / KV / LoRA 字段。

- **`least` / `most`**：对所有主机取 `MetricValue` 的 min 与 max，桶宽 = `(max - min) / pod数`；`least` 保留 `[min, min+桶宽]`，`most` 保留 `[max-桶宽, max]`，最后在候选里 `rand.Intn` 随机选一个。
- **`default`**：走 `scheduling.defaultFilter` 的过滤链。`filter.Filter` 的语义是：当前层成功且有结果就传**当前过滤结果**给 `nextOnSuccess`；失败或结果为空就传**上一层原始 pod 全集**给 `nextOnFailure`；`nextOnSuccessOrFailure` 无论成败都走。
  - 入口 `criticalRequestPredicate`：但 `HandleHttpRequestBody` 构造 `LLMRequest` 时把 `Critical: true` 写死，所以恒成功，直接进入 `lowLatencyFilter`；
  - `lowLatencyFilter`：先筛 `WaitingQueueSize < 50`；有结果则做 `loRAAffinityPredicate`（请求模型已在 `ActiveModels` 中），失败则 `canAcceptNewLoraPredicate`（已加载数 < `MaxActiveModels`）；两条路最后都汇入 `queueAndKVCacheFilter`；
  - `lowLatencyFilter` 失败（没有 pod 排队低于 50）则走 `queueLoRAAndKVCacheFilter`：最少排队分桶 → `lowLoRACostPredicate`（已加载该模型或还有空槽）→ 最少 KV cache 分桶；
  - `leastQueuingFilterFunc` / `leastKVCacheFilterFunc` 不是只取最小值，而是取 `[min, min + (max-min)/n]` 这个第一区间内的全部 pod，目的注释说给下一层留更多候选；
  - `sheddableRequestFilter` 与 `drop request` 只在 `Critical=false` 时才会进入，本插件里不可达。

`Schedule` 最后在过滤结果中随机挑一个 pod。

### 3. 进程内滑动窗口限速

选中 `finalAddress` 后，`endpoint_metrics` 用 `utils.SlidingWindow[string]` 记录最近请求落在哪台主机（`maxSize` 默认 100 即 `window_size`，窗口 `window_seconds` 默认 60 秒），计算该主机占比 `currentRate = count(finalAddress) / windowSize`：

- 若 `currentRate > maxRate` 且存在其他健康主机：改为在 `otherHosts` 中随机选一个；
- 然后 `Push` 最终选中的主机并 `SetUpstreamOverrideHost`。

这套窗口在插件实例内存里，不写 Redis、不跨网关副本，也因此 `rate_limit` 默认 1.0 时占比最多是 1.0，`>` 判断永远不成立；配出小于 1 的值才会触发溢出（例如 0.5 表示单 pod 占比超过一半就换随机其他主机）。

## 三、global_least_request：Redis 全局最小在途数

配置需 `serviceFQDN`、`servicePort`、`username`、`password`、`timeout`（默认 3000ms）、`database`、`maxRequestCount`、`cleanInterval`（单位分钟，默认 60；内部乘 60 转秒）、`enableDetailLog`（默认 true）。

`HandleHttpRequestBody` 执行：

1. 从 Envoy 属性取 `route_name` 与 `cluster_name`，任一为空就记 `error=true` 并 `Continue`，不覆盖 host；
2. `GetUpstreamHosts()` 过滤 Healthy 得到候选；没有健康主机也放弃；
3. 随机预选一个 `hostSelected` 作为初值，组装 KEYS 调 `redisClient.Eval(RedisLua, ...)`；
4. Lua 遍历所有 healthy host 的 hash 计数 `HGET`（缺省 0），选最小者；相等时用 `math.randomseed(UnixMicro)` 加蓄水池随机算法打破平局——**不是确定性轮询**；
5. 对选中 host `HINCRBY + 1`，并回传新计数；`enableDetailLog` 为 true 时顺带 `HMGET` 全部计数拼日志；
6. 清理：`current_time = floor(seed / 1e6)` 得秒级时间，距 `last_clean_time` 超过 `cleanInterval` 时，把 hash 里不在当前 KEYS[8..]（包含 healthy + 不健康全部主机）中的字段 `HDEL`，并写回 `last_clean_time`；
7. 回调收到 `[host, new_count]`：
   - `maxRequestCount > 0` 且 `new_count > maxRequestCount`：立即 `HINCRBY -1` 回滚并直接返回 **429**，body 为 `Exceeded maximum request limit from ai-load-balancer.`；
   - 未超限则 `SetUpstreamOverrideHost(hostSelected)`，记 `host_selected` 到 ctx，`ResumeHttpRequest()`；
   - Redis 报错 / 返回值格式异常 / `SetUpstreamOverrideHost` 失败：记 `error=true` 并 `ResumeHttpRequest()` 回退默认 LB；
8. 同步 `Eval` 调用本身失败时记 error 并 `Continue`；否则返回 `ActionPause` 等异步回调。

请求结束的 `HandleHttpStreamDone`：只有 `error` 不为 true、`host_selected` 非空时才 `HINCRBY -1`。如果请求在响应完成前被客户端断开或未触发结束回调，这个 +1 不会回减；`cleanInterval` 的清理只删字段，不修正当前在途计数。

## 四、prefix_cache：按轮次哈希链复用前缀

配置只需 Redis 连接信息与 `redisKeyTTL`（默认 1800 秒；单位秒）。

### 1. Go 侧：按 user 轮次切段做 SHA1

`HandleHttpRequestBody` 读 `messages` 数组，对每条消息要求 `role` 与 `content` 都存在，否则记 `error=true` 并 `Continue` 放弃。遍历时按顺序拼 `role:content`：

- 遇到 `role == "user"` 或最后一条消息时，对当前累计字符串算一次 `SHA1`（大写十六进制），把结果作为一个 ARGV，并清空累计串；
- `messages` 为空或没有切出任何段，直接 `Continue` 回退默认 LB；
- 健康主机列表同样来自 `GetUpstreamHosts()` 的 `health_status == "Healthy"`；随机挑一台作为 `defaultHost`。

因此 ARGV 是“每一轮对话块的 SHA1”，不是单条消息的 SHA1，也不是 token 级前缀。

### 2. Lua 侧：XOR 累积成树路径

Redis Lua 的 key 约定：

- `KEYS[1]`：`redisKeyTTL`
- `KEYS[2]`：`higress:global_least_request_table:{route}:{cluster}`（与 `global_least_request` 同格式，存各 host 在途计数）
- `KEYS[3]`：`defaultHost`
- `KEYS[4..]`：所有健康 host

算法：

1. **查最长已有前缀**：从 `index=1` 起把 ARGV 逐个做 `hex_xor` 累积出 `current_key`；`EXISTS current_key` 为 1 时取出 `GET` 的 host：
   - 若 host 不在 healthy 列表里，立即 `break`（停止继续往下匹配），此时 `target` 保持为空、`index` 停在断点处；
   - 否则 `target = host`，`EXPIRE key ttl` 刷新该节点，`index++` 继续向后；
   - 只要有一个节点的 `EXISTS` 为 0 就 break，`index` 为该段下标。
2. **前缀未命中或断链**：进入“global least request”兜底：
   - `target = default_target`；若 hash 里已存在 `default_target` 的计数，则遍历 `KEYS[4..]` 中有 `HEXISTS` 的 host，取计数最小者，相等用 `randomBool()` 随机替换；
   - 若 `default_target` 在 hash 里没有字段（首次或未出现过），直接以它为 target，不比较其他 host。
3. **计数**：对 target `HINCRBY + 1`。
4. **补全后缀**：从断点 `index` 起继续把剩余 ARGV 与 `key` 做 `hex_xor`，逐个 `SET key target`、`EXPIRE key ttl`；即把新请求路径上缺失的节点写成当前选中 host。
5. 返回 `target`；Go 回调 `SetUpstreamOverrideHost` 并记 `host_selected`，最后 `defer ResumeHttpRequest()`。

`HandleHttpStreamDone` 同样只在无 error 且有 `host_selected` 时对 hash 做 `HINCRBY -1`。与 `global_least_request` 不同的是：

- `prefix_cache` 没有 `maxRequestCount` 与 429 限流；
- 它的在途计数 hash 与 `global_least_request` **共用同一 key 格式**，所以同 route / cluster 同时使用两种策略会共享一份计数器；
- 前缀节点 key 直接是累积 XOR 后的 SHA1 十六进制串，TTL 到期整条路径一起过期，命中路径会续期；没有去重或主动失效接口。

## 五、cluster_metrics：四种 cluster 级模式

所有模式在 `HandleHttpRequestHeaders` 完成：设 `request_start`，按 `service_list` 先随机预选一个候选，按 `mode` 分支计算，最后 `applySelectedService` 做 `ReplaceHttpRequestHeader(cluster_header, candidate)`、`ctx` 记录、`ServiceRequestOngoing[candidate]++`、`ServiceRequestCount[candidate]++`，返回 Continue。

### 1. 公共统计

- `ServiceRequestOngoing` / `ServiceRequestCount` 是插件实例内 map，后者只增不减，用来算 `requestRate = 该服务累计请求数 / 全部服务累计请求数`。
- `FirstTokenLatencyRequests` 与 `TotalLatencyRequests` 是每服务一个容量 `queue_size` 默认 100 的 `FixedQueue` 环形队列，满时覆盖最旧样本；`getServiceTTFT` / `getServiceTotalRT` 取队列算术平均，没有样本时返回 0。
- 成功 / 失败判定只看响应头 `:status` 是否等于 `"200"`：捕获在 `HandleHttpResponseHeaders` 存 `statusCode`。
- TTFT 在 `HandleHttpStreamingResponseBody` 的第一次回调记录：`duration = now - request_start`；若状态非 200，则先对所有服务取平均 TTFT 的最大值，把 `duration` 提到至少这么大，再乘 2 作为惩罚。总耗时在 `HandleHttpStreamDone` 记录：同样对非 200 取各服务平均总耗时最大值后乘 2。TTFT 记录后设 `ttft_recorded` 标记避免重复。
- `HandleHttpResponseBody` 是空实现（只 `Continue`），非流式响应是否也走 streaming 回调由 wrapper 决定，见 Unverified。

### 2. 三种简单模式

| mode | 计算 |
| --- | --- |
| `LeastBusy` | 从随机候选开始遍历 `ServiceRequestOngoing`（map 迭代顺序随机）：若候选的 `requestRate >= rate_limit`（默认 1.0）则无条件切到当前遍历到的服务；否则若该服务在途数更小且其 `requestRate < rate_limit`，切到该服务 |
| `LeastFirstTokenLatency` | 同结构遍历 `ServiceList`：候选 `requestRate >= rate_limit` 就切到当前服务；否则若当前服务平均 TTFT 更低且其 `requestRate < rate_limit` 则切换 |
| `LeastTotalLatency` | 同上，换成平均总耗时队列 |
| 其他（含未识别字符串） | `switch` 不进任何 case，保留随机候选，直接 `applySelectedService` |

两个细节：`LeastBusy` 的第一个分支只看“候选是否超过 rate_limit”，**不检查接管者自己的 rate_limit**；三种模式在没有样本时延迟为 0，新服务天然占优。

### 3. AdaptiveScore

开关与默认值：`ewma_beta=0.5`、`p2c_choices=2`、`ttft_weight=0.7`、`total_latency_weight=0.3`、`error_penalty=3.0`、`failure_cooldown_ms=30000`、`metrics_missing_policy=least_busy`（非法值回落 `least_busy`）、`global_inflight_enabled=false`、`global_inflight_key_prefix=higress:adaptive_score_inflight`、`global_inflight_timeout=3000`（同时用作 Redis 初始化超时）、`global_inflight_key_ttl=1800`。

1. **候选过滤** `adaptiveCandidateServices(now)`：
   - 先按 `getRequestRate(svc) < rate_limit` 留一组；若一个都没有则退回全量 `ServiceList`；
   - 再排除 `CooldownUntilUnixMs > now` 的服务；若全部在冷却中也退回上一组（保证总有候选）。
2. **P2C 采样**：候选数 ≤ p2c_choices 时全取；否则随机抽不重复的 `p2c_choices` 个。
3. **单服务打分** `adaptiveScore`：
   - `inflight = ServiceRequestOngoing[svc] + 1`；若在冷却期内再 `+ (ConsecutiveErrors + 1)`；
   - 没有任何延迟样本且 `metrics_missing_policy=least_busy` → 直接返回 `inflight`；
   - `ttft` 没有样本时回退 `EWMATotalRT`，`totalRT` 没有样本时回退 `EWMATTFT`；
   - `latencyScore = ttft_weight * sqrt(ttft+1) + total_latency_weight * sqrt(totalRT+1)`；
   - `errorRate = ErrorCount / (SuccessCount + ErrorCount)`；`reliabilityPenalty = 1 + error_penalty * errorRate`；
   - 返回 `latencyScore * inflight * reliabilityPenalty`。
4. **EWMA 与错误**：`updateEWMA(old, sample, initialized)` 是 `beta*old + (1-beta)*sample`，首次直接取 sample；`recordAdaptiveTTFT` 在首次响应块更新 TTFT EWMA；`recordAdaptiveTotalRT` 在请求结束更新总 RT EWMA，失败时 `ErrorCount++`、`ConsecutiveErrors++`、把 `CooldownUntilUnixMs` 设为 `now + failure_cooldown_ms`；成功时 `SuccessCount++` 并把 `ConsecutiveErrors` 清零。**`ErrorCount` 是累计值、不随时间窗口衰减**，与 `Plugin.md` 里“只使用实例生命周期累计值”的记录一致。
5. **打分结果使用**：本地模式直接 `selectLowestScore(candidates)`（同分保持先出现者）后 `selectLocalAdaptiveScore`；开启全局 inflight 且 Redis 客户端 ready 时走 `selectGlobalAdaptiveScore`：
   - Go 侧先 `sampleAdaptiveCandidates` 再算每个候选的本地 `adaptiveScore`，组装 KEYS 调 Lua；
   - Lua 对每个候选 `score = local_score * (global_inflight + 1)`，同样用 `math.randomseed(UnixMicro)` + 蓄水池随机打破平局；对选中服务 `HINCRBY + 1`，`global_inflight_key_ttl > 0` 时刷新 `EXPIRE`，返回 `[selected, new_count, selected_score]`；
   - 回调里若返回值不在 `service_list`，先对 Redis 计数 `HINCRBY -1` 回滚再回退本地选择；Lua 报错 / 结果格式不合法 / 调用失败都回退本地 `selectAdaptiveScore` 并 `ResumeHttpRequest()`；
   - 成功时写 ctx `global_inflight_selected=true` 与 `global_inflight_key`；`HandleHttpStreamDone` 时若标记为真再对全局 key `HINCRBY -1`。
   - Redis key 为 `{prefix}:{route_name}:{mode}`；`initGlobalInflightRedis` 初始化失败只打日志并把 `redisClient` 置空，**不让插件配置失败**，运行时自动走本地打分。

`AdaptiveScore` 的响应头、响应体回调与简单模式相同，失败惩罚逻辑共用。

## 六、cluster_hash：权重槽位一致性哈希

`cluster_hash` 配置：

- `hash_header` 默认 `x-mse-consumer`，`cluster_header` 默认 `x-higress-target-cluster`；
- `clusters` 每个元素 `{cluster, weight}`：`cluster` 非空、`weight > 0`，且**所有 weight 之和必须恰好等于 100**，否则 `NewClusterHashLoadBalancer` 返回错误，插件配置解析失败；
- 初始化时把权重直接展开成固定长度 100 的 `slots` 数组（按配置顺序重复写入，故同一权重下不同配置顺序也影响槽位分布）。

`HandleHttpRequestHeaders`：

1. 读取 `hash_header`；缺失或为空直接 `SendHttpResponse(403, nil, "hash header required")` 并 `ActionPause`，**硬失败不降级**；
2. 对 header 值做 `fnv.New32a` 哈希，`index = h.Sum32() % 100`，取 `slots[index]`；
3. `ReplaceHttpRequestHeader(cluster_header, cluster)`；写头失败返回 500 `internal error` 并 `ActionPause`；
4. 其余回调全部空实现，不管 body / 响应 / 流。

与 `cluster_metrics` 不同，`cluster_hash` 不维护任何计数或统计，只负责稳定映射。

## 七、容易误读的源码点

| 观点 | 源码事实 |
| --- | --- |
| `endpoint_metrics.rate_limit` 默认 1 表示“单 pod 最多 100% 流量”，超了会分流 | `currentRate` 是窗口内占比，最大 1.0；判断是严格 `>`，默认 1.0 下永不溢流。只有配 `<1` 的值才生效，而且窗口是进程内内存，不跨副本 |
| `endpoint_metrics` 的默认策略会丢弃 shedable 请求 | 插件把 `Critical` 硬编码为 true，只会进 `lowLatencyFilter`；`drop request` 分支不可达 |
| `prefix_cache` 按 token 前缀匹配 KV Cache | Go 侧按消息块（遇到 user 或最后一条）拼 `role:content` 做 SHA1，Lua 对段哈希做 XOR 链；是轮次级哈希链，不是 token 序列，也不是语义相似 |
| `prefix_cache` 与 `global_least_request` 各自独立计数 | 两者共用 `higress:global_least_request_table:{route}:{cluster}` hash key；`prefix_cache` 的 fallback 也读写同一份计数 |
| `AdaptiveScore` 的失败率有滑动窗口 | `ErrorCount` / `SuccessCount` 是实例生命周期累计值，不随时间衰减；只有 `CooldownUntilUnixMs` 和 `ConsecutiveErrors` 在成功时重置 |
| `AdaptiveScore` 在 Redis 异常时会报错阻断请求 | `initGlobalInflightRedis` 失败只打日志并允许插件运行；运行时 Redis 失败自动回退本地打分，不阻断 |
| `cluster_metrics` 的 `LeastBusy` 会严格避开高请求占比服务 | 兜底分支在候选 `requestRate >= rate_limit` 时无条件切到当前遍历到的服务，不校验接管者自己的占比 |
| `cluster_metrics` 的未知 mode 会报错 | 配置阶段不校验 mode，未知值保留随机候选直接应用，等价随机选服务 |
| `cluster_hash` 权重和可以不是 100 | 校验必须恰好等于 100；不满足直接插件配置失败，请求缺 `hash_header` 返回 403 |

## Unverified

- `HandleHttpStreamingResponseBody` 对非流式响应是否也会被 wrapper 调用（从而记录 TTFT）；本页只确认 `cluster_metrics` 仅在 streaming 回调里记录 TTFT、`HandleHttpResponseBody` 为空实现，依赖 `wasm-go` 的 `ProcessStreamingResponseBody` / `ProcessResponseBody` 分发语义，未在独立网关验证。
- `SetUpstreamOverrideHost` 在 `HeaderStopIteration` 后由 `ResumeHttpRequest` 生效的时序、以及覆盖具体 endpoint 后与 Envoy 重试策略的交互，来自插件注释与调用方式，未抓 Envoy 配置包验证。
- `proxywasm.GetUpstreamHosts()` 返回的主机信息里 `metrics` 字段具体格式与抓取频率由 Envoy / Istio 控制面决定；本页确认插件假定其值为 Prometheus 文本，并逐指标解析。没有验证“主机 `metrics` 为空串”与“某指标缺失”在各 vLLM 版本下的实际差别。
- `vllm:lora_requests_info` 在无 LoRA 的 vLLM 部署上是否始终存在未实测；插件在该指标 family 缺失时会让 `PromToPodMetrics` 返回错误，进而整次 `endpoint_metrics` 调度跳过，这一点只从静态代码确认。
- Redis Lua 在 Redis Cluster 模式下的 KEYS 跨槽行为（`global_least_request` 把 route/cluster/host 全放 KEYS 且多个 key 混用；`prefix_cache` 的 XOR key 也动态生成）未验证是否满足 Redis Cluster 同槽约束，部署到 Cluster 版 Redis 前需单独确认。
- `global_least_request` 的 `enableDetailLog` 明细日志与 Lua 清理时间的秒级换算（`UnixMicro / 1e6`）只按源码阅读，未在真实 Redis 中观察清理触发与字段残留。
- `cluster_metrics` 的全局 inflight key `{prefix}:{route_name}:{mode}` 在多副本间共享计数；但其候选采样与 `adaptiveScore` 仍在各自插件实例内计算，各副本对“本地 score”的视图不同，实际全局均衡效果未实测。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Plugin](/docs/CS/Framework/Higress/Plugin.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)
- [AI Cache](/docs/CS/Framework/Higress/AI_Cache.md)

## References

- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/main.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/cluster_hash/lb_policy.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/cluster_metrics/lb_policy.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/endpoint_metrics/lb_policy.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/endpoint_metrics/scheduling/scheduler.go`、`filter.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/endpoint_metrics/backend/vllm/metrics.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/global_least_request/lb_policy.go`、`rate_limit.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/prefix_cache/lb_policy.go`
- <higress-2.2.5>：`plugins/wasm-go/extensions/ai-load-balancer/utils/sliding_window.go`、`queue.go`、`utils.go`