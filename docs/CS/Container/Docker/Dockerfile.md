## Introduction

Dockerfile 是一份**构建图**的描述，不是一段按行执行的脚本。BuildKit 的 Dockerfile 前端先把文本解析成一列指令对象，再逐条翻译成 LLB（Low-Level Build）顶点：基础镜像是一个 Source 顶点，`RUN` 是一张 ExecOp 顶点，`COPY` 是一次 FileOp/CopyOp，最后把图交给 solver 求解。理解"哪条指令变成哪个顶点"，就能判断缓存为什么失效、为什么某一步没有并行、为什么层数无法按直觉减少。

> [!NOTE]
> 版本基线：BuildKit **v0.35.2**（2026-12-10，随 Engine 29.10.2）；Dockerfile 语法以 BuildKit 的 `frontend/dockerfile` 为准（当前 Dockerfile 前端版本线 v1）。源码片段取自 buildkit v0.35.2（Gitee 镜像克隆，tag 一致）。经典构建器（`DOCKER_BUILDKIT=0`）在 Engine 29 线已不推荐使用并计划移除（具体移除版本以官方 release notes 为准）。

## From Dockerfile to LLB

![Dockerfile：每条指令如何变成 LLB 的一步](img/dockerfile-llb.svg)

<p style="text-align: center;">图 1. 四段：解析成 instructions → dockerfile2llb 转成 LLB 顶点 → RUN 的挂载与安全选项落到 ExecOp → solver 求值并导出。</p>

- **解析**（`frontend/dockerfile/instructions`）：产出 `Command` 列表，每条带自己的结构体（`RunCommand`、`CopyCommand`、`EnvCommand` 等）。语法错误在这一步报，且报错带行号。
- **转换**（`frontend/dockerfile/dockerfile2llb`）：维护一个 `dispatchState` 链，每条指令把当前 `llb.State` 推进一格；`FROM` 开新状态，`RUN`/`COPY`/`ADD` 产生新顶点，`ENV`/`LABEL`/`WORKDIR`/`USER`/`EXPOSE` 只改镜像 config 元数据、不产生层。
- **求值**（solver）：按图并行；每个顶点的缓存键由输入摘要（源内容、命令行、环境、依赖层）决定，命中就复用快照。
- **导出**：默认 `image` exporter 把结果套成 manifest 与 config，同时可附带 `--provenance` / `--sbom` 的 attestation。

## Instruction Cheat Sheet

| 指令 | 是否产生层 | 要点 |
| :-- | :-- | :-- |
| `FROM` | 否（起点） | 可写 `AS stage` 做多阶段；`scratch` 是空镜像 |
| `RUN` | 是 | 支持 mount 语法（cache/secret/ssh/bind）；shell 形式走 `/bin/sh -c` |
| `COPY` | 是 | 从构建上下文或 `--from=<stage/image>` 复制；支持 `--chown`、`--chmod` |
| `ADD` | 是 | 多了自动解压 tar 与 URL 下载；优先用 `COPY` |
| `ENV` / `ARG` | 否 | `ENV` 进运行时；`ARG` 只在构建期，构建后不可见 |
| `WORKDIR` / `USER` | 否 | 影响后续指令与最终 config |
| `ENTRYPOINT` / `CMD` | 否 | 入口与默认参数；两者组合规则见下 |
| `EXPOSE` | 否 | 只是元数据，不发布端口 |
| `HEALTHCHECK` | 否 | config 字段；与 K8s Probe 不是一回事 |

### CMD vs ENTRYPOINT

- `ENTRYPOINT` 是可执行入口，`CMD` 是默认参数：`ENTRYPOINT ["nginx"]` + `CMD ["-g","daemon off;"]`，`docker run img -t` 会整体替换 `CMD`。
- 想让 `docker run img --help` 时参数追加进入口命令，必须用 **exec 形式**（`["可执行","参数"]`）；shell 形式会被包成 `/bin/sh -c "..."`，PID 1 变成 sh，信号转发给 sh 而不是应用。
- 两者都写在 Dockerfile 里时，只有最后一个 `CMD` 生效。

### ARG vs ENV

- `ARG` 在构建期可用（`--build-arg` 覆盖），`ENV` 写进镜像 config 对运行时可见。
- **secret 禁止用 ARG**：构建历史与 attestation 里能看到 `ARG` 值。用 `RUN --mount=type=secret`（见下）。
- `ARG` 在 `FROM` 之前声明才可用于 `FROM` 行；跨阶段复用要重新声明。

### COPY vs ADD

- `COPY` 只做复制；`ADD` 额外会解压本地 tar 与下载 URL。除了解压归档这一种情况，其余场景用 `COPY`。
- 目标目录语义：`COPY src /dst` 与 `COPY src /dst/` 结果一致（都会把 src 放进 dst/）；复制多个文件时目标必须以 `/` 结尾。

### EXPOSE vs -p

