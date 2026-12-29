## Introduction

Higress 的观测配置分散在三个地方——Helm values、ConfigMap `higress-config`、以及数据面端口本身——这是它经常被写错的根本原因。这一版把三项都对齐到 v2.2.5 的源码：`helm/core/values.yaml`、`helm/core/templates/{configmap,_pod,podmonitor,promtail,controller-deployment}.yaml` 与 `higress-config` 的渲染模板。

通用三支柱在这一页；AI 流量的 token 计量与成本核算跟着 `ai-statistics` 写在 [Plugin](/docs/CS/Framework/Higress/Plugin.md) 的 AI Observability 小节（[AI Observability](/docs/CS/Framework/Higress/Plugin.md?id=ai-observability-ai-statistics)），因为那组指标与限流、配额是共生关系，拆开就看不出"缓存命中绕过配额"这类后果。

<div style="text-align: center;">

![三支柱与 Higress 观测入口](./img/higress-observability.svg)

</div>

<p style="text-align: center;">图 1. 三支柱与 Higress 观测入口：读法。</p>

## Metrics

### Gateway 端口全家桶

`helm/core/templates/_pod.tpl` 给网关容器声明了两个固定的 metrics 相关端口，加上探针与 Envoy Admin，一共五个常被混用的端口：

| 端口 | 来源 / 名称 | 用途 |
| --- | --- | --- |
| 15020 | `containerPort: 15020`，`name: istio-prom`；`gateway.statusPort: 15020` | **默认抓取目标**：Pod 注解与 PodMonitor 都指向它 |
| 15090 | `containerPort: 15090`，`name: http-envoy-prom` | Envoy 自带 stats 端口，容器里确实声明了；但默认 Pod 注解与 PodMonitor 都**不**指向它 |
| 15021 | `readinessProbe.httpGet.path: /healthz/ready, port: 15021` | 就绪探针 |
| 15000 | `hgctl` 常量 `defaultProxyAdminPort = 15000` | Envoy Admin（`hgctl gateway-config` / `dashboard envoy`） |
| 15051 | `higress-config.mesh.configSources[0].address: xds://127.0.0.1:15051` | 网关注入侧本地 xDS |

因此旧口径"指标端口只有 15020、15090 三处证据零命中"需要拆开说：**15090 在 Helm 模板里作为 `http-envoy-prom` 真实存在**（`_pod.tpl` 的 ports 列表），只是 Higress 默认的抓取配置（注解与 PodMonitor）统一用 15020 / `istio-prom`；说"15090 是 Higress 默认指标端口"仍不成立。旧口径"`LITE_METRICS` 无对应字段"也需要修正：`helm/core/values.yaml` 有 `global.liteMetrics: false`，`_pod.tpl` 为真时注入环境变量 `LITE_METRICS=on`；消费该变量的代码在 istio fork 的数据面注入逻辑里，本仓没有 fork 源码，**它最终精简掉哪些指标未核实**，只能确认这个开关与对应 env 确实存在（见 Unverified）。

### 默认注解与 PodMonitor

Helm 默认给 Gateway Pod 打的注解（`higress-core.gateway.podAnnotations`）：

| 注解 | 默认值 |
| --- | --- |
| `prometheus.io/scrape` | `true` |
| `prometheus.io/port` | **15020** |
| `prometheus.io/path` | `/stats/prometheus` |

如果集群里装的是 Prometheus Operator 或 VictoriaMetrics Operator，用 `gateway.metrics.enabled: true` 走 CRD 抓取：`gateway.podMonitor.gvk` 按 `gateway.metrics.provider` 在 `monitoring.coreos.com/v1` 的 `PodMonitor` 与 `operator.victoriametrics.com/v1beta1` 的 `VMPodScrape` 之间二选一，模板名是 `<gateway 名>-metrics`，`jobLabel: app.kubernetes.io/name`，endpoint 固定：

```yaml
podMetricsEndpoints:
  - port: istio-prom
    path: /stats/prometheus
```

