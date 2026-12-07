## Introduction

F5 的安全能力横跨三个**互相独立授权、策略模型完全不同**的模块。把它们混为一谈是 F5 部署里最常见的认知错误——「我们上了 F5 所以有 WAF」这句话在技术上通常不成立。

| 模块 | 防护面 | 策略对象 | 核心判据 |
| :-- | :-- | :-- | :-- |
| **ASM** | L7 应用层 | security policy | 请求内容是否在「已学习的合法集合」内 |
| **APM** | L7 身份接入 | access policy | 访问者身份与访问条件是否满足 |
| **AFM** | L3/L4 网络层 | firewall policy | 五元组与 IP 信誉是否合规 |

## ASM: Application Security Manager

ASM 是 F5 的 WAF，核心心智模型是 **「学习 → 阻断」两段式**。

### Learning and Blocking

ASM 的工作方式是先观察真实流量，自动生成描述这个应用的安全策略，再切换到阻断模式。

**Enforcement Mode（执行模式）**：

| 模式 | 行为 |
| :-- | :-- |
| `transparent` | 只记录违规，**不阻断**任何请求 |
| `blocking` | 阻断被标记为 block 的违规 |

**Learning Mode（学习模式）**：

| 模式 | 行为 |
| :-- | :-- |
| `automatic` | ASM 自动学习并自动应用建议 |
| `manual` | ASM 提建议，人工在 Traffic Learning 界面确认接受/删除/忽略 |
| `disabled` | 完全不学习，所有 violation 的 Learn 标记失效 |

**Learning Speed**：`fast` / `medium`（默认）/ `slow`，实质是调整学习阈值的高低。

> [!WARNING]
> **在 learning mode（或 transparent 模式）下，ASM 不会阻断任何攻击**。这是 ASM 部署事故的头号根因：策略建好就以为生效了，实际还在学习期。切换到 blocking 需要 Enforcement Readiness Period 结束，且——**如果是手工创建的策略，需要人工手动切换**；只有 Automatic 策略构建方式才会自动切换。

### Violation Flags

每个 violation 有三个独立标记：

| 标记 | 效果 |
| :-- | :-- |
| `Learn` | 生成学习建议（但对返回 400 / 404 状态码的请求**不生成**建议） |
| `Alarm` | 标记请求为非法，计入 Charts、系统日志 `/var/log/asm`、以及 logging profile 配置的远端日志 |
| `Block` | 仅当策略处于 blocking 模式 **且** 实体被 enforce 时才真正阻断，并向客户端返回带 **Support ID** 的响应页 |

> [!NOTE]
> **只有 `Block` 标记 + blocking 模式 + enforce 状态三者同时满足才阻断**。设了 Block 但模式是 transparent，等于没设。

### The Encryption Problem

**ASM 无法检查加密内容**。要保护 HTTPS 应用，必须让 BIG-IP **先解密**：

```
客户端 --TLS--> [BIG-IP 解密] --> [ASM 明文检查] --> 后端
```

这意味着：

- 客户端侧必须配 SSL profile（终结 TLS）；
- **ASM 策略必须挂在 HTTPS virtual server 上**——挂在对应的 HTTP virtual server 上对 HTTPS 流量无效；
- 有人会问「HTTPS 走 443，怎么还有 HTTP 的 VS」——很多部署里同一服务同时暴露 80 和 443，ASM 只保护 443 那条。

这是「ASM 上了但没挡住攻击」的第二大根因。

### Policy Types

| 类型 | 来源 | 适用 |
| :-- | :-- | :-- |
| **Automatic**（推荐） | Policy Builder 模板 + 自动学习 | 快速上线 |
| **Manual** | 人工定义实体 | 已知应用结构 |
| **Enhanced / OWASP** | 选定的策略模板 | 需要特定合规基线（如 OWASP Top 10） |

签名集（signature set）可独立启用 `learn` / `alarm` / `block`，如 `AllSignatures`、`ApacheStrutsSignatures`、`ApacheTomcatSignatures`、`CiscoSignatures`。

## APM: Access Policy Manager

APM 管的是**访问控制与身份**，能力范围包括 SSO、VPN（SSL / IPSec / Remote Access）、强制认证（MFA）、以及把认证结果作为后端应用可见的身份信息传递。

### Access Policy

APM 的策略是一条**有序的决策链**，每一步是一个 item：

```
Start
 → Logon Page（输入用户名密码）
 → AD Auth（后端认证）
 → Resource Assign（分配资源）
 → Allow
```

分支能力靠 item 内的 **conditions**（条件）实现：Per-Variable Session、LDAP Group、HTTP Header、Client Certificate、Radius 等。

### Access Profile 与 Policy