`EXPOSE 80` 只声明元数据与文档作用，不监听也不发布；真正发布端口是运行时的 `-p` / compose 的 `ports`。反过来不写 `EXPOSE` 也能 `-p 8080:80`。

### Other Notable Features

- **heredoc**：`RUN <<EOF ... EOF` 与 `COPY <<EOF /file` 可以在 Dockerfile 内写多行脚本/文件，不必再塞 base64。
- **多阶段**：每个 `FROM ... AS x` 是一个独立构建阶段，`COPY --from=x` 只取该阶段产物；未引用的阶段默认不进入最终镜像（除非显式 `--target` 构建）。
- **固定前端版本**：`# syntax=docker/dockerfile:1.x` 锁定 Dockerfile 前端版本，避免不同 BuildKit 版本解析差异。
- **`--platform=$BUILDPLATFORM`**：多平台构建时在构建器原生平台跑构建工具，再用 `TARGETOS/TARGETARCH` 交叉编译。

## BuildKit-Enhanced RUN Mounts

`RUN` 支持 `--mount`，这是 BuildKit 相对经典构建器最重要的语义扩展：

| mount 类型 | 作用 | 是否进层 |
| :-- | :-- | :-- |
| `type=cache` | 可跨构建复用的缓存目录（如包管理器缓存） | 否 |
| `type=secret` | 构建期临时注入敏感文件（如 `.netrc`） | 否 |
| `type=ssh` | 转发 SSH Agent（拉私有依赖） | 否 |
| `type=bind` | 从构建上下文或某阶段临时挂入 | 否 |

cache mount 的权限与属主由 `setCacheUIDGID` 在构建图里提前建目录确定——这是 LLB 层把"权限"也当作图的一部分的直观例子：

```go
// buildkit v0.35.2 frontend/dockerfile/dockerfile2llb/convert_runmount.go
func setCacheUIDGID(m *instructions.Mount, st llb.State) llb.State {
	uid := 0
	gid := 0
	mode := os.FileMode(0755)
	if m.UID != nil {
		uid = int(*m.UID)
	}
	if m.GID != nil {
		gid = int(*m.GID)
	}
	if m.Mode != nil {
		mode = os.FileMode(*m.Mode)
	}
	return st.File(llb.Mkdir("/cache", mode, llb.WithUIDGID(uid, gid)), llb.WithCustomName("[internal] setting cache mount permissions"))
}
```

## Build Context and .dockerignore

- 构建上下文会先打包发给 BuildKit（本地 `docker build` 经 session 上传，远程 buildx 走对象存储）。**上下文越小越快**。
- `.dockerignore` 在上下文发送前生效，但它不阻止用 `COPY --from` 拉外部阶段；`.git`、`node_modules`、本地数据文件要显式忽略。
- `COPY` 的源路径必须在上下文内；`../` 越界会被拒。

## Caching and Instruction Order

- 缓存键是**内容摘要**而不是时间戳：`COPY . .` 会让任意文件改动使后面所有层失效；先 `COPY package.json` + `RUN install`，再 `COPY . .` 是经典分层。
- `RUN apt-get update` 与 `install` 分在两条 RUN 会导致缓存过期后装到旧索引的包。
- `ARG` 参与后续指令的缓存键：改一个 `ARG` 会让依赖它的层失效。
- `--no-cache` 是全局关缓存，`--no-cache-filter=<stage>` 只对某阶段关。

## Multi-Stage Builds

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/app /app
USER nonroot:nonroot
ENTRYPOINT ["/app"]
```

- 构建工具链留在 `build` 阶段，最终镜像只有二进制与运行时。
- 阶段间可以共享 cache mount，但产物必须显式 `COPY --from`。
- `FROM build` 作为命名阶段引用时必须写在后面，或显式 `--target`。

没有 `--target` 时取最后一个阶段；指定 `--target` 时从阶段表里找对应名字，找不到会把已定义阶段列进错误信息：

```go
// buildkit v0.35.2 frontend/dockerfile/dockerfile2llb/convert.go
func (dctx *dispatchContext) resolveTarget() (*dispatchState, error) {
	if dctx.opt.Target == "" {
		return dctx.allDispatchStates.lastTarget(), nil
	}
	target, ok := dctx.allDispatchStates.findStateByName(dctx.opt.Target)
	if !ok {
		return nil, suggest.WrapError(errors.Errorf("target stage %q could not be found", dctx.opt.Target), dctx.opt.Target, dctx.allDispatchStates.names(), true)
	}
	return target, nil
}
```

## Anti-Patterns

- **`RUN apt-get upgrade` / `yum update`**：让构建不可复现且膨胀；基础镜像固定版本更可靠。
- **`COPY .` 在最前面**：破坏缓存。
- **把 secret 写进 `ARG` / `ENV` / 镜像层**：`docker history` 与镜像层都能看到；用 secret mount。
- **`latest` 标签做基础镜像**：上游漂移导致构建不可重复；用 digest 或明确版本。
- **`cmd1 && cmd2` 无 `set -e`**：shell 形式里前面的失败不会中止；用 `&&` 串或 `SHELL ["/bin/bash","-o","pipefail","-c"]`。
- **`docker commit` 改镜像**：不可复现、无历史，只在临时实验用。

## Production Practices

**基础镜像与可复现**：

- 基础镜像写 `repo:tag@sha256:...`（或 Renovate/Dependabot 自动更新 digest），不要 `latest`；`FROM` 用 `ARG BASE_IMAGE` 时给默认 digest，方便构建参数覆盖。
- Dockerfile 首行 `# syntax=docker/dockerfile:1` 锁前端版本；需要新特性（heredoc、`--mount`）时锁到具体 minor。
- 开启 BuildKit 默认的 provenance/SBOM：`docker buildx build --provenance=mode=max --sbom=true --push`，产物挂在 digest 上；需要可复现时间戳时构建加 `--build-arg SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)` 并在构建器侧应用。
- 构建参数不传密钥；`--build-arg` 的值会写进 provenance。

