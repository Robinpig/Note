## Introduction

Higress 是阿里巴巴开源、已进入 CNCF Sandbox 的云原生 API 网关，构建在 Istio 与 Envoy 之上，用 Wasm 插件（Go / Rust / C++ / AssemblyScript，以及进程外的 golang-filter）扩展能力。它诞生于阿里内部，用来解决 Tengine 在 reload 时损伤长连接、以及对 gRPC / Dubbo 流量负载均衡能力不足的问题；阿里云基于它构建云原生 API 网关产品，并用它支撑通义千问 App、百炼大模型 API、PAI 平台等 AI 业务。

官方给出的使用场景是**四条**而不是三条：AI 网关、Kubernetes Ingress 网关、微服务网关、安全防护网关。把它们看成同一台网关的四个侧面是对的——[什么是 AI 网关](https://higress.ai/docs/latest/overview/what-is-higress/)的原文口径是 "AI Gateway = AI Native API Gateway"，即 AI 场景下 API 研发 / 供应 / 消费 / 观测各自演进出新能力，而不是另做一个产品。

它没有"一个魔法优化撑起全部"的叙事。Higress 的形状是被一个约束推出来的：**不重写数据面，也不重写 xDS 控制面，而是写一层翻译器，把四种配置入口接到别人已经写好的 Envoy 与 Istio pilot 上**。下面每条设计选择，都是对这个约束的一次回答。

| 设计 | 带来的直接后果 |
| :-- | :-- |
| 数据面直接内嵌 Envoy（`gateway` 镜像，`proxy router` 启动） | 路由、集群、TLS、限流语义全是 Envoy 的；Higress 只把配置翻译成 xDS，不自己解析 HTTP |
| 控制面不重写 xDS：编译期 replace 到 istiod 的 fork，`pilot/pkg/xds` 直接编进 `higress serve` | 白拿 Istio 的 xDS 与 CRD 语义；代价是紧跟 fork 内部 API（`go.mod` 的 replace 全指向 `./external/*`），fork 未 checkout 时 fork 内部默认值本地不可核 |
| 四种配置入口（Ingress / Gateway API / 自有 CRD / nginx 兼容 annotation）都翻译成同一组 Istio 资源 | 一套路由模型吃多种入口；迁移期可以保留原注解，但前缀与优先级有硬边界（见 [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)） |
| 控制器 Pod 里两个容器：`higress-core`（翻译 + MCP-over-XDS 源）与 `discovery`（pilot fork，负责下发） | 翻译与下发解耦成同 Pod loopback 上的一次反向 pull；两者仍是两个进程，共享 `/etc/istio/config` 挂载的 `higress-config` |
| 插件是 CRD 数据（`WasmPlugin`）+ OCI 镜像，不编进网关二进制 | 插件热更新走 ECDS；插件与网关镜像可独立升级，代价是二进制供应链（镜像 / digest）变成安全边界 |
| 不要求有 Kubernetes：standalone 用 `sample-apiserver` 的 fork 补一个假 kube-apiserver | 控制面只依赖"有一个能 list/watch 的配置源"；CR 落 Nacos 或本地文件树，etcd 不是必需品 |

> [!NOTE]
> **基线：v2.2.5。** 本子树各分册的源码引证都已按这一版校准：路径相对仓库根、不标行号，默认值取 `helm/core/values.yaml`、模板与源码字段而非旧文档。已经过期的口径（默认值翻转过、容器名记错、把文档表当源码布局）集中在末尾的 [Verification Protocol](#verification-protocol) 与各分册的 `## Unverified`，照旧资料 grep 扑空时先去那里。

读之前先校准几处直觉，每条都在下文或对应分册里有出处：

- `global.enableIstioAPI` 与 `global.enableGatewayAPI` 在 v2.2.5 的 Helm 默认值是 **`true`** 不是 `false`；但 `hgctl` 的 `k8s` profile 会把两者显式改回 `false`（`local-k8s` 才是 `true`）——装法不同，结论不同
- `pilot.env.PILOT_SCOPE_GATEWAY_TO_NAMESPACE` 默认是 **`"false"`**，不是 `true`
- `controller.automaticHttps.enabled` 默认 **`true`**：自动签发证书开箱即开，监听 `:8889`，但只有 HTTP-01 一条路
- `controller.replicas` 默认 **1**、`gateway.replicas` 默认 **2**、`gateway.kind` 默认 `Deployment`；gateway Service 默认 `LoadBalancer`（80 / 443），controller Service 默认 `ClusterIP`
- `global.enablePluginServer`、`global.enableRedis`、`global.o11y.enabled` 默认都是 **`false`**：模板里有这些对象，不代表默认会创建
- `global.onlyPushRouteCluster` 默认 **`true`**（映射为 `PILOT_FILTER_GATEWAY_CLUSTER_CONFIG`），`global.enableDeltaXDS` 默认 **`true`**（`ISTIO_DELTA_XDS`），`global.enableH3` 默认 `false`
- 控制器二进制只有两个子命令：`higress serve` 与 `higress version`；`discovery` 容器跑的是另一份二进制 `pilot discovery`
- `higress-config` 的 `mesh` 段不归 Higress 控制器解析：`pkg/bootstrap/server.go` 注入的是测试用的空 `MeshConfig`

## Source Baseline

本子树所有源码引证都以这份官方源码树为准，路径口径与默认值的取证方式先在这里说清，后文不再重复：

`<higress-2.2.5>`

- 版本取自 `VERSION`（`v2.2.5`），`helm/core/Chart.yaml` 与 `helm/higress/Chart.yaml` 的 `appVersion` 同为 `2.2.5`
- 它是**主仓源码树**，`istio/` 与 `envoy/` 只是空的 submodule 挂载点，`external/` 默认不存在——两者都由 `make prebuild` 从子模块拷出来
- 文中路径一律相对仓库根（如 `pkg/bootstrap/server.go`），不写行号；代码块是原文摘录，非连续处标 `// ...` 并在块外写明省略范围
- 默认值优先取 `helm/core/values.yaml`、`helm/core/templates/` 与 Go 字段，取不到才退回官方文档；文档与源码冲突时以源码为准
- 独立部署（standalone）形态的事实来自另一份源码树 `<higress-standalone-2.2.5>`（`aio-v2.2.5`），只用于 [Standalone and All-in-One](/docs/CS/Framework/Higress/Standalone_and_AllInOne.md)
- 本机还有一份 codegraph 索引 `.codegraph/codegraph.db`，只用来定位跨文件关系，不单独构成事实（口径见 [Call Graph](/docs/CS/Framework/Higress/Call_Graph.md)）
- 两个外部仓库不在本机工作树里：istio-1.27 fork 与 higress-console；凡引用 fork 内部实现或 console 行为的结论，都保留为前次离线核实，换机器需重测

## Quick Start

最快的两条路：集群里用 Helm，单机用 all-in-one 镜像。

```shell
# 官方仓库口径（README）
helm install higress -n higress-system higress.io/higress --create-namespace

# 用本仓 chart 安装：helm/higress 是含 console 的总 chart，helm/core 只有控制面 + 数据面
cd helm/higress && helm dependency build
helm install higress helm/higress -n higress-system --create-namespace --set 'global.local=true'

# 只装核心 chart（Makefile 的 install-dev 就是这么装的）
helm install higress helm/core -n higress-system --create-namespace --set 'global.local=true'

# 单机 all-in-one（独立仓库发布的镜像）
docker run -d --rm --name higress-ai -v ${PWD}:/data \
        -p 8001:8001 -p 8080:8080 -p 8443:8443 \
        higress-registry.cn-hangzhou.cr.aliyuncs.com/higress/all-in-one:latest
```

`global.local=true` 是给 kind / 本地集群的开关：gateway 副本强制为 1、不设 resources；controller 的探针与端口不变。all-in-one 的三个端口分别是 8001 控制台、8080 HTTP、8443 HTTPS。

控制面自己在 `higress serve` 上监听三个地址（`pkg/cmd/server.go` 的默认值）：`--httpAddress=:8888`（`/ready` 与 `/debug/*`）、`--certHttpAddress=:8889`（自动证书 HTTP-01）、`--grpcAddress=:15051`（MCP-over-XDS 源）。起没起来只看一个信号：Helm 的 controller 探针就是 `GET /ready`（8888），它遍历 `readinessProbes` 里的 `xds` 检查 `DiscoveryServer.IsServerReady()`。

装完长什么样，以及三个"模板存在但默认关闭"的可选件：

<div style="text-align: center;">

![默认 Helm 装出来的三块与三个默认关闭的可选件](./img/higress-topology.svg)

</div>

<p style="text-align: center;">图 1. 默认 Helm 装出来的三块与三个默认关闭的可选件：上面一行是入口链路，中间是控制器 Pod 与 console、K8s API，下面三个虚线框在默认 values 下不会被创建。</p>

从源码构建则完全靠 `Makefile.core.mk`，且几乎所有目标都以 `prebuild` 为前置：

```shell
make prebuild              # 把 istio/* 与 envoy/* 子模块拷进 external/ 并 go mod tidy；go.mod 的 replace 全指着它
make build                 # 只产一个二进制 ./cmd/higress（serve / version）
make build-pilot-local     # 下发用的 pilot 镜像（docker.pilot）
make build-gateway-local   # 数据面镜像（proxyv2，含 golang-filter 两个 filter）；改了 Envoy 本体才要 make build-envoy
make docker-build          # 控制面镜像（目标注释写明 Build and push，需要先设 HUB / TAG）
```

`hgctl` 是独立发行线（顶层独立 go module，`make build-hgctl`），装集群、看 profile、抓 xDS 快照都在它那里，命令树见 [Source Map](/docs/CS/Framework/Higress/Source_Map.md)；部署形态与升级顺序见 [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)。

## Architecture

Higress 的架构判断只有一句话：**它不重写数据面，也不重写服务网格控制面，它写的是一层"翻译器"**。Ingress、Gateway API、Higress 自有 CRD、nginx 兼容 annotation 四种配置入口，全部被翻译成 Istio API 对象，经一个 istiod 的 fork 生成 xDS 下发给内嵌 Envoy 的数据面。理解了这条链路，很多看起来矛盾的现象就有了统一解释——为什么它能同时吃四种配置入口、为什么内置的 `istio` 不等于独立安装的 Istio、为什么一个 CRD 必须叫 `default` 才生效。

组件与官方口径（v2.2.5）：

| 组件 | 角色 | 实现形态（Helm 默认） |
| :-- | :-- | :-- |
| **Higress Console** | 管理面 | 独立子 chart `higress-console`（`helm/higress/Chart.yaml` 的依赖，版本 `2.2.5`）；主仓不含其源码与模板 |
| **Higress Controller** | 控制面 | Deployment `higress-controller`，`controller.replicas` 默认 **1**，Service 类型 `ClusterIP`（8888 / 8889 / 15051）。Pod 里两个容器：`higress-core`（镜像 `higress`，args 以 `serve` 开头）与 `discovery`（镜像 `pilot`，args 以 `discovery` 开头） |
| **Higress Gateway** | 数据面 | Deployment / DaemonSet `higress-gateway`，`gateway.replicas` 默认 **2**、`gateway.kind` 默认 `Deployment`；Service 默认 `LoadBalancer`（80 / 443）；容器 `higress-gateway` 跑 `proxy router` |
| **Plugin Server** | 可选的插件分发面 | `global.enablePluginServer` 默认 `false`；开启时 `pluginServer.replicas` 为 2，接 Console 的镜像 pattern 做本地 HTTP 分发（见 [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)） |

官方对 Controller 的定义逐字是"会连接 Istio，用于生成 Istio API 对象，通过 xDS 协议发送给 Istio"（[组件编译说明](https://higress.ai/docs/latest/dev/architecture/)）——这句读起来别扭，但它精确地描述了分工：**生成对象的是 `higress-core`，把对象变成 xDS 的是 `discovery`**。

<div style="text-align: center;">

![Higress 的两半与中间的两次 pull](./img/higress-decomposition.svg)

</div>

<p style="text-align: center;">图 2. Higress 的两半与中间的两次 pull：上面是四种入口；中间控制器 Pod 的两个容器之间是一次反向 pull（:15051），向下是一次 xDS 下发（:15012）。</p>

### Control Plane and Data Plane

`higress-core` 与 `discovery` 之间没有 RPC 框架、没有注册中心，只有一个被配置出来的一致性契约：`helm/core/templates/configmap.yaml` 把下面这段写进 `higress-config` 的 `mesh` 段（pilot 容器把它当 `/etc/istio/config` 读）：

```yaml
    configSources:
      - address: "xds://127.0.0.1:15051"
    {{- if or .Values.global.enableIstioAPI .Values.global.enableGatewayAPI }}
      - address: "k8s://"
    {{- end }}
```

这就是"pilot 反向 pull"的全部机关：`higress-core` 在 `:15051` 把自己的翻译结果暴露成一个 xDS 源（六个 collector，见下），`discovery` 容器里的 pilot 把它当普通 config source 拉走；当 `enableIstioAPI` 或 `enableGatewayAPI` 为真时，再额外挂一个 `k8s://` 源。`discovery` 把两者合成自己的 `PushContext` 后再生成 LDS / RDS / CDS / EDS，经 `controller.<ns>.svc:15012` 提供给网关。

> [!IMPORTANT]
> **fork 是编译期硬前提，不是另一个可替换的依赖。** `go.mod` 把 Istio 与 go-control-plane 的全部 replace 指向构建期生成的 `./external/*`：
>
> ```text
> replace istio.io/api => ./external/api
> replace github.com/envoyproxy/go-control-plane => ./external/go-control-plane
> replace github.com/envoyproxy/go-control-plane/contrib => ./external/go-control-plane/contrib
> replace github.com/envoyproxy/go-control-plane/envoy => ./external/go-control-plane/envoy
> replace istio.io/pkg => ./external/pkg
> replace istio.io/client-go => ./external/client-go
> replace istio.io/istio => ./external/istio
> replace github.com/alibaba/higress/hgctl => ./hgctl
> ```
>
> `pkg/bootstrap/server.go` 直接 import `pilot/pkg/xds`、`pilot/pkg/config/aggregate`、`pilot/pkg/serviceregistry/aggregate`，把同一个 `*xds.DiscoveryServer` 指针分别交给翻译层与证书模块。所以 `higress serve` 这一侧与 pilot 的耦合是编译期 + 内存对象级；而部署面上的 `discovery` 容器是另一个进程，两者靠同 Pod 的 loopback 相连。旧稿"没有独立 pilot 进程"只在"不另起外部 istiod 服务"这层成立，容器级仍是两个进程。逐跳证据在 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)。

`NewServer` 的初始化顺序就是控制面的完整骨架（`pkg/bootstrap/server.go`）；每个 init 函数具体建了什么对象、`Start` 的两道就绪门、HTTP 管理面与停机路径，逐段拆在 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)：

```go
	initFuncList := []func() error{
		s.initKubeClient,
		s.initXdsServer,
		s.initHttpServer,
		s.initConfigController,
		s.initRegistryEventHandlers,
		s.initAuthenticators,
		s.initAutomaticHttps,
	}
```

其中 `initXdsServer` 先造 `DiscoveryServer`，再登记 Higress 自己的六个 MCP generator，并为 `collections.Pilot.All()` 里其余每个 GVK 填一个恒返回空资源的 `FallbackGenerator`（省略处为 `ProxyNeedsPush` 与启动 goroutine 两段）：

```go
	s.xdsServer = xds.NewDiscoveryServer(s.environment, s.RegistryOptions.KubeOptions.ClusterAliases, krt.GlobalDebugHandler)
	generatorOptions := mcp.GeneratorOptions{KeepConfigLabels: s.XdsOptions.KeepConfigLabels, KeepConfigAnnotations: s.XdsOptions.KeepConfigAnnotations}
	s.xdsServer.Generators[gvk.WasmPlugin.String()] = &mcp.WasmPluginGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.DestinationRule.String()] = &mcp.DestinationRuleGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.EnvoyFilter.String()] = &mcp.EnvoyFilterGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.Gateway.String()] = &mcp.GatewayGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.VirtualService.String()] = &mcp.VirtualServiceGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	s.xdsServer.Generators[gvk.ServiceEntry.String()] = &mcp.ServiceEntryGenerator{Environment: s.environment, Server: s.xdsServer, GeneratorOptions: generatorOptions}
	for _, schema := range collections.Pilot.All() {
		gvk := schema.GroupVersionKind().String()
		if _, ok := s.xdsServer.Generators[gvk]; !ok {
			s.xdsServer.Generators[gvk] = &mcp.FallbackGenerator{Environment: s.environment, Server: s.xdsServer}
		}
	}
```

这句话的推论是：**除 Gateway / VirtualService / DestinationRule / EnvoyFilter / ServiceEntry / WasmPlugin 六类之外，Pilot 自带的其他 collection 在这台网关上永远是空的**——它们不是"没配"，而是被 `FallbackGenerator` 主动吞掉了。另一个显式取舍是 `ProxyNeedsPush` 恒返回 `true`，即放弃 pilot 的按需推送优化，代价是推送放大，换来的是翻译侧无需精确维护依赖。

**内置的 istio 不等于 Istio。** `discovery` 容器是 istiod pilot 模块的 fork，若干网格能力在这套形态里被默认关掉——从 Helm 参数直接可读：`PILOT_ENABLE_METADATA_EXCHANGE` 默认 **false**、`PILOT_ENABLE_CROSS_CLUSTER_WORKLOAD_ENTRY` 默认 **false**、`VALIDATION_ENABLED` 默认 **false**、`PILOT_SCOPE_GATEWAY_TO_NAMESPACE` 默认 **false**（v2.2.5；旧资料常写成 true）；上游控制面的 `PILOT_ENABLE_GATEWAY_API` / `PILOT_ENABLE_ALPHA_GATEWAY_API` 在 discovery 容器里硬编码为 `false`，Gateway API 由 `higress-core` 容器自己监听。需要完整服务网格能力时应当单独安装 Istio。

### Translation Chain

配置流转分四步，前三步在 `higress-core` 容器里：

<div style="text-align: center;">

![一条配置的四步](./img/higress-translation-chain.svg)

</div>

<p style="text-align: center;">图 3. 一条配置的四步：按编号自上而下；前三步在 higress-core 容器里完成，第四步由 discovery 容器（pilot fork）做。</p>

1. **监听**。`pkg/ingress/kube/` 下的各子控制器用 informer 机制监听 K8s 资源变化：`ingressv1`（优先）或 `ingress`、`gateway`（Gateway API）、`kingress`（Knative）、`mcpbridge`、`wasmplugin`、`http2rpc`、`configmap`、`secret`、`mcpserver`。监听范围由全局参数决定：`global.ingressClass`（默认 `higress`；设为 `nginx` 则监听 class 为 nginx **或为空**的 Ingress，设为空字符串则监听集群内全部 Ingress——这是平滑迁移期的关键开关）、`global.watchNamespace`（默认空，非空则只监听该命名空间，用于"每个业务命名空间一套独立网关"的多租户形态）、`global.gatewayClass`（默认 `higress`）、`global.enableIstioAPI` / `global.enableGatewayAPI`（v2.2.5 Helm 默认都是 `true`；`hgctl` 的 `k8s` profile 会显式改成 `false`）。`AddLocalCluster` 把子控制器挂进两张表，Ingress API 版本与 Gateway API 开关都在这里分流：

   ```go
   	var ingressController common.IngressController
   	v1 := common.V1Available(m.localKubeClient)
   	if !v1 {
   		ingressController = ingress.NewController(m.localKubeClient, m.localKubeClient, options, secretController)
   	} else {
   		ingressController = ingressv1.NewController(m.localKubeClient, m.localKubeClient, options, secretController)
   	}
   	m.remoteIngressControllers[options.ClusterId] = ingressController
   	if features.EnableGatewayAPI {
   		m.remoteGatewayControllers[options.ClusterId] = gateway.NewController(m.localKubeClient, options, m.XDSUpdater)
   	}
   ```

2. **翻译**。核心实现是 `pkg/ingress/config/ingress_config.go` 的 `IngressConfig`（`pkg/ingress/translation/translation.go` 的 `IngressTranslation` 还包着 Knative 那一份）。它实现的接口自带边界声明：`Create / Update / UpdateStatus / Patch / Delete` 一律返回 `ErrUnsupportedOp`，只有 `List` 是真的——**每次列表都从子控制器当场全量重算，产物不缓存**。入口白名单与 `pkg/ingress/kube/common/schema.go` 的 `IngressIR` 严格对应：

   ```go
   func (m *IngressConfig) List(typ config.GroupVersionKind, namespace string) []config.Config {
   	if typ != gvk.Gateway &&
   		typ != gvk.VirtualService &&
   		typ != gvk.DestinationRule &&
   		typ != gvk.EnvoyFilter &&
   		typ != gvk.ServiceEntry &&
   		typ != gvk.WasmPlugin {
   		return nil
   	}
   ```

   ```go
   var IngressIR = collection.NewSchemasBuilder().
   	MustAdd(collections.DestinationRule).
   	MustAdd(collections.EnvoyFilter).
   	MustAdd(collections.Gateway).
   	MustAdd(collections.ServiceEntry).
   	MustAdd(collections.VirtualService).
   	MustAdd(collections.WasmPlugin).
   	Build()
   ```

   `List` 的主干是 `listFromIngressControllers` 与 `listFromGatewayControllers` 两路合并：先各自 `List()`，再 `SortIngressByCreationTime`（**这个排序是冲突路由归属的确定性来源**），再 `createWrapperConfigs`，最后按目标 GVK 走 `convertGateways` / `convertVirtualService` / `convertDestinationRule` / `convertEnvoyFilter` / `convertServiceEntry` / `convertWasmPlugin`。`EnvoyFilter` 走独立分支：先合 `configmapMgr.ConstructEnvoyFilters()` 从 `higress-config` 派生的那批，再拼 `cachedEnvoyFilters`。文档明确写出的产物有两类：自定义 CRD 变更"实现相关业务逻辑，比如生成 istio EnvoyFilter 等"（[自定义 CRD 开发指引](https://higress.ai/docs/latest/dev/customresourcedefinition/)），以及 Higress `WasmPlugin` → Istio `WasmPlugin` 的 `convertIstioWasmPlugin`。至于 Ingress 侧，[源码阅读指引](https://higress.ai/docs/latest/dev/code/)的表述是"把 Ingress 资源转换为 Istio 资源"，**并未逐字列出 VirtualService / DestinationRule**——把它们写进对照表是合理的推断，但从源码看已经是事实。

3. **汇聚**。`pkg/ingress/mcp` 不是 MCP 协议服务，而是 `DiscoveryServer.Generators` 的替换层：六个 Generator 每个 `Generate` 的第一动作都是 `Environment.List(gvk.X, NamespaceAll)`，把对象包成 `mcp/v1alpha1.Resource` 交给在 `:15051` 监听的 gRPC xDS server；私有扩展（`config.Extra`）靠 protobuf unknown field 夹带。六个 `GenerateDeltas` 全都是 `// TODO: delta implement`，目前只有 `ServiceEntryGenerator` 声明了 delta 接口，生产形态回退全量（见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)）。

4. **下发**。`discovery` 容器里的 pilot 反向 pull 后生成 xDS，经 ADS / LDS 推给数据面。`global.onlyPushRouteCluster` 默认 **`true`**，即对 K8s 服务**只推送被路由关联到的 cluster**——副本数多、Service 多的集群里，这个默认值直接控制 Envoy 的内存与推送体量。Wasm 插件的热更新是另一条路：它走 ECDS 订阅，与路由 xDS 不是同一条链路，机制与代价展开在 [Plugin System](/docs/CS/Framework/Higress/Plugin.md)。

**无损生效**是这条链路的收益，官方口径是"配置变更毫秒级生效且业务无感"，动机正是它诞生时要解决的问题：Tengine / nginx 的 reload 对长连接业务有损。需要区分两件事：路由配置的动态生效来自 xDS 增量推送；**Wasm 插件的热更新来自 ECDS 订阅**，两者不是一回事。

### Custom CRDs

Higress 自有 CRD 的 group 与版本各不相同，这是最容易写错的一处。`api/kubernetes/customresourcedefinitions.gen.yaml`（与 `helm/core/crds/` 下的副本由 `api/kubernetes/crd_contract.go` 保证一致）里只有三个：

| Kind | apiVersion | 作用域与元信息 | 关键约束 |
| :-- | :-- | :-- | :-- |
| `McpBridge` | `networking.higress.io/v1` | Namespaced | **只监听 higress 安装命名空间下名为 `default` 的资源**，`metadata.name` 当前只能是 `default`；控制台入口是"服务来源" |
| `Http2Rpc` | `networking.higress.io/v1` | Namespaced，plural `http2rpcs`，categories `higress-io`，带 status 子资源 | 由 proto + cue-gen 定义（`higress.networking.v1.Http2Rpc`），靠 `higress.io/rpc-destination-name` 与 Ingress 手工对齐 |
| `WasmPlugin` | **`extensions.higress.io/v1alpha1`** | Namespaced（示例在 `higress-system`） | Higress 侧写法是 `defaultConfig` + `matchRules`；被转换成 Istio 的 `extensions.istio.io/v1alpha1` 后才是 `pluginConfig` + `selector` |

> [!WARNING]
> 两条经常同时出错的口径：① 旧资料里常见的 WasmPlugin YAML 用 `apiVersion: extensions.istio.io/v1alpha1` 配 `selector.matchLabels` ——那是**转换之后**、由 pilot 交给 Envoy 的形态，不是给 Higress 写的入口配置；给 Higress 写要用 `extensions.higress.io/v1alpha1` + `matchRules`。② 因为 `McpBridge` 只认一个 `default`，**多租户不能靠建多个 McpBridge 实现**，只能在它的 `registries` 数组里配多个服务来源。字段细节见 [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)。

> [!NOTE]
> 代码里还引用了第四个 kind `McpServer`（`pkg/ingress/kube/mcpserver/model.go` 的 Gvk 为 `networking.higress.io/v1alpha1`），但它既不在 `api/` 的生成源、也不在 `helm/core/crds` 三件套里——这个 CRD 不由本仓的生成管线提供，使用前要先确认它由 console 还是别处安装。

构架上的取舍从 Helm 参数就能看出：`discovery` 容器里的 pilot 被关掉了 metadata exchange、跨集群 workload entry、准入校验与命名空间作用域限制；`VALIDATION_WEBHOOK_CONFIG_NAME` 为空。需要完整服务网格能力时单独安装 Istio；`global.enableGatewayAPIDeploymentController`（默认 `false`）才给每个受管 Gateway 起独立 Deployment；`global.enableInferenceExtension`（默认 `false`）才打开 Gateway API Inference Extension。

### Configuration Storage without Kubernetes

"是否必须有 Kubernetes"的官方答案是**不需要**：一行 Docker 命令即可启动，也支持虚拟机与物理机场景。独立部署的实现方式值得单独记一笔，因为它反过来印证了这套架构的解耦点在哪——**Standalone 没有改控制面一行代码，而是补了一个假的 kube-apiserver**：

| 服务 | 职责 |
| --- | --- |
| `apiserver` | **模拟 K8s API Server**，让 controller 仍然按"监听资源变化"的方式工作 |
| `controller` | 收集配置与服务列表 |
| `pilot` | 下发路由 |
| `gateway` | 数据面 |
| `console` | 管理界面 |

源码侧要修正两点。**其一，"5 个容器"是核心五件套，默认真正常驻约 10 个**（另有 nacos、plugin-server 与 prometheus / promtail / loki / grafana 四件套）。**其二，那个 apiserver 不是 k3s、不是 kine、不是 envtest，而是 Kubernetes `sample-apiserver` 的直接 fork**，注册约 21 次 `appendStorage`、对外就是标准 REST + list/watch，controller 拿自签证书生成的 kubeconfig 连它的 8443——所以主仓完全不需要知道下面是什么。

配置的持久化位置也因此不是 etcd：`--storage` 只有 `nacos`（默认）与 `file` 两个合法取值，CR 实例分别落成 Nacos 配置项（靠 `ListenConfig` 模拟 watch）或本地文件树（靠 fsnotify 模拟 watch）。**结论：Higress 的翻译链不依赖 etcd，只依赖"有一个能被 list/watch 的配置源"。** 容器拓扑、存储实现与可复现性凭据见 [Standalone and All-in-One](/docs/CS/Framework/Higress/Standalone_and_AllInOne.md)，部署命令与参数见 [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)。

### Source Layout

[源码阅读指引](https://higress.ai/docs/latest/dev/code/)与 [自定义 CRD 开发指引](https://higress.ai/docs/latest/dev/customresourcedefinition/)给出的目录职责表已经滞后于 v2.2.5 的真实树：表里没有 `hgctl`、没有 `client`，`script` 实际在 `tools/` 下，而 `tools/hgctl` 根本不存在——**hgctl 在仓库顶层且是独立 go module**（`go.mod` 的 replace 为证）。以源码为准的目录职责：

| 目录 | 内容 |
| --- | --- |
| `cmd/higress` | 唯一入口：`main.go` 调 `cmd.GetRootCommand().Execute()`；子命令只有 `serve` 与 `version` |
| `pkg` | `bootstrap` / `cert` / `cmd` / `common` / `config` / `ingress` / `kube` 七个子包 |
| `api` | CRD 与网关 API 的 proto 定义，`buf` + `cue-gen` 双工具链生成；`api/kubernetes/customresourcedefinitions.gen.yaml` |
| `client` | code-generator 产物：`apis` / `clientset` / `informers` / `lister` / `applyconfiguration`，非手写 |
| `registry` | 服务来源 watcher 层：`consul` / `direct` / `eureka` / `memory` / `nacos` / `proxy` / `reconcile` / `zookeeper` 与 `watcher.go` |
| `hgctl` | 顶层独立 go module；13 个顶层子命令，其中 `gateway-config`（别名 `gc`）抓 xDS 配置 |
| `plugins` | `wasm-go`（53 个 extensions）/ `wasm-cpp`（12 个）/ `wasm-rust`（1 个）/ `wasm-assemblyscript` / `golang-filter`（`mcp-server`、`mcp-session`）/ `release`（发布快照与供应链） |
| `helm` | 两个 chart：`core`（控制面 + 数据面 + CRD）与 `higress`（总 chart，依赖 console） |
| `istio` / `envoy` | submodule 挂载点，分支见下一节；工作树为空，由 `make prebuild` 生成 `external/` |
| `tools` | `hack`（prebuild / gobuild / build-envoy 等脚本）、`linter`、`plugin-release`、`src`；没有 `hgctl` |
| `samples` / `test` / `docs` | 示例 yaml（gateway-api / mcp / wasmplugin 等）/ e2e、gateway 与 inference-extension 测试 / 设计文档 |
| `changes` / `release-notes` | `changes` 不是版本 changelog（现存贡献流程记录）；发布说明在 `release-notes/` |

**编译过程会自动执行 `make prebuild`，产出 `external` 目录**，里面是真正用到的 envoy 与 istio 依赖。改这两块的路径很特别：在 `external/` 下改 → 重命名 → 再 `make prebuild` → `diff -Naur` 生成 `.patch` → 把补丁 PR 到 Higress fork 的 envoy / istio 仓库。也就是说 Higress 对 Envoy 与 Istio 的改动是以**补丁形式维护在 fork 上**的，不是在上游里。构建入口按改动范围分档：Controller 用 `make build`（本地产物）/ `make docker-build`（镜像）/ `make build-istio-local`（编译它用的 pilot 镜像）；Gateway 分**快速构建** `make build-gateway-local`（没改 Envoy 本体时）与**完整构建** `make build-envoy`（需上传产物并用 `ENVOY_PACKAGE_URL_PATTERN` 指过去，默认指向 `proxy` 仓库的 `v2.2.5` release）。

更细的逐项地图（含约 89 个注解相对 key 的清单与前缀行为、hgctl 命令树、构建版本证据）在 [Source Map](/docs/CS/Framework/Higress/Source_Map.md)。

### Version Pins

v2.2.5 依赖的内核版本不再是未决项——本地源码树的 `.gitmodules` 直接给出 fork 分支：`istio/api`、`istio/istio`、`istio/client-go` 走 higress-group 的 **`istio-1.27`** 分支（`istio/pkg` 单独走 **`istio-1.19`**），`istio/proxy`、`envoy/go-control-plane`、`envoy/envoy` 走 **`envoy-1.36`**；`go.mod` 把 K8s 侧依赖钉在 **v0.34.1**（`cli-runtime` / `kubectl` 是 v0.33.3，`controller-runtime` 是 v0.22.3），主模块是 `go 1.26.0`。`go.mod` 还留了一段直白的注释：Gateway API v1.6 模块是按 Kubernetes 1.36 构建的，而 Higress 的 Istio 1.27 fork 仍面向 1.34，所以用 replace 把 K8s 模块整体留在 v0.34.1。

三条推论：控制面语义以 **Istio 1.27** 为基线、数据面以 **Envoy 1.36** 为基线；`DEP_VERSION` 里的 `higress-console: v2.1.9` 与 `helm/higress/Chart.yaml` 依赖的 console `2.2.5` 不同步，说明 **console 走独立发布线**；`github.com/caddyserver/certmagic` 被 replace 成 `github.com/2456868764/certmagic v1.0.2`，自动证书的行为要按这个 fork 的源码读。完整证据表在 [Source Map](/docs/CS/Framework/Higress/Source_Map.md)。

仍未闭合的几类（`IngressRoute` 等核心聚合类型定义在 pilot fork 内、`istio/` 与 `envoy/` 子模块未 checkout 因此 fork 内部默认值本地不可核、`changes/` 不是版本 changelog、`McpServer` 这个 Gvk 由谁安装未确认）一律留在各分册的 `## Unverified`，不写进正文结论。

## Request Lifecycle

控制面回答"配置怎么来"，这一节回答"一个请求怎么走"。下图是主干，每站都对应本子树的一篇专题页：

<div style="text-align: center;">

![一次请求在 gateway 里的五站](./img/higress-request-lifecycle.svg)

</div>

<p style="text-align: center;">图 4. 一次请求在 gateway 里的五站：自左向右是主干，下面三条旁路都不改主干，只在 filter 链或 EnvoyFilter 里发生。</p>

1. **Listener**：客户端打 `higress-gateway` 的 80 / 443，进入 Envoy listener。listener 由 pilot 从 Higress 转换出的 Istio `Gateway` 资源生成；全局网关的转换名由 `IngressConfig.globalGatewayName` 拼成（`安装命名空间/<clusterId>-global`，`common.CreateConvertedName` 用 `-` 连接各段），TLS 证书来自 `kubernetes.io/tls` Secret 或自动签发（见 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)）。

2. **HTTP filter chain**：每个插件的 `WasmPlugin` 在翻译后进入 Envoy 的 HTTP filter 链，顺序由顶层 `phase`（`AUTHN` → `AUTHZ` → `STATS` → `UNSPECIFIED_PHASE`）与同阶段下 `priority` 决定（`priority` 越大越靠前）。认证、限流、改写、AI 协议转换都在这一层完成，路由本身不感知它们。→ [Plugin System](/docs/CS/Framework/Higress/Plugin.md)

3. **路由**：VirtualService / HTTPRoute / Ingress 统一翻译出的 route 按 host、path、header / query 匹配；灰度、镜像、重写、超时、重试、跨域都由注解或 CRD 落成 route 配置。→ [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)、[Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)

4. **Cluster**：DestinationRule 提供负载均衡算法、子集、连接池与健康检查；后端有三类来源——集群内 K8s Service、`McpBridge` 注册中心发现的 `ServiceEntry`（固定落在 `mcp` 命名空间）、`direct` 静态服务。`onlyPushRouteCluster` 默认 `true` 时，只有被某条路由引用到的 cluster 才会推给该网关。→ [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)、[Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)

5. **返回与日志**：响应原路回写；Envoy 打 access log，默认写 `/dev/stdout`（`global.o11y.enabled` 为真时改写文件并配 promtail / loki / grafana）。日志格式就是 `helm/core/templates/configmap.yaml` 里那条 JSON，开头第一项就是插件的 `%FILTER_STATE(wasm.ai_log:PLAIN)%`。→ [Observability](/docs/CS/Framework/Higress/Observability.md)

三条旁路值得单独记：**HTTP/2 → gRPC / Dubbo** 由 `Http2Rpc` 生成 EnvoyFilter 改协议，不走普通 route；**MCP SSE 会话保持** 由 `loadbalance` 注解触发、注入一个一次性 EnvoyFilter；**AI 协议改写**（`ai-proxy` 把 OpenAI 风格请求转成各家厂商协议、`ai-statistics` 计量 token）全在 filter 链里完成，是插件而不是路由。数据面那侧的机制细节交给 [Envoy](/docs/CS/Framework/Istio/Envoy.md)，xDS 与 Wasm 的通用原理交给 [WasmPlugin](/docs/CS/Framework/Istio/WasmPlugin.md)，本子树不重述。

## Beyond the Main Line

主干走完，还有几条不经过"路由 + 上游"这条线的机制；它们各自独立成篇，共同点是都在请求之外替网关兜底。

### Plugins

插件不是编进网关的代码，而是两层数据：一个 `WasmPlugin` CR 与一个 OCI 镜像（或 `http(s)://` / `file://` 的 wasm）。控制面把 Higress 的 CR 转成 Istio 的 WasmPlugin，下发到 Envoy 后由 ECDS 拉 wasm 与配置；所以**插件热更新不等价于路由 xDS 更新**。插件来源有三股（用户 CR、`registry` 合成的 MCP 自动插件、Gateway API 内置插件），官方发布用 `plugins/release/snapshots/2.2.5.json` 把 `ociRef` 与 digest 锁死（那是供应链，不是运行时来源）；`pluginServer` 默认关闭，开启后走本地 HTTP 目录分发。官方插件分四层语言：`wasm-go` 53 个扩展、`wasm-cpp` 12 个（认证基础族，snake_case + bazel）、`wasm-rust` 1 个（ai-data-masking）、`wasm-assemblyscript` 与 `golang-filter`（MCP 的 `mcp-server` / `mcp-session` filter）。写 Go 插件的 SDK 形态、阶段注册表与"哪些能力只在某个语言层"在 [Plugin System](/docs/CS/Framework/Higress/Plugin.md)；从 CR 到 ECDS 的完整加载链在 [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)。

### Service Discovery and RPC

`McpBridge` 只认安装命名空间下名为 `default` 的一个对象，多来源写在它的 `registries` 数组里；`registry/` 下八个包做 watcher，但**写入的是 Higress 自己的内存 store，不是 pilot 的 registry**，等 `IngressConfig.List` 被 pull 时才由 `convertServiceEntry` 合成为 `ServiceEntry`。`Http2Rpc` 把 proto 方法映射到 HTTP 后端，靠 `higress.io/rpc-destination-name` 与 Ingress 手工对齐。服务名为什么长这样、`redis.static` 为什么不写端口就连 80，在 [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)；配置面与注册中心类型在 [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)。

### Certificates and ACME

自动签发证书是**真实存在且默认开启**的（`controller.automaticHttps.enabled: true`），代价是一条很少人提到的限制：只有 HTTP-01，且只对 Ingress 模式生效——`pkg/cert` 动态建一个 class 为 `higress` 的 solver Ingress，指回 `higress-controller:8889`，域名必须公网 80 可达；续期参数其实是个比例，多副本之间没有任何互斥。展开在 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)。

