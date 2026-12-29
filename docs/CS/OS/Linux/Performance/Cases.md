## Introduction

版本基线 **v7.2.7**。

这一篇是 [性能原理](/docs/CS/OS/Linux/Performance/Principles.md) 的配套案例集。四个分册各自已有分维度的案例，这里再挑 **八个跨维度核心场景 + 十一个进阶场景**，每个都按同一条路径展开：**症状 → 错误直觉 → 第一证据 → 内核机制 → 修复 → 复测**。文末的 **Cross-Subsystem Case Chains** 与 **Case-to-Subsystem Matrix** 再把这 19 个案例沿 I/O 与网络路径串到调度、内存、文件系统、块层、中断等子系统和分册。

> 说明：下文是用于训练排查思维的教学案例，数字只表示典型量级，不代表某次真实线上事故的统计结果；命令输出以 v7.2.7 的接口与语义为准，复现时以你机器上的实际读数为准。

<div style="text-align: center;">

![性能案例地图](../img/linux-perf-case-map.svg)

</div>

<p style="text-align: center;">图 1. 性能案例地图：同一个症状，不同的内核机制：先按症状找到最可能的一张卡，再用“先看”的证据确认维度，最后才读机制与改参数。</p>

贯穿全部案例的一条纪律是：**先用一个成本极低的证据确认维度，再决定要不要深入源码**。反过来，先怀疑某个内核参数、再去凑证据，几乎总会“证实”自己的偏见。

## Case 1: CPU 只用了 45%，却每 100ms 抖一次

### 症状

一个 8 核节点上的服务容器，`cpu.max` 设为 `200000 100000`（每 100ms 周期最多用 200ms CPU，即 2 核）。监控显示容器平均只用了 0.9 核（约 45% 额度），但 P99 延迟每 100ms 出现一次尖刺；扩容到 4 核额度后，平均利用率掉到 25%，尖刺仍在。

### 错误直觉

“CPU 利用率不到一半，说明 CPU 有余量，问题在别处。”——于是去查锁、下游、GC，唯独不查 CPU 配额。

### 第一证据

```shell
cat /sys/fs/cgroup/<service>/cpu.stat
# nr_periods / nr_throttled / throttled_usec 三个字段
```

如果 `nr_throttled` 与 `throttled_usec` 随 QPS 持续增长，而 `cpu.pressure` 的 `some` 在尖刺时刻同步抬升，就已经定位到 **CPU 配额节流**，不是 CPU 总量不足。再看 `cpu.stat` 的增量而不是累计值：累计值大可能只是历史很长，增量才能对应现在的负载。

### 内核机制

cgroup v2 的 `cpu.max` 是 CFS 带宽控制：每个 period 给 cgroup 发一笔 runtime 额度。容器内几十个线程在周期开头一起抢 CPU，额度很快耗尽，`throttle_cfs_rq()` 把整个 cfs_rq 节流；`__refill_cfs_bandwidth_runtime()` 在下个 period 补额度，`unthrottle_cfs_rq()` 再把任务放回 runqueue。

关键在于：**被节流的任务不在 runqueue 里，也不消耗 CPU，所以平均利用率很低；但请求从到达至完成跨过了整段节流窗口，所以尾延迟很高。** 周期长度 100ms 与尖刺周期一致，是最直观的指纹。

### 修复

1. 用压测或线上分位确定真实需要的 CPU 上限，放宽 `cpu.max` 的 quota，或直接取消硬上限、改用 `cpu.weight` 表达相对优先级（`cpu.weight` 只在争抢时生效，不会在空闲时卡你）。
2. 降低应用内并发与线程数：周期开头“抢跑”的线程越多，额度越容易瞬间打光。
3. 不要把 `cpu.max` 设成“平均使用量”，那是把平均值当成了上限；上限至少应覆盖突发与尾延迟所需。

### 复测与边界

复测看 `nr_throttled` 与 `throttled_usec` 的增量是否降到 0（或只在明确的超卖时段出现），同时看 P99 与业务吞吐；如果尖刺消失但整体 QPS 掉下来，说明之前只是把压力推后了，需要重新评估容量。放宽配额后 CPU 可能真的打满，此时瓶颈就转移为真正的 CPU 饱和，按正常路径继续排查。

## Case 2: load average 30，CPU 几乎空闲

### 症状

16 核机器 `uptime` 的 load average 升到 30 多，但 `top` 的 CPU 空闲率接近 95%，没有任何进程占 CPU；业务接口间歇性卡住数秒，监控上还出现“CPU 空闲但请求超时”。

### 错误直觉

“load 30 说明 CPU 不够，再加 16 个核。”——加完核 load 不变、请求照样卡，因为负载高的原因根本不在 CPU。

### 第一证据

```shell
ps -eo pid,stat,wchan:32,comm | awk '$2 ~ /D/'
cat /proc/<pid>/stack          # 需要权限
iostat -xz 1
```

`stat` 为 `D` 的进程、`wchan` 指向等待函数、`iostat` 的 `await` 明显升高，并且挂载点里有 NFS/iSCSI/块设备——这些证据指向**不可中断睡眠**。load average 还会把这批 D 状态任务计入，所以 `uptime` 上升，但 CPU 的 runnable 队列是空的。

### 内核机制

load average 统计的是“可运行任务 + 不可中断睡眠任务”的指数移动平均，不是“CPU 利用率”。`calc_global_load_tick()` 采样每核的 `nr_uninterruptible`，`calc_load_fold_active()` 把它们并入全局 load。一个等待远程存储响应的任务在 D 状态里越堆越多，load 就越高，而调度器根本不会把它放进 runqueue。

这也解释了两个现象：一是 load 下降得很慢（三个窗口分别约 1/5/15 分钟平滑），修好存储后 load 还会“挂”一会儿；二是 D 状态任务通常连 `SIGKILL` 都要等系统调用返回才能生效。

### 修复

1. 先恢复存储或网络：NFS 服务端、交换机、iSCSI 会话或云盘挂载是否异常；NFS 是否因为 `hard` 挂载无限重试。
2. 应用侧加超时、熔断与降级，避免请求线程在同步 I/O 上无限等待；把日志/数据目录迁到不阻塞的本地盘或高可用存储。
3. `soft` 挂载能换回可中断性，但换回的是 I/O 错误与数据一致性风险，生产环境要谨慎评估，不能当默认解法。

### 复测与边界

用 `ps` 看 D 状态任务数是否归零、`iostat` 的 `await` 是否回到基线；load average 要等衰减窗口过去再判断，不要修复后 1 分钟看 load 没降就以为无效。若 D 状态消失但 CPU 也升不起来、请求仍慢，再转 [CPU](/docs/CS/OS/Linux/Performance/CPU.md) 与 [IO](/docs/CS/OS/Linux/Performance/IO.md) 排查。

## Case 3: %sys 飙高，top 里找不到热进程

### 症状

16 核机器的某个服务延迟整体上升，`top` 里一个业务进程都没占多少 CPU，但 `%Cpu(s)` 的 `sy`（system）很高、`si`（softirq）偶发拉满；`ksoftirqd` 看起来也不忙，找不着“是谁”。

### 错误直觉

“`system` 高说明系统调用多，去抓那个调 `read/write` 最多的进程。”——结果 `strace` 抓不到热点，因为大量工作发生在软中断上下文，根本不属于某个用户进程。

### 第一证据

```shell
mpstat -P ALL 1
watch -n1 'grep NET_RX /proc/softirqs'
head -20 /proc/net/softnet_stat
ethtool -l eth0          # 网卡队列数
ethtool -x eth0          # RSS 间接表
```

典型现象：`mpstat` 显示只有 CPU 0 的 `%soft` 接近 100%，其余核空闲；`/proc/softirqs` 的 `NET_RX` 增量集中在 CPU 0；`softnet_stat` 第三列（`time_squeeze`）或第二列（`dropped`）增长。

> v7.2.7 的 `softnet_stat` 列顺序与老文章不同：前面依次是 `processed`、`dropped`、`time_squeeze`，中间有若干保留列恒为 0，后面才是 `received_rps`、`flow_limit_count`、队列长度与 CPU 编号。不要按老博客的“第 4 列是 drop”去读。

### 内核机制

收包路径：网卡硬中断 → 驱动 `napi_schedule()` → `NET_RX_SOFTIRQ` 的 `net_rx_action()` → 逐个 NAPI 实例 `napi_poll()` 收包。`net_rx_action()` 受两个闸门限制：

- 全局 `netdev_budget = 300`，每个 poll 实例每次最多处理 `weight` 个包（常见 `dev_rx_weight = 64`）；
- 时间上限由 `netdev_budget_usecs = 2 * USEC_PER_SEC / HZ` 决定（HZ=1000 约 2ms，HZ=250 约 8ms）。

预算或时间一到，`net_rx_action()` 递增 `time_squeeze`，把剩下的 NAPI 实例重新挂起并再次触发软中断。**软中断上下文没有对应的用户进程，`top` 的进程列表当然找不到热点。** 如果网卡只有一个队列、所有中断都绑在 CPU 0，包量稍微上来就会单核打满。

### 修复

1. 启用网卡多队列与 RSS（`ethtool -L` 看队列数，`ethtool -X` 看哈希分发），让不同流分散到不同 CPU 的收包队列。
2. 调整中断亲和性：把队列中断分到不同核，避免与业务热线程抢同一个核；NUMA 机器上尽量让网卡中断落在网卡所在 node。
3. 单队列网卡可用 RPS 把软中断分发到其他核（`/sys/class/net/eth0/queues/rx-*/rps_cpus`），配合 RFS 让包落回消费它的 CPU；发送侧对应 XPS。
4. 不要把调大 `netdev_budget` 当首选：它能把一轮处理时间拉长，但只是把 CPU 时间从业务线程挪给收包，峰值过高时还会放大延迟。

### 复测与边界

复测看 `mpstat` 的 `%soft` 是否均匀、`time_squeeze`/`dropped` 增量是否回到 0、业务 P99 是否回落。注意调整中断亲和或 RPS 后，缓存局部性可能变化（包被送到非消费 CPU，TCP 层要跨核排队），必须用真实业务流量复测而不是只看 `softirq` 曲线。

## Case 4: 核数翻倍，吞吐却不再增长

### 症状

一个无状态计算服务从 8 核扩到 16 核，QPS 只涨了 8%，CPU 总利用率约 40%，P99 反而变差。压测时 `wrk` 并发翻倍，吞吐依然不动。

### 错误直觉

“还是 CPU 不够，上 32 核。”——但 CPU 40% 且没有 runqueue 排队，说明不是核数问题，而是工作里有**必须串行的部分**或者**共享写导致的缓存一致性开销**。

### 第一证据

```shell
perf c2c record -ag -- sleep 10
perf c2c report --stdio
perf top -g
perf lock contend
pidstat -tu -w 1
```

若 `perf c2c` 的 HITM（Hit Modified）集中在两个业务结构体字段、且它们恰好位于同一 cache line；或 `perf top` 的热点是 `queued_spin_lock_slowpath`、`__mutex_lock`、全局分配器/引用计数，则分别对应伪共享与串行化两类真因。`perf c2c` 依赖硬件支持，云上被禁用时退回到“看热点函数 + 代码审计 + 逐字段对齐实验”。

