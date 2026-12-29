## Introduction

前面几篇分别拆了进程启动、事件入口和 Helm 渲染，但都绕不过一个横切问题：**Higress 到底在看哪些命名空间、把哪些东西认成"自己的集群"？** 这一页把 `watchNamespace`、系统命名空间、`internal.higress.io/cluster-id` 注解、`--clusterID` / `--clusterAliases` / `--clusterRegistriesNamespace` 放到同一条链上核对，结论是：

- **`--watchNamespace` 不是统一的租户边界**：它确实会把 Ingress v1/v1beta1、Knative Ingress、Secret、McpBridge、WasmPlugin、Http2Rpc 的 informer 缩到一个命名空间；但 **Gateway API 控制器、`higress-config` 控制器、status syncer 与 ACME 配置都不受它影响**。
- **系统命名空间写死为 `POD_NAMESPACE`**（默认 `higress-system`）：`higress-config` 控制器只在 `PodNamespace` 里监听 ConfigMap，而且**监听的是该命名空间的全部 ConfigMap**，靠 handler 里的 `name == higress-config` 过滤；状态回写与证书配置也固定读这里。
- **集群身份靠一对内部注解传递**：控制器的 `Options.ClusterId` 在 `List()` 时写成 `internal.higress.io/cluster-id` / `raw-cluster-id`，转换阶段再用注解值回查 `remoteIngressControllers` / `remoteGatewayControllers`。主仓默认 `ClusterId` 被归一为空串，所以唯一键是 `""`；用户自己写同键会被覆盖。
- **"多集群"在主仓只有接口，没有入口**：两个 `remote*Controllers` map 只有 `AddLocalCluster` 一个写入点；`--clusterRegistriesNamespace` 没有任何消费点；`RawClusterId` 从未被赋值；`--clusterAliases` 只传给 fork 的 `NewDiscoveryServer`；Helm 的 `istio-kubeconfig` 可选 Secret 只挂给 `discovery` 容器，`higress serve` 根本不读它。
- **Helm 的 `global.multiCluster.enabled` 默认 `true`，但模板从未引用**；`gateway.networkGateway` 只改 Service 端口与一个网络视图环境变量，`meshNetworks` 只是原样写进 `higress-config`。真正的多集群前提是外部/fork 代码先往 map 里注册 controller，仓库里没有这条路径。

<div style="text-align: center;">

![资源作用域与集群身份](./img/higress-resource-scope.svg)

</div>

<p style="text-align: center;">图 1. 资源作用域与集群身份：左侧是 watchNamespace 的覆盖与漏网，中部是 cluster-id 注解的三步回查，底部是多集群预留接口与三个集群名。</p>

## 一、`watchNamespace` 的真实覆盖面

`--watchNamespace` 经 `ServerArgs.WatchNamespace` 进入 `common.Options`（`pkg/bootstrap/server.go` 的 `initConfigController`），随后同时被下层控制器当作 **informer 的命名空间过滤器** 和 **`shouldProcessIngress` 的二次判断**。逐个核对构造点：

| 入口 / 控制器 | 是否受限 | 源码依据 |
| :-- | :-- | :-- |
| Ingress `networking.k8s.io/v1` | **是** | `ingressv1.NewController` 把 `opts.Namespace` 设为 `WatchNamespace`，`shouldProcessIngress` 末尾再比较 `WatchNamespace == ing.Namespace` |
| Ingress `extensions/v1beta1` | **是** | `ingress.NewController` 同样把 `WatchNamespace` 传给 informer 与判断函数 |
| Knative Ingress | **是** | `kingress.NewController` 的 `NewIngressInformer(..., options.WatchNamespace, ...)`，Service informer 也用同一 namespace，`shouldProcessIngress` 再判一次 |
| Secret | **是** | `secret.NewController` 的 `InformerOptions.Namespace = options.WatchNamespace`，并排除 `helm.sh/release.v1` 与 ServiceAccount token 两类 Secret |
| McpBridge / WasmPlugin / Http2Rpc | **是** | 三者都在 `WatchNamespace == ""` 时走全局 informer，非空时用 `New*Informer(client, WatchNamespace, ...)` 建限定命名空间的 informer |
| Gateway API（GatewayClass、Gateway、HTTPRoute、InferencePool 等） | **否** | `gatewayController.NewController` 通过 `crdclient.NewForSchemas` 建 store，构造时没有把 `WatchNamespace` 传进去 |
| `higress-config` ConfigMap | **否** | `configmap.NewController(localKubeClient, clusterId, namespace)` 的 namespace 是 `IngressConfig.namespace`（即 `PodNamespace`），与 `WatchNamespace` 无关 |
| Ingress / Knative 的 status 回写、证书 ConfigMgr | **否** | statusSyncer 的 `SystemNamespace` 与 `cert.NewConfigMgr(namespace, ...)` 都是 `PodNamespace` |

