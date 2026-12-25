## Introduction

Docker 自带命令与生态工具要分两层看：一层是 **Engine、BuildKit 与 CLI 插件提供的原生能力**，另一层是 **skopeo、crane、dive、trivy、hadolint 等第三方工具**。原生能力近年的边界扩张很快——Dockerfile 构建检查、SBOM 与构建证明、漏洞比较与修复建议、脚手架、调试工具箱、模型制品都能从 `docker` 命令进入；但它们分别属于 daemon、BuildKit、CLI 插件或 Docker Desktop，不是同一种“内置功能”。

这一页先画清原生工具链的责任层与边界，再回到第三方工具地图：哪些事已经不必额外装工具，哪些事仍应交给专门的 registry / SBOM / 扫描 / 反推工具，以及在生产流水线里怎样组合。

> [!NOTE]
> 版本基线：Docker Engine **29** 线（本地源码基线为 moby `v2.0.0-beta.31`）、containerd **v2.4.2**、BuildKit **v0.35.2**。`checkpoint` 与 Dockerfile 检查的机制直接按上述源码核对；`docker init`、`docker debug`、`docker scout`、`docker model` 等随 Docker CLI 插件与 Docker Desktop 发行，是否可用、是否受许可证限制以本机 `docker <cmd> --help` 与官方文档为准。第三方工具的版本与参数也以各自官方文档为准，选型结论是本仓库的实践判断。

## Native Toolchain and Boundaries

![Docker 原生工具链按执行层分类](img/tools-native.svg)

<p style="text-align: center;">图 1. Docker 原生工具链：Engine/API 核心、BuildKit/buildx 构建层、CLI 插件/Desktop、制品与插件治理；先判断命令在哪一层执行，再判断它操作的是本机上下文、目标 daemon 还是 registry。</p>

`docker` 命令本身是客户端，真正执行动作的位置可能是：

- **CLI 本机**：读取 Dockerfile / 构建上下文、拼装 HTTP 请求、调用插件二进制；
- **目标 daemon**：`inspect`、`diff`、`history`、`events`、`stats`、`checkpoint` 等操作容器或镜像状态；
- **BuildKit 构建器**：`docker build` / `docker buildx build` 的前端解析、检查与导出，构建器可以跑在当前 daemon 上，也可以是独立的容器或远程节点；
- **外部 registry 或云服务**：`imagetools inspect`、`scout`、SBOM/签名验证需要访问镜像仓库或漏洞/推荐数据源。

先把这个执行位置搞清楚，比记某个参数更重要：同一个 `docker` 命令在不同 context 下可能指向不同的 daemon，同一份 Dockerfile 也可能由不同版本的 BuildKit 前端解析。

| 命令 / 能力 | 提供层 | 解决什么问题 | 关键边界 |
| :-- | :-- | :-- | :-- |
| `docker inspect` / `diff` / `history` / `events` / `stats` | Engine API 核心 | 查看容器配置、文件改动、镜像历史、实时事件与资源使用 | 只能看到目标 daemon 侧已有对象，不分析远端 registry |
| `docker context` | CLI + Engine API | 在本地、Desktop、SSH、远程 TCP/Unix socket 之间切换目标 | `DOCKER_HOST`、当前 context、buildx builder 是三件不同的事 |
| `docker checkpoint` | Engine API + 实验性 CLI | 用 CRIU 保存/恢复运行中进程状态 | 依赖宿主机 CRIU 与内核，不是镜像/备份，跨机可移植性差 |
| `docker build --check` | BuildKit Dockerfile 前端 | 构建前检查 Dockerfile 与构建上下文中的风险 | 规则默认是警告；需 `# check=error=true` 才阻断，不能替代漏洞扫描 |
| `docker buildx` | CLI 插件 + BuildKit | 多平台、多驱动、缓存、导出器、attestation | builder 生命周期独立于 daemon context；见 [buildx](/docs/CS/Container/Docker/buildx.md) |
| `docker scout` | CLI 插件 + Scout 数据/服务 | 镜像 SBOM/CVE 快速查看、比较与修复建议 | 与远程仓库/漏洞数据同步相关；离线/隔离环境要另备方案 |
| `docker init` | 脚手架 CLI 插件 / Desktop 打包 | 按项目生成 Dockerfile、Compose、`.dockerignore` 等初始文件 | 只是起点，模板需要按项目审阅并固定基础镜像版本 |
| `docker debug` | Docker Desktop / 订阅能力 | 给无 shell 容器或镜像接入调试工具箱 | 不是所有 Engine 安装都自带；生产使用需权限与审计 |
| `docker model` / Model Runner | Docker Desktop / CLI 插件 | 把模型权重作为 OCI 制品拉取并本地推理 | 面向模型分发与推理，不是通用编排；检查 GPU/内存与许可证 |
| Docker Hardened Images（DHI） | 镜像目录 / registry 制品 | 提供精简、带 SBOM 与 provenance 的硬化基础镜像 | 是制品选择而非命令；可能无 shell，引入前核对许可证、glibc/musl 与 digest |

判断某个命令是否真的可用，直接看帮助与版本，不要按经验猜测：

```bash
docker version
docker context ls
docker buildx version
docker scout version
docker checkpoint --help
docker init --help
docker debug --help
docker model --help
```

