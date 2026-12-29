## Introduction

先做一个思想实验：设想一台**没有操作系统**的计算机。你在裸机上写了一个程序，它可以直接访问任何内存地址、操纵任何设备——听起来很自由，但每个问题都得自己解决：从磁盘的哪个扇区把代码读进内存？屏幕输出往哪个端口写几个字节？磁盘块坏了谁来标记？更麻烦的是，当你想再跑第二个程序时，噩梦开始了：两个程序都想用全部内存，都想独占 CPU，谁先谁后？一个程序写坏了内存，另一个跟着遭殃。

操作系统就是为了终结这种混乱而存在的软件层。它夹在硬件与应用程序之间，替所有人做三件事：**把硬件变得好用**（你双击一个图标，它替你完成加载代码、分配内存、调度 CPU、读写文件的全过程）、**把一份资源公平地分给几十个程序**（让它们"同时"跑在一台机器上，且互不干扰）、**看住可能越权的家伙**（限制应用能碰什么，隔离进程之间的破坏）。

从程序员的视角看，操作系统只露出一道门——**系统调用接口**（system call）。应用隔着这道门请求内核服务，不必关心硬件的具体差异。先看操作系统要同时回应的四个问题——前三个是它必须提供的目标，第四个是贯穿始终的约束：

- **程序怎么写？** —— **抽象（Abstraction）**：把物理硬件包装成统一、好用的对象——CPU 变成进程，内存变成地址空间，磁盘变成文件。上层应用不必了解物理细节。
- **多份需求怎么共享一份资源？** —— **复用（Multiplexing）**：让多个程序看起来"同时"运行。CPU 靠时间切片实现并发，内存靠地址空间共享物理页。
- **怎么互不干扰？** —— **隔离（Isolation）**：进程之间设访问控制，防止坏程序或恶意程序破坏别人的数据；用户态与内核态之间划一条界，限制应用的越权操作。
- **代价多大？** —— **性能（Performance）**：抽象不能太慢，隔离不能太贵，否则操作系统就白干了。

操作系统在机器里的位置，先钉在一张图上——应用永远要隔着系统调用这道受控入口，才触得到硬件：

<div style="text-align: center;">

![操作系统的分层位置](./img/os-stack.svg)

</div>

<p style="text-align: center;">图 1. 操作系统的分层位置：往下是一次请求的完整路径，往上回结果与中断；横贯的虚线是用户态 / 内核态分界。</p>

先记住：这张图只钉住操作系统在纵向栈中的**位置**——尤其是第 ① 层“边界”。下一章 Mental Model 会把这一位置展开成四层递进模型。

这四个问题不是并排站着的，而是互相拉扯的：抽象越彻底，越藏得住硬件的能力，性能往往越吃亏；隔离越强，跨边界的次数越多、代价越高；策略越统一，越难照顾那类最了解自己的应用。**操作系统设计的全部艺术，就是在这些冲突里找平衡点**——从目标转到冲突上，就得到贯穿本页的三条张力：抽象 ↔ 能力、隔离 ↔ 成本、策略 ↔ 机制。性能不是第四层能力，而是称量所有取舍的尺子；这也解释了为什么下一章把操作系统归纳为“一道边界 + 三层能力”，而不是“四层能力”。

---

## Mental Model

一句话：**操作系统 = 一道边界 + 三层能力**。它先靠硬件特权级在用户代码和自己之间划一条线（放权让用户代码直接跑，但随时收得回来），再在这条线之上把硬件抽象成对象、把对象分给多个进程，最后把一整个应用甚至一整台机器打包成可交付的单位。四层台阶，下一层是上一层的前提：

