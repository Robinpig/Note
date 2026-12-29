## Introduction

Linux 是**内核**，不是整个操作系统。严格说"一套 Linux 系统" = Linux 内核 + GNU 用户态工具 + 包管理器 + 配套服务，平时说的发行版（Ubuntu、RHEL、Arch、NixOS…）就是这几样东西的不同打包方式；但习惯上，我们也把整套系统叫 Linux。

它的谱系很短：1991 年 10 月 5 日 Torvalds 发布了 Linux 0.02，这是第一个"勉强能用"的版本；内核源码至今仍对外开放。对程序来说，Linux 干的事只有一件——把**机时、内存、磁盘、网卡**四样硬件，包成**进程、地址空间、文件、socket**四样对象，系统调用是唯一正门（[0.11](/docs/CS/OS/Linux/0.11.md) 记录了这道正门最初的形状）。「[Linux 内核是第一个面向大众、无处不在且人人可读其源码的操作系统](/docs/CS/OS/Linux/Experience.md)」——这是 Linux 在技术史里的位置，也是本子树的底气：读不懂的机制，翻源码就能对证。

本子树的内核源码基线是 **Linux 7.2.7**（稳定补丁 tag `v7.2.7`，2026-09-21 发布，属 7.2 系列；对应主线发布 `v7.2` = 7.2.0）。源码以 stable 树的 `v7.2.7` 为准，主线 tag `v7.2` 仅作对照。

Linux 也跑在大多数地方：服务器与云端、[Android](/docs/CS/OS/Android/Android.md) 的底座、[WSL](/docs/CS/OS/Windows/WSL.md) 塞进 Windows 的子系统、[Docker](/docs/CS/Container/Docker/Docker.md) 容器与 [VM](/docs/CS/OS/Virtualization/VM.md) 虚拟机里的那层内核。

本页是 Linux 子树的唯一枢纽，组织分三层：先建心智模型（图 1、图 2），再给源码地图与构建入口（图 3），最后按纵向主链逐章导航到子目录。操作系统的通用概念（进程、虚拟内存、并发、隔离）不在这里重复，先读 [Operating Systems](/docs/CS/OS/OS.md)。

## Mental Model

一句话：**Linux = 一个内核态的大进程 + 五条纵向主链 + 三张横切网**。

说"大进程"，是因为内核拥有最高特权级、直接映射全部物理内存，用户程序只能从它设好的门进来。进来之后，内核按"资源种类"分成五条纵向主链，每条链都由子目录里的一篇 `README.md` 当总图：

| 主链 | 管什么 | 起点 → 终点 | 关键对象 | 总图 |
| :-- | :-- | :-- | :-- | :-- |
| 进程与调度 | 时间：CPU 给谁 | fork → exec → 调度 → 睡 / 醒 → 信号 → exit | `task_struct`、运行队列、等待队列 | [进程管理](/docs/CS/OS/Linux/proc/README.md) |
| 内存管理 | 空间：物理页从哪来、到哪去 | 启动探测 → buddy / slab → VMA / 页表 → 页缓存 → 回收 / OOM | `struct page` / folio、VMA、页表项 | [内存管理](/docs/CS/OS/Linux/mm/README.md) |
| 文件系统 | 持久化：名字怎么变成字节 | 注册挂载 → 路径查找 → open → 读写 → 落盘 | `super_block`、`inode`、`dentry`、`file` | [文件管理](/docs/CS/OS/Linux/fs/README.md) |
| 网络协议栈 | 收发：字节从哪来到哪去 | socket → IP / 路由 → TCP → NAPI → 网卡 | `sk_buff`、`sock`、NAPI | [网络](/docs/CS/OS/Linux/net/README.md) |
| I/O 与设备 | 外设：请求怎么交给硬件 | fd → 多路复用 / 异步 → 块层 / 驱动 → 硬件 | `file`、`bio`、`request`、设备模型 | [I/O](/docs/CS/OS/Linux/IO/README.md)、[设备驱动](/docs/CS/OS/Linux/dev/README.md) |

<div style="text-align: center;">

![Linux 内核全景](./img/linux-kernel-map.svg)

</div>

<p style="text-align: center;">图 1. Linux 内核全景：从上到下是用户态、三道门、内核五条主链与硬件；先沿纵向五列找入口，再用三张横切网查公共设施。</p>

三张横切网不属于任何一条纵向链，但每条链都要用：

- **中断与时间**：硬中断 / 软中断把外设事件送进来，时钟给调度与超时打拍子，workqueue 把活推到进程上下文，见 [Interrupt](/docs/CS/OS/Linux/Interrupt.md)、[Calls](/docs/CS/OS/Linux/Calls.md)、[timer](/docs/CS/OS/Linux/timer.md)、[workqueue](/docs/CS/OS/Linux/workqueue.md)。
- **同步与锁**：五条链共享同一份内存、同一批 CPU，谁先谁后、谁等谁全靠 [Lock](/docs/CS/OS/Linux/Lock/README.md) 这一组原语。
- **隔离、安全与可编程**：namespace 与 cgroup 决定"看得见什么、能用多少"，capability / seccomp / LSM 决定"允许做什么"，KVM 把整个内核变成 Hypervisor；eBPF 则把 verifier、map 与挂接点做成内核可编程接口，见 [Security](/docs/CS/OS/Linux/Security/README.md)、[eBPF](/docs/CS/OS/Linux/eBPF.md)。

