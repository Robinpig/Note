## Introduction

`docker buildx` 是 BuildKit 的 CLI 前端插件。它保留 `docker build` 的参数习惯，但多出“**builder 实例**”这一层抽象：每个 builder 对应一个（或一组）BuildKit 实例，可以跑在本地容器、Kubernetes、已有 `buildkitd` 或托管云上，有自己的缓存、并发、驱动配置与版本。

buildx 值得单独拆一页的原因，是很多问题并不在 Dockerfile 语法，而在四层边界上：

- **builder 生命周期**：`create` 只是登记实例，`bootstrap` 才把容器/工作负载拉起来；升级 buildx 插件不会自动升级已有 builder 的 BuildKit 镜像。
- **客户端与 BuildKit 的会话**：构建上下文、registry 凭据、secret、SSH agent 与输出目录通过 session 回调传递，不经过 daemon 的普通请求体。
- **求解与导出**：BuildKit 求解 LLB 后，由 exporter 决定产物落在 registry、本地镜像库、OCI layout、tar 还是目录。
- **缓存与证明**：cache-to/cache-from 管跨构建复用，provenance/SBOM 则是随镜像 index 附加的 attestation，不是镜像层里的文件。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）随附的 buildx 插件，BuildKit **v0.35.2**。buildx 插件独立发版，`docker buildx version` 才是最准确的本机版本；本页关于 Solve/session、exporter、cache、attestation 的机制按本地 BuildKit v0.35.2 源码核对，buildx 专属命令与默认值以 `docker buildx build --help` 和官方文档为准。

## Architecture and Request Path

![buildx：builder 实例、多平台与 Bake](img/buildx-builders.svg)

<p style="text-align: center;">图 1. buildx 的四个角色：CLI 插件选择 builder、builder 实例提供 BuildKit 端点、buildkitd 求解 LLB、exporter 产出镜像/文件/缓存；builder 实例不是 daemon 的同义词。</p>

经典 `docker build` 走 dockerd 内嵌的旧 builder；Engine 23 之后默认的 `docker build` 已经转向 buildx/BuildKit 路径。两者的核心差别不在“有没有 BuildKit”，而在 buildx 把 **builder 实例、驱动、导出器、缓存后端、Bake** 都做成了可配置对象：

| | 经典 legacy builder（旧） | `docker buildx build` |
| :-- | :-- | :-- |
| 执行引擎 | dockerd 内嵌旧 builder | 独立或内嵌的 BuildKit 实例 |
| 缓存范围 | 单 daemon 内部 | 每个 builder 独立，可导出到 registry/本地/对象存储 |
| 多平台 | 不支持 | `--platform` + `imagetools` |
| 输出 | 只能进本地镜像库 | image / registry / local / tar / oci / docker |
| 扩展能力 | 无 | cache/secret/ssh mount、heredoc、Bake、attestation |

一次构建在 BuildKit API 上被组织成 `SolveRequest`。无论调用方是 buildx、`buildctl` 还是自研 Go 客户端，BuildKit 客户端库最终都会把请求组装成下面这些字段：

```go
// buildkit client/solve.go
sopt := &controlapi.SolveRequest{
	Ref:                     ref,
	Definition:              pbd,
	Exporters:               exports,
	ExporterDeprecated:      exportDeprecated,
	ExporterAttrsDeprecated: exportAttrDeprecated,
	EnableSessionExporter:   opt.EnableSessionExporter,
	Session:                 s.ID(),
	Frontend:                opt.Frontend,
	FrontendAttrs:           frontendAttrs,
	FrontendInputs:          frontendInputs,
	Cache:                   &cacheOpt.options,
	Entitlements:            slices.Clone(opt.AllowedEntitlements),
	Internal:                opt.Internal,
	CompatibilityVersion:    int64(opt.CompatibilityVersion),
	SourcePolicy:            opt.SourcePolicy,
	ProxyNetwork:            opt.ProxyNetwork,
}
if opt.SourcePolicyProvider != nil {
	sopt.SourcePolicySession = s.ID()
}

resp, err := c.ControlClient().Solve(ctx, sopt)
```

这张请求里的关键字段分别是：

- `Frontend` 与 `Definition`：二选一。Dockerfile 构建用 `Frontend: "dockerfile.v0"` + `FrontendAttrs`（filename、target、platform、build-arg、label、cache 等）；自研 LLB 或自定义前端可直接传 `Definition`。
- `FrontendInputs`：命名上下文或前端输入的 LLB 定义；`--build-context`、Bake 的多个 context 会体现在这里。
- `Session`：客户端 session ID。BuildKit 不能直接读取你本机的源码或写入你的输出目录，所有“回到客户端”的动作都通过这个 session 完成。
- `Exporters`：把求解结果导出到哪里（镜像、OCI layout、tar、local 目录）；`Attrs` 是各 exporter 的选项。
- `Cache`：cache-to/cache-from 的导入导出配置；`Entitlements` 是 `network.host`、`security.insecure` 等显式授权。

### Session as the Bidirectional Channel

session 不是“客户端开个端口等 BuildKit 回连”。BuildKit 客户端把 session 的多路复用流搭在控制连接上（`grpchijack.Dialer`），客户端先 `s.Allow(...)` 注册各类 attachable，再在 `s.Run` 中提供服务：

```go
// buildkit client/solve.go
if len(contentStores) > 0 {
	s.Allow(sessioncontent.NewAttachable(contentStores))
}

if len(syncTargets) > 0 {
	s.Allow(filesync.NewFSSyncTarget(syncTargets...))
}

if opt.SourcePolicyProvider != nil {
	s.Allow(opt.SourcePolicyProvider)
}

eg.Go(func() error {
	sd := c.sessionDialer
	if sd == nil {
		sd = grpchijack.Dialer(c.ControlClient())
	}
	return s.Run(statusContext, sd)
})
```

这段代码背后有几类回调，直接对应日常使用：

