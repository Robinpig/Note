## Introduction

Higress 对 Kubernetes Ingress 的扩展不是"多支持几个 nginx 注解"那么简单，而是在 `pkg/ingress/kube/annotations` 里实现了一套**声明式注解解析器 + 五阶段应用器**。从能力上看，它让 Ingress 注解同时驱动了 Gateway、VirtualService、DestinationRule、EnvoyFilter 四类 Istio 资源；从机制上看，它有几条必须记住的规律：

- Ingress 只负责声明，**真正决定落到哪张配置表的是接口类型**：`GatewayHandler` 只碰 Gateway，`RouteHandler` 只碰 VirtualService 路由，`TrafficPolicyHandler` 只碰 DestinationRule。
- 注解既兼容 nginx（`nginx.ingress.kubernetes.io/*`），也有 Higress 原生前缀（`higress.io/*`），还有一批双前缀都认的 ASAP 键；**双前缀同时出现时 nginx 优先**。
- 解析错误被有意吞掉，整体解析返回 nil；但 `createWrapperConfigs` 之前还有一道模板作用域限制，**跨命名空间引用会在翻译前被替换成拒绝占位符**。

本页讲的是注解解析与应用机制；每个注解的配置示例与效果见 [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md) 与 [Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)，翻译后的 xDS 全链路见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)。

<div style="text-align: center;">

![Ingress 注解解析与应用](./img/higress-ingress-annotations.svg)

</div>

<p style="text-align: center;">图 1. Ingress 注解处理流水线：解析、作用域限制、路由生成与五类 Handler 落点。</p>

## Annotation Handler Pipeline

`annotations.go` 定义了两个核心对象：

- `GlobalContext`：承载 `WatchedSecrets`、`ClusterSecretLister`、`ClusterServiceList`、`McpServers` 四类跨请求上下文，供解析器在解析期查询 Secret、Service 与 MCP Server。
- `Ingress` 注解模型：按能力分组保存 Cors、Rewrite、Redirect、UpstreamTLS、DownstreamTLS、SSLPassthrough、Canary、IPAccessControl、Timeout、Retry、LoadBalance、localRateLimit、Fallback、Auth、Mirror、Destination、IgnoreCase、Match、HeaderControl、Http2Rpc 等字段。

`AnnotationHandlerManager` 不是"一个 handler 包办"，而是把同一个模型分发给五种接口能力，只有对应的 parser 才会被调用：

| 接口 | 典型实现 | 作用对象 |
| --- | --- | --- |
| `Parser` | 全部 21 个 parser | 只往 `Ingress` 模型里填字段 |
| `GatewayHandler` | `downstreamTLS` | Gateway（下游 TLS / 证书） |
| `VirtualServiceHandler` | `ipAccessControl` | VirtualService 级访问控制 |
| `RouteHandler` | cors、redirect、rewrite、ipAccessControl、timeout、retry、localRateLimit、fallback、mirror、ignoreCaseMatching、match、headerControl | VirtualService 的 HTTPRoute |
| `TrafficPolicyHandler` | upstreamTLS、loadBalance | DestinationRule 的 TrafficPolicy |

`TrafficPolicyHandler` 只有这两个实现，它们具体往 `LoadBalancerSettings` / `ConnectionPoolSettings` / `ClientTLSSettings` 写什么、按 `ServiceKey` 先到者赢的合并规则见 [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)。

解析顺序是固定的 21 个 parser：canary → cors → downstreamTLS → sslPassthrough → redirect → rewrite → upstreamTLS → ipAccessControl → timeout → retry → loadBalance → localRateLimit → fallback → auth → mirror → destination → ignoreCaseMatching → match → headerControl → http2rpc → mcpServer。`Parse()` 逐个执行并**忽略每个 parser 返回的错误**，最后恒返回 nil。这意味着单个注解写错不会让整份 Ingress 失效，而是让对应能力按零值或未设置处理；排查"注解没报错但没生效"时，日志比返回值更可靠。

## Prefix Semantics

`parser.go` 把前缀行为收敛成三组原语：

