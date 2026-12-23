## Introduction

Knative Serving 不直接用 Ingress / Gateway API，而是让网关实现"Knative Ingress"：`networking.internal.knative.dev/v1alpha1` 的 `Ingress`，由网关控制器（Knative 里称为 net-* controller）翻译成自己的路由并负责把 Service 的负载均衡地址写回 `Ingress.status`。Higress 对这一层的支持在 `pkg/ingress/kube/kingress`（4 个文件），以及把它接进主 Ingress 翻译管的 `pkg/ingress/config/kingress_config.go` 与 `pkg/ingress/translation/translation.go`。

它有三条与普通 Ingress 不同的规矩，理解这一点就看到全部：

1. **只认自己的类**：只有 `metadata.annotations["networking.knative.dev/ingress.class"] == "higress"` 的 KIngress 才会被处理（等于 `IngressClassName` 常量）。
2. **协议语义是 Knative 的**：visibility（`ExternalIP` 对 `ClusterLocal`）决定双端口（80/8081）；`HTTPOption`（`Enabled` / `Redirected`）决定是否强制 443；后端是 `splits[]`（按 `Percent` 权重）而非 servicePort 单值。
3. **翻译产物照样是 Istio 对象，且复用 Ingress 的注解体系**：每 host 一个 Istio `Gateway` + 若干 `VirtualService`，Higress 注解（fallback、rewrite 等）会像普通 Ingress 一样被 apply。

## Controller and Wiring

`pkg/ingress/config/kingress_config.go` 的 `NewKIngressConfig` 在 `localKubeClient.KIngressInformer() == nil` 时直接不启用（精简构建或非 K8s 环境拿不到 Knative informer），否则构造 `KIngressConfig` 并通过 `AddLocalCluster` 调 `kingress.NewController(client, client, options, secretController)`。`translation.go` 里 `IngressTranslation` 同时持有 `ingressConfig`（标准 Ingress）与 `kingressConfig`（Knative）：

```go
func (m *IngressTranslation) List(typ config.GroupVersionKind, namespace string) []config.Config {
	if typ != gvk.Gateway &&
		typ != gvk.VirtualService &&
		typ != gvk.DestinationRule &&
		typ != gvk.EnvoyFilter &&
		typ != gvk.ServiceEntry &&
		typ != gvk.WasmPlugin {
		return nil
	}
	...
	higressConfig = append(higressConfig, ingressConfig...)
	if m.kingressConfig != nil {
		kingressConfig := m.kingressConfig.List(typ, namespace)
		...
```

注意外层虽然放行六种 GVK，`KIngressConfig.List` 自己只实现两种：

```go
if typ == gvk.EnvoyFilter || typ == gvk.DestinationRule || typ == gvk.WasmPlugin || typ == gvk.ServiceEntry {
	return nil
}
if typ != gvk.Gateway && typ != gvk.VirtualService {
	return nil
}
```

并且和标准 Ingress 一样，**只支持 `namespace == ""`（全命名空间 List）**。`GetIngressRoutes()` / `GetIngressDomains()` 则把两份缓存（Ingress 与 KIngress）的 Valid / Invalid 列表合并。

### 监听与事件

`kingress/controller.go` 的 controller 持有两类 informer 与三个 lister：`ingressInformer`（KIngress）、`serviceInformer`（标准 Service）、`secretController`（为 TLS secret 建 informer）；`HasSynced()` 要求三者都同步。事件处理队列 `controllers.NewQueue("kingress", WithReconciler(c.onEvent), WithMaxAttempts(5))`。

`onEvent` 做三件事：

1. 从 ingressLister 取对象，NotFound 时按 `EventDelete` 处理并从 `c.ingresses` map 里删；
2. 非删除事件要过 `shouldProcessIngressUpdate`——只处理"确实需要重算"的变更（class / annotation / spec 变化），避免无关状态更新触发推送；
3. 对已处理的对象，构造三个伪配置元（`<name>-virtualservice`、`<name>-envoyfilter`、`<name>-gateway`，都带 `AlwaysPushLabel: "true"`）分发给 `virtualServiceHandlers` / `envoyFilterHandlers` / `gatewayHandlers`。

