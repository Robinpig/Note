## Introduction

存储要回答两个分开的问题：**数据放哪**（生命周期与可见范围）和**文件系统怎么来**（联合挂载）。前者靠三种挂载——volume、bind、tmpfs；后者靠 Storage Driver（graphdriver 的 overlay2，或 Engine 29 默认的 containerd image store）把镜像层与容器可写层拼成 rootfs。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）。新装默认使用 **containerd image store**（`docker info` 显示 `overlayfs`）；从旧版本升级的数据目录仍可能是 **overlay2**。源码片段取自 moby 模块快照 `v2.0.0-beta.31`：graphdriver 片段用于说明 overlay2 联合挂载机制，`daemon/containerd` 片段与 containerd v2.4.2 的插件命名用于说明新存储布局。

## Three Kinds of Mounts

![存储：三类挂载与 Storage Driver](img/storage-mounts.svg)

<p style="text-align: center;">图 1. 容器可写层随容器生灭；volume / bind / tmpfs 把数据放到容器生命周期之外，但三者的所有权与风险不同。</p>

| 方式 | 存放位置 | 生命周期 | 适用 |
| :-- | :-- | :-- | :-- |
| **volume** | `/var/lib/docker/volumes/<name>/_data` | 独立于容器；`docker rm -v` 才会连带删匿名卷 | 数据库数据、容器间共享、备份 |
| **bind mount** | 宿主任意路径 | 完全跟宿主路径走 | 开发挂源码、给容器配置/证书文件 |
| **tmpfs** | 内存 | 容器停即消失，计入内存 | 临时文件、缓存、需要内存盘的数据 |
| 可写层 | 容器自身的 upper 目录 | 容器删除即丢 | 只是运行时写入，不是持久化 |

选择顺序：需要持久 → volume；需要把宿主已有目录带进去 → bind；只是临时高速写 → tmpfs。**可写层不是数据落点**：删容器就没了，而且写它会触发 copy-up，性能差。

## overlay2 Mechanics

overlayfs 三个目录：`lowerdir`（只读层，可多个）、`upperdir`（可写层）、`merged`（合并视图）。每个容器目录下有三个文件/目录：`lower`（记录 lowerdir 链）、`diff`（upperdir）、`merged`（挂载点），还有一个 `link` 文件指向 `/var/lib/docker/overlay2/l/<短名>`，用于缩短挂载参数长度（overlayfs 对 lowerdir 字符串长度有限制）。

挂载时读 `lower` 文件拼出 lowerdir，没有 lower（比如 `FROM scratch`）就直接返回 diff 目录——这是 `Driver.Get` 的实际逻辑：

```go
// moby daemon/graphdriver/overlay2/overlay.go
func (d *Driver) Get(id, mountLabel string) (_ string, retErr error) {
	d.locker.Lock(id)
	defer d.locker.Unlock(id)
	dir := d.dir(id)
	if _, err := os.Stat(dir); err != nil {
		return "", err
	}

	diffDir := path.Join(dir, diffDirName)
	lowers, err := os.ReadFile(path.Join(dir, lowerFile))
	if err != nil {
		// If no lower, just return diff directory
		if os.IsNotExist(err) {
			return diffDir, nil
		}
		return "", err
	}
```

`lower` 文件里存的不是绝对路径，而是一串指向 `l/` 目录的短链接名——由 `getLower` 拼成完整的 lowerdir 链，并顺手挡住过深的层数：

```go
// moby daemon/graphdriver/overlay2/overlay.go
func (d *Driver) getLower(parent string) (string, error) {
	parentDir := d.dir(parent)

	// Ensure parent exists
	if _, err := os.Lstat(parentDir); err != nil {
		return "", err
	}

	// Read Parent link fileA
	parentLink, err := os.ReadFile(path.Join(parentDir, "link"))
	if err != nil {
		return "", err
	}
	lowers := []string{path.Join(linkDir, string(parentLink))}

	parentLower, err := os.ReadFile(path.Join(parentDir, lowerFile))
	if err == nil {
		parentLowers := strings.Split(string(parentLower), ":")
		lowers = append(lowers, parentLowers...)
	}
	if len(lowers) > maxDepth {
		return "", errors.New("max depth exceeded")
	}
	return strings.Join(lowers, ":"), nil
}
```

