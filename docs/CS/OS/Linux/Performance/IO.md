## Introduction

版本基线 **v7.2.7**。

I/O 排查的第一课是**别只看 `%util`**。

`iostat` 的 `%util` 列是"设备至少有一个请求在处理的时间占比"。这个定义在机械硬盘时代还凑合，但对 NVMe **严重失真**：NVMe 内部有硬件队列，能并行处理成百上千个请求，所以 `%util` 常年 100% 却可能只跑在额定吞吐的 5% 上。判断 NVMe 是否饱和，要看 `await` 和 `aqu-sz`。

第二课是**分清"慢"和"排队"**。同样是 `await` 高，含义可能完全相反：

- 高 await + 高 aqu-sz + 高吞吐 → **排队**，设备被压满了，要减少负载或加设备；
- 高 await + 低 aqu-sz + 低吞吐 → **单请求就是慢**，设备本身有问题（坏道、降级、热降频、RAID rebuild）；
- 低 await + 高 `%util` → 设备很忙但跟得上，不是问题。

第三课是**确认 I/O 到底是谁发起的**。系统层面的 I/O 有时候根本不是应用的：swap 换入、脏页回写、日志落盘、备份任务，都能让磁盘看起来很忙。

<div style="text-align: center;">

![一次 I/O 的延迟分解](../img/linux-perf-io-latency.svg)

</div>

<p style="text-align: center;">图 1. 一次 I/O 的延迟花在哪里：从系统调用到设备完成：上半部分是 buffered/fsync 的五站路径，下半部分给出 await/aqu-sz/%util 的判读口诀与写路径常见假象。</p>

## Where the Numbers Come From

`iostat` 的每个数字都来自 `/proc/diskstats`（等价于 `/sys/block/<dev>/stat`），而它由内核的 `part_stat_show()` 生成。v7.2.7 的实现：

```c
ssize_t part_stat_show(struct device *dev,
		       struct device_attribute *attr, char *buf)
{
	struct block_device *bdev = dev_to_bdev(dev);
	struct disk_stats stat;
	unsigned int inflight;

	inflight = bdev_count_inflight(bdev);
	if (inflight) {
		part_stat_lock();
		update_io_ticks(bdev, jiffies, true);
		part_stat_unlock();
	}
	part_stat_read_all(bdev, &stat);
	return sysfs_emit(buf,
		"%8lu %8lu %8llu %8u "
		"%8lu %8lu %8llu %8u "
		"%8u %8u %8u "
		"%8lu %8lu %8llu %8u "
		"%8lu %8u"
		"\n",
		stat.ios[STAT_READ],
		stat.merges[STAT_READ],
		(unsigned long long)stat.sectors[STAT_READ],
		(unsigned int)div_u64(stat.nsecs[STAT_READ], NSEC_PER_MSEC),
		stat.ios[STAT_WRITE],
		stat.merges[STAT_WRITE],
		(unsigned long long)stat.sectors[STAT_WRITE],
		(unsigned int)div_u64(stat.nsecs[STAT_WRITE], NSEC_PER_MSEC),
		inflight,
		jiffies_to_msecs(stat.io_ticks),
		(unsigned int)div_u64(stat.nsecs[STAT_READ] +
				      stat.nsecs[STAT_WRITE] +
				      stat.nsecs[STAT_DISCARD] +
				      stat.nsecs[STAT_FLUSH],
						NSEC_PER_MSEC),
		stat.ios[STAT_DISCARD],
		stat.merges[STAT_DISCARD],
		(unsigned long long)stat.sectors[STAT_DISCARD],
		(unsigned int)div_u64(stat.nsecs[STAT_DISCARD], NSEC_PER_MSEC),
		stat.ios[STAT_FLUSH],
		(unsigned int)div_u64(stat.nsecs[STAT_FLUSH], NSEC_PER_MSEC));
}
```

（`block/genhd.c`）

底层数据结构（`include/linux/part_stat.h`）：

```c
struct disk_stats {
	u64 nsecs[NR_STAT_GROUPS];
	unsigned long sectors[NR_STAT_GROUPS];
	unsigned long ios[NR_STAT_GROUPS];
	unsigned long merges[NR_STAT_GROUPS];
	unsigned long io_ticks;
	local_t in_flight[2];
};
```

三个关键点直接解释了 iostat 各列的语义：

