## Introduction

容器是共享内核的进程，安全边界由一组**各自独立、需要逐项确认**的机制叠成：进程身份（uid / capabilities）→ 系统调用面（seccomp）→ 强制访问控制（AppArmor / SELinux）→ 文件系统（只读根、最小挂载）→ 资源上限，最后是镜像来源可信（签名 / digest / 供应链）。先想清威胁模型，再决定收哪几道：隔绝"内部服务互相不信任"和隔绝"公网用户提交的代码"完全不是一个量级。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；源码片段取自 moby 模块快照 `v2.0.0-beta.31`（2026-11-13，Engine 29 线）的 `daemon/oci_linux.go` 与 `daemon/seccomp_linux.go`。能力集与默认 profile 以该版本为准。

## Threat Model First

| 威胁 | 主要防线 |
| :-- | :-- |
| 应用被 RCE，攻击者想读其他服务数据 | 非 root、userns / rootless、NetworkPolicy、只读挂载 |
| 应用想提权到宿主 root | 去掉不必要 capabilities、禁 user namespace 以外的提权、seccomp、LSM、禁特权容器 |
| 容器逃逸到宿主内核 | 及时打内核补丁、seccomp、LSM、限制设备与宿主目录挂载、必要时上沙箱运行时 |
| 供应链投毒 | 按 digest 固定、验签、准入校验、SBOM |
| 密钥泄露 | secret 挂载而非 ENV/ARG、集中密钥管理 |

![Docker 安全：逐层收紧的防线](img/security-layers.svg)

<p style="text-align: center;">图 1. 从左到右叠加的防线：身份与权限（uid/capabilities/userns）→ seccomp 系统调用过滤 → LSM 与只读根 → 资源上限与审计；右侧标注了各层最容易误判的地方。</p>

## Process Identity and Capabilities

- **不要以 root 跑业务**：Dockerfile 里 `USER` 指定非 root；或运行时 `--user 1000:1000`。容器内 root 虽然受 namespace 限制，但多数默认配置下仍比普通用户危险得多。
- **capabilities 是默认就收紧的**：Linux 把 root 特权拆成几十项能力，Docker 默认只给约 14 项，其余丢弃。`--cap-drop=ALL` 再按需 `--cap-add` 是最小权限做法；`--privileged` 等于全部放开并关闭其他若干限制。
- **`no-new-privileges`**：`--security-opt no-new-privileges` 让 setuid 二进制与 file capabilities 无法提权。
- **User Namespace / rootless**：把容器内 uid 0 映射为宿主普通 uid，是"即使逃出容器也不是 root"的兜底，见 [rootless](/docs/CS/Container/Docker/rootless.md)。

`WithCapabilities` 的实现很直观：从默认能力集出发，按 `CapAdd` / `CapDrop` / `Privileged` 调整后写进 OCI spec：

```go
// moby daemon/oci_linux.go
func WithCapabilities(ctr *container.Container) coci.SpecOpts {
	return func(ctx context.Context, client coci.Client, c *containers.Container, s *specs.Spec) (err error) {
		capabilities, err := caps.TweakCapabilities(
			caps.DefaultCapabilities(),
			ctr.HostConfig.CapAdd,
			ctr.HostConfig.CapDrop,
			ctr.HostConfig.Privileged,
		)
		if err != nil {
			return err
		}
		return coci.WithCapabilities(capabilities)(ctx, client, c, s)
	}
}
```

## Securing the Syscall Surface

**seccomp** 是系统调用白名单/黑名单：默认 profile 是黑名单思路（拦截 `clone` 的部分标志、`mount` 的某些用法、`keyctl`、`add_key` 等四十余个危险调用），不是最小白名单。自定义 JSON profile 才能做真正的白名单；`--security-opt seccomp=unconfined` 会关掉默认保护。

`WithSeccomp` 里三个分支决定默认行为：`unconfined` 直接返回；`--privileged` 只在显式给了自定义 profile 时才加载；未指定 profile 时加载默认 profile。

```go
// moby daemon/seccomp_linux.go
func WithSeccomp(daemon *Daemon, c *container.Container) coci.SpecOpts {
	return func(ctx context.Context, _ coci.Client, _ *containers.Container, s *coci.Spec) error {
		if c.SeccompProfile == dconfig.SeccompProfileUnconfined {
			return nil
		}
		if c.HostConfig.Privileged {
			var err error
			if c.SeccompProfile != "" {
				s.Linux.Seccomp, err = seccomp.LoadProfile(c.SeccompProfile, s)
			}
			return err
		}
```

**LSM**：AppArmor / SELinux 在 DAC 之外做强制访问控制，发行版默认会给容器套 profile；自己写的自定义策略可进一步限制挂载、网络、ptrace。`--security-opt apparmor=...` / `label=...` 指定，`--privileged` 会解掉。

AppArmor 的 profile 选择逻辑很直白：显式指定优先，`--privileged` 用 `unconfined`，否则用 `docker-default`；如果系统升级时把 `docker-default` 卸掉了，daemon 会尝试重新加载它：

