## Introduction

Cilium 是建立在 eBPF 之上的 Kubernetes 网络、安全与可观测性组件：它同时扮演 CNI 插件、kube-proxy 的替代者、L3/L4 与部分 L7 策略执行点，以及 Gateway API / Ingress 的入口数据面。和 Calico、Flannel 那种"装一套 CNI 插件、按需叠功能"的思路不同，Cilium 把网络转发、服务负载均衡、策略检查、连接跟踪全部写进附着在内核钩子上的 BPF 程序，由内核里的 map 查表决定结果，用户态只负责把 Kubernetes 对象翻译成这些表项。

> [!NOTE]
> 版本基线：**Cilium v1.20.6**（2026-12-17，同期 v1.19.12 为上一维护线补丁）。跨版本细节以 v1.20 文档为准；1.20 的重点变化包括 Gateway API 升到 v1.6（ExternalAuth、CORS、ListenerSets、TCPRoute/UDPRoute）、IPv6 的 ENI IPAM、netkit 设备、以及持续推进的 sidecarless mTLS。

理解 Cilium 只要抓住两件事：**数据面是 BPF，控制面是三个组件**。数据面决定"一个包在哪儿被谁拦下"，控制面决定"BPF 里的表项由谁写入"。

## Data Path: Where the Packet Is Intercepted

一个 Pod 发出的包，在 Cilium 里走的路是这样：

![Cilium 数据面：eBPF 在哪儿拦包，控制面在管什么](img/cilium-datapath.svg)

<p style="text-align: center;">图 1. 五段从左到右依次是包出 Pod、进宿主 veth、策略与连接跟踪、服务负载均衡与转发、出节点；底下一行是控制面的三个组件。</p>

拆开看，关键点只有四个：

- **socket 层负载均衡**：应用 `connect()` 的瞬间，挂在 cgroup 上的 BPF 程序就把"访问 ClusterIP"直接改写成"访问某个后端 Pod IP"。同节点访问 Service 根本不进协议栈的 DNAT 路径，这是它和 kube-proxy iptables 模式最直观的差别。
- **veth + tc 钩子**：包进入宿主机后，在虚拟网卡的 tc ingress 上挂一个 BPF 程序；它先查 `ipcache` 确认对端是谁——注意查的是**安全身份**，不是 IP。Cilium 的安全模型里，策略绑定的是由标签算出来的 identity，IP 只是身份的一个属性。
- **策略与连接跟踪**：`policy map` 决定放不放行，L3/L4 规则由 BPF 直接判定；只有配了 L7 规则（HTTP/gRPC 等）才交给 Envoy 代理。连接跟踪仍然存在，只是从内核 nf_conntrack 变成 Cilium 自己的 CT map。
- **服务与转发**：`lb map` 里存着 Service 到后端的映射，ClusterIP、NodePort、LoadBalancer、Headless 都在这里；对外 NodePort 可以选择 XDP 加速。封装模式（vxlan / geneve）或原生路由模式决定出节点时要不要再加一层包头，MTU 的坑就出在这里。

这条链路解释了 Cilium 排障时为什么先看 `cilium-dbg`（容器名里是 cilium agent）的 map 与 endpoint 状态，而不是去看 iptables：**规则不在链里，在表里**。

## Control Plane: Agent, Operator, and the Rest

- **cilium-agent**（每节点一个 DaemonSet）：Cilium 真正的大脑。监听 Kubernetes 事件，把 Service、EndpointSlice、NetworkPolicy、Pod 标签编译成 BPF 程序与 map 条目，并管理本节点的 endpoint（每个容器网络接口一组程序）。`cilium status`、`cilium-dbg endpoint list`、`cilium-dbg service list` 查的都是它的视角。
- **cilium-operator**：集群级任务。IPAM 的地址段分配、CRD 与 endpoint 的垃圾回收、Service 到 LB map 的同步等放在这里，避免每个节点重复做全量计算。
- **状态存储**：身份与部分状态默认落在 CRD 模式（不需要外置 etcd），也支持接 etcd；大规模集群要关注身份条目与 CRD 压力。
- **Hubble**：基于 BPF 观测点导出的流记录——谁调了谁、L3/L4 是否放行、L7 的 HTTP 状态码与延迟。`hubble observe` 查实时流，Hubble Relay 汇总多节点，UI 是上层视图。它回答的是"策略为什么拦了/没拦"和"服务间调用关系"。
- **Envoy 与 Gateway API**：Gateway API（1.20 支持到 v1.6）与 Ingress 由 Cilium 管理 Envoy 作为七层数据面，L7 策略与入口都落在这里；无需再单独装一个入口控制器就能把南北向流量接进来。
- **Tetragon**：同一个项目下的安全子项目，用 eBPF 做运行时检测与内核内阻断，见 [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)。

## Modes: Networking, IPAM, and Encryption

Cilium 的部署形态由三个开关组合决定，选型时把这三个想清楚就够了：