### Observability and AI Gateway

观测（[Observability](/docs/CS/Framework/Higress/Observability.md)）只收通用三支柱（Prometheus 指标、access log、tracing）：Gateway 容器同时声明 15020（`istio-prom`，默认抓取目标）与 15090（`http-envoy-prom`）两个端口，Helm 默认 Pod 注解、`gateway.metrics` 的 PodMonitor / VMPodScrape 都指向 15020；默认 access log 是模板里 26 个键的 JSON（含 `ai_log`、`istio_policy_status`、`response_code_details`）；`global.o11y.enabled=true` 只负责切日志路径并加 Promtail sidecar，Prometheus / Grafana / Loki 来自 `higress-console` 依赖。AI 侧的 token 计量与成本核算跟着 `ai-statistics` 写在 [Plugin](/docs/CS/Framework/Higress/Plugin.md) 的 AI Observability 小节，因为它与限流、配额是一组共生关系。AI 网关能力的深度内容集中在 [Plugin](/docs/CS/Framework/Higress/Plugin.md) 的 AI Plugins 章节：协议转换怎么发生（`ai-proxy` 源码里有 38 个 provider 类型，文档列了 33 个 type 字符串）、负载均衡策略的真实名字（含一个**只有仓库 README、没有文档站页面**的 `ai-load-balancer`）、语义缓存在默认参数下为什么静默不命中（阈值字段实为 `vector.threshold` + `vector.thresholdRelation`）、MCP 的三条互不相同的托管路径；控制台路由层与平台边界见 [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)。

