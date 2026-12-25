## Introduction

Docker CLI 是 dockerd 的客户端：每条命令都是在拼一个 REST 请求（或 containerd 侧调用），输出只是 API 对象的格式化结果。排障时真正有用的不是背命令，而是**知道每个字段从哪个对象来**：状态与退出码在 `State`，启动参数在 `Config`/`HostConfig`，日志走 stdout 管道，进程树在宿主。本页是速查，机制在各自分册；这些命令背后的路由、版本协商、连接劫持与 events/stats 流，见 [Docker Engine API](/docs/CS/Container/Docker/api.md)。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）与随附 CLI；`docker compose`、`docker buildx` 为插件子命令。输出字段名以 Engine 29 API 为准。

## Troubleshooting Backbone

![CLI 排障主线：从对象状态到宿主进程](img/cli-troubleshoot.svg)

<p style="text-align: center;">图 1. 从左到右：看状态与事件 → 看日志与配置 → 进容器或取文件 → 回到宿主机定位进程（容器 ID ↔ PID 换算）。</p>

## Lifecycle Commands

| 命令 | 要点 |
| :-- | :-- |
| `docker run [--rm] [-d] [-it] [--name x]` | `-d` 后台、`-it` 交互 + TTY；`--rm` 退出即删（不可与 `--restart` 同用） |
| `docker create` / `docker start` | 创建与启动分离 |
| `docker stop [-t 10]` | 先 SIGTERM，超时 SIGKILL；见 [Docker 生命周期](/docs/CS/Container/Docker/lifecycle.md) |
| `docker restart` | stop + start，不保留进程状态 |
| `docker pause` / `unpause` | 冻结进程（SIGSTOP 级），不是停服务 |
| `docker rm [-f] [-v]` | `-v` 连带删匿名卷；命名卷不删 |
| `docker exec [-e K=V] [-u U] [-w DIR]` | 在运行中的容器里新起一个进程；**依赖容器内有 shell** |
| `docker cp` | 容器与宿主之间拷文件（运行中/已停止都可） |

## Inspect and Filters

```bash
docker ps -a --filter status=exited --filter label=app=web
docker inspect <c> --format '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}'
docker inspect <c> --format '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}'
docker inspect <c> --format '{{json .HostConfig.RestartPolicy}}'
docker inspect <img> --format '{{index .RepoDigests 0}}'
docker events --filter type=container --since 30m
docker stats --no-stream
docker diff <c>
```

- **过滤在服务端做**：`--filter label=`、`name=`、`status=` 是 API 参数，比管道 `grep` 准确。
- **Go template**：`{{json .Field}}` 便于二次处理；字段名就是 API 字段名，`docker inspect` 完整输出就是字段清单。
- **退出码 137 先看 `OOMKilled`**：true 是内存超限；false 多半是 stop 超时或 kill。

## Entering a Container

```bash
docker exec -it <c> sh
docker exec -it -u 0 <c> sh           # 某些镜像默认非 root
docker exec <c> cat /etc/resolv.conf
docker top <c>                        # 宿主视角的进程树
docker inspect -f '{{.State.Pid}}' <c>  # 拿宿主 PID，再 nsenter
```

**镜像里没有 shell** 时 `exec` 进不去是常态；这时用 `docker inspect` 拿 PID 后在宿主 `nsenter -t <pid> -m -p -n -u <cmd>`，或 `docker cp` 静态二进制进容器（不推荐写入容器，重启即丢）。换算细节见 [容器定位](/docs/CS/Container/locate.md)。

## Image-side Commands

```bash
docker pull repo@sha256:...           # 固定 digest
docker tag A B                        # 只加标签，不复制数据
docker image ls --digests
docker history <img>                  # 构建步骤；与层不完全一一对应
docker save <img> | gzip > img.tgz
docker load < img.tgz
docker image prune -a                 # 删所有未被容器引用的镜像
docker buildx imagetools inspect <img> --format '{{json .Manifest}}'
```

镜像对象模型与 digest/ tag 的区别见 [Docker 镜像](/docs/CS/Container/Docker/image.md)。

## One-Stop Triage

```bash
# 1. 状态、退出码、OOM
docker inspect <c> -f '{{json .State}}' | jq
# 2. 最近日志
docker logs --tail 200 --timestamps <c>
# 3. 配置与启动参数
docker inspect <c> -f '{{json .Config}} {{json .HostConfig}}' | jq
# 4. 容器内改了哪些文件
docker diff <c>
# 5. 资源
docker stats --no-stream <c>
# 6. 宿主进程
docker top <c>
# 7. 事件时间线
docker events --since 1h --until 0s --filter container=<c>
```

## System-level Commands

```bash
docker info                             # daemon 配置、存储驱动、cgroup 版本、日志驱动
docker system df -v                     # 镜像/容器/卷/构建缓存占用
docker system prune -a --volumes        # 清所有未用对象（危险）
docker context ls                       # 多个 daemon（本地/远程/rootless）
docker context use remote
docker builder prune
```

`docker context` 切换的是 **daemon 端点**，不改变 CLI 版本；rootless 与远程 daemon 都靠它。