读图顺序建议：先记住"用户态 → 三道门 → 五条链 → 硬件"的四层骨架，再看 [Reading Path](#reading-path)，最后按兴趣钻进任意一章。图里的每根线都不是装饰：门是入口，列是职责，横切网是公共设施。

**用一次真实请求检验这张图**——Nginx 响应一个静态文件，内核里发生的事可以完整走一遍三条链：

<div style="text-align: center;">

![一次 Nginx 请求穿过 Linux](./img/linux-nginx-chain.svg)

</div>

<p style="text-align: center;">图 2. 一次 Nginx 请求的三条链：①→⑥ 是处理顺序，第一行向右、第二行向左；每个框下是该段所在的子系统——网络把包带进来，进程被唤醒去处理，内存承托数据与页缓存，中断在入口敲拍子。</p>

对照着看：[Architecture](/docs/CS/OS/Linux/Architecture.md) 把这六个 Stage 按时间顺序写成一条横切线，五条链的纵向深度由各自的 README 负责；这张图把两种视角叠在了一起。图中反复出现的三个对象（`task_struct`、`struct page` / folio、`sk_buff`）是理解每条链的钥匙。

## Reading Path

不同目的读法不同，不必从第一页硬啃：

- **第一次接触内核，想建立整体感**：本页图 1、图 2 → [Architecture](/docs/CS/OS/Linux/Architecture.md) → 各子系统 README → 挑一条链读到底；通用概念靠 [Operating Systems](/docs/CS/OS/OS.md) 补齐。
- **想读源码**：先在 [内核构建](/docs/CS/OS/Linux/build.md) 里把源码拿到手并配上跳转工具 → [Source Tree](#source-tree) 认目录 → 从 [0.11](/docs/CS/OS/Linux/0.11.md) 读一个小内核建立完整心智 → 再回当前版本跟一条真实路径（比如 `read()` 或 `fork()`）。
- **线上排查**：[Performance 总纲](/docs/CS/OS/Linux/Performance/README.md) → 按 CPU / 内存 / I/O / 网络四维定性与定位 → [Tools 导航](/docs/CS/OS/Linux/Tools/README.md) 选观测工具；先知道每一维该看什么指标，再背命令。
- **容器与虚拟化**：[Container 内核面总览](/docs/CS/OS/Linux/Container/README.md) → [namespace](/docs/CS/OS/Linux/namespace.md) → [cgroup](/docs/CS/OS/Linux/cgroup/README.md) → [LXC](/docs/CS/OS/Linux/LXC.md) → [KVM](/docs/CS/OS/Linux/KVM.md)，再往外接 [Container 枢纽](/docs/CS/Container/Container.md)。
- **安全与可编程扩展**：[Security 总览](/docs/CS/OS/Linux/Security/README.md) → [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md) → [LSM](/docs/CS/OS/Linux/Security/LSM.md) → [hardening](/docs/CS/OS/Linux/Security/hardening.md)，再读 [eBPF 内核实现](/docs/CS/OS/Linux/eBPF.md)。
- **驱动、启动、电源与发行版**：[设备驱动](/docs/CS/OS/Linux/dev/README.md) → [模块](/docs/CS/OS/Linux/module/README.md) → [启动链](/docs/CS/OS/Linux/boot/README.md) → [电源管理](/docs/CS/OS/Linux/PM/README.md)；选系统看 [发行版](/docs/CS/OS/Linux/Distribution/README.md)。

## Design Choices

Linux 没有发明新的操作系统理论，它的性格来自几个鲜明的取舍。这些取舍决定了后面每个子系统的长相：

### Monolithic, Modular and Preemptible

Linux 是**宏内核**：调度、内存、文件系统、网络协议栈、绝大多数驱动都跑在同一个内核地址空间里，一个子系统可以直接调用另一个子系统的函数，省掉跨进程通信，代价是一处出错全盘陪葬。为了可裁剪，它把非必需功能做成**可加载模块**（[模块首页](/docs/CS/OS/Linux/module/README.md)），运行时按需插入；为了让交互更跟手，它允许内核抢占（编译期选择 PREEMPT 档位），代价是处处都有"这段代码不能被抢"的约束——这也是锁与并发如此复杂的原因。

### Everything Is a File

VFS 把所有能读写的东西统一成文件接口，用户拿到的是一个整数 **fd**：普通文件、目录、设备节点、管道、socket、epoll 实例、io_uring 提交队列，统统是 fd。好处是接口统一（`read` / `write` / `close` 通用，[epoll](/docs/CS/OS/Linux/IO/epoll.md) 能统一等它们）；代价是抽象会漏——不是每个对象都能 `seek`，[io_uring](/docs/CS/OS/Linux/IO/io_uring.md) 和一堆 fd 专用接口都在补漏。

### Cache Everywhere and Copy-on-Write

内核最舍得花钱的地方就是缓存：文件读写的必经之路是页缓存（[PageCache](/docs/CS/OS/Linux/mm/PageCache.md)），回收、回写、大页、压缩内存全围着它转；`fork()` 靠写时复制共享物理页，btrfs 与 overlayfs 靠写时复制做快照和分层镜像。排查 Linux 性能问题，一半时间是在数缓存。

### Mechanism, Not Policy

内核尽量只提供**机制**，把**策略**留给可替换的地方：调度类可以替换（普通任务走默认调度器，实时任务走 RT 类，[sched_ext](/docs/CS/OS/Linux/proc/sched_ext.md) 甚至允许用 BPF 写调度器）；cgroup 只负责记账与限额，限多少由 systemd 或编排系统决定；包过滤、流量控制、可观测性也都能用 eBPF 从内核外侧挂钩。这与 OS 总纲里"策略与机制分离"是同一条原则在代码里的落法。

## Source Tree

读 Linux 源码最常见的拦路虎不是难，而是不知道去哪个目录找。先记住四个骨干目录——`kernel/`（进程与调度）、`mm/`（内存）、`fs/`（文件系统）、`net/`（网络），其余目录都围着它们展开：

<div style="text-align: center;">

![Linux 源码树导览](./img/linux-src-tree.svg)

</div>

<p style="text-align: center;">图 3. Linux 源码树导览：四列逐行是源码根下的主要一级目录，每张卡片写清它管哪一摊与对应的本库入口；下方三句读法说明哪些机制跨目录落地。</p>

三条读源码的经验：

- 从子系统的 README 起步，别一上来就啃 `kernel/sched/core.c`——本页下面的每一章都是某张总图的入口；
- 想建立一个"小而完整"的直觉，读 [Linux 0.11 源码](/docs/CS/OS/Linux/0.11.md)：1991 年的内核源码展开后仅 325KB，却已具备进程调度、信号、块设备与文件系统的雏形，配合 [Bochs](/docs/CS/OS/Virtualization/Bochs.md) 能把它真正跑起来；
- 动手准备（装源码、ctags 或 bootlin、`.config`、`make` 与 bzImage 拼接）见 [内核构建](/docs/CS/OS/Linux/build.md)；版本搬迁与端点核实的规矩在文末 [Subtree Organization](#subtree-organization)。

## Subsystems

下面按纵向主链逐章展开。每章先一句"它解决什么"，再按链路顺序挂总图与分册——不必背清单，记住每条链的起点和终点即可。

### Processes and Scheduling

进程是 Linux 调度的基本单位，也是"资源分配"的抓手：内核为每个进程维护 `task_struct` 和独立的地址空间。整个子系统的入口是 [进程管理链路](/docs/CS/OS/Linux/proc/README.md)——fork 出生 → `task_struct` 表示 → exec 改头换面 → 调度上 CPU → 睡眠 / 唤醒 → 信号通知 → exit 回收，一条生命线讲到底。

- **表示与创建**：[process](/docs/CS/OS/Linux/proc/process.md) 讲进程树与 `task_struct` 的字段布局；
- **调度器家族**：普通进程走 [完全公平调度](/docs/CS/OS/Linux/proc/fair.md)（CFS 与 `vruntime`，之后演进为 EEVDF），实时任务走 [实时调度](/docs/CS/OS/Linux/proc/rt.md)（SCHED_FIFO / SCHED_RR / SCHED_DEADLINE），两套策略的总览在 [scheduling](/docs/CS/OS/Linux/proc/sche.md)；[调度深化](/docs/CS/OS/Linux/proc/sched-detail.md) 拆 PELT、EEVDF 的 eligible/virtual deadline、sched_domain 负载均衡、task_group 与 RT bandwidth；[sched_ext](/docs/CS/OS/Linux/proc/sched_ext.md) 更进一步，允许用 BPF 写调度器（6.12 合入）；
- **睡眠、唤醒与惊群**：[thundering herd](/docs/CS/OS/Linux/proc/thundering_herd.md) 从等待队列讲到 epoll 的 EPOLLEXCLUSIVE；
- **信号与进程间通信**：[signal](/docs/CS/OS/Linux/proc/signal.md) 是内核递送异步事件的唯一通道；[IPC](/docs/CS/OS/Linux/proc/IPC.md) 收拢管道、消息队列、共享内存与 socket 等跨进程交换数据的手段；
- **线程与语言运行时**：[pthread](/docs/CS/OS/Linux/proc/pthread.md) 是用户态线程接口，内核只认 `task_struct`；Java 线程、Go goroutine 等运行时实体怎样映射到内核任务（1:1、N:1、M:N）见 [runtime](/docs/CS/OS/Linux/proc/runtime.md)；
- **观测与控制**：[ptrace](/docs/CS/OS/Linux/proc/ptrace.md) 让 tracer 在系统调用、信号、fork / exec 处停下并读写 tracee——[strace](/docs/CS/OS/Linux/Tools/strace.md) 与 GDB 都建在它上面。

### Memory Management

内存是"页的账本"：物理页从 buddy 分出来，小对象切给 slab；用户看到的是虚拟地址，由页表和 VMA 翻译；文件内容住在页缓存，紧张时按 LRU 家族回收，实在不够才轮到 OOM。入口是 [内存管理知识地图](/docs/CS/OS/Linux/mm/README.md)（boot 探测 → 物理内存 → slab / 虚拟内存 → 页缓存 → 回收 → OOM）。

- **起点与分配器**：[memory](/docs/CS/OS/Linux/mm/memory.md) 只讲 boot 阶段的内存初始化，[物理内存 pm](/docs/CS/OS/Linux/mm/pm.md) 讲 node / zone / buddy / alloc / free，[slab](/docs/CS/OS/Linux/mm/slab.md) 与 [mempool](/docs/CS/OS/Linux/mm/mempool.md) 分别管小对象与紧急内存池；
- **地址空间与页表**：[vm](/docs/CS/OS/Linux/mm/vm.md)（`mm_struct` / VMA / 缺页）、[mmap](/docs/CS/OS/Linux/mm/mmap.md)、[页表 pagetable](/docs/CS/OS/Linux/mm/pagetable.md)（多级布局、惰性生长、批量 TLB 失效）、[maple tree](/docs/CS/OS/Linux/mm/maple_tree.md)（替代 VMA 红黑树）；
- **大页、固定与去重**：[THP](/docs/CS/OS/Linux/mm/THP.md)（透明大页）、[HugeTLB](/docs/CS/OS/Linux/mm/HugeTLB.md)（显式预留大页池）、[GUP 与 pin 页](/docs/CS/OS/Linux/mm/gup.md)、[KSM](/docs/CS/OS/Linux/mm/KSM.md)、[页迁移](/docs/CS/OS/Linux/mm/Page_Migration.md)；
- **缺页控制**：[userfaultfd](/docs/CS/OS/Linux/mm/userfaultfd.md)——把缺页交给用户态（MISSING / MINOR / WP），支撑热迁移、CRIU 与运行时惰性提交；
- **页缓存与回收**：[PageCache](/docs/CS/OS/Linux/mm/PageCache.md)、[回收 Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md)、[MGLRU](/docs/CS/OS/Linux/mm/MGLRU.md)、[zswap](/docs/CS/OS/Linux/mm/zswap.md)、[Swap](/docs/CS/OS/Linux/Swap.md)（匿名页换出）、[PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)、[DAMON](/docs/CS/OS/Linux/mm/DAMON.md)；
- **整理、本地性与配额**：[Compaction](/docs/CS/OS/Linux/mm/Compaction.md)、[CMA](/docs/CS/OS/Linux/mm/CMA.md)、[NUMA 平衡](/docs/CS/OS/Linux/mm/Numa.md)、[分层与异构内存](/docs/CS/OS/Linux/mm/Tiered_Memory.md)、[OOM killer](/docs/CS/OS/Linux/mm/oom.md)、[memcg](/docs/CS/OS/Linux/mm/memcg.md)。

### File Systems and VFS

磁盘只认块号，不认名字。VFS 把"名字 → inode → 数据页"的公共流程抽出来，下面挂各种具体文件系统——上层只管 `open` / `read` / `write`，下层各显神通。总图是 [文件管理机制](/docs/CS/OS/Linux/fs/README.md)（注册挂载 → 路径查找 → 打开 → 读写经 PageCache 到块层），VFS 四大对象（`super_block` / `inode` / `dentry` / `file`）的详解在 [VFS](/docs/CS/OS/Linux/fs/fs.md)。

- **本地文件系统**：日志型的 [ext4](/docs/CS/OS/Linux/fs/ext4.md) 与 [XFS](/docs/CS/OS/Linux/fs/xfs.md)（分配组并行、B+ 树、延迟日志）、写时复制的 [btrfs](/docs/CS/OS/Linux/fs/btrfs.md)（extent / chunk / fs 三棵树与快照、多盘）、元老 [Minix](/docs/CS/OS/Linux/fs/Minix.md)；
- **日志与分层**：[jbd2](/docs/CS/OS/Linux/fs/jbd2.md)（事务、commit 六阶段、checkpoint 与恢复）、[overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md)（lower / upper、whiteout、copy-up，容器镜像的地基）；
- **伪文件系统与用户态文件系统**：[proc](/docs/CS/OS/Linux/fs/proc.md)、[sysfs](/docs/CS/OS/Linux/fs/sysfs.md) 把内核状态挂成文件；[FUSE](/docs/CS/OS/Linux/fs/FUSE.md) 把整个文件系统搬进用户态，内核只留一个 `/dev/fuse` 转发通道。

### Block Layer and Device Drivers

设备侧解决两件事：驱动怎么被内核认出来（设备模型 + 总线 match / probe），以及请求怎么落成对硬件的操作（字符、块、网络三类接口）。入口是 [设备驱动](/docs/CS/OS/Linux/dev/README.md)。

- **设备模型**：[device](/docs/CS/OS/Linux/dev/device.md)（kobject / kset / ktype、cdev、设备树）、[总线族](/docs/CS/OS/Linux/dev/bus.md)（PCI / USB / I2C / SPI 与 regmap、pinctrl / GPIO、时钟）；
- **三类接口**：[字符设备驱动](/docs/CS/OS/Linux/dev/char.md)（设备号 → chrdevs → fops → miscdevice）、[块设备驱动](/docs/CS/OS/Linux/dev/block.md)（gendisk / request_queue、bio → request、blk-mq 多队列）、[input](/docs/CS/OS/Linux/dev/input.md)；
- **存储与块层**：[storage](/docs/CS/OS/Linux/dev/storage.md) 把 writeback、bio/request、blk-mq、NVMe、dm/MD、fscrypt/fs-verity 与 tmpfs/memfd 串成一条落盘链；
- **DMA 与地址翻译**：[DMA API](/docs/CS/OS/Linux/dev/DMA.md)（coherent / streaming、swiotlb、dma-buf）与 [IOMMU](/docs/CS/OS/Linux/dev/IOMMU.md)（group / domain / IOVA、VFIO/vDPA）；
- **用户态出口**：[udev](/docs/CS/OS/Linux/dev/udev.md) 接收 uevent，做稳定命名与模块自动加载。

### I/O and Multiplexing

系统调用里最常见的是"读 / 写"，但真正的难题是"同时盯着成千上万个 fd，谁就绪了？"——这一章讲从阻塞到异步、再到绕过内核的演进。总图是 [I/O 与多路复用](/docs/CS/OS/Linux/IO/README.md)（两阶段、五种 I/O 模型、select → poll → epoll、ET / LT 与 Reactor、io_uring 与 DPDK），概念篇在 [IO](/docs/CS/OS/Linux/IO/IO.md)。

- **多路复用**：[multiplexing](/docs/CS/OS/Linux/IO/multiplexing.md) 的演进与 [epoll](/docs/CS/OS/Linux/IO/epoll.md) 的就绪队列、ET / LT 与惊群问题；
- **异步 I/O**：[aio](/docs/CS/OS/Linux/IO/aio.md) 讲 Native AIO 的历史与局限，[io_uring](/docs/CS/OS/Linux/IO/io_uring.md) 是它的现代替代——共享内存环形队列加提交 / 完成事件；
- **绕过页缓存**：[Direct I/O](/docs/CS/OS/Linux/IO/DirectIO.md) 的对齐、页缓存失效与 iomap / blkdev 完成路径；
- **少拷贝与旁路**：[零拷贝](/docs/CS/OS/Linux/ZeroCopy.md)（sendfile / mmap / splice）、[DPDK](/docs/CS/OS/Linux/IO/DPDK.md) 把收发包整个搬到用户态；
- **事件通知**：[inotify](/docs/CS/OS/Linux/IO/inotify.md) 把"文件变了"做成可读的事件队列。

### Network

网络栈的主线是"数据从网卡到 socket，再从 socket 回到网卡"：收包靠 NAPI 批量轮询，协议栈逐层解析并封装成 `sk_buff`，最后挂到 socket 队列；发包沿相反方向，经 qdisc 交给驱动发出去。入口是 [网络知识地图](/docs/CS/OS/Linux/net/README.md)，收发主线在 [network](/docs/CS/OS/Linux/net/network.md)，网卡从驱动加载到接口 UP 的初始化在 [BringUp](/docs/CS/OS/Linux/net/BringUp.md)。

- **协议栈骨架**：[socket](/docs/CS/OS/Linux/net/socket.md)、[SKB](/docs/CS/OS/Linux/net/SKB.md)（三层内存 / clone / 页片段）、[IP](/docs/CS/OS/Linux/net/IP.md)（校验 / 路由分叉 / 转发 / 分片）；
- **TCP 子目录**：按连接生命周期组织——[TCP 实现详解](/docs/CS/OS/Linux/net/TCP/README.md)、[TCP](/docs/CS/OS/Linux/net/TCP/TCP.md)、[建连](/docs/CS/OS/Linux/net/TCP/Connection_Setup.md)、[丢包与重传](/docs/CS/OS/Linux/net/TCP/Retransmission.md)、[拥塞控制框架](/docs/CS/OS/Linux/net/TCP/Congestion.md)、[BBR](/docs/CS/OS/Linux/net/TCP/BBR.md)、[缓冲内存](/docs/CS/OS/Linux/net/TCP/Buffer.md)，以及 [UDP](/docs/CS/OS/Linux/net/UDP.md)；
- **路由、邻居与过滤**：[Route](/docs/CS/OS/Linux/net/Route.md)（FIB / 策略路由 / ECMP）、[Neighbor](/docs/CS/OS/Linux/net/Neighbor.md)（NUD / ARP）、[netfilter](/docs/CS/OS/Linux/net/netfilter.md)（conntrack / NAT / iptables 与 nftables）、[IPv6](/docs/CS/OS/Linux/net/IPv6.md)、[ICMP](/docs/CS/OS/Linux/net/ICMP.md)；
- **驱动边与收包**：[BringUp](/docs/CS/OS/Linux/net/BringUp.md)（PCI probe / Ring / MSI-X / `ndo_open`）、[NAPI](/docs/CS/OS/Linux/net/NAPI.md)（`napi_struct` 状态机、budget、GRO、RPS）、[Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)（fq_codel / HTB / TBF）、[Virtual](/docs/CS/OS/Linux/net/Virtual.md)（bridge / veth / bonding / VXLAN）；
- **配置通道**：[netlink](/docs/CS/OS/Linux/net/netlink.md) 是内核与用户态之间的配置总线（消息头 / TLV / dump 分片 / rtnetlink 与 generic netlink 分发 / `ENOBUFS` 背压）；
- **现代特性**：[modern](/docs/CS/OS/Linux/net/modern.md) 讲 XDP/AF_XDP、tc/cgroup BPF、MPTCP、kTLS、socket 队列与内存记账、netns + conntrack。

### Interrupts, Time and Deferred Work

所有子系统的入口都离不开三样东西：门（系统调用）、拍子（中断与时钟）、推迟执行的活（workqueue）。它们不属于任何一条纵向链，却是每条链都要用的公共设施。

- [Interrupt](/docs/CS/OS/Linux/Interrupt.md) — 上半部 / 下半部、软中断、中断描述符与亲和性；
- [Calls](/docs/CS/OS/Linux/Calls.md) — 从用户态陷入内核、查表分发、参数拷贝到返回的全路径；
- [workqueue](/docs/CS/OS/Linux/workqueue.md) — 把工作推到进程上下文由 kworker 执行，下半部里唯一可睡眠的一档；
- [timer](/docs/CS/OS/Linux/timer.md) — 时钟源与 timekeeping、jiffies 与 NO_HZ、时间轮与 hrtimer、vDSO 与 POSIX 定时器。

### Synchronization and Locking

五条主链共享内存与 CPU，"谁能碰这块数据、谁必须等"全靠锁与同步原语。选型的核心问题永远是：这个临界区会不会睡眠？读者多还是写者多？能不能用无锁或每核副本换掉锁？入口是 [Lock 总览](/docs/CS/OS/Linux/Lock/README.md)（分类、对比表与选型）。

- **基石**：[原子操作与内存屏障](/docs/CS/OS/Linux/Lock/atomic.md)；
- **忙等与睡眠锁**：[spinlock](/docs/CS/OS/Linux/Lock/spinlock.md)、[mutex](/docs/CS/OS/Linux/Lock/mutex.md)、[rwlock / rwsem / seqlock](/docs/CS/OS/Linux/Lock/rwsem.md)、[semaphore / completion](/docs/CS/OS/Linux/Lock/semaphore.md)；
- **无锁与每核**：[RCU](/docs/CS/OS/Linux/Lock/RCU.md)、[per-CPU 变量](/docs/CS/OS/Linux/Lock/percpu.md)、[futex](/docs/CS/OS/Linux/Lock/futex.md)、[跨进程同步](/docs/CS/OS/Linux/Lock/ipc-sync.md)；
- **条件等待**：[等待队列](/docs/CS/OS/Linux/Lock/waitqueue.md)（入队、睡眠、唤醒与独占规则，epoll / futex / 块层 / NAPI 的底座）；
- **边角与运行时检查**：[小原语](/docs/CS/OS/Linux/Lock/SmallPrimitives.md)（seqlock、bit spinlock 等）与 [lockdep](/docs/CS/OS/Linux/Lock/lockdep.md) 死锁检测。

### Boot, Build and Modules

把内核编出来、装上机器并跑起来，是唯一一条严格单向的时间轴；模块则让内核在运行之后还能长出新能力。

- **启动链**：[启动链总图](/docs/CS/OS/Linux/boot/README.md)（上电 → BootLoader → 内核解压 → `start_kernel` → init → systemd 接力）、[Start](/docs/CS/OS/Linux/boot/Start.md)（BootLoader → bzImage → initrd → systemd）、[init](/docs/CS/OS/Linux/boot/init.md)（用户态第一号进程与运行级）、[crash](/docs/CS/OS/Linux/boot/crash.md)（kexec / kdump 与 pstore）；
- **嵌入式侧**：[U-Boot](/docs/CS/OS/Linux/boot/U-Boot.md) 与 [arm](/docs/CS/OS/Linux/boot/arm.md)；
- **构建**：[内核构建](/docs/CS/OS/Linux/build.md) — 源码获取、ctags 或 bootlin 跳转、`.config` 选型、make 与 bzImage 拼接；
- **模块**：[模块首页](/docs/CS/OS/Linux/module/README.md)、[LKM](/docs/CS/OS/Linux/module/LKM.md)（加载卸载与符号导出）、[模块开发](/docs/CS/OS/Linux/module/module.md)。

### Containers and Namespaces

容器不是内核里新造的东西，而是拿 Linux 已有原语按"应用"的粒度重新组合：namespace 管看得见什么，cgroup 管能用多少，mount namespace + pivot_root 管根在哪，capability / seccomp / LSM 管允许做什么。

- [Container 内核面](/docs/CS/OS/Linux/Container/README.md) — 容器四层模型、OCI/runc 七步启动序列与 7.2.7 的 clone3/setns 新原语；
- [namespace](/docs/CS/OS/Linux/namespace.md) — userns 映射、pid ns 与 pidfd、net ns + veth、mnt ns 与挂载传播，以及 clone3 / unshare / setns；
- [cgroup 知识地图](/docs/CS/OS/Linux/cgroup/README.md) — v2 的统一层级与 no-internal-process 规则，[控制器接口](/docs/CS/OS/Linux/cgroup/controllers.md) 与 [委派与容器实践](/docs/CS/OS/Linux/cgroup/delegation.md)；v1 时代的对照保留在 [cgroup](/docs/CS/OS/Linux/cgroup.md)；
- [LXC](/docs/CS/OS/Linux/LXC.md) — 按 7.2.7 内核接口重排的启动顺序、cgroup v2 放置、安全基线与排障入口。

### Virtualization

KVM 把 Linux 自身变成一台裸机型 Hypervisor：它为每台虚拟机保留几个 fd（VM、vCPU、内存与设备），靠 VMX 双模式与 EPT 二维页表让客户机直接跑在硬件上。见 [KVM](/docs/CS/OS/Linux/KVM.md)，设备虚拟化三件套 [Virt](/docs/CS/OS/Linux/Virt/README.md)（virtio/vhost/VFIO 与 KVM 边界），虚拟化的通用概念见 [VM](/docs/CS/OS/Virtualization/VM.md)。

### Kernel Infrastructure

内核自身的基础设施：日志、动态插桩、函数跟踪与 Rust 驱动框架。入口是 [Kernel Infrastructure](/docs/CS/OS/Linux/KernelInfra.md)——printk 的三阶段日志与 nbcon、kprobes 的 int3/优化路径、ftrace 的 fentry 与 tracefs、Rust for Linux 的 `Module`/`module!` 与构建链路。

### Power Management

电源管理是"倒金字塔"：最底层是硬件睡眠态与调频调压，中层是 cpuidle / cpufreq / devfreq 三个 governor，上层是设备 runtime PM 与整机 suspend。入口是 [电源管理知识地图](/docs/CS/OS/Linux/PM/README.md)，分册有 [cpuidle](/docs/CS/OS/Linux/PM/cpuidle.md)、[cpufreq](/docs/CS/OS/Linux/PM/cpufreq.md)、[suspend](/docs/CS/OS/Linux/PM/suspend.md)、[runtimepm](/docs/CS/OS/Linux/PM/runtimepm.md)、[devfreq](/docs/CS/OS/Linux/PM/devfreq.md)。

### Security

传统 DAC（用户 / 组 / 其他位）之外，内核安全是分层叠加的：seccomp 在入口筛系统调用，capability 判当前凭证有没有这项权限，LSM 框架把 SELinux / AppArmor / Landlock / BPF LSM 等模块挂到每一次对象访问检查上，KASLR / kCFI / IMA / 模块签名再守内核自身。

- [Security 总览](/docs/CS/OS/Linux/Security/README.md) — 一次系统调用经过的检查链与阅读顺序；
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md) — `cred` 五组能力集、user_ns 下判权规则；
- [seccomp](/docs/CS/OS/Linux/Security/seccomp.md) — cBPF 过滤链、动作返回值、TSYNC 与 user notification；
- [LSM](/docs/CS/OS/Linux/Security/LSM.md) — 7.2.7 的 static call 钩子框架，SELinux / AppArmor / Landlock / BPF LSM 的差异与组合；
- [hardening](/docs/CS/OS/Linux/Security/hardening.md) — KASLR、kCFI、IMA、模块签名、lockdown 与 keyring；
- [SELinux](/docs/CS/OS/Linux/SELinux.md) — 标签、域转换、AVC 与策略语言，单独成册。

### eBPF and Kernel Programmability

eBPF 不是单纯工具，它是一套内核内的受限虚拟机：verifier 证明内存与类型安全，JIT 生成机器码，map/ringbuf 提供数据通道，trampoline 与 struct_ops 把程序挂到跟踪、网络、cgroup、LSM 与调度器（sched_ext）上。

- [eBPF 内核实现](/docs/CS/OS/Linux/eBPF.md) — 7.2.7 的 verifier 管线、状态修剪与精度回溯，maps/ringbuf，BTF/CO-RE，trampoline/JIT，BPF LSM 与 sched_ext 接口；
- 工具与排障视角：[Tools/eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)、[Tools/BPF](/docs/CS/OS/Linux/Tools/BPF.md)；
- 调度器实践：[sched_ext](/docs/CS/OS/Linux/proc/sched_ext.md)；安全策略：[BPF LSM](/docs/CS/OS/Linux/Security/LSM.md?id=bpf-lsm)。

### Data Structures

内核不依赖 libc，常用容器自己造，集中在 [struct](/docs/CS/OS/Linux/struct/README.md)：[list](/docs/CS/OS/Linux/struct/list.md)（双向循环链表）、[hlist](/docs/CS/OS/Linux/struct/hlist.md)（哈希桶）、[xarray](/docs/CS/OS/Linux/struct/xarray.md)（替代 radix tree 的稀疏数组）、[llist](/docs/CS/OS/Linux/struct/struct.md)（无锁单向栈；文件名 `struct.md` 只讲 llist，是历史命名错位）。

### Distributions

发行版 = 内核 + 用户态工具 + 包管理的完整打包。[发行版知识地图](/docs/CS/OS/Linux/Distribution/README.md) 先用四轴模型（包管理、libc/init、发布模型、支持期）拆开差异，再给出谱系与地图、包管理对比、生命周期、2026-12 版本速查、x86-64 微架构基线与内核配置取向。

- **通用与服务器**：[Debian](/docs/CS/OS/Linux/Distribution/Debian.md)、[Ubuntu](/docs/CS/OS/Linux/Distribution/Ubuntu.md)、[Raspberry Pi OS](/docs/CS/OS/Linux/Distribution/Rasp.md)、[Kali](/docs/CS/OS/Linux/Distribution/Kali.md)；
- **企业系**：[RHEL](/docs/CS/OS/Linux/Distribution/RHEL.md)、[CentOS](/docs/CS/OS/Linux/Distribution/CentOS.md)、[Rocky](/docs/CS/OS/Linux/Distribution/Rocky.md)、[Fedora](/docs/CS/OS/Linux/Distribution/Fedora.md)、[Anolis](/docs/CS/OS/Linux/Distribution/Anolis.md)、[openEuler](/docs/CS/OS/Linux/Distribution/openEuler.md)；
- **独立与滚动**：[Arch](/docs/CS/OS/Linux/Distribution/Arch.md)、[Omarchy](/docs/CS/OS/Linux/Distribution/Omarchy.md)、[NixOS](/docs/CS/OS/Linux/Distribution/NixOS.md)（声明式）、[Alpine](/docs/CS/OS/Linux/Distribution/Alpine.md)（musl 与 apk，极小镜像首选）。

### Performance

线上问题往往不是"不懂机制"，而是**指标读错了**。[性能排查总纲](/docs/CS/OS/Linux/Performance/README.md) 按 CPU / 内存 / I/O / 网络四维分篇，给出"先定性（哪一维饱和）→ 再定位（哪个进程）→ 再归因（哪个机制）"的收敛顺序，并列出跨维度伪装的典型（load 高但 CPU 闲是 D 状态阻塞，iowait 高是 swap，NVMe 上 `%util` 失真）。定位之后的优化动作统一收在 [性能优化](/docs/CS/OS/Linux/Performance/Tuning.md)：五级杠杆（去掉工作 → 重叠等待 → 贴合硬件 → 调内核机制 → 加资源）、Little/Amdahl 成本模型、7.2.7 关键默认值与单变量调优闭环；想深挖延迟在调度、内存回收、块层队列、网络 NAPI/backlog 里怎么产生，读 [性能原理](/docs/CS/OS/Linux/Performance/Principles.md)；想按完整现场走一遍排查与复测，读 [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md)；已经知道业务形态、想直接按场景排优化顺序，读 [场景手册 Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md)。

- [性能原理](/docs/CS/OS/Linux/Performance/Principles.md) — 延迟账单、EEVDF lag/deadline/vprot 源码深挖、分配慢路径重试/压缩与 refault/MGLRU、blk-mq 与 NAPI 预算、跨路径背压模型、观测探针开销；
- [性能案例集](/docs/CS/OS/Linux/Performance/Cases.md) — 八个核心案例（quota 节流、D 状态 load、软中断单核、伪共享、脏页尖刺、memcg OOM、单流窗口、探针开销）+ 十一个进阶案例（THP 压缩、refault、io_uring SQPOLL、NUMA、conntrack、TIME_WAIT、K8s 周期抖动、off-CPU 等待、overlayfs/FUSE/NFS、网卡多队列、zswap/DAMON）；文末跨子系统案例链（图 2）与 19 案子系统矩阵把案例串到调度、内存、文件系统、块层、网络、中断等分册；
- [场景手册 Playbooks](/docs/CS/OS/Linux/Performance/Playbooks.md) — 按 API 网关、数据库、缓存、消息队列、批处理、K8s 六类业务形态，把“先看什么 → 五级杠杆排序 → 常见误判 → 对应案例与子系统”串成可执行清单；
- [性能优化](/docs/CS/OS/Linux/Performance/Tuning.md) — 五级杠杆、成本模型、7.2.7 默认值、How to Measure（开环/闭环与 coordinated omission）与 cgroup v2/容器调优清单；
- [CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md) — `/proc/stat` 口径、run queue 与 PSI、上下文切换、软中断、EEVDF `base_slice`/RT 带宽与 RT 饿死、steal time、锁争用案例；
- [内存排查](/docs/CS/OS/Linux/Performance/Memory.md) — 看 MemAvailable 而不是 free、PSI memory、direct reclaim、slab 与 OOM，配“内存压力与回收链”图；
- [I/O 排查](/docs/CS/OS/Linux/Performance/IO.md) — 看 await / aqu-sz 而不是 `%util`、排队慢与设备慢，配“一次 I/O 的延迟分解”图；
- [网络排查](/docs/CS/OS/Linux/Performance/Network.md) — softnet 丢包、重传率、带宽受限与延迟受限、accept 队列溢出，配“一个包从网卡到应用”路径图。

单看 load average 怎么算出来（D 状态为什么算进去）见 [performance](/docs/CS/OS/Linux/performance.md)——它是根目录下的单篇源码剖析，与 Performance 目录视角不同，不要混。

### Tools and Commands

工具按"从现象到内核"的层次组织，入口是 [Tools 导航](/docs/CS/OS/Linux/Tools/README.md)。

- **观测与追踪**：[perf](/docs/CS/OS/Linux/Tools/Perf.md)（采样剖析）、[ftrace](/docs/CS/OS/Linux/Tools/ftrace.md)（函数追踪）、[eBPF](/docs/CS/OS/Linux/Tools/eBPF.md) 与 [BPF](/docs/CS/OS/Linux/Tools/BPF.md)（工具视角；内核实现见 [eBPF 内核实现](/docs/CS/OS/Linux/eBPF.md)）、[strace](/docs/CS/OS/Linux/Tools/strace.md)（系统调用）、[Debug](/docs/CS/OS/Linux/Tools/Debug.md)（崩溃与调试）；
- **命令速查**：[Tools.md](/docs/CS/OS/Linux/Tools/Tools.md) 是按功能整理的常用命令表，与导航首页不是一回事；[CMD](/docs/CS/OS/Linux/Tools/CMD.md) 收文本处理常用命令；
- **网络与排障**：[network](/docs/CS/OS/Linux/Tools/network.md)（按协议层排障）、[curl](/docs/CS/OS/Linux/Tools/curl.md)（[Linux 命令搜索](https://wangchujiang.com/linux-command/) 可查用法）；
- **环境与服务**：[shell](/docs/CS/OS/Linux/Tools/shell.md)（shell 行为背后的内核机制）、[systemd](/docs/CS/OS/Linux/Tools/systemd.md)（PID 1 与 cgroup 边界）、[Nix](/docs/CS/OS/Linux/Tools/Nix.md)（声明式包管理）、[VNC](/docs/CS/OS/Linux/Tools/VNC.md)、[Termux](/docs/CS/OS/Linux/Tools/Termux.md)（Android 上的 Linux 环境）。

## Subtree Organization

本子树是全库最活跃的领域，以下规则修改时必须遵守：

### 目录与文件

- **`Linux/Linux.md` 是唯一枢纽**，全库被引最多的文件，**不要改名**。`Linux/` 下没有 `README.md` 是全库常态——很多目录都缺，别顺手新建。
- `Linux/` 根目录放横切机制**（不属于单一子系统）**：`Interrupt.md`、`Calls.md`、`timer.md`、`workqueue.md`、`eBPF.md`、`KernelInfra.md`、`LXC.md` / `namespace.md` / `cgroup.md` / `SELinux.md`、`KVM.md`、`Swap.md`、`ZeroCopy.md`、`performance.md`、`Architecture.md`、`Experience.md`、`build.md`。
- **子系统各建子目录**：`proc/`（进程/调度/信号/IPC）、`mm/`、`fs/`、`net/`、`IO/`、`Lock/`、`dev/`、`boot/`（启动链）、`module/`、`struct/`（内核数据结构）、`Tools/`、`Distribution/`。
- **2026-10 起新增的子目录**（各有独立 README 枢纽）：`cgroup/`（v2：知识地图 / 控制器接口 / 委派实践；根目录的 `cgroup.md` 保留为 **v1 视角**入口）、`PM/`（电源管理：知识地图 / cpuidle / cpufreq / suspend / runtime PM / devfreq）、`Performance/`（2026-12 新增：性能排查总纲 / 性能原理 / 性能案例集 / 场景手册 / 性能优化 / CPU / 内存 / I/O / 网络）、`Security/`（2026-12 新增：能力与 seccomp / LSM / 内核加固）、`Container/`（2026-12 新增：容器内核面总览，配合根目录 `namespace.md` 与 `LXC.md`）、`Virt/`（2026-12 新增：KVM 之外的 virtio/vhost/VFIO 设备虚拟化）。
- ⚠️ **`Linux/performance.md` 与 `Linux/Performance/` 是两个东西**：前者是 **load average 的单篇源码剖析**（`performance.md` 在根目录），后者是**性能排查方法论的子树**（`Performance/` 目录，有 README 枢纽）。两者视角不同、互相链接，不要合并，也不要认为 `performance.md` 是 Performance 目录的入口——入口是 `Performance/README.md`。
- **新增子目录后必须回 `Linux.md` 挂入口**（踩过：目录迁移完忘了挂，新目录的 README 引用数一度为 0）。
- **所有锁相关笔记统一放 `Linux/Lock/`**，不要在 `Linux/` 根目录新建 `lock.md`（历史撞名已合并）。

### 命名与结构陷阱

- ⚠️ **`Linux/0.11.md` 讲的是 Linux 自己 1991 年的早期版本**（`bootsect.s` / `setup.s` / `head.S` / `init/main.c`），是现代内核的直系祖先，**不是教学内核**，不要迁到 `OS/` 根或与 xv6 / rCore / osask 并列。
- ⚠️ **`OS/Boot/` 与 `OS/Linux/boot/` 是两个不同目录**：前者只有旧的 `Grub.md`，启动链主题在后者（`README.md` / `Start.md` / `init.md` / `U-Boot.md` / `arm.md` / `crash.md`）。
- ⚠️ `mm/memory.md` 是 **boot 阶段的初始化笔记**，**不是内存子系统总入口**（全站有旧链接把它当 "Linux Memory"，属历史错配）。
- ⚠️ **`struct/struct.md` 只讲 llist**，文件名覆盖面远大于内容，是历史沿用名；`struct/` 的地图以 `struct/README.md` 为准。同理 `Tools/Tools.md`（命令速查表）与 `Tools/README.md`（笔记导航）**不是一回事**。
- ⚠️ **标题避免用全角标点**（如 `## freezer：冻结与终止`）：`validate_links.py` 的 `anchors_of()` 会按全角冒号把标题切成两个锚点，与 docsify 的 `slugify()` 行为不一致，导致 BAD ANCHOR 误报。中英混排标题用**半角空格**分隔。

### 内核源码核实

**先确认本机有没有源码树**：

```bash
ls -d ~/Tools/linux-* ~/src/linux-* /usr/src/linux-* 2>/dev/null
```

有就优先用本地树（`grep` 最快，还能跨文件检索）；没有再走远程端点。

远程端点用 kernel.org 的 `plain` 接口。**本子树以稳定补丁 tag `v7.2.7` 为基线，它位于 stable 树的 `linux-7.2.y` 上**；主线发布 tag 是 `v7.2`（= 7.2.0），位于 torvalds 树，拿 `v7.2.7` 去查 torvalds 树只会拿到 404 HTML。下面以 `v7.2.7` 为例（对照主线首发时把仓库换成 `torvalds/linux.git`、tag 换成 `v7.2`）：

```bash
K="https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/plain"
curl -sL -m 40 "$K/kernel/panic.c?h=v7.2.7"
```

**端点可用性随机器与网络而变**：`elixir.bootlin.com` 有 Anubis 反爬，`/source`、`?raw=1`、`/A/` 简写、`/api/v1/source/` 都可能返回 **HTTP 200 但正文是 "Making sure you're not a bot!"**；GitHub API 有 403 限流、`raw` 有 429。**判断"是否真拿到了内容"要看 `wc -l` 与首行是不是 `<!DOCTYPE html>`，不要只看 HTTP 状态码。**

**四个必须知道的操作坑**：

1. **判断文件是否存在不能只看 `curl -w %{http_code}`** —— 该状态码会因缓存给出过期值（曾把 404 的 2932 字节 HTML 当成正常响应，导致"文件存在"的错误结论，进而引用了不存在的符号）。可靠做法：`wc -l` 看行数 + `head -1` 判断是否 `<!DOCTYPE html>`。
2. **猜路径极易落空，v7.2.7 大量文件已搬迁/改名**。用 tree 页取真实清单（比 `Makefile` 反推更准）：
   ```bash
   curl -sL "https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/btrfs?h=v7.2.7" \
     | grep -oE "fs/btrfs/[a-z0-9_-]+\.(h|c)" | sort -u
   ```
   搬迁大户：`kernel/tty.c` → 拆成 `drivers/tty/tty_{io,ioctl,jobctrl,buffer,ldisc}.c`；`kernel/crash.c` → `kernel/crash_core.c` + `crash_reserve.c`；`fs/fuse/fuse.h` → `fuse_i.h` + `dev.h`；`drivers/input/core.c` → `input.c`；`fs/btrfs/*.h` 改**下划线命名**（`block-group.h`/`delayed-ref.h`）。
3. **结构体定义可能不在你以为的头文件里** —— 例如 btrfs 核心定义搬到了 **uapi 头** `include/uapi/linux/btrfs_tree.h`；`struct btrfs_key` 不在 `fs/btrfs/` 下。
4. **大批量 grep 偶发返回空结果**：对确认含目标串的大文件（数千行）执行 `grep` 曾多次返回空，而同样的检索改用专用搜索工具（Grep / ripgrep）或把源码落盘后再 `grep` 却正常。**若 grep 结果与预期矛盾，换检索方式重试，不要据此认定"符号不存在"**。

**文件命名反推**：某目录的头文件常与 Makefile 里的 `.o` 名同源（下划线）；`/include/uapi/linux/` 下的类型定义优先于私有头。

**API 迁移强度**（v7.x 相较旧资料改动极大，写作时**必须逐个核实符号是否存在**）：`cpuidle_go_billiard()` 已删、`struct suspend_ops`→`platform_suspend_ops`（成员全变）、cpufreq 的 `name` 从函数指针变定长数组且 `target` 已 Deprecated、`pci_iomap*`→`pcim_*`、`struct spi_master`→`spi_controller`、FUSE 的 `FUSE_CAP_*` 去 `CAP_` 中缀且语义翻转、`FUSE_OPT` 宏移除。**凭印象写必错**。

**版本事实陷阱**：sysctl / feature gate **存在 ≠ 它还生效**。判断"当前实际行为"要读**消费方函数读的是哪个变量**以及**默认值代码**，只看 sysctl 表条目或 gate 状态会写出过时结论。同类陷阱还有两条：① 官方文档可能过时于源码（如 kdump.rst 写 "at least 256M" 而 `DEFAULT_CRASH_KERNEL_LOW_SIZE` 已是 128 MiB）——**常量以源码为准**；② 符号"存在 ≠ 仍是原语义"（`FUSE_INIT_RESERVED` 占 bit 31 导致 64 位能力从 bit 32 起）。

### 移动笔记

`git mv` → 脚本全库精确替换旧路径 → grep 复核残留 → **回枢纽页补新目录入口** → 全库死链扫描（路径必须 `urllib.parse.unquote`，否则 `%20` 误报）。同时告知用户 GitHub Pages 上被收藏的 URL 有 404 风险。

## Links

- [Experience](/docs/CS/OS/Linux/Experience.md)
- [Computer Organization](/docs/CS/CO/CO.md)
- [Distributed System](/docs/CS/Distributed/Distributed.md)
- [Computer Network](/docs/CS/CN/CN.md)

## References

1. [Experience with Processes and Monitors in Mesa](https://people.eecs.berkeley.edu/~brewer/cs262/Mesa.pdf)
2. [Linux核心概念详解](https://s3.shizhz.me/)
3. [linux-insides](https://0xax.gitbooks.io/linux-insides/content/)
4. [Linux0.11源码解析](https://zhuanlan.zhihu.com/c_1094189343643652096)
5. [The Linux Kernel documentation](https://www.kernel.org/doc/)
6. [Linux Weekly News](https://lwn.net/)
7. [최신 ARM 리눅스 커널 5.x/6.x 분석 블로그](http://jake.dothome.co.kr/)

常备书单（按需挑读）：

- Linux Performance and Tuning Guidelines
- Linux 内核源码剖析 - TCP/IP 实现
- Linux 内核源代码情景分析
- Linux 内核设计与实现
- 深入理解计算机系统
- UNIX 网络编程
- UNIX 环境高级编程
- 图解 TCP/IP
- 网络是怎样连接的
- Linux 内核完全注释
- 支撑处理器的技术
- An Introduction to GCC
- Linkers and Loaders
- Linux 设备驱动程序
- 深入理解 Linux 内核
- 深入理解 Linux 虚拟内存管理
- Systems Performance : Enterprise and the Cloud
- TCP/IP Architecture, Design and Implementation in Linux
- TCP/IP Illustrated, Volume 1: The Protocols
- The Design and Implementation of the FreeBSD Operating System
- Debug Hacks : 深入调试的技术和工具
- [鸟哥的 Linux 私房菜](https://linux.vbird.org/)
