## Introduction

这一页只回答一个问题：**`helm install higress` 到底把 values 渲染成了哪些对象，哪些值并没有按你以为的方式生效。** 部署命令、升级顺序和排障链在 [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)；进程启动与端口时序在 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)；Higress 自己消费 `higress-config` 字段的逻辑在 [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md)。本页补的是两者之间的空白——**模板渲染层**。

先给五条结论，后文逐条拆：

- **一个 Controller Pod 里确实是两个容器，而且同名环境变量取值相反**：`higress`（`serve`）里 `PILOT_ENABLE_GATEWAY_API` 跟随 `global.enableGatewayAPI`，`discovery`（pilot）里被固定写成 `false`。Gateway API 的监听在 `higress serve` 进程里，不在 `discovery`。
- **`higress-config` 的 `higress` 字段是"只增不改"**：模板用 Helm `lookup` 读回集群里现存的 ConfigMap，再用 `merge` 合并——已有键优先。升级不会抹掉控制台写入的配置；反过来，**你改了 values 里某个已经存在的键，升级也不会覆盖它**。
- **`mesh` 字段的合并方向相反**：用 `mergeOverwrite` 合并 `.Values.meshConfig`，用户显式配置胜出。其中 `configSources` 固定带 `xds://127.0.0.1:15051`，当 `global.enableIstioAPI` 或 `global.enableGatewayAPI` 任一为真时再加 `k8s://`。
- **Gateway Pod 的权限由模板在安装时探测集群内核决定**：`lookup` 遍历所有 Node，只要有一个内核 `< 4.11.0`，就放弃 unprivileged 方案、回到 root 加 `NET_BIND_SERVICE`。这个探测只发生在安装/升级时，`helm template` 下 `lookup` 为空，看不到真实分支。
- **集群名有两个互不同步的 values 键**：Gateway Pod 的 `ISTIO_META_CLUSTER_ID` 取顶层 `clusterName`，`discovery` 的 `CLUSTER_ID` 与 Gateway API 注入器 ConfigMap 里的 `clusterID` 取 `global.multiCluster.clusterName`。默认都为空、都落到 `Kubernetes`，但只改一个时两套工作负载会拿到不同的集群名。

<div style="text-align: center;">

![Helm Chart 渲染与接线](./img/higress-helm-render.svg)

</div>

<p style="text-align: center;">图 1. Helm Chart 渲染与接线：从 values 到控制面双容器、共享 ConfigMap 与 Gateway 工作负载，红线标出两处身份错位。</p>

## 一、Chart 拓扑：仓库里只有 core，console 是远端依赖

`helm/higress` 是一个**没有 `values.yaml` 的 umbrella chart**，只有 `Chart.yaml`、`Chart.lock` 和 README。它声明两个 `2.2.5` 依赖：

| 依赖 | 来源 | 是否在仓库内 | 说明 |
| :-- | :-- | :-- | :-- |
| `higress-core` | `file://../core` | 是 | 本页分析的全部模板都在这里 |
| `higress-console` | `https://higress.io/helm-charts/` | 否（仅锁定 digest） | 控制台、内置 profile 等；本页不展开 |

`helm/core/Chart.yaml` 里还有一个可选依赖 `redis`（`file://../redis`, 0.0.1），条件为 `global.enableRedis`，默认 `false`。因为父 chart 没有 values 文件，使用 umbrella 安装时 `global.*` 由 Helm 自动透传给子 chart，非 `global` 的键则按子 chart 名归属；而 `helm/core/values.yaml` 里自带的默认值始终是回退基线。

`helm/core/templates` 的有效输出大致分成五组：

| 分组 | 模板 | 何时渲染 |
| :-- | :-- | :-- |
| **控制面** | `controller-deployment.yaml`、`controller-service.yaml`、`serviceaccount.yaml` 与 RBAC 模板 | 总是 |
| **配置与全局对象** | `configmap.yaml`、`ingressclass.yaml`、`fallback-envoyfilter.yaml` | 总是（`ingressclass.yaml` 有自己的门控） |
| **数据面** | `deployment.yaml` 或 `daemonset.yaml`（都 include `_pod.tpl`）、`gateway-service` 即 `service.yaml`、`hpa.yaml` | 按 `gateway.kind`、`gateway.service.type`、`gateway.autoscaling.enabled` |
| **可选观测与插件** | `podmonitor.yaml`、`promtail` 配置、`plugin-server-deployment.yaml` / `plugin-server-service.yaml` | 按 `gateway.metrics.enabled`、`global.o11y.enabled`、`global.enablePluginServer` |
| **Gateway API 注入** | `gateway-api-injector-configmap.yaml` | 仅 `global.enableGatewayAPI && global.enableGatewayAPIDeploymentController` |

