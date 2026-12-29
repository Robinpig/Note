## Introduction

Higress 的构建面比"一个 Go 二进制"复杂得多：最终用户拿到的东西至少有五种——`higress`（controller 二进制）、`pilot`（Istio fork 的 discovery 镜像）、`gateway`（Envoy fork + `golang-filter.so` 的 proxyv2 镜像）、Helm chart（`higress-core` 与 umbrella `higress`）、`hgctl`（独立 Go module）、以及几十个 Wasm 插件镜像与一份插件发布快照。它们不是由一条 `make` 串起来的，而是按"是否 fork 了上游 C++/Istio 代码"拆成多条构建线：

- **主仓 Go 代码**（`cmd/higress`、`pkg/`、`hgctl/`）：本机 `go build` 即可；
- **Istio fork**（`istio/istio` 等 submodule）：走 fork 自己的 `make build-linux`，用 `higress-registry…/build-tools` 容器；
- **Envoy fork + proxy**（`envoy/*`、`istio/proxy` submodule）：先打 `build-envoy.patch`，再用 `build-tools-proxy` 容器；
- **Wasm 插件**：按语言分 `wasm-go` / `wasm-cpp` / `wasm-rust` / `wasm-assemblyscript`，批构建以 `plugins/release/catalog.json` 为准。

这一页按源码（`Makefile`、`Makefile.core.mk`、`docker/`、`tools/hack/`、`plugins/release/`、`.github/workflows/`）整理每条线的入口、产物和踩坑点。v2.2.5 的版本号在三处体现：根目录 `VERSION` 文件是 `v2.2.5`，`helm/higress/Chart.yaml` 的 `appVersion` / `version` 与 `higress-core` 依赖版本都是 `2.2.5`，默认镜像 tag 通过 `setup_env.sh` 的 `IMAGE_VERSION`（有默认值，可被 `TAG` 等覆盖）与 `HUB` 拼接。

<div style="text-align: center;">

![构建与发布链](./img/higress-build-release.svg)

</div>

<p style="text-align: center;">图 1. 构建与发布链：读法。</p>

## Makefile Skeleton

根 `Makefile` 来自 `istio/common-files`（文件头有 "DO NOT EDIT" 警告），默认 `BUILD_WITH_CONTAINER ?= 0`：

- 非容器模式：`$(shell $(shell pwd)/tools/hack/setup_env.sh envfile > out/.env)` 生成 `out/.env` 再 `include`，然后 `include Makefile.core.mk`；`out/.env` 里有 `TARGET_OUT`、`TARGET_OUT_LINUX`、`AMD64_OUT_LINUX`、`ARM64_OUT_LINUX`、默认 `IMG`（`${HUB:-higress-registry.cn-hangzhou.cr.aliyuncs.com/higress}/${IMAGE_NAME}:${IMAGE_VERSION}`）等变量。
- 容器模式（`BUILD_WITH_CONTAINER=1`）：所有目标都经 `tools/hack/run.sh` 在构建容器里执行；`build-pilot`、`build-envoy` 等脚本内部会再设 `BUILD_WITH_CONTAINER=1` 调 fork 仓库的 make。

`Makefile.core.mk` 的 `prebuild` 依赖 `submodule`，随后 `tools/hack/prebuild.sh` 做两件事：

```bash
for repo in ${envoy_repos[@]}; do
    if [ -e external/$repo ];then continue; fi
    cp -RP envoy/$repo external/$repo
    ...
done
# istio_repos=("api" "client-go" "pkg" "istio" "proxy") 同理
go mod tidy
```

注意两个事实：它固定 `GO_VERSION=1.24`；`external/<repo>` **已存在就跳过**，所以更新子模块后不会自动刷新 `external/`，需要用 `clean-gateway` / `clean-istio` 清掉再 `prebuild`。子模块清单见 `.gitmodules`：

| 子模块路径 | 上游 | 分支 |
| --- | --- | --- |
| `istio/api` | `higress-group/api` | `istio-1.27` |
| `istio/istio` | `higress-group/istio` | `istio-1.27` |
| `istio/client-go` | `higress-group/client-go` | `istio-1.27` |
| `istio/pkg` | `higress-group/pkg` | `istio-1.19` |
| `istio/proxy` | `higress-group/proxy` | `envoy-1.36` |
| `envoy/go-control-plane` | `higress-group/go-control-plane` | `envoy-1.36` |
| `envoy/envoy` | `higress-group/envoy` | `envoy-1.36` |