1. **`nsecs[]` 是累计的服务时间**——`await` = Δnsecs / Δios，即"每个请求从发出到完成的平均耗时"，**包含排队时间**。
2. **`io_ticks` 是"设备不空闲"的时长**——`%util` = Δio_ticks / Δelapsed。注意它统计的是"至少一个请求在飞"的时间，**不是设备忙碌程度**。
3. **`in_flight[]` 是当前在飞请求数**——`aqu-sz` 是它的平均值。

因为 `nsecs` 是**累计值**，`await` 的正确算法是**先差分再相除**：

```
r_await = Δnsecs[READ] / Δios[READ]
```

而不是 `nsecs[READ] / ios[READ]`。sysstat 的 iostat 做的是前者。

## Reading iostat -x

```shell
iostat -x 1 5      # 扩展格式，每秒一次，5 次采样
iostat -xm 1       # 以 MB/s 为单位
iostat -x -t 5 720 > /var/log/iostat.log   # 带时间戳，存 1 小时
```

**注意：第一次输出是自开机以来的累计值，必须忽略。** 从第二行开始才是采样值。

字段解读：

| 字段 | 含义 | 判读 |
| --- | --- | --- |
| `r/s` `w/s` | 每秒读/写 IOPS | 对比设备额定 IOPS |
| `rkB/s` `wkB/s` | 吞吐 | 对比额定带宽 |
| `r_await` `w_await` | 平均延迟（ms），含排队 | **NVMe 上最可信的延迟指标** |
| `aqu-sz` | 平均队列深度 | 持续 > 1 说明在排队 |
| `rrqm/s` `wrqm/s` | 合并请求数 | 高说明顺序访问，磁盘友好 |
| `%util` | 至少一个请求在飞的时间占比 | **NVMe 上失真** |
| `r/s` 与 `rkB/s` 的比 | 平均请求大小 | 小 IOPS + 大吞吐 = 大块 I/O |

不同介质的参考阈值：

| 介质 | 关注 await | 关注 aqu-sz | `%util` 可信？ |
| --- | --- | --- | --- |
| 7200 RPM HDD | > 20 ms | > 1 | 是 |
| SATA SSD | > 10 ms | > 4 | 部分 |
| NVMe | > 1~2 ms | > 16 | **否** |

## Diagnosing the Disk

### Pattern 1: Queued and Saturated

**特征**：`await` 高、`aqu-sz` 高、吞吐接近额定值。

这是"负载超过设备能力"。处理方向是**减少 I/O 量**或**提升设备能力**：

```shell
# 1. 找谁在读写
sudo iotop -oPa
sudo pidstat -d 2

# 2. 看是什么文件
sudo lsof +D /var/lib/mysql 2>/dev/null
```

常见根因与对策：

| 根因 | 识别方法 | 对策 |
| --- | --- | --- |
| 数据库 buffer pool 太小 | 随机读 IOPS 极高 | 加内存 / 调 buffer pool |
| fsync 风暴 | `w_await` 尖峰与提交速率同步 | 批量提交、带写缓存的设备 |
| 同步日志 | 日志进程的写 IOPS 很高 | 改异步日志 / 换快设备 |
| 备份/cron | 延迟集中在固定时间窗 | `systemctl list-timers` 核对，迁期或 `ionice` |
| 文件系统接近满 | `df -h` > 85% | 清理（部分 FS 在高水位下分配变慢） |
| RAID rebuild | `/proc/mdstat` 显示 resync | 重建期间性能必然下降 |

### Pattern 2: Slow Device, Not Queueing

**特征**：`await` 高、`aqu-sz` 低、吞吐也低。

队列不深但每个请求都慢——**设备本身有问题**，加机器没用。

```shell
# 硬件健康
sudo smartctl -a /dev/sda | grep -Ei 'reallocated|pending|error|uncorrect'

# RAID 状态
cat /proc/mdstat

# 降速盘（SATA 链路降速、NVMe 温度墙）
sudo smartctl -a /dev/nvme0n1 | grep -Ei 'temperature|throttle'
dmesg | grep -i -E 'throttle|link down|reset'
```

NVMe 的温度墙（thermal throttling）会让吞吐断崖式下跌，`dmesg` 里能看到 `nvme` 的 throttling 记录。

### Pattern 3: The Disk Is Idle but Iowait Is High

**特征**：`iowait` 高，但 `iostat` 显示设备空闲。

