## Introduction

Tekton 是 CNCF 毕业项目里的 Kubernetes 原生 CI/CD 框架：它不提供一台"Jenkins 主机"，而是把流水线拆成一组 CRD——**Step、Task、Pipeline、TaskRun/PipelineRun**，外加事件层的 Triggers 和供应链层的 Chains。每个 Step 是一个容器，每个 Task 的一次执行是**一个 Pod**，流水线的状态全部落在 Kubernetes 对象里。

它和 [Argo Workflows](/docs/CS/Container/k8s/Argo.md) 的分界是设计取向：Tekton 是 CI 形状（trigger、task、pipeline、workspace、results 都是原生概念，配套 Chains 做构建 provenance），Argo Workflows 是通用 DAG 作业引擎。做"Git push 触发 → 构建镜像 → 扫描 → 部署"的 CI 流水线，Tekton 的对象模型更贴合。

> [!NOTE]
> 版本基线：**Tekton Pipelines v1.17.1**（2026-10-23 最新 patch）。其余子项目（Triggers、Chains、Dashboard、CLI）各自独立发版，升级时核对版本兼容表。

## Object Model

![Tekton：把 CI 拆成 Task 图，每个 Step 是一个容器](img/tekton-pipeline.svg)

<p style="text-align: center;">图 1. 从事件到执行：Trigger 把 Webhook 渲染成 PipelineRun，Pipeline 是由 Task 组成的图，每个 TaskRun 最终落成一个 Pod，Step 在 Pod 内按顺序执行。</p>

| 对象 | 作用 |
| :-- | :-- |
| **Step** | Task 里的一段有序执行单元，对应 Pod 内的一个容器 |
| **Task** | 一组 Step + 参数 + 结果定义；可声明 workspace 需求 |
| **Pipeline** | Task 组成的图：`runAfter` 定顺序，参数/结果在任务间传递，`finally` 定义收尾任务 |
| **TaskRun / PipelineRun** | 一次执行的状态与结果，绑定参数与 workspace |
| **Workspace** | 任务间共享的卷：PVC、emptyDir、ConfigMap、Secret 等 |
| **Triggers** | `EventListener`（收 Webhook）+ `Interceptor`（过滤/提取，如校验签名）+ `TriggerBinding` / `TriggerTemplate`（取值与渲染）→ 生成 PipelineRun |
| **Chains** | 为 TaskRun 产物签名、生成 provenance 并上传，把构建证据接进供应链 |

## Execution: One TaskRun, One Pod

- **控制器**：Tekton Pipelines 的 controller 监听 TaskRun/PipelineRun，为每个 TaskRun 创建 Pod；Pipeline 层负责按图推进、把上游 result 填进下游参数。
- **Step 如何按顺序跑**：Task 的多个 Step 会变成同一个 Pod 里的多个容器，但容器默认并行启动。Tekton 会改写每个 step 的 entrypoint（注入一个入口二进制，先等前一步完成、写步状态文件，再 exec 原命令）；排障时看到的命令和镜像里写的不同是正常现象。
- **结果（Results）**：Task 可以声明 results 写到文件，TaskRun 读回并记录；Pipeline 里用 `$(tasks.<name>.results.<key>)` 引用。结果有大小限制，大数据走 artifact/workspace。
- **Workspace 与缓存**：workspace 在 Pipeline 层声明、在 PipelineRun 里绑定实际卷；多个 Task 需要共享源码或缓存时都通过它。PVC 的读写模式（RWO）会限制并发 Task 落在同一节点。
- **侧车与 sidecar**：Task 里可声明 `sidecars`，与 steps 一起运行，用于本地 registry、模拟服务等；Pod 级超时与重试在 TaskRun 的 `timeouts` 与 `retries` 上。

## Writing a Pipeline: What Matters in Practice