| 台阶 | 回答的问题 | 关键机制 | 这一层要是坏了 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| ① 边界 | 谁说了算：放出去的 CPU 怎么收回来？ | 用户态 / 内核态、系统调用、陷入与返回、定时器中断、上下文切换 | 一个死循环就能卡死整机；应用能直接改页表、关中断 | [Virtualization](#virtualization) |
| ② 抽象 | 看到什么：硬件怎么变成对象？ | 进程、地址空间、文件；页表把虚拟地址译成物理页 | 抽象泄漏：通用策略拖慢特殊应用，只好给它开绕过口子 | [Virtualization](#virtualization)、[Core Subsystems](#core-subsystems) |
| ③ 分派与隔离 | 怎么共享：一份资源多人怎么分？ | 调度、换页与回收、VFS 与页缓存、中断与驱动、IPC 与锁 | 饿死、抖动、死锁、数据损坏 | [Core Subsystems](#core-subsystems)、[Concurrency and Communication](#concurrency-and-communication) |
| ④ 组合 | 怎么交付：一整块东西怎么当单位交出去？ | 容器（namespace + cgroup）、虚拟机（Hypervisor） | 隔离被穿透（容器逃逸），或者资源账算不清 | [Isolation at Application Scale](#isolation-at-application-scale) |

回到 Introduction 的四个问题，它们在这四层里各有落点：**抽象**对应第 ② 层，**复用与隔离**对应第 ③ 层，**性能**作为衡量各层代价的尺子横贯全程；第 ① 层边界是放权的前提，第 ④ 层组合则把问题从“进程怎么共享”推进到“整个应用怎么交付”。

<div style="text-align: center;">

![操作系统的四层台阶](./img/os-mental-model.svg)

</div>

<p style="text-align: center;">图 2. 操作系统的四层台阶：从左到右，右边一层站在左边一层的肩膀上（箭头是依赖，不是调用顺序）；底部是贯穿全程的主线、三对张力与两把尺子。</p>

怎么读这张图：

- **顺着读（从左到右）**：先有边界，才敢把 CPU 交给用户代码；先有抽象，才谈得上把资源分给多个进程；先有分派，容器和虚拟机才有东西可分。后面每一章都能落到这四级里的某一级。
- **倒着查（有症状时从右往左回退）**：先问"是组合层没配好，还是分派层分错了"，再回到边界与抽象。下面这张表可以当作排障时的第一反应清单。

| 你看到的症状 | 先去哪一层 | 找什么 |
| :-- | :-- | :-- |
| 进程卡死，但 CPU 没跑满 | ③ 分派 | 在等锁、等 I/O 还是等页；是不是死锁 |
| 机器越来越慢，磁盘狂转 | ② 抽象、③ 分派 | 内存不够触发换页抖动（swap），或页缓存 / 回收在打架 |
| 容器里 `top` 看到整机 CPU，自己却吃不满 | ④ 组合 | cgroup 的配额与绑核；namespace 只改视图、不改配额 |
| 进程「访问了不该访问的地址」被杀 | ① 边界、② 抽象 | 地址空间隔离 + 缺页异常；内核按页表与权限位裁决 |
| 两个进程互相等对方手里的锁 | ③ 分派 | 死锁四条件：互斥、持有并等待、不可剥夺、循环等待 |
| 一个驱动崩溃，把整台机器拖死 | 内核结构 | 宏内核里驱动与文件系统共享内核地址空间，见 [Kernel Structure](#kernel-structure) |

台阶之外还有两条横切线：**三对张力**管"为什么这样设计"，**代价与历史**管"设计得好不好、当年为什么那样选"。前者在下一章，后者在 [Measuring the Cost](#measuring-the-cost) 与 [OS History](#os-history)。

---

## Reading Path

同一片内容有几种读法，取决于你带着什么问题进来：

- **第一次来，想建立整体认知**：顺着本页走一遍——Introduction → Mental Model → Three Design Tensions → Virtualization → Boot → Kernel Structure → Core Subsystems → Life of a Request → Concurrency and Communication → Isolation at Application Scale → Measuring the Cost → OS History。这一圈能把四层台阶填满，再往下看子册就不会迷路。对应的通用理论笔记是 [process](/docs/CS/OS/process.md)、[memory](/docs/CS/OS/memory.md)、[scheduling](/docs/CS/OS/scheduling.md)、[IO](/docs/CS/OS/IO.md)、[Deadlocks](/docs/CS/OS/Deadlocks.md)、[Security](/docs/CS/OS/Security.md)。
- **要读 Linux 源码、查内核问题**：直接从 [Linux 枢纽](/docs/CS/OS/Linux/Linux.md) 进。先看 [Architecture](/docs/CS/OS/Linux/Architecture.md)——它跟着一次 Nginx 请求横穿进程、内存、网络三条链，是最好的横向地图；再按子系统进 [proc](/docs/CS/OS/Linux/proc/README.md)、[mm](/docs/CS/OS/Linux/mm/README.md)、[fs](/docs/CS/OS/Linux/fs/README.md)、[net](/docs/CS/OS/Linux/net/README.md)、[IO](/docs/CS/OS/Linux/IO/README.md)、[Lock](/docs/CS/OS/Linux/Lock/README.md)；查性能问题从 [Performance](/docs/CS/OS/Linux/Performance/README.md) 进。
- **要搞懂虚拟化、容器与云**：先读 [Virtualization](#virtualization) 与 [VM](/docs/CS/OS/Virtualization/VM.md)，再看 [KVM](/docs/CS/OS/Linux/KVM.md)、[namespace](/docs/CS/OS/Linux/namespace.md)、[cgroup](/docs/CS/OS/Linux/cgroup/README.md)、[LXC](/docs/CS/OS/Linux/LXC.md)，最后接到 [Container 枢纽](/docs/CS/Container/Container.md)。这条路线正好走台阶的 ①→④。
- **想动手写一个内核，或补一节操作系统课**：从 [xv6](/docs/CS/OS/xv6/xv6.md) 起手（Unix v6 的重写，代码量小、能读完），配合 [rCore](/docs/CS/OS/Teaching/rCore.md)、[osask](/docs/CS/OS/Teaching/osask.md)、[BookOS](/docs/CS/OS/Teaching/BookOS.md) 与 [CSAPP](/docs/CS/OS/Teaching/CSAPP.md)；用 [qemu](/docs/CS/OS/Virtualization/qemu.md) 跑起来最快。
- **只想看历史与血统**：直接跳 [OS History](#os-history)，或看 [UNIX 家族](/docs/CS/OS/unix/Unix.md)、[FreeBSD](/docs/CS/OS/unix/FreeBSD.md)、[macOS](/docs/CS/OS/mac/mac.md)、[Windows](/docs/CS/OS/Windows/Windows.md)、[Android](/docs/CS/OS/Android/Android.md)、[Fuchsia](/docs/CS/OS/Fuchsia/Fuchsia.md)。

---

## Three Design Tensions

理解任何一个操作系统决策，几乎都能还原成下面三个问题之一。它们是本页的主线，后面每一节都会回到这里。

### Abstraction vs. Power

操作系统靠抽象把硬件变得可编程：CPU 变成进程，内存变成地址空间，磁盘变成文件。抽象越彻底，应用越好写、越可移植；代价是硬件的真实能力被通用接口"藏"了起来——一个数据库很清楚自己的访问模式，却只能透过通用页缓存和通用文件系统去碰磁盘；一个网络服务知道自己的报文生命周期，却只能透过通用 socket 缓冲去收发。

因此有了那句箴言 *Don't hide power*：抽象的职责是**暴露能力**，而不只是**遮蔽差异**。这条张力在宏内核与外核之争中反复出现——前者用一套通用抽象覆盖所有人，后者干脆只做保护、把抽象还给应用。

### Isolation vs. Cost

隔离必须有硬件边界支撑，而每一次跨越边界都有代价：用户态到内核态要陷入、进程之间要切页表、地址空间之间要传消息而不是传指针。边界划得越细（每个文件系统、每个驱动各自一个进程），单个组件出错的爆炸半径越小，但完成一件普通的事要跨越的边界就越多。

宏内核与微内核的分歧本质上就是**这条边界划在哪里**：是划在"内核 vs. 用户"这一处，还是划在内核内部的每个组件之间。容器技术则是这条张力的另一个侧面——它把隔离的粒度从进程抬到整个应用，代价是共享同一个内核。

### Policy vs. Mechanism

操作系统应该替应用做决策，还是只提供机制让应用自己决策？通用策略（比如"用 LRU 近似换页""用公平调度分时间片"）让大多数程序在不做任何调优的前提下工作良好；但总有一类应用比内核更了解自己，它们需要的是**能覆盖策略的口子**——`mmap` 让数据库自己管映射、`io_uring` 让网络服务自己管提交队列、`O_DIRECT` 让存储引擎绕开页缓存。

外核（Exokernel）把这一条推到极致：内核只回答"这个资源属于谁"，完全不回答"这个资源该怎么用"。而可加载模块、eBPF、`/sys` 可调项则是宏内核在不动架构的前提下给出的妥协答案。

> [!TIP]
>
> 把这三对张力当成排优先级时的提问清单：这个设计把抽象做厚了还是做薄了？边界划在哪儿、每次跨边界花多少？这个决定该由内核替所有人做，还是留给应用自己拿主意？

把三对张力再压成一张对照表，遇到任何设计决策都可以往上套：

| 张力 | 一句话 | 在争什么 | 典型取舍 |
| :-- | :-- | :-- | :-- |
| 抽象 vs. 能力 | 藏多少、露多少 | 通用接口够不够用，要不要留口子 | 通用页缓存 vs `O_DIRECT`；socket vs DPDK |
| 隔离 vs. 成本 | 边界划多细、要跨几次 | 爆炸半径换多少开销 | 宏内核 vs 微内核；进程 vs 线程；容器 vs 虚拟机 |
| 策略 vs. 机制 | 谁来做决定 | 内核替所有人定，还是留给应用 | LRU 近似换页 vs `mmap`；公平调度 vs 实时优先级 |

---

## Virtualization

承诺开出来了，靠什么兑现？靠**虚拟化**：把物理资源转换成更通用、更强大、更易用的虚拟形态。虚拟化作用在三类资源上——**CPU** 被虚拟成进程，**内存** 被虚拟成地址空间（见 [memory](/docs/CS/OS/memory.md)），**磁盘** 被虚拟成文件（见 [file](/docs/CS/OS/file.md)）。三张答卷摆在一起看：

<div style="text-align: center;">

![虚拟化：三类资源各自的抽象](./img/os-abstractions.svg)

</div>

<p style="text-align: center;">图 3. 虚拟化：三类资源各自的抽象：横向读一行就是一个抽象——左边是程序真实拥有的，右边是它以为拥有的，中间的箭头是达成这个错觉的机制。</p>

本节以 CPU 虚拟化为主线展开，因为它是三者中最先要解决的问题：想让多个程序共享 CPU，操作系统得先解决**自己怎么把 CPU 拿回来**。虚拟内存与文件系统分别在各自的子系统笔记里展开。

### CPU Virtualization

CPU 虚拟化的核心是**时分复用**：让一颗物理 CPU 在多个进程之间快速切换，使每个进程都以为自己独占 CPU。思路很朴素——让 A 跑一小段时间，切到 B，再切回 A，如此往复。人对"卡顿"的感知阈值大约是 100 毫秒，而现代操作系统的时间片通常只有几毫秒，所以看起来就是"同时在跑"。

打个比方：一位柜台员一次只能接待一位客户，但每几分钟就换下一位——只要切换得足够快，排队的人就会觉得自己一直在被服务。

但"看起来同时"不等于"真的同时"。**并发（Concurrency）** 是结构上能同时处理多个任务（时间片轮转也算），**并行（Parallelism）** 是物理上同一时刻真有多份工作在跑（要多核、多机）。两者在日常语境里常被混着说，其实是两件事，延伸见 [Parallel](/docs/CS/OS/Parallel.md)。

实现时分复用有两头拦路虎：

1. **性能**：虚拟化本身不能引入太高的开销，否则操作系统就失去了存在意义；
2. **控制权**：必须在高效执行用户代码的同时，保留随时把 CPU 收回来的能力——应用不能绕过操作系统直接摆布硬件。

第一个挑战的答案出乎意料地简单：**什么都不做**。用户进程的代码直接跑在物理 CPU 上，不解释、不翻译，只在需要内核服务时才进内核。这个决定让虚拟化几乎零开销，也把全部难题都推给了第二个挑战：怎么在放权运行用户代码的同时，还能随时把 CPU 收回来？

### User Mode and Kernel Mode

解决"控制权"的是硬件提供的**特权级**机制。几乎所有现代 CPU 都至少有两种执行模式：

- **用户态（User Mode）**：权限受限。不能执行特权指令（比如直接改页表、关中断、操作设备），一旦想做，就会触发异常陷阱，交给内核处理。
- **内核态（Kernel Mode）**：权限完整。任意指令、任意内存、任意设备都放行，负责管理整个机器。

应用程序默认跑在用户态。当它要读写文件、申请内存时，必须通过**系统调用（System Call）** 明确地请求内核。这就像银行柜台：客户（应用）不能自己走进金库（硬件），所有要求都得从柜台（系统调用）递进去，由柜员（内核）代办——柜台既是服务窗口，也是安全边界。系统调用会触发一次从用户态到内核态的**陷入（Trap）**，内核办完事，再用 **return-from-trap** 指令回到用户态。

两个世界、两扇门：

<div style="text-align: center;">

![用户态与内核态：一堵墙，两扇门](./img/os-mode-switch.svg)

</div>

<p style="text-align: center;">图 4. 用户态与内核态：一堵墙，两扇门：上下两块是同一颗 CPU 的两种执行模式，仅有的两个出入口就是两支箭头——除此之外没有路径能穿越这堵墙。</p>

这套机制有个先有鸡还是先有蛋的问题：内核要处理陷入，就得先告诉硬件"发生陷入时跳去哪里"。这份登记工作由**内核在启动早期**完成：固件与引导程序先把内核装入内存并把控制权交给它，内核再初始化硬件、建立**陷入表（Trap Table）**，最后启动第一个用户态进程（通常是 init）。此后，所有特权操作都必须经过内核。

这套机制同时回答了三条张力里的两条：特权级是"隔离"的物理形态（张力二），系统调用的集合就是内核愿意提供的"抽象面"（张力一）——系统调用表里有什么，应用就只能用什么样的抽象。

### Regaining Control: Timer Interrupt

特权级解决了"应用不能越权"，但还没解决"应用不放权"。做一个最坏的设想：某个进程陷入死循环，且从不调用任何系统调用——它根本不给内核登场的机会，CPU 就永远被它霸占，整个系统卡死。

历史上真有两种答案：

- **协作式抢占（Cooperative Preemption）**：内核指望进程主动发起系统调用或让出 CPU。死循环进程就是上面那个噩梦的活体版本。早期操作系统（如 Windows 3.x）采用这种方式。
- **抢占式调度（Preemptive Scheduling）**：不指望进程自觉，而是由硬件定时器周期性触发时钟中断，强制把控制权交回内核。内核在启动时开启定时器（特权操作），之后不管进程是否配合，时间一到就会被打断。现代操作系统全部采用抢占式调度。

抢占发生时，控制权的移交链路是这样的：

<div style="text-align: center;">

![一次抢占的完整链路](./img/os-timer-pipeline.svg)

</div>

<p style="text-align: center;">图 5. 一次抢占的完整链路：编号 ①→⑥ 即执行顺序，第一行向右、第二行向左；上半段是硬件与陷入表的固定动作，下半段才轮到内核做决策。</p>

定时器中断的完整流程：

1. 内核在启动时把定时器的周期配置好；
2. 时间到，硬件触发中断，自动把当前程序计数器和部分寄存器压进内核栈；
3. CPU 按陷入表的登记，跳到中断处理函数；
4. 处理函数做完必要的清理，调用**调度器**决定接下来跑哪个进程；
5. 调度器选好目标进程，执行**上下文切换**；
6. **return-from-trap** 恢复目标进程的寄存器，回到用户态继续执行。

注意这里的设计取舍：定时器周期越短，交互越流畅、单个进程的等待越短，但上下文切换的开销占比越高；周期越长则相反。这个旋钮本身就是三条张力的日常体现。

### Context Switch

**上下文切换（Context Switch）** 是调度器真正执行"换进程"的底层操作。概念很简单：把当前进程的寄存器状态存下来，把下一个进程的寄存器状态恢复上去。但它像频繁刷交通卡——单次扣款不起眼，一天下来就是一笔大账。它是内核里最频繁的操作之一，开销直接影响系统吞吐量。

一个典型的上下文切换需要保存和恢复：

- 通用寄存器（x86-64 下是 RAX–R15，ARM64 下是 X0–X29）
- 程序计数器（PC / RIP）
- 栈指针（SP / RSP）
- 页表基址寄存器（CR3 / TTBR0_EL1）——换它就会触发 TLB 刷新
- 浮点 / SIMD 寄存器（如果启用了懒保存）

上下文切换的开销主要来自两处：**寄存器的保存 / 恢复**（通常几百纳秒）和 **TLB 刷新后的缓存失效**（后续可能出现大量缓存缺失，这部分往往比保存寄存器本身更贵）。

这也是"隔离 vs. 成本"最直观的计价方式：地址空间隔离的好处是进程之间互不干扰，账单则是每次切换都要付一次 TLB 失效的代价。线程之所以比进程"轻"，正是因为它放弃了地址空间隔离、免掉了这一部分账单。

> [!TIP]
>
> **Reboot is Useful**
>
> 在协作式抢占下，死循环的唯一解法就是重启。重启的价值不止于此——它能把软件状态重置回一个已知且充分测试过的初始态、回收泄漏的资源（内存、文件描述符、socket），而且本身就容易自动化。
>
> Windows 的"重启能解决 90% 的问题"的民间智慧，底层逻辑就在这里：操作系统的许多状态在运行时会悄然漂移，重新启动能一次性把它们洗干净。

---

## Boot: From Bare Metal to the First Process

上一节反复出现的机制——陷入表、特权级切换、定时器——都不是天生就有的，它们由内核在启动时亲手建立。所以启动过程是检验理解的好地方：它完整展示了"一台裸机如何一步步变成能跑进程的机器"。

<div style="text-align: center;">

![开机三步：从裸机到第一个进程](./img/os-boot-chain.svg)

</div>

<p style="text-align: center;">图 6. 开机三步：从裸机到第一个进程：固件找启动介质，Bootloader 把内核搬进内存，内核建好机制后拉起第一个用户进程。</p>

1. **固件初始化**（[BIOS](/docs/CS/OS/Boot/BIOS.md) / UEFI）：加电自检（POST）、枚举硬件、建立最小化的 I/O 服务，然后按启动顺序找到启动介质，把控制权交给它；
2. **Bootloader**（如 [GRUB](/docs/CS/OS/Boot/Grub.md)、systemd-boot、U-Boot）：把内核镜像和初始 RAM 文件系统（initramfs）搬进内存、设好启动参数，然后把控制权交给内核入口点。这一步是硬件与内核之间的桥；
3. **内核启动**：解压、初始化内存管理与中断子系统、建立陷入表、打开定时器，最后拉起第一个用户态进程（Linux 下是 init 或 systemd），由它撑起整个用户空间。

到这一步，前面的机制就完整了：陷入表就位 → 系统调用与中断可用；定时器开启 → 抢占可用；第一个用户进程起来 → 用户态与内核态的分工真正开始运转。进程此后完整的创建、切换与销毁见 [process](/docs/CS/OS/process.md)。

更细的启动流程与内核早期初始化见 [BootLoader](/docs/CS/OS/Boot/BootLoader.md)、[Linux boot](/docs/CS/OS/Linux/boot/Start.md) 与 [init](/docs/CS/OS/Linux/boot/init.md)；macOS 与 Windows 的启动链各有各的走法，见 [mac 启动](/docs/CS/OS/mac/Boot.md) 与 [Windows 启动](/docs/CS/OS/Windows/Boot.md)。

---

## Kernel Structure

机制有了，来源也清楚了，下一个问题是**代码怎么摆**：哪些逻辑跑在内核态、它们之间怎么组织。这就是内核结构（Kernel Structure）要回答的问题，也是"隔离 vs. 成本""策略 vs. 机制"两条张力最激烈的战场。

### Monolithic Kernels

宏内核是更传统的方案：内存管理、文件系统、设备驱动、网络协议栈等全部编译进一个内核二进制，运行在同一地址空间里。优点是系统调用开销低（函数调用级别的跳转），缺点是任何一个组件的 bug 都可能导致整个内核崩溃。Linux、所有 BSD 分支、Solaris 是典型代表；Windows NT 以宏内核为主，但通常单独归为混合内核（见下文 Note）。

现代宏内核用**可加载模块（Loadable Kernel Module, LKM）** 弥补了部分缺陷——驱动、文件系统等可以在运行时动态插入或卸载，不必每次重新编译内核。Linux 上还有更细粒度的口子：eBPF 允许在不写模块的前提下向内核注入受限的自定义逻辑，[cgroup](/docs/CS/OS/Linux/cgroup/README.md) 与 [namespace](/docs/CS/OS/Linux/namespace.md) 则为隔离提供了可组合的原语。

### Microkernels

微内核只把最基础的机制留在内核态：**地址空间管理**、**进程间通信（IPC）** 和 **线程调度**。文件系统、内存管理、驱动、网络协议栈等全部变成独立的**用户态服务进程**，通过消息传递与微内核交互。理论上这种架构更安全（服务崩溃不影响内核和其他服务）、更易扩展、更适合分布式部署，但每次服务请求都要经过 IPC 切换，性能开销显著高于宏内核的函数调用。

微内核在学术界（Mach、L4、K42）和特定领域（QNX、PikeOS——用于汽车、航天等对安全要求严格的嵌入式场景）有成功应用，但在通用桌面和服务器市场始终未能替代宏内核。Mach 的后代 **XNU**（macOS / iOS 的内核）是一个**混合内核**——它把 BSD 的文件系统和网络协议栈放回内核态，以弥补纯微内核的性能短板，同时保留微内核的进程管理模型。Google 的 Fuchsia 内核 Zircon 也是微内核。

### Comparison

三种结构摆在一起看，差别在于"哪些东西被关进了内核态"；下表先并排比较宏内核与微内核，外核作为“只留机制、不设策略”的极端对照放在下一节：

<div style="text-align: center;">

![三种内核结构：边界划在哪里](./img/os-kernel-structures.svg)

</div>

<p style="text-align: center;">图 7. 三种内核结构：边界划在哪里：三列共用同一条虚线（用户态 / 内核态分界），比看的只是虚线上方压了多少东西——从左到右，搬进用户态的组件越来越多。</p>

| 维度 | 宏内核 | 微内核 |
| :-- | :-- | :-- |
| **定义** | 完整操作系统运行在内核态，所有子系统共享同一地址空间 | 仅地址空间管理、IPC、线程调度在内核态；其余为用户态服务进程 |
| **内核大小** | 极大：Linux 6.13 源码约 3900 万行（含注释、文档、空行与构建脚本，其中驱动约 2500 万行） | 极小：seL4 内核约 8700 行 C + 600 行汇编，其形式化证明脚本约 20 万行 Isabelle |
| **系统调用开销** | 低（函数调用级切换） | 高（需经 IPC，上下文切换 + 消息传递） |
| **隔离性** | 进程隔离靠 MMU；内核内部无隔离，一个组件崩溃可导致全系统 panic | 服务进程各自独立地址空间；单个服务崩溃不影响内核和其他服务 |
| **可扩展性** | 需内核模块或重新编译 | 新增服务只需启动新进程，无需动内核 |
| **可调试性** | 内核 panic 会导致重启，调试困难 | 服务可独立崩溃和重启，调试体验接近用户态程序 |
| **典型代表** | Linux、FreeBSD、OpenBSD、NetBSD、Solaris | QNX、PikeOS、L4 家族、seL4、Zircon（Fuchsia）、Mach；XNU（macOS / iOS）是混合内核 |

> [!NOTE]
>
> **混合内核（Hybrid Kernel）**
>
> 很多现代内核自称"混合内核"——在微内核架构中把性能关键的组件（如文件系统、网络协议栈）搬回内核态。Windows NT 内核、macOS 的 XNU、iOS 的内核都属于这一类。这本质上是宏内核为主、微内核理念为辅的折中方案。

### Exokernels

**外核（Exokernel）** 是一种极端的"瘦身内核"思路：内核只做资源隔离和保护，把几乎所有传统上在内核里的管理逻辑（页表管理、磁盘块分配）都交给用户态的**库操作系统（Library OS）** 来完成。Exokernel 本身只管"这个资源分配给哪个进程"，不关心"这个资源怎么用"。

这种设计的动机是让应用绕开内核的通用抽象，自定义更高效的资源管理策略——比如一个数据库可以自己决定如何布局磁盘数据、如何组织内存页，不必被通用文件系统和虚拟内存系统的策略束缚。Exokernel 在学术界（MIT Exokernel 项目）影响很大，但至今没有成功的商业化通用操作系统产品。

它是"策略 vs. 机制"这条张力的极端答案：**只留机制，不设策略**。今天宏内核里的 `mmap`、`O_DIRECT`、`io_uring`、eBPF，本质上都是在同一条思路上做的局部让步——在不拆掉通用策略的前提下，给特定应用开一个绕过它的口子。

### Layered Systems

**分层系统（Layered System）** 将操作系统按功能划分成若干水平层，每层只依赖其下层提供的服务，不允许跨层直接调用。经典例子是 Dijkstra 的 THE 系统（1968），分为 6 层：处理器分配/多道程序 → 内存管理 → 控制台设备 → 虚拟设备（I/O 缓冲） → 用户程序 → 操作员进程。

分层设计的优点是**模块边界清晰**、**层内可独立替换**，缺点是跨层调用的开销累积起来很高，且某些功能天然难以严格分层（文件系统既要用内存管理又要用 I/O 驱动）。它与宏 / 微内核之争是**正交**的：分层回答"组件之间怎么依赖"，宏 / 微回答"组件之间隔不隔离"。

### Building It: Top-Down or Bottom-Up

从纯设计角度，**自顶向下（Top-Down）** 应该是更合理的方式：先定义系统接口和上层模块，再逐步向下填充实现细节。但这样做在实践中有一个致命的测试问题——只有顶层接口可用时，你无法验证下层是否正确。因此许多开发者发现**自底向上（Bottom-Up）** 更实用：先在硬件层实现可测试的组件（如内存管理、中断处理），再层层向上叠加。操作系统的实际开发通常两种方式混合：高层先定接口，底层先写能跑的最小实现。

> [!NOTE]
>
> **两条设计箴言**
>
> > *Adding more code adds more bugs.*
> >
> > *Don't hide power.*
>
> 第一条提醒我们——内核代码量越大，bug 和安全漏洞就越多。微内核把大部分功能移到用户态，正是这种哲学的极端体现。第二条说的是操作系统应该尽量暴露硬件能力，而不是用通用抽象把它们"藏起来"——exokernel 的设计正是为了对抗过度抽象。

---

## Core Subsystems

机制与结构都只是框架，操作系统真正的日常是**分派资源**。每类物理资源都要回答同一个问题：一份有限、且往往不能同时使用的资源，如何分给多个竞争者，既保证公平与安全，又不浪费？四类子系统给出四种不同形态的答案：

| 子系统 | 管的是什么资源 | 分派的办法（一句话） | 隔离靠什么 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| CPU —— 进程与调度 | 时间 | 切成毫秒级的时间片轮流用 | 每个进程一份上下文，切换时换寄存器 | [process](/docs/CS/OS/process.md)、[scheduling](/docs/CS/OS/scheduling.md) |
| 内存 —— 虚拟内存 | 空间 | 每个进程一本页表，按页映射、缺页再给 | 各自独立的地址空间，用户态碰不到别人的页 | [memory](/docs/CS/OS/memory.md)、[Linux/mm](/docs/CS/OS/Linux/mm/README.md) |
| 磁盘 —— 文件系统 | 持久化存储 | 把块拼成目录树，按名字读写，页缓存挡住慢盘 | 目录与文件权限；VFS 统一接口 | [file](/docs/CS/OS/file.md)、[Linux/fs](/docs/CS/OS/Linux/fs/README.md) |
| 设备 —— I/O 与中断 | 外设与服务 | 中断 + 驱动；多路复用或异步接口 | 设备节点权限；内核统一收发 | [IO](/docs/CS/OS/IO.md)、[Linux/IO](/docs/CS/OS/Linux/IO/README.md) |

下面把每种答案拆开说一句"它为什么长这样"。

### CPU: Processes and Scheduling

**进程**是程序的一次执行，加上它此刻持有的一切：地址空间、打开的文件、寄存器现场。内核为每个进程维护一份**进程控制块（PCB）**，Linux 里就是 `task_struct`；**线程**则是同一个地址空间里的多条执行流——它放弃了地址空间隔离，所以更轻，但一个线程踩坏内存，同进程的兄弟一起遭殃。

进程并不是一直占着 CPU，它在几个状态之间来回迁移——调度器、I/O 与中断每一次出手，推的都是这张图上的某一条箭头：

<div style="text-align: center;">

![进程的五种状态：谁在吃 CPU，谁在等](./img/os-process-states.svg)

</div>

<p style="text-align: center;">图 8. 进程的五种状态：谁在吃 CPU，谁在等：只有「运行」态占用 CPU；被唤醒的进程必须先回到就绪队列，等调度器点名才能上 CPU。</p>

读这张图只记三件事：**只有「运行」态在吃 CPU**；**阻塞态的进程不吃 CPU，但还占着内存、打开的文件和栈**（这正是它能被原样唤醒的原因）；**被唤醒 ≠ 立刻运行**——它只是回到就绪队列重新排队，下一个跑谁仍由调度器说了算。

**调度**要回答两件事：下一个跑谁、能跑多久。评价一把调度策略，看周转时间（从提交到完成）、响应时间（从到达到第一次被跑）、吞吐量与公平性；策略从 FCFS、最短作业优先、时间片轮转、多级反馈队列一路演化到 Linux 的公平调度。每一次换人，都要付一次[上下文切换](#context-switch)的账。

把几种经典调度策略摆在一起，会发现它们都在这三对张力里做取舍：

| 策略 | 一句话思想 | 好在哪里 | 代价 / 毛病 |
| :-- | :-- | :-- | :-- |
| FCFS 先来先服务 | 按到达顺序排队 | 实现最简单，也不会饿死 | 短任务被长任务堵在身后（护航效应） |
| SJF 最短作业优先 | 谁短谁先跑 | 平均等待时间最短 | 要预知运行时长；长任务可能饿死 |
| RR 时间片轮转 | 每人跑一片就回队尾 | 响应时间可预期，交互友好 | 片太短切换开销大，太长退化成 FCFS |
| MLFQ 多级反馈队列 | 新来的先给高优先级短时间片，跑久了就降级 | 不用预知时长也能照顾短任务 | 参数多，要防长任务被饿死（定时提权） |
| Linux 公平调度 | CFS 按「实际占用 vs 应得份额」挑最亏欠的，6.6 起换成 EEVDF | 公平与交互体验兼顾 | 概念多、实现复杂 |

去读：概念见 [process](/docs/CS/OS/process.md) 与 [scheduling](/docs/CS/OS/scheduling.md)；Linux 的 task 一生与调度器实现见 [Linux/proc 链路总图](/docs/CS/OS/Linux/proc/README.md)。

### Memory: Virtual Memory

每个进程都以为自己独占一整片连续的内存。真相是：MMU 拿着这本**页表**，把程序嘴里的虚拟地址翻译成物理页帧；TLB 是最近查过的一页速记条；访问到"簿上有号、家里没货"的页，就触发**缺页异常**，内核去调页或换出。所以那句顺口溜是：**地址空间是幻觉，页表是账本，缺页是补票，换页是腾地方**。

虚拟内存一口气换来四样好处：**隔离**（各用各的页表）、**共享**（同一物理页可以映射进多个进程，写时复制）、**超额分配**（地址空间可以比物理内存大）、**省心**（程序不用操心重定位）。代价也在同一处：页表遍历、TLB 失效、换页 I/O 与内存回收；最坏的情况是内存不够、不停换页，系统抖成一团（thrashing）。

缺页并不稀奇，它就是虚拟内存的日常工作方式。一次缺页，内核大致要走六步：

1. **触发**：访问的页不在（页表项无效），MMU 报缺页异常，CPU 陷入内核，同时记下出错的地址与原因；
2. **查证**：内核先看这个地址是否落在进程合法的映射范围内——不合法就是段错误（`SIGSEGV`），合法才往下走；
3. **找页**：看这份内容在换出区（swap）或磁盘文件里有没有现成副本；
4. **腾地方**：取一页空闲物理页帧；内存紧张就先回收（换出脏页、丢弃干净的页缓存），实在腾不出来才触发 OOM；
5. **填页**：把内容读进来，更新页表项并置为有效；写时复制（CoW）的页在这里顺便完成拷贝；
6. **重执指令**：返回用户态，重新执行刚才那条指令（不是重新发起系统调用），这一次地址翻译就成功了。

内存不够时，内核要挑一页淘汰出去，常见策略也就几张牌：

| 替换策略 | 怎么挑淘汰页 | 一句话评价 |
| :-- | :-- | :-- |
| OPT 最佳替换 | 淘汰「未来最久才会被用到」的页 | 理论天花板，无法预知未来，只能当标尺 |
| FIFO 先进先出 | 淘汰最早进来的页 | 最简单；有 Belady 异常（内存加多反而缺页更多） |
| LRU 最近最少使用 | 淘汰最久没被访问的页 | 效果贴近直觉；硬件难以精确记录，靠近似实现 |
| LFU 最不常用 | 淘汰访问次数最少的页 | 曾经的热点会霸着不走 |
| Clock / 二次机会 | 环形扫一圈，给最近访问过的页「再活一次」的机会 | 接近 LRU、开销小，是真实内核常用的折中 |

去读：通用概念见 [memory](/docs/CS/OS/memory.md)；Linux 实现以 [Linux/mm 链路总图](/docs/CS/OS/Linux/mm/README.md) 为主入口，从探测物理内存、buddy / slab 分配，到页缓存、回收、OOM、memcg 与 NUMA 都在那条链上，性能排查见 [Linux Performance](/docs/CS/OS/Linux/Performance/README.md)。

### Storage: File Systems

磁盘本身只是一堆按块号寻址的扇区，没有"名字"。**文件系统**干的事就是给它们起名、排成目录树，并且让读写接口（`open / read / write / close`）对普通文件、目录、设备节点一视同仁——这就是"一切皆文件"。

内核里还有一位中间人：**VFS（虚拟文件系统）**。它把 ext4、XFS、btrfs、NFS、FUSE 这些脾气各异的实现规范成同一套对象与操作，上层只跟 VFS 打交道。再往下，页缓存让读写先落在内存里、日志（如 jbd2）让崩溃后能恢复到一致状态——这两块在 [Linux/fs 链路总图](/docs/CS/OS/Linux/fs/README.md) 里按"注册与挂载 → 路径查找 → 打开 → 读写落盘"的顺序展开。

写盘还有一道「先后顺序」的取舍：`write()` 返回成功，通常只是数据进了内存里的**页缓存**（变成脏页），由内核线程稍后批量写回磁盘——这样吞吐高，但掉电会丢；要保证落盘，应用得显式 `fsync()`。文件系统为了在「快」和「掉电不坏」之间两全，主流有两种做法：**日志（journal）**先写一条「我打算怎么改」的记录再改数据，崩了可以重放恢复；**写时复制（CoW）**不动旧数据，新块写完再把指针换过去，天然支持快照与回滚。

常见文件系统各有所长，按「日志 / 写时复制」和场景记就够用：

| 文件系统 | 一句话特点 | 常见场景 |
| :-- | :-- | :-- |
| ext4 | 日志 + 久经考验，功能均衡 | Linux 通用默认 |
| XFS | 大文件、大容量与并行 I/O 表现好，支持 reflink | 服务器数据盘、大文件场景 |
| btrfs | 写时复制 + 快照 + 校验和 + 子卷 | 需要快照、回滚的单机 |
| ZFS | 写时复制 + 存储池 + 端到端校验 + RAID-Z | 重视数据完整性的存储服务器 |
| NTFS | Windows 默认，日志 + ACL + 权限体系 | Windows 系统盘与数据盘 |
| APFS | Apple 平台默认，写时复制 + 快照 + 加密 | macOS / iOS |
| F2FS | 面向闪存（NAND）访问模式设计 | 手机、嵌入式闪存设备 |

去读：通用概念见 [file](/docs/CS/OS/file.md)（薄入口，系统性内容在 Linux 侧），块设备与块层见 [Linux/dev](/docs/CS/OS/Linux/dev/README.md)，多盘拼性能与冗余见 [RAID](/docs/CS/OS/RAID.md)。

### Devices: Interrupts and I/O

外设比 CPU 慢好几个数量级，所以操作系统不傻等，而是让设备"事后来敲门"——这就是**中断（interrupt）**：设备准备好的时候发一个信号，CPU 放下手里的活去处理。**驱动**是内核里专门伺候一类设备的那段代码，它把五花八门的设备收成统一接口交还给上层（[interrupt](/docs/CS/OS/interrupt.md)、[Linux Interrupt](/docs/CS/OS/Linux/Interrupt.md)）。

中断处理也讲「急事快办、杂事缓办」，因此被拆成上下两截（Linux 里的术语是上半部 / 下半部）：

- **上半部（硬中断）**：关着中断只做最要紧的几件事——确认中断、清状态、把数据挪到安全的地方，然后立刻放行其他中断。它做得越久，机器就越「聋」；
- **下半部（软中断 / tasklet / workqueue）**：开中断后慢慢收尾——跑网络协议栈、唤醒等待数据的进程。把耗时逻辑挪出关中断窗口，是「隔离 ↔ 成本」在中断里的体现。

还有一位不吭声的帮手是 **DMA（直接内存访问）**：CPU 只负责给设备下命令，数据由控制器在设备和内存之间直接搬，搬完才发一次中断通知 CPU。没有 DMA，读一次磁盘 CPU 就得守在端口边一字节一字节地搬（图 9 的 ⑥ 就会变成大工程）。

理解 I/O 的钥匙是把一次读拆成两阶段：**数据准备好了没有**（阻塞 / 非阻塞）和**数据怎么搬**（同步 / 异步）。一台服务器要同时盯上万条连接，一连接一线程会被内存与调度压垮，于是有了 I/O 多路复用（select → poll → epoll）和内核侧的异步接口 io_uring，最极端的高性能场景干脆绕过内核（DPDK）。这条演进线的总图见 [Linux/IO 链路总图](/docs/CS/OS/Linux/IO/README.md)，通用概念见 [IO](/docs/CS/OS/IO.md)。

把这两阶段再展开，就是五种经典 I/O 模型——记它们只要问两个问题：**等数据时进程在不在等**？**数据拷贝谁来搬**？

| 模型 | 等数据时 | 数据拷贝 | 典型接口 |
| :-- | :-- | :-- | :-- |
| 阻塞 I/O | 进程睡眠，让出 CPU | 内核 → 用户缓冲 | 默认的 `read` / `write` |
| 非阻塞 I/O | 不等，轮询；没好返回 `EAGAIN` | 内核 → 用户缓冲 | `O_NONBLOCK` |
| I/O 多路复用 | 一次等一批连接，谁好处理谁 | 内核 → 用户缓冲 | `select` / `poll` / `epoll` |
| 信号驱动 I/O | 不等，数据好了发 `SIGIO` | 内核 → 用户缓冲 | `fcntl` + 信号 |
| 异步 I/O | 完全不等 | 内核搬完再通知应用 | POSIX AIO、`io_uring` |

前四种严格说都是「同步 I/O」——等待方式不同，但拷贝数据那一步进程仍得在场；只有异步 I/O 把等待和拷贝两件事全交给了内核。这条演进线的终点就在 [Linux/IO 链路总图](/docs/CS/OS/Linux/IO/README.md)。

### Cross-cutting Concerns

有两件事不属于任何单一资源，却贯穿每一层：

- **同步与死锁**：多个执行流要共享数据，就要有互斥、条件变量、信号量与原子操作；用错了会数据竞争，摆不平就会死锁。死锁的四个必要条件与应对办法（预防、避免、检测、解除）见 [Deadlocks](/docs/CS/OS/Deadlocks.md)，Linux 的各种锁原语见 [Linux/Lock](/docs/CS/OS/Linux/Lock/README.md)。
- **安全**：从用户与权限位、能力（capability），到强制访问控制（SELinux / AppArmor）与沙箱，都是同一个目标的分层防御——让不可信的主体彼此隔开、让越权付出代价。见 [Security](/docs/CS/OS/Security.md) 与 [SELinux](/docs/CS/OS/Linux/SELinux.md)。

死锁的四个必要条件缺一不可，对应地也就有四种破法：

| 必要条件 | 什么意思 | 怎么破坏它 |
| :-- | :-- | :-- |
| 互斥 | 一份资源同一时刻只能一人用 | 让资源可共享（如只读文件） |
| 持有并等待 | 攥着手里的，还惦记别人的 | 要么一次拿全，拿不到就全放回 |
| 不可剥夺 | 别人占着的不能抢 | 允许抢占，或超时强制释放 |
| 循环等待 | 存在 A→B→C→A 的等待环 | 给资源统一编号，只准按序申请 |

工程上还有第四条路：**假装看不见**（鸵鸟策略）——死锁不常发生，检测它的开销可能比死锁本身还贵，于是通用操作系统多半交给应用自己小心（见 [Deadlocks](/docs/CS/OS/Deadlocks.md)）。

---

## Life of a Request

前面按资源把四类子系统拆开讲；可真实系统里，一次普通操作往往同时穿过好几块。把一次文件读取摊成一条时间线，就能看清它们是怎么咬合的：

<div style="text-align: center;">

![一次 read() 的完整旅程：从应用要数据到数据到手](./img/os-read-journey.svg)

</div>

<p style="text-align: center;">图 9. 一次 read() 的完整旅程：从应用要数据到数据到手：编号 ①→⑧ 是执行顺序；右上的短箭头是「页缓存命中」的快路径，其余是未命中的慢路径——每经过一次「等」，进程就从运行掉到阻塞。</p>

1. **应用调 `read(fd, buf, n)`**：用户态没有特权，递进去的只是一个文件描述符和一个缓冲区地址；
2. **陷入内核**：CPU 切到内核态，按系统调用号查表进入 `sys_read`——这就是图 4 的「门 ①」；
3. **VFS 定位文件**：从 `fd` 找到打开的文件对象，检查权限，算出要读的偏移落在文件的哪一页；
4. **先查页缓存**：命中就直接进第 8 步（热数据都走这条快路径）；未命中才走慢路径；
5. **缺页、发起块 I/O**：分配物理页，向块层提交读请求（合并、排序后交给驱动）；当前进程置为**阻塞**，调度器换别人上 CPU——此刻 CPU 并没有闲着；
6. **DMA 搬运**：磁盘控制器把数据直接写进物理页，搬完才发一次中断；
7. **中断唤醒**：上半部清中断、记状态，下半部把等待的进程从等待队列放回**就绪队列**；它还不会立刻跑，要等调度器点名；
8. **数据到手**：调度器选中它后，它从上次睡下的地方继续跑——把数据从页缓存拷进 `buf`，`read()` 返回字节数，再经 return-from-trap 回到用户态。

把这张图和前面的图对着看：①→② 与 ⑧ 对应[图 4 的两扇门](#user-mode-and-kernel-mode)；⑦ 的中断进入与返回和图 5 一样要经过硬件保存现场/恢复现场，但触发源是设备完成中断而不是时钟抢占，它只负责把进程放回就绪队列，是否换人仍由调度器决定；⑤ 与 ⑦ 的状态迁移对应[图 8 的五态图](#cpu-processes-and-scheduling)。

链条上任何一段慢了，症状都不一样：

| 症状 | 先看哪一段 | 常见原因 |
| :-- | :-- | :-- |
| 读小文件也慢，CPU 却不高 | ④⑤ 存储 | 页缓存命中率低、磁盘 IOPS 打满、`fsync` 太频繁 |
| 读文件时整机发卡 | ⑤ 调度 / 回收 | 内存不足触发换页，页缓存回收与回写互相争抢 |
| 延迟毛刺大、曲线有尖峰 | ⑦ 中断 / 调度 | 中断风暴、软中断吃满 CPU、等待队列排得太久 |
| 吞吐上不去、延迟也不高 | ③ VFS / 锁 | 共享锁竞争、日志提交（如 jbd2）串行化 |

想沿着这条链往源码里追：[Linux/Architecture](/docs/CS/OS/Linux/Architecture.md) 用「一次 Nginx 请求」横穿进程、内存、网络三条链，是最好的横向地图；[Linux/Calls](/docs/CS/OS/Linux/Calls.md)、[Linux/fs](/docs/CS/OS/Linux/fs/README.md)、[Linux/mm](/docs/CS/OS/Linux/mm/README.md) 分别把 ②、③④⑤、④⑤ 这几段展开到函数级。

---

## Concurrency and Communication

进程之间不是孤立的，它们要协作。同机协作的常见原语有：**管道**（有血缘关系的进程之间传字节流）、**消息队列**、**共享内存**（最快，但要自己配锁）、**信号**（异步通知）、**socket**（本机与网络统一）。载体之上，通信风格分同步与异步；执行模型分线程与事件循环——它们分别是"策略 vs. 机制"在编程模型上的投影。

常见原语的取舍一眼可见：

| 原语 | 传的是什么 | 速度 | 适合场景 | 要注意 |
| :-- | :-- | :-- | :-- | :-- |
| 管道 / FIFO | 字节流 | 中（内核缓冲，拷贝两次） | 有血缘的进程、shell 管道 | 管道单向；FIFO 有名字，可跨无血缘进程 |
| 消息队列 | 带类型的消息 | 中 | 结构化的小消息 | 单条有大小上限，队列有容量上限 |
| 共享内存 | 任意字节 | 最快（不走内核拷贝） | 大数据、高频交换 | 必须自己配信号量 / 锁，生命周期要有人管 |
| 信号 | 只是一个编号 | 快但几乎不带信息 | 异步通知（如 `SIGTERM`） | 会丢失、会合并，不能当消息队列用 |
| socket | 字节流或数据报 | Unix 域较快；TCP 走完整协议栈 | 统一本机与跨机通信 | 跨机有网络代价；Unix 域还能传文件描述符 |

### Synchronous vs. Asynchronous Communication

- **同步通信**：发送方提交请求后阻塞，直到接收方处理并返回结果。阻塞 RPC、请求-应答、会合式（rendezvous）IPC 都属于这类。调用语义清晰，但一个慢服务会拖慢整条调用链。
- **异步通信**：发送方把消息放入通道或队列后即可继续执行，通信双方的生命周期解耦，结果通过回调、事件或轮询处理；管道、消息队列就是这种带缓冲的异步通道（缓冲区满时写入仍可能阻塞，但不是在等对方回复）。单个线程就能驱动大量请求，不会因为某个慢调用而空等。Web 服务器（如 nginx）、消息中间件、现代微服务框架普遍采用事件驱动的异步模型。

注意：同步/异步描述的是“调用是否等待结果”，阻塞/非阻塞描述的是“调用期间线程是否让出”，两者不是同一维度。

### Threads vs. Events

**线程（Thread）与事件驱动（Event-driven）** 是操作系统设计中最持久的争论之一。John Ousterhout 在 1996 年的经典论文《Why threads are a bad idea (for most purposes)》中论证：线程模型容易让共享状态复杂化——锁、竞态、调试与上下文切换开销会把服务器代码拖成一团；他并不否认事件模型有回调复杂度，但认为多数场景下事件更直接。几年后 Von Behren 等人在 Capriccio 工作中反驳：事件驱动在高并发服务器上同样会遇到编程复杂、难以利用多核等问题，而轻量线程可以做到可扩展。双方至今没有压倒性的结论。

工程实践中，两种模型常按团队与负载取舍；多核 CPU 普及后更常见的是中间路线：**用户态协程/任务 + 少量 OS 线程 + 事件循环**（如 Go 的 goroutine、Rust 的 async/await）——用少量线程吃满多核，用协程/await 避免“每连接阻塞一个线程”的成本。

再往下一层，锁、信号量、管程这些同步原语同样体现了"策略 vs. 机制"：内核只提供原语（futex、mutex、RCU），用不用、怎么用交给运行时和应用；用错了就是死锁或数据竞争。见 [Deadlocks](/docs/CS/OS/Deadlocks.md) 与 [Linux/Lock](/docs/CS/OS/Linux/Lock/README.md)，并行模型与工作窃取见 [Parallel](/docs/CS/OS/Parallel.md)。

---

## Isolation at Application Scale

前面所有的隔离都是**进程级**的：进程之间互不可见，但它们共享同一份系统配置、同一个文件系统视图、同一台机器的主机名与网络栈。当我们想交付的不是一个进程，而是一整个**应用**（代码 + 依赖 + 配置）时，进程级隔离就不够用了。于是隔离的**单位**从单个进程扩大到整个应用；隔离**机制**仍由宿主内核提供（容器）或由 Hypervisor 虚拟化硬件兜底（虚拟机），落成两种形态。

### Containerization

容器化是操作系统级的轻量虚拟化：把应用和它运行所需的依赖（库、配置、运行时）打包成标准化的**镜像**，运行时与其他容器共享宿主机的内核和硬件。与虚拟机不同——虚拟机要背一整套 Guest OS，容器只需在进程外加几道边界。

容器的巧妙之处在于它**没有发明新机制**，而是把前文已有的能力按新粒度重新组合：**namespace** 负责"看得见什么"（PID、mount、network、UTS 等各自一套视图），**cgroup** 负责"能用多少"（CPU、内存、I/O 的配额与记账），**overlayfs** 提供分层文件系统，**capabilities / seccomp / LSM** 收紧特权面。Docker、Kubernetes 的底层技术全部来自 Linux 内核；Windows 和 macOS 上的容器运行时，本质上是借助 Linux 虚拟机或 Hyper-V 来模拟这些能力。详见 [Container 枢纽](/docs/CS/Container/Container.md)。

### Containers vs. Virtual Machines

容器与虚拟机的差别，本质是隔离边界划在哪一层：

<div style="text-align: center;">

![虚拟机 vs 容器：隔离边界划在哪一层](./img/os-vm-vs-container.svg)

</div>

<p style="text-align: center;">图 10. 虚拟机 vs 容器：隔离边界划在哪一层：两条泳道各是一条从应用到硬件的完整栈，两段虚线的高度差就是隔离成本差——VM 由 Hypervisor/硬件兜底，容器由宿主内核提供隔离。</p>

放到"隔离 vs. 成本"的张力上看：容器把隔离**单位**从单个进程扩大到整个应用（隔离机制仍由宿主内核提供），换来的是部署单元的一致性和高密度，付出的是**所有容器共享同一个内核**——内核的漏洞对所有容器一视同仁。虚拟机（[VM](/docs/CS/OS/Virtualization/VM.md)）把隔离**边界**下沉到 Hypervisor/硬件层（各自独立内核），代价是更高的启动与内存开销；按 Hypervisor 的位置还能再分两类：裸机型（Type 1，如 KVM、Xen、Hyper-V）直接跑在硬件上，宿主型（Type 2，如 VirtualBox）跑在宿主操作系统之上。选容器还是选虚拟机，就是在为这条边界定价。

| 维度 | 虚拟机 | 容器 |
| :-- | :-- | :-- |
| 隔离边界 | 虚拟化硬件，各自背一个 Guest 内核 | 共享宿主内核，靠 namespace + cgroup 划界 |
| 启动 | 秒级（要引导一整个内核） | 毫秒到秒级（本质是起一个进程） |
| 密度 | 较低：每个都要一整套 OS 开销 | 较高：只多花进程与镜像层的开销 |
| 隔离强度 | 强：内核有洞也翻不出这台虚拟机 | 中：内核一旦被穿透，所有容器一起失守 |
| 擅长 | 强隔离多租户、异构 OS、内核开发 | 微服务、快速扩缩容、持续交付 |

虚拟机的两种形态，则取决于 Hypervisor 站在哪一层：

| Hypervisor | 跑在哪 | 例子 |
| :-- | :-- | :-- |
| 裸机型 Type 1 | 直接跑在硬件上，是机器上的第一层系统 | Xen、Hyper-V、VMware ESXi（Linux 上的 KVM 以内核模块形式充当这一层） |
| 宿主型 Type 2 | 作为普通程序跑在宿主操作系统之上 | VirtualBox、VMware Workstation |

---

## Measuring the Cost

"隔离不能太贵、抽象不能太慢"是一句无法验证的话，除非能度量。操作系统的每一层抽象都有一张账单，账单的形式就是性能指标。

性能指标是系统、应用或监控工具生成的统计量，用于衡量和分析系统的运行状态。常见的有：

- **吞吐量（Throughput）**：单位时间内完成的操作量或数据量。数据库吞吐量通常指每秒查询数（QPS），网络吞吐量指每秒传输的数据量（bit/s 或 B/s）；
- **IOPS**：每秒 I/O 操作数，专用于磁盘和存储设备的吞吐度量；
- **利用率（Utilization）**：资源繁忙程度的百分比。CPU 100% 说明满负载，磁盘 0% 说明基本空闲；
- **延迟（Latency）**：单次操作耗时。通常用平均值或百分位数（如 P99）表示。

手边可以留一张"量级感"的小表——不是让背数字，而是别把不同层级的开销当成一个数量级：

| 动作 | 大致量级 | 记什么 |
| :-- | :-- | :-- |
| CPU 执行一条普通指令 | 亚纳秒 | 寄存器运算 |
| 一次内存访问 | 约 100 ns | 比 L1 缓存慢几十倍 |
| 一次系统调用 | 几百 ns 到 1 µs | 主要是模式切换与参数拷贝，见 [Linux/Calls](/docs/CS/OS/Linux/Calls.md) |
| 一次上下文切换 | 1–3 µs 起 | 寄存器之外还要算 TLB / 缓存污染 |
| 一次 SSD 随机读 | 约 100 µs | 比内存慢约三个数量级 |
| 一次机械盘寻道 | 数 ms | 比 SSD 再慢一个数量级 |
| 同机房一次网络往返 | 0.1–1 ms | 跨地域再加几十 ms，见 [CN](/docs/CS/CN/CN.md) |

（同一行里的数字随硬件代际差一个数量级以上，重要的是层级之间的倍数关系。）

再记住一条排队规律：**利用率不是越高越好**。服务台排队就是例子——利用率从 50% 涨到 80%，等待时间只多一点点；再逼近 90% 往上，队伍会开始不成比例地拉长。所以看指标要成对地看：既看「忙不忙」（利用率），也看「排不排队」（饱和与延迟）。排查时常用的 USE 法，就是把每个资源依次过一遍：**U**tilization（利用率）、**S**aturation（饱和：排队长度、等待时间）、**E**rrors（错误计数），哪一项异常就往哪一层追。

采集指标本身也要花钱：收集和存储数据会消耗 CPU 周期，反过来影响被测目标，这就是**观测者效应（Observer Effect）**。Linux 上由浅入深的观测工具链见 [Linux/Tools 导航](/docs/CS/OS/Linux/Tools/README.md)——计数器（`/proc`、`vmstat`）→ `perf` / `strace` → `ftrace` → [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)；另一路动态追踪的代表是 [DTrace](/docs/CS/OS/Tools/DTrace.md)。性能排查的方法论见 [Linux Performance](/docs/CS/OS/Linux/Performance/README.md)。

> [!WARNING]
>
> 不要盲目相信指标。指标可能因为软件版本迭代未同步更新、采集逻辑有 bug、或统计定义发生变化而给出误导性数据。解读性能指标时，始终要确认**这个指标是怎么采集的、在哪个版本上验证的、统计窗口是多大**。

---

## OS History

回看历史会发现，前面那三条张力几乎就是所有分岔的原因：UNIX 选了薄抽象 + 可组合（"一切皆文件"），Windows NT 选了统一对象模型 + 内核态子系统，微内核家族把隔离边界推到极致，Linux 用宏内核 + 模块 + 开源协作换来了生态速度，容器则把隔离单位从单个进程扩大到整个应用。没有哪一个选择是"正确"的，只有在不同硬件约束与不同使用场景下的不同取舍。

<div style="text-align: center;">

![操作系统谱系](./img/os-family-tree.svg)

</div>

<p style="text-align: center;">图 11. 操作系统谱系：几条支线，回答同一组问题：实线是源码血统，虚线表示没有直接源码血统；同一行里位置越靠右、年代越晚。</p>

各家在三条张力上的选择，其实可以一一对号入座：

| 分支 / 系统 | 关键选择 | 换来的结果 |
| :-- | :-- | :-- |
| UNIX | 薄抽象 + 可组合（一切皆文件） | 小、可移植、成为后代共同的语法 |
| Linux | 宏内核 + 可加载模块 + 开源协作 | 驱动生态与迭代速度 |
| Windows NT | 混合内核 + 统一对象模型 | 一个内核覆盖桌面、服务器与图形 |
| 微内核家族（QNX、seL4、Zircon） | 隔离边界推到极致，代价是 IPC | 安全、实时、可形式化验证 |
| 容器 | 不造新机制，重组内核已有原语 | 秒级交付与高密度 |

### UNIX

UNIX 1969 年起源于贝尔实验室那台"角落里没人用的 PDP-7"，1971 年第一版手册对应 PDP-11/20 上的汇编器版本。真正的转折点是 **1973 年的第四版用 C 重写了内核**——但"可移植"要到 1977–78 年移植到 Interdata 8/32、1979 年 32V 移植到 VAX 才算被证明，不是重写当年就成立的。

- **BSD 分支**：1977 年底伯克利的第一盘磁带，只是叠加在授权 V6 之上的自研软件层，不是可独立分发的系统；BSD 真正自成一支，要等到 32V（V7 的 VAX 移植）之后的 3BSD；
- **FreeBSD**：4.4BSD-Lite 的直系后代（2.0 于 1994-11-23 发布，此前的 1.x 还建在 Net/2 上），当前发布线是 15.1（2026-06-16）与 14.5（2026-09-08）。它与 Linux 最根本的差别不在内核写法，而在**发布单位**——base system 是一个整体发布物，用 `make buildworld` 从源码构建、用 `freebsd-update` 或 pkgbase 升级，而不是发行版拼装。[FreeBSD](/docs/CS/OS/unix/FreeBSD.md) 展开它的发布节奏、平台分层、内核机制、pkgbase 与安全流水线；
- **System V 分支**：AT&T 的商业产品线，1989 年的 SVR4 把 System V、BSD 与 Xenix 三方合流，成为 Solaris、IRIX、UnixWare 等系统的底子；AIX、HP-UX 也属 System V 家族，但并非 SVR4 血统；
- **Linux**：1991 年 Linus Torvalds 在 Minix 的启发下公开了内核 0.02 版。Linux 遵循 GPL，彻底开放源码，成为当今服务器、嵌入式、云基础设施的事实标准。[Linux 内核子树](/docs/CS/OS/Linux/Linux.md) 是本库最活跃的主题之一；
- **macOS / iOS**：Apple 的两大平台共享 XNU 内核，而 XNU 是 **Mach + 源自 FreeBSD 一支的 BSD 层 + I/O Kit**，见 [mac](/docs/CS/OS/mac/mac.md) 与 [Darwin](/docs/CS/OS/mac/Darwin.md)。macOS 源自 NeXTSTEP（1988）— OPENSTEP — Mac OS X（2001），2016 年起改称 macOS；iOS 自 2007 年发布起即基于同一内核。

血统、POSIX 符合性与 UNIX 商标是三件互不等价的事（Linux 无 Unix 血统却接口兼容，macOS 有血统且注册了商标，FreeBSD 有血统却从未认证），家谱、现代分支对照与 Unix API 契约的展开都在 [UNIX 家族](/docs/CS/OS/unix/Unix.md)。UNIX 的"一切皆文件"哲学在后续所有现代操作系统中都能找到影子，Linux 侧的具体实现见 [文件系统机制](/docs/CS/OS/Linux/fs/README.md)。

### Windows

- **DOS**：1981 年随 IBM PC 推出的 MS-DOS（微软 1980 年从 SCP 购得 86-DOS 后改编），单用户单任务，内核极小；
- **Windows**：1985 年 11 月 20 日发布 1.0，最初是套在 DOS 外面的图形界面壳（"Interface Manager"）。1993 年 Windows NT 带来了真正的 32 位内核架构（NT 内核），脱离了 DOS 基础。后续 Windows 2000、XP、Vista、7、10、11 都基于同一 NT 内核演化，详见 [Windows](/docs/CS/OS/Windows/Windows.md)。NT 那一套是**混合内核**：借鉴了 Mach 式微内核的分层，实则把文件系统、网络栈、图形与驱动全部放进 Ring 0；它的子系统构造（[架构](/docs/CS/OS/Windows/Architecture.md)、[I/O 与 IOCP](/docs/CS/OS/Windows/IO.md)、[安全模型](/docs/CS/OS/Windows/Security.md)）都与 Unix 那一支差别极大，是理解"同样一件事为什么 Windows 上不是那个做法"的主要来源。

### Mobile OS

- **Android**：Google 2008 年发布。基于 Linux 内核，上半部分是应用运行时（早期 Dalvik，后 ART）和 Android 框架层，是当今智能手机和平板的主流系统之一。详见 [Android](/docs/CS/OS/Android/Android.md)；
- **iOS**：Apple 2007 年发布。基于与 macOS 同源的 XNU 内核，以 Objective-C / Swift 为主要开发语言。

### Teaching Kernels

- **xv6**：MIT 为 6.828 课程设计的精简版类 Unix 内核，实现了进程、虚拟内存、文件系统等核心功能，代码量小、结构清晰，是学习操作系统实现的绝佳起点。详见 [xv6](/docs/CS/OS/xv6/xv6.md)；
- **rCore**：清华大学 [rCore-Tutorial](/docs/CS/OS/Teaching/rCore.md) 项目，用 Rust 在 RISC-V SBI 上从零实现 OS 实验的教学内核；
- **osask**：川合秀实《[30 天自制操作系统](/docs/CS/OS/Teaching/osask.md)》的配套内核，从 16 位实模式一路写到 GUI 系统；
- **BookOS**（xbook2）：混合内核教学项目，覆盖 x86 和 ARM 平台，详见 [BookOS](/docs/CS/OS/Teaching/BookOS.md)。

这些内核通常运行在 [QEMU](/docs/CS/OS/Virtualization/qemu.md) 或 [Bochs](/docs/CS/OS/Virtualization/Bochs.md) 模拟器上，由 [GRUB](/docs/CS/OS/Boot/Grub.md) 或 U-Boot 加载。

### Others

- **Fuchsia / Zircon**：Google 开发的微内核系统，受 Little Kernel 启发，面向嵌入式和物联网场景。Zircon 是微内核本身，上层运行基于 Flutter 的图形栈。详见 [Fuchsia](/docs/CS/OS/Fuchsia/Fuchsia.md)。

---

## How to Read This Subtree

本页是 OS 子树的**概念枢纽**，只回答"操作系统是什么、由哪几层构成、各机制怎么咬合"，不承担命令速查与源码讲解。全树按"通用理论（根目录）→ 各家族与实现（子目录）"组织：

- **根目录的通用理论**：[process](/docs/CS/OS/process.md)、[memory](/docs/CS/OS/memory.md)、[scheduling](/docs/CS/OS/scheduling.md)、[IO](/docs/CS/OS/IO.md)、[Deadlocks](/docs/CS/OS/Deadlocks.md)、[Security](/docs/CS/OS/Security.md)、[Parallel](/docs/CS/OS/Parallel.md)、[RAID](/docs/CS/OS/RAID.md)、[interrupt](/docs/CS/OS/interrupt.md)、[file](/docs/CS/OS/file.md)。其中 file 与 interrupt 只是薄入口，系统性内容在 Linux 子树里；
- **各家族与专题的子枢纽**：[Linux](/docs/CS/OS/Linux/Linux.md)（源码级笔记最厚的一棵，组织规则与目录说明在它的 Subtree Organization 一节）、[Windows](/docs/CS/OS/Windows/Windows.md)、[mac](/docs/CS/OS/mac/mac.md)、[UNIX 家族](/docs/CS/OS/unix/Unix.md)、[Android](/docs/CS/OS/Android/Android.md)、[xv6](/docs/CS/OS/xv6/xv6.md)、[Fuchsia](/docs/CS/OS/Fuchsia/Fuchsia.md)、Boot（[BootLoader](/docs/CS/OS/Boot/BootLoader.md)）、Teaching（[CSAPP](/docs/CS/OS/Teaching/CSAPP.md)）、Tools、[Virtualization](/docs/CS/OS/Virtualization/VM.md)。

想知道什么，就往哪里翻：

| 想知道什么 | 去哪读 |
| :-- | :-- |
| 一次系统调用从用户态到内核再回来，到底走了哪几步 | [Linux/Calls](/docs/CS/OS/Linux/Calls.md) |
| 一次 `read()` 从应用到磁盘再回来，经过了哪些子系统 | [Life of a Request](#life-of-a-request) |
| 内核里进程、内存、网络三条链怎么在同一次请求里咬合 | [Linux/Architecture](/docs/CS/OS/Linux/Architecture.md) |
| 从加电到 `init` 、再到登录 shell 的完整启动链 | [Linux/boot/Start](/docs/CS/OS/Linux/boot/Start.md)、[init](/docs/CS/OS/Linux/boot/init.md)、[crash](/docs/CS/OS/Linux/boot/crash.md) |
| 各类锁的取舍：spinlock、mutex、rwsem、RCU | [Linux/Lock](/docs/CS/OS/Linux/Lock/README.md) |
| 内存回收、OOM、memcg、NUMA、THP、MGLRU | [Linux/mm](/docs/CS/OS/Linux/mm/README.md) |
| 性能排查的四个资源维度与工具链 | [Linux/Performance](/docs/CS/OS/Linux/Performance/README.md) |
| Linux 发行版之间的差异、包管理与升级 | [Linux/Distribution](/docs/CS/OS/Linux/Distribution/README.md) |
| 内核模块与设备模型 | [Linux/module](/docs/CS/OS/Linux/module/README.md)、[Linux/dev](/docs/CS/OS/Linux/dev/README.md) |
| 电源管理与调频调压 | [Linux/PM](/docs/CS/OS/Linux/PM/README.md) |
| 同一个概念在 Unix、Windows、macOS 里各长什么样 | [Windows 枢纽](/docs/CS/OS/Windows/Windows.md)、[mac 枢纽](/docs/CS/OS/mac/mac.md)、[UNIX 家族](/docs/CS/OS/unix/Unix.md) |

> [!NOTE]
>
> 本页是概念枢纽，不锚定某一个内核版本；各子册的版本与源码基线以它们自己在页首的声明为准。想确认某条结论的出处，先回对应子册的基线声明，再查该版本源码或官方文档。

---

## Links

- [command](/docs/CS/OS/Tools/command.md)
- [ssh](/docs/CS/OS/Tools/ssh.md)
- [Android 调度](/docs/CS/OS/Android/schedule.md)
- [Computer Organization](/docs/CS/CO/CO.md)
- [Distributed System](/docs/CS/Distributed/Distributed.md)

---

## References

1. [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
2. [Operating Systems Concepts, 10th Edition](https://www.wiley.com/en-us/Operating+System+Concepts%2C+10th+Edition-p-9781119800363)
3. [Modern Operating Systems](https://media.pearsoncmg.com/bc/abp/cs-resources/products/product.html#product,isbn=013359162X)
4. [xv6: a simple, Unix-like teaching operating system](https://pdos.csail.mit.edu/6.S081/2024/xv6/book-riscv-rev4.pdf)
5. [The Linux Kernel documentation](https://www.kernel.org/doc/html/latest/)
6. [seL4 microkernel](https://sel4.systems/)
7. [MIT PDOS: The Exokernel Operating System Architecture](https://pdos.csail.mit.edu/archive/exo/)