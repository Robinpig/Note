## Introduction

容器安全有三层：**镜像供应链**保证来源可信（见 [SupplyChain](/docs/CS/Container/SupplyChain.md)），**准入策略**保证部署形态合规（见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)），而**运行时安全**回答最后一个问题——"已经在跑的容器此刻在做什么"。容器里的进程与宿主共享内核，攻击者拿到容器权限后要逃逸（滥用特权容器、挂载宿主路径、内核漏洞）或做横向移动（读其他 Pod 的 token、连元数据服务、挖矿），这些行为在系统调用层面有迹可循。

本页覆盖两类工具：内核层的 **Falco** 与 **Tetragon**（eBPF 看系统调用/内核函数），以及节点的**基线扫描**（kube-bench、Kubescape、Trivy 的配置扫描模式）。

> [!NOTE]
> 版本基线（2026-12-25 检索）：**Falco 0.45.2**（2026-11，CNCF 毕业；其 Helm chart 9.2.2；**0.44.0 起移除了 legacy eBPF 探针、gVisor 引擎与 gRPC 输出**，现代 eBPF 驱动成为默认）；**Tetragon v1.8.0**（2026-11，Cilium 子项目）；**Trivy v0.77.0**（2026-12）；kube-bench 与 Kubescape 按最新稳定版。

## Detection Pipeline

![运行时安全：内核层检测（Falco / Tetragon）+ 基线扫描](img/runtime-security.svg)

<p style="text-align: center;">图 1. 左：Falco 取事件到用户态规则判定后告警；中：Tetragon 在内核里用 CEL 判定并可阻断；右：kube-bench 与 Kubescape 做配置与基线层面的检查。</p>

### Falco: Detect and Alert

- **数据路径**：节点上以特权 DaemonSet 运行，eBPF 探针采集系统调用与容器事件，写入环形缓冲，用户态 Falco 库做解析、过滤、规则匹配，命中后按配置输出（stdout、文件、HTTP、OTLP 等，0.44 起 gRPC 输出去掉）。
- **驱动**：现代 eBPF 驱动为默认；0.44 起删掉了 legacy eBPF 探针、gVisor 引擎与 gRPC 输出，老集群升级前要先把旧配置清掉，否则驱动加载会失败。
- **规则**：YAML 规则由 `condition`（条件表达式）+ 条件和输出模板组成，配套 `macro` 与 `list` 做复用；最经典的一条是"容器里起了交互式 shell"。规则可以 `override`/`append` 去调优（例如对构建命名空间放行包管理器行为）。
- **容器上下文**：Falco 会把事件关联到容器元数据（Pod、镜像、命名空间），所以能在告警里直接看到是哪个 Pod。
- **定位**：只检测、只告警，不做阻断；告警经 Falcosidekick 送到 SIEM/IM/告警平台。

### Tetragon: Detect and Enforce in Kernel

- **声明式策略**：`TracingPolicy` / `ClusterwideTracingPolicy` 声明挂载点（kprobe、tracepoint、uprobe 等）与过滤条件。
- **内核内判定**：v1.7 起支持在内核 BPF 程序中用 **CEL** 表达式做过滤；判定结果直接生成内核事件并推到用户态导出。
- **动作**：除了观测，还能**在内核里执行动作**——`kill`、发信号、覆盖返回值等（enforcer 能力），这是与"用户态收到事件再处理"的本质区别：阻断发生在系统调用完成之前。
- **进程与 Pod 感知**：能解析进程树、可执行文件路径与所属 Pod；1.8 引入有状态策略、`matchCmdArgs` 等表达力增强。
- **配套**：Tetragon 的事件可以导出为 JSON/OTel，与 Prometheus 指标配合；它部署为特权 DaemonSet，依赖较新的内核（BPF LSM 用于强制时要求内核启用）。

### Falco vs Tetragon

| 维度 | Falco | Tetragon |
| :-- | :-- | :-- |
| 规则位置 | 用户态规则引擎（YAML 条件） | 内核 BPF 内 CEL 表达式 |
| 能力侧重 | 检测与告警（生态成熟、规则多） | 检测 + 内核内阻断 + 可观测性 |
| 阻断动作 | 告警后由外部系统响应 | kill / signal / override，调用返回前生效 |
| 适用场景 | 通用运行时威胁检测、合规告警 | 需要低延迟阻断、对内核行为做细粒度观测 |
| 同源关系 | 独立项目（CNCF） | Cilium 子项目（与网络数据面共用一套 eBPF 基础设施） |

