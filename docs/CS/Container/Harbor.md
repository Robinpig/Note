## Introduction

Harbor 是 CNCF 毕业的容器镜像仓库，定位是"在 OCI Distribution 之上加一层企业控制面"：Projects 与 RBAC、复制、漏洞扫描、签名与 referrers、代理缓存、配额、垃圾回收、审计日志、Webhook，都是 Distribution 规范之外的增量。它仍然后端用一个标准 registry（Distribution）存 blob 与 manifest，只是所有请求都要先向 `harbor-core` 换一张 token 才能通过。

> [!NOTE]
> 版本基线：**Harbor v2.16.x**（v2.16.0 2026-11-10，v2.16.1 2026-12-04；上一维护线 v2.15.16 同日）。v2.16 的关键变化：**缓存组件由 Redis 换成 Valkey、随包数据库升到 PostgreSQL 18**、支持多架构镜像（amd64/arm64）、代理缓存可配置、项目自定义角色、仓库过滤与 stale serving、referrers 相关能力、Webhook 出站策略；漏洞扫描使用 Trivy。

## Architecture: Core, Registry, Jobs

![Harbor：在 Distribution 之外加了一层控制面](img/harbor-architecture.svg)

<p style="text-align: center;">图 1. 客户端先到 core 换 token，再带 token 访问 registry；数据库/缓存与 jobservice 在侧边支撑元数据、复制、GC 与扫描，portal 提供 UI、审计与 Webhook。</p>

- **harbor-core**：API 入口、Token Service、认证（本地 DB / LDAP / OIDC）、RBAC 与配额判定、项目与仓库元数据、代理缓存的策略配置；2.16 起支持自定义项目角色。
- **registry**：标准 Distribution，只认 token 与路径，负责 blob/manifest 读写，存储落在本地卷、S3、OSS 等对象存储；不参与鉴权决策。
- **portal**：Web UI、审计日志、Webhook 出站配置（2.16 新增出站策略）。
- **jobservice**：异步任务执行器——复制、垃圾回收、保留策略清理、漏洞扫描都作为 job 提交给它；Trivy adapter 在 jobservice 里运行。
- **数据库与缓存**：PostgreSQL 存元数据（2.16 随包 PG 18），Valkey（2.16 起替代 Redis）做会话/缓存/防重。两者都可以外部化。
- **nginx/反向代理**：在前端终止 TLS、做转发与限流；大镜像推送超时、`client_max_body_size` 这类问题通常出在这一层。

## Token Flow: Why login and push/pull Are Two Requests

Harbor 的鉴权不是"registry 查密码"，而是**换票**：

1. 客户端 `docker login` 或 `docker pull` 先请求 core 的 token 服务（`/service/token`），携带 Basic 凭证或已登录会话；
2. core 完成认证，并按项目角色判断该用户对目标仓库是否有 pull/push 权限，签发带 scope 的 JWT；
3. 客户端拿 JWT 作为 Bearer token 访问 registry；registry 独立校验 token（验签与 scope），通过后放行。

所以排查 401/403 时分清两段：**token 换不到**（认证失败、密码/LDAP/OIDC 配置问题）还是 **token 拿到了但 scope 不够**（项目权限、仓库名拼写、机器人账号未过期）。日志要同时看 nginx、core 与 registry 三处。

## Mechanisms

- **Projects 与配额**：项目是权限与配额的最小单位；配额按已存 blob 计算（同一 blob 跨仓库只算一次，manifest 另计）。配额满时推送报 413/denied，清理要按仓库做保留策略再跑 GC。
- **复制**：endpoint（Harbor 或通用 registry）之间 push/pull；支持按仓库/标签过滤、定时触发、覆盖开关。复制的是**镜像与 artifact**——要确认签名与 SBOM 这类 referrers 被一并复制，否则下游验签断链。
- **代理缓存（proxy cache）**：把远程仓库当上游按需拉取并缓存，用于加速与减少外网出口；2.16 起缓存策略可配置。
- **漏洞扫描**：Trivy 扫描镜像（可配置扫描时机与严重级别门槛），结果挂在 artifact 上；离线环境要单独维护 Trivy 漏洞库更新。
- **签名与不可变标签**：可启用 tag 不可变；签名（cosign / Notation 产物）以 artifact 形式存仓库并随 referrers 发现；2.16 的仓库过滤与 stale serving 让"引用了不存在的 tag 时返回什么"也可控。
- **垃圾回收**：标记-清除模式。先删除 artifact/tag，再跑 GC 才会真正删 blob；GC 期间要避免并发写入（按官方建议做），否则可能删掉正在上传的层。
- **审计与 Webhook**：每个操作写审计日志；事件经 Webhook 推给外部系统（2.16 增加出站策略约束，避免任意地址外推）。

## Deployment Topologies

| 拓扑 | 组成 | 适用 |
| :-- | :-- | :-- |
| 一体化（all-in-one） | 单容器内起 core/registry/portal/jobservice/DB/缓存 | 测试、小规模；数据容器重启即丢，不适合生产 |
| 生产单机/HA | core 多副本（无状态）挂 LB + 共享对象存储 + 外部 PostgreSQL + 外部 Valkey | 常规生产；HA 的关键是共享存储与无状态 core |
| 云上托管 | ACR、ECR、GCR 等 | 不想运维，但控制面能力各有取舍 |

部署前先把证书与 DNS 打通：Harbor 的 token 与重定向依赖外部可访问的 `EXTERNAL_URL`，Docker daemon 要求 HTTPS 或显式 insecure-registries。

## Pitfalls

- **GC 与保留策略顺序**：保留策略删 tag 后必须再跑 GC；"删了但磁盘没降"通常是没跑 GC 或有其他仓库引用同一 blob。
- **复制链路里的凭据**：远端 endpoint 的 robot 账号权限、过期时间与证书信任问题占复制失败的大多数。
- **扫描器离线**：Trivy 库更新失败时，扫描任务不降级为重扫，会反映为"没有新的扫描结果"。
- **代理缓存回源**：上游限流或删除 tag 后，缓存侧表现为拉取失败或旧 manifest；需要按仓库清理缓存。
- **版本跨度升级**：2.16 换掉了缓存组件（Valkey）与随包数据库大版本（PG 18），从 2.15 升级要按官方 upgrade 路径逐版本走，不要跨版本跳。

## Reading Order

- 先读 [Docker 仓库](/docs/CS/Container/Docker/registry.md) 了解 Distribution 的基本对象（repository/manifest/blob）与本页 token 流程的底层；再读 [Docker 镜像](/docs/CS/Container/Docker/image.md) 理解 manifest list 与 digest。
- 镜像来源验证：读 [供应链安全](/docs/CS/Container/SupplyChain.md) 了解 cosign / Notation 产物如何挂在 digest 上。
- 准入门禁：读 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 仓库](/docs/CS/Container/Docker/registry.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)
- [Podman](/docs/CS/Container/Podman/Podman.md)

## References

1. [Harbor Documentation](https://goharbor.io/docs/)
2. [goharbor/harbor releases](https://github.com/goharbor/harbor/releases)
3. [Harbor v2.16.1 Release Notes](https://container-registry.com/docs/release-notes/harbor/v2.16.1/)
4. [Harbor Maintainers Track — KubeCon + CloudNativeCon North America 2026](https://cdn.sessionize.com/download/fbalgeqhaklepbaw~Mdoq6abFUGsqZp9ThSg2ZU.pdf~harbor-maintainers-track-kubecon-cloudnative-america-2026.pptx.pdf)
5. [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md)
6. [Trivy Documentation](https://trivy.dev/latest/docs/)