推论：把 `global.watchNamespace` 设成某个业务命名空间，**并不等于**"只让这个命名空间生效"。它会把 Ingress/Knative/Secret/McpBridge/WasmPlugin/Http2Rpc 缩进去，但：

- Gateway API 的 `Gateway`、`HTTPRoute`、`GatewayClass` 仍然全集群 watch，仍可引用别的命名空间的后端（受 Gateway API 自身跨命名空间规则约束）；
- 装在 `higress-system` 的 `higress-config` 仍会被监听并被 `serve` 消费；
- `global.oneNamespace=true` 是**另一条路**：Helm 只在 `discovery` 容器 args 里加 `-a <Release.Namespace>`，并且 `watchNamespace` 非空时另给 `discovery` 注 `ISTIO_WATCH_NAMESPACE`，两者都发生在 pilot fork 侧，与 `higress serve` 的 `--watchNamespace` 不是同一个开关。

## 二、系统命名空间：`PodNamespace` 写死了哪些东西

`pkg/config/envs.go` 的 `PodNamespace = env("POD_NAMESPACE", "higress-system")` 被 Bootstrap 取为 `ns`，随后同时进入三个位置：

1. `common.Options.SystemNamespace = PodNamespace`；
2. `translation.NewIngressTranslation(kubeClient, xdsServer, ns, options)` 的 `namespace` 参数，也就是 `IngressConfig.namespace`；
3. `common.Options.GatewaySelectorValue` 默认值是 `higress-system-higress-gateway`，其中前缀同样是约定好的 `higress-system`（Helm 模板则会传 `{{ Release.Namespace }}-{{ gateway.name }}` 覆盖它）。

`IngressConfig.namespace` 决定了以下对象的位置与范围：

- **`higress-config` 的 ConfigMap informer** 监听的是 `PodNamespace` 全部 ConfigMap，`CommonController.onEvent` 对每个 ConfigMap 事件都入队，最终在 `ConfigmapMgr.AddOrUpdateHigressConfig` 开头用 `if name.Namespace != c.Namespace || name.Name != HigressConfigMapName { return }` 过滤。因此同命名空间里别的 ConfigMap 变更会产生一次空跑的队列事件，但不会触发解析或推送；同时，删除 `higress-config` 时 `CommonController` 的删除语义见 [Controller](/docs/CS/Framework/Higress/Controller.md)。
- **派生 Istio 资源的命名空间**：`convertGateways`、`convertVirtualService` 等把生成的 `Gateway` / `VirtualService` 的 `Namespace` 写成 `m.namespace`，也就是 `PodNamespace`，而不是源 Ingress 的命名空间。所以从资源视角看，所有 Ingress 都被"搬"进了系统命名空间；路由名里还要再加源 namespace 与 name 保证不冲突（[Route Matching and Merging](/docs/CS/Framework/Higress/Route_Matching_and_Merging.md)）。
- **注解里的 Secret 模板边界**：`createWrapperConfigs` 在解析注解前调用 `templateProcessor.RestrictTemplatesToNamespace(rawConfig.Annotations, rawConfig.Namespace)`，把跨命名空间引用替换为占位符——这是比 `watchNamespace` 更细的一层边界，详见 [Secret](/docs/CS/Framework/Higress/Secret.md)。
- **状态回写**：`statusSyncer` 用 `SystemNamespace` 列 `app=higress-gateway` 的 LoadBalancer Service 取入口 IP；证书 `httpsConfigMgr` 也只从 `PodNamespace` 读配置。两者都不受 `watchNamespace` 影响，详见 [Controller](/docs/CS/Framework/Higress/Controller.md) 与 [Certificates and ACME](/docs/CS/Framework/Higress/Certificates_and_ACME.md)。

