## Introduction

版本基线 **v7.2.7**。

内存排查的第一课是**别看 `free`**。

`free -h` 里 `free` 列常年接近 0，这是**正常状态**，不是故障。Linux 的内存管理策略是"空闲内存是浪费的内存"——所有没被进程占用的物理页都会拿去做页缓存（page cache），一旦进程要分配，内核立刻从缓存里回收。所以"free 很低"恰恰说明缓存机制在工作。

真正该看的是 **`MemAvailable`**。它是内核给出的"在不触发 swap、不触发 OOM 的前提下，还能分配给新应用的内存量"，一个**保守估算**。`MemAvailable` 接近 0 才是内存不足。

更重要的第二课：**内存问题很少表现为"内存不够"，而表现为"分配变慢"**。因为内核不会等到内存耗尽才反应——它在水位线下就启动回收（reclaim），而**回收是要时间的**，这段时间申请内存的线程就卡住了。用户看到的是"接口偶尔卡一下"，运维看到的是"内存还有 20G啊"，两边都找不到症结。

所以内存维度的排查主线是：**MemAvailable → PSI memory → direct reclaim 次数 → 谁在占内存**。

## MemAvailable: The Right Metric

内核怎么算 `MemAvailable`，在 v7.2.7 里是 `mm/show_mem.c` 的 `si_mem_available()`：

```c
long si_mem_available(void)
{
	long available;
	unsigned long pagecache;
	unsigned long wmark_low = 0;
	unsigned long reclaimable;
	struct zone *zone;

	for_each_zone(zone)
		wmark_low += low_wmark_pages(zone);

	/*
	 * Estimate the amount of memory available for userspace allocations,
	 * without causing swapping or OOM.
	 */
	available = global_zone_page_state(NR_FREE_PAGES) - totalreserve_pages;

	/*
	 * Not all the page cache can be freed, otherwise the system will
	 * start swapping or thrashing. Assume at least half of the page
	 * cache, or the low watermark worth of cache, needs to stay.
	 */
	pagecache = global_node_page_state(NR_ACTIVE_FILE) +
		global_node_page_state(NR_INACTIVE_FILE);
	pagecache -= min(pagecache / 2, wmark_low);
	available += pagecache;

	/*
	 * Part of the reclaimable slab and other kernel memory consists of
	 * items that are in use, and cannot be freed. Cap this estimate at
	 * the low watermark.
	 */
	reclaimable = global_node_page_state_pages(NR_SLAB_RECLAIMABLE_B) +
		global_node_page_state(NR_KERNEL_MISC_RECLAIMABLE);
	reclaimable -= min(reclaimable / 2, wmark_low);
	available += reclaimable;

	if (available < 0)
		available = 0;
	return available;
}
```

三个设计要点，每一个都对应一个常见误读：

1. **`totalreserve_pages` 要扣掉**——内核自己预留的内存（内核栈、page table 等）不算可分配。
2. **页缓存只算一半**（`pagecache -= min(pagecache / 2, wmark_low)`）。因为如果把页缓存全回收掉，系统会立刻开始 thrashing，内核必须留着低水位那么多缓存垫底。
3. **可回收 slab 也只算一半**——因为其中一部分对象正在被使用，回收不了。

所以 `MemAvailable` **不等于** `free + buffers + cache`，也**不等于** `free + pagecache`。它比朴素估算更保守。`/proc/meminfo` 里 `MemAvailable` 由 `meminfo_proc_show()` 直接取这个函数：

```c
	available = si_mem_available();
	sreclaimable = global_node_page_state_pages(NR_SLAB_RECLAIMABLE_B);
	sunreclaim = global_node_page_state_pages(NR_SLAB_UNRECLAIMABLE_B);

	show_val_kb(m, "MemTotal:       ", i.totalram);
	show_val_kb(m, "MemFree:        ", i.freeram);
	show_val_kb(m, "MemAvailable:   ", available);
	show_val_kb(m, "Buffers:        ", i.bufferram);
	show_val_kb(m, "Cached:         ", cached);
```

（`fs/proc/meminfo.c`）

`MemAvailable` 这个字段自 **Linux 3.14** 起才有真实实现（更早的 2.6.27+ 是模拟值，再早直接等于 free）。老内核上 `free` 不显示 `available` 列就是这个原因。

## Anonymity Matters: Anon vs File

内存排查最关键的一次分类是**匿名页 vs 文件页**，因为它们的回收代价完全不同：

| 维度 | 匿名页（AnonPages） | 文件页（file-backed） |
| --- | --- | --- |
| 来源 | 进程堆栈、`malloc`、匿名 `mmap` | 读入的文件、共享库、`mmap` 文件 |
| 回收代价 | 低——直接丢弃（有 swap 则写盘） | 高——脏页必须先回写 |
| 是否可立即回收 | 是（但换出会引发 swap I/O） | 脏页不行，干净页可以 |
| 典型问题 | 内存泄漏、缓存未释放 | 写太多导致脏页积压 |

```shell
grep -E 'MemTotal|MemFree|MemAvailable|AnonPages|Cached|^Buffers|^Dirty|^Writeback|Slab|SReclaimable|SUnreclaim|SwapTotal|SwapFree' /proc/meminfo
```

判读要点：

