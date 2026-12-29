## Introduction

Higress 的三个自有 CRD——`McpBridge`、`Http2Rpc`、`WasmPlugin`——的**唯一事实源是 `api/` 下的 `.proto` 文件**，其余 Go 类型、CRD YAML、typed client 全部由生成器产出：`api/` 生成 protobuf Go 代码与 CRD 清单，`client/` 生成 Kubernetes 风格的 clientset / informer / lister / applyconfiguration。链条上没有手写 CRD 的环节：Helm 使用的 `helm/core/crds/customresourcedefinitions.gen.yaml` 是 `make pre-install` 从 `api/kubernetes/` 直接拷过去的。

对读者来说这条链有三个真实结论：

- 改 CRD 字段要从 `.proto` 改起（带 `+cue-gen` 注释块），改完 `make gen-api` 和 `make gen-client`，否则生成物与 Go 类型漂移；
- 生成出的 CRD 清单不只给 Helm 装 CRD，还被 `api/kubernetes/crd_contract.go` 用 `//go:embed` 打进二进制，供控制面启动时做 CRD 版本 / 关键字段契约检查（见 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 的 CRD Version Gate）；
- 这套"proto → CRD → client"的形态与 Istio 同源，因此目录命名（`cue.yaml`、`kubetype-gen`、`preserveUnknownFields`）都带着 Istio 的痕迹。

<div style="text-align: center;">

![API 与代码生成链](./img/higress-codegen-chain.svg)

</div>

<p style="text-align: center;">图 1. API 与代码生成链：读法。</p>

## Source Layout

```
api/
  buf.yaml / buf.gen.yaml / protocol.yaml / cue.yaml / gen.sh
  networking/v1/{mcp_bridge.proto, http_2_rpc.proto} + 生成物
  extensions/v1alpha1/{wasmplugin.proto} + 生成物
  kubernetes/{crd_contract.go, crd_contract_test.go, customresourcedefinitions.gen.yaml}
  github.com/ gogoproto/ google/ istio.io/ k8s.io/   # 依赖 proto 的符号链接目录
client/
  Makefile
  pkg/{apis, applyconfiguration, clientset, listers, informers}
```

- `api/networking/v1/*.proto`：两个网络类 CRD 的 proto 与生成物成对出现（`*.pb.go`、`*_deepcopy.gen.go`、`*_json.gen.go`）。
- `api/extensions/v1alpha1/wasmplugin.proto`：WasmPlugin 的 proto 与生成物。
- `api/kubernetes/customresourcedefinitions.gen.yaml`：`cue-gen` 生成的 CRD 合集，内含全部 CRD 与其 `storage` 版本。
- `client/pkg/`：全部为生成代码（文件名统一 `.gen.go` 或目录式 `clientset` / `listers` / `informers`）。
- `api/github.com`、`google`、`istio.io` 等目录是公共 proto 的符号链接，原因写在 `buf.gen.yaml` 注释里："buf does not allow multi roots that are within each other; as a result, the common-protos folders are symlinked into the top level directory."

## Proto as Source of Truth

以 `mcp_bridge.proto` 为例，CRD 的 group / version / scope / subresource / 打印列等元数据全部写在 proto 注释的 `cue-gen` 标签里：

```proto
// +cue-gen:McpBridge:groupName:networking.higress.io
// +cue-gen:McpBridge:version:v1
// +cue-gen:McpBridge:storageVersion
// +cue-gen:McpBridge:annotations:helm.sh/resource-policy=keep
// +cue-gen:McpBridge:subresource:status
// +cue-gen:McpBridge:scope:Namespaced
// +cue-gen:McpBridge:resource:categories=higress-io,plural=mcpbridges
// +cue-gen:McpBridge:preserveUnknownFields:false
```

三个 CRD 的标签差异值得记住：

