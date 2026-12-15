## Introduction

容器化（Containerization）是把软件代码连同运行它所需的操作系统库和依赖一起打包，得到一个轻量、单一的可执行单元——容器。相比虚拟机（VM），容器更便携、更省资源，已经成为现代云原生应用事实上的计算单元。

容器解决的核心问题是**环境一致性**：传统方式下，代码在某一特定计算环境开发，迁移到新环境时常冒出 bug（如桌面机 → 虚拟机、Linux → Windows）。容器化的办法是把应用代码与配置文件、库、依赖捆成一个自包含、可移植的单元，从宿主机 OS 抽象出来，于是"在我的机器上能跑"不再依赖目标主机的预装环境。

容器与虚拟机的本质区别在于抽象的层次：

- **容器** 是应用层的抽象，把代码和依赖打包在一起。多个容器共享同一个 OS 内核，各自以用户态隔离进程的形式运行，镜像通常只有几十 MB。
- **虚拟机** 是对物理硬件的抽象，由 Hypervisor 让多个 VM 共享一台物理机。每个 VM 都包含一份完整 OS、应用及必要的二进制和库，占用几十 GB，启动慢。

容器相比虚拟化的优势：进一步提高服务器资源利用率，重量轻、体积小，契合微服务粒度，多环境一致，部署迁移快，容错率高。其代价是：共享内核带来更大的安全攻击面，多容器管理、稳定性与排错难度更高。

本页是这片子树的**概念枢纽**：只回答"容器是什么、边界画在哪里、各个机制怎么咬合成一条链"，不承担命令速查与源码讲解。具体内容分布在 [Docker 子树](/docs/CS/Container/Docker/Docker.md) 与 [Kubernetes 子树](/docs/CS/Container/k8s/K8s.md)，逐篇目录（含每篇一句话）见 [容器知识地图](/docs/CS/Container/README.md)。

> [!NOTE]
> 版本基线：K8s 侧结论锚定 **v1.37.2**（commit `91c32c2b`），编排之下的运行时锚定 **containerd v2.4.2**，Docker 侧锚定 **Engine 29**（新建安装默认启用 containerd image store）。资源限额一律以 **cgroup v2** 语义为准，v1 与 v2 的差异在各分册单独标注。

## Reading Path

同一片内容有三种读法，取决于你带着什么问题进来：

- **想弄清"容器凭什么能隔离"**：从 Taxonomy 与 Namespace/Cgroup 两节建立边界模型，再看 Filesystem 与 Runtime Landscape 理解"隔离强度 ↔ 开销"这条光谱，最后用 Limitations 一节知道边界在哪里破。这条线落在内核，[namespace](/docs/CS/OS/Linux/namespace.md) 与 [cgroup](/docs/CS/OS/Linux/cgroup.md) 是必读邻页。
- **要在生产环境跑好单机容器**：Image, Distribution, and Build → Container Networking → Container Storage → Container Lifecycle and Signals → Resource Model 是一条完整的使用链路，落到命令层看 [Docker 枢纽](/docs/CS/Container/Docker/Docker.md)，出故障直接跳 [容器定位](/docs/CS/Container/locate.md)。
- **接手一个已经在跑的 K8s 集群**：Container Orchestration → Inside the Control Plane → Workloads/Scheduling/Elasticity → Extensibility and Delivery → Observability and Troubleshooting，最后按 [K8s 排障](/docs/CS/Container/k8s/Issues.md) 的症状表反向定位。读源码则从 [四条主链路](/docs/CS/Container/k8s/Architecture.md) 进入。

## Container Taxonomy

根据运行时对资源隔离与虚拟化的实现方式，主流"虚拟化 + 容器"技术可以分成四类。它们不是互相替代，而是同一张"隔离强度 ↔ 性能开销"光谱上的不同落点——越往右隔离越强、越接近 VM，但启动与 syscall 开销越大：

- **标准容器**：符合 OCI 规范，运行时为 runc（如 Docker/containerd），是当今 K8s workload 的主要形态，共享宿主内核，开销最低。
- **用户态内核容器**：仍符合 OCI 规范，运行时为 runsc（如 gVisor）。在用户态实现一套"沙箱内核"拦截 syscall，隔离性与安全性更好，但 syscall 需经过模拟，性能较差，适合轻量 workload。
- **微内核 / 微虚拟机容器**：借助轻量 hypervisor（如 Firecracker、Kata Containers），运行时为 runc 或 runv。每个容器跑在独立 microVM 里，拥有自己的来宾内核，安全性与隔离性介于标准容器和纯 VM 之间，性能损耗居中。
- **纯虚拟机**：如 [KVM](/docs/CS/OS/Linux/KVM.md)、Xen、VMWare，是云厂商服务器的底层虚拟化，通常作为 K8s 的 Node 存在，比容器低一个层次。

