## Introduction

容器化（Containerization）是把软件代码连同运行它所需的操作系统库和依赖一起打包，得到一个轻量、单一的可执行单元——容器。相比虚拟机（VM），容器更便携、更省资源，已经成为现代云原生应用事实上的计算单元。

容器解决的核心问题是**环境一致性**：传统方式下，代码在某一特定计算环境开发，迁移到新环境时常冒出 bug（如桌面机 → 虚拟机、Linux → Windows）。容器化的办法是把应用代码与配置文件、库、依赖捆成一个自包含、可移植的单元，从宿主机 OS 抽象出来，于是"在我的机器上能跑"不再依赖目标主机的预装环境。

容器与虚拟机的本质区别在于抽象的层次：容器是应用层抽象，多个容器共享同一个 OS 内核；虚拟机是硬件层抽象，由 Hypervisor 让多个 VM 共享一台物理机，每个 VM 都自带完整 OS。落到选型维度上：

| 维度 | 容器 | 虚拟机 |
| :-- | :-- | :-- |
| 抽象对象 | 应用 + 依赖（进程级） | 物理硬件（机器级） |
| 隔离靠什么 | 宿主内核的 Namespace + Cgroup，再叠加 capabilities / seccomp / LSM | Hypervisor 虚拟出的硬件 + 每位来宾自己的内核 |
| 内核 | 与宿主机共享 | 每个 VM 各有一份 |
| 镜像体积 | 几十 MB 量级 | 几十 GB 量级 |
| 启动速度 | 拉起一个进程，秒级以内 | 引导内核与 init，秒到分钟 |
| 隔离强度 | 较弱：共享内核，内核漏洞可穿透到宿主 | 强：天然边界，适合多租户 |
| 单机密度 | 数百个 | 数十个 |

容器相比虚拟化的优势：进一步提高服务器资源利用率，重量轻、体积小，契合微服务粒度，多环境一致，部署迁移快，容错率高。其代价是：共享内核带来更大的安全攻击面，多容器管理、稳定性与排错难度更高。

本页是这片子树的**概念枢纽**：只回答"容器是什么、边界画在哪里、各个机制怎么咬合成一条链"，不承担命令速查与源码讲解。具体内容分布在 [Docker 子树](/docs/CS/Container/Docker/Docker.md) 与 [Kubernetes 子树](/docs/CS/Container/k8s/K8s.md)，逐篇目录（含每篇一句话）见 [容器知识地图](/docs/CS/Container/README.md)。

> [!NOTE]
> 版本基线：K8s 侧以 **v1.37.2** 为主基线，编排之下的运行时为 **containerd v2.4.2**，Docker 侧为 **Engine 29**，资源限额以 **cgroup v2** 语义为准。仍有分册停在 v1.36.4，逐篇清单见 Known Drift。

## Mental Model

一句话：**内核里没有"容器"这个对象，只有"进程 + 若干边界"的组合**。围绕这个组合，整棵子树的机制分成四层，每层只回答一个问题：

| 层 | 回答的问题 | 关键机制 | 归属 |
| :-- | :-- | :-- | :-- |
| ① 内核边界 | 看得见什么、能用多少 | Namespace、Cgroup v2、capabilities、seccomp、LSM | [Namespace](/docs/CS/OS/Linux/namespace.md)、[Cgroup](/docs/CS/OS/Linux/cgroup.md)，见下文 Core Mechanism |
| ② 文件系统与镜像 | rootfs 从哪来、层怎么复用 | Mount Namespace + overlayfs；内容寻址的 manifest / config / layer；OCI Distribution | Filesystem、Image & Build 两节 |
| ③ 运行时 | 谁把 rootfs 起成进程 | OCI runtime-spec：runc / runsc / Kata / Firecracker；containerd、CRI | Runtime Landscape 一节与 [containerd](/docs/CS/Container/k8s/containerd.md) |
| ④ 编排 | 跑哪台、跑几个、坏了谁补 | Compose / Swarm / Kubernetes：声明期望 → 控制器收敛 | [K8s 枢纽页](/docs/CS/Container/k8s/K8s.md) |

![容器四层心智模型：内核边界、文件系统与镜像、运行时、编排](./img/container-mental-model.svg)

<p style="text-align: center;">图 1. 四层心智模型：左边一层是右边一层的前提，箭头只表示"依赖"，不表示调用顺序；每张卡底下是该层失效时最先要查的东西。</p>

这张图有两个直接用法。**读文档时**，把它当目录：任何一节都在回答四层里的某一层。**排障时**，从右往左逐层回退——先看编排层的对象与 Events，再看运行时层的容器日志，再核对镜像层的 digest，最后才落回内核层的 cgroup 与 namespace；跨层跳着猜，是"容器内看不到、宿主机上查不明"的主要原因。

## Source Baseline

容器子树由几条互不绑定的版本线拼成（K8s、containerd、Docker、OCI 规范各自发版），所以基线要按对象分别声明，不能只写一个 K8s 版本号：