配套值：`podMonitorSelector` 默认 `release: kube-prome`（kube-prometheus-stack 默认标签），`interval` / `scrapeTimeout` / `honorLabels` 默认空 / false；两套 relabel 字段分开——`metricRelabelings` / `relabelings` 给 PodMonitor，`metricRelabelConfigs` / `relabelConfigs` 给 VMPodScrape；`rawSpec` 可把额外的 endpoint 字段原样塞进 `podMetricsEndpoints`。

与"指标瘦身"最相关的两个 Helm 值其实是下面两个，它们都不是精简开关：

- `global.proxy.proxyStatsMatcher.inclusionRegexps` 默认 `[".*"]`，即把全部 Envoy 统计暴露出去（`configmap.yaml` 把它渲染进 `mesh.defaultConfig.proxyStatsMatcher`）。
- `meshConfig.enablePrometheusMerge`：模板 `define "mesh"` 里先写死 `enablePrometheusMerge: false`，但 `configmap.yaml` 末尾用 `{{- $mesh := mergeOverwrite $originalMesh .Values.meshConfig }}` 合并，而 `values.yaml` 的 `meshConfig.enablePrometheusMerge: true` 会覆盖模板值——**实际生效值是 true**。它的语义是多代理指标合并，不是裁剪。

### 内置 o11y 套件到底装了什么

`global.o11y.enabled` 默认 `false`。它在 **higress-core** 模板里只做两件事，并不直接部署 Prometheus / Grafana / Loki：

1. `configmap.yaml` 把 `mesh.accessLogFile` 从 `/dev/stdout` 切成 `/var/log/proxy/access.log`；
2. 增加一个 Promtail sidecar 与名为 `higress-promtail` 的 ConfigMap（`_pod.tpl` 里容器名 `promtail`，镜像 `{{ global.hub }}/higress/promtail:{{ tag }}`，tag 默认 `2.9.4`，监听端口 `3101`，挂载共享 `log` emptyDir 到 `/var/log/proxy`）。Promtail 配置把日志推给 `http://higress-console-loki.<namespace>:3100/loki/api/v1/push`。

Grafana / Prometheus / Loki 本体来自 `helm/higress` 这个 umbrella chart 的另一个依赖 `higress-console`（`Chart.yaml`：`higress-core` 本地依赖 + `higress-console` 远端依赖），而不是 higress-core。控制台侧规格在 `higress-console.o11y.grafana.*` 与 `higress-console.o11y.prometheus.*`（replicas 默认 1、storage 默认 1Gi、Prometheus limits 500m / 2Gi）。

有一个源码级错配值得排障时先看：`promtail.yaml` 对每行做 `json` 解析后，最后有一段 `timestamp: {source: timestamp, format: RFC3339Nano}`，**但 `accessLogFormat` 的字段表里并没有 `timestamp` 键**——默认格式下该 pipeline stage 拿不到时间戳字段；如果改造 access log 格式或接入 Loki 时发现时间戳异常，先看这里。

接外部套件时：数据面与控制面都暴露 `/metrics` / `/stats/prometheus`（拉取目标仍以 15020 为准）；未安装内置套件时，Console"监控面板"页展示外置监控面板 URL 配置页，按页面方法更新 Prometheus / Grafana 配置后把 Grafana 看板 URL 填回保存即可自动刷新（改 URL 点左上角"重新配置"）。

## Access Log

访问日志格式来自 `helm/core/templates/configmap.yaml` 模板，渲染进 ConfigMap `higress-config` 的 `mesh` 段 `accessLogFormat`：

```bash
kubectl edit cm -n higress-system higress-config          # 改格式
kubectl logs -n higress-system -l app=higress-gateway --since=5m   # 查看
```

模板原文是一个**单行 JSON 字符串**，`accessLogEncoding: TEXT`，字段共 **26 个**（旧口径 23 个漏了近三项）：

