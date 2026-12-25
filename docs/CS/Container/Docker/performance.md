## Introduction

`docker run --memory=512m --cpus=1` 到内核之间的路只有三步：**HostConfig.Resources → OCI spec 的 Linux Resources → cgroup v2 的接口文件**。dockerd 的 `WithResources` 负责第二步（把参数翻成 `specs.LinuxCPU` / `LinuxMemory` / `LinuxPids` / `LinuxBlockIO`），runc 负责第三步（写 cgroup 文件）。排障时看到的 `throttled`、`oom_kill`、`memory.max` 都能对应回这三个环节。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2），资源限额语义以 **cgroup v2** 为准；源码片段取自 moby 模块快照 `v2.0.0-beta.31` 的 `daemon/oci_linux.go` 与 `daemon/daemon_unix.go`。

## From docker run to cgroup v2

![资源限额：从 docker run 参数到 cgroup v2 文件](img/performance-cgroup.svg)

<p style="text-align: center;">图 1. 从左到右：docker 参数字段 → dockerd 翻译成 OCI Linux Resources → runc 写 cgroup v2 接口文件 → 内核执行并在 stats 中体现。</p>

| docker 参数 | OCI 字段 | cgroup v2 接口 | 备注 |
| :-- | :-- | :-- | :-- |
| `--cpus=1.5` | `cpu.quota` / `cpu.period` | `cpu.max` | 配额/周期（默认 100ms） |
| `--cpu-shares=512` | `cpu.shares` | `cpu.weight`（换算） | **相对权重**，只在争抢时生效，不是上限 |
| `--cpuset-cpus=0-1` | `cpuset.cpus` | `cpuset.cpus` | 绑核，硬约束 |
| `--memory=512m` | `memory.limit` | `memory.max` | 超限触发 cgroup OOM |
| `--memory-reservation` | `memory.reservation` | `memory.low` | 软性保护，争抢时才起作用 |
| `--memory-swap` | `memory.swap` | `swap.max` | 内存+swap 总量；与 `--memory` 联动 |
| `--pids-limit=256` | `pids.limit` | `pids.max` | 防 fork 炸弹 |
| `--blkio-weight` / `--device-read-bps` | `blockIO` | `io.weight` / `io.max` | 需内核支持 io 控制器 |
| `--ulimit nofile=1024` | `process.rlimits` | 进程 rlimit | 不是 cgroup |
| `--oom-score-adj` | `process.oomScoreAdj` | `/proc/<pid>/oom_score_adj` | 影响宿主 OOM 选择谁 |

## How dockerd Translates

`WithResources` 是入口：它把块设备限速、内存、CPU 分别交给 `getBlkioWeightDevices` / `getBlkioThrottleDevices`、`getMemoryResources`、`getCPUResources`，组装进 `s.Linux.Resources`。其中 `pids` 的语义最"绕"：docker API 允许 0 和负数表示取消限制，而 runc 要 -1 才取消，所以翻译时做了转换：

```go
// moby daemon/daemon_unix.go
func getPidsLimit(config containertypes.Resources) *specs.LinuxPids {
	if config.PidsLimit == nil {
		return nil
	}
	if *config.PidsLimit <= 0 {
		// docker API allows 0 and negative values to unset this to be consistent
		// with default values. When updating values, runc requires -1 to unset
		// the previous limit.
		val := int64(-1)
		return &specs.LinuxPids{Limit: &val}
	}
	return &specs.LinuxPids{Limit: config.PidsLimit}
}
```

`getCPUResources` 与 `getMemoryResources` 的翻译逻辑同样直接，前者解释了 `--cpus` 如何变成 CFS 带宽控制的 `quota/period`：