| 原语 | 读取的前缀 | 冲突时 |
| --- | --- | --- |
| `ParseBool` / `ParseString` / `ParseInt` / `ParseInt32` | `nginx.ingress.kubernetes.io` | 只看 nginx 键 |
| `*ForHigress` | `higress.io` | 只看 Higress 键 |
| `*ASAP` | 先 nginx 后 Higress | **nginx 优先** |
| `Has` / `HasHigress` / `HasASAP` | 对应前缀的存在性判断 | 同上 |

字符串值会经过 `normalizeString` 逐行 `TrimSpace` 再拼回，避免 YAML 多行缩进把前导空白带进注解值。

## Parse Timing and Namespace Scope

注解解析发生在 `IngressConfig.createWrapperConfigs` 中，顺序很关键：

1. 先对整份 `rawConfig.Annotations` 调 `templateProcessor.RestrictTemplatesToNamespace(rawConfig.Annotations, rawConfig.Namespace)`（`pkg/ingress/config/ingress_template.go`）。
2. 再执行 `AnnotationHandlerManager.Parse` 填模型。

第 1 步是常被忽略的安全边界：注解模板里若引用其他命名空间的资源，解析器会把跨命名空间的引用替换成 `util.RefusedReferencePlaceholder` 并打日志；没有显式命名空间的引用则按当前 Ingress 所在 namespace 展开。也就是说，**模板作用域限制早于注解解析**，不是解析后过滤。

此外，`GlobalContext.McpServers` 发生变化时也会通知 xDS 更新，因为 `mcpServer` 类注解与 MCP 路由名单强耦合。

### Template Reference Semantics

这里说的"模板"不是 Go `text/template`，而是一套固定正则的 `${...}` 值引用语法（`pkg/ingress/kube/util/template.go`）：`TemplateRegex` 匹配 `${type.namespace/name.key}` 或 `${type.name.key}` 四种片段——`type`、可选 `namespace`、`name`、`key`，其中 `type` / `name` 不允许包含 `.`、`/`、`}`，`key` 到第一个 `}` 为止。所有生成与解析引用的代码共用这一条正则，因此不会出现"写的格式和解析的格式不是一套"。

作用域限制（`DefuseTemplates` / `TemplateProcessor.RestrictTemplatesToNamespace`）对每个注解值做三件事：

| 输入引用 | 处理 |
| --- | --- |
| `${type.name.key}`（无命名空间） | 展开为 `${type.<ownerNamespace>/name.key}`，把"引用者所在的 namespace"固化进引用，避免合并配置后按 Higress 系统 namespace 解析 |
| `${type.ns/name.key}` 且 `ns == ownerNamespace` | 原样保留 |
| `${type.ns/name.key}` 且 `ns != ownerNamespace` | 替换为固定占位符 `util.RefusedReferencePlaceholder`（字面量 `secret-reference-refused`），并记录一条 refused 日志 |
| `ownerNamespace` 为空 | 所有引用都按拒绝处理，因为无法判断值来自哪个 namespace，宁可全部拒绝 |

占位符特意不含 `$`、`{`，也不包含被拒引用的任何片段，所以后续无论自身还是周边文本都无法再把它拼回一个可解析引用。函数在没有任何改写时直接返回输入 map，只在确实发生改写时才复制一份——**不修改 informer 缓存共享的 map**。Gateway API 侧没有 Ingress 注解这层入口，等价位置改为 `util.DefuseSpecTemplates`：把 `proto.Message` 序列化成 JSON 后走同一个 `defuseString`，再反序列化回新的 proto 消息；传入的不是 `proto.Message`/为 nil、marshal 失败或反序列化失败都会返回 error 并让调用方丢弃该配置，属于 fail-closed——代码注释明确说明，无法检查的 spec 反而最危险，不能放行。

`ProcessConfig`（`pkg/ingress/config/ingress_template.go`）才是真正做替换的地方，它只在**已经限制过作用域的配置**或**operator 自有的配置**（`WasmPlugin` CR、`higress-config` ConfigMap，跨 namespace 引用本来就是预期能力）上调用：