## 三、`cluster-id` 注解：从控制器身份到派生资源

### 3.1 第一步：唯一注册点 `AddLocalCluster`

`initConfigController` 里 `s.RegistryOptions.KubeOptions.ClusterID` 默认是字符串 `"Kubernetes"`，随后：

- 若 `options.ClusterId == "Kubernetes"`，`initConfigController` 把它改写成 `""`；
- `NewIngressConfig` 再做一次同样的归一（`if clusterId == "Kubernetes" { clusterId = "" }`）；
- `AddLocalCluster(options)` 把新建的 Ingress 控制器写进 `m.remoteIngressControllers[options.ClusterId]`；`features.EnableGatewayAPI` 为真时同时把 Gateway API 控制器写进 `m.remoteGatewayControllers[options.ClusterId]`。

`remoteIngressControllers` / `remoteGatewayControllers` 是 `map[cluster.ID]...`，整个主仓对它们的写入只有这一处（`AddLocalCluster`）。`clusterAliases` 与 `clusterRegistriesNamespace` 都不会在这里新增条目。

### 3.2 第二步：`List()` 给每个 Ingress 盖上内部注解

三个 Ingress 控制器的 `List()` 在 `DeepCopy` 原始对象后调用 `common.CreateOrUpdateAnnotations(annotations, c.options)`：

```go
out[ClusterIdAnnotation] = options.ClusterId.String()
out[RawClusterIdAnnotation] = options.RawClusterId
```

两个键的定义在 `pkg/ingress/kube/common/model.go`：

```go
const ClusterIdAnnotation    = "internal.higress.io/cluster-id"
const RawClusterIdAnnotation = "internal.higress.io/raw-cluster-id"
```

函数先复制用户注解，再覆盖这两个同键，所以**用户自己写 `internal.higress.io/cluster-id` 不会生效**。另外 `Options.RawClusterId` 在主仓只有声明、读取与 `CreateOrUpdateAnnotations` 的写入，**没有任何赋值点**，所以 `raw-cluster-id` 在单集群路径下恒为空串。

### 3.3 第三步：转换阶段凭注解回查 map

`createWrapperConfigs` 先按 `remoteIngressControllers` 的 key 建两份表：每个 cluster ID 对应的 `SecretLister` 与 `ServiceLister`，放进 `annotations.GlobalContext`；同时把每个原始配置上的 `GetClusterId` / `GetRawClusterId` 填进 `annotations.Ingress.Meta`。之后：

- `convertGateways`、`convertVirtualService` 里的 HTTP 路由转换（`ConvertHTTPRoute` / `ApplyDefaultBackend`）、`convertDestinationRule`（`ConvertTrafficPolicy`）、`applyCanaryIngresses` 等处都做 `clusterId := common.GetClusterId(cfg.Config.Annotations)`，再用 `m.remoteIngressControllers[clusterId]` 找控制器；找不到就 `continue`，只静默跳过这一条配置，不报错也不兜底。
- 注解处理器里的 `default_backend`、`mirror` 用 `globalContext.ClusterServiceList[config.ClusterId]` 查 Service，缺失时打 `service lister of cluster %s doesn't exist` 错误日志。
- `processMTLS`、Ingress TLS server、Knative TLS 等的 `CredentialName` 则把 `RawClusterId` 传给 fork 的 `credentials.ToKubernetesIngressResource(rawClusterId, ns, name)`；在单集群下第一个实参恒为空串。
- 派生出的 `Gateway` 与 `VirtualService` 在 `Meta.Annotations` 上带 `internal.higress.io/cluster-id`：Gateway 用 `gateway.ClusterId.String()`；VirtualService 取首个路由的 cluster ID，没有路由时回退 `GetClusterId(cfg.Annotations)`。Knative 侧同理，派生 Gateway / VirtualService 也写这个键。