### 内核机制

**伪共享**：两个核各自频繁写同一个 64 字节 cache line 里的不同变量。每次写都要先把该 line 以 Modified 状态拿到本地，另一个核的写又要把 line 抢走；硬件一直在核间搬运缓存行，指令没少执行，但 `cycles` 大涨。这不是内核“调度不好”，是内存一致性协议的正常代价。

**串行段**：单个全局锁、单线程日志提交、单队列、共享原子计数器都让并行部分受限于 Amdahl 定律：可并行比例 90% 时，整体加速比上限只有 10 倍。扩核只缩短并行部分，串行部分在总时间里占比越来越高，于是“加核不涨”。

### 修复

1. 伪共享：把高频写字段按 cache line 对齐/填充（`alignas(64)` 或内核的 `____cacheline_aligned`），或改为 per-CPU/per-thread 计数、批量汇总；只读数据初始化后不要再写，方便共享缓存行保持 Shared 状态。
2. 串行段：锁分段/分片（按 key 哈希到 N 个锁）、per-CPU 缓存、组提交（group commit）把多次 fsync 合并；减少全局原子操作。
3. 先用 `perf c2c`/`perf lock` 确认是“谁和谁在抢”，再改数据结构；盲目加 padding 会把内存占用放大数倍。

### 复测与边界

复测看 `cycles/op`、`instructions/op`、HITM 计数与吞吐随核数的曲线；如果 HITM 降下来但吞吐仍不涨，继续排查下一个串行点。注意为对齐引入的填充会增加内存与带宽压力，在内存敏感场景要权衡。

## Case 5: fsync 延迟呈周期性尖刺

### 症状

日志服务单条 `fdatasync` 的 P99 正常只有几百微秒，但每隔几秒出现一次 20–50ms 的尖刺；同时刻同盘上的吞吐任务把磁盘 `%util` 打满。业务代码没变，磁盘型号也没换。

### 错误直觉

“磁盘坏了/IOPS 不够，换更快的 NVMe。”——换完之后尖刺变短，但周期性仍在，因为有另一股流量在按节拍把队列灌满。

### 第一证据

```shell
grep -E 'Dirty|Writeback' /proc/meminfo
vmstat 1
iostat -xz 1
cat /proc/sys/vm/dirty_background_ratio /proc/sys/vm/dirty_ratio
cat /proc/sys/vm/dirty_background_bytes /proc/sys/vm/dirty_bytes
cat /proc/sys/vm/dirty_writeback_centisecs /proc/sys/vm/dirty_expire_centisecs
```

如果 `Dirty` 在尖刺前持续爬升、`vmstat` 的 `bo` 在尖刺时集中爆发，并且日志与批量数据在同一块盘，就能把“日志慢”改写成“回写突发把日志 I/O 挤到队尾”。

### 内核机制

写路径先写页缓存、标脏，回写线程周期醒来刷脏页。7.2.7 的相关默认值：

- `dirty_background_ratio = 10`：脏页占比超过它，后台 flusher 开始回写；
- `dirty_ratio = 20`：超过后写者会在 `balance_dirty_pages()` 里被节流，写系统调用本身变慢；
- `dirty_writeback_centisecs = 500`（5 秒）：flusher 唤醒周期；
- `dirty_expire_centisecs = 3000`（30 秒）：脏页最迟可停留时间。

当批量写把 `Dirty` 堆起来，flusher 按周期集中回写，设备队列在瞬间被写满；此时日志线程的 `fsync` 排在同一队列后面，尾延迟就出现波浪形尖刺。`dirty_background_bytes`/`dirty_bytes` 与 ratio 两套阈值互斥，配了 bytes 后 ratio 就不再生效，排查时两套都要读。

### 修复

1. **物理隔离**：日志盘与批量数据盘分开，或者给日志独立的 writeback 节奏；这是最确定、最不需要赌参数的方案。
2. **削峰**：按设备的持续写带宽估算可承受脏页量，设 `dirty_background_bytes`/`dirty_bytes` 把回写提前，让脏页平滑排出去；同时用 `dirty_writeback_centisecs` 缩短检查周期。值不是越小越好，太小会让小写入频繁落盘、整体吞吐下降。
3. **合并写**：日志改成组提交，减少每条记录一次 `fsync`，把多个等待者合并成一次提交，摊薄屏障与队列成本。
4. 设备本身支持掉电保护的写缓存时，确认文件系统 barrier 语义与业务可接受的持久性等级，不要为了延迟关掉不该关的屏障。

### 复测与边界

用 `fio --rw=randwrite --fsync=1` 单独测日志负载，再叠加同盘批量写，比较前后 `fsync` P99 与 `Dirty` 曲线。若尖刺完全消失但整体吞吐下降，可能是脏页阈值压得太低、把顺序写打碎成小 I/O；要在“尾延迟”和“总吞吐”之间按业务目标取舍。

## Case 6: 容器 OOMKilled，宿主机内存却很充足

### 症状

Kubernetes 不断重启一个容器，`kubectl describe` 显示 `OOMKilled`，但宿主机 `free -h` 还有几十 GB，节点也没触发全局 OOM；容器内进程 RSS 看起来只有 400MiB，而 limit 是 512MiB。

### 错误直觉

“宿主机内存足够，怎么会 OOM？是内核记账有 bug。”——容器 OOM 看的是 **cgroup 的限额**，不是宿主机总空闲。

### 第一证据

```shell
cat /sys/fs/cgroup/<container>/memory.max
cat /sys/fs/cgroup/<container>/memory.current
cat /sys/fs/cgroup/<container>/memory.peak
cat /sys/fs/cgroup/<container>/memory.events
grep -E 'anon|file|kernel|slab|sock' /sys/fs/cgroup/<container>/memory.stat
```

`memory.events` 里 `oom_kill` 递增、`memory.peak` 顶到 `memory.max`（或 `memory.high` 的 `high` 事件大量出现）就能确认是 memcg 限额触发。`RSS` 只统计了匿名页和部分映射页，**cgroup 的 `memory.current` 还包括该容器产生的 page cache、内核栈、slab、socket 缓冲等**；容器读文件产生的大量 page cache 也会记在它头上。

### 内核机制

任务申请内存时走 `try_charge_memcg()` 计费。超过 `memory.max` 后先尝试回收（`try_to_free_mem_cgroup_pages()`），能回收的文件页会被丢掉；如果匿名页、mlock、共享内存等不可回收部分仍降不下来，就进入 `mem_cgroup_out_of_memory()`，在容器内选一个进程杀掉。宿主机的 `MemAvailable` 再大也救不了它，因为计费域是 memcg 而不是全局。

`memory.high` 是软限：超过后内核会节流分配并优先回收该 cgroup，而不是直接杀进程。它是比 `memory.max` 更温和的“缓冲带”；但没有配置 `high` 时，工作集增长会直接撞上硬限。

### 修复

1. 用 `memory.peak` 和压测确定真实工作集（匿名页 + 热页缓存 + 运行时/线程栈/连接缓冲开销），再设 `memory.max`，不要拿“进程 RSS 平均值 × 1.2”拍脑袋。
2. 设 `memory.high` 略低于 `memory.max`，让内存在触顶前先被节流和回收，给监控与降级留窗口。
3. 对齐运行时内存上限：Go 的 `GOMEMLIMIT`、JVM 的 `-Xmx`/`MaxRAMPercentage`、连接池与协程栈上限都要低于容器 limit，别让运行时以为“我还有整台机器的内存”。
4. 如果容器里有多进程且希望整组一起退出而不是随机杀一个，评估 `memory.oom.group` 的语义；但这只是失败时的收尾方式，不是防 OOM 的手段。

### 复测与边界

复测看长稳压测期间 `memory.events` 的 `oom_kill` 保持 0、`high` 事件可控，`memory.current` 峰值低于 `memory.max` 且留有 10%–20% 余量。注意把 limit 调大后压力会回到节点层，必须同时看节点 `MemAvailable` 与 PSI memory，避免把容器 OOM 换成节点全局 OOM。

## Case 7: 单流吞吐上不去，加带宽也没用

### 症状

两台机器之间是 10Gbps 链路，单条 TCP 流用 `iperf3` 只能跑到 1–2Gbps；升级到 25Gbps 后单流吞吐几乎不变，但多开几条流能跑满。业务侧偶尔还出现“发送端明明在发，接收端吞吐很低”的情况。

### 错误直觉

“带宽不够/网卡不行。”——带宽是共享管道，单流吞吐还受 **BDP、拥塞窗口、接收缓冲、应用消费速度** 限制。

### 第一证据

```shell
ss -tinm 'sport = :443'
# 看 Recv-Q、Send-Q、rcv_space、rcv_ssthresh、cwnd、rtt、pacing_rate
nstat -az TcpExtTCPRcvQDrop TcpExtTCPBacklogDrop 2>/dev/null
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem net.core.rmem_max net.core.wmem_max
```

分两种指纹：

- **窗口受限**：`Recv-Q` 基本为空，但 `rcv_space` 远小于 BDP，`cwnd` 被接收窗口卡住；接收端窗口通告无法覆盖一个 RTT 的在途数据。按公式 `BDP = 带宽 × RTT` 估算：10Gbps × 50ms ≈ 62.5MB，而默认自动调优上限远小于此，单流自然跑不满。
- **应用消费受限**：`Recv-Q` 长期接近缓冲上限，接收窗口被压到很小甚至零窗口；发送端被流控，吞吐受限于应用 `read` 的速度。此时加带宽毫无作用。

### 内核机制

接收端：`tcp_v4_rcv()` 收到段后调用 `tcp_try_rmem_schedule()`；当 `sk_rmem_alloc` 超过 `sk_rcvbuf` 或 `sk_rmem_schedule()` 失败时，`tcp_prune_queue()` 先 `tcp_clamp_window()` 缩窗口、再整理/丢弃乱序队列，应用读得慢，窗口就越来越小。**接收窗口是端到端反压，不是网络设备参数。**

自动调优由 `tcp_rmem` / `tcp_wmem` 三元组控制（min/default/max）：`tcp_rcvbuf_grow()` 在每次应用读取后按 RTT 与接收速率扩展 `sk_rcvbuf`，但扩展上限是 `tcp_rmem[2]`（7.2.7 初始化时取 `max(128KiB, min(32MiB, 空闲缓冲页/128))`，即启动时按可用内存的 1/128 估算再封顶），且应用一旦手动 `setsockopt(SO_RCVBUF)` 置了 `SOCK_RCVBUF_LOCK`，自动调优直接返回、不再生效。发送侧同理看 `tcp_wmem[2]`（初始化时取 `max(64KiB, min(4MiB, 空闲缓冲页/128))`）。`net.core.rmem_max`/`wmem_max`（默认 4 MiB）主要限制手动 `setsockopt` 能设到多大，并参与初始窗口缩放估计；**自动调优真正的天花板是 `tcp_rmem[2]`/`tcp_wmem[2]`**，不要把两者混为一谈。

