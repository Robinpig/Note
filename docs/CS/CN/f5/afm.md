## Introduction

AFM（Advanced Firewall Manager）是 BIG-IP 的**网络层防火墙模块**，工作在 L3/L4，ICSA 认证。它和 ASM 解决的问题完全不同：ASM 判断「这个 HTTP 请求的内容合不合法」，AFM 判断「**这个五元组/IP/端口/地理来源该不该被放进来**」。两者可以挂在同一个 virtual server 上并行工作，但**不共享策略**。

AFM 的能力面：防火墙规则、IP 情报（威胁源黑名单）、DDoS 缓解（机器学习基线 + 动态签名）、协议安全（DNS/SSH/SSL 专项防护）。模块边界与授权见枢纽 [Security Modules](/docs/CS/CN/f5/f5.md?id=security-modules)，本页展开规则模型与 DDoS 机制。

## Rule List and Rule

AFM 的配置单元是 **rule list**——有序规则列表，挂在 self IP / route domain / virtual server 上生效。每条规则的要素：

```shell
tmsh create security firewall rule allow_admin_ssh \
    ip-protocol tcp \
    source { address-lists add { admin_ips } } \
    destination { port-lists add { ssh_22 } } \
    action accept
```

| 要素 | 取值 |
| :-- | :-- |
| **source / destination** | 单地址、地址范围、**地址列表**、端口/端口列表/端口范围、**地理位置（国家代码）**、VLAN |
| **ip-protocol** | `tcp` / `udp` / `icmp` / `icmpv6` 等 |
| **icmp-message** | 仅 ICMP 协议时有效，按 type/code 组匹配 |
| **irule** | 规则命中时可触发一段 iRule |
| **action** | 见下表 |

地址与端口都支持**命名列表**（address list / port list），列表可被多条规则复用——这是管理几百条规则时唯一的可维护方式。

### Rule Actions

| 动作 | 语义 |
| :-- | :-- |
| `accept` | 放行 |
| `accept-decisively` | 放行**并终止后续规则评估** |
| `drop` | 静默丢弃（不回包） |
| `reject` | 拒绝（按协议回 RST/ICMP unreachable） |
| `dismiss` | 跳过本条规则继续评估 |

规则按序评估，规则的**顺序就是语义**：先把例外（accept-decisively）放前面，再放拦截面。列表末尾应有显式的默认动作规则——AFM 默认语境下的「未匹配即放行或拦截」取决于规则列表挂载的 context 配置，不能靠记忆，要看 running-config。

> [!NOTE]
> **firewall rule 与 LTM 的 virtual server 无强制绑定**：规则可以挂在 virtual server 上（只影响该 VS 的流量），也可以挂在 self IP 或 route domain 上（影响整个入口）。排障时先确认规则挂在哪一层——「VS 上没有防火墙策略却被拦」多半是规则挂在了 self IP 层。

## IP Intelligence

内置威胁情报能力：

- **IP 黑名单订阅**——F5 提供的威胁源 feed，自动按类别（bot、malware、attacker 等）拦截来源 IP；
- **feed 更新前先强制本地黑名单**——可在网络边缘或上游路由器就丢弃恶意来源（向 ISP/边缘路由器发信令做 RTBH），让 DDoS 流量在到达数据中心**之前**被截断；
- 黑名单可配白名单豁免——**云厂商健康检查 IP 忘加白名单**是 AFM 上线后的经典误伤。

## DDoS Protection

AFM 的 DDoS 防护是一个反馈闭环，四步机制：

| 机制 | 说明 |
| :-- | :-- |
| **机器学习基线** | 学习「正常」流量模型，偏离基线即告警 |
| **压力监控** | 监控受保护服务器健康度，出现压力迹象即开始缓解 |
| **动态签名** | 针对检测到的威胁来源快速生成专用签名并部署 |
| **缓解评估** | 持续监控服务器状态评估缓解效果，不足则追加签名 |

覆盖的攻击面：SYN Flood、UDP Flood、扫描、畸形报文等 L3/L4 洪水；对应用层慢速攻击（slowloris 类）需要与 LTM 的 DoS profile / ASM 配合。

> [!WARNING]
> **动态签名闭环的延迟特性**：签名是「检测 → 生成 → 部署 → 评估」的循环，对突发超大流量存在首波放行窗口。容量型攻击（1Tbps 级）靠本地 AFM 兜不住，要与上游 ISP / 云端清洗（如 F5 Silverline）配合做「本地 + 云端」分层防御。

## Protocol Security

按协议的专项防护：

| 协议 | 能力 |
| :-- | :-- |
| **DNS** | 协议验证过滤畸形请求与 DNS 攻击，**不消耗 L7 资源**；与 BIG-IP DNS 配合见 [dns](/docs/CS/CN/f5/dns.md) |
| **SSH** | SSH proxy：对 SSH 通道做可视化与控制，防 SSH 隧道数据外泄 |
| **SSL** | 检查/终结 SSL 会话，识别加密掩盖下的攻击（需配合 SSL profile） |

「AFM 能看 SSL」的前提与 ASM 一样：**先解密**。不解密的 SSL 会话只能做会话级元数据分析，看不到载荷。

## Logging

- 日志走 `/var/log/afm`，支持按规则配置日志动作，可外发远程 syslog；
- 攻击事件、被拦截连接、DDoS 缓解动作都有独立报表，可自定义报告与图表做取证分析。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [Security](/docs/CS/CN/f5/security.md)
- [DNS](/docs/CS/CN/f5/dns.md)
- [LTM](/docs/CS/CN/f5/ltm.md)
- [Firewall](/docs/CS/CN/CyberSecurity/Firewall.md)

## References

1. [BIG-IP Advanced Firewall Manager（F5 产品页）](https://www.f5.com.cn/products/modules/advanced-firewall-manager)
2. [借助 F5 BIG-IP AFM 提升效率和安全性（F5 Blog）](https://www.f5.com.cn/company/blog/boost-efficiency-and-security-with-f5-big-ip-advanced-firewall-manager)
3. [Ansible — bigip_firewall_rule module](https://docs.ansible.org.cn/ansible/11/collections/f5networks/f5_modules/bigip_firewall_rule_module.html)
