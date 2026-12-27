## Introduction

[Kubernetes](https://kubernetes.io/)（简称 K8s）是 Google 开源、现由 CNCF 托管的容器编排系统，用来自动化部署、扩缩容和管理[容器化](/docs/CS/Container/Container.md)应用。它脱胎于 Google 内部的 [Borg](/docs/CS/Distributed/Borg.md) 与 Omega，Pod、调度器、声明式 API 这些设计基本是从那里搬过来的。

单看功能表，它和别的编排器差得不多：Docker Swarm、Apache Mesos、HashiCorp Nomad、Rancher 都能调度容器、都能扩缩容。差别在模型。K8s 里所有组件只跟 apiserver 打交道，谁也不直接改别人；一次变更被拆成两半，写入者只负责说出期望状态，收敛交给一组反复对账的控制器。Mesos 也有调度器和持久化层（它用 Zookeeper，K8s 用 etcd），但 Mesos 的思路是把资源分给框架去跑，K8s 的思路是让对象自己爬回期望状态。这个差别能解释后面几乎所有细节：为什么删除总比创建慢，为什么控制器崩了不要紧，为什么丢一个事件不会让集群跑偏。

本页按"集群长什么样 → 怎么装 → 对象怎么表达 → Pod 怎么跑 → 各子系统怎么配合 → 对象和节点怎么生灭 → 它不管什么"的顺序走，需要源码级细节的地方给出分册链接。

> [!NOTE]
> 版本基线：本页描述以 K8s v1.37 的行为为准，涉及源码的篇目多数已对齐 v1.37.2（commit `91c32c2b`）；[Architecture](/docs/CS/Container/k8s/Architecture.md)、[Extension](/docs/CS/Container/k8s/Extension.md)、[net](/docs/CS/Container/k8s/net.md)、[Observability](/docs/CS/Container/k8s/Observability.md) 四篇仍锚在 v1.36.4，跨版本差异由各篇自己标注。完整基线表与待回核清单以 [Source Baseline](/docs/CS/Container/Container.md?id=source-baseline) 与 Known Drift 两节为准。

## Reading Path

同一份内容有三种读法，取决于你带着什么问题进来：

- **想弄懂它为什么长这样**：Architecture 一节先建立"一个存储加一圈客户端"的模型，再看 API and Resource Model 明白对象怎么表达，然后进 [四条主链路](/docs/CS/Container/k8s/Architecture.md) 走一遍写请求、调谐、调度、落地。要读源码就从 [apiserver](/docs/CS/Container/k8s/apiserver.md) 和 [client-go](/docs/CS/Container/k8s/client-go.md) 入手，这两处是其余组件的公共底座。
- **要把集群装起来并跑上应用**：Installing a Cluster → Pod → Workloads → Networking → Storage 是一条完整链路，命令层看 [kubectl](/docs/CS/Container/k8s/kubectl.md) 与 [kubeadm](/docs/CS/Container/k8s/kubeadm.md)。
- **接手一个已经在跑的集群**：先看 Compute Resources and QoS 和 Object Lifecycle，知道什么情况下 Pod 会被杀掉；再看 Node Lifecycle，知道节点会怎么坏、怎么退。具体的症状按 [Issues](/docs/CS/Container/k8s/Issues.md) 反查，顺序始终是 Events → 容器日志 → 组件日志。

## Architecture

K8s 分控制平面（Control Plane）和工作节点（Worker Node）。这个分法讲的是机器怎么摆，不是权责怎么划。真正的分界线在状态上：整个集群只有 [etcd](/docs/CS/Framework/etcd/etcd.md) 里那一份事实，其余进程要么读它要么改它，杀掉重建都不丢数据。

![集群形状：一个存储、一个入口、一圈客户端](img/k8s-cluster-shape.svg)

图读法：上下两块是两类机器。中间那张卡是唯一入口，其余卡片都指着它；etcd 在最左，只有 apiserver 能碰。跨过两块面板的只有一根出站实线和一根反向虚线。图里省掉了 kubectl、Operator、CI 这些调用方，它们和 kube-proxy 属于同一类，都是 apiserver 的客户端。

控制面和节点上各跑什么，一张表过完：

| 层 | 组件 | 干什么 | 状态 | 多副本时 |
| :--- | :--- | :--- | :--- | :--- |
| 存储 | etcd | 唯一事实来源，分配 resourceVersion | 有，Raft 强一致 | 3 节点起步，生产 5 个 |
| 入口 | kube-apiserver | 认证鉴权、准入、写存储、广播变化 | 无 | 2~3 副本挂在 LB 后面 |
| 决策 | kube-scheduler | 只写一个 `nodeName` 字段 | 无 | Lease 选主，单活 |
| 决策 | controller-manager | 节点生命周期、副本数、Endpoint、配额等回路 | 无 | Lease 选主，单活 |
| 执行 | kubelet | 把 Pod 落到本机，回写节点与 Pod 状态 | 有本地状态 | 每节点一个 |
| 执行 | kube-proxy | watch Service、EndpointSlice，写内核规则 | 无，内核才是实际状态 | 每节点一个 |
| 执行 | 容器运行时 | 真正创建容器 | 有本地状态 | 每节点一个 |

### Control Plane

etcd 用 Raft 选出一个写者，多数派落盘才算写成功，所以副本数只能是 3、5 这类奇数。[kubeadm](/docs/CS/Container/k8s/kubeadm.md) 默认把它和控制面组件放在同一批机器上（stacked etcd），规模大了才拆成 external etcd 单独运维。K8s 的所有对象都挂在 `/registry` 前缀下，`etcdctl` 看到的就是这个布局。

[apiserver](/docs/CS/Container/k8s/apiserver.md) 是唯一写入口，也是唯一读 etcd 的进程。它几乎不执行领域逻辑，只做三件事：认证鉴权、把声明一致地写进存储、把变化广播给关心它的人。外面看是一个进程，里面是三层 server 委托链（Aggregator → KubeAPIServer → APIExtension），每层各跑一遍完整的 filter chain，匹配不到路由就往下抛，CRD 请求最后在 apiextensions 那层被吃掉。因为无状态，加副本挂 LB 是常规操作；代价是进程内的锁保护不了别的副本，并发正确性只能下推给 etcd 的乐观 CAS，冲突就是 409，客户端重试。

[scheduler](/docs/CS/Container/k8s/scheduler.md) 和 [controller-manager](/docs/CS/Container/k8s/controller-manager.md) 都是决策者，多副本同时跑、靠 Lease 选主，只有一个在改东西。scheduler 的职责窄到只写一个 `nodeName`，单线程主循环是它的瓶颈，所有优化都围绕"让这一趟尽早结束"展开；controller-manager 里塞着一堆互不相干的回路，共享一个进程，各有各的队列。

apiserver 和 etcd 之间还夹着一层 watch cache。它把 N 个订阅者收敛成每个资源类型一条到 etcd 的 watch，否则一个中等集群里上万个 informer 几秒就能把 etcd 打垮。缓存怎么和 resourceVersion 配合、`410 Gone` 与 `504` 分别从哪来，见 [WatchCache](/docs/CS/Container/k8s/WatchCache.md)。

### Worker Node

[kubelet](/docs/CS/Container/k8s/kubelet.md) 是数据面唯一的入口。它从 apiserver、静态文件、HTTP 三个来源收 Pod 期望状态，在本机收敛，再把节点与 Pod 状态回写。它内部不止一个循环：status manager、probe manager、eviction manager、volume manager 各自独立跑，写的是本地状态和节点 status 子资源，不碰 etcd。还有两条完全绕开 apiserver 的本地链路，镜像 GC 和节点压力驱逐，"对象还在但容器没了"这类现象就出在那儿。

[kube-proxy](/docs/CS/Container/k8s/kube-proxy.md) 名字里带 proxy，却不转发任何流量。它独立 watch Service 与 EndpointSlice，把"一组 Pod 一个虚拟 IP"翻译成 iptables / IPVS / nftables 规则，转发全在内核里发生。它不受 kubelet 指挥，是 apiserver 的另一个平级客户端。

容器运行时负责真正创建容器。主流是 [containerd](/docs/CS/Container/k8s/containerd.md)（Docker 底下也是它），它不属于 K8s 组件，通过 CRI 被 kubelet 调用；轻一点的另一条路线是 [CRI-O](/docs/CS/Container/k8s/CRI-O.md)。

### Direction of Traffic

所有连接都是出站的。kubelet、kube-proxy、scheduler、controller-manager、[kubectl](/docs/CS/Container/k8s/kubectl.md) 全是 apiserver 的客户端，节点上没有任何进程等着被控制面拨号。唯一反向的是流式请求：`kubectl exec`、`logs -f`、`port-forward` 由 apiserver 拨到 kubelet 的 10250，所以节点防火墙通常只需放行这一条入站。连这条也不想暴露，可以让 apiserver 的出站走 egress selector 代理。

这些客户端在 Go 里是同一套东西。scheduler、controller-manager、kubelet 都跑在 [client-go](/docs/CS/Container/k8s/client-go.md) 上，区别只在挑哪种客户端，RESTClient、ClientSet、DynamicClient、DiscoveryClient 各有各的泛化程度。

这一节讲的是静态形状。这些东西跑起来是四条链路：写请求到账、控制回路、调度决策、kubelet 落地，外加贯穿全局的 ResourceVersion、OwnerReference、水平触发三个契约，完整拆解见 [K8s 架构与四条主链路](/docs/CS/Container/k8s/Architecture.md)。

## Installing a Cluster

前置条件先备齐：关 swap、设 `vm.swappiness`，再装组件。生产环境推荐用 [kubeadm](/docs/CS/Container/k8s/kubeadm.md) 引导集群。

```shell
swapoff -a

# 追加 vm.swappiness = 0
sudo vim /etc/sysctl.d/k8s.conf
sudo sysctl -p /etc/sysctl.d/k8s.conf
```

官方安装工具清单见 [Install Tools](https://kubernetes.io/docs/tasks/tools/)。

> Windows 上的 WSL 和虚拟机都不适用：`minikube start` 会因"不支持双重虚拟化"报错。minikube 依赖 Docker，装之前先确认镜像能拉（`minikube status` 看状态）。

在容器里跑 kubelet 至今没有好办法，也不推荐把 K8s 自己容器化部署。[kubeadm](/docs/CS/Container/k8s/kubeadm.md) 是妥协方案：kubelet 直接跑在宿主机上，其余组件放容器里。

### kubeadm, kubelet and kubectl

所有机器上装这三个包：

- **kubeadm**：引导集群的命令。
- **kubelet**：每台机器上的节点代理，负责启动 Pod 与容器。
- **kubectl**：与集群交互的命令行工具。

<!-- tabs:start -->

##### **CentOS**

```shell
# 将 SELinux 设为 permissive 模式（相当于关闭它）
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

# 覆盖 /etc/yum.repos.d/kubernetes.repo 中已有的配置
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
exclude=kube*
EOF

# 仅 CentOS7 需要
cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system

sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
sudo systemctl enable --now kubelet
```

##### **Ubuntu**

```shell
sudo apt-get update
# apt-transport-https 可能是一个空包，若是可直接跳过
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# 覆盖 /etc/apt/sources.list.d/kubernetes.list 中已有的配置
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

##### **Mac**

Mac 下通常使用 Docker Desktop 自带的 K8s。

若遇到 Kubernetes 一直处于 starting 的情况，可参考：

> [`Docker Desktop for Mac` 开启并使用 `Kubernetes`](https://github.com/maguowei/k8s-docker-desktop-for-mac?tab=readme-ov-file#docker-desktop-for-mac-%E5%BC%80%E5%90%AF%E5%B9%B6%E4%BD%BF%E7%94%A8-kubernetes)

<!-- tabs:end -->

装完只是开始，版本偏移是长期要守的规则：控制面先升、kubelet 只能比 apiserver 旧、不能跨小版本直接跳。三条规则为何成立、升级顺序怎么排、etcd 快照什么时候打，见 [升级与版本偏移](/docs/CS/Container/k8s/Upgrade.md)。

### Build

早期 K8s 支持 Bazel 构建。Bazel 产出的二进制维护成本高，而 Go 自己缓存中间编译结果已经能实现类似的增量效果，于是 K8s 在 1.21 把 Bazel 移除了。

<!-- tabs:start -->

##### **Local Env**

```shell
make all

# 单独构建某个组件
make WHAT=cmd/kubectl
```

构建函数入口为 `kube::golang::build_binaries`。

##### **Container Env**

```shell
# 构建当前平台
make quick-release
```

报错 `Device not configured template parsing error: template: :1:19: executing "" at <.NetworkSettings.IPAddress>: map has no entry for key "IPAddress"` 时，编辑 `build/common.sh`，找到 `NetworkSettings.IPAddress` 所在行，将其整行替换为：

```shell
container_ip="127.0.0.1"
```

<!-- tabs:end -->

## API and Resource Model

说 K8s 是"以 API 为核心"的基础设施，不是修辞。Pod、Service、ConfigMap、你自己注册的 CRD，全都是 API 对象，读写都走 apiserver 的 REST 接口，没有第二条路。源码里这些资源由 `APIGroup`、`APIVersions`、`APIResource` 三个结构承载，`kubectl api-versions -v 10` 能把版本和 HTTP 请求一起打出来。

### Group Version Resource

光有"资源"这个概念不够用，K8s 又把资源分组、再版本化，形成 Group / Version / Resource 三级：一个集群可以有多个 Group，每个 Group 有多个 Version，每个 Version 有多个 Resource，部分 Resource 还带自己的 SubResource。写 Deployment 时 `apiVersion: apps/v1` 里的 `apps` 是 Group，`v1` 是 Version。

对外和对内用的是两套版本。**外部版本**（External Version）面向用户，就是 YAML 里写的那个；**内部版本**（Internal Version）不暴露，只在 apiserver 进程内部流转，跨版本转换都在那里做。

```go
type GroupVersionKind struct {
	Group   string
	Version string
	Kind    string
}

type GroupVersionResource struct {
	Group    string
	Version  string
	Resource string
}
```

### Kind and Scheme

每种资源类型的具体表示叫 **Kind**（也叫 Object Scheme），分 Object / List / Simple 三类。Scheme 负责的事情比名字听起来多：序列化与反序列化、把 Group/Version/Kind 注册到 Go 结构体、以及不同版本结构体之间的转换映射。内外版本能共存、API 能随时间演化，靠的就是它。Scheme、NewScheme 的实现与转换逻辑见 [资源模型 Resource](/docs/CS/Container/k8s/Resource.md)。

资源在源码里的落点：

- 内部定义：有组在 `pkg/apis/<group>/`，无组在 `pkg/apis/core/types.go`
- 外部版本：有组在 `staging/src/k8s.io/api/<group>/<version>/<resource file>`，无组在 `staging/src/k8s.io/api/core/v1`
- 资源操作方法接口：`staging/src/k8s.io/apiserver/pkg/registry/rest/rest.go`
- 资源操作方法实现：`staging/src/k8s.io/apiserver/pkg/registry/generic/registry/store.go`
- 控制器定义：`kubernetes/pkg/controller/`

### Source Layout

按 Standard Go Project Layout 看 Kubernetes 的工程布局：

| 目录 | 说明 |
| --- | --- |
| cmd | 可执行文件入口 |
| pkg | 核心库代码 |
| staging | 核心库暂存目录，该目录下的核心包多以软链接的方式链接到 `vendor/k8s.io` 目录 |
| vendor / api / build / test / docs / hack / third_party / plugin / translations / CHANGELOG | 其余标准目录（从略） |

各组件的 `main` 入口结构风格高度一致，读懂一个就能猜到其余的写法。

## Pod

Pod 是 K8s 的最小调度单元，但它在内核里不存在。它是一组共享了部分资源的容器的逻辑集合，K8s 真正摆弄的仍然是宿主机上的 namespace 与 cgroup，没有一道名为 Pod 的隔离边界。同一个 Pod 内的容器共享 Network Namespace，也可以声明共享 Volume。

pause（infra）容器是这套假设的地基：它是 Pod 里第一个被创建的容器，业务容器通过 join 它的 Network Namespace 与之关联，所以 Pod 里所有容器看见的是同一张网卡、同一个 localhost。v1.37 有一处变化值得知道：pause 镜像不再由 kubelet 的 `--pod-infra-container-image` 指定，选择权交给了运行时的 CRI 配置（containerd 里是 `sandbox_image`），换 kubelet 不再连带换沙箱镜像。

两种常见用法：

- **Init 容器 + 普通容器**。WAR 包放 Init Container、Tomcat 放普通容器，二者同属一个 Pod。这样改 WAR 不用重做镜像，也不必为了共享文件去维护一套分布式存储。
- **sidecar**。应用把日志写到 `/var/log`，同 Pod 的 sidecar 挂同一个 Volume，持续把日志转发出去。

凡是调度、网络、存储、安全相关的属性，基本都是 Pod 级的；凡是与 Linux Namespace 相关的属性，也一定是 Pod 级的。这些属性描述的是"机器"这个整体，不是里面跑的那个程序。这也是为什么 K8s 不理会"一个容器一个进程"的教条：它假装 Pod 是一台小机器，机器上跑几个进程当然可以。

Pod 里主要放三类容器：Init 容器、普通容器、临时容器（Ephemeral Containers），分别对应 `InitContainers`、`Containers`、`EphemeralContainers`。PodSpec 的完整字段、生命周期状态（包括 kubelet 算出来的 phase 与真正决定可用性的 Conditions）、三种探针、QoS 分级、优雅终止，以及 kubelet 侧 `syncPod` 的调谐流程，都在 [Pod](/docs/CS/Container/k8s/Pod.md) 里展开；探针本身的实现单独成篇，见 [Probe](/docs/CS/Container/k8s/Probe.md)。

Pod 的行为还受两块与业务代码无关的字段支配：配置注入，由 [ConfigMap / Secret](/docs/CS/Container/k8s/Config.md) 把配置从镜像里摘出来（注意 Secret 默认只是 base64，不是加密）；资源声明，见下一节。

## Workloads

"怎么跑应用"这个问题，K8s 交给五个控制器回答。它们各自对 Pod 的身份、顺序和生命周期做了不同假设：Deployment 以 ReplicaSet 为版本单位做滚动替换，副本是可互换的；StatefulSet 直接管 Pod 与 PVC，保证稳定序号和 DNS，副本是有身份的；DaemonSet 绕过调度器，每个合格节点放一个；Job 管"成功 N 次"；CronJob 只是按 cron 表达式生成 Job 的薄壳。

会用和懂之间隔着的就是三件事。一是默认值：`replicas=1`、`maxSurge`/`maxUnavailable` 各 25%、`backoffLimit=6`、`progressDeadlineSeconds=600`。二是滚动更新的算式：`maxSurge` 向上取整、`maxUnavailable` 向下取整，两者都算成 0 时 `maxUnavailable` 会被抬到 1。三是超时不会自动回滚：`progressDeadline` 到点只把失败写进 condition，回滚得自己动手。

逐条源码核对见 [工作负载控制器](/docs/CS/Container/k8s/Workloads.md)，ReplicaSet 与 Job 的调谐骨架另见 [ReplicaSetController](/docs/CS/Container/k8s/ReplicaSetController.md)、[jobController](/docs/CS/Container/k8s/jobController.md)。副本数怎么扛住节点维护这类主动驱逐，是另一个话题，靠 [PDB](/docs/CS/Container/k8s/PDB.md) 约束，不是靠控制器。

## Scheduling

kube-scheduler 的职责窄到只有一句：给还没绑定的 Pod 挑一个 nodeName。它不管上层业务，也不管 Pod 起来之后能不能正常服务。

网上还在流传"先 predicates 预选、再 priorities 优选"的说法，那是 1.15 之前的事。从 1.15 起调度算法改成了 **Scheduling Framework**，预选优选被拆成 PreFilter / Filter / PostFilter / PreScore / Score 等一串有序的扩展点，插件可以在任意阶段增删，抢占和提名也走同一套框架。今天读源码应该从框架入手，按两阶段去理解会处处对不上。

Pod 卡在 Pending 时，找的是哪个 Filter 插件返回了 Unschedulable：资源不够、亲和性不满足、污点未容忍、PVC 没绑定，都会在这里留下拒绝理由。调度队列、缓存快照、绑定流程、抢占的完整拆解见 [scheduler](/docs/CS/Container/k8s/scheduler.md)。

## Compute Resources and QoS

资源管理就两个声明：`requests` 决定调度时给你留多少，`limits` 交给 [Cgroup](/docs/CS/OS/Linux/cgroup.md) 强制执行。这两个值是否相等，顺手决定了 Guaranteed / Burstable / BestEffort 三档 QoS，而 QoS 档位是内核 OOM killer 挑 victim 的依据（通过 `oom_score_adj`）。细节见 [Pod 资源与 QoS](/docs/CS/Container/k8s/Pod.md?id=resources-and-qos)。

这里有个常被混为一谈的地方：kubelet 的节点压力驱逐排序并不看 QoS，它按"是否超过 request → priority → 绝对用量"排序。内核 OOM 与 kubelet 驱逐是两套机制，触发者、执行者、日志位置都不同，节点侧的预留与阈值见 [驱逐](/docs/CS/Container/k8s/Eviction.md)。

CPU 和内存之外的硬件走另一套模型。GPU 这类设备由 [DevicePlugin](/docs/CS/Container/k8s/DevicePlugin.md) 登记成扩展资源（`nvidia.com/gpu`），调度器只认"还剩几个"，怎么切分是节点侧的黑盒；[DRA](/docs/CS/Container/k8s/DRA.md) 把它换成声明式对象，Pod 可以写"我要什么属性的设备"，自 1.34 GA 后已是主线方案。

## Networking

K8s 网络模型只有一条假设：每个 Pod 一个独立 IP，所有 Pod 处在同一个扁平、可直接互通的空间里。实现上这条假设被切成两段，权力也分了两次。

Pod 建网的权力在容器运行时。kubelet 只发 CRI 的 `RunPodSandbox`，CNI 插件由 containerd / CRI-O 去调，v1.36 起 kubelet 代码树里只剩 DNS 相关逻辑，`/etc/hosts` 也由它负责。所以"Pod 网络不通报 CNI"是对的，"报 kubelet 网络插件"就找错地方了。[CNI](/docs/CS/Container/k8s/CNI.md) 讲插件标准与 Flannel / Calico / Cilium 的取舍，[Pod 网络](/docs/CS/Container/k8s/net.md) 讲从 API 对象到 veth 的完整过程。

Service 的实现权在 kube-proxy。它把 Service 与 EndpointSlice 翻译成 iptables / IPVS / nftables 规则，自己不碰任何报文；v1.36 的默认模式仍是 iptables，nftables 虽然 1.33 就 GA 了，把它设成默认是另一个 KEP，1.37 才起步。虚拟 IP 怎么变成内核规则、报文怎么命中规则再被 DNAT、conntrack 怎么把无状态规则变成有状态，见 [K8s 网络](/docs/CS/Container/k8s/net.md)；[Service](/docs/CS/Container/k8s/Service.md) 讲服务发现与四种类型。

南北向的七层入口在换代。Ingress 的能力边界靠 annotation 撑，基础设施路由与应用路由挤在同一个对象里；[Gateway API](/docs/CS/Container/k8s/Gateway_API.md) 把 Gateway（平台侧）与 Route（应用侧）按角色拆开，路由语义可移植。2026 年 3 月 ingress-nginx 终止维护之后，官方给出的迁移方向就是它。旧模型怎么用、灰度怎么写，见 [Ingress](/docs/CS/Container/k8s/Ingress.md)。

东西向的管控是另一个维度。[NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md) 只是声明，能不能生效取决于 CNI 实现，写了不生效也不报错；再往上做流量治理、mTLS 与遥测，就进入 [服务网格](/docs/CS/Container/k8s/ServiceMesh.md) 的地盘，代价是每个 Pod 多一个容器和一层网络栈。

## Storage

存储分两层抽象。**Volume** 是 Pod 级的，随 Pod 生灭（emptyDir）或独立于 Pod 存在（hostPath、PV）；**PV / PVC / StorageClass** 是声明式的供给：用户只声明"要多大、什么访问模式"，StorageClass 触发动态供给建出 PV，把"怎么用"和"谁提供"解耦。

从一个 PVC 到容器里的一个目录，要穿过四个执行体：PV controller、AttachDetach controller、kubelet 的 VolumeManager、kuberuntime。中间的交接不走 RPC，全靠 etcd 里的对象（PVC annotation、VolumeAttachment、Node.Status）互相 watch 接力。这么设计的代价是 Pod 拿到卷总要等往返，好处是四方彻底解耦，任何一方重启都不影响别人接着干。三段链路见 [持久化存储](/docs/CS/Container/k8s/Storage.md)。

集群状态自身的持久化是另一回事：所有 API 对象怎么分层落进 etcd、watch 怎么工作，见 [etcd](/docs/CS/Container/k8s/etcd.md)。

## Scaling

手动扩缩容就是 `kubectl scale`。自动的三层各管一段：HPA 按 `期望副本数 = ceil(当前副本数 × 当前平均利用率 / 目标利用率)` 算副本数，带冷却期和抖动抑制；VPA 调 requests / limits；Cluster Autoscaler 加减节点。它们是串联而非并列的关系：HPA 要副本，副本要节点，最后才轮到 CA 去要机器。公式里的每个参数、指标类型与常见坑见 [扩缩容与 HPA](/docs/CS/Container/k8s/Scaling.md)。

## Object Lifecycle

创建是一条链路，删除不是。`DELETE` 只做第一件事：给对象打上 `metadata.deletionTimestamp`，后面由 apiserver、garbage collector、kubelet 三方接力，最后一个摘掉 finalizer 的组件才让对象真正从 etcd 里消失。所以"删比建慢"不是性能问题，而是协议形状的问题。一个 Pod 卡在 `Terminating`，可能卡在三段里的任意一段：finalizer 没清干净、`foregroundDeletion` 还在等 GC 删依赖、kubelet 还在停容器。三个卡点各自对应什么症状，见 [删除与级联](/docs/CS/Container/k8s/Deletion.md)。

级联同样不是一棵硬编码的树。对象之间用 `metadata.ownerReferences` 声明所有权，GC 在删除那一刻按当时的引用关系现算一遍，所以同一个 Deployment 在不同时刻删，展开的树可以不一样。所以卡住时先查的是 finalizer 和 ownerReferences，翻 apiserver 日志没有用。

"被驱逐"是三条互不相干的路径，混着谈是排障时最常见的误判：污点驱逐由 controller-manager 里的 nodelifecycle 控制器执行，节点压力驱逐由 kubelet 在本地执行且不经过 apiserver，只有第三条 Eviction API（`kubectl drain`、descheduler 用的那个）带 PDB 检查。PDB 只挡第三条，所以"配了 PDB 还是被删"多半是前两条干的，机制见 [驱逐](/docs/CS/Container/k8s/Eviction.md)，闸门本身在 [PDB](/docs/CS/Container/k8s/PDB.md)。

还有一个容易误信的兜底：PodGC 确实会回收卡住的 Terminating Pod，但只对带 out-of-service 污点且 NotReady 的节点生效（`gcTerminating`），普通节点上挂着的它不管。另外名字里都叫 GC 的两套机制也不相干：一套回收容器与镜像（kubelet 本地），一套回收 API 对象（controller-manager 的级联删除），前者见 [节点侧 GC](/docs/CS/Container/k8s/GC.md)。

## Node Lifecycle

节点上线时自己还没有任何凭据：先用 bootstrap token 换一张 CSR，审批通过后拿到 kubelet 的客户端证书，之后在证书生命周期的 70%~90% 处自动轮换。三套信任根（组件证书、ServiceAccount token、Pod 证书）的分工见 Security and Identity。

之后是心跳。kubelet 每 10s 续一次 Node Lease，租期 40s；而判断节点失联用的是 `nodeMonitorGracePeriod`，默认 **50s**，不是常被引用的 40s。这个值不是随手取的，它必须大于 HTTP2 ping 的 30s 加读空闲的 15s，否则一条"慢但活着"的连接会被误判成死节点。

节点被判成 NotReady 之后，nodelifecycle 控制器给它打上 `node.kubernetes.io/not-ready` 或 `unreachable` 的 `NoExecute` 污点，而 Pod 默认带着 `tolerationSeconds=300`。所以从节点掉线到控制面开始删 Pod，中间还有五分钟。如果是网络分区而不是宕机，旧 Pod 这时候可能还在跑，双写风险就出在这个窗口里。

维护动作分两级：`cordon` 只把节点标成 unschedulable，挡住新 Pod，存量不动；`drain` 才是真的赶人，而且走 Eviction API，会被 PDB 拦。退役是 `kubectl delete node`，Node 对象一没，挂在上面的 Pod 就成了孤儿，由 PodGC 的 `gcOrphaned` 收走，隔离期 40s，不用等那台机器回来。版本上只有一条硬规则：kubelet 不能比 apiserver 新，也不能跨小版本跳，顺序与 etcd 快照的时机见 [升级与版本偏移](/docs/CS/Container/k8s/Upgrade.md)。

## Extensibility

K8s 的内建对象总有不够用的一天，所以它把扩展点也做成了 API。四类扩展复杂度依次上升：CRD 在不改 apiserver 的前提下注册新类型，只是多了个 GVK 与存储；Controller / Operator 在此之上加调谐逻辑，得自己起进程；聚合 apiserver 提供完整的 REST 能力（含子资源、watch、protobuf）；准入 Webhook 守在写入路径上做校验或改写。

准入这一层近年往进程内搬了不少。ValidatingAdmissionPolicy 从 1.30 起 GA，1.36 时 feature gate 已经移除，属于无条件可用；MutatingAdmissionPolicy 在 1.36 GA 并默认开启，把"补默认值、加标签"这类简单 mutation 从 webhook 服务搬回 apiserver，少一个故障点。扩展点也会自伤：`failurePolicy: Fail` 的 webhook 挂掉会直接卡住写请求，这类事故比想象中常见。四类扩展的分工与失败模式见 [扩展机制](/docs/CS/Container/k8s/Extension.md)；把准入写成策略的四种做法（PSA、VAP/MAP、OPA Gatekeeper、Kyverno）与选型见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。

## Security and Identity

每个请求进 apiserver 都要过三道关卡：认证确认你是谁，授权确认你能做什么，准入再看一眼对象合不合规，任何一道失败就拒绝。三道关卡都在 apiserver 内部，顺序与实现见 [acl](/docs/CS/Container/k8s/acl.md)。

身份有三套，各有各的签发者和生命周期，混在一起谈是最常见的混乱来源。组件与节点用 x509 客户端证书，信任根是集群 CA；工作负载用 ServiceAccount JWT，签发和校验都在 apiserver 内部，跟集群 CA 没有关系；v1.37 起 Pod 证书 GA，工作负载可以直接申请 x509 证书挂进自己的文件系统。节点第一次加入时的鸡生蛋问题由 bootstrap token 解决，之后靠证书在 70%~90% 生命周期处自动轮换。三套信任根的对照见 [身份与证书](/docs/CS/Container/k8s/Identity.md)。

入口侧还有一道不是安全、但同样在保护 apiserver 的防线：过载保护。早期只有读、写两个并发信号量（默认 400 与 200），一个失控的 controller 就能把它们占满，把 kubelet 心跳和 leader election 饿死。APF 把同样的 600 个并发按 FlowSchema 分类、按 PriorityLevel 切份额，排队用 shuffle sharding 隔离租户、用虚拟时钟保证公平，空闲优先级还会把余量借给别人。机制见 [APF](/docs/CS/Container/k8s/APF.md)。

落到工作负载上，还有 [Pod Security Standards](/docs/CS/Container/k8s/PodSecurity.md) 的三档基线（Privileged / Baseline / Restricted），由命名空间标签强制执行，它是已被移除的 PSP 的正统替代。

## Observability and Troubleshooting

集群跑起来之后，运维要回答三个问题：出了什么问题、为什么慢、请求经过了哪些地方。指标侧 kubelet 暴露 `/metrics`、`/metrics/cadvisor`、`/metrics/resource` 三组端点，metrics-server 只取资源核算那一组，完整的监控栈另走 Prometheus；日志落在 `/var/log/pods`，按 10Mi × 5 轮转；链路追踪统一走 OTLP。指标 API 本身还分三层（`metrics.k8s.io`、`custom.metrics.k8s.io`、`external.metrics.k8s.io`），分层原因与常见反模式见 [可观测性](/docs/CS/Container/k8s/Observability.md)。

三条管线之外还有一类东西经常被当成日志用，其实不是：[Events](/docs/CS/Container/k8s/Events.md) 是 API 对象，能被 watch、会占 etcd 写入、默认只保留 1 小时，适合定位"刚刚发生了什么"，不适合事后考古。节点本地回收容器与镜像的机制是 [GC](/docs/CS/Container/k8s/GC.md)，它和对象级联删除是两套不相干的 GC；而"删了半小时还卡在 Terminating"要看 [删除与级联](/docs/CS/Container/k8s/Deletion.md)。

按症状查的速查表在 [Issues](/docs/CS/Container/k8s/Issues.md)：Pod 状态异常、节点异常、网络不通、组件失联、证书问题五类，排查顺序永远是 Events → 容器日志 → 组件日志。

## Delivery

Helm 解决的是同一套应用在 dev / staging / prod 之间参数不同、以及几十个对象要作为一个整体安装和回滚的问题。Chart 是打包格式，Release 是版本化实例，`helm rollback` 的可信度建立在 revision 上，见 [Helm](/docs/CS/Container/k8s/Helm.md)。

YAML 怎么进集群也在换代。过去是 CI 里 `kubectl apply` 的 push 模型，现在更多是集群内 agent 持续拉 Git 的 pull 模型。[GitOps](/docs/CS/Container/k8s/GitOps.md) 的关键约束只有两条：Git 是期望状态的唯一来源，集群内只有一个写入者。Argo CD 和 Flux 只是这两条约束的两种实现，漂移纠正、渐进式发布、Secret 要不要入库，都是这两条约束的推论。

这一层的三件常用工具各有专题：[Argo](/docs/CS/Container/k8s/Argo.md) 拆开讲 Argo CD 的 diff/sync/健康评估、Argo Rollouts 的 canary/blueGreen 与指标分析、Argo Workflows 的批处理；[Tekton](/docs/CS/Container/k8s/Tekton.md) 是 K8s 原生 CI 的对象模型（Task / Pipeline / TaskRun，一个 TaskRun 一个 Pod）；两者与通用 Job 的分界也在各自页里。交付物来源是否可信，再回到 [SupplyChain](/docs/CS/Container/SupplyChain.md) 与 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。

日常操作还是靠 [kubectl](/docs/CS/Container/k8s/kubectl.md)，集群引导与升级靠 [kubeadm](/docs/CS/Container/k8s/kubeadm.md)。

## Limits

K8s 擅长的是让一堆机器看起来像一台、让应用按声明慢慢收敛。它不做的事也很清楚。

细粒度的服务治理要另找地方：超时、重试、熔断、按流量比例灰度，这些在 K8s 原生对象里没有，要么靠 Ingress Controller 的 annotation，要么交给服务网格。有状态中间件的运维语义（数据库的备份恢复、主从切换、版本升级顺序）K8s 只提供原语，剩下的是 Operator 的活。CRD 加得越多，集群越像一套自研平台，升级时越要自己兜底。

这些不是缺陷，是分工。把它当操作系统用，别当应用服务器用。

## Links

- [K8s 架构与四条主链路](/docs/CS/Container/k8s/Architecture.md)
- [Pod](/docs/CS/Container/k8s/Pod.md)
- [工作负载控制器](/docs/CS/Container/k8s/Workloads.md)
- [scheduler](/docs/CS/Container/k8s/scheduler.md)
- [持久化存储](/docs/CS/Container/k8s/Storage.md)
- [容器知识地图](/docs/CS/Container/README.md)

## References

1. [Kubernetes 中文社区](https://www.kubernetes.org.cn/docs)
1. [Kubernetes源码笔记](https://wqyin.cn/gitbooks/kubeSourceCodeNote/)
1. [Kubernetes源码剖析](https://blog.tianfeiyu.com/source-code-reading-notes/)