发送端还有 TSQ：`tcp_small_queue_check()` 把每条流在 qdisc/网卡里的未确认字节限制在 `max(2*truesize, pacing_rate >> pacing_shift)` 并受 `tcp_limit_output_bytes` 截断。它防止单流把队列灌满造成 bufferbloat，也意味着发送端不能靠“无限堆包”提高单流吞吐。

### 修复

1. 先分清窗口受限还是消费受限：`Recv-Q` 空且窗口小 → 调窗口/加并行；`Recv-Q` 满 → 先让应用读得更快（并发读、减少拷贝、`splice`、`io_uring` 批量收）。
2. 窗口受限且链路有足够 BDP 时，按 BDP 与并发连接数上调 `tcp_rmem`/`tcp_wmem` 的最大值，并移除应用里不必要的 `SO_RCVBUF`/`SO_SNDBUF` 硬编码；如果确实要手动设置 socket 缓冲，再用 `rmem_max`/`wmem_max` 放宽手动上限。不要只改 `rmem_max` 却不动 `tcp_rmem`，那样自动调优的天花板仍然没变。
3. 单流受拥塞控制/丢包限制时，再考虑 BBR、pacing、fq，以及排查链路丢包与 RTT；多条流能跑满说明总带宽没问题，单流瓶颈在端主机或协议参数。
4. 不要对几万条空闲连接盲目开大 buffer：内存会按连接数乘起来，先算内存账。

### 复测与边界

复测看 `ss` 的 `cwnd`/窗口是否随 RTT 增长、`Recv-Q` 是否不再长期顶满，以及真实业务 P99 与吞吐；内存侧同步看 `ss -m` 的 socket 内存总量和 PSI memory。调大缓冲只是把“窗口”从瓶颈列表里划掉，如果应用消费速度不变，瓶颈会转移到应用或 CPU。

## Case 8: 打开观测后服务反而更慢

### 症状

为了定位一个偶发慢请求，工程师在生产机器上给高频函数（比如 `tcp_sendmsg`、`schedule`）挂了 kprobe 的 `bpftrace` 脚本，并同时开了 `perf record -F 9999`。观测窗口内 QPS 下降约两成，P99 翻倍；关掉脚本后恢复，但没人能说清到底是“脚本抓到了问题”还是“脚本制造了问题”。

### 错误直觉

“观测工具只读，不应该改变性能；变慢说明业务本来就在退化。”——探针不是免费的，只是成本高低不同。

### 第一证据

1. **A/B 对照**：同一压测负载，先关探针跑 3 轮记录 QPS/P99/CPU，再开探针跑 3 轮；差异超出噪声就说明观测改变了系统。
2. **命中频率**：`bpftrace` 脚本里加 `@hits[comm] = count()`，看目标函数每秒被命中多少次；每秒百万次的热路径挂 kprobe，开销必然显著。
3. **采样配置**：`perf record -F` 的频率是多少；`sysctl kernel.perf_event_max_sample_rate` 与 `/proc/sys/kernel/perf_event_max_sample_rate` 是否被改过；`perf report` 是否提示丢失样本。

### 内核机制

- **perf 采样**：PMU 计数器溢出触发 NMI，`x86_pmu_handle_irq()` 遍历活跃事件并调用 `perf_event_overflow()`，样本写入 ring buffer。频率越高，NMI 越密，且采样点会有 skid（记录到的 IP 并不是真正触发溢出的指令）。7.2.7 的默认全局上限 `perf_event_max_sample_rate = 100000`，即便没到上限，高频 NMI 本身也会抢走业务 cycles。
- **kprobe**：`register_kprobe()` 把目标指令替换成 `int3`；命中时 CPU 触发 debug 异常，进入 `kprobe_int3_handler()` 执行 handler、单步原指令、恢复现场。每次命中都多走一次异常路径，命中越多、函数越热，开销越大。
- **ftrace / fentry / BPF trampoline**：`ftrace_caller` 通过编译期保留的调用点进入（未启用时是 nop），开销通常低于 kprobe；仍按命中次数线性增长，事件过滤和 ring buffer 写入也要算。
- **聚合位置**：在用户态逐事件接收（比如 `perf script`、每事件打印）比内核内聚合（BPF map、perf 计数）贵得多，还容易触发 ring buffer 溢出丢样本。

### 修复

1. **能计数就不采样，能聚合就不逐事件**：统计某函数调用次数用 `perf stat`/kprobe 计数或 BPF map 聚合；定位 CPU 热点才用采样，并把频率降到业务可承受的范围（例如 CPU profile 从 9999 降到 99–199 Hz）。
2. **优先低开销探针**：能用 tracepoint、fentry、BPF trampoline 的，不用 kprobe；能在内核里按 PID/cgroup/条件过滤的，不要把全量事件送到用户态。
3. **控制作用域与时长**：只对目标容器/PID 挂探针，设自动超时卸载；不要在生产高峰对 `schedule`、`tcp_sendmsg`、`kmalloc` 这类每秒百万次的热函数做逐次打印。
4. **配额与丢失可见**：给 BPF map 设上限、监控 ring buffer 丢失计数；把“观测自身开销”纳入变更评审和复测。

### 复测与边界

复测用同一负载做 A/B：探针开启后 QPS/P99 回到噪声范围内，同时探针仍能回答它要回答的问题（命中次数、分布或调用栈），才算合格。若业务确实存在只有在高采样下才抓得到的瞬时问题，改用低比例采样 + 触发式抓取（例如慢请求条件触发栈采样），而不是长期全量挂载。

## Advanced Cases

下面六个案例更贴近“资源没用满、系统却慢”或“参数看起来对、机制却不是那回事”的现场；它们分别落在内存碎片、页缓存回收、io_uring 轮询、NUMA、连接跟踪和端口耗尽上，和前面八个案例共享同一套排查纪律。

## Case 9: 内存增长时 P99 周期性尖刺：THP 与直接压缩

### 症状

一个内存型服务在堆/映射增长期间，P99 每隔一段时间出现 30–100ms 尖刺，CPU 利用率不高、磁盘也不忙；GC 日志里没有对应停顿，监控上 `MemAvailable` 看起来还够。

### 错误直觉

“不是 GC 就是磁盘，反正不是内存不够。”——忽略了“高阶连续页不足”会触发**同步内存压缩**。

### 第一证据

```shell
grep -E 'compact_stall|compact_fail|thp_fault' /proc/vmstat
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/defrag
cat /proc/pressure/memory
perf top -g   # 看热点是否落在 compact_zone / migrate_pages
```

若 `compact_stall`、`thp_fault_fallback` 的增量与业务尖刺同步，`PSI memory` 的 `some` 也同步抬升，而 `pgscan_direct` 不明显，问题更可能在高阶分配的**直接压缩**，不是普通回收。`perf` 热点落在 `compact_zone()`、`migrate_pages()`、`folio_migrate_mapping()` 等函数时基本可以确认。

### 内核机制

THP（透明大页）常用 2MiB 页，对应 order-9 分配。`__alloc_pages_slowpath()` 对 `order > PAGE_ALLOC_COSTLY_ORDER`（3）的分配会置 `compact_first = true`，先走 `__alloc_pages_direct_compact()` → `compact_zone_order()` → `compact_zone()`，把可迁移页搬走来拼出连续块。压缩要隔离页、锁页、复制内容、更新页表，耗时可能到毫秒甚至几十毫秒；只要这轮压缩不是 skipped/deferred，就记一次 `compact_stall`。

`/sys/kernel/mm/transparent_hugepage/defrag` 决定应用缺页时愿不愿意同步等压缩（v7.2.7 文档列出的模式）：

- `always`：THP 分配失败时直接回收并同步压缩，直到拿到 THP；适合虚拟机等愿意用启动延迟换大页的场景；
- `defer`：只唤醒 kswapd/kcompactd 后台回收压缩，由 khugepaged 稍后安装；
- `defer+madvise`：对 `MADV_HUGEPAGE` 区域同步，其余区域后台处理；
- `madvise`：只对显式 `MADV_HUGEPAGE` 区域直接回收/压缩（文档标注为默认行为）；
- `never`：不主动做，但 `MADV_COLLAPSE` 仍可显式触发。

### 修复

1. 对延迟敏感、且没有明显 TLB 瓶颈的服务，缩小 THP 范围：只对确实受益的大块内存用 `madvise(MADV_HUGEPAGE)`，把全局模式调成 `madvise` 或 `defer+madvise`；对延迟极敏感的小对象甚至可 `MADV_NOHUGEPAGE`。
2. 在空闲时预分配/预热大页，或改用显式 hugetlb（`vm.nr_hugepages`）把分配成本从请求路径前移；这会牺牲灵活性和部分内存。
3. 降低高阶分配频率：对象池、分块复用、减少频繁 `mmap`/大数组扩张；如果碎片来自长期运行，安排低峰期维护/重启比在线硬调更可控。
4. 不要用 `drop_caches` 或盲目调 `min_free_kbytes` 来“治”压缩尖刺：它可能短暂释放页，却增加后续重读与碎片。

### 复测与边界

复测看 `compact_stall` 与 `thp_fault_fallback` 增量是否下降、业务 P99 尖刺是否消失；同时看吞吐与 TLB miss。关掉 THP 可能让 TLB miss 增加、吞吐下降，所以要用业务指标验证，而不是只看“尖刺没了”。

## Case 10: 内存还有、缓存却在反复 miss：Refault 与工作集

### 症状

一个有大量文件读取/本地缓存的服务，`MemAvailable` 看起来有空间，但 P99 周期性抖动，磁盘读 I/O 时不时抬升；`Cached` 不涨，`page cache` 命中率下降，业务却找不到“内存不够”的证据。

### 错误直觉

“内存还有，肯定不是内存问题；读盘慢就换盘。”——问题不在总量，而在**工作集反复被回收、再读又触发 refault**。

### 第一证据

```shell
grep -E 'workingset_(refault|activate)' /proc/vmstat
cat /proc/pressure/memory
cat /sys/kernel/mm/lru_gen/enabled     # MGLRU 是否启用
cat /sys/fs/cgroup/<service>/memory.stat
```

`workingset_refault_file`、`workingset_activate_file` 的增量与读 I/O、P99 抖动同步，说明刚被回收的文件页又被访问；若 memcg 的 `memory.high`/`memory.max` 接近上限，先怀疑容器内的页缓存被优先回收，而不是宿主机总内存不足。

### 内核机制

文件页读入后进入页缓存，回收时若被 evict，会留下 shadow entry 记录它离开 LRU 时的顺序信息。再次访问触发缺页，`workingset_refault()` 用 shadow entry 算 **refault distance**（工作集再次访问前要经过多少页回收），判断这是否属于“工作集应当被保护”的情况；如果内核启用了多代 LRU，`workingset_refault()` 一进来就转到 `lru_gen_refault()`，由代际/tier 统计决定是否激活。对应全局计数器是 `workingset_refault_file` / `workingset_activate_file`（匿名页为 `_anon`）。

它不是“缓存命中率低”的普通统计，而是“刚被赶走又回来”的强信号：**工作集 > 可用缓存预算**，或者 memcg 限额把页缓存压得比实际工作集还小。此时继续加并发会让 refault 更频繁，形成“读盘→回收→再读盘”的抖动循环。

### 修复