这种情况**瓶颈不在本地磁盘**。可能的原因：

- **网络文件系统**（NFS/CIFS）——I/O 在等网络，不在等磁盘；
- **远程块设备**（云盘的 iSCSI / 块存储透传）；
- **块设备在等队列里的前一个请求**（设备层 OK，前端慢）。

```shell
# 确认有 NFS 挂载
mount | grep -E 'nfs|cifs'
```

这时去优化本地磁盘完全是白费力气。

### Pattern 4: Everything Is Slow Because of Memory

**特征**：`await` 高、`iowait` 高，但**应用自己的 I/O 很少**。

磁盘流量来自 swap：

```shell
vmstat 1 5     # 看 si / so
```

`si`/`so` 非零 → 磁盘在忙着换页，**不是应用 I/O**。这是内存问题的伪装，见 [Memory](/docs/CS/OS/Linux/Performance/Memory.md?id=cross-dimension-masquerading)。

## Process-Level Attribution

```shell
# 实时：iotop（需要 root）
sudo iotop -oPa        # -o 只显示有 I/O 的进程，-a 显示累计值，-P 显示进程名
sudo iotop -b -n 3 -o  # 批量模式，适合记录

# 采样：pidstat -d
pidstat -d 2           # kB_rd/s, kB_wr/s, iodelay
```

`pidstat -d` 的 **`iodelay`（I/O 延迟）是进程级的等待时间**——它告诉你**谁在被拖慢**，而不只是谁在读写。区分"罪魁祸首"和"受害者"：

- 写 IOPS 高的进程是**元凶**（制造负载）；
- iodelay 高但 IOPS 低的进程是**受害者**（被拖慢）。

两者常常不是同一个进程。数据库自己写的量不大，但被慢盘拖住响应——那么该优化的是盘，不是数据库。

## The Buffered vs Direct I/O Distinction

I/O 延迟的一半来自"数据根本没到磁盘"，因为**页缓存吸收了写**。

```shell
# 看脏页
grep -E '^(Dirty|Writeback):' /proc/meminfo

# 脏页比例控制
sysctl vm.dirty_ratio vm.dirty_background_ratio
sysctl vm.dirty_bytes vm.dirty_background_bytes
```

**buffered write 的延迟模型**：应用 `write()` → 数据进页缓存 → 返回（快）→ 内核后台回写 → 磁盘。应用感受到的"写延迟"取决于**回写何时发生**。当脏页超过 `dirty_ratio` 时，**写者自己会被阻塞**（进入平衡模式）——这时应用的写延迟会突然飙升。

**Direct I/O**（`O_DIRECT`）绕过页缓存，数据直达设备，延迟可预测，但失去了缓存合并与预读的好处。数据库的 `innodb_flush_log_at_trx_commit=0`、以及 `fio` 的 `direct=1` 都是这个思路。

判断应用走的是哪条路：

```shell
sudo strace -e trace=openat -p <pid> 2>&1 | grep -i O_DIRECT
# 或看 /proc/<pid>/io
cat /proc/<pid>/io
```

`/proc/<pid>/io` 的 `read_bytes` / `write_bytes` 是**真正落到块层的字节数**（绕过缓存的那部分），而 `rchar`/`wchar` 是应用视角的总量。两者的差值就是缓存吸收的量。

## Block Layer Tuning

```shell
# 当前调度器与队列深度
cat /sys/block/nvme0n1/queue/scheduler
cat /sys/block/nvme0n1/queue/nr_requests
cat /sys/block/nvme0n1/queue/read_ahead_kb

# 队列深度统计（需要 debugfs）
cat /sys/kernel/debug/block/nvme0n1/queue/stats
```

调度器选择的实际影响：

| 调度器 | 特点 | 适用 |
| --- | --- | --- |
| `none` | 直接下发，无排序 | NVMe 随机 IOPS 最大化 |
| `mq-deadline` | 带截止时间的合并排序 | 通用默认，兼顾延迟 |
| `bfq` / `cfq` | 公平调度，**尊重 `ionice`** | 需要 IO 优先级隔离时 |

**重要陷阱**：默认的 `none` / `mq-deadline` **不遵守 `ionice`**。所以"设了 `ionice -c3` 但备份任务还是把盘打满"是常见现象——需要 `bfq` 才生效，或者改用 cgroup 的 `io.max` / `io.weight`（cgroup v2）。