| CRD | group / version | scope | preserveUnknownFields / 特殊点 |
| --- | --- | --- | --- |
| `McpBridge` | `networking.higress.io` / `v1` | Namespaced | `preserveUnknownFields:false`（全字段受 schema 约束） |
| `Http2Rpc` | `networking.higress.io` / `v1` | Namespaced | `storageVersion`、`subresource:status` |
| `WasmPlugin` | `extensions.higress.io` / `v1alpha1` | Namespaced | `preserveUnknownFields:pluginConfig,defaultConfig,matchRules.[].config`（只有这三处开放自由 JSON），带 `printerColumn`（`Age`，JSONPath `.metadata.creationTimestamp`） |

三个 CRD 都带 `helm.sh/resource-policy=keep` 注解——Helm 卸载不会删除 CRD，这是升级/卸载时"CRD 还在但版本可能旧"现象的来源。`WasmPlugin` 的 `pluginConfig` 等字段开放未知字段，是插件配置能自由扩展的前提。

## Generation Chain

`api/gen.sh` 只有两步：

```bash
buf generate \
    --path networking \
    --path extensions

cue-gen -verbose -f=./cue.yaml -crd=true
```

### Step 1: buf generate

`api/buf.gen.yaml` 配置四个 protoc 插件，全部输出到当前目录（`.`, `paths=source_relative`）：

| 插件 | 产物 |
| --- | --- |
| `go` | `*.pb.go`（消息类型） |
| `go-grpc` | gRPC 桩（本仓 CRD 类型无 service，实际不产生额外文件） |
| `golang-deepcopy` | `*_deepcopy.gen.go` |
| `golang-jsonshim` | `*_json.gen.go`（Kubernetes JSON 序列化） |

`api/buf.yaml` 是 buf 的 lint 规则：`BASIC` 加 `allow_comment_ignores`，但把 `FIELD_LOWER_SNAKE_CASE` 与 `PACKAGE_DIRECTORY_MATCH` 排除——proto 字段沿用 Istio 风格的 camelCase / 目录布局，不按 buf 默认修正。

`api/protocol.yaml` 里的 `protoc.version: 3.6.1` 带注释说明"容器里用 `--protoc-bin-path=/usr/bin/protoc`，这个版本号会被忽略"，改它不会切 protoc 版本。

### Step 2: cue-gen 生成 CRD

`api/cue.yaml` 指定 module、OpenAPI 自包含（`selfContained: true`）、过滤 `min.*|max.*` 字段，扫描目录 `networking/v1` 与 `extensions/v1alpha1`（`mode: perFile`），并定义了 `all.oapiFilename: higress.gen.json`。不过 `api/gen.sh` 实际只执行 `cue-gen -verbose -f=./cue.yaml -crd=true`，没有传 OpenAPI 输出相关开关，仓库内也不存在 `higress.gen.json` 的引用点或生成物；所以在 v2.2.5 的 `make gen-api` 链路里，`all` 段是**未被消费的配置**，真正产出的是 `api/kubernetes/customresourcedefinitions.gen.yaml`。

### Step 3: client 生成

`client/Makefile` 的 `generate-k8s-client` 是标准的 Kubernetes code-generator 流水线。输入包固定为两个：

```make
kube_source_packages = ... github.com/alibaba/higress/v2/api/networking/v1, \
	github.com/alibaba/higress/v2/api/extensions/v1alpha1
```

依次执行：

| 生成器 | 命令 | 产物目录 |
| --- | --- | --- |
| `kubetype-gen` | `KUBETYPE_GOLANG_PROTOBUF=true kubetype-gen --input-dirs $(kube_source_packages) --output-package ...` | `client/pkg/apis/{networking/v1,extensions/v1alpha1}`（带 kubetype 标签的封装类型） |
| `deepcopy-gen` | `--input-dirs $(kube_api_packages) -O zz_generated.deepcopy` | `DeepCopy` 方法 |
| `applyconfiguration-gen` | `--input-dirs $(kube_api_packages),k8s.io/apimachinery/pkg/apis/meta/v1 --output-package ...` | `client/pkg/applyconfiguration/...`（SSA 的 apply configuration，注释说明需要额外带上 metav1 才能生成） |
| `client-gen` | `--clientset-name versioned --input-base "" --input $(kube_api_packages) ... --apply-configuration-package ...` | `client/pkg/clientset/versioned`（含 `fake`、`scheme`、`typed`） |
| `lister-gen` | `--input-dirs $(kube_api_packages) --output-package ...` | `client/pkg/listers/...` |
| `informer-gen` | `--versioned-clientset-package $(kube_clientset_package)/versioned --listers-package ...` | `client/pkg/informers/externalversions/...` |