| 对象 | 基线 | 说明 |
| :-- | :-- | :-- |
| Kubernetes | **v1.37.2**（release-1.37，commit `91c32c2b`，2026-10-29） | k8s 分册源码引证的主基线；gate 状态与默认值以该 tag 为准 |
| containerd | **v2.4.2**（2026-10-14） | CRI 之下的运行时；落在 K8s 1.37 兼容矩阵要求的 2.3.0+ / 2.4.0+ 之内 |
| Docker Engine | **29.x**（当前 29.10.2，2026-12-10） | 新装默认 containerd image store |
| BuildKit | 上游 **v0.35.2**（2026-12）；随 Engine 29 的 patch 递增，没有"Engine 29 = 某个 BuildKit"的固定对应 | 校准点：Engine 29.7.2 → v0.32.2（2026-08-05）、29.9.0 → v0.34.0（2026-10-08）、29.9.3 → v0.34.2（2026-11-03）、29.10.2 → v0.35.2（2026-12-10）；引用时写清 Engine patch |
| 资源限额语义 | **cgroup v2** | 本子树的限额、OOM、指标类结论一律按 v2；v1 与 v2 的差异只在对应分册单独标注 |
| OCI 规范 | image-spec **v1.1.1** / runtime-spec **v1.3.0** / distribution-spec **v1.1.1** | 只管镜像与运行时接口，不随 K8s 版本走 |
| 生态子项目 | 各自独立基线 | Gateway API v1.6.3、Argo CD v3.5.6 / Flux v2.9.6 / Kustomize v5.8.3、Istio 1.31.x、CRI-O 与 K8s 锁步（1.37）——以各分册自己的基线行为准 |
| 生态专题页 | 各自在篇首声明 | Cilium v1.20.6、Podman v6.2.1、Harbor v2.16.x、gVisor / Kata 4.x / Firecracker v1.19.0、Trivy v0.77.0 / Syft v1.58.0（cosign、Notation 不绑版本号）、Argo CD 3.6.0 / Rollouts v1.10.2 / Workflows 4.1.8、Tekton Pipelines v1.17.1、Falco 0.45.2 / Tetragon v1.8.0、Gatekeeper v3.24.0 / Kyverno 1.20——这些页面多为**文档级基线**（本机无对应源码树），不做源码行级引证 |

取证与写法口径：

- 分册里贴的源码片段一律从上述版本原样摘取，**不写行号**；文件路径保留作定位
- 默认值与 feature gate 状态取源码字段与 `pkg/features/kube_features.go`，不沿用旧版本资料或二手文章
- 一条结论的版本归属跟着所在分册的基线走；跨版本变化由该分册自己的「v1.37 变化清单」说明，枢纽页不重复
- 换基线时先改本节这张表，再按下表逐篇回核，最后改受影响的分册，不做全局批量替换

## Known Drift

> 截至 2026-12-25，下列分册与本页主基线不一致或尚未声明基线。未回核前，这些分册的版本相关结论只按各自标注的版本理解。

| 分册 | 现状 | 处理口径 |
| :-- | :-- | :-- |
| [Architecture](/docs/CS/Container/k8s/Architecture.md) | 明确基于 **v1.36.4**，文末带「v1.36 反直觉清单」，源码引证带行号 | 枢纽页主动点名的唯一一篇例外；回核 v1.37.2 时顺带把行号改成原文片段 |
| [Extension](/docs/CS/Container/k8s/Extension.md)、[net](/docs/CS/Container/k8s/net.md)、[Observability](/docs/CS/Container/k8s/Observability.md) | 源码引证与行为描述仍是 **v1.36.4**（net 的 References 也指 v1.36.4） | 同上：回核到 v1.37.2 后再并入主口径 |
| [CRI-O](/docs/CS/Container/k8s/CRI-O.md)、[PodSecurity](/docs/CS/Container/k8s/PodSecurity.md)、[acl](/docs/CS/Container/k8s/acl.md)、[Issues](/docs/CS/Container/k8s/Issues.md) | 正文以 v1.36 为「当前版本」叙述（CRI-O 只写到 1.36 锁步） | 回核 v1.37.2 后改口径 |
| client-go、etcd、Pod、Service、Ingress、Config、Resource、Scaling、PDB、NetworkPolicy、Helm、kubeadm、kubectl、Upgrade、GitOps、CNI、DevicePlugin、Events、APF 等 | 无基线声明 | 补一行基线声明；纯用法页可标「随 v1.37.2 文档口径」 |
| 本机源码树 | 已检出 kubernetes（v1.37.2，commit `91c32c2b`）、containerd v2.4.2、BuildKit v0.35.2、moby 模块快照 v2.0.0-beta.31 | 回核 v1.37.2 直接读本地源码；moby 取的是模块快照，与 Engine 29.10.2 可能有 patch 差异，按各分册页首声明理解 |

## Reading Path

同一片内容有三种读法，取决于你带着什么问题进来：

- **想弄清"容器凭什么能隔离"**：先看图 1 的四层模型，再从 Container Taxonomy 与 Core Mechanism 建立边界模型，用 Filesystem 与 Runtime Landscape 理解"隔离强度 ↔ 开销"这条光谱，最后用 Limitations 与 Security and Hardening 知道边界在哪里破、又在哪里补。这条线落在内核，[namespace](/docs/CS/OS/Linux/namespace.md) 与 [cgroup](/docs/CS/OS/Linux/cgroup.md) 是必读邻页。
- **要在生产环境跑好单机容器**：Image, Distribution, and Build → Container Networking → Container Storage → Container Lifecycle and Signals → Resource Model 是一条完整的使用链路，落到命令层看 [Docker 枢纽](/docs/CS/Container/Docker/Docker.md)；出故障先看 Troubleshooting，再跳 [容器定位](/docs/CS/Container/locate.md)。
- **接手一个已经在跑的 K8s 集群**：K8s 的细节不在本页展开——从 [K8s 枢纽页](/docs/CS/Container/k8s/K8s.md) 的 Architecture → Pod → Workloads / Scheduling → Networking / Storage → Object / Node Lifecycle → Observability 走一遍，再按 [K8s 排障](/docs/CS/Container/k8s/Issues.md) 的症状表反向定位；读源码从 [四条主链路](/docs/CS/Container/k8s/Architecture.md) 进入，本页只在 Kubernetes Internals 一节留了指针表。
- **想把生产链路补齐**：主干读完后，按 Adjacent Container Ecosystem 一节往外扩——网络数据面 [Cilium](/docs/CS/Container/Cilium/Cilium.md)、无 daemon 运行时 [Podman](/docs/CS/Container/Podman/Podman.md)、仓库 [Harbor](/docs/CS/Container/Harbor.md)、[供应链安全](/docs/CS/Container/SupplyChain.md)、隔离升级 [沙箱运行时](/docs/CS/Container/Sandboxes.md)、[Runtime Security](/docs/CS/Container/RuntimeSecurity.md)、交付与 CI [Argo](/docs/CS/Container/k8s/Argo.md) / [Tekton](/docs/CS/Container/k8s/Tekton.md)、准入 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。

