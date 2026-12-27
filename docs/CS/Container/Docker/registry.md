## Introduction

镜像仓库只做三件事：**按 digest 存 blob**（层与 config）、**按 tag 或 digest 存 manifest**、**鉴权**。其余都是客户端的事——解析 manifest、按 digest 选层、校验、解压、落盘。理解这一层之后，"push 慢""pull 404""401 还是 403""删了 tag 磁盘没降""换镜像加速器还是 429"这些问题的答案都能直接推出来。

但"客户端"在 Engine 里实际上有两条实现路径：老数据目录的 **graphdriver + `daemon/internal/distribution`**，以及 Engine 29 新装默认的 **containerd image store + `daemon/containerd`**。两条路径最终说的是同一套 distribution v2 协议，只是谁负责下载、重试、快照与落盘不同。

> [!NOTE]
> 版本基线：OCI distribution-spec **v1.1.1**（referrers API 已进规范）、OCI image-spec **v1.1.1**；私有仓库参考实现为 Distribution（`registry:2`，v2 协议）；Docker Engine **29**（29.10.2），源码片段取自 **moby 模块快照 `v2.0.0-beta.31`** 与 **containerd v2.4.2**。

## Protocol and Resource Model

![pull 与 push：manifest 和 blob 是两段传输](img/registry-flow.svg)

<p style="text-align: center;">图 1. 从左到右：`/v2/` 探测与 401 挑战 → 换 token → pull 先取 manifest 再并发拉 blob → push 先传 blob 最后 PUT manifest。</p>

| 资源 | 路径 | 说明 |
| :-- | :-- | :-- |
| repository | `/v2/<name>/...` | 名字可带多级路径，如 `library/nginx`；域名决定连哪个 registry |
| blob | `GET/HEAD /v2/<name>/blobs/<digest>` | 层与 config，按 digest 寻址、不可变 |
| upload | `POST /v2/<name>/blobs/uploads/` → `PATCH`/`PUT` | 分块上传或整体上传；返回 `Location` 作为上传会话 |
| manifest | `PUT/GET/HEAD /v2/<name>/manifests/<tag\|digest>` | 引用 config 与 layers；`Accept` 决定返回 schema2/OCI/index |
| tags | `GET /v2/<name>/tags/list` | 列举 tag，支持分页（`n` + `last`） |
| referrers | `GET /v2/<name>/referrers/<digest>` | OCI 1.1：查挂在某 digest 上的签名/SBOM/provenance 等 artifact |

**tag 是可变指针，digest 不可变**：`PUT` 到已有 tag 会覆盖指向；按 digest 拉取则永远得到同一份内容。一个常见误解是把"镜像名"当资源标识：`nginx:latest` 的解析结果是"registry 域 + repository 路径 + tag"，tag 再解析成 manifest digest；后面所有 blob 都由 manifest 和 config 里的 digest 决定，CLI 只负责发起请求与展示进度。

manifest 有三种形态，pull 时必须按类型分流：

- **schema2 / OCI manifest**：单平台镜像，`config` 指向 config blob（JSON），`layers` 是按顺序排列的层描述符。
- **manifest list / OCI image index**：多平台索引，按 `platform`（os/architecture/variant）选出匹配的子 manifest；`docker pull --platform` 选错的典型报错就是 `no matching manifest for linux/amd64 in the manifest list entries`。
- **OCI artifact manifest**：`artifactType` + `subject` 指向被描述的镜像 digest，签名、SBOM 与 attestation 走这条路径，兼可用 referrers API 反查。

## Two Engine Data Paths

![同一套 v2 协议，两条 Engine 数据路径](img/registry-paths.svg)

<p style="text-align: center;">图 2. 左中两列分别是经典 graphdriver 路径与 Engine 29 的 containerd image store 路径；两者都在右侧汇入同一套 `/v2/` 协议与仓库端存储。</p>

| 维度 | graphdriver 路径 | containerd image store 路径（Engine 29 新装默认） |
| :-- | :-- | :-- |
| 入口包 | `daemon/images` + `daemon/internal/distribution` | `daemon/containerd` |
| pull | `pull_v2.go` 解析 manifest，`DownloadManager` 并发下载到 layer store | `containerd.Client.Pull`，经 `remotes.Resolver` 拉 content 并 unpack 到 snapshotter |
| push | `push_v2.go` + `LayerUploadManager`，从 layer store 读层上传 | `containerd.Client.Push`，从 content store 读 blob，经 `remotes.Pusher` 上传 |
| 本地存储 | 镜像 config 在 `imageStore`、层在 `layerStore`、tag 在 `referenceStore` | OCI 内容在 content store，容器 rootfs 由 snapshotter 提供 |
| 排障特征 | `docker inspect` 有 `GraphDriver` 字段；`docker info` 显示 `overlay2` | 没有 `GraphDriver`；`docker info` 显示 `overlayfs`；多平台索引与 attestation 原生支持 |
| 凭据/代理 | `LookupPullEndpoints` 生成 endpoint 列表；`newRepository` 建 `PingV2Registry` 挑战与 token/basic handler | `daemon/hosts.go` 生成 `docker.RegistryHost` 列表；`daemon/containerd/resolver.go` 为每个 host 注入 authorizer |

两条路径对"镜像名 → registry 域"的规范化、对 `/etc/docker/certs.d` 的证书目录、对 `registry-mirrors` / `insecure-registries` 的配置语义是共享的，所以生产里改 daemon 配置不需要区分 backend；但"下载并发、断点续传、分块上传、layer 校验发生在哪"要按 backend 分开看。以下按协议顺序讲：先鉴权，再拉取，再推送，最后是仓库端与生产部署。

## Pull: Challenge, Endpoint and Download

### 先 Ping `/v2/`，再从 401 挑战换 token

v2 协议的第一步不是拉 manifest，而是对每个候选 endpoint 做 `GET /v2/`。经典路径在 `newRepository` 里用 `PingV2Registry` 发起探测：返回 200 说明匿名可读；返回 401 时响应头里的 `WWW-Authenticate` 会被解析进 `challengeManager`，随后同一个 RoundTripper 里挂的 token/basic handler 根据挑战决定去哪个 realm 换票、带什么 scope：