这张光谱解释了为什么"容器"从来不是一个精确的技术名词：它描述的是一组**边界约定**，边界可以画在 namespace（runc）、可以画在用户态 syscall 拦截器（gVisor）、也可以画在 hypervisor（Kata/Firecracker）。选择哪一种，本质是在"多信任一个 tenant 省下的钱"和"多一层隔离付出的性能"之间做权衡。

## OCI and the Container Ecosystem

容器化与进程隔离的概念其实已有几十年历史，但真正让它普及的是 2013 年开源的 [Docker Engine](/docs/CS/Container/Docker/Docker.md)：它用简洁的开发者工具和通用打包格式，把容器变成了工业标准。

容器关注度的快速增长催生了标准化的需求。2015 年 6 月，Docker 联合其他行业领导者发起开放容器倡议（OCI, Open Container Initiative），推动容器镜像格式与运行时接口的通用、最小化开放标准。它最终沉淀为三份互补的规范，分别锁定生态里三个不同的接缝：

- **image-spec**：镜像长什么样——manifest、config、layer 三者按内容寻址组织，当前 v1.1.1（[详解](/docs/CS/Container/Docker/image.md)）。
- **runtime-spec**：怎么把一个 rootfs 起成一个进程——`config.json` 的字段语义、生命周期钩子、隔离边界（[详解](/docs/CS/Container/Docker/runtime.md)）。
- **distribution-spec**：镜像怎么被推上去、拉下来——即原 Docker Registry HTTP API V2 的标准化版本（[详解](/docs/CS/Container/Docker/registry.md)）。

今天，Docker 仍是最知名的容器引擎，但整个生态正在向 [containerd](/docs/CS/Container/k8s/containerd.md) 收敛；此外还有 CoreOS rkt、Mesos Containerizer、[LXC Linux Containers](/docs/CS/OS/Linux/LXC.md)、OpenVZ 等替代实现。只要跟进 OCI 规范演进，就能保证方案厂商中立、跨 OS 可运行。

需要区分的是**两个不同层次的接口标准**：OCI 管的是"运行时怎么起一个容器进程"，而 K8s 侧的 CRI（Container Runtime Interface）管的是"kubelet 怎么请求运行时起一个 Pod"。前者是业界规范，后者是 K8s 的内部契约——这就是为什么 K8s 1.24 移除 dockershim 之后，集群能直接接 [containerd](/docs/CS/Container/k8s/containerd.md) 与 [CRI-O](/docs/CS/Container/k8s/CRI-O.md) 而不影响任何镜像格式。

## The Core Mechanism: Namespace and Cgroup

容器技术的核心，是通过**约束和修改进程的动态表现**，给进程创造出一个"边界"。内核里并没有"容器"这个对象——只有"进程 + namespace 成员身份 + cgroup 归属"。这条边界由两样 Linux 原语共同构成（详见 OS 层笔记）：

- [Namespace](/docs/CS/OS/Linux/namespace.md) 负责"看得见什么"：隔离 PID、网络、挂载点、IPC 等视图，让容器以为自己独占了这些资源。
- [Cgroup](/docs/CS/OS/Linux/cgroup.md) 负责"能用多少"：限制容器内进程可消耗的 CPU、内存、I/O 等资源。

正是 Namespace+Cgroup 的组合，使得容器内应用能在相对独立的环境里运行，又几乎不引入内核态开销——隔离开销仅限于命名空间映射、限制检查和记账逻辑，对 CPU/内存/I/O 性能影响很小。完整的运行时调用链路（kubelet → CRI → containerd → containerd-shim → runc）见 [containerd 运行时](/docs/CS/Container/k8s/containerd.md)。

把这两条原语串起来，一个"容器"在宿主机上的建立过程其实只有四步：`clone(CLONE_NEW*)` 造出新的视图 → `pivot_root` 切到镜像的 rootfs → 把 PID 写进 `cgroup.procs` 纳入限额 → `exec` 入口程序。这也解释了排障时为什么"进容器"和"进宿主机"是同一件事的两种视角：容器进程在宿主机上就是一个普通进程，只是它属于若干 namespace、挂在某个 cgroup 下（[容器定位](/docs/CS/Container/locate.md)）。

## Container Filesystem: Namespace and Layering

容器的"文件系统边界"由两层叠加而成，二者都在 OS 层有专门笔记，这里只串起关系、不展开细节：

- **视图隔离靠 Mount Namespace。** 它让容器拥有独立的挂载点视图——新容器默认继承宿主机挂载点，直到一次 `mount` 操作改写视图（见 [Namespace](/docs/CS/OS/Linux/namespace.md) 的 Mount Namespace 部分）。这解释了为什么容器里看到的根文件系统与宿主机不同，却仍共享同一个内核。
- **内容落地靠镜像分层 + 写时复制。** 容器的 rootfs 不是一份完整拷贝，而是镜像的多层只读层叠加一层可写层，再由 [overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md) 以 union-mount 合并、对可写层做 CoW。分层与内容寻址、registry 交互、体积优化的细节见 [Docker 镜像](/docs/CS/Container/Docker/image.md)；volume / bind / tmpfs 与存储驱动（overlay2、containerd snapshotter）的落地见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

