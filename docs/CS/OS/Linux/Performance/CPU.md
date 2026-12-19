## Introduction

CPU 维度的排查有个天然的歧义：**"CPU 100%" 到底是不是问题？** 答案常常是否定的。

- **CPU 100% 但吞吐达标** —— 那不是问题，是资源被充分利用了。此时优化方向是"降本"（省电、省钱、少花钱），而不是"提速"。
- **CPU 100% 且吞吐不达标** —— 才是问题：要么是无效工作（spinlock 争用、反复 GC、缓存未命中），要么是真的算不过来。
- **CPU 30% 但请求超时** —— CPU 根本不是瓶颈，去查内存 / I/O / 网络。这一条最容易被忽略，因为"CPU 没满"给人虚假的安全感。

所以 CPU 排查的第一件事不是看百分比，而是**先确定 CPU 是瓶颈还是受害者**。区分它们靠三个信号：run queue 长度、上下文切换率、以及 PSI 的 CPU 维度。

## The Source of Truth: /proc/stat

所有 CPU 指标最终都来自 `/proc/stat`。内核在这里按 CPU 累加 10 个时间片计数，`show_stat` 是唯一的生产者：

```c
static int show_stat(struct seq_file *p, void *v)
{
	int i, j;
	u64 user, nice, system, idle, iowait, irq, softirq, steal;
	u64 guest, guest_nice;
	u64 sum = 0;
	u64 sum_softirq = 0;
	unsigned int per_softirq_sums[NR_SOFTIRQS] = {0};
	struct timespec64 boottime;

	/* ... 累加所有 possible cpu ... */

	seq_put_decimal_ull(p, "cpu  ", nsec_to_clock_t(user));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(nice));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(system));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(idle));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(iowait));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(irq));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(softirq));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(steal));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(guest));
	seq_put_decimal_ull(p, " ", nsec_to_clock_t(guest_nice));
	seq_putc(p, '\n');

	/* ... 每 cpu 一行 ... */

	seq_put_decimal_ull(p, "intr ", (unsigned long long)sum);
	/* ... 每个 irq 的计数 ... */

	seq_printf(p,
		"\nctxt %llu\n"
		"btime %llu\n"
		"processes %lu\n"
		"procs_running %u\n"
		"procs_blocked %u\n",
		nr_context_switches(),
		(unsigned long long)boottime.tv_sec,
		total_forks,
		nr_running(),
		nr_iowait());

	seq_put_decimal_ull(p, "softirq ", (unsigned long long)sum_softirq);

	for (i = 0; i < NR_SOFTIRQS; i++)
		seq_put_decimal_ull(p, " ", per_softirq_sums[i]);
	seq_putc(p, '\n');

	return 0;
}
```

（`fs/proc/stat.c`）

这十个字段的语义决定了后面所有指标的正确读法：

| 字段 | 含义 | 排查价值 |
| --- | --- | --- |
| `user` | 用户态指令消耗的时间 | 应用自身计算量 |
| `nice` | nice 值 > 0 的进程消耗的时间 | 低优先级任务的占用 |
| `system` | 内核态指令消耗的时间 | 系统调用、内核路径开销 |
| `idle` | 空闲时间 | 计算使用率的分母 |
| `iowait` | 任务处于不可中断睡眠（D 状态）的时间 | **不是 CPU 忙，是 CPU 在等** |
| `irq` | 硬中断处理时间 | 硬件中断风暴 |
| `softirq` | 软中断处理时间 | 内核网络栈、块层回调 |
| `steal` | 被虚拟化宿主窃取的时间 | **云上必看** |
| `guest` / `guest_nice` | 跑虚拟机的 guest 时间 | 宿主机视角要扣掉 |
| `ctxt` | 上下文切换总次数 | 调度开销 |

**`iowait` 是最容易被误读的字段**。它统计的是"CPU 空闲但有任务在 D 状态"的时间，**不是磁盘在烧 CPU**。`iowait` 高说明任务被阻塞在 I/O 上，而 CPU 其实是闲的。内核没有把"因 I/O 而阻塞"和"纯空闲"区分开，所以 `iowait` 更像是"未使用的 CPU 时间中，有多少是因为有活干不了"。把它当"CPU 被 I/O 占用"来读，方向就反了。

