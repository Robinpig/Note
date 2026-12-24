## Introduction

Higress 仓库里的测试不是一个统一的 `go test ./...`，而是四套跑在不同地方的流水线：

1. **Go 单元测试**：`make go.test.coverage`（`./cmd/... ./pkg/...`，带 `-race` 与覆盖率）、`go.test.hgctl`、`go.test.plugin-release`。
2. **Higress 自研 e2e Conformance（Ingress API + WasmPlugin）**：`test/e2e/`，在 kind 集群上装 dev 版 controller / gateway，按 `suite.ConformanceTest` 注册的自研用例跑，覆盖 Ingress 行为、注册中心集成、EnvoyFilter 配置、Go/C++/Rust 三类 WasmPlugin。
3. **Gateway API 上游 Conformance**：`test/gateway/v1.6` 与 `test/gateway/v1.4` 两个独立 Go module，直接 import `sigs.k8s.io/gateway-api/conformance`，不维护官方用例副本；生成标准 `ConformanceReport`。
4. **Gateway API Inference Extension Conformance**：`test/inference-extension/`，下载上游指定版本的测试源码在 kind 里跑，期望 12 个用例全过，并校验报告字段。

这个结构最值得记住的一点是：**Gateway API 和 Inference Extension 的测试原样用上游套件，Higress 侧只提供"怎么连到网关"和"怎么把报告拿出来"的胶水**；Ingress 与 WasmPlugin 才是 Higress 自己写用例。报告快照入库（`test/gateway/reports/v1.6.0/`、`test/inference-extension/reports/v1.4.0/`），可以回看某个发布版本的通过情况。

## Test Layers and Make Targets

| 层次 | 命令 | 运行环境 | 入口 |
| --- | --- | --- | --- |
| Go 单元测试 | `make go.test.coverage` | 本机，先 `prebuild` | `go test ./cmd/... ./pkg/... -race -coverprofile=coverage.xml -covermode=atomic` |
| hgctl 单测 | `make go.test.hgctl` | 本机 | `cd hgctl && go test ./... -count=1` |
| 插件发布工具单测 | `make go.test.plugin-release` | 本机 | `cd tools/plugin-release && go test ./... -count=1` |
| Ingress Conformance | `make higress-conformance-test` | kind | `test/e2e/e2e_test.go`（`-tags conformance`） |
| WasmPlugin Conformance | `make higress-wasmplugin-test`（可 `-skip-docker-build`） | kind | 同上，`-isWasmPluginTest=true` |
| Gateway API Conformance | `make gateway-conformance-test` | kind | `test/gateway/v1.6/e2e_test.go` + `tools/hack/run-gateway-api-conformance.sh` |
| Inference Extension Conformance | `make inference-extension-conformance-test` | kind + MetalLB | `tools/hack/run-inference-extension-conformance.sh` + `verify-inference-extension-conformance-report.sh` |

三个本机单测目标都依赖 `prebuild`（即 `submodule` + `tools/hack/prebuild.sh`），在子模块未初始化时会直接失败，这是经常被忽略的前置条件。

<div style="text-align: center;">

![Higress 的四层测试与各自入口](./img/higress-testing-layers.svg)

</div>

<p style="text-align: center;">图 1. Higress 的四层测试与各自入口：从本机 go test 到 kind 自研 conformance，再到上游 Gateway API 与固定版本的 Inference Extension conformance，每层各有独立的触发入口。</p>

## Ingress and WasmPlugin Conformance

### 套件结构

`test/e2e/e2e_test.go` 创建 `suite.New(suite.Options{...})`：`IngressClassName` 默认来自 `--ingress-class=higress`，`GatewayAddress` 固定 `"localhost"`，`EnableAllSupportedFeatures: true`，Wasm 选项来自三个 flag：`IsWasmPluginTest`、`WasmPluginName`、`WasmPluginType`。`--test-area` 决定执行阶段：

