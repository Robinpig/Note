## Introduction

安全工程（Security Engineering）研究的是**把安全从"上线前扫一次漏洞"变成贯穿需求、设计、编码、构建、发布、运行全生命周期的工程活动**。它的目标不是"零漏洞"（做不到），而是让系统在真实的攻击面前可防御、可检测、可恢复、可追责。

读这一页前先校准四处直觉：

- **安全是属性，不是阶段**。安全不能只在提测前加一次扫描；越晚发现，修复成本越高，架构性的安全缺陷几乎无法靠补丁修复。
- **威胁模型比漏洞扫描更早**。扫描器只能发现已知模式的缺陷，威胁建模回答的是"谁会攻击我、从哪进来、偷走什么、怎么防"。
- **默认安全、最小权限、纵深防御**。默认放开再补锁，一定会漏；每一层都假设上一层会被突破。
- **没有绝对安全，只有成本和风险的平衡**。安全投入要和资产价值、威胁概率匹配，安全措施本身也会带来性能与体验成本（见 [SystemDesign](/docs/CS/SE/SystemDesign.md) 的取舍图）。

![安全贯穿软件生命周期](./img/secure-sdlc.svg)

<p>图 1. 安全贯穿软件生命周期：六个阶段的安全活动与门禁，以及 STRIDE 威胁建模与供应链合规两条主线。</p>

## Secure SDLC

| 阶段 | 安全活动 | 产出 / 门禁 |
| :-- | :-- | :-- |
| 需求 | 识别资产、合规要求、隐私与权限需求；安全验收标准 | 安全需求清单、数据分类分级 |
| 设计 | 威胁建模（STRIDE）、信任边界划分、认证授权方案、密钥与敏感数据方案 | 威胁模型、架构安全评审记录 |
| 编码 | 安全编码规范、输入校验与输出编码、参数化查询、密钥禁入代码库 | 静态检查（SAST）、秘钥扫描（Secret Scanning） |
| 构建 | 依赖漏洞扫描（SCA）、SBOM 生成、制品签名、构建环境隔离 | 依赖门禁、SBOM、签名制品 |
| 测试 | DAST、IAST、渗透测试、安全测试用例 | 漏洞清单与修复验证 |
| 发布 | 发布审批、灰度观察、回滚预案、最小权限部署 | 发布清单、运行时防护（RASP / WAF） |
| 运行 | 漏洞管理 SLA、日志审计、密钥轮换、应急响应 | 安全事件单、复盘与加固 |
| 退役 | 数据安全删除、凭证与证书吊销、域名与存储清理 | 下线清单 |

## Threat Modeling

威胁建模是**结构化的"假设自己是被攻击者"**。常见流程：

1. **画数据流图（DFD）**：外部实体、处理过程、数据存储、数据流，标出**信任边界**（用户浏览器到网关、网关到内网、服务到数据库）；
2. **找威胁**：用 STRIDE 逐类过一遍每个元素与数据流；
3. **评估与优先级**：按资产价值 × 攻击难度 × 利用后果排序，优先处理跨信任边界、涉及敏感数据与资金的高风险项；
4. **设计对策**：消除（去掉攻击面）→ 缓解（加控制）→ 转移（保险/第三方）→ 接受（登记风险），每条对策落到需求或任务。

| STRIDE | 威胁 | 破坏的安全属性 | 典型对策 |
| :-- | :-- | :-- | :-- |
| S — Spoofing | 冒充他人/服务 | 认证 | 多因素认证、mTLS、短时令牌 |
| T — Tampering | 篡改数据或请求 | 完整性 | 签名、MAC、参数校验、权限校验 |
| R — Repudiation | 抵赖操作 | 不可否认性 | 审计日志、操作留痕 |
| I — Information Disclosure | 泄露敏感信息 | 机密性 | 加密、脱敏、最小权限、避免信息外泄 |
| D — Denial of Service | 拒绝服务 | 可用性 | 限流、降级、冗余、资源配额 |
| E — Elevation of Privilege | 越权提权 | 授权 | 最小权限、服务端鉴权、越权测试 |

## Core Controls

- **认证（Authentication）**：确认"你是谁"——密码 + 多因素、OIDC/OAuth 2、mTLS、会话与令牌有效期；避免自己实现加密协议与口令存储（用 bcrypt/Argon2 等成熟实现）。
- **授权（Authorization）**：确认"你能做什么"——RBAC / ABAC / ReBAC，**服务端强制校验**，前端隐藏按钮不算权限控制；每个接口默认拒绝、显式放行，防止越权（IDOR）。
- **输入校验与输出编码**：白名单校验、参数化查询防 SQL 注入、模板自动转义防 XSS、命令执行禁止拼接、文件上传校验类型与隔离存储；安全边界上不信任任何外部输入（包括服务间调用）。
- **加密与密钥管理**：传输用 TLS，存储用 KMS / 密钥托管；密钥不落代码、不进日志、定期轮换；密码学原语与 PKI 见 [Security](/docs/CS/Security/Security.md) 与 [CyberSecurity](/docs/CS/CN/CyberSecurity/CyberSecurity.md)。
- **敏感数据与隐私**：分类分级、最小采集、脱敏存储与展示、日志脱敏、审计留痕；满足合规（个人信息保护、数据出境、留存期限）。
- **纵深防御**：网络隔离、网关防护、应用鉴权、数据加密、审计监控多层设防，任何一层都不被当作唯一防线。

## Application Security Testing

