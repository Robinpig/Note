## Introduction

镜像不是"一个文件"，而是一组**按内容寻址的对象**：index/manifest 描述层与平台，config 描述运行时默认值，layer 是文件系统的差分 tar。三者用 digest 互指，tag 只是指向某个 manifest digest 的可变指针。这条定义能直接解释日常现象：改一行代码只重传一层、`pull` 能复用本地已有层、`tag` 可以随便改而 digest 不能、同一份镜像能被 Docker / containerd / Podman / CRI-O 共用。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）+ OCI image-spec **v1.1.1**；源码片段取自 moby 模块快照 `v2.0.0-beta.31`（Engine 29 线）。Engine 29 新装默认使用 **containerd image store**，旧的 graphdriver 路径仅作迁移兼容。

## The Object Model

![镜像对象模型：manifest、config 与 layer](img/image-layers.svg)

<p style="text-align: center;">图 1. 从左到右：index/manifest 用 digest 指向 config 与各层；层解压后落到 snapshotter；容器启动时在顶层挂一个可写层。</p>

| 对象 | 内容 | 寻址方式 |
| :-- | :-- | :-- |
| **index**（manifest list） | 各平台的 manifest digest、平台信息；attestation 也挂在这里 | 自身有 digest |
| **manifest** | config 的 digest + 各 layer 的 digest 与大小 | 自身有 digest |
| **config** | `Env`、`Cmd`、`Entrypoint`、`User`、`WorkingDir`、`rootfs.diff_ids`、`history` | 自身有 digest |
| **layer** | 文件系统差分 tar（通常 gzip/zstd 压缩），含删除标记 `.wh.<name>` | digest = 未压缩内容哈希 |

config 里的 `rootfs.diff_ids` 与每一层一一对应，它们的 digest 是**未压缩**内容的哈希；manifest 里列的 `digest` 是**压缩后** blob 的哈希。这就是为什么改压缩算法会改变 manifest 的 digest 而 `diff_ids` 不变。

## Layers and Copy-on-Write

容器 rootfs = 只读层叠加 + 一个可写层，多数存储后端用 overlayfs 合并：

- **lowerdir**：镜像各层，只读；**upperdir**：容器可写层；**merged**：容器看到的合并视图。
- **首次写**：文件在 lower 层时，内核先 copy-up 到 upper（整份复制），再改写；改个 1GB 文件的几个字节也要复制整份。
- **删除**：在 upper 建 whiteout（字符设备 0/0）或 opaque 目录，表示"这层把下层文件遮住了"。

`docker diff` 能看到的是容器可写层相对镜像层的增删改——这层数据在容器删除时一起消失，因此数据库、日志、上传文件都不该只写在这里，持久化见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

## Talking to the Registry

- `pull`：`GET /v2/<repo>/manifests/<tag|digest>` 拿到 manifest → 读 config → 对每层并发拉 blob；本地已存在同 digest 的 layer 直接跳过。每拉完一个 blob 要按 digest 校验。
- `push`：先传 blob（POST 发起、PUT 完成），已存在则 HEAD 跳过，**最后** PUT manifest；manifest 引用了没上传的层会被拒。
- 认证是 token 模式：registry 返回 401 时带 `WWW-Authenticate`，客户端去 realm 换带 scope 的 Bearer token 再重试。
- 细节协议与鉴权见 [Docker Registry](/docs/CS/Container/Docker/registry.md)；生产级仓库见 [Harbor](/docs/CS/Container/Harbor.md)。

旧的 graphdriver 路径下，pull 的提交由 content store 的 writer 完成，同一 digest 重复提交会被当作已存在：

```go
// moby daemon/images/store.go
func (w *contentWriter) Commit(ctx context.Context, size int64, expected digest.Digest, opts ...content.Opt) error {
	err := w.Writer.Commit(ctx, size, expected, opts...)
	if err == nil || cerrdefs.IsAlreadyExists(err) {
		w.cs.addDigested(expected)
	}
	return err
}
```

## Pull Path: From Reference to Local Image