## Build Targets

| 目标 | 脚本 / 命令要点 | 产物 |
| --- | --- | --- |
| `build` / `build-linux` | `BUILD_ALL ?= true`：一次编全部二进制；否则 `GOPROXY=… GOOS=linux GOARCH=$(GOARCH_LOCAL) LDFLAGS=$(RELEASE_LDFLAGS) tools/hack/gobuild.sh $(OUT_LINUX)/ -tags= $(bin)`，`HIGRESS_BINARIES=./cmd/higress` | `out/linux_<arch>/higress` |
| `build-hgctl` / `build-linux-hgctl` / `build-hgctl-multiarch` / `build-hgctl-macos-{arm64,amd64}` | 同构，`HGCTL_BINARIES=./cmd/hgctl`，在 `hgctl/` 下构建 | 各平台 `hgctl` |
| `build-pilot` | `TARGET_ARCH=amd64/arm64 ./tools/hack/build-istio-pilot.sh`；进入 `external/istio` 清 `out/linux_${TARGET_ARCH}`，`BUILD_WITH_CONTAINER=1 BUILD_TOOLS_IMG=…/build-tools:release-1.19-… make build-linux` | Istio fork 的 pilot 二进制，供 `docker.pilot` 镜像使用 |
| `build-pilot-local` | 同上但只编 `TARGET_ARCH` 指定架构 | 本地单架构 pilot |
| `build-istio` | `buildx-prepare` 后 `DOCKER_TARGETS="docker.pilot" IMG_URL="${IMG_URL}" ./tools/hack/build-istio-image.sh docker.buildx` | 多架构 pilot 镜像 |
| `build-golang-filter`（及 `-amd64` / `-arm64`） | `TARGET_ARCH=… ./tools/hack/build-golang-filters.sh`：`cd plugins/golang-filter` 后 `GOARCH=${TARGET_ARCH} make build`，再把 `golang-filter_${TARGET_ARCH}.so` 拷到 `OUTPUT_PACKAGE_DIR`（缺省 `../../external/package/`，即仓根 `external/package/`） | `golang-filter.so`（打进 gateway 镜像） |
| `build-gateway` | `buildx-prepare` + `build-golang-filter`；对 amd64/arm64 各 `DOCKER_TARGETS="docker.proxyv2" … build-istio-image.sh init`，再 `docker.buildx` | 多架构 `gateway`（proxyv2）镜像 |
| `build-gateway-local` | 依 `TARGET_ARCH` 编对应架构 golang-filter，再 `DOCKER_TARGETS="docker.proxyv2" … build-istio-image.sh docker` | 本地单架构 gateway 镜像 |
| `build-envoy` | `tools/hack/build-envoy.sh`：先 `source setup-istio-env.sh` 并要求系统有 `patch`；对 `external/proxy` 先 `patch -p1 < build-envoy.patch`（`--dry-run` 成功才打，反向 `-R --dry-run` 成功则提示已打，否则报错退出）；随后以 `BUILD_WITH_CONTAINER=1`、`BUILD_ENVOY_BINARY_ONLY=1`、`IMG=${BUILD_TOOLS_IMG}`（缺省 `higress-registry.cn-hangzhou.cr.aliyuncs.com/higress/build-tools-proxy:master-eebcdda8856e2d4f528991d27d4808880cce4c52`）在容器里 `make test_release`，并 bind mount `external/package` 与 `external/envoy`；依赖 `ENVOY_PACKAGE_URL_PATTERN`，`Makefile.core.mk` 中 `export ENVOY_PACKAGE_URL_PATTERN?=https://github.com/higress-group/proxy/releases/download/v2.2.5/envoy-symbol-ARCH.tar.gz`；`tools/hack/setup-istio-env.sh` 用 `${ENVOY_PACKAGE_URL_PATTERN/ARCH/${TARGET_ARCH}}` 生成 `ISTIO_ENVOY_LINUX_RELEASE_URL`（`TARGET_ARCH` 缺省 `amd64`），`build-istio-image.sh` 再把该 URL 作为环境变量传给 `make`，同时以 `DOCKER_ARCHITECTURES="linux/${TARGET_ARCH}"` 限定单架构、从 `IMG_URL` 解析 `HUB`/`TAG`（缺省 `TAG=latest`） | 带 Higress 补丁的 Envoy 二进制 |
| `build-wasmplugins` / `build-mcp-server-wasmplugin` | `tools/hack/build-wasm-plugins.sh`（按 `PLUGIN_TYPE` 分派 Go/C++/Rust，Go 批构建读 `plugins/release/catalog.json` 的 `releaseEligible` 条目） | 各插件 `plugin.wasm` |
| `docker-build` / `docker-build-amd64` | `include docker/docker.mk`：`docker-build: clean-higress docker.higress`，注释原文 **"Build and push docker images to registry defined by $HUB and $TAG"** | 构建并推送 `higress` 镜像 |
| `docker-buildx-push` | `clean-env docker.higress-buildx`（amd64 + arm64 两个 `OUT_LINUX` 产物） | 构建并推送多架构 `higress` 镜像 |
| `gen-api` / `gen-client` | 见 [API and Codegen](/docs/CS/Framework/Higress/API_and_Codegen.md) | CRD YAML + `client/pkg/**` |
| `pre-install` | `cp api/kubernetes/customresourcedefinitions.gen.yaml helm/core/crds` | chart 的 CRD 快照 |
| `install` / `install-dev` / `install-dev-gateway-api` / `install-dev-inference-extension` / `install-dev-wasmplugin` | `helm install higress helm/core -n <ns> --create-namespace --set …`（见下） | kind/dev 集群安装 |
| `uninstall` / `upgrade` | `helm uninstall higress -n higress-system`；`upgrade` 先在 `helm/higress` 下 `helm dependency build` 再 `helm upgrade` | 升级本地 chart |
| `helm-push` | 拷 CRD 后 `cd helm; tar -zcf higress.tgz higress; helm push higress.tgz "oci://$(CHARTS)"`；`Makefile.core.mk` 默认 `CHARTS ?= higress-registry.cn-hangzhou.cr.aliyuncs.com/charts` | 推送 chart 到 OCI registry |