CRD 放在 `helm/core/crds/`，不经过模板：`customresourcedefinitions.gen.yaml`（`WasmPlugin`、`Http2Rpc`、`McpBridge`）、`istio-envoyfilter.yaml`（`EnvoyFilter`）。目录里还有一份 `customresourcedefinitions.gen_lt1.16.yaml`（`apiextensions.k8s.io/v1beta1`，只含 WasmPlugin 与 McpBridge），**被 `helm/core/.helmignore` 排除**，不会进入打包的 chart，只留给需要手工安装的极老集群。按 Helm 的通用规则，`crds/` 只在 `helm install` 时创建、`helm upgrade` 不会更新——升级后 CRD schema 变了而没手工 apply，是新字段"怎么也存不进去"的常见来源。

## 二、控制面：一个 Deployment、两个容器、一副 Service

`controller-deployment.yaml` 只有一个 Pod 模板，里面并排两个容器；它们共享 Pod 网络，因此可以通过 `127.0.0.1:15051` 互访，但**不共享进程与参数**。

| 维度 | `higress` 容器 | `discovery` 容器 |
| :-- | :-- | :-- |
| 镜像 | `{global.hub 或 controller.hub}/higress/{controller.image 或 higress}:{controller.tag 或 Chart.AppVersion}` | `{global.hub 或 pilot.hub}/higress/{pilot.image 或 pilot}:{pilot.tag 或 Chart.AppVersion}` |
| 启动命令 | `serve` | `discovery` |
| 监听端口 | `:8888` HTTP 管理面、`:8889` ACME HTTP-01、`:15051` gRPC xDS | `:8080` 探针与监控、`:15014` 监控、`:15010`、`:15017` |
| 就绪探针 | `controller.probe` 默认 `GET /ready:8888`（initial 1s / period 3s / timeout 5s） | 模板内 `GET /ready:8080` |
| 配置挂载 | 无 `higress-config` 卷 | `config` → `/etc/istio/config`（即 `higress-config`）、`istio-kubeconfig` → `/var/run/secrets/remote`（可选 Secret）、`cacerts`（可选 Secret）、`local-certs`（emptyDir）、`istio-token` |

### 2.1 `higress` 容器的参数接线

模板按 `pkg/cmd/server.go` 的 flag 拼接 `args`，逐个对照 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md) 记录的默认值：

| 参数 | 渲染规则 | 与进程默认值的差异 |
| :-- | :-- | :-- |
| `--gatewaySelectorKey` | 固定 `higress` | 相同 |
| `--gatewaySelectorValue` | `{{ Release.Namespace }}-{{ gateway.name }}`，默认 `higress-system-higress-gateway` | 相同（前提是 release 装进 `higress-system`；换 namespace 后会随之改变） |
| `--gatewayHttpPort` / `--gatewayHttpsPort` | 取 `gateway.httpPort` / `gateway.httpsPort` | 默认 80 / 443 |
| `--enableStatus` | **仅当 `global.enableStatus` 为 false 时**追加 `--enableStatus=false` | 默认 true 不传，依赖进程默认值 |
| `--ingressClass` / `--gatewayClass` | `global.ingressClass` / `global.gatewayClass`，默认 `higress` | 相同 |
| `--watchNamespace` | 仅 `global.watchNamespace` 非空时才传 | 默认空串 = 全命名空间 |
| `--enableAutomaticHttps` | **总是显式传 `={{ controller.automaticHttps.enabled }}`** | 进程默认 `false`，Helm 默认 `true`：**Helm 安装默认就打开自动 HTTPS** |
| `--automaticHttpsEmail` | `controller.automaticHttps.email`，默认空 | — |

容器环境变量里 `POD_NAME` / `POD_NAMESPACE` / `SERVICE_ACCOUNT` 走 fieldRef，`GATEWAY_NAME` 取 `gateway.name`，`DOMAIN_SUFFIX` 取 `global.proxy.clusterDomain`；Gateway API 相关的三个开关 `PILOT_ENABLE_GATEWAY_API`、`PILOT_ENABLE_GATEWAY_API_DEPLOYMENT_CONTROLLER`、`PILOT_ENABLE_ALPHA_GATEWAY_API` 跟随对应的 `global.*`。`global.enableInferenceExtension` 为真时额外注入 `ENABLE_GATEWAY_API_INFERENCE_EXTENSION=true`。最后 `controller.env` 原样追加任意键值，适合补 `MCP_SERVER_WASM_IMAGE_URL`、`AI_ENDPOINT_PICKER_PLUGIN_URL` 这类进程环境变量（默认值见 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)）。

