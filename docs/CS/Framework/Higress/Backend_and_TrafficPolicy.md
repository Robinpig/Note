## Introduction

上一条路由最终要落到某个（或某几个）上游：`HTTPRoute.Route[]` 里的每个 destination 决定"发到哪个 host / 端口 / subset、权重多少"，而 `DestinationRule` 决定"到这些 host 的负载均衡、HTTP2 升级和 TLS 怎么做"。在 Higress v2.2.5 的 Ingress 翻译层，这两件事由**同一条注解链拆出的两条互不依赖的分支**完成，但很多配置直觉会把它们混在一起：

- **正常 `backend.service`**：路由目标只来自 K8s Service 的 FQDN 与端口，`higress.io/destination` **不会**替换或追加目标；该注解在这条路上唯一还可能影响的是把 `WeightSum` 写进 `route.WeightTotal`，从而改变灰度权重归一的分母。
- **`backend.resource` + `higress.io/destination`**：真正的多目标入口在这里。每行一条 `[weight%] [http://|https://]host[:port] [subset]`，按行解析成 `HTTPRouteDestination`，scheme 只作用于当前行。
- **DestinationRule 不由路由目标生成，而由注解能力触发器决定**：Ingress 的 `NeedTrafficPolicy()` 只在 `UpstreamTLS != nil`、`LoadBalance != nil`、`Destination.HasBackendProtocols()` 之一成立时启动 `ConvertTrafficPolicy`，且只有 `upstreamTLS`、`loadBalance` 两个 Handler 真正写 `TrafficPolicy`。
- **同一 Service 同一端口只认最早创建的 Ingress**：转换前按 `SortIngressByCreationTime` 升序排列，`Service2TrafficPolicy` 的 key 已存在就跳过。

<div style="text-align: center;">

![后端目标与 DestinationRule：两条后端来源与一张策略表](./img/higress-backend-traffic-policy.svg)

</div>

<p style="text-align: center;">图 1. 后端目标与 DestinationRule：两条后端来源与一张策略表：左列是 route.Route 的两种产出分支，右列是 DestinationRule 的闸门、Handler 与合并规则；两条链共用注解模型但互不读取对方结果。</p>

前置的路由排序与灰度合并见 [Route Matching and Merging](/docs/CS/Framework/Higress/Route_Matching_and_Merging.md)，服务来源与 `McpBridge` 注册中心见 [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)，注解 Handler 的分工总表见 [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md)。本页以 `pkg/ingress/kube/ingressv1/controller.go`、`pkg/ingress/config/ingress_config.go`、`pkg/ingress/kube/annotations/destination.go`、`loadbalance.go`、`upstreamtls.go` 及 `registry/` 下的 DR 产出代码为准。

## 一、route.Route 的两种产出

`ConvertHTTPRoute` 对每条 path 调用 `backendToRouteDestination(&httpPath.Backend, cfg.Namespace, builder, destinationConfig)`，分支只看 `backend.Service` 是否为 nil：

```go
if backend == nil || (backend.Service == nil && backend.Resource == nil) {
    return nil, common.InvalidBackendService
}
if backend.Service == nil {
    if config != nil {
        return config.McpDestination, common.Normal
    }
    return nil, common.InvalidBackendService
}
// 否则走 backend.Service 分支：FQDN + 端口 + Weight 100
```

### 正常 Service：FQDN + 端口，固定权重 100

`backend.Service != nil` 时：

1. 端口取 `service.Port.Number`（大于 0 直接使用）；否则走 `resolveNamedPort`，到 `ServiceLister` 取同名 Service，遍历 `Spec.Ports` 找 `Name` 相同的端口。
2. 命名端口解析失败返回事件 `PortNameResolveError`，路由不进 `VirtualService`；找不到 Service 返回 `ErrNotFound`。
3. 生成单个 `HTTPRouteDestination`：`Destination.Host = util.CreateServiceFQDN(namespace, service.Name)`，`Destination.Port.Number = 解析结果`，`Weight = 100`。
4. 同时在 `builder.ServiceList` 里记一条 `{Namespace, Name, Port, Weight: 100}` 供状态展示。
5. **不消费 `DestinationConfig.McpDestination`**。即使同一个 Ingress 写了 `higress.io/destination`，它也只会被解析成 `DestinationConfig`，`backendToRouteDestination` 不会看它；`ConvertHTTPRoute` 随后仍会执行 `if destinationConfig != nil { wrapperHttpRoute.WeightTotal = int32(destinationConfig.WeightSum) }`，所以它只在"这条路由将来参与灰度权重归一"时改变分母（见 [Route Matching and Merging](/docs/CS/Framework/Higress/Route_Matching_and_Merging.md)）。