### Gateway API and Knative Entrances

除了 Ingress，控制面还有两条入口各自独立成篇。**Gateway API**（[Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)）是把 Istio 的 Gateway API 控制器 fork 进 Higress 进程：`enableGatewayAPI` 默认 `true`，但 Deployment 控制器被移除（`enableGatewayAPIDeploymentController` 默认 `false`，`deploymentcontroller.go` 只剩一行 `// DeploymentController is removed by Higress`），所有 Gateway listener 折成独立的 Istio `Gateway` 并复用 `defaultGatewaySelector` 指向的共享网关；`SupportedFeatures` 明确删掉 UDPRoute、TLSRoute Terminate/Mixed、前后端 mTLS 校验等 7 项；`InferencePool` 走影子 Service + `ai-endpoint-picker` 插件的双模式 EPP。**Knative Ingress**（[Knative](/docs/CS/Framework/Higress/Knative.md)）由 `pkg/ingress/kube/kingress` 单独监听 `networking.internal.knative.dev/v1alpha1` Ingress，ClusterLocal 走 8081、`HTTPOptionRedirected` 才强制 443、路由显式空 `HTTPRetry{}` 覆盖 Istio 默认重试，翻译产物仍走 Ingress 的注解体系并只产出 Gateway 与 VirtualService。

