## Introduction

Higress 对 Gateway API 的实现不是"调用一个上游库"，而是把 Istio 的 Gateway API 控制器 fork 进了自己的 `pkg/ingress/kube/gateway` 包，并围绕 Higress 的**共享网关模型**改了三处根：数据面不再由 Gateway API 为每个 Gateway 创建一个 Deployment，而是所有 Gateway 复用同一组 `higress-gateway` Deployment 和 Service；每个 Gateway listener 被拆成独立的 Istio `Gateway`（内部名 `InternalGatewayName`），再由已有的 Istio 翻译链转成 `VirtualService` / `DestinationRule`；翻译结果通过 `gatewayController.onEvent` 注入三个"永远推送"的伪配置事件，挤进 Higress 原有的推送队列。

这条链路在 v2.2.5 的默认状态是：**Gateway API 控制器本身默认开启**（`global.enableGatewayAPI: true`），但 Deployment 控制器默认关闭（`enableGatewayAPIDeploymentController: false`），alpha 资源（`XBackendTrafficPolicy`）默认关闭（`enableAlphaGatewayAPI: false`），Inference Extension（`InferencePool`）默认关闭（`enableInferenceExtension: false`）。版本对照：v2.2.5 引用的 `sigs.k8s.io/gateway-api` 是 **1.6.0** SDK，但 `SupportedFeatures` 明确删掉了 7 个"SDK 有、数据面没实现"的特性（见下文）。这一点与旧口径里"≥2.2.4 对应 1.6.0、≥2.2.0<2.2.4 对应 1.4.0"一致，但**"完整支持 Gateway API"是 roadmap 的说法，源码里有明确的删减清单**。另一点容易误判：Gateway API 控制器构造 `crdclient.NewForSchemas` 时没有传 `watchNamespace`，所以 `global.watchNamespace` 只限制 Ingress/Knative/Secret/McpBridge/WasmPlugin/Http2Rpc，**不会限制 Gateway API 资源**，详见 [Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md)。

## Design

### 为什么不是上游 Istio 的 Deployment 模型

上游 Istio 的 Gateway API 默认开 `PILOT_ENABLE_GATEWAY_API_DEPLOYMENT_CONTROLLER`：每个 Gateway 对象对应一个自动生成的 `Deployment` + `Service`。Higress 在 `gateway/istio/deploymentcontroller.go` 末尾直接写明：

```go
// DeploymentController is removed by Higress
```

同目录的 `conversion.go` 里保留了上游的开关逻辑，但加了一层语义收紧：

```go
gatewayAPIDeploymentEnv = "PILOT_ENABLE_GATEWAY_API_DEPLOYMENT_CONTROLLER"

enableGatewayAPIDeploymentController = func() bool {
	_, explicitlySet := os.LookupEnv(gatewayAPIDeploymentEnv)
	return explicitlySet && features.EnableGatewayAPIDeploymentController
}()
```

即：**Helm 显式注入这个 env 且值为 true 才会启用**；`helm/core/values.yaml` 的默认值是 `false`。这样 Gateway 的 listener 不会各自生成工作负载，而是通过 Istio `Gateway` 上的 `Selector` 指向已有的网关 Pod：

```go
var selector map[string]string
if len(gatewayServices) != 0 {
	meta[model.InternalGatewayServiceAnnotation] = strings.Join(gatewayServices, ",")
	selector = managedGatewaySelector(obj.Name, &obj.Spec)
} else if useDefaultService {
	selector = defaultGatewaySelector
} else {
	// Protective programming. This shouldn't happen.
	continue
}
```

`defaultGatewaySelector` 来自 controller options 的 `GatewaySelectorKey` / `GatewaySelectorValue` 一对（Helm 里对应网关 Deployment 的标签），没有显式 `gatewayServices` 时直接落到这组标签上。由此得到的后果是：**Higress 的 Gateway API 与 Ingress 共享同一批 Envoy 实例，扩缩容、滚动升级都是网关 Deployment 自己的事**，`Gateway.spec.addresses` / 自定义 Service 只影响 Envoy 监听器怎么被路由到，不产生新 Pod。

### 与 Ingress 共存的边界

| 维度 | Ingress 入口 | Gateway API 入口 |
| --- | --- | --- |
| 控制器目录 | `pkg/ingress/kube/ingress` | `pkg/ingress/kube/gateway` + `gateway/istio` |
| 默认类名 | `ingressClass: higress` | `GatewayClass` 名 `higress`，controller `higress.io/gateway-controller` |
| TLS / ACME | 支持全局 TLS 配置与 ACME 自动签发（仅 Ingress） | 只认 listener 引用的 Secret；**ACME 不作用于 Gateway API 监听器** |
| 版本升级/状态写回 | annotation 驱动 | 由 `options.EnableStatus` 决定是否起 `status.Manager`，写回 GatewayClass/Gateway/ListenerSet/Route status |
| 生成物 | Istio `Gateway` / `VirtualService` / `DestinationRule` | 同左，但 Gateway 对象按 listener 拆分 |