```go
// moby daemon/internal/distribution/registry.go
modifiers := registry.Headers(dockerversion.DockerUserAgent(ctx), metaHeaders)
authTransport := newTransport(base, modifiers...)

challengeManager, err := registry.PingV2Registry(endpoint.URL, authTransport)
if err != nil {
	transportOK := false
	if responseErr, ok := err.(registry.PingResponseError); ok {
		transportOK = true
		err = responseErr.Err
	}
	return nil, fallbackError{
		err:         err,
		transportOK: transportOK,
	}
}

if authConfig.RegistryToken != "" {
	modifiers = append(modifiers, auth.NewAuthorizer(challengeManager, &passThruTokenHandler{token: authConfig.RegistryToken}))
} else {
	creds := registry.NewStaticCredentialStore(authConfig)
	tokenHandler := auth.NewTokenHandlerWithOptions(auth.TokenHandlerOptions{
		Transport:   authTransport,
		Credentials: creds,
		Scopes: []auth.Scope{auth.RepositoryScope{
			Repository: repoName,
			Actions:    actions,
		}},
		ClientID: registry.AuthClientID,
	})
	basicHandler := auth.NewBasicHandler(creds)
	modifiers = append(modifiers, auth.NewAuthorizer(challengeManager, tokenHandler, basicHandler))
}
```
```

这里有两个容易看漏的细节：

- **push 的 actions 是 `"push", "pull"`**（见 `pusher.push` 里的 `newRepository(..., "push", "pull")`）：推送不只需要写权限，还需要读权限来完成 blob 存在性检查、跨仓库 mount 与 manifest 校验；只授了 `push` 的 robot 账号常在上传前就 403。
- **`RegistryToken` 与账号密码走两条路**：`RegistryToken` 已是现成的 Bearer token，直接透传；否则用 `TokenHandler` 按 `repository:<name>:pull` 之类的 scope 向 token 服务换票，`BasicHandler` 只作兜底。`docker login` 的验证走 `loginV2`：同样先 ping `/v2/`，带着 `OfflineAccess: true` 的 token handler 验证凭据，成功后把 `IdentityToken` 交给客户端保存。

Engine 29 的 containerd 路径在 `resolver.go` 里做同样的挑战，但宿主列表来自 `daemon/hosts.go`：它先读 containerd 风格的 `hosts.toml`，再把旧配置里的 `registry-mirrors` / `insecure-registries` 合入；每个 host 都绑定一个 `docker.NewDockerAuthorizer`。注意 `authorizerFromAuthConfig` 会校验凭据配置的 host 与请求 host 一致，避免把 A 仓库的密码发给镜像站或重定向目标：

```go
// moby daemon/containerd/resolver.go
func authorizerFromAuthConfig(authConfig registrytypes.AuthConfig, ref reference.Named, client *http.Client) docker.Authorizer {
	cfgHost := registry.ConvertToHostname(authConfig.ServerAddress)
	if cfgHost == "" {
		cfgHost = reference.Domain(ref)
	}
	if cfgHost == registry.IndexHostname || cfgHost == registry.IndexName {
		cfgHost = registry.DefaultRegistryHost
	}

	if authConfig.RegistryToken != "" {
		return &bearerAuthorizer{
			host:   cfgHost,
			bearer: authConfig.RegistryToken,
		}
	}

	opts := []docker.AuthorizerOpt{
		docker.WithAuthCreds(func(host string) (string, string, error) {
			if cfgHost != host {
				log.G(context.TODO()).WithFields(log.Fields{
					"host":    host,
					"cfgHost": cfgHost,
				}).Warn("Host doesn't match")
				return "", "", nil
			}
			if authConfig.IdentityToken != "" {
				return "", authConfig.IdentityToken, nil
			}
			return authConfig.Username, authConfig.Password, nil
		}),
	}
	if client != nil {
		opts = append(opts, docker.WithAuthClient(client))
	}
	return docker.NewDockerAuthorizer(opts...)
}
```
```

`docker.io` 与 `registry-1.docker.io` 在 `cfgHost` 上被归一化成同一个 host，`IdentityToken` 优先于用户名密码传给 `WithAuthCreds`；如果传的是 `RegistryToken`，则用 `bearerAuthorizer` 直接加头，且 `AddResponses` 返回 `ErrNotImplemented`，不会再因 401 自动刷新——这条分支适合调用方已经持有短期 token 的场景。

### Endpoint 顺序：镜像加速器只在 Docker Hub 上排在最前

`LookupPullEndpoints` 与 `LookupPushEndpoints` 都调用 `lookupV2Endpoints`，差别在 `includeMirrors`：只有 pull Docker Hub（`docker.io` / `index.docker.io`）时才把 `registry-mirrors` 插到真实 registry 前面；push 永远不经过 mirror，其他私有仓库的 hostname 也不走 mirror：