| 开关 | 选项 | 影响 |
| :-- | :-- | :-- |
| 转发模式 | 隧道（vxlan / geneve） | 跨节点自动封装，对底层网络要求低，MTU 要减掉封装头 |
|  | 原生路由（native routing） | 性能更好，要求底层网络能路由 Pod CIDR，或由 BGP / 云路由表接管 |
| IPAM | cluster-pool | 每节点分配一段 Pod CIDR，最通用 |
|  | kubernetes host-scope | 复用节点 PodCIDR，不改节点路由时简单 |
|  | 云厂商 IPAM（ENI 等） | Pod 直接用 VPC 地址；1.20 补齐 IPv6 的 ENI IPAM |
| 加密 | WireGuard / IPsec | 节点间流量加密，透明；故障时要区分是策略丢包还是密钥协商失败 |
| 外部宣告 | BGP 控制面、L2 宣告 | 不跑 MetalLB 也能把 Service 外部 IP 宣告出去 |

kube-proxy 替代（`kubeProxyReplacement`）是 Cilium 最常被讨论的模式：打开后不再需要 kube-proxy，Service 语义全部由 BPF 的 socket LB、LB map 与 NodePort 逻辑承担；开启前要确认集群里没有依赖 kube-proxy 特有行为的东西，回滚也要成对操作。

## Policy: Identity-Based L3/L4, Envoy for L7

- **CiliumNetworkPolicy / CiliumClusterwideNetworkPolicy**：在原生 NetworkPolicy 的 L3/L4 之上多了基于身份（labels）的选择器、DNS 规则、以及对 L7（HTTP method/path、gRPC、Kafka 等）的规则。原生 [NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md) 同样支持，且由 Cilium 实现——这是它能"说了就生效"的原因。
- **默认拒绝**：和原生策略一样"只加白不加黑"；可以从命名空间级默认拒绝起步，再逐条放通。规则写错时现象是"连接超时"而不是"被拒绝"，看 `hubble observe --verdict DROPPED` 最快。
- **Host 策略与 egress gateway**：`CiliumClusterwideNetworkPolicy` 里可以约束节点自身流量（host firewall）；需要固定出口 IP 的场景用 Egress Gateway 把出去后 NAT 成一组指定地址。
- **L7 的代价**：L7 规则会把流量导向 Envoy，多一跳代理与一层配置；能用 L3/L4 + 身份表达的就别升级到 L7。

## Key Defaults and Pitfalls (v1.20)

- **内核版本**：eBPF 能力决定可用特性，部署前先按官方文档确认内核下限；`netkit` 设备（1.20 新增）在旧内核上不可用，混合内核的集群要按官方兼容说明引入。
- **`cilium-dbg` 而非 `cilium`**：1.20 里排查命令是 `cilium-dbg`（agent 容器内的调试入口），网上旧文章写 `cilium endpoint list` 已经过时。
- **MTU**：隧道模式会把可用 MTU 减掉 50 字节左右（vxlan 50、geneve 更多），跨节点大包不通先查这里。
- **身份数量**：identity 由标签组合算出来，标签组合爆炸会让 identity 数量膨胀；用 `cilium-dbg identity list` 观察。
- **策略不生效**：先确认对象是否被选中（endpoint 的 labels），再确认 CNI 模式与 `policy-enforcement` 设置，最后才是看 BPF map。

## Reading Order

- 想先补齐容器网络基础：先读 [k8s/net](/docs/CS/Container/k8s/net.md) 与 [CNI](/docs/CS/Container/k8s/CNI.md)，再回到本页——本页不再重复 IP-per-Pod 与 CNI 契约。
- 想排查 Service/NodePort 不通：先读 [kube-proxy](/docs/CS/Container/k8s/kube-proxy.md) 理解 iptables/IPVS 模式的数据面，再对照本页的 socket LB 与 LB map。
- 想把 policy 写对：读 [NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md) 的语义边界，再看本节的身份与 L7 规则。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [K8s 网络](/docs/CS/Container/k8s/net.md)
- [CNI 插件](/docs/CS/Container/k8s/CNI.md)
- [kube-proxy](/docs/CS/Container/k8s/kube-proxy.md)
- [NetworkPolicy](/docs/CS/Container/k8s/NetworkPolicy.md)
- [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)

## References

1. [Cilium Documentation](https://docs.cilium.io/en/stable/)
2. [Kubernetes Without kube-proxy — Cilium Docs](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
3. [cilium/cilium releases](https://github.com/cilium/cilium/releases)
4. [Cilium 1.20: Gateway API ExternalAuth, TCPRoute/UDPRoute, ENI IPAM for IPv6, and more — CNCF Blog](https://www.cncf.io/blog/2026/09/14/cilium-1-20-gateway-api-externalauth-tcproute-udproute-eni-ipam-for-ipv6-and-more/)
5. [Cilium 1.20 Expands Gateway API and Opens eBPF Datapath for Kubernetes — InfoQ](https://www.infoq.com/news/2026/10/cilium-120-kubernetes-networking/)