## Controller Assembly

入口在 `pkg/ingress/kube/gateway/controller.go` 的 `NewController(client, options, xdsUpdater)`：

1. 用 `crdclient.NewForSchemas` 建一个只含 `GatewayClass` schema 的 store（`collections.PilotGatewayAPI()` 里只挑 `GatewayClass`）；`features.EnableGatewayAPIInferenceExtension` 为真时额外加 `collections.InferencePool`。
2. 调 `istiogateway.SetGatewayClassName(options.GatewayClass)` 设定默认 GatewayClass 名。
3. 构造 `defaultGatewaySelector`（`options.GatewaySelectorKey: options.GatewaySelectorValue`）。
4. 构造 `istiogateway.NewControllerWithDefaultGatewaySelector(...)`；`options.EnableStatus` 为真时 `status.NewManager(store)` 并 `istioController.SetStatusWrite(true, statusManager)`。
5. `List` 第一次调用时用 `CompareAndSwap(false, true)` 触发 `istioController.Reconcile(model.NewPushContext())`；`HasSynced` 也每次 Reconcile（保证 krt 图在首批 List 之后收敛）。

`Run` 有三件事：对 store 里每个 schema 注册 `onEvent`、起 `istioController.Run`、起 `statusManager`（不为 nil 时）。另外在 `Run` 路径上还会等 CRD 就绪后起 `NewClassController(client)`（`GatewayClass` 不存在就创建，冲突忽略，不做 leader election）、起 `tagWatcher`、起 `shadowServiceReconciler`（见 Inference Extension 一节）。

### GatewayClass 的默认值

`gatewayclass.go` 与 `pkg/config/constants` 定义：

| 常量 | 值 |
| --- | --- |
| `DefaultIngressClass` | `higress` |
| `DefaultGatewayClass` | `higress` |
| `ManagedGatewayController` | `higress.io/gateway-controller` |

- `SetGatewayClassName` 改自定义 class 名时，controller 名会变成 `higress.io/gateway-controller-<class>`，并重建 `classInfos` / `builtinClasses`。
- `getBuiltinClasses` 只留一个内置类；上游的 `default`、ambient 多网络项在 Higress 都被注释掉。
- `ClassController` 发现集群中没有这个 GatewayClass 时自动创建，`GetClassStatus` 的消息是 `"Handled by Higress controller"`。
- `gatewayclass_collection.go` 只认 `obj.Spec.ControllerName == managedGatewayController` 的 GatewayClass；`fetchClass` 在集群对象找不到时回退 `builtinClasses`（所以内置 class 允许集群里不存在）。

### 推送如何回到 Higress

Gateway API 的输入是 Istio fork 式的 krt 集合（直接 informer），输出要进 Higress 的 xDS 推送队列，靠的是 `onEvent` 往三个 handler 发**伪配置事件**：

```go
vsMetadata := config.Meta{
	Name:             name + "-" + "virtualservice",
	GroupVersionKind: gvk.VirtualService,
	// Set this label so that we do not compare configs and just push.
	Labels: map[string]string{constants.AlwaysPushLabel: "true"},
}
gatewayMetadata := ... // gateway-api-gateway
wasmPluginMetadata := config.Meta{
	Name:             "gateway-api-ai-endpoint-picker",
	GroupVersionKind: gvk.WasmPlugin,
	Labels:           map[string]string{constants.AlwaysPushLabel: "true"},
}
```

`AlwaysPushLabel: "true"` 让下游跳过 diff 直接推；三个事件分别对应 VirtualService、Gateway 和 WasmPlugin 三类 handler（第三个专为 Inference Extension 注入的 `ai-endpoint-picker` 插件）。`RegisterEventHandler` 只接这五类：VirtualService / Gateway / DestinationRule / EnvoyFilter / WasmPlugin。

## Translation: Inputs and Outputs

`gateway/istio/controller.go` 用 krt 组图，输入侧：

| 输入 | 条件 |
| --- | --- |
| Namespace / Service / Secret / ConfigMap | 总是 |
| GatewayClass / Gateway / HTTPRoute / GRPCRoute / TCPRoute / TLSRoute | 总是 |
| ListenerSet / ReferenceGrant / ServiceEntry / BackendTLSPolicy | 总是 |
| XBackendTrafficPolicy | 仅 `features.EnableAlphaGatewayAPI`，否则静态空集合 |
| InferencePool | 仅 `features.EnableGatewayAPIInferenceExtension`，否则静态空集合 |

输出是 `Outputs{ Gateways, VirtualServices, ReferenceGrants, DestinationRules, InferencePools, InferencePoolsByGateway }`。状态注册包括 `GatewayClassStatus`、`ListenerSetStatus`、`TCPRouteStatus` / `TLSRouteStatus` / `HTTPRouteStatus` / `GRPCRouteStatus`，以及 `FinalGatewayStatus`——注释里交代了为什么要单独一步：