```go
switch testArea {
case suite.TestAreaAll:
	cSuite.Setup(t)
	cSuite.Run(t, tests.ConformanceTests)
case suite.TestAreaRun:
	cSuite.Run(t, tests.ConformanceTests)
case suite.TestAreaSetup:
	cSuite.Cleanup = false
	cSuite.Setup(t)
case suite.TestAreaClean:
	cSuite.Clean(t)
}
```

- `all`：装资源 + 跑用例 + 清理；
- `setup`：只装资源并**保留**环境（`Cleanup = false`），供复用调试；
- `run`：在已有环境上直接跑，配 `--execute-tests=$(TEST_SHORTNAME)` 过滤；
- `clean`：清理。

这个四阶段划分是为了让 `make higress-conformance-test-prepare` 和 `make run-higress-e2e-test` 可以拆开反复执行，不用每次重建集群与重新构建镜像。

### 用例模型

`test/e2e/conformance/tests/tests.go` 只有一个注册器：

```go
func Register(testcase suite.ConformanceTest) {
	if len(testcase.Features) == 0 {
		panic("must set at least one feature of the test case")
	}
	ConformanceTests = append(ConformanceTests, testcase)
}
```

**每个用例必须声明至少一个 Feature**，否则 init 阶段直接 panic。Feature 常量在 `utils/suite/features.go`，分两类：

| 分组 | Feature | 含义 |
| --- | --- | --- |
| core | `http` | Ingress / HTTPRoute 基础行为 |
| extended: extensibility | `wasm-go` / `wasm-cpp` / `wasm-rust` | 三种语言 WasmPlugin 测试；`WasmPluginTypeMap` 把 `GO`（默认）/ `CPP` / `RUST` 映射到对应 feature |
| extended: service discovery | `dubbo` / `eureka` / `consul` / `nacos` | 注册中心与 HTTP 转 Dubbo 等集成 |
| extended: envoy config | `envoy-config` | 直接检查 Envoy 配置的用例 |

`AllFeatures` 只包含 http + 四个注册中心 + envoy-config；`ExperimentFeatures` 单独放三种 wasm feature——所以 WasmPlugin 测试要用 `-isWasmPluginTest=true` 才会被选中（`ExecuteTests` 过滤也是同一套机制）。

用例的物理形态是成对的 `xxx.go` + `xxx.yaml`：YAML 是要 apply 到集群的配置，Go 文件定义请求断言。`test/e2e/conformance/base/` 下是共享依赖：`nacos.yaml`、`dubbo.yaml`、`consul.yaml`、`eureka.yaml`、`opa.yaml`、`llm-mock.yaml`、`manifests.yaml`，在 setup 阶段安装；`embed.go` 把 manifests 打包进测试二进制。

新增用例的官方路径（README）：在 `tests/` 下加 `xxx.go` / `xxx.yaml`，把 `HigressConformanceTest` 加进列表；`httproute-simple-same-namespace` 是最小样例。

### Makefile 流水线

| 目标 | 做什么 |
| --- | --- |
| `higress-conformance-test-prepare` | `delete-cluster create-cluster docker-build build-test-pilot kube-load-image install-dev`（`TEST_ISTIO_IMAGE_TAG=$(TAG)`） |
| `run-higress-e2e-test` | 拆成 setup / run / clean 三段：`go test -v -tags conformance ./test/e2e/e2e_test.go --ingress-class=higress --debug=true --test-area=...` |
| `higress-conformance-test` | 上述准备 + `run-higress-e2e-test` + `delete-cluster` 一条龙 |
| `higress-wasmplugin-test-prepare` | 同上，但安装用 `install-dev-wasmplugin` |
| `higress-wasmplugin-test` | 准备 + 跑（`-isWasmPluginTest=true -wasmPluginType=$(PLUGIN_TYPE) -wasmPluginName=$(PLUGIN_NAME)`）+ 清理 |

WasmPlugin 测试的环境变量约定（README 原文口径）：