- **参数与结果先行**：Task 尽量写成"输入参数 + 输出结果 + 声明 workspace"的纯函数，Pipeline 只负责连线；这样 Task 能在 Catalog 里复用。
- **失败与收尾**：`finally` 做通知或清理；`retries` 与 `timeouts` 分别控制瞬时失败与卡死。
- **矩阵与条件**：`matrix` 把参数组合展开成多份 TaskRun（多架构构建），`when` 做条件跳过。
- **安全上下文**：默认不保证 step 以非 root 运行，需要在 Task 里显式写 `securityContext`（runAsNonRoot、seccomp、禁止提权），这同时满足集群 [Pod Security](/docs/CS/Container/k8s/PodSecurity.md) 的 Restricted 档。
- **凭证**：不要明文塞参数，用 Secret 挂成卷或 env（`secretKeyRef`）；Git 拉取、镜像推送都用 ServiceAccount 关联的 Secret。
- **Triggers 的安全**：EventListener 暴露在集群入口，Interceptor 里做 HMAC 校验或只接受内网来源；不要允许未校验的 Webhook 直接起带集群凭证的流水线。

## Tekton vs Argo Workflows vs Generic Jobs

| 场景 | 更合适的对象 |
| :-- | :-- |
| 仓库事件驱动的构建-测试-发布流水线 | Tekton（Triggers + Pipeline + Results） |
| 需要给构建产物签名和 provenance | Tekton + Chains（或 CI 里直接调 cosign / BuildKit） |
| 通用 DAG 批处理、数据/ML 管线 | Argo Workflows |
| 一次性 Job 或 CronJob | Kubernetes 原生 Job / CronJob，不必上框架 |

## Pitfalls

- **Pod 是真实执行单元**：流水线重、并发高时，先看集群资源与 Pod 调度，而不是看 Tekton 本身；大 workspace 的 PVC 供给要跟上。
- **Step 顺序反直觉**：不要假设容器启动顺序等于 Step 顺序；依赖顺序由注入的 entrypoint 保证，调试时看 Pod 的容器日志而不是只看第一个。
- **结果大小与路径**：results 有上限且写入约定路径，写错路径时表现为"空结果"而不是报错。
- **日志与保留**：TaskRun 的 Pod 会被回收，长期保存日志要靠外部日志系统或 Tekton 的日志存储配置。
- **升级**：CRD 与 controller 同版本发布；升级前备份 CRD 并核对旧 TaskRun 的兼容性。

## Reading Order

- 先读 [Argo](/docs/CS/Container/k8s/Argo.md) 的 Workflows 一节，弄清"CI 引擎"与"工作流引擎"的分界；读 [Extension](/docs/CS/Container/k8s/Extension.md) 了解 CRD/控制器机制。
- 构建产物与签名的衔接：读 [SupplyChain](/docs/CS/Container/SupplyChain.md) 的 Chain 一节，重点看 Tekton Chains 产出的 provenance 如何挂到 digest。
- 工作负载安全：读 [Pod Security](/docs/CS/Container/k8s/PodSecurity.md) 与 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。

## Links

- [k8s 枢纽](/docs/CS/Container/k8s/K8s.md)
- [Argo](/docs/CS/Container/k8s/Argo.md)
- [Extension](/docs/CS/Container/k8s/Extension.md)
- [Pod Security](/docs/CS/Container/k8s/PodSecurity.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [容器化枢纽页](/docs/CS/Container/Container.md)

## References

1. [Tekton Pipelines Documentation](https://tekton.dev/docs/pipelines/)
2. [tektoncd/pipeline releases](https://github.com/tektoncd/pipeline/releases)
3. [Tekton Chains Documentation](https://tekton.dev/docs/chains/)
4. [Tekton Triggers Documentation](https://tekton.dev/docs/triggers/)
5. [Self-Hosted CI in 2026: Revisit Jenkins, Woodpecker CI, and Tekton — Revisit](https://revisit.tech/blog/self-hosted-ci-in-2026-revisit-jenkins-woodpecker-ci-and-tekton-before-you-add-another-build-agent/)