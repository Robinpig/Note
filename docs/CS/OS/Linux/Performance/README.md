## Introduction

Linux 性能排查最容易犯的错，不是"不会用工具"，而是**在错误的层面上优化**。CPU 使用率只有 30% 却说"CPU 不够"、看到 load 很高就加机器、看到 `free` 显示还有 10G 内存就认为内存充足——这些都不是工具问题，是**没有先回答"瓶颈在哪个资源维度上"**。

这个目录回答的就是这个问题。它把性能排查拆成**四个资源维度**——CPU、内存、I/O、网络——每一维独立成篇，但更重要的是它们共享同一套排查纪律：

1. **先定性，再定位，最后优化**。定性是"这到底是不是性能问题、瓶颈在哪一维"；定位是"哪个进程、哪段代码、哪个内核机制"；优化是"改什么"。跳过定性直接优化，等于在错误维度上使劲。
2. **区分"利用率"和"等待"**。利用率回答"资源忙不忙"，等待回答"任务被卡了多久"。这两个指标经常背离，而**等待时间才是用户体感的来源**。这正是 [PSI](/docs/CS/OS/Linux/mm/PSI.md) 存在的理由——它不问利用率，只问"有多少时间因为资源不足而在排队"。
3. **区分"系统整体"和"单个进程"**。同一个 load 值，可能来自 100 个进程各忙一点，也可能来自 1 个进程卡死。定位必须能落到进程级。
4. **每一次调优都要有前后对照**。没有基线的性能改动是在赌。

定位到瓶颈之后怎么改，见专门的 [性能优化](/docs/CS/OS/Linux/Performance/Tuning.md)：五级杠杆、Little/Amdahl 成本模型、7.2.7 容易踩坑的默认值与单变量实验闭环。想先弄明白延迟在内核的哪一步产生，读 [性能原理](/docs/CS/OS/Linux/Performance/Principles.md)；想按完整场景走一遍“症状 → 证据 → 机制 → 修复”，读 [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md)；想按业务形态直接查优化顺序，读 [场景手册 Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)。

## Four Resource Dimensions

四篇分册不是四篇互不相干的工具手册，而是**排查路径上的四个阶段**。典型的一次线上排查会依次经过它们：

| 维度 | 典型症状 | 核心指标 | 分册 |
| --- | --- | --- | --- |
| CPU | 响应慢、吞吐上不去、CPU 100% | user/system/iowait、run queue 长度、上下文切换 | [CPU](/docs/CS/OS/Linux/Performance/CPU.md) |
| 内存 | OOM 被杀、分配变慢、swap 抖动 | MemAvailable、PSI memory、direct reclaim 次数 | [Memory](/docs/CS/OS/Linux/Performance/Memory.md) |
| I/O | 磁盘打满、D 状态进程堆积、fsync 慢 | await、aqu-sz、%util、脏页比例 | [IO](/docs/CS/OS/Linux/Performance/IO.md) |
| 网络 | 连接超时、丢包、重传、吞吐不达标 | 重传率、RTT、softnet backlog、socket 缓冲 | [Network](/docs/CS/OS/Linux/Performance/Network.md) |

分册之间不是并列关系，而是**存在耦合**：磁盘慢会让进程进入 D 状态（不可中断睡眠），把 load average 推高、让 CPU 看起来"在等 I/O"，于是 CPU 排查被误导；内存紧张触发 swap 后，swap 的读 I/O 同样会伪装成"磁盘问题"。所以分册里都会显式指出**哪些指标会跨维度伪装**，以及如何辨别。

## The Diagnostic Order

排查不是四维并行铺开，而是有严格的收敛顺序。先看系统层，判断瓶颈维度；再进进程层；最后进内核机制层。

<div style="text-align: center;">

![性能排查的收敛顺序](../img/linux-perf-diagnostic.svg)

</div>

<p style="text-align: center;">图 1. 性能排查的收敛顺序：从确认问题、拉基线到系统层四维定性，再进进程层与机制层；验证无效时回到第 2 步换维度，而不是继续在错误方向上深挖。</p>

**第 0 步：先确认这是不是性能问题。** 请求变慢可能是依赖方挂了、DNS 解析失败、证书过期、连接池耗尽。先看一眼 5xx 比例和上游依赖，把非性能问题排除掉再往下走。