非 `local` / `kind` 环境才渲染 `controller.resources`，因此本地调试时的控制器是"不限资源"的。`controller.service` 的端口清单是 `controller.ports`（默认 8888 / 8889 / 15051）加模板固定的四组：`15010 grpc-xds`、`15012 https-dns`、`443 → 15017 https-webhook`、`15014 http-monitoring`。

### 2.2 `discovery` 容器的环境变量才是真正的"分叉点"

`discovery` 的 env 列表很长，且有几处是硬编码、与 `higress` 容器不一致的：

- **Gateway API**：`PILOT_ENABLE_GATEWAY_API=false`、`PILOT_ENABLE_ALPHA_GATEWAY_API=false`、`PILOT_ENABLE_GATEWAY_API_STATUS=false` 是模板写死的；只有 `PILOT_ENABLE_GATEWAY_API_DEPLOYMENT_CONTROLLER` 跟随 `global.enableGatewayAPIDeploymentController`。这就是"Gateway API 由 `higress serve` 自己监听、不是 pilot 监听"在部署层的证据，与 [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md) 的结论互相印证。
- **回连控制器**：`HIGRESS_CONTROLLER_SVC=127.0.0.1`、`HIGRESS_CONTROLLER_PORT=15051`，`KUBECONFIG=/var/run/secrets/remote/config`，`HIGRESS_SYSTEM_NS={{ Release.Namespace }}`，`REVISION={{ revision | default "default" }}`。主仓看不到这些变量的读取点（都在 pilot fork），只能确认模板意图是让 `discovery` 通过 loopback 访问同 Pod 的 Higress Core，并用 `istio-kubeconfig` Secret 远程接入另一个集群。
- **pilot 裁剪项**：`VALIDATION_WEBHOOK_CONFIG_NAME=""`、`PILOT_ENABLE_K8S_SELECT_WORKLOAD_ENTRIES=false`、`PILOT_ENABLE_HEADLESS_SERVICE_POD_LISTENERS=false`、`PILOT_ENABLE_ALPN_FILTER=false`、`ENABLE_OPTIMIZED_CONFIG_REBUILD=false`、`PRIORITIZED_LEADER_ELECTION=false`、`ISTIO_DUAL_STACK={{ global.enableIPv6 }}`。派生能力全部关掉，与枢纽页"只借 pilot 做 xDS 编排"的定位一致。
- **协议与缓存开关**：`ISTIO_DELTA_XDS={{ global.enableDeltaXDS }}`、`ON_DEMAND_RDS`、`HOST_RDS_MERGE_SUBSET`、`PILOT_ENABLE_LDS_CACHE`、`ENABLE_PUSH_ALL_MCP_CLUSTERS`、`ISTIO_GPRC_MAXRECVMSGSIZE`（模板原样拼写）、`ENBALE_SCOPED_RDS`（模板拼写就是 `ENBALE`）。这类拼写错误在 fork 侧是否被正确消费无法从主仓核实，见 `## Unverified`。
- **入口配置**：`PILOT_FILTER_GATEWAY_CLUSTER_CONFIG` 默认取 `global.onlyPushRouteCluster`，但 `global.enableInferenceExtension` 为真时强制写 `"false"`；`PILOT_ENABLE_PROTOCOL_SNIFFING_FOR_OUTBOUND/INBOUND` 取 `pilot.enableProtocolSniffingFor*`（默认 true）；`PILOT_CERT_PROVIDER=istiod`、`ISTIOD_ADDR=istiod[-revision].{{ Release.Namespace }}.svc:15012`、`CUSTOM_CA_CERT_NAME=higress-ca-root-cert`。
- **身份**：`CLUSTER_ID={{ global.multiCluster.clusterName | default "Kubernetes" }}`。第三方的 `pilot.env` 可以覆盖或追加任意项。
- **重启触发**：`global.enableIstioAPI` 为真时注入 `HIGRESS_ENABLE_ISTIO_API=true`，模板注释说明它只用来在配置变更时触发 Pod 重启，不参与业务逻辑。

`discovery` 默认以 uid 1337 运行、`readOnlyRootFilesystem: true`、drop ALL，所以它的 `emptyDir`（`local-certs`、`istio-data`、`proxy-socket` 等）是写配置与证书的落点。模板会条件生成 `istio-token` projected volume（audience `istio-ca`，43200 秒），依赖 `controller.jwtPolicy` helper：KubeVersion ≥ 1.21 时取 `global.jwtPolicy`（默认 `third-party-jwt`），否则 `first-party-jwt`。`podinfo` 不在这边，在 Gateway Pod。

## 三、`higress-config`：两处合并方向相反，决定了升级行为

`configmap.yaml` 产出 `ConfigMap/higress-config`（命名空间恒为 `Release.Namespace`），主要有三个数据键：`higress`、`mesh`、`meshNetworks`。它同时是 Controller 里 `discovery` 容器的 `/etc/istio/config` 和 Gateway Pod 的 `/etc/istio/config`，也是 [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md) 里 `ConfigmapMgr` 监听的那份对象。