- **`AnonPages` 大且持续增长** → 内存泄漏嫌疑。转向进程层看 RSS 排名。
- **`Cached` 大** → 正常，是页缓存。
- **`Dirty` / `Writeback` 大** → 脏页积压，内存压力已触发回写但写不出去。这是**内存问题伪装成 I/O 问题**的典型场景（见下文"跨维度伪装"）。
- **`SUnreclaim` 远大于 `SReclaimable`** → 内核 slab 泄漏（dentry/inode 缓存涨不停），常见于大量文件操作或容器 overlayfs。

## The Pressure Signal: PSI memory

`MemAvailable` 是**静态水位**，`PSI memory` 是**动态等待时间**。后者灵敏得多。

```shell
cat /proc/pressure/memory
```

```
some avg10=0.00 avg60=1.23 avg300=0.45 total=987654
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

- `some` 非零 → 有任务因**内存分配慢**而等待；
- `full` 非零 → **所有**非空闲任务都在等，系统已经无法推进。

内存 PSI 的失速来自三条阻塞路径，内核在这些点打标（`psi_memstall_enter` / `psi_memstall_leave`）：

1. **direct reclaim** —— 分配时发现空闲页低于水位，强制当前线程去回收；
2. **同步 compaction** —— 拿不到物理连续块时同步压缩；
3. **swap 读回** —— 换出的页被读回来。

在 v7.2.7 的 `mm/vmscan.c` 里，direct reclaim 的入口就带着 memstall 标记：

```c
	trace_mm_vmscan_balance_pgdat_begin(pgdat->node_id, order,
					    highest_zoneidx);
	set_task_reclaim_state(current, &sc.reclaim_state);
	psi_memstall_enter(&pflags);
	__fs_reclaim_acquire(_THIS_IP_);

	count_vm_event(PAGEOUTRUN);
```

（`mm/vmscan.c`）

**PSI memory 的 `some` 非零，比 `MemAvailable` 更早、更灵敏地暴露内存压力。** 常见状态是"`MemAvailable` 还有 15%，但 PSI memory 的 `avg60` 已经是 30%"——此时用户已经在抱怨慢。

在容器里，同一口径细化到 cgroup：

```shell
cat /sys/fs/cgroup/<path>/memory.pressure
```

这是判断 **Pod 是否内存受迫**的前置信号——它早于 `OOMKilled` 出现。机制细节见 [PSI](/docs/CS/OS/Linux/mm/PSI.md)。

<div style="text-align: center;">

![内存压力与回收链](../img/linux-perf-memory-reclaim.svg)

</div>

<p style="text-align: center;">图 1. 内存压力从哪来：MemAvailable、PSI 与回收链：左侧是内存不足的四级升级，右侧区分匿名页与文件页的回收成本；越往下越接近用户感知到的“慢”或“失败”。</p>

## vmstat: Reclaim and Swap Activity

`/proc/vmstat` 是内核的内存事件计数器，`vmstat` 命令只是它的格式化输出。排查内存问题，这几个字段最关键：

```shell
# 关键计数器
grep -E '^(pgmajfault|pgpgin|pgpgout|pswpin|pswpout|pgscan_direct|pgscan_kswapd|pgsteal_direct|pgsteal_kswapd|oom_kill|compact_stall|workingset_refault|allocstall)' /proc/vmstat
```

| 字段 | 含义 | 读法 |
| --- | --- | --- |
| `pgmajfault` | **主缺页**（需要读磁盘） | 持续增长 = 缺页开销进入稳态，注意与 `vmstat` 的 `majf` 列对应 |
| `pswpin` / `pswpout` | 换入/换出页数 | 非零 = 在用 swap，是内存不足的硬信号 |
| `pgscan_direct` | direct reclaim 扫描的页数 | **非零 = 分配路径在同步回收 = 请求变慢的根因** |
| `pgscan_kswapd` | kswapd 扫描的页数 | 后台回收，正常 |
| `pgsteal_direct` / `pgsteal_kswapd` | 实际回收到的页数 | 与 scan 的比值 = 回收效率 |
| `workingset_refault` | 页被换出后又被重新访问 | 高 = 抖动（thrashing），工作集大于可用内存 |
| `oom_kill` | OOM killer 杀进程次数 | 非零 = 已经出事了 |

**`pgscan_direct` 是内存排查的黄金指标。** 它的含义是"分配路径被迫同步回收的页数"。正常系统它应该接近 0——因为回收是 kswapd 在后台做的。一旦它持续增长，说明**分配线程自己在做回收**，而回收是慢操作，于是每次分配都变慢。这就是"内存看起来够，但分配慢"的机制解释。

看 `vmstat` 的实时输出：

```shell
vmstat 1 5
```

关注两列：

- **`si` / `so`**（swap in / swap out）——非零说明在换页，磁盘 I/O 压力的一部分来自这里，**不是应用自己的 I/O**；
- **`wa`**（iowait）——高说明 CPU 在等 I/O，很可能就是在等 swap 读回。

> [!WARNING]
>
> **`si`/`so` 非零但 `MemAvailable` 看起来充足**，是典型的"内存问题伪装成磁盘问题"。此时去查磁盘会一无所获，必须回到内存维度。判定方法：swap 是 `si/so` 的唯一来源，只要非零就一定是内存不足引起的，无论磁盘本身多空闲。

## Process-Level Attribution

### Finding the Memory Hog

```shell
# 按 RSS 排序（-m 用真实内存而非 %MEM 百分比）
ps aux --sort=-rss | head -20

# 线程级
ps -eLo pid,tid,rss,comm --sort=-rss | head -20

