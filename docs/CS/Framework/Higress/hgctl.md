## Introduction

`hgctl` 是 Higress 仓库自带的命令行工具（独立 Go module，位于 `hgctl/`，通过根目录 `make build-hgctl` 一类目标构建，单测目标是 `make go.test.hgctl`，即 `cd hgctl && go test ./... -count=1`）。它围绕三件事展开：

1. **安装与生命周期**：`install` / `uninstall` / `upgrade` / `profile` / `manifest generate`——按 profile 决定装到 Kubernetes 还是本地 Docker，内部走 Helm。
2. **现场排障**：`gateway-config`（别名 `gc`）抓网关 Envoy 的 xDS/配置转储；`dashboard` 起本地端口转发打开 Console、Envoy Admin、Prometheus、Grafana、Controller debug 五个界面；`code-debug` 起停源码调试。
3. **插件与 Agent 开发**：`plugin` 是 Go Wasm 插件的全生命周期（init / build / install / ls / uninstall / config / test）；`agent` 管本地交互式 Agent 窗口与 MCP 服务（`mcp add`）。

这一页按"命令怎么进来、profile 怎么选安装形态、哪些命令在什么环境有效"组织。**最容易踩的命名坑**：抓网关配置的命令叫 `gateway-config`（别名 `gc`），不叫 `config`；而 `hgctl` 启动参数里还有顶层一个 `profile` 分组，二者不要混。

<div style="text-align: center;">

![hgctl 命令面与使用链](./img/higress-hgctl.svg)

</div>

<p style="text-align: center;">图 1. hgctl 命令面与使用链：读法。</p>

## Command Tree

`hgctl/pkg/root.go` 的 `GetRootCommand()` 是唯一注册点：

```go
rootCmd.AddCommand(newVersionCommand())
rootCmd.AddCommand(newConfigCommand())
rootCmd.AddCommand(newInstallCmd())
rootCmd.AddCommand(newUninstallCmd())
rootCmd.AddCommand(newUpgradeCmd())
rootCmd.AddCommand(newProfileCmd())
rootCmd.AddCommand(newDashboardCmd())
rootCmd.AddCommand(newManifestCmd())
rootCmd.AddCommand(plugin.NewCommand())
rootCmd.AddCommand(newCompletionCmd(os.Stdout))
rootCmd.AddCommand(newCodeDebugCmd())
rootCmd.AddCommand(agent.NewMCPCmd())
rootCmd.AddCommand(agent.NewAgentCmd())
```

注意源码里的函数名 `newConfigCommand()` 注册出来的 `Use` 是 `gateway-config`（`Aliases: []string{"gc"}`，`Short: "Retrieve Higress Gateway configuration."`），不要按函数名记成 `hgctl config`。

| 顶层命令 | 子命令 / 关键 flag | 干什么 |
| --- | --- | --- |
| `version` | `-o yaml\|json`、`-r/--client`（只看客户端版本） | 打印版本 |
| `gateway-config`（`gc`） | `all` / `bootstrap` / `cluster` / `endpoint` / `listener` / `route`，`-o json\|yaml\|short`，`-n` 默认 `higress-system` | 从指定网关 Pod 的 Envoy Admin 抓配置转储；`all` 带 `IncludeEds: true` |
| `install` | `-f`、`-s`（set）、`-d` manifests 目录、`--devel` | 按 profile 安装或重配 Higress |
| `uninstall` | `--purge-resources` | 卸载；是否连资源一起清 |
| `upgrade` | 同上 + `--from-helm`、`--helm-release`、`--helm-namespace`、`--yes` | 原地升级；`--from-helm` 从已有 Helm release 恢复升级状态（非交互需 `--yes`） |
| `profile` | `list`、`dump [<profile>]`，`-d` manifests 目录、`-o` | 列出 / 导出内置 profile |
| `manifest generate` | 同 install 的 `-f` / `-s` / `-d` / `--devel` | 只渲染 manifests，不安装 |
| `dashboard`（`dash`、`d`） | `prometheus` / `grafana` / `envoy [<type>/]<name>[.<ns>]` / `console` / `controller`，`--browser` 默认 true、`-p` 本地端口、`-l` bind 地址默认 `localhost`、`-n` 默认 `higress-system` | 本地端口转发 + 打开浏览器；默认 UI 端口：Prometheus 9090、Grafana 3000、Console 8080、Controller 8888、Envoy Admin `defaultProxyAdminPort = 15000`；`--docker` 时 Console 从 docker 查 |
| `plugin` | `init`、`build`、`install`、`ls`、`uninstall`、`config`（`create`/`edit`）、`test`（`create`/`ls`/`start`/`stop`/`clean`） | Go Wasm 插件工程管理（详见 [Plugin System](/docs/CS/Framework/Higress/Plugin.md)） |
| `completion` | — | shell 补全脚本 |
| `code-debug` | `start` / `stop` | 起停代码调试 |
| `agent` / `mcp` | `agent`（`new` / `add` / `deploy`）、`mcp add [name] [url]` | 本地交互式 Agent 窗口；MCP server 添加（支持 http 与 openapi） |