1. 先算出真实工作集（常用数据集大小 × 访问占比 + 热文件集），再为容器设足够的 `memory.max`，或给缓存单独拆服务/拆 cgroup，让页缓存有稳定预算。
2. 用 `memory.stat` 区分 `anon`、`file`、`kernel` 的占用；`memory.high` 若设得离工作集太近，会持续触发回收，应该留出“热页 + 缓冲”的余量。
3. 应用侧减少一次性扫描：用 `posix_fadvise(POSIX_FADV_DONTNEED)`/顺序读提示避免把热缓存冲掉；对必须常驻的热数据，考虑更紧凑的数据结构或独立缓存层，而不是靠“总内存大”兜底。
4. MGLRU 可作为对比项：在 `/sys/kernel/mm/lru_gen/enabled` 确认当前实现后，再评估两种 LRU 在该工作集下的差异；不要把它当成替代容量规划的手段。

### 复测与边界

复测看 `workingset_refault_file` 增量、读 I/O 次数、P99 是否一起下降；内存侧看 `memory.current` 峰值是否留有余量、PSI memory 是否回落。把缓存预算开大后要同步看节点内存，避免把容器内的 refault 转移成节点 OOM。

## Case 11: 引入 io_uring 后 CPU 被 iou-sqp 吃满

### 症状

服务把磁盘/网络 I/O 改成 `io_uring` 后，QPS 没有明显提升，反而有两个核被 `iou-sqp-*` 内核线程占满；低峰期这个线程也持续烧 CPU 一段时间，业务延迟抖动变大。

### 错误直觉

“io_uring 是内核 bug / 线程泄漏，换回去就好了。”——更常见的是使用了 `IORING_SETUP_SQPOLL` 却把轮询线程和业务/中断挤在同一核，或者不需要轮询却开了轮询。

### 第一证据

```shell
ps -eLo pid,tid,cls,psr,pcpu,comm | grep iou-sqp
perf top -p <iou-sqp-pid>
```

同时检查创建 ring 时的 `io_uring_setup` 参数：`flags` 是否带 `IORING_SETUP_SQPOLL`，`sq_thread_cpu` 是否指定，`sq_thread_idle` 设了多少。对照实验：去掉 SQPOLL 再压测，看 QPS/P99 与 CPU 变化。

### 内核机制

`io_uring/sqpoll.c` 的 `io_sq_thread()` 是一个内核线程（线程名 `iou-sqp-<pid>`）：

- 只要提交队列里有活、或有 `iopoll_list`/NAPI 轮询，它就持续运行 `__io_sq_thread()` 提交请求；`sqt_spin` 为真时继续自旋；
- 若 `sq_thread_cpu` 指定，线程被 `set_cpus_allowed_ptr()` 绑定到该 CPU；未指定则允许在在线 CPU 上运行，轮询间隙用 `cond_resched()` 让出 CPU 并更新记录的当前 CPU；
- 空闲退出轮询的阈值是 `sq_thread_idle`，用户态没有显式设置（参数为 0）时初始化回落到 `HZ`，即约 **1 秒**；也就是说低峰时它也可能继续烧一秒 CPU 才睡；
- 开启 `IORING_SETUP_SQPOLL` 只是省去用户态系统调用提交，代价是内核线程的轮询开销；如果提交频率不高、或 I/O 本身不重，收益很容易被轮询成本吃掉。

### 修复

1. 先问“系统调用提交真是瓶颈吗？”不是，就直接去掉 `IORING_SETUP_SQPOLL`，让应用用普通 `io_uring_enter()` 提交；`DEFER_TASKRUN` 等选项按需启用，不要叠加不需要的特性。
2. 必须用 SQPOLL 时：显式设较小的 `sq_thread_idle`；用 `IORING_SETUP_SQ_AFF` + `sq_thread_cpu` 把轮询线程放到与业务、网卡中断不同的隔离核；避免它和业务线程抢同一个物理核。
3. 控制并发 ring 数量与每个 ring 的提交批量；用 `io_uring` 的完成队列批处理减少频繁唤醒，而不是靠增多轮询线程。
4. 不要把“内核线程 CPU 高”当成正常开销忽略：在容器 CPU 限额里它会和业务抢 quota，需要通过 cgroup 或绑核隔离。

### 复测与边界

复测看 `iou-sqp-*` 的 CPU 是否回落到与 I/O 量匹配、业务 QPS/P99 是否改善、syscall 次数是否反而增加。若去掉 SQPOLL 后 syscall 成为新瓶颈，再考虑在隔离核上小规模恢复，并用对照实验证明净收益。

## Case 12: 双路机器一半冷一半热：NUMA 访问不均衡

### 症状

双路服务器总 CPU 利用率 50%，但 node 0 接近 90%、node 1 只有 10%；某些服务 P99 抖动，内存带宽看起来没打满，线程数明明足够。

### 错误直觉

“调度器会自动均衡，不需要管 NUMA。”——CPU 可以迁移，但**内存页的首次放置和本地性不会自动跟着线程走**，跨 node 访存延迟显著高于本地。

### 第一证据

```shell
numactl --hardware
numastat -p <pid>
numastat
grep -E 'numa_(hit|miss|foreign)' /proc/vmstat
cat /proc/sys/kernel/numa_balancing
```

`numastat -p` 里某进程的 `Numa_Miss`、`Numa_Foreign` 持续增长，或 node 间 CPU 使用严重不均，同时 `perf` 显示远端内存访问延迟/`mem_load_l3_miss` 类指标偏高，就应按 NUMA 排查。注意 `numa_hit + numa_miss + numa_foreign` 的语义要一起看：`miss` 表示本节点没满足、落到别的节点。

### 内核机制

页在第一次触及时按“本地优先”分配，分配策略来自进程的 mempolicy（默认是 preferred node / local allocation）。线程后续可以被调度器迁到另一个 node 运行，但它引用的页仍留在原 node——CPU 访问远端 node 内存要经过互连，延迟和带宽都更差。自动 NUMA 平衡（`numa_balancing`）会周期性 unmap 页并在缺页时通过 `task_numa_fault()` 采样访问模式，再由 `numa_migrate_preferred()` 调整首选 node；但它有采样间隔和迁移成本，不能替代显式的部署拓扑设计。若应用手动绑核/绑内存，又保留自动平衡，两套策略还可能互相打架。

### 修复

1. 按 NUMA 拓扑部署：每实例用 `numactl --cpunodebind=N --membind=N`（或容器 `cpuset.cpus`/`cpuset.mems`）固定 CPU 与内存；已经有手动绑定的进程关闭 `kernel.numa_balancing`，避免自动迁移干扰。
2. 对内存带宽型、无共享的负载，可考虑 `numactl --interleave=all` 让内存跨 node 均匀分布；对延迟敏感型负载，优先本地绑定而不是 interleave。
3. 把网卡中断、NVMe 队列中断也放到对应 node 的核上，避免“计算在 node 1、数据从 node 0 来”的双重跨 node。
4. 单实例不要过度绑死在单 node 上：当单 node 容量不足时会制造新的不均衡；按峰值和并发评估每 node 的实例数。

### 复测与边界

复测看 `numastat -p` 的 `Numa_Miss`/`Numa_Foreign` 增量、两 node 的 CPU 分布、业务 P99 与内存延迟；如果绑定后单 node 先饱和，说明容量或实例分布需要调整，而不是继续收紧绑定。

## Case 13: NAT 网关偶发丢包：conntrack 表满

### 症状

做 NAT/转发的网关偶发新建连接超时、丢包，链路带宽和 CPU 都不高；`dmesg` 里出现 `nf_conntrack: table full, dropping packet`，短连接一多就复现。

### 错误直觉

“带宽没满、后端也正常，肯定是网络抖动。”——连接跟踪表是有限的哈希表，表满时新流在创建 conntrack 阶段就被丢。

### 第一证据

```shell
dmesg | grep -i conntrack
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
conntrack -C
conntrack -S
```

`nf_conntrack_count` 接近 `nf_conntrack_max`，`conntrack -S` 的 `insert_failed`、`drop`、`early_drop` 增长，`dmesg` 有 table full 警告，就可以确认。注意统计的是**每条流**，不是每字节；短连接、高并发和较长 timeout 都会把 count 推高。

### 内核机制

`net/netfilter/nf_conntrack_core.c` 的 `__nf_conntrack_alloc()` 在分配条目时先 `atomic_inc_return(&cnet->count)`，若 `ct_count > nf_conntrack_max`，会尝试 `early_drop(net, hash)` 从哈希桶里驱逐一个旧条目；驱逐成功还能复用，失败就回退计数并丢包，打印 table full 警告。`nf_conntrack_max` 默认由哈希表大小 `nf_conntrack_htable_size` 乘以 `max_factor` 初始化；哈希表太小会加剧冲突，单纯把 max 调得远大于 hashsize 并不健康。

### 修复

1. 估算峰值并发连接数（包含 DNS、健康检查、短连接），按内存预算设置 `nf_conntrack_max`，并同步评估 `hashsize`（模块参数，通常需要加载 `nf_conntrack` 时指定或重启）；每一条 conntrack 都占内核内存，不能无限加。
2. 缩短不必要的超时：例如 `nf_conntrack_tcp_timeout_established` 默认很长，内网服务可按最长空闲时间收紧；但小于实际空闲连接间隔会导致连接被中途回收、出现神秘丢包。
3. 对明确无需 NAT/跟踪的大流量（如内网直连、已由安全组放行的流量）使用 `NOTRACK`/raw 表跳过 conntrack，减少表项压力；不要把“全流量都跟踪”当默认最优。
4. 监控 `nf_conntrack_count` 占比与 `early_drop` 速率；网关实例按连接数而不是带宽做容量评估。

### 复测与边界

复测看 `dmesg` 警告消失、`insert_failed`/`drop` 增量归零、新建连接成功率恢复；同时看内核内存与 GC 开销。调大表项后若连接仍被 `early_drop`，要回到超时与短连接治理，而不是继续加 max。

## Case 14: 客户端端口耗尽：TIME_WAIT 与短连接

### 症状

客户端/网关调用方出现 `connect: Cannot assign requested address` 或连接超时，服务端监控正常；`ss -tan state time-wait | wc -l` 数量巨大，`ip_local_port_range` 提供的端口被短连接迅速耗尽。

### 错误直觉

“调小 `tcp_fin_timeout` 就能缩短 TIME_WAIT。”——`tcp_fin_timeout` 管的是 FIN_WAIT_2，TIME_WAIT 由协议常量 `TCP_TIMEWAIT_LEN`（60 秒）决定，不是这个 sysctl。

### 第一证据

```shell
ss -tan state time-wait | wc -l
ss -s
cat /proc/sys/net/ipv4/ip_local_port_range
sysctl net.ipv4.tcp_tw_reuse net.ipv4.tcp_tw_reuse_delay
```

如果 TIME_WAIT 数量接近可用临时端口数，并且流量模式是“同一源 IP → 同一目的 IP:端口”的高频短连接，就可以确认是 4 元组耗尽。同时看是否存在 NAT/中间设备把大量客户端映射到同一源地址，放大了端口竞争。

### 内核机制