## Container Taxonomy

根据运行时对资源隔离与虚拟化的实现方式，主流"虚拟化 + 容器"技术可以分成四类。它们不是互相替代，而是同一张"隔离强度 ↔ 性能开销"光谱上的不同落点——越往右隔离越强、越接近 VM，但启动与 syscall 开销越大：

- **标准容器**：符合 OCI 规范，共享宿主内核，运行时为 runc（Docker / containerd 默认），是当今 K8s workload 的主要形态，开销最低。
- **用户态内核容器**：仍符合 OCI 规范，但由用户态的"沙箱内核"拦截 syscall（gVisor / runsc），隔离更强、syscall 有模拟开销。
- **微虚拟机容器**：每个容器跑在独立的 microVM 里（Kata Containers、Firecracker），拥有自己的来宾内核，隔离接近 VM，性能损耗居中。
- **纯虚拟机**：如 [KVM](/docs/CS/OS/Linux/KVM.md)、Xen、VMWare，是云厂商服务器的底层虚拟化，通常作为 K8s 的 Node 存在，比容器低一个层次。

这张光谱解释了为什么"容器"从来不是一个精确的技术名词：它描述的是一组**边界约定**，边界可以画在 namespace（runc）、可以画在用户态 syscall 拦截器（gVisor）、也可以画在 hypervisor（Kata / Firecracker）。选择哪一种，本质是在"多信任一个 tenant 省下的钱"和"多一层隔离付出的性能"之间做权衡。四类落点的代表运行时对照表在后面的 **Runtime Landscape** 一节。

## OCI and the Container Ecosystem

容器化与进程隔离的概念其实已有几十年历史，但真正让它普及的是 2013 年开源的 [Docker Engine](/docs/CS/Container/Docker/Docker.md)：它用简洁的开发者工具和通用打包格式，把容器变成了工业标准。

容器关注度的快速增长催生了标准化的需求。2015 年 6 月，Docker 联合其他行业领导者发起开放容器倡议（OCI, Open Container Initiative），推动容器镜像格式与运行时接口的通用、最小化开放标准。它最终沉淀为三份互补的规范，分别锁定生态里三个不同的接缝：

- **image-spec**：镜像长什么样——manifest、config、layer 三者按内容寻址组织，当前 v1.1.1（[详解](/docs/CS/Container/Docker/image.md)）。
- **runtime-spec**：怎么把一个 rootfs 起成一个进程——`config.json` 的字段语义、生命周期钩子、隔离边界（[详解](/docs/CS/Container/Docker/runtime.md)）。
- **distribution-spec**：镜像怎么被推上去、拉下来——即原 Docker Registry HTTP API V2 的标准化版本（[详解](/docs/CS/Container/Docker/registry.md)）。

今天，Docker 仍是最知名的容器引擎，但整个生态已经向 [containerd](/docs/CS/Container/k8s/containerd.md) 收敛；常见的替代入口是 [Podman](/docs/CS/Container/Podman/Podman.md) / Buildah（无 daemon，默认 rootless，用 conmon 代替全局 daemon）、nerdctl（containerd 的命令行）、[LXC](/docs/CS/OS/Linux/LXC.md)，而早期的 CoreOS rkt（2019 年归档）与 Mesos Containerizer 已停止维护。只要跟进 OCI 规范演进，就能保证方案厂商中立、跨 OS 可运行。

需要区分的是**两个不同层次的接口标准**：OCI 管的是"运行时怎么起一个容器进程"，而 K8s 侧的 CRI（Container Runtime Interface）管的是"kubelet 怎么请求运行时起一个 Pod"。前者是业界规范，后者是 K8s 的内部契约——这就是为什么 K8s 1.24 移除 dockershim 之后，集群能直接接 [containerd](/docs/CS/Container/k8s/containerd.md) 与 [CRI-O](/docs/CS/Container/k8s/CRI-O.md) 而不影响任何镜像格式。

最后交代范围：本页只讨论 **Linux 容器**。Windows 容器（process isolation / Hyper-V isolation）与 Docker Desktop 的 WSL2 后端走的是另一套边界，见 [Docker Desktop 与 Windows 容器](/docs/CS/Container/Docker/desktop.md)。

## The Core Mechanism: Namespace and Cgroup

容器技术的核心，是通过**约束和修改进程的动态表现**，给进程创造出一个"边界"。内核里并没有"容器"这个对象——只有"进程 + namespace 成员身份 + cgroup 归属"。这条边界由两样 Linux 原语共同构成（详见 OS 层笔记）：

- [Namespace](/docs/CS/OS/Linux/namespace.md) 负责"看得见什么"：隔离 PID、网络、挂载点、IPC 等视图，让容器以为自己独占了这些资源。
- [Cgroup](/docs/CS/OS/Linux/cgroup.md) 负责"能用多少"：限制容器内进程可消耗的 CPU、内存、I/O 等资源。

但两者不是边界的全部。Namespace 只改视图、Cgroup 只改配额，真正决定"容器里做不到什么"的还有三样：**capabilities**（把 root 的特权拆成几十项，默认只给一小部分）、**seccomp**（syscall 白名单，Docker 的默认 profile 已拦掉四十多个危险调用）、**LSM**（AppArmor / SELinux 的强制访问控制）；再加 **User Namespace** 把容器内 uid 0 映射到宿主机的普通用户，rootless 就架在它上面。记住分工：**Namespace 负责视图，Cgroup 负责配额，capabilities / seccomp / LSM 负责特权面**，它们的默认值与收紧手法见 [Docker 安全](/docs/CS/Container/Docker/security.md)。