两个工程细节：在构建容器里（`IN_BUILD_CONTAINER=1`）生成器会把代码写进 `$GOPATH/src/github.com/alibaba/higress/v2/client/pkg/`，因此 `move_generated` 负责拷回并清掉 GOPATH 下的副本；`rename_generated_files` 把所有非 `doc.go`、非 `*.gen.go` 的 `.go` 重命名为 `*.gen.go`，让生成物在仓库里一眼可辨。

`kubetype-gen` 在 v2.2.5 生成的顶层封装类型一共 6 个，正好对应三个 CRD 及其 List，每个包固定是 `doc.go` + `register.gen.go` + `types.gen.go` + `zz_generated.deepcopy.gen.go` 四个文件：

| 包 | 生成类型 |
| --- | --- |
| `client/pkg/apis/extensions/v1alpha1` | `WasmPlugin`、`WasmPluginList` |
| `client/pkg/apis/networking/v1` | `Http2Rpc`、`Http2RpcList`、`McpBridge`、`McpBridgeList` |

顶层 Makefile 的入口：`gen-api: prebuild` 进入 `api/` 执行 `./gen.sh`（`prebuild` 会同步 submodule，`cue-gen` 的公共 proto 来自 `external/api/common-protos`）；`gen-client: gen-api` 进入 `client/` 执行 `make generate-k8s-client`。

### Step 4: 分发到 Helm

`Makefile.core.mk` 的 `pre-install` 与 `helm-push` 都有一行：

```make
cp api/kubernetes/customresourcedefinitions.gen.yaml helm/core/crds
```

即 Helm chart 里的 CRD 是构建/发布前从 `api/kubernetes/` 拷进去的生成物，**不要在 `helm/core/crds/` 手改**。同目录还有 `customresourcedefinitions.gen_lt1.16.yaml`（按文件名推断是 Kubernetes < 1.16 的旧版变体），但当前 `helm/`、`Makefile.core.mk` 与 `tools/` 里没有任何引用它，属历史遗留文件。

## CRD Contract

`api/kubernetes/crd_contract.go` 把生成的 CRD 清单嵌进 Go 包，供控制面读取"这个 build 期望的 CRD 契约"：

```go
//go:embed customresourcedefinitions.gen.yaml
var customResourceDefinitionsYAML embed.FS

type CRDContract struct {
	Name            string
	ExpectedVersion string
}
```

解析过程用 `utilyaml.NewYAMLOrJSONDecoder` 逐文档解码为 `apiextensionsv1.CustomResourceDefinition`，找出 `Spec.Versions[i].Storage == true` 的那一版作为 `ExpectedVersion`，同时把该版的 `OpenAPIV3Schema` 缓存到 `LoadCRDStorageSchemas()` 返回的 map（storage 版本无 schema 时 map 里值为 nil）。结果用 `sync.Once` 缓存，`LoadCRDContracts()` / `LoadCRDStorageSchemas()` 任一个第一次调用都会触发加载。单测是 `api/kubernetes/crd_contract_test.go` 的 `TestLoadCRDContracts`。

消费方是 `pkg/kube/crd_version.go`：`CheckCRDVersions(ctx, config)` 把契约与集群里实际 CRD 对比，产出 warning 列表。具体检查项（缺失、无 storage 版本、storage 版本不符、无 schema、缺失关键字段）与 `criticalCRDFieldPaths` / `optionalCRDFieldPaths` 的维护契约在 [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md) 展开。

## Pitfalls