### 镜像细节：`docker/Dockerfile.higress`

```dockerfile
ARG BASE_DISTRIBUTION=debug
ARG BASE_VERSION=latest
ARG HUB=higress-registry.cn-hangzhou.cr.aliyuncs.com/higress
ARG TARGETARCH
FROM ${HUB}/base:${BASE_VERSION}-${TARGETARCH}
COPY ${TARGETARCH}/higress /usr/local/bin/higress
USER 1337:1337
ENTRYPOINT ["/usr/local/bin/higress"]
```

即 `higress` 镜像只把 `out/linux_<arch>/higress` 塞进 `base` 镜像（`BASE_VERSION` 由 `HIGRESS_BASE_VERSION` 传入），两个容器（`higress-core` 与 `discovery`）跑同一个二进制不同子命令（`serve` / `discovery`）。`gateway` 镜像则来自 Istio fork 的 `docker.proxyv2` 目标，`pilot` 来自 `docker.pilot`。

### 开发安装的 `--set` 清单

`install-dev*` 不是"官方安装"，而是 CI/e2e 用的固定组合，源码可直接抄：

| 目标 | 关键 `--set` |
| --- | --- |
| `install-dev` | `controller.tag=$(TAG)`、`gateway.replicas=1`、`pilot.tag=$(TEST_ISTIO_IMAGE_TAG)`、`gateway.tag=$(ENVOY_LATEST_IMAGE_TAG)`、`global.local=true` |
| `install-dev-gateway-api` | 同上 + `pilot.tag=$(TAG)`（本地构建的 pilot）+ **`global.enableGatewayAPIDeploymentController=true`** + `gateway.service.type=$(GATEWAY_API_GATEWAY_SERVICE_TYPE)`，装在 `$(GATEWAY_API_TEST_NAMESPACE)` |
| `install-dev-inference-extension` | `gateway.replicas=1`、`pilot.tag=$(TAG)`、`gateway.tag=$(INFERENCE_EXTENSION_GATEWAY_IMAGE_TAG)`、`global.local=true`、`global.enableInferenceExtension=true`、`gateway.service.type=$(INFERENCE_EXTENSION_GATEWAY_SERVICE_TYPE)` |
| `install-dev-wasmplugin` | 依赖 `build-wasmplugins`；`global.local=true`、**`global.volumeWasmPlugins=true`**、**`global.onlyPushRouteCluster=false`**（让 e2e 的 WasmPlugin 走卷挂载本地插件、并推全量路由集群） |