**镜像结构**：

- 多阶段构建：构建阶段带工具链，运行阶段用 distroless / scratch / 最小发行版；最终阶段 `USER` 非 root、不装 shell 与包管理器。
- 依赖层与源码层分离：先复制锁文件（`go.mod/go.sum`、`package-lock.json`、`pom.xml`）装依赖，再复制源码，最大化缓存命中。
- 清理与安装在同一条 `RUN`；`RUN --mount=type=cache` 加速依赖下载，`--mount=type=secret` 注入私有仓库凭据，`--mount=type=ssh` 拉私有 Git。
- 用 `COPY --chown` / `COPY --chmod` 而不是 `RUN chown`/`chmod`（后者多一层）；只读根运行时不需要在镜像里建可写目录。
- 打 OCI 标签：`org.opencontainers.image.source`、`revision`、`version`、`created`，便于溯源与合规审计。

**构建性能与 CI**：

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --cache-from type=registry,ref=registry.example.com/app:buildcache \
  --cache-to type=registry,ref=registry.example.com/app:buildcache,mode=max \
  --provenance=mode=max --sbom=true \
  --push -t registry.example.com/app:1.4.2 .
```

- 远程缓存放 registry（`mode=max` 缓存所有中间层），CI 每次冷启动构建器也能命中；
- `.dockerignore` 排除 `.git`、测试数据、`node_modules`、构建产物；上下文体积控制在几十 MB 内；
- CI 门禁：`hadolint Dockerfile` + 构建后 `trivy image` + 体积阈值；失败即阻断；
- `docker build --check`（BuildKit 内置 Dockerfile 检查）可在构建前发现 `latest`、缺 `USER`、冗余 `apt-get` 等问题；
- 不在 Dockerfile 里 `apt-get upgrade`、不 `curl | sh` 远程脚本、不把 `ADD <url>` 作为依赖安装方式（不可校验）。

**运行约定**：

- 入口用 exec 形式；需要 shell 调用时 `exec` 接管 PID 1；必要时内置 tini，见 [容器生命周期](/docs/CS/Container/Docker/lifecycle.md)。
- `EXPOSE` 只做文档，端口映射由运行环境给；`VOLUME` 慎用（匿名卷生命周期坑，见 [Docker 存储](/docs/CS/Container/Docker/storage.md)）。
- `HEALTHCHECK` 写进镜像便于单机与 Compose 使用，K8s 环境下以 `Probe` 为准。
- 镜像标签不可变：发布用 `1.4.2` / git sha，`latest` 只作开发便利；按 digest 部署。

## Reading Order

- 构建引擎内部：读 [BuildKit](/docs/CS/Container/Docker/buildkit.md)；多平台与 builder：读 [buildx](/docs/CS/Container/Docker/buildx.md)。
- 产物与分发：读 [Docker 镜像](/docs/CS/Container/Docker/image.md) 与 [Docker Registry](/docs/CS/Container/Docker/registry.md)。
- 供应链：读 [供应链安全](/docs/CS/Container/SupplyChain.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [BuildKit](/docs/CS/Container/Docker/buildkit.md)
- [buildx](/docs/CS/Container/Docker/buildx.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)

## References

1. [Dockerfile reference — Docker Docs](https://docs.docker.com/reference/dockerfile/)
2. [BuildKit — GitHub](https://github.com/moby/buildkit)
3. [Multi-stage builds — Docker Docs](https://docs.docker.com/build/building/multi-stage/)
4. [BuildKit Dockerfile frontend reference — GitHub](https://github.com/moby/buildkit/blob/master/frontend/dockerfile/docs/reference.md)
5. [Best practices for writing Dockerfiles — Docker Docs](https://docs.docker.com/build/building/best-practices/)