**第 1 步：拉基线。** 性能问题的判断是相对的。"这个接口 P99 是 800ms"——是慢还是可接受？只有拿它跟历史曲线、跟同集群正常实例比，才有意义。没有基线就动手优化，等于闭着眼睛调参。

**第 2 步：系统层定性，四维全扫。** 这一步的纪律是**不要只看一维**。最常见的误判路径是：load 高 → 认定 CPU 不够 → 加 CPU → 毫无改善，因为真正卡在磁盘或网络。四个维度都扫一遍，代价很低（几条命令），但能避免完全错误的方向。

**第 3 步：进程层定位。** 确认了维度，再问"谁在吃"。CPU 维度看 `top`/`pidstat` 的进程排名，I/O 维度看 `iotop`/`pidstat -d`，内存维度看 RSS 排名。定位到进程和它的线程、文件描述符、fd 状态。

**第 4 步：机制层归因。** 到这一步才轮到 `perf`/`ftrace`/`eBPF` 这类重量级工具——它们能告诉你"这个进程的时间花在哪个函数上"，但成本高，在没定性之前用就是大海捞针。

**第 5 步：验证与调优。** 一次只改一处，改完复测同样的指标。有条件的话，用 `wrk`/`fio` 之类可控压测工具制造稳定负载再对比。

## From Diagnosis to Optimization

排查到瓶颈维度只完成了一半；真正动手改时，进入 [性能优化](/docs/CS/OS/Linux/Performance/Tuning.md)。它把优化拆成五级杠杆，按“收益从确定到不确定、影响面从小到大”排序：

| 层级 | 做什么 | 典型手段 |
| --- | --- | --- |
| L0 去掉工作 | 让工作直接消失 | 降复杂度、合批、去拷贝、连接池、缓存 |
| L1 重叠等待 | 把等待藏到计算后面 | 异步 `io_uring`、流水线、预取、按 Little 定律配并发 |
| L2 贴合硬件 | 数据离执行单元更近 | NUMA/绑核、cache line、大页、零拷贝、XDP/kTLS |
| L3 调内核机制 | 让默认机制适配负载 | cgroup v2 → 进程级 → 全局 sysctl → boot 参数 |
| L4 加资源 | 真饱和时才扩 | 加 CPU/内存/NVMe/带宽/实例 |

三条纪律：**先写目标与基线；一次只改一个变量；每个改动都能回滚并复测**。Tuning 篇同时列出 7.2.7 值得核实的默认值（EEVDF `base_slice`、RT 带宽、脏页比例、socket 缓冲上限、块队列深度）与成本模型（Little 定律、Amdahl 定律、尾延迟扇出），避免拿旧内核/旧博客的数字直接套。动手前先看其中的 **How to Measure**（开环 vs 闭环、coordinated omission、warmup 与噪声底）与 **cgroup v2 and Container Tuning**（`cpu.max`/`memory.high`/`io.max` 与 K8s requests/limits 映射）；这两节决定“测得对不对”和“在哪个作用域改”。

## From Mechanism to Cases

工具与参数只是表层，真正决定延迟形状的是内核路径上的排队与反压。两篇配套页把这层讲透：

| 页面 | 回答的问题 | 怎么读 |
| --- | --- | --- |
| [性能原理](/docs/CS/OS/Linux/Performance/Principles.md) | 延迟在调度、内存、块层、网络、观测探针的哪一步产生？ | 先看图 1 的“延迟账单”，再按五条主线读源码入口与计数器；深挖看 EEVDF（图 2）、分配慢路径（图 3）、跨路径背压（图 4） |
| [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) | 同一个症状为什么会指向不同机制？完整排查长什么样？ | 先按图 1 的案例地图找卡，再读 8 个核心 + 11 个进阶案例（共 19 个）；最后按 Cross-Subsystem Case Chains（图 2）与 Case-to-Subsystem Matrix 串到各子系统分册 |
| [场景手册 Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md) | 我这类业务先看什么、先改哪一级杠杆？ | 按 API 网关、数据库、缓存、消息队列、批处理、K8s 六类场景读“先看什么 → 按杠杆排序 → 常见误判 → 对应案例” |