```go
// FinalGatewayStatusCollection finalizes a Gateway status. There is a circular logic between Gateways and Routes to determine
// the attachedRoute count, so we first build a partial Gateway status, then once routes are computed we finalize it with
// the attachedRoute count.
```

即 Gateway 的 `listeners[].attachedRoutes` 是在 route attachment join 之后回填的，不是 Gateway 第一次计算时能拿到的。

<div style="text-align: center;">

![Gateway API 在 Higress 里的翻译路径](./img/higress-gateway-api-flow.svg)

</div>

<p style="text-align: center;">图 1. Gateway API 在 Higress 里的翻译路径：三类输入经 krt 图收敛为 Istio Gateway / Route / DestinationRule，InferencePool 走影子 Service，任何变更都由三个 AlwaysPush 伪事件推回 xDS。</p>

### krt 输出图的构建顺序与推送路径

`NewControllerWithDefaultGatewaySelector` 里 krt 集合的构造顺序是固定的，因为下游集合直接消费上游集合：

1. `GatewayClasses` → `ReferenceGrants` → `ListenerSets` → `Gateways`；
2. `InferencePools`（影子 Service 描述），随后建 `httpRoutesByInferencePool` 索引；
3. 四类路由集合 `tcpRoutes` / `tlsRoutes` / `httpRoutes` / `grpcRoutes`，共用 `RouteContextInputs`（其中的 `Grants` 就是上一步的 `ReferenceGrants`）；
4. `RouteAttachments`（四类路由 join）及其索引、`Ancestors`（后端 join）及其索引；
5. `DestinationRules`、`VirtualServices`（四类路由产出的 join）；最后是 `InferencePoolsByGateway` 索引和 `FinalGatewayStatus`。

所以顺序依赖链是：**ReferenceGrant 必须先于 Gateway/Route 构造**（TLS 证书与跨命名空间 backendRef 都在转换时查它），**Gateway 必须先于路由**（路由要算 parent 绑定），**路由必须早于 DestinationRule 与 VirtualService**（策略需要路由祖先，VS 需要路由结果），而 `attachedRoutes` 只能等 route attachment join 完再回填。变更推送按 `VirtualServices` → `DestinationRules` → `Gateways` → `InferencePools` 注册四个 krt handler：前三个把事件里的对象映射成 `model.ConfigKey` 集合，攒齐后调用一次 `xds.ConfigUpdate(&model.PushRequest{Full: true, ...})`；`InferencePools` 的 handler 不进 xDS，而是把影子 Service 的 key 投给 `shadowServiceReconciler`。`HasSynced()` 要求 `VirtualServices`、`DestinationRules`、`Gateways`、`ReferenceGrants` 四个集合以及所有 handler 都同步。

另外 `buildClient` 对 informer 的过滤器有个例外：除 Gateway 外的 CRD 都叠加 `c.inRevision` 按 revision 过滤；`Gateway` 对象只保留 `kc.ObjectFilter()`，因为 Gateway 既可能按 revision 又可能按 `istio.io/rev` tag 选择，过滤逻辑放在 `GatewayCollection` 里而不是 informer 层。

### ReferenceGrant 的消费路径

`ReferenceGrantsCollection` 把每条 `ReferenceGrant` 的 `from × to` 展开成 `ReferenceGrant{From, To, AllowAll, AllowedName}`：

- `from` 只接受 `Gateway` / `HTTPRoute` / `GRPCRoute` / `TLSRoute` / `TCPRoute` / `ListenerSet`，其它 kind 跳过（可能属于别的控制器）；
- `to` 只接受 `ConfigMap` / `Secret` / `Service` / `InferencePool`；
- `to` 的命名空间取自 ReferenceGrant 自身所在命名空间；`to.name` 缺省时 `AllowAll=true`，否则只允许这一个名字；没有"跨任意命名空间"的通配写法。

运行时按 `To → From` 建索引，两个查询入口都要求 **来源 kind、来源命名空间、目标 kind、目标命名空间、可选目标名字** 全部精确匹配：

| 调用点 | 场景 | 不满足时 |
| --- | --- | --- |
| `buildTLS` 的 `SecretAllowed` | Gateway 的 `certificateRefs` 或 `caCertificateRefs` 指向别的命名空间的 Secret/ConfigMap | listener 报 `InvalidListenerRefNotPermitted`（错误信息带 "missing a ReferenceGrant?"） |
| `buildDestination` 的 `BackendAllowed` | HTTPRoute/TCPRoute/TLSRoute/GRPCRoute 的 `backendRef` 指向别的命名空间的目标（Service、ServiceEntry hostname、ServiceImport、InferencePool 等） | 路由报 `InvalidDestinationPermit` |
| `gatewayController.SecretAllowed` | 外层 `GatewayController` 接口，把查询委托给同一份 `ReferenceGrants` | 返回 false |