# 更精确：PSS（考虑共享页按比例分摊）
grep -E '^(Rss|Pss|Private_Clean|Private_Dirty|Shared_Clean|Shared_Dirty|Swap):' /proc/<pid>/smaps_rollup
```

**RSS 会重复计算共享页。** 多个进程共享同一个共享库或同一个 `memfd`，每个进程的 RSS 都把它算一遍，"加起来超过物理内存"是正常的。要判断"这堆内存到底占了多少物理份额"，看 **PSS**（Proportional Set Size）——共享页按映射它的进程数平摊。

`smaps_rollup` 是比逐条读 `smaps` 更高效的入口（内核会聚合计数）。

### Distinguishing Leak from Cache

进程 RSS 高不一定是泄漏，可能是**应用自己的缓存**（比如 Guava/Caffeine 的本地缓存、连接池、JVM 堆）。区分方法：

```shell
# 看 RSS 在时间上的趋势
watch -n 5 'ps -o pid,rss,vsz,comm -p <pid>'
```

- **单调上涨、不回落** → 泄漏，或缓存没有淘汰策略；
- **锯齿状（涨上去又降下来）** → 缓存正常。

判断是否真的泄漏，看**对象是否可达**——这需要 heap dump 而不是系统工具。JVM 用 `jmap` / `jcmd GC.class_histogram`；native 进程用 `valgrind --leak-check=full`（慢，但准）。

## Kernel Memory: Slab

内核自己的内存开销经常被忽略。`/proc/meminfo` 里：

- **`Slab`** —— slab 总量；
- **`SReclaimable`** —— 可回收（dentry、inode 缓存）；
- **`SUnreclaim`** —— 不可回收（slab 对象本体、硬件缓存等）。

```shell
# 按对象类型看 slab 占用
sudo slabtop -o | head -30
# 或
sudo cat /proc/slabinfo | sort -k3 -n -r | head -30
```

常见元凶：

| slab 对象 | 异常含义 |
| --- | --- |
| `dentry` / `inode` | 文件操作过多，或某个路径被反复访问（缓存不释放） |
| `kmalloc-*`（各种大小） | 内核对象泄漏 |
| `drm` / `nvidia` | 显存管理开销 |
| `ext4_*` / `xfs_*` | 文件系统缓存 |

dentry/inode 缓存涨不停，最常见的根因是**挂载点被反复创建销毁**（容器 overlayfs 场景高发）或**某个路径存在大量不同的文件名**（如带随机后缀的临时文件）。这类问题的特征是：`SReclaimable` 单调增长，重启才释放。

## Swap: A Last Resort, Not a Strategy

用了 swap 不代表"内存不够"，但**说明了内存曾经不够**。现代系统的 swap 用途变了：

- **传统 swap 是磁盘换出**——慢，抖动的主因；
- **zswap / zram 是压缩缓存**——匿名页先压缩存内存，压缩失败才落盘。

```shell
# swap 概况
swapon --show
free -h   # Swap 行

# swap 换入换出速率（vmstat 的 si/so）
vmstat 1 5
```

判定：

- `si`/`so` 持续非零 → 内存真的不够（在换页）；
- 只有 `so` 非零、`si` 接近 0 → 正在换出但没换回来，可能是 swap 设备慢或换出量大于换入量。

**注意容器环境**：cgroup v2 下 `memory.swap.max` 默认为 `max`（不限制），但如果宿主机 swap 不足，容器里的 swap 会导致整个宿主机抖动——这是"单个 Pod 拖垮节点"的常见模式。

swap 的完整机制见 [Swap](/docs/CS/OS/Linux/Swap.md)，压缩缓存见 [zswap](/docs/CS/OS/Linux/mm/zswap.md)。

## OOM: The End of the Line

OOM killer 不是"内存问题的原因"，而是"内存问题的结果"。看到 OOM 记录要往前追。

```shell
# dmesg 里的 OOM 记录
dmesg -T | grep -i -E 'oom|killed process'

# 进程的 oom_score 与 oom_score_adj
cat /proc/<pid>/oom_score
cat /proc/<pid>/oom_score_adj