一句话：Mount Namespace 决定容器"看得见哪些挂载点"，overlayfs 决定这些挂载点背后"怎么合并多层、怎么写"。二者共同构成容器文件系统的实现原理，与 Namespace + Cgroup 的边界机制正交、互为补充。

## Image, Distribution, and Build

镜像不是一个"大文件"，而是一组**按内容寻址的对象**：manifest 描述层顺序，config 描述运行时默认参数，layer 是文件系统差分 tarball。这条定义推出了一连串日常现象：改一行代码只重传一层、`pull` 能复用本地已有的层、tag 可以随便改而 digest 不能、同一份镜像能被 Docker / containerd / Podman / CRI-O 共用。

围绕镜像有三件互相牵制的事：

- **分发**。`pull` / `push` 走 [OCI Distribution Spec](/docs/CS/Container/Docker/registry.md)，registry 的协议模型、鉴权、GC、镜像加速器，以及生产级方案 Harbor 与裸 `registry:2` 的关系都在那篇。
- **构建**。[Dockerfile](/docs/CS/Container/Docker/Dockerfile.md) 的指令语义与坑（`CMD` vs `ENTRYPOINT`、多阶段构建）是表层；真正决定构建速度与可重现性的是 [BuildKit](/docs/CS/Container/Docker/buildkit.md) 的 LLB——它把 Dockerfile 编译成一张有向图，让缓存命中、并行执行、mount 类型（含 secret 不落层）都在图这一层解决；[buildx](/docs/CS/Container/Docker/buildx.md) 在这一层之上暴露 builder 实例、QEMU 多架构、缓存导出与 Bake。
- **供应链**。镜像签名、SBOM、digest 固定，是把"部署了什么"变成可验证事实的唯一办法，见 [Docker 安全](/docs/CS/Container/Docker/security.md)。反过来，"这个容器是怎么起的""这个镜像的 Dockerfile 长什么样"，靠 `inspect` 逐字段拼太慢，[Docker 工具](/docs/CS/Container/Docker/tools.md) 里的 runlike / whaler / dive 就是干这个的。

## Runtime Landscape

在 OCI 规范的统一下，几款主流运行时各有取舍。下面按"隔离实现"而非"厂商"来对比，便于按 workload 选型：

- **runc**（Docker/Containerd 核心引擎）用 Namespace+Cgroup 实现隔离，开销最小，但共享宿主内核、隔离最弱。
- **Kata Containers** 在每个容器里跑一个独立 microVM（源自 Intel Clear Containers），拥有独立来宾内核，隔离性接近 VM；代价是 VM 启动与管理开销，syscall 与 I/O 有额外损耗。
- **gVisor** 用用户态"沙箱内核"拦截 syscall，容器内应用与宿主内核完全隔离，安全性好；但因 syscall 要经过模拟，性能开销明显，适合不可信或轻量 workload。
- **Firecracker** 面向无服务器 / 轻量负载的微虚拟化，每个容器是一个独立 microVM，基于 KVM，配独立虚拟设备模拟器；安全性与隔离性好，但 syscall 与 I/O 开销最大。

|                    | Containerd-runc        | Kata Containers              | gVisor                     | Firecracker-Containerd        |
|--------------------|------------------------|------------------------------|----------------------------|--------------------------------|
| 隔离机制            | Namespace+Cgroup       | 来宾内核（Guest Kernel）      | 沙箱内核（Sandboxed Kernel） | 微虚拟机（microVM）            |
| OCI 运行时          | runc                   | Clear Container + runv       | runsc                      | runc                           |
| 虚拟化方式          | Namespace              | Clear Container + runv       | 规则化执行（Rule-Based Execution） | rust-VMM + KVM          |
| vCPU               | Cgroup                 | Cgroup                       | Cgroup                     | Cgroup                         |
| 内存               | Cgroup                 | Cgroup                       | Cgroup                     | Cgroup                         |
| 系统调用            | 宿主内核               | 来宾内核                     | 沙箱内核                   | microVM 内核                   |
| 磁盘 I/O           | 宿主内核               | 来宾内核                     | 沙箱内核                   | microVM 内核                   |
| 网络 I/O           | 宿主内核 + veth        | 来宾内核 + 虚拟网卡           | 沙箱内核 + 虚拟网卡        | microVM 内核 + 虚拟网卡        |

> 运行时细节与"隔离四道防线"见 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)；以非 root 身份运行 daemon 的做法见 [rootless](/docs/CS/Container/Docker/rootless.md)。

## Container Networking