- **源码上下文**：`filesync.NewFSSyncProvider(syncedDirs, ...)` 把 CLI 侧的构建上下文、`.dockerignore` 过滤结果按需提供给 BuildKit；BuildKit 侧看到的是 session 挂载的只读输入，不是你本机的真实路径。
- **输出目标**：`filesync.NewFSSyncTarget(syncTargets...)` 让 `--output type=local` 或 `--output type=tar` 把产物从 builder 传回 CLI，落到 CLI 指定的 `dest`；所以 `dest` 是客户端路径，不是远端 builder 的路径。
- **OCI layout / content store**：`sessioncontent.NewAttachable(contentStores)` 把 OCI layout 目录以 content store 的方式挂给 BuildKit，导出时由 BuildKit 通过 session 写入客户端的布局目录。
- **凭据、secret 与 SSH**：registry 认证、`--secret`、`--ssh` 通过 session 按需向客户端请求，不要求你先把明文写进 builder 容器；但 Dockerfile 如果把 secret 写入镜像层，仍然会留在层里。
- **流复用**：`grpchijack.Dialer(c.ControlClient())` 复用控制连接，不需要客户端监听公网端口；代价是控制连接断开时 session 也断，构建会失败。

### Gateway API and Custom Frontends

`dockerfile.v0` 是 BuildKit 内置的标准前端：客户端只发 `FrontendAttrs` + 上下文，Dockerfile 解析、LLB 生成都在 BuildKit 侧完成。另一条路径是 **Gateway API**：客户端自己充当“前端”，在 BuildKit 上创建 solve 请求并拿到 gateway client，直接求解 LLB、读取文件与结果。BuildKit 客户端的 `Client.Build` 就是这条路径：

```go
// buildkit client/build.go
func (c *Client) Build(ctx context.Context, opt SolveOpt, product string, buildFunc gateway.BuildFunc, statusChan chan *SolveStatus) (*SolveResponse, error) {
	defer func() {
		if statusChan != nil {
			close(statusChan)
		}
	}()

	feOpts := opt.FrontendAttrs

	opt.Frontend = ""

	if product == "" {
		product = apicaps.ExportedProduct
	}

	workers, err := c.ListWorkers(ctx)
	if err != nil {
		return nil, errors.Wrap(err, "listing workers for Build")
	}
	var gworkers []gateway.WorkerInfo
	for _, w := range workers {
		gworkers = append(gworkers, gateway.WorkerInfo{
			ID:        w.ID,
			Labels:    w.Labels,
			Platforms: w.Platforms,
		})
	}

	cb := func(ref string, s *session.Session, opts map[string]string) error {
		if feOpts == nil {
			feOpts = map[string]string{}
		}
		maps.Copy(feOpts, opts)
		gwClient := c.gatewayClientForBuild(ref)
		g, err := grpcclient.New(ctx, feOpts, s.ID(), product, gwClient, gworkers)
		if err != nil {
			return err
		}

		caps := g.BuildOpts().Caps
		gwClient.caps = &caps

		if err := g.Run(ctx, buildFunc); err != nil {
			return errors.Wrap(err, "failed to run Build function")
		}
		return nil
	}

	return c.solve(ctx, nil, cb, opt, statusChan)
}
```

注意 `opt.Frontend = ""` 与 `gwClient := c.gatewayClientForBuild(ref)`：此时双方通过 gateway 服务交互，`g.Run(ctx, buildFunc)` 里可以多次 `Solve`、`ReadFile`，适合自定义构建系统或构建器插件。buildx 的 Dockerfile 构建不需要走这条自定义前端路径，但当你在 `buildx` 之外编写 Go 构建器、或需要“一次 session 里多次求解”时，Gateway 才是入口；它和 session 是两层：**session 负责文件/凭据/输出的反向回调，gateway 负责前端与 BuildKit 之间的求解协议**。

![buildx 构建请求、会话、求解与导出链路](img/buildx-session.svg)

<p style="text-align: center;">图 2. 一次 buildx 构建的四段链路：客户端组装 SolveRequest → session 双向回调上下文/凭据/输出 → BuildKit 求解 LLB → exporter 产出镜像、缓存与 attestation；排查时按这四处逐段定位。</p>

## Builder Instances and Drivers

### Lifecycle and State

builder 的配置保存在 `$DOCKER_CONFIG/buildx`（默认 `~/.docker/buildx`）下，`docker buildx ls` 是日常唯一入口：

```bash
# 查看所有 builder、当前选中项、driver、状态与支持的平台
docker buildx ls

# 创建并立即拉起 docker-container builder
docker buildx create --name ci --driver docker-container --use --bootstrap

# 已创建但未启动的 builder：inspect --bootstrap 拉起并等待 BuildKit 就绪
docker buildx inspect ci --bootstrap

# 看缓存占用与清理
docker buildx du
docker buildx prune --filter until=168h

# 删除 builder 及其关联容器/工作负载
docker buildx rm ci
```

生命周期要记住几件事：

- **`create` ≠ `running`**：`docker buildx create` 主要写配置，`--bootstrap` 或 `docker buildx inspect --bootstrap` 才会创建并启动底层容器/工作负载、等待 BuildKit 可用。CI 里显式 `--bootstrap`，不要把首次构建当成隐式启动测试。
- **builder 与 `docker context` 是两套选择**：`default` builder 跟随当前 context 的 daemon 内嵌 BuildKit；自定义 builder 有自己的 endpoint。切换 `docker context` 不会自动重建 builder，脚本应显式写 `--builder`。
- **升级不会自动升级 builder**：buildx 插件升级后，已有 `docker-container` builder 里的容器仍跑旧 BuildKit 镜像；要么重新 `docker buildx rm`/`create`，要么在创建时固定 `--driver-opt image=moby/buildkit:v0.35.2` 并纳入升级流程。
- **删除语义按驱动不同**：`rm` 会删掉 buildx 管理的实例资源（本地容器或集群内工作负载）；对 `remote`/`cloud` 这种外部管理的 builder，更适合视为“移除客户端登记”，不要删远端服务。清理前先确认 `inspect` 里的 endpoint。

### Driver Matrix