这解释了为什么镜像层数超过上限（128 层，Docker build 老限制）会失败、为什么每层都多一个 `link` 短名：overlayfs 的 `lowerdir=` 是一个挂载选项字符串，路径越长越容易越界，短名目录把长度压下来。

## The containerd Snapshotter Store

Engine 29 默认的 `overlayfs` 不是上面的 graphdriver，而是把镜像与容器文件系统交给 containerd 的两层结构：**content store 存不可变 blob，snapshotter 存解包后的快照**。数据都在 data-root 下，但归属不同：

| 路径 | 归属 | 内容 |
| :-- | :-- | :-- |
| `/var/lib/docker/containers/`、`volumes/`、`plugins/` | dockerd | 容器配置与日志、卷、v2 插件，与存储驱动无关 |
| `/var/lib/docker/containerd/daemon/` | 内嵌（或外部）containerd | containerd 的根目录；`io.containerd.content.v1.content/blobs/sha256/` 是内容寻址的 blob，`io.containerd.snapshotter.v1.overlayfs/` 是 overlayfs 快照，`io.containerd.metadata.v1.bolt/meta.db` 是快照/镜像/租约的元数据 |
| `/var/lib/docker/overlay2/` | 旧 graphdriver | 只有从旧版本升级且未迁移的 data-root 才有 |

容器启动时不再由 dockerd 自己拼 `lowerdir`，而是由 snapshotter 按快照 ID 准备挂载。镜像的根快照名由各层 `diff_ids` 的 **ChainID** 算出来，这一步就是 `getImageSnapshot`：

```go
// moby daemon/containerd/image_snapshot.go
func (i *ImageService) getImageSnapshot(ctx context.Context, descriptor *ocispec.Descriptor) (string, error) {
	c8dImg := c8dimages.Image{
		Target: *descriptor,
	}

	platformImg, err := i.NewImageManifest(ctx, c8dImg, c8dImg.Target)
	if err != nil {
		return "", err
	}

	cfgDesc, err := platformImg.Config(ctx)
	if err != nil {
		return "", err
	}

	if strings.HasPrefix(strings.ToLower(cfgDesc.MediaType), "application/vnd.docker.ai.") {
		return "", errors.New("Running AI models directly by the Engine is not supported yet, please use 'docker model run' instead")
	}

	unpacked, err := platformImg.IsUnpacked(ctx, i.snapshotter)
	if err != nil {
		return "", err
	}

	if !unpacked {
		if err := platformImg.Unpack(ctx, i.snapshotter); err != nil {
			return "", err
		}
	}

	diffIDs, err := platformImg.RootFS(ctx)
	if err != nil {
		return "", err
	}

	snapshot := identity.ChainID(diffIDs).String()

	return snapshot, nil
}
```