这张表的语义是提醒排障者：`install-dev-gateway-api` 里打开的 Deployment 控制器只是在测试集群里"强制走上游模型"的开关，不代表 v2.2.5 的 Helm 默认值（`helm/core/values.yaml` 默认仍是 `false`）。

## CI and Release Workflows

`.github/workflows/` 里共 29 条工作流，按职责可归成五组：

| 组 | 工作流（文件名） | 关键动作 |
| --- | --- | --- |
| 常规构建与测试 | `build-and-test.yaml`、`build-and-test-plugin.yaml`、`wasm-plugin-unit-test.yml`、`check-golang-filter-envoy-sync.yaml`、`license-checker.yaml`、`codeql-analysis.yaml`、`helm-docs.yaml` | `build-and-test` 在 push main / PR 上触发，jobs 为 `lint`、`coverage-test`、`hgctl-test`、`plugin-release-tool-test`、`build`、`gateway-conformance-test` 六个，分别跑 `lint.vet`、`go.test.coverage`、`go.test.hgctl`、`go.test.plugin-release`、`make build` 与 Gateway API conformance（`HIGRESS_TEST_IMAGE_TAG` 取 PR head sha 或当前 sha）；`check-golang-filter-envoy-sync` 调 `tools/hack/check-golang-filter-envoy-sync.sh` 检查 Go filter 与 Envoy 侧是否对齐 |
| 主镜像发布 | `build-image-and-push.yaml`、`build-and-push-plugin-server-image.yml`、`build-and-push-wasm-plugin-image.yaml`、`build-plugin-server-from-snapshot.yaml`、`recover-gateway-release-images.yaml`、`emergency-overwrite-plugin-tag.yaml` | `build-image-and-push` 在 `v*.*.*` tag 触发，jobs 为 `build-controller-image`、`build-pilot-image`、`build-gateway-image`；构建 controller / pilot / gateway / plugin-server 等镜像；脚本里有"stable tag 不可变"的校验逻辑（staging 标签 → 校验 descriptor → `imagetools create` 提升为正式 tag，不匹配直接失败；401/403 鉴权失败被当作失败而不是"tag 不存在"） |
| hgctl 发布 | `release-hgctl.yaml` | tag 触发，jobs 为 `release-hgctl`、`release-hgctl-macos-arm64`、`release-hgctl-macos-amd64`，调 `make build-hgctl-multiarch`、`build-hgctl-macos-arm64`、`build-hgctl-macos-amd64` 后挂到 GitHub Release |
| CRD 发布与同步 | `release-crd.yaml`、`sync-crds.yaml` | tag 触发发布 CRD；PR/push 时把 CRD 同步进 Helm chart |
| 插件不可变发布流水线 | `prepare-plugin-release.yaml`、`promote-plugin-release.yaml`、`trigger-plugin-release.yaml`、`validate-plugin-preparation-pr.yaml`、`authorize-higress-release-tag.yaml` | `workflow_dispatch` 手工发起：prepare 阶段用 `oras push` 把每个插件的 `plugin.wasm` + `config.json` 推成带摘要的暂存标签、扫描公开 registry 冲突、生成计划；promote 阶段校验快照后把版本 tag 与 `latest` 提升（对历史无注解 `latest` 提供 adopt-legacy 桥接）；所有公开 tag 都被当作不可变对象，冲突即失败 |
| 其他 | `generate-release-notes.yaml`、`deploy-to-oss.yaml`、`deploy-standalone-to-oss.yaml`、`dispatch-standalone-release.yaml`、`sync.yml`、`sync-skills-to-oss.yaml`、`translate-*.yaml` | 文档站/独立部署资源/技能包同步与发布说明 |

## Plugin Release Pipeline

Wasm 插件发布是仓库内唯一自成体系的"证据链"：