容器网络的难点不在"通"，而在**两层抽象叠加**：单机的命名空间与虚拟设备是一层，集群的地址分配与负载均衡是另一层。很多排障之所以绕不出来，是因为在两层的词汇之间来回跳（"Pod 不通"可能只是单机的 veth 没接上）。

单机这一层由 veth pair、网桥与 NAT 组成：容器的 Network Namespace 里看到的是一块虚拟网卡，它的对端挂在宿主机网桥上，跨网段的流量经 iptables 做 SNAT。Docker 在此之上提供了 bridge / host / container / none / overlay / macvlan 六种模式，端口发布与内嵌 DNS 也都落在这一层，见 [Docker 网络](/docs/CS/Container/Docker/net.md)；内核侧的地址、路由与 netfilter 语义见 [Linux 网络](/docs/CS/OS/Linux/net/network.md)。

集群这一层的前提是 **IP-per-Pod**：每个 Pod 有独立 IP，Pod 之间不经 NAT 直接互通。这个模型不归 K8s 实现，K8s 只定义契约，把"怎么接上网"委托给 [CNI](/docs/CS/Container/k8s/CNI.md) 插件（Flannel / Calico / Cilium 的差异、BGP 与 eBPF 两条路线都在那篇）；值得注意的是 **kubelet 自己不再调用 CNI**，而是通过 CRI 把建网委托给容器运行时，Pod IP 再由运行时回填到 `pod.status`。整条从 API 对象到 veth、再到数据面全链路的叙述见 [K8s 网络](/docs/CS/Container/k8s/net.md)。

在"通"之上，还有三层逐级升高的能力，它们的边界必须分清：

- **服务发现（L4）**：[Service](/docs/CS/Container/k8s/Service.md) 用固定的 ClusterIP 掩盖 Pod IP 的易变性；真正把虚拟 IP 变成内核规则的是 [kube-proxy](/docs/CS/Container/k8s/kube-proxy.md)——名字里有 proxy，但它不转发任何流量，只把规则写进 iptables / IPVS / nftables。三种模式的现状、conntrack 如何把无状态规则变成有状态、两级分发与亲和路由，都在 [net](/docs/CS/Container/k8s/net.md) 里收口。
- **七层入口**：[Ingress](/docs/CS/Container/k8s/Ingress.md) 引入 Host / path 维度的路由，但表达力靠 annotation 膨胀、基础设施与应用配置混在一个对象里；[Gateway API](/docs/CS/Container/k8s/Gateway_API.md) 是 SIG Network 给出的继任者，用角色拆分（基础设施 / 网关 / 路由）把可移植性做进 API。
- **策略与网格**：[NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md) 是 L3/L4 的"只加白不加黑"声明，生效与否完全取决于 CNI 是否实现——写了不生效、不报错，是最常见的陷阱；再往上，[服务网格](/docs/CS/Container/k8s/ServiceMesh.md) 用 sidecar 把流量治理、mTLS 与遥测从应用里摘出来，代价是每个 Pod 多一个容器和一层网络栈。

## Container Storage

存储要回答两个分离的问题：**数据放哪**（生命周期与可见范围）和**文件系统怎么来**（联合挂载）。前者是 API 与编排的事，后者是内核与存储驱动的事。

单机侧，可写层只是一个"临时暂存区"：容器删掉它就没、无法随容器迁移、经存储驱动多一层抽象所以更慢。真正的持久化靠三种挂载——volume（Docker 管理，推荐）、bind（宿主机路径直通，耦合强）、tmpfs（内存，不落盘）。它们与 overlay2、containerd snapshotter 的关系，以及日志与磁盘清理，见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

集群侧，问题从"挂哪"变成"谁在什么时候把卷送到哪个节点"。这条链分三段、由不同组件接力：[PVC 绑定](/docs/CS/Container/k8s/Storage.md) 阶段的 best-fit 匹配与延迟绑定、Attach 阶段把卷挂到节点（VolumeAttachment 的两个方向、CSINode 由谁写）、Mount 阶段由 kubelet 以两阶段调用落进 Pod。三段之所以必须分开，是因为"卷只能挂在一个节点上""容器必须等卷就绪才能启动"——这两条约束决定了顺序，也决定了一个卡在 `ContainerCreating` 的 Pod 该去查哪一段。[StatefulSet](/docs/CS/Container/k8s/Workloads.md) 则在此之上加了一条身份与顺序的规则：副本与 PVC 一一绑定，缩容不删卷。

## Container Lifecycle and Signals

容器的生命周期坑几乎都集中在四个点上：**PID 1 与僵尸回收、信号转发、优雅终止、健康检查**。"容器莫名重启""退出码 137""僵尸进程堆积"这三类故障都能在这里找到根因。