因此"给普通 K8s Service 写 `higress.io/destination` 做加权多后端"在 v2.2.5 的 Ingress 注解层不成立：多目标只有 `backend.resource` 分支能产出。普通 Service 想分流只能走 Canary Ingress 的 weight 模式或直接写 Istio 资源。

### `backend.resource` 与 `higress.io/destination`

`backend.Service == nil`（也就是 Ingress v1 的 `backend.resource` 写法，典型是 `apiGroup: networking.higress.io`、`kind: McpBridge`、`name: default`）时：

- 没有 `higress.io/destination`：返回 `InvalidBackendService`；
- 有该注解：直接返回解析好的 `DestinationConfig.McpDestination` 列表。注意上面这段函数本身**没有再校验 resource 的 apiGroup/kind/name**；`ValidateBackendResource` 只在 `storeBackendTrafficPolicy` 与 `createDefaultRoute` 等其它路径使用，所以不同代码路径对非法 resource 的容忍度并不一致。

`destination.go` 的解析规则：

| 语法片段 | 行为 |
| :-- | :-- |
| 行分隔 | `bufio.Scanner` 按行切，每行 `strings.Fields` 按空白切分；空行跳过 |
| 可选的权重 | 只有**第一段以 `%` 结尾**才识别为权重，`strconv.ParseInt(...,10,32)`；省略时固定 `100`；非数字直接 `return nil`，整条注解解析失败（`Destination` 保持 nil） |
| 地址 | 必填；缺失则 `return nil`。支持 `host`、`host:port`；端口取最后一个冒号后的子串，`ParseUint(...,10,32)` 且只接受 `1..65535`，解析失败时端口为 0 且 host 原样保留（连非法冒号和尾巴一起当 host） |
| scheme | 前缀大小写不敏感地识别 `http://` 与 `https://` 并剥掉；协议表以 `host:port`（无端口时 port=0）为 key 记录 `"HTTP"` 或 `"HTTPS"`；其它 scheme 不识别、留给 host |
| subset | 地址后的下一段非空 token，写入 `Destination.Subset`；解析器不验证 subset 是否存在 |
| 权重和 | 每行 `Weight` 累加进 `DestinationConfig.WeightSum`；**只有 `!= 100` 时打 Warn 日志，不拒绝也不自动归一**。这个值随后被 `ConvertHTTPRoute` 写进 `route.WeightTotal`，参与灰度归一 |

例子：`34% http://plain.example.com:80 v1` 解析成 `Host=plain.example.com`、`Port=80`、`Subset=v1`、`Weight=34`，并在协议表记 `plain.example.com:80 -> HTTP`；`inherited.example.com:8443` 无 scheme，不写协议表，后续整体继承 Ingress 的 `higress.io/backend-protocol`。

### scheme 与 `backend-protocol` 的优先级

协议表由 `DestinationConfig.BackendProtocolForDestination` 按 `host:port` 查询，只有走 MCP destination 的 TrafficPolicy 路径才会调用 `common.WrapperConfigForMcpDestination` 来生成每个 destination 的 `WrapperConfig`：

- 当前行带 `http://`：清掉 `UpstreamTLS`，即使 Ingress 配了 `backend-protocol: HTTPS`，这一行也按 HTTP 出网；
- 当前行带 `https://`：构造/覆盖 `UpstreamTLS.BackendProtocol = HTTPS`，其余 `proxy-ssl-*` 字段从原配置复制保留；
- 当前行无 scheme：返回原 wrapper，直接继承 Ingress 的 `backend-protocol`；
- 协议表为空（所有行都无 scheme）：`NeedTrafficPolicy` 不会因为 destination 而成立。

这和上游 `docs/faq/mcpbridge-destination-annotation.md` 的口径一致：同一条注解里可以混用 HTTP/HTTPS，scheme 只作用于当前条目。

## 二、DestinationRule 的入口闸门与 first-wins

`convertDestinationRule(configs)` 在每次 `List(gvk.DestinationRule)` 时全量重算：