### 3.1 `mesh`：`mergeOverwrite`，显式 `meshConfig` 胜出

模板先用 `define "mesh"` 生成一份默认 mesh：

- `trustDomain: "cluster.local"`（**写死**，不跟随 `global.proxy.clusterDomain`）；
- `accessLogFile`：`global.o11y.enabled` 为真写 `/var/log/proxy/access.log`，否则 `/dev/stdout`；`accessLogFormat` 是长 JSON，含 `%FILTER_STATE(wasm.ai_log:PLAIN)%` 等 Higress 侧扩展字段；
- `enableAutoMtls: false`、`enablePrometheusMerge: false`、`ingressControllerMode: OFF`、`protocolDetectionTimeout: 100ms`；
- `configSources`：固定一项 `xds://127.0.0.1:15051`；当 `global.enableIstioAPI` 或 `global.enableGatewayAPI` 为真时再追加 `k8s://`。官方 `docs/architecture.md` 把它描述为 **Discovery 的配置来源**——这也解释了为什么地址是 `127.0.0.1`：它和 `higress serve` 在同一个 Pod。
- `defaultConfig.discoveryAddress`：未设 `global.remotePilotAddress` 时为 `higress-controller.<ns>.svc:15012`（走 controller Service 的 `https-dns` 端口）；设了之后按 `externalIstiod` 二选一指向 `istiod-remote.<ns>.svc` 或 `istiod.<ns>.svc`；
- `defaultConfig.tracing`：按 `global.proxy.tracer` 分支拼 `lightstep` / `datadog` / `stackdriver` / `openCensusAgent`，都不匹配时是 `{}`；
- `global.disableAlpnH2`、`global.meshID` 只在非默认时写入；`proxyStatsMatcher.inclusionRegexps` 直出。

随后 `$mesh := mergeOverwrite $originalMesh .Values.meshConfig`，最后模板判断：`.Values.meshConfig` 有值就输出合并结果 `$mesh`，否则只输出原始 `mesh`。**方向是 `meshConfig` 覆盖默认生成值**，和下一小节完全相反。Helm 自带的 `meshConfig` 默认值非空（含 `defaultConfig`、`extensions` 等），所以实际安装通常走 `$mesh` 分支。

值得注意的是这里的 `defaultConfig.discoveryAddress` 是给 Envoy/Pilot 侧用的服务地址，而 `configSources` 是给 Discovery 用的配置源地址，二者不是一回事：Gateway Pod 只挂载同一份 ConfigMap，但里面没有容器监听 `127.0.0.1:15051`，它不应把 `configSources` 当作自己的 xDS 连接地址。这一点由 fork 侧的读取行为决定，列在 `## Unverified`。

### 3.2 `higress`：`lookup` + `merge`，已有键永不被覆盖

`data.higress` 的生成过程是本页最值得记住的几行模板：

1. `lookup "v1" "ConfigMap" .Release.Namespace "higress-config"` 读回集群中已存在的对象；存在则把 `data.higress` 当 YAML 解析为 `$existingData`，否则为 `{}`。
2. 构造 `$newData`，只从 values 取四类键：`upstream`、`downstream`、`gzip`（只要 values 里有这个顶层键就写入）与 `tracing`（仅 `tracing.enable` 为真时写入）。
3. 输出 `toYaml (merge $existingData $newData)`。

Helm `merge` 的语义是**目标字典已有键优先**，因此结果是：

| 场景 | 结果 |
| :-- | :-- |
| 控制台往 `higress` 里写了 `mcpServer`、`tracing`、`gzip` 的自定义值，之后 `helm upgrade` | 已有键原样保留，console 配置不会被抹掉 |
| 首次安装，集群里没有 ConfigMap | 等价于直接输出 `$newData`，此时 values 的 `gzip.enable: true`、`upstream.idleTimeout` 等生效 |
| 已安装后把 `gzip.enable` 从 `true` 改成 `false` 再 `helm upgrade` | **不生效**：`existingData.gzip` 已经存在，`merge` 保留旧值（除非删掉整个键或 ConfigMap） |
| 新加一个以前从未出现过的键（例如首次设置 `tracing.enable: true`） | 生效，因为 `$existingData` 里没有 `tracing` |
| `helm template` 或离线渲染 | `lookup` 返回空，只能看到"全新安装"版本，会高估 values 的覆盖能力 |

模板作者这样写是为了让 Helm 升级不破坏控制台热写入的全局配置；代价是 **Helm values 对已存在键只有首次安装语义**。排障时先 `kubectl get cm higress-config -o yaml` 看现有内容，再判断该改 values 还是改 ConfigMap。