PID 1 在内核里有特殊语义：它负责回收孤儿进程、默认忽略未注册的信号。应用进程被直接 `exec` 成 PID 1 之后，它通常不会做这两件事，于是僵尸堆积、`docker stop` 要等满超时才被杀。解法是给容器一个 init（`--init` / tini）或让应用自己处理。这一层的机制见 [容器生命周期](/docs/CS/Container/Docker/lifecycle.md)。

编排把这条线拉长了一截：K8s 的终止是**并行**的两条腿——kubelet 发 `SIGTERM` 并同时从 EndpointSlice 摘流量，等 `terminationGracePeriodSeconds` 到点再 `SIGKILL`；因此"优雅终止"的写法必须容忍"流量已经断了但进程还没退"的窗口。[Pod 生命周期](/docs/CS/Container/k8s/Pod.md) 里还纠正了一个常见误读：`status.phase` 是 kubelet 本地推导后回写的，控制面从不自己猜 Pod 状态，判断可用性要看 conditions 而不是 phase。

健康检查在两个世界里有不同的名字、不同的后果：Docker 的 `HEALTHCHECK` 只改容器状态，K8s 的 [Probe](/docs/CS/Container/k8s/Probe.md) 分成 startup / readiness / liveness 三种，liveness 失败触发**重启**、readiness 失败只**摘流量**。把 liveness 配得过严（依赖下游、超时过短）是"自愈"变成"自杀"的最常见原因。

## Resource Model: From Cgroup to DRA

资源模型只有两句话：`requests` 决定调度时给你**保证多少**，`limits` 决定运行时**最多能用多少**。两者都写在容器级字段里，由 kubelet 换算成 [cgroup](/docs/CS/OS/Linux/cgroup.md) 限制落进内核；两值相等与否还顺手决定了 [QoS 档位](/docs/CS/Container/k8s/Resource.md)，而 QoS 档位又决定了节点内存紧张时谁先被驱逐。

换算过程中有三个必须知道的事实：CPU 是可压缩资源，超 `limit` 只会被 CFS 限流（表现为延迟尖刺而非 OOM）；内存是不可压缩的，超 `limit` 直接被 OOMKill，而 OOM 有两套——内核 cgroup OOM 与 kubelet 的节点压力驱逐，触发者不同、日志位置也不同；`/proc` 不感知限额，容器里 `top` 看到的是宿主机总量（见下节）。限额参数到 cgroup v2 文件的逐项映射、以及"容器内指标 → 限额 → 宿主 cgroup → 内核"的排查链路见 [Docker 性能](/docs/CS/Container/Docker/performance.md)。

非 CPU/内存的硬件走的是另一套机制，而且正在换代：[DevicePlugin](/docs/CS/Container/k8s/DevicePlugin.md) 把 GPU 之类设备登记成**扩展资源**（`nvidia.com/gpu`），调度器只认"还剩几个"，怎么切分是节点侧黑盒；[DRA](/docs/CS/Container/k8s/DRA.md) 把它改造成**声明式 API 对象**（ResourceClaim / DeviceClass），让"我要什么属性的设备、谁能给、谁负责 prepare"变成可调度、可共享的问题——`DynamicResourceAllocation` 自 v1.34 GA，已是主线方案。二者不是替代关系中的临时状态，而是"计数模型"与"声明模型"的本质差别。

## Container Locating: Container ID and Host PID

容器不是一个内核认得的对象，内核里只有"进程 + namespace 成员身份 + cgroup 归属"。因此排障时真正的动作，是在**容器 ID ↔ 宿主机 PID ↔ namespace / cgroup** 之间做双向换算：容器里的 PID 1 在宿主机上往往是个普通 PID（`NSpid` 一行就能读出两套编号），反过来从 `top` 里冒出来的异常进程要靠 `/proc/PID/cgroup` 认祖归宗。

```
容器 ID ──► docker inspect / crictl inspect ──► 宿主机 PID ──► /proc/PID/{status,cgroup,ns,root,fd}
宿主机 PID ──► /proc/PID/cgroup ──► 容器 ID / Pod UID ──► 容器名
```

两条路都会失效的典型场景是镜像里没有 shell（`exec` 用不了）和 daemon 自己挂了，这时只有绕到 `/proc` 才拿得到答案。它是所有"容器内看不到、宿主机上查不明"问题的公共入口：性能问题从容器内指标走到宿主 cgroup、Pod 卡住要看它到底落在哪个 namespace、镜像反推要知道当初的启动参数。完整命令清单、K8s 侧链路（kubectl → 节点 → crictl → nsenter）与常见例外见 [容器定位](/docs/CS/Container/locate.md)。

## Container Orchestration

> 容器本身没有价值，有价值的是"容器编排"

正因为如此，容器技术生态才爆发了一场关于"容器编排"的"战争"，最终以 [Kubernetes](/docs/CS/Container/k8s/K8s.md) 项目和 CNCF 社区的胜利而告终。最具代表性的编排工具，是 Docker 公司的 Compose+Swarm 组合，以及 Google 与 RedHat 共同主导的 Kubernetes 项目。