`cleanup` 的边界要注意：`uninstall` 默认只卸载 Higress 自身，加 `--purge-resources` 才连带清理资源，两个行为的后果差别很大。

## Profiles and Install Modes

profile 是一份 YAML，决定"装到哪、装多大、带不带观测"。仓库内置四份，位于 `hgctl/pkg/manifests/profiles/`：`k8s.yaml`、`local-k8s.yaml`、`local-docker.yaml`、`_all.yaml`（`_all` 是字段全集模板，所有 profile 都从它裁剪而来）。

`global.install` 取值决定安装路径（源码注释：`# install mode k8s/local-k8s/local-docker/local`）：

| 取值 | 内置 profile | 实际行为 |
| --- | --- | --- |
| `k8s` | `k8s.yaml` | 走 Kubernetes 安装器（`installer_k8s.go`），用 Helm 装到 `higress-system` |
| `local-k8s` | `local-k8s.yaml` | 本地 kind 集群（Helm local 模式），Values 里 `global.local=true` 类用法 |
| `local-docker` | `local-docker.yaml` | 走 Docker 安装器（`installer_docker.go`），Console 8080、Gateway 80/443、metrics 15020 |
| `local` | 仅字段注释里出现 | `NewInstallerWithOptions` 的 switch **只处理 `InstallK8s`、`InstallLocalK8s`、`InstallLocalDocker`**，其余返回 `errors.New("install is not supported")` |

内置 profile 的关键默认值（可直接用 `hgctl profile dump k8s` 查看原文）：

| 字段 | `k8s.yaml` | `local-k8s.yaml` |
| --- | --- | --- |
| `global.enableIstioAPI` | `false` | `true` |
| `global.enableGatewayAPI` | `false` | `true` |
| `console.o11yEnabled` | `false` | `true` |
| `gateway.replicas` | `2` | `1` |
| `gateway.resources` | requests/limits 均 2C / 2048Mi | 同左 |
| `controller.replicas` | `1` | `1` |
| `charts.higress` | `https://higress.io/helm-charts`、version `latest` | 同左 |
| `charts.standalone` | `https://higress.io/standalone/get-higress.sh` | 同左 |

**与 Helm chart 的默认值不要混**：`helm/core/values.yaml` 在 v2.2.5 里 `enableIstioAPI` / `enableGatewayAPI` 都是 `true`；`hgctl` 的 `k8s` profile 显式写 `false`、`local-k8s` 写 `true`。用法不同（Helm 直装 vs hgctl profile 安装）得到的开关可能相反，排障时必须先看安装方式。

`installer` 包的其他组件承担 profile 与安装态的持久化：

- `profile_store.go`：`FileDirProfileStore` 把 profile 存到 `~/.hgctl/profiles/install-<namespace>.yaml`（k8s/local-k8s）或 `install-<install>.yaml`（其它模式）；K8s 侧另有 ConfigMap `higress-profile`（key `profile`，注解 `higress.io/install`）用于跨机器保存安装态。`upgrade --from-helm` 就是从这个持久化状态反推 profile。
- `helm_agent.go` / `standalone_agent.go`：分别驱动 Helm 安装与 standalone 安装脚本。
- `gateway_api.go` / `istio.go` / `higress.go`：分组件安装的编排单元（Gateway API CRD、Istio base、Higress 主体）；默认命名空间常量 `DefaultGatewayAPINamespace = "gateway-system"`、`DefaultIstioNamespace = "istio-system"`。
- `server_info.go`：远端安装信息查询。

## Diagnostic Commands

### gateway-config