**`steal` 在云主机上必须看**。KVM 虚拟化下，宿主机调度器抢走的时间记在 guest 的 `steal` 里。`steal` 高说明宿主机超卖严重——这时候你在 guest 里怎么调都无效，必须找云厂商。判定阈值通常取 `steal > 5%`（持续），超过 10% 已经严重影响延迟。

## Utilization Is Not Saturation

**利用率回答"资源忙不忙"，饱和度回答"任务在不在排队"。** 这两者在多核系统上会明显背离：8 核机器上 4 个任务各跑满一核，`%CPU` 看起来才 50%，但如果只有 4 核可用，早就排起队了。

判断 CPU 是否真的饱和，看三个信号：

**信号一：run queue 长度。** `/proc/stat` 里的 `procs_running` 就是当前处于可运行状态（`TASK_RUNNING`）的进程数：

```c
	seq_printf(p,
		"\nctxt %llu\n"
		"btime %llu\n"
		"processes %lu\n"
		"procs_running %u\n"
		"procs_blocked %u\n",
		nr_context_switches(),
		(unsigned long long)boottime.tv_sec,
		total_forks,
		nr_running(),
		nr_iowait());
```

（`fs/proc/stat.c`）

- `procs_running` **持续大于 CPU 核数** → 真的饱和了，任务在排队等 CPU；
- `procs_blocked` 高（`nr_iowait()`）→ 大量任务卡在不可中断睡眠，是 I/O 问题不是 CPU 问题。

这个判据比"CPU 使用率"可靠得多，因为它直接数排队的人。`vmstat` 的 `r` 字段是同一个值（runnable 队列长度），`top` 右上角的 "running/total" 也是它。

**信号二：上下文切换率。** `ctxt` 是累计值，要看增量：

```shell
# 两次采样求差，除以间隔秒数
grep '^ctxt' /proc/stat; sleep 5; grep '^ctxt' /proc/stat
```

健康的系统每几百毫秒一次切换；每秒上万次说明在"抖动"（thrashing）——任务频繁被抢占，缓存失效、调度开销吃掉收益。上下文切换率高的典型元凶是**短时间片 + 大量可运行任务**，或**线程数远超核数**。

**信号三：PSI 的 CPU 维度。** 这是最直接的答案：

```shell
cat /proc/pressure/cpu
```

```
some avg10=0.00 avg60=0.05 avg300=0.01 total=1234
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

- `some` 非零 → 有任务因为 CPU 不足而**排队等待**；
- `full` 非零 → **所有**非空闲任务都在等，CPU 已经彻底饱和。

`some`/`full` 的语义与聚合机制见 [PSI](/docs/CS/OS/Linux/mm/PSI.md)。关键点是：**PSI 比 CPU 使用率灵敏得多**。CPU 才 60% 但 PSI `some` 已经有 20%，说明有 20% 的时间任务在排队——而排队时间正是用户体感的延迟来源。这种"CPU 没满但 PSI 很高"的状态很常见：单核绑定、NUMA 跨节点访问、锁争用导致的等待，都属于此列。

## The CPU Time Breakdown

拿到 `/proc/stat` 后，按这个顺序拆解 CPU 时间：

```shell
# 两次采样差分，直接看各状态占比
python3 - <<'EOF'
import time

def read():
    d = {}
    with open('/proc/stat') as f:
        for line in f:
            if not line.startswith('cpu '):
                break
            parts = line.split()
            d[parts[0]] = [int(x) for x in parts[1:]]
    return d

a = read()
time.sleep(5)
b = read()

names = ['user','nice','system','idle','iowait','irq','softirq','steal','guest','guest_nice']
total = sum(b['cpu'][i] - a['cpu'][i] for i in range(len(names)))
print(f'采样窗口: 5s, 总 tick: {total}')
for i, n in enumerate(names):
    d = b['cpu'][i] - a['cpu'][i]
    if total:
        print(f'{n:12s} {d:12d}  {100.0*d/total:6.2f}%')