```go
// moby daemon/oci_linux.go
// WithApparmor sets the apparmor profile
func WithApparmor(daemon *Daemon, c *container.Container) coci.SpecOpts {
	return func(ctx context.Context, _ coci.Client, _ *containers.Container, s *coci.Spec) error {
		if appArmorSupported() {
			var appArmorProfile string
			if c.AppArmorProfile != "" {
				appArmorProfile = c.AppArmorProfile
			} else if c.HostConfig.Privileged {
				appArmorProfile = unconfinedAppArmorProfile
			} else {
				appArmorProfile = defaultAppArmorProfile
			}

			if appArmorProfile == defaultAppArmorProfile {
				// Unattended upgrades and other fun services can unload AppArmor
				// profiles inadvertently. Since we cannot store our profile in
				// /etc/apparmor.d, nor can we practically add other ways of
				// telling the system to keep our profile loaded, in order to make
				// sure that we keep the default profile enabled we load it again
				// if it is missing.
				if err := daemon.loadDefaultAppArmorProfileIfMissing(); err != nil {
					return err
				}
			}
			if s.Process == nil {
				s.Process = &specs.Process{}
			}
			s.Process.ApparmorProfile = appArmorProfile
		}
		return nil
	}
}
```

SELinux 侧则是 `WithSelinux` 把容器与挂载的 label 写进 spec 的 `SelinuxLabel` / `MountLabel`；两者都是"在 spec 上声明"，真正拒绝的是内核。

## Filesystem and Runtime Hardening

- **只读根文件系统**：`--read-only` 把容器 `/` 挂成只读，需要的写入目录用 `--tmpfs /tmp` 或 volume 显式给出；能显著缩小持久化攻击面。
- **挂载最小化**：不挂 `docker.sock`（等价宿主 root）、不挂 `/etc`、`/proc/sys` 等宿主目录；`--mount` 比 `-v` 更不容易挂出意外。
- **设备与 IPC**：不 `--device` 透传；`--ipc=host`、`--pid=host`、`--net=host` 都是弱化隔离的选项。
- **资源上限也是安全**：`--pids-limit` 防 fork 炸弹，`--memory`/`--cpus` 防资源耗尽，`--ulimit` 防句柄耗尽，见 [Docker 性能](/docs/CS/Container/Docker/performance.md)。
- **容器逃逸的常见入口**：特权容器、挂载 `docker.sock`、挂载宿主根、`--cap-add=SYS_ADMIN` + 内核漏洞、用户可控的 `--security-opt`；看到这些配置就当它是宿主权限。

## Image Supply Chain

- **按 digest 拉取**：`repo@sha256:...`，不依赖可变 tag。
- **签名与来源**：cosign（Sigstore keyless）或 Notation（X.509 信任链）签 digest；BuildKit 的 `--provenance` / `--sbom` 提供构建来源与清单；这些都要在准入层验证（Kyverno `verifyImages` 或 policy-controller），否则只是"存着"。
- **最小镜像**：distroless/scratch 减少二进制与漏洞面；镜像里不带 shell 也是纵深防御之一。
- 完整链路从构建到准入见 [供应链安全](/docs/CS/Container/SupplyChain.md)；准入引擎对比见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。

## Secret Management

- **不要用 `ENV` / `ARG` / 镜像层**：`docker history`、`inspect`、镜像层都能读到；`ARG` 还会进构建 attestation。
- **运行时注入**：`--env-file`、secret 文件挂载（`/run/secrets/...`）；Compose 的 `secrets` 是文件挂载；K8s 用 Secret 卷或外部密钥系统（Vault/云 KMS）。
- **构建期**：`RUN --mount=type=secret`，内容不落到层里，见 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md)。

## Hardening Checklist

```bash
docker run -d \
  --read-only --tmpfs /tmp \
  --user 1000:1000 \
  --cap-drop=ALL --security-opt no-new-privileges \
  --pids-limit=256 --memory=512m --cpus=1 \
  --mount type=tmpfs,dst=/run \
  nginx:stable
```

检查清单：非 root（`--user`）✓；能力最小化（`--cap-drop=ALL` 按需 add）✓；seccomp 默认开 ✓；AppArmor/SELinux 默认 profile ✓；no-new-privileges ✓；只读根 + tmpfs ✓；不挂宿主敏感路径与 docker.sock ✓；资源限额 ✓；危险选项（`--privileged`、`--pid=host`、`--net=host`）有理由才用 ✓；镜像按 digest 且验签 ✓。

## Production Practices

**宿主基线（daemon.json）**：

```json
{
  "no-new-privileges": true,
  "userns-remap": "default",
  "seccomp-profile": "/etc/docker/seccomp.json"
}
```