Principles 篇把 7.2.7 的关键路径串起来，并给出三篇源码级深挖：EEVDF 的 lag/deadline/vprot 与唤醒选核（`__schedule()` → `pick_eevdf()`）、`__alloc_pages_slowpath()` 的重试/压缩/refault/MGLRU、`blk_mq_submit_bio()` 的 tag 与队列反压、`net_rx_action()` 的 budget/time_limit 与 TCP 接收窗口，以及跨路径的“准入队列 + 额度 + 完成释放”背压模型。Cases 篇再用八个核心案例（CPU quota 节流、D 状态 load、软中断单核、伪共享、脏页回写尖刺、memcg OOM、单流窗口、探针开销）与十一个进阶案例（THP 直接压缩、页缓存 refault、io_uring SQPOLL、NUMA 不均衡、conntrack 表满、TIME_WAIT/端口耗尽、K8s 周期抖动、off-CPU 等待、overlayfs/FUSE/NFS、网卡多队列、zswap/DAMON）把这些机制放回现场；如果已经知道业务形态，用 [Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md) 按场景串起五级杠杆。

## Layered Observability: What Each Layer Answers

不同观测层次回答的是不同问题。混用层次是排查走弯路的第二个原因。

| 层次 | 回答的问题 | 典型手段 | 成本 |
| --- | --- | --- | --- |
| 系统层 | 哪个资源维度饱和了？ | `top`/`vmstat`/`iostat`/`sar`/`/proc/pressure` | 极低 |
| 进程层 | 哪个进程/线程在消耗？ | `top -H`、`pidstat`、`iotop`、`smaps` | 低 |
| 线程/调用栈层 | 它在做什么？卡在哪？ | `perf top`、`perf record` + FlameGraph、`gdb` | 中 |
| 内核机制层 | 内核为什么这样调度/回收？ | `ftrace`、`bpftrace`、`eBPF`、内核源码 | 高 |

**成本是递增的，定位精度也是递增的**。正确做法是从上往下走，在能满足问题的最低层次停下。

## Tool Selection by Symptom

工具不是按"强弱"选的，是按"能回答什么问题"选的。

<div style="text-align: center;">

![按症状选工具](../img/linux-perf-tools.svg)

</div>

<p style="text-align: center;">图 2. 按症状选工具：先明确要回答的问题，再挑能回答它的最低成本工具；不要一上来就上 perf record / bpftrace，把手段当目的。</p>

这些工具的**机制**（怎么实现、探针怎么下、数据怎么读）另有笔记负责，本目录不重复：`perf` 的 `perf_event_open` 与采样模型见 [Perf](/docs/CS/OS/Linux/Tools/Perf.md)，内核追踪见 [ftrace](/docs/CS/OS/Linux/Tools/ftrace.md)，动态插桩见 [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)，系统调用跟踪见 [strace](/docs/CS/OS/Linux/Tools/strace.md)，命令速查见 [Tools](/docs/CS/OS/Linux/Tools/Tools.md)。

## Cross-Dimension Masquerading

这一节是本目录最值钱的部分：**同一个表象可能由完全不同的维度引起**，以及如何区分。

最经典的例子是 **load average 高但 CPU 很闲**。load 统计的不只是可运行任务，还包括处于**不可中断睡眠（D 状态）**的任务——所以磁盘 I/O 阻塞会把 load 推高，而此时 CPU 可能完全空闲。照着 CPU 使用率排查会彻底跑偏。完整的源码级剖析（`scheduler_tick` → `calc_global_load_tick` → `calc_load_fold_active` 如何把 `nr_uninterruptible` 计入）见 [performance](/docs/CS/OS/Linux/performance.md)。

| 观察到的表象 | 可能的真实原因（易误判方向） | 辨别方法 |
| --- | --- | --- |
| load 高、CPU 空闲 | D 状态堆积：磁盘/网络阻塞 | 看 `/proc/[pid]/stat` 的状态字段；`iostat` 是否有 await 高企 |
| CPU 100%、进程找不到 | 内核态开销：软中断（`ksoftirqd`）、中断风暴 | `top` 里 `si` 高、用户态 `%us` 低 → 查 `/proc/softirqs` |
| CPU 100%、`top` 显示某进程高 | 该进程是多线程，每个线程都占一核 | `top -H` 看线程级；注意 `top` 汇总口径 |
| 内存充足但分配变慢 | direct reclaim 卡在回收/压缩 | PSI memory 的 `some`/`full` 非零，而非 `free` 值 |
| 磁盘 await 高、%util 低 | 设备本身慢（降级盘、热降频、坏道） | 高 await + 低吞吐 = 单请求慢，不是排队 |
| 磁盘 %util 100% 但不慢 | NVMe 并行处理，`%util` 语义失真 | 看 `await` + `aqu-sz`，别信 `%util` |
| 网络超时、QPS 上不去 | 接收队列溢出丢包，不是带宽不足 | `/proc/net/softnet_stat` 的 dropped 计数 |
| P99 抖动、均值正常 | GC 停顿、大页 compaction、direct reclaim | 看 P99/P999 而非均值；`vmstat` 的 `si/so` |