| driver | 实例形态 | 典型用途 | 关键约束 |
| :-- | :-- | :-- | :-- |
| `docker` | 复用 dockerd 内嵌 BuildKit | 单机开发、简单构建、不需要额外容器 | 不能追加多节点，也基本不能改 buildkitd 配置；高级缓存导出、自定义 BuildKit 版本等能力受限，跨平台能力取决于 daemon/宿主 |
| `docker-container` | 每个节点一个 BuildKit 容器 | 多平台、缓存导出、自定义 buildkitd 配置，最常用的自建选择 | 需要能启动容器和挂载/权限；默认走 bridge 网络，访问宿主机或内网 registry 要 `--driver-opt network=host` 或自定义网络；builder 镜像需可拉取 |
| `kubernetes` | 在 K8s 里创建 BuildKit 工作负载 | 集群内构建、按副本/节点亲和调度、团队共享构建集群 | 依赖 kubeconfig、namespace、BuildKit 镜像与集群网络；权限与资源配额要单独治理 |
| `remote` | 连接已运行的 `buildkitd` 端点 | CI 独立构建机、共享构建集群、已有 BuildKit 基础设施 | 需要自行部署与升级 `buildkitd`、配置 TLS/认证/网络；buildx 只负责客户端与 session |
| `cloud` | Docker 托管的 Build Cloud builder | 团队共享缓存、本地算力受限、快速拉起 | 依赖托管服务与套餐；私有依赖仍需可达的 registry，内网服务不能假设可访问 |

创建时最常改的几项：

```bash
# 固定 BuildKit 版本 + 走 host 网络访问本地/内网 registry
docker buildx create --name local --driver docker-container \
  --driver-opt image=moby/buildkit:v0.35.2 \
  --driver-opt network=host \
  --use --bootstrap

# 传入自定义 buildkitd 配置（如 insecure registry、registry mirror、GC 策略）
docker buildx create --name tuned --driver docker-container \
  --config ./buildkitd.toml --bootstrap

# 在 Kubernetes 中创建 builder
docker buildx create --name k8s --driver kubernetes \
  --driver-opt namespace=ci-build \
  --driver-opt replicas=2 \
  --driver-opt image=moby/buildkit:v0.35.2 \
  --use --bootstrap
```

`--driver-opt` 的细节随驱动不同：

- `docker-container`：`image=` 固定 BuildKit 镜像；`network=host` 解决访问宿主机或私网 registry；`--buildkitd-flags` 可以打开调试或显式允许 entitlement；`--config` 用于 buildkitd 配置文件。
- `kubernetes`：`namespace=`、`replicas=`、`image=`、`rootless=`、`nodeselector=` 等把 BuildKit 工作负载放到合适节点；镜像拉取与推送都从集群网络发生，集群的 NetworkPolicy、镜像仓库凭据、Pod 安全策略要提前配好。
- `remote`：建的是“指向已有端点”的客户端配置，例如 `docker buildx create --name remote --driver remote --use unix:///run/buildkit/buildkitd.sock`。它不会替你部署 `buildkitd`，version 与 worker 配置由远端负责。

## Multi-Platform Builds and Manifests

### Platforms, Emulation and Native Nodes

多平台构建的第一步是看 builder 实际支持哪些平台：

```bash
docker buildx inspect ci
# Platforms: 行列出当前 builder 能执行的 platform（如 linux/amd64, linux/arm64）
```

`Platforms` 不是 buildx 随便声明的，而是 BuildKit worker 与 host 能力协商的结果：

- **原生节点**：`linux/arm64` 构建机或 Kubernetes 中的 ARM 节点最快，编译、依赖下载与测试都在目标架构运行。
- **binfmt/QEMU 模拟**：在 amd64 上跑 arm64 构建需要内核 `binfmt_misc` 注册与 QEMU 模拟。Docker Desktop 通常开箱带模拟；Linux 主机与自建 `buildkitd` 需要自己注册 binfmt（常用 binfmt/QEMU 安装器），不能假设 `docker-container` 驱动自动拥有全部架构。模拟构建通常显著慢于原生，Go/Node 编译与包管理安装尤其明显。
- **跨平台编译**：即使没有 arm64 运行环境，也可以用 `FROM --platform=$BUILDPLATFORM` 在构建机原生架构上执行编译，再用 `ARG TARGETOS TARGETARCH` 交叉编译目标产物。

BuildKit 会自动向 Dockerfile 注入平台参数，典型写法：

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.25 AS build
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src
COPY . .
RUN GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /out/app
ENTRYPOINT ["/out/app"]
```

`BUILDPLATFORM` 是“在哪种架构上执行这一步”，`TARGETPLATFORM`/`TARGETOS`/`TARGETARCH` 是“产物给哪种架构”。把两者混用会出现“构建成功但二进制架构不对”或“跨架构编译很慢”的问题；`docker build --check` 的 `FromPlatformFlagConstDisallowed` 也会提醒不要写死平台。

### Building and Assembling Manifests

```bash
# 多平台构建并直接推送到 registry：exporter 会组装 OCI index / manifest list
docker buildx build --builder ci \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.com/app:1.4.2 \
  --push .

# 导出 OCI layout（跨平台归档、离线转运、保留 attestation 的推荐方式）
docker buildx build --builder ci \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.com/app:1.4.2 \
  -o type=oci,dest=./app-oci .

# 只构建当前平台并用 --load 进本地镜像库（单平台）
docker buildx build --builder ci --load -t app:dev .

# 查看 registry 上的 manifest list、各平台 digest 与 attestation 条目
docker buildx imagetools inspect registry.example.com/app:1.4.2
docker buildx imagetools inspect registry.example.com/app:1.4.2 --format '{{json .Manifest}}'

# 用已有的单平台镜像拼一个多平台 index（不重新构建）
docker buildx imagetools create \
  -t registry.example.com/app:latest \
  registry.example.com/app:1.4.2-amd64 \
  registry.example.com/app:1.4.2-arm64
