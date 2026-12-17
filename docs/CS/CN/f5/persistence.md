## Introduction

会话持久化（persistence）是 BIG-IP 最容易配错的一块。配置项不多，但**八种机制、两套 timeout 默认值、与 OneConnect 的正交关系**，三者叠加后产生的现象往往与直觉相反。本页按「机制 → 默认值 → 与其它机制的耦合」三层讲清楚。

## Eight Mechanisms

| 机制 | 依据 | 协议 | 默认 timeout |
| :-- | :-- | :-- | :-- |
| `cookie` | HTTP Cookie | 仅 L7 | **180 秒** |
| `source_addr` | 源 IP 地址 | L4 / L7 | **180 秒** |
| `dest_addr` | 目的 IP 地址 | L4 / L7 | **180 秒** |
| `hash` | iRule 计算的哈希值 | L7 | **180 秒** |
| `universal` | 任意报文片段（UIE 提取） | L7 | **180 秒** |
| `ssl` | SSL Session ID | 非终结 SSL 会话 | **300 秒** |
| `msrdp` | MSRDP 会话 | TCP | **300 秒** |
| `sip` | SIP 消息 | UDP / SCTP / TCP | 依实现 |

> [!WARNING]
> **两套默认值**：cookie / hash / dest_addr / source_addr / universal 是 **180 秒**，MSRDP 与 SSL 是 **300 秒**。这六种与两种分属不同历史实现，文档里常并列写成「180 秒」而漏掉后两种。

## Cookie Persistence

三种模式：

| 模式 | 行为 | 说明 |
| :-- | :-- | :-- |
| `insert` | BIG-IP **自己**插入 Cookie，编码池成员信息 | 后端完全不知道持久化的存在；Cookie 名由 profile 指定 |
| `rewrite` | 后端返回的同名 Cookie **被替换**为池成员信息 | 后端需自己发同名 Cookie |
| `passive` | BIG-IP 只**读取**已有 Cookie，不插入 | 后端需自己实现 Cookie 逻辑 |

三者的选型判据很直接：**后端能不能改**。不能改就用 `insert`；能改且已有会话机制就用 `passive` 或 `rewrite`。

```shell
tmsh create ltm profile persistence cookie_p \
    defaults-from cookie \
    mode insert \
    cookie-name BIGIPCookie \
    timeout 3600
```

> [!NOTE]
> `cookie` 持久性**只适用于 L7 virtual server**。L4 / FastL4 上没有 Cookie 可言。

### Cookie 的两个必查项

1. **Cookie 名不能有空格**——BIG-IP 不接受带空格的 Cookie 名。
2. **TIMEOUT 的语义**：`timeout 0` 表示**立即过期**（`immediate`），会话在下一次请求就重新分配；`timeout` 大于 0 才是持久化时长。**「持久化超时 = 0」不是「关闭持久化」**——`persist none` 才是关闭。

## Source Address Affinity

又称 simple persistence，只看源 IP：

```shell
tmsh create ltm profile persistence source_addr_p \
    defaults-from source_addr \
    timeout 180
```

它的**致命弱点**是 NAT：所有客户端共享一个出口 IP 时，持久化表里只有一条记录，所有用户被永久粘在同一台后端。F5 官方与社区的共识都是：**Web 场景用 cookie，不要用 source_addr**。

`source_addr` 支持 **mask** 参数，把一段源 IP 视为同一个会话：

```shell
tmsh modify ltm profile persistence source_addr_p mask 255.255.255.0
```

mask 只对 source_addr 类机制有效。

## Universal Persistence

由 Universal Inspection Engine 提取报文中的任意字节序列作为会话标识，用于私有协议：

```shell
tmsh create ltm profile persistence universal_p \
    defaults-from universal \
    timeout 180
```

配合 iRule 的 `persist universal` 使用。机制强大但代价是**每个包都要做内容扫描**，性能开销显著——私有协议场景才值得。

## SSL Persistence

跟踪**未被 BIG-IP 终结**的 SSL 会话，用 SSL Session ID 做键：

```shell
tmsh create ltm profile persistence ssl_p \
    defaults-from ssl \
    timeout 300
```

**关键前提**：这只对 pass-through 的 SSL 有意义。如果 BIG-IP 终结了 TLS（`ssl` profile 在客户端侧），它**已经能看到明文**，此时用 cookie 或 `source_addr` 更合适。