1. `listFromIngressControllers` 先把全部 Ingress 按 `SortIngressByCreationTime` 升序排序（时间相同按 namespace、name 字典序），再 `createWrapperConfigs` 逐个解析注解；
2. `ConvertTrafficPolicy` 先看 `wrapper.AnnotationsConfig.NeedTrafficPolicy()`：

```go
func (i *Ingress) NeedTrafficPolicy() bool {
    return i.UpstreamTLS != nil ||
        i.LoadBalance != nil ||
        i.Destination.HasBackendProtocols()
}
```

3. 闸门通过后，遍历 `spec.defaultBackend` 与每条 rule 的每个 path backend，调用 `storeBackendTrafficPolicy` 按 `ServiceKey` 写入 `Service2TrafficPolicy`，**key 已存在直接跳过**。
4. 对每个 `WrapperTrafficPolicy` 调 `annotationHandler.ApplyTrafficPolicy(...)`，只有 `loadBalance` 与 `upstreamTLS` 两个实现真正写字段。
5. 按服务 FQDN 合并成 `DestinationRule`，再与 `RegistryReconciler` 产出的 DR 合并，最后排序端口并命名输出。

### ServiceKey 两种口径

| 后端类型 | ServiceKey | 存放形态 |
| :-- | :-- | :-- |
| `backend.service`（`createServiceKey`） | `{Namespace, Name, Port}`，Port 来自 number 或命名端口 resolve | 普通 Service 恒为 `PortTrafficPolicy{Port}`（写入 `PortLevelSettings[]`） |
| `backend.resource` + destination（`CreateMcpServiceKey`） | `{Namespace: "mcp", Name: host, ServiceFQDN: host, Port: 行上的端口或 0}` | port > 0 为 `PortTrafficPolicy`；port = 0 为顶层 `TrafficPolicy` |

只要 Ingress 的 `NeedTrafficPolicy()` 为真，遍历的是该 Ingress 的**全部** backend 引用，而不只是"实际走了该注解的那条路径"：同一份 Ingress 里五个 path 指向同一个 Service 的不同端口，会为该 Service 生成含 5 个 `PortLevelSettings` 的同一张 DestinationRule；不同 Ingress 引用同一 Service 的同一端口，按创建时间最早的 Ingress 生效（它携带的 `load-balance` / `backend-protocol` 等注解赢了，后来者不会合并也不会覆盖）。Canary Ingress 也会参与 `ConvertTrafficPolicy`，但因它是新对象，通常更晚创建，抢不过主 Ingress。

`WrapperTrafficPolicy` 里的 `WrapperConfig` 决定 `ApplyTrafficPolicy` 读到哪份注解；对普通 Service 是原 Ingress 的 wrapper，对 MCP destination 是 `WrapperConfigForMcpDestination` 按该行 scheme 调整过 `UpstreamTLS` 的副本。因此同一条 `higress.io/destination` 里 `http://` 行与 `https://` 行可以落到不同端口的 `PortTrafficPolicy`，各自带不同的 TLS 设置。

## 三、两个 TrafficPolicyHandler 的真实行为

### loadBalance：cookie > upstream-hash-by > load-balance

`loadbalance.go` 在 `needLoadBalanceConfig` 成立时（出现 `load-balance`、`upstream-hash-by`、`affinity`、`session-cookie-name`、`session-cookie-path` 任一注解）创建配置，默认 `simple = ROUND_ROBIN`。三个分支是有优先级的 `if / else if / else`：

1. **Cookie 亲和**（`isCookieAffinity` 为真，即 `affinity`、`session-cookie-name`、`session-cookie-path` 任一存在，**不看它们的值**）：
   - `affinity-mode` 与 `affinity-canary-behavior` 只有常量定义、解析器从未读取，写了不生效；
   - 默认 cookie 名 `INGRESSCOOKIE`、path `/`、TTL 为零值 Duration；
   - `session-cookie-name` / `session-cookie-path` 覆盖默认值；
   - TTL 先尝试 `session-cookie-max-age`，解析失败再试 `session-cookie-expires`，单位按秒写入 `duration.Duration{Seconds: n}`；
   - 生成 `LoadBalancerSettings_ConsistentHash` + `HttpCookie`。
2. **`upstream-hash-by`**（没有 cookie 亲和时才看）：
   - 值必须以 `$` 开头；`$remote_addr` → `UseSourceIp: true`；
   - `$request_uri` → header `:path`，`$host` → header `:authority`；
   - `$http_<name>` → header `<name>`；`$arg_<name>` → query `<name>`；
   - 其它（含不是 `$` 开头、未知变量）不设置 `other`，继续走第 3 分支的默认 `ROUND_ROBIN`，但仍会因该注解存在而生成一条 SimpleLB 策略覆盖掉 MCP/注册中心生成的策略（见合并规则）。
