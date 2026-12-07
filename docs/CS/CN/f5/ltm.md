## Introduction

LTM（Local Traffic Manager）是 BIG-IP 的核心模块，也是唯一一个**几乎所有其它模块都依附其上**的模块——ASM、APM、AFM 的策略最终都挂到 virtual server 上。LTM 的对象模型比 nginx 的指令模型复杂，但结构上是同构的：virtual server ≈ `server` + `location`，pool ≈ `upstream`，profile ≈ 一堆独立配置文件。

## Virtual Server

virtual server 是流量入口。它是「监听地址 + profile 集合 + 默认 pool + 可选 iRule / policy」的组合：

```shell
tmsh create ltm virtual vs_https \
    destination 10.10.10.100:443 \
    ip-protocol tcp \
    pool pool_app \
    profiles add { http profile_http } \
    profiles add { tcp profile_tcp } \
    profiles add { ssl profile_client_ssl } \
    profiles add { persistence profile_cookie } \
    profiles add { http profile_oneconnect }
```

### Address and Port

一个 virtual server 可以监听**多个地址**（destination），但有一组约束：

- 同一 IP 上多个 virtual server 必须**端口不同**或**协议不同**（TCP/UDP），否则冲突；
- UDP 与 TCP 同端口号是允许的；
- 监听 `0.0.0.0:443` 会**抢在**其它绑定具体 IP:443 的 virtual server 前面——nginx 里 `listen` 的匹配优先级问题在 BIG-IP 同样存在，但 BIG-IP 的解决手段是**明确指定具体 IP**，而不是依赖匹配顺序。

> [!TIP]
> **BIG-IP 里不存在 nginx 那样的 `server_name` 匹配语义**。virtual server 的选择依据是**目的 IP + 端口**，没有基于 Host 头的虚拟主机分流。要按 Host 分流，有两条路：用 **OneConnect + 外部 SNAT** 之类的间接手段，或者干脆用多个 IP。更常见的做法是在上层（iRule 或 ASM）按 Host 分流。

### Default Pool

virtual server 的 `pool` 是默认后端，但**不配置 default pool 也是合法的**——此时流量会被 iRule 里的 `pool` 命令决定去向，或者直接被拒绝（`lb method` 为空时返回 503）。这个设计支持「纯 iRule 驱动的动态路由」，是 BIG-IP 比 nginx 灵活的地方。

## Profile

profile 是 BIG-IP 的配置复用单元，也是最容易出坑的地方——**同一类 profile 的不同实例在同一个 virtual server 上可能互相冲突**。

### HTTP Profile

| 配置项 | 默认 | 说明 |
| :-- | :-- | :-- |
| `basic-auth` | 关闭 | |
| `header-insert` / `header-delete` | 空 | 请求/响应头增删 |
| `redirect` | 空 | 重定向规则 |
| `cookie-insertion` | 关闭 | 由 LTM 插入 Cookie（可给 APM 用） |
| `compress` | 关闭 | 响应压缩 |
| `case-sensitive` | 关闭 | URI 匹配是否区分大小写 |
| `response` | 关闭 | 是否生成响应（关闭可用于纯 TCP 转发） |

`case-sensitive` 关闭时 URI 匹配不区分大小写，这与 nginx 的 `location` 匹配（**区分大小写**）行为相反——迁移时容易踩。

### TCP Profile

| 配置项 | 默认 | 说明 |
| :-- | :-- | :-- |
| `timeout` | **300 秒** | TCP 连接空闲超时 |
| `mss` | **1460** | 最大报文段（注意不是 1460 起始，MSS 协商会减去 IP+TCP 头） |
| `slb` | 关闭 | TCP 同步负载均衡 |
| `efficiency` | 关闭 | 延迟 ACK |
| `keep-alive` | **15 秒** | TCP keepalive 间隔 |
| `nagle` | 关闭 | TCP_NODELAY |

> [!NOTE]
> `mss` 默认 1460 是 BIG-IP 上的经典坑：它是**声明值**而非协商值，实际生效值是双方协商结果。在有 jumbo frame 的环境（9000 MTU）里，默认 MSS 会导致某些链路效率损失，需要显式调整。