- `PLUGIN_NAME=ip-restriction make higress-wasmplugin-test`：只编某个 Go 插件；
- `PLUGIN_TYPE=CPP PLUGIN_NAME=key_auth make higress-wasmplugin-test`：只编某个 C++ 插件；
- `PLUGIN_TYPE=RUST`：编全部 Rust 插件；
- `TEST_SHORTNAME=WasmPluginsIPRestrictionAllow,WasmPluginsIPRestrictionDeny`：只跑指定用例（逗号分隔）；
- `make higress-wasmplugin-test-skip-docker-build`：跳过 dev 镜像构建，复用已有镜像。

## Gateway API Conformance

### 双版本模块

`test/gateway/v1.6` 和 `test/gateway/v1.4` 各有自己的 `go.mod`，`e2e_test.go` 内容几乎相同：

```go
func TestGatewayAPIConformance(t *testing.T) {
	opts := conformance.DefaultOptions(t)
	if os.Getenv(gatewaycommon.DialLocalhostEnv) == "true" {
		dialer := gatewaycommon.NewLocalGatewayDialer()
		t.Cleanup(dialer.Close)
		opts.RoundTripper = &roundtripper.DefaultRoundTripper{
			Debug:             opts.Debug,
			TimeoutConfig:     opts.TimeoutConfig,
			CustomDialContext: dialer.DialContext,
		}
	}
	conformance.RunConformanceWithOptions(t, opts)
}
```

`HIGRESS_GATEWAY_API_TEST_DIAL_LOCALHOST=true` 时换成 `gateway/common/dialer.go` 的本地拨号器：用 `kubectl port-forward` 把 kind 里的网关端口映射到本机（`HIGRESS_GATEWAY_API_TEST_LOCAL_HTTP_PORT` / `HIGRESS_GATEWAY_API_TEST_LOCAL_HTTPS_PORT`），并让 roundtripper 的 `DialContext` 走这条通道——这样测试容器不用真的拿到 LoadBalancer 地址，也不需要给 Gateway 配外部 Service。

### Makefile 变量与脚本

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `GATEWAY_API_VERSION` | `v1.6.0` | 也是 `GATEWAY_API_CRD_VERSIONS`、`GATEWAY_API_CRD_CHANNEL=standard` |
| `GATEWAY_API_REQUIRED_CRDS` | `gatewayclasses` / `gateways` / `httproutes` / `referencegrants` | 装 CRD 时校验必须存在 |
| `GATEWAY_CONFORMANCE_TEST_DIR` | `test/gateway/v1.6` | 决定用哪个 module |
| `GATEWAY_CONFORMANCE_PROFILE` | `GATEWAY-HTTP` | 传给上游套件的 `--conformance-profiles` |
| `GATEWAY_CONFORMANCE_SUPPORTED_FEATURES` | `Gateway,HTTPRoute,ReferenceGrant` | 传给 `--supported-features` |
| `GATEWAY_CONFORMANCE_REPORT` | `out/gateway-api-conformance/report.yaml` | 报告输出路径 |
| `GATEWAY_CONFORMANCE_RUN_TEST` | 空 | 只调试单个用例时填 ShortName |
| `GATEWAY_CONFORMANCE_ALLOW_CRDS_MISMATCH` | `false` | 不允许 CRD 版本与测试套件不一致 |
| `GATEWAY_API_GATEWAY_SERVICE_TYPE` | `ClusterIP` | 测试环境的网关 Service 类型 |
| `GATEWAY_API_KIND_NODE_TAG` | `v1.34.0@sha256:7416...` | 固定 kind 节点镜像（摘要锁定） |

`tools/hack/run-gateway-api-conformance.sh` 的流程：