3. **`load-balance` 本身**：
   - 值 `strings.ToUpper` 后查 Istio 的 `LoadBalancerSettings_SimpleLB_value` 枚举表，**不做白名单校验**；未知字符串查到零值（`ROUND_ROBIN`），等价于静默回退；
   - 特判 `MCP-SSE`：置 `McpSseStateful = true`，并读取 `mcp-sse-stateful-param-name`（缺省 `sessionId`）。这个标记本身不写进 DestinationRule；`loadBalanceConfig.simple` 保持默认 `ROUND_ROBIN`，`ApplyTrafficPolicy` 仍会给 DR 写一条 `Simple ROUND_ROBIN`，真正的会话保持由 `convertEnvoyFilter` 针对该路由额外生成的 `mcp_sse_stateful_session` EnvoyFilter 完成；
   - 所以“同时写了 `affinity` 和 `load-balance: LEAST_CONN`”时，cookie 分支优先，`LEAST_CONN` 被完全忽略。

`ApplyTrafficPolicy` 会把构造好的 `LoadBalancerSettings` 同时赋给 `trafficPolicy.LoadBalancer` 与 `portTrafficPolicy.LoadBalancer`（实际只有非 nil 的那个会被用），直接覆盖目标对象上的原值。

### upstreamTLS：协议决定 H2 升级与 TLS

`needUpstreamTLSConfig` 只在出现 `backend-protocol` 或 `proxy-ssl-secret` 时为真。解析期先把默认协议设为 `HTTP`，再读 `backend-protocol`：`TrimSpace` + `ToUpper` 后只接受 `HTTP`、`HTTP2`、`HTTPS`、`GRPC`、`GRPCS`（正则 `^(HTTP|HTTP2|HTTPS|GRPC|GRPCS)$`），非法值保持 HTTP。**defer 里有一条关键判断：最终协议等于 HTTP 就把 `config.UpstreamTLS` 清空**。因此：

- 只写 `proxy-ssl-secret` 而不写 `backend-protocol: HTTPS`：最终协议是 HTTP，`UpstreamTLS` 被清空，`NeedTrafficPolicy` 也不会只因为它成立；
- `backend-protocol: AJP` 之类的非法值配 secret：同样回到 HTTP 并被清空。

解析的其它注解：`proxy-ssl-verify`（只认 `on` / `off`）、`proxy-ssl-name`（SNI 值）、`proxy-ssl-server-name`（只认 `on` / `off`，控制是否启用 SNI）、`proxy-ssl-secret`（`namespace/name` 或裸 `name`，无 namespace 时用 Ingress 自身命名空间）。`ApplyTrafficPolicy` 的输出：

| 输入协议 | ConnectionPool | TLS |
| :-- | :-- | :-- |
| `HTTP` | 无（但此时 `UpstreamTLS` 已被清空，进不到这一行） | — |
| `HTTP2` | `Http.H2UpgradePolicy = UPGRADE` | 无 |
| `GRPC` | 同上 | 无 |
| `HTTPS` 无 secret | 无 | `SIMPLE`；仅当 `proxy-ssl-server-name: on` 且 `proxy-ssl-name` 非空时设 `Sni` |
| `HTTPS` 有 secret | 无 | `MUTUAL`，`CredentialName = credentials.ToKubernetesIngressResource(rawClusterId, ns, name)`；SNI 条件同上 |
| `GRPCS` 无 secret | `UPGRADE` | `SIMPLE` + 条件 SNI |
| `GRPCS` 有 secret | `UPGRADE` | `MUTUAL` + 条件 SNI |

两个容易忽略的边界：

- **`proxy-ssl-verify` 目前基本是空转**：`processMTLS` 在 `SSLVerify == false`（默认或显式 `off`）时把 `InsecureSkipVerify` 写成 `BoolValue{false}`，注释说明 Istio API 尚未支持该字段；显式 `on` 则保持 nil。两种写法都仍会校验服务端证书。
- **证书 Secret 配对规则不在 parser 里**：`processMTLS` 只把 `proxy-ssl-secret` 的名字编码成 Istio ingress gateway 的 SDS 资源名 `kubernetes://<rawClusterId>-<ns>-<name>`，不会检查 `-cacert` 等同名后缀 Secret，也不会检查 Secret 是否存在。官网要求的 CA Secret 命名约定属于部署与 pilot 证书加载层的约定，源码解析期看不到。

