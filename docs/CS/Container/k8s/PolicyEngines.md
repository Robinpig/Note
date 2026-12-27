## Introduction

"什么资源能进集群"由 apiserver 的准入链把关。这条链上现在有四种角色：

1. **内置的 Pod Security Admission（PSA）**：只看 Pod 安全字段，三档（Privileged / Baseline / Restricted），由命名空间标签强制；它是被移除的 PSP 的正统替代。
2. **内置的 CEL 准入策略**：`ValidatingAdmissionPolicy`（VAP，1.30 起 GA，1.36 时 feature gate 已移除）与 `MutatingAdmissionPolicy`（MAP，1.36 GA 并默认开启）——规则用 CEL 写在资源里，由 apiserver 进程内执行，不依赖 webhook。
3. **通用策略引擎 Gatekeeper（OPA）**：策略语言是 Rego，靠 webhook 接入，另有 audit 控制器后台扫存量。
4. **通用策略引擎 Kyverno**：策略写成 YAML（validate / mutate / generate / cleanup），1.20 起以 CEL 为唯一引擎；自带 `verifyImages` 做镜像验签。

准入不是越往后越好：**能在进程内解决的别引入 webhook**。多了 webhook 就多一个可用性依赖与延迟点。

> [!NOTE]
> 版本基线（2026-12-25 检索）：**Gatekeeper v3.24.0**（2026-12-09；audit violation 导出 beta 并默认开启；上一版 v3.23.1 2026-08-27）；**Kyverno 1.20**（2026-11-12 宣布：CEL-based policy types 成为唯一引擎、私有 Sigstore 与 GitHub attestations 验证、`kyverno oci` 策略包、JSON mutation 任意 payload）。Kubernetes 基线 v1.37.2 见 [k8s 枢纽](/docs/CS/Container/k8s/K8s.md)。

## The Admission Chain

![准入策略：内置 PSA / VAP 先行，通用引擎补齐复杂规则](img/policy-engines.svg)

<p style="text-align: center;">图 1. 请求进 apiserver 依次经过认证、授权、内置准入（PSA、VAP/MAP）与 webhook 引擎（Gatekeeper / Kyverno），全部通过才写 etcd。</p>

把顺序记住，排障就有一半：**认证 → 授权（RBAC）→ 变更类准入（Mutating：MAP、mutating webhook、Kyverno mutate）→ 校验类准入（PSA、VAP、validating webhook）**。同一资源同时被多个引擎检查时，任何一个 deny 都会拒掉；变更类引擎可能改写对象，后面校验看到的已是改写后的结果，因此"谁改了字段"要看审计日志里的 admission 记录。

## OPA Gatekeeper

- **模型**：`ConstraintTemplate` 用 Rego 定义参数化的规则并注册一个 CRD；`Constraint` 是该 CRD 的实例，指定作用范围与参数；`enforcementAction` 可选 `deny` / `dryrun` / `warn`。
- **组件**：`gatekeeper-controller-manager` 起 validating webhook（以及用于 mutation 的 webhook），`gatekeeper-audit` 周期扫集群里已存在的资源并产出违规；3.24 起违规导出的审计能力默认开启。
- **数据感知**：通过 sync 把需要的其他资源（Namespace、ConfigMap 等）同步进 OPA 缓存，策略里可做跨对象判断；`exemptNamespaces` 做豁免。
- **选项**：`expansion`（用 OPA 的 expansion 能力）、外部数据（external data provider）可让策略读取集群外事实；不直接做镜像验签，除非接外部数据或换引擎。
- **适合**：组织已有 Rego/OPA 治理体系，策略需要在多个系统（含非 K8s）复用，或需要复杂的数据查询。

## Kyverno

- **模型**：`ClusterPolicy` / 命名空间级 `Policy`，每条规则声明匹配（match/exclude）、动作与效果：`validate`（含 pattern、deny 条件）、`mutate`（patchStrategicMerge / JSONPatch，也可 mutate 已有资源）、`generate`、`cleanup`（1.20 有变化，按官方文档）。
- **1.20 的关键变化**：CEL-based policy types 成为唯一引擎——旧的基于 Go 模板/JMESPath 的规则写法需要迁移；新增私有 Sigstore 验证、GitHub attestations 验证、`kyverno oci` 分发策略包、任意 payload 的 JSON mutation。
- **镜像验签**：`verifyImages` 可按 issuer/subject 或公钥校验镜像签名与 attestation，与 [SupplyChain](/docs/CS/Container/SupplyChain.md) 的 cosign/Notation 产物对接。
- **可解释性与审计**：策略报告（PolicyReport）记录每个资源的 pass/fail/warn/error；`background` 决定是否对存量资源扫描；`validationFailureAction` 控制 enforce 还是 audit。
- **适合**：希望"少写语言、多写声明"的团队，尤其是需要镜像验签、mutate 与 generate 一体化，或想从旧版 Kyverno 用 CEL 重写策略。

## Built-in: PSA and CEL Policy Types