```go
// moby daemon/daemon_unix.go
func getCPUResources(config containertypes.Resources) (*specs.LinuxCPU, error) {
	cpu := specs.LinuxCPU{}

	if config.CPUShares != 0 {
		if config.CPUShares < 0 {
			return nil, fmt.Errorf("invalid CPU shares (%d): value must be a positive integer", config.CPUShares)
		}
		shares := uint64(config.CPUShares)
		cpu.Shares = &shares
	}

	if config.CpusetCpus != "" {
		cpu.Cpus = config.CpusetCpus
	}

	if config.CpusetMems != "" {
		cpu.Mems = config.CpusetMems
	}

	if config.NanoCPUs > 0 {
		// https://www.kernel.org/doc/Documentation/scheduler/sched-bwc.txt
		period := uint64(100 * time.Millisecond / time.Microsecond)
		quota := config.NanoCPUs * int64(period) / 1e9
		cpu.Period = &period
		cpu.Quota = &quota
	}

	if config.CPUPeriod != 0 {
		period := uint64(config.CPUPeriod)
		cpu.Period = &period
	}

	if config.CPUQuota != 0 {
		q := config.CPUQuota
		cpu.Quota = &q
	}

	if config.CPURealtimePeriod != 0 {
		period := uint64(config.CPURealtimePeriod)
		cpu.RealtimePeriod = &period
	}

	if config.CPURealtimeRuntime != 0 {
		c := config.CPURealtimeRuntime
		cpu.RealtimeRuntime = &c
	}

	if cpu != (specs.LinuxCPU{}) {
		return &cpu, nil
	}
	return nil, nil
}
```

```go
// moby daemon/daemon_unix.go
func getMemoryResources(config containertypes.Resources) *specs.LinuxMemory {
	memory := specs.LinuxMemory{}

	if config.Memory > 0 {
		memory.Limit = &config.Memory
	}

	if config.MemoryReservation > 0 {
		memory.Reservation = &config.MemoryReservation
	}

	if config.MemorySwap > 0 {
		memory.Swap = &config.MemorySwap
	}

	if config.MemorySwappiness != nil {
		swappiness := uint64(*config.MemorySwappiness)
		memory.Swappiness = &swappiness
	}

	if config.OomKillDisable != nil {
		memory.DisableOOMKiller = config.OomKillDisable
	}

	if memory != (specs.LinuxMemory{}) {
		return &memory
	}
	return nil
}
```

注意 `NanoCPUs`（1e9 = 1 核）的处理：周期固定为 100ms（100000µs），配额 = `NanoCPUs × 100000 / 1e9`。`--cpus=0.5` 得到 quota=50000、period=100000，内核每个周期允许该 cgroup 跑 50ms。没有 `*_Quota` 时 `cpu.max` 写 `max`，即不限。

## CPU Semantics

- **可压缩资源**：超 `--cpus` 不会被杀，而是被 CFS 带宽控制**限流**（`nr_throttled` / `throttled_time` 增长），表现为延迟尖刺与吞吐抖动。看到 P99 毛刺先查 `cpu.stat` 的 throttling。
- **`--cpu-shares` 不是上限**：空闲时容器仍可用满，只在争抢时按权重分配；要上限用 `--cpus`。
- **绑核**：`--cpuset-cpus` 消除调度迁移与 NUMA 漂移，是低延迟场景的确定性手段；注意别让 cpuset 与宿主其他负载冲突。
- **容器内看到的核数**：`nproc` 读的是宿主 CPU 数（除非配合 cgroup 感知的运行时/工具），Java/Go 的并行度默认值可能按宿主核数算——需 `--cpus` 配合 `-XX:ActiveProcessorCount` 或 `GOMAXPROCS`。

## Memory Semantics

- **不可压缩**：超过 `memory.max` 触发 cgroup OOM，内核在该 cgroup 内挑进程杀，`docker inspect` 的 `State.OOMKilled=true`、退出码 137。
- **`--memory` 与 `--memory-swap`**：`--memory-swap` 是 mem+swap 总量。只设 `--memory=512m` 时，容器还能用等量的 swap（除非宿主 swap 为空或 `--memory-swap` 设为与 memory 相等即禁用 swap）。
- **两套 OOM**：cgroup OOM（容器内超限，被杀的是容器进程）与宿主全局 OOM 或内存压力驱逐（宿主整体紧张，可能杀别的容器或 daemon）；后者看 `dmesg` 与节点内存水位。
- **buff/cache 也算**：page cache 计入 cgroup 内存，但超限时可回收；`memory.stat` 里的 `anon`（匿名内存/堆栈）才是不可回收部分。容器内 `free` 看宿主；用 `docker stats` 或 cgroup 文件看自己。