# cgroup v2 的 OOM 事件
cat /sys/fs/cgroup/<path>/memory.events
cat /sys/fs/cgroup/<path>/memory.stat | grep -E 'oom|high|max'
```

`memory.events` 里的 `oom_kill` 计数比 dmesg 更可靠（dmesg 会被 ring buffer 冲掉）。

选择 victim 的打分逻辑（`oom_badness`：RSS + swap + 页表，再叠加 `oom_score_adj`）见 [oom.md](/docs/CS/OS/Linux/mm/oom.md)。

**容器里的 OOM 要分清两种**：cgroup 限额触发的**局部 OOM**（只杀组内进程，宿主机毫无感知）vs 整机 OOM。判据是 `memory.events` 里 `oom_kill` 有增长但 `/proc/vmstat` 的 `oom_kill` 没增长。

## Memory Tuning Levers

| 手段 | 适用场景 | 风险 |
| --- | --- | --- |
| 调 `vm.swappiness` | 内存略紧、swap 抖动 | 高会拖慢匿名页访问 |
| 关/开 THP | 大页缺失、compaction 抖动 | 见 [THP](/docs/CS/OS/Linux/mm/THP.md) |
| `vm.min_free_kbytes` | 回收太频繁、watermark 太低 | 太大浪费内存 |
| `vm.dirty_ratio` / `dirty_bytes` | 写密集、脏页积压 | 太大会丢数据风险 |
| 调 `zone_reclaim_mode` | NUMA 本地回收抖动 | 关掉通常更好 |
| cgroup `memory.high` / `max` | 容器限额与节流 | 见 [memcg](/docs/CS/OS/Linux/mm/memcg.md) |
| zswap / zram | 有 swap 且想避免磁盘抖动 | 占内存 |
| 换更大内存 | 真不够 | 花钱 |

**`vm.swappiness` 最常被误调**。它的语义是"多倾向于把匿名页换出，而不是回收页缓存"，**默认值 60 不是"内存用了 60% 就换出"**。在有大量页缓存的机器上，适当调低（1~10）能让内核更倾向于回收页缓存而不是换出匿名页，往往能立刻消除 swap 抖动。但**不要盲目调成 0**——那会完全禁止换出，在 cgroup 限额场景下反而触发 OOM。

### Set the Objective First

上表按手段排列，但"该改什么"取决于目标——内存优化的三个目标互相冲突，不先定目标很容易按下葫芦浮起瓢：

| 目标 | 主指标 | 典型手段 | 冲突 |
| --- | --- | --- | --- |
| 降 footprint（密度 / 成本） | 每实例 RSS、工作集大小 | 主动归还、共享化、减小缓存 | 回收更激进 → PSI memory 升高 |
| 降延迟（避免卡顿） | PSI memory `some`、`pgscan_direct` | 预留水位、绑 NUMA、关 THP | 留出更多空闲 → footprint 上升 |
| 避免 OOM（稳定性） | `memory.events` 的 `oom_kill` | 限额留余量、保护关键组 | 余量过大 → 密度下降 |

一个具体冲突：`vm.swappiness` 调低保护了匿名页延迟，却让页缓存更难回收，在写密集场景会把压力推给脏页回写（I/O 维度）。**先写下目标值**（例如"P99 < 50 ms 且每实例 RSS < 2 GiB"），再选手段。

### Workload-Side Levers Come First

和 CPU 篇同理，收益最大的是应用自己少占内存，而不是让内核更辛苦地回收。按优先级：

| 层次 | 做法 | 收益来源 |
| --- | --- | --- |
| 减少分配 | 对象池、buffer 复用、避免不必要的深拷贝 | 内存从未被占用 |
| 主动归还 | `madvise` / `posix_fadvise` 告诉内核哪些页不再需要 | 回收不必等水位触发 |
| 减小碎片 | 调整 malloc arena 数、换 jemalloc / tcmalloc | 同样数据占更少页 |
| 调内核 | 上表的 sysctl / THP / cgroup | 只能改善回收效率 |
| 加内存 | 真不够时 | 花钱 |

`madvise` 是其中最被低估的一组系统调用——**只有应用知道自己哪些缓存已经过期**，内核的 LRU 只能靠访问时间猜。几个关键建议的语义差异很大，用错方向就反了：

| 建议 | 语义 | 起始版本 | 代价 |
| --- | --- | --- | --- |
| `MADV_DONTNEED` | 匿名页立即释放，再访问补零；文件页丢弃干净页缓存 | 早期就有 | 再访问触发缺页 |
| `MADV_FREE` | 匿名页标为"压力时可回收"，**中途写入即取消释放** | 4.5 | 释放可能延迟 |
| `MADV_COLD` | 把页降级到 inactive LRU，**不销毁数据**，压力时优先回收 | 5.4 | 只是提示，可能被忽略 |
| `MADV_PAGEOUT` | 立即回收：匿名页换出，文件脏页回写 | 5.4 | 真正产生 I/O |
| `MADV_WILLNEED` | 预读页缓存，配合 `posix_fadvise` | 早期就有 | 占用更多内存 |

**别把 `MADV_COLD` 当 `MADV_PAGEOUT`**：前者只是"以后可以优先回收它"，后者是真的立刻换出/回写，会产生 I/O。缓存过期、但一会儿可能再用，用 `MADV_DONTNEED` 或 `MADV_FREE`；进程进入后台长期不用，才用 `MADV_PAGEOUT`。`MADV_FREE` / `MADV_PAGEOUT` 的完整边界条件见 [madvise(2)](https://man7.org/linux/man-pages/man2/madvise.2.html)。

对文件缓存，`posix_fadvise(fd, offset, len, POSIX_FADV_DONTNEED)` 可以在读完大文件后立刻丢弃页缓存，避免一次性扫描把整个 cache 冲掉（见 [posix_fadvise(2)](https://man7.org/linux/man-pages/man2/posix_fadvise.2.html)）。

### Container Memory: high Before max

容器里最容易配错的是把 `memory.max` 当"期望值"用——它是硬墙，撞上就 OOM。正确的层次是：

- **`memory.high` 是日常节流线**：超过后本组进程被节流并承受重回收压力，**绝不 OOM**。它才是"期望内存"该放的地方。
- **`memory.max` 是兜底硬限**：只在收不回来时触发组内 OOM。它应比 `high` 留一截余量。
- **`memory.low` / `memory.min` 是保护盾**：让回收器优先去别处找内存，关键信息：一个组设了 `min` 之后，即使整机 OOM，它的内存也不会被回收。

判据看 `memory.events` 的四个计数器：

```shell
cat /sys/fs/cgroup/<path>/memory.events
# low  high  max  oom  oom_kill
```

- `high` 持续增长、`max` / `oom_kill` 都为 0 → 系统在节流，还没出事，但**工作集可能长期顶在 high 上，延迟已经受影响**，此时应查 PSI memory 而非庆祝没 OOM；
- `oom_kill` 增长但整机 `/proc/vmstat` 的 `oom_kill` 不动 → 容器局部 OOM，宿主机毫无感知；
- 只有 `oom` 增长、`oom_kill` 不动 → OOM 被 `memory.oom.group` 或 cgroup 释放路径吸收，细节见 [memcg](/docs/CS/OS/Linux/mm/memcg.md)。

**限额该设多大**：用 `memory.peak`（历史峰值）和 `memory.current` 观察真实占用，不要拿 RSS 相加——共享页会被重复计数。设完限额后回到 `workingset_refault` 验证：如果这个计数器跟着涨，说明工作集被挤出又不断换回，限额太紧了。

### NUMA and zone_reclaim_mode

跨节点访存的延迟可能是本地的一倍以上，"内存够但访问慢"有时是放置问题。`zone_reclaim_mode` 控制"本地节点不够时，是先回收本地页缓存，还是直接去别的 node 分配"：

- **默认 0（禁用）**——这是 2014 年上游 commit `4f9b16a6` 主动改的：多数现代负载下，强行本地回收造成的抖动比远端访问更糟；
- 位标志可组合：`1` 开启本地回收、`2` 允许写回脏页、`4` 允许换出；
- 只在**负载已被明确切分到单个 NUMA node、且远端访问代价可测**时才考虑开启，搭配 `numactl --cpunodebind` 与 `--membind` 使用。

自动平衡（`kernel.numa_balancing`）的开关与发行版默认值差异、hinting fault 机制见 [Numa](/docs/CS/OS/Linux/mm/Numa.md)——这里只讲优化决策：手动绑好 node 的应用应关掉自动平衡，别让两套机制互相迁移同一批页。

### THP: A Trade-off, Not a Free Lunch

透明大页用更大的页减少 TLB miss，但代价是内部碎片和 compaction 开销。全局 `enabled` 取 `always` / `madvise` / `never`；**v7.2.7 的 `defrag` 默认是 `madvise`**（只在 madvised VMA 上允许阻塞式造连续块），`always` 下每次大页缺页都可能触发同步压缩。别凭默认值下结论，先看 `/sys/kernel/mm/transparent_hugepage/` 下的实际值。

| 场景 | 建议 | 原因 |
| --- | --- | --- |
| 大块顺序访问、计算密集 | `always` 或对热点 VMA 加 `MADV_HUGEPAGE` | TLB 收益大于碎片 |
| 小对象、随机访问 | `never` 或 `madvise` | 内部碎片浪费明显 |
| 延迟敏感、内存紧张 | `madvise` + `defrag=defer` | 避免同步 compaction 阻塞分配 |

`MADV_HUGEPAGE` 只置 VMA 标志、不立即分配大页；折叠由 khugepaged 在后台做。多尺寸 THP、拆分路径、sysfs ABI 见 [THP](/docs/CS/OS/Linux/mm/THP.md)——本节只讲取舍。

### Dirty Pages, Overcommit and Watermarks in 7.2.7

内存调优里最常被分开看的两件事——**脏页回写**和**内存分配策略**——其实都在 `mm/` 里，且都会把压力转移到别的维度。

**脏页回写是内存与 I/O 的接缝**。7.2.7 的默认值：

```c
/* mm/page-writeback.c */
static int dirty_background_ratio = 10;
static int vm_dirty_ratio = 20;
unsigned int dirty_writeback_interval = 5 * 100;   /* 5 s */
unsigned int dirty_expire_interval = 30 * 100;     /* 30 s */
```

- 后台回写线程每 5 s 醒一次；脏页超过 30 s 标记为过期并优先回写；可脏页达到 10% 开始后台刷，达到 20% 时写者被节流并参与回写。
- `vm.dirty_background_bytes` / `vm.dirty_bytes` 是绝对字节版本，**与对应的 ratio 互斥**：写 bytes 会把 ratio 清零，写 ratio 会把 bytes 清零。大内存机器上 20% 可能是很大的绝对量，延迟敏感场景往往更适合用 bytes 设一个可解释的水位。
- 调低 `dirty_ratio` 能避免一次积压太多脏页导致突发 I/O，但会让写者更早被节流；调高能换来短时写吞吐，却增加掉电丢数据窗口与 `fsync` 尖刺。**改它之前先分清瓶颈是“写吞吐不够”还是“尾延迟抖动”。**

**overcommit 决定虚拟内存能不能“先承诺后兑现”**：

| `vm.overcommit_memory` | 策略 | 行为 | 适用 |
| --- | --- | --- | --- |
| 0（默认） | `OVERCOMMIT_GUESS` | 明显超额的映射被拒绝，其余按启发式 | 通用默认 |
| 1 | `OVERCOMMIT_ALWAYS` | 几乎总是允许 `mmap`/`brk` | 依赖大额虚拟保留的应用（如某些 `fork` 场景），代价是 OOM 风险上升 |
| 2 | `OVERCOMMIT_NEVER` | 按 `CommitLimit` 严格记账，超限直接失败 | 需要把 OOM 提前成分配失败的特殊环境 |

不要为了“彻底避免 OOM”就把 2 当成通用解：它会让 `fork()`、`mmap()` 在没碰到物理内存前就返回 `ENOMEM`，而且对容器/弹性负载很不友好。排查 OOM 先看 `memory.events` 与 `dmesg`，而不是先改 overcommit。

**水位参数**：

- `vm.min_free_kbytes` 启动时由 `nr_free_buffer_pages()` 的平方根公式算出（`int_sqrt(lowmem_kbytes * 16)`），再 clamp 到 `[128, 262144]` KiB；手动设得太大能减少紧急回收，但直接占用可用内存。
- `vm.watermark_scale_factor` 默认 10，表示 low/high 水位间距约为 zone 管理页数的 `10/10000 = 0.1%`；内存紧张、kswapd 启动太晚或太频繁时再评估它，而不是把 `min_free_kbytes` 一把拉高。
- 判断改动是否有效，看 `/proc/zoneinfo` 的 `min/low/high` 与 `/proc/pressure/memory`，不要只看 `MemFree`。

更完整的回收、memcg 与 THP 取舍见上文，以及 [内存管理知识地图](/docs/CS/OS/Linux/mm/README.md)。

### Validate the Change

内存改动最容易误判的地方是"看总量不看路径"：RSS 没变不代表问题没改善（可能只是不再走 direct reclaim）。三条最低要求：

- **同时记录水位与等待**：`MemAvailable` / `memory.current` 是水位，PSI memory / `pgscan_direct` 是等待路径。优化的目标通常是后者下降，前者可能反而略降（页缓存被回收了）。
- **看 P99 / P999 与缺页率**：`MADV_*` 类改动往往会抬高 minor fault 数，只要尾延迟没恶化就是可接受的代价。
- **多轮、同负载、看趋势**：`workingset_refault` / `oom_kill` 这类是累计计数器，必须做差分；单次采样没有意义。

## Common Misjudgments

| 错误结论 | 实际情况 | 怎么区分 |
| --- | --- | --- |
| "free 只剩 100M，内存爆了" | 页缓存正常占用 | 看 `MemAvailable` |
| "内存够用，不会是内存问题" | `MemAvailable` 够但 PSI memory 高 | 看 `/proc/pressure/memory` |
| "iowait 高，是磁盘慢" | 可能是 swap 换入 | `vmstat` 的 `si`/`so` 非零 |
| "磁盘 await 高，是磁盘慢" | 可能是脏页回写 | `/proc/meminfo` 的 `Dirty`/`Writeback` |
| "进程 RSS 加起来超过物理内存" | 共享页被重复计算 | 看 PSS 而非 RSS |
| "加内存就行" | 可能是泄漏，加多少都不够 | 看 RSS 是否单调增长 |
| "用了 swap 就是内存不够" | zswap/zram 场景下不一定 | 看 `si`/`so` 是否持续非零 |
| "dmesg 没有 OOM 就是没 OOM" | 日志被冲掉 / 容器局部 OOM | 看 `memory.events` 的 `oom_kill` |

## Cross-Dimension Masquerading

内存会伪装成三种其他维度的问题：

1. **伪装成 I/O 问题** —— swap 换入把磁盘打满，`iostat` 显示 await 高企。判据：`vmstat` 的 `si` 非零。
2. **伪装成 CPU 问题** —— 频繁的 direct reclaim 让线程在 `shrink_inactive_list` 里扫描页表，消耗 CPU；`perf` 会显示热点在 `shrink_*`。判据：`/proc/vmstat` 的 `pgscan_direct` 非零。
3. **伪装成延迟问题** —— 同步 compaction（拿不到物理连续块）在分配路径里阻塞。判据：`/proc/vmstat` 的 `compact_stall` 非零，且 `PSI memory` 的 `some` 高。

这三种都是"内存问题伪装成别的问题"，共同特征是：**改内存维度之外的东西完全无效**。

反方向同样成立——**其它维度的问题会伪装成内存问题**：

- **swap 换入伪装成磁盘慢**：`await` 高企但应用 I/O 很少，根因在内存，见 [IO](/docs/CS/OS/Linux/Performance/IO.md?id=pattern-4-everything-is-slow-because-of-memory)；
- **direct reclaim 伪装成 CPU 高**：回收要扫页表，消耗 CPU，`perf` 热点落在 `shrink_*`，见 [CPU](/docs/CS/OS/Linux/Performance/CPU.md)；
- **socket 缓冲不足伪装成网络慢**：`UdpRcvbufErrors` / `rcv_space` 耗尽，见 [Network](/docs/CS/OS/Linux/Performance/Network.md?id=the-socket-buffer-dimension)。

## Production Incident Patterns

前面各节给的是散点判据，线上故障给的是一条时间线——**症状先到，指标后到，且两者常常不属于同一维度**。下面六个场景按"症状 → 第一反应为何错 → 判据顺序 → 根因 → 修复与验证"展开。共同方法论只有一条：**先分清"水位"和"等待"，再谈是谁占内存**。

### Case 1: OOMKilled but the GC Log Is Clean

**症状**：Pod 反复 `CrashLoopBackOff`，`Last State` 显示 `OOMKilled`、Exit 137；但应用日志里没有任何 `OutOfMemoryError`，GC 日志显示堆用量从未触及 `-Xmx`。

**第一反应为何错**："没抛 OOM 异常，怎么会被 OOM？" GC 日志只记录**堆**，cgroup 按**整个进程**记账。堆外（Metaspace、Direct Buffer、线程栈、Code Cache、GC 结构）撑破限额时，JVM 根本没机会抛异常——内核直接发 SIGKILL，137 = 128 + 9。

**判据顺序**：

```shell
# 1. 分清局部 OOM 还是整机 OOM
cat /sys/fs/cgroup/<path>/memory.events      # oom_kill 增长？
grep oom_kill /proc/vmstat                    # 整机的动了吗？
# 前者动、后者不动 → 容器局部 OOM，宿主机毫无感知