- **`plugins/release/catalog.json`**：`schemaVersion: 1`，`registry: higress-registry.cn-hangzhou.cr.aliyuncs.com`；`plugins` 数组实测 **54** 个插件（53 个 Go + 1 个 Rust），其中 `releaseEligible: true` 的 **44** 个（43 Go + 1 Rust），其余 10 个不进发布批构建；`consoleMarketplace` 下 `requiredForStable: true` 与 `bundles`（每个插件的 spec.yaml / README.md / README_EN.md 的 `sourcePath`、`targetPath`、`sha256`；来源分两类——`higress-group/higress-console` 固定 `sourceCommit`，或本仓 `higress-group/higress` 的 `plugins/release/console/<name>/` 与 `plugins/wasm-go/extensions/<name>/`）。`bundles` 实测 **43** 个条目，是"插件市场"的真实清单来源。
- **`plugins/release/{snapshots,evidence,plans,bootstrap-evidence,console-recovery}/<version>.json`**：`2.2.4.json` / `2.2.5.json` 各一份快照、证据、计划；`evidence/2.2.5.json` 顶层只有 `plugins` 一个键（快照与证据都以插件条目为单位）；`bootstrap-evidence/2.2.5.json` 里能看到内置插件（如 `ai-endpoint-picker:2.0.1`）的启动引导证据。`console/` 下是 9 个"console 来源但 spec 在本仓"的插件资料（`ai-context-limit`、`ai-endpoint-picker`、`gw-error-format`、`hmac-auth-apisix`、`json-converter`、`log-request-response`、`mcp-router`、`nginx-rewrite-compatible`、`response-cache`）。
- **`tools/plugin-release`**：独立的 Go 工具（单测入口 `make go.test.plugin-release`），配合 `prepare-plugin-release.yaml` / `promote-plugin-release.yaml` 做快照、摘要校验与发布计划。`main.go` 的子命令表共 13 个：`validate-catalog`、`validate-console-recovery`、`capture-bootstrap-evidence`、`bootstrap-snapshot`、`plan`、`apply-plan`、`render-snapshot`、`migration-preflight`、`verify-snapshot`、`verify-pulled-plugin`、`append-emergency-lineage`、`semver-compare`、`emergency-input-hash`。`model.go` 定义三类 JSON：`catalogSchemaVersion` / `planSchemaVersion` / `snapshotSchemaVersion` 均为 1；`Catalog` 含 `registry`、`consoleMarketplace{requiredForStable,bundles}`、`sharedInputGroups`、`consumerInventories`、`plugins[]`（每项 `logicalId` / `implementation` / `sourceDir` / `image` / `releaseEligible` / `artifactInputs` / `consumers{console,pluginServer}`，可选 `unmanagedReason`）；`Plan` 含 `gatewayVersion` / `sourceCommit` / `baseCommit` / `previousRelease` / `catalogSha256` / `planId` / `plugins[]` / `deferred[]`；`Snapshot` 在 plan 基础上再加每插件的 `version` / `ociRef` / `digest` / `inputHash` / `candidateRef` / `provenanceMode`。
- **44 与 43 的精确差额**：`catalog.json` 里 `releaseEligible=true` 的 44 个插件中，只有 **`replay-protection`** 未进入 `snapshots/2.2.5.json` 的 43 项；`plans/2.2.5.json` 的 `deferred` 明确记录 `{"logicalId":"replay-protection","version":"1.0.0-alpha","reason":"alpha-prerelease"}`。同版本 plan 的 `plugins[]` 只列相对上一版发生变化的条目（实测只有 `mcp-server`），快照其余 42 项由 `previousRelease` 继承；因此“plan 条目数 ≠ 快照条目数”是正常结构，不是漏发。
- **构建侧**：`build-wasm-plugins.sh` 的 Go 分支只认 `catalog.json` 里 `implementation == "go" && releaseEligible == true` 的 `sourceDir`，确保"发布批构建集合"与"e2e 额外构建集合"分开；prepare 工作流对 Go 用 `make -C plugins/wasm-go PLUGIN_NAME=… build`、对 Rust 用 `make -C plugins/wasm-rust PLUGIN_NAME=… test build`。

### Plan 的差异与版本判定

`tools/plugin-release/commands.go` 的 `buildPlan` 是整条流水线的决策核心，行为可以逐条还原：