Cgroup 的语义以 v2 为准：单一层级、控制器挂在 `cgroup.controllers`，CPU 限额写成 `cpu.max`（配额 周期），内存上限是 `memory.max`、软阈是 `memory.high`；v1 的多层级与 v2 的差异见 [cgroup](/docs/CS/OS/Linux/cgroup.md)，参数到文件的逐项映射见 [Docker 性能](/docs/CS/Container/Docker/performance.md)。

正是 Namespace + Cgroup 的组合，使得容器内应用能在相对独立的环境里运行，又几乎不引入内核态开销——隔离开销仅限于命名空间映射、限制检查和记账逻辑，对 CPU/内存/I/O 性能影响很小。完整的运行时调用链路（kubelet → CRI → containerd → containerd-shim → runc）见 [containerd 运行时](/docs/CS/Container/k8s/containerd.md)。

把这两条原语串起来，一个"容器"在宿主机上的建立过程其实只有四步：`clone(CLONE_NEW*)` 造出新的视图 → `pivot_root` 切到镜像的 rootfs → 把 PID 写进 `cgroup.procs` 纳入限额 → `exec` 入口程序。这也解释了排障时为什么"进容器"和"进宿主机"是同一件事的两种视角：容器进程在宿主机上就是一个普通进程，只是它属于若干 namespace、挂在某个 cgroup 下（下文 Troubleshooting 一节把它变成换算动作）。

## Container Filesystem: Namespace and Layering

容器的"文件系统边界"由两层叠加而成，二者都在 OS 层有专门笔记，这里只串起关系、不展开细节：

- **视图隔离靠 Mount Namespace。** 它让容器拥有独立的挂载点视图——新容器默认继承宿主机挂载点，直到一次 `mount` 操作改写视图（见 [Namespace](/docs/CS/OS/Linux/namespace.md) 的 Mount Namespace 部分）。这解释了为什么容器里看到的根文件系统与宿主机不同，却仍共享同一个内核。
- **内容落地靠镜像分层 + 写时复制。** 容器的 rootfs 不是一份完整拷贝，而是镜像的多层只读层叠加一层可写层，再由 [overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md) 以 union-mount 合并、对可写层做 CoW。分层与内容寻址、registry 交互、体积优化的细节见 [Docker 镜像](/docs/CS/Container/Docker/image.md)；volume / bind / tmpfs 与存储驱动（overlay2、containerd snapshotter）的落地见 [Docker 存储](/docs/CS/Container/Docker/storage.md)。

一句话：Mount Namespace 决定容器"看得见哪些挂载点"，overlayfs 决定这些挂载点背后"怎么合并多层、怎么写"。二者共同构成容器文件系统的实现原理，与 Namespace + Cgroup 的边界机制正交、互为补充。

## Image, Distribution, and Build

镜像不是一个"大文件"，而是一组**按内容寻址的对象**：manifest 描述层顺序，config 描述运行时默认参数，layer 是文件系统差分 tarball。这条定义推出了一连串日常现象：改一行代码只重传一层、`pull` 能复用本地已有的层、tag 可以随便改而 digest 不能、同一份镜像能被 Docker / containerd / Podman / CRI-O 共用。

围绕镜像有三件互相牵制的事：

- **分发**。`pull` / `push` 走 [OCI Distribution Spec](/docs/CS/Container/Docker/registry.md)，registry 的协议模型、鉴权、GC、镜像加速器，以及生产级方案 Harbor 与裸 `registry:2` 的关系都在那篇；带控制面的仓库（Projects/RBAC、复制、Trivy 扫描、代理缓存、垃圾回收）见 [Harbor](/docs/CS/Container/Harbor.md)。
- **构建**。[Dockerfile](/docs/CS/Container/Docker/Dockerfile.md) 的指令语义与坑（`CMD` vs `ENTRYPOINT`、多阶段构建）是表层；真正决定构建速度与可重现性的是 [BuildKit](/docs/CS/Container/Docker/buildkit.md) 的 LLB——它把 Dockerfile 编译成一张有向图，让缓存命中、并行执行、mount 类型（含 secret 不落层）都在图这一层解决；[buildx](/docs/CS/Container/Docker/buildx.md) 在这一层之上暴露 builder 实例、QEMU 多架构、缓存导出与 Bake。
- **供应链**。镜像签名（cosign / sigstore）、SLSA provenance（BuildKit 的 `--provenance` 证明）、SBOM 与 digest 固定，是把"部署了什么"变成可验证事实的唯一办法，入口见 [Docker 安全](/docs/CS/Container/Docker/security.md)；这条链从构建（BuildKit 的 `--sbom` / `--provenance`）→ SBOM（Syft）→ 签名（cosign / Notation）→ 仓库（referrers）→ 准入验签（Kyverno `verifyImages`）的完整串法见 [供应链安全](/docs/CS/Container/SupplyChain.md)，落到准入侧校验的引擎对比见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。反过来，"这个容器是怎么起的""这个镜像的 Dockerfile 长什么样"，靠 `inspect` 逐字段拼太慢，[Docker 工具](/docs/CS/Container/Docker/tools.md) 里的 runlike / whaler / dive 就是干这个的。

## Runtime Landscape

Container Taxonomy 给了四类落点，这里把它们落到具体运行时上，按"隔离实现"而不是"厂商"来对比，便于按 workload 选型（下面四款都是 OCI 运行时，差别只在边界画在内核、用户态还是 hypervisor）：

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