`RegisterEventHandler` 也只接 `VirtualService`、`Gateway`、`EnvoyFilter` 三类。状态写回由 `statusSyncer` 负责（`options.EnableStatus` 时起）：它不是从 Gateway 对象取地址，而是**扫带 `common2.SvcLabelSelector` 的网关 Service 列表，把 `LoadBalancerIngress` 转成 Knative 的 `LoadBalancerIngressStatus`（IP / Domain），再更新每个归本控制器管的 Ingress 的 `status.PublicLoadBalancer`，并 `MarkNetworkConfigured()` / `MarkLoadBalancerReady()`、写 `ObservedGeneration`**。`transportLoadBalancerIngress` 就是把 `addr.Hostname` 映射成 `Domain`。

## Conversion: Gateway

`ConvertGateway` 按 `Ingress.spec.rules[].hosts` 聚合，每个 host 一个 `WrapperGateway`：

| Knative 字段 | 转成什么 |
| --- | --- |
| rule 的 host 列表 | 一个按 host 命名的 Istio `Gateway`（最终名字 `common.CreateConvertedName(constants.IstioIngressGatewayName, cleanHost)`，namespace 固定为控制器 namespace，注解带 `ClusterIdAnnotation` / `HostAnnotation`） |
| `rule.Visibility == ExternalIP` | 公共端口：HTTP 80 |
| `rule.Visibility == ClusterLocal` | 集群内端口：HTTP 8081（Knative 本地流量约定，默认走 8081） |
| `ing.spec.httpOption == HTTPOptionRedirected` | public Gateway 的 `Servers` 带 TLS `httpsRedirect: true`（80 跳 443） |
| `ing.spec.httpOption == HTTPOptionEnabled` | 清掉 TLS 配置，不强制跳转 |
| `ing.spec.tls[].secretName` + hosts | 对匹配 host 生成 HTTPS 443 server（`Mode: SIMPLE`），凭据走 `credentials.ToKubernetesIngressResource(clusterId, ns, secretName)`；同一 host 多个 TLS 条目按 `extractTLSSecretName` 判重 |
| `ing.spec.rules[].visibility` 混合 | `isIngressPublic` 只要有一条 `ExternalIP` 就判为 public |

Gateway 的 `Selector` 来自 controller options（与 Gateway API 的 `defaultGatewaySelector` 同源，指向网关 Pod 标签），所以 Knative 与 Ingress、Gateway API 共用同一批 Envoy。

## Conversion: HTTPRoute / VirtualService

`ConvertHTTPRoute` 遍历每条 `rule.HTTP.Paths`：

- 路径按 Knative 语义转成 prefix 匹配；`AnnotatedPath` 里的 `rewriteUrl`（`^` 前缀的正则改写）由 `INGRESS_PATH` / URL 重写注解机制处理，落到 `HTTPIngressPath.Path`。
- hosts 经 `transformHosts(rulehost)` 包成集合（当前实现是原样单 host，逻辑上保留扩展点）。
- **一条 KIngress path 产出一条 Istio HTTPRoute**，且满足两点：

```go
func MakeVirtualServiceRoute(hosts sets.String, http *v1alpha1.HTTPIngressPath) *istiov1alpha3.HTTPRoute {
	...
	route := &istiov1alpha3.HTTPRoute{
		Retries: &istiov1alpha3.HTTPRetry{}, // Override default istio behaviour of retrying twice.
		Match:   matches,
		Route:   weights,
		Rewrite: rewrite,
		Headers: h,
	}
	return route
}
```