两者可以同时用：Falco 拿规则覆盖面，Tetragon 拿阻断与内核视角。注意它们在节点上的探针都会增加内核开销，生产先做性能基线。

### Baseline and Posture: kube-bench, Kubescape, Trivy

- **kube-bench**：按 CIS Kubernetes Benchmark 逐条检查控制面、节点、etcd 配置与文件权限，输出 PASS/FAIL/WARN；是"一次检查"而非持续监测，适合节点初始化与定期巡检。
- **Kubescape**：以 NSA/CIS/MITRE 等框架为视角，扫描集群配置、RBAC、镜像与工作负载，可在 CI 与集群内两种模式使用，输出风险评分。
- **Trivy 的配置扫描**：Trivy 除漏洞外还能扫 Kubernetes/IaC 配置（如 `trivy config`），与镜像漏洞扫描共享一套 CLI；在 CI 里做门禁很顺手。

## Deployment and Tuning

- **部署形态**：均为 DaemonSet；需要挂宿主 `/` 或 `hostPID` 之类的特权设置才能看到其他容器的进程，因此它们本身就是高权限组件——必须限制谁可以改它们的配置与镜像（准入策略 + RBAC）。
- **数据出口**：统一走 OTel / Fluent Bit 接可观测链路，见 [k8s Observability](/docs/CS/Container/k8s/Observability.md)；核心指标包括事件速率、环缓冲丢事件计数、规则匹配率。
- **降噪**：上线初期用 `priority: debug` 或只保留高危规则，观察命中分布；把镜像构建、配置管理这类"预期行为"按命名空间/进程白名单化，而不是删规则。
- **内核依赖**：eBPF 能力随内核版本变化；混合节点集群不要假设所有节点支持同一套特性，Tetragon 的 BPF LSM 强制能力尤其要先确认。

## Pitfalls

- **把阻断当默认**：先只告警跑两周，确认误报率再开 enforcer；内核内 kill 错了会让正常业务崩。
- **忽略丢事件**：环缓冲满时会丢事件，告警安静不等于没攻击；丢事件指标要进监控。
- **特权 DaemonSet 的权限滥用**：攻击者拿下节点后可直接改探针配置甚至卸载；规则文件和数据出口都应该走 GitOps 与准入保护。
- **沙箱运行时下覆盖不同**：gVisor 等用户态内核里，eBPF 探针看到的 syscall 路径与 runc 不同，见 [Sandboxes](/docs/CS/Container/Sandboxes.md)，需单独验证。
- **版本升级**：Falco 0.44 的驱动/输出变更、Tetragon 1.8 的策略字段变更，都要求先读 release notes 并同步 Helm values。

## Reading Order

- 来源可信：先读 [SupplyChain](/docs/CS/Container/SupplyChain.md)；部署形态合规：读 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md) 与 [Pod Security](/docs/CS/Container/k8s/PodSecurity.md)。
- 网络侧观测与 eBPF 底座：读 [Cilium](/docs/CS/Container/Cilium/Cilium.md)；日志与指标链路：读 [k8s Observability](/docs/CS/Container/k8s/Observability.md)。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)
- [Pod Security](/docs/CS/Container/k8s/PodSecurity.md)
- [Cilium](/docs/CS/Container/Cilium/Cilium.md)
- [k8s Observability](/docs/CS/Container/k8s/Observability.md)

## References

1. [Falco Documentation](https://falco.org/docs/)
2. [falcosecurity/falco releases](https://github.com/falcosecurity/falco/releases)
3. [Tetragon Documentation](https://tetragon.io/docs/)
4. [cilium/tetragon releases](https://github.com/cilium/tetragon/releases)
5. [kube-bench — GitHub](https://github.com/aquasecurity/kube-bench)
6. [Kubescape Documentation](https://kubescape.io/docs/)
7. [Runtime Security in 2026: Revisit Falco, Tetragon, and Tracee — Revisit](https://revisit.tech/blog/runtime-security-in-2026-revisit-falco-tetragon-and-tracee-before-you-trust-another-runtime-alert/)
8. [Falco vs Tetragon: What Your Containers Do at Runtime, Measured — dev.to](https://dev.to/devopsdaily/falco-vs-tetragon-what-your-containers-do-at-runtime-measured-1l8p)