缺少某个子命令通常意味着 CLI 插件没有安装、Docker Desktop 未随包提供、版本较旧或当前许可证不包含该能力。CLI 插件是可执行文件，常见搜索位置包括 `~/.docker/cli-plugins`、`/usr/local/lib/docker/cli-plugins`、`/usr/lib/docker/cli-plugins`，Windows 下是 `%USERPROFILE%\.docker\cli-plugins`；**插件目录本身也是供应链边界**，不要从来源不明的路径加载插件。

### Contexts and Targeting

`docker context` 管的是“找哪个 daemon 说话”，`DOCKER_HOST` 是环境变量层的覆盖，buildx builder 则决定“用哪套 BuildKit 执行构建”：

```bash
# 查看当前 context 与可选目标
docker context ls
docker context inspect default

# 通过 SSH 使用远端 daemon 的上下文
docker context create prod-ssh --docker "host=ssh://ops@prod-node.example.com"
docker context use prod-ssh
docker context show

# 单条命令临时切换，不改全局当前 context
docker --context default ps

# buildx 的 builder 列表与当前选择
docker buildx ls
```

几个经常混淆的点：

- **切 context 不会自动切 buildx builder**。`docker build` 默认走 buildx 路径时，要同时确认 `docker buildx ls` 里当前 builder 的 driver、节点与目标平台；远程 context + 本地 builder、或者本地 context + 远程 `docker-container` builder 都会改变构建上下文上传与缓存位置。
- **构建上下文由 CLI 读取并发送给构建器**，而 `ADD`/`RUN --mount` 等由构建器解析、拉取与执行；所以在远端 daemon 上构建时，本机路径可用不代表构建器内的 `FROM`、registry 凭据也可用。
- **`docker checkpoint` 的目录和运行状态在目标 daemon 所在机器**（或 Desktop 的 Linux VM 内），不在执行 CLI 的本机；换 context 后看不到另一台 daemon 的 checkpoint。
- 生产主机上不要把 `DOCKER_HOST` 与 `--context` 随意混用；脚本里显式传 `--context` 或 `DOCKER_CONTEXT`，避免误操作到生产 daemon。

## Checkpoints: CRIU Based Freeze and Restore

`docker checkpoint` 是 Docker 原生工具里最容易被误当成“容器快照”的能力。它做的是 **进程级 checkpoint/restore**：由 containerd shim 调用 runc，再由 runc 调用 CRIU，把进程树、内存、文件描述符、命名空间等状态写入磁盘目录；它不是 `docker commit`，不会生成可分发镜像，也不备份 volume 里的业务数据。

先看 Engine 侧入口：

```go
// moby daemon/checkpoint.go
// CheckpointCreate checkpoints the process running in a container with CRIU
func (daemon *Daemon) CheckpointCreate(name string, config checkpoint.CreateRequest) error {
	if err := validateCheckpointID(config.CheckpointID); err != nil {
		return err
	}

	container, err := daemon.GetContainer(name)
	if err != nil {
		return err
	}

	container.Lock()
	tsk, err := container.GetRunningTask()
	container.Unlock()
	if err != nil {
		return err
	}

	checkpointDir, err := getCheckpointDir(config.CheckpointDir, config.CheckpointID, name, container.ID, container.CheckpointDir(), true)
	if err != nil {
		return fmt.Errorf("cannot checkpoint container %s: %w", name, err)
	}

	err = tsk.CreateCheckpoint(context.Background(), checkpointDir, config.Exit)
	if err != nil {
		os.RemoveAll(checkpointDir)
		return fmt.Errorf("Cannot checkpoint container %s: %s", name, err)
	}

	daemon.LogContainerEvent(container, events.ActionCheckpoint)

	return nil
}
```

这段实现说明了几个硬边界：

- `CheckpointCreate` 先校验 checkpoint ID（只允许受限名称字符，且不能以 `.` 结尾），再查找容器；**只有正在运行、能拿到 task 的容器才能创建 checkpoint**。
- checkpoint 默认保存在该容器的 checkpoint 目录下，按 checkpoint ID 建子目录，权限 `0700`；请求也可以显式传入 `checkpoint-dir`，因此不要把 checkpoint API 暴露给不受信任的调用方。
- 创建失败时会 `os.RemoveAll` 清掉半成品目录；成功后记录 `ActionCheckpoint` 事件，便于从 `docker events` 审计。
- `CheckpointList` 只把 checkpoint 根目录下的**目录项**当作 checkpoint；默认目录不存在时返回空列表，不会把它当成错误。`CheckpointDelete` 则是删除对应目录。

真正调用 CRIU 的动作在 containerd shim 里：

