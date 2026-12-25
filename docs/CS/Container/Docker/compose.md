## Introduction

Compose 把一长串 `docker run` 参数固化成一份 YAML，用 **project → service → container** 三层组织本机的多容器应用：project 是隔离边界（默认取目录名），service 描述"跑什么、怎么配、依赖谁"，container 是实际实例。它没有控制面也没有调度器：`docker compose up` 只是在**当前这台机器**上按依赖顺序创建容器、网络与卷。

> [!NOTE]
> 版本基线：Compose 以 Docker Desktop / Engine 29 随附的 `docker compose` 插件（Compose v2，非 `docker-compose` Python 版）与 **Compose Specification** 为准；下文按 v2 插件语义。`deploy` 字段在单机上的行为、`develop.watch` 等以当前 Compose 文档为准。

## Project, Service, Container

![Compose：project → service → container](img/compose-model.svg)

<p style="text-align: center;">图 1. 从左到右：compose.yaml 的 services/networks/volumes → 以 project 隔离命名 → service 展开为容器 → project 默认网络与命名卷。</p>

| 层级 | 说明 |
| :-- | :-- |
| **project** | 由 `name:` 或目录名决定；容器名 `<project>-<service>-<n>`、网络 `<project>_default`、卷 `<project>_<vol>` 都带前缀 |
| **service** | 一份运行配置：镜像/构建、命令、环境、端口、网络、卷、健康检查、依赖 |
| **container** | service 的实例；`replicas` 之外通常一个 service 一个容器；`scale` 可拉起多个 |

```yaml
name: shop
services:
  web:
    build: .
    ports: ["8080:80"]
    environment:
      APP_ENV: dev
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 10
volumes:
  pgdata:
secrets:
  db_password:
    file: ./db_password.txt
```

## Key Fields and Pitfalls

### depends_on Does Not Mean "Ready"

- 默认 `depends_on` 只保证**启动顺序**，不等依赖就绪；配合 `condition: service_healthy`（依赖有 healthcheck）才是"就绪后启动"。
- 反过来，应用本身也应该做重试逻辑，Compose 的编排不能替代健壮性。

### restart Policy

`restart: no | always | on-failure | unless-stopped` 与 `docker run --restart` 一致；`deploy.restart_policy` 只在 Swarm 生效。

### deploy Fields Do Not Work on Single Host

`deploy.replicas`、`deploy.resources.limits`、`deploy.placement`、`deploy.update_config` 等在单机 `docker compose up` 下**不生效**（除 `resources` 的 CPU/内存部分在部分版本上支持外，以官方文档为准）。单机要限额用 `mem_limit` / `cpus` 或 `compose` 的 `deploy.resources.limits`（新版 docker compose 支持）；副本数用 `docker compose up --scale web=3`。

### Env Vars and .env

- `.env` 在同目录**自动加载**，参与 YAML 的 `${VAR}` 插值；`env_file:` 才是把变量注入容器环境。
- `${VAR:-default}` 提供默认值；`$$` 转义字面 `$`。
- 构建参数用 `build.args`，运行时环境用 `environment`，两者不互通。

### Overrides and Profiles

```bash
docker compose -f compose.yaml -f compose.override.yaml up -d
docker compose --profile debug up -d
```

- `compose.override.yaml` 在同目录自动合并；`extends` 做跨文件继承（同主机），`include`（Compose Spec）引入其他文件。
- `profiles` 让某些 service 默认不启动，按 `--profile` 显式打开；`web` 与依赖它的 service 需同一 profile 或 `__profiles__`。

### Common Commands

```bash
docker compose up -d --build          # 构建并后台启动
docker compose ps
docker compose logs -f web
docker compose exec web sh
docker compose run --rm web migrate   # 一次性命令（--rm 清理）
docker compose config                 # 打印合并后的最终配置
docker compose down -v                # 停并删容器/网络/命名卷（数据会没）
```

`run` 与 `exec` 的区别：`exec` 进运行中的服务容器；`run` 新起一个一次性容器（默认不映射端口、不启依赖的 `ports`），适合迁移或测试。

## Advanced Fields

### Networks and Volumes

- 默认创建 `<project>_default` 网络；service 名即 DNS 名。用 `networks.<name>.aliases` 起别名；`external: true` 复用已有网络。
- 顶层 `volumes` 声明命名卷，service 里引用 `name:path`；匿名卷写成 `/path`（删除容器后留 dangling）。
- 外置卷 `external: true` 不随 `down -v` 删除；开发数据常用它避免误删。