# 2. 看峰值不看瞬时（当前值可能已被重启清零）
cat /sys/fs/cgroup/<path>/memory.peak
# 把它和 -Xmx 比：peak 明显高于 Xmx，差值就是堆外

# 3. 拆堆外（需提前开 -XX:NativeMemoryTracking=summary）
jcmd <pid> VM.native_memory summary
jcmd <pid> GC.class_histogram
```

**根因与修复**：最常见是 `-Xmx` 设得贴近 limit（例如 limit 4 GiB、`-Xmx` 3.8 GiB），堆外几百 MiB 就顶穿。容器感知由 JDK 10 的 JDK-8146115 引入、8u191 backport，且**默认开启**；显式用 `-XX:MaxRAMPercentage=70` 让堆占限额的 70%，留 25%~30% 给堆外——不要依赖各版本不同的默认值。堆外本身在涨则另查：Netty 的 Direct Buffer 未释放、线程数暴涨（`线程数 × Xss`）、Metaspace 元数据膨胀，分别见 [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md) 与 [CodeCache](/docs/CS/Java/JDK/JVM/CodeCache.md)。**验证**：`memory.peak` 稳定低于 limit 且 `oom_kill` 不再增长。

### Case 2: Periodic P99 Spikes with a Flat Memory Curve

**症状**：每隔几小时、或每次定时任务后 P99 尖刺，内存水位曲线却是平的——没有 OOM，也没有明显上涨。

**第一反应为何错**：水位平不代表分配路径没阻塞。`PSI memory` 的 `some` 和 `pgscan_direct` 记录的是**等待**，它们可以在水位完全正常时飙升。定时任务的本质往往是"短时间内集中分配或 fork"，正好撞上这一路径。

**判据顺序**：

```shell
# 1. 把尖刺时刻和内存等待对齐
cat /sys/fs/cgroup/<path>/memory.events      # high 计数是否在尖刺点增长
grep -E 'pgscan_direct|workingset_refault' /proc/vmstat   # 做差分，看增量