调参的顺序（代价递增）：

1. `read_ahead_kb` —— 顺序读调大，随机读别动（会浪费带宽）；
2. `nr_requests` —— 队列深度，影响并发；
3. `scheduler` —— 切换到 `bfq` 换取优先级支持；
4. 换设备。

## Filesystem-Level Check

```shell
# 空间与 inode
df -h
df -i

# 挂载选项
mount | grep ' / '
```

- **inode 用尽**（`df -i` 100%）会导致无法创建新文件，症状诡异（"磁盘还有空间但写不了"）；
- **ext4 的 `data=journal`** 模式下所有写都要先写 journal，延迟明显高于 `data=ordered`（默认）；
- **文件系统接近满**时，ext4/XFS 的分配延迟会上升（需要更多扫描找空闲块）。

## Direct I/O Benchmark

要区分"设备慢"还是"用法有问题"，用 `fio` 做基线测试：

```shell
# 顺序读基线（绕过缓存）
fio --name=seq-read --filename=/mnt/data/testfile \
    --rw=read --bs=1M --iodepth=32 --direct=1 --size=1G

# 4K 随机读（数据库场景）
fio --name=rand-read --filename=/mnt/data/testfile \
    --rw=randread --bs=4k --iodepth=32 --direct=1 --size=1G \
    --runtime=60 --time_based

# fsync 延迟（最容易被忽视的一项）
fio --name=fsync-test --filename=/mnt/data/testfile \
    --rw=write --bs=4k --size=1G --fdatasync=1
```

**`fdatasync` 那组测试尤其重要**——很多系统的顺序吞吐很好，但 4K 随机写 + fsync 的延迟极差（消费级 SSD vs 企业级 SSD 的差距主要在这里）。数据库的真实瓶颈几乎总是这个，而不是带宽。

## Modern I/O Optimization: Queue, io_uring and Filesystem

前面的 `Block Layer Tuning` 给的是最小必要检查；真正要动 I/O 性能时，按“队列 → 接口 → 文件系统”的顺序做，且每一层都要有基线。

### Queue and Scheduler in 7.2.7

- 通用块层默认队列深度是 `BLKDEV_DEFAULT_RQ = 128`；驱动可以通过 `set->queue_depth` 覆盖。例如 NVMe 用 `min(ctrl->sqsize, BLK_MQ_MAX_DEPTH - 1)`，所以不同设备读到的 `nr_requests` 可能不是 128。以 `/sys/block/<dev>/queue/nr_requests` 为准，不要盲调。
- 7.2.7 的默认调度器：单队列设备优先 `mq-deadline`，多队列设备默认 `none`；`bfq` 才支持按权重/`ionice` 做公平。`elevator=` 启动参数已废弃并会打印警告，改用 `/sys/block/<dev>/queue/scheduler`。
- `read_ahead_kb` 初始为 128 KiB（`VM_READAHEAD_PAGES`）。顺序读、大文件扫描可以评估调大；随机读、数据库小 I/O 应保持小值，避免预读浪费带宽与 cache。
- 多租户隔离优先用 cgroup v2：`io.max` 设字节/IOPS 上限，`io.weight` 设相对权重；比 `ionice` 作用范围更清晰，也比直接切全局调度器可回滚。

### Buffered vs Direct vs io_uring

三种路径不是“新一定胜旧”，而是适配不同负载：

| 路径 | 适合 | 代价 / 注意 |
| --- | --- | --- |
| buffered + `fdatasync` | 普通文件、能利用页缓存复用的读多写少 | 写延迟受脏页回写与 `fsync` 影响；`fsync` 频率决定持久化成本 |
| `O_DIRECT` | 数据库、自管理 cache、大块顺序 I/O | 缓冲区/偏移/长度需按逻辑块对齐；绕过 page cache，不会自动利用缓存 |
| `io_uring` | 高 IOPS、需要批量提交/完成、低 syscall 开销 | 编程模型更复杂；要理解 SQ/CQ、注册文件/缓冲、`IORING_SETUP_SQPOLL` 的内核线程与空闲退出行为 |

`io_uring` 的收益主要来自**摊销系统调用与提交/完成路径**，不是“绕过内核”：