EOF
```

读这组数字的判据：

| 现象 | 含义 | 下一步 |
| --- | --- | --- |
| `user` 高 | 应用自己在算 | 看是不是算法/序列化开销 → `perf top` |
| `system` 高 | 内核路径开销大 | 系统调用太多？→ `strace -c -f -p <pid>` 统计次数 |
| `system` 高 + `user` 低 + `softirq` 高 | **网络/块层软中断** | 查 `NET_RX` / `BLOCK` 软中断计数 → 见 [Network](/docs/CS/OS/Linux/Performance/Network.md) |
| `irq` 高 | 硬件中断风暴 | 网卡中断过多 → 调 RPS/RFS/中断亲和性 |
| `iowait` 高 | 任务卡在 I/O | **不是 CPU 问题** → 转 [IO](/docs/CS/OS/Linux/Performance/IO.md) |
| `steal` 高 | 宿主机抢 CPU | 云上超卖 → 找云厂商 |
| `user` 高但 CPU 只有单核 | 单线程瓶颈 | 确认是否可并行 |

`system` 高是**最值得深挖**的信号——它意味着每次业务操作的内核开销超过了业务本身。常见根因：每次请求都调 `fsync`、大量小包收发、频繁 `getpid`/DNS 解析、页表频繁切换。

## Process-Level Attribution

确认 CPU 是瓶颈后，才进入进程层。

```shell
# 按线程看（关键：多线程进程在 top 里的汇总容易误导）
top -H -p <pid>

# pidstat 采样，%cpu 是进程平均值，-t 拆到线程
pidstat -t -p <pid> 1

# 瞬时快照，按 CPU 排序
ps -eLo pid,tid,ppid,pcpu,comm --sort=-pcpu | head -20
```

`top` 有个经典陷阱：**它显示的进程 CPU 百分比，默认是所有核的归一化值**（单进程最多 100%，哪怕它跑满 2 核也显示 ~100%）。而 `pidstat` 的 `%CPU` 也是类似口径。要看"这个进程占了几核"，用 `top -H` 的线程列表，或 `pidstat` 观察多线程进程的总和。

**进程定位完成后，下一步是"它把 CPU 花在哪"**：

```shell
# 实时热点
perf top -p <pid>