## I/O Limits

- `--blkio-weight` 是相对权重（10–1000），争抢时生效；`--device-read-bps` / `--device-write-bps` / `--device-read-iops` 是绝对上限，**只对直接写块设备生效**（buffered write 不生效，常见误区）。
- cgroup v2 下 io 控制器要开启（`cgroup.subtree_control` 含 `io`），否则限额静默无效；`docker info` 可看 cgroup 版本与控制器。
- I/O 延迟还受存储驱动（overlay copy-up）影响，见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

## Observing

```bash
docker stats --no-stream           # CPU / MEM / NET / BLOCK IO
docker inspect <c> --format '{{.State.Pid}}' | xargs -I{} cat /proc/{}/cgroup   # 找 cgroup 路径
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/cpu.stat
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/memory.max
```

- `docker stats` 的 CPU% 是相对单核的百分比（400% = 4 核）；内存只显示 `usage` 与 `limit`，细化看 `memory.stat`。
- `docker top <c>`、`/proc/<pid>/status`、`nsenter` 用于把容器内进程定位到宿主，见 [容器定位](/docs/CS/Container/locate.md)。
- 宿主机没有 systemd cgroup driver 时路径可能是 `/sys/fs/cgroup/docker/<id>`；先 `docker info | grep "Cgroup Driver"`。

## Tuning Checklist

1. 先量基线：`docker stats` + 应用指标，确认瓶颈在 CPU / 内存 / IO / 网络哪一侧。
2. CPU：限流就调 `--cpus` 或减少并发；延迟敏感加 cpuset；Java/Go 显式设并行度。
3. 内存：按 P99 工作集设 `--memory`，留 20% 余量；用 `--memory-reservation` 做软保护；别把 swap 当内存。
4. IO：数据库与日志走 volume；写放大明显的调限额或换存储驱动。
5. 节点：观察 `/sys/fs/cgroup` 与 `dmesg`，区分容器内 OOM 与宿主压力。

## Production Practices

**节点基线**：

- 内核 5.8+ 的 cgroup v2；`/etc/docker/daemon.json` 里 `"exec-opts": ["native.cgroupdriver=systemd"]`，让 cgroup 路径落在 `/sys/fs/cgroup/system.slice/docker-<id>.scope`，与 systemd 的资源记账统一。
- 关闭 swap 或显式记账：`--memory` 只限内存，不限 swap；生产通常用 `--memory-swap` 与 `--memory` 相等来禁止容器使用 swap，或整个节点 `swapoff`。
- 给系统与 daemon 预留核：`--cpuset-cpus` 把业务容器限制在业务核上，留出核给 systemd、dockerd、日志采集与内核软中断；否则突发负载时 daemon 自己卡死，容器无法被 `docker stop`。
- 统一的 daemon 默认值：

```json
{
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 65536, "Soft": 65536 },
    "nproc":  { "Name": "nproc",  "Hard": 32768, "Soft": 32768 }
  },
  "default-shm-size": "256m"
}
```

`/dev/shm` 默认 64MB，Java、Chrome/Playwright、PostgreSQL 并行查询这类用共享内存的负载很容易把它打爆（表现为 `bus error` 或 `No space left on device`），按需调大或挂 tmpfs。

**限额定值方法**：