`meshNetworks` 取 `global.meshNetworks`，为空时输出 `networks: {}`。`skywalking.enabled`（helper 判定条件：存在 `tracing` 且 `tracing.enable` 为真、且 `tracing.skywalking.service` 非空）时再生成第二个 ConfigMap `higress-custom-bootstrap`，内容是一份只带 `envoy.metrics_service` stats sink 的 `custom_bootstrap.json`，cluster 名拼成 `outbound|<port>||<service>`。这部分与 [Observability](/docs/CS/Framework/Higress/Observability.md) 的 SkyWalking 小节对应。

## 四、Gateway 工作负载：`_pod.tpl` 里的暗门

`deployment.yaml` 与 `daemonset.yaml` 二选一（看 `gateway.kind`，默认 `Deployment`），主体都委托给 `_pod.tpl`。两者的差别只有：

- `Deployment` 支持 `gateway.autoscaling`：`enabled` 为真且 `kind` 不是 `Deployment` 时模板直接 `fail`；HPA 版本由 `global.autoscalingv2API` 和集群版本（≥ 1.23 用 `autoscaling/v2`，否则 `v2beta2`）决定，旧开关下用 `autoscaling/v2beta1`。
- 非 autoscaling 时，`local` / `kind` 强制 `replicas: 1`，否则取 `gateway.replicas`；滚动策略 `maxSurge` 取 `gateway.rollingMaxSurge`（默认 100%），`maxUnavailable` 在 `local/kind` 下强制 100%，其它情况取 `gateway.rollingMaxUnavailable`（默认 25%）。
- `DaemonSet` 模板不含副本数与滚动策略。

### 4.1 安装时探测 Node 内核，决定容器以什么身份运行

`deployment.yaml` 与 `daemonset.yaml` 都会在 `gateway.unprivilegedPortSupported` 为 `nil` 时执行同一段探测：`lookup` 取集群全部 Node 的 `status.nodeInfo.kernelVersion`，正则截出前三段做 `semverCompare "<4.11.0"`，**任意一个节点低于 4.11.0 就将 `unprivilegedPortSupported` 置为 false** 并写回 `.Values.gateway`。之后 `_pod.tpl` 按三档生成 `securityContext`：

| 条件 | Pod `securityContext` | 容器 `securityContext` |
| :-- | :-- | :-- |
| 用户显式设置了 `gateway.securityContext` / `gateway.containerSecurityContext` | 原样使用 | 原样使用 |
| `unprivilegedPortSupported` 为真、非 `hostNetwork`、KubeVersion ≥ 1.22 | `sysctls: net.ipv4.ip_unprivileged_port_start=0` | 非 root（1337/1337）、drop ALL、`allowPrivilegeEscalation: false`、`readOnlyRootFilesystem: true`（`global.liteMetrics` 为真时**不设只读**） |
| 否则（旧内核或显式关闭） | 不注 sysctl | root（uid 0 / gid 1337）加 `NET_BIND_SERVICE` |

这条链解释了为什么"同一份 values 在不同集群出来的 Pod 权限不同"，也解释了为什么 `helm template` 的 YAML 里看不到真实分支：离线渲染 `lookup` 返回空，`range` 零次，`unprivilegedPortSupported` 保持 true。`local` / `kind` 时模板还会在容器上补 `hostPort`（`gateway.httpPort` / `gateway.httpsPort`），并且省略 `gateway.resources`，改由 `global.defaultResources` 之类兜底（资源块只在非 `local/kind` 渲染）。

### 4.2 容器参数、端口与探针

Gateway 容器的 args 固定为 `proxy router --domain $(POD_NAMESPACE).svc.cluster.local ...`，其中 `--log_output_level`、`--proxyLogLevel`、`--proxyComponentLogLevel` 来自 values，`--serviceCluster=higress-gateway`。环境变量里几个关键项：

- `INSTANCE_NAME=higress-gateway`、`POD_NAME`、`POD_NAMESPACE`、`INSTANCE_IP`、`HOST_IP`、`NODE_NAME`、`SERVICE_ACCOUNT`；
- `PROXY_XDS_VIA_AGENT=true`、`ENABLE_INGRESS_GATEWAY_SDS=false`、`ISTIO_META_HTTP10=1`、`JWT_POLICY`（同上 helper）；
- `ISTIO_META_CLUSTER_ID={{ .Values.clusterName | default "Kubernetes" }}`——**顶层 `clusterName`**；
- `global.liteMetrics` 为真时追加 `LITE_METRICS=on`；`global.enableDeltaXDS` 透传；SkyWalking 开启时 `ISTIO_BOOTSTRAP_OVERRIDE=/etc/istio/custom-bootstrap/custom_bootstrap.json`；`gateway.networkGateway` 非空时设 `ISTIO_META_REQUESTED_NETWORK_VIEW`；`gateway.env` 原样追加；
- Pod 注解默认带 `prometheus.io/scrape: "true"`、`prometheus.io/port: "15020"`、`prometheus.io/path: "/stats/prometheus"` 与 `sidecar.istio.io/inject: "false"`。