- 批量提交多个读写、注册文件表与缓冲池，减少每次重查与拷贝；
- `IORING_SETUP_SQPOLL` 让内核线程轮询 SQ，适合低延迟高负载，但会占 CPU，空闲时按 `sq_thread_idle` 退出；
- `IORING_SETUP_DEFER_TASKRUN`（配合 `SINGLE_ISSUER`）把完成处理延后到任务自己进入内核时，减少 IPI/任务通知开销；
- 对少量同步读写，传统 `pread`/`pwrite` 往往更简单且差距很小——先有基线再上 io_uring。

`RWF_NOWAIT` 可探测页缓存是否命中（不等待回写），`RWF_HIPRI` 走 polled I/O（需设备支持）；它们适合自建存储引擎，不是通用开关。

### Filesystem and Durability Trade-offs

- **`noatime` / `relatime`**：读多写少的服务开启 `noatime` 可减少元数据写；`relatime` 是多数发行版默认，已能避免大部分 atime 更新。
- **ext4 的 `data=`**：默认 `data=ordered`（数据先于元数据提交，延迟较稳）；`data=journal` 把数据和元数据都写日志，写延迟明显上升；`data=writeback` 写性能最好但崩溃一致性更弱。生产环境不要为了一点写吞吐轻率改 `data=writeback`。
- **XFS**：分配组并行、延迟日志；大文件/高并发元数据是其强项。`nobarrier` 已由设备 flush 语义接管，不要照旧笔记设置。
- **预分配与碎片**：`fallocate()` 提前占块可减少写入时的分配延迟与碎片；数据库/日志文件建议按生命周期规划，不要依赖不断 append 让文件系统临时找块。
- **`fsync` 的真相**：应用级持久化通常需要 `write` → `fsync` → 原子 `rename` → `fsync(dir)`。要降低 `fsync` 成本，优先做**组提交**（多个事务合并成一次 `fsync`）或把多个小文件合并，而不是直接删掉 `fsync` 换“假快”。
- **页缓存提示**：大文件顺序扫描用 `posix_fadvise(POSIX_FADV_SEQUENTIAL)` 或 `DONTNEED` 读后释放；随机访问用 `POSIX_FADV_RANDOM` 关闭预读。应用的访问模式提示往往比调内核预读更精准。

通用杠杆顺序与实验方法（一次只改一个变量、同负载复测）见 [性能优化](/docs/CS/OS/Linux/Performance/Tuning.md)。

## Common Misjudgments

| 错误结论 | 实际情况 | 怎么区分 |
| --- | --- | --- |
| "%util 100%，盘满了" | NVMe 上 `%util` 失真 | 看 `await` + `aqu-sz` |
| "await 高，加个队列深度就好" | 可能是设备本身慢 | 高 await + 低 aqu-sz + 低吞吐 |
| "iowait 高，磁盘是瓶颈" | 可能是网络文件系统或 swap | `mount \| grep nfs`；`vmstat` 的 `si/so` |
| "磁盘忙是应用的问题" | 可能是备份/cron | `systemctl list-timers` |
| "iodelay 高的进程是元凶" | 它可能只是受害者 | 对比 kB_rd/s/kB_wr/s |
| "ionice 设了就生效了" | 默认调度器不认 | `cat /sys/block/*/queue/scheduler` |
| "写延迟高是磁盘慢" | buffered write 可能是页缓存/回写问题 | 看 `Dirty`/`Writeback` |
| "顺序吞吐达标就没事" | 4K 随机 + fsync 才是真瓶颈 | `fio --fdatasync=1` |

**反过来，I/O 问题也会伪装成其它维度**：脏页回写积压会让内存看起来紧张（`Dirty`/`Writeback` 高）；同步 compaction 卡在分配路径里会表现为"分配慢"（`compact_stall` 非零）；NFS 挂载的 I/O 等待会伪装成磁盘故障（本地盘完全空闲）。三者见 [Memory](/docs/CS/OS/Linux/Performance/Memory.md?id=cross-dimension-masquerading) 与上文 Pattern 3。

## Production Incident Patterns

前面各节给的是散点判据，线上故障给的是一条时间线——**症状先到，指标后到，且两者常常不属于同一维度**。下面六个场景按"症状 → 第一反应为何错 → 判据顺序 → 根因 → 修复与验证"展开。共同方法论只有一条：**先分清是排队、设备慢，还是压根不是本地盘的事，再谈调哪个参数**。

### Case 1: Throughput Is Fine but P99 Writes Stall