`BackendTLSPolicy` 的 `caCertificateRefs` 目前只按 `LocalPolicyRef` 取同命名空间的 ConfigMap，源码注释明确说 Secret 跨命名空间尚未接通 ReferenceGrant，因此不经过上面的 `SecretAllowed` 路径。

### SupportedFeatures 的删减清单

`gateway/istio/supported_features.go` 比任何文档都直白：

```go
// Keep this list aligned with upstream Istio. These v1.6 features are present
// in the SDK but are not implemented by the current data plane translation.
var skippedExtendedFeatures = []features.Feature{
	features.GatewayBackendClientCertificateFeature,
	features.GatewayFrontendClientCertificateValidationFeature,
	features.GatewayFrontendClientCertificateValidationInsecureFallbackFeature,
	features.GatewayHTTPSListenerDetectMisdirectedRequestsFeature,
	features.TLSRouteModeTerminateFeature,
	features.TLSRouteModeMixedFeature,
	features.UDPRouteFeature,
}

var SupportedFeatures = features.AllFeatures.Clone().Delete(skippedExtendedFeatures...)
```

所以对 1.6.0 SDK 的真实支持面要写成：**Gateway / HTTPRoute / GRPCRoute / TCPRoute / TLSRoute（仅 Passthrough 语义）/ ListenerSet / BackendTLSPolicy / ReferenceGrant 可用；前端/后端 mTLS 校验、HTTPS 监听器的 misdirected-request 检测、TLSRoute 的 Terminate/Mixed 模式、UDPRoute 不支持**。

### 每个 listener 一个 Istio Gateway

`GatewayCollection` 对 `Gateway.spec.listeners` 逐个 `buildListener`，并为每个 listener 生成一个 Istio `Gateway`（单 server）：

```go
servers = append(servers, server)
...
meta := parentMeta(obj, &l.Name)
meta[constants.InternalGatewaySemantics] = constants.GatewaySemanticsGateway
meta[constants.InternalServiceAccount] = serviceAccountName
...
gatewayConfig := config.Config{
	Meta: config.Meta{
		Name:      kubeconfig.InternalGatewayName(obj.Name, string(l.Name)),
		Annotations: meta,
		Namespace: obj.Namespace,
	},
	Spec: &istio.Gateway{
		Servers: []*istio.Server{server},
		Selector: selector,
	},
}
```

同时做两件 Higress 特有的事：`defuseGatewaySecretTemplates` 把 secret 模板参数解掉；`validateParametersRef` 只接受 `ConfigMap` 类型的 `parametersRef`（不认其它资源）。`ListenerSet` 走 `ListenerSetCollection`，最后同样合并进 `servers` 和输出列表。

`conditions.go` 的 `generateSupportedKinds(l)` 决定每个 listener 允许挂哪些 Route：

| listener 协议 / 模式 | 允许的 Route kind |
| --- | --- |
| HTTP / HTTPS | HTTPRoute + GRPCRoute |
| TCP | TCPRoute |
| TLS，`mode == Passthrough` | TLSRoute |
| TLS，其它模式 | TCPRoute |
| UDP | 不支持（源码注释 `// UDP route not support`） |

## Route Conversion

`conversion.go` 把每条 Gateway API Route 的 rule 转成一条 Istio 路由对象，命名统一走 `generateRouteName(obj, routeType)`：

```go
func generateRouteName(obj config.Namer, routeType string) string {
	routeName := obj.GetName()
	if obj.GetNamespace() != higressconfig.PodNamespace {
		routeName = path.Join(obj.GetNamespace(), obj.GetName())
	}
	if routeType != "HTTP" {
		routeName = path.Join(routeType, routeName)
	}
	return routeName
}
```

- HTTPRoute 在 `convertHTTPRoute` 里生成 `VirtualService`（注释里说明"best practice is one HTTP route per route match"，所以每个匹配单独命名）。
- GRPCRoute 走 `convertGRPCRoute`，同样落到 VirtualService，但匹配字段是 gRPC 的 header / method。
- TCPRoute / TLSRoute 走 `convertTCPRoute` / `convertTLSRoute`，生成 Istio 的 `TCPRoute` / `TLSRoute`；`TLSRoute` 的 `Match` 由 `buildTLSMatch(obj.Spec.Hostnames)` 生成。
- 权重和为 0 时，按规范需要拒绝连接。源码没法直接给 TCP 造 fault，于是转成一条指向内部占位目的地的 0 权重路由：

```go
if tcpWeightSum(r.BackendRefs) == 0 {
	// The spec requires us to reject connections when there are no >0 weight backends
	// We don't have a great way to do it. TODO: add a fault injection API for TCP?
	return &istio.TCPRoute{
		Route: []*istio.RouteDestination{{
			Destination: &istio.Destination{
				Host:   "internal.cluster.local",
				Subset: "zero-weight",
				Port:   &istio.PortSelector{Number: 65535},
			},
			Weight: 0,
		}},
	}, nil
}
```