- `diffIDs` 来自镜像 config 的 `rootfs.diff_ids`（未压缩内容的哈希），`identity.ChainID` 把它们按顺序串成链；每个镜像层对应一个 ChainID 命名的 snapshot，同内容镜像天然复用同一条链。
- 若 `unpacked` 为 false（比如镜像刚 import、或 snapshotter 换过），会在这里同步 `Unpack` 一次再返回快照名，所以"第一次 `docker run` 比预想慢"常常发生在解包，而不是容器创建本身。
- config 的 mediaType 以 `application/vnd.docker.ai.` 开头的模型镜像在这里直接报错，提示改用 `docker model run`：Engine 29 不把模型包当普通 rootfs 跑容器，把它和非模型镜像分开。
- 容器的可写层由 `createLayer` 准备：先以 `layerName` 为 ID 创建一个 **lease**，把 lease 写进 context，再 `sn.Prepare(ctx, layerName, parentSnapshot)`，`parentSnapshot` 就是镜像根快照的 ChainID；有 `--init` 时先 `prepareInitLayer` 并把 parent 换成 `<layerName>-init` 快照，daemon 开了 userns-remap（`idMapping` 非空）时走 `remapSnapshot` 创建做过 UID/GID 映射的快照。lease 是 containerd GC 的引用凭证，容器存在期间它保证快照与祖先层不会被清掉；`rwLayer.Mount` 最终只是向 snapshotter 要 `mount.Mounts` 并挂载。
- 这套结构引出的运维差异：`du -sh /var/lib/docker/overlay2` 看不到新存储的占用，要看 `/var/lib/docker/containerd/daemon` 与 `docker system df -v`；不要把 content store 的 blob 当普通 tar 手删，删了 blob 而元数据还在会让镜像引用悬空；`image prune` 删除的是镜像引用，内容与快照由 containerd GC 根据 lease/标签回收。
- 不要在同一 data-root 上手工混用两种布局：旧 data-root 升级后保持 overlay2 就继续用旧目录；切到 containerd store 时交给 daemon 迁移逻辑（`daemon/containerd/migration/`）处理，迁移前备份。

## Copy-on-Write Traps

- **大文件小改动 = 整份复制**：数据库文件、WAL、日志文件放在可写层会反复 copy-up，性能雪崩；把数据目录挂 volume。
- **层数过深**：history 层太多时 lowerdir 链变长，创建与 readdir 变慢；多阶段构建与合并 RUN 能缓解。
- **跨层删文件不减体积**：在 next 层 `rm` 只是加 whiteout，前一层仍占空间；要在构建时把清理放进同一条 RUN。
- **fuse-overlayfs**：rootless 下内核不允许非特权 overlay 时退回它，性能明显下降（见 [rootless](/docs/CS/Container/Docker/rootless.md)）。

## Volume Operations

```bash
docker volume create pgdata
docker run -d --name pg -v pgdata:/var/lib/postgresql/data postgres:18
docker volume ls
docker volume inspect pgdata --format '{{.Mountpoint}}'
# 备份：用临时容器挂同一个卷
docker run --rm -v pgdata:/data -v "$PWD":/backup busybox tar czf /backup/pgdata.tgz -C /data .
docker volume prune        # 删未被容器引用的匿名卷
```

- **命名卷 vs 匿名卷**：`-v pgdata:/data` 是命名卷，`-v /data` 是匿名卷（容器删除后留在 dangling 列表）；生产只用命名卷。
- **`--mount` 比 `-v` 清晰**：`--mount type=bind,src=/host/dir,dst=/data,readonly` 参数不靠冒号分隔，路径含特殊字符时更安全。
- **bind 的宿主路径必须存在**：`-v` 会自动创建一个空目录，`--mount` 直接报错——前者常导致"挂了个空目录"的静默错误。
- **SELinux**：启用 SELinux 的宿主要加 `:Z` 或 `:z` 标签，否则容器读不到挂载内容。

## Logs Are Also Disk

容器日志默认走 json-file，写在 `/var/lib/docker/containers/<id>/<id>-json.log`，**默认不轮转**。镜像、容器可写层、日志、卷四者都吃磁盘，排障先看：

```bash
docker system df -v        # 镜像/容器/卷/构建缓存各自占用
du -sh /var/lib/docker/containers/*/*-json.log | sort -h | tail
```

日志轮转配置见 [Docker 日志](/docs/CS/Container/Docker/logging.md)；`docker system prune` 会删掉停止的容器、无 tag 镜像与构建缓存，执行前看清 `-a` 与 `--volumes` 的差异。

## Cleaning Up

| 命令 | 删除对象 |
| :-- | :-- |
| `docker container prune` | 已停止的容器与可写层 |
| `docker image prune` / `-a` | 悬空镜像 / 所有无容器引用的镜像 |
| `docker volume prune` | 未被引用的卷（**数据会没**） |
| `docker builder prune` | 构建缓存 |
| `docker system prune -a --volumes` | 以上全部（最重） |

## Production Practices

**文件系统与分区**：

