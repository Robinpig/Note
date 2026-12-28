## Introduction

Memcached **节点之间不通信**，集群能力完全由客户端库（或一层自建代理）实现。这是它与 Redis Cluster、Codis 的根本区别：后两者有服务端协调层，Memcached 没有任何跨节点协议。

好处是服务端极简——单节点就是一个无状态进程，挂了不影响别人，也没有迁移、握手、选主。代价是**所有拓扑知识都在调用方**：客户端必须知道节点列表，并在节点增删时自己算迁移。

![图 1. Ketama 环上的归属与增删——读法：先看 key 顺时针找到第一个虚拟节点，再看加节点 A' 时只有一段区间换主，最后看节点故障时环上区间如何被接管。](./img/mc-ketama-ring.svg)

## Client-Side Sharding

典型客户端的分片流程只有三步：

1. 对 key 求 hash。
2. 用 hash 在「节点 → 区间」映射里找目标节点。
3. 与该节点建立（或复用）连接发命令。

只要**所有客户端配置相同的节点列表和相同的 hash 算法**，同一个 key 就永远落到同一节点。集群在语义上等价于一台大缓存，物理上是一堆彼此独立的小缓存。

### Hash Functions

| 函数 | 特点 | 典型用途 |
| :-- | :-- | :-- |
| CRC32 | 极快，分布尚可 | 早期简单取模方案 |
| FNV-1a | 快，雪崩效应优于取模 | 现代客户端的默认选择之一 |
| MD5 | 分布最均匀，慢 | Ketama 环的节点/键映射 |
| xxHash / MurmurHash | 快且均匀 | 自研代理、网关侧路由 |

取模（`hash % N`）实现最简单，但节点数从 N 变到 N+1 时几乎**所有** key 都要搬家，所以真正做缓存集群的客户端基本都用一致性哈希。

### Ketama Ring

一致性哈希把节点和 key 都映射到同一个 32 位环上：key 顺时针找到第一个「虚拟节点」，就归它所属的物理节点。这样**增删一个节点只影响环上相邻的一段区间**，而不是整体重排。

ketama 的关键细节在于虚拟节点怎么来：

- 对每个物理节点，按 `"host:port-i"`（`i` 从 0 递增）取 MD5，一个 16 字节摘要切成 4 个 32 位整数，就得到 4 个环上位置。
- 迭代 40 轮即 **160 个虚拟节点**（`ketama_points` 的常见默认值 160 由此而来）。
- 客户端把所有虚拟节点排序成 continuum 数组，查找时对 key 的 hash 做二分，命中后按数组里带上的「节点标签」转发。

虚拟节点越多，区间切得越碎，单节点故障时的负载倾斜越小。3 个物理节点各 160 个点，等效于环上有 480 个切分点，某节点退出时其区间会被相邻节点按比例接手，不会出现「一个节点扛下全部流量」。

### Failover

读请求的兜底相对安全：目标节点超时或拒绝连接时，把请求发给环上的下一个节点，命不命中都只是缓存语义——最坏是多一次 MISS。

写请求的兜底则会破坏「同一 key 只落一个节点」的前提，导致两份数据并存：

| 策略 | 结果 |
| :-- | :-- |
| 丢弃写 | 保持单点归属，节点恢复后数据仍然一致（只是这段时间没缓存） |
| 写备选节点 | 数据分裂，节点恢复后同一 key 可能有两个版本 |
| 主备双写 | 写放大，且恢复后仍要处理冲突 |

所以多数客户端对写失败只做「跳过」——缓存本来就是可丢的，一致性比可用性更值得保。

## Node Topology Management

| 方式 | 机制 | 代价 |
| :-- | :-- | :-- |
| 静态列表 | 配置文件写死节点 | 变更要发布应用 |
| 服务发现 | Consul / etcd / ZooKeeper 订阅节点变化 | 引入额外依赖与感知延迟 |
| 稳定 DNS | K8s StatefulSet 的 `memcached-N.svc` 顺序解析 | 依赖编排系统 |
| 内建 Proxy | Lua 配置集中管理拓扑（见 [Proxy](/docs/CS/DB/Memcached/Proxy.md)） | 多一跳网络 |

### Twemproxy（nutcracker）

Twitter 的 Twemproxy 是这一类需求最经典的服务端方案：应用把 Twemproxy 当单台 memcached，由它按 ketama（或取模、random）分发到后端。它同时支持 memcached 与 redis 协议，是用得最广的「Memcached 服务端分片」实现。

注意区分两个同名来源：**Twemproxy 是代理**，**Twemcache 是 memcached 的一个服务端分支**（Twitter 曾长期维护），两者都不是客户端库。客户端侧常见的是 libmemcached（C）、spymemcached（Java）、pymemcache（Python）、dalli（Ruby）。

### libmemcached

C 实现的客户端库，支持一致性哈希、二进制协议、连接池与多线程，很多语言绑定都以它为底层。它的 `MEMCACHED_BEHAVIOR_KETAMA` 系列行为位就是把上面那套环逻辑打开。

## Proxy as Alternative

内建 Proxy 把拓扑从「每个客户端」搬到「服务端一次配置」：

```lua
function mcp_config_pools()
    return { cache = mcp.pool({
        mcp.backend('a', '10.0.0.1', 11211),
        mcp.backend('b', '10.0.0.2', 11211),
    }) }
end

function mcp_config_routes(pools)
    local h = mcp.funcgen_new():new_handle(pools.cache)
    mcp.attach(mcp.CMD_ANY_STORAGE, function(rctx) return h(rctx) end)
    mcp.attach(mcp.CMD_GET, function(rctx) return h(rctx) end)
end
```

后端增删只改这段 Lua 并 reload，应用无感。代价是多一跳网络与 Lua 调用开销，且 proxy 层自身要按无状态横向扩展。

## Comparison with Server-Side Distribution

| 维度 | Memcached 客户端分片 | Redis Cluster | Dragonfly |
| :-- | :-- | :-- | :-- |
| 分片位置 | 客户端或代理 | 服务端（16384 槽） | 服务端（thread-per-core shard） |
| 节点协调 | 无 | 集群总线 + Gossip | 无（shared-nothing） |
| 扩容迁移 | 客户端重算，缓存自然冷启动 | 槽迁移，可在线搬 key | 依赖重建 pod |
| 写分裂风险 | 有（failover 写） | 无（槽唯一归属） | 无（shard 唯一归属） |
| 多 key 操作 | 客户端 scatter-gather | 跨槽失败，需 hash tag | 跨 shard 有额外开销 |

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Proxy](/docs/CS/DB/Memcached/Proxy.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md)

## References

1. [Scaling Memcached at Facebook](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) — 大规模客户端分片与故障处置实践
2. [libketama](https://github.com/RJ/ketama) — 一致性哈希环的参考实现（160 点、MD5 切 4 段）
3. [Twemproxy](https://github.com/twitter/twemproxy) — 服务端分片代理
4. [libmemcached](https://libmemcached.org/) — C 客户端与 ketama 行为位
