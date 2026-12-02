## Introduction

I/O 排查的第一课是**别只看 `%util`**。

`iostat` 的 `%util` 列是"设备至少有一个请求在处理的时间占比"。这个定义在机械硬盘时代还凑合，但对 NVMe **严重失真**：NVMe 内部有硬件队列，能并行处理成百上千个请求，所以 `%util` 常年 100% 却可能只跑在额定吞吐的 5% 上。判断 NVMe 是否饱和，要看 `await` 和 `aqu-sz`。

第二课是**分清"慢"和"排队"**。同样是 `await` 高，含义可能完全相反：

- 高 await + 高 aqu-sz + 高吞吐 → **排队**，设备被压满了，要减少负载或加设备；
- 高 await + 低 aqu-sz + 低吞吐 → **单请求就是慢**，设备本身有问题（坏道、降级、热降频、RAID rebuild）；
- 低 await + 高 `%util` → 设备很忙但跟得上，不是问题。

第三课是**确认 I/O 到底是谁发起的**。系统层面的 I/O 有时候根本不是应用的：swap 换入、脏页回写、日志落盘、备份任务，都能让磁盘看起来很忙。

## Where the Numbers Come From

`iostat` 的每个数字都来自 `/proc/diskstats`（等价于 `/sys/block/<dev>/stat`），而它由内核的 `part_stat_show()` 生成。v7.2 的实现：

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

## Links

- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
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
