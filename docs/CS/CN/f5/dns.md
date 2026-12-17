## Introduction

BIG-IP DNS（v12.0 前叫 GTM，Global Traffic Manager）解决的是 LTM 管不了的那一层问题：**用户连哪台 LTM 都还没决定之前，先决定用户去哪个站点**。LTM 的 virtual server 只在一个数据中心内选后端，BIG-IP DNS 站在 DNS 解析层，按地理位置、链路质量、站点健康度把域名解析到不同数据中心里不同的 virtual server IP——这就是 GSLB（Global Server Load Balancing）。

BIG-IP DNS 是 TMOS 上的一个**独立授权模块**，不是独立产品线（见枢纽 [Product Lines](/docs/CS/CN/f5/f5.md?id=product-lines)），与 LTM 共用同一套 TMSH / iControl REST 自动化接口。

## Object Model

三层对象结构：

```
Wide IP（一个 FQDN，如 www.example.com，限定记录类型）
├── Pool（一组 virtual server 的集合，可跨数据中心）
│   └── Virtual Server（ip:port，可自动发现或手工定义）
└── iRule（可选，挂 Wide IP）
```

要点：

- 一个 virtual server 可以属于多个 pool，一个 pool 可以被多个 wide IP 调用；
- 只有**预先定义或被自动发现**的 virtual server 才能被调用——LTM 上的 virtual server 通过 big3d 自动发现机制注册到 BIG-IP DNS；
- Wide IP 的记录类型限定：`A` / `AAAA` / `CNAME` / `MX` / `NAPTR` / `SRV`；
- 解析结果的 **TTL 默认 30 秒**，可手工修改——这个值直接决定「DNS 层故障切换的最坏收敛时间」，是 GSLB 容量与可用性规划的核心参数。

## Three-Level Load Balancing

Wide IP 选 pool、pool 选 virtual server，每层都是三级算法链：

| 层级 | 语义 |
| :-- | :-- |
| `preferred`（首选） | 动态或静态算法；选不出有效结果时降级 |
| `alternate`（备用） | **只能静态算法**（轮询、权重等）；preferred 依赖的探测数据未就绪时启用 |
| `fallback`（回退） | **不再校验解析结果是否可用**，直接回复一个结果——通常配 fallback IP 兜底 |

典型组合：preferred 用 `rtt`（动态探测链路往返时间），探测数据没收集齐时 alternate 用静态轮询顶上，fallback 返回固定 IP。

常用算法：

| 算法 | 类型 | 说明 |
| :-- | :-- | :-- |
| `round-robin` | 静态 | 轮询 |
| `ratio` / `weight` | 静态 | 加权 |
| `topology` | 静态（按记录表） | 见下节 |
| `rtt` / `completion-rate` / `packet-rate` | 动态 | 基于对 LDNS 的探测指标 |
| `global availability` | 静态 | 固定优先级，第一个可用就用第一个 |

> [!WARNING]
> **`global availability` 的恢复是回切式的，且带坑**：主 VS 恢复后解析自动切回主站点。如果主备站点之间**没有数据复制**，应用在主站点恢复瞬间会拿到「旧数据」——必须由管理员评估，选流量低谷手工恢复。这类「DNS 正常但业务数据错误」的故障，根因十有八九在回切语义上。

## Topology

Topology 是 BIG-IP DNS 最常用的智能解析手段：**按 LDNS（用户的递归解析器）来源匹配记录，返回地理或运营商上最近的 virtual server**。电信用户解析到电信站点、联通用户解析到联通站点，解决的就是南北互访慢的问题。

匹配语义是评分制：

- 每条 topology 记录是 `ldns(request source) : server(destination)` 的组合，命中后给该 VS 打 **score/weight**；
- 按分数高低选 VS，**分数相同按轮询**；
- **一旦命中某条 topology 记录，后面的记录不再匹配**——记录顺序就是优先级；
- Wide IP 层选 pool 时若无匹配记录，**回落到轮询**；pool 层选 VS 时若无匹配记录，**回落到 alternate 算法**。

> [!TIP]
> 个别客户端被解析到错误站点（如联通用户拿到电信地址）时，先怀疑 topology 条目被设计外的记录抢匹配，为例外网段**加一条精确匹配的高分记录**是标准修法。

地理库默认在 `/usr/share/GeoIP/`（IPv4 提供大洲/国家/市县/运营商/组织，IPv6 到国家），更新文件放 `/shared/GeoIP/`。自定义 topology 记录存于 `bigip_gtm.conf`。

## Probing and Metrics

动态算法依赖探测数据，链路结构：

- **big3d**——部署在各数据中心的探测代理，收集链路与路径属性，是智能选路的数据来源；
- **Links**——数据中心到互联网的链路对象，多链路时可配权重分担承载量；监控器两类：`bigip_link`（从 TMM 的 mcpd 取吞吐等真实数据，不止 up/down）、`gateway_icmp`（ICMP 探测可用性）；
- 单数据中心单链路可以不配 links；多链路必须配，否则解析结果没有链路健康依据。

## Persistence

DNS 层的持久化保证「同一客户端区域重复解析得到同一站点」：

| 参数 | 说明 |
| :-- | :-- |
| `persistence` | 是否启用 Wide IP 持久化 |
| `persist_cidr_ipv4` / `persist_cidr_ipv6` | LDNS 地址按掩码聚合（如 /24、/120），同网段共享持久化 |
| `persistence_ttl` | 持久化条目存活时长 |

与 LTM 持久化的差别：这里的持久化对象是**解析结果**（哪个 IP），而不是连接；聚合掩码是按 LDNS 而不是按终端用户 IP——终端用户的真实地址在 DNS 解析路径上本来就不可见，可见的只有递归解析器的地址。

## DNSSEC and iRules

- **DNSSEC**：可选项，为 DNS 应答加数字签名，防 DNS 劫持与 cache poisoning；可部署在传统 DNS 服务器之前，为既有基础设施补签名能力。
- **iRules**：可挂在 Wide IP 上，按请求来源、域名、查询类型改写解析行为——GSLB 层的灵活性与 LTM 侧的 iRules 同源同模型。
- **SNMP / MIB**：BIG-IP DNS 内置 SNMP 代理与 MIB，可被 Zabbix / PRTG 等直接读取解析统计。

## Interaction with AFM

DNS 解析服务本身是攻击热点（UDP 53 放大反射、畸形报文、NXDOMAIN 洪水）。BIG-IP DNS 前面通常叠加 [AFM](/docs/CS/CN/f5/afm.md) 的 DNS 协议防护：AFM 的 DNS DDoS 防护在协议层滤掉格式错误的请求，**不消耗第 7 层资源**，两层分工是「AFM 挡脏流量，BIG-IP DNS 做智能解析」。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [AFM](/docs/CS/CN/f5/afm.md)
- [LTM](/docs/CS/CN/f5/ltm.md)
- [DNS](/docs/CS/CN/DNS.md)
- [HA](/docs/CS/CN/f5/ha.md)

## References

1. [BIG-IP DNS / GTM — Wide IP, Pool 与智能 DNS 基础](https://cfanz.cn/resource/detail/pJJDZNmyYBnZo)
2. [BIG-IP DNS — 智能解析算法与 Topology](https://cfanz.cn/resource/detail/DKKvkwKGmAjOB)
3. [F5 售后服务一点通：Topology 负载应用问题](https://www.10100.com/article/45302269)
4. [Ansible — bigip_gtm_wide_ip module](https://docs.ansible.org.cn/ansible/latest/collections/f5networks/f5_modules/bigip_gtm_wide_ip_module.html)