`hgctl gateway-config` 系列通过 `hgctl/cmd/hgctl/config` 包读取网关 Envoy 的配置，六个子命令对应不同的 xDS 资源视图：`all`（整体 dump，含 EDS）、`bootstrap`、`cluster`、`endpoint`、`listener`、`route`。参数模型统一为 `<pod-name>` + `-n <namespace>` + `-o json|yaml|short`，默认 namespace `higress-system`、默认输出 `json`。`short` 适合在终端快速看路由/集群名，排查细节再切回 yaml。

源码里的默认 Envoy Admin 端口常量是 `defaultProxyAdminPort = 15000`（与 Pod 内 Envoy 管理端口一致），不是指标端口 15020；这一点常被写错。

### dashboard

`dashboard` 是本地开发最常用的入口：为每个 UI 建通道路由到集群内的组件，`--browser` 默认 true 会自动拉起浏览器，不想要就 `--browser=false`。各子命令对应的默认端口在 `dashboard.go` 顶部常量里：

```go
const (
	defaultPrometheusPort = 9090
	defaultGrafanaPort    = 3000
	defaultConsolePort    = 8080
	defaultControllerPort = 8888
)
```

- `envoy` 的 `--selector` 默认 `app=higress-gateway`，可直接指定 `[<type>/]<name>[.<namespace>]`。
- `console --docker` 时从本地 docker 查 Console。
- `controller` 打开 Controller debug UI（对应 controller 容器 8888 的调试 HTTP 端口）。
- `prometheus` / `grafana` 依赖内置 o11y 套件已安装（`global.o11y.enabled=true`），否则转发目标不存在；这也是为什么 Observability 页把内置套件与 hgctl dashboard 放在一起讲。

### code-debug

`code-debug start` / `stop` 起停源码调试环境（给 `discovery` 等进程挂调试器用），属于开发辅助，不涉及集群常驻组件。

## Manifest Generation

`hgctl manifest generate` 与 `install` 共用一套渲染参数（`-f` 追加输入、`-s` 覆盖值、`-d` 指定 manifests 目录、`--devel` 允许预发布版本；若已指定版本则忽略 `--devel`）。它的输出是纯 YAML 文本，可先 `| kubectl apply --dry-run=server -f -` 或落盘审阅，再交给 CI。`install` 同参数则直接落到集群。模板与内置 profile 都打进 `hgctl/pkg/manifests/`（`agent/`、`gatewayapi/`、`istiobase/`、`profiles/`）。

## Plugin and Agent Commands

- `plugin` 的完整二级 / 三级命令集以 `hgctl/pkg/plugin/` 的 cobra 定义为据：`init`（初始化 Go Wasm 插件工程）、`build`、`install`、`ls`、`uninstall`、`config`（`create` / `edit`）、`test`（本地测试环境：`create` / `ls` / `start` / `stop` / `clean`）。细节与主仓插件体系的对应关系见 [Plugin System](/docs/CS/Framework/Higress/Plugin.md) 与 [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)。
- `agent`：`agent` 启动本地交互式窗口——`getCore()` 先由 `EnvProvisioner` 检查 Node 与 Agentic Core CLI（`CORE_CLAUDE="claude"` / `CORE_QODERCLI="qodercli"`，由 viper 配置选择，缺 CLI 时会提示 `npm install -g @anthropic-ai/claude-code` 或 `@qoder-ai/qodercli`），`core.Start()` 最终 `exec.Command(binaryName).Run()` 并把 stdin/stdout/stderr 直接接到当前终端；首次运行 `Setup()` 会把内嵌 `agent` manifests 解到 `~/.hgctl` 与 `~/.claude`（或 core 对应目录），并自动注册预置 MCP 与 `higress-api` MCP。`agent new` 新建或从 core 导入；`agent add [name] [url]` 的类型 `--type` 默认 `model`（支持 `a2a` / `restful` / `model`），带 `--scope project|global`、`--no-publish`、`--as-product`；`agent deploy [name]` 本地或云端部署。
- `mcp add [name] [url]`：`--type` 默认 `http`；`--transport` 默认 `streamable`，传给 core 前会被改写为 `http`（core 的 `mcp add --transport http ...`）。HTTP 模式把服务注册发布到 Higress（可配 `--no-publish` 跳过）。**`--type openapi` 的转换链**：要求第二个参数是 OpenAPI 文件路径，拒绝 `--no-publish` 与 `--url`；用 `github.com/higress-group/openapi-to-mcpserver` 的 `parser.NewParser()`（`SetValidation(true)`）解析文件，再 `converter.NewConverter(p, ConvertOptions{ServerName: arg.name, ToolNamePrefix: "", TemplatePath: ""})` 生成 `models.MCPConfig`，以 `streamable` transport 发布到 Higress，随后把 `http://<gateway>/mcp-servers/<name>` 注册进 Agentic Core；`prepareOpenAPIMCPConfig` 在 v2.2.5 是**空函数**（源码注释明确不能注入 `DefaultCredential`，缺失凭据保持空串以便请求期报配置错误）。OpenAPI 解析/转换失败直接 `os.Exit(1)`。