HTTPRoute 的 filter 支持面是白名单，未知类型直接报 `InvalidFilter`：

| HTTPRoute filter | 转换结果 |
| --- | --- |
| `RequestHeaderModifier` | `VirtualService.headers.request` |
| `ResponseHeaderModifier` | `VirtualService.headers.response` |
| `RequestRedirect` | `VirtualService.redirect` |
| `RequestMirror` | `VirtualService.mirrors`（会做 ReferenceGrant 校验） |
| `URLRewrite` | `VirtualService.rewrite` |
| `CORS` | `VirtualService.corsPolicy` |
| 其它（如 `ExtensionRef` 指向自定义资源） | `ConfigError{Reason: InvalidFilter}` |

重试通过 `r.Retry` 直接映射（源码里 `convertHTTPRoute` 在 filter 循环之后处理 `Retry`，不放进 filter 白名单）。

### 目标后端与 Higress 扩展

`buildDestination` 处理 `backendRefs`，默认是 Kubernetes Service（按 `ReferenceGrant` 校验跨 namespace 引用）。两个 Higress 扩展分支：

1. **注册中心服务**：`backendRefs[].group: networking.higress.io`、`kind: Service` 时，`to.Name` 直接当作注册中心里的服务名（例如 Nacos 的 `service-provider.DEFAULT-GROUP.public.nacos`），配合 `samples/gateway-api/demo.yaml` 里 `/by-nacos` 那条路由使用。这条分支弥补了 Gateway API 只能引用 Kubernetes Service 的限制。
2. **InferencePool**：`backendRefs[].group: inference.networking.x-k8s.io`、`kind: InferencePool` 时，要求 `features.EnableGatewayAPIInferenceExtension` 为真，否则报 `ConfigError("InferencePool is not enabled...")`；目标主机由 `InferencePoolServiceName(name).namespace.svc.<suffix>` 拼出，端口取影子 Service 的第一个端口（注释解释：路由始终指向第一个虚拟端口，cluster 聚合所有 `targetPort` 供 EPP 选 `PodIP:targetPort`）。

## Backend Policies

`backend_policies.go` 把两类策略聚合成每个 host 一条 `DestinationRule`：

- `BackendTLSPolicy`（标准 API，GA 路径）；
- `XBackendTrafficPolicy`（`gateway.networking.x-k8s.io` 的 alpha 资源，只有 `EnableAlphaGatewayAPI` 才进集合）。

两类都产出一个 `BackendPolicy` 记录（`SectionName`、`TLS`、`LoadBalancer`、`RetryBudget`、`CreationTime`），按 `TypedNamespacedNamePerHost`（目标 section + host）做索引，再合并：

```go
// We need to merge these by hostname into a single DR
allPolicies := krt.JoinCollection([]krt.Collection[BackendPolicy]{backendTrafficPolicies, backendTLSPolicies})
...
// Sort so we can pick the oldest, which will win.
// Not yet standardized but likely will be (https://github.com/kubernetes-sigs/gateway-api/issues/3516#issuecomment-2684039692)
pols := slices.SortFunc(i.Objects, func(a, b BackendPolicy) int {
	if r := a.CreationTime.Compare(b.CreationTime); r != 0 {
		return r
	}
	if r := cmp.Compare(a.Source.Namespace, b.Source.Namespace); r != 0 {
		return r
	}
	...
```

冲突规则是**最早创建者优先**（`CreationTime` → namespace → name），合成后的 DestinationRule 名字由 `generateDRName` 生成。这就是 `Gateway API` 侧配置 TLS 来源的唯一入口——没有 `BackendTLSPolicy` 就没有 `DestinationRule.spec.trafficPolicy.tls`，也没有别的注解入口。

## Inference Extension

Inference Extension 是把 LLM 推理路由的 EndpointPicker（EPP）接进 Gateway API：`InferencePool` 描述一组推理 Pod 与一个 EPP 引用，`HTTPRoute` 的 `backendRefs` 指向该池。

### 为什么要影子 Service

Gateway API / Istio 翻译只能对 Service / host 生效，而 `InferencePool` 不是 Service。`inferencepool_collection.go` 的做法是**为每个被路由引用的池生成一个影子 Service**：

- 仅当池被 HTTPRoute 通过 Gateway 引用（`gatewayParents` 非空）才创建，否则只清状态；
- 影子 Service 名字由 `InferencePoolServiceName` 生成，限长 `maxServiceNameLength = 63`，超长时截断并拼 `hashSize = 8` 位哈希；
- 用 label 关联：`InferencePoolRefLabel = "higress.io/inferencepool-name"`，以及从池的 endpointPickerRef 读出来的三个扩展配置标签：

```go
InferencePoolExtensionRefSvc         = "higress.io/inferencepool-extension-service"
InferencePoolExtensionRefPort        = "higress.io/inferencepool-extension-port"
InferencePoolExtensionRefFailureMode = "higress.io/inferencepool-extension-failure-mode"
```

