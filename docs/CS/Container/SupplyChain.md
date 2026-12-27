## Introduction

镜像从构建机到集群，中间经过仓库、复制、缓存、再拉取。任何一个环节能被改写，前面的检查就都白做。**镜像供应链安全**的落点是让链条上的每一步都留下**可被独立验证的事实**，并在准入那一刻强制验证：

- 锚点是**内容摘要（digest）**而不是 tag：tag 是可变的指针，digest 是内容的哈希；任何校验都必须按 digest 进行，拉取时用 `image@sha256:...` 固定。
- 围绕 digest 挂三样东西：**SBOM**（里面有什么）、**provenance / attestation**（怎么构建的）、**签名**（谁在什么时候声明了上面这些）。它们在 OCI 1.1 里都是挂在镜像旁的独立 artifact，通过 referrers API 发现。
- 扫描工具只负责"发现"，不负责"阻断"；阻断发生在准入层（[Kyverno](/docs/CS/Container/k8s/PolicyEngines.md) 的 `verifyImages`，或 Sigstore 的 policy-controller）。

> [!NOTE]
> 版本基线（2026-12-25 检索）：**Trivy v0.77.0**（2026-12-01）；**Syft v1.58.0**（2026-12-17）；**cosign / Sigstore** 与 **Notation（Notary Project）** 按各自最新稳定线，本文不绑定具体版本号；Kyverno 1.20 起支持私有 Sigstore 与 GitHub attestations 验证，详见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。

## The Chain

![镜像供应链：从构建到准入，每一步都留下可验证的事实](img/supply-chain-chain.svg)

<p style="text-align: center;">图 1. 五步链路：构建产出 digest 与 attestation → SBOM 描述内容 → 签名绑定身份 → 仓库按 OCI referrers 存放 → 准入门禁验证后才允许运行。</p>

### Build: Produce Facts with the Digest

镜像构建阶段最容易补齐两样事实，因为它们本来就在构建器手里：

- **provenance**：`docker buildx build --provenance=true`（BuildKit）会生成 SLSA 风格的构建来源证明——源仓库、commit、构建参数、构建器身份、产出 digest，作为 in-toto attestation 附在镜像 index 上。SLSA 等级衡量的是构建平台的可信度，不是镜像扫描结果。
- **SBOM**：`--sbom=true` 让 BuildKit 在构建时产出 SBOM；也可以在构建后用 **Syft** 对镜像或目录单独扫（SPDX 或 CycloneDX 格式）。构建时生成的好处是覆盖更贴近实际安装的包；后扫的好处是能补扫已有镜像。
- **离线/自建环境**：attestation 同样可以用 `cosign attest` 事后补提；关键是**digest 要一致**——构建后重新打 tag 会得到新 digest，attestation 就挂不上了。

### Sign: Bind an Identity to the Digest

两种主流签名模型，差别在信任根：

| 维度 | Sigstore / cosign（keyless） | Notation（Notary Project） |
| :-- | :-- | :-- |
| 身份来源 | OIDC（CI 平台/邮箱/仓库工作流身份） | X.509 证书与组织 PKI |
| 签名过程 | 短期证书（Fulcio 签发）+ 透明日志（Rekor）记录 | 长期/短期证书 + 时间戳，声明式 trust policy |
| 验证依据 | 校验链 + issuer/subject + 透明日志条目 | 证书链到信任存储 + 签名完整性 |
| 适合场景 | 开源/公共 CI、按工作流身份授权 | 企业已有 PKI、合规要求证书链 |
| 私有部署 | 可自建 Fulcio/Rekor（Kyverno 1.20 支持私有 Sigstore） | 自建信任存储与声明式 trust policy |
| 仓库集成 | Harbor、ACR 等均支持存 cosign 产物 | Harbor、ACR、AWS Signer 等支持 |

- **签名对象是 digest**：`cosign sign` 签的是镜像 digest，不是 tag；`cosign verify` 要给出**身份条件**（例如 `--certificate-identity-regexp` 与 `--certificate-oidc-issuer`），否则等于只验"有人签过"。
- **attestation 也是签名**：SBOM、provenance 用 `cosign attest` 挂到 digest 上，验证时按 predicate 类型筛选。
- **透明日志的意义**：keyless 签名会写入 Rekor，验证端可以查"这条签名是否被公开记录过"；没有透明日志，短期证书过期后几乎无法追溯。

### Store and Distribute: Registry Carries the Evidence

