## Introduction

容器的生命周期远比"起进程、杀进程"复杂，坑集中在四件事上：**PID 1 的特殊语义、信号转发、退出码、重启策略**。"容器莫名重启""退出码 137""docker stop 要等满 10 秒才死""僵尸进程"这几类故障都能从这里找到根因。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；源码片段取自 moby 模块快照 `v2.0.0-beta.31` 的 `daemon/oci_linux.go`。容器内 init 二进制为 `docker-init`（来自 tini）。

## Process Model and PID 1

容器的主进程是被 `exec` 成 **PID 1** 的。在 Linux 里 PID 1 有两项特殊待遇：**不自动回收孤儿进程**（除非显式 wait）、**没有注册处理器的信号默认被忽略**。应用通常不会实现这两件事，于是：

- 子进程退出后没人 wait → 僵尸进程堆积（`ps` 里一堆 `Z`）；
- `docker stop` 发 `SIGTERM`，应用没注册处理器 → 信号被忽略，等 10 秒后被 `SIGKILL`，退出码 137。

解法二选一：应用自己当合格的 PID 1（处理 SIGTERM、回收子进程），或运行时加 `--init` 让一个 init 进程当 PID 1、替应用转发信号与收孤儿。

`--init` 的实现是在私有 PID namespace 下把入口命令改写为 `docker-init -- <原命令>` 并以只读 bind 挂进 init 二进制：

![容器生命周期：init、信号与退出码](img/lifecycle-signals.svg)

<p style="text-align: center;">图 1. 从左到右：PID 1 的特殊语义 → `--init` 注入 docker-init → 停止流程与信号 → 退出码与重启策略。</p>

```go
// moby daemon/oci_linux.go
		// only add the custom init if it is specified and the container is running in its
		// own private pid namespace.  It does not make sense to add if it is running in the
		// host namespace or another container's pid namespace where we already have an init
		if c.HostConfig.PidMode.IsPrivate() {
			if (c.HostConfig.Init != nil && *c.HostConfig.Init) ||
				(c.HostConfig.Init == nil && daemonCfg.Init) {
				s.Process.Args = append([]string{inContainerInitPath, "--", c.Path}, c.Args...)
				path, err := daemonCfg.LookupInitPath() // this will fall back to DefaultInitBinary and return an absolute path
				if err != nil {
					return err
				}
				s.Mounts = append(s.Mounts, specs.Mount{
					Destination: inContainerInitPath,
					Type:        "bind",
					Source:      path,
					Options:     []string{"bind", "ro"},
				})
			}
		}
```

注意条件：只有私有 PID namespace 才加 init；`--pid=host` 或 `--pid=container:x` 时不加——那里已经有别的 init（宿主或目标容器）。

## Signals and Graceful Shutdown

- **exec 形式 vs shell 形式**：`ENTRYPOINT ["/app"]` 让 `/app` 直接是 PID 1；`ENTRYPOINT /app`（shell 形式）会被包成 `/bin/sh -c "/app"`，PID 1 是 sh，信号要先经 sh 转发，很多情况下根本转不到。
- **`docker stop`**：先发 `SIGTERM`，`-t`（默认 10 秒）后发 `SIGKILL`。退出码 137 = 128 + 9，说明是被 SIGKILL 杀的；此时查应用是否处理 SIGTERM、是否 `--init`。
- **`docker kill`**：默认直接 `SIGKILL`，不优雅。`docker kill -s TERM` 等价于手动发信号。
- **`docker restart`**：是 stop + start，不保留进程状态。

## Exit Codes

| 退出码 | 含义 | 常见原因 |
| :-- | :-- | :-- |
| 0 | 正常退出 | 前台进程结束（无重启策略时容器停） |
| 1 | 应用错误 | 配置/启动失败 |
| 125 | docker 自身错误 | `docker run` 参数错、daemon 问题 |
| 126 | 命令不可执行 | 权限不够或不是可执行文件 |
| 127 | 命令找不到 | entrypoint/cmd 写错，镜像里没有 |
| 137 | SIGKILL（128+9） | stop 超时、OOMKilled、手动 kill |
| 143 | SIGTERM（128+15） | 应用收到 SIGTERM 正常退出 |

`docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}' <c>` 一次看全。

## Restart Policies