**症状**：`iostat` 显示吞吐、IOPS 都在额定范围内，但数据库的提交延迟 P99 周期性尖刺到几百毫秒，应用线程池被拖垮。

**第一反应为何错**："吞吐没满就不是磁盘问题"——**吞吐和 fsync 延迟是两条完全不同的路径**。顺序写可以轻松跑满带宽，但每次事务提交要等 `fdatasync` 把数据真正落到介质。消费级 SSD 的写缓存没有掉电保护，fsync 只能老老实实刷 NAND；队列里一旦夹了别的大块写，这次提交就排在后面。

**判据顺序**：

```shell
# 1. 先看写延迟分布，不看均值——均值会被大量快请求稀释
iostat -x 1 | awk '/nvme|sd/ {print $1, $10, $11}'   # w_await, aqu-sz

# 2. 复现：4K 随机写 + fdatasync，这才是数据库的真实负载
fio --name=fsync --filename=/mnt/data/testfile \
    --rw=randwrite --bs=4k --iodepth=1 --direct=1 \
    --fdatasync=1 --size=1G --runtime=60 --time_based

# 3. 对齐尖刺时刻和提交速率
pidstat -d 1                          # 谁的 w_await 在涨
cat /proc/<pid>/io                    # write_bytes 的增量节奏
```

**根因与修复**：三种常见根因。一是**提交太碎**——把多次小提交合成一次批量提交（数据库调大 group commit 窗口 / 应用攒批），减少 fsync 次数比提速单次有效得多。二是**盘选错了**——企业级 SSD 的电容保护写缓存能让 fsync 快速返回，这正是消费级与企业级的主要差距所在（见 Direct I/O Benchmark 节的 `fdatasync` 测试）。三是**写缓存策略**——确认是否用了 `O_DIRECT` 绕过页缓存，buffered write 的延迟取决于回写时机而非 `write()` 本身。**验证**：`fio --fdatasync=1` 的 P99 下降，且应用提交延迟曲线同步变平。

### Case 2: Cloud Disk Was Fast, Then Suddenly Crawled

**症状**：云上数据库或应用，白天跑得好好的，某个时段（常在持续高负载几十分钟后）突然掉速，`await` 从 1ms 涨到几十 ms，之后一直慢，重启实例短暂恢复又故态复萌。

**第一反应为何错**："盘坏了 / 该扩容了"——这是**突发积分耗尽**（burst credit exhaustion），设备没坏，是云厂商的计费机制。AWS gp2 这类卷的基线 IOPS 按容量算（3 IOPS/GiB），小卷基线很低，但初始有一桶突发积分（约 540 万，够 3000 IOPS 跑 30 分钟），积分耗尽后**回落到基线**——一个 100 GiB 的 gp2 卷突发时能到 3000 IOPS，耗尽后只剩 300 IOPS。重启之所以"恢复"，是因为某些实现会重置积分状态或负载暂停期间积分回充。

**判据顺序**：

```shell
# 1. 本地能确认的：吞吐是否断崖式掉到某个稳定地板值
iostat -xm 1 10                       # 看 wkB/s 是否卡在一个整数台阶

# 2. 云侧指标才是决定性证据（以 AWS 为例）
#    CloudWatch -> BurstBalance 是否触底 0
#    确认卷类型：gp2/st1/sc1 有突发积分；gp3 无突发、按配置恒定
aws cloudwatch get-metric-statistics \
    --namespace AWS/EBS --metric-name BurstBalance \
    --dimensions Name=VolumeId,Value=vol-xxxxxxxx --statistics Minimum
```

**根因与修复**：确认是突发积分后，方向是"让稳态性能覆盖需求"，不是"再等积分回充"。三条路：**换无突发机制的卷类型**（gp3 按配置恒定提供 IOPS，不依赖积分）；**扩容量**抬高基线（gp2 基线随 GiB 线性增长）；**加条带**（LVM 把多块卷条带化，吞吐和 IOPS 近似线性叠加）。带宽密集型负载还要区分 IOPS 墙和吞吐墙——gp2 单卷吞吐上限约 250 MB/s，gp3 可达 1000 MB/s。**验证**：`BurstBalance` 不再触底，`await` 在高负载下保持稳定，不再出现"跑一阵就掉"。

### Case 3: `ionice` Set but the Backup Still Saturates the Disk

**症状**：给夜间备份设了 `ionice -c3`（idle 级），期望它不干扰线上服务，结果备份一跑，线上 API 延迟照样翻倍。