```go
// containerd cmd/containerd-shim-runc-v2/process/init.go
// Checkpoint the init process
func (p *Init) Checkpoint(ctx context.Context, r *CheckpointConfig) error {
	p.mu.Lock()
	defer p.mu.Unlock()

	return p.initState.Checkpoint(ctx, r)
}

func (p *Init) checkpoint(ctx context.Context, r *CheckpointConfig) error {
	var actions []runc.CheckpointAction
	if !r.Exit {
		actions = append(actions, runc.LeaveRunning)
	}
	// keep criu work directory if criu work dir is set
	work := r.WorkDir
	if work == "" {
		work = filepath.Join(p.WorkDir, "criu-work")
		defer os.RemoveAll(work)
	}
	if err := p.runtime.Checkpoint(ctx, p.id, &runc.CheckpointOpts{
		WorkDir:                  work,
		ImagePath:                r.Path,
		AllowOpenTCP:             r.AllowOpenTCP,
		AllowExternalUnixSockets: r.AllowExternalUnixSockets,
		AllowTerminal:            r.AllowTerminal,
		FileLocks:                r.FileLocks,
		EmptyNamespaces:          r.EmptyNamespaces,
		ParentPath:               r.ParentPath,
	}, actions...); err != nil {
		dumpLog := filepath.Join(p.Bundle, "criu-dump.log")
		if cerr := copyFile(dumpLog, filepath.Join(work, "dump.log")); cerr != nil {
			log.G(ctx).WithError(cerr).Error("failed to copy dump.log to criu-dump.log")
		}
		return fmt.Errorf("%s path= %s", criuError(err), dumpLog)
	}
	return nil
}
```

这里可以读出 checkpoint 的行为和限制：

- `r.Exit` 为 `false` 时会给 runc 追加 `LeaveRunning`，即 dump 后容器继续运行；否则 runc 在 checkpoint 后停止该容器。CLI 的 `--leave-running` 对应前者，`docker start --checkpoint` 再从保存的目录恢复。
- `AllowOpenTCP`、`AllowExternalUnixSockets`、`AllowTerminal`、`FileLocks`、`EmptyNamespaces` 等开关直接透传给 runc/CRIU；进程有外部连接、终端或文件锁时，默认参数经常会失败，需要按实际负载评估。
- 临时 `criu-work` 默认放在容器 bundle 目录下，结束即删除；崩溃或失败时会把 `dump.log` 复制为容器 bundle 下的 `criu-dump.log`，这是排查 checkpoint 失败的第一手材料。

命令层示意（先确认本机 CLI 与 daemon 是否支持）：

```bash
# 检查客户端是否提供实验性子命令
docker checkpoint --help

# 创建 checkpoint：默认会让容器停止；--leave-running 保留运行
docker checkpoint create --leave-running web ckpt-20261225
docker checkpoint ls web

# 从 checkpoint 恢复（容器名与 checkpoint 名对应）
docker start --checkpoint ckpt-20261225 web

# 删除不再需要的 checkpoint
docker checkpoint rm web ckpt-20261225
```

生产上要把它和常规高可用手段分开看：

- **不是备份方案**：checkpoint 只覆盖进程状态与部分运行时上下文，不替代 volume 快照、数据库备份，也不保证跨内核版本、跨主机恢复成功。
- **内核与 CRIU 强耦合**：CRIU 是宿主机侧能力，checkpoint 能否创建取决于宿主机/运行时是否具备并可执行 CRIU，而不是容器里有没有装 CRIU；内核版本、rootfs 挂载、设备与网络命名空间变化都会影响恢复。上线前必须在同版本内核与同样网络/存储拓扑上做恢复演练。
- **磁盘与清理**：checkpoint 目录会占用 daemon 数据盘，可能包含大量进程内存镜像；建立清理策略并监控磁盘，删除走 `docker checkpoint rm` 或明确的生命周期脚本，不要直接手删 daemon 目录。
- **访问面**：checkpoint API 能指定目录、会接触运行中进程；只在内网受控管理面开放，审计 `ActionCheckpoint` 事件。

## Dockerfile Checks and Build Validation

BuildKit v0.35.2 已把 Dockerfile linter 做成前端的一部分，`docker build --check .` 不产出镜像，只解析 Dockerfile 与构建上下文并输出 BuildKit 检查规则的结果。它关注的是“这次构建会不会踩坑”，与 hadolint 的风格/安全规则互补，但比 hadolint 更了解构建上下文。

`# check=` 有两种典型位置。Dockerfile 顶部的全局解析器指令在 `newRuleLinter` 中读取：

```go
// buildkit frontend/dockerfile/dockerfile2llb/convert.go
func newRuleLinter(dt []byte, opt *ConvertOpt) (*linter.Linter, error) {
	var lintConfig *linter.Config
	if opt.Client != nil && opt.Client.LinterConfig != nil {
		lintConfig = opt.Client.LinterConfig
	} else {
		var err error
		lintOptionStr, _, _, _ := parser.ParseDirective("check", dt)
		lintConfig, err = linter.ParseLintOptions(lintOptionStr)
		if err != nil {
			return nil, errors.Wrapf(err, "failed to parse check options")
		}
	}
	lintConfig.Warn = opt.Warn
	return linter.New(lintConfig), nil
}
```

随后，写在阶段或某条指令前的 `# check=...` 注释由 `WithMergedConfigFromComments` 合并为局部配置（`buildDispatchStates` 合并阶段注释，指令分派前合并指令注释）：

```go
// buildkit frontend/dockerfile/linter/linter.go
func (lc *Linter) WithMergedConfigFromComments(comments []string) *Linter {
	if comments == nil {
		return lc
	}

	for _, comment := range comments {
		p := parser.DirectiveParser{}
		p.SetComment("")

		d, _ := p.ParseLine([]byte(comment))
		if d == nil || d.Name != "check" {
			continue
		}

		v, _, _ := strings.Cut(d.Value, " ")
		lintConfig, err := ParseLintOptions(v)
		if err != nil {
			return lc
		}
		return lc.WithMergedConfig(lintConfig)
	}
	return lc
}
```