| 策略 | 行为 |
| :-- | :-- |
| `no`（默认） | 不重启 |
| `on-failure[:N]` | 非 0 退出才重启，可限次数 |
| `always` | 退出就重启（`docker stop` 除外） |
| `unless-stopped` | 类似 always，但手动 stop 后 daemon 重启也不拉起 |

- 重启是 **dockerd** 的行为，不是容器的；容器已经删除就没有重启可言。
- 崩溃循环的应用加 `always` 会无限重启，配合 `--restart on-failure:5` 与日志排查更稳。
- **不要同时用 systemd 与 docker 的 restart 策略**：Quadlet/systemd 管的容器应由 systemd 负责重启，避免两套机制打架。

## Healthchecks

`HEALTHCHECK` 在镜像里定义，dockerd 每隔 N 秒在容器内执行探针，结果写在 `State.Health` 里，并让 `docker ps` 显示 `healthy`/`unhealthy`。注意：

- Docker 的 healthcheck **只改状态**，不会自动重启也不摘流量；要联动重启得配 Swarm 或外部管理。
- K8s 的 [Probe](/docs/CS/Container/k8s/Probe.md) 是另一套：readiness 失败摘流量、liveness 失败重启容器，语义与 Docker healthcheck 不同，别互相照搬。
- 探针本身也是进程，频繁在容器内 `curl` 会消耗资源并可能产生僵尸进程。

## Inside Healthchecks

healthcheck 是一个有状态的循环：`Starting` → 成功转 `Healthy`；连续失败 `retries` 次转 `Unhealthy`。失败计数在 `start-period`（start interval 阶段）内不累加，日志只留最近 5 条：

```go
// moby daemon/health.go
func handleProbeResult(d *Daemon, c *container.Container, result *containertypes.HealthcheckResult, done chan struct{}) {
	c.Lock()
	defer c.Unlock()

	// probe may have been cancelled while waiting on lock. Ignore result then
	select {
	case <-done:
		return
	default:
	}

	retries := c.Config.Healthcheck.Retries
	if retries <= 0 {
		retries = defaultProbeRetries
	}

	h := c.State.Health
	oldStatus := h.Status()

	if len(h.Health.Log) >= maxLogEntries {
		h.Health.Log = append(h.Health.Log[len(h.Health.Log)+1-maxLogEntries:], result)
	} else {
		h.Health.Log = append(h.Health.Log, result)
	}

	if result.ExitCode == exitStatusHealthy {
		h.Health.FailingStreak = 0
		h.SetStatus(containertypes.Healthy)
	} else { // Failure (including invalid exit code)
		shouldIncrementStreak := true

		// If the container is starting (i.e. we never had a successful health check)
		// then we check if we are within the start period of the container in which
		// case we do not increment the failure streak.
		if h.Status() == containertypes.Starting {
			startPeriod := timeoutWithDefault(c.Config.Healthcheck.StartPeriod, defaultStartPeriod)
			timeSinceStart := result.Start.Sub(c.State.StartedAt)

			// If still within the start period, then don't increment failing streak.
			if timeSinceStart < startPeriod {
				shouldIncrementStreak = false
			}
		}

		if shouldIncrementStreak {
			h.Health.FailingStreak++

			if h.Health.FailingStreak >= retries {
				h.SetStatus(containertypes.Unhealthy)
			}
		}
		// Else we're starting or healthy. Stay in that state.
	}

	// Replicate Health status changes to the API, skipping persistent storage
	// to avoid unnecessary disk writes. The health state is only best-effort
	// persisted across of the daemon. It will get written to disk on the next
	// checkpoint, such as when the container state changes.
	if err := c.CommitInMemory(d.containersReplica); err != nil {
		// queries will be inconsistent until the next probe runs or other state mutations
		// checkpoint the container
		log.G(context.TODO()).Errorf("Error replicating health state for container %s: %v", c.ID, err)
	}

	current := h.Status()
	if oldStatus != current {
		d.LogContainerEvent(c, events.Action(string(events.ActionHealthStatus)+": "+string(current)))
	}
}
```

默认值来自同文件的常量：`interval=30s`、`timeout=30s`、`retries=3`、`start-period=0`、`start-interval=5s`；探针由 dockerd 在容器内 `exec` 执行（`CMD-SHELL` 会套 `/bin/sh -c`），输出截断到 4096 字节。`docker inspect --format '{{json .State.Health}}'` 能看到 `FailingStreak` 与每次探针的输出。

## Production Practices

**停止与超时**：