### In-Process Go Filters (MCP)

`plugins/golang-filter` 是 Higress 唯一用 Go 写的 Envoy HTTP filter（编译为 `golang-filter.so`、`envoy.filters.http.golang` 加载），由 `higress-config` 的 `mcpServer` 段生成两个 EnvoyFilter + ECDS 注入，与 `WasmPlugin` 无关。它包含 `mcp-session`（匹配规则、SSE 会话经 Redis pub/sub 桥接、`/config` 用户级配置、固定窗口限流）与 `mcp-server`（进程内实现的 MCP server，注册了 `higress-api`、`higress-ops`、`rag`、`tool-search`、`database`、`nacos-mcp-registry` 等类型）。完整链路、配置约束与踩坑在 [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)。

### hgctl, API Codegen, Testing and Build

三个"围绕主链路"的工程分册：[hgctl](/docs/CS/Framework/Higress/hgctl.md) 讲命令行（`gateway-config` 不叫 `config`、`k8s` profile 的开关与 Helm 默认相反、`dashboard` / `profile` / `plugin` / `upgrade --from-helm`）；[API and Codegen](/docs/CS/Framework/Higress/API_and_Codegen.md) 讲三个自有 CRD 从 `.proto` 的 `+cue-gen` 标签 → `buf generate` / `cue-gen` → `api/kubernetes/customresourcedefinitions.gen.yaml` → `client/pkg/**` 的生成链与 CRD 契约嵌入；[Testing](/docs/CS/Framework/Higress/Testing.md) 讲四层测试（Go 单测、Ingress/WasmPlugin 自研 conformance、Gateway API 上游 conformance 的 v1.6/v1.4 双模块、Inference Extension conformance 的 12 用例硬校验）；[Build and Release](/docs/CS/Framework/Higress/Build_and_Release.md) 讲主二进制、pilot/gateway 的 Istio fork 镜像、`build-envoy.patch`、Wasm 批构建与 `plugins/release/catalog.json` 的插件不可变发布流水线。

## Tuning

知道链路每一跳读什么，才谈得上往哪边推参数。下面按控制面与网关分开列，是起点不是教条。

### Control Plane

| 开关（`helm/core/values.yaml`） | 默认 | 作用与落点 |
| :-- | :-- | :-- |
| `controller.replicas` | 1 | 翻译是每个副本自做的全量重算，副本数增加只是多份相同翻译；没有分片机制 |
| `pilot.env.PILOT_SCOPE_GATEWAY_TO_NAMESPACE` | `"false"` | 设为 `true` 才会把网关限定在自己命名空间 |
| `global.onlyPushRouteCluster` | `true` | 映射为 `PILOT_FILTER_GATEWAY_CLUSTER_CONFIG`；只推被路由引用到的 cluster |
| `global.enableDeltaXDS` | `true` | `ISTIO_DELTA_XDS`；对 pilot→Envoy 生效，Higress 侧 MCP generator 的 delta 未实现 |
| `global.enableLDSCache` | `false` | `PILOT_ENABLE_LDS_CACHE` |
| `global.enableSRDS` | `true` | `ENBALE_SCOPED_RDS`（模板里的拼写就是如此） |
| `global.xdsMaxRecvMsgSize` | `"104857600"` | `ISTIO_GPRC_MAXRECVMSGSIZE`，单条 gRPC 消息上限 100 MB |
| `global.defaultUpstreamConcurrencyThreshold` | 10000 | `DEFAULT_UPSTREAM_CONCURRENCY_THRESHOLD` |
| `global.enableH3` / `enableProxyProtocol` | `false` / `false` | 透传进 `higress-config` 的 `mseIngressGlobalConfig` |
| `global.enablePluginServer` | `false` | 开启后创建 2 副本 plugin-server 做插件本地分发 |
| `controller.automaticHttps.enabled` | `true` | 自动证书监听 `:8889`；不需要就让它在 values 里关掉 |
| `global.enableGatewayAPIDeploymentController` | `false` | 每个受管 Gateway 独立 Deployment 的 opt-in |

控制面资源默认值：controller 容器 requests 500m / 2Gi、limits 1000m / 2Gi；pilot 容器 requests 500m / 2048Mi。

### Gateway and Plugins

- gateway 默认 `replicas: 2`、`kind: Deployment`，requests 与 limits 都是 2000m / 2048Mi；`gateway.autoscaling.enabled` 默认 `false`（min 1 / max 5 / 80% CPU）
- 滚动发布默认 `rollingMaxSurge: 100%`、`rollingMaxUnavailable: 25%`；`global.local=true` 时 `maxUnavailable` 变成 `100%`，不要把它带到生产
- 网关默认 `httpPort: 80`、`httpsPort: 443`、`hostNetwork: false`；Service 类型 `LoadBalancer`
- 连接与超时默认值在 `helm/core/values.yaml` 的 `downstream:` / `upstream:` 段：下游 `idleTimeout: 180`、`maxRequestHeadersKb: 60`、`routeTimeout: 0`，上游 `idleTimeout: 10`、`connectionBufferLimits: 10485760`；改动它们影响所有虚拟主机
- 插件侧最大的两个杠杆是 `onlyPushRouteCluster`（推多少 cluster）与插件自身的 `priority` / `phase`（filter 链顺序），调之前先看 [Plugin System](/docs/CS/Framework/Higress/Plugin.md) 的阶段表

## Troubleshooting

调优处理"还没坏"，这一节处理"已经坏了"。配置类问题最常见的一句话是"配置改了没生效"——它必须按层定位，四段链依次是控制面生成、pilot 收到、pilot 推出、数据面生效：