```

边界说明：

- **多平台不能默认 `--load`**：经典 Docker 镜像库只接受单平台镜像；即使 Engine 29 已可用 containerd image store，也要先确认当前 daemon 的镜像存储与 buildx 版本是否支持多平台 load。发布多平台镜像最稳妥的路径是 `--push`，其次是 `-o type=oci` 或 `-o type=local`。
- **manifest list / OCI index 由 exporter 组装**：不是 CLI 把几份镜像手工合并；`--platform` 中每个平台分别求解，exporter 在导出结果中写入对应 manifest 与平台描述，registry 推送时一起提交。`imagetools create` 则是在既有镜像已经存在时，在 registry 侧重写 index，不需要本地再构建。
- **`imagetools` 不经过本地 daemon**：它直接读写 registry 的 manifest，凭据走当前 Docker config/credential helper；适合在 CI 中核对 digest、拼 index 与重写 tag，但不能替代漏洞扫描或签名验证。
- **跨平台缓存与平台相关**：BuildKit 缓存键包含平台与执行参数；新增一个平台通常不会命中另一平台的构建步骤，不要期望单平台缓存直接覆盖多平台构建。

## Exporters and Output Targets

BuildKit 客户端定义的导出器常量包括 `image`、`local`、`tar`、`oci`、`docker`；本地 exporter 在 BuildKit v0.35.2 中还支持 `mode=copy`（默认，合并写入）与 `mode=delete`（镜像式同步，会删除目标目录中多余的旧文件，慎用），buildx 是否透传以本机版本为准：

| 输出 | 典型写法 | 产物位置 | 适用场景与边界 |
| :-- | :-- | :-- | :-- |
| `image` / `registry` | `--push`、`-o type=image,push=true`、`-o type=registry` | registry（`push=true`）或本地镜像库 | 发布与部署主路径；多平台发布通常 `--push`；本地 `--load` 是 `type=docker` 的便捷写法 |
| `docker` | `--load`、`-o type=docker,dest=app.tar` | 本地镜像库或 docker-archive | 单平台；给 `docker load`、离线导入或本地开发使用 |
| `oci` | `-o type=oci,dest=./out` | OCI image layout 目录（`oci-layout` + `index.json` + blobs） | 多平台归档、跨 registry 搬运；保留 index 中的 attestation，适合离线/合规留档 |
| `local` | `-o type=local,dest=./out` | 直接可读的文件系统目录 | 只要二进制/静态文件、不需要镜像；多平台输出通常按平台分开，先确认目录结构 |
| `tar` | `-o type=tar,dest=out.tar` | 打包 tar 文件 | 导出构建产物根文件系统；单平台简单归档；传输到本机走 session |

用法提示：

```bash
# 同时拿到镜像 ID 与构建元数据（digest、name 等）
docker buildx build --builder ci \
  --platform linux/amd64,linux/arm64 \
  --iidfile app.iid --metadata-file app-metadata.json \
  -t registry.example.com/app:1.4.2 --push .

# 只导出文件系统，不构建可运行镜像
docker buildx build --builder ci -o type=local,dest=./dist .

# 导出 OCI layout 后再推到另一个 registry（用 skopeo 等 registry 工具搬运）
docker buildx build --builder ci \
  -o type=oci,dest=./app-oci -t registry.example.com/app:1.4.2 .
skopeo copy oci:./app-oci docker://registry.internal/app:1.4.2
```

- **`-o` 的 `dest`/路径在客户端**：BuildKit 在 builder 侧生成内容后经 session 回传给 buildx，再由 buildx 写入你运行命令的这台机器；远端 builder 不会把导出物写到它自己宿主机的 `dest` 路径。
- **多输出与成本**：一次构建可以同时导出多个目标（如 `--push` + `--metadata-file`），但每多一个 exporter 都增加传输/写入成本；发布流水线只留必要产物，Oci layout 与 registry 二选一或保留一个归档副本。
- **本地调试不要走 `--push`**：`docker-container` builder 的本地镜像库在 builder 容器内部，`docker images` 看不到；需要本地可见就 `--load` 或 `-o type=docker`。这也是“buildx 构建成功但 `docker images` 没有”的最常见原因。

## Cache Export and Reuse

### Two Kinds of Cache

buildx 里有两种缓存，别混在一起：

1. **builder 本地缓存**：BuildKit 的 content store + snapshotter，随构建自动累积；`docker buildx du` 看占用，`docker buildx prune` 清理。只在某个 builder 内有效，换 builder、换 CI 节点就没了。
2. **远程/可导出缓存**：`--cache-to` 把缓存元数据与层导出到外部后端，`--cache-from` 在另一个构建中导入。它才是跨 CI runner、跨节点复用的缓存。

BuildKit 客户端在 `parseCacheOptions` 里对关键后端做约束：`local` 导出必须给 `dest`、导入必须给 `src`，并读取目录中的 `index.json` 查找 tag/digest；找不到的本地缓存会告警并跳过而不是让构建失败；`registry` 导出/导入都必须给 `ref`。这说明“缓存命中不了”很多时候是配置路径/引用错误，而不是 Dockerfile 问题。

### Cache Backend Matrix

| type | 典型写法 | 适合 | 关键注意 |
| :-- | :-- | :-- | :-- |
| `registry` | `type=registry,ref=registry.example.com/app:buildcache,mode=max` | 跨节点 CI、团队共享、与镜像仓库同一套鉴权/保留策略 | 需要可推送的独立 cache tag；`mode=max` 占空间大；缓存 repo 要设保留/清理；BuildKit 通过 pusher 上传缓存清单与 blob |
| `local` | `--cache-to type=local,dest=./.buildcache`、`--cache-from type=local,src=./.buildcache` | 单机/单 runner、挂载快照卷的 CI 缓存 | 必须共享同一文件系统或用 CI cache 打包恢复；`dest`/`src` 不能写错；本地缓存是 OCI layout + `index.json` |
| `inline` | `--cache-to type=inline` | 只能复用镜像自身缓存的简单场景 | 缓存元数据随镜像配置携带，镜像会变大；只支持 `mode=min`，不导出中间阶段；通常配合 `--push` |
| `gha` | `--cache-to type=gha,scope=app,mode=max`、`--cache-from type=gha,scope=app` | GitHub Actions 内复用缓存 | 依赖 Actions 缓存服务与 token、受仓库配额/淘汰策略影响；`scope` 要分应用/分支，避免互相覆盖 |
| `s3` | `--cache-to type=s3,bucket=...,region=...,name=app` | 跨云/自建对象存储、多个 CI 平台共享 | 需要对象存储桶、前缀、凭证与网络策略；注意桶生命周期与并发写 |
| `azblob` | `--cache-to type=azblob,account-url=...,container=...,name=app` | Azure Blob 存储为主的 CI | 与 S3 类似，注意容器权限、网络与清理策略 |

示例：

```bash
# registry 缓存：CI 跨节点复用
docker buildx build --builder ci \
  --cache-from type=registry,ref=registry.example.com/app:buildcache \
  --cache-to type=registry,ref=registry.example.com/app:buildcache,mode=max \
  -t registry.example.com/app:1.4.2 --push .