主动关闭连接的一方进入 TIME_WAIT，默认时长是 `include/net/tcp.h` 的 `TCP_TIMEWAIT_LEN` = `60 * HZ`，用于确保旧连接的迟到报文不会污染新连接；`tcp_fin_timeout` 是 FIN_WAIT_2 的超时，不要混用。客户端临时端口从 `net.ipv4.ip_local_port_range` 分配；一个 4 元组（源 IP、源端口、目的 IP、目的端口）在 TIME_WAIT 期间通常不能复用。

7.2.7 的 `tcp_tw_reuse` 语义：

- 默认值 `2`：**仅 loopback**（源或目的地址是本机回环，或绑定到 lo）允许在满足时间戳/延迟条件时复用 TIME_WAIT；
- `1`：非 loopback 也允许，但仍需 `tcp_twsk_unique()` 里的时间戳 PAWS 与 `tcp_tw_reuse_delay`（默认 1 秒）条件；
- `0`：关闭复用。没有有效时间戳（`TCP_TIMESTAMPS` 关闭或对端不带）时复用不会发生。

### 修复

1. **根治是连接复用**：客户端连接池、HTTP keep-alive、gRPC/长连接，把“每请求一次三次握手+四次挥手”改成复用一个连接；这是最确定、最不动协议参数的方案。
2. 扩大 `ip_local_port_range` 的可用端口区间，或按目的地址拆分源 IP、多目的端点多实例；端口数是有限的，高 QPS 短连接最终仍会撞上限。
3. 若确需复用且对端/中间设备支持时间戳，评估把 `tcp_tw_reuse` 设为 `1`；不要在不了解中间设备对时间戳处理的情况下盲目打开。`tcp_tw_reuse=2` 的默认值不会帮助非 loopback 的外部调用。
4. 不要靠调小 `tcp_fin_timeout` 来治 TIME_WAIT；也不要依赖已过时/已移除的旧参数，按 7.2.7 的实际 sysctl 列表核对。

### 复测与边界

复测看 TIME_WAIT 数量是否低于端口区间并保留余量、connect 错误是否消失、连接建立 P99 是否回落；同时观察服务端连接数与下游 NAT/防火墙的会话限制，避免把端口压力转移到中间设备。

## Case 15: 节点 CPU 很闲，Pod 却每 100ms 抖一次

### 症状

Kubernetes 节点 CPU 利用率只有 35%–40%，某个服务 Pod 的 P99 却按约 100ms 周期抖动；应用线程不多，GC 日志正常，重试也没有放大。查看容器日志只看到“偶发超时”。

### 错误直觉

“节点 CPU 空着一大半，不可能是 CPU 限流。”——节点空闲和 cgroup 被限流是两件事：`cpu.max` 是**每个 cgroup 每个周期**的硬上限，不是节点剩余容量。

### 第一证据

```shell
cat /proc/<pid>/cgroup                 # 找到容器对应的 cgroup 路径
cd /sys/fs/cgroup/<path>
cat cpu.max cpu.stat cpu.pressure
cat cpu.weight
cat /sys/fs/cgroup/<sidecar-path>/cpu.stat 2>/dev/null
```

判断核心看 `cpu.stat`：

- `nr_periods` 增长的同时 `nr_throttled` 也在增长；
- `throttled_usec` 的增量与业务 P99 尖刺同步；
- 如果设置了 `cpu.max.burst`，再看 `nr_bursts` / `burst_usec` 是否短暂兜住尖峰；
- `cpu.pressure` 的 `some`/`full` 在容器维度上升，而节点 PSI 不明显。

### 内核机制

`cpu.max` 的格式是 `$MAX $PERIOD`（微秒），v7.2.7 默认 `max 100000`；`cpu.max.burst` 默认 0，允许在 `[0, $MAX]` 内使用突发额度。cgroup 里的 fair-class 任务在周期内消耗完 quota 后会被整体 throttle，等下一个周期再补充；所以即使节点其它核闲着，**这个 cgroup 仍然要等自己的周期**。多线程服务在 100ms 周期开头突发用掉 quota，就很容易形成“运行几十毫秒→停几十毫秒”的锯齿，P99 正好对齐 100ms。

`cpu.weight` 默认 100、范围 1–10000，只在兄弟 cgroup 争用 CPU 时按比例分配，**不能当成上限**；Kubernetes 的 CPU limit 通常由运行时翻译成 `cpu.max`（具体以容器内实际文件为准），而 sidecar、init 容器各自有独立 cgroup。节点 CPU 空闲只说明没有全局争用，不代表这个 Pod 的 quota 没用完。

### 修复

1. **按真实需求留余量**：用同负载下的 `throttled_usec` 和 P99 决定 quota，而不是拿平均 CPU 用量当 limit；`cpu.weight` 留给“争用时公平分”，不要拿它去替代硬上限。
2. **对突发型服务评估 `cpu.max.burst`**：允许短时使用累积额度，降低周期性尖峰；但 burst 只是缓冲，长期平均仍受 `cpu.max` 约束。
3. **减少请求路径上的突发线程**：限制连接池/线程池、避免每个请求创建短命线程、合并批处理；这属于 L0/L1 杠杆，比把 quota 调得很大更稳。
4. **检查 Pod 内其它容器**：sidecar 日志采集/代理、init 容器、同一容器里的多个进程可能把 quota 吃掉；分别读它们的 `cpu.stat`。

不要只因为“节点 CPU 低”就盲目放大 limit；先看容器自身的 `nr_throttled`/`throttled_usec` 是否真的在涨。若节点 CPU 也饱和，则应先看 `cpu.weight`、邻居 Pod 与中断/steal，而不是继续加 quota。

### 复测与边界

复测看 `nr_throttled`/`throttled_usec` 的增量是否回落、P99 的 100ms 锯齿是否消失、吞吐是否恢复，同时确认节点 CPU 与邻居服务没有变差。`cpu.max` 只作用于 fair-class 调度；如果服务使用 RT 线程或绑了 cpuset，需要按对应机制另查。

## Case 16: CPU 火焰图不热，P99 却高：off-CPU 等待

### 症状

服务 P99 很高，但 `perf top` 里没有明显热点，CPU 利用率也不高；线程数正常、GC 日志干净，`top` 只看到少量运行中的线程。重试、线程池加大都没有效果。

### 错误直觉

“CPU 火焰图里没有热点，说明 CPU 不是瓶颈，代码也没问题。”——on-CPU 火焰图只统计**任务正在 CPU 上运行**的时间；任务在等锁、等 I/O、等内存回收时是 off-CPU，不会出现在普通 CPU 采样里。

### 第一证据

```shell
perf sched record -a -- sleep 10
perf sched latency
perf sched timehist -s
pidstat -wt -p <pid> 1
cat /proc/<pid>/status | grep -E 'State|voluntary_ctxt_switches'
```

再用 off-CPU 工具/追踪看阻塞栈：

- BCC `offcputime` 或基于 `sched_switch`/`sched_wakeup` tracepoint 的脚本，按调用栈汇总睡眠时长；
- `strace -fT -e futex,epoll_wait,read,write` 看阻塞在哪个系统调用；
- 锁等待可结合 `perf trace -e futex`、`/proc/lock_stat`（如启用）或应用内 PID/trace；
- 同时看 `/proc/pressure/cpu`、`/proc/pressure/memory`，区分“运行队列排队”还是“任务睡在外面”。

判读要点：`perf sched latency`/`timehist` 能给出任务等待调度与阻塞时长；off-CPU 栈能回答“谁把它挡住、挡了多久”。如果 off-CPU 栈集中在 futex、文件 I/O、内存回收或网络 recv，问题就不在 CPU 计算本身。

### 内核机制

任务阻塞时会从运行队列切出，内核记录 `sched_switch`、唤醒时记录 `sched_wakeup`；这些睡眠区间不会计入 CPU 采样。常见阻塞来源：

- **futex 锁竞争**：持有者跑得慢或被抢占，等待者睡在 futex wait queue；线程越多，锁队列越长；
- **同步 I/O / 文件系统**：读盘、`fsync`、远端 NFS/FUSE；
- **内存回收/压缩**：direct reclaim 或 swap 读回（见 Memory 篇 Case 2、6、10）；
- **调度延迟**：任务明明 runnable，但 run queue 等 CPU 才被调度——这类在 `perf sched` 的 wait time 里，不在阻塞栈里。

`perf sched` 基于调度 tracepoint，开销比普通采样高，适合 10 秒级的定位；长期观测应优先低开销的 PSI/`schedstat` 或用 eBPF 聚合，不要在生产上常开全量栈追踪。

### 修复

- futex/锁：缩小临界区、分段锁、无锁化或读写分离；把锁竞争从“等 CPU 时间”变成“少竞争”；
- 同步 I/O：批量、异步、预取或移到非请求路径；确认不是落盘/flush 拖住；
- 内存回收：按 Memory 篇减少工作集、调 memcg/high 或加预算；
- 调度等待：检查 cgroup quota/throttling 与绑核；run queue wait 高时加 CPU 或减少可运行任务。

### 复测与边界

复测同时看业务 P99、off-CPU 时长/栈分布、`docker`/cgroup CPU 压力与吞吐；不要只看 on-CPU 火焰图变短就宣布优化成功——如果 off-CPU 不变，尾延迟不会好。off-CPU 追踪本身有采样/栈拷贝开销，先在低流量或单实例验证。

## Case 17: 本地盘很闲，容器写文件却慢：overlayfs、FUSE 与 NFS

### 症状

容器内写配置文件、日志文件或临时数据时偶尔卡顿；宿主机 `iostat` 看本地盘 `%util` 很低、`await` 正常，`iowait` 不高，但应用 P99 抖动、部分线程处于 D 状态。或者服务使用 FUSE/NFS 挂载，本地盘全程空闲，写入仍然慢。

### 错误直觉

“本地 NVMe 没忙，不可能是存储问题。”——写路径可能先触发 overlayfs 的 copy-up、把请求转给 FUSE 用户态守护进程，或变成 NFS RPC；本地盘空闲只说明最终块设备没被压满。

### 第一证据

```shell
findmnt -T /path/in/container            # 确认挂载类型：overlay / fuse / nfs
mount | grep -E 'overlay|fuse|nfs'
strace -fT -e trace=openat,write,fsync,rename <pid>
perf top -g -p <pid>                     # 看 ovl_copy_up / fuse_request / rpc 等热点
iostat -x 1 5                            # 本地盘是否真的空闲
perf sched latency                       # 是否有大量阻塞/off-CPU 等待
```

- 容器 rootfs 上的 overlayfs：首次写镜像层（lower）里的文件会触发 copy-up；观察 `strace` 里第一次 `openat(O_WRONLY)` 耗时是否远大于后续写入；
- FUSE：`findmnt -t fuse.*`，看用户态守护进程 CPU/队列、`/dev/fuse` 请求延迟；`strace` 可能显示大量读写请求往返；
- NFS：`findmnt -t nfs,nfs4`、`nfsstat -m` 看 RPC 重传/超时，本地盘空闲而网络等待高。

### 内核机制