- 镜像里写 `STOPSIGNAL SIGTERM`（默认就是 TERM）；`docker run --stop-timeout 30` 或 Compose `stop_grace_period: 30s` 给应用足够退出时间。Java 服务（Spring Boot）通常需要 20–30 秒做优雅下线，默认 10 秒不够就会变成 137。
- 应用要真的处理 `SIGTERM`：停止接收新请求 → 等在途请求完成 → 关闭连接池 → 退出 0。K8s 的 preStop/terminationGracePeriod 与此同源，见 [K8s Pod](/docs/CS/Container/k8s/Pod.md)。
- 停止顺序是 `docker stop` 先 SIGTERM；若进程为 PID 1 且未注册处理器，信号会被内核忽略直到 SIGKILL。

**PID 1 与 init**：

- `--init`（或 Compose `init: true`）在私有 PID namespace 下注入 docker-init，是"应用不是合格 PID 1"时的标准补丁；镜像本身也可以 `ENTRYPOINT ["/sbin/tini", "--", "/app"]` 内置。
- `CMD`/`ENTRYPOINT` 用 exec 形式（JSON 数组），避免 `/bin/sh -c` 吞信号；需要环境变量展开时用 `ENTRYPOINT ["sh","-c","exec /app \"$@\"","--"]`，必须 `exec`。
- 检查僵尸：`docker top <c>` 看是否有 `defunct`；有则加 `--init` 或让应用 wait 子进程。

**重启策略**：

| 部署形态 | 建议 | 说明 |
| :-- | :-- | :-- |
| 单机直接 `docker run` | `--restart unless-stopped` | 宿主重启会拉起；手动 `docker stop` 后不再拉起 |
| systemd 单元 / Quadlet | `--restart no` | 交给 systemd 的 `Restart=`，避免两套重启逻辑互相干扰 |
| Compose 单机 | `restart: unless-stopped` + healthcheck | `depends_on` 配合 `condition: service_healthy` |
| Swarm / K8s | 不设（交给编排） | 编排控制器负责重启与重调度；`restart: always` 会掩盖崩溃循环 |

- 崩溃循环（CrashLoop）要配 `--restart on-failure:5` 或编排的退避策略，避免无限拉起把日志和磁盘打满。
- `docker update --restart` 可改已有容器的策略，不必重建。

**健康检查**：

- 探针命令用镜像里已存在的工具，别依赖 `curl` 导致镜像变大；`CMD` 形式直接执行，不用 shell；超时设小、重试 3–5 次、`start-period` 覆盖最慢冷启动。
- 健康检查只更新状态，不自动重启；单机下要用健康状态做决策需外挂脚本/编排（Compose `depends_on`、Swarm 的服务级健康检查、K8s 的 readiness/liveness）。
- 高频探针会额外起进程、消耗 CPU，interval 不低于 10s，且探针本身要轻量（TCP 连接或本地 HTTP `/healthz`）。

**变更与升级容器**：更新镜像用"新建容器替换"而不是 `docker restart`（restart 用的是旧镜像）；生产替换顺序为：新容器起并健康 → 摘掉旧容器流量/端口 → 优雅停旧容器 → 删除旧容器；需要保留数据用命名卷。

## Reading Order

- 信号与进程的内核视角：读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md) 与 [Docker CLI](/docs/CS/Container/Docker/cli.md)。
- 编排侧的生命周期：读 [K8s Pod](/docs/CS/Container/k8s/Pod.md) 与 [Probe](/docs/CS/Container/k8s/Probe.md)。
- 退出码 137 的另一种原因（OOM）：读 [Docker 性能](/docs/CS/Container/Docker/performance.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [Docker CLI](/docs/CS/Container/Docker/cli.md)
- [Docker 性能](/docs/CS/Container/Docker/performance.md)
- [K8s Pod](/docs/CS/Container/k8s/Pod.md)
- [Docker Compose](/docs/CS/Container/Docker/compose.md)

## References

1. [Docker run reference: restart policies — Docker Docs](https://docs.docker.com/reference/cli/docker/container/run/#restart-policies---restart)
2. [docker stop — Docker Docs](https://docs.docker.com/reference/cli/docker/container/stop/)
3. [tini — GitHub](https://github.com/krallin/tini)
4. [Dockerfile HEALTHCHECK — Docker Docs](https://docs.docker.com/reference/dockerfile/#healthcheck)
5. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)