这三者的分界线其实是**编排的规模**，看清这一点就不会再把它们当成互相替代的产品：[Compose](/docs/CS/Container/Docker/compose.md) 解决单机多容器——把一长串 `docker run` 参数沉淀成 YAML，project / service / container 三层；[Swarm](/docs/CS/Container/Docker/swarm.md) 把同一套声明推到多台主机，内建 overlay 网络与 routing mesh，`docker swarm init` 就能组集群，但官方投入已放缓、让位 K8s；[K8s](/docs/CS/Container/k8s/K8s.md) 把"声明期望、控制器收敛"做成了整个系统的组织原则，代价是必须先接受它的对象模型。

理解 K8s 的关键不在于记住有多少种对象，而在于认清**一条主线和四条链路**：所有组件都只对 apiserver 读写，谁也不直接改别人；一次 `kubectl apply` 之后，写请求落库、controller 调谐、scheduler 选节点、kubelet 落地这四段串行推进，中间靠 ResourceVersion（乐观并发）、OwnerReference（所有权级联）、水平触发（反复对账而非事件驱动）三个契约粘合。这四条链路与三个契约的完整拆解见 [K8s 架构](/docs/CS/Container/k8s/Architecture.md)——它也是读 K8s 源码时唯一该先建立的心智模型。

集群自身的安装与版本演进是另一条独立线索：[kubeadm](/docs/CS/Container/k8s/kubeadm.md) 负责把控制面拼起来，[升级与版本偏移](/docs/CS/Container/k8s/Upgrade.md) 负责说明为什么"控制面先升、kubelet 只能比 apiserver 旧、不能跨小版本"这三条规则不能破。

## Inside the Control Plane

控制面的一切都围绕一个约束展开：**apiserver 是唯一的写入口**，scheduler、controller-manager、kubelet、kubectl 全都是它的客户端，没有任何组件直接碰 etcd。于是 apiserver 自己几乎不执行领域逻辑，只做三件事——认证鉴权、把声明安全一致地写进存储、把变化广播给关心它的人。最贴近人的那个客户端是 [kubectl](/docs/CS/Container/k8s/kubectl.md)：它本身无状态，只把用户意图翻译成 REST 请求，遇到"命令报错但 YAML 看着没问题"时，看它实际发了什么请求比反复改 YAML 高效得多。

读它的顺序应该是三条链，而不是一堆 handler：[apiserver](/docs/CS/Container/k8s/apiserver.md) 里的 Filter Chain（你是谁 → 排不排得上队 → 能不能做）、Delegation Chain（Aggregator → KubeAPIServer → APIExtension 三层委托）、Storage Pipeline（解码 → 准入改写 → 默认值 → 校验 → 一次乐观 CAS 事务）。

写下去之后，读路径还有一层专门为规模而生的缓存：**watch cache** 把"N 个订阅者"收敛成"每个资源类型一条到 etcd 的 watch"，几万个 informer 对应的是 Cacher 内部的几万个内存 watcher。它解释了为什么大规模集群里 etcd 没被打垮、以及"为什么 list 和 watch 的语义在边界上有细微差别"，见 [WatchCache](/docs/CS/Container/k8s/WatchCache.md)。再往下是存储分层——registry 定 API 语义、storage 定并发与一致性、etcd3 store 定 key/codec/lease，最后落到 [etcd 的 MVCC](/docs/CS/Container/k8s/etcd.md)。

客户端这一侧的对应物是 [client-go](/docs/CS/Container/k8s/client-go.md)：RESTClient 之上叠出 ClientSet / DynamicClient / DiscoveryClient 三种类型化程度不同的客户端，Informer 再把 List+Watch+本地缓存+事件回调封装成一套声明式同步模式——所有控制器（从 [ReplicaSet](/docs/CS/Container/k8s/ReplicaSetController.md) 到 [Job](/docs/CS/Container/k8s/jobController.md)）都跑在同一个 informer + workqueue + expectations 骨架上，差别只在调谐逻辑。[controller-manager](/docs/CS/Container/k8s/controller-manager.md) 就是把这些控制回路聚合进一个进程，并用 Lease 做领导者选举；[kubelet](/docs/CS/Container/k8s/kubelet.md) 则是这条链的最后一跳，把期望状态变成 CRI 调用。

入口处的三道关卡与过载保护分属两个不同的关注点：[认证 → 授权 → 准入](/docs/CS/Container/k8s/acl.md) 决定"这个请求允不允许"，是安全边界；[APF](/docs/CS/Container/k8s/APF.md) 决定"过载时谁先走"，是稳定性边界——它取代了早期粗粒度的两个并发信号量，用 FlowSchema + 优先级队列保证 kubelet 心跳这类系统流量不会被失控的 controller 饿死。

## Workloads, Scheduling, and Elasticity