```bash
# 1) controller 生成的配置（higress-core 容器，8888）
curl http://localhost:8888/debug/configz?pretty
# 2) pilot 收到的配置（discovery 容器，15014）
curl http://localhost:15014/debug/configz
# 3) pilot 推送出去的：先拿 connectionId，再按 proxyID 取 dump
curl http://localhost:15014/debug/connections
curl "http://localhost:15014/debug/config_dump?proxyID=<gateway-pod-name>.<namespace>"
# 4) gateway 实际生效配置（Envoy admin，15000）
curl http://localhost:15000/config_dump
```

K8s 下 `kubectl exec` 进对应容器，all-in-one 下 `docker exec`，standalone 直接本机 curl；四段链的完整用法见 [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)。

| 症状 | 先看 | 判据 |
| :-- | :-- | :-- |
| 配置改了，网关行为没变 | 上面四段链 | 断在哪一段就停在哪一层；`/debug/*` 由 pilot fork 注册且受 `features.EnableDebugOnHTTP` 门控，没开时整组端点不存在 |
| controller 探针红、起不来 | `GET :8888/ready`、controller 日志 | `/ready` 遍历 readinessProbes（`xds` 就绪）；cache 同步失败会直接返回 `failed to sync cache` |
| 启动日志满屏 CRD VERSION WARNINGS | `pkg/kube/crd_version.go` 的检查（Start 时 30 秒超时） | 按提示 apply 当前版本对应的 `customresourcedefinitions.gen.yaml` |
| Gateway API 配了不生效 | 是否装了 Gateway API CRD、`global.enableGatewayAPI`、`gatewayClass` | Helm 默认开这两项，但 CRD 不会自动装；`hgctl` 的 `k8s` profile 会把它显式关掉 |
| 网关访问不到其他命名空间的服务 | `PILOT_SCOPE_GATEWAY_TO_NAMESPACE` | 默认 `"false"`；被改成 `true` 时网关只能看到自己命名空间 |
| 插件更新没生效 / 镜像拉不到 | WasmPlugin CR、ECDS、OCI digest | 插件走 ECDS 不走路由 xDS；官方发布按快照锁 digest |
| 自动证书签不下来 | 域名 80 是否公网可达、是否走 Ingress | 只有 HTTP-01；纯内网、纯 Gateway API 不能完成 HTTP-01 |
| 服务来源改了没生效 | 资源是否叫 `default`、是否在安装命名空间 | 其余名字直接被丢弃，日志里才看得到 |
| 新增上游后流量打不到它 | `onlyPushRouteCluster` | 默认 `true` 时没被任何路由引用的 cluster 不会下发 |

`hgctl plugin test` / `hgctl gateway-config`（别名 `gc`，二级命令 all / bootstrap / cluster / endpoint / listener / route）与 `hgctl dashboard` 是排障时的现成入口，命令细节在 [Source Map](/docs/CS/Framework/Higress/Source_Map.md) 与 [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)。

## Common Pitfalls

上面的表是"症状 → 层"，下面这批是"配置 → 反直觉行为"，两者互补。

> [!WARNING]
> 下面每一条都是"看起来没问题，但行为与直觉不符"的类型，排查时优先怀疑它们。

1. **Helm 默认值不是旧资料的默认值**：`global.enableIstioAPI` / `global.enableGatewayAPI` 在 v2.2.5 是 `true`，`PILOT_SCOPE_GATEWAY_TO_NAMESPACE` 是 `"false"`；而 `hgctl` 的 `k8s` profile 又把前两者显式设成 `false`——同一集群装法不同，结论相反。
2. **控制器 Pod 是两个容器**：`higress-core` 与 `discovery`；`kubectl logs` 要带 `-c`，`/ready` 在 8888 属于前者，pilot 的调试与监控端口是 15014。
3. **没有 `higress controller` 子命令**：`higress` 只有 `serve` 与 `version`；`discovery` 容器里跑的是 `pilot discovery`。
4. **`higress-config` 的 `mesh` 段不归 Higress 控制器管**：`NewServer` 注入的是空 `MeshConfig`，`HigressConfig` 结构里也没有 Mesh 字段；改它别指望控制面响应。
5. **两个 WasmPlugin 写法不能混**：给 Higress 写 `extensions.higress.io/v1alpha1` + `defaultConfig` / `matchRules`；`extensions.istio.io/v1alpha1` + `selector` 是转换后的产物。
6. **`McpBridge` 只认 `default`**：多租户不能建多个 McpBridge，只能在 `registries` 里加来源。
7. **`onlyPushRouteCluster` 默认 `true`**：新加的 cluster 若尚未被任何路由引用，不会推给网关——不是"没生效"。
8. **`global.enablePluginServer` 默认 `false`**：`helm/core` 里有 plugin-server 模板，但不创建。
9. **自动 HTTPS 默认开启且只有 HTTP-01**：需要公网 80 与 Ingress 通路；多副本之间没有互斥。
10. **`make prebuild` 是几乎所有构建的前置**：它把子模块拷进 `external/` 并 `go mod tidy`，不跑它 `go.mod` 的 replace 全无目标。
11. **文档目录表滞后于源码**：`hgctl` 在顶层且是独立 module，`script` 在 `tools/` 下，`tools/hgctl` 不存在，`changes/` 不是 changelog。
12. **`hgctl config` 不存在**：真实命令是 `hgctl gateway-config`（别名 `gc`），二级命令为 all / bootstrap / cluster / endpoint / listener / route。
13. **delta xDS 默认开了，但别只看这一半**：`ISTIO_DELTA_XDS=true` 作用于 pilot→Envoy；Higress 六个 MCP generator 的 `GenerateDeltas` 都是 `// TODO: delta implement`，会回退全量。
14. **`higress` 镜像与 `gateway` 镜像不是一回事**：改控制面用 `make build` / `make docker-build`；改数据面用 `make build-gateway-local`，改了 Envoy 本体才用 `make build-envoy`。

## Version Changes

v2.2.5 里几项"从哪版开始/现在是什么"值得单独列一张表，避免照旧资料配环境：

| 项 | v2.2.5 现状 | 落点 |
| :-- | :-- | :-- |
| Istio fork | `istio-1.27`（`istio/pkg` 单独 `istio-1.19`） | `.gitmodules` |
| Envoy fork | `envoy-1.36` | `.gitmodules` |
| Go / K8s 模块 | `go 1.26.0`；K8s v0.34.1（cli-runtime / kubectl v0.33.3，Gateway API v1.6 模块留在 1.34 上） | `go.mod` |
| Helm 默认值翻转 | `enableIstioAPI` / `enableGatewayAPI` 默认 `true`；`PILOT_SCOPE_GATEWAY_TO_NAMESPACE` `"false"` | `helm/core/values.yaml` |
| 自动 HTTPS | 默认开启（`controller.automaticHttps.enabled: true`），只有 HTTP-01 | values + `pkg/cert` |
| Gateway API Inference Extension | `global.enableInferenceExtension` 默认 `false`；`test/inference-extension/` 里是 v1.4.0 的一致性清单与报告 | values、`pkg/ingress/kube/gateway/istio/` |
| 不可变插件发布 | `plugins/release/snapshots/2.2.5.json` 按 digest 锁插件镜像，`console/` 下另有 9 个回退/实验插件目录 | `plugins/release/` |
| hgctl | 顶层独立 module，13 个顶层子命令（含 `gateway-config`） | `hgctl/` |
| console 发布线 | `DEP_VERSION` 为 `v2.1.9`，`helm/higress/Chart.yaml` 依赖 `2.2.5` | 两处版本号不同步 |

## Ecosystem

同一个位置上还站着这些网关与网络层组件，选型与排障时值得对照：

| 项目 | 与 Higress 的关系 |
| :-- | :-- |
| [Envoy](/docs/CS/Framework/Istio/Envoy.md) | 数据面内核，Higress 网关就是它的 `proxy router` 形态；filter 与 xDS 机制不重述 |
| [WasmPlugin](/docs/CS/Framework/Istio/WasmPlugin.md) | xDS 下发 Wasm 的通用机制；Higress 的插件 CR 是它在 Istio 语义上的扩展 |
| [Istio](/docs/CS/Framework/Istio/Istio.md) | 控制面语义来源（pilot fork，istio-1.27），但 Higress 不等于服务网格 |
| [Ingress](/docs/CS/Container/k8s/Ingress.md) | 四种入口之一；nginx 注解兼容矩阵的实际分档见 [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md) |
| [Gateway API](/docs/CS/Container/k8s/Gateway_API.md) | 第二种入口；Higress 同时支持 Gateway API 与自带 CRD |
| [Nginx Compare](/docs/CS/CN/nginx/compare.md) | 与 nginx / Tengine 的取舍：Nginx+Lua 对 Istio+Envoy+Wasm |
| [Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md) | 微服务网关侧的对照，选型讨论见 [Spring Cloud Gateway](/docs/CS/Framework/Spring_Cloud/gateway.md) |

## Source Reading and Debugging

踩完这些坑还想追到代码里，入口有三处：**翻译层**（`pkg/ingress/config` 与 `pkg/ingress/kube/*`，见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 与 [Source Map](/docs/CS/Framework/Higress/Source_Map.md)）、**下发层**（`pkg/bootstrap/server.go` 与 `pkg/ingress/mcp`）、**服务来源层**（`registry/`，见 [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md)）。

### Build and Run from Source

```shell
git clone https://github.com/alibaba/higress.git
cd higress && git switch v2.2.5

make prebuild            # 子模块 → external/，go mod tidy
make build               # 产物 ./cmd/higress
./out/linux_amd64/higress version   # 具体产物路径以 make 输出为准
```

直接跑 `higress serve` 时需要它自己的三个地址与 KUBECONFIG 或 in-cluster 配置；`pkg/cmd/server.go` 里也列了全部可调旗标（`--gatewaySelectorKey`、`--ingressClass`、`--watchNamespace`、`--enableAutomaticHttps` 等），Helm 模板只是把这些旗标拼出来。想端到端跑一遍，`make install-dev` 会装 `helm/core` 到 kind，e2e 与 gateway conformance 的完整目标也在 `Makefile.core.mk`——各目标产物与 CI 流水线见 [Build and Release](/docs/CS/Framework/Higress/Build_and_Release.md)，测试分层与报告口径见 [Testing](/docs/CS/Framework/Higress/Testing.md)，`hgctl` 的命令清单见 [hgctl](/docs/CS/Framework/Higress/hgctl.md)。

### In-Process Inspection

- **controller 生成侧**：`higress-core` 的 `:8888` 上有 `/ready`、`/registry/watcherStatus` 与（受 `features.EnableDebugOnHTTP` 门控的）`/debug/*`；`curl :8888/debug/configz?pretty` 看翻译产物，`/registry/watcherStatus` 看各注册中心 watcher 状态
- **pilot 侧**：`discovery` 容器 `:15014` 的 `/debug/configz`、`/debug/connections`、`/debug/config_dump`；注意 `/debug/connections` 的 `connectionId` 就是 `proxyID`
- **gateway 侧**：Envoy admin `:15000/config_dump`；`hgctl gateway-config` 是同一件事的封装
- **符号图**：`.codegraph/codegraph.db` 只用于跨文件定位；`calls` / `implements` 按名称解析会误连，统计调用点要用 `unresolved_refs` + `grep` 双证（口径见 [Call Graph](/docs/CS/Framework/Higress/Call_Graph.md)）

## How to read this subtree

本页讲的是"这台网关由哪几块组成、一条配置和一次请求分别怎么走"。各分册按因果顺序排列而不是按重要性，带着具体目的进来时可直接走文末的表。