`docker pull repo:tag` 在 daemon 里落到 `ImageService.PullImage`：解析 platform、按 digest 拉取、校验层，最后还要处理一个历史遗留问题——单架构镜像被指定了不匹配的 `--platform` 时只告警不报错：

```go
// moby daemon/images/image_pull.go
func (i *ImageService) PullImage(ctx context.Context, ref reference.Named, options imagebackend.PullOptions) error {
	if len(options.Platforms) > 1 {
		// TODO(thaJeztah): add support for pulling multiple platforms
		return cerrdefs.ErrInvalidArgument.WithMessage("multiple platforms is not supported")
	}
	start := time.Now()

	var platform *ocispec.Platform
	if len(options.Platforms) > 0 {
		p := options.Platforms[0]
		platform = &p
	}

	err := i.pullImageWithReference(ctx, ref, platform, options.MetaHeaders, options.AuthConfig, options.OutStream)
	metrics.ImageActions.WithValues("pull").UpdateSince(start)
	if err != nil {
		return err
	}

	if platform != nil {
		// If --platform was specified, check that the image we pulled matches
		// the expected platform. This check is for situations where the image
		// is a single-arch image, in which case (for backward compatibility),
		// we allow the image to have a non-matching architecture. The code
		// below checks for this situation, and returns a warning to the client,
		// as well as logging it to the daemon logs.
		img, err := i.GetImage(ctx, ref.String(), imagebackend.GetImageOpts{Platform: platform})

		// Note that this is a special case where GetImage returns both an image
		// and an error: https://github.com/moby/moby/blob/v28.3.3/daemon/images/image.go#L186-L193
		if cerrdefs.IsNotFound(err) && img != nil {
			po := streamformatter.NewJSONProgressOutput(options.OutStream, false)
			progress.Messagef(po, "", `WARNING: %s`, err.Error())
			log.G(ctx).WithError(err).WithField("image", reference.FamiliarName(ref)).Warn("ignoring platform mismatch on single-arch image")
		} else if err != nil {
			return err
		}
	}

	return nil
}
```

这解释了两个常见现象：一是 `docker pull --platform` 对老式单架构镜像只给 WARNING，跑起来才在 exec 阶段报 `exec format error`；二是 daemon 一次只接受一个 platform，多平台镜像靠 manifest list 存在本地、在 `docker run` 时才选具体那一份。

## Pull Path in the containerd Image Store

上一节是旧的 `daemon/images`（graphdriver）实现；Engine 29 新装默认走 `daemon/containerd` 的 `ImageService`，对象落在 containerd 的 content store 与 snapshotter 里。它的入口 `PullImage` 先开一个 lease，再按 tag 或 digest 分发，最终调 containerd 客户端完成拉取与解包：

```go
// moby daemon/containerd/image_pull.go
// PullImage initiates a pull operation. baseRef is the image to pull.
// If reference is not tagged, all tags are pulled.
func (i *ImageService) PullImage(ctx context.Context, baseRef reference.Named, options imagebackend.PullOptions) (retErr error) {
	if len(options.Platforms) > 1 {
		// TODO(thaJeztah): add support for pulling multiple platforms
		return cerrdefs.ErrInvalidArgument.WithMessage("multiple platforms is not supported")
	}
	start := time.Now()
	defer func() {
		if retErr == nil {
			metrics.ImageActions.WithValues("pull").UpdateSince(start)
		}
	}()
	out := streamformatter.NewJSONProgressOutput(options.OutStream, false)

	ctx, done, err := i.withLease(ctx, true)
	if err != nil {
		return err
	}
	defer done()

	var platform *ocispec.Platform
	if len(options.Platforms) > 0 {
		p := options.Platforms[0]
		platform = &p
	}

	if !reference.IsNameOnly(baseRef) {
		return i.pullTag(ctx, baseRef, platform, options.MetaHeaders, options.AuthConfig, out)
	}

	tags, err := distribution.Tags(ctx, baseRef, &distribution.Config{
		RegistryService: i.registryService,
		MetaHeaders:     options.MetaHeaders,
		AuthConfig:      options.AuthConfig,
	})
	if err != nil {
		return err
	}

	for _, tag := range tags {
		ref, err := reference.WithTag(baseRef, tag)
		if err != nil {
			log.G(ctx).WithFields(log.Fields{
				"tag":     tag,
				"baseRef": baseRef,
			}).Warn("invalid tag, won't pull")
			continue
		}

		if err := i.pullTag(ctx, ref, platform, options.MetaHeaders, options.AuthConfig, out); err != nil {
			return fmt.Errorf("error pulling %s: %w", ref, err)
		}
	}

	return nil
}
```