| 字段 | Envoy 变量 | 备注 |
| --- | --- | --- |
| `ai_log` | `%FILTER_STATE(wasm.ai_log:PLAIN)%` | Wasm 插件写入的 AI 日志（如 `ai-statistics`） |
| `authority` | `%REQ(X-ENVOY-ORIGINAL-HOST?:AUTHORITY)%` | 优先取原始 Host；旧口径写成 `:AUTHORITY` 不准确 |
| `bytes_received` / `bytes_sent` | `%BYTES_RECEIVED%` / `%BYTES_SENT%` | |
| `downstream_local_address` / `downstream_remote_address` | 对应变量 | 网关 Pod 地址 / 客户端地址 |
| `duration` | `%DURATION%` | |
| `istio_policy_status` | `%DYNAMIC_METADATA(istio.mixer:status)%` | 鉴权/策略结果元数据 |
| `method` / `path` / `protocol` | `%REQ(:METHOD)%` / `%REQ(X-ENVOY-ORIGINAL-PATH?:PATH)%` / `%PROTOCOL%` | |
| `request_id` | `%REQ(X-REQUEST-ID)%` | 网关生成并注入 `x-request-id`，无追踪时的关联键 |
| `requested_server_name` | `%REQUESTED_SERVER_NAME%` | SSL 连接使用的 SNI |
| `response_code` / `response_flags` / `response_code_details` | 对应变量 | `response_code_details` 是新增的细节串 |
| `route_name` / `start_time` | `%ROUTE_NAME%` / `%START_TIME%` | |
| `trace_id` | `%REQ(X-B3-TRACEID)%` | **B3 单头**；W3C `traceparent` 不会命中 |
| `upstream_cluster` / `upstream_host` / `upstream_local_address` | 对应变量 | |
| `upstream_service_time` | `%RESP(X-ENVOY-UPSTREAM-SERVICE-TIME)%` | |
| `upstream_transport_failure_reason` | 对应变量 | |
| `user_agent` / `x_forwarded_for` | 对应变量 | |

两点注意：① 模板里 `accessLogEncoding` 是 `TEXT` 而 `accessLogFormat` 是一段 JSON 文本，最终日志行看起来是 JSON 但并不是 Envoy 的 JSON 编码模式；如果要改成 `json` 编码，字段语法要跟着换成结构化写法，不能只改 encoding。② 默认写入 `/dev/stdout`；只有 `global.o11y.enabled=true` 才切到 `/var/log/proxy/access.log` 并配 Promtail。

## Tracing

### ConfigMap 的运行时入口：`higress.tracing`

追踪配置在 ConfigMap `higress-config` 的 `data.higress` 里的 `tracing` 段（注意不是 `mesh` 段）：

```yaml
tracing:
  enable: false        # 默认关闭
  sampling: 100        # 0.0 - 100.0，默认 100.0
  timeout: 500         # 链路跟踪中间件 gRPC 连接超时，毫秒
  skywalking: { service: <FQDN>, port: <p>, access_token: <t> }
  # 或 zipkin: { service, port }
  # 或 opentelemetry: { service, port }
```

后端支持 **Skywalking、Zipkin、OpenTelemetry** 三种，官方注意事项原文是"**不能同时设置，只有一个配置能生效**"。服务名的写法与服务列表 FQDN 一致（如 `my-server.dns`），也就是**追踪后端自己也要先注册成服务来源**（原因见 [Wasm Development](/docs/CS/Framework/Higress/Plugin.md) 的 cluster 寻址）。

### Helm 怎么把它写进去

`values.yaml` 顶层有 `tracing` 块（`enable: false`、`sampling: 100`、`timeout: 500`，`skywalking` / `zipkin` 注释示例）。`configmap.yaml` 里：

```yaml
{{- if and (hasKey .Values "tracing") .Values.tracing.enable }}
{{- $_ := set $newData "tracing" .Values.tracing }}
{{- end }}
{{- toYaml (merge $existingData $newData) | nindent 4 }}
```

即 **只有 `tracing.enable` 为 true 时 Helm 才会把 `tracing` 块写进 `data.higress`**；并且用了 `merge $existingData $newData`——Helm `merge` 的语义是"目标（existing）已有的键不被覆盖"，所以集群里已存在的同名键会压住新值。改追踪配置时用 `kubectl edit cm` 或先清掉旧键，否则可能改 Helm values 不生效。

### 采样与 Skywalking 的两个额外入口