- 影子 Service 由 `shadowServiceReconciler`（`controllers.NewQueue("inference pool shadow service reconciler", WithMaxAttempts(5))`）创建与修复（`reconcileShadowService` / `canManageShadowServiceForInference` / `translateShadowServiceToService`）；Service 事件里通过 `constants.InternalServiceSemantics == constants.ServiceSemanticsInferencePool` 识别影子 Service，label 丢了会从 old 对象找回。

### 两种 EPP 模式

`InferencePool` 的 `endpointPickerRef` 先被 `inferencePoolEndpointPickerMode` 分成两类：

| 模式 | 判定条件 | 控制面生成物 |
| --- | --- | --- |
| builtin | `group`/`kind`/`name` 同时等于 `kube.BuiltinInferenceEndpointPickerGroup/Kind/Name`（常量定义在 istio fork；`plugins/wasm-go/extensions/ai-endpoint-picker/README.md` 记录约定为 `extensions.higress.io` / `WasmPlugin` / `ai-endpoint-picker`） | 汇总所有 builtin 路由后生成一个 `WasmPlugin`，不生成 ext_proc |
| external | `group` 为空且 `kind` 为 `Service`（缺省 kind 也按 Service 处理） | 只把 EPP 的 FQDN/端口/failure-mode 写进 VirtualService 的 `Extra` 元数据，ext_proc 配置由 istio fork 消费生成 |

其它任何 group/kind 组合虽然也落入 external 模式，但会带出 `Unsupported ExtensionRef kind or implementation: ...` 状态，`ResolvedRefs=False`（`InvalidExtensionRef`）。

影子 Service 上的 label 是这两条路径的连线：builtin 时打 `constants.InferencePoolEndpointPickerModeLabel=builtin`；external 时写 `higress.io/inferencepool-extension-service`、`...-port`、`...-failure-mode` 三个 label。`buildDestination` 读到 builtin label 就置 `mode=builtin`，否则置 `enableExtProc=true`；external 模式要求三个 label 都非空，缺失时返回 `InferencePool service invalid, extensionRef labels not found`。路由目标统一指向影子 Service 的第一个端口。

路由转换阶段，每个 HTTPRoute 规则把对应 `inferencePoolConfig` 存进 VirtualService 的 `Extra[ConfigExtraPerRouteRuleInferencePoolConfigs][routeName]`，字段是 `Mode`、`FQDN`（`<label-svc>.<pool-ns>.svc.<domainSuffix>`）、`Port`、`FailureModeAllow`（仅 `fail-open` 为 true）。GRPCRoute 目前只有占位注释、没有 inference 逻辑。若同一路由名同时出现 builtin 与 external（不同池或不同规则撞名），`disambiguateHTTPRouteName` 会追加 rule/match 下标，合并后的 VS 还会把多个来源的 `Extra` 按路由名合并。

**builtin 路径的下游生成**在 `pkg/ingress/config/ingress_config.go` 的 `convertBuiltinInferenceEndpointPicker`：遍历所有 VirtualService 的上述 `Extra`，收集 `Mode==builtin` 的路由名，排序后生成唯一一个 `WasmPlugin`：

- `Name: higress-internal-ai-endpoint-picker`、`Namespace: m.namespace`；
- `Selector` 匹配网关 Pod 的 `GatewaySelectorKey/Value`；
- `PluginName: ai-endpoint-picker`，`Url` 取 `higressconfig.AIEndpointPickerPluginURL`（默认 `oci://higress-registry.cn-hangzhou.cr.aliyuncs.com/plugins/ai-endpoint-picker:2.0.1`）；
- `PluginConfig._rules_` 里每条规则只带 `_match_route_` 列表，不写权重等调优字段；`FailStrategy: FAIL_OPEN`。

插件 README 还记录了 builtin 模式下控制面会在最终 inference cluster 上配置唯一 `/metrics` health check 与 `store_metrics: true`（替换同 cluster 其它 health check）；这一步位于 fork 数据面翻译，主仓没有对应代码。反过来，**external 模式的 ext_proc 配置在主仓没有生成代码**：`enableExtProc` 只是路由转换期的校验开关，真正的 ext_proc filter 与 route 级配置由 istio fork 翻译 `Extra` 时产生（本机 `istio/` 子模块为空，无法回读）。

`pkg/ingress/kube/gateway/controller.go` 里的 `gateway-api-ai-endpoint-picker` 是 `onEvent` 发给 WasmPlugin handler 的**伪事件名**，用来触发重新 List/推送；它与上面生成的 WasmPlugin 对象名 `higress-internal-ai-endpoint-picker` 不是同一个字段。

### 与其他 EnvoyFilter 在 filter 链上的关系