# 采样 + 火焰图
perf record -F 99 -g -p <pid> -- sleep 30
perf script > out.perf
# 用 FlameGraph 工具栈展开
```

`perf` 的采样模型（`perf_event_open`、mmap ring buffer、采样周期与 `sample_period`）见 [Perf](/docs/CS/OS/Linux/Tools/Perf.md)。

**但如果现象是"延迟高而不是 CPU 高"**，CPU profiling 是错的工具。响应慢但 CPU 空闲，说明时间花在了**等待**上——等锁、等 I/O、等网络。这时应该用 **off-CPU 分析**：抓线程从运行态到睡眠态的时间分布。

```shell
# 线程在 D 状态（不可中断，通常是 I/O）分布
for t in /proc/<pid>/task/*; do
    awk '{print "'"$(basename $t)"'", $3}' $t/stat 2>/dev/null
done | sort | uniq -c | sort -rn
```

D 状态堆积 → I/O 问题（转 IO 篇）；S 状态但 CPU 空闲 → 锁等待或定时器问题。

## Context Switch and Scheduling

上下文切换本身不一定是坏事——它是多任务正常工作的前提。问题在于**切换频率与切换原因**。

内核把上下文切换分成两类，在 `/proc/[pid]/status` 和 `/proc/[pid]/stat` 里可查：

- **voluntary**（`nonvoluntary_ctxt_switches` 之外的 `ctxt` 部分）：任务主动让出 CPU（`sched_yield`、阻塞在 I/O、定时器到期）。这类切换通常伴随有用的工作。
- **involuntary**（`nonvoluntary_ctxt_switches`）：任务被抢占，因为更高优先级的任务就绪或时间片用完。**这类切换是纯开销**。

```shell
grep -E 'ctxt_switches' /proc/<pid>/status
```

voluntary 多 → 任务在阻塞等待（I/O、锁、sleep），**去看等待的原因**。involuntary 多 → CPU 真的在抢，**看是不是线程数超了核数**。

调度器本身的机制（EEVDF 的虚拟 deadline、运行队列、公平性、RT 抢占）见 [proc/sche.md](/docs/CS/OS/Linux/proc/sche.md) 与 [fair.md](/docs/CS/OS/Linux/proc/fair.md)。

**排查调度延迟**用 `perf sched`：

```shell
perf sched record -p <pid> -- sleep 10
perf sched timehist
```

它会给出每个线程的**唤醒到真正运行**的延迟分布——这直接对应用户感知的"点了没反应"。

## Soft Interrupts

软中断是内核的"下半部"机制，网络收包、块 I/O 完成都在这里处理。它跑在内核态，所以**计入 `system` 和 `softirq` 时间，但不属于任何用户进程**。

看各类软中断的分布：

```shell
cat /proc/softirqs
```

内核侧的类别定义：

```c
static const char * const softirq_to_name[NR_SOFTIRQS] = {
	"HI", "TIMER", "NET_TX", "NET_RX", "BLOCK", "IRQ_POLL",
	"TASKLET", "SCHED", "HRTIMER", "RCU"
};
```

（`kernel/softirq.c`）

关注两个：

- **`NET_RX`** —— 网络包接收。高说明网卡收包量大或 RPS 配置不当（软中断全落在单核），见 [Network](/docs/CS/OS/Linux/Performance/Network.md)。
- **`BLOCK`** —— 块设备完成回调。高说明磁盘 I/O 密集。

排查软中断的经典陷阱：**`top` 里看不到任何进程占 CPU，但 CPU 就是满的**。因为 `ksoftirqd` 这个内核线程虽然显示在 top 里，但它的 CPU 时间会被算进 `softirq`，很多工具默认不把它列进进程榜。这时要看 `/proc/stat` 的 `softirq` 字段或 `/proc/softirqs`，而不是盯着 top 的进程列表。

## Tuning Levers

按"改动代价从小到大"排列：

| 手段 | 适用场景 | 代价/风险 |
| --- | --- | --- |
| 调 `nice` / `ionice` / `chrt` | 临时让低优任务让路 | 极低，但只是缓解 |
| cgroup v2 `cpu.max` / `cpu.weight` | 容器限额与权重 | 低，见 [cgroup](/docs/CS/OS/Linux/cgroup.md) |
| `cpuset.cpus` 绑核 | 减少 cache 失效与迁移 | 低，但可能牺牲均衡 |
| `taskset` 绑核 | NUMA 本地化、隔离关键线程 | 中，需配合压测验证 |
| 关 NUMA balancing / `numa_balancing` | 延迟敏感场景 | 中，可能牺牲均衡 |
| 减少线程数 | 线程数 >> 核数时 | 中，需改代码 |
| 升级 CPU 型号 | 真算不过来时 | 高 |

**调优铁律：一次只改一个变量，改完用同样的负载复测。** 性能优化最常见的失败模式是同时改五处，然后不知道哪一处生效、哪一处有害。

另外三条纪律：

1. **先确认瓶颈真的是 CPU。** 用 `procs_running` vs 核数、PSI `some`/`full` 两个判据，不要用"感觉 CPU 满了"。
2. **优先减少工作，而不是加快工作。** 缓存命中率的优化（改数据结构、改算法）通常远大于调内核参数。
3. **警惕"CPU 优化"把问题推给别的维度。** 减少上下文切换会提升 CPU 效率但可能增加 I/O 等待；绑核提升局部性但可能让某个核过载。

### Set the Objective First

上表按代价排序，但"该怎么改"取决于目标——三种目标经常互相冲突，选错方向的优化越努力越糟：

| 目标 | 主指标 | 典型手段 | 冲突 |
| --- | --- | --- | --- |
| 吞吐（批处理、转码、离线计算） | 单位时间完成量、IPC | 拉满并行度、增大批次、满载运行 | 与延迟、成本冲突 |
| 延迟（RPC、交易、在线服务） | P99 / P999 | 忙轮询、冗余计算、更小批次、核隔离 | 通常**增加** CPU 开销 |
| 成本（云上按量付费） | 每请求 CPU 时间 | 缓存、批处理、降频、合并请求 | 与低延迟冲突 |

最常见的错误是**把降本手段用在延迟敏感场景**：合并请求、降频、加大批次都在省 CPU，但都在拉高尾延迟。反过来，在线服务用忙轮询换低延迟是合理开销，不是"浪费 CPU"。

所以优化前先写下一个可测的目标值（例如"P99 < 50 ms，单请求 CPU 时间 < 2 ms"），否则无法判断改动是优化还是劣化。

### Reduce Work Before Speeding It Up

收益从大到小的层次，越靠前收益越稳：

| 层次 | 做法 | 收益来源 |
| --- | --- | --- |
| 消除 | 砍掉 no-op 逻辑、去掉重复序列化、轮询改事件驱动 | 工作直接消失 |
| 批量 | `sendmmsg` / `recvmmsg`、写合并、向量化 I/O | N 次 syscall 变 1 次 |
| 数据布局 | 结构体按 cache line 对齐、拆分热点字段、避免 false sharing | 减少 cache 一致性流量 |
| 并行 | 多线程、绑核、NUMA 本地化 | 多核分摊 |
| 编译 | `-O2` / `-O3`、`-march=native`、LTO / PGO | 同一份工作跑得更快 |

**编译优化常被低估**：对计算密集路径，`-O2` → `-O3`、`-march=native`、LTO/PGO 的收益通常大于任何内核参数，且不改一行内核配置。它只影响自己的二进制，风险比改全局 sysctl 小得多——计算密集的服务应优先试这一层。

伪共享（false sharing）是"CPU 满但吞吐上不去"的一类隐蔽根因：多个核写同一 cache line 的不同字段，硬件缓存一致性协议让每次写都把别核的 line 失效。它没有单独的开关，靠 **HITM（Hit Modified）** 信号识别：

```shell
perf c2c record -F 4000 -g -- sleep 30
perf c2c report --stdio
```

报告里看 `LLC Misses to Remote Cache (HITM)` 那一行。若单条 cache line 的 HITM 占比高、且访问的 offset 集中在 0~63 字节内，基本可判定为伪共享——修复是把热点字段按 64 字节对齐或加 padding，而不是加 CPU。工具依赖 PMU 事件（x86 上是 `mem-loads` / `mem-stores`），虚拟机里常被 hypervisor 屏蔽，拿不到数据不代表没有问题。

### Detect cgroup Throttling

容器里"CPU 没打满但 P99 周期性抖"的第一嫌疑人是 CFS 带宽限流，不是应用变慢了。

```shell
cat /sys/fs/cgroup/cpu.max     # "50000 100000" = 每 100ms 最多用 50ms
cat /sys/fs/cgroup/cpu.stat
# nr_periods      86400
# nr_throttled    41287
# throttled_usec  2914837261
```

只需读两个比值：

- `nr_throttled / nr_periods` —— 被限流的周期占比。经验阈值：超过 5% 值得调查，超过 10% 应当处理。
- `throttled_usec / nr_throttled` —— 每次限流平均停顿多久，它决定 P99 尖刺有多高。

**机理**：quota 按周期结算。多线程应用在周期开头抢光额度，余下的时间里所有线程挂起等下个周期。结果是平均利用率被拉低（所以监控看着"CPU 没满"），但尾延迟尖刺极明显——这是"CPU 指标骗人"的典型案例，和 Introduction 里"CPU 30% 但请求超时"是同一类现象。

`cpu.stat` 的完整字段、v1/v2 字段名差异（v1 是 `throttled_time` 且单位为纳秒，v2 是 `throttled_usec`，差 1000 倍）见 [cgroup v2 的 CPU 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)——本节只讲判据，不重复字段定义。

对策按代价排序：提高 quota；把"表达优先级"的需求改用 `cpu.weight` / requests 而不是过紧的 limit；限制应用内线程数，减少周期开头的"抢跑"。

### NUMA and Cache Locality

"CPU 用不满 + 延迟高"也可能是内存本地性问题伪装成 CPU 问题：跨 socket 访存的延迟可能是本地的一倍以上，而这些时间在很多工具里表现为 CPU 停滞。

```shell
numastat -p <pid>       # numa_hit / numa_miss / numa_foreign
numactl --hardware      # node 拓扑与 node distance
```

判据是 `numa_miss` / `numa_foreign` 持续增长——任务在 A node 跑，内存却落在 B node。对策是 `numactl --cpunodebind` 配 `--membind` 把计算和内存绑到同一 node，再用 `taskset` 收敛线程，避免调度器把它迁走。

`kernel.numa_balancing` 是自动平衡的总开关，但**别凭默认值下结论**：上游是否编译进来、各发行版默认值都不同（RHEL 系默认开，通用内核常见默认关），先看 `/proc/sys/kernel/numa_balancing` 的实际值。它的做法是周期性 unmap 页、靠 hinting fault 采样后再迁移，本身有开销——**已经手动绑好 NUMA 的应用应当关掉它**，让两套机制别打架。完整机制见 [Numa](/docs/CS/OS/Linux/mm/Numa.md)。

### Latency-Sensitive Isolation

延迟敏感服务的 CPU 优化不是"跑得更快"，而是"别被打扰"：

| 手段 | 做法 | 代价 |
| --- | --- | --- |
| 核隔离 | 启动参数 `isolcpus=` / `nohz_full=` / `rcu_nocbs=` 把核留给关键线程 | 失去自动均衡，需自己管理 |
| 中断亲和 | `/proc/irq/<n>/smp_affinity` 或 irqbalance 把网卡中断挪出业务核 | 配错反而更糟，见 [Network](/docs/CS/OS/Linux/Performance/Network.md) |
| 固定高频 | cpufreq governor 切 `performance`，避免调频引入抖动 | 功耗上升，见 [cpufreq](/docs/CS/OS/Linux/PM/cpufreq.md) |
| 调度类 | `chrt` 设 RT 策略 | 用错会饿死系统线程 |

`isolcpus` / `nohz_full` 是**启动参数，要重启才生效**，不是 sysctl；`nohz_full` 还要求至少留一个非隔离核做 housekeeping。governor 与 cgroup throttle 的双向耦合（限流会反过来影响调频决策）见 cpufreq 篇。

### Validate the Change

性能改动最容易自我欺骗的地方是"测了一次，好像快了"。三条最低要求：

- **同一负载、多轮**：单次运行的噪声足以淹没 5% 的优化，至少跑 3 轮看分布，别拿单次最好成绩对比单次最差成绩。
- **看 P99 / P999，不看均值**：CPU 优化的收益常常只在尾延迟上，均值几乎不动。
- **CPU 指标与业务指标一起记录**：只降了 `%CPU` 而吞吐也跟着降，那不叫优化，叫少干活。

## Common Misjudgments

| 错误结论 | 实际情况 | 怎么区分 |
| --- | --- | --- |
| "CPU 没满，所以不是 CPU 问题" | 可能 CPU 才是瓶颈（多核下排队但利用率不高） | 看 `procs_running` vs 核数、PSI CPU `some` |
| "CPU 100%，要加 CPU" | 可能 CPU 被无效工作吃掉 | `perf top` 看热点是有效计算还是 spin/GC |
| "`iowait` 高说明 CPU 被磁盘占满" | `iowait` 是"空闲但有活干不了" | `iowait` 高 + `system`/`user` 低 → 转 I/O 排查 |
| "`system` 高说明系统调用多" | 也可能是软中断（网络/块层） | 看 `softirq` 字段和 `/proc/softirqs` |
| "top 里没进程，CPU 却满了" | 软中断 / 内核态 | 看 `/proc/stat` 的 `softirq`/`irq` |
| "`steal` 是浪费，能优化掉" | 宿主机抢的，guest 无能为力 | 云上只能升级规格或找厂商 |
| "上下文切换多就是调度器不行" | voluntary 切换多是正常阻塞 | 看 voluntary vs involuntary 比例 |

**反过来，内存问题也会伪装成 CPU 问题**：内存不足触发 direct reclaim，回收要扫描页表，这部分开销计入 `system` 而非 `user`，`perf` 热点落在 `shrink_inactive_list` / `shrink_list` 这类回收函数上。判据是 `/proc/vmstat` 的 `pgscan_direct` 非零——见 [Memory](/docs/CS/OS/Linux/Performance/Memory.md)。

## Links

- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
- [load average 源码剖析](/docs/CS/OS/Linux/performance.md)
- [调度器 EEVDF 与运行队列](/docs/CS/OS/Linux/proc/sche.md)
- [perf 采样模型](/docs/CS/OS/Linux/Tools/Perf.md)
- [PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)

## References

1. [Linux Load Averages: Solving the Mystery — Brendan Gregg](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html)
2. [CPU Utilization, Saturation, and Latency — Brendan Gregg](https://www.brendangregg.com/blog/2017/03/cpu-utilization-saturation-and-latency/)
3. [Off-CPU Analysis — Brendan Gregg](https://www.brendangregg.com/blog/2017/03/off-cpu-analysis/)
4. [A Systematic Method for Performance Tuning — Brendan Gregg](https://www.brendangregg.com/blog/2016/02/a-systematic-method-for-performance-tuning/)
5. [The Linux Scheduler: CPU Tuning for Systems Running 2.6.x — Tuning部分](https://www.kernel.org/doc/html/latest/scheduler/sched-tuning.html)
6. [perf-c2c(1) — Shared Data C2C/HITM Analyzer](https://man7.org/linux/man-pages/man1/perf-c2c.1.html)
7. [Cgroup v2 — kernel.org](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)
8. [NUMA Memory Policy — kernel.org](https://www.kernel.org/doc/html/latest/admin-guide/mm/numa_memory_policy.html)