## Pitfalls

| 坑 | 原因 |
| --- | --- |
| 敲 `hgctl config` 报未知命令 | 正确名字是 `hgctl gateway-config`（别名 `gc`）；源码函数名叫 `newConfigCommand`，但 `Use` 是 `gateway-config` |
| `hgctl dashboard envoy` 连的不是 15020 | Envoy Admin UI 默认端口是 `defaultProxyAdminPort = 15000`；15020 是指标/状态端口 |
| profile 里写 `global.install: local` 后 install 失败 | `NewInstallerWithOptions` 只支持 k8s / local-k8s / local-docker 三种，其它直接返回 `install is not supported` |
| 按 Helm chart 默认值推断 hgctl 安装结果 | `k8s.yaml` 显式 `enableIstioAPI: false`、`enableGatewayAPI: false`，与 `helm/core/values.yaml` 默认 true 相反；`local-k8s` 又都是 true |
| `upgrade` 找不到之前的安装状态 | profile 持久化在 `~/.hgctl/profiles/install-*.yaml` 与集群 ConfigMap `higress-profile`；换了机器/命名空间要用对应 namespace，或 `--from-helm` 指定 release |
| `dashboard prometheus` 打不开 | 内置 o11y 套件未装（`console.o11yEnabled` / `global.o11y.enabled` 为 false），Prometheus Pod 不存在 |
| `uninstall` 后 CRD/资源还在 | 默认不 purge，需要 `--purge-resources` |

## Internals: How gateway-config Reaches Envoy

`gateway-config` 不是直接连 Envoy Admin，也不是 `kubectl exec curl`，而是一条 **Kubernetes PortForward + 本地 HTTP 请求** 的短命通道：

1. 未指定 pod 名时按 selector `app=higress-gateway` 查命名空间内 Pod，取列表第一个；空列表直接报 gateway pod not existed。
2. `portForwarder` 先确认 Pod `Status.Phase == Running`，再调 `kubernetes.NewLocalPortForwarder`。
3. `NewLocalPortForwarder` 向 `bindAddress:0` 申请随机本地端口（默认 `localhost`），通道实现是 client-go `portforward` + SPDY：`POST pods/<name>/portforward` 子资源，`spdy.RoundTripperFor` 建升级连接，本地随机端口映射到 Pod 的 `15000`；连不上会重试，直到 `stopCh` 被关闭。
4. `Start` 驱动 port-forward，`fetchGatewayConfig` 对 `http://<local>/config_dump` 发 GET，`all` 带 `?include_eds`，否则按资源视图从 `configs` 数组里按 `@type` 挑 `BootstrapConfigDump` / `ClustersConfigDump` / `EndpointsConfigDump` / `ListenersConfigDump` / `RoutesConfigDump`。
5. 输出层先 `json.Unmarshal` 成通用 map，`-o yaml` 再走 `yaml.JSONToYAML`；`all` 原样返回完整 dump，不经过 Istio `configdump` writer。`setupConfigdumpEnvoyConfigWriter` 与 `configdump.ConfigWriter` 只服务于另一条 writer 入口，不是默认 JSON/YAML 格式化的必经路径。

值得注意的是 Pod 只检查 phase 是否 Running，不校验容器 readiness；端口转发随机端口避免了并发冲突，但命令退出即 `defer fw.Stop()`，dump 不会被缓存。

## Internals: code-debug Rewrites xDS Address

`code-debug start` 的目标不是启动本地进程，而是**让集群内 gateway 连回开发机的 xDS**：