1. 用 `go -C "${CONFORMANCE_TEST_DIR}" list -m` 取 `sigs.k8s.io/gateway-api/conformance`（取不到再退回 `sigs.k8s.io/gateway-api`）的模块版本，与 `GATEWAY_API_VERSION` 不一致直接退出；
2. 按 kind 节点的 `uname -m` 选 `GOARCH`，`CGO_ENABLED=0 GOOS=linux go test -c` 把测试编译成单二进制；
3. 用 `test/gateway/Dockerfile.conformance` 把二进制打进以 kind 节点镜像为基础的小镜像——这样容器里 `test` 进程与节点同一架构且不用编译环境；
4. 重写 kubeconfig 里的 server 为 `https://127.0.0.1:6443`，用 `kube-dns` 的 ClusterIP 生成 `resolv.conf`；
5. `docker run --network "container:${KIND_NODE}"` 运行测试，`--gateway-class=higress`、`--cleanup-base-resources=false`、`--report-output=/report/<name>`，并挂载 `${REPORT_DIR}:/report` 把报告写回本机。

### README 与 Makefile 的口径冲突

`test/README.md` 写："The default scope covers the required `GATEWAY-HTTP`, `GATEWAY-TLS`, `GATEWAY-GRPC`, and `GATEWAY-TCP` Core profiles ... `Gateway`, `HTTPRoute`, `TLSRoute`, `GRPCRoute`, `TCPRoute`, and `ReferenceGrant`"。但 Makefile 默认值是 `GATEWAY_CONFORMANCE_PROFILE ?= GATEWAY-HTTP`、`GATEWAY_CONFORMANCE_SUPPORTED_FEATURES ?= Gateway,HTTPRoute,ReferenceGrant`，脚本里缺省值也是 `GATEWAY-HTTP` 与同一串 feature。**要跑全四类 profile 必须显式覆盖这两个变量**；照默认跑 `make gateway-conformance-test` 只覆盖 `GATEWAY-HTTP`。

### 报告快照

`test/gateway/reports/v1.6.0/README.md` 记录 Higress v2.2.4 的结果：Profile `GATEWAY-HTTP`，Core tests **37 passed, 0 failed, 0 skipped**，并给出报告 SHA-256、controller / pilot / gateway 三个镜像的版本与 digest、Kubernetes `kind v1.34.0`、Gateway API CRDs 与套件 `v1.6.0`，以及复现用的 Helm values（`gateway.replicas=1`、`gateway.service.type=ClusterIP`、`global.local=true` 等）。同目录 `standard-v2.2.4-default-report.yaml` 是 report 原文，头部 `gatewayAPIChannel: standard`、`gatewayAPIVersion: v1.6.0`、`implementation.version: v2.2.4`、`mode: default`。

## Inference Extension Conformance

这条线比 Gateway API 多几层，因为 Inference Extension 的 CRD 版本与 Gateway API 版本解耦：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `INFERENCE_EXTENSION_VERSION` | `v1.4.0` | 下载到的源码目录 `out/gateway-api-inference-extension-source/$(INFERENCE_EXTENSION_VERSION)` |
| `INFERENCE_EXTENSION_GATEWAY_API_VERSION` | `v1.5.0` | 与主仓 Gateway API 测试用的 `v1.6.0` **不是同一个版本** |
| `INFERENCE_EXTENSION_EXPECTED_PASSED` | `12` | 报告必须正好 12 passed、0 failed、0 skipped |
| `INFERENCE_EXTENSION_SYSTEM_NAMESPACE` / `APP_NAMESPACE` | `inference-conformance-infra` / `inference-conformance-app-backend` | 测试命名空间 |
| `INFERENCE_EXTENSION_GATEWAY_SERVICE_TYPE` | `LoadBalancer` | 要配合 MetalLB |
| `INFERENCE_EXTENSION_METALLB_VERSION` | `v0.13.7` | 先 `install-inference-extension-metallb` |
| `INFERENCE_EXTENSION_GATEWAY_IMAGE_TAG` / `DIGEST` | `gie-v14-dc8a83fe-gofilter` + 固定 sha256 | 带 Go filter 的网关镜像 |