- **输入**：`gatewayVersion`（必须 SemVer）、`targetRef`（解析成 commit）、`previous` 快照、可选 `base`、可选 `overrides`。普通托管发布不允许传 `--base`，只有 `provenanceMode == "bootstrap-public"` 的上一版快照才强制要求一个精确的 40 位 `--base` 对比 commit；没有 `previous` 直接报错，要求先用 `bootstrap-snapshot` 导入已审阅的公开基线（`bootstrap` 从不重建既有公开 tag）。
- **变更检测**：`changedPaths` 是 `git diff --name-only --diff-filter=ACDMRTUXB base target` 排序后的列表；逐插件看 `artifactInputs`（glob，`/**` 按前缀匹配）与 `sharedInputGroups` 是否命中，命中后再用 `isDocumentationPath` 排除 `.md`、`README*`、`VERSION` 和路径里的 `/design/`。`VERSION` 单独按 `path == sourceDir+"/VERSION"` 判断，不靠 glob。
- **版本重述特例**：托管快照上 `VERSION` 只改了文本、且当前值恰好等于上一版快照已记录的版本时，这次纯 `VERSION` 改动视为准备流程自身的记账，不触发重发；手工改成不同版本或 bootstrap 基线仍保持历史行为。新出现在 catalog、上一版快照里没有的插件则一律 `affected`。
- **alpha 延迟**：`isAlphaPrerelease` 只看 SemVer 预发布段的第一个 `-` 前标识符是否等于 `alpha`（命中 `1.0.0-alpha`、`1.0.0-alpha.1`）。这类插件写进 `plan.deferred`，reason 固定 `alpha-prerelease`，不生成 candidate、不移动公开 tag、不进快照。
- **版本递增**：`semver.go` 的 `nextVersion` 以上一版稳定版本为基准——当前 `VERSION` 是稳定版且大于上一版就用它；是预发布版但去掉预发布段后大于上一版，就提升为这个稳定版；否则把上一版 `patch` 加一。托管快照要求上一版必须是稳定版，否则报错；首次从带预发布公开基线引导时走 `nextBootstrapVersion`，把预发布基线直接提升为稳定版。`overrides` 只接受稳定 SemVer，且必须严格大于上一版。
- **输入哈希**：`inputHash` 枚举 `target` 提交的全部文件，用同一套 `pluginInputMatches` 选入（不受文档排除影响的共享组也会进入），按路径排序后对每个文件写 `path\0blobID\0`，最后追加 `VERSION\0<version>\0` 做 SHA-256；所以哈希绑定的是 Git blob 与目标版本，不是工作区文件 mtime。
- **计划指纹**：`planId = "sha256:" + canonicalObjectHash(plan, true)`，计算时清空 `planId` 字段自身，`plugins` 按 `logicalId` 排序、空列表序列化为 `[]`（避免工作流 jq 遍历 `.plugins[]` 时遇到 null）。

### 候选、预检与两道人审门