容器端口只声明 `15020`（istio-prom）与 `15090`（http-envoy-prom），`local/kind` 时另加 `gateway.httpPort` / `gateway.httpsPort` 作为 `containerPort` 与 `hostPort`。**就绪探针打的是 `15021 /healthz/ready`**，这个端口不在 `containerPort` 列表里——K8s 探针按数值端口访问、不要求声明，所以能工作，但只读容器端口清单时容易误判为"探针打错端口"。探针阈值来自 `gateway.readinessFailureThreshold`（30）、`readinessSuccessThreshold`（1）、`readinessInitialDelaySeconds`（1）、`readinessPeriodSeconds`（2）、`readinessTimeoutSeconds`（3）。

### 4.3 卷与旁路容器

`_pod.tpl` 的 volumes 清单基本固定：`workload-socket`、`credential-socket`、`workload-certs` 三个 UDS 用 emptyDir；`config` 指向 `higress-config`；`higress-ca-root-cert` ConfigMap 挂到 `/var/run/secrets/istio`；`podinfo` 是 downwardAPI，写入 labels、annotations、cpu request/limit；`istio-data`、`proxy-socket` 是 emptyDir。在此之上按开关追加：

- `global.o11y.enabled`：共享 emptyDir `log` 挂 `/var/log/proxy`，并给 Gateway Pod 加一个 `promtail` sidecar（`-config.file=/etc/promtail/promtail.yaml`，配置来自 ConfigMap `higress-promtail`）；同时 `mesh.accessLogFile` 也切到 `/var/log/proxy/access.log`，前后闭合。
- `global.volumeWasmPlugins`：hostPath `/opt/plugins`（`type: Directory`）挂到 `/opt/plugins`。它**要求宿主机上目录预先存在**，否则 Pod 启动时挂载失败；这是本地放 Wasm 插件的路径，与 [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md) 的 plugin-server 分发是两条路线。
- SkyWalking：挂 `higress-custom-bootstrap` 到 `/etc/istio/custom-bootstrap`。
- `mountMtlsCerts` 等 Istio 兼容开关只在 `_pod.tpl` 条件段出现，主要给网格混合部署用，默认关闭。

Gateway Service（`service.yaml`）在 `gateway.service.type` 为 `"None"` 时整体不创建。默认类型 `LoadBalancer`、端口 `80 → 80` 与 `443 → 443`；一旦 `gateway.networkGateway` 非空，端口列表被**整体替换**为 `15021 status-port`、`15443 tls`、`15012 tls-istiod`、`15017 tls-webhook`，不再暴露业务端口——这是网格内的 East-West Gateway 形态。Service 的 selector 与 Deployment 的 selector 共用一个 helper `gateway.selectorLabels`：默认 `app: <gateway.name>`、`higress: <Release.Namespace>-<gateway.name>`，但 `gateway.labels.app` / `gateway.labels.higress` 可以覆盖。**安装后再改这两个键会让 Deployment 的 `spec.selector` 不可变字段变更而升级失败，或让 Service 选不中 Pod**；改网关名字只能删重建，不能靠 values 原地滚动。

## 五、其余渲染对象：门控与默认值

### 5.1 总是渲染的 `fallback` EnvoyFilter

`fallback-envoyfilter.yaml` 无条件生成 `EnvoyFilter`，名字 `<gateway.name>-global-custom-response`，放在 `Release.Namespace`，`workloadSelector` 使用 Gateway 的 selector labels。它只做一件事：在 `GATEWAY` 上下文的 HTTP connection manager 过滤器链**首位** `INSERT_FIRST` 插入 `envoy.filters.http.custom_response`，用于没有显式配置错误兜底时也能产出统一自定义响应。它不属于 [EnvoyFilter](/docs/CS/Framework/Higress/EnvoyFilter.md) 统计的 ConfigMap 族与注解族，而是 Helm 预置的第三类来源——排查某个 listener 的过滤器链时，这是排在所有 controller 生成 EF 之前的一层，不要漏看。

### 5.2 IngressClass

`ingressclass.yaml` 只在 `global.ingressClass` 非空且 `global.createIngressClass` 为真（默认 `higress` / `true`）时创建 `IngressClass/<ingressClass>`，`spec.controller: higress.io/higress-controller`。若集群已有同名 IngressClass 或已有默认 class，应设 `createIngressClass=false`；控制器进程侧的 class 过滤逻辑在 [Controller](/docs/CS/Framework/Higress/Controller.md)。