- `download-inference-extension-conformance`：按 `INFERENCE_EXTENSION_VERSION` 下载**隔离的、精确版本**的上游源码（不跟随 main），避免上游变更导致测试漂移。
- prepare 链：`delete-inference-extension-cluster create-inference-extension-cluster install-inference-extension-metallb install-inference-extension-crds install-inference-extension-istio-crds docker-build build-test-pilot kube-load-inference-extension-images install-dev-inference-extension`；其中 `install-inference-extension-crds` 与 MetalLB 等环境准备被有意留在 `prepare` 而不是 `run-*` 里（Makefile 注释："Keep this out of run-inference-extension-conformance-test so that rerunning against an existing cluster..."），便于对已有集群反复跑。
- `setup-inference-extension-epp-tls` 用 `test/inference-extension/manifests/epp-tls.yaml` 准备 EPP TLS 材料。
- 跑完由 `verify-inference-extension-conformance-report.sh` 校验：报告非空、`GatewayAPIInferenceExtensionVersion == INFERENCE_EXTENSION_VERSION`、`result == success`、`Passed == EXPECTED_PASSED`、`Failed == 0`、`Skipped == 0`，否则非零退出。
- 报告快照在 `test/inference-extension/reports/v1.4.0/v2.2.4-default-gateway-report.yaml`。

## Adding Tests

| 想加的东西 | 照抄什么 | 别忘什么 |
| --- | --- | --- |
| Ingress / HTTPRoute 行为用例 | `test/e2e/conformance/tests/httproute-simple-same-namespace.{go,yaml}` | `Features` 至少一个；新文件注册进 `ConformanceTests`；需要外部依赖就在 `base/` 加 manifest |
| WasmPlugin 用例 | 对应 `go-wasm-*` / `cpp-wasm-*` / `rust-wasm-*` 对 | 声明正确的 wasm feature（`wasm-go` / `wasm-cpp` / `wasm-rust`），否则 `-isWasmPluginTest` 过滤不到 |
| Gateway API 上游用例 | 不加本地副本 | 只通过 `GATEWAY_CONFORMANCE_RUN_TEST=<ShortName>` 单跑；升级套件版本要同步改 `GATEWAY_API_VERSION` 与 `test/gateway/v1.x/go.mod` |
| Inference Extension 用例 | 不加本地副本 | 变更上游版本时同步 `INFERENCE_EXTENSION_VERSION`、`INFERENCE_EXTENSION_GATEWAY_API_VERSION`、`EXPECTED_PASSED` 与报告快照 |

## Pitfalls

| 坑 | 解释 |
| --- | --- |
| 本机单测直接跑 `go test ./...` 失败 | `pkg/...` 依赖 `prebuild` 生成/同步的子模块与代码，先 `make prebuild` 或直接走 `make go.test.coverage` |
| 跑 `make gateway-conformance-test` 只看到 HTTP 一个 profile | Makefile 默认 `GATEWAY_CONFORMANCE_PROFILE=GATEWAY-HTTP`，与 README 的"默认覆盖四个 profile"口径不一致；要覆盖需显式传变量 |
| 测试模块版本与 CRD 版本对不上 | `run-gateway-api-conformance.sh` 会比对 `go.mod` 里的 `sigs.k8s.io/gateway-api` 版本与 `GATEWAY_API_VERSION`，并且默认 `ALLOW_CRDS_MISMATCH=false` |
| 测试容器连不上网关 | Gateway API 套件依赖 `HIGRESS_GATEWAY_API_TEST_DIAL_LOCALHOST=true` 的本地拨号器（端口转发）；Inference Extension 套件依赖 MetalLB 的 LoadBalancer |
| WasmPlugin 测试选不中用例 | 用例 Feature 与 `-wasmPluginType` / `-wasmPluginName` 不匹配；`PLUGIN_TYPE` 默认按 Go 处理 |
| 用例注册后没跑 | `tests.Register` 只是 append 到 `ConformanceTests`，`suite.Run` 还会按 `ExecuteTests`（`TEST_SHORTNAME`）与 feature 过滤 |
| Inference Extension 报 passed 数不对 | `verify-inference-extension-conformance-report.sh` 要求恰好等于 `INFERENCE_EXTENSION_EXPECTED_PASSED`（默认 12），失败、跳过也必须为 0 |
| 在同一集群上重跑 Inference Extension 准备阶段失败 | prepare 刻意与 run 分离是因为它假设全新 kind 集群；对已有集群只跑 `run-inference-extension-conformance-test` |

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`E:\Projects\higress-2.2.5` 的 `test/`、`Makefile.core.mk`、`tools/hack/run-gateway-api-conformance.sh`、`tools/hack/verify-inference-extension-conformance-report.sh`。
- README 与 Makefile 冲突处按 Makefile/脚本实际默认值记录，并在文中标注冲突，不把 README 当唯一事实。