1. `json.Marshal(cfg.Spec)` 得到整份 spec 的 JSON 文本，一次性 `FindAllStringSubmatch` 找出所有引用；没有引用时只做一次 `secretConfigMgr.DeleteConfig(cfg)` 清理旧依赖后返回。
2. 逐个引用解析：没有显式 namespace 时使用 `TemplateProcessor.namespace`（Higress 系统 namespace），而不是猜测来源 namespace；值由注入的 `getValue(type, namespace, name, key)` 取回，取不到立即返回 error。
3. 如果 `type == "secret"`，把 `namespace/name` 作为 key 调 `secretConfigMgr.AddConfig(..., cfg)` 登记依赖；替换用 `strings.Replace(configStr, match[0], value, 1)` 逐个替换首次出现。
4. 全部替换完成后 `proto.Clone(cfg.Spec)` + `json.Unmarshal` 写入新 spec；若整份配置没有任何 secret 引用，再 `DeleteConfig` 移除旧依赖。

两个由实现顺序推出的边界：替换值是"原文写回"到 JSON 字符串里的，不会做二次模板展开（`matches` 在替换前已一次性抓完），所以 secret 值里即使含有 `${...}` 也会作为普通字符串进入 spec；而 `RestrictTemplatesToNamespace` 必须发生在配置合并之前，因为合并后的 VirtualService / EnvoyFilter 统一带 Higress 系统 namespace，届时已经无法从配置本身反推原始 Ingress 在哪个 namespace。模板取值、Secret 依赖表、跨命名空间凭据 URI 与本页的完整边界见 [Secret](/docs/CS/Framework/Higress/Secret.md)。

## Route Generation

`convertVirtualService` 是路由侧的主干，顺序可以拆成七步：

1. `ConvertHTTPRoute` 把每个 Ingress 规则转成候选 HTTPRoute，canary Ingress 先暂存到 `CanaryIngresses`，最后统一合并。
2. 同一 Ingress 内 `host/pathType/path` 完全相同的路由会被判定为重复并记入 `IngressRouteCache`，而不是重复下发。
3. `ApplyRoute` 应用 RouteHandler 的成果（cors、rewrite、redirect、timeout、retry、mirror、headerControl 等）。
4. `applyCanaryIngresses` 合并灰度路由并做权重归一化。
5. `ApplyDefaultBackend`、`ApplyVirtualServiceHandler`、`applyAppRoot`、`applyInternalActiveRedirect` 补齐默认后端与内部跳转。
6. `SortHTTPRoutes` 对路由排序后拼接成 VirtualService。
7. 最后 `convertEnvoyFilter` 生成需要落到 EnvoyFilter 的部分。这一步的产物（http2rpc / MCP-SSE / basic-auth / proxy / service-proxy）、写入 `cachedEnvoyFilters` 的时机以及随后的 `List(EnvoyFilter)` 读取路径，见 [EnvoyFilter](/docs/CS/Framework/Higress/EnvoyFilter.md)。

路径匹配的决策链在 `convertHTTPRoute` 里：

| 条件 | 生成的匹配类型 |
| --- | --- |
| `NeedRegexMatch` 且 `IsFullPathRegexMatch` | `FullPathRegex` → regex `path + "$"` |
| `NeedRegexMatch` 非全路径 | `PrefixRegex` → regex `path + ".*"` |
| 普通 `Exact` | Exact |
| 普通 `Prefix` 且 path 为 `/` | Prefix `/`，并标记 `ConfiguredDefaultBackend` |
| 普通 `Prefix` 非 `/` | 先追加 Exact（去掉尾部 `/`），再追加 Prefix（去掉尾部 `/` 后加 `/`） |

路由名由 `GenerateUniqueRouteName` 生成。backend 解析由 `backendToRouteDestination` 完成：`backend.Resource` 走 McpBridge 的 `DestinationConfig.McpDestination`；否则拼 Kubernetes Service FQDN，权重 100。

## Ordering and Weight Normalization

路由优先级不是"配置顺序"，而是 `SortHTTPRoutes`（`pkg/ingress/kube/common/tool.go`）排序后的结果：

