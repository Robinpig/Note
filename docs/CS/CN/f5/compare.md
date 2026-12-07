## Introduction

把 F5 放回 ADC 的横向坐标里，才能看清它的取舍。F5 BIG-IP 是**「功能最全、集中式、企业级」**的那一档，代价是复杂度、封闭性、以及对单一厂商的依赖；nginx / HAProxy / Envoy / Caddy 各占一个更窄的位置。选型讨论时最常见的浪费，是拿功能清单比性能数字。

## Positioning

| 维度 | BIG-IP | nginx | HAProxy | Envoy | Caddy |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **形态** | 硬件 / 虚机 / VE / vCMP | 软件 | 软件 | 软件（服务网格侧） | 软件 |
| **L7 能力** | 完整（HTTP/1.1、2、3、WS、gRPC） | 完整（需编译选项） | 完整 | 完整 | 完整 |
| **WAF** | **ASM 内置** | 无（外挂 ModSecurity） | 无 | 无（外挂） | 无（外挂） |
| **SSO / VPN** | **APM 内置** | 无（外挂） | 无 | 无 | 无 |
| **网络层防火墙** | **AFM 内置** | 无 | 无 | 无 | 无 |
| **动态编程** | **iRules（Tcl）** | njs / Lua | 无内建脚本 | Lua / ext_proc | 无 |
| **动态配置** | AS3 / iControl REST | reload + reloadable | Runtime API（Lua） | **xDS** | JSON 配置 |
| **主动健康检查** | **内置** | 开源版无（Plus 有） | 内置 | 内置 | 内置 |
| **会话持久化种类** | 8 种 | 3 种（ip_hash / hash / sticky） | 4 种 | 4 种 | 3 种 |
| **高可用** | **双机冗余 + 浮动 IP** | 无内建（靠编排） | 无内建 | 靠 mesh | 无内建 |
| **横向扩展** | vCMP / 多机 | 多进程 / 多机 | 多进程 / 多机 | xDS 集群 | 多机 |

> [!NOTE]
> **最本质的差别是「F5 卖的是应用交付控制面」**。nginx / HAProxy / Envoy 是**流量代理**，F5 是**应用交付平台**——前者解决「把流量转到哪」，后者解决「业务如何安全、稳定、可控地暴露给用户」。把两者当同一类产品比较性能，是分类错误。

## Configuration Model

| 维度 | BIG-IP | nginx |
| :-- | :-- | :-- |
| 形态 | **对象模型**（virtual server 引用 pool 引用 member） | 指令 + 块，层级继承 |
| 复用单元 | **profile**（同类配置抽出来复用） | `include` / 变量 |
| 变更生效 | 修改对象后需 Save（iRule 除外） | `reload`（SIGHUP） |
| 语法检查 | `tmsh validate` | `nginx -t` |
| 导出配置 | `tmsh show running-config` | `nginx -T` |
| 版本化 / 回滚 | **Next 支持，TMOS 不支持** | 靠 git |

**对象模型的优势**是复用与可视化（一个 profile 被 50 个 VS 引用，改一处生效）；**指令模型的优势**是可读性与文本 diff。F5 在版本化上的缺失（TMOS）曾是运维痛点，Next 用配置版本化补上了。

## Load Balancing

| 维度 | BIG-IP | nginx |
| :-- | :-- | :-- |
| 默认算法 | `round-robin`（可选 smooth 加权） | 平滑加权轮询 |
| 连接数最少 | `least-connections-member` / `-node` | `least_conn`（计入权重） |
| 按 IP 哈希 | **不在池算法里**，走持久化 `hash` / `source_addr` | `ip_hash`（IPv4 前三段） |
| 一致性哈希 | 靠 `hash ... consistent` 类持久化实现 | `hash $key consistent`（ketama） |
| 成员权重 | 有（`weighted-round-robin` 家族） | `weight` |
| 优先级 / backup | 有（priority、ratio） | `backup` |
| 速率限制 | 有（`rate` 方法 + monitor 联动） | `limit_rate`（限带宽，非限连接） |

> [!WARNING]
> **「BIG-IP 有 `ip_hash`」是错的**。BIG-IP 的哈希行为全部落在持久化机制里，且**必须显式挂 persistence profile**。把 nginx 的 `ip_hash` 配置照搬到 BIG-IP 上不生效——这是迁移时最常见的静默失效。

## Persistence

| 机制 | BIG-IP | nginx | 默认 timeout |
| :-- | :-- | :-- | :-- |
| Cookie | `cookie`（insert/rewrite/passive） | `sticky cookie` | BIG-IP 180s / nginx 无 |
| 源 IP | `source_addr` | `ip_hash`（是哈希不是持久化） | BIG-IP 180s |
| 哈希 | `hash`（iRule 计算） | `hash $key` | BIG-IP 180s |
| 目的地址 | `dest_addr` | 无直接对位 | BIG-IP 180s |
| SSL Session ID | `ssl` | 无（nginx 终结 TLS 时用不上） | BIG-IP 300s |
| 通用（任意字节） | `universal` | 无 | BIG-IP 180s |
| MSRDP | `msrdp` | 无 | BIG-IP 300s |
| SIP | `sip` | 无 | — |

**BIG-IP 的持久化种类显著更多**，尤其 `universal` 与 `ssl` 是 nginx 侧没有的能力（nginx 终结 TLS，天然用不到 SSL Session ID 持久化）。

**BIG-IP 有三个 `match-across-*` 开关**（pools / services / virtuals，默认全关），nginx 没有等价物——跨 VS 共享持久化必须显式打开。