- 控制面：`values.yaml` 的 `pilot.traceSampling: 1.0` → `controller-deployment.yaml` 渲染成 `discovery` 容器的 `PILOT_TRACE_SAMPLING=1.0`（1.0 即 100%）。运行时以 `higress.tracing.sampling` 为准，`pilot.traceSampling` 只影响 `discovery` 进程自己的采样。
- Skywalking：模板 helper `skywalking.enabled` 的判定是 `tracing.enable` 为真且 `tracing.skywalking.service` 非空。命中时 `configmap.yaml` 额外生成 `higress-custom-bootstrap` ConfigMap（`custom_bootstrap.json` 里 `stats_sinks` 配 `envoy.metrics_service`，`envoy_grpc.cluster_name` 用 `outbound|<port>||<service>` 拼出），并在网关容器加 `ISTIO_BOOTSTRAP_OVERRIDE=/etc/istio/custom-bootstrap/custom_bootstrap.json`。`_pod.tpl` 的两段配套同时存在：`volumeMounts` 里 `mountPath: /etc/istio/custom-bootstrap`、`name: custom-bootstrap-volume`（未声明 readOnly）；`volumes` 里 `custom-bootstrap-volume` 挂 `configMap.name: higress-custom-bootstrap`、`defaultMode: 420`。

追踪的通用原理与 Envoy 侧配置在 [Observability](/docs/CS/Framework/Istio/Observability.md)（Istio 子树），本页只记 Higress 的入口与默认值。

## Observability-Adjacent Knobs

`higress-config` 里还有两个直接影响"你能看到什么"的开关：`addXRealIpHeader`（默认 false，追加 `x-real-ip`）与 `disableXEnvoyHeaders`（默认 false，关闭 `x-envoy-*` 附加头）。它们在 `pkg/ingress/kube/configmap/global.go` 里落到同一个 `global-option` EnvoyFilter，但 patch 位置不同：

| 开关 | EnvoyFilter patch | 效果 |
| --- | --- | --- |
| `addXRealIpHeader: true` | `ROUTE_CONFIGURATION` 上 `MERGE`，按 `HTTP_ROUTE` 匹配，`typed_per_filter_config` 不改，只加 `request_headers_to_add` | 追加 `x-real-ip: %REQ(X-ENVOY-EXTERNAL-ADDRESS)%`，`append: false`（已有同名头则替换） |
| `disableXEnvoyHeaders: true` | `HTTP_FILTER` 上 `REPLACE`，匹配 `envoy.filters.network.http_connection_manager` 下名为 `envoy.filters.http.router` 的 `SubFilter` | 用一份 `Router` typed_config 替换原 router 配置，其中 `suppress_envoy_headers: true`，关掉 `x-envoy-*` 响应/调试头 |

排查链路时这两个默认值意味着：**上游转发过来的 `x-forwarded-for` 之外的真实源信息，默认不会被补上**；同时默认 `disableXEnvoyHeaders=false`，所以 `x-envoy-upstream-service-time` 等头仍然存在。

命令行侧有个便利入口：`hgctl dashboard` 可以直接打开 Higress Console、Higress Controller Debug 界面、Envoy 管理界面、Grafana 与 Prometheus 管理界面（子命令 `prometheus` / `grafana` / `envoy` / `console` / `controller`，`--browser` 默认 true，Envoy Admin 默认端口 15000；细节见 [hgctl](/docs/CS/Framework/Higress/hgctl.md)）。它与"配置到底生效到哪一层"的四段排障链一起在 [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)。

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`<higress-2.2.5>/helm/core/values.yaml`、`helm/core/templates/{configmap.yaml,_pod.tpl,_helpers.tpl,podmonitor.yaml,promtail.yaml,controller-deployment.yaml}`、`helm/higress/Chart.yaml`、`hgctl/pkg/dashboard.go`。
- 端口、注解、字段数、模板条件均对照 Helm 模板原文；与旧文档口径冲突处在文中标明"旧口径"与源码结论。

### Disproved Claims

