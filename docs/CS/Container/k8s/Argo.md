## Introduction

Argo 是 CNCF 毕业项目，在 Kubernetes 里把"交付"拆成三个各自独立的子项目：

- **Argo CD**：GitOps 持续交付。盯 Git 里的期望状态与集群实际状态的差异，用同步（sync）把差异消掉。
- **Argo Rollouts**：渐进式发布。用 Rollout CRD 取代 Deployment，按步骤放量、按指标决定 promote 还是 abort。
- **Argo Workflows**：Kubernetes 原生的批处理/工作流引擎。一个 Workflow 是一批 Pod 组成的步骤或 DAG。

三者都是 **CRD + 控制器**，但对象不同：CD 对账的是"集群应该是什么"，Rollouts 管的是"一次发布"，Workflows 执行的是"一批任务"。它们可以同时安装、互不依赖；Argo Events 负责事件触发，不属于本页重点。

> [!NOTE]
> 版本基线（2026-12-25 检索）：**Argo CD 3.6.0**（2026-11-03 稳定；3.7.0-rc1 于 2026-12-16 预发布；3.6 起对启用 Server-Side Apply 的资源把 **Server-Side Diff 设为默认**，移除了 Structured-Merge Diff 分支）；**Argo Rollouts v1.10.2**（2026-11-04；v1.11.0-rc1 预发布）；**Argo Workflows 4.1.8**（2026-12-18，4.1 线自 2026-08-11 起）。

## Argo CD: Reconcile Loop over Git

### Components

- **argocd-server**：API 与 Web UI，`argocd` CLI 的入口。
- **repo-server**：拉 Git 并渲染清单——支持 plain YAML、Helm（chart + values）、Kustomize、Jsonnet 等；模板渲染与参数替换都在这里发生，不碰集群。
- **application-controller**：核心对账循环。对每个 `Application` 比对期望（repo-server 渲染结果）、实际（集群 live state）与上次应用（last-applied），产出同步计划；开启自动同步后自动执行。
- **applicationset-controller**：用生成器（List/Git/Cluster/Matrix 等）从一个 ApplicationSet 生成多个 Application，多集群铺开时用。
- **Redis**：控制器缓存；不是权威存储。
- **CRD**：`Application`（一个应用的来源+目标+同步策略）、`AppProject`（边界：允许的仓库、集群、命名空间、资源类型）、`ApplicationSet`。

### Sync Mechanics

- **三种对比基准**：默认对比 desired / live / last-applied three-way diff；启用 Server-Side Apply 的资源（3.6 起默认）走 **Server-Side Diff**，由 apiserver 给出字段级差异，避免客户端合并规则与控制器行为不一致造成的"永远 OutOfSync"。
- **同步策略**：手动或自动；`prune` 删除 Git 中已移除的资源，`selfHeal` 漂移即拉回；`SyncWindows` 限时间窗；`AppProject` 做落地边界。
- **健康评估**：通过内置 Lua 资源健康检查判断 Deployment、StatefulSet、CRD 等是否健康；同步成功 ≠ 健康，Argo CD 的 `Healthy` 是独立的第二层判断。
- **Hooks 与 Waves**：`PreSync`/`Sync`/`PostSync` 钩子资源与 `argocd.argoproj.io/sync-wave` 注解控制顺序（如先跑 Job 迁移再滚 Deployment）。
- **常见模式**：app-of-apps（一个 Application 管一组 Application）、ApplicationSet 铺多集群、按目录分团队；RBAC 与 SSO 接 OIDC。

### Pitfalls

- **OutOfSync 噪声**：其他控制器改写的字段（HPA 改 replicas、webhook 注入了 sidecar 字段）默认被忽略规则覆盖；忽略规则（`ignoreDifferences`）要写窄，不要整段忽略。
- **Prune 误删**：`prune` 打开后，从 Git 删掉一个目录就等于删集群资源；共享资源（CRD、Namespace）应通过 `Prune=false` 注解或 AppProject 排除保护。
- **repo-server 是瓶颈**：大量 Helm 渲染压在这里，注意副本与缓存。
- **版本差异**：3.6 起服务端 diff 的默认行为变化会影响依赖旧字段对比的 ignore 规则，升级前要看 release notes。

## Argo Rollouts: Progressive Delivery

