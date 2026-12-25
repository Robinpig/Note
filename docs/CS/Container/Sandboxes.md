## Introduction

标准容器（runc）把隔离边界画在 Namespace + Cgroup 上：容器里的进程和宿主进程共享同一个内核，系统调用直达宿主内核。只要内核有一条可利用的漏洞，或者容器的配置被放宽（特权、挂载 docker.sock、共享宿主 PID），隔离就形同虚设。**沙箱运行时**就是回答"怎么把边界往外画一层"：有的在用户态再实现一个内核（gVisor），有的给每个容器套一个轻量虚拟机（Kata Containers、Firecracker）。

> [!NOTE]
> 版本基线（2026-12-25 检索）：**gVisor `release-20261214.0`**（按日期命名，约两周一个发布；2026-09-28 被 CNCF TOC 接纳为 Sandbox 项目）；**Kata Containers 4.x**（4.2.0 为 2026-10 时点，网上仍写 Kata 3 的资料已过时）；**Firecracker v1.19.0**（2026-12-16）。

## Three Ways to Move the Boundary

![沙箱运行时：边界画在系统调用、来宾内核还是 microVM](img/sandboxes-spectrum.svg)

<p style="text-align: center;">图 1. 从左到右隔离递增、开销递增：runc 共享内核 → gVisor 用户态内核 → Kata 每容器一个 microVM → Firecracker 极简 VMM；区别只看一件事——系统调用最终由谁处理。</p>

### gVisor: A User-Space Kernel

gVisor 的 `runsc` 在应用和宿主内核之间塞了一个 Go 写的用户态内核 **Sentry**：

- 应用的系统调用被 Sentry 截获，由 Sentry 自己实现并处理（内存管理、文件描述符、信号、网络栈都有对应实现），只有 Sentry 真正需要时才向宿主内核发起调用。拦截平台有 KVM、ptrace 等，能用 KVM 时优先用 KVM 以降低开销。
- 文件访问由 **gofer** 进程代理（应用不直接碰宿主文件系统，经 9P/Lisafs 之类的协议转交）；网络由用户态 netstack 实现，不走宿主网络栈。
- 代价是**兼容性**：某个系统调用 Sentry 没实现或行为不同，应用就会报奇怪的错；官方维护未支持/部分支持的 syscall 清单，选型前必须对照自己的负载（大量 `io_uring`、特殊 ioctl、eBPF 自调用的程序要实测）。GPU 与部分设备节点也不在覆盖范围。
- 由于边界是"用户态内核"，namespace 逃逸类漏洞对它的效果和 runc 不同：攻击者先要打穿 Sentry 才能碰到宿主内核。

### Kata Containers: One MicroVM per Container

Kata 换了一条路：每个 Pod/容器跑在自己的轻量虚拟机里，边界就是虚拟化边界。

- **组成**：每容器一个 microVM（VMM 可选 QEMU、Cloud Hypervisor、Firecracker 等），来宾里跑一个精简内核 + `kata-agent`；宿主的 `kata-runtime`（或 `kata-qemu` 等 CRI 运行时变体）负责拉起 VM 并与 guest agent 通信。
- **设备**：磁盘、网络经 virtio 或 vhost-user 直通；容器镜像被当作根文件系统或块设备挂给 VM。启动开销与内存占用高于 runc，但比"每个服务一台虚拟机"低一个数量级。
- **4.x 线**：当前主线，支持与机密容器（Confidential Containers）组合——在 SEV-SNP / TDX 这类硬件可信执行环境里跑 Kata VM，把边界从"虚拟化"升级到"硬件加密内存"。这条线需要节点硬件与内核支持，不是纯软件开关。

### Firecracker: A Minimal VMM

Firecracker 是 AWS 为无服务器计算写的 Rust 虚拟机监视器：

- **设计取向是极简**：只模拟启动容器所需的最少设备（virtio-net、virtio-block、串口、少量 legacy 设备），不模拟完整 PC 设备集，因此攻击面小、启动快、每 VM 的内存开销低。
- 它本身**不是** Kubernetes 运行时，而是 VMM 底座：可以直接配合 containerd 的 firecracker-containerd 一类集成，也可以作为 Kata 的可选 VMM 使用；AWS Lambda 与 Fargate 的强隔离就建立在它之上。
- 设备模型极简也意味着**功能边界清晰**：需要 GPU 直通、复杂 PCI 设备的负载不适合直接放进 Firecracker。

## Comparison