# 2. Redis：fork 相关（BGSAVE / BGREWRITEAOF 是经典触发源）
redis-cli INFO stats | grep latest_fork_usec
redis-cli INFO persistence | grep rdb_last_cow_size
grep AnonHugePages /proc/<pid>/smaps_rollup

# 3. Java：对齐 GC / safepoint
jstat -gcutil <pid> 1000
```

**根因与修复**：两条路径。一是 Redis 在 fork 后用写时复制生成快照，**THP 把 COW 粒度从 4 KiB 放大到 2 MiB**——繁忙实例里几次事件循环就能复制几乎整个进程的页，延迟和内存同时飙升；Redis 官方文档明确建议关闭 THP（`echo never > /sys/kernel/mm/transparent_hugepage/enabled`），Redis 7+ 另有进程级 `disable-thp`。二是定时批量分配触发 direct reclaim，分配线程自己去扫页，这时回到 `pgscan_direct` 那条线处理。**验证**：`latest_fork_usec` 下降、`pgscan_direct` 增量归零、P99 曲线平滑。

### Case 3: Plenty of Free Memory, Yet Every Request Is Slow

**症状**：`free -h` 显示还有十几 GiB，`MemAvailable` 也够，但接口普遍变慢，重启后短暂恢复。

**第一反应为何错**："内存够就不是内存问题"——这是全篇反复强调的误判。这里"够"的是**水位**，慢的是**工作集与限额的错位**：进程频繁访问的工作集超过了 cgroup 限额，`high` 节流让线程反复被拖住回收，被回收的页很快又被访问（`workingset_refault` 上涨），形成"够用但一直抖"。

**判据顺序**：

```shell
cat /sys/fs/cgroup/<path>/memory.pressure     # some 是否显著非零
cat /sys/fs/cgroup/<path>/memory.events       # high 是否持续增长
grep -E 'workingset_refault|pgscan_direct' /proc/vmstat   # 差分
numastat -p <pid>                              # 排除跨 node 访存（见 Numa 篇）
```

**根因与修复**：`high` 长期顶格 + `workingset_refault` 涨 = 限额小于真实工作集，此时该调高 `high` 或减小工作集，而不是"加整机内存"（整机内存根本不是约束）。NUMA 机器上还要排除 `numa_miss`——任务和数据不在同一 node，水位再高也慢。手段回看 [Container Memory](?id=container-memory-high-before-max) 与 [NUMA](?id=numa-and-zone_reclaim_mode) 两节。**验证**：PSI `some` 下降、`workingset_refault` 增量趋零。

### Case 4: Swap Storm After a "Swap Optimization"

**症状**：为了"防 OOM"给节点开了 swap 或调高了 `swappiness`，随后 `iowait` 飙到 30%+、磁盘 await 高企；监控看磁盘像瓶颈，换SSD 也没用。

**第一反应为何错**：`iowait` 高只说明 CPU 在等 I/O，不说明 I/O 来自应用。**swap 换入是 `si/so` 的唯一来源**——只要 `si` 非零，所有等待都可归因于内存，磁盘只是被动背锅。

**判据顺序**：

```shell
vmstat 1 5                                  # si/so 是否持续非零
cat /proc/sys/vm/swappiness
grep -E 'pswpin|pswpout|workingset_refault' /proc/vmstat
```

**根因与修复**：swap 一旦开始换入换出，工作集大于可用内存，`workingset_refault` 高说明换出去的页马上又被访问——这是抖动（thrashing），不是"内存优化"。修法：把 `swappiness` 调低（1~10，别调 0）让内核优先回收页缓存而非匿名页；容器里确认 `memory.swap.max` 是否放开了无限制 swap；有压缩需求的场景用 zswap / zram 而非磁盘 swap。完整机制见 [Swap](/docs/CS/OS/Linux/Swap.md)。**验证**：`si/so` 归零、`iowait` 回落。

### Case 5: A Slow Leak That a Restart Always Fixes

**症状**：服务运行几天后 RSS 单调爬升，重启立刻回到基线，于是运维加了定时重启——但内存曲线从锯齿变成持续爬升。

**第一反应为何错**："重启能恢复就不是泄漏"恰恰相反。泄漏的定义就是**对象仍可达、GC 或内核无法回收**；重启只是把地址空间清空，掩盖了根因。

**判据顺序**：

```shell
# 1. 单调上涨 vs 锯齿（锯齿 = 缓存正常回收）
watch -n 5 'ps -o pid,rss,vsz,comm -p <pid>'