**第一反应为何错**："`ionice` 设了就该生效"——**默认的 `none` / `mq-deadline` 调度器根本不认 `ionice`**。`ionice` 的优先级要靠支持按优先级调度的调度器（如 `bfq`）才能兑现，NVMe 上常见的 `none` 直接下发，没有优先级队列。另外 cgroup v2 的 `io.max` / `io.weight` 也有自己的生效条件。

**判据顺序**：

```shell
# 1. 当前调度器
cat /sys/block/nvme0n1/queue/scheduler   # 括号内带 [] 的是当前值
# 2. 谁在制造负载、谁被拖慢
sudo iotop -oPa
pidstat -d 1                             # iodelay 高的是受害者
# 3. cgroup 侧是否设了限额
cat /sys/fs/cgroup/<path>/io.max
cat /sys/fs/cgroup/<path>/io.stat        # rbytes/wbytes/rios/wios
```

**根因与修复**：两条路。要**优先级隔离**就切到 `bfq`（尊重 `ionice`），代价是 NVMe 上的极限 IOPS 会低于 `none`；要**硬限额**就用 cgroup v2 `io.max` 给备份组设 `rbps`/`wbps` 上限。注意两个坑：其一，`io.max` **只在设备繁忙时才有意义**，空闲时设了看不出效果；其二，cgroup v2 的 `io.stat` 只有 `rbytes/wbytes/rios/wios/dbytes/dios` 这些**累计流量字段，没有像 `cpu.stat` 那样的节流时间计数**——所以要判断限流是否生效，只能对 `io.stat` 做差分看流量是否被压到设定值，而不是找不存在的 `throttled_usec`。另外 buffered write 的回写是异步的，`io.max` 对它的约束效果有限（见 [Docker performance](/docs/CS/Container/Docker/performance.md)）。**验证**：备份运行时线上 `w_await` 不再抬升，`io.stat` 差分显示的流量与 `io.max` 设定吻合。

### Case 4: `iowait` Is High but the Local Disk Is Idle

**症状**：`top` 里 `%iowait` 长期 30%+，但 `iostat` 显示本地块设备几乎空闲、`await` 很低，换 SSD 毫无改善。

**第一反应为何错**："iowait 高 = 本地磁盘瓶颈"——`iowait` 只说明 CPU 在等 I/O 完成，不说明这 I/O 在等谁。这是**跨维度伪装**的经典：I/O 可能在等网络，而本地盘只是无辜的旁观者。

**判据顺序**：

```shell
# 1. 有没有网络文件系统挂载
mount | grep -E 'nfs|cifs|nfs4'
# 2. 是不是远程块设备（云盘 iSCSI / 块存储透传）
lsblk -d -o NAME,TRAN,MODEL              # TRAN 为 iscsi/nfs 等即远程
# 3. 确认本地盘确实空闲
iostat -x 1
# 4. 排除 swap（见 Case 5 与 Memory 篇）
vmstat 1 5                               # si/so
```

**根因与修复**：三类根因。**NFS/CIFS**——I/O 在等网络往返，该查网络延迟和 NFS 服务器，不是本地盘。**远程块设备**——云盘的 iSCSI 或块透传，`iostat` 看到的设备其实是远程的，延迟来自虚拟化层和网络，要看云厂商的卷指标（回到 Case 2）。**前端排队**——设备层 OK，但被更上层的锁或队列卡住。这时优化本地磁盘完全是白费力气。**验证**：把 I/O 路径定位到正确的那一层后，在该层测得的延迟与目标对齐。

### Case 5: Write Latency Spikes in Waves

**症状**：批量写入的应用（日志采集、数据导入）周期性卡一下，`write()` 延迟成波浪形——大部分很快，每隔一段时间一批请求突然阻塞几十到几百毫秒。

**第一反应为何错**："网络/磁盘抖动"——这更可能是 **buffered write 撞上脏页水位线**。buffered write 先进页缓存就返回（快），内核后台线程慢慢回写；当脏页涨到 `dirty_background_ratio`（默认 10%）后台开始刷，涨到 `dirty_ratio`（默认 20%）**写者自己被强制阻塞**去回写——这就是浪尖。两个比例的分母是"总可用内存（含空闲页与可回收页）"，不是物理总内存，所以大机器上的绝对阈值可能高得惊人。

**判据顺序**：