四款的取舍一句话版：**runc** 开销最小但共享宿主内核、隔离最弱；**Kata Containers**（源自 Intel Clear Containers）每容器一个独立 microVM，隔离接近 VM，代价是 VM 启动管理与 syscall / I/O 损耗；**gVisor** 用用户态沙箱内核模拟 syscall，适合不可信或轻量 workload，性能开销明显；**Firecracker** 面向无服务器 / 轻量负载，基于 KVM 的 microVM 加独立虚拟设备模拟器，隔离好但 syscall 与 I/O 开销最大。

> 运行时细节与"隔离四道防线"见 [Docker 运行时](/docs/CS/Container/Docker/runtime.md)；以非 root 身份运行 daemon 的做法见 [rootless](/docs/CS/Container/Docker/rootless.md)；gVisor / Kata / Firecracker 三类沙箱的边界、RuntimeClass 接法与选型取舍见 [沙箱运行时](/docs/CS/Container/Sandboxes.md)。

## Container Networking

容器网络的难点不在"通"，而在**两层抽象叠加**：单机的命名空间与虚拟设备是一层，集群的地址分配与负载均衡是另一层。很多排障之所以绕不出来，是因为在两层的词汇之间来回跳（"Pod 不通"可能只是单机的 veth 没接上）。

单机这一层由 veth pair、网桥与 NAT 组成：容器的 Network Namespace 里看到的是一块虚拟网卡，它的对端挂在宿主机网桥上，跨网段的流量经 iptables 做 SNAT。Docker 在此之上提供了 bridge / host / container / none / overlay / macvlan 六种模式，端口发布与内嵌 DNS 也都落在这一层，见 [Docker 网络](/docs/CS/Container/Docker/net.md)；内核侧的地址、路由与 netfilter 语义见 [Linux 网络](/docs/CS/OS/Linux/net/network.md)。

集群这一层的前提是 **IP-per-Pod**：每个 Pod 有独立 IP，Pod 之间不经 NAT 直接互通。这个模型不归 K8s 实现，K8s 只定义契约，把"怎么接上网"委托给 [CNI](/docs/CS/Container/k8s/CNI.md) 插件（Flannel / Calico / Cilium 的差异、BGP 与 eBPF 两条路线都在那篇）；其中 eBPF 路线的代表 [Cilium](/docs/CS/Container/Cilium/Cilium.md) 不止于 CNI——它用 BPF 程序同时替代 kube-proxy、执行基于身份的策略并输出 Hubble 流观测，数据面与控制面拆解见该篇。值得注意的是 **kubelet 自己不再调用 CNI**，而是通过 CRI 把建网委托给容器运行时，Pod IP 再由运行时回填到 `pod.status`。整条从 API 对象到 veth、再到数据面全链路的叙述见 [K8s 网络](/docs/CS/Container/k8s/net.md)。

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

换算过程中有三个必须知道的事实：CPU 是可压缩资源，超 `limit` 只会被 CFS 限流（表现为延迟尖刺而非 OOM）；内存是不可压缩的，超 `limit` 直接被 OOMKill，而 OOM 有两套——内核 cgroup OOM 与 kubelet 的节点压力驱逐，触发者不同、日志位置也不同；`/proc` 不感知限额，容器里 `top` 看到的是宿主机总量（见 Limitations 一节）。限额参数到 cgroup v2 文件的逐项映射、以及"容器内指标 → 限额 → 宿主 cgroup → 内核"的排查链路见 [Docker 性能](/docs/CS/Container/Docker/performance.md)。

非 CPU/内存的硬件走的是另一套机制，而且正在换代：[DevicePlugin](/docs/CS/Container/k8s/DevicePlugin.md) 把 GPU 之类设备登记成**扩展资源**（`nvidia.com/gpu`），调度器只认"还剩几个"，怎么切分是节点侧黑盒；[DRA](/docs/CS/Container/k8s/DRA.md) 把它改造成**声明式 API 对象**（ResourceClaim / DeviceClass），让"我要什么属性的设备、谁能给、谁负责 prepare"变成可调度、可共享的问题——`DynamicResourceAllocation` 自 v1.34 GA，已是主线方案。二者不是替代关系中的临时状态，而是"计数模型"与"声明模型"的本质差别。

## Container Orchestration

> 容器本身没有价值，有价值的是"容器编排"

正因为如此，容器技术生态才爆发了一场关于"容器编排"的"战争"，最终以 [Kubernetes](/docs/CS/Container/k8s/K8s.md) 项目和 CNCF 社区的胜利而告终。最具代表性的编排工具，是 Docker 公司的 Compose + Swarm 组合，以及 Google 与 RedHat 共同主导的 Kubernetes 项目。三者的分界线其实是**编排的规模**：

| | Compose | Swarm（Swarm mode） | Kubernetes |
| :-- | :-- | :-- | :-- |
| 范围 | 单机多容器 | 多机集群 | 多机集群 |
| 状态放哪 | 本地 compose.yaml，没有控制面 | manager 节点用 Raft 保存期望状态 | etcd + apiserver |
| 调度与自愈 | 无调度；重启策略交给 Docker | 内建 service / replica，manager 负责重调度 | Deployment / StatefulSet 等控制器持续收敛 |
| 网络 | 默认 bridge，可自定义网络 | 内建 overlay 网络与 routing mesh | CNI（IP-per-Pod）+ Service / kube-proxy |
| 现状 | 开发、测试与单机部署常用 | 可用，但官方投入放缓、让位 K8s | 事实标准 |

三点展开看：[Compose](/docs/CS/Container/Docker/compose.md) 把一长串 `docker run` 参数沉淀成 YAML，project / service / container 三层；[Swarm](/docs/CS/Container/Docker/swarm.md) 把同一套声明推到多台主机，`docker swarm init` 就能组集群；[K8s](/docs/CS/Container/k8s/K8s.md) 把"声明期望、控制器收敛"做成了整个系统的组织原则，代价是必须先接受它的对象模型。