### 5.3 Gateway API 注入器 ConfigMap

`gateway-api-injector-configmap.yaml` 只在 `global.enableGatewayAPI && global.enableGatewayAPIDeploymentController` 都为真时输出 `ConfigMap/istio-sidecar-injector`（命名空间 `Release.Namespace`）。`data.values` 是一段 JSON：`gatewayImage` 按 `{hub}/higress/{gateway.image 或 gateway}:{gateway.tag 或 Chart.AppVersion}` 拼、`imagePullPolicy` 为 `gateway.imagePullPolicy | default "IfNotPresent"`、`discoveryAddress` 为 `higress-controller.<ns>.svc:15012`、`clusterDomain` 取 `global.proxy.clusterDomain`、`clusterID` 取 `global.multiCluster.clusterName | default "Kubernetes"`。`data.config` 声明 `policy: disabled`、`defaultTemplates: []`，只保留一个自定义模板 `higress-kube-gateway`，正文来自 `helm/core/files/higress-kube-gateway.yaml`。也就是说：**只有显式要求"每个 Gateway 一个 Deployment"时，注入器物料才会被渲染**，默认的共享网关模式不创建它。

### 5.4 其余可选对象速查

| 对象 | 模板 | 门控 / 默认 |
| :-- | :-- | :-- |
| plugin-server Deployment | `plugin-server-deployment.yaml` | `global.enablePluginServer` 默认 `false`；2 副本、8080、image tag 回落到 `Chart.Version` |
| PodMonitor / VMPodScrape | `podmonitor.yaml` | `gateway.metrics.enabled` 默认 `false`；CRD 组只支持 `monitoring.coreos.com` 与 `operator.victoriametrics.com`，否则模板 `fail` |
| Controller ServiceAccount / RBAC | `serviceaccount.yaml`、`controller-clusterrole.yaml` 等 | `controller.rbac.create`、`controller.serviceAccount.create` 默认 true；ClusterRole 名带 `-<Release.Namespace>` 后缀，多 release 可共存 |
| Gateway ServiceAccount / RBAC | `gateway.rbac.enabled` 默认 true | 用于访问网关证书 |
| HPA | `hpa.yaml` | `gateway.autoscaling.enabled` 默认 `false`；非 Deployment 直接 `fail` |

## 六、两处集群身份错位与排障表

### 6.1 两个 `clusterName`

| 位置 | 取值来源 | 默认 | 影响范围 |
| :-- | :-- | :-- | :-- |
| Gateway Pod 的 `ISTIO_META_CLUSTER_ID` | 顶层 `clusterName` | `""` → `Kubernetes` | 数据面上报的集群名 / 多集群元数据 |
| `discovery` 的 `CLUSTER_ID` | `global.multiCluster.clusterName` | `""` → `Kubernetes` | pilot 侧集群标识 |
| 注入器 ConfigMap 的 `clusterID` | `global.multiCluster.clusterName` | `""` → `Kubernetes` | 被注入生成的独立 Gateway Deployment |
| `higress`（`serve`）容器 | 不注入任何集群名环境变量 | flag `--clusterID` 默认 `Kubernetes` | 主仓 `pkg/cmd/server.go` 还会把它归一化成空串，见 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md) |

结论：**只改 `global.multiCluster.clusterName` 不会改变 Gateway Pod 看到的集群名**，只改顶层 `clusterName` 也不会改变 discovery 与注入器。要做多集群标识，两处必须同时设；要不改就都留空。多集群在主仓里的注册表本身只是脚手架，见 [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md) 的 `NewServer` 部分；全仓消费点核对见 [Resource Scope](/docs/CS/Framework/Higress/Resource_Scope.md)。

### 6.2 现象 → 先查哪里