### FastL4 Profile

用于 TCP/UDP 透传，不解析应用层：

| 配置项 | 默认 |
| :-- | :-- |
| `timeout` | 300 秒 |
| `pool` | 无 |
| `serverside` | 无 |

FastL4 是 BIG-IP 对「四层代理」的答案，与 nginx 的 `stream` 模块定位相当（见 [Compare](/docs/CS/CN/f5/compare.md)）。

### OneConnect Profile

OneConnect 是 BIG-IP 的**服务器侧连接复用**机制，对位 nginx 的 upstream `keepalive`：

| 配置项 | 默认 | 说明 |
| :-- | :-- | :-- |
| `enabled` | **关闭** | 默认不启用，与 nginx 开源版默认关闭 upstream keepalive 一致 |
| `max-age` | **86400 秒** | 连接在复用池中的最长存活 |
| `max-reuse` | **1000** | 单条连接最多被复用次数 |
| `max-size` | **10000** | 复用池最大连接数（**满则直接关闭服务端连接**） |
| `source-mask` | **0.0.0.0** | 源地址掩码；`0.0.0.0` 表示所有客户端共享复用连接 |
| `limit-type` | `none` | 连接限制类型：`none` / `idle` / `strict` |

> [!WARNING]
> `source-mask` 默认 `0.0.0.0` 意味着**跨客户端复用同一条服务端连接**。这在 HTTP/1.1 下是安全的（请求带边界），但如果后端是**基于 TCP 流的非 HTTP 协议**（SSH、数据库、某些二进制协议），跨客户端复用会导致数据串流。启用 OneConnect 前必须确认后端协议能正确处理连接复用。

OneConnect 与持久化是**两件正交的事**：持久化决定「请求发往哪台后端」，OneConnect 决定「复用哪条已建立的服务端连接」。开启 OneConnect 后，LTM 可能复用一条**之前建立的**连接，因此请求的落点与持久化表命中结果不一定一致——这是排障时「明明配置了 cookie 持久化却落到了别的机器」的常见解释。

## Pool

pool 是一组后端成员的集合，加上负载均衡方法：

```shell
tmsh create ltm pool pool_app \
    members add { 10.0.0.11:80 } \
    members add { 10.0.0.12:80 } \
    monitor monitor_http \
    lb-method round-robin \
    lb-algorithm smooth
```

> [!NOTE]
> `lb-algorithm smooth` 默认开启，提供**平滑加权轮询**——这与 nginx 的 smooth weighted round-robin 是同一算法，行为一致。

### Load Balancing Methods

| 方法 | 语义 | 适用 |
| :-- | :-- | :-- |
| `round-robin` | 纯轮询（默认） | 后端性能一致 |
| `weighted-round-robin` | 按权重轮询 | 后端规格不同 |
| `least-connections-member` | 选当前连接数最少的**成员** | 连接时长差异大 |
| `least-connections-node` | 选当前连接数最少的**节点**（先选节点再选成员） | 同节点多成员 |
| `rate` | 每成员速率上限 | 需按流量限速 |
| `predictive-member` / `predictive-node` | 基于性能指标预测 | 需要 Performance Monitoring 许可 |

> [!NOTE]
> **BIG-IP 没有 nginx 的 `ip_hash` / `hash` / `least_conn` 在池算法这个位置**。哈希类需求走持久化机制（`hash` / `universal`），连接数最少走 `least-connections-member`。另外 `least_conn` 在 nginx 里计入权重，在 BIG-IP 里权重由 `weighted-round-robin` 家族单独处理。

### Pool Member State

成员状态是**四态**，比 nginx 的 up/down 两态细：

| 状态 | 含义 |
| :-- | :-- |
| `up` | 正常参与负载均衡 |
| `down` | 被 monitor 判定为故障，**不参与** |
| `disabled` | 管理员手动禁用 |
| `forced down` | 管理员强制下线（与 monitor 判定无关，monitor 不会把它拉回 up） |