# 本地目录缓存：仅适合共享盘/挂载同一卷的 runner
docker buildx build --builder ci \
  --cache-from type=local,src=/var/cache/buildx/app \
  --cache-to type=local,dest=/var/cache/buildx/app,mode=max \
  -t app:dev --load .

# 内联缓存：只导出最终阶段
docker buildx build --builder ci \
  --cache-from type=registry,ref=registry.example.com/app:1.4.2 \
  --cache-to type=inline \
  -t registry.example.com/app:1.4.2 --push .
```

BuildKit 侧的 `registry` 缓存实现可以看到参数如何落到后端：

```go
// buildkit cache/remotecache/registry/registry.go
func ResolveCacheExporterFunc(sm *session.Manager, hosts docker.RegistryHosts) remotecache.ResolveCacheExporterFunc {
	return func(ctx context.Context, g session.Group, attrs map[string]string) (remotecache.Exporter, error) {
		compressionConfig, err := compression.ParseAttributes(attrs)
		if err != nil {
			return nil, err
		}
		ref, err := canonicalizeRef(attrs[attrRef])
		if err != nil {
			return nil, err
		}
		refString := ref.String()
		ociMediatypes := true
		if v, ok := attrs[attrOCIMediatypes]; ok {
			b, err := strconv.ParseBool(v)
			if err != nil {
				return nil, errors.Wrapf(err, "failed to parse %s", attrOCIMediatypes)
			}
			ociMediatypes = b
		}
		imageManifest := true
		if v, ok := attrs[attrImageManifest]; ok {
			b, err := strconv.ParseBool(v)
			if err != nil {
				return nil, errors.Wrapf(err, "failed to parse %s", attrImageManifest)
			}
			imageManifest = b
		} else if !ociMediatypes {
			imageManifest = false
		}
		insecure := false
		if v, ok := attrs[attrInsecure]; ok {
			b, err := strconv.ParseBool(v)
			if err != nil {
				return nil, errors.Wrapf(err, "failed to parse %s", attrInsecure)
			}
			insecure = b
		}

		scope, hosts := registryConfig(hosts, ref, resolver.ScopeType{Push: true}, insecure)
		remote := resolver.DefaultPool.GetResolver(hosts, refString, scope, sm, g)
		pusher, err := push.Pusher(ctx, remote, refString)
		if err != nil {
			return nil, err
		}
		return &exporter{remotecache.NewExporter(contentutil.FromPusher(pusher), refString, ociMediatypes, imageManifest, compressionConfig)}, nil
```

这段 `ResolveCacheExporterFunc` 的要点：

- `ref` 必填，经 `canonicalizeRef` 规范化后作为缓存仓库引用；`registry.insecure` 只应在本机/隔离测试环境使用，生产一律走正常 TLS。
- `oci-mediatypes` 默认 `true`，决定缓存层使用 OCI media types 还是传统 Docker media types；`image-manifest` 默认 `true`（当 `oci-mediatypes=false` 时默认变为 `false`），用于兼容不同 registry 对缓存 manifest 的支持。
- 缓存 exporter 通过 `push.Pusher` 把缓存 manifest/blob 推送到 registry；因此它和普通镜像推送共用网络、凭据与仓库权限，也会受 registry 的仓库保留策略约束。
- `mode=min` 是默认值：只导出最终结果相关的缓存；`mode=max` 导出所有中间阶段，适合多阶段构建里复用 builder 阶段，但占用和推送时间明显更高。`inline` 只支持 `min`，不要把 `type=inline,mode=max` 当成通用配置。

缓存策略的实践要点：

- **把缓存当可丢弃的加速层**：缓存 miss 应该只是变慢，不应改变正确性；若某次构建必须复现，使用 `--no-cache` 或在隔离 builder/空缓存上重建，不要依赖“缓存里一定有某个层”。
- **读写分离**：主分支/受信任构建写同一个 cache repo；PR 构建默认只读，最多写带 PR 编号的独立 scope。避免不可信代码向团队共享 cache 写入，缓存投毒会增加错误复现与供应链风险。
- **缓存 key 稳定化**：基础镜像固定 digest（升级时集中替换）；`COPY` 顺序与 `.dockerignore` 稳定；不要把时间戳、随机版本注入会被缓存的层；`ARG` 只传必要值，敏感的构建参数不要用 `ARG`，改用 secret mount。
- **保留与成本**：registry 缓存另起仓库或 tag（如 `app:buildcache`），设置保留策略；S3/GHA 同样要清理；`docker buildx du` 只反映当前 builder 本地缓存，看不到远端缓存占用。

## Attestations: Provenance and SBOM

buildx 的 `--provenance` 与 `--sbom` 不是把文件塞进镜像层，而是把 **in-toto/SLSA 证明**作为附加 manifest 挂到 OCI index（或推送到 registry 的镜像索引）里。BuildKit 的 Dockerfile 前端在解析 frontend attrs 时处理它们：

```go
// buildkit frontend/attestations/parse.go
func Parse(values map[string]string) (map[string]map[string]string, error) {
	attests := make(map[string]string)
	for k, v := range values {
		if after, ok := strings.CutPrefix(k, "attest:"); ok {
			attests[strings.ToLower(after)] = v
			continue
		}
		if after, ok := strings.CutPrefix(k, "build-arg:BUILDKIT_ATTEST_"); ok {
			attests[strings.ToLower(after)] = v
			continue
		}
	}

	out := make(map[string]map[string]string)
	for k, v := range attests {
		attrs := make(map[string]string)
		out[k] = attrs
		switch k {
		case KeyTypeSbom:
			attrs["generator"] = defaultSBOMGenerator
		case KeyTypeProvenance:
			attrs["version"] = defaultSLSAVersion
		}
		if v == "" {
			continue
		}
		fields, err := csvvalue.Fields(v, nil)
		if err != nil {
			return nil, errors.Wrapf(err, "failed to parse %s", k)
		}
		for _, field := range fields {
			parts := strings.SplitN(field, "=", 2)
			if len(parts) != 2 {
				parts = append(parts, "")
			}
			attrs[parts[0]] = parts[1]
		}
	}

	return Validate(out)
```

从源码可以确认几个实现事实：

- 前端识别 `attest:sbom`、`attest:provenance`（或等价的 `build-arg:BUILDKIT_ATTEST_*`）属性；buildx 的 `--sbom`/`--provenance` 最终会转换成这些 frontend attrs。
- `sbom` 默认生成器是 `docker/buildkit-syft-scanner:stable-1`，可选项通过逗号分隔的 `key=value` 传入（如 `generator=...`）；`provenance` 默认版本是 SLSA **v1**（`ProvenanceSLSA("v1")`）。
- SBOM 扫描不是在客户端执行：BuildKit 会拉起 scanner 镜像，把目标文件系统以只读方式挂到 `/run/src/core/sbom`，把扫描结果写到 `/run/out`，再封装成 SPDX predicate 的 in-toto attestation。因此 builder 必须能拉取 scanner 镜像；离线环境要提前同步到内网 registry 或指定可达的 `generator`。
- provenance 的 `mode=min` 只保留最小构建定义与来源信息，`mode=max` 记录更多构建参数、源材料与层信息；如果 `ARG` 里放了 token/密钥，它可能出现在 provenance 里，这是“用 ARG 传 secret 在构建日志之外还会泄露”的新路径。

常用命令：

```bash
# 发布时同时启用 provenance 与 SBOM，并把产物推到 registry
docker buildx build --builder ci \
  --platform linux/amd64,linux/arm64 \
  --provenance=mode=max \
  --sbom=true \
  -t registry.example.com/app:1.4.2 \
  --push .

# 不需要 provenance 时显式关闭；SBOM 默认通常不启用，需要显式打开
docker buildx build --builder ci --provenance=false --push -t registry.example.com/app:dev .

# 自定义 SBOM 生成器（内网镜像/固定 digest）
docker buildx build --builder ci \
  --sbom=generator=registry.internal/buildkit-syft-scanner@sha256:... \
  -t registry.example.com/app:1.4.2 --push .
```

生产注意：

- **attestation 与镜像一起推才保留**：`--push` 或 `-o type=oci` 能把附加 manifest 保留在 index 里；`--load` 进本地镜像库后，本地 `docker image inspect` 通常看不到它们。验证 provenance/SBOM 要在 registry 或 OCI layout 上做，不要拿本地镜像反推“没生成”。
- **`unknown/unknown` 不是多出来的坏平台**：BuildKit 在 index 中用 `os=unknown, architecture=unknown` 的条目承载 attestation manifest。`docker buildx imagetools inspect` 看到 `unknown/unknown` 不是构建坏了，而是证明/签名条目；业务平台仍按 `linux/amd64`、`linux/arm64` 读取。
- **provenance 不是签名**：provenance 说明“怎么构建的”，SBOM 说明“里面有什么”，都不能证明“谁发布的”。发布流水线仍需 `cosign sign` 或等价签名，准入侧校验 digest 签名；见 [SupplyChain](/docs/CS/Container/SupplyChain.md)。
- **单独扫描仍不可少**：BuildKit 的 SBOM 扫描覆盖构建结果文件系统，不等于运行时安全评估；漏洞扫描仍要用 `trivy`/`grype`/Scout 对 digest 扫，并定期在新 CVE 出现后重扫。
- **默认值随版本变化**：较新 buildx 在推送时可能默认附带最小 provenance；是否默认、默认模式与 `--sbom` 默认值以 `docker buildx build --help` 和实际 metadata 为准，流水线不要依赖隐式默认，显式写清楚。

## Bake: Multi-Target Orchestration

Bake 是 buildx 的多目标编排层：把多个 buildx build 的 target、platform、tag、cache、输出描述在一份 HCL/JSON/YAML 里，按 group 并行执行；它不引入新的构建引擎语义，最终仍是逐个调用 BuildKit。

```hcl
# docker-bake.hcl
variable "TAG" {
  default = "dev"
}

group "default" {
  targets = ["app", "worker"]
}

target "base" {
  context    = "."
  dockerfile = "Dockerfile"
  platforms  = ["linux/amd64", "linux/arm64"]
  args = {
    VERSION = "${TAG}"
  }
}

target "app" {
  inherits = ["base"]
  target   = "app"
  tags     = ["registry.example.com/app:${TAG}"]
}

target "worker" {
  inherits = ["base"]
  target   = "worker"
  tags     = ["registry.example.com/worker:${TAG}"]
}
```

```bash
# 先打印最终合并配置，确认变量、target 与平台展开正确
docker buildx bake -f docker-bake.hcl --print

# 并行构建所有 target，统一推送并带上缓存
docker buildx bake -f docker-bake.hcl \
  --set "*.cache-from=type=registry,ref=registry.example.com/app:buildcache" \
  --set "*.cache-to=type=registry,ref=registry.example.com/app:buildcache,mode=max" \
  --push

# 只构建某一个 target / 覆盖 tag
docker buildx bake -f docker-bake.hcl app --set "app.tags=registry.example.com/app:hotfix" --load
```

与 Compose 的组合：

- Compose 文件里的 `services.<name>.build` 可以作为 Bake target；顶层的 `x-bake` 段给这些 service 补充 Bake 选项，常见是 `platforms`、`tags`、`cache-from`/`cache-to`。
- 显式写 `-f`，不要在 CI 里依赖“当前目录刚好有唯一的 `docker-bake.hcl` 或 `compose.yaml`”；多文件合并顺序与变量覆盖是排障重点，先 `--print` 再构建。
- Bake 的 `--set` 可以覆盖 target 字段（常用于 CI 注入 tag、cache ref、平台）；不要把密钥写进 HCL 或 `--set` 明文，用环境变量/构建 secret。
- 多个 target 共享同一 BuildKit builder 时，公共基础阶段会通过 BuildKit 缓存去重；但每个 target 仍有独立镜像/tag/输出，不会自动“合并成一张镜像”；要共享基础镜像请在 Dockerfile 里做多阶段，而不是指望 Bake 去重层。

## Docker Build Cloud and Remote Builders

Buildx 把“构建发生在哪里”统一成 builder endpoint，因此同一套命令可以切到三类远端：

| 方案 | builder 在哪里 | 适合 | 代价与边界 |
| :-- | :-- | :-- | :-- |
| `remote` 自建 | 你自己的 `buildkitd`（物理机/VM/容器） | 已有构建基础设施、需要完全掌控网络/版本/权限 | 你要负责部署、升级、TLS/认证、容量与监控 |
| `kubernetes` 驱动 | 当前 K8s 集群里的 BuildKit 工作负载 | 集群内构建、按节点亲和/副本调度、复用集群镜像与网络 | 受集群资源配额、RBAC、NetworkPolicy 约束；清理与升级要纳入集群运维 |
| Docker Build Cloud（`cloud` 驱动） | Docker 托管 | 本地算力不足、团队共享缓存、快速拉起 | 计费与网络边界；私有依赖必须让云端可达或先同步到它可访问的 registry |

```bash
# 把 Docker Build Cloud 注册为 builder（需已登录对应账号/组织；myorg/mybuilder 换成实际名）
docker buildx create --name cloud --driver cloud myorg/mybuilder --use
docker buildx inspect cloud --bootstrap

# Build Cloud 上的远程构建仍使用同一套 buildx build/bake 参数
docker buildx build --builder cloud \
  --platform linux/amd64,linux/arm64 \
  --provenance=mode=max --sbom=true --push \
  -t registry.example.com/app:1.4.2 .
```

- 托管/远端 builder 只改变**构建执行位置**，不改变 session 模型：上下文从 CLI 上传、导出结果经 session 回传、凭据通过 session 提供；所以“本地能看到文件”不代表 builder 能访问本地网络路径。
- 私有依赖的处理顺序：先把依赖镜像/模块同步到 builder 可达的内网或同一 registry；其次评估 VPN/专线/构建节点放同云；不要为了构建把内网服务暴露到公网。
- 远端 builder 的版本要与流水线约定对齐：`docker buildx inspect <name>` 能看到 BuildKit 版本，升级 buildx 客户端后同步升级或重建远端 `buildkitd`，避免客户端参数与 daemon 能力不匹配。

## Troubleshooting

| 症状 | 优先检查 | 处理 |
| :-- | :-- | :-- |
| `no builder "x" found` / 构建跑到默认 builder | `docker buildx ls`、`docker buildx inspect` | 检查名字、`--builder` 与 `--use`；CI 脚本里显式传 `--builder` |
| `dial unix ... connect: no such file` / `connection refused` | builder 是否 `bootstrap`、容器/工作负载是否 running | `docker buildx inspect --bootstrap`；本地容器看 `docker ps -a` 与 `docker logs`；k8s 看 Pod/Event |
| 多平台构建报 `exec format error` / 平台不支持 | `inspect` 的 `Platforms`、binfmt/QEMU 注册、基础镜像平台 | 注册 binfmt/QEMU 或使用原生 ARM 节点；检查 `FROM --platform` 与目标平台 |
| 多平台或 `--cache-to` 报不支持 | 当前是否 `docker` 驱动 | 改用 `docker-container`/`remote`/`kubernetes` builder；`docker` 驱动能力受 dockerd 内嵌 BuildKit 限制 |
| `--load` 报多平台错误 | 本地镜像库是否为单平台、是否经典 store | 改 `--push` 或 `-o type=oci`；确需 `--load` 时只构当前平台 |
| 缓存不生效 | builder 是否同一个、`--cache-from` 类型/ref、`mode`、基础镜像与 `COPY` 是否变化 | 用 `--progress=plain` 看 `CACHED`；比较 `docker buildx inspect` builder 与 cache ref；必要时 `mode=max` 并固定 digest |
| 推镜像 `401/403` | 客户端登录状态、credential helper、builder 网络、registry 证书 | `docker login`；`docker buildx imagetools inspect` 验证凭据；内网 registry 配置 `--driver-opt network=host` 或 buildkitd 的 registry 配置 |
| `docker images` 看不到构建结果 | 使用了 `docker-container`/`remote` builder | 这是预期行为；`--load`、`-o type=docker` 或直接 `--push` |
| 找不到 provenance/SBOM | 是否 `--sbom=true`、是否 `--push`/OCI 输出、scanner 镜像是否可拉取 | `docker buildx imagetools inspect` 看 index 中的附加 manifest；离线环境同步 scanner 镜像；不要用本地 `docker image inspect` 判断 |
| 多平台 index 出现 `unknown/unknown` | 这是 BuildKit 附加的 attestation manifest | 核对 attestation 内容与签名；不要把 `unknown/unknown` 当业务平台删除或忽略 |
| builder 磁盘/内存告警 | `docker buildx du`、`docker system df`、builder 容器资源 | `docker buildx prune --filter until=...`；给 builder 独立盘/资源限制；`mode=max` 控制保留期 |
| 构建中途 session 中断 | CLI 网络/VPN、代理超时、上下文过大、输出目录权限 | 缩小上下文、提高代理超时、避免在构建中切换网络；远端场景确认控制连接稳定 |

## Production Practices

**builder 规划**：

- **开发机**：`docker-container` 驱动固定名称与 BuildKit 镜像，显式 `--bootstrap`；需要访问本机服务或内网 registry 时再考虑 `network=host`，并理解它绕过 bridge 隔离。
- **CI**：优先 `remote` 连独立 `buildkitd` 集群，或用 `kubernetes` 驱动；每个 runner/环境对应明确的 builder 名，缓存统一走 registry/对象存储，不依赖本地缓存卷。
- **隔离**：构建是可执行任意 Dockerfile 的等效高权限环境；builder 与生产容器不要同主机同网络；不可信 PR 使用隔离 builder、只读缓存与受限 entitlements；清理周期固定。
- **版本治理**：固定 `moby/buildkit:v0.35.2` 或内部镜像 digest；把 buildx 插件版本、builder 镜像、cache 版本纳入升级评审；升级后重建 builder 验证（`docker buildx inspect` 看 BuildKit 版本）。
- **容量与清理**：builder 独立数据盘；`docker buildx du` 定期检查；`docker buildx prune` 用 `until` 过滤，避免误删正在复用的缓存；`mode=max` 的 registry 缓存单独设置保留策略。

**多平台策略**：

- 原生 ARM 节点优先，QEMU 只作保底；至少在多平台发布前用 `docker buildx inspect` 确认 `Platforms` 包含目标平台。
- 发布路径统一 `--push` 或 OCI layout；本地开发用单平台 `--load`，避免在多平台上纠结本地镜像库。
- `imagetools inspect` 留档每个平台 digest 与 index digest；发布后用 digest 而不是 tag 做部署与回滚。
- 构建参数注入用 `--build-arg` + OCI labels（如 `org.opencontainers.image.revision`），不要在 Dockerfile 里写死版本。

**缓存与成本**：

- 主分支写共享 cache，PR 只读或写独立 scope；缓存仓库与业务镜像仓库分开 tag；定期按保留期清理。
- `--cache-from` 可以同时列多个来源（registry 缓存 + inline 镜像缓存）；先确认类型匹配与 ref 正确，再排查 Dockerfile 缓存键。
- 构建时长、cache hit、失败阶段、builder 状态进入流水线看板；`--metadata-file` 输出产物摘要，不要靠解析日志猜 digest。
- 构建上下文先过 `.dockerignore`：大上下文会拖慢 session 上传；`docker build --check` 的 `CopyIgnoredFile` 能提前发现被忽略的文件引用。

**供应链与安全**：

- 发布固定打开 `--provenance=mode=max --sbom=true`（或团队明确的策略），对 digest 做签名，准入侧验证；见 [供应链安全](/docs/CS/Container/SupplyChain.md)。
- 不要用 `# syntax=...` 指向不可信前端；构建机允许访问的 registry 白名单化；SBOM scanner 镜像与基础镜像一样固定 digest。
- secret 使用 `docker buildx build --secret ...` 与 Dockerfile `RUN --mount=type=secret`；SSH 使用 `--ssh`；不要把密钥放进 `ARG`、`ENV` 或 Bake 变量。
- entitlements 默认关闭：`--allow=network.host`、`--allow=security.insecure` 只在隔离好的构建机上按需开启，并记录到流水线评审；`network.host` 需要 buildkitd 显式允许。
- 远端/托管 builder 都要评估数据出网边界：私有源码、上下文与镜像层都会上传到构建端；敏感仓库先确认托管方的数据留存、访问控制与合规要求。

## Pitfalls

- **把 `create` 当成已启动**：未 `--bootstrap` 的 docker-container builder 只有配置，构建前先确认 `docker buildx ls` 显示 running，或直接 `inspect --bootstrap`。
- **切 context 忘了 builder**：`docker context use` 不会自动把你的构建切到对应 builder；脚本里显式 `--builder`，并在日志里打印 `docker buildx inspect` 摘要。
- **`docker` 驱动当万能驱动**：多节点、自定义 buildkitd 配置、缓存导出、多平台 attestation 等能力受限；需要这些能力就换 `docker-container`/`remote`/`kubernetes`。
- **把 QEMU 当免费午餐**：模拟构建明显慢于原生，且某些依赖会检测架构或超时；能用原生 ARM 节点就别用 QEMU。
- **`--output` 路径写到 builder 上了**：`type=local,dest=`、`type=oci,dest=` 的路径是 CLI 侧的，远端 builder 上的同路径不会出现文件。
- **`mode=delete` 清空目标目录**：本地 exporter 的 delete 模式不合并，会删除目标里多余的旧文件；不要对共享目录或源码目录使用。
- **`inline` 配 `mode=max`**：inline 只支持最终阶段缓存，需要中间阶段复用就换 registry/local 等后端。
- **缓存/证明留在本地**：`--push` 之后 registry 才有 index 中的 attestation；`--load` 或只存在本地镜像库里，验证时看不到不是“没生成”。
- **把 `unknown/unknown` 当坏平台**：它是 attestation 的平台占位；真实业务平台看对应 `linux/amd64`/`linux/arm64` 条目。
- **把 attestation 当签名**：provenance/SBOM 只证明构建来源与内容清单，不能替代 `cosign` 等签名与准入校验。
- **用 ARG 传密钥**：`--provenance=mode=max` 或构建历史可能记录 ARG 值；使用 secret mount 并确保命令不把 secret 写进层。
- **buildx/BuildKit 版本错配**：新的 `--output`/attestation/缓存属性在旧 builder 上会报未知字段；`docker buildx version` 与 `docker buildx inspect` 一起记录。

## Reading Order

- 构建图、LLB 与缓存模型：读 [BuildKit](/docs/CS/Container/Docker/buildkit.md)。
- Dockerfile 语法、检查与 mount：读 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)。
- 产物与镜像格式：读 [Docker 镜像](/docs/CS/Container/Docker/image.md)，远端仓库交互读 [Docker Registry](/docs/CS/Container/Docker/registry.md)。
- 工具选型与 CLI 边界：读 [Docker 工具链](/docs/CS/Container/Docker/tools.md)。
- 运行时与安全：读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)、[Docker 安全](/docs/CS/Container/Docker/security.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [BuildKit](/docs/CS/Container/Docker/buildkit.md)
- [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Docker Registry](/docs/CS/Container/Docker/registry.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)

## References

1. [Docker Buildx — Docker Docs](https://docs.docker.com/build/)
2. [docker/buildx — GitHub](https://github.com/docker/buildx)
3. [Builders and drivers — Docker Docs](https://docs.docker.com/build/builders/drivers/)
4. [Multi-platform builds — Docker Docs](https://docs.docker.com/build/building/multi-platform/)
5. [Exporters — Docker Docs](https://docs.docker.com/build/exporters/)
6. [Cache storage backends — Docker Docs](https://docs.docker.com/build/cache/backends/)
7. [Bake — Docker Docs](https://docs.docker.com/build/bake/)
8. [Build attestations — Docker Docs](https://docs.docker.com/build/attestations/)
9. [Docker Build Cloud — Docker Docs](https://docs.docker.com/build/cloud/)
10. [BuildKit — GitHub](https://github.com/moby/buildkit)
11. [BuildKit client API — pkg.go.dev](https://pkg.go.dev/github.com/moby/buildkit/client)
12. [OCI Image Layout Specification](https://github.com/opencontainers/image-spec/blob/main/image-layout.md)