### Secrets and Configs

- `secrets` 在单机 docker compose 中是**文件挂载**（默认到 `/run/secrets/<name>`），不是加密存储；文件本身在宿主上，注意权限。
- `configs` 同理挂进容器；Swarm 模式下才由 Raft 管理。
- 不要把密钥写进 `environment` 或提交进 compose.yaml。

### Extends, Include, and YAML Anchors

- `extends` 继承同主机上的 service 定义；`include` 引入其他文件并参与合并（较新 Compose Spec）。
- `x-` 前缀的顶层块是扩展字段，配合 YAML anchor（`&common` / `*common` / `<<:`）复用配置；不要用它藏密钥。

### GPU and Devices

- `deploy.resources.reservations.devices`（`driver: nvidia`, `count: all`, `capabilities: [gpu]`）或 `gpus: all`（Compose v2 语法）暴露 GPU；需要宿主机装 NVIDIA Container Toolkit。

### Develop / Watch

`develop.watch` 声明文件变更动作：`sync`（同步进容器）、`rebuild`（重建）、`sync+restart`；`docker compose watch` 启动时监听。只适合开发闭环，不是生产部署方式。

### Lifecycle Hooks

`pre_start`、`post_start`、`pre_stop`（`post_stop`）以容器内命令的形式在生命周期节点执行；与 healthcheck、entrypoint 分工不同，别把主逻辑塞进 hooks。

### Security Baseline

- `read_only: true` + `tmpfs: [/tmp]`：只读根文件系统，必要目录挂内存盘或卷。
- `cap_drop: [ALL]` 再按需 `cap_add`；`security_opt: [no-new-privileges:true]`；`user: "1000:1000"`。
- 不挂 `docker.sock`；基础镜像按 digest 固定。

## Under the Hood: How Compose Drives the Engine

Compose 不是编排控制器：没有期望状态数据库，也没有调谐循环。每次 `docker compose up` 都是**一次性的 diff**：

1. 读 YAML、合并 override、插值环境变量，算出每个 service 的最终配置；
2. 通过 Docker API 按 project 查已有容器 / 网络 / 卷——靠的是对象上的 `com.docker.compose.project`、`service`、`config-hash` 等 label；
3. 比较配置哈希：镜像、命令、环境、挂载等变了就**重建容器**（不是原地改）；没变的不动；
4. 按 `depends_on` 拓扑顺序与健康条件启动，创建缺失的网络与卷，创建容器时注入同样的 label。

这带来几条直觉之外的结论：

- **Compose 的"状态"在 Docker 对象 label 里**：丢了容器就丢了 compose 对它的认知；手工 `docker run` 起的容器不属于任何 project，`compose down` 不会碰它。
- **改一个字段 = 重建该 service 的容器**，不是热更新；容器名不变但容器 ID 变了。
- **`--remove-orphans`** 清理"属于同一 project 但已从 compose.yaml 删掉的 service"对应的容器；不加这个参数它们会一直留着。
- **`scale` 的容器名带序号**（`web-1`、`web-2`）；多副本时不要写 `container_name`（会冲突）。
- **没有自愈**：容器挂了靠 restart policy 拉起来；配置漂移（有人 `docker exec` 改了东西）Compose 不感知，`up` 也不会"纠正"它，除非重建。

## Production Deployment

**发布清单**（单机 Compose 用于生产时的底线）：

```yaml
services:
  web:
    image: registry.example.com/app@sha256:<manifest digest>
    pull_policy: always            # 或 missing；按 digest 时 always 更明确
    restart: unless-stopped
    init: true
    stop_grace_period: 30s
    read_only: true
    tmpfs: ["/tmp", "/run"]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    user: "10001:10001"
    healthcheck:
      test: ["CMD", "/app","healthz"]
      interval: 15s
      timeout: 3s
      retries: 3
      start_period: 20s
    depends_on:
      db:
        condition: service_healthy
    logging:
      driver: json-file
      options: { max-size: "50m", max-file: "3" }
    mem_limit: 1g
    cpus: 1.5
    volumes:
      - appdata:/var/lib/app
volumes:
  appdata:
```