- `/var/lib/docker` 独立分区或独立卷，建议 XFS（`ftype=1`，否则 overlay2 报 `upper fs does not support d_type`）或 ext4；不要放 NFS/CIFS（overlay2 不支持，且锁语义不可靠）。
- 文件系统 mount 选项保持 `pquota`（XFS）才能按容器配额：`dockerd --storage-opt size=10G` 会给容器可写层做项目配额。overlay2 的 `parseStorageOpt` 只认 `size` 这一个键：

```go
// moby daemon/graphdriver/overlay2/overlay.go
func (d *Driver) parseStorageOpt(storageOpt map[string]string, driver *Driver) error {
	// Read size to set the disk project quota per container
	for key, val := range storageOpt {
		key = strings.ToLower(key)
		switch key {
		case "size":
			size, err := units.RAMInBytes(val)
			if err != nil {
				return err
			}
			driver.options.quota.Size = uint64(size)
		default:
			return fmt.Errorf("Unknown option %s", key)
		}
	}

	return nil
}
```

这个配额只限制容器的**可写层**，不限制 volume；容器写满可写层表现为 `no space left on device`，而不是宿主机整盘满。

- **Engine 29 的 containerd store 下**，`--storage-opt size` 仍作用在 snapshotter 的 upper 上；限制 volume 大小用 `--mount type=volume,volume-opt=...` 或 XFS project quota 由编排侧管理，Docker volume 本身不提供 quota。

**卷的备份、恢复与迁移**：

```bash
# 备份（停机窗口内保证一致性；数据库先做逻辑备份或停写）
docker run --rm -v pgdata:/data:ro -v /backup:/backup busybox \
  tar czf /backup/pgdata-$(date +%F).tgz -C /data .

# 恢复（先恢复到新卷再切换，避免覆盖线上数据）
docker volume create pgdata-restore
docker run --rm -v pgdata-restore:/data -v /backup:/backup busybox \
  tar xzf /backup/pgdata-2026-12-25.tgz -C /data
```

- 备份要校验恢复流程；只看 tar 生成成功等于没备份。
- 跨主机迁卷只能走"备份 → 传输 → 恢复"，Docker 没有原生的卷迁移或复制。
- 命名卷名要和编排文件解耦，升级/重建容器不重建卷；`docker compose down` 不要随口加 `-v`。

**磁盘水位与清理**：`docker system df -v` 与 `du -sh /var/lib/docker/*` 作为日常巡检；清理用带过滤器的定时任务而不是一刀切 `prune -a --volumes`（会删掉未挂载的卷数据）。容器日志单独限额，见 [Docker 日志](/docs/CS/Container/Docker/logging.md)；磁盘告警阈值 80%，给容器可写层与日志留出余量。

**SELinux / AppArmor**：SELinux 宿主机用 bind 挂载必须打标签（`:Z` 私有、`:z` 共享），否则 `Permission denied`；AppArmor 的 `docker-default` 会拦截对受保护路径的写入，需要挂载 `/var/lib/mysql` 之类的路径时改用 volume 而不是 bind。

## Reading Order

- 镜像层本身的对象模型：读 [Docker 镜像](/docs/CS/Container/Docker/image.md)；内核侧：读 [overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md)。
- 日志占盘：读 [Docker 日志](/docs/CS/Container/Docker/logging.md)；资源限额：读 [Docker 性能](/docs/CS/Container/Docker/performance.md)。
- 集群侧存储：读 [K8s 存储](/docs/CS/Container/k8s/Storage.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Docker 日志](/docs/CS/Container/Docker/logging.md)
- [Docker 性能](/docs/CS/Container/Docker/performance.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)
- [Docker CLI](/docs/CS/Container/Docker/cli.md)

## References

1. [Use volumes — Docker Docs](https://docs.docker.com/engine/storage/volumes/)
2. [Bind mounts — Docker Docs](https://docs.docker.com/engine/storage/bind-mounts/)
3. [overlayfs — Linux Kernel Documentation](https://docs.kernel.org/filesystems/overlayfs.html)
4. [dive — GitHub](https://github.com/wagoodman/dive)
5. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)