- **CRD 取代 Deployment**：`Rollout` 的 `selector`/`template` 与 Deployment 类似，多出 `strategy`（Canary 或 BlueGreen）。滚动中的 ReplicaSet 由 Rollout 控制器管理。
- **Canary**：`steps` 逐步放量（如 `setWeight: 20` → `pause` → `setWeight: 50`…），期间可跑 `AnalysisRun`。
- **BlueGreen**：新版本先起在 preview Service 之后，验证通过再切 active Service；`scaleDownDelaySeconds` 控制旧 ReplicaSet 保留时间。
- **指标驱动的决策**：`AnalysisTemplate` 定义成功条件（如错误率 < 1%、P95 延迟），`AnalysisRun` 定时查询 Prometheus 等指标提供者；失败自动 abort 回滚。
- **流量切分靠外部组件**：Rollouts 本身不搬流量，权重/路由由 Ingress 控制器（NGINX/ALB 等）、服务网格（Istio 等）或 Gateway API 实现；没有这类组件时 canary 只能做到"按副本数比例"。
- **边界**：Rollouts 直接管理它自己的 ReplicaSet，**不要**让 Argo CD 同时用 Deployment 去管同名工作负载；常见做法是把 Rollout 资源交给 Argo CD 同步、渐进过程交给 Rollouts 控制器。
- **同类工具**：Flagger（v1.45.0，2026-09 时点）以 Service/gateway 加 Canary 对象的方式做类似的事，选型时按已有流量组件决定。

## Argo Workflows: Jobs as a Graph

- **对象模型**：`Workflow` 是一次执行；`WorkflowTemplate` / `ClusterWorkflowTemplate` 是可复用模板；`CronWorkflow` 定时触发。每个节点是一个 Pod 模板（`container`、`script`、`resource` 等）。
- **编排方式**：`steps` 串行，`dag` 声明依赖；`when` 条件、`withItems`/`withParam` 循环展开、artifact（S3/OSS 等）在步骤间传文件、`retryStrategy`、`ttlStrategy` 清理。
- **执行机制**：workflow-controller 监听 Workflow，按模板创建 Pod、跟踪状态、聚合输出；Argo Server 提供 API/UI/日志查看。Pod 是实际执行单元，所以资源配额、节点亲和、镜像拉取策略都是 Pod 级别。
- **4.1 线**：当前维护主线，升级前核对 CRD 与 controller 版本匹配、Workflow 归档与 SQL 存储配置。
- **适用**：批处理、数据管线、ML 训练编排、把一堆 Job 串成有依赖的流水线；它不是 CI 优先设计——要做"仓库事件 → 构建 → 测试 → 发布"的 CI，先对比 [Tekton](/docs/CS/Container/k8s/Tekton.md)。

## How the Three Fit Together

![Argo：交付、渐进发布、批处理，各有一个控制器](img/argo-delivery.svg)

<p style="text-align: center;">图 1. 左：Argo CD 从 Git 渲染并持续对账；中：Rollout 按步骤放量并用 AnalysisRun 决策；右：Workflows 把任务展开成 Pod 图。</p>

一个常见的组合：Argo CD 负责"集群里有哪些资源、配置是什么"；Rollout 资源作为被同步对象，发布节奏由 Rollouts 控制；需要一次性数据迁移或离线任务时用 Workflows。三者共享的注意事项只有一条：**别让两个控制器管同一个资源**。

## Reading Order

- 先读 [GitOps](/docs/CS/Container/k8s/GitOps.md) 理解 pull 模型与 Argo CD/Flux 的分工，本页不再重复；再读 [Extension](/docs/CS/Container/k8s/Extension.md) 了解 CRD 与控制器的通用机制。
- 渐进发布依赖的路由：读 [Ingress](/docs/CS/Container/k8s/Ingress.md) 与 [Gateway API](/docs/CS/Container/k8s/Gateway_API.md)。
- CI 对比：读 [Tekton](/docs/CS/Container/k8s/Tekton.md)；配置来源与模板：读 [Helm](/docs/CS/Container/k8s/Helm.md)。

## Links

- [k8s 枢纽](/docs/CS/Container/k8s/K8s.md)
- [GitOps](/docs/CS/Container/k8s/GitOps.md)
- [Tekton](/docs/CS/Container/k8s/Tekton.md)
- [Extension](/docs/CS/Container/k8s/Extension.md)
- [Ingress](/docs/CS/Container/k8s/Ingress.md)
- [容器化枢纽页](/docs/CS/Container/Container.md)

## References

1. [Argo CD Documentation](https://argo-cd.readthedocs.io/)
2. [Argo Rollouts Documentation](https://argo-rollouts.readthedocs.io/)
3. [Argo Workflows Documentation](https://argo-workflows.readthedocs.io/)
4. [argoproj/argo-cd releases](https://github.com/argoproj/argo-cd/releases)
5. [argoproj/argo-rollouts releases](https://github.com/argoproj/argo-rollouts/releases)
6. [argoproj/argo-workflows releases](https://github.com/argoproj/argo-workflows/releases)
7. [What's New in OpenShift GitOps 1.23 — Red Hat Developers](https://developers.redhat.com/blog/2026/12/17/whats-new-openshift-gitops-123)
8. [Progressive Delivery in 2026: Revisit Argo Rollouts, Flagger, and PipeCD — Revisit](https://revisit.tech/blog/progressive-delivery-in-2026-revisit-argo-rollouts-flagger-and-pipecd-before-you-ship-another-big-bang-deploy/)