往上走到用户能看见的那一层，只有三个问题：**跑什么、跑在哪、跑多少**。

**跑什么**由 [工作负载控制器](/docs/CS/Container/k8s/Workloads.md) 回答，而它们真正的区别不在功能列表，而在**对 Pod 身份与顺序的不同假设**：Deployment 认为副本可互换（滚动更新算式、hash 与 ownership）、StatefulSet 认为副本有身份（稳定网络名、有序启停、PVC 保留）、DaemonSet 认为每节点恰好一个（绕过调度器、默认容忍）、Job/CronJob 认为"跑完"才是目标（完成语义、失败重试与 TTL）。所有这些控制器产出的都是 [Pod](/docs/CS/Container/k8s/Pod.md)——最小调度单元，它的形状（sandbox + pause 容器、三类容器、共享网络命名空间）不是设计偏好，而是"容器需要一个 Pod 级沙箱来承载网络与 cgroup"这个事实的结果。Pod 的 spec 里另有两块与业务代码无关、却决定运行行为的字段：**配置注入**用 [ConfigMap / Secret](/docs/CS/Container/k8s/Config.md) 把配置从镜像里摘出来（env 与 volume 两种注入方式、Immutable 语义、Secret 只是 base64 而非加密），**资源声明**见下一节。

**跑在哪**由 [scheduler](/docs/CS/Container/k8s/scheduler.md) 回答，职责窄到只有一句"给未绑定的 Pod 挑一个 nodeName"。从 1.15 起它不再是 predicates/priorities 两阶段，而是一套 **Scheduling Framework**：预选优选被拆成 PreFilter / Filter / PostFilter / PreScore / Score 等可插拔扩展点，抢占与提名也走同一套框架。所谓"调度不上去"的排障，本质是找出哪个 Filter 插件返回了 Unschedulable。

**跑多少**由 [弹性伸缩](/docs/CS/Container/k8s/Scaling.md) 回答，三层各管一段：HPA 按指标公式算副本数（含冷却与抖动抑制）、VPA 调 requests、Cluster Autoscaler 加减节点。它们之间是串联而非并列——HPA 要副本、副本要节点，最后才轮到 CA 去要机器。

还有一条容易被忽略的线：**中断**。节点维护、缩容、崩溃都会让 Pod 消失，但只有"自愿中断"（drain、descheduler、CA 缩容）会经过 `pods/eviction` 这个 API，也只有这条路上有 [PDB](/docs/CS/Container/k8s/PDB.md) 这道闸门；非自愿中断靠多副本与拓扑打散，PDB 无能为力。而"eviction"这个词本身还覆盖三条互不相干的路径——**污点驱逐**由 controller-manager 触发、**节点压力驱逐**由 kubelet 本地执行且不经过 apiserver、**Eviction API** 由客户端发起，混淆它们是"节点出问题 Pod 就没了"这类故障的第一块绊脚石，见 [驱逐](/docs/CS/Container/k8s/Eviction.md)。

## Extensibility and Delivery

K8s 能成为"云原生的操作系统"，关键不在内建了多少对象，而在它把**扩展点做成了协议**。四层扩展的复杂度依次上升：CRD 只是新增一种 GVK 与存储；Custom Controller / Operator 在此之上加调谐逻辑，需要独立进程；准入 Webhook 与 CEL 策略在写入路径上加校验与改写，区别是前者要进程、后者不用；Aggregated API Server 则直接提供一套完整 REST API（含子资源、watch、protobuf）。四者的取舍与源码落点见 [扩展机制](/docs/CS/Container/k8s/Extension.md)。

交付侧则是"模板化"与"声明化"两步：[Helm](/docs/CS/Container/k8s/Helm.md) 解决同一套应用在 dev/staging/prod 之间的参数差异与"几十个对象要整体安装/升级/回滚"的问题——Chart 是打包格式、Release 是版本化实例，`helm rollback` 的可信度就建立在 revision 上；[GitOps](/docs/CS/Container/k8s/GitOps.md) 再往前一步，把 Git 当成期望状态的唯一来源，由集群内 agent 持续拉取，换来"谁改了什么""集群是否漂移""灾难怎么重建"三个问题的答案。它与 `kubectl apply` 的差别不在推送还是拉取，而在**是否持续对账**。

## Observability and Troubleshooting

云原生可观测性不是"装一个监控面板"，而是三条独立管线加一类事件流：metrics 回答"现在/趋势怎么样"、logs 回答"当时发生了什么"、traces 回答"一次请求慢在哪一段"、events 回答"集群对象经历了什么"。四条线的采集点、存储与保留策略完全不同，混着查是最常见的误区——"Pod 内存高"该看 metrics，"为什么重启"该看 events + 上一次容器日志，"请求慢"才需要 traces，见 [可观测性](/docs/CS/Container/k8s/Observability.md)。