- **lease 保护**：`i.withLease(ctx, true)` 给整个拉取过程加租约，拉下来的 manifest/config/layer blob 不会被 containerd 的 GC 在过程中清掉；`pullTag` 里如果本地已存在同名旧镜像，还会额外租住旧内容，拉取成功后把旧 digest 保留成 dangling image，避免正在用它的容器/镜像引用突然失去内容。
- **拉取与解包一起做**：`pullTag` 最终追加 `WithPullUnpack`、`WithPullSnapshotter` 和 `WithUnpackFetchAllContent`，所以 pull 结束时层已经展开成 snapshot（容器启动不再等解压）；只有 `lazyPull`（nydus、stargz 等远程 snapshotter）会跳过全部 blob 的下载，代价是镜像可能缺少本地 blob，`save`/`push` 前要留意。`docker pull` 期间看到的 `Pulling fs layer`、`Extracting` 进度，来自镜像 handler 里对每个 descriptor 的检查与 `c8dimages.Check` 的"本地已完整"判断。
- **一次只拉一个平台**：`PullImage` 明确拒绝多平台参数；`pullTag` 用 `platforms.Only(pullPlatform)` 匹配 manifest list，找不到匹配平台时把 containerd 的报错改写成 `no matching manifest for ... in the manifest list entries`（与 graphdriver 路径一致的可读消息）。拉取结束会输出 `Digest: sha256:...`，并向事件总线发 `pull` 事件、预热镜像身份缓存。
- **attestation 也拉**：`newReferrersForPull` 把 OCI referrers（cosign 签名、SBOM、provenance）挂进拉取流程，这解释了为什么在 containerd store 下 `docker inspect`/`docker image ls` 能看到更多与供应链相关的元数据，也是 `docker buildx` 产物校验能在同一套内容模型上工作的原因。
- **旧路径与新路径的差别**：graphdriver 时代"下载 blob"与"提交层目录"分两步走（`contentWriter.Commit` 落在 `daemon/images/store.go`），本地镜像列表由 daemon 自己维护；containerd store 下 blob（内容寻址）与 snapshot（解包后的文件系统）是两套数据结构，镜像登记在 containerd 的 images 服务里，daemon 通过 `daemon/containerd/image*.go` 适配成 Docker 对象。磁盘布局与 snapshot 命名见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

## Commands: What Each One Actually Does

| 命令 | 语义 |
| :-- | :-- |
| `docker images` | 列出本地镜像；`IMAGE ID` 是 config digest 的短前缀，不是 manifest digest |
| `docker tag A B` | 只加一个指向同一 digest 的名字，不复制数据 |
| `docker inspect image` | 看 config 字段与 RepoDigests |
| `docker history` | 看 config.history（构建步骤），与层不完全一一对应（`COPY` 可能合并） |
| `docker save / load` | 把镜像与层打成 tar（不保留多平台 index） |
| `docker image prune` | 删除无 tag 引用的悬空镜像 |
| `docker buildx imagetools inspect` | 读远端 index/manifest，不下载层 |

## Shrinking Images