- **按 digest 而不是 tag**；更新发布 = 改清单里的 digest → `docker compose pull web` → `docker compose up -d web`。
- **`mem_limit` / `cpus`** 与旧版 `deploy.resources` 二选一，只写一种避免歧义；不设限额等于共享宿主，生产至少设内存上限。
- **`restart: unless-stopped`**；如果由 systemd 单元（`docker compose up -d` 的 `ExecStart`）管理，则让 systemd 负责拉起、容器 `restart: no`，二选一别叠加。
- **`logging` 必须带轮转**，daemon 全局默认也要配，双保险。
- **`stop_grace_period`** 与应用实际优雅退出时间匹配（Java 常见 30s、Go 常见 5–10s），`docker compose stop` / `down` / 重建都遵循。
- **`init: true`** 给不会当 PID 1 的应用补一个 init；`read_only` + tmpfs + `cap_drop` + `no-new-privileges` 是低成本加固。
- **`secrets` 在单机 Compose 是文件挂载**；别用 `env_file` 装密钥（会进 `docker inspect`）；用 secret 文件或外部注入（Vault agent、云密钥挂载）。
- **`pull_policy: always`** 在维护窗口前先 `docker compose pull`，验证 digest 再切换；避免启动时才发现拉取失败。

**升级与回滚**：

- 单服务发布用 `docker compose up -d --no-deps web`（只重建 web，不动依赖）；升级失败回退上一条 digest 再 `up -d` 即可。
- **Compose 没有零停机滚动更新**：`up -d` 重建期间该 service 的容器会短暂中断（端口被释放再绑定）。需要零停机：前面挂反代做蓝绿（两套 project / 两个端口 + 切流量），或迁移到 Swarm / K8s（有 service 级别的滚动更新与 healthcheck 门控）。
- `docker compose down` 不要随口带 `-v`；数据卷与镜像清理分开做，并先备份。

**启动与运维**：

- 开机自启：systemd unit 以 `docker compose -f /srv/app/compose.yaml up -d` 作为服务，`ExecStartPre` 检查 docker 就绪，`ExecStop=docker compose down`；或 `systemd-docker` 类封装。不要同时依赖 compose 的 restart 与 systemd Restart。
- 多环境：用 `compose.prod.yaml` 叠加 `-f compose.yaml -f compose.prod.yaml`，密钥与域名放环境文件（不入库）；project name 按环境区分（`-p shop-prod`），避免同一台机器上 staging/prod 抢网络与卷。
- 日志与观测：`docker compose logs -f --tail=200 <svc>` 只适合排障；长期看 `docker compose ps` 健康状态 + 日志驱动转发 + 宿主机 cgroup/daemon 指标，见 [Docker 日志](/docs/CS/Container/Docker/logging.md) 与 [Docker 性能](/docs/CS/Container/Docker/performance.md)。
- `compose watch` / `develop` 只用于开发闭环，生产不启用；构建字段（`build:`）在生产清单里去掉，只保留 `image:` 加 digest。
- 运行前校验：`docker compose config -q` 做语法与插值检查；`docker compose config` 输出合并后的最终配置用于审阅与审计。

## Boundaries

Compose 的能力边界很清晰：**单机、无调度、无自愈（除重启策略）、无跨节点网络**。多机编排交给 Swarm 或 Kubernetes；生产环境里的 compose 多用于本地开发、CI 集成测试与单机部署。`compose.yaml` 与 Swarm `docker stack deploy` 用的是同一语法但支持字段不同（`deploy` 在 Swarm 生效），别把单机行为当 Swarm 行为。

## Reading Order

- 运行时字段的语义来源：读 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md) 与 [Docker CLI](/docs/CS/Container/Docker/cli.md)。
- 多机编排：读 [Swarm](/docs/CS/Container/Docker/swarm.md) 与 [Kubernetes](/docs/CS/Container/k8s/K8s.md)。
- 网络与存储细节：读 [Docker 网络](/docs/CS/Container/Docker/net.md) 与 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker CLI](/docs/CS/Container/Docker/cli.md)
- [Docker 网络](/docs/CS/Container/Docker/net.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [Swarm](/docs/CS/Container/Docker/swarm.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)

## References

1. [Compose file reference — Docker Docs](https://docs.docker.com/reference/compose-file/)
2. [Compose Specification — GitHub](https://github.com/compose-spec/compose-spec)
3. [docker compose — Docker Docs](https://docs.docker.com/reference/cli/docker/compose/)
4. [Compose watch — Docker Docs](https://docs.docker.com/compose/how-tos/file-watch/)
5. [Compose profiles — Docker Docs](https://docs.docker.com/compose/how-tos/profiles/)