## Handy Aliases

```bash
alias dk='docker'
alias dps='docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"'
alias dlogs='docker logs --tail 100 -f'
alias din='docker inspect --format'
alias dsh='docker exec -it'
alias dstopall='docker stop $(docker ps -q)'
```

在 Windows PowerShell 里用 `Set-Alias` 或在 `$PROFILE` 里写函数，不要照搬 bash `alias`。

## Production Practices

**连接与上下文**：

- 多环境用 `docker context create prod --docker host=ssh://ops@prod-host`（走 SSH 隧道，不开明文 2375）；`docker context use prod` 或每条命令 `--context prod` / `-H ssh://...`，`docker context ls` 确认当前指向。
- CI 里显式 `export DOCKER_HOST=unix:///var/run/docker.sock` 或 `DOCKER_CONTEXT`，不依赖交互式默认值；用完 `docker context use default`，避免误操作生产。
- 文件描述符/凭据：`~/.docker/config.json` 里凭据交给 credential helper（`credsStore`），不要明文存 `auths`；共享 runner 用只读拉取 token 或 robot 账号。

**脚本化**：

```bash
# 机器可读输出，不要解析表格
docker inspect <c> -f '{{json .State}}' | jq -e '.Running == true'
docker ps -aq --filter status=exited --filter label=app=web
docker image ls --format '{{.Repository}}:{{.Tag}} {{.Digest}}'

# 等待容器就绪（有限的轮询，生产用它替代 sleep）
until [ "$(docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{end}}' <c>)" = healthy ]; do sleep 2; done
```

- 脚本里不用 `-it`（无 TTY 会失败或挂起）；需要交互才加 `-it`。
- 判断失败看退出码：`docker run` 返回容器退出码，容器不存在/参数错返回 125/126/127；脚本要区分。
- `docker ps -q | xargs docker stop` 这类批量命令先 `docker ps --filter` 限定范围，并打印清单再执行；生产禁用未过滤的 `docker rm -f $(docker ps -aq)` 类别名。
- `docker image prune` / `volume prune` 定时任务带 `-f` 和过滤条件（`until=168h`），不要裸 `prune --volumes`。

**生产排障纪律**：

- `docker exec` 进生产容器只做只读诊断（`cat`、`ss`、`ps`、`env`），不装包、不改配置、不留文件；改配置走镜像重建与发布流程。
- 不带 `--privileged` / `--pid=host` 的 `nsenter` 只在应急、有记录、有授权时用；排查内存/CPU 用宿主 cgroup 文件（见 [Docker 性能](/docs/CS/Container/Docker/performance.md)）。
- 事件与审计：`docker events --since 1h --filter type=container` 与 `type=image` 看变更时间线；把 `docker events` 流接入集中日志做审计，覆盖 exec、start、kill、die、destroy。
- 清理前先确认引用关系：`docker ps -a`（含已停止）、`docker inspect` 的 `Mounts`、`docker volume ls`；`docker system prune -a --volumes` 永远不当默认操作。
- 镜像/容器/卷/构建缓存命名约定（`--name`、label `app=`）让脚本能按标签批量治理；无标签的孤儿对象是磁盘泄漏的源头。
- daemon 卡住时：`systemctl status docker`、`journalctl -u docker -n 200`、`docker info` 是否超时、`docker events` 是否断流；必要时 `docker system df` 看是否被磁盘卡死（满盘会导致 daemon 异常）。

## Pitfalls

- **`docker run` 不带 `--rm`**：退出后容器残留，占磁盘；
- **`-it` 用于非交互场景**：脚本里加 `-t` 会因为没有 TTY 报错或挂起；
- **`docker logs` 为空**：日志驱动不支持读（远端驱动），或应用根本没写 stdout；
- **`docker ps` 不显示已退出容器**：加 `-a`；
- **`docker exec` 改的文件不持久**：写进可写层，容器重建就没了；配置改挂载或镜像。

## Reading Order

- 容器定位与宿主换算：读 [容器定位](/docs/CS/Container/locate.md)。
- 镜像与存储：读 [Docker 镜像](/docs/CS/Container/Docker/image.md)、[Docker 存储](/docs/CS/Container/Docker/storage.md)。
- 日志：读 [Docker 日志](/docs/CS/Container/Docker/logging.md)；生命周期：读 [Docker 生命周期](/docs/CS/Container/Docker/lifecycle.md)。
- 命令背后的 HTTP 契约与流式响应：读 [Docker Engine API](/docs/CS/Container/Docker/api.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [容器定位](/docs/CS/Container/locate.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Docker 日志](/docs/CS/Container/Docker/logging.md)
- [Docker 生命周期](/docs/CS/Container/Docker/lifecycle.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)

## References

1. [Docker CLI reference — Docker Docs](https://docs.docker.com/reference/cli/docker/)
2. [docker inspect — Docker Docs](https://docs.docker.com/reference/cli/docker/inspect/)
3. [Docker Engine API — Docker Docs](https://docs.docker.com/reference/api/engine/)
4. [Formatting command output — Docker Docs](https://docs.docker.com/reference/cli/docker/container/ls/#format)
5. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)