理解[架构与控制面](#architecture)是所有判断的前提：Higress 的控制面**不自己实现 xDS**，而是把 Ingress / Gateway API / 自有 CRD / annotation 翻译成一整套 Istio 资源，交给一个由 `discovery` 容器运行的 pilot fork 下发。由此推出两个结论——它为什么能同时吃四种配置入口，以及为什么内置的 `istio` 不等于独立安装的 Istio。

配置入口确定后，扩展能力看[插件体系](/docs/CS/Framework/Higress/Plugin.md)：作用域在控制台与 CRD 侧是两套口径（三级 vs 四级），热更新靠 ECDS 订阅而非重启，官方插件以 OCI 镜像分发；自己写插件（Go SDK 的真实 API 名、外部 HTTP / Redis 调用、Go 1.24 编译换代）也在同一篇的 Wasm 开发小节。插件究竟怎么被装进 Envoy，是 [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md) 的事：从 CR 字段、三源并集、两套 OCI 规范、不可变快照一路串到 plugin-server 的本地 HTTP 目录，pilot 看到的 `WasmPlugin` 因此不等于用户写的 CR。

流量与路由的日常操作集中在 [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md)：两个限流插件的配置面**完全不对称**，灰度有 annotation / 插件 / Kruise Rollout 三条路，nginx 注解兼容矩阵的实际分档是"兼容 / 部分兼容 / Higress 扩展"三档。后端服务从哪来、HTTP 怎么转 Dubbo，在 [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)。

安全与认证单列一页（[Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md)），因为最容易写错的是"哪些插件属于同一个模型"：六个走 consumer，三个不走；而自动签发证书是真实存在且默认开启的，代价是一条很少人提到的限制——只对 Ingress 模式生效。观测（[Observability](/docs/CS/Framework/Higress/Observability.md)）只收通用三支柱，AI 侧最核心的观测插件 `ai-statistics` 如何用同一份 `pkg/tokenusage` 自解 usage 并同时产出 8 个 counter、访问日志与 span，如何用请求级 `sseFramer` 把被切分的 SSE 事件拼回完整事件、token 明细为何"字段出现才整表替换"，以及指标名把 route/cluster/model/consumer 拼进去带来的基数陷阱，单列在 [AI Statistics](/docs/CS/Framework/Higress/AI_Statistics.md)。三种部署形态（其中两种官方明写"没有大规模生产使用过"）、升级顺序以及四段排障链在 [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)；values 究竟被 `helm/core/templates` 渲染成哪两套工作负载、控制面双容器之间哪些环境变量被模板写死、`higress-config` 的两处合并方向为何相反（以及为什么升级不覆盖控制台配置、也不覆盖已存在的 values 键）、Gateway Pod 权限如何按 Node 内核分档、两个 `clusterName` 与默认 fallback EnvoyFilter 从哪来，单列在 [Helm Chart](/docs/CS/Framework/Higress/Helm_Chart.md)；`--watchNamespace` 到底限制了哪些 informer、`PodNamespace` 固定了哪些系统范围、`internal.higress.io/cluster-id` 注解怎样从控制器写到派生资源再回查 controller map、以及为什么 `--clusterRegistriesNamespace` / `RawClusterId` / `global.multiCluster.enabled` 都是没有消费方的多集群脚手架，单列在 [Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md)；插件侧最复杂的一条链路——`ai-proxy` 的 38 个 provider 如何按能力接口分派、`/v1/messages` 何时改道成 OpenAI 契约、请求/响应体何时读何时透传、failover 的 SharedData + CAS + 单 VM 租约与 retry 换 token 重发，单列在 [AI Proxy](/docs/CS/Framework/Higress/AI_Proxy.md)；同属 AI 插件层的 `ai-cache` 如何用 Redis 精确缓存与 7 个向量库实现“Redis 先、embedding + 向量库后”的两级短路、流式 SSE 怎样逐块累积并在最后一块写库、默认阈值 1000 + `lt` 为何是几乎必命中而非永不命中，单列在 [AI Cache](/docs/CS/Framework/Higress/AI_Cache.md)。模型侧选路插件 `ai-load-balancer` 的五种策略又如何分两层工作——cluster 策略只改 `x-higress-target-cluster` 请求头、endpoint 策略在读 body 后 `SetUpstreamOverrideHost` 覆盖具体主机；`endpoint_metrics` 怎样从 vLLM 指标构建过滤树、两个 Redis 策略的 Lua 在算什么、`prefix_cache` 的轮次哈希链与 `AdaptiveScore` 打分公式，单列在 [AI Load Balancer](/docs/CS/Framework/Higress/AI_Load_Balancer.md)。内容安全插件 `ai-security-guard` 则把请求和响应各做一遍 1800 字节分段串行送检：默认两段开关都不开、流式响应靠 SSE 块队列攒批后用 `InjectEncodedDataToFilterChain` 原样注入、`MultiModalGuard` 才按 `sensitiveData` 等六维度解析 `block`/`mask` 五级动作、拒绝响应的 `denyCode` 默认仍是 HTTP 200，单列在 [AI Security Guard](/docs/CS/Framework/Higress/AI_Security_Guard.md)。限流插件 `ai-token-ratelimit` 同样是两段式：请求阶段用多键 Lua 只读检查 `current > threshold`、不预占额度，响应流结束再按 `usage.input+output` 异步 `INCRBY`；`global_threshold` 与 `rule_items` 在 v2.2.5 已改为全量命中规则叠加评估，Redis key 带 `{rule_name}` hash tag，单列在 [AI Token Ratelimit](/docs/CS/Framework/Higress/AI_Token_Ratelimit.md)。配额插件 `ai-quota` 则是总额模型：进站只按 `x-mse-consumer` 查一次 Redis 余额（报错也按 403 拒绝），响应结束时才按 `tokenusage` 的 input+output 一次性 `DECRBY`，可扣成负值；查询、刷新、增减三个管理端点挂在 `/v1/chat/completions` + `admin_path` 下且只认表单 body，单列在 [AI Quota](/docs/CS/Framework/Higress/AI_Quota.md)。观测侧插件 `ai-statistics` 虽与限流、配额共用 `pkg/tokenusage`，但只写 Envoy 指标、访问日志和 span，不写 Redis、也不被管控插件读取；它默认就会统计 token（与是否配置 `attributes` 无关），启用默认属性且未显式配路径后缀时只在 `/completions` 与 `/messages` 生效，流式响应靠 1 MiB 上限的 SSE 帧重组器喂给 usage 解析，单列在 [AI Statistics](/docs/CS/Framework/Higress/AI_Statistics.md)。MCP 侧 `mcp-server` 插件的实现全在共享框架 `pkg/mcp`：端点只收 POST（GET/DELETE 一律 405），按 `MCP-Protocol-Version` 分 legacy 三个版本与 modern `2026-07-28` 两代，`x-envoy-allow-mcp-tools` 头与配置 `allowTools` 取交集且读完即从请求删除，REST 工具用 Go 模板按 path/query/header/cookie/body 位置组装上游请求，凭证分 downstream 抽取与 upstream 注入两段且 `applySecurity` 失败只记日志不阻断，modern 调用还要过工具 schema 校验，单列在 [MCP Server](/docs/CS/Framework/Higress/MCP_Server.md)。

再往下是源码级分册，回答"为什么是这样"而非"怎么配"：`higress serve` 如何从 `main` 装配成 7 个 init 函数、3 个组件、3 个监听端口，两道就绪门与停机顺序怎样决定"端口什么时候开"，单列在 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)；[Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 追一条配置从 informer 到 xDS 的每一跳（结论是 pilot 反向 pull、Higress 每次 List 全量重算、Higress 侧 debounce 是死字段）；事件怎样入队、哪些更新被过滤、删除回调的覆盖陷阱、以及 Ingress/Knative 的 `status` 10 秒轮询与 `CommonController` 的单回调语义，单列在 [Controller](/docs/CS/Framework/Higress/Controller.md)；注解如何被解析并以五类 Handler 落到四种 Istio 资源，单列在 [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md)；而在那之前，一条 Ingress 规则怎样被定成 PathType、拆成多条 Match、按 `RuleKey` 判重、与 canary 合并且最终排序进 `VirtualService.Http`，在 [Route Matching and Merging](/docs/CS/Framework/Higress/Route_Matching_and_Merging.md)；路由目标究竟来自 K8s Service 还是 `backend.resource` + `higress.io/destination`、注解又如何以"最早创建者优先"写成 `DestinationRule` 的 LB/TLS 策略，在 [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)；`higress-config` 的全局选项、gzip、tracing 如何各生成一个具名 EnvoyFilter，在 [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md)，而这些 EnvoyFilter 以及 http2rpc、basic-auth、ProxyConfig 等注解族 EF 具体打在 Envoy 配置树的哪一层、用什么锚点、哪个补丁只插一次，集中在 [EnvoyFilter](/docs/CS/Framework/Higress/EnvoyFilter.md)；Secret 的两种消费方式——`${secret...}` 模板替换与 `CredentialName` 凭据 URI——以及模板的命名空间边界、`SecretConfigMgr` 依赖推送，在 [Secret](/docs/CS/Framework/Higress/Secret.md)；[Source Map](/docs/CS/Framework/Higress/Source_Map.md) 是以源码为准的模块地图（含注解逐项清单与前缀行为）；[Service Registry](/docs/CS/Framework/Higress/Service_Registry.md) 讲 `registry/` 这一层——它是 Higress 少数真正自己写的部分，也是"服务名为什么长这样、`redis.static` 为什么不写端口就连 80"的出处；[Standalone and All-in-One](/docs/CS/Framework/Higress/Standalone_and_AllInOne.md) 说清"没有 Kubernetes 怎么办"其实是 fork 一个 `sample-apiserver` 并把 CR 存到 Nacos 或文件树，再往下还有 `appendStorage` 与四个 legacy group、`flat` / `legacy` 两种 codec 的真实归属、Nacos 以 MD5 充当 resourceVersion 配合 `CasMd5` 乐观锁、名单轮询加逐对象订阅的 watch 模拟；[Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md) 则是自动签发的真实边界——只有 HTTP-01、续期参数其实是个比例、多副本之间没有任何互斥。

接在源码分册之后的是"入口与工程"五篇：[Gateway API](/docs/CS/Framework/Higress/Gateway_API.md) 与 [Knative](/docs/CS/Framework/Higress/Knative.md) 覆盖 Ingress 之外的两类配置入口（共享网关模型、被删掉的 Deployment 控制器、7 项未实现的 Gateway API 特性、InferencePool 影子 Service；Knative 的 8081 端口、空重试与状态回写）；[Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md) 覆盖 `plugins/golang-filter` 的 `mcp-session` / `mcp-server` 两个 Go filter 以及 `higress-config.mcpServer` 到两个 EnvoyFilter 的注入链；[hgctl](/docs/CS/Framework/Higress/hgctl.md) 收命令行、profile 与安装形态；[Testing](/docs/CS/Framework/Higress/Testing.md) 收四层测试与 conformance 报告口径；[API and Codegen](/docs/CS/Framework/Higress/API_and_Codegen.md) 与 [Build and Release](/docs/CS/Framework/Higress/Build_and_Release.md) 分别收 `.proto → CRD → client` 的生成链和主二进制 / fork 镜像 / Wasm 插件的构建发布流水线。

跨文件的关系在 [Call Graph](/docs/CS/Framework/Higress/Call_Graph.md)：两份 codegraph 索引能回答单文件读不出来的问题——谁实现谁、十条 `ConfigUpdate` 入口为何汇流到同一个 `DiscoveryServer`、九个 EnvoyFilter 构造点分属哪两族、四个配置层类型为何实现同一组 lister 接口；它也交代了证据边界：`calls` 边按名称解析会误连，`unresolved_refs` 反而更适合统计调用点。

带着具体目的进来时，不必按上面的因果顺序读，直接走这张表：

| 目的 | 起点 |
| :-- | :-- |
| 第一次把网关跑起来 | Quick Start → [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md) |
| 改路由、灰度、限流、注解迁移 | [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md) → [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md) → [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md) |
| 路由被丢弃、灰度比例不对、前缀抢流量 | [Route Matching and Merging](/docs/CS/Framework/Higress/Route_Matching_and_Merging.md) → [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md) |
| `higress.io/destination` 不生效、LB/后端 TLS 被覆盖 | [Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md) → [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md) |
| 改了 EF 不生效、filter 插在了别的过滤器前后、basic-auth/gzip/tracing 没落下去 | [EnvoyFilter](/docs/CS/Framework/Higress/EnvoyFilter.md) → [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md) |
| Secret 改了不生效、`${secret...}` 跨命名空间被拒、TLS Secret 不加载 | [Secret](/docs/CS/Framework/Higress/Secret.md) → [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md) |
| 配认证、WAF、自动证书 | [Security and Auth](/docs/CS/Framework/Higress/Security_and_Auth.md) → [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md) |
| 写插件、上 AI 网关能力 | [Plugin System](/docs/CS/Framework/Higress/Plugin.md)（AI Plugins）→ [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md) → [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md)（控制台与平台边界） |
| 用 Gateway API / Knative 接入 | [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md) → [Knative](/docs/CS/Framework/Higress/Knative.md) |
| 接 MCP、读 Go filter | [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md) → [AI Gateway](/docs/CS/Framework/Higress/AI_Gateway.md) |
| 配监控、日志、追踪 | [Observability](/docs/CS/Framework/Higress/Observability.md) → [hgctl](/docs/CS/Framework/Higress/hgctl.md) |
| 用 hgctl 安装 / 排障 | [hgctl](/docs/CS/Framework/Higress/hgctl.md) → [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md) |
| 写测试、跑 conformance | [Testing](/docs/CS/Framework/Higress/Testing.md) |
| 改 CRD、看生成链 | [API and Codegen](/docs/CS/Framework/Higress/API_and_Codegen.md) |
| 从源码构建、做发布 | [Build and Release](/docs/CS/Framework/Higress/Build_and_Release.md) |
| 线上坏了、配置不生效 | Troubleshooting → [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md) |
| 在非 K8s 环境部署 | [Standalone and All-in-One](/docs/CS/Framework/Higress/Standalone_and_AllInOne.md) → [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md) |
| 读源码、挂断点 | Source Reading and Debugging → [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) → [Source Map](/docs/CS/Framework/Higress/Source_Map.md) |
| 进程启动顺序、端口未开、`/ready` 503、优雅停机 | [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md) → [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md) |
| Ingress status 不回写、删除 Secret/ConfigMap 无反应、事件重试与过滤 | [Controller](/docs/CS/Framework/Higress/Controller.md) → [Secret](/docs/CS/Framework/Higress/Secret.md) |
| 改全局默认、压缩、追踪或内置 MCP 配置 | [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md) → [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md) |
| 改 Helm values 不生效、升级后配置被保留/未覆盖、双容器参数对不上 | [Helm Chart](/docs/CS/Framework/Higress/Helm_Chart.md) → [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md) |
| `watchNamespace` 隔离不全、多集群注册/远端集群不生效、自造 `cluster-id` 注解被忽略 | [Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md) → [Controller](/docs/CS/Framework/Higress/Controller.md) |
| 查注解为何不生效、跨命名空间模板限制 | [Ingress Annotations](/docs/CS/Framework/Higress/Ingress_Annotations.md) → [Traffic Governance](/docs/CS/Framework/Higress/Traffic_Governance.md) |
| AI 代理改写 body / 改错路径、token failover 不生效、retry 为何又用了坏 key | [AI Proxy](/docs/CS/Framework/Higress/AI_Proxy.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |
| 语义缓存配了不命中/乱命中、流式响应不进缓存、embedding 配置互相覆盖 | [AI Cache](/docs/CS/Framework/Higress/AI_Cache.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |
| 模型负载均衡不生效、prefix_cache 总落同一 pod、endpoint_metrics rate_limit 不溢出、AdaptiveScore 不回退 | [AI Load Balancer](/docs/CS/Framework/Higress/AI_Load_Balancer.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |
| 安全护栏拦不住或全放行、流式响应被截断、denyMessage 不生效、mask 配了没脱敏 | [AI Security Guard](/docs/CS/Framework/Higress/AI_Security_Guard.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |
| token 限流不生效、并发超发、per 类型配置报错、Redis key 不兼容 | [AI Token Ratelimit](/docs/CS/Framework/Higress/AI_Token_Ratelimit.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |
| 配额余额扣不准、刷新生效不了、管理接口 403/解析失败、流中断没扣费 | [AI Quota](/docs/CS/Framework/Higress/AI_Quota.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |
| AI 指标缺 token/耗时不报、默认属性模式下路径不生效、流式 usage 被切块丢失、失败计数不涨 | [AI Statistics](/docs/CS/Framework/Higress/AI_Statistics.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |
| MCP 工具不暴露/被越权调用、REST 工具模板不渲染、上游 401/参数错位、modern 客户端 tools/call 报 schema 不可用 | [MCP Server](/docs/CS/Framework/Higress/MCP_Server.md) → [Plugin](/docs/CS/Framework/Higress/Plugin.md) |

## Verification Protocol

### Sources and Verification Rules

本子树的信源有三层：官方文档站 `higress.ai/docs/latest/`（Astro Starlight 文档）、v2.2.5 tag 的源码，以及 codegraph 符号图（只补跨文件关系，不单独构成事实）。文档与源码冲突时以源码为准，偏差散在各页正文里说。

- **取文档正文**：用 `curl` 抓页面 + 正则抽 `<div class="sl-markdown-content">`（**WebFetch 抓这些页会 120s 超时**）；**文档 URL 一律取自 `https://higress.ai/llms.txt`，不要凭印象拼路径**（`higress.io/en/docs/...` 返回 404）。
- **取源码**：`git clone --branch v2.2.5`（主仓）与 `--branch aio-v2.2.5`（`higress-standalone`，独立部署形态）。**不要假定本机有源码树**：`raw.githubusercontent` / `cdn.jsdelivr.net` / `unpkg` / `registry.npmjs.org` 在部分网络下全不可用，`api.github.com` 共享 60/小时极易打光，整仓 clone 与 blobless sparse clone 都可能超时失败——**没有源码时一律降级成文档口径并把"需回源码确认"的项显式写进该页 `## Unverified`**。
- 源码基线：主仓 Higress v2.2.5、standalone aio-v2.2.5、istio-1.27 fork（HEAD `65133dd`）与 `higress-console` v2.2.5。Higress 主仓结论以 `pkg/` 等真实源码为准；fork 内部行为（`DebounceAfter=100ms`、`AlwaysPushLabel` 字面量、`model.IngressRoute` 字段等）与 console 行为属于跨仓核对项，换版本需重测。
- **取符号图**：两仓各有 `.codegraph/codegraph.db`（CodeGraph 1.6.2 / extraction 27 / schema v11；主仓 26826 节点 70358 边、standalone 562 节点 1093 边）。`nodes` / `implements` / `unresolved_refs` 可作候选证据；**`calls` 与 `implements` 边按名称解析、跨包同名会误连**（主仓 22234 条 calls 里 `exact-match` 12485 条），故边计数只能用于定位、不能当结论，统计全仓调用点要 `unresolved_refs` + `grep` 双证。图中没有 pilot fork / Envoy / `external/` 的符号，`shell` 编排也未被索引，跨 fork 与部署脚本的结论一律回源码。完整口径见 [Call Graph](/docs/CS/Framework/Higress/Call_Graph.md)。
- **源码级分册自足**：[Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)、[Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)、[Controller](/docs/CS/Framework/Higress/Controller.md)、[Helm Chart](/docs/CS/Framework/Higress/Helm_Chart.md)、[Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md)、[Route Matching and Merging](/docs/CS/Framework/Higress/Route_Matching_and_Merging.md)、[Backend and Traffic Policy](/docs/CS/Framework/Higress/Backend_and_TrafficPolicy.md)、[EnvoyFilter](/docs/CS/Framework/Higress/EnvoyFilter.md)、[AI Proxy](/docs/CS/Framework/Higress/AI_Proxy.md)、[AI Cache](/docs/CS/Framework/Higress/AI_Cache.md)、[AI Load Balancer](/docs/CS/Framework/Higress/AI_Load_Balancer.md)、[AI Security Guard](/docs/CS/Framework/Higress/AI_Security_Guard.md)、[AI Token Ratelimit](/docs/CS/Framework/Higress/AI_Token_Ratelimit.md)、[AI Quota](/docs/CS/Framework/Higress/AI_Quota.md)、[AI Statistics](/docs/CS/Framework/Higress/AI_Statistics.md)、[MCP Server](/docs/CS/Framework/Higress/MCP_Server.md)、[Secret](/docs/CS/Framework/Higress/Secret.md)、[Standalone and All-in-One](/docs/CS/Framework/Higress/Standalone_and_AllInOne.md)、[Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)、[Call Graph](/docs/CS/Framework/Higress/Call_Graph.md) 与 [Service Registry](/docs/CS/Framework/Higress/Service_Registry.md) 把承载机制的关键源码直接抄进正文，读者不必另开编辑器。代码块里的 `// ...` 表示节选省略，省略范围在块外写明。
- **每篇分册末尾都有 `## Unverified`**，这是本子树的固定结构，也是硬禁区：那里面的东西一条都不许写进正文。

### Disproved Claims

以下条目曾以"事实"形态流传，已被源码或文档核实推翻：

- "`ai-proxy` 的 `capabilities` 配了就绕过重写直接透传"（它是 `ApiName → path` 映射表，供 `OverwriteRequestPathHeaderByCapability` 与 `IsSupportedAPI` 使用；是否改 body 取决于 `protocol` 与 provider 实现的接口，详见 [AI Proxy](/docs/CS/Framework/Higress/AI_Proxy.md)）
- "`ai-statistics` 零配置也能拿到全部 AI 指标、且对任意路径生效"（token/耗时/失败 8 个 counter 确实不依赖 `attributes`，但只统计通过路径与 content-type 闸门的响应；启用 `use_default_attributes` / `use_default_response_attributes` 且未显式配置 `enable_path_suffixes` 时默认只匹配 `/completions`、`/messages`；只有不启用默认属性又不配后缀时才全路径生效）
- "`ai-statistics` 的指标是带 `ai_route` / `ai_cluster` / `ai_model` / `ai_consumer` label 的多维指标"（v2.2.5 用 `route.<route>.upstream.<cluster>.model.<model>.consumer.<consumer>.metric.<name>` 把四个维度拼进指标名，每个组合一个独立 counter）
- "`mcp-server` 同一个端点支持 GET SSE 会话或 DELETE 终止会话"（v2.2.5 的 `onHttpRequestHeaders` 对 GET 直接 405 `not_support_sse_on_this_endpoint`、对 DELETE 直接 405 `session_termination_not_supported`，只接受 POST JSON-RPC；`sse` 仅指 `mcp-proxy` 代理上游 MCP Server 的传输）
- "`mcp-server` 校验上游凭证失败会拒绝调用"（`RestMCPTool.Call` 里 `applySecurity` 报错只记日志，请求仍带着可能不完整的认证继续发出）
- "`mcp-server` 通过 `x-envoy-allow-mcp-tools` 动态收窄工具，且该头会透传给上游"（与配置 `allowTools` 取交集，且读取后立即 `RemoveHttpRequestHeader`；空头视为未设置，纯逗号空白头解析为空集 -> 拒绝全部）
- "`toolSet` 端点可以直接执行 `tools/call`"（`ComposedMCPServer` 只聚合 `tools/list`，`tools/call` 在自身端点返回 method not found，需由 `mcp-router` 转发）
- "modern MCP 客户端与 legacy 走同一套工具校验"（`2026-07-28` 需要 `MCP-Protocol-Version` + `Mcp-Method` + `Mcp-Name` 三个头且 body 上限收紧到 1 MiB；direct tool 的 schema 校验失败会标 legacy-only 或 validation-unavailable，modern 调用被拦截并计 `mcp_server_schema_validation_unavailable_*`）
- "`ai-quota` 必须配合 `ai-statistics` 才能计量 token、管理接口收 JSON"（源码自己调 `pkg/tokenusage.GetTokenUsage` 从响应解析 usage；`/refresh` 与 `/delta` 用 `url.ParseQuery` 读表单 body；进站 Redis `GET` 报错直接 403 而不是放行）
- "`ai-token-ratelimit` 的 `global_threshold` 与 `rule_items` 互斥、`rule_items` 命中第一条即停"（v2.2.5 源码可同时配置，且所有命中规则都评估、任一触发即拒绝；请求阶段只读检查不预占，响应结束才按 usage 累加）
- "`ai-token-ratelimit` 的 `limit_keys` 可以随便写精确值"（per 类型只接受 `regexp:...` 或 `*`，字面值在解析阶段报错；精确匹配用非 per 类型）
- "`ai-security-guard` 只有拒绝、没有脱敏"（v2.2.5 的 `MultiModalGuard` 路径有 `riskAction` / 分维度 `mask`，但只对 `sensitiveData` 生效，其他维度配 `mask` 会被降级为 `block`；`TextModerationPlus` 路径不消费 `riskAction`，audit 动作不存在）
- "`ai-security-guard` 开启 `checkResponse` 会把流式响应变成非流式"（SSE 走 `NeedPauseStreamingResponse` 逐块缓冲、通过后 `InjectEncodedDataToFilterChain` 原样注入，仍是流式）
- "`ai-load-balancer` 的 `endpoint_metrics.rate_limit` 默认 1 能限制单 pod 流量"（占比最大 1.0 且判断是严格 `>`，默认 1.0 永不触发溢出；且滑动窗口只在插件实例内存，不跨副本）
- "`prefix_cache` 与 `global_least_request` 各自维护独立计数"（两者都用 `higress:global_least_request_table:{route}:{cluster}` 作为在途计数 hash key）
- "`ai-cache` 默认 `threshold=1000` + `thresholdRelation=lt` 让余弦相似度永不命中"（`compare` 对 `lt` 是 `score < threshold`，0~1 的余弦分数几乎恒为真、几乎必命中；改成 `gt` 又保留 1000 才会永不命中，详见 [AI Cache](/docs/CS/Framework/Higress/AI_Cache.md)）
- "`ai-cache` 命中响应体的 `id` 是 `ai-cache.hit`"（默认模板的 `id`/`model` 是 `from-cache`，`ai-cache.hit` 是传给 Envoy 的 response detail）
- "`ai-proxy` 的 `failover` 必须配 `healthCheckModel`"（源码 `Validate` 只要求 `healthCheckModel` 或 `cooldownDuration` 至少一个，只配冷却时间就不会主动探活）

- "`global.enableIstioAPI` / `global.enableGatewayAPI` 默认 false"（`helm/core/values.yaml` 在 v2.2.5 是 **true**；只有 `hgctl` 的 `k8s` profile 会显式改成 false）
- "`PILOT_SCOPE_GATEWAY_TO_NAMESPACE` 默认 true"（v2.2.5 的 `pilot.env` 是 `"false"`）
- "控制面 Pod 里只有一个 higress-core 进程，没有 pilot 容器"（Helm 模板是 `higress-core` + `discovery` 两个容器；只是两者共享同一份 fork 代码与同一个 Pod 网络）
- `ai-security-guard` 的 "block / mask / audit 三种处置"（只有检查+拒绝，脱敏属 `ai-data-masking`）
- "WAF 依赖 ModSecurity 引擎"（底座是 Coraza，兼容的是 SecLang 与 Phase 规范）
- "多 API Key 轮询"（文档原文是随机）
- "模型级 fallback 是 `ai-proxy` 的能力"（在控制台 AI 路由管理的降级配置）
- "指标端口只有 15020、15090 不存在"（源码 `_pod.tpl` 声明了 `containerPort: 15090` / `http-envoy-prom`，但默认 Pod 注解与 PodMonitor 的抓取端口都是 15020 / `istio-prom`）
- "`LITE_METRICS` 精简指标开关不存在"（`helm/core/values.yaml` 有 `global.liteMetrics: false`，`_pod.tpl` 为真时注入环境变量 `LITE_METRICS=on`；消费端在 istio fork，精简哪些统计项未核实）
- "50+ 官方插件"（文档站标 41）
- "本地限流配 100 QPS、3 副本实际约 300 QPS"（无出处；官方"每实例"口径是 `higress.io/route-limit-rps|rpm`，且带默认 **5 倍** burst 放大）
- "nacos 可作 MCP server 注册源"（仅 `nacos3`，且这条限制在源码里是**软校验**——nacos2 配了只打 error 日志后静默跳过）
- "Http2Rpc 支持 Dubbo3 Triple"（官方逐字"暂不支持 Triple 协议"，Triple 走 gRPC 直接代理）
- 语义缓存阈值字段 `similarityThreshold`（实为 `vector.threshold` + `vector.thresholdRelation`，且默认组合对 Cosine / DotProduct 永不命中）
- "`global.watchNamespace` 能限定所有配置入口"（只缩 Ingress/Knative/Secret/McpBridge/WasmPlugin/Http2Rpc 的 informer；Gateway API 控制器、`higress-config` 控制器、statusSyncer/ACME 都不受它限制，详见 [Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md)）
- "主仓能通过 `--clusterRegistriesNamespace` 或 `RawClusterId` 接多集群"（前者无消费点、后者无赋值点，两个 `remote*Controllers` map 只有 `AddLocalCluster` 一处写入，详见 [Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md)）
- "`ConfigUpdate` 只有 `bootstrap/server.go` 一个调用点"（全仓非测试代码 **10 处**、三类触发源；"唯一"只在方法 / 对象层面成立，十条共享同一个 `*xds.DiscoveryServer`）
- "EnvoyFilter 全仓只有 `convertEnvoyFilter` 一个制造点"（路由翻译族 4 处 + ConfigMap 派生族 5 处，共 **9 处** `networking.EnvoyFilter{` 构造）
- "standalone 的 `flat` / `legacy` 是 `nacos_rest.go` 里的对象序列化格式"（前者是 file 后端 Ingress 专用简写 codec，后者是 APIGroupInfo 的 HTTP 内容协商器，都不在 nacos 后端）
- "`higress-standalone` 缺 wasmplugins / mcpbridges 的 CRD schema"（它们不是 CRD，而是内置 typed API group，Go 类型来自 `higress/v2@v2.1.8`；5 个静态 CRD YAML 只服务 discovery，且 CRD watch 恒空）
- "独立部署注册了约 21 类资源"（精确为 **11 个 APIGroupInfo**、21 次 `appendStorage` 加 1 个直挂的 `subjectaccessreviews`）

### Overturned by Source

① **`hgctl config` 这条把名字记错了——真实命令是 `hgctl gateway-config`**（`Use: "gateway-config"`，`hgctl/pkg/config_cmd.go`，别名 `gc`），二级命令确为 all / bootstrap / cluster / endpoint / listener / route（抓 xDS）。这条结论的**存在性**是对的（文档站 hgctl 页没列它，旧版写成"不存在的子命令"是反了），但**不存在叫 `config` 的顶层子命令**；`profile` / `install` / `upgrade` 等是 root 的子命令。

② **`wrapper.ProcessStreamDone` 与 `ProcessStreamDoneBy` 两个名字都真实存在**（前者见主仓 `plugins/wasm-go/pkg/mcp/server/plugin.go`，后者是文档 SDK 页形态；`wrapper` 包在外部模块 `github.com/higress-group/wasm-go`，本地不可枚举导出项），不许再写"其中一个不存在"。

③ **文档的 41 款插件不都在 wasm-go**：认证基础族（`key_auth` / `basic_auth` / `jwt_auth` / `hmac_auth` / `oauth` / `bot_detect` / `request_block` / `key_rate_limit` / `custom_response` 等）在 **`plugins/wasm-cpp/`（snake_case、bazel）**，`ai-data-masking` 在 **`wasm-rust/`**；而 `plugins/wasm-go/extensions/` 有 **53** 个目录、约 20 个没有文档页（`mcp-router` 就在此列——**存在性成立、语义未读**，旧版"不存在 mcp-router"是错的）。

④ **`ai-proxy` 的 provider 数是 38，不是 37，`ai360` 也确实存在**：`plugins/wasm-go/extensions/ai-proxy/provider/provider.go` 共 38 个 `providerType*` 常量，`providerInitializers` 注册表也恰 38 项，`providerTypeAi360` 就在常量块里。文档收录的 33 个 type 字符串全部能在源码找到，源码多出 `galadriel` / `kling` / `longcat` / `vllm` 四个厂商类型与内部 `generic`。顺带一条方法论教训：codegraph 的 `implements` 边给该接口连出 40 条，其中混进 `ai-cache/vector/` 的同名 `providerInitializer`，属于按名称匹配的误连，不能当 provider 数引用。

⑤ **指标端口不是"只有 15020"，`LITE_METRICS` 也不是空穴来风**：`helm/core/templates/_pod.tpl` 同时声明 `containerPort: 15020`（`istio-prom`）与 `containerPort: 15090`（`http-envoy-prom`），但默认 Pod 注解与 PodMonitor 都只抓 15020；`helm/core/values.yaml` 有 `global.liteMetrics: false`，为真时注入 `LITE_METRICS=on`，消费在 istio fork 内，精简效果未核实。

⑥ **启动时的 CRD 版本检查不是硬门禁**：`bootstrap.Start` 用 30 秒超时 ctx 调 `CheckCRDVersions`，发现缺失 / storage 版本不符 / 无 schema / 缺关键字段时只打 `CRD VERSION WARNINGS` 告警并继续启动，gate 的细节在 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)。

⑦ **Gateway API 默认开启的是控制器而不是 Deployment 控制器**：v2.2.5 `enableGatewayAPI: true`、`enableGatewayAPIDeploymentController: false`，`deploymentcontroller.go` 末尾写明 `// DeploymentController is removed by Higress`；默认 Gateway 走共享 `defaultGatewaySelector`，不是每个 Gateway 一套 Pod。

另有一批容易记错的源码事实：`higress serve` 进程里直接编进了 pilot fork 的 `pilot/pkg/xds`，并把自己的 `*xds.DiscoveryServer` 同时交给翻译层与证书模块，而 K8s 部署里另有 `discovery` 容器跑 pilot；配置是 pilot 反向 pull、每次 List 全量重算、Higress 侧 debounce 是死字段；`higress-config` 的 `mesh` 段不走 Higress 解析（注入的是 `meshwatcher.NewTestWatcher` 空对象）；ACME 只有 HTTP-01 且多副本零互斥；独立部署的 apiserver 是 `sample-apiserver` fork，CR 存 Nacos 或文件树而非 etcd。符号图与源码双证另补三条：六个 generator 各自一次 `Environment.List`，只有 ServiceEntry 排序（为 IP 分配确定性）；独立部署只有 Secret 走 Nacos AES 加密，resourceVersion 由内容 MD5 模拟并配合 `CasMd5` 乐观锁；file 后端的 100ms fsnotify 去抖发生在 apiserver 侧，与控制器侧的"debounce 死字段"不是同一层。

## Links

- [Ingress](/docs/CS/Container/k8s/Ingress.md)
- [Gateway API](/docs/CS/Container/k8s/Gateway_API.md)
- [Nginx Compare](/docs/CS/CN/nginx/compare.md)
- [Spring Cloud Gateway](/docs/CS/Framework/Spring_Cloud/gateway.md)
- [Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)
- [Helm](/docs/CS/Container/k8s/Helm.md)

## References

- [Higress 是什么](https://higress.ai/docs/latest/overview/what-is-higress/)
- [Higress 参数配置](https://higress.ai/docs/latest/user/configurations/)
- [全局配置说明](https://higress.ai/docs/latest/user/configmap/)
- [Mcp Bridge 配置说明](https://higress.ai/docs/latest/user/mcp-bridge/)
- [Higress 自定义 CRD 开发指引](https://higress.ai/docs/latest/dev/customresourcedefinition/)
- [组件编译说明](https://higress.ai/docs/latest/dev/architecture/)
- [源码阅读指引](https://higress.ai/docs/latest/dev/code/)
- [基于 Docker Compose 进行独立部署](https://higress.ai/docs/latest/ops/deploy-by-docker-compose/)
- [Wasm 插件使用简介](https://higress.ai/docs/latest/user/plugins/intro/)
- [Higress 插件市场](https://higress.ai/plugins/)
- [版本计划](https://higress.ai/docs/latest/overview/roadmap/)
- [Higress v2.2.5 源码](https://github.com/alibaba/higress/tree/v2.2.5)
- [Higress GitHub 仓库](https://github.com/alibaba/higress)