| 现象 | 第一现场 | 原因 |
| :-- | :-- | :-- |
| 控制台改的 `gzip` / `tracing` / `mcpServer` 升级后还在 | `cm higress-config -o yaml` | `lookup` 后 `merge` 保留 existing；属预期，不是 bug |
| 改 values 的 `gzip.enable` 升级后不生效 | 同上 | 同名键已存在，`merge` 不覆盖；删掉该键或改 ConfigMap |
| `helm template` 渲染的 `higress` 与集群里不一样 | 渲染命令 | `lookup` 在离线渲染为空；要看真实差异用 `helm upgrade --dry-run` 或 `helm get manifest` |
| 同一 values 在旧集群上 Pod 变成 root | Node `kernelVersion` | 任一节点 < 4.11.0 即整体降级；显式 `gateway.securityContext` 可接管 |
| 配了 `clusterName` 但多集群 ID 不一致 | 两处 values | 顶层 `clusterName` 与 `global.multiCluster.clusterName` 互不同步 |
| Gateway 就绪探针报 15021 未监听 | Pod 事件与日志 | 探针端口不在 `containerPorts` 列表是正常渲染；真失败看容器是否绑定失败、配置是否被覆盖 |
| 挂载 `/opt/plugins` 的 Pod 卡在 ContainerCreating | `kubectl describe pod` | hostPath `type: Directory` 要求目录在宿主机上存在 |
| 升级 Gateway 报 selector 不可变 | Deployment 事件 | 改过 `gateway.labels.app` / `gateway.labels.higress` 或 `gateway.name` |
| Helm 升完 CRD 新字段写不进 | CRD 对象 | `crds/` 不随 upgrade 更新，需要手工 `kubectl apply` CRD |
| 开了 Gateway API 但没有看到注入器 ConfigMap | 渲染结果 | 只有 `enableGatewayAPI` 与 `enableGatewayAPIDeploymentController` 同时为真才渲染；默认后者 false |
| 安装后没有 IngressClass | 渲染结果 | `global.createIngressClass=false` 或 `ingressClass` 为空 |

## Unverified

- `higress` 与 `discovery` 容器里被 fork 消费的若干环境变量（`HIGRESS_CONTROLLER_SVC`、`HIGRESS_CONTROLLER_PORT`、`HIGRESS_SYSTEM_NS`、`PILOT_FILTER_GATEWAY_CLUSTER_CONFIG`、`ENBALE_SCOPED_RDS`、`ENABLE_OPTIMIZED_CONFIG_REBUILD`、`HIGRESS_ENABLE_ISTIO_API`、`ENABLE_GATEWAY_API_INFERENCE_EXTENSION`）在主仓无实现点；具体读取行为和拼写是否被宽容，需在 pilot fork 核实。
- 主仓没有消费 `mesh.configSources` 的代码。`configSources` 是给 `discovery` 还是给 Gateway 容器读取、Gateway Pod 里没有 `127.0.0.1:15051` 监听时是否忽略该项，均依赖 fork 实现；官方 `docs/architecture.md` 只从架构角度说明它是 Discovery 的配置来源。
- `discovery` 的 `CLUSTER_ID` 与 `higress serve` 的 `--clusterID` 在主仓是否于某处对齐、`server.go` 把默认 `Kubernetes` 归一为空串后 pilot 是否仍以 `Kubernetes` 补齐，未在 fork 核实。
- `ConfigMap/istio-sidecar-injector` 是否被 fork 中实际运行的 webhook 读取、`files/higress-kube-gateway.yaml` 渲染出的独立 Gateway Deployment 是否与主 chart 工作负载语义完全等价，均未核实。
- 本页模板结论来自静态阅读 `helm/core` 与 `helm/higress`；本机未安装 Helm，没有实际执行 `helm template` / `helm upgrade` 验证输出，`lookup`、`merge`、`mergeOverwrite` 的行为依据 Helm/Sprig 官方语义推断（与模板注释一致）。
- `higress-console` 子 chart 的内容、values 默认值及其是否会写入 `higress-config.data.higress` 的键，无法从主仓核实；本页只依据模板里的 `lookup` + `merge` 推断这些键在升级时会保留。
- `helm/core/files/higress-kube-gateway.yaml`、`helm/core/templates/promtail` 与 PodMonitor 模板的完整字段未逐行展开；本页只核对它们的触发条件与作用。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Bootstrap](/docs/CS/Framework/Higress/Bootstrap.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)
- [Higress Config](/docs/CS/Framework/Higress/Higress_Config.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)
- [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)

## References

- <higress-2.2.5>：`helm/higress/Chart.yaml`、`Chart.lock`、`README.zh.md`
- <higress-2.2.5>：`helm/core/Chart.yaml`、`values.yaml`、`.helmignore`
- <higress-2.2.5>：`helm/core/templates/controller-deployment.yaml`、`controller-service.yaml`、`_helpers.tpl`
- <higress-2.2.5>：`helm/core/templates/configmap.yaml`、`deployment.yaml`、`daemonset.yaml`、`_pod.tpl`、`service.yaml`、`hpa.yaml`
- <higress-2.2.5>：`helm/core/templates/fallback-envoyfilter.yaml`、`ingressclass.yaml`、`gateway-api-injector-configmap.yaml`、`plugin-server-deployment.yaml`
- <higress-2.2.5>：`helm/core/crds/customresourcedefinitions.gen.yaml`、`customresourcedefinitions.gen_lt1.16.yaml`、`istio-envoyfilter.yaml`
- <higress-2.2.5>：`docs/architecture.md`（Discovery 的 `configSources` 与 MCP over xDS 说明）