- 先检查所有已安装 profile，**只要有一个不是 `InstallLocalK8s` 就直接退出**（提示需要本地安装）；没有 profile 则提示尚未安装。
- 取本机第一个非 loopback、Up 状态网卡上的 IPv4 地址；找不到则报错。
- 读 `higress-system/higress-config`，必须存在 `mesh` 键，否则报 `mesh not found`；用正则 `xds://[0-9.:]+` 全量替换为 `xds://<本机IP>:15051`（`DefaultIp=127.0.0.1`、`DefaultPort=:15051`）。ConfigMap 更新带 10 秒超时。
- 给 `higress-system` 下的 `higress-controller` 与 `higress-gateway` 两个 Deployment 的 Pod template 写 `labels["version"] = 当前时间 yyyyMMddHHmmss` 来触发 rollout。
- `stop` 是同一逻辑的逆操作：把 `mesh` 中的 xDS 地址改回 `127.0.0.1:15051` 并再次 rollout。

因为替换使用全量正则并直接改 `mesh` 文本，它会覆盖 `mesh` 字段里所有 `xds://` 前缀地址；若配置里本来有多个不同地址，这些地址会被统一改写。

## Internals: upgrade --from-helm

`upgrade` 不带 `--from-helm` 时是交互式的：读取已安装 profile → 叠加 `-f`/`-s` → 校验 → 二次确认 → 升级；`local-docker` 升级前还会校验 overlay。带 `--from-helm` 时走一条严格得多的恢复链：

1. `--helm-release` / `--helm-namespace` / `--yes` **只能与 `--from-helm` 同用**；反之 `--from-helm` 也不允许 `--set profile=...`，profile 由源 release 决定。
2. 用 Helm release reader 找父 chart 为 `higress` 的已部署 release，按 namespace + name 排序；0 个报错；多个时交互终端让用户选，非交互必须用 `--helm-release` / `--helm-namespace` 精确指定。
3. 读取保留 values，`helm.ReconstructProfileFromHelm` 重建 profile 并输出诊断；然后做 `checkRecoveredProfileCollisions` 冲突检查。
4. 把 `-f` 与 `-s` 以 `OverlayRecoveredProfile` 合入，再用 `validateRecoveredProtectedFields` 校验保护字段——**`profile`、`global.install`、`global.namespace` 不允许通过升级被改动**。
5. 校验通过后：`--yes` 直接执行；否则非交互模式直接报 `--from-helm requires --yes in non-interactive mode`，交互模式还要用户确认。取消时返回 nil，不做任何 mutation。

## Internals: plugin test Environment

`hgctl plugin test create` 生成一套 **Docker Compose + 独立 Envoy** 的本地联调环境（模板在 `pkg/plugin/test/templates.go`），输入输出与参数在源码里是固定的：

| 子命令 | 参数（默认值） | 关键行为 |
| --- | --- | --- |
| `create` / `c` | `-d/--from-path`（`./out`）、`-t/--test-path`（`./test`），另支持 `option.AddOptionFileFlag` 的选项文件与环境变量 | 把两个路径转绝对路径；读 `from-path/spec.yaml`（`types.ParseSpecYAML`）→ `config.ExtractPluginConfFrom` 抽配置写 `plugin-conf.yaml`；取 `spec.GetConfigExample()` 反序列化再 marshal 成 2 空格缩进的 JSON，作为 Envoy wasm `configuration` 的示例；`os.MkdirAll(test-path, 0755)` 后写出 `plugin-conf.yaml`、`docker-compose.yaml`、`envoy.yaml` |
| `start` / `s` | `-p/--name`（`wasm-test`）、`-t/--test-path`（`./test`）、`-c/--compose-file`（空）、`-d/--detach`（`false`） | 用 `docker.NewCompose` 调 `cli.Up(ctx, name, configs, testPath, detach)`；没有健康检查/就绪等待，`-d` 为 false 时注册 `formatter.NewLogConsumer` 并附加全部服务日志，命令会持续跟随日志直到退出 |
| `stop` / `st` | `-p/--name`（`wasm-test`） | `cli.Down(ctx, name)`，传空 `api.DownOptions{}`，不做额外清理 |
| `clean` / `cl` | `-p/--name`（`wasm-test`）、`-t/--test-path`（`./test`） | 先 `cli.Down`，再 `os.RemoveAll` 删掉整个 `test-path` 目录（注意目录是整目录删除，不是只删生成文件） |
| `ls` / `l` | 无参数 | `cli.List` 列出 compose 栈，表格列只有 `NAME` 与 `STATUS` |