- **`no-new-privileges: true`**：全局禁止 setuid/file capabilities 提权，单容器可显式覆盖；对常规业务无感，收益大。
- **`userns-remap`**：把容器内 root 映射到宿主非特权区间（`/etc/subuid`、`/etc/subgid`），等效于 rootful daemon 下的"每个容器弱隔离"，但会改变 volume 属主、需要迁移已有镜像与容器，且与部分驱动/特性不兼容。生产二选一：要么用 userns-remap，要么用 rootless（见 [rootless](/docs/CS/Container/Docker/rootless.md)）。
- **自定义 seccomp**：先 `defaultAction: SCMP_ACT_ERRNO` 做白名单，用 `strace` 或审计记录冷启动阶段的 syscall 集合，再逐步放开；不要用 `unconfined` 图省事。
- **daemon socket 权限**：`/var/run/docker.sock` 属 `docker` 组，能访问它的人等价宿主 root；不要挂进业务容器，不要给普通用户加组。需要给 CI 用时走 rootless 或独立 daemon，而不是共享同一 socket。需要按 API 请求做细粒度鉴权时用授权插件（见 [Docker 插件](/docs/CS/Container/Docker/plugins.md)），或在 socket 前放一个只放行白名单端点的 proxy。

**镜像与构建侧**：

- 基础镜像按 digest 固定，选 distroless / minimal；镜像里不放 SSH、编译器、包管理器（构建阶段用完即弃）。
- Dockerfile 里 `USER` 非 root；`COPY --chown` 明确属主；`--read-only` 根 + tmpfs；不在 `ENV`/`ARG` 里碰密钥。
- 构建期 secret 用 `RUN --mount=type=secret`，构建参数不传敏感值（会进 history 与 attestation）。
- CI 门禁：`trivy image` / `hadolint` / `cosign verify`，按 digest 验签通过才允许部署；细节见 [Docker 工具](/docs/CS/Container/Docker/tools.md) 与 [供应链安全](/docs/CS/Container/SupplyChain.md)。

**运行时策略**：

- 业务容器一律非 root + `--cap-drop=ALL` 按需加 + no-new-privileges + 只读根；需要绑 80 的用高位端口或 `NET_BIND_SERVICE`。
- 禁止 `--privileged`、挂载 `docker.sock`、挂载宿主根、`--pid=host`、`--net=host` 默认放开，用准入策略（K8s 的 PSS Restricted 或 Kyverno/Gatekeeper）在集群侧兜底。
- 容器间流量收敛：默认 bridge 用 `--icc=false` 或自定义网络按需连接；跨主机/K8s 用 [NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md)。
- 审计：`docker events` 与 `auditd` 规则覆盖 `docker.sock` 访问、`docker exec`、特权容器创建；把 daemon 日志送进集中日志。
- 补丁节奏：内核与 runc / containerd / dockerd 一起升级；运行时逃逸类 CVE（例如 `runc` 的 `/proc` 写入类问题）往往只需改版本，不需要改业务配置。

**最小权限模板（只读、非 root、无能力、有限额）**：

```bash
docker run -d --name web \
  --user 10001:10001 \
  --read-only --tmpfs /tmp --tmpfs /var/cache/nginx --tmpfs /var/run \
  --cap-drop=ALL --cap-add=NET_BIND_SERVICE \
  --security-opt no-new-privileges \
  --pids-limit=256 --memory=512m --cpus=1 \
  --mount type=bind,src=/var/www/html,dst=/var/www/html,readonly \
  -p 8080:80 nginxinc/nginx-unprivileged:stable
```

## Pitfalls

- **只开 `--cap-drop=ALL` 忘加回**：`nginx` 绑 80 端口需要 `NET_BIND_SERVICE` 或改监听高位端口；收权限要在测试环境先验证。
- **`--user` 与文件属主**：镜像里文件属于 root 时，非 root 进程写不了；构建时 `COPY --chown` 或挂可写卷。
- **seccomp 自定义 profile 阻断业务**：先 audit（返回 `EPERM` 日志）再 enforce；不同架构 syscall 编号不同，profile 要带 archMap。
- **特权容器不是"只是调试方便"**：它同时关掉 capabilities、seccomp、AppArmor、设备限制，等价宿主 root。
- **不要依赖运行时加固替代内核补丁**：逃逸漏洞的最终修复是内核与运行时升级。

## Reading Order

- 运行时链路：读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md) 的 Isolation 一节。
- 内核原语：读 [Namespace](/docs/CS/OS/Linux/namespace.md)、[Cgroup](/docs/CS/OS/Linux/cgroup.md)。
- 供应链与准入：读 [供应链安全](/docs/CS/Container/SupplyChain.md)、[Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)、[Runtime Security](/docs/CS/Container/RuntimeSecurity.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [rootless](/docs/CS/Container/Docker/rootless.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)
- [Pod Security](/docs/CS/Container/k8s/PodSecurity.md)

## References

1. [Docker security — Docker Docs](https://docs.docker.com/engine/security/)
2. [Seccomp security profiles for Docker — Docker Docs](https://docs.docker.com/engine/security/seccomp/)
3. [Capabilities — Docker Docs](https://docs.docker.com/engine/security/)
4. [AppArmor / SELinux — Docker Docs](https://docs.docker.com/engine/security/apparmor/)
5. [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
6. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)