理解 K8s 的关键不在于记住有多少种对象，而在于接受它的组织原则：所有组件只对 apiserver 读写、谁也不直接改别人，变更被拆成"声明期望 → 控制器收敛"两半。读源码前唯一该先建立的心智模型是 [K8s 架构与四条主链路](/docs/CS/Container/k8s/Architecture.md)；集群自身的安装与版本演进则在 [kubeadm](/docs/CS/Container/k8s/kubeadm.md) 与 [升级与版本偏移](/docs/CS/Container/k8s/Upgrade.md)。

## Kubernetes Internals: Where to Read

K8s 的内部细节不在这里展开——[K8s 枢纽页](/docs/CS/Container/k8s/K8s.md) 已经按"集群长什么样 → 对象怎么表达 → 各子系统怎么配合 → 对象与节点怎么生灭"组织过一遍，源码级内容再由它下面的分册承接。按问题找入口：

| 想知道什么 | 去哪读 |
| :-- | :-- |
| 集群由哪些组件组成、谁跟谁说话 | [K8s.md → Architecture](/docs/CS/Container/k8s/K8s.md?id=architecture)、[Direction of Traffic](/docs/CS/Container/k8s/K8s.md?id=direction-of-traffic) |
| 一次 `kubectl apply` 如何落盘、调谐、调度、落地 | [四条主链路](/docs/CS/Container/k8s/Architecture.md)；入口的三条链见 [apiserver](/docs/CS/Container/k8s/apiserver.md)，读路径缓存见 [WatchCache](/docs/CS/Container/k8s/WatchCache.md)，存储分层见 [etcd](/docs/CS/Container/k8s/etcd.md) |
| 请求在入口如何被认证、授权、准入、过载保护 | [acl](/docs/CS/Container/k8s/acl.md)、[APF](/docs/CS/Container/k8s/APF.md) |
| 控制器、调度器、kubelet、kube-proxy 的源码实现 | [client-go](/docs/CS/Container/k8s/client-go.md)、[controller-manager](/docs/CS/Container/k8s/controller-manager.md)、[scheduler](/docs/CS/Container/k8s/scheduler.md)、[kubelet](/docs/CS/Container/k8s/kubelet.md)、[kube-proxy](/docs/CS/Container/k8s/kube-proxy.md) |
| 跑什么、跑在哪、跑多少 | [K8s.md → Workloads](/docs/CS/Container/k8s/K8s.md?id=workloads)、[Scheduling](/docs/CS/Container/k8s/K8s.md?id=scheduling)、[Scaling](/docs/CS/Container/k8s/K8s.md?id=scaling)；细节见 [Pod](/docs/CS/Container/k8s/Pod.md)、[Workloads](/docs/CS/Container/k8s/Workloads.md)、[scheduler](/docs/CS/Container/k8s/scheduler.md)、[Config](/docs/CS/Container/k8s/Config.md)、[Scaling](/docs/CS/Container/k8s/Scaling.md) |
| 对象与节点的生灭、驱逐与可用性 | [K8s.md → Object Lifecycle](/docs/CS/Container/k8s/K8s.md?id=object-lifecycle)、[Node Lifecycle](/docs/CS/Container/k8s/K8s.md?id=node-lifecycle)；细节见 [Deletion](/docs/CS/Container/k8s/Deletion.md)、[Eviction](/docs/CS/Container/k8s/Eviction.md)、[PDB](/docs/CS/Container/k8s/PDB.md)、[GC](/docs/CS/Container/k8s/GC.md) |
| 扩展点、交付与升级 | [K8s.md → Extensibility](/docs/CS/Container/k8s/K8s.md?id=extensibility)、[Delivery](/docs/CS/Container/k8s/K8s.md?id=delivery)；细节见 [Extension](/docs/CS/Container/k8s/Extension.md)、[Helm](/docs/CS/Container/k8s/Helm.md)、[GitOps](/docs/CS/Container/k8s/GitOps.md)、[Upgrade](/docs/CS/Container/k8s/Upgrade.md) |
| 可观测与排障 | [K8s.md → Observability and Troubleshooting](/docs/CS/Container/k8s/K8s.md?id=observability-and-troubleshooting)、[Issues](/docs/CS/Container/k8s/Issues.md)、[Events](/docs/CS/Container/k8s/Events.md)；容器日志链路见 [Docker 日志](/docs/CS/Container/Docker/logging.md) 与 [Docker CLI](/docs/CS/Container/Docker/cli.md) |
| 安全与身份 | [K8s.md → Security and Identity](/docs/CS/Container/k8s/K8s.md?id=security-and-identity)、[Identity](/docs/CS/Container/k8s/Identity.md)、[PodSecurity](/docs/CS/Container/k8s/PodSecurity.md) |
| 交付、CI 与策略引擎（K8s 之上的独立组件） | [GitOps](/docs/CS/Container/k8s/GitOps.md)、[Argo](/docs/CS/Container/k8s/Argo.md)（CD / Rollouts / Workflows）、[Tekton](/docs/CS/Container/k8s/Tekton.md)、[Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)（Gatekeeper / Kyverno / VAP） |

## Troubleshooting: Locating and Observing

排障分两步：先定位"问题落在哪一层"，再按机制或症状找入口。容器不是一个内核认得的对象，内核里只有"进程 + namespace 成员身份 + cgroup 归属"，所以第一步几乎总是**容器 ID ↔ 宿主机 PID ↔ namespace / cgroup** 之间的双向换算：容器里的 PID 1 在宿主机上往往是个普通 PID（`NSpid` 一行就能读出两套编号），反过来从 `top` 里冒出来的异常进程要靠 `/proc/PID/cgroup` 认祖归宗。

```
容器 ID ──► docker inspect / crictl inspect ──► 宿主机 PID ──► /proc/PID/{status,cgroup,ns,root,fd}
宿主机 PID ──► /proc/PID/cgroup ──► 容器 ID / Pod UID ──► 容器名
```