## 四、DestinationRule 的组装、合并与命名

`convertDestinationRule` 把 `Service2TrafficPolicy` 按 `serviceName` 聚合成 `WrapperDestinationRule`：

- 普通 Service 的 `serviceName = util.CreateServiceFQDN(key.Namespace, key.Name)`；MCP destination 直接 `serviceName = key.ServiceFQDN`（即 destination 里的 host，不追加命名空间后缀）。
- 该 host 的第一条策略决定 DR 的 `TrafficPolicy` 初始形态：若第一条带 `PortTrafficPolicy`，则 `TrafficPolicy.PortLevelSettings = [first]`；如果它是顶层 `TrafficPolicy`（host 无端口），则直接赋给 `TrafficPolicy`。
- 同 host 后续条目只在带 `PortTrafficPolicy` 时追加进 `PortLevelSettings`；**后续如果遇到顶层 `TrafficPolicy`，它不会进入任何分支，被静默丢弃**。所以同一 MCP host 既有无端口 destination 又有带端口 destination 时，结果取决于哪个 ServiceKey 先进入 `Service2TrafficPolicy`，最稳妥是始终写端口或始终不写端口。
- 之后合并 `RegistryReconciler.GetAllDestinationRuleWrapper()`：

| DR 来源 | Host / 策略 |
| :-- | :-- |
| `registry/direct`（static/dns） | ServiceEntry 首个端口协议为 HTTPS 时，生成 `PortLevelSettings`：`SIMPLE` TLS + `Sni`（单端点 DNS 时 SNI 取域名），见 [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md) |
| MCP server watcher（SSE） | 顶层 `LoadBalancer.ConsistentHash.UseSourceIp = true`，用于 SSE 长连接的源 IP 粘性 |
| MCP server watcher（HTTPS） | 顶层 `TLS.ClientTLSSettings{SIMPLE}` |
| MCP 存储的 DR config | `ServiceKey{Namespace: "mcp", Name: dr.Host, ServiceFQDN: dr.Host, Port: 0}` |

合并原则是"**只补缺，不覆盖**"：host 不存在则整份放入；host 已存在时，DR 顶层没有 `LoadBalancer` 才补 registry 的（有 `LoadBalancer` 但 `LbPolicy == nil` 时只补 `LbPolicy`）；DR 顶层 `Tls == nil` 才补 registry 的 `Tls`；`PortLevelSettings` 按端口号找同端口策略，只补该策略缺失的 `Tls` / `LoadBalancer` / `LbPolicy`，找不到同端口才追加。也就是说，Ingress 显式配置的策略始终优先于系统为 MCP 自动生成的粘性/TLS 策略。

最后：

- `PortLevelSettings` 按 `Port.Number` 升序排序，`Port == nil` 的排最前；
- DR 名 `util.CreateDestinationRuleName(clusterId, key.Namespace, key.Name)`：对 `path.Join(clusterId, namespace, name)` 取 MD5，取 `hash[4:12]` 的 16 个十六进制字符；再用 `CreateConvertedName(constants.IstioIngressGatewayName, drName)` 拼成 `istio-ingressgateway-<16hex>`；
- 输出对象的命名空间是控制面系统命名空间 `m.namespace`（通常是 `higress-system`），GVK 为 `DestinationRule`。

## 五、排障对照表