1. default backend 排最后；
2. 用户显式写的 `/` 全匹配排倒数第二；
3. 同一 pathType 内按 path 长度降序；
4. 再按 method 非空优先、regex 长度小者优先；
5. 再按 headers 多者优先、query 多者优先；
6. pathType 优先级为 Exact > Prefix > 其他。

多目标权重在 `normalizeWeightedCluster` 里归一化：单 destination 强制权重 100；多 destination 跳过第 0 项累加权重，`weightTotal = max(累加和, route.WeightTotal)`，其余 destination 按 `int32(weight/total*100)` 计算，第 0 项补 `100 - 已分配和`。因此首个 destination 的显式权重不会单独生效，而是充当"补齐到 100"的槽位。

## Gateway and TLS Conversion

`ConvertGateway`（`pkg/ingress/kube/ingressv1/controller.go`）按 host 生成 `Gateway.Servers`：

- HTTP 使用 `GatewayHttpPort`；
- TLS 从 `ingress.Spec.TLS` 提取 secret，HTTPS server 模式为 `SIMPLE`，`CredentialName` 用 `credentials.ToKubernetesIngressResource(rawClusterId, namespace, name)` 生成；
- SSL passthrough 生成独立的 passthrough server；
- 自动证书场景下，没有匹配到 secret 时用 `httpsCredentialConfig.MatchSecretNameByDomain` 按域名反查；
- `downstreamTLS` 注解的解析结果再合入 gateway。

证书如何进入 `higress-https` 配置、如何按域名反查，见 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)。

## Rewrite Mechanism

rewrite parser 同时认 `rewrite-target`、`use-regex`、`higress.io/rewrite-path`、`higress.io/full-path-regex`、`upstream-vhost`。应用侧 `ApplyRoute` 构造 `route.Rewrite`：

- `RewritePath` 需要处理前缀尾 `/`，落到 `UriRegexRewrite`；
- `RewriteTarget` 按 match 的 exact / prefix / regex 分别生成 `UriRegexRewrite`；
- `RewriteHost` 写 `route.Rewrite.Authority`；
- `NeedRegexMatch` 的判定还会看 `RewriteTarget` 是否为空、目标是否包含 `$` 或 `\`。

因此"写了 `use-regex`"不等于一定生成正则路由；目标字符串里的捕获语法与 rewrite target 是否设置同样参与决策。

## Pitfalls

- **解析错误被吞**：`Parse()` 恒返回 nil，写错注解不会有显式错误；看控制面 error 日志与最终配置而不是看返回值。
- **双前缀同时存在时优先 nginx 键**：想用 Higress 原生键覆盖时必须先移除 nginx 键。
- **跨命名空间模板引用会在解析前被拒绝**：不是"能解析但不生效"，而是替换为拒绝占位符。
- **同一 Ingress 同 host/path 重复规则不会都生效**：会被去重并记入 `IngressRouteCache`。
- **weight 不是按字面绝对比例**：`normalizeWeightedCluster` 会重算，第 0 项补余数。
- **路由优先级取决于排序规则**：路径长度、method、headers、query 都参与排序，不能靠 YAML 顺序。
- **Ingress 注解不会自动覆盖所有插件语义**：AI、认证、限流等大部分能力在 Wasm 插件里，注解只负责路由与 Istio 资源层可见的那部分。

## Unverified

- 本页覆盖 `pkg/ingress/kube/annotations` 的 21 个 parser 与五类 Handler；模板引用语法、作用域限制、`DefuseSpecTemplates` 与 `ProcessConfig` 替换流程已按 `pkg/ingress/kube/util/template.go` 和 `pkg/ingress/config/ingress_template.go` 核对，但未对嵌套/畸形 `${...}` 文本跑运行时用例。
- 注解对最终 Envoy 配置的影响通过 Istio/Envoy 翻译链路间接生效；未对每个注解组合做端到端 Envoy 配置差异验证。
- 部分 parser 的字段默认值来自源码零值与文档交叉，文档若与源码不一致，以本页标注的源码行为为准。

## Links

- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)
- [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)

## References

- [Ingress 注解说明](https://higress.ai/docs/latest/user/annotation/)
- [Ingress 配置](https://higress.ai/docs/latest/user/ingress-gateway/)