`ParseLintOptions` 识别三类选项：`skip=规则名,规则名`（或 `skip=all`）、`experimental=规则名`（或 `experimental=all`）、`error=true|false`。全局指令的 `error=true` 会把本次执行中触发的规则汇总成错误，让检查或构建直接失败；否则默认按警告输出。规则执行时，`Run` 会跳过已废弃规则，实验性规则需要显式启用，其他规则只要没有被 `skip` 就会执行并记入 `CalledRules`。注意局部合并只覆盖 `skip` 与 `experimental` 配置，`ReturnAsError` 不会被局部注释改写，所以阻断开关应写在顶部全局指令里。

规则本身定义在 `ruleset.go` 中，下面几条直接对应构建风险：

```go
// buildkit frontend/dockerfile/linter/ruleset.go
RuleSecretsUsedInArgOrEnv = LinterRule[func(string, string) string]{
	Name:        "SecretsUsedInArgOrEnv",
	Description: "Sensitive data should not be used in the ARG or ENV commands",
	URL:         "https://docs.docker.com/go/dockerfile/rule/secrets-used-in-arg-or-env/",
	Format: func(instruction, secretKey string) string {
		return fmt.Sprintf("Do not use ARG or ENV instructions for sensitive data (%s %q)", instruction, secretKey)
	},
}
RuleInvalidDefaultArgInFrom = LinterRule[func(string) string]{
	Name:        "InvalidDefaultArgInFrom",
	Description: "Default value for global ARG results in an empty or invalid base image name",
	URL:         "https://docs.docker.com/go/dockerfile/rule/invalid-default-arg-in-from/",
	Format: func(baseName string) string {
		return fmt.Sprintf("Default value for ARG %v results in empty or invalid base image name", baseName)
	},
}
RuleFromPlatformFlagConstDisallowed = LinterRule[func(string) string]{
	Name:        "FromPlatformFlagConstDisallowed",
	Description: "FROM --platform flag should not use a constant value",
	URL:         "https://docs.docker.com/go/dockerfile/rule/from-platform-flag-const-disallowed/",
	Format: func(platform string) string {
		return fmt.Sprintf("FROM --platform flag should not use constant value %q", platform)
	},
}
RuleCopyIgnoredFile = LinterRule[func(string, string) string]{
	Name:        "CopyIgnoredFile",
	Description: "Attempting to Copy file that is excluded by .dockerignore",
	URL:         "https://docs.docker.com/go/dockerfile/rule/copy-ignored-file/",
	Format: func(cmd, file string) string {
		return fmt.Sprintf("Attempting to %s file %q that is excluded by .dockerignore", cmd, file)
	},
}
```

- `SecretsUsedInArgOrEnv`：`ARG`/`ENV` 中的密钥会进入镜像历史或最终配置，应该改用 BuildKit secret mount（`RUN --mount=type=secret`）或运行时注入。
- `InvalidDefaultArgInFrom`：全局 `ARG` 的默认值让 `FROM` 解析成空镜像名或非法镜像名，常见于 CI 传参遗漏。
- `FromPlatformFlagConstDisallowed`：在 `FROM --platform` 写死具体平台，会让多架构构建结果与目标平台脱节；应使用 `$BUILDPLATFORM`、`$TARGETPLATFORM` 等预定义参数。
- `CopyIgnoredFile`：`COPY`/`ADD` 试图复制被 `.dockerignore` 排除的文件，这类问题只有结合真实构建上下文才能发现，正是 BuildKit 检查相对独立 linter 的价值。

一个可落地的最小配置：

```dockerfile
# syntax=docker/dockerfile:1
# check=error=true

FROM golang:1.25 AS build
WORKDIR /src
COPY . .
RUN go build -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /out/app
ENTRYPOINT ["/out/app"]
```

```bash
# 只跑检查，不构建镜像
docker build --check .
docker buildx build --check .

# 需要临时豁免某条规则时，在 Dockerfile 对应位置写：
#   # check=skip=JSONArgsRecommended
# 全局豁免写顶部： # check=skip=JSONArgsRecommended;error=true
# 需要实验性规则时显式开启，不要长期使用 experimental=all：
#   # check=experimental=InvalidDefinitionDescription
```

生产落地建议：

- **两段式检查**：CI 先跑 hadolint 抓格式/常见安全规则，再跑 `docker build --check` 抓上下文相关规则（被 `.dockerignore` 排除、平台不匹配、变量未定义等）；两者都通过才进入构建。
- **阻断策略**：受保护分支的 Dockerfile 顶部固定 `# check=error=true`，或由流水线解析 `--check` 输出并设置门禁；规则豁免必须具体到规则名并附原因，禁止 `skip=all` 长期存在。
- **检查不等于安全扫描**：`--check` 不看 OS 包漏洞、不分层扫 secret、不做 SBOM；构建检查通过后仍要对 digest 做漏洞扫描、SBOM 与签名。

## CLI Toolbox: Scaffolding, Debugging and Model Runner

这些能力属于 Docker CLI 插件/Desktop 工具箱，**不属于容器运行时内核**；它们方便开发与排障，但不应写进镜像启动路径或当作生产依赖。