| 文件/服务 | 内容 |
| --- | --- |
| `docker-compose.yaml` | version `3.7`、network `wasmtest`；`envoy` 镜像 `higress-registry.cn-hangzhou.cr.aliyuncs.com/higress/envoy:1.20`，命令 `envoy -c /etc/envoy/envoy.yaml --component-log-level wasm:debug`，依赖 `httpbin`，挂载 `test-path/envoy.yaml` 与 `from-path/plugin.wasm`，映射 `10000:10000`；`httpbin` 镜像 `kennethreitz/httpbin:latest`，映射 `12345:80`，作为演示上游 |
| `envoy.yaml` | 单 listener `10000` + HCM（`scheme_to_overwrite: https`、access log 输出到 `/dev/stdout` 且跳过健康检查），Wasm filter 名为 `wasmtest`、runtime `envoy.wasm.runtime.v8`、加载路径 `/etc/envoy/plugin.wasm`，`configuration` 直接填入插件 JSON 示例；下游 cluster 为 `httpbin`，`LOGICAL_DNS` + `ROUND_ROBIN`，`connect_timeout: 30s`、`dns_lookup_family: V4_ONLY`；admin `9901` |
| compose 生命周期 | `test start/stop/ls/clean` 都通过 `docker.NewCompose` 驱动 docker compose，不自己实现容器编排；`Up` 只组装 project labels 并调 compose-go 的 `client.Up`，没有 `Wait` 或健康探测，生成的 compose 里也没有 `healthcheck` 段 |

这套环境只覆盖单插件、单路由的请求/响应路径，不模拟 Higress 控制面、WCD 配置下发或多插件优先级；需要验证 ECDS 与插件链顺序时应回到集群环境。两个容易踩的点：`create` 完全依赖 `from-path/spec.yaml` 存在且可解析，构建产物目录里没有 `spec.yaml` 会直接失败；`start` 不会替你等待 Envoy 就绪，脚本里若紧跟请求需要自行重试 10000 端口。

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`<higress-2.2.5>/hgctl/`（`pkg/root.go`、`pkg/config_cmd.go`、`pkg/dashboard.go`、`pkg/install.go`、`pkg/upgrade.go`、`pkg/uninstall.go`、`pkg/manifest.go`、`pkg/profile_*.go`、`pkg/installer/`、`pkg/manifests/profiles/`、`pkg/plugin/`（含 `pkg/plugin/test/`）、`pkg/agent/`、`pkg/docker/`、`pkg/code_debug.go`）。
- 命令清单与 flag 均从 cobra `Use:` / `PersistentFlags()` 摘录；默认值取自常量与内置 YAML，不抄文档站描述。

### Disproved Claims

- ❌ "抓网关配置的命令叫 `hgctl config`"——实际 `Use: "gateway-config"`，别名 `gc`；`config` 只是 Go 函数名 `newConfigCommand`。
- ❌ "`hgctl` 支持 `global.install: local` 模式安装"——注释里列了 `local`，但安装器 switch 未实现，会返回 `install is not supported`。
- ❌ "`hgctl` 的 k8s profile 与 Helm 默认开关一致"——`k8s.yaml` 把 `enableIstioAPI` / `enableGatewayAPI` 都显式设为 false，而 v2.2.5 Helm 默认 true。
- ❌ "`dashboard envoy` 默认转发 15020"——常量 `defaultProxyAdminPort = 15000`。
- ❌ "`uninstall` 会把资源一并删掉"——只有 `--purge-resources` 才清。

## Unverified

- `plugin test` 的 flag、默认模板、输入 `spec.yaml` 解析与 `start` 无就绪等待已有源码依据，但未在真实 Docker 环境运行验证生成的 compose/Envoy 是否能拉起插件（镜像拉取、V8 runtime 兼容性与端口占用未实测）。
- `code-debug` 的本地调试进程配置（dlv / IDE 侧）不在 `hgctl` 内，仓库只负责改写 `mesh` 与触发 rollout。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)
- [Plugin System](/docs/CS/Framework/Higress/Plugin.md)
- [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)
- [Observability](/docs/CS/Framework/Higress/Observability.md)
- [Build and Release](/docs/CS/Framework/Higress/Build_and_Release.md)

## References

- [hgctl 工具使用说明](https://higress.ai/docs/latest/ops/hgctl/)
- [使用 Helm 进行云原生部署](https://higress.ai/docs/latest/ops/deploy-by-helm/)
- [Higress GitHub 仓库 hgctl 目录](https://github.com/alibaba/higress/tree/main/hgctl)