| 现象 | 源码里的原因 |
| :-- | :-- |
| 普通 K8s Service 上写 `higress.io/destination` 想分流，完全没用 | `backendToRouteDestination` 在 `backend.Service != nil` 时不读 `DestinationConfig.McpDestination`；只有 `backend.resource` 才使用它 |
| 资源后端写了 `higress.io/destination`，某行权重/端口很奇怪 | 权重只有带 `%` 才识别；端口只接受 1–65535；任意一行解析失败会让整条注解变成 nil |
| `higress.io/destination` 的权重和不是 100 却没报错 | 解析期只打 Warn，`WeightSum` 原样写入 `route.WeightTotal` 参与后续归一，不会自动按比例缩放 |
| 两个 Ingress 引用同一个 Service 同一端口，后写的 `load-balance` 不生效 | `Service2TrafficPolicy` 按创建时间升序处理，key 已存在直接跳过；最早创建的 Ingress 赢 |
| 只写 `proxy-ssl-secret`，后端仍是明文 HTTP | `upstreamTLS` 的 defer 在最终协议为 HTTP（默认值）时把配置整体清空；必须同时写 `backend-protocol: HTTPS` |
| `proxy-ssl-verify: "off"` 仍然校验后端证书 | `processMTLS` 受 Istio API 限制，关闭时也只是写 `InsecureSkipVerify=false`；`proxy-ssl-verify` 当前不改变行为 |
| 配了 `affinity: cookie` 后 `load-balance` / `upstream-hash-by` 都没效果 | `loadbalance.go` 的优先级是 cookie 亲和 > `upstream-hash-by` > `load-balance`，前者命中后两者被忽略 |
| `load-balance` 写了未知算法或 `ewma`，没报错 | 直接按 Istio `SimpleLB_value` 查表，未命中得到零值 `ROUND_ROBIN`；`affinity-mode`、`affinity-canary-behavior` 常量存在但从未解析 |
| `load-balance: MCP-SSE` 在 DestinationRule 里看不到特殊配置 | 它设置的标志被 `convertEnvoyFilter` 用来生成 `mcp_sse_stateful_session` EnvoyFilter；DR 里只会看到默认 `Simple ROUND_ROBIN` |
| `higress.io/destination` 写了 `subset: v1`，请求报无可用集群 | `destination.go` 只把 subset 写进 `Destination.Subset`，Ingress 侧不生成 `DestinationRule.Subsets`；subset 必须由注册中心/McpBridge 或外部手写 DR 提供 |
| 同一 MCP host 同时有无端口和带端口目标，某条策略消失 | 聚合时后续的顶层 `TrafficPolicy` 没有合并分支；无端口条目的策略只在它是该 host 第一条时生效 |

## Unverified

- 本页没有覆盖 Gateway API 的 `BackendTLSPolicy` 与 `DestinationRule` 合并逻辑，那部分走 `pkg/ingress/kube/gateway`，见 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md) 的 `backend_policies.go` 相关结论。
- Istio pilot fork 如何消费 `DestinationRule` 里的 `CredentialName`（`ToKubernetesIngressResource` 生成的 SDS 资源名）、`MUTUAL` / `SIMPLE` TLS、`HttpCookie` 与 `H2UpgradePolicy` 不在本仓基线内（`istio/` 子模块为空），未做 Envoy 配置 dump 实测。
- 官方文档要求的 `proxy-ssl-secret` 同名 `-cacert` CA Secret 约定在 Higress 解析层找不到校验代码，无法在本仓确认它由哪一层加载或报错。
- `registry/direct` 之外（如 Nacos 1.x/2.x、Consul、Eureka）是否还有其它自动生成 DestinationRule 的路径未逐包核对；本页列的是 `registry/direct/watcher.go`、`registry/nacos/mcpserver/watcher.go` 与 `registry/memory/cache.go` 中能直接追到的三类来源。
- `load-balance` 的未知枚举零值语义（`ROUND_ROBIN`）依据 Istio `LoadBalancerSettings_SimpleLB` proto 的零值约定，本仓 `istio` 子模块未拉取，未在本仓内复核 proto 文件本身。

## Links

- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md)
- [Route Matching and Merging](/docs/CS/Framework/Higress/Route_Matching_and_Merging.md)
- [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)
- [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)
- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)

## References

- <higress-2.2.5>：`pkg/ingress/kube/ingressv1/controller.go`（`backendToRouteDestination`、`ConvertTrafficPolicy`、`storeBackendTrafficPolicy`、`createServiceKey`）
- <higress-2.2.5>：`pkg/ingress/kube/annotations/destination.go`、`loadbalance.go`、`upstreamtls.go`、`annotations.go`
- <higress-2.2.5>：`pkg/ingress/config/ingress_config.go`（`convertDestinationRule`、`listFromIngressControllers`、`createWrapperConfigs`）
- <higress-2.2.5>：`pkg/ingress/kube/common/controller.go`、`tool.go`、`pkg/ingress/kube/util/util.go`
- <higress-2.2.5>：`registry/direct/watcher.go`、`registry/nacos/mcpserver/watcher.go`、`registry/memory/cache.go`
- <higress-2.2.5>：`docs/faq/mcpbridge-destination-annotation.md`