- **候选 OCI 格式**：prepare 的非 dry-run 步骤用 `oras push` 推一个两层 manifest——`config.json`（`{}`，2 字节）与 `plugin.wasm`，media type 分别是 `application/vnd.module.wasm.config.v1+json` 与 `application/vnd.module.wasm.content.layer.v1+wasm`，带 `org.opencontainers.image.{created,revision,version}` 与 `io.higress.plugin.input-hash` 四个 annotation。候选 tag 是 `candidates/<logicalId>:<planId 去掉 sha256: 的 hex><inputHash 去掉 sha256: 的 hex>`，两段定长 hex 拼接恰好不超过 OCI 128 字节 tag 限制，且由 planId + inputHash 共同寻址。
- **复用也要重编比对**：如果候选 tag 已存在，prepare 不会直接信任它，而是重新 `go test` + `make build`（Rust 为 `make test build`），拉取已发布 manifest 与 blobs，要求 manifest 的两层描述符与重新编译出的 `plugin.wasm` 的 sha256/size 完全一致、拉回的 `plugin.wasm` 用 `cmp -s` 与本地构建逐字节一致，再调 `verify-pulled-plugin` 校验 provenance 注解，任何一步失败都终止。
- **迁移预检**：`migrationPreflight` 先用上一版快照里一个可校准的公开 control tag 校准 registry 探测（要求解析出的 digest 等于快照记录值），只有显式 404 才回退到下一个候选 control tag；401/403 一律视为鉴权/配置错误而不是"不存在"。随后逐个检查 plan 里目标公开 tag 是否已被占用：若占用 digest 与本次 candidate evidence 相同则跳过，否则记为冲突条目；有 candidate evidence 时状态是 `blocked`，dry-run 没有 planned digest 时状态是 `suspected`。prepare 工作流在打开 PR 前就运行这一步，把 legacy 占用记录成审阅过的 exclusion，而不是等到 promote 批次硬失败。
- **工作流权限与门禁**：`prepare-plugin-release.yaml` 顶层只有 `contents: read`，`prepare` 不设 environment gate，理由写在注释里——candidate 发布到无公开解析的 `candidates/` 命名空间，真正的人审门是准备 PR 审阅；需要读取的 App 令牌与 registry 凭据必须放在仓库/组织级。`promote-plugin-release.yaml` 顶层只有 `contents: read` + `pull-requests: read`，所有 job 都没有写权限声明；`verify-and-promote` 校验 `source_commit` 是已合并进 `main` 的准备 PR 的 merge commit、且该 PR 带有 `release/<gateway_version>` 标签（且 `snapshot.sourceCommit` 是它的祖先），授权后按 digest 提升公开版本 tag；`latest` job `needs: verify-and-promote`、仅在非 dry-run 执行，并额外挂在受保护的 `plugin-release-production` environment 上，负责在完整批次验证通过后按串行的单调策略推进 `latest`，用 `plugin-release-batches:<snapshotSha256>` 完成标记保证重试幂等。
- **快照校验**：`verifySnapshotBindings` 重新检查 `schemaVersion` 与 catalog 哈希、`provenanceMode` 只能是 `candidate` / `bootstrap-public` / `mixed`、按 `sourceCommit` 重新从 git 读出 `VERSION` 独立计算 deferred 集合（防止快照夹带或漏掉 alpha 条目）、插件必须按 `logicalId` 排序且身份字段与 catalog 一致；`resolve` 模式下 `verifyOCI` 要求解析出的 digest 等于快照 digest，对 `candidate` 条目还要求 `revision` / `version` / `input-hash` 三个注解逐项匹配，历史 `public` 条目则只校验 digest（旧镜像本来就没有这些注解）。

## Pitfalls

| 坑 | 原因 |
| --- | --- |
| `make build` 以为会产出镜像 | `build` 只编主仓 `cmd/higress` 的 Go 二进制；镜像在各 `docker-*` / `build-gateway*` / `build-istio` 目标里 |
| 跑 `make docker-build` 直接把镜像推了 | 目标注释就写着 "Build and push docker images to registry defined by $HUB and $TAG"，不是本地构建；只想本地构建要直接用 `docker build` 或 `build-*-local` |
| 更新子模块后编译结果仍是旧的 | `prebuild.sh` 遇到已存在的 `external/<repo>` 直接 `continue`；需 `make clean-gateway clean-istio` 后再 `make prebuild` |
| `build-pilot` / `build-gateway` 在无 docker 环境报错 | 它们是 `BUILD_WITH_CONTAINER=1` + build-tools 镜像路径；本地单架构用 `build-pilot-local` / `build-gateway-local` |
| `build-envoy` 失败于 patch | 脚本要求外部 `patch` 命令；`build-envoy.patch` 已打过会走反向检查提示 "already patched"，其它失败说明 `external/proxy` 版本不对，先重新 `prebuild` |
| 改了 CRD proto 但 Helm 装的还是旧 CRD | 只有 `pre-install` / `helm-push` 时才把 `api/kubernetes/customresourcedefinitions.gen.yaml` 拷进 `helm/core/crds`，且 CRD 带 `helm.sh/resource-policy=keep`，升级不会自动替换集群内 CRD |
| `install-dev-gateway-api` 后以为默认开了 Deployment 控制器 | 该目标显式 `--set global.enableGatewayAPIDeploymentController=true`，仅测试集群行为 |
| `helm-push` 失败 / 找不到依赖 | `upgrade` 前需 `cd helm/higress && helm dependency build`；`helm-push` 推的是 `helm/higress.tgz` 到 `oci://$(CHARTS)`，不是 `helm/core` |
| 运行 `build-wasm-plugins.sh` 只编了一个 Go 插件 | 不指定 `PLUGIN_NAME` 时 Go 分支按 `catalog.json` 的 `releaseEligible` 批量构建；指定时只编那一个，`PLUGIN_TYPE` 空值等价 GO |

## Verification Protocol

### Sources and Verification Rules