| 维度 | runc | gVisor（runsc） | Kata Containers | Firecracker |
| :-- | :-- | :-- | :-- | :-- |
| 隔离边界 | Namespace + Cgroup | 用户态内核 Sentry | 每容器 microVM | 每 VM microVM |
| 系统调用路径 | 直达宿主内核 | 被 Sentry 截获、模拟 | 来宾内核处理 | 来宾内核处理 |
| 额外开销 | 最低 | 中（syscall 密集负载明显） | 中高（VM 启动与内存） | 低（专为短生命周期设计） |
| 对宿主内核攻击面 | 大（共享内核） | 小（需先打穿 Sentry） | 小（虚拟化边界） | 小（虚拟化边界） |
| 兼容性风险 | 无（就是标准容器） | syscall 覆盖度与设备支持 | 虚拟化环境、嵌套虚拟化 | 设备模型极简 |
| Kubernetes 接法 | 默认 | RuntimeClass `gvisor`（`runsc`） | RuntimeClass `kata` | 作 VMM 底座（Kata / firecracker-containerd） |
| 典型场景 | 可信内部服务 | 多租户、不可信代码、AI agent 沙箱 | 强隔离 + 兼容普通应用 | 高密度短生命周期函数 |

## Wiring into Kubernetes

- **RuntimeClass**：节点上装好对应运行时并在 containerd/CRI-O 里注册 handler（例如 `runsc`、`kata`），定义 `RuntimeClass` 对象，Pod 写 `runtimeClassName: gvisor` 即可；调度器按 RuntimeClass 的 `nodeSelector`/`tolerations` 选节点。
- **PodOverhead**：VM 类运行时有额外内存/CPU 开销，用 RuntimeClass 的 `overhead` 记账，调度与 QoS 计算才会把它算进去。
- **混部**：同一集群可以 runc 为默认、沙箱为特例；但节点要有相应内核/虚拟化能力，别把 sandbox Pod 调度到没装运行时的节点。
- **镜像与运行时**：镜像仍是 OCI 镜像，拉取路径不变；但 gVisor 对镜像内动态链接方式、Kata 对根文件系统格式的偏好不同，CI 里应各跑一遍冒烟。

## Choosing and Pitfalls

- **先问需不需要**：受信任的内部服务、GPU 训练、I/O 极重的数据库，换沙箱收益有限、代价明确；真正需要的是多租户执行外部提交的代码（CI、在线代码执行、AI agent 工具调用）。
- **gVisor 要核 syscall**：上线前用官方 syscall 清单对照自己的负载；性能敏感处先做基准，syscall 密集场景损耗可能显著。
- **Kata 要核虚拟化**：裸金属与支持嵌套虚拟化的云主机区别很大；能用 `/dev/kvm` 与否直接决定性能与可行性。
- **监控与日志**：沙箱里 `ps`、`top` 看到的是 guest 的视图；节点级采集 Agents（eBPF 类）在 gVisor 下看到的系统调用与 runc 不同，Falco/Tetragon 覆盖范围需要单独验证，见 [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)。
- **cgroup v2 与资源**：gVisor 对 cgroup 的支持随版本演进，Kata 的资源限制分"VM 级"和"容器级"两层，别只配一层。

## Reading Order

- 先读 [容器化枢纽页](/docs/CS/Container/Container.md) 的 Runtime Landscape 一节，理解 runc 在 OCI 栈里的位置；再读 [Docker 运行时](/docs/CS/Container/Docker/runtime.md) 补齐 runc 的职责。
- 关注运行时安全检测的差异：读 [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)；关注镜像验签与来源：读 [供应链安全](/docs/CS/Container/SupplyChain.md)。
- 在 Kubernetes 里落地：读 [k8s 枢纽](/docs/CS/Container/k8s/K8s.md) 的 Pod 生命周期与调度，RuntimeClass 挂在调度与准入两处。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 运行时](/docs/CS/Container/Docker/runtime.md)
- [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [k8s 枢纽](/docs/CS/Container/k8s/K8s.md)
- [Podman](/docs/CS/Container/Podman/Podman.md)

## References

1. [gVisor Documentation](https://gvisor.dev/docs/)
2. [gVisor Releases — GitHub](https://github.com/google/gvisor/releases)
3. [Kata Containers Documentation](https://katacontainers.io/docs/)
4. [kata-containers releases — GitHub](https://github.com/kata-containers/kata-containers/releases)
5. [Firecracker — GitHub](https://github.com/firecracker-microvm/firecracker)
6. [Container Sandboxing in 2026: Revisit gVisor, Kata Containers, and Firecracker — Revisit](https://revisit.tech/blog/container-sandboxing-in-2026-revisit-gvisor-kata-containers-and-firecracker-before-you-run-another-untrusted-workload/)
7. [RuntimeClass — Kubernetes Documentation](https://kubernetes.io/docs/concepts/containers/runtime-class/)