1. **先测后设**：压测拿到 P99 的 CPU 使用与工作集内存，再设 `--cpus` 与 `--memory`。内存按 P99 工作集 + 20% 余量，CPU 按 P99 核数 × 1.3 上限（防止单实例失控拖垮节点）。
2. **`--cpus` 别贴着均值设**：限流发生在每个 100ms 周期内，突发型负载即使平均 CPU 不高也会频繁 throttle；对这种负载把 `--cpus` 给到 P99 之上，或改用 `--cpu-shares` 做软权重。
3. **运行时感知限额**：JVM 用 `-XX:MaxRAMPercentage=75`（容器感知开启时），Go 1.25+ 设置 `GOMAXPROCS` 或 `automaxprocs`；否则 JVM/Go 按宿主核数开线程池，CPU 被限流后延迟反而更高。
4. **必须设 `--pids-limit`**：默认不限或上限很大，fork 炸弹会拖垮整台宿主；Web 服务通常 256–512 足够，数据库/Java 按线程数放宽。
5. **内存 OOM 优先于宿主 OOM**：让容器先撞自己的 `memory.max`（得到可归因的 137 + OOMKilled），而不是让宿主全局 OOM 随机挑进程；daemon 自身可设置 `--oom-score-adj=-500` 降低被杀概率（systemd 下 `OOMScoreAdjust`）。
6. **IO 限额只对直接 IO**：数据库等依赖 buffered write 的负载，`--device-write-bps` 不生效；要靠 volume 所在盘的独立设备、LVM 限速或云盘 IOPS 档位来控制。

**监控与告警指标**（cgroup v2 文件，按容器 scope 采集）：

| 指标 | 来源 | 告警建议 |
| :-- | :-- | :-- |
| CPU 限流比例 | `cpu.stat` 的 `nr_throttled / nr_periods` | 持续 > 10% 说明 `--cpus` 偏紧或突发受限 |
| 限流总时长 | `cpu.stat` 的 `throttled_usec` | 与 P99 延迟一起看 |
| OOM 次数 | `memory.events` 的 `oom_kill` | > 0 即告警，查 `anon` 是否超限 |
| 内存压力 | `memory.pressure`（PSI） | `some`/`full` 的 10s 均值升高说明开始回收抖动 |
| IO 延迟 | `io.stat` / `io.pressure` | 与存储侧指标联动 |
| 进程数 | `pids.current` 对照 `pids.max` | 接近上限说明有泄漏或 fork 放大 |

## Pitfalls

- **`docker stats` 内存含 cache**：看起来接近 limit 不一定是泄漏，看 `memory.stat` 的 `anon`。
- **`--cpus` 与 `--cpu-period/quota` 混用**：同时给会互相覆盖，用 `--cpus` 更清晰。
- **rootless 下 cgroup 无 delegate**：限额静默失效或只部分生效，`docker info` 与 `cat /sys/fs/cgroup/cgroup.controllers` 核查，见 [rootless](/docs/CS/Container/Docker/rootless.md)。
- **ulimit 在 Dockerfile 里设**：要用 `ulimit` 命令或在 run 时 `--ulimit`，daemon 默认值可在 `daemon.json` 的 `default-ulimits` 配。
- **cgroup v1 的资料**：本仓库的限额结论以 v2 为准；v1 的路径与文件名不同（如 `memory.limit_in_bytes`、`cpu.cfs_quota_us`），不要把两套混写。

## Reading Order

- 内核语义：读 [Cgroup](/docs/CS/OS/Linux/cgroup.md)。
- 运行时落点：读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)。
- 排查与观测：读 [容器定位](/docs/CS/Container/locate.md) 与 [Docker CLI](/docs/CS/Container/Docker/cli.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [Docker CLI](/docs/CS/Container/Docker/cli.md)
- [容器定位](/docs/CS/Container/locate.md)
- [Cgroup](/docs/CS/OS/Linux/cgroup.md)

## References

1. [Resource constraints — Docker Docs](https://docs.docker.com/engine/containers/resource_constraints/)
2. [Control Cgroup v2 — Linux Kernel Documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
3. [Runtime options with Memory, CPUs, and GPUs — Docker Docs](https://docs.docker.com/engine/containers/resource_constraints/)
4. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
5. [cadvisor — GitHub](https://github.com/google/cadvisor)