- **OCI 1.1 referrers**：签名、SBOM、attestation 作为普通 artifact 存入仓库，通过 referrers API 按 subject digest 反查；不用再依赖"tag 后缀"这种非标准约定（`sha256-xxx.sig` 那类旧写法仍兼容但不如 referrers 干净）。
- **仓库侧能力**：Harbor 2.16 支持 referrers 与仓库过滤，同时做代理缓存与跨实例复制——**复制要检查是否把签名与 attestation 一并复制**，只复制镜像本身会断链，见 [Harbor](/docs/CS/Container/Harbor.md)。
- **拉取路径**：CI、部署清单、Kubernetes 镜像引用都写成 `repo@sha256:...`；`imagePullPolicy` 与 tag 的语义对 digest 不适用（digest 必拉取校验）。

### Scan: Syft, Trivy, Grype

- **Syft**：生成 SBOM（镜像文件系统、目录、仓库），输出 SPDX 或 CycloneDX；关注"能否识别出包管理器之外的二进制内嵌依赖"。
- **Trivy**：扫描镜像/文件系统/仓库/Kubernetes 与 IaC 配置，覆盖 OS 包与多语言依赖；也是 Harbor 内置扫描器的后端。
- **Grype**：Anchore 的漏洞匹配器，常与 Syft 的 SBOM 搭配（Syft 产清单，Grype 对照漏洞库）。
- **结果怎么用**：扫描只回答"已知漏洞有哪些"。按严重级别与"是否有修复版本"过滤，把"存在未修复高危 CVE"的策略决定放到准入或流水线门禁里，而不是指望扫描工具阻断。

### Verify: Admission Is the Gate

- **[Kyverno](/docs/CS/Container/k8s/PolicyEngines.md) `verifyImages`**：在 Pod 准入时校验镜像签名与 attestation；可限定 issuer/subject、公钥、以及要校验的 attestation predicate 类型；1.20 起支持私有 Sigstore 与 GitHub attestations。
- **Sigstore policy-controller**：Sigstore 项目的准入控制器，把 ClusterImagePolicy 声明转成 webhook 校验。
- **Gatekeeper** 不直接做镜像验签，通常配合外部数据或换用 Kyverno/policy-controller；三者选型见 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)。
- **准入策略写法要点**：先 `Audit`/`Warn` 观察一段时间再 `Enforce`；豁免必须显式列出命名空间与理由；对 digest 而非 tag 做匹配。

## Common Pitfalls

- **按 tag 校验等于没校验**：tag 可以被重新推到新 digest；准入、部署清单、复制规则都要用 digest。
- **keyless 不写身份条件**：任何拥有任意 OIDC 身份的人签的镜像都会通过；必须写 issuer + subject 条件。
- **SBOM 不等于安全**：SBOM 完整度取决于工具对语言生态的覆盖；构建时生成的 SBOM 往往比事后扫更准。
- **离线环境**：Fulcio/Rekor 公网不可达时 keyless 签名与验证都会失败，需要自建 Sigstore 栈或改用基于密钥/证书的方案。
- **仓库复制丢证据**：跨仓库复制时确认签名、attestation 一并复现；否则下游准入会拒绝。
- **只签构建产物不签基础镜像**：基础镜像来源也应固定 digest 并在流水线里受控。

## Reading Order

- 镜像与仓库的基础语义：先读 [Docker 镜像](/docs/CS/Container/Docker/image.md)、[Docker 仓库](/docs/CS/Container/Docker/registry.md)，再读 [Harbor](/docs/CS/Container/Harbor.md) 了解带控制面的仓库。
- 准入如何落地：读 [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md) 的 Kyverno / Gatekeeper 对比与准入链路。
- 运行时威胁检测：读 [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)，与本页的"起点可信"互补。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 镜像](/docs/CS/Container/Docker/image.md)
- [Docker 仓库](/docs/CS/Container/Docker/registry.md)
- [Harbor](/docs/CS/Container/Harbor.md)
- [Policy Engines](/docs/CS/Container/k8s/PolicyEngines.md)
- [Runtime Security](/docs/CS/Container/RuntimeSecurity.md)

## References

1. [Sigstore Documentation](https://docs.sigstore.dev/)
2. [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/)
3. [Trivy Documentation](https://trivy.dev/latest/docs/)
4. [Syft — Anchore Documentation](https://oss.anchore.com/docs/reference/syft/)
5. [Notation — Notary Project](https://notaryproject.dev/docs/)
6. [OCI Distribution Specification 1.1 (referrers API)](https://github.com/opencontainers/distribution-spec/blob/main/spec.md)
7. [Kyverno: Verify Images](https://kyverno.io/docs/policy-types/image-verification/)
8. [Kyverno 1.20 release blog](https://kyverno.io/blog/)