- 源码基线：`<higress-2.2.5>` 的 `Makefile`、`Makefile.core.mk`、`VERSION`、`.gitmodules`、`docker/docker.mk`、`docker/Dockerfile.higress`、`tools/hack/{prebuild.sh,build-istio-pilot.sh,build-envoy.sh,setup_env.sh,build-wasm-plugins.sh}`、`plugins/release/catalog.json` 与目录清单、`tools/plugin-release/{commands.go,io.go,semver.go,migration.go}`、`.github/workflows/{prepare-plugin-release.yaml,promote-plugin-release.yaml}` 与目录清单。
- 所有目标命令、`--set` 参数、镜像 FROM、插件发布算法与 CI 行为均来自原文摘录；除 prepare / promote 两条插件发布工作流外，其余工作流只读了筛选出的关键行，未逐行读全部 YAML。

### Disproved Claims

- ❌ "`make build` 会构建出 pilot / gateway / Envoy 镜像"——`build` 只编 `cmd/higress`；pilot、gateway、Envoy 各有独立脚本与 build-tools 镜像。
- ❌ "`make docker-build` 只构建不推送"——注释明确 "Build and push docker images to registry defined by $HUB and $TAG"。
- ❌ "`prebuild` 每次都会同步子模块到 `external/`"——`external/<repo>` 存在就跳过；子模块更新后需手动清理。
- ❌ "`build-envoy.sh` 在主仓直接编译 Envoy"——它进入 `external/proxy` 打 `build-envoy.patch` 后用 `build-tools-proxy` 镜像构建，主仓只维护补丁文件。
- ❌ "`install-dev-gateway-api` 代表 Helm 默认开 Gateway API Deployment 控制器"——只是该目标显式传 `--set global.enableGatewayAPIDeploymentController=true`；chart 默认 `false`。
- ❌ "`gen-api` 会同步更新 Helm 里的 CRD"——拷贝发生在 `pre-install` / `helm-push`，且集群 CRD 因 `resource-policy=keep` 不会随 Helm 升级被替换。
- ❌ "插件发布就是 `docker push` 一个新 tag"——走 prepare / promote 两段式：`oras push` 到暂存标签、摘要与快照校验、扫描公开 tag 冲突后提升，公开 tag 视为不可变。
- ❌ "`build-gateway-local` 也会出多架构镜像"——`build-gateway` 才做 amd64/arm64 init + buildx；local 只按 `TARGET_ARCH` 单架构 docker build。

## Unverified

- 插件发布流水线的 `plan` 差异规则、版本递增、输入哈希、候选 OCI 两层格式、候选复用重编比对、`migration-preflight` 探测校准与 `verify-snapshot` 的 digest/注解校验已逐段核对；其余工作流（尤其是 `emergency-overwrite-plugin-tag.yaml`、`authorize-higress-release-tag.yaml`、`build-image-and-push.yaml`、`release-hgctl.yaml`）的 `if:` 条件、密钥与权限块未逐行通读。
- `tools/plugin-release` 的 `render-snapshot`、`bootstrap-snapshot`、`capture-bootstrap-evidence` 与 `verify-pulled-plugin` 内部细节只读了部分逻辑，`promote` 的 `latest` 单调性检查具体实现（含历史 `latest` 例外分支）未逐行展开；本页只记录其批次预检、环境门禁与完成标记的源码注释与调用结构。

## Links

- [Higress](/docs/CS/Framework/Higress/Higress.md)
- [API and Codegen](/docs/CS/Framework/Higress/API_and_Codegen.md)
- [Testing](/docs/CS/Framework/Higress/Testing.md)
- [hgctl](/docs/CS/Framework/Higress/hgctl.md)
- [Plugin System](/docs/CS/Framework/Higress/Plugin.md)
- [Deployment and Ops](/docs/CS/Framework/Higress/Deployment_and_Ops.md)

## References

- [Higress 贡献指南](https://github.com/alibaba/higress/blob/main/CONTRIBUTING_CN.md)
- [Higress 本地编译与调试](https://higress.ai/docs/latest/developer/)
- [Release hgctl to GitHub 工作流](https://github.com/alibaba/higress/blob/main/.github/workflows/release-hgctl.yaml)
- [Gateway API 插件与镜像发布机制](https://higress.ai/docs/latest/plugins/)