- 匹配：`Authority` 用 **Prefix 而非 Regex**（注释说明"Istio 1.4 之后正则匹配有 100 字节限制"）；`path` 非空时 `Uri` 用 Prefix；`Headers` 逐个 Exact。`hostPrefix` 对 cluster-local host 会裁掉 `.svc.<cluster domain>`，以匹配短主机名。
- 目标：`splits[]` 每项转一个 `HTTPRouteDestination`，`Destination.Host = network.GetServiceHostname(serviceName, serviceNamespace)`，端口取 `ServicePort`，`Weight = Percent`，`split.AppendHeaders` 放到目标级 `headers.request.set`；path 级 `AppendHeaders` 放到路由级 `headers.request.set`；`RewriteHost` 转 `Rewrite.Authority`。
- 重试：显式给空 `HTTPRetry{}`，**覆盖 Istio 默认的两次重试**——Knative 要求网关不私自重试。
- 权重校验：与 Gateway API 一致，`IngressBackendSplit` 的总和必须为 100；`calcWeightSum` 检查并把非法 path 记入 `IngressRouteCache.Invalid`（`routeKey` 由 path + `kingressPathHeadersKey(headers)` 拼成，含 headers 是因为 KIngress 的路径可以靠 header 区分，去重键必须把 header 纳入；header 排序后再拼以保证稳定）。
- 排序：`SortHTTPRoutes` 按 Knative 规则重排——exact → prefix → regex，同类按 path 长度降序；每条路由用 `GenerateUniqueRouteName()` 生成带哈希的唯一名（写入 `Route2Ingress` 用于状态回填）。

## Sharing the Ingress Annotation Machinery

`KIngressConfig.List` 拿到 KIngress 转换出的原始配置后，并不是直接输出，而是走一遍与标准 Ingress 完全一致的注解处理：

```go
annotationsConfig := &annotations.Ingress{
	Meta: annotations.Meta{
		Namespace: rawConfig.Namespace,
		Name:      rawConfig.Name,
		RawClusterId: common.GetRawClusterId(rawConfig.Annotations),
		ClusterId:    common.GetClusterId(rawConfig.Annotations),
	},
}
_ = m.annotationHandler.Parse(rawConfig.Annotations, annotationsConfig, globalContext)
```

- `createWrapperConfigs` 为每条配置解析注解并收集 `WatchedSecrets`（secret 变化时由 `ReflectSecretChanges` 触发全量推送）。
- `convertGateways` 调 `ConvertGateway` 后逐个 `annotationHandler.ApplyGateway`（例如 rewrite / fallback 影响 Gateway 的部分）。
- `convertVirtualService` 调 `ConvertHTTPRoute` 后，同样走 `applyAppRoot`、`applyInternalActiveRedirect` 等注解逻辑——即 **Knative 路由也可以带 Higress 注解，fallback 产生的 internal redirect 路由一样会被补类型前缀路由**。
- 生成的 Istio `Gateway` 名字使用 `constants.IstioIngressGatewayName` + `CleanHost(host)`，而不是 Knative Ingress 自己的名字；同名 host 在同一个 controller 下只有一条 Gateway，这也是"每 host 一个 Gateway"的由来。

## Pitfalls