## Programming Model

| 维度 | BIG-IP iRules | nginx | Envoy |
| :-- | :-- | :-- | :-- |
| 语言 | **Tcl** | 无（声明式）/ njs（JS）/ Lua | Lua / ext_proc（任意语言） |
| 触发 | **事件**（HTTP_REQUEST、LB_FAILED…） | 声明式指令 / 脚本钩子 | 扩展点（filter / ext_proc） |
| 能力 | **可直接改写流量去向与报文** | njs/Lua 需额外模块 | 强，但需写 filter 或 xDS |
| 内建 | **是** | 需 OpenResty / njs 模块 | 需自建 |
| 热改 | 立即生效（无需 Save） | 需 reload | xDS 推送 |

**iRules 的独特价值在于事件模型的粒度**：`LB_FAILED` 这个事件让「运行时发现后端坏了就换一台重试」成为可能，nginx 侧要用 `proxy_next_upstream` 近似，但要精细控制重试逻辑就得退回 Lua。

**代价**：iRule 在数据路径上逐包执行，性能敏感；且改 iRule 立即生效、无草稿态，生产风险高。

## TLS

| 维度 | BIG-IP | nginx |
| :-- | :-- | :-- |
| 终结 | 有 | 有 |
| **透传（不解密）** | **有**（FastL4 / SSL profile 不终结） | 有（stream + `ssl_preread`） |
| **双向 TLS** | **有**（客户端证书校验） | 有（`ssl_verify_client`） |
| **回源重新加密** | **有**（服务器侧 profile） | 有（`proxy_ssl_*`） |
| 版本控制 | 逐版本开关（`no-tlsv1`） | 允许列表（`ssl_protocols`） |
| 客户端证书细粒度判断 | **走 APM**（CN/OU/SAN） | 需 Lua 脚本 |

**「回源重新加密」是企业场景的刚需**——内网后端往往只支持老 TLS，前端必须给用户 1.3。nginx 能做，但 BIG-IP 是「一个盒子两端策略统一管理」，运维模型更整齐。

## High Availability

这是差距最大的一项：

| 维度 | BIG-IP | nginx / HAProxy / Caddy |
| :-- | :-- | :-- |
| 配置同步 | **内建**（device group） | 无，靠编排工具 |
| 浮动 IP | **内建**（traffic group + GARP / CFE） | 无（靠 keepalived / cloud LB） |
| 故障切换 | **内建**（Force to Standby） | 靠外部编排 |
| 状态镜像 | **内建**（连接镜像、持久化 mirror） | 无 |
| 脑裂防护 | 内建（serial link / network failover） | 靠实现 |

nginx 侧要达到同等能力，需要 **Keepalived + VRRP 或云厂商 LB + Ansible** 的组合——**总成本远高于一台 BIG-IP**。这是硬件 ADC 唯一真正划算的场景：需要浮动 IP、状态同步、且团队没有平台工程能力时。

## Observability

见 [Observability](/docs/CS/CN/f5/observability.md)。核心差异：BIG-IP 提供**会话级记录（APM Session Record）与攻击级追踪（ASM Support ID）**，nginx 侧要自己从日志里拼。

## Cost Model

| 维度 | BIG-IP | 开源方案 |
| :-- | :-- | :-- |
| 许可 | **按模块 + 吞吐 + 平台授权**（成本数量级差异） | 免费 |
| 硬件 | 需要（或用 VE + 许可） | 机器成本 |
| 运维人力 | 需要专业认证工程师 | 需要平台工程能力 |
| 迁移成本 | 高（对象模型与私有体系） | 低 |
| 功能缺口 | — | WAF / SSO / VPN / 浮动 IP 需自建 |

**成本对比的常见错误**：只比许可费，不算「自建等价能力的工程成本 + 长期维护成本」。反过来也不对——**不是所有场景都需要 WAF 和 SSO**，纯静态站点或内部服务用 BIG-IP 是浪费。

## Decision Guide

| 需求 | 推荐 |
| :-- | :-- |
| 需要 WAF / SSO / VPN 一体化，且有专职团队 | **BIG-IP** |
| 需要浮动 IP + 配置同步 + 状态镜像的硬件级 HA | **BIG-IP** |
| 大量应用、模板化部署、需要版本化与回滚 | **BIG-IP Next** |
| Kubernetes Ingress / API 网关、开发者自助 | **NGINX / NGINX One** |
| 跨云多站点、边缘接入、零信任 | **F5 Distributed Cloud** |
| 极致 L4 性能与细粒度统计 | **HAProxy** |
| 服务网格、xDS 动态配置 | **Envoy** |
| 配置极简、自动 HTTPS | **Caddy** |

**一句话结论**：F5 的价值不在「代理性能」，而在**把应用交付所需的安全、接入、冗余、可观测性收进一个控制面**。你的场景不需要这些，就不该付这个钱。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [nginx compare](/docs/CS/CN/nginx/compare.md)
- [Load Balance](/docs/CS/CN/Load%20Balance.md)
- [HAProxy](/docs/CS/CN/Tools/HAProxy.md)

## References

1. [BIG-IP LTM Concepts — Local Traffic Manager](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-concepts-11-6-0/)
2. [BIG-IP LTM Profiles Reference — Session Persistence Profiles](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-profiles-reference-12-1-0/4.html)
3. [F5 Cloud Docs — LB::reselect](https://clouddocs.f5.com/api/irules/LB__reselect.html)
4. [nginx documentation](https://nginx.org/en/docs/)