Gateway API 控制器虽然声明了 `envoyFilterHandlers` 并在 `RegisterEventHandler` 里接收 `gvk.EnvoyFilter`，但 `onEvent` 只分发 VirtualService、Gateway、WasmPlugin 三个伪事件，**Gateway API 翻译本身不产出 EnvoyFilter**，因此不存在"Gateway API 的 EnvoyFilter 与 mcp-session 抢顺序"的问题。`higress-config` 侧确实产出 EnvoyFilter，其锚点是固定的：

- `mcpServer` 控制器：`golang-filter-mcp-session` 用 `INSERT_AFTER` 挂在 `envoy.filters.http.cors` 之后；`golang-filter-mcp-server` 用 `INSERT_BEFORE` 插在 `envoy.filters.http.router` 之前；两份都另带一条 `EXTENSION_CONFIG` 的 `ADD`。
- `global-option` 控制器：`addXRealIpHeader` 是 `ROUTE_CONFIGURATION` 上的 `MERGE`，给路由加 `request_headers_to_add`（`x-real-ip: %REQ(X-ENVOY-EXTERNAL-ADDRESS)%`，`append: false`）；`disableXEnvoyHeaders` 是 `HTTP_FILTER` 上的 `REPLACE`，匹配到 router 子 filter 后写入 `suppress_envoy_headers: true` 的 Router typed_config。
- 多个独立 EnvoyFilter 对象之间的全局应用先后由 Istio fork 排序，主仓只决定这些过滤器的匹配锚点；能确定的是 mcp-session 相对 cors 在后、mcp-server 相对 router 在前。

`samples/gateway-api/` 在 v2.2.5 只有 `demo.yaml` 一个示例文件：GatewayClass `higress-gateway` + Gateway `higress-gateway`（HTTP 80，`*.gateway-api.com`）+ HTTPRoute `http`（带 `RequestHeaderModifier` 指向 `foo-service:5678`，另一条 `/by-nacos` 走 `networking.higress.io` 注册中心服务），没有其它示例需要对照。

## Status

Ingress / Knative 与 Gateway API 两条状态路径的对照见 [Controller](/docs/CS/Framework/Higress/Controller.md)。

- `options.EnableStatus` 为真才起 `status.Manager`，并 `SetStatusWrite(true, statusManager)`；discovery 容器对应的 Helm env 是 `PILOT_ENABLE_GATEWAY_API_STATUS=false`、`PILOT_ENABLE_GATEWAY_API=false`，即**status 只由 controller 侧的 `higress-core` 写**。
- 状态对象：GatewayClass、Gateway、ListenerSet、HTTPRoute / GRPCRoute / TCPRoute / TLSRoute。
- `FinalGatewayStatusCollection` 在 route attachment 算完之后回填 `listeners[].attachedRoutes`；`ListenerSetStatusCollection`、`reportGatewayStatus` 等负责把 listener 的 programmed / 条件写回。
- 未处理的 GatewayClass（`classInfo.disableRouteGeneration` 为真）会得到 `reportUnmanagedGatewayStatus`，不会生成 translation 对象。

## Version Pins and Helm

| Helm 值 | 默认 | 作用 |
| --- | --- | --- |
| `global.enableGatewayAPI` | `true` | `PILOT_ENABLE_GATEWAY_API`，决定 `higress-core` 是否装配 Gateway API 控制器 |
| `global.enableGatewayAPIDeploymentController` | `false` | `PILOT_ENABLE_GATEWAY_API_DEPLOYMENT_CONTROLLER`，只有显式注入才会走 Deployment 模型 |
| `global.enableAlphaGatewayAPI` | `false` | `PILOT_ENABLE_ALPHA_GATEWAY_API`，打开 `XBackendTrafficPolicy` 与 alpha 路由语义 |
| `global.enableInferenceExtension` | `false` | `ENABLE_GATEWAY_API_INFERENCE_EXTENSION`，打开 `InferencePool` 与影子 Service 协调器 |

`controller-deployment.yaml` 对两个容器分别注入：

- `higress-core`：`PILOT_ENABLE_GATEWAY_API={{ global.enableGatewayAPI }}`、`PILOT_ENABLE_GATEWAY_API_DEPLOYMENT_CONTROLLER={{ global.enableGatewayAPIDeploymentController }}`、`PILOT_ENABLE_ALPHA_GATEWAY_API={{ global.enableAlphaGatewayAPI }}`，`enableInferenceExtension` 时加 `ENABLE_GATEWAY_API_INFERENCE_EXTENSION=true`；
- `discovery`：`PILOT_ENABLE_GATEWAY_API=false`、`PILOT_ENABLE_ALPHA_GATEWAY_API=false`、`PILOT_ENABLE_GATEWAY_API_STATUS=false`，只保留 deployment controller 开关值。