1. **换小基础镜像**：alpine / distroless / scratch 的区别不只是体积，还有 libc（musl 对 glibc 依赖的程序不兼容）与调试工具缺失。
2. **多阶段构建**：编译产物拷贝进运行阶段，工具链不进最终镜像（见 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)）。
3. **合并 RUN 与清理缓存**：`apt-get update && apt-get install && rm -rf /var/lib/apt/lists/*` 要在同一条 RUN 里；跨层删文件只会再加一层 whiteout，不减小前一层。
4. **`.dockerignore`**：构建上下文越大，发给 daemon 的数据越多，缓存也越容易失效。
5. **不要 `docker commit`**：手工在容器里改完再 commit 会让层历史失真，无法复现。

## Supply Chain and Multi-Arch

- **digest 固定**：部署清单写 `repo@sha256:...`，按 tag 拉取的结果可被重新推送改变。
- **签名与 SBOM**：Sigstore cosign / Notation 与 BuildKit 的 `--provenance`、`--sbom` 产物都挂在 manifest digest 上；链路见 [供应链安全](/docs/CS/Container/SupplyChain.md)。
- **多平台**：`docker buildx build --platform linux/amd64,linux/arm64` 生成 manifest list；`docker pull --platform` 选其中之一。本地 `docker images` 只显示当前平台的那一份。

## Production Practices

- **按 digest 部署**：K8s / Compose / systemd 单元里写 `image: repo@sha256:<manifest digest>`；更新镜像时改 digest 而不是覆盖 tag。CI 里推完镜像后把 digest 写进制品或部署清单。
- **镜像保留策略**：节点上不要无限累积。`docker image prune -a --filter "until=168h"` 做定时任务，或交给 K8s 的 `imageGC` 阈值；执行前确认没有容器（含已停止）还在引用目标镜像。
- **磁盘水位**：镜像层、容器可写层、构建缓存共用一个 `data-root` 分区；80% 告警、90% 阻止新拉取。Engine 29 的 containerd store 下 `docker system df -v` 看的是 content store 占用。
- **拉取可靠性**：生产优先走内部 [Harbor](/docs/CS/Container/Harbor.md) 代理缓存或 mirror，避免直连 Docker Hub 受限于出口带宽与限流；TLS CA 要装进 `/etc/docker/certs.d/<registry>/ca.crt`。
- **构建产物**：多平台用 `docker buildx build --platform linux/amd64,linux/arm64 --push` 一次生成 manifest list；给最终镜像固定 `--provenance=true --sbom=true`，产物挂在 digest 上供校验。
- **大小基线**：运行镜像按语言给预算（Go 静态二进制 < 100MB、Java 分层镜像 < 300MB、Node < 200MB 之类）；超预算先在 CI 里用 `dive --ci` 或体积阈值拦截，而不是上线后再说。

## Pitfalls

- **镜像 ID 不是 manifest digest**：`docker images` 的 ID 是 config digest；`repo@sha256:...` 要的是 manifest digest，用 `docker inspect --format '{{index .RepoDigests 0}}'` 或 `imagetools` 取。
- **跨层删除不减小体积**：见上；用 `dive` 查每层增量。
- **squash 与安全**：把层压成一层确实变小，但也丢掉了层复用与历史可追溯性。
- **containerd image store**：Engine 29 下 `docker save`、`docker image ls` 的输出格式与老存储略有差别；排障先 `docker info | findstr /C:"Storage Driver"`。

## Reading Order

- 层与写时复制的底层：先读 [Docker 存储](/docs/CS/Container/Docker/storage.md)，再读 [overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md)。
- 构建：读 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md) 与 [BuildKit](/docs/CS/Container/Docker/buildkit.md)。
- 分发与签名：读 [Docker Registry](/docs/CS/Container/Docker/registry.md)、[Harbor](/docs/CS/Container/Harbor.md) 与 [供应链安全](/docs/CS/Container/SupplyChain.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)
- [Docker Registry](/docs/CS/Container/Docker/registry.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)

## References

1. [OCI Image Specification](https://github.com/opencontainers/image-spec)
2. [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec)
3. [overlayfs — Linux Kernel Documentation](https://docs.kernel.org/filesystems/overlayfs.html)
4. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
5. [dive — GitHub](https://github.com/wagoodman/dive)