- **`docker init`**：按项目类型生成 `Dockerfile`、`compose.yaml`、`.dockerignore`、README 等初始文件。适合新项目起步，不适合直接放进受控生产流水线；生成后要检查基础镜像是否固定版本/digest、端口与健康检查是否合理、`.dockerignore` 是否排除了密钥与构建垃圾。
- **`docker debug`**：给“没有 shell、启动即退、distroless”的容器或镜像接入工具箱，排查文件系统、网络、进程与配置。它不修改原镜像，但会引入额外调试容器/权限；生产环境要限定到受控账号并留审计。它通常由 Docker Desktop/订阅随附，独立 Engine 主机应先确认 `docker debug --help` 是否存在。
- **`docker scout`**：面向 Docker 生态的 SBOM 与 CVE 快速查看、镜像比较、修复建议；适合在开发机和流水线里对 registry 中的 tag/digest 做初筛。数据与推荐依赖 Scout 服务/同步策略，隔离环境仍需离线 `trivy`/`grype` 等方案。
- **`docker model` / Docker Model Runner**：把模型权重当作 OCI 制品分发并在本地运行推理，解决“模型文件怎么拉取、缓存、暴露本地推理接口”的问题；它不是业务容器编排，不要把模型权重打进业务镜像，也不要默认把推理端口暴露到公网。
- **Docker Hardened Images（DHI）**：官方硬化基础镜像目录，提供比通用发行版镜像更小的内容面以及 SBOM/provenance 等供应链材料；它是镜像选型而非命令。使用前核对许可证、架构、libc 兼容性、是否带 shell（很多调试方式会失效），并把 digest 固定到部署清单。

## Tool Map by Task

| 任务 | 首选 | 说明 |
| :-- | :-- | :-- |
| 看容器/镜像的本机元数据 | `docker inspect`、`docker history`、`docker diff` | 先确认当前 context 指向哪个 daemon；不需要额外工具 |
| 检查 Dockerfile 写法 | `docker build --check` + `hadolint` | 前者结合构建上下文，后者覆盖独立风格/安全规则；见上节 |
| 看镜像里到底有什么 | `dive <img>` | 层与文件树；CI 里也能用 `--ci`；`docker history` 只能看指令级摘要 |
| 复制/检查镜像，不需要 daemon | `skopeo inspect/copy`、`crane`、`docker buildx imagetools inspect` | `imagetools` 依赖 buildx 但不拉整份镜像；skopeo/crane 更适合 registry 间搬运与离线导入 |
| 扫漏洞与生成 SBOM | `docker scout` / `trivy` / `syft` + `grype` | 原生 scout 适合 Docker 生态初筛；离线/CI 常用 trivy 或 syft+grype |
| 不装 Docker 也能跑容器 | `nerdctl` / `podman` | 前者配合 containerd/buildkitd，后者无 daemon |
| 多架构构建 | `docker buildx build --platform` | QEMU / 原生节点；见 [buildx](/docs/CS/Container/Docker/buildx.md) |
| 校验镜像签名与证明 | `cosign verify` / `docker scout` / `buildx imagetools` | 供应链验证见 [SupplyChain](/docs/CS/Container/SupplyChain.md) |
| 容器没有 shell 时排障 | `docker debug`（可用时）→ `docker run --entrypoint` → `nsenter` | 逐级增加侵入性；`nsenter` 只在受控环境使用 |
| 集群内看运行时 | `crictl ps`、`ctr -n k8s.io images ls` | 节点上无 dockerd 时用；见 [containerd](/docs/CS/Container/k8s/containerd.md) |
| 冻结/恢复运行进程 | `docker checkpoint`（实验性） | 仅限 CRIU 支持且同环境可恢复的场景；见上节 |

## Reverse Engineering

![反推：从容器或镜像回到它是怎么来的](img/tools-reverse.svg)

<p style="text-align: center;">图 2. 反推工具：容器元数据 → 近似 run 参数，镜像层 → 文件变化，镜像历史 → 近似 Dockerfile；反推结果永远是近似，不能替代源码与 attestation。</p>

反推工具按数据源分三类，适合缺少源码或接手遗留镜像时快速摸清情况：

- **从容器元数据还原启动方式**：`runlike <container>` 读取 `inspect` 结果拼出近似 `docker run`；`whaler` 可批量扫描镜像内 shell/文件。容器已删除就没有元数据，只能从镜像历史反推。
- **从镜像层看文件与体积**：`dive` 逐层浏览文件树与浪费评估；`crane export` 导出扁平文件系统看最终内容；`docker diff` 则只能看运行中容器相对镜像层的增删改。
- **从历史还原 Dockerfile**：`dfimage`、`dedockify` 等根据 `history` 与层信息拼出近似指令。被 squash 的层、多阶段构建、`ARG`/`ENV` 展开、构建缓存都会让结果偏离原始 Dockerfile。

反推的边界要在使用前说清楚：它不能恢复构建时 secret、不能证明镜像来源、也不能替代签名/attestation。能拿到源码仓库与 digest 时，以源码和 `--provenance`/SBOM 为准；反推只用于排障、迁移评估和“这镜像大概怎么来的”的第一轮判断。

## Image Inspection and Manipulation