- ❌ "指标端口只可能是 15020，15090 不存在"——`_pod.tpl` 明确声明 `containerPort: 15090`、`name: http-envoy-prom`，只是默认 Pod 注解与 PodMonitor 的抓取目标都是 15020 / `istio-prom`。
- ❌ "默认访问日志是 23 个字段"——模板 JSON 共 26 个键，多了 `ai_log`、`istio_policy_status`、`response_code_details`；`authority` 用的是 `REQ(X-ENVOY-ORIGINAL-HOST?:AUTHORITY)`。
- ❌ "`LITE_METRICS` 这个开关不存在"——`helm/core/values.yaml` 有 `global.liteMetrics: false`，`_pod.tpl` 为真时注入 `LITE_METRICS=on`；消费逻辑在 istio fork（本仓无 fork 源码），精简了哪些指标未核实。
- ❌ "`enablePrometheusMerge` 在 mesh 模板里写 false 所以默认关闭"——`configmap.yaml` 末尾 `mergeOverwrite $originalMesh .Values.meshConfig` 会用 `values.yaml` 的 `meshConfig.enablePrometheusMerge: true` 覆盖，生效值为 true。
- ❌ "`global.o11y.enabled=true` 会在 higress-core 里装 Prometheus、Grafana、Loki"——core 只切访问日志路径并加 Promtail sidecar；三者来自 `higress-console` 依赖 chart。
- ❌ "Helm 改 `tracing` values 一定生效"——仅 `tracing.enable` 为真才写 `data.higress`，且用 `merge $existingData $newData`，已有的键优先保留。
- ❌ "`mesh.accessLogEncoding` 是 JSON 所以日志一定是 Envoy JSON 编码"——编码是 `TEXT`，只是格式字符串本身长成 JSON。
- ❌ "SkyWalking 场景只注入 env、没有真正的 bootstrap 挂载"——`_pod.tpl` 同时声明了 `/etc/istio/custom-bootstrap` 的 `custom-bootstrap-volume` mount 与同名 ConfigMap volume（`defaultMode: 420`）。
- ❌ "`addXRealIpHeader` / `disableXEnvoyHeaders` 只是文档开关、主仓不生成 EnvoyFilter"——两者都在 `global.go` 生成 `global-option` EnvoyFilter 的明确 patch。

## Unverified

- `LITE_METRICS=on` 在 istio fork / Envoy 侧的消费逻辑未核实（`istio/` 子模块在本机为空目录，主仓 `pkg/`、`hgctl/` 无引用），不能断言它具体过滤哪些统计项。
- `mesh.accessLogFormat` 为 JSON 文本但 `accessLogEncoding: TEXT` 时 Envoy 是否完全按 JSON 行输出未在本机实测；只对照了模板原文。
- Promtail 的 `timestamp` stage 与缺失 `timestamp` 字段的实际行为（是否丢弃日志或使用默认时间）未实测，只对照了两个模板的字段表。
- `higress-console` chart 中 Prometheus / Grafana / Loki 的具体版本、看板清单与 `higress-console.o11y.*` 默认资源值来自文档口径，本次未拉取远端 chart 核对。
- `global-option` EnvoyFilter 与 `mcpServer` EnvoyFilter 的全局合并顺序由 istio fork 决定，本页只核实各 patch 的锚点。

## Links

- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)
- [Wasm Development](/docs/CS/Framework/Higress/Plugin.md)
- [Observability](/docs/CS/Framework/Istio/Observability.md)
- [Envoy](/docs/CS/Framework/Istio/Envoy.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [hgctl](/docs/CS/Framework/Higress/hgctl.md)

## References

- [Higress 参数配置](https://higress.ai/docs/latest/user/configurations/)
- [全局配置说明](https://higress.ai/docs/latest/user/configmap/)
- [基于 Prometheus 实现入口流量观测](https://higress.ai/docs/latest/user/prometheus/)
- [日志说明](https://higress.ai/docs/latest/ops/log/)
- [使用 Helm 进行云原生部署](https://higress.ai/docs/latest/ops/deploy-by-helm/)
- [hgctl 工具使用说明](https://higress.ai/docs/latest/ops/hgctl/)