SSL 持久化与 source_addr 组合是经典搭配：SSL Session ID 超时或客户端不返回 Session ID 时，回落到源 IP 定位。

## Matching and Scope

persistence profile 上有一组容易忽略的开关：

| 选项 | 默认 | 作用 |
| :-- | :-- | :-- |
| `match-across-pools` | 关闭 | 允许命中**其它池**里的持久化记录 |
| `match-across-services` | 关闭 | 允许跨 virtual server 命中 |
| `match-across-virtuals` | 关闭 | 允许跨 virtual 命中 |
| `mirror` | 关闭 | 把持久化记录**镜像到 HA 备机** |
| `override-connection-limit` | 关闭 | 持久化客户端不受成员连接数限制 |

> [!NOTE]
> **`mirror` 值得单独说**：默认关闭意味着**故障切换后持久化表是空的**，客户端会被重新分配到任意后端。对有状态应用（购物车、登录态）这是故障切换时的业务中断源。开启 `mirror` 后记录会随配置同步一起到备机，故障切换后仍能命中原节点。

三个 `match-across-*` 默认全关，意味着**持久化表是按 virtual server / pool 隔离的**。跨 virtual server 想共享持久化（比如 HTTP 与 HTTPS 两个 virtual 指向同一后端），必须显式打开对应开关——否则同一个用户的 HTTPS 请求和 HTTP 请求会落到不同后端，表现为「登录后偶尔掉线」。

## Timeout Semantics

三条必须记清：

1. **从空闲起算**，不是从创建起算。任何流量都会重置计时器。
2. **超时后重新走池算法**，用户被分到另一台后端。对有状态应用就是「掉登录态」。
3. **应略大于应用自身的会话超时**。应用 20 分钟超时，持久化给 25 分钟——反过来给就等于人为制造掉线。

## Persistence and iRules

不一定要用 profile，iRule 也能逐请求指定持久化：

```tcl
when HTTP_REQUEST {
    if { [HTTP::cookie "session_version"] eq "2" } {
        persist cookie insert "MYCOOKIE" 1800
    }
}
```

`persist` 命令族支持：`none` / `cookie` / `source_addr` / `simple` / `dest_addr` / `sticky` / `ssl` / `msrdp` / `uie` / `universal` / `hash` / `carp` / `sip`，以及直接操作持久化表的 `persist add` / `persist lookup` / `persist delete`。

> [!NOTE]
> `persist none` 是**关闭当前连接的持久化**（无论 profile 是否开启），直到连接关闭或遇到另一个 `persist` 命令。这给了 iRule 精细控制的入口。

## Interaction with OneConnect

这一层耦合是排障时最容易漏掉的：

```
持久化决定 → 请求发往哪台后端（成员）
OneConnect 决定 → 复用哪条已建立的服务端连接
```

开启 OneConnect 后，LTM 复用连接池里的现存连接，**这条连接指向的成员未必是持久化表命中的那个**。表现为：

- 监控里看到流量分布与 cookie 里的成员编码不一致；
- 用户被固定到 A 机，但请求实际由 B 机的连接处理。

判断方法：临时关闭 OneConnect，现象消失即定位。

## Debugging

```shell
# 列出持久化表
tmsh show ltm persistence

# 查某个客户端的持久化记录
tmsh show ltm persistence source_addr

# 手动删记录（排障用）
tmsh delete ltm persistence source_addr 10.1.1.1
```

F5 官方排障路径是「先看持久化表，再看池成员状态，最后看 monitor」——**顺序不能反**：池成员是 up 但持久化指向一个已 down 的成员，是最常见的一类「502 但成员看起来都健康」。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [LTM](/docs/CS/CN/f5/ltm.md)
- [iRules](/docs/CS/CN/f5/irules.md)
- [nginx upstream](/docs/CS/CN/nginx/upstream.md)
- [Load Balance](/docs/CS/CN/Load%20Balance.md)

## References

1. [BIG-IP LTM Profiles Reference — Session Persistence Profiles](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-profiles-reference-12-1-0/4.html)
2. [TMSH Reference — ltm persistence ssl](https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/ltm/ltm_persistence_ssl.html)
3. [TMSH Reference — ltm rule command persist](https://clouddocs.f5.com/cli/tmsh-reference/v13/modules/ltm/ltm_rule_command_persist.html)
4. [BIG-IP LTM Concepts — Local Traffic Manager](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-concepts-11-6-0/)