```bash
# 不需要 daemon，直接看远端镜像的 manifest/配置
skopeo inspect docker://registry-1.docker.io/library/nginx:stable
skopeo copy docker://nginx:stable docker://registry.example.com/nginx:stable
crane digest nginx:stable
crane manifest nginx:stable | jq .

# 通过 buildx 看 registry 里的多平台 manifest 与 digest，不需要先 pull
docker buildx imagetools inspect registry.example.com/app:latest

# 直接下载远端镜像为 tar，不经过 dockerd
skopeo copy docker://nginx:stable docker-archive:./nginx.tar

# 看层结构与无用文件
dive nginx:stable
# 导出扁平文件系统（调试用）
crane export nginx:stable - | tar -tvf -
```

- **`skopeo` 与 `crane` 的差别**：`skopeo` 偏“搬运”（registry ↔ dir/oci/docker-archive），`crane` 偏“检查与篡改”（manifest、digest、append、mutate）；两者都不需要 daemon，适合 CI 与 air-gap。
- **`ctr` 不是 Docker CLI 的替代**：它直接操作 containerd，namespace 必须用 `-n k8s.io` 才看得到 K8s 的镜像；`ctr images pull` 不会像 `docker pull` 那样自动解压注册到 docker 侧。
- **`dive` 的 score**：是启发式评分，不是优化目标；重点看“哪层白送了缓存/包管理器残留”。
- **`docker buildx imagetools`** 是原生工具里最接近 `skopeo inspect` 的入口，但它仍依赖 buildx 插件与当前 builder/凭据；纯 registry 检查、跨仓库复制或离线搬运优先 `skopeo`/`crane`。

## Scanning and Supply Chain

```bash
# 原生初筛（可用性依插件/许可证）
docker scout quickview registry.example.com/app:1.4.2
docker scout cves registry.example.com/app@sha256:...

# 离线/自托管更常用的组合
trivy image --severity HIGH,CRITICAL registry.example.com/app@sha256:...
trivy image --format cyclonedx --output sbom.json registry.example.com/app@sha256:...
trivy fs --scanners secret,misconfig .
hadolint Dockerfile
syft registry.example.com/app@sha256:... -o cyclonedx-json=sbom-syft.json
grype sbom:sbom-syft.json
cosign verify --certificate-identity-regexp '.*' --certificate-oidc-issuer ... registry.example.com/app@sha256:...
```

- **扫描对象用 digest 而不是 tag**：tag 会漂移；镜像扫描、SBOM、签名验证都应围绕同一个 digest，结果才可复现、可归档。
- **`trivy image` vs `trivy fs`**：`image` 看最终镜像里的 OS 包与语言依赖；`fs` 扫源码、配置与 secret，两者互补。
- **SBOM 工具的关系**：`syft` 生成、`grype` 扫描；`trivy` 也能出 CycloneDX/SPDX；BuildKit 的 `--sbom=true` 会在构建时附加 SBOM attestation，但 CI 仍需独立扫描和签名。
- **扫描结果只代表“已知 CVE 数据库”**：不能证明镜像安全；发行版基础镜像 + 固定 digest + 及时重建比一次扫描更重要。原生 `docker scout` 也不替代离线扫描能力，隔离环境要有本地 DB 更新方案。

## Runtimes and Builders

- **`nerdctl`**：containerd 的 Docker 兼容 CLI，配合 `buildkitd` 直接用 BuildKit；K8s 节点上常用它代替 `docker`（没有 dockerd）。
- **`podman`**：无 daemon、默认 rootless、支持 pod；`podman build` 与 Buildah 集成。兼容大部分 `docker` 子命令，但 `podman system service` 才提供 Docker API socket。
- **`buildx`**：Docker CLI 的构建插件，管 driver（docker-container / kubernetes / remote 等）与多平台；`docker buildx create --use`。构建器、缓存、导出和 attestation 的细节放到 [buildx](/docs/CS/Container/Docker/buildx.md) 与 [BuildKit](/docs/CS/Container/Docker/buildkit.md)。
- **`lima` / `colima`**：macOS 上提供 Linux 虚拟机跑容器运行时；`lima` 更通用（可跑 containerd/k3s），`colima` 面向 Docker/containerd 开箱即用。
- **`kind` / `minikube`**：本机 Kubernetes 集群，用于验证 K8s 清单与策略。
- **`docker context`**：不是运行时，但决定前面这些命令究竟连到哪台 daemon；远程 SSH 上下文与本地 Desktop 上下文的网络、存储和 CPU 架构都不同，构建前先确认目标。

## Dockerfile and Debugging

```bash
# 先做静态检查与上下文检查
hadolint Dockerfile
docker build --check .

# 反推与镜像对比
dive --ci app:latest
docker buildx imagetools inspect registry.example.com/app:latest

# 覆盖入口排查启动失败（镜像里有 shell 时）
docker run --rm -it --entrypoint sh app:latest

# 无 shell 镜像优先用工具箱，而不是重建镜像或盲目 nsenter
docker debug app:latest

# 调试宿主机命名空间，仅限受控环境
docker run --rm --privileged --pid=host app:latest nsenter -t 1 -m -u -i -n -p sh
```

- **`--entrypoint sh`** 在处理“容器启动即退”的镜像时最有用：先确认镜像内有没有 shell 和文件；distroless 镜像通常会失败，改用 `docker debug` 或临时 debug sidecar。
- **`nsenter --privileged --pid=host`** 只在受控调试环境用，不能进生产脚本；它会绕过容器隔离边界。
- **Dockerfile 检查分工**：`hadolint` 做独立 lint，`docker build --check` 做上下文感知的 BuildKit 检查；层数优化看 `dive`，构建性能回到 [BuildKit](/docs/CS/Container/Docker/buildkit.md) 的缓存挂载与多阶段。
- **调试工具也要留痕**：`docker debug`、临时 `--entrypoint` 容器、`nsenter` 都应在受控账号与审计下使用，排障后清理临时容器与挂载。