```shell
# 1. 看脏页水位随时间的变化
watch -n 1 'grep -E "^(Dirty|Writeback):" /proc/meminfo'
# 2. 确认当前阈值（注意 ratio 与 bytes 互斥，设了 bytes 则 ratio 读回 0）
sysctl vm.dirty_ratio vm.dirty_background_ratio \
       vm.dirty_bytes vm.dirty_background_bytes
# 3. 对齐阻塞时刻
pidstat -d 1                             # iodelay 的尖峰
```

**根因与修复**：把"大缓冲 + 突发回写"改成"平滑回写"。调低 `dirty_background_ratio`（或改用 `dirty_background_bytes` 设绝对值）让后台**更早、更持续**地刷，避免攒到 `dirty_ratio` 触发同步阻塞；关键是拉开 background 与 dirty 两个水位的差距。对延迟敏感的服务，更彻底的办法是用 `O_DIRECT` 或应用自己控制刷盘节奏（见 [PageCache](/docs/CS/OS/Linux/mm/PageCache.md)）。注意 `dirty_bytes` 与 `dirty_ratio` 互斥、且 `dirty_bytes` 最小值是两个页，别设成无效值。**验证**：`Dirty` 曲线走平不堆到水位线，`write()` 延迟的波浪消失。

### Case 6: "There Is Free Space but I Cannot Create a File"

**症状**：`df -h` 显示还有空间，应用却报 `No space left on device`，或创建文件/写日志莫名失败。

**第一反应为何错**："df 说有空间就是有空间"——`df -h` 看的是**块**，而创建文件还需要**inode**。inode 用尽（`df -i` 100%）时，块再有空也建不了新文件。另一个近亲是文件系统高水位下分配变慢——ext4/XFS 在接近满时找空闲块要扫更多元数据。

**判据顺序**：

```shell
# 1. 块和 inode 一起看
df -h
df -i
# 2. 哪个目录塞了海量小文件
sudo du -x --inodes -d 3 / 2>/dev/null | sort -rn | head -20
# 3. 挂载选项（data=journal 会显著抬高写延迟）
mount | grep ' / '
```

**根因与修复**：如果是 **inode 耗尽**，根因通常是海量小文件（缓存碎片、会话文件、未清理的临时文件）——清掉多余小文件，或重建文件系统时提高 inode 密度（inode 数在 mkfs 时定，事后改不了）。如果是**接近满导致分配慢**，清理到 85% 水位以下。顺带检查 `data=journal` 挂载模式——所有写先落 journal，延迟明显高于默认的 `data=ordered`，强一致性场景以外的服务可评估改回。这三类都不是"加磁盘"能解决的。**验证**：`df -i` 回落到健康区间，文件创建恢复，写延迟回到基线。

## Links

- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
- [性能优化：杠杆、默认值与实验闭环](/docs/CS/OS/Linux/Performance/Tuning.md)
- [块设备驱动 block](/docs/CS/OS/Linux/dev/block.md)
- [I/O 与多路复用](/docs/CS/OS/Linux/IO/README.md)
- [PageCache 页缓存](/docs/CS/OS/Linux/mm/PageCache.md)
- [PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)
- [Tools（命令速查）](/docs/CS/OS/Linux/Tools/Tools.md)

## References

1. [Disk Stats for Linux — Linux Documentation](https://www.kernel.org/doc/Documentation/iostats.txt)
2. [Diagnosing Disk I/O with iostat — sysadmin.lk](https://sysadmin.lk/blog/linux/diagnosing-disk-io-with-iostat)
3. [iostat 和 iotop：诊断 Linux 存储瓶颈](https://fdcservers.net/zh-hans/blog/iostat-and-iotop-diagnose-linux-storage-bottlenecks)
4. [ fio — Flexible I/O Tester](https://fio.readthedocs.io/)
5. [Block layer statistics — kernel.org documentation](https://www.kernel.org/doc/html/latest/block/stat.html)
6. [Documentation for /proc/sys/vm/ — kernel.org](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/vm.html)
7. [Amazon EBS General Purpose SSD (gp2/gp3) volumes — AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/general-purpose.html)
8. [Why is the burst balance for my Amazon EBS volume low? — AWS](https://aws.amazon.com/premiumsupport/knowledge-center/ebs-volume-burst-balance-low/)
9. [Control Group v2 — kernel.org documentation](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)