**overlayfs**：镜像层是只读 `lowerdir`，容器可写层是 `upperdir`。任何对 lower 文件的写/截断操作都会触发 copy-up：`ovl_open_need_copy_up()` 判断打开标志，随后按“先补祖先、再复制文件”的顺序执行 `ovl_copy_up_one()`/`ovl_copy_up_data()`；默认会复制数据，`metacopy=on` 只延迟复制元数据，真正写数据时仍要复制。copy-up 后该文件的读写和页缓存切到 upper inode。容器把数据库/日志/临时文件放在 rootfs 里，就会把写入放大成“整文件复制 + 切页缓存”。

**FUSE**：内核把文件请求打包经 `/dev/fuse` 交给用户态守护进程，再等响应；每次 I/O 有上下文切换与拷贝，守护进程慢、单线程或队列满时，应用就像在等同步 I/O。`FUSE_WRITEBACK_CACHE`、`FUSE_MAX_PAGES`、`FUSE_BIG_WRITES` 等能力影响写缓存与批量化，但根因通常是守护进程本身或请求模型。

**NFS**：文件操作变成 RPC，本地盘完全空闲也可能在等远端服务器、属性缓存过期或网络重传；`fsync`/元数据操作还会放大 RPC 往返。

### 修复

1. **可变数据离开 overlay rootfs**：数据库、缓存、日志、临时文件放到 volume、emptyDir/tmpfs 或独立数据盘；避免在运行时原地修改镜像层大文件。
2. **减少 copy-up 成本**：必须修改的大文件放 volume/数据盘；确实要留在镜像里的文件按层合并构建，避免运行时改大文件；`metacopy=on` 只延迟元数据复制，真正写数据时仍会复制，使用前先做基准。
3. **FUSE**：先确认守护进程并发与队列配置，开启合适的 writeback cache、大页/大请求能力，并评估 `FUSE_OVER_IO_URING` 等新特性；守护进程单线程时先扩并发而不是调内核 sysctl。
4. **NFS**：检查 RPC 重传、超时和挂载选项；分离元数据密集操作，必要时用本地缓存/副本；不要用本地盘指标否定 NFS 延迟。

### 复测与边界

把“首次写/copy-up”和“稳态写”分开测：记录 copy-up 耗时、后续 write/fsync 延迟、D 状态/off-CPU 以及本地盘与网络指标。若应用逻辑依赖 `fsync` 语义，不要用去掉 `fsync` 的“假加速”换数据风险；NFS/FUSE 的缓存选项也有可见性与一致性边界。

## Case 18: 网卡带宽够、核也够，却只有一个核在收包

### 症状

高 PPS 场景下吞吐上不去，`top` 只看到一个核 `%soft`/`ksoftirqd` 接近 100%，其它核空闲；`/proc/net/softnet_stat` 出现 `time_squeeze` 或 `dropped` 增长，客户端偶发重传；`ethtool -S` 可能看到驱动侧 ring 相关丢包。

### 错误直觉

“网卡带宽没满、CPU 核数也够，网络不应该卡。”——包在哪个 CPU 上被 NAPI 处理取决于 RSS/IRQ 亲和性；默认 IRQ 或队列分布不均时，多队列网卡也会被串行化到一个核。

### 第一证据

```shell
cat /proc/interrupts                 # 看各队列中断落在哪些 CPU
cat /proc/softirqs | grep NET_RX     # 是否单核 NET_RX 暴涨
awk '{print $1,$2,$3,$13,$14,$15}' /proc/net/softnet_stat
ethtool -l eth0                      # 队列/channel 数
ethtool -x eth0                      # RSS 间接表
ethtool -k eth0 | grep -E 'gro|gso|tso|rx-checksum'
ethtool -S eth0 | grep -iE 'drop|miss|err'
```

区分三种“丢”：

- 驱动物理/ring 丢：`ethtool -S` 的 `rx_missed`/`rx_overruns`/`rx_no_buffer`；
- 内核收包队列/预算丢：`softnet_stat` 的 `dropped`、`time_squeeze`、`input_qlen`；
- 协议栈/应用慢：`ss -ti` 的 `Recv-Q`、重传、`ListenOverflows`。

### 内核机制

NIC 通过 RSS 把流哈希到 RX 队列，每个队列的 IRQ 绑定到某个 CPU；该 CPU 在 `NET_RX_SOFTIRQ` 中跑 NAPI `poll()`，按 `net.core.dev_weight`（默认 64）和 `netdev_budget`（默认 300）的预算收包。预算/时间耗尽会记 `time_squeeze` 并把 NAPI 重新排队。RPS 可以把包转给其它 CPU 的 backlog，但会增加队列；RFS 进一步按流亲和性选择 CPU；XPS 影响发送队列选择。GRO/GSO/TSO、checksum offload 把部分工作合并或卸载到网卡，关闭它们会让 CPU 做更多协议栈工作。

常见错配：

- 多队列网卡但 IRQ affinity 全部落在 CPU0（或 irqbalance 未覆盖/被手动脚本覆盖）；
- 开了 RPS 但 `netdev_max_backlog` 太小或 RPS 目标 CPU 已满，丢在 backlog；
- 只调大 `netdev_budget` 而不分散处理：一个核一次多干一点，仍无法跨核扩展，还会让该核上的其它任务更晚被调度；
- 关闭 GRO/TSO 后在高吞吐下 CPU 消耗上升，却误以为“关卸载更稳定”。

### 修复

1. **分散中断**：按 NUMA/业务核布局设置 `/proc/irq/<n>/smp_affinity_list`，或让 `irqbalance`/驱动队列策略正确生效；确认 `/proc/interrupts` 每个队列落在预期 CPU。
2. **核对队列与 RSS**：`ethtool -l` 看队列是否启用、`ethtool -x` 看 RSS 分布；队列少于 CPU 时再评估 RPS/RFS，并同步增大 `netdev_max_backlog`，观察 `softnet_stat` 的 `dropped`/`input_qlen`。
3. **区分 ring 丢与 CPU 丢**：`ethtool -S` 的 `rx_missed` 指向 ring 太小，可增大 `ethtool -g`；如果是 `time_squeeze`/`dropped`，说明 CPU 处理不过来，加 ring 不会解决根因。
4. **卸载特性按基线评估**：确认 `ethtool -k` 的 GRO/GSO/TSO/checksum 状态；只有验证了兼容性或 bug 才关闭，关闭后要重测 CPU 与 PPS。
5. **旁路不是调参替代品**：XDP/AF_XDP/DPDK 需要独立队列、绑核、驱动/程序配合，适用于明确要绕过协议栈的场景；先修 RSS/IRQ/预算，再评估旁路。

### 复测与边界

复测看 `/proc/interrupts` 与 `/proc/softirqs` 是否跨核均衡、`softnet dropped/time_squeeze` 增量是否下降、PPS/吞吐与 P99 是否提升，同时看应用 CPU 和同机其它任务延迟。增加队列/备份核后要确认 NUMA 与内存带宽没有成为新瓶颈。

## Case 19: 开启 zswap 后 swap 抖动下降，P99 仍抖：压缩换出与主动回收的边界

### 症状

节点内存紧张、有 swap 活动，开启 zswap 后确实看到真实 swap 写减少，但服务 P99 仍有周期性尖刺，`%sys`/软中断 CPU 上升，`vmstat` 的 `pswpin/pswpout` 没完全消失。进一步尝试 `damon_reclaim` 做主动回收后，有时抖动反而更频繁。

### 错误直觉

“开了 zswap 就不再走磁盘 swap”；“DAMON 能主动回收冷页，内存问题就解决了。”——zswap 只是真实 swap 之前的**压缩缓存**，压缩/解压要 CPU，池满仍会回写；DAMON 是采样驱动的主动建议，不是免费的内存扩容。

### 第一证据

```shell
cat /sys/module/zswap/parameters/enabled
cat /sys/module/zswap/parameters/compressor
cat /sys/module/zswap/parameters/max_pool_percent
ls /sys/kernel/debug/zswap/ 2>/dev/null
cat /sys/kernel/debug/zswap/{pool_limit_hit,written_back_pages,reject_compress_poor,stored_pages} 2>/dev/null
grep -E 'pswpin|pswpout|workingset_refault|pgscan_direct' /proc/vmstat
cat /proc/pressure/memory
```

容器还要看 `memory.zswap.current`、`memory.zswap.max`、`memory.zswap.writeback`；如果启用了 DAMON，确认内核是否真的打开了 `CONFIG_DAMON`/`CONFIG_DAMON_RECLAIM`，并看 `/sys/kernel/mm/damon/admin/` 下的 kdamond 与 scheme 状态。

### 内核机制

- **zswap**：匿名页回收时在 `swap_writeout` 路径先尝试 `zswap_store`，把页压缩进基于 zsmalloc 的内存池；命中时 `zswap_load` 解压回内存。7.2.7 中 `enabled` 默认 OFF、`compressor` 默认 lzo、`max_pool_percent` 默认 20、`shrinker_enabled` 默认 OFF。池满会由 memcg-aware shrinker 把压缩页解压并写回真实 swap（`written_back_pages`），所以它是“用 CPU 和一部分内存换 swap I/O”，不是消除了 swap。不可压缩页会被拒绝（`reject_compress_poor`），大 folio 在 load 路径也有不支持的限制；cgroup 可用 `memory.zswap.{max,current,writeback}` 约束容器的压缩池。
- **DAMON**：默认 5ms 采样、100ms 聚合，基于 PTE/PMD Accessed 位给 region 打分；`damon_reclaim` 把长时间未访问的页通过 `DAMOS_PAGEOUT` 主动换出，配额可由 PSI 反馈自动调节。DAMON 默认不编译（`CONFIG_DAMON` 无 default）、接口只在 sysfs 的 `admin/`（debugfs 已移除），且 `damon_lru_sort` 与 MGLRU 可能竞争 LRU 顺序；如果 `min_age` 太低或负载刚变化，主动回收会把马上要用的页换出，制造 refault。
- 因此 P99 尖刺可能来自三处：压缩/解压 CPU 占用分配或回收线程、池满回写真实 swap、主动回收造成的 refault；不是“开了某个开关就免费”。

### 修复

1. **先确认是否值得开**：只有真实 swap 流量高、CPU 有余量、且压缩率合适时才考虑 zswap；用 `max_pool_percent`/cgroup `memory.zswap.max` 限制压缩池别挤占工作集；监控 `pool_limit_hit`、`written_back_pages`、`reject_compress_poor`。
2. **压缩算法与阈值做 A/B**：默认 lzo，可比较可用 compressor 的 CPU/压缩率；不要只看压缩率，复测 `%sys`、PSI memory 与业务 P99。
3. **DAMON 保守起步**：先设为只统计/小范围（`DAMOS_STAT` 或 `damon_reclaim` 的 `min_age` 保守值），配合 PSI 配额反馈；确认没有 `workingset_refault` 上升再扩大；不要在 MGLRU 与 `damon_lru_sort` 同时激进介入同一 LRU。
4. **根因仍是工作集/内存预算**：如果 refault 持续，说明工作集大于可用内存；减少缓存、拆服务或加内存比继续调压缩/主动回收更确定。

### 复测与边界