## Selection Guidance

- **只装了一个 Docker** → 先用原生能力：`docker inspect/history/diff`、`docker build --check`、`docker buildx`、`docker events/stats`；再按需加 `dive`、`trivy`、`hadolint` 覆盖看、扫、查。
- **要构建多架构/远程 builder** → `buildx`（Docker 自带插件）+ 原生 ARM 节点，不依赖 QEMU；先确认 context 与 builder 的关系。
- **节点只有 containerd** → `nerdctl`（Docker 兼容）或 `crictl`（K8s 原生）。
- **要无 daemon/更强隔离** → `podman` 或 Buildah；迁移成本主要在 socket 与 `--privileged` 用法。
- **CI 供应链门禁** → `docker build --check` + `buildx` 的 SBOM/provenance + `trivy`/`grype` + `cosign`；原生 `docker scout` 可用于开发侧初筛；配合 [SupplyChain](/docs/CS/Container/SupplyChain.md)。
- **容器里没有 shell 或已退出** → 在可用时优先 `docker debug`；没有该能力时用同基础镜像的 debug sidecar，最后才考虑宿主机 `nsenter`。
- **需要进程冻结/恢复** → 仅当运行环境具备 CRIU、内核与网络拓扑可复现、且已做恢复演练时使用 `docker checkpoint`；否则用重启、重调度与持久化外部状态解决高可用。

## Production Practices

**CI 流水线门禁（按顺序）**：

```bash
# 0. Dockerfile 与上下文静态检查（规则违规可作为错误阻断；固定工具版本）
docker build --check .
docker run --rm -i hadolint/hadolint:v2.14.0 hadolint - < Dockerfile

# 1. 构建并按 digest 产出 SBOM 与证明（BuildKit）
docker buildx build --sbom=true --provenance=mode=max --push -t registry.example.com/app:1.4.2 .
DIGEST=$(docker buildx imagetools inspect registry.example.com/app:1.4.2 --format '{{json .Manifest.Digest}}' | tr -d '"')

# 2. 镜像漏洞扫描（以 digest 为对象，失败即阻断）
trivy image --exit-code 1 --severity HIGH,CRITICAL registry.example.com/app@$DIGEST

# 3. 生成 SBOM 存档并签名（cosign 以 digest 为对象）
syft registry.example.com/app@$DIGEST -o cyclonedx-json=sbom-app.json
cosign sign --yes registry.example.com/app@$DIGEST
cosign attest --yes --predicate sbom-app.json --type cyclonedx registry.example.com/app@$DIGEST
```

- **扫描对象是 digest 而不是 tag**：tag 会被覆盖，digest 与当时签名/证明一一对应；扫描结果与 SBOM 按 digest 存档，保留期与镜像一致（不少于生产存活期）。
- **在门槛处固定工具版本**（容器镜像或版本化二进制），`trivy` / `hadolint` / `cosign` 的规则与参数在版本间变化；流水线升级工具同样要走评审。
- **漏洞库时效**：`trivy` 首次运行会拉 DB；离线 CI 定时同步 DB 并挂载，或定期在联网的扫描机上重扫已部署的 digest（镜像没变但 CVE 库在变）。
- **严重度分级**：阻断只对 Critical/High 的“已修复且可利用”漏洞，其余记录并设修复 SLA；用 VEX / `.trivyignore` 记录每条豁免的原因与到期日，不能无期限忽略。
- **扫描范围**：镜像层（OS 包 + 语言依赖）、源码依赖（`trivy fs --scanners vuln,secret,misconfig`）、IaC（Terraform/K8s YAML）、secret 泄漏；四类分别配置门禁。

**SBOM 与签名资产**：

- SBOM 用 CycloneDX 或 SPDX，随镜像一起进仓库（通过 attachments/referrers），并在制品库建立“digest → SBOM / 证明 / 签名”索引；事故追查时从 digest 反查组件清单。
- 准入侧（Kyverno `verifyImages` 或 cosign policy-controller）只校验 digest 是否被可信身份签过；不要让“扫描通过”替代“签名验证”。
- 发行镜像的 SBOM 要能回答“这次 CVE 影响哪些已发布版本”：以 SBOM 为输入对历史 digest 批量查（`trivy sbom`、`grype sbom:...`），而不是翻镜像。

**供应链与制品可控**：

- 内网/隔离环境：`skopeo copy docker://... oci:./layout` 或 `crane pull --format=oci` 把镜像以 OCI layout 转入，再 `skopeo copy oci:./layout docker://internal-registry/...` 进内网仓库；签名与 SBOM 一并搬运。
- 构建机/开发机不要混：构建与扫描在独立 runner / 构建机上跑，开发机只做只读检查；工具能直连生产 registry 时用只读凭据。
- 镜像提升（promotion）：同一 digest 从 dev → staging → prod，不重新构建；提升动作由 CI 记录审批并改部署清单里的 digest。
- 告警：每天对线上运行的 digest 做一次回归扫描（或订阅 CVE 情报回查 SBOM），有新增 Critical 即工单；工具本身也要定期升级（scan 工具自身的 CVE 同样要修）。