两条路都会失效的典型场景是镜像里没有 shell（`exec` 用不了）和 daemon 自己挂了，这时只有绕到 `/proc` 才拿得到答案。它是所有"容器内看不到、宿主机上查不明"问题的公共入口：性能问题从容器内指标走到宿主 cgroup、Pod 卡住要看它到底落在哪个 namespace、镜像反推要知道当初的启动参数。完整命令清单、K8s 侧链路（kubectl → 节点 → crictl → nsenter）与常见例外见 [容器定位](/docs/CS/Container/locate.md)。

定位之后，按四层心智模型各取入口：

| 层 | 先看什么 | 入口 |
| :-- | :-- | :-- |
| ④ 编排层 | 对象状态与 Events（Events 是 API 对象，默认只留 1 小时，不是日志） | [K8s 排障](/docs/CS/Container/k8s/Issues.md)、[Events](/docs/CS/Container/k8s/Events.md)、[可观测性](/docs/CS/Container/k8s/Observability.md) |
| ③ 运行时层 | 容器日志：应用写 stdout/stderr，由 logging driver 落到文件或远端 | [Docker 日志](/docs/CS/Container/Docker/logging.md)、[Docker CLI](/docs/CS/Container/Docker/cli.md)（`inspect` / `exec` / `logs` 速查） |
| ② 镜像层 | digest 是否与预期一致、启动参数从哪来 | [Docker 工具](/docs/CS/Container/Docker/tools.md)（dive / runlike）、[镜像](/docs/CS/Container/Docker/image.md) |
| ① 内核层 | cgroup 限额与两套 OOM、namespace 归属 | [Docker 性能](/docs/CS/Container/Docker/performance.md)、本文 Core Mechanism 一节 |

## Limitations

共享内核是容器的根本约束，由此带来一系列必须正视的局限：

**共享内核与攻击面。** 即便可以通过 Mount Namespace 单独挂载另一套发行版的根文件系统，也无法改变共享宿主内核的事实——低版本内核跑不了依赖高版本内核特性的镜像，内核漏洞也会同时暴露给所有容器，"越狱"难度比 VM 低得多。Linux 内核里还有大量资源 / 对象无法被 Namespace 化，最典型的是**时间**：容器内用 `settimeofday(2)` 修改时间会直接改掉整个宿主机的时间，这显然不符合预期。

**Windows 不是共享内核。** "在 Windows 宿主机上跑 Linux 容器"并不是容器共享了 Windows 内核：Docker Desktop / WSL2 的做法是先起一台 Linux 虚拟机，Linux 容器跑在那台 VM 里（见 [Docker Desktop 与 Windows 容器](/docs/CS/Container/Docker/desktop.md)）；Windows 原生的 process isolation 容器同样依赖 Windows 内核，跨 OS 就必须落到 VM 边界。

**Seccomp 加固的代价。** 实践中可用 seccomp 过滤容器内发起的所有 syscall 来加固，但这层过滤必然拖累性能；而且默认情况下，没人能说清该放行哪些、禁止哪些 syscall。性能与可维护性的代价，使得生产环境很少把裸 Linux 容器直接暴露到公网——相关默认与最佳实践见 [Docker 安全](/docs/CS/Container/Docker/security.md)。

**Cgroup 与 /proc 的错位。** Cgroup 对资源的限制也不完善，最常被提到的是 `/proc` 文件系统问题：在容器里执行 `top`，显示的是宿主机的 CPU / 内存而非当前容器的数据，因为 `/proc` 不知道 Cgroup 的限制存在（详见 [cgroup v1 与 v2](/docs/CS/OS/Linux/cgroup.md?id=cgroup-v1-vs-v2)，生产环境常用 lxcfs 修正）。

**Mount Namespace 的生效方式。** Mount Namespace 改变的是容器进程对文件系统"挂载点"的认知，且对视图的改变必须伴随一次 `mount` 操作才生效；在此之前，新容器会直接继承宿主机的各挂载点。

## Security and Hardening

容器的攻击面按"边界画在哪"分四层，每一层有各自独立的抓手，缺任一层都谈不上加固：

- **内核层（单个容器）**：capabilities 最小化（默认 drop 再按需 add）、非 root 运行并启用 User Namespace、seccomp 默认 profile 收紧 syscall、LSM（AppArmor / SELinux）补强制访问控制；代价与取舍见上一节与 [Docker 安全](/docs/CS/Container/Docker/security.md)、[rootless](/docs/CS/Container/Docker/rootless.md)。
- **编排层（集群与命名空间）**：[Pod Security Standards](/docs/CS/Container/k8s/PodSecurity.md) 的 Privileged / Baseline / Restricted 三档，由 Pod Security Admission 在命名空间粒度强制，它是 v1.25 移除的 PSP 的正统替代；[NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md) 收敛东西向流量，但"只加白不加黑"且是否生效取决于 CNI 实现，写了不生效也不会报错。
- **身份层（谁能调 API）**：三套彼此独立的信任根要分清——控制面与节点的 x509 证书（集群 CA 签发，70%~90% 生命周期自动轮换）、Pod 的 ServiceAccount token（apiserver 内部签发校验）、以及外部客户端凭据；v1.37 起 Pod 证书更是一路 GA，工作负载可直接申请 x509 证书挂进容器。签发者、载体与轮换节奏的对照见 [身份与证书](/docs/CS/Container/k8s/Identity.md)。
- **供应链层（跑的是不是构建的那个）**：签名（cosign / sigstore）、SLSA provenance、SBOM 与 digest 固定，最后落到准入侧校验（例如 Kyverno 或 sigstore policy-controller 拒绝未签名或 digest 不符的镜像）。绑定 digest 而不是 tag，是这一层所有手段的前提；完整链路见 [供应链安全](/docs/CS/Container/SupplyChain.md)。
- **运行时层（跑起来之后在干什么）**：[Falco](/docs/CS/Container/RuntimeSecurity.md) 与 [Tetragon](/docs/CS/Container/RuntimeSecurity.md) 在节点上以 eBPF 看系统调用做检测/阻断，kube-bench 与 Kubescape 做基线扫描；准入侧把规则写成策略引擎（Gatekeeper / Kyverno / 内置 VAP）的见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。三层（来源可信 → 准入合规 → 运行时检测）各自独立，缺一层都留缺口。