一套完整链路可以压缩成：

```text
AddLocalCluster(options.ClusterId="")
        │  map[""] = 本地 IngressController / GatewayController
        ▼
Ingress List() ── DeepCopy ── CreateOrUpdateAnnotations()
        │  internal.higress.io/cluster-id=""
        │  internal.higress.io/raw-cluster-id=""
        ▼
createWrapperConfigs() ── 按 cluster 建 Secret/Service lister 表
        ▼
convert*() ── GetClusterId(annotations) ── remoteIngressControllers[id]
        │  命中 "" → 本地控制器继续转换；未命中 → continue
        ▼
派生 Gateway / VirtualService（namespace=PodNamespace，带 cluster-id 注解）
```

这套协议对多集群是"-ready"的：只要某个外部代码往 map 里写进第二个 key，再让来自那个集群的配置带上对应的注解，转换与注解解析就能查到它。但**把远端配置送进 map 的那一段，主仓没有实现**。

## 四、多集群入口清单：字段、flag 与真实消费点

| 名字 | 声明位置 / 默认值 | 主仓消费点 | 判断 |
| :-- | :-- | :-- | :-- |
| `RegistryOptions.ClusterRegistriesNamespace` / `--clusterRegistriesNamespace` | `pkg/bootstrap/server.go` 结构体字段；`pkg/cmd/server.go` 注册 flag，默认空串 | 没有任何读取点 | **死字段**：注释说存放多集群 Secret，但没有 controller 去监听 |
| `KubeOptions.ClusterID` / `--clusterID` | 默认 `"Kubernetes"` | 传给 `initConfigController`（归一为 `""` 作为 map 键）、`newStatusSyncer`、`NewKubeJWTAuthenticator` | 有消费；Helm 的 controller 容器不注入 `CLUSTER_ID` 环境变量，始终走 flag 默认值 |
| `KubeOptions.ClusterAliases` / `--clusterAliases` | 默认空 map | 仅 `xds.NewDiscoveryServer(s.environment, ClusterAliases, ...)` | 交给 fork；主仓看不到别名解析逻辑 |
| `RawClusterId`（`common.Options`） | 结构体字段，零值 `""` | 被 `CreateOrUpdateAnnotations` 输出到 `raw-cluster-id`，被 `GetRawClusterId` 读出后填进注解上下文 | **无赋值点**；所有凭据名的 cluster 实参恒为空 |
| `remoteIngressControllers` 额外条目 | `map[cluster.ID]` | 全部读取点见上；写入只有 `AddLocalCluster` | 主仓没有 `AddRemoteCluster` |
| `remoteGatewayControllers` 额外条目 | 同上 | 同上；写入只有 `AddLocalCluster` 内的 `if features.EnableGatewayAPI` | 同上 |
| Helm `istio-kubeconfig` Secret | `helm/core/templates/controller-deployment.yaml` 的 optional volume，挂给 `discovery` 到 `/var/run/secrets/remote`，env `KUBECONFIG=/var/run/secrets/remote/config` | `higress serve` 不挂载该卷、不读该 env；`serve` 的 kubeconfig 只认 `--kubeconfig` flag（Helm 不传，默认 in-cluster） | 只影响 pilot fork 侧；是否真被用于读取远端集群配置未核实 |
| Helm `global.multiCluster.enabled` | `values.yaml` 默认 `true`，注释描述多集群通过 ingressgateway 互通 | 模板一次也没有引用 | **无效 values**；仅 README 表格里有它 |
| Helm `global.multiCluster.clusterName` | 默认 `""` | `discovery` 的 `CLUSTER_ID`、注入器 ConfigMap 的 `clusterID` | 有效；不影响 Gateway Pod 与 `higress serve`，见 [Helm Chart](/docs/CS/Framework/Higress/Helm_Chart.md) |
| Helm 顶层 `clusterName` | 默认 `""` | Gateway Pod 的 `ISTIO_META_CLUSTER_ID` | 有效；不影响 discovery |
| `global.meshNetworks` | 默认 `{}` | `configmap.yaml` 原样写入 `meshNetworks` | 只是数据透传；主仓不解析 |
| `gateway.networkGateway` | 默认 `""` | `service.yaml` 换端口列表（15021/15443/15012/15017），`_pod.tpl` 注 `ISTIO_META_REQUESTED_NETWORK_VIEW`，Service 加 `topology.istio.io/network` 标签 | 只是网络视图/端口形态；不代表主仓有跨集群服务发现逻辑 |