复测对比 A/B：真实 swap I/O、`pswpin/pswpout`、压缩池统计、`workingset_refault`、PSI memory、CPU `%sys` 与 P99；若 swap I/O 降了但 CPU/PSI/P99 变差，不算成功。DAMON 与 zswap 都依赖内核配置，未启用时不要假设默认存在；调参前先记录原值与工作集基线。

## How These Cases Connect to Principles

把八个核心案例与十一个进阶案例映回 [性能原理](/docs/CS/OS/Linux/Performance/Principles.md) 的五条主线，可以看到“症状”与“机制”并不是一一对应的：

| 主线 | 对应案例 | 共同教训 |
| --- | --- | --- |
| 调度 | Case 1/15（quota 节流）、Case 2（D 状态）、Case 4（串行/伪共享）、Case 12（NUMA）、Case 16（off-CPU 等待） | 利用率低不代表没排队；负载高也不代表 CPU 忙；CPU 均衡不代表访存本地；等待可能不在 CPU 上 |
| 内存 | Case 2（阻塞等待）、Case 5（脏页）、Case 6（memcg）、Case 9（THP 压缩）、Case 10（refault）、Case 19（zswap/DAMON） | 慢路径、回写节流、计费域、压缩代价和碎片/工作集都会制造“资源还够”的假象 |
| 块 I/O | Case 2（D 状态）、Case 5（fsync 尖刺）、Case 11（io_uring SQPOLL）、Case 17（overlay/FUSE/NFS） | `await` 包含排队时间；日志与批量写共享队列会互相伤害；本地盘空闲不等于没有 I/O 等待 |
| 网络 | Case 3（软中断单核）、Case 7（窗口/接收队列）、Case 13（conntrack 表满）、Case 14（TIME_WAIT）、Case 18（RSS/RPS/IRQ） | 软中断上下文不在进程列表里；包在哪个核上收取决于队列与亲和性；连接跟踪与端口都是有限资源 |
| 观测开销 | Case 8（探针） | 观测不是免费的；先做开关对照，再谈精度 |

排查时记住一个顺序：**先找证据确认维度 → 再找机制解释证据 → 最后才改参数**。如果改了参数但复测没有改善，回到第一步，而不是继续在同一层加码。

## Cross-Subsystem Case Chains

前面每个案例讲一个主机制，但线上问题几乎不会只停在一个子系统：一次 `fsync` 会穿过文件系统、页缓存、块层和设备完成中断；一次容器延迟尖刺会同时碰到 cgroup quota、调度器、PSI 和 CPU 调频。所以这 19 个案例更适合当作“换乘站”来用——沿请求路径走到下一站时，知道该翻哪本子系统分册。

<div style="text-align: center;">

![性能案例的跨子系统串联](../img/linux-perf-subsystem-chain.svg)

</div>

<p style="text-align: center;">图 2. 性能案例怎么跨子系统串联：一条 I/O 请求的六站：入口下分文件/块路径与网络路径，二者最终都落到调度、内存、中断这三个共享底座；观测面同时是工具，也是会被观测改变的对象。</p>

换乘前先记住三条通用规则：

1. **上游指标是结果，下游计数器才是原因**。`iowait` 高要追到块层队列；load 高要追到 D 状态与阻塞点；`%sys` 高要追到 `softirq` / `ksoftirqd`；PSI `some` 高要追到具体的回收、压缩或排队路径。
2. **跨层比较必须对齐时间窗口与作用域**。同一个 cgroup、同一租户、同一个进程/线程、同一分钟，否则会把“另一个业务的高峰”误当成当前请求的原因。
3. **子系统页负责解释，不负责替你测量**。先拿到当前层的证据，再点进分册看机制；看完机制后回到 Performance 分诊断与优化分册，做单变量实验和复测。

### Chain 1: 容器内延迟尖刺——quota → EEVDF → 调频/锁

| 站点 | 先问什么 | 证据入口 | 机制与分册 |
| --- | --- | --- | --- |
| cgroup quota | CPU 没满，是不是周期内 quota 先用完了？ | `cpu.stat` 的 `nr_throttled` / `throttled_usec`、`cpu.pressure`、`cpu.max` | [cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)、[PSI](/docs/CS/OS/Linux/mm/PSI.md)、[CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md) |
| 调度与唤醒 | 任务是在排队，还是醒来没选到目标核？ | `/proc/<pid>/schedstat` 的 run delay、`/sys/kernel/debug/sched/debug`、`perf sched` | [EEVDF 与运行队列](/docs/CS/OS/Linux/proc/sche.md)、[fair 调度与带宽](/docs/CS/OS/Linux/proc/fair.md)、[性能原理](/docs/CS/OS/Linux/Performance/Principles.md) |
| CPU 调频与窃取 | 频率降了？VM 被 steal 了？ | `scaling_cur_freq`、`/proc/stat` 的 `steal`、`thermal` 告警 | [cpufreq 与 schedutil](/docs/CS/OS/Linux/PM/cpufreq.md)、[CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md) |
| 锁与 cache line | CPU 利用率低，是不是都在等锁/跨核同步？ | `perf c2c`、`futex` 等待、上下文切换 | [futex](/docs/CS/OS/Linux/Lock/futex.md)、[锁原语](/docs/CS/OS/Linux/Lock/SmallPrimitives.md)、[perf](/docs/CS/OS/Linux/Tools/Perf.md) |

这条链的出口是 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md)：quota 不够先评估是 `cpu.weight` 份额问题还是 `cpu.max` 上限问题（Case 15 是规模化版本）；调度片长、绑核、调频分别属于不同的杠杆，不能混在一起改。CPU 火焰图不热时再切到 Case 16 的 off-CPU 视角。

### Chain 2: `fsync` 周期尖刺——jbd2 → 页缓存 → 块层 → 完成中断

| 站点 | 先问什么 | 证据入口 | 机制与分册 |
| --- | --- | --- | --- |
| 文件系统与日志 | 在等事务提交、锁，还是日志写？ | `strace -T`、`perf` 里的 `jbd2_`、`ext4_sync_file`、`/proc/fs/jbd2/*/info` | [ext4](/docs/CS/OS/Linux/fs/ext4.md)、[jbd2](/docs/CS/OS/Linux/fs/jbd2.md)、[I/O 排查](/docs/CS/OS/Linux/Performance/IO.md) |
| 页缓存与回写 | 脏页是不是攒到水位才开始集中写？ | `/proc/meminfo` 的 `Dirty`/`Writeback`、`/proc/vmstat`、PSI memory | [页缓存](/docs/CS/OS/Linux/mm/PageCache.md)、[回收](/docs/CS/OS/Linux/mm/Reclaim.md)、[内存排查](/docs/CS/OS/Linux/Performance/Memory.md) |
| 块层队列 | 是排队，还是设备本身慢？ | `iostat -x` 的 `await`/`aqu-sz`、`blktrace`、队列深度 | [块层与 blk-mq](/docs/CS/OS/Linux/dev/block.md)、[I/O 模型](/docs/CS/OS/Linux/IO/README.md)、[I/O 排查](/docs/CS/OS/Linux/Performance/IO.md) |
| 完成中断与唤醒 | 完成后 wakeup 有没有被推迟？ | `/proc/softirqs`、D 状态进程、`schedstat` | [中断与软中断](/docs/CS/OS/Linux/Interrupt.md)、[load average 源码](/docs/CS/OS/Linux/performance.md) |

如果你在应用层用了 `io_uring`，还要在“入口/块层”之间加看 [io_uring](/docs/CS/OS/Linux/IO/io_uring.md) 与 Case 11：提交路径省了系统调用，不代表完成路径和轮询线程不占 CPU。若本地盘空闲、应用却卡在 D 状态，先分清是 overlayfs copy-up 还是 FUSE/NFS 往返，见 Case 17。

### Chain 3: 高并发网络抖动——TCP → conntrack → Qdisc → NAPI

| 站点 | 先问什么 | 证据入口 | 机制与分册 |
| --- | --- | --- | --- |
| socket / TCP | 是接收窗口、发送队列还是重传？ | `ss -ti`、`ss -tan`、`/proc/net/netstat`、重传/丢包计数 | [TCP](/docs/CS/OS/Linux/net/TCP/README.md)、[socket](/docs/CS/OS/Linux/net/socket.md)、[网络排查](/docs/CS/OS/Linux/Performance/Network.md) |
| netfilter / conntrack | NAT 路径是否表满/丢包？ | `dmesg`、`nf_conntrack_count`/`max`、`conntrack -S` | [netfilter 与 conntrack](/docs/CS/OS/Linux/net/netfilter.md)、[网络排查](/docs/CS/OS/Linux/Performance/Network.md) |
| Qdisc / pacing | 发送端是不是在排队或被整形？ | `tc -s qdisc show`、`ss -ti` 的 pacing 信息 | [Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)、[网络排查](/docs/CS/OS/Linux/Performance/Network.md) |
| NAPI / softirq / backlog | 包到了但 CPU 没及时收？ | `/proc/net/softnet_stat` 的 `dropped`/`time_squeeze`、`/proc/softirqs` | [NAPI](/docs/CS/OS/Linux/net/NAPI.md)、[中断](/docs/CS/OS/Linux/Interrupt.md)、[网络知识地图](/docs/CS/OS/Linux/net/README.md)、[网络排查](/docs/CS/OS/Linux/Performance/Network.md) |

连接关闭阶段再多看一眼 [TIME_WAIT 与端口](/docs/CS/OS/Linux/net/TCP/README.md)：高并发短连接会把问题从“包处理”转到“端口和表项耗尽”，见 Case 14。若所有队列中断挤在一个核、`%soft` 单核打满，则按 Case 18 检查 RSS/RPS/IRQ 亲和性与卸载开关。

### Chain 4: 内存增长尖刺——THP/压缩 → 页缓存/回收 → memcg → NUMA

| 站点 | 先问什么 | 证据入口 | 机制与分册 |
| --- | --- | --- | --- |
| THP 与压缩 | 高阶连续页不够，触发同步压缩了吗？ | `/proc/vmstat` 的 `compact_stall`/`compact_fail`/`thp_fault_*`、`defrag` | [THP](/docs/CS/OS/Linux/mm/THP.md)、[Compaction](/docs/CS/OS/Linux/mm/Compaction.md)、[内存排查](/docs/CS/OS/Linux/Performance/Memory.md) |
| 页缓存与回收 | 工作集被回收后又反复读回来？ | `workingset_refault_*`、PSI memory、`/sys/kernel/mm/lru_gen/enabled` | [页缓存](/docs/CS/OS/Linux/mm/PageCache.md)、[回收](/docs/CS/OS/Linux/mm/Reclaim.md)、[MGLRU](/docs/CS/OS/Linux/mm/MGLRU.md) |
| memcg 与 OOM | 是宿主机缺内存，还是容器限额到了？ | `memory.current`/`memory.stat`/`memory.events`、`memory.high`/`memory.max` | [memcg](/docs/CS/OS/Linux/mm/memcg.md)、[OOM](/docs/CS/OS/Linux/mm/oom.md)、[cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md) |
| NUMA 与换出 | 本地内存不够，还是跨 node 访存？ | `numastat -p`、`numa_miss`/`numa_foreign`、`/proc/swaps` | [NUMA](/docs/CS/OS/Linux/mm/Numa.md)、[调度器](/docs/CS/OS/Linux/proc/sche.md)、[Swap](/docs/CS/OS/Linux/Swap.md)、[CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md) |

