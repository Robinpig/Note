## Introduction

版本基线 **v7.2.7**。

前四篇（[CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[内存](/docs/CS/OS/Linux/Performance/Memory.md)、[I/O](/docs/CS/OS/Linux/Performance/IO.md)、[网络](/docs/CS/OS/Linux/Performance/Network.md)）回答的是“**哪里慢**”：哪个资源维度饱和、卡在哪个进程、落进哪个内核机制。本篇回答的是下一步——“**怎么改**”：改哪一层、收益多大、影响面多广、默认值是不是你以为的那个、改完怎么证明有效。

先给结论：**大多数性能问题不靠 sysctl 解决**。一个把算法从 $O(n^2)$ 降到 $O(n \log n)$ 的改动，通常比把 `net.core.somaxconn` 从 4096 调到 65535 收益更确定，也没有“影响整台机器”的副作用。内核参数是最后一层杠杆，不是第一层。

想先知道“延迟是在内核哪一步产生的”，读 [性能原理](/docs/CS/OS/Linux/Performance/Principles.md)；想看这些杠杆在完整场景里怎么选、怎么复测，读 [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md)；想按具体业务形态查优化顺序，读 [场景手册 Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)。

<div style="text-align: center;">

![性能优化的五级杠杆](../img/linux-perf-tuning-stack.svg)

</div>

<p style="text-align: center;">图 1. 性能优化的五级杠杆：从上到下收益递减、影响面与风险递增；先改问题，再改环境，最后才加资源。</p>

三条底线贯穿全篇：

1. **先写目标与基线**：没有“优化前”的数字，就没有“优化后”的结论。
2. **一次只改一个变量**：同时改五处，你只知道结果变了，不知道是哪一处。
3. **每个改动都能回滚**：尤其是全局 sysctl、qdisc、mount 选项和 boot 参数。

## The Optimization Stack

五级杠杆不是五个并列选项，而是**优先级从高到低**的决策顺序。上一层没做完，不要跳到下一层。

| 层级 | 核心问题 | 典型收益 | 主要代价 |
| --- | --- | --- | --- |
| L0 去掉工作 | 这件事能不能不做、合并、少做一次？ | 最大、最确定 | 要改代码/协议/架构 |
| L1 重叠等待 | 等待能不能和计算重叠、批量摊销？ | 大 | 增加并发与复杂度 |
| L2 贴合硬件 | 数据放得离 CPU/网卡够近吗？ | 中大 | 依赖硬件、绑核、驱动 |
| L3 调内核机制 | 默认参数适合当前负载吗？ | 中小，局部可能很大 | 影响面大，需压测与回滚 |
| L4 加资源 | 真的饱和了吗？加什么最划算？ | 线性但有上限 | 花钱；可能掩盖根因 |

### L0: Delete Work

收益最大、风险最低的一层。先审视“这段工作是否必须发生”：

- **CPU**：降低算法复杂度；去掉重复序列化/反序列化；减少无意义的拷贝与字符串拼接；避免把热路径写成高频小任务；减少锁竞争与伪共享；把忙轮询换成事件驱动（除非你确实在用 CPU 换尾延迟）。
- **内存**：对象池、缓冲复用、流式处理替代整包加载；减少深拷贝；用 `madvise` 告诉内核哪些页可以回收；缩小长期存活对象的结构体。
- **I/O**：合并小写入；用组提交替代每条记录一次 `fsync`；减少小文件数量；读大文件时用 `posix_fadvise` 防止一次性扫描冲掉页缓存；避免在热路径上 `stat`/`open`/`close` 反复抖动。
- **网络**：连接池与长连接替代短连接；合并小请求；减少 RTT 次数；压缩换带宽时先确认 CPU 不是瓶颈；`sendmmsg`/`recvmmsg` 把多次系统调用合成一次。

判断口令只有一句：**“这一步能不能不做、不能合并、不能少一次？”**

### L1: Overlap Waiting

单次工作没变，但把等待藏到计算后面，或用批量摊销固定开销。

- **Little 定律**决定并发该开多大：`并发度 = 吞吐 × 延迟`。10,000 QPS、平均 20 ms，系统里平均需要有 200 个请求在途；只开 50 个工作线程，吞吐上限就被钉在 2,500 QPS。
- **异步与批量**：`io_uring` 摊销提交/完成系统调用；`sendmmsg`/`recvmmsg` 摊销收发；写合并减少 `fsync` 次数；预取与预读把延迟前移。
- **流水线**：把“读—算—写”拆成可重叠的阶段，但注意队列容量，否则只是把排队从 A 挪到 B。
- **超时、重试与对冲**：给下游设超时，避免线程被慢依赖拖死；对尾延迟敏感的只读请求可以发“对冲请求”（hedged request），但会放大下游负载。

并发不是免费的：线程/协程切换、内存占用、下游连接数、锁竞争都会随并发上升。**先测出服务时间，再决定并发；不要拿“线程越多越快”当信仰。**

### L2: Match the Hardware

同一份逻辑，数据放得离执行单元更近，往往比调参数更有效。

- **NUMA 与亲和性**：`numactl --cpunodebind` + `--membind`、`taskset` 把计算和内存绑在同一 node；手动绑好 NUMA 的应用应关闭 `kernel.numa_balancing`，避免自动迁移与手动绑定互相打架。
- **Cache 与数据布局**：热点字段按 cache line 对齐，避免多个核写同一缓存行的不同字段（伪共享，用 `perf c2c` 的 HITM 指标识别）；紧凑结构体、SoA 替代 AoS 常比调内核参数更直接。
- **大页**：TLB miss 严重的大内存随机/顺序访问可用 `MADV_HUGEPAGE` 或 THP；小对象、随机访问和内存紧张场景要评估内部碎片与 compaction 代价。
- **零拷贝与旁路**：`sendfile`/`splice`、`O_DIRECT`、`AF_XDP`、`DPDK` 把数据搬移或协议栈处理移出内核；`kTLS` 把 TLS 记录层加解密下沉内核。
- **硬件卸载**：TSO/GSO/GRO、checksum offload、网卡多队列 + RSS/RPS/RFS/XPS、NVMe 多队列；卸载不是“开了就快”，要确认瓶颈确实在 CPU 或拷贝。

### L3: Tune Kernel Mechanisms

到这一层才动参数，而且优先动**作用范围小**的参数：

1. **应用配置与库/运行时参数**：线程池、GC、malloc arena、连接池大小；
2. **cgroup v2**：按服务/容器设 `cpu.max`、`cpu.weight`、`memory.high`、`memory.max`、`io.max`；
3. **进程级**：`nice`、`chrt`、`taskset`、`ionice`、`/proc/irq/<n>/smp_affinity`；
4. **全局 sysctl**：`/etc/sysctl.d/*.conf`，影响整台机器所有进程；
5. **boot 参数与内核配置**：`isolcpus=`、`nohz_full=`、`rcu_nocbs=`、`hugepages=`，或重新编译内核。

**为什么 cgroup 优先于全局 sysctl？** 因为全局参数没有隔离：你为服务 A 调大的 `net.core.rmem_max`，服务 B、C 和宿主机上所有容器都会一起继承；出了问题也无法只回滚 A。cgroup v2 的接口按层级生效，能随服务发布一起回滚，影响面小得多。

需要特别记住两个作用域陷阱：

- **sysctl 不是全部“热生效”**：有些参数写入后立即影响新分配/新连接，有些只对新建对象生效，有些需要重启；改前看内核文档和实际读回值。
- **命名空间化参数**：`net.ipv4.*`、`net.core.somaxconn` 等在 netns 内有独立副本；在容器里改只影响该 netns，宿主机改才影响初始 netns。排查时先确认你在哪个 netns。

### L4: Add Capacity

只有在前面四层都做过、且**饱和度证据明确**时才加资源：

- CPU：`procs_running` 持续大于核数、PSI CPU `some/full` 上升、延迟随负载上升；
- 内存：PSI memory `full` 持续上升、`pgscan_direct` 增长、工作集反复 refault；
- I/O：`await` 与队列深度一起上升，或设备本身已到 IOPS/带宽上限；
- 网络：不是“带宽不够”，而是窗口、队列、丢包或单流延迟受限——加带宽常常无效。

加资源前再问一句：**这是容量问题，还是泄漏/架构问题？** 一个持续缓慢泄漏的进程，加多少内存都只是延后 OOM；一个单线程串行瓶颈，加多少核都被 Amdahl 定律锁死。

## A Back-of-the-Envelope Cost Model

调优前先做三分钟算术，能筛掉大半错误方向。

### Little's Law: Concurrency, Throughput and Latency

$$
L = \lambda \times W
$$

其中 $L$ 是系统内平均并发数，$\lambda$ 是吞吐，$W$ 是平均停留时间。

例：目标 2,000 QPS，单请求平均处理 50 ms，则平均需要 $2000 \times 0.05 = 100$ 个在途请求。若连接池只有 20、线程池只有 16，吞吐上限大约被压在 320–400 QPS，**调内核参数不会突破这个上限**。

### Utilization and Queueing

资源利用率 $U$ 越接近 100%，排队等待增长越快；延迟敏感服务通常把 CPU 利用率控制在 60%–70% 以下，留出突发余量。这不是硬定律，而是一个有用的默认值：当 P99 开始随 QPS 陡升，说明已经越过“拐点”，此时再加一点负载，延迟会非线性恶化。

### Amdahl's Law: The Serial Limit

$$
S = \frac{1}{(1-p) + p/s}
$$

若只有 $p=90\%$ 的工作可并行，串行部分占 10%，那么即使并行部分无限加速（$s \to \infty$），整体加速比最多也只有 $1/0.1 = 10$ 倍。内核性能里常见的“串行部分”包括：单个全局锁、单队列、单线程 `fsync`、必须顺序执行的日志提交。**先找串行段，再加核。**

### Tail Latency Amplification

若一次请求扇出到 $N$ 个下游，每个下游有 $p$ 的概率变慢（相互独立），则至少一个变慢的概率是：

$$
P_{\text{slow}} = 1 - (1-p)^N
$$

单下游慢概率 1% 看似很低，扇出 10 个后至少一个慢的概率约 9.6%。解释了两个常见现象：**微服务调用链越长，P99 越差**；以及为什么“减少一次下游调用”往往比“把下游优化 10%”更有效。手段包括：减少扇出、并行改串行前先评估、隔离慢依赖（舱壁/线程池隔离）、必要时对冲请求。

## Tuning Loop: Make It an Experiment

<div style="text-align: center;">

![调优闭环](../img/linux-perf-tuning-loop.svg)

</div>

<p style="text-align: center;">图 2. 调优闭环：目标与基线 → 假设 → 单变量改动 → 同负载复测 → 决策；变化的作用范围越靠右，越需要谨慎和回滚预案。</p>

### 1. Set the Target and Baseline

把目标写成可测的数字，而不是“快一点”：

- 吞吐：QPS / 每秒处理字节数；
- 延迟：P50 / P99 / P999，而不是平均值；
- 成本：每请求 CPU 时间、每万请求的机器成本；
- 稳定性：错误率、超时率、OOM 次数、限流次数。

基线至少跑 3 轮，记录每轮的分布；用同一份数据、同样的并发、同样的预热。不要拿“优化后最好的一次”对比“优化前最差的一次”。

### 2. Write the Hypothesis

在改动之前先写下：“我认为瓶颈是 ____，改 ____ 之后，指标 ____ 应该下降/上升，而 ____ 不应恶化。”如果改完指标没按预测动，先回去检查假设，而不是继续加码。

假设要落到机制上：是 TCP 接收窗口不足？是 cgroup CPU quota 在周期开头被抢光？是 dirty page 回写阻塞了 `fsync`？是磁盘队列深度不够？**机制不清的改动，即使这次碰巧变快，也无法复用。**

### 3. Change One Variable

按“作用范围从小到大”改：应用代码 → 库/运行时 → cgroup → 进程级 → 全局 sysctl → boot/内核。一次只改一个；如果必须改多个（例如内核升级带来的默认值变化），把它们当作组合实验并在记录中写明。

记录改动前后的完整配置（`sysctl -a`、`/sys/fs/cgroup/...`、挂载选项、内核版本、驱动版本），否则下次无法复现。

### 4. Re-measure Under the Same Load

- 同负载模型：同样的请求分布、数据量、并发数、cache 预热；
- 同环境：同一台机器/同规格实例、同样核数、同样后台负载；
- 同统计口径：用同一个工具、同一采样窗口、同一套分位数；
- 看三层指标：业务（吞吐/错误率/P99）、资源（PSI/util/队列）、机制（perf/ftrace/eBPF/计数器）；
- 多轮取分布，关注方差与尾部，不要只报均值。

### 5. Decide: Keep, Roll Back, or Investigate

- 改善且无副作用 → 固化到配置管理/代码，写明原因和适用边界；
- 无改善或恶化 → 立即回滚，回到假设；
- 指标互相打架（例如 P99 降了但吞吐也降了）→ 不算成功，继续定位；
- 结果不稳定 → 检查噪声、限流、其他租户、采样偏差。

## How to Measure: Avoid a Benchmark That Lies

调优闭环里最容易失效的一步，是“同负载复测”。很多调优结论不是被内核机制推翻的，而是被**错误的压测方法**制造出来的。这一节只讲最常让尾延迟结论失真的几件事。

### Open-Loop vs Closed-Loop: Coordinated Omission

两种压测模型的区别不在“并发数”，而在**客户端是否因为服务端变慢而少发请求**：

- **闭环（closed-loop）**：固定并发数，每个虚拟用户等上一个响应回来再发下一个。服务端一停顿，客户端也跟着停，于是“停顿期间本应发出并变慢的请求”根本没有被发出来；统计出来的 P99 会系统性偏乐观。这种偏差叫 **coordinated omission**。
- **开环（open-loop）**：按固定到达率持续发请求，不管服务端是否已经变慢。服务端停顿后，延迟会在队列里累积并被如实记到后续请求的耗时上，更适合评估 P99/P999 和“突发流量”。

实践建议：

- 评估尾延迟时优先用恒定到达率的负载生成器（如支持固定速率的 `wrk2` 一类工具），或至少把“达到的吞吐”和“延迟”一起报告：**脱离吞吐谈延迟没有意义**。
- 闭环压测不是不能用，但它回答的是“固定并发下能跑多快”；不要拿闭环 P99 去承诺开放流量下的 SLO。
- `fio` 的 `iodepth`、`numjobs` 也是闭环并发；要测恒定到达率/突发，需要显式使用速率限制类参数，或在报告里注明负载模型。

### Warmup, Steady State and Noise

- **丢弃预热阶段**：JIT、连接池、页缓存、分支预测、自动扩缩容都需要时间进入稳态；把前几秒的冷启动算进 P99，得到的只是启动成本。
- **拉长采样窗口**：P99 要有足够样本才有意义。只有 100 个请求时，P99 基本就是最大值；需要几百到上千个落在尾部的样本，P999 还需要更多。
- **多轮取分布**：至少 3 轮基线，报告每轮结果的中位数/离散程度；如果优化前后差异小于轮间波动，就没有证据说“变快了”。
- **做 A/A 对照**：同一配置连续跑两轮，先测出这台机器、这个负载生成器本身的噪声底。改动小于噪声底时，别急着归因。
- **检查负载生成器**：客户端 CPU、网卡、临时端口、连接数、TLS 握手、GC 都可能是瓶颈；压测机和服务端分开，压测机也要看 `top`/`ss`/重传，别把“打不上去”误判成服务端慢。
- **锁定环境变量**：CPU 频率策略、后台任务、其他容器、NUMA 放置、是否复用连接、请求数据分布（缓存命中率会被数据分布放大或掩盖）都要在基线里写明。

### Sanity Check with Little's Law

用上文成本模型里的 Little 定律检查测量是否自洽：

$$
L = \lambda \times W
$$

例如压测报告 1000 QPS、平均延迟 50 ms，则平均应有 $1000 \times 0.05 = 50$ 个请求在途。如果负载生成器只有 20 并发，这组数字就对不上——要么并发统计口径不同，要么延迟里漏掉了排队/超时请求，要么客户端早已饱和。**数字自相矛盾的压测，结果不能拿来做调优决策。**

### A Minimal Measurement Record

每次改动至少留下这一行记录：

| 字段 | 示例 |
| --- | --- |
| 假设 | `cpu.max` quota 太小，补少量 quota 后 P99 应下降 |
| 负载模型 | 开环 2000 QPS / 复用连接 / 70% 读 30% 写 |
| 基线（3 轮） | 吞吐 1980 QPS，P50 8ms，P99 120ms，`nr_throttled` 12/s |
| 改动 | `cpu.max` 从 `50000 100000` 调到 `70000 100000` |
| 复测（3 轮） | 吞吐 1995 QPS，P50 8ms，P99 42ms，`nr_throttled` 0 |
| 副作用 | 节点 CPU 利用率 +8%，无错误率上升 |
| 结论 | 保留；写入变更记录并标注适用边界 |

没有这张表，下一次只记得“调了某个参数”，却不知道当时负载、基线和副作用，调优就无法积累成组织能力。

## cgroup v2 and Container Tuning

容器和 Kubernetes 里的性能问题，最终都要落到 cgroup v2 文件上。**优先在 cgroup 层调，而不是改宿主机全局 sysctl**：作用域清晰、随服务发布回滚、不会误伤同机其它租户。

先确认自己在看哪个 cgroup：

```shell
cat /proc/<pid>/cgroup              # 进程所属的 cgroup 路径
ls /sys/fs/cgroup/<path>/           # 确认控制器已启用（cgroup.controllers）
cat /sys/fs/cgroup/<path>/cpu.stat
cat /sys/fs/cgroup/<path>/cpu.pressure
cat /sys/fs/cgroup/<path>/memory.events
cat /sys/fs/cgroup/<path>/io.stat
```

### CPU: weight Is Share, max Is a Hard Ceiling

| 文件 | v7.2.7 语义 | 何时用 | 关键证据 |
| --- | --- | --- | --- |
| `cpu.weight` | 相对份额，默认 100，范围 1–10000；只在兄弟 cgroup 争用 CPU 时生效 | 同一节点多个服务公平分 CPU | `cpu.pressure`、节点 CPU 饱和、各容器实际用量 |
| `cpu.max` | `$MAX $PERIOD`，默认 `max 100000`；每个 period（微秒）最多用 `$MAX` 微秒 | 需要硬上限的租户/服务 | `cpu.stat` 的 `nr_periods`、`nr_throttled`、`throttled_usec` |
| `cpu.max.burst` | 默认 0，范围 `[0, $MAX]`；允许短时使用累积的突发额度 | 短时尖峰但长期不超配额 | `cpu.stat` 的 `nr_bursts`、`burst_usec` |
| `cpuset.cpus` / `cpuset.mems` | 绑定 CPU 集合与 NUMA 内存节点 | 延迟敏感、NUMA 局部性 | `Cpus_allowed_list`、`Mems_allowed_list`、`numastat` |

最常见的误判是：**节点 CPU 很闲，容器却被限流**。节点空闲不代表这个 cgroup 没撞到 `cpu.max` 的周期上限；先看 `nr_throttled`/`throttled_usec` 是否在涨，再决定是提高 quota、扩大 period、设置合理 burst，还是回到 `cpu.weight` 做份额分配。`cpu.max` 只作用于 fair-class 调度；`cpu.weight` 也不是“核数”。

### Memory: high Throttles, max Kills

| 文件 | 语义 | 误用后的表现 | 看什么 |
| --- | --- | --- | --- |
| `memory.high` | 默认 `max`；超过后进程被 throttle 并承受重回收压力；不触发 OOM killer，极端情况可能短暂突破 | 容器变慢、PSI 上升，但没被杀 | `memory.events` 的 `high`、`memory.pressure`、`memory.stat` |
| `memory.max` | 默认 `max`；硬上限，到顶且无法回收时触发 cgroup OOM | 容器 `OOMKilled`，宿主机却还有空闲内存 | `memory.events` 的 `max`/`oom`/`oom_kill`、`memory.peak` |
| `memory.min` | 硬保护下界，尽力保证不低于它 | 兄弟 cgroup 争抢时仍被回收 | `memory.stat`、各层 `memory.min` 是否超配 |
| `memory.low` | 尽力而为的保护下界，比 min 弱 | 保护效果不如预期 | `memory.events` 的 `low`、`memory.stat` |
| `memory.oom.group` | 触发 OOM 时是否杀掉整个 cgroup | 业务进程部分存活、状态不一致 | `memory.events` 的 `oom_group_kill` |

排查顺序是：先看 `memory.events` 和 `memory.pressure` 判断是 **high 节流**还是 **max OOM**，再看 `memory.stat` 分清 anon/file/kernel 各占多少；`memory.high` 是软限，适合作为“提前施压”的缓冲，不要把它设得刚好等于工作集，否则会让进程长期处于回收节流状态。

### I/O and PIDs

- **`io.max`**：按设备写 `rbps` / `wbps` / `riops` / `wiops` 上限，例如 `echo "8:16 rbps=2097152 wiops=120" > io.max`。它是**延迟 I/O**，不是丢 I/O：超限后请求排队变慢，应用看到的是延迟上升，而不是错误率上升；用 `io.stat`、`io.pressure` 验证是否真被限。
- **`io.weight`**：默认 100 的相对权重；它需要底层成本模型/调度器的支持（如 iocost 或 BFQ），不是所有设备开箱即按权重分配。先看 `io.cost.*` 与 `/sys/block/<dev>/queue/scheduler` 的实际状态。
- **`pids.max`**：默认 `max`；限制的是 cgroup 内的 task 数（进程和线程都算）。Java/Go 线程池暴涨、fork 炸弹都会被它挡住；用 `pids.current`、`pids.peak` 看是否接近上限。
- **`cpu.pressure` / `memory.pressure` / `io.pressure`**：每个 cgroup 自己的 PSI，比节点级 PSI 更适合定位是哪个服务在受迫；容器内优先看这三个文件。

### Mapping Kubernetes Requests and Limits to cgroups

Kubernetes 的 QoS 与 requests/limits 最终会由容器运行时翻译成 cgroup 配置，但具体文件取决于运行时、cgroup 驱动（systemd/cgroupfs）和特性开关；**排查时以容器内实际可见的 cgroup 文件为准**，不要只凭 YAML 推断。

| K8s 配置 | 通常落到的 cgroup 语义 | 排查重点 |
| --- | --- | --- |
| CPU limit | `cpu.max`（quota/period） | `nr_throttled` 增长说明被限流；节点空闲也可能发生 |
| CPU request | 调度保证 + 相对权重（如 `cpu.weight`） | 节点争用时看 `cpu.pressure` 与同节点邻居 |
| Memory limit | `memory.max` | `OOMKilled` 先查 `memory.events` 的 `oom_kill`，不是宿主机 OOM |
| Memory request | 调度保证，部分配置通过 `memory.min`/`low` 做保护 | 检查实际 `memory.min`/`low` 是否被设置，不要假设自动有硬保护 |
| Guaranteed QoS + cpuset | `cpuset.cpus` / `cpuset.mems` | NUMA 局部性与核隔离；只绑 CPU 不绑内存会造成远端访存 |
| Pod I/O 限制（若启用） | `io.max` / 文件系统配额 | `io.stat`、`io.pressure` 与 `io.max` 配置是否生效 |

几条容器调优纪律：

1. **先看容器自己的 cgroup，再看宿主机**。宿主机 `free` 很充足时，容器仍可能因 `memory.max` OOM；宿主机 CPU 很闲时，容器仍可能被 `cpu.max` 限流。
2. **`requests` 是调度与份额，`limits` 是上限**。把 CPU limit 设得太贴近平均负载，会把正常抖动变成周期性 throttling；把 memory limit 设得低于真实工作集，只会把慢变成 OOM。
3. **关注 sidecar 与 init 容器**：同一个 Pod 里每个容器是独立 cgroup；sidecar 的 CPU/内存限额、日志采集和重试风暴可能拖慢主容器。
4. **区分节点级与容器级压力**：节点 PSI 高可能是 noisy neighbor 或宿主机任务；容器 PSI 高才直接指向该服务自己的配额/工作集。
5. **变更要能回滚**：改 cgroup 文件后记录旧值，复测 `cpu.stat`/`memory.events`/`io.stat` 与业务 P99；不要在生产上直接改宿主机全局参数来“绕过”容器限额。

更多 cgroup 接口与委派细节见 [cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)、[memcg](/docs/CS/OS/Linux/mm/memcg.md) 与 [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) 的 Case 1、Case 6、Case 12。

## Linux 7.2.7 Default Knobs Worth Knowing

这一节不是参数大全，而是**容易照着旧资料配错**的默认值与作用域。所有数字都以 v7.2.7 源码为准；发行版可能通过配置或启动参数覆盖，改前先读实际值。

### CPU Scheduling

7.2.7 的普通进程调度使用 EEVDF。旧的 `sched_latency_ns` / `sched_min_granularity_ns` 已不在当前调度器中；现在的基础片长由 `sysctl_sched_base_slice` 控制：

```c
/* kernel/sched/fair.c */
unsigned int sysctl_sched_base_slice = 700000ULL; /* 0.7 ms，归一化值 */
```

调度器初始化时会按 `sysctl_sched_tunable_scaling` 缩放，默认 `SCHED_TUNABLESCALING_LOG`，即乘以 `1 + ilog2(ncpus)`。因此 8 核机器上初始片长约 2.8 ms，64 核约 4.9 ms；实际运行值可在 debugfs 中查看（需要内核开启 `CONFIG_SCHED_DEBUG`）：

```shell
cat /sys/kernel/debug/sched/base_slice_ns
```

它不是 `/proc/sys/kernel/...` 下的 sysctl。片长调小会改善唤醒抢占延迟，但增加切换与 cache 抖动；调大适合批处理吞吐，但让交互/延迟敏感任务等更久。**别照搬“把 slice 调到 1ms”这类旧建议，先看机器核数与实际值。**

cgroup v2 侧：

- `cpu.weight`：相对份额，默认 100，范围 1–10000；只在 CPU 争用时起作用，不能当作上限；
- `cpu.max`：`quota period` 硬上限，例如 `50000 100000` 表示每 100 ms 最多 50 ms；超过会被 throttling，配 `cpu.stat` 的 `nr_throttled` / `throttled_usec` 看；
- RT 带宽：7.2.7 中 `sched_rt_period_us` 与 `sched_rt_runtime_us` 初始值都是 `1000000`（1 s）。`sched_rt_runtime_exceeded()` 在 `runtime >= period` 时直接返回 0，因此默认并不做 RT 节流；如果系统依赖 RT 节流给普通任务留时间，需要显式把 runtime 设小于 period（并理解 `RT_GROUP_SCHED` 的分组语义），不要假设默认留了 5%。

更多调度器机制见 [调度深化](/docs/CS/OS/Linux/proc/sched-detail.md) 与 [CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md)。

### Memory and Writeback

```c
/* mm/page-writeback.c */
static int dirty_background_ratio = 10;
static int vm_dirty_ratio = 20;
unsigned int dirty_writeback_interval = 5 * 100;   /* 5 s */
unsigned int dirty_expire_interval = 30 * 100;     /* 30 s */
```

- `vm.dirty_background_ratio=10`：脏页超过可脏内存 10% 时唤醒后台回写；`vm.dirty_ratio=20` 时写者被强制节流并参与回写；
- `vm.dirty_bytes` 与 ratio 互斥：写入 `dirty_bytes` 会把 `dirty_ratio` 清零，反之亦然。高内存机器别只盯 ratio，page cache 很大时 20% 可能是巨大的绝对量；
- `dirty_writeback_centisecs`（默认 500，即 5 s）控制回写线程唤醒周期；`dirty_expire_centisecs`（默认 3000，即 30 s）控制脏页最长“过期”时间；
- `vm.overcommit_memory` 默认 0（`OVERCOMMIT_GUESS`，启发式）；1 总是允许；2 严格按 `CommitLimit` 拒绝。不要为了“避免 OOM”盲目设 2，它会让 `mmap`/`fork` 更容易直接失败；
- `vm.min_free_kbytes` 启动时按低端内存的平方根计算并 clamp 到 `[128, 262144]` KiB；手动调大可以缓解紧急回收，但太大会浪费内存，先看 `/proc/zoneinfo` 的 watermark 和 `/proc/pressure/memory`；
- THP 的 `enabled` 取决于内核编译配置；7.2.7 的 `defrag` 默认带 `madvise` 语义（`REQ_MADV` + `khugepaged`），不是全局 `always`。

写回和内存机制详见 [Memory](/docs/CS/OS/Linux/Performance/Memory.md)。

### Block Layer

- 通用块层默认队列深度 `BLKDEV_DEFAULT_RQ = 128`；但驱动可通过 `set->queue_depth` 覆盖，例如 NVMe 使用 `min(ctrl->sqsize, BLK_MQ_MAX_DEPTH - 1)`。实际值以 `/sys/block/<dev>/queue/nr_requests` 为准；
- `read_ahead_kb` 初始为 128 KiB（`VM_READAHEAD_PAGES`），顺序读可评估调大，随机读通常应保持小值；文件系统/设备可以在 `bdi->ra_pages` 上再调整；
- 调度器默认：单队列设备优先 `mq-deadline`，多队列设备默认 `none`（失败回退 `none`）；`bfq` 才尊重 `ionice`。`elevator=` 启动参数在 7.2.7 已不再生效并会打印警告，改用 `/sys/block/<dev>/queue/scheduler`；
- cgroup v2 的 `io.max`（字节/IOPS 上限）比全局调度器更细，`io.weight` 是相对权重。

详见 [I/O 排查](/docs/CS/OS/Linux/Performance/IO.md) 与 [存储与块层](/docs/CS/OS/Linux/dev/storage.md)。

### Network

7.2.7 里几个容易沿用旧笔记的值：

- `net.core.somaxconn = 4096`（`SOMAXCONN` 定义；5.4 之前是 128）；listen backlog 取应用 `backlog` 与它的较小值；
- `net.core.rmem_max = net.core.wmem_max = 4 MiB`（`4 << 20`），但 `rmem_default`/`wmem_default` 仍由 `SKB_TRUESIZE(256) × 256` 得到约 208 KiB 量级；很多旧文档还写着 212992，那是旧默认上限；
- TCP 自动调优的上限来自 `tcp_rmem[2]` / `tcp_wmem[2]`，启动时按空闲内存的 1/128 计算，再分别封顶 32 MiB（接收）和 4 MiB（发送）。**手动 `setsockopt(SO_RCVBUF/SO_SNDBUF)` 会加锁并关闭对应的自动调优**，不是“设了更大就更好”；
- `net.ipv4.tcp_tw_reuse = 2` 默认只对 loopback 生效（`1` 才是全局开启，且有 PAWS/NAT 边界，不要作为连接池替代品）；`tcp_slow_start_after_idle = 1` 默认会在空闲后重置 cwnd；
- `tcp_congestion_control` 的可用值与默认值取决于内核配置，先读 `sysctl net.ipv4.tcp_available_congestion_control` 和实际值；BBR 适合高 BDP/有丢包的链路，不是所有内网短连接的通用加速器。

更多网络默认值与排障见 [Network](/docs/CS/OS/Linux/Performance/Network.md) 与 [TCP 缓冲内存](/docs/CS/OS/Linux/net/TCP/Buffer.md)。

### Scope and Rollback Cheat Sheet

| 改动 | 生效范围 | 回滚方式 | 主要风险 |
| --- | --- | --- | --- |
| 应用/库配置 | 单服务/单进程 | 发布回退、改配置 | 低 |
| cgroup v2 文件 | 一个 cgroup 子树 | 写回原值 | 中，可能限流/回收 |
| `nice`/`chrt`/`taskset`/`ionice` | 单进程/单机 | 恢复调度属性/重启 | 中，RT 可能饿死其他任务 |
| `/proc/irq/*/smp_affinity` | 单机中断 | 恢复掩码或重启 irqbalance | 中，配错丢中断/偏核 |
| 全局 sysctl | 整台机器/初始 netns | `sysctl -w` 改回并清理配置文件 | 高，影响所有进程 |
| boot 参数 / 内核配置 | 整台机器，重启生效 | 改回启动项并重启 | 最高，可能无法启动 |

## Common Anti-Patterns

| 反模式 | 为什么错 | 正确做法 |
| --- | --- | --- |
| 先把网上的 `sysctl.conf` 整份抄进去 | 参数相互耦合，旧默认值可能已失效 | 一次只改一个，并写明原因与版本 |
| 只看利用率，不看等待 | 60% CPU 也可能在排队；100% 也可能在空转 | 看 PSI、run queue、队列深度与尾延迟 |
| 把 cgroup `cpu.max` 当“CPU 核数”用 | quota 是周期内硬上限，会 throttling | 相对份额用 `cpu.weight`，上限留余量 |
| 无脑调大 socket 缓冲 | 手动 `setsockopt` 关闭自动调优，内存膨胀 | 先确认瓶颈是 BDP 还是丢包，优先自动调优 |
| 看到 `iowait` 高就换盘 | 可能是 NFS、swap 或云盘额度 | 按 I/O 篇的 Pattern 1–4 逐项排除 |
| 看到 load 高就加 CPU | load 包含 D 状态任务 | 先看 `/proc/[pid]/stat` 状态与 PSI |
| 把内存用来做 cache 就认为浪费 | 页缓存是可回收的 MemAvailable | 看 `MemAvailable`、PSI 与 direct reclaim |
| 同时改应用、内核、部署 | 无法归因，出问题无法回滚 | 单变量、同负载、多轮复测 |

## Links

- [Performance 总纲](/docs/CS/OS/Linux/Performance/README.md)
- [性能原理：延迟在内核哪一步产生](/docs/CS/OS/Linux/Performance/Principles.md)
- [性能案例集：从症状到机制](/docs/CS/OS/Linux/Performance/Cases.md)
- [按业务场景调优：Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)
- [CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md)
- [内存排查](/docs/CS/OS/Linux/Performance/Memory.md)
- [I/O 排查](/docs/CS/OS/Linux/Performance/IO.md)
- [网络排查](/docs/CS/OS/Linux/Performance/Network.md)
- [调度深化](/docs/CS/OS/Linux/proc/sched-detail.md)
- [eBPF 内核实现](/docs/CS/OS/Linux/eBPF.md)
- [存储与块层](/docs/CS/OS/Linux/dev/storage.md)
- [cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)
- [memcg](/docs/CS/OS/Linux/mm/memcg.md)
- [load average 源码剖析](/docs/CS/OS/Linux/performance.md)
- [Tools 导航](/docs/CS/OS/Linux/Tools/README.md)

## References

1. [Linux Kernel Documentation — Scheduler](https://www.kernel.org/doc/html/latest/scheduler/index.html)
2. [Linux Kernel Documentation — CFS/EEVDF Design](https://www.kernel.org/doc/html/latest/scheduler/sched-design-CFS.html)
3. [Linux Kernel Documentation — Admin Guide: sysctl](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/index.html)
4. [Linux Kernel Documentation — Block Layer](https://www.kernel.org/doc/html/latest/block/index.html)
5. [Linux Kernel Documentation — Networking](https://www.kernel.org/doc/html/latest/networking/index.html)
6. [Linux Load Averages: Solving the Mystery — Brendan Gregg](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html)
7. [A Systematic Method for Performance Tuning — Brendan Gregg](https://www.brendangregg.com/blog/2016/02/a-systematic-method-for-performance-tuning.html)
8. [Systems Performance — Brendan Gregg](https://www.brendangregg.com/books/systems_performance/)