`forced down` 与 `down` 的区别是排障时的关键：普通 `down` 是 monitor 的判定结论（去查 monitor 日志），`forced down` 是人为干预（去查变更记录）。

## Monitor

BIG-IP 默认就有**主动健康检查**，这是与 nginx 开源版最实质的能力差距：

| 类型 | 探测方式 |
| :-- | :-- |
| `http` | HTTP GET/HEAD 到指定 URI，检查状态码与可选响应正文 |
| `https` | 同上，走 TLS |
| `tcp` | TCP 连接建立成功即可 |
| `icmp` | ICMP echo |
| `udp` | UDP 端口探测 |
| `external` | 调用外部脚本或 URL 判定 |

关键配置项：

| 配置项 | 默认 | 说明 |
| :-- | :-- | :-- |
| `interval` | **5 秒** | 探测间隔 |
| `timeout` | **16 秒** | 单次探测超时 |
| `rise` | **3** | 连续成功多少次判为 up |
| `fall` | **3** | 连续失败多少次判为 down |

> [!WARNING]
> **`rise` × `interval` 决定了故障切换的感知延迟**：默认 3 × 5s = 15 秒，加上 `timeout`，最坏情况接近 30 秒业务受损。轮询间隔调太短会给后端带来无谓压力，调太长会拉长故障窗口——这个取舍必须按业务 SLA 定，不能照抄默认。

BIG-IP 同时还有**被动检查**（从真实流量中统计失败并把成员置为 down），与主动检查配合。nginx 开源版只有被动检查，`max_fails` / `fail_timeout` 的语义与 BIG-IP 的 `fall` / `interval` 并不等价。

## SNAT

源地址转换有四种模式：

| 模式 | 语义 |
| :-- | :-- |
| `none` | 不转换 |
| `automap` | 自动映射：使用连接发起接口的地址（等价于 nginx 的默认行为） |
| `snat` | 明确的地址池（SNAT pool），支持地址与端口 |
| `map` | 按一个地址映射到一个池（一对一） |

> [!NOTE]
> BIG-IP 的默认 SNAT 行为是 **`automap`**，对应 nginx 反代场景下「用本机地址回源」。但 BIG-IP 的 `automap` 在多 VLAN 场景下**默认会使用所有已配置的 self IP**（而不是 nginx 那样固定用被动 accept 的那个地址），因此源地址不唯一，回源侧看到的是多个 IP。客户端 IP 的传递必须靠 **X-Forwarded-For** 或 **VS Address** 头。

X-Forwarded-For 的插入要显式开启：

```shell
tmsh modify ltm profile http profile_http \
    rules add { name xff proxy-header-insert }
```

## Health Check and Persistence Interaction

一个容易被忽视的耦合：**monitor 判定成员 down 时，该成员上的持久化记录不会自动清除**（除非启用了 `persistence profile` 的相关选项）。结果是客户端仍然被定向到一个已经 down 的节点，表现为「502 但池里成员明明是 up 的健康状态」——实际上是**另一个**池成员 down 了但持久化表还指着它。切换到 `forced down` 并等持久化超时，是验证这类问题的标准手法。

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [Persistence](/docs/CS/CN/f5/persistence.md)
- [SSL](/docs/CS/CN/f5/ssl.md)
- [iRules](/docs/CS/CN/f5/irules.md)
- [nginx upstream](/docs/CS/CN/nginx/upstream.md)

## References

1. [BIG-IP LTM Concepts — Local Traffic Manager](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-concepts-11-6-0/)
2. [TMSH Reference — ltm profile one-connect](https://clouddocs.f5.com/cli/tmsh-reference/v14/modules/ltm/ltm_profile_one-connect.html)
3. [TMSH Reference — ltm persistence ssl](https://clouddocs.f5.com/cli/tmsh-reference/v16/modules/ltm/ltm_persistence_ssl.html)
4. [BIG-IP LTM Profiles Reference — Session Persistence Profiles](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-profiles-reference-12-1-0/4.html)
5. [nginx — Module ngx_http_upstream_module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