# 2. 排共享页重复计数：看 PSS 和私有脏页
grep -E '^(Pss|Private_Dirty|Private_Clean):' /proc/<pid>/smaps_rollup

# 3. 分清 Java 堆内、堆外、内核 slab
jcmd <pid> GC.class_histogram                 # 堆内对象分布
sudo slabtop -o | head -30                    # SReclaimable 是否单调涨
```

**根因与修复**：三类根因对应三种动作——堆内泄漏看 heap dump 找可达链；堆外泄漏看 Netty Direct Buffer / JNI；`SReclaimable` 里 `dentry`/`inode` 单调涨则是内核侧，常见于 overlayfs 反复创建销毁挂载点，属于内核 slab 泄漏而非应用问题（见 Kernel Memory 节）。**验证**：修复后趋势线走平，而不是靠重启"回到基线"。

### Case 6: Memory Won't Drop After Traffic Subsides

**症状**：大促流量回落后 RSS 居高不下，被怀疑泄漏，但 `MemAvailable` 充足、`oom_kill` 为 0。

**第一反应为何错**：把"RSS 没降"等同于"内存没释放"。JVM 做完 GC 后对象已不可达，但**堆只是标记为可复用，不会主动把页还给内核**；glibc 的 malloc arena 在多线程下也会缓存空闲页。这些是"进程占着但系统可用"的内存，不是泄漏——`MemAvailable` 充足正是证据。

**判据顺序**：

```shell
# RSS 高但 available 充足 → 堆内空闲，不是泄漏
grep -E 'MemAvailable|Inactive\(file\)' /proc/meminfo
jcmd <pid> GC.heap_info                       # 堆内已用 vs 容量
grep -E '^(Pss|Private_Dirty):' /proc/<pid>/smaps_rollup