| 坑 | 原因 |
| --- | --- |
| KIngress 不生效、没有任何报错 | `networking.knative.dev/ingress.class` 注解不是 `higress`，`shouldProcessIngress` 直接跳过；或 `KIngressInformer()` 为 nil（非 K8s / 精简 client）根本没起控制器 |
| ClusterLocal 路由外部访问不到、内部访问失败 | ClusterLocal 走 8081 端口，取决于网关是否监听 8081；这不是 80/443 的普通 Ingress |
| HTTPS 不起作用 / 80 没跳 443 | `httpOption` 是 `Redirected` 才 `httpsRedirect: true`；证书来自 `spec.tls[].secretName`，secret 必须在被 watch 的命名空间且被 secretController 同步 |
| 重试次数不对（出现额外 2 次重试） | 不要自己往 KIngress 上叠 Istio 层的全局重试配置；Knative 路由显式带空 `HTTPRetry{}` 覆写 Istio 默认 |
| 改了 KIngress 状态相关字段触发大量推送 | `shouldProcessIngressUpdate` 会比较 class/annotation/spec，状态回写本身不应再次触发；若频繁推送先看是否 annotation 抖动 |
| 搜索 `List(EnvoyFilter)` 什么都拿不到 | `KIngressConfig.List` 对 EnvoyFilter / DestinationRule / WasmPlugin / ServiceEntry 直接返回 nil，只产出 Gateway 与 VirtualService |
| 多 host / 多 path 路由丢失 | 同一 host 下同 path 但 headers 不同的两条 path 要去重键里带 header（`kingressPathHeadersKey`），否则 `RouteCache` 认为重复；总权重必须等于 100，否则整条记 Invalid |

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`E:\Projects\higress-2.2.5\pkg\ingress\kube\kingress\{controller.go,status.go,resources/virtual_service.go,resources/...}`、`pkg/ingress\config\kingress_config.go`、`pkg/ingress\translation\translation.go`、`pkg\kube\client.go`。
- 所有"只处理哪类 GVK / 端口 / 重试 / 状态字段"结论均对照源码原文，代码块为节选（`// ...` 标明省略）。

### Disproved Claims

- ❌ "Knative Ingress 和普通 Ingress 共用同一个 `Ingress` informer / 同一套转换函数"——是独立 controller（`kingress`）与独立配置 `KIngressConfig`，只是在 `IngressTranslation` 汇总与注解层复用。
- ❌ "ClusterLocal 与 ExternalIP 用同一个端口"——ClusterLocal 走 8081、public 走 80（HTTPS 443）。
- ❌ "KIngress 的匹配用的是 Istio 默认正则"——`Authority` / `Uri` 用 Prefix，注释明确为避开 Istio 正则 100 字节限制。
- ❌ "路由会继承 Istio 默认的两次重试"——`MakeVirtualServiceRoute` 显式设置空 `Retries: &istiov1alpha3.HTTPRetry{}`。
- ❌ "Knative 状态由 Gateway 对象直接写回"——`statusSyncer` 用带 `SvcLabelSelector` 的网关 Service 的 LoadBalancer 地址写 `PublicLoadBalancer`，并调 `MarkNetworkConfigured` / `MarkLoadBalancerReady`。
- ❌ "KIngress 也能产出 EnvoyFilter / DestinationRule / WasmPlugin / ServiceEntry"——`KIngressConfig.List` 对这四类直接 `return nil`。
- ❌ "KIngress 的 host 直接当作 Istio Gateway 名"——最终名是 `CreateConvertedName(constants.IstioIngressGatewayName, CleanHost(host))`，并且一 host 一 Gateway。

## Unverified

- `kingress/controller.go` 中 `shouldProcessIngress` / `shouldProcessIngressUpdate` 的完整比较字段列表未逐行读，只确认它们存在并用于跳过无关变更。
- `resources/` 下除 `virtual_service.go` 之外的文件（Knative 自带的 status condition / helper 方法）未逐个读。
- `ConvertHTTPRoute` 中 `AnnotatedPath.rewriteUrl` 的完整正则改写规则（`^` 前缀）与 `INGRESS_PATH` 注解的交互未逐行核实。
- Helm 侧是否默认开启 Knative Ingress 支持、网关是否默认监听 8081 端口未在 chart 中核实（只确认源码控制器有该端口语义）。
- `statusSyncer` 的更新周期常量 `DefaultStatusUpdateInterval` 的实际值与触发方式未查（只确认它存在）。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)
- [Source Map](/docs/CS/Framework/Higress/Source_Map.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)

## References

- [Knative Serving 网络与 Ingress 规范](https://knative.dev/docs/serving/)
- [Knative Ingress 资源参考](https://github.com/knative/networking/blob/main/pkg/apis/networking/v1alpha1/ingress_types.go)
- [Higress 对接 Knative 文档](https://higress.ai/docs/latest/user/knative/)