## Adjacent Container Ecosystem

Docker 与 Kubernetes 是这片子树的两根主干，但生产里真正把容器跑起来，还会碰到四类"主干之外"的组件。它们各有专题页，这里只交代与主干的关系：

- **网络数据面走 eBPF 的路线**：[Cilium](/docs/CS/Container/Cilium/Cilium.md) 把 CNI、kube-proxy 替代、身份策略、Gateway API 与 Hubble 观测合进一套 BPF 程序；与 Flannel/Calico 的定位差异先看 [CNI](/docs/CS/Container/k8s/CNI.md)。
- **不用 daemon 的运行时与镜像工具链**：[Podman](/docs/CS/Container/Podman/Podman.md) 把 Docker 的常驻 daemon 换成"一次性命令 + 每容器一个 conmon"，默认 rootless，原生支持 Pod 与 Kubernetes YAML；它与 [Docker](/docs/CS/Container/Docker/Docker.md) 的兼容边界在那一篇。
- **隔离强度升级**：当多租户、不可信代码或 AI agent 沙箱需要比 runc 更强的边界时，转向 [gVisor / Kata / Firecracker](/docs/CS/Container/Sandboxes.md)，经由 RuntimeClass 接入 Kubernetes。
- **镜像仓库与供应链**：裸 registry 之外的生产仓库见 [Harbor](/docs/CS/Container/Harbor.md)；构建 → SBOM → 签名 → 仓库 → 准入验签的完整事实链见 [供应链安全](/docs/CS/Container/SupplyChain.md)，准入引擎对比见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)；运行时检测见 [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)；交付与 CI 侧见 [Argo](/docs/CS/Container/k8s/Argo.md) 与 [Tekton](/docs/CS/Container/k8s/Tekton.md)。

## How to Read This Subtree

这片子树分两层：本页是概念枢纽，下面挂 [Docker 子树](/docs/CS/Container/Docker/Docker.md)（枢纽 + 运行时/镜像/存储/网络/日志 + Dockerfile/BuildKit/Buildx/Registry 构建链 + 安全/性能/生命周期/rootless/Desktop 与 Windows 容器 + Compose/Swarm/CLI/工具）与 [Kubernetes 子树](/docs/CS/Container/k8s/K8s.md)（枢纽 + 四条主链路与组件、控制器与机制、配置与安全、弹性与交付、运维与运行时），另有 [Cilium](/docs/CS/Container/Cilium/Cilium.md) 与 [Podman](/docs/CS/Container/Podman/Podman.md) 两个独立子树、[Harbor](/docs/CS/Container/Harbor.md) / [供应链安全](/docs/CS/Container/SupplyChain.md) / [沙箱运行时](/docs/CS/Container/Sandboxes.md) / [Runtime Security](/docs/CS/Container/RuntimeSecurity.md) 单页专题和 [容器定位](/docs/CS/Container/locate.md) 一篇跨两端；逐篇一句话题目的目录在 [容器知识地图](/docs/CS/Container/README.md)。

- **最小必读链**：Mental Model → Core Mechanism → Filesystem → Image, Distribution, and Build → Runtime Landscape → Networking → Storage → Lifecycle → Resource Model → Orchestration → K8s 枢纽页。读完这条链，再挑子树分册深挖。
- **写代码前先看的那两篇**：Docker 侧的 [Dockerfile](/docs/CS/Container/Docker/Dockerfile.md) 与 K8s 侧的 [Pod](/docs/CS/Container/k8s/Pod.md)——前者决定镜像里有什么，后者决定运行时的形状。
- **偏薄、只当入口用**：`Helm`、`DevicePlugin`、`CRI-O`、`kubectl`、`PodSecurity` 等篇目篇幅明显偏短，够导航不够做源码级判断；要引用它们的结论，先核对对应上游源码或回到枢纽页的指针表找更厚的分册。
- **仍未闭合的缺口**：Buildah 独立分册（skopeo / crane / trivy / hadolint 等工具链已在 [Docker 工具](/docs/CS/Container/Docker/tools.md) 覆盖）、以及停在 v1.36.4 的 k8s 分册（清单见 Known Drift）；生态专题页目前是文档级基线，要升级为源码级需先检出各项目对应 tag。Windows 容器侧已由 [Docker Desktop 与 Windows 容器](/docs/CS/Container/Docker/desktop.md) 覆盖 Engine 的 Windows 源码路径；Docker Desktop 本身闭源，其 VMM / WSL 集成部分只能到官方文档级。

## Links

- [Docker](/docs/CS/Container/Docker/Docker.md)
- [Kubernetes](/docs/CS/Container/k8s/K8s.md)
- [容器知识地图](/docs/CS/Container/README.md)
- [容器定位](/docs/CS/Container/locate.md)
- [Namespace](/docs/CS/OS/Linux/namespace.md)
- [Cgroup](/docs/CS/OS/Linux/cgroup.md)

## References

1. [Open Container Initiative](https://opencontainers.org/)
2. [Kubernetes Documentation](https://kubernetes.io/docs/)
3. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
4. [containerd](https://containerd.io/)
5. [OCI Image Specification](https://github.com/opencontainers/image-spec)
6. [不敢把数据库运行在 K8s 上？容器化对数据库性能有影响吗？](https://www.infoq.cn/article/sh2tjyw1dki4zqpakujj)