把这些摆在一起，可以给出本页最重要的判断：**Helm 可以设置 `CLUSTER_ID`、可以挂 `istio-kubeconfig`、可以写 `meshNetworks`，但这些都作用在 `discovery` 或 Gateway 元数据上；Higress 自己的 `serve` 进程从头到尾只注册了一个本地集群，键是空串。** 因此在本仓库 v2.2.5 的代码范围内，不要指望通过 values 或 flag 打开真正的多集群配置分发。

## 五、和相邻机制的边界

### 5.1 与 `gatewaySelectorValue`、`ingressClass` 的区别

- `gatewaySelectorValue` 是控制面**找数据面**的标签（默认 `higress-system-higress-gateway`，Helm 传 `{{ Release.Namespace }}-{{ gateway.name }}`），只用于选择 `Gateway` 资源对应的 Pod 标签，与 namespace 过滤无关。
- `ingressClass` 是控制器**找 Ingress** 的第二把筛子：它先按 class 过滤，再按 `WatchNamespace` 过滤；二者是 AND 关系。
- `gatewayClass` 只用于 Gateway API 控制器判定哪个 `GatewayClass` 归自己管；Gateway API 控制器不看 `WatchNamespace`。

### 5.2 为什么 `watchNamespace` 不能当安全边界

即使把它设成业务命名空间，Gateway API 仍然可以从任意命名空间转发流量；`higress-config` 与状态 sa 仍然读系统命名空间；Ingress 注解虽被限制为同命名空间 Secret 模板，但控制面进程本身依然拥有把配置写回节点网关的能力。真正的隔离单位是"一套独立安装的 higress-controller + 独立 Gateway"，而不是 `watchNamespace` 或 `oneNamespace` 这两个 values。

## 六、排障对照表

| 现象 | 先查 | 结论 |
| :-- | :-- | :-- |
| 设了 `global.watchNamespace`，Gateway API 仍在别命名空间生效 | `gatewayController` 构造 | 预期：Gateway API store 无 namespace 限制；要隔离就拆安装 |
| 设了 `watchNamespace` 后 `higress-config` 修改仍有反应 | ConfigMap 控制器 namespace | 预期：它固定看 `PodNamespace` |
| `watchNamespace` 之外建的 Ingress 被忽略但同 ns 的 WasmPlugin 仍不生效 | WasmPlugin informer 同样受限 | 把 WasmPlugin / McpBridge / Http2Rpc 建在 watchNamespace 内，或改成空串 |
| 自己加 `internal.higress.io/cluster-id` 想把路由指到别的集群 | `CreateOrUpdateAnnotations` 覆盖 | 用户写不了；且主仓没有第二个集群 controller，写非空值反而会让该配置在转换时被 `continue` 跳过 |
| 配了 `--clusterID=cluster-a` 后发现路由没生成 | `initConfigController` 归一逻辑 | 显式传 `cluster-a` 不会被归一，它会成为 map 键；但 `CreateOrUpdateAnnotations` 写出的也是 `cluster-a`，本地转换能命中；若同时把 `ClusterId` 写成别的值（如从别处注入）才会查不到。默认不传时 `"Kubernetes"` 被归一为 `""`，与 `AddLocalCluster` 一致 |
| 配了 `--clusterRegistriesNamespace` 期待自动发现多集群 | 全仓 grep | 无消费者；主仓不支持通过 Secret 注册远端集群 |
| 改了 `global.multiCluster.enabled` 无任何变化 | 模板 grep | 模板未引用该键 |
| 配了 `istio-kubeconfig` 后 `serve` 仍读本地集群 | 挂载点 | 该卷只挂在 `discovery`；`serve` 只用 in-cluster 或 `--kubeconfig` |
| `networkGateway` 打开后业务端口从 Service 消失 | `service.yaml` | 预期：端口列表被替换成网格四端口；业务流量走 Pod 端口或其它入口 |