# 若确需把页还回内核（谨慎评估）
#   glibc: MALLOC_ARENA_MAX 限制 arena 数；malloc_trim 触发归还
#   JVM: 选用能在空闲时归还内存的 collector
```

**根因与修复**：先不要"修"——只要 `MemAvailable` 充足且 `workingset_refault` 不涨，RSS 不降是无害的。真要降低驻留（例如为了密度），手段是限制 malloc arena 数量、主动 `madvise(MADV_DONTNEED)`（见 Workload-Side Levers 节），或换用支持内存归还的 collector。**验证**：以"同负载下 `memory.peak` 下降"为目标，而非单纯追求 RSS 数字变小。

## Links

- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
- [性能优化：杠杆、默认值与实验闭环](/docs/CS/OS/Linux/Performance/Tuning.md)
- [内存管理知识地图](/docs/CS/OS/Linux/mm/README.md)
- [PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)
- [内存回收 Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md)
- [Swap 交换](/docs/CS/OS/Linux/Swap.md)
- [OOM killer](/docs/CS/OS/Linux/mm/oom.md)

## References

1. [Memory Pressure and the Story of the OOM — Brendan Gregg](https://www.brendangregg.com/blog/2017/05/memory-pressure-and-the-story-of-the-oom/)
2. [Linux Load Averages: Solving the Mystery — Brendan Gregg](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html)
3. [Memory Management — kernel.org documentation](https://www.kernel.org/doc/html/latest/mm/index.html)
4. [Pressure Stall Information — kernel.org documentation](https://www.kernel.org/doc/html/latest/accounting/psi.html)
5. [MemAvailable: An Estimation of Available Memory — kernel commit](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=34e431b0ae398fc54ea69ff85ec700722c9da7738)
6. [madvise(2) — Linux manual page](https://man7.org/linux/man-pages/man2/madvise.2.html)
7. [posix_fadvise(2) — Linux manual page](https://man7.org/linux/man-pages/man2/posix_fadvise.2.html)
8. [Transparent Huge Pages — kernel.org documentation](https://www.kernel.org/doc/html/latest/admin-guide/mm/transhuge.html)
9. [mm: disable zone_reclaim_mode by default — kernel commit](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4f9b16a64753d0bb607454347036dc997fd03b82)
10. [Java Improvements for Docker Containers — JDK 8u191 Release Notes](https://www.oracle.com/java/technologies/javase/8u191-relnotes.html)
11. [Redis latency troubleshooting — Redis documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
12. [Linux memory concepts — kernel.org documentation](https://www.kernel.org/doc/html/latest/admin-guide/mm/concepts.html)