v2.2.5 内置的示例在 `samples/gateway-api/demo.yaml`：GatewayClass `higress-gateway`（`controllerName: higress.io/gateway-controller`）、Gateway `higress-gateway`（ns `higress-system`，listener HTTP 80、hostname `*.gateway-api.com`、`allowedRoutes` 全放行）、HTTPRoute `http`（`parentRefs` 指向 `higress-system/higress-gateway`，一条带 `RequestHeaderModifier` 指向 `foo-service:5678`，一条 `/by-nacos` 用 `group: networking.higress.io` 指向 Nacos 服务）。

## Troubleshooting

| 现象 | 先查什么 |
| --- | --- |
| Gateway 起了但没有任何 xDS 变化 | 首轮 `List` 是否已经把 `resourceUpToDate` 置真并 Reconcile；`onEvent` 的三个伪事件只触发 VirtualService / Gateway / WasmPlugin 三类 handler，其它 CRD（如 `BackendTLSPolicy`）改动是经过 krt 重算 + `onEvent` 间接触发推送的 |
| Gateway 没拿到地址 / 连到别的 Pod | 没写 `gatewayServices` 时会用 `defaultGatewaySelector`；看 Gateway Deployment / Service 的标签是否与 options 里那对 key/value 一致 |
| HTTPRoute filter 被拒 | 看 status 里是不是 `InvalidFilter`，对照白名单表；`ExtensionRef` 不在白名单 |
| TLSRoute 连不上 | 只支持 Passthrough 语义；`TLSRouteModeTerminate` / `Mixed` 在 `skippedExtendedFeatures` 里 |
| 跨 namespace backendRef 不生效 | ReferenceGrant 是否齐全；DestinationRule 合并冲突时是**最早创建**的那条策略胜出，不是最后写的 |
| InferencePool 报未启用 | `global.enableInferenceExtension` 没开，或者 controller 没带 `ENABLE_GATEWAY_API_INFERENCE_EXTENSION=true` |
| GatewayClass 一直缺 | `ClassController` 会自动建默认 class，但要求 `Run` 等到 `GatewayClass` CRD 可读；自定义 class 名时看 controller 名是否变成了 `higress.io/gateway-controller-<class>` |

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`<higress-2.2.5>`，本页所有机制结论均来自 `pkg/ingress/kube/gateway/` 与 `pkg/ingress/kube/gateway/istio/`，Helm 默认值来自 `helm/core/values.yaml` 与 `helm/core/templates/controller-deployment.yaml`。
- 只贴原文片段，不写行号；连续代码块为真实上下文摘录，表格里的"不支持"均对照 `skippedExtendedFeatures` 或源码注释。

### Disproved Claims

- ❌ "Gateway API 控制器默认关闭"——v2.2.5 `enableGatewayAPI: true`，关闭的是 **Deployment 控制器**（`enableGatewayAPIDeploymentController: false`）。
- ❌ "每个 Gateway 自动生成一套 Deployment/Service"——`deploymentcontroller.go` 在 Higress 被移除，只有显式 env 才启用上游模型；默认走 `defaultGatewaySelector` 共享网关。
- ❌ "支持 UDPRoute / TLSRoute Terminate / 前后端 mTLS 校验"——都在 `skippedExtendedFeatures` 里。
- ❌ "Gateway API 也可以像 Ingress 一样用全局 ACME 证书"——Gateway listener 的证书只来自引用的 Secret，ACME 仅挂在 Ingress 模式。
- ❌ "多 Gateway API 策略冲突按最新生效"——DestinationRule 合并按 `CreationTime` 最早者胜出。
- ❌ "`ExtensionRef` 可以把自定义 filter 插进 HTTPRoute"——filter 是白名单，其它类型一律 `InvalidFilter`。
- ❌ "Gateway API 翻译会产出 EnvoyFilter 并与 mcp-session 竞争 filter 顺序"——`onEvent` 只发 VirtualService / Gateway / WasmPlugin 三类事件，Gateway API 不产出 EnvoyFilter。
- ❌ "external EPP 的 ext_proc 配置由主仓 controller 生成"——主仓只把 `endpointPicker` 的 FQDN/端口/failure-mode 写入 VirtualService 的 `Extra`，ext_proc 由 fork 翻译层消费。

## Unverified

- external EPP 模式下 ext_proc filter 的实际 Envoy 配置与插入点位于 istio fork 的翻译层（本机 `istio/` 子模块为空），主仓只能核实到 `Extra` 元数据与 `enableExtProc` 校验；builtin 模式下 fork 对 inference cluster 附加的 `/metrics` health check 与 `store_metrics` 同样不在主仓。
- 多个独立 EnvoyFilter（`global-option`、`mcp-session`、`mcp-server`）之间的全局应用顺序由 istio fork 的 EnvoyFilter 排序逻辑决定，本仓只核实各自声明的匹配锚点与 patch 操作。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)
- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)
- [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)
- [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)

## References

- [Gateway API 官方文档](https://gateway-api.sigs.k8s.io/)
- [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/)
- [Higress Gateway API 使用文档](https://higress.cn/docs/latest/user/gateway-api/)
- [Istio Gateway API 任务](https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/)