### Disproved Claims

- ❌ "`make gateway-conformance-test` 默认跑 GATEWAY-HTTP/TLS/GRPC/TCP 四个 Core profile"——Makefile 默认只有 `GATEWAY-HTTP` 且 features 只有 `Gateway,HTTPRoute,ReferenceGrant`（README 与实现不一致）。
- ❌ "Gateway API 测试是 Higress 自己维护的一套用例"——`test/gateway/v1.6/e2e_test.go` 直接 import 上游 `sigs.k8s.io/gateway-api/conformance` 并调用 `RunConformanceWithOptions`。
- ❌ "Inference Extension 测试与 Gateway API 测试共用同一个 Gateway API 版本"——前者 `INFERENCE_EXTENSION_GATEWAY_API_VERSION=v1.5.0`，后者 `GATEWAY_API_VERSION=v1.6.0`。
- ❌ "Inference Extension 的 passed 数只作参考"——`verify-inference-extension-conformance-report.sh` 对 version / result / passed / failed / skipped 逐项硬校验，不一致即失败。
- ❌ "WasmPlugin 测试默认编全部语言"——`WasmPluginTypeMap` 把空值与 `GO` 都映射到 `wasm-go`；C++/Rust 需显式 `PLUGIN_TYPE`。
- ❌ "test/e2e 用例可以不带 Feature"——`Register` 在 `len(testcase.Features) == 0` 时直接 panic。

## Unverified

- `suite.Run` / `suite.Setup` / `suite.Clean` 的内部实现细节（资源等待、清理顺序、`CleanupBaseResources` 的具体行为）未逐行读，只确认了入口签名与 `TestArea` 分派。
- `test/e2e/conformance/utils/` 下 cert / envoy / count 等工具包的具体断言逻辑未读。
- GitHub Actions 工作流是否按本文列出的 make 目标组织未在源码树中核实（仓内无 `.github` 目录可读时，仅以 Makefile 与 README 为准）。
- `test/gateway/v1.4` 对应的历史 make 目标与报告快照是否存在未核实（只确认 v1.4 模块存在且 `e2e_test.go` 与 v1.6 结构一致）。
- `test/inference-extension/reports/v1.4.0/README.md` 的实际通过数未打开核对（只确认 `verify` 脚本期望 12）。

## Links

- [Gateway API](/docs/CS/Framework/Higress/Gateway_API.md)
- [Golang Filters](/docs/CS/Framework/Higress/Golang_Filters.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Build and Release](/docs/CS/Framework/Higress/Build_and_Release.md)
- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)

## References

- [Higress test/README.md（源码）](https://github.com/alibaba/higress/blob/main/test/README.md)
- [Gateway API Conformance](https://gateway-api.sigs.k8s.io/concepts/conformance/)
- [Gateway API Inference Extension Conformance](https://gateway-api-inference-extension.sigs.k8s.io/)
- [Kubernetes kind](https://kind.sigs.k8s.io/)