## Unverified

- `cluster.ID` 是 fork（`istio.io/istio/pkg/cluster`）里的类型，其 `String()` / 空值语义未在本地源码核实；本页只依据主仓代码把 `""` 当作 map 键使用的事实推断默认路径。
- `credentials.ToKubernetesIngressResource(rawClusterId, ns, name)` 的定义位于 fork；`rawClusterId` 为空串时拼出的凭据名具体长什么样（是否就是 `kubernetes://<ns>/<name>` 或带额外前缀）未核实，本页只确认传参恒为空。
- `xds.NewDiscoveryServer` 如何使用 `ClusterAliases`、是否在内部把它们注册为额外 cluster controller，无法从主仓核实；本页只确认主仓只把 map 传进去，没有其它读取点。
- `discovery` 容器读取 `istio-kubeconfig`（`KUBECONFIG=/var/run/secrets/remote/config`）后的具体行为，以及该 Secret 由谁创建、如何消费，位于 fork 与外部控制台；主仓只看到可选卷与 env 存在。
- `PILOT_ENABLE_CROSS_CLUSTER_WORKLOAD_ENTRY`、`ENABLE_PUSH_ALL_MCP_CLUSTERS`、`PILOT_SCOPE_GATEWAY_TO_NAMESPACE`、`ISTIO_WATCH_NAMESPACE` 等 pilot 环境变量由 fork 消费，主仓只确认 Helm 的注入位置与默认值。
- `NewKubeJWTAuthenticator` 收到未归一化的 `"Kubernetes"` 作为第三参数时如何与 `IngressConfig` 里的空串键协作，未在 fork 核实。
- Gateway API 控制器是否在 fork 内部对 `Gateway`/`HTTPRoute` 做额外命名空间校验，无法从主仓核实；主仓能确认的是它构造 store 时没有 namespace 参数。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)
- [Controller](/docs/CS/Framework/Higress/Controller.md)
- [Helm Chart](/docs/CS/Framework/Higress/Helm_Chart.md)
- [Secret](/docs/CS/Framework/Higress/Secret.md)
- [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)

## References

- <higress-2.2.5>：`pkg/bootstrap/server.go`（`initConfigController`、`RegistryOptions`、`initAuthenticators`）
- <higress-2.2.5>：`pkg/cmd/server.go`（`--clusterRegistriesNamespace`、`--clusterID`、`--clusterAliases`、`--watchNamespace`）
- <higress-2.2.5>：`pkg/ingress/config/ingress_config.go`、`kingress_config.go`、`pkg/ingress/translation/translation.go`
- <higress-2.2.5>：`pkg/ingress/kube/common/model.go`、`tool.go`、`controller.go`
- <higress-2.2.5>：`pkg/ingress/kube/ingressv1/controller.go`、`ingress/controller.go`、`kingress/controller.go`
- <higress-2.2.5>：`pkg/ingress/kube/secret/controller.go`、`gateway/controller.go`、`configmap/controller.go`、`mcpbridge/controller.go`、`wasmplugin/controller.go`、`http2rpc/controller.go`
- <higress-2.2.5>：`pkg/ingress/kube/annotations/default_backend.go`、`mirror.go`、`upstreamtls.go`、`annotations.go`
- <higress-2.2.5>：`helm/core/templates/controller-deployment.yaml`、`configmap.yaml`、`service.yaml`、`_pod.tpl`、`gateway-api-injector-configmap.yaml`、`values.yaml`