| 手段 | 做什么 | 什么时候用 | 局限 |
| :-- | :-- | :-- | :-- |
| 安全代码评审 | 人看设计与实现中的权限、注入、密钥、反序列化问题 | 关键变更、新增外部入口 | 依赖评审者经验，难以规模化 |
| SAST | 静态扫描源码中的危险模式和污点传播 | 提交/合并前门禁 | 误报多，看不到运行时逻辑 |
| SCA | 扫描第三方依赖的已知漏洞与许可证 | 每次构建与定时巡检 | 依赖漏洞库时效，传递依赖难管理 |
| DAST | 从外部对运行中的应用发攻击请求 | 预发环境、定时任务 | 覆盖面受爬虫与用例限制，不能看源码 |
| IAST | 在运行时插桩分析污点数据流 | 测试环境 | 需要埋点与流量覆盖 |
| 渗透测试 | 人工模拟真实攻击链 | 重大版本、合规要求 | 成本高、周期长、只能抽样 |
| RASP | 运行时拦截应用层攻击行为 | 生产兜底防护 | 性能开销与误拦截风险，不能替代修漏洞 |

漏洞入口与利用手法的系统整理见 [Vulnerability Analysis](/docs/CS/Security/Vulnerability_Analysis.md)；OWASP Top 10 与 ASVS 可作为检查清单（见 References）。

## Supply Chain Security

现代应用的多数代码来自第三方依赖与构建工具链，攻击者会挑选最薄弱的一环：

- **依赖治理**：锁定版本、删除不必要依赖、优先维护活跃且来源可信的包、警惕拼写混淆（typosquatting）与依赖投毒；
- **SBOM（软件物料清单）**：每次构建生成依赖清单（SPDX / CycloneDX），漏洞爆发时能快速定位受影响制品；
- **制品签名与来源证明**：镜像与制品的签名验证（Sigstore / Cosign），只允许签名制品进入生产；
- **构建环境安全**：CI/CD 凭据最小权限、构建隔离、禁止从不可信 PR 读取密钥、流水线配置本身受代码评审；
- **SLSA 等级**：用 SLSA 框架分级评估构建完整性与来源可信度，从级别 1 逐步提升。

## Open Source Compliance

开源治理关注"用了什么许可证、会不会把公司代码拖进传染范围"：

- 常见许可证：MIT / BSD / Apache-2.0 宽松，允许闭源商用（需保留版权声明）；GPL / AGPL 具传染性，AGPL 甚至在网络服务场景也可能要求开源；LGPL 主要约束库本身；
- **义务合规**：保留 LICENSE 与 NOTICE、标注修改、提供源码（若许可证要求）；
- **自动化扫描**：在 CI 中对依赖做许可证扫描，建立白名单与例外审批流程；不明许可证的依赖默认禁用；
- 开源引入同样要评估维护活跃度、安全响应能力与社区风险（"供应商"视角）。

## Runtime and Operations

- **入口防护**：WAF 拦通用 Web 攻击与 CC 流量，但它只看流量特征、不感知应用上下文，容易被变形请求绕过；应用层可搭配 RASP（运行时感知应用动作与身份），两者局限与 MSA 访问策略见 [Distributed Architecture](/docs/CS/Distributed/Architecture.md)。
- **漏洞管理 SLA**：按严重级别约定修复时限（如严重 24 小时、高危 7 天、中危 30 天），定期扫描与回归验证；
- **安全监控与应急**：异常登录、越权访问、敏感数据访问量突增、密钥泄露告警，纳入 [Incident](/docs/CS/SE/Incident.md) 流程；安全事件要保留证据链与取证流程；
- **账号与密钥生命周期**：离职回收、临时凭据、最小权限、定期轮换、离任与外包审计。

## Common Pitfalls

| 坑 | 表现 | 正确做法 |
| :-- | :-- | :-- |
| 前端鉴权当后端鉴权 | 接口没有任何服务端权限校验，改个 ID 就能看别人数据 | 服务端默认拒绝、逐接口授权、越权测试 |
| 密钥进代码库 | 数据库密码、API Key 写死在配置或代码里 | 密钥托管/KMS、环境变量或 Secret 管理、Secret 扫描 |
| 只扫不做威胁建模 | 扫描器绿色就以为安全，业务逻辑越权完全没发现 | 需求与设计阶段做 STRIDE，重点评审信任边界 |
| 依赖漏洞无限堆积 | 只告警不修复，也不知道哪个制品受影响 | 依赖门禁 + SBOM + 漏洞 SLA |
| 自己造加密算法 | "自定义加密"或 ECB 模式、硬编码 IV | 使用成熟库与 AEAD 模式，遵循密码学最佳实践 |
| 过度信任内网 | 内网服务之间无认证、无授权、无加密 | 零信任思路：服务间认证与最小权限（见 [Distributed Architecture](/docs/CS/Distributed/Architecture.md)） |
| 安全拖到最后 | 上线前才找安全评审，发现需要重构架构 | 安全活动左移到需求与设计，设为发布门禁 |

## Links

- [Engineering](/docs/CS/SE/Engineering.md)
- [Release](/docs/CS/SE/Release.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [Incident](/docs/CS/SE/Incident.md)
- [Security](/docs/CS/Security/Security.md)
- [Vulnerability Analysis](/docs/CS/Security/Vulnerability_Analysis.md)

## References

1. [OWASP Top 10](https://owasp.org/www-project-top-ten/)
2. [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
3. [Microsoft: Threat Modeling — STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)
4. [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/)
5. [NIST Secure Software Development Framework](https://csrc.nist.gov/projects/ssdf)
6. [SPDX](https://spdx.dev/)