- **PSA**：只覆盖 Pod 安全规格（特权、hostPath、hostNetwork、capabilities、seccomp、runAsNonRoot 等），三档逐级收紧；`enforce` / `audit` / `warn` 可同时配置。它的边界就是 Pod 字段——RBAC、Service、Ingress、ResourceQuota 都不管，见 [Pod Security](/docs/CS/Container/k8s/PodSecurity.md)。
- **ValidatingAdmissionPolicy（VAP）**：`matchConstraints` 选资源，`validations` 写 CEL 表达式，`failurePolicy` 决定表达式出错时的行为；`variables` 做中间计算，`paramKind` 可引用 CRD 做参数化；`auditAnnotations` 把判定理由写进审计事件。它在 apiserver 进程内执行，**没有 webhook 可用性问题**。
- **MutatingAdmissionPolicy（MAP）**：用 CEL 的 apply configuration（或 JSON patch）做"补默认值、加标签"这类变更，1.36 GA 默认开启，把简单 mutation 从 webhook 服务搬回 apiserver。
- **适合**：规则能用 CEL 表达、作用对象在 K8s 内置资源与 CRD 上，且不想多运维一个组件——这是默认首选。

## Comparison

| 维度 | PSA | VAP / MAP | Gatekeeper | Kyverno |
| :-- | :-- | :-- | :-- | :-- |
| 策略语言 | 无（固定三档） | CEL | Rego | YAML + CEL |
| 执行位置 | apiserver 进程内 | apiserver 进程内 | webhook + audit 控制器 | webhook + 后台控制器 |
| 可用性风险 | 无额外组件 | 无额外组件 | webhook 不可用时看 failurePolicy | 同左 |
| 作用范围 | 仅 Pod 安全字段 | 任意资源（含 CRD） | 任意资源 | 任意资源 |
| 变更（mutate） | 无 | MAP | 支持（单独 webhook） | 支持（强项） |
| 存量扫描 | 命名空间标签检查 | 无后台审计 | audit 控制器 | background + PolicyReport |
| 镜像验签 | 无 | 可用 CEL + 外部数据（复杂） | 不直接做 | 原生 `verifyImages` |
| 适合 | Pod 安全底线 | 自建平台、自定义资源校验 | 已有 OPA/Rego 体系 | 声明式策略 + 验签 |

选型的经验顺序：**PSA 打底 → VAP/MAP 补内置规则 → 还缺生态/验签再选 Kyverno 或 Gatekeeper**。三者不必互斥，但同一条规则不要抄两遍。

## Pitfalls

- **webhook 的可用性**：`failurePolicy: Fail` 的 webhook 挂掉时，所有匹配的写请求都会被拒；webhook 的 `namespaceSelector` 要排除它自己的命名空间与 `kube-system`，否则会把自己锁死。
- **audit 与 enforce 要分开推进**：先在 audit/dryrun 观察一周命中，再切 enforce；上线当天直接 enforce 最常见的结果是打断正常发布。
- **重复与冲突**：PSA 的 Restricted 与 VAP/Kyverno 同时写"禁止特权"，重复不报错但维护两处；变更引擎改写字段后可能触发另一条校验失败，顺序要实测。
- **版本匹配**：Kyverno 1.20 只保留 CEL 引擎，旧策略要迁移；Gatekeeper 3.24 的 audit 导出默认开启会增加日志/存储量，要提前评估。
- **镜像验签的信任条件**：详见 [SupplyChain](/docs/CS/Container/SupplyChain.md)——issuer/subject 条件不写清楚等于不验。
- **策略膨胀**：策略也要 code review 与测试，Kyverno 的 `kyverno test` 与 Gatekeeper 的 unit test 应进 CI。

## Reading Order

- 准入在 apiserver 里的位置与失败模式：读 [Extension](/docs/CS/Container/k8s/Extension.md) 与 [k8s 枢纽](/docs/CS/Container/k8s/K8s.md) 的扩展机制一节。
- Pod 安全底线：读 [Pod Security](/docs/CS/Container/k8s/PodSecurity.md)。
- 镜像来源与签名：读 [SupplyChain](/docs/CS/Container/SupplyChain.md)；运行时检测：读 [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)。

## Links

- [k8s 枢纽](/docs/CS/Container/k8s/K8s.md)
- [Extension](/docs/CS/Container/k8s/Extension.md)
- [Pod Security](/docs/CS/Container/k8s/PodSecurity.md)
- [供应链安全](/docs/CS/Container/SupplyChain.md)
- [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)
- [容器化枢纽页](/docs/CS/Container/Container.md)

## References

1. [OPA Gatekeeper Documentation](https://open-policy-agent.github.io/gatekeeper/)
2. [open-policy-agent/gatekeeper releases](https://github.com/open-policy-agent/gatekeeper/releases)
3. [Kyverno Documentation](https://kyverno.io/docs/)
4. [Kyverno 1.20 release blog](https://kyverno.io/blog/)
5. [Validating Admission Policy — Kubernetes Documentation](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
6. [Mutating Admission Policy — Kubernetes Documentation](https://kubernetes.io/docs/reference/access-authn-authz/mutating-admission-policy/)
7. [Pod Security Standards — Kubernetes Documentation](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
8. [Kubernetes Policy as Code: OPA Gatekeeper Continuous Compliance](https://smarttrendtimes.com/news/kubernetes-policy-as-code-opa-gatekeeper-continuous-compliance)