## Cross-Layer Correspondence

这个目录和知识库里其它部分的关系是**方法论与机制的分工**：

- **诊断指标怎么算出来的** —— [performance](/docs/CS/OS/Linux/performance.md) 深入 `scheduler_tick` 与 `/proc/loadavg`，讲清 load average 三个数的源码来路；本目录讲怎么用这些数字。
- **被观测对象的机制** —— CPU 侧看 [proc/sche.md](/docs/CS/OS/Linux/proc/sche.md) 的 EEVDF 与运行队列；内存侧看 [mm/README.md](/docs/CS/OS/Linux/mm/README.md) 的 buddy/slab/回收/OOM 全链；I/O 侧看 [dev/block.md](/docs/CS/OS/Linux/dev/block.md) 的块层与 [IO/README.md](/docs/CS/OS/Linux/IO/README.md) 的五种模型；网络侧看 [net/README.md](/docs/CS/OS/Linux/net/README.md) 的协议栈与 NAPI。
- **压力观测的横切机制** —— PSI 三个维度对应三个资源，见 [PSI](/docs/CS/OS/Linux/mm/PSI.md)。
- **工具机制** —— [Tools/](/docs/CS/OS/Linux/Tools/README.md)。
- **容器场景** —— 容器内的性能问题最终都要落到宿主机 cgroup，见 [Docker 性能](/docs/CS/Container/Docker/performance.md) 与 [容器定位](/docs/CS/Container/locate.md)。
- **压测方法** —— 见 [Stress_testing](/docs/CS/SE/Stress_testing.md) 与 [nginx benchmark](/docs/CS/CN/nginx/benchmark.md)。
- **跨子系统案例串联** —— [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) 的 Cross-Subsystem Case Chains 与 Case-to-Subsystem Matrix 把 19 个案例沿文件/块与网络路径，串到调度、内存、文件系统、块层、中断及对应子系统和 Performance 分册。

## Reading Order

- 第一次做性能排查：按本页的 **Diagnostic Order** 走一遍，四篇分册按需查。
- 已经定位到某一维度：直接进对应分册；想理解维度背后的内核延迟来源，读 [性能原理](/docs/CS/OS/Linux/Performance/Principles.md)。
- 已经定位、准备动手改：读 [性能优化](/docs/CS/OS/Linux/Performance/Tuning.md)，按五级杠杆和调优闭环执行。
- 想先看完整推演：按 [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) 的症状地图找相似案例，再回到对应分册。
- 已经知道业务形态、想按场景直接排顺序：读 [场景手册 Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)。
- 想理解某个指标为什么长这样：去 [performance](/docs/CS/OS/Linux/performance.md) 或对应机制笔记。
- 想看具体命令怎么用：`Tools/`。

## Links

- [性能原理：延迟在内核哪一步产生](/docs/CS/OS/Linux/Performance/Principles.md)
- [性能案例集：八个核心 + 十一个进阶现场](/docs/CS/OS/Linux/Performance/Cases.md)
- [按业务场景调优的 Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)
- [性能优化：杠杆、默认值与实验闭环](/docs/CS/OS/Linux/Performance/Tuning.md)
- [performance（load average 源码剖析）](/docs/CS/OS/Linux/performance.md)
- [Tools（工具笔记导航）](/docs/CS/OS/Linux/Tools/README.md)
- [PSI（压力失速观测）](/docs/CS/OS/Linux/mm/PSI.md)
- [内存管理知识地图](/docs/CS/OS/Linux/mm/README.md)
- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [内核协同链路](/docs/CS/OS/Linux/Architecture.md)

## References

1. [Linux Load Averages: Solving the Mystery — Brendan Gregg](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html)
2. [Brendan Gregg's Blog — performance troubleshooting and methodology](https://www.brendangregg.com/blog/)
3. [Pressure Stall Information — kernel.org documentation](https://www.kernel.org/doc/html/latest/accounting/psi.html)
4. [Systems Performance — Brendan Gregg](https://www.brendangregg.com/books/systems_performance/)