这条链对应 Case 2、6、9、10、12、19；最后回到 [内存排查](/docs/CS/OS/Linux/Performance/Memory.md) 与 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md)，区分“加内存预算”“减少工作集”“换回收策略/大页策略”三种完全不同的修法。

## Case-to-Subsystem Matrix

把 19 个案例按“Performance 分册 × 内核子系统页 × 观测工具”摊平，方便从任一入口跳转：

| 案例 | 主要症状 | Performance 分册 | 内核子系统页 | 观测/工具 |
| --- | --- | --- | --- | --- |
| Case 1 | CPU 45% 却周期抖动 | [CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) | [cgroup](/docs/CS/OS/Linux/cgroup/controllers.md)、[fair](/docs/CS/OS/Linux/proc/fair.md)、[EEVDF](/docs/CS/OS/Linux/proc/sche.md) | [PSI](/docs/CS/OS/Linux/mm/PSI.md)、[perf](/docs/CS/OS/Linux/Tools/Perf.md) |
| Case 2 | load 高、CPU 空闲 | [IO](/docs/CS/OS/Linux/Performance/IO.md)、[Memory](/docs/CS/OS/Linux/Performance/Memory.md) | [load average](/docs/CS/OS/Linux/performance.md)、[块层](/docs/CS/OS/Linux/dev/block.md)、[回收](/docs/CS/OS/Linux/mm/Reclaim.md) | [strace](/docs/CS/OS/Linux/Tools/strace.md)、[ftrace](/docs/CS/OS/Linux/Tools/ftrace.md) |
| Case 3 | `%sys` 高、找不到热进程 | [Network](/docs/CS/OS/Linux/Performance/Network.md)、[CPU](/docs/CS/OS/Linux/Performance/CPU.md) | [中断](/docs/CS/OS/Linux/Interrupt.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md)、[net](/docs/CS/OS/Linux/net/README.md) | [Tools/network](/docs/CS/OS/Linux/Tools/network.md)、[perf](/docs/CS/OS/Linux/Tools/Perf.md) |
| Case 4 | 核数翻倍、吞吐不涨 | [CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) | [锁原语](/docs/CS/OS/Linux/Lock/SmallPrimitives.md)、[原子操作](/docs/CS/OS/Linux/Lock/atomic.md) | [perf](/docs/CS/OS/Linux/Tools/Perf.md) |
| Case 5 | `fsync` 周期尖刺 | [IO](/docs/CS/OS/Linux/Performance/IO.md)、[Memory](/docs/CS/OS/Linux/Performance/Memory.md) | [ext4](/docs/CS/OS/Linux/fs/ext4.md)、[jbd2](/docs/CS/OS/Linux/fs/jbd2.md)、[页缓存](/docs/CS/OS/Linux/mm/PageCache.md) | [strace](/docs/CS/OS/Linux/Tools/strace.md)、[ftrace](/docs/CS/OS/Linux/Tools/ftrace.md) |
| Case 6 | 容器 OOM、宿主机有余 | [Memory](/docs/CS/OS/Linux/Performance/Memory.md) | [memcg](/docs/CS/OS/Linux/mm/memcg.md)、[OOM](/docs/CS/OS/Linux/mm/oom.md)、[cgroup](/docs/CS/OS/Linux/cgroup/controllers.md) | [PSI](/docs/CS/OS/Linux/mm/PSI.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 7 | 单流吞吐上不去 | [Network](/docs/CS/OS/Linux/Performance/Network.md)、[Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) | [TCP](/docs/CS/OS/Linux/net/TCP/README.md)、[socket](/docs/CS/OS/Linux/net/socket.md)、[Qdisc](/docs/CS/OS/Linux/net/Qdisc.md) | [Tools/network](/docs/CS/OS/Linux/Tools/network.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 8 | 开观测后更慢 | [CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Principles](/docs/CS/OS/Linux/Performance/Principles.md) | [perf 实现](/docs/CS/OS/Linux/Tools/Perf.md)、[eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)、[ftrace](/docs/CS/OS/Linux/Tools/ftrace.md) | [eBPF 工具](/docs/CS/OS/Linux/Tools/eBPF.md) |
| Case 9 | 内存增长时 P99 尖刺 | [Memory](/docs/CS/OS/Linux/Performance/Memory.md) | [THP](/docs/CS/OS/Linux/mm/THP.md)、[Compaction](/docs/CS/OS/Linux/mm/Compaction.md) | [PSI](/docs/CS/OS/Linux/mm/PSI.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 10 | 内存有余却反复 miss | [Memory](/docs/CS/OS/Linux/Performance/Memory.md) | [页缓存](/docs/CS/OS/Linux/mm/PageCache.md)、[回收](/docs/CS/OS/Linux/mm/Reclaim.md)、[MGLRU](/docs/CS/OS/Linux/mm/MGLRU.md) | [PSI](/docs/CS/OS/Linux/mm/PSI.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 11 | `iou-sqp` 吃满 CPU | [IO](/docs/CS/OS/Linux/Performance/IO.md)、[CPU](/docs/CS/OS/Linux/Performance/CPU.md) | [io_uring](/docs/CS/OS/Linux/IO/io_uring.md)、[I/O 模型](/docs/CS/OS/Linux/IO/README.md) | [perf](/docs/CS/OS/Linux/Tools/Perf.md) |
| Case 12 | 双路 CPU 冷热不均 | [CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Memory](/docs/CS/OS/Linux/Performance/Memory.md) | [NUMA](/docs/CS/OS/Linux/mm/Numa.md)、[调度器](/docs/CS/OS/Linux/proc/sche.md)、[cgroup](/docs/CS/OS/Linux/cgroup/controllers.md) | [PSI](/docs/CS/OS/Linux/mm/PSI.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 13 | NAT 偶发丢包 | [Network](/docs/CS/OS/Linux/Performance/Network.md) | [netfilter](/docs/CS/OS/Linux/net/netfilter.md)、[net](/docs/CS/OS/Linux/net/README.md) | [Tools/network](/docs/CS/OS/Linux/Tools/network.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 14 | 客户端端口耗尽 | [Network](/docs/CS/OS/Linux/Performance/Network.md) | [TCP](/docs/CS/OS/Linux/net/TCP/README.md)、[socket](/docs/CS/OS/Linux/net/socket.md) | [Tools/network](/docs/CS/OS/Linux/Tools/network.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 15 | 节点 CPU 空闲、Pod 周期抖动 | [CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) | [cgroup](/docs/CS/OS/Linux/cgroup/controllers.md)、[fair](/docs/CS/OS/Linux/proc/fair.md)、[PSI](/docs/CS/OS/Linux/mm/PSI.md) | [CMD](/docs/CS/OS/Linux/Tools/CMD.md)、[PSI](/docs/CS/OS/Linux/mm/PSI.md) |
| Case 16 | 火焰图不热、P99 高 | [CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Principles](/docs/CS/OS/Linux/Performance/Principles.md) | [调度器](/docs/CS/OS/Linux/proc/sche.md)、[futex](/docs/CS/OS/Linux/Lock/futex.md)、[load average](/docs/CS/OS/Linux/performance.md) | [perf](/docs/CS/OS/Linux/Tools/Perf.md)、[eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)、[ftrace](/docs/CS/OS/Linux/Tools/ftrace.md) |
| Case 17 | 本地盘空闲、容器写入慢 | [IO](/docs/CS/OS/Linux/Performance/IO.md)、[Memory](/docs/CS/OS/Linux/Performance/Memory.md) | [overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md)、[FUSE](/docs/CS/OS/Linux/fs/FUSE.md)、[页缓存](/docs/CS/OS/Linux/mm/PageCache.md) | [strace](/docs/CS/OS/Linux/Tools/strace.md)、[perf](/docs/CS/OS/Linux/Tools/Perf.md) |
| Case 18 | 单核 `%soft` 打满、PPS 上不去 | [Network](/docs/CS/OS/Linux/Performance/Network.md)、[CPU](/docs/CS/OS/Linux/Performance/CPU.md) | [NAPI](/docs/CS/OS/Linux/net/NAPI.md)、[中断](/docs/CS/OS/Linux/Interrupt.md)、[net](/docs/CS/OS/Linux/net/README.md) | [Tools/network](/docs/CS/OS/Linux/Tools/network.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |
| Case 19 | 开 zswap/主动回收后仍抖 | [Memory](/docs/CS/OS/Linux/Performance/Memory.md)、[Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) | [zswap](/docs/CS/OS/Linux/mm/zswap.md)、[DAMON](/docs/CS/OS/Linux/mm/DAMON.md)、[Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md) | [PSI](/docs/CS/OS/Linux/mm/PSI.md)、[CMD](/docs/CS/OS/Linux/Tools/CMD.md) |

使用顺序建议：**按症状在矩阵里找到 Case → 在 Performance 分诊断册对齐指标口径 → 点进子系统页读源码机制 → 回 Tuning 做单变量实验 → 用同一证据复测**。不要因为矩阵里链接多就一次读全；只打开当前证据指向的那一两个分册，才不会变成“收藏夹式学习”。

## Links

- [性能原理：延迟在内核哪一步产生](/docs/CS/OS/Linux/Performance/Principles.md)
- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
- [性能优化：杠杆、默认值与实验闭环](/docs/CS/OS/Linux/Performance/Tuning.md)
- [按业务场景调优：Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)
- [CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md)
- [内存排查](/docs/CS/OS/Linux/Performance/Memory.md)
- [I/O 排查](/docs/CS/OS/Linux/Performance/IO.md)
- [网络排查](/docs/CS/OS/Linux/Performance/Network.md)
- [load average 源码剖析](/docs/CS/OS/Linux/performance.md)
- [PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)
- [调度器 EEVDF 与运行队列](/docs/CS/OS/Linux/proc/sche.md)
- [块层与 I/O 模型](/docs/CS/OS/Linux/dev/block.md)
- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [perf 采样模型](/docs/CS/OS/Linux/Tools/Perf.md)
- [eBPF 内核实现](/docs/CS/OS/Linux/eBPF.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [Control Group v2 — kernel.org documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
3. [CFS Bandwidth Control — kernel.org documentation](https://docs.kernel.org/scheduler/sched-bwc.html)
4. [Linux Load Averages: Solving the Mystery — Brendan Gregg](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html)
5. [Pressure Stall Information — kernel.org documentation](https://docs.kernel.org/accounting/psi.html)
6. [Network Procfs — softnet_stat](https://docs.kernel.org/networking/statistics.html)
7. [perf-c2c(1) — man7.org](https://man7.org/linux/man-pages/man1/perf-c2c.1.html)
8. [Documentation/admin-guide/sysctl/vm.rst — kernel.org](https://docs.kernel.org/admin-guide/sysctl/vm.html)
9. [TCP — kernel.org documentation](https://docs.kernel.org/networking/tcp.html)
10. [perf_event_open(2) — man7.org](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)
11. [The kprobes documentation — kernel.org](https://docs.kernel.org/trace/kprobes.html)