```go
// moby daemon/pkg/registry/service_v2.go
func (s *Service) lookupV2Endpoints(ctx context.Context, hostname string, includeMirrors bool) ([]APIEndpoint, error) {
	var endpoints []APIEndpoint
	if hostname == DefaultNamespace || hostname == IndexHostname {
		if includeMirrors {
			for _, mirror := range s.config.Mirrors {
				if ctx.Err() != nil {
					return nil, ctx.Err()
				}
				if !strings.HasPrefix(mirror, "http://") && !strings.HasPrefix(mirror, "https://") {
					mirror = "https://" + mirror
				}
				mirrorURL, err := url.Parse(mirror)
				if err != nil {
					return nil, invalidParam(err)
				}
				// TODO(thaJeztah); this should all be memoized when loading the config. We're resolving mirrors and loading TLS config every time.
				mirrorTLSConfig, err := newTLSConfig(ctx, mirrorURL.Host, s.config.isSecureIndex(mirrorURL.Host))
				if err != nil {
					return nil, err
				}
				endpoints = append(endpoints, APIEndpoint{
					URL:       mirrorURL,
					Mirror:    true,
					TLSConfig: mirrorTLSConfig,
				})
			}
		}
		endpoints = append(endpoints, APIEndpoint{
			URL:       DefaultV2Registry,
			TLSConfig: tlsconfig.ServerDefault(),
		})

		return endpoints, nil
```
```

所以"配置了 `registry-mirrors` 但私有仓库还是慢"不是配置错误：mirror 机制在 Engine 里只认 Docker Hub 的域名。真正覆盖所有仓库的加速要在内网部署 pull-through cache（例如 Distribution 的 proxy 配置或 Harbor 的 Proxy Cache 项目），让私有仓库或 DNS 把请求指到代理。

mirror 也**不是只在上游失败后才尝试**：它在端点列表里排在 Docker Hub 前面，先试 mirror，命中的话完全不访问上游；mirror 返回可回退错误时才按列表回退。回退逻辑在 `pullEndpoints` 里，同时用 `confirmedTLSRegistries` 防止"HTTPS 已确认可用后又被降级 HTTP 重试"：

```go
// moby daemon/internal/distribution/pull.go
for _, endpoint := range endpoints {
	if endpoint.URL.Scheme != "https" {
		if _, confirmedTLS := confirmedTLSRegistries[endpoint.URL.Host]; confirmedTLS {
			log.G(ctx).Debugf("Skipping non-TLS endpoint %s for host/port that appears to use TLS", endpoint.URL)
			continue
		}
	}

	log.G(ctx).Debugf("Trying to pull %s from %s", reference.FamiliarName(repoName), endpoint.URL)

	if err := f(ctx, repoName, endpoint); err != nil {
		if _, ok := err.(fallbackError); !ok && continueOnError(err, endpoint.Mirror) {
			err = fallbackError{
				err:         err,
				transportOK: true,
			}
		}

		// Was this pull cancelled? If so, don't try to fall
		// back.
		fallback := false
		select {
		case <-ctx.Done():
		default:
			if fallbackErr, ok := err.(fallbackError); ok {
				fallback = true
				if fallbackErr.transportOK && endpoint.URL.Scheme == "https" {
					confirmedTLSRegistries[endpoint.URL.Host] = struct{}{}
				}
				err = fallbackErr.err
			}
		}
		if fallback {
			lastErr = err
			log.G(ctx).Infof("Attempting next endpoint for pull after error: %v", err)
			continue
		}
```
```

上下文取消（用户 Ctrl-C 或超时）不会触发回退；认证失败、404 等是否回退取决于 `continueOnError` 对 endpoint.Mirror 和错误类型的判断。排障时如果看到 `Trying to pull ... from https://mirror...` 之后回退到 `registry-1.docker.io`，说明是 mirror 侧的错误被判定为可回退；若直接停在 401/403，则是凭据或 scope 问题，不会再打下一个 endpoint。

### 选 manifest：先命中本地缓存，再按平台过滤

以 tag 拉取时，`pullTag` 先做 `tagService.Get` 或 `manifestStore.Get` 得到 digest，再按反序列化类型分流到 `pullSchema2`、`pullOCI` 或 `pullManifestList`。manifest 本身也会被缓存到本地 content store（`manifestStore.local`），但缓存命中不是无脑返回：按 digest 拉取且本地已有内容时，还要核对 `containerd.io/distribution.source.<domain>` 标签里是否记录过当前 repository，没有记录就要向远端 `HEAD` 一次，避免把"从别的仓库拉过、当前仓库根本不存在"的 manifest 当成本地可用：

```go
// moby daemon/internal/distribution/manifest.go
if _, ok := ref.(reference.Canonical); ok {
	// Since this is specified by digest...
	// We know we have the content locally, we need to check if we've seen this content at the specified repository before.
	// If we have, we can just return the manifest from the local content store.
	// If we haven't, we need to check the remote repository to see if it has the content, otherwise we can end up returning
	// a manifest that has never even existed in the remote before.
	if !hasDistributionSource(info.Labels[distKey], distRepo) {
		log.G(ctx).WithField("ref", ref).Debug("found manifest but no mataching source repo is listed, checking with remote")
		exists, err := m.remote.Exists(ctx, desc.Digest)
		if err != nil {
			return nil, errors.Wrap(err, "error checking if remote exists")
		}

		if !exists {
			return nil, errors.Wrapf(cerrdefs.ErrNotFound, "manifest %v not found", desc.Digest)
		}

	}
}

// Update the distribution sources since we now know the content exists in the remote.
if info.Labels == nil {
	info.Labels = map[string]string{}
}
info.Labels[distKey] = appendDistributionSourceLabel(info.Labels[distKey], distRepo)
if _, err := m.local.Update(ctx, info, "labels."+distKey); err != nil {
	log.G(ctx).WithError(err).WithField("ref", ref).Warn("Could not update content distribution source")
}
```
```

manifest list 的处理在 `pullManifestList`：用 `filterManifests` 按平台筛出候选，逐个 `manifestStore.Get` 子 manifest 并递归处理；遇到嵌套 index 会继续展开，找不到匹配项时返回 `noMatchesErr`，Windows 路径还会额外检查 OS 兼容性。`schema1` 已被明确拒绝（`DeprecatedSchema1ImageError`），不再有旧格式回退。

### 层下载：临时文件续传、边下边验、config 与层并发

真正耗带宽的是 blob。经典路径把每层包装成 `layerDescriptor`，由 `DownloadManager` 并发调度（默认 `max-concurrent-downloads=3`，`max-download-attempts=5`）。下载前先检查镜像是否已存在，存在就直接返回；否则把 config 的拉取放到另一个 goroutine，同时启动层下载，等两边都完成后再核对 rootfs：

```go
// moby daemon/internal/distribution/pull_v2.go
if p.config.DownloadManager != nil {
	go func() {
		var (
			err    error
			rootFS image.RootFS
		)
		rootFS, release, err = p.config.DownloadManager.Download(ctx, descriptors, p.config.ProgressOutput)
		if err != nil {
			// Intentionally do not cancel the config download here
			// as the error from config download (if there is one)
			// is more interesting than the layer download error
			layerErrChan <- err
			return
		}

		downloadedRootFS = &rootFS
		close(downloadsDone)
	}()
} else {
	// We have nothing to download
	close(downloadsDone)
}
```
```

层下载不是一次性 `io.Copy`：`layerDescriptor` 先在临时文件上记录 offset，重试时 `Seek(0, io.SeekEnd)` 从断点续传；如果服务端不支持 `Range`（返回错误的 `206`/`416`），就截断临时文件从头来。下载流同时经过 digest verifier，完成后先 `Verifying Checksum`，不匹配时如果本次是续传（`offset != 0`）允许截断重试一次，否则直接判为不可重试错误：

```go
// moby daemon/internal/distribution/pull_v2.go
reader := progress.NewProgressReader(ioutils.NewCancelReadCloser(ctx, layerDownload), progressOutput, size-offset, ld.ID(), "Downloading")
defer reader.Close()

if ld.verifier == nil {
	ld.verifier = ld.digest.Verifier()
}

_, err = io.Copy(tmpFile, io.TeeReader(reader, ld.verifier))
if err != nil {
	if errors.Is(err, transport.ErrWrongCodeForByteRange) {
		if err := ld.truncateDownloadFile(); err != nil {
			return nil, 0, xfer.DoNotRetry{Err: err}
		}
		return nil, 0, err
	}
	return nil, 0, retryOnError(err)
}

progress.Update(progressOutput, ld.ID(), "Verifying Checksum")

if !ld.verifier.Verified() {
	err = fmt.Errorf("filesystem layer verification failed for digest %s", ld.digest)
	log.G(ctx).Error(err)

	// Allow a retry if this digest verification error happened
	// after a resumed download.
	if offset != 0 {
		if err := ld.truncateDownloadFile(); err != nil {
			return nil, 0, xfer.DoNotRetry{Err: err}
		}

		return nil, 0, err
	}
	return nil, 0, xfer.DoNotRetry{Err: err}
}
```
```

这里校验的是 **压缩层的 digest**（manifest descriptor 里的 digest），不是解压后的内容；解压后的内容另有 DiffID 校验：`downloadedRootFS.DiffIDs` 必须与 config 里 `rootfs.diff_ids` 逐项一致，层数或顺序不一致都返回 `errRootFSMismatch`：

```go
// moby daemon/internal/distribution/pull_v2.go
if downloadedRootFS != nil {
	// The DiffIDs returned in rootFS MUST match those in the config.
	// Otherwise the image config could be referencing layers that aren't
	// included in the manifest.
	if len(downloadedRootFS.DiffIDs) != len(configRootFS.DiffIDs) {
		return "", errRootFSMismatch
	}

	for i := range downloadedRootFS.DiffIDs {
		if downloadedRootFS.DiffIDs[i] != configRootFS.DiffIDs[i] {
			return "", errRootFSMismatch
		}
	}
}
```
```

所以在注册表里看到 `filesystem layer verification failed for digest ...` 是压缩层内容被篡改或截断；看到 `rootfs diff ids mismatch` 则是层解压结果与 config 声明不一致（常见于上传层被改写、registry 返回了错序层、或镜像构建产物被人手工改过 manifest）。

Engine 29 的 containerd 路径把下载与解压交给 containerd：`WithPullUnpack` 拉完即解到 snapshotter，`WithPullSnapshotter` 指定 snapshotter；默认还会加 `WithUnpackFetchAllContent`，保证"snapshot 已存在但 blob 缺失"时仍把层内容取回 content store，否则后续 `docker save`/`push` 会缺数据；只有 lazy pull 的远程 snapshotter（nydus、stargz）才跳过。并发度同样由 daemon 的 `max-concurrent-downloads` 传给 containerd，并且有独立的 download limiter：

```go
// moby daemon/containerd/image_pull.go
opts = append(opts, containerd.WithPullUnpack)
// TODO(thaJeztah): we may have to pass the snapshotter to use if the pull is part of a "docker run" (container create -> pull image if missing). See https://github.com/moby/moby/issues/45273
opts = append(opts, containerd.WithPullSnapshotter(i.snapshotter))

// Fetch missing layer content even when snapshots already exist,
// so the pulled image can also be saved or pushed.
// Lazy pulls skip this to keep the download savings of remote
// snapshotters, at the cost of images that may lack layer blobs.
// See https://github.com/moby/moby/issues/49784.
if !i.lazyPull(i.snapshotter) {
	opts = append(opts, containerd.WithUnpackOpts([]containerd.UnpackOpt{
		containerd.WithUnpackFetchAllContent(),
	}))
}

// AppendInfoHandlerWrapper will annotate the image with basic information like manifest and layer digests as labels;
// this information is used to enable remote snapshotters like nydus and stargz to query a registry.
// This is also needed for the pull progress to detect the `Extracting` status.
infoHandler := snapshotters.AppendInfoHandlerWrapper(ref.String())

referrers := newReferrersForPull(ref.String(), resolver, i.client.ContentStore())

opts = append(opts, containerd.WithImageHandlerWrapper(joinHandlerWrappers(infoHandler, referrers.Handler)))
opts = append(opts, containerd.WithReferrersProvider(referrers))

i.transferLimitMu.Lock()
maxConcurrentDownloads := i.maxConcurrentDownloads
downloadLimiter := i.downloadLimiter
i.transferLimitMu.Unlock()
if maxConcurrentDownloads > 0 {
	opts = append(opts, containerd.WithMaxConcurrentDownloads(maxConcurrentDownloads))
}
opts = append(opts, containerd.WithDownloadLimiter(downloadLimiter))
img, err := i.client.Pull(ctx, ref.String(), opts...)
```
```

containerd 的 `dockerFetcher` 在 blob 较大时会向 registry 发 `Range` 请求并分片并行读，服务端不支持 `Range` 时会降级为单连接；这和经典路径的单连接续传不同。前者更容易把出口带宽打满，后者对断点续传更直接；两者最终都会校验 digest 才写入本地。

### 本地落盘与事件

经典路径在层下载结束后调用 `p.config.ImageStore.Put(ctx, configJSON)` 写 config blob，再由 `ReferenceStore.AddTag` / `AddDigest` 把 tag 与 digest 同时挂到 image ID 上；拉取成功后发 `pull` 事件。containerd 路径由 `client.Pull` 写 content store 并由 snapshotter 提交快照，完成后 `docker/containerd` 的 `pullTag` 删除旧的 dangling image、记事件、刷新 identity cache，最后在 defer 中输出 `Digest:` 与 `Status: Downloaded newer image`。进度条走带缓冲的 channel，慢终端只会让显示滞后，不会反向阻塞下载。

## Push: Existence, Mount and Upload

推送的顺序和拉取相反：**先让所有 blob 在目标仓库可见，最后才 PUT manifest**。manifest 一上，tag 就对外生效；如果它引用了还没上传的层，registry 会用 400 `MANIFEST_BLOB_UNKNOWN` 拒绝，避免出现"索引可见但拉不动"的坏引用。

### 入口：平台校验与进度异步写回

dockerd 侧 `PushImage` 先做平台校验（当前一次只支持单平台 push），再组装 `distribution.Push` 的配置：`ImageStore` 提供 config，`LayerStores` 提供层，`UploadManager` 负责并发度与跨 tag 复用，进度通过带缓冲的 channel 异步写回 CLI：

```go
// moby daemon/images/image_push.go
func (i *ImageService) PushImage(ctx context.Context, ref reference.Named, options imagebackend.PushOptions) error {
	if len(options.Platforms) > 1 {
		// TODO(thaJeztah): add support for pushing multiple platforms
		return cerrdefs.ErrInvalidArgument.WithMessage("multiple platforms is not supported")
	}
	var platform *ocispec.Platform
	if len(options.Platforms) > 0 {
		p := options.Platforms[0]
		platform = &p
	}
	if platform != nil {
		// Check if the image is actually the platform we want to push.
		_, err := i.GetImage(ctx, ref.String(), imagebackend.GetImageOpts{Platform: platform})
		if err != nil {
			return err
		}
	}
	start := time.Now()
	// Include a buffer so that slow client connections don't affect
	// transfer performance.
	progressChan := make(chan progress.Progress, 100)

	writesDone := make(chan struct{})

	ctx, cancelFunc := context.WithCancel(ctx)

	go func() {
		progressutils.WriteDistributionProgress(cancelFunc, options.OutStream, progressChan)
		close(writesDone)
	}()

	imagePushConfig := &distribution.ImagePushConfig{
		Config: distribution.Config{
			MetaHeaders:      options.MetaHeaders,
			AuthConfig:       options.AuthConfig,
			ProgressOutput:   progress.ChanOutput(progressChan),
			RegistryService:  i.registryService,
			ImageEventLogger: i.LogImageEvent,
			MetadataStore:    i.distributionMetadataStore,
			ImageStore:       distribution.NewImageConfigStoreFromStore(i.imageStore),
			ReferenceStore:   i.referenceStore,
		},
		ConfigMediaType: c8dimages.MediaTypeDockerSchema2Config,
		LayerStores:     distribution.NewLayerProvidersFromStore(i.layerStore),
		UploadManager:   i.uploadManager,
	}

	err := distribution.Push(ctx, ref, imagePushConfig)
	close(progressChan)
	<-writesDone
	metrics.ImageActions.WithValues("push").UpdateSince(start)
	return err
}
```
```

`PushImage` 的返回代表整个 push 完成或失败；`progressChan` 里的进度只是旁路展示，缓冲满时写进度会阻塞 goroutine，但不会让传输本身丢状态。终止时先 `close(progressChan)` 再等 `writesDone`，避免最后一个进度还没写完就返回。

### 先查重，再跨仓库 mount

`push_v2` 的 `pushDescriptor.Upload` 对每一层先做存在性判断：如果同一 diffID 本次 push 已经确认存在于远端（`pushState.remoteLayers`），直接跳过；否则用本地缓存的 v2 metadata（diffID → 远端 digest + 来源仓库）做 `HEAD/Stat`。这些 metadata 的 key 带 HMAC，由登录凭据派生，所以换账号或换 registry 不会误用另一套缓存：

```go
// moby daemon/internal/distribution/push_v2.go
maxMountAttempts, maxExistenceChecks, checkOtherRepositories := getMaxMountAndExistenceCheckAttempts(pd.layer)

// Do we have any metadata associated with this layer's DiffID?
metaData, err := pd.metadataService.GetMetadata(diffID)
if err == nil {
	// check for blob existence in the target repository
	descriptor, exists, err := pd.layerAlreadyExists(ctx, progressOutput, diffID, true, 1, metaData)
	if exists || err != nil {
		return descriptor, err
	}
}

// if digest was empty or not saved, or if blob does not exist on the remote repository,
// then push the blob.
bs := pd.repo.Blobs(ctx)

var layerUpload distribution.BlobWriter

// Attempt to find another repository in the same registry to mount the layer from to avoid an unnecessary upload
candidates := getRepositoryMountCandidates(pd.repoName, pd.hmacKey, maxMountAttempts, metaData)
```
```

如果 `HEAD` 发现层已存在，就只更新 metadata 并显示 `Layer already exists`，不再传内容。否则遍历 `getRepositoryMountCandidates` 给出的候选：按仓库路径相似度与时间排序，对每个同 registry 下的来源仓库发 `POST /v2/<name>/blobs/uploads/?mount=<digest>&from=<repo>`，registry 若能在服务端直接把 blob 挂过来，就返回 201 Created，客户端显示 `Mounted from ...`，省掉整层上传；没有权限或源仓库没有这个 blob 时再正常 `POST` 开上传会话。这也是同 registry 内多项目复用基础层时 push 很快的原因。

### 实际上传：按需压缩、边传边算 digest、Commit

真正需要传内容时，`uploadUsingSession` 打开本地层。层在本地可能是未压缩 tar（`MediaTypeDockerSchema2Layer`）或已 gzip（`...LayerGzip`）：未压缩时现压一个 gzip 流再上传，已压缩则原样流式读。传输过程中用 `TeeReader` 同步算 digest，读完后带 digest 调 `Commit`，让 registry 完成上传会话并返回 blob descriptor：

```go
// moby daemon/internal/distribution/push_v2.go
contentReader, err := pd.layer.Open()
if err != nil {
	return distribution.Descriptor{}, retryOnError(err)
}

reader = progress.NewProgressReader(ioutils.NewCancelReadCloser(ctx, contentReader), progressOutput, pd.layer.Size(), pd.ID(), "Pushing")

switch m := pd.layer.MediaType(); m {
case c8dimages.MediaTypeDockerSchema2Layer:
	compressedReader, compressionDone := compress(reader)
	defer func(closer io.Closer) {
		closer.Close()
		<-compressionDone
	}(reader)
	reader = compressedReader
case c8dimages.MediaTypeDockerSchema2LayerGzip:
default:
	reader.Close()
	return distribution.Descriptor{}, xfer.DoNotRetry{Err: fmt.Errorf("unsupported layer media type %s", m)}
}

digester := digest.Canonical.Digester()
tee := io.TeeReader(reader, digester.Hash())

nn, err := layerUpload.ReadFrom(tee)
reader.Close()
if err != nil {
	return distribution.Descriptor{}, retryOnError(err)
}

pushDigest := digester.Digest()
if _, err := layerUpload.Commit(ctx, distribution.Descriptor{Digest: pushDigest}); err != nil {
	return distribution.Descriptor{}, retryOnError(err)
}
```
```

注意 `ReadFrom` 返回的是压缩后的字节数，最终写进 manifest descriptor 的 `digest` 与 `size` 也都用压缩后的结果；这也解释了为什么同一个 diffID 在不同 registry/不同压缩方式下可能有不同 blob digest，但 `diffID` 保持一致。上传成功后客户端把 `diffID → pushDigest/来源仓库` 写回 metadata，供后续 tag 或跨仓库 mount 复用。

### 并发、去重与重试

多平台或同一镜像多 tag 推送时，基础层会重复出现。`LayerUploadManager.Upload` 用 `descriptor.Key()`（经典路径是 `"v2:" + digest`）去重，同一 key 只建一个 transfer，其余 descriptor 复用同一个结果；并发上限来自 `max-concurrent-uploads`（默认 5）：

```go
// moby daemon/internal/distribution/xfer/upload.go
func (lum *LayerUploadManager) Upload(ctx context.Context, layers []UploadDescriptor, progressOutput progress.Output) error {
	var (
		uploads          []*uploadTransfer
		dedupDescriptors = make(map[string]*uploadTransfer)
	)

	for _, descriptor := range layers {
		progress.Update(progressOutput, descriptor.ID(), "Preparing")

		key := descriptor.Key()
		if _, present := dedupDescriptors[key]; present {
			continue
		}

		xferFunc := lum.makeUploadFunc(descriptor)
		upload, watcher := lum.tm.transfer(descriptor.Key(), xferFunc, progressOutput)
		defer upload.release(watcher)
		uploads = append(uploads, upload.(*uploadTransfer))
		dedupDescriptors[key] = upload.(*uploadTransfer)
	}

	for _, upload := range uploads {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-upload.transfer.done():
			if upload.err != nil {
				return upload.err
			}
		}
	}
	for _, l := range layers {
		l.SetRemoteDescriptor(dedupDescriptors[l.Key()].remoteDescriptor)
	}
```
```

单个上传失败最多重试 5 次（`maxUploadAttempts`），每次等待 `5s × 重试序号` 的线性退避；标成 `DoNotRetry` 的错误（如不支持的媒体类型、本地读失败）不会重试。上传完成后才构造 manifest 并 `PUT`，所以"最后一步失败"往往不是 manifest 传输慢，而是前面某层实际上传失败或 manifest 引用了不存在的 blob；排查要看 `docker push` 的逐层进度停在哪一层以及 registry 的 4xx/5xx 日志。

### Engine 29 的 containerd push 差异

Engine 29 的默认路径走 `daemon/containerd/image_push.go` → `containerd.Client.Push`，协议动作相同（`HEAD` 判存在、`POST` 上传、支持 mount-from、最后 `PUT` manifest），但实现细节不同：

- containerd 的 `docker/pusher.go` 也会先 `HEAD` 检查 blob；做跨仓库 mount 时用 `requestWithMountFrom` 带 `mount` 与 `from`，被私有源仓库拒绝（401）时会把 mount 参数去掉重试普通 `POST`，不会因为源仓库无权限而让整个 push 失败。
- **blob 上传目前是单请求流式 PUT**：源码里明确写着 `// TODO: Support chunked upload`，用 `io.Pipe` 把读写两端接起来，由 HTTP 客户端带 retry 发完整 body。registry 或中间代理对单请求体大小/时长有限制时，这一路径更容易在网关处超时或 413。

```go
// containerd core/remotes/docker/pusher.go
// TODO: Support chunked upload

pushw := newPushWriter(p.dockerBase, ref, desc.Digest, p.tracker, isManifest)

req.body = func() (io.ReadCloser, error) {
	pr, pw := io.Pipe()
	pushw.setPipe(pw)
	return pr, nil
}
req.size = desc.Size

go func() {
	resp, err := req.doWithRetries(ctx, true)
	if err != nil {
		pushw.setError(err)
		return
	}

	switch resp.StatusCode {
	case http.StatusOK, http.StatusCreated, http.StatusNoContent:
	default:
		err := unexpectedResponseErr(resp)
		log.G(ctx).WithError(err).Debug("unexpected response")
		pushw.setError(err)
		return
	}
	pushw.setResponse(resp)
}()
```
```

因此同样遇到大层 push 失败，要先确认本机 `docker info` 里是 `overlayfs`（containerd store）还是 `overlay2`（graphdriver）：前者查 containerd 的 `PUT` 请求与代理的请求体限制，后者查 `BlobWriter` 上传会话是否在 `PATCH` 阶段超时/被代理缓冲。

## Delete, Tags and Garbage Collection

- **删 tag**（`DELETE /v2/<name>/manifests/<tag>`）只是删掉 tag 到 manifest 的引用，manifest 仍有 digest；registry 一般不会因此删除 manifest 或 blob。Distribution 多数默认关闭 manifest delete，需要显式配置 `storage.delete.enabled: true`。
- **删 manifest** 按 digest 删除后，如果它是 manifest list 的子项，还可能留下 index 对它的引用；GC 从仍然保留的 manifest 根出发做可达性标记，只有没有任何保留 manifest/list 引用的 blob 才会被回收。
- **GC** 用 `registry garbage-collect /etc/distribution/config.yml`，`--dry-run` 只打印将删除的 blob，`--delete-untagged` 把"没有任何 tag 指向的 manifest"也作为垃圾清理。GC 运行期间 registry 不要继续接收写入：GC 开始时拍的可达性快照看不到并发新上传的 blob，可能把刚上传但 manifest 还没 PUT 的层删掉。所以生产做法是切换只读/停写维护窗口，或在维护窗口对单独实例执行。
- **为什么删 tag 后磁盘不降**：tag 删除没有触碰 blob；没跑 GC 时所有层都还在。即使跑了 GC，只要还有其他镜像/其他 tag 引用同一个内容寻址 blob，它也不会被删——这正是 digest 去重的收益。

## Private Registry (registry:2 / Distribution)

```yaml
# registry 最小配置（/etc/distribution/config.yml）
version: 0.1
log:
  level: info
storage:
  filesystem:
    rootdirectory: /var/lib/registry
  delete:
    enabled: true
http:
  addr: 0.0.0.0:5000
```

```bash
docker run -d --name registry -p 5000:5000 \
  -v /srv/registry:/var/lib/registry \
  -v /etc/distribution/config.yml:/etc/distribution/config.yml:ro \
  registry:2 /etc/distribution/config.yml
```

- **默认无认证**：裸 `registry:2` 不提供登录挑战，也不带 token 服务；把它暴露在公网等于任何人可 push/pull/删。要认证就配置 `auth.htpasswd`（Basic），或前置 nginx/网关做认证，或直接用 Harbor。
- **HTTPS**：Distribution 可以自己用 `http.tls.certificate` / `http.tls.key` 终止 TLS，也可以把证书和 443 放在反向代理上；Docker daemon 默认只允许 HTTPS，除非在 `/etc/docker/daemon.json` 的 `insecure-registries` 显式加 `host:5000`（仅限内网与实验）。
- **存储驱动**：filesystem、S3、OSS、GCS、Swift、Azure 等；对象存储下 `rootdirectory` 无效。对象存储支持 `storage.redirect` 把 blob 下载 302 重定向到预签名 URL（可配置关闭），减轻 registry 自身带宽压力，但要保证客户端能解析并访问对象存储域名。
- **删除与 GC**：先开 `storage.delete.enabled`，再理解"删 tag ≠ 删 blob"；GC 是离线回收，维护窗口执行，详见上一节。
- **只读实例**：`storage.maintenance.readonly.enabled: true` 可让 registry 返回 503 拒绝写入，适合做 GC 或迁移窗口的只读副本；GC 运行期间必须确保没有任何实例还在接收写入（只读开关只挡所在实例，做不了全局锁）。

一个带 htpasswd 与 pull-through cache 的配置片段：

```yaml
version: 0.1
storage:
  filesystem:
    rootdirectory: /var/lib/registry
  delete:
    enabled: true
auth:
  htpasswd:
    realm: basic-realm
    path: /auth/htpasswd
proxy:
  remoteurl: https://registry-1.docker.io
http:
  addr: 0.0.0.0:5000
debug:
  addr: 0.0.0.0:5001
  prometheus:
    enabled: true
```

`auth.htpasswd` 只提供 Basic 认证（适合单团队内网），没有项目 RBAC、配额、审计；`proxy.remoteurl` 让该 registry 变成 Docker Hub 的 pull-through cache，客户端用 `docker pull host:5000/library/nginx` 访问，缓存命中后不再回源。代理缓存自身也会膨胀，需要单独的 GC/清理窗口与容量监控。

## Pull-Through Cache and Mirrors

三类"加速"要分清，混用会导致排障方向完全错：

| 机制 | 配置位置 | 作用范围 | 何时回源/回退 |
| :-- | :-- | :-- | :-- |
| daemon `registry-mirrors` | `/etc/docker/daemon.json` | 只对 Docker Hub 的 pull 生效，push 不走 | mirror 排在 Docker Hub 前面；mirror 返回可回退错误时回退到下一个 endpoint |
| registry pull-through cache | registry 的 `proxy.remoteurl` | 客户端把该 registry 当目标仓库访问 | 缓存未命中时 registry 自己向上游拉并缓存 |
| Harbor Proxy Cache | Harbor 项目类型 | 通过 Harbor 访问上游项目 | 项目代理规则，按项目缓存与清理 |

```json
{
  "registry-mirrors": ["https://mirror.example.com"]
}
```

几个容易踩的点：

- **mirror 只覆盖 Docker Hub**：私有镜像仓库（`registry.corp:5000`）不会因为配了 `registry-mirrors` 就加速；要给多仓库做统一入口，用 Harbor Proxy Cache 或 DNS/代理层解决。
- **mirror 不是可信来源**：manifest digest 校验能保证层内容与 manifest 一致，但"tag → manifest digest"是 mirror 给的；使用不可信 mirror 或明文 HTTP mirror，等于让它决定 `nginx:latest` 指向哪份镜像。生产 mirror 必须 HTTPS + 内部可控，或直接自建带签名的代理。
- **回退有边界**：`pullEndpoints` 只在错误属于回退类别时切到下一个 endpoint；如果第一个 mirror 已经确认用 TLS 通信（`transportOK`），后续不会再把同一 host 的 HTTP endpoint 拿来重试。客户端 Ctrl-C 或超时也不会继续试下一个。
- **containerd image store 下还有 `hosts.toml` 优先级**：`daemon/hosts.go` 先读 containerd 风格 hosts 配置；如果那里已经为该 host 配了多个 host，`mergeLegacyConfig` 不覆盖旧字段；只有恰好一个 host 时才合并旧的 `registry-mirrors` / `insecure-registries`。升级到 Engine 29 后同时存在两套配置时，要用 `docker info` 和实际请求日志确认到底用了哪一份。

## Harbor and Production Registries

裸 `registry:2` 缺生产必需的控制面：RBAC、项目配额、复制、漏洞扫描、签名与 referrers、审计、Webhook、UI。Harbor 在 Distribution 之上补的正是这些；云厂商的 ACR/ECR/GCR 则是托管替代。选型与部署细节见 [Harbor](/docs/CS/Container/Harbor.md)。

Harbor 的鉴权链路尤其值得分清：`docker login` 先访问 `/v2/` 拿到 `WWW-Authenticate: Bearer realm=.../service/token,service=harbor-registry,scope=...`，CLI 去 Harbor core 的 token 服务用账号密码或 robot secret 换一个短期 JWT；之后每个 registry 请求都带这个 JWT，Distribution 只验证 token 的签名、service、scope 与过期时间。因此：

- **401 通常发生在换票之前**：账号密码错误、realm 不可达、TLS 证书不被 Docker 信任、scope 拼写不对；
- **403 通常发生在 token 已拿到之后**：项目角色不够、robot 账号没有该项目的 `push`/`pull` 权限、或 token 的 scope 不匹配仓库路径；
- **401 也可能是 token 过期**：CLI 往往会自动重新换票；但长时间运行的 CI 在使用缓存的 auth 配置时要注意时钟偏差。

## Supply Chain Hook

- 签名（cosign / Notation）、SBOM、provenance 都作为 artifact 挂在 manifest digest 上：artifact manifest 的 `subject` 指向被描述对象，客户端/平台可经 **referrers API**（`GET /v2/<name>/referrers/<digest>`）按 subject digest 反查。不支持 OCI 1.1 referrers 的旧 registry 会回退到约定 tag（如 `sha256-<digest>.sig`），兼容但不利于自动发现。
- 仓库复制要连 referrers 一起复制，否则下游准入只看到镜像、看不到签名与 SBOM 而验签失败；迁移仓库时最好按 digest 在全量复制后再切流量。
- 整套链路见 [供应链安全](/docs/CS/Container/SupplyChain.md)。

## Troubleshooting

| 症状 | 定位与处理 |
| :-- | :-- |
| `401 Unauthorized` | token 没拿到、过期或 realm/scope 不对：核对 `docker login`、`curl -i https://<registry>/v2/` 返回的 `WWW-Authenticate`，检查时间偏差；Engine 29 下还可能是 `hosts.toml` 覆盖了旧凭据配置 |
| `403 Forbidden` / `denied: requested access to the resource is denied` | token 有但权限不足：仓库路径、项目角色、robot 账号 scope；push 需要 `push,pull`，跨仓库 mount 还需要来源仓库的 pull 权限 |
| `404` / `MANIFEST_UNKNOWN` | tag 不存在、仓库名大小写/路径错、或镜像不在这个 registry；先 `docker manifest inspect` 确认远端是否有该 tag |
| `400 MANIFEST_BLOB_UNKNOWN` | manifest 引用了未上传或已被 GC 删掉的 blob；重新 push 该层，检查 GC 是否与 push 并发执行 |
| `413 Request Entity Too Large` | 前面有反向代理：`client_max_body_size 0`；不要只调 registry，nginx/网关/Ingress 都要放开 |
| `429 Too Many Requests` | Docker Hub 限流或代理自身限流：看 `Retry-After`，配认证或内部 mirror/Proxy Cache，不要靠重试风暴 |
| push 卡住 / 超时 | 代理 `proxy_read_timeout` / `proxy_send_timeout` 太短、`proxy_request_buffering` 开着导致整层落代理盘、MTU/出口问题；containerd 路径还要看单请求 PUT 是否被网关限制 |
| 删 tag 后磁盘不降 | 未跑 GC，或 blob 被其他 manifest 引用；按前面的"删除与 GC"处理 |
| `http: server gave HTTP response to HTTPS client` | TLS 未配置或端口是明文；加证书，或在仅内网实验场景配置 `insecure-registries` |
| `x509: certificate signed by unknown authority` | 私有 CA 未放入 `/etc/docker/certs.d/<host:port>/ca.crt`；containerd 路径同样读取该目录的证书 |
| `filesystem layer verification failed for digest ...` | 压缩层内容与 digest 不一致：registry/代理损坏或中间篡改；重试并校验 registry 存储完整性 |
| `rootfs diff ids mismatch` | 解压层与 config 声明不一致：镜像被改过、层序异常或解压失败；重新构建/推送该镜像 |

## Production Practices

**前置反向代理（TLS 终止）**：

```nginx
# nginx 作为 registry 的 TLS 终止，必须放开大请求体与流式上传
server {
    listen 443 ssl;
    server_name registry.example.com;
    ssl_certificate     /etc/nginx/certs/registry.crt;
    ssl_certificate_key /etc/nginx/certs/registry.key;

    client_max_body_size 0;
    proxy_http_version 1.1;
    proxy_request_buffering off;
    proxy_buffering off;
    proxy_read_timeout 900s;
    proxy_send_timeout 900s;

    location / {
        proxy_pass http://registry:5000;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

- 镜像层动辄数百 MB，不关 `client_max_body_size` 会报 413；不关 `proxy_request_buffering` 会把整层缓冲到代理磁盘后才转发，push 慢且占双份空间；不关 `proxy_buffering` 则大 blob 下载可能被代理缓冲/截断。`proxy_http_version 1.1` 保证 chunked 上传会话能正常透传。
- 走代理终止 TLS 时必须传 `X-Forwarded-Proto: https`，否则 registry 生成的上传 `Location` 还是 `http://`，客户端 POST 完成后会按明文地址重定向失败；`Host` 也要原样传，否则 Location 主机名错。
- 内网实验可用 `insecure-registries`，生产不要在 daemon 侧开明文；私有 CA 放 `/etc/docker/certs.d/<host:port>/ca.crt`，客户端证书放同目录 `.cert`/`.key`。

**认证与最小权限**：

- 裸 `registry:2` 没有认证与 RBAC，生产要么前置 htpasswd + 只读/读写账号分离，要么直接用 [Harbor](/docs/CS/Container/Harbor.md)（项目 RBAC、robot 账号、配额、复制、扫描、审计）。
- CI 用独立 robot 账号，只授权推送指定项目、只给必要的 `push,pull`；开发同学默认只读；禁止多人共用一个管理员账号。
- 凭据不要写进镜像、Dockerfile 或仓库的明文文件；使用 credential helper 或 CI 的 secret 注入。Engine API 的 pull/push 请求各自携带 `X-Registry-Auth`（客户端从本地配置/helper 取），理解这一点能避免把宿主机上的 `~/.docker/config.json` 误当成 daemon 全局配置。
- 开启审计日志 / Harbor 审计，记录谁在什么时候 push/pull/删了哪个 digest；对删除 manifest 和修改项目配额这类高危操作单独告警。

**存储与容量**：

- 后端选对象存储（S3 / OSS / GCS）或独立磁盘卷，便于多实例共享与横向扩容；对象存储下 `rootdirectory` 配置无效，权限用最小化的 bucket policy。对象存储延迟比本地盘高，但吞吐和 HA 更好；本地盘实例适合单机/边缘缓存。
- 设定项目配额（Harbor quota）与保留策略：保留最近的 N 个版本 + 被生产引用的 digest；清理是"删 manifest → GC 回收 blob"两步，直接删 tag 磁盘不会立刻下降。
- GC 窗口：用 `garbage-collect --dry-run` 先看回收量，再在只读维护窗口执行（期间停写或只读）；低峰定时跑并记录 GC 前后占用。GC 会遍历大量 manifest，超大仓库要预留足够 I/O 时间。

**高可用与灾备**：

- 无状态 registry 前置在多实例 + 共享对象存储后，前面挂 LB；本地 filesystem 存储无法直接多活（要么只读副本 + 独立写，要么对象存储）。
- 高并发 push 时注意上传会话的 `Location` 必须粘到同一个 registry 实例，或所有实例共享同一对象存储；否则 `PATCH/PUT` 落到另一实例会报 `BLOB_UPLOAD_UNKNOWN`。
- 备份包括：对象存储桶（或 `/var/lib/registry`）、配置、token 服务 / TLS 证书、以及 Harbor 的数据库与 jobservice 配置；恢复演练比备份本身重要。对象存储开启版本控制与跨区复制能降低误删 manifest 的风险，但 GC 删除的 blob 仍需从备份恢复。
- 跨地域复制用 registry 的 pull-through cache 或 Harbor replication；确认 referrers、签名、SBOM 一起复制，否则下游准入验签会失败。

**并发与性能参数**：

- daemon 侧可调 `max-concurrent-downloads`（默认 3）、`max-concurrent-uploads`（默认 5）、`max-download-attempts`（默认 5）；调太高会抢占业务带宽，且 registry/对象存储可能限流，建议配合出口 QoS 与仓库端限流一起调。
- 大镜像优先减小层数与体积、复用基础层、开启 registry 端压缩/去重（对象存储生命周期与 CDN 只缓存不可变 blob）；不要用同一台机器同时跑高并发 pull 与 GC。
- 观测：Distribution 的 debug 端口（`debug.addr` + `debug.prometheus.enabled`）暴露请求量、延迟、存储指标；反向代理看 5xx/499/超时与请求体大小分布；告警绑定 push 失败率、4xx 比例突增、存储使用率与 GC 失败。Harbor 还提供项目配额与复制任务指标。

## Pitfalls

- **把 tag 当不可变版本**：tag 可以被覆盖；生产部署与回滚应固定 digest，或用不可变 tag 策略（Harbor 支持 tag 不可变规则）。
- **删 tag 当清理磁盘**：只删引用不删 blob，必须跑 GC 并检查是否仍被其他 manifest 引用。
- **ignoring mirror 的来源**：mirror 决定 tag 解析结果，不可信 mirror 等于把镜像供应链入口交给它；只使用受控 HTTPS mirror，生产优先内部 Proxy Cache。
- **push 只授 push 权限**：会卡在存在性检查或跨仓库 mount；给 `push,pull`，并对源仓库按需给 pull。
- **把 registry 当备份**：删 manifest + GC 会真正删除唯一副本；对象存储版本控制、异地复制和独立备份缺一不可。
- **单盘 filesystem 做多活**：多个 registry 实例挂同一块本地盘或各自独立磁盘都会出现 tag/上传会话不一致；要 HA 就上对象存储。
- **不含 referrers 的迁移**：只复制镜像 manifest 会丢签名/SBOM，下游准入验签直接失败。
- **忽略 backend 差异**：Engine 29 新装默认 containerd image store，下载并发、续传、分片和上传请求形态与 graphdriver 路径不同；排障前先看 `docker info` 的 `Storage Driver` 与 `docker inspect` 的 `GraphDriver`。

## Reading Order

- 镜像对象模型与本地存储：读 [Docker 镜像](/docs/CS/Container/Docker/image.md) 与 [Docker 存储](/docs/CS/Container/Docker/storage.md)。
- 生产仓库与鉴权：读 [Harbor](/docs/CS/Container/Harbor.md)。
- 签名、SBOM 与准入：读 [供应链安全](/docs/CS/Container/SupplyChain.md) 与 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。
- 引擎如何把镜像拉成本地 rootfs：读 [运行时链路](/docs/CS/Container/Docker/runtime.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [Harbor](/docs/CS/Container/Harbor.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)

## References

1. [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec)
2. [OCI Image Specification](https://github.com/opencontainers/image-spec)
3. [Distribution — GitHub](https://github.com/distribution/distribution)
4. [Garbage collection — Distribution Docs](https://distribution.github.io/distribution/about/garbage-collection/)
5. [Deploy a registry server — Docker Docs](https://docs.docker.com/registry/deploying/)
6. [Registry as a pull through cache — Docker Docs](https://docs.docker.com/docker-hub/image-library/mirror/)
7. [containerd remotes/docker — GitHub](https://github.com/containerd/containerd/tree/main/core/remotes/docker)
8. [moby/moby (v29 line)](https://github.com/moby/moby)