| 坑 | 原因 |
| --- | --- |
| 只在 `helm/core/crds/` 改了 CRD | 会在下次 `pre-install` / `helm-push` 被 `api/kubernetes/customresourcedefinitions.gen.yaml` 覆盖；改 proto 再 `make gen-api` |
| 改了 `.proto` 没跑 `gen-client` | `api/` 的 Go 类型变了但 `client/pkg/**` 仍是旧结构，compile 失败或行为不一致 |
| `WasmPlugin` 自定义字段被 CRD 裁剪 | 只有 `pluginConfig` / `defaultConfig` / `matchRules.[].config` 在 `preserveUnknownFields` 列表里，其它字段受 schema 约束 |
| 卸载后 CRD 删不掉 / 重新装版本不匹配 | 三个 CRD 都带 `helm.sh/resource-policy=keep`，Helm 不会删；升级脚本要单独处理 CRD 更新 |
| 在容器外跑 `gen-client` 生成物落错位置 | 生成器依赖 GOPATH；容器外 `move_generated` 为空，输出位置取决于本机 GOPATH 设置 |
| `cue-gen` 找不到公共 proto | `gen-api` 依赖 `prebuild` 拉取 submodule，`cue-gen -paths=./external/api/common-protos` 的 proto 不在仓库里 |

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`<higress-2.2.5>/api/`（含 `gen.sh`、`cue.yaml`、`buf.gen.yaml`）、`client/Makefile`、`client/pkg/apis/`、`Makefile.core.mk`、`helm/core/crds/`。
- 生成器行为按 Makefile 与 `gen.sh` 原文记录；未实际执行生成（需要 buf / cue-gen / code-generator 工具链与 submodule）。

### Disproved Claims

- ❌ "CRD 的 YAML 是手写的、proto 只是文档"——`cue-gen` 从 `.proto` 的 `+cue-gen` 标签生成 `customresourcedefinitions.gen.yaml`，且 `.proto` 是唯一被 `gen-client` 扫描的类型源。
- ❌ "Helm 的 CRD 目录是独立维护的"——`pre-install` / `helm-push` 都从 `api/kubernetes/customresourcedefinitions.gen.yaml` 拷贝。
- ❌ "`WasmPlugin` 全字段都开放未知字段"——`preserveUnknownFields` 只列了 `pluginConfig,defaultConfig,matchRules.[].config` 三个路径。
- ❌ "三个 CRD 卸载时会被 Helm 一起删除"——三个都有 `helm.sh/resource-policy=keep`。
- ❌ "`api/protocol.yaml` 的 protoc 版本控制实际使用的 protoc"——注释明说容器里用 `--protoc-bin-path=/usr/bin/protoc`，该字段被忽略。

## Unverified

- 未实际执行 `make gen-api` / `make gen-client`（本机无 buf / cue-gen / code-generator 工具链与子模块），生成器命令与参数只按 Makefile、`api/gen.sh` 与 `client/Makefile` 原文抄录；`cue.yaml` 的 `all.oapiFilename` 已确认在本仓生成脚本中无消费点，但 `cue-gen` 在未显式执行 OpenAPI 模式时内部是否仍读取该字段未实测。
- `helm/core/crds/customresourcedefinitions.gen_lt1.16.yaml` 的来源与是否仍被外部脚本消费未核实，只确认当前仓库内无引用。
- `api/github.com`、`google`、`istio.io` 等目录下的符号链接目标未逐一核对（依赖 submodule 内容）。

## Links

- [Config Pipeline](/docs/CS/Framework/Higress/Config_Pipeline.md)
- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [Build and Release](/docs/CS/Framework/Higress/Build_and_Release.md)
- [Source Map](/docs/CS/Framework/Higress/Source_Map.md)
- [Plugin Loading](/docs/CS/Framework/Higress/Plugin_Loading.md)
- [Service Discovery](/docs/CS/Framework/Higress/Service_Discovery.md)

## References

- [Higress CRD 与 API 说明](https://higress.ai/docs/latest/user/configmap/)
- [Kubernetes Code Generators](https://github.com/kubernetes/code-generator)
- [Buf 官方文档](https://buf.build/docs/)
- [Istio cue-gen](https://github.com/istio/tools/tree/master/cmd/cue-gen)