- **access profile** 挂在 virtual server 上（对 L4 VS 用 `access-policy` 附件，对 L7 用 APM profile）；
- **access policy** 定义实际流程；
- **per-session / per-request** 变量是策略内共享数据的载体。

### Client Certificate

APM 是消费**客户端证书属性**的正确位置：判断 CN / OU / SAN / 发行者，都在 access policy 的条件里做。LTM 层只能终结和校验，做不了这种细粒度判断（见 [SSL](/docs/CS/CN/f5/ssl.md)）。

### APM 与 Session

APM 会话有独立的生命周期与超时配置，与 LTM 的连接超时是两套机制。常见问题：

- APM 会话超时后，用户被踢回登录页——这与持久化超时是不同的事；
- 资源分配的 URL 重写（`/my.policy` 之类的 session cookie 路径）需要 APM 与后端应用对齐，否则 302 循环。

## AFM: Advanced Firewall Manager

AFM 是网络层防火墙，工作在 L3/L4，判据是**五元组 + IP 信誉 + 应用识别**，与 ASM 的「内容合法性」完全不是一个维度。

| 特性 | 说明 |
| :-- | :-- |
| **规则列表** | 按顺序匹配，first-match 语义 |
| **IP 列表** | 命名地址集合，可被规则引用 |
| **Application** | 应用识别（基于签名），决定允许的协议 |
| **Bot Defense** | 爬虫识别与分类（Traffic 类 / 恶意类 / 良好类） |
| **DOS / L3-L7 防护** | SYN flood 防护等 |
| **日志** | 独立的 AFM 日志与过滤器 |

**AFM 与 ASM 的关系是并行的，不是互补的**：AFM 挡的是「不该到这个 IP 的流量」，ASM 挡的是「这个 URL 里的内容不对」。两者可以同时挂在同一个 virtual server 上（ASM 挂 L7，AFM 挂 L3/L4），但它们**不共享策略**，配置与告警要分别处理。

## Module Boundaries and Licensing

| 维度 | 说明 |
| :-- | :-- |
| **独立授权** | LTM / ASM / APM / AFM / PEM / DNS 各自独立 license |
| **资源竞争** | 多模块共享同一台设备的 CPU 与内存；8 GB 平台上最多只能同时跑三个模块，且 ASM/APM 属于内存密集型 |
| **vCMP 隔离** | 物理隔离的唯一可靠手段：给不同租户不同的 vCMP guest，各跑各的模块 |

> [!WARNING]
> **8 GB 平台的模块组合限制是硬约束**：8 GB 可用内存的 guest 最多配三个模块；如果同时开 APM 与 SWG，LTM 必须设为 None。低于 8 GB 高于 4 GB 的 guest 规则更严。这是容量规划时经常被忽略的一层。

## Comparison with nginx

nginx 生态里没有对位产品：

| 能力 | nginx 侧对应物 |
| :-- | :-- |
| ASM（WAF） | ModSecurity + OWASP CRS（**独立于 nginx 进程**，性能与误报调优体验完全不同） |
| APM（SSO/VPN） | oauth2-proxy、Authelia、Keycloak（**架构位置完全不同：认证在 nginx 之前还是之后**） |
| AFM（网络层防火墙） | 无（nginx 不是防火墙） |

**关键差别在部署形态**：nginx 侧的 WAF 是「旁挂的另一个进程」，而 F5 的 ASM 是「在同一条数据路径上、TLS 解密之后」。这决定了 nginx 侧的 WAF 看不到 HTTPS 内容（除非 nginx 自己终结 TLS 且转发给 WAF），而 ASM 默认就在明文路径上。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [SSL](/docs/CS/CN/f5/ssl.md)
- [LTM](/docs/CS/CN/f5/ltm.md)
- [CyberSecurity](/docs/CS/CN/CyberSecurity/CyberSecurity.md)
- [Firewall](/docs/CS/CN/CyberSecurity/Firewall.md)

## References

1. [Changing How a Security Policy Is Built (BIG-IP ASM 21.1.0)](https://techdocs.f5.com/en-us/bigip-21-1-0/big-ip-asm-implementations/changing-how-a-security-policy-is-built.html)
2. [Configuring Security Policy Blocking (ASM 13.0.0)](https://support.f5.com/kb/en-us/products/big-ip_asm/manuals/product/asm-implementations-13-0-0/26.html)
3. [BIG-IP 17.0.0 Release Notes — General Information](https://techdocs.f5.com/en-us/bigip-17-0-0/big-ip-release-notes/big-ip-general.html)
4. [BIG-IP ASM — Learning and Blocking Settings](https://support.f5.com/kb/en-us/products/big-ip_asm/manuals/product/asm-implementations-13-0-0/)