**原生工具与插件治理**：

- 同类工具收敛到 2–3 个，避免每个人都装一套；镜像检查（`dive`/`skopeo`/`crane`）、扫描（`trivy`/`grype`/`scout`）、签名（`cosign`）各留一个主力，其余按需。
- CLI 插件是可执行程序，纳入主机/镜像供应链管理：固定来源与版本，限制 `~/.docker/cli-plugins` 写权限；daemon socket 与 TLS 凭据等价高权限，不要把宿主机 Docker 上下文暴露给普通租户。
- 工具输出接入平台而非口头传达：扫描结果上传到安全平台/制品库，带 digest 与流水线链接；本地临时扫描不替代流水线门禁。
- 在受限网络中使用：`trivy` 离线 DB、`dive --source docker-archive`、`skopeo` 的本地目录传输；这些都不依赖 Docker Hub 可达。
- `docker init` 生成的文件、`docker debug` 的临时介入、`docker checkpoint` 的恢复动作都要走评审/审计；脚手架和调试能力不进入生产镜像构建路径。

## Pitfalls

- **把 `docker build --check` 当成漏洞扫描**：它只做 Dockerfile/上下文静态检查，不查 OS 包 CVE；漏洞扫描、SBOM、签名是后续独立门槛。
- **混淆 `# check` 的全局与局部配置**：没有 `# check=error=true` 时违规多为警告；顶部的 `# check=error=true` 才是全局阻断，紧贴某条指令的 `# check=skip=...` 只合并局部 `skip`/`experimental`，不会改写全局错误策略，也不能写在无关的说明性注释后面。
- **把 checkpoint 当快照/备份**：它依赖宿主机 CRIU、内核和运行时拓扑，不能保证跨主机恢复；失败时先看容器 bundle 下的 `criu-dump.log`。
- **插件可用性假设错误**：`docker debug`、`docker init`、`docker scout`、`docker model` 是否随安装包提供取决于 Docker Desktop/CLI 版本、插件与许可证；独立 Engine 主机先用 `docker <cmd> --help` 确认。
- **context 与 builder 混用**：切了 `docker context` 仍可能用旧的 buildx builder；构建平台、缓存、推送凭据和 registry 解析都在 builder/daemon 一侧，脚本里要显式固定。
- **`skopeo`/`crane` 拉私有仓库**要配 `--creds` 或 `~/.docker/config.json`；它们不会自动继承 Docker 的全部 credential helper 行为，私有仓库要实测认证方式。
- **`trivy` 首次扫会下载漏洞库**：离线环境要 `--offline-scan` 或预置 DB；`docker scout` 也有数据同步/网络前提。
- **`dive` 对多阶段/巨大镜像较慢**；在 CI 里用 `--ci` 并设阈值。
- **`podman` 与 Docker 的镜像存储不共享**（除非都配置同一 `docker-archive`/registry），本地 `docker images` 看不到 podman 镜像。
- **工具版本差异**：`buildx`、`trivy` 参数变动频繁，脚本里固定版本镜像（如 `aquasec/trivy:<version>`）跑。

## Reading Order

- 原生构建链：读 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)、[BuildKit](/docs/CS/Container/Docker/buildkit.md) 与 [buildx](/docs/CS/Container/Docker/buildx.md)。
- 镜像格式与仓库交互：读 [Docker 镜像](/docs/CS/Container/Docker/image.md) 与 [Registry](/docs/CS/Container/Docker/registry.md)。
- 运行与安全边界：读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)、[Docker 安全](/docs/CS/Container/Docker/security.md) 与 [containerd](/docs/CS/Container/k8s/containerd.md)。
- 平台与供应链：读 [Desktop](/docs/CS/Container/Docker/desktop.md)、[Docker API](/docs/CS/Container/Docker/api.md) 与 [SupplyChain](/docs/CS/Container/SupplyChain.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)
- [BuildKit](/docs/CS/Container/Docker/buildkit.md)
- [buildx](/docs/CS/Container/Docker/buildx.md)
- [SupplyChain](/docs/CS/Container/SupplyChain.md)

## References

1. [Docker CLI — checkpoint](https://docs.docker.com/reference/cli/docker/checkpoint/)
2. [Docker Build checks](https://docs.docker.com/build/checks/)
3. [Docker CLI — context](https://docs.docker.com/reference/cli/docker/context/)
4. [Docker CLI — init](https://docs.docker.com/reference/cli/docker/init/)
5. [Docker CLI — debug](https://docs.docker.com/reference/cli/docker/debug/)
6. [Docker Scout — Official site](https://docs.docker.com/scout/)
7. [Docker Model Runner](https://docs.docker.com/ai/model-runner/)
8. [Docker Hardened Images](https://docs.docker.com/dhi/)
9. [BuildKit — GitHub](https://github.com/moby/buildkit)
10. [containerd — GitHub](https://github.com/containerd/containerd)
11. [Skopeo — GitHub](https://github.com/containers/skopeo)
12. [crane — GitHub](https://github.com/google/go-containerregistry)
13. [dive — GitHub](https://github.com/wagoodman/dive)
14. [Trivy — Official site](https://trivy.dev/)
15. [hadolint — GitHub](https://github.com/hadolint/hadolint)
16. [nerdctl — GitHub](https://github.com/containerd/nerdctl)