容器日志本身也是一条独立链路：应用写 stdout/stderr，被运行时捕获后交给可插拔的 logging driver，再落到文件或远端。两层日志模型、driver 目录、轮转与 dual logging 见 [Docker 日志](/docs/CS/Container/Docker/logging.md)；单机侧把这些线索串成一套动作的命令速查（`inspect` 模板、`exec`/`logs`、排查一条龙）见 [Docker CLI](/docs/CS/Container/Docker/cli.md)。

排障时有两条互为补充的入口。**按症状查**：[K8s 排障](/docs/CS/Container/k8s/Issues.md) 把 Pod 状态异常、Node 异常、网络不通、组件失联、证书问题五类症状与根因列在一起，顺序永远是 Events → 容器日志 → 组件日志。**按机制查**：[Events](/docs/CS/Container/k8s/Events.md) 讲清"Events 是 API 对象而非日志"（可被 watch、会占 etcd、默认只留 1 小时）、以及它与 Audit 的分工；[GC](/docs/CS/Container/k8s/GC.md) 讲清 kubelet 在节点本地怎么回收容器、镜像与 sandbox——注意它和"对象级联删除"是两套不相干的 GC；[删除与级联](/docs/CS/Container/k8s/Deletion.md) 讲清为什么 `DELETE` 一次调用不会让对象消失，而要靠 finalizer、垃圾回收控制器与 kubelet 三方接力。

## Limitations and Security

共享内核是容器的根本约束，由此带来一系列必须正视的局限：

**共享内核与安全攻击面。** 即便可以通过 Mount Namespace 单独挂载 CentOS / Ubuntu 的根文件系统，也无法改变共享宿主内核的事实——在 Windows 宿主机上跑 Linux 容器、或在低版本 Linux 上跑高版本 Linux 容器都不成立。Linux 内核里还有大量资源 / 对象无法被 Namespace 化，最典型的是**时间**：容器内用 `settimeofday(2)` 修改时间会直接改掉整个宿主机的时间，这显然不符合预期。共享内核意味着容器暴露给应用的攻击面相当大，"越狱"难度比 VM 低得多。

**Seccomp 加固的代价。** 实践中可用 Seccomp 过滤容器内部发起的所有 syscall 来加固，但这层过滤必然拖累性能；而且默认情况下，没人能说清该放行哪些、禁止哪些 syscall。性能与可维护性的代价，使得生产环境很少把裸 Linux 容器直接暴露到公网——相关默认与最佳实践见 [Docker 安全](/docs/CS/Container/Docker/security.md)。

**Cgroup 与 /proc 的错位。** Cgroup 对资源的限制也不完善，最常被提到的是 `/proc` 文件系统问题：在容器里执行 `top`，显示的是宿主机的 CPU / 内存而非当前容器的数据，因为 `/proc` 不知道 Cgroup 的限制存在（详见 [cgroup v1 与 v2](/docs/CS/OS/Linux/cgroup.md?id=cgroup-v1-vs-v2)，生产环境常用 lxcfs 修正）。

**Mount Namespace 的生效方式。** Mount Namespace 改变的是容器进程对文件系统"挂载点"的认知，且对视图的改变必须伴随一次 `mount` 操作才生效；在此之前，新容器会直接继承宿主机的各挂载点。

在这些根因之上，加固的抓手可以按"边界画在哪"分层排列：内层用 capabilities 最小化、非 root 运行、seccomp/LSM 收紧单容器的内核接触面（[Docker 安全](/docs/CS/Container/Docker/security.md)）；集群层用 [Pod Security Standards](/docs/CS/Container/k8s/PodSecurity.md) 的三档基线（Privileged / Baseline / Restricted）在命名空间粒度强制，它是已被移除的 PSP 的正统替代；网络层用 [NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md) 收敛东西向流量；身份层则要分清三套彼此独立的信任根——控制面/节点证书、Pod 的 ServiceAccount token、以及外部客户端凭据，各自的签发者、载体与轮换节奏都不同，见 [身份与证书](/docs/CS/Container/k8s/Identity.md)。最后别忘了最容易被绕过的一环：供应链。镜像签名、SBOM 与 digest 固定，是唯一能回答"跑起来的到底是不是我构建的那个东西"的手段。

## Links

- [Docker](/docs/CS/Container/Docker/Docker.md)
- [Kubernetes](/docs/CS/Container/k8s/K8s.md)
- [K8s 架构与四条主链路](/docs/CS/Container/k8s/Architecture.md)
- [容器定位](/docs/CS/Container/locate.md)
- [Namespace](/docs/CS/OS/Linux/namespace.md)
- [Cgroup](/docs/CS/OS/Linux/cgroup.md)

## References

1. [Open Container Initiative](https://opencontainers.org/)
2. [不敢把数据库运行在 K8s 上？容器化对数据库性能有影响吗？](https://www.infoq.cn/article/sh2tjyw1dki4zqpakujj)
