## Introduction

1.6.0 起 Memcached 内建了 **Lua 代理层**：不再只是一个纯缓存节点，还可以在同一进程里按 key、按命令把请求路由到后端集群，或者做简单的读写穿透。它的实现方式很克制——**每个 worker 线程上挂一个独立 Lua VM**，请求不跨线程，配置只在启动或 reload 时生效。

这让它同时承担三件事：本地缓存、代理路由、轻量逻辑（改写 key、命中判断、限流）。代价是热路径上多一次 Lua 调用，以及「每线程一份状态」带来的近似语义。

![图 1. 内建代理：每个 worker 里的 Lua VM——读法：先看请求在 worker 内被 Lua 接管，再看三种后端接法，最后理解配置只在启动/重载时生效。](./img/mc-proxy.svg)

### Deployment Models

| 形态 | 结构 | 解决的问题 |
| :-- | :-- | :-- |
| 单实例前置 | 应用 → 本机 memcached(proxy) → 多后端 | 不改客户端就实现分片与命名空间隔离 |
| 集群入口 | 应用 → LB → proxy 组 → 后端集群 | 拓扑对应用完全透明，运维只改 Lua 配置 |
| 边车 | 应用 Pod 内的 memcached 兼做代理 | 本地命中 + 远端兜底，省一跳 |

## Architecture

### Lua VM per Worker

- 每个 worker 有独立的 `lua_State`，**VM 之间不共享数据**：路由表、pool 句柄、计数器都是每线程一份。
- `mcp_config_pools` / `mcp_config_routes` 在配置线程里执行一次，返回值被深拷贝到每个 worker 的 VM。
- 请求处理期间 Lua 只在本 worker 内运行，不会跨线程调度，因此 hook 里不能做阻塞操作（长循环会直接拖慢该线程上的所有连接）。

这个设计的直接后果：**全局状态要靠外部系统实现**。想做全局限流，得用 `mcp.ratelim_global_tbf` 这类跨线程原语，或在后端做；在 Lua 里写 `count = count + 1` 只会得到每线程独立的计数。

### Request Flow

```text
client 命令
  → worker 读取 socket，解析命令
  → 若该命令挂了 attach 钩子：调用 Lua handler
      → 命中本地缓存：直接构造响应
      → 需要转发：把请求压入某个 pool 的后端连接
  → 后端 memcached 返回
  → worker 把响应写回 client
```

没有配置 Lua 时这条路径不存在，请求走原生解析器，零额外开销——这是「不用就不付费」的设计。

### Backend Connection Modes

| 模式 | 行为 | 何时用 |
| :-- | :-- | :-- |
| `iothread = false`（默认） | 每个 worker 与每个后端各持一条 TCP，worker 直接读写 | 低延迟优先，后端数量不多 |
| `iothread = true` | 所有 worker 共享后台 IO 线程，请求汇入同一批连接 | 后端多、连接数成为瓶颈 |

默认值来自 `ctx->tunables.use_iothread = false`；可用 `mcp.backend_use_iothread(true)` 改全局默认，或在 `mcp.pool(backends, { iothread = true })` 里按 pool 覆盖。

### Request Batching

- **客户端侧**：一次 `read()` 把 socket 缓冲里所有可用请求读出来，逐条启动；如果它们落到不同后端，则并行发出，等最慢的一个回来才统一响应——首字节延迟等于最慢后端。
- **后端侧**：多个客户端发往同一后端的请求被合并成一次 `write()`，响应流式回传，不需要等整批完成。

这就是 proxy 在高 RTT 链路上能显著省开销的原因，也是它尾延迟可能变差的原因。

## Lua Configuration API

### `mcp_config_pools()`

负责建后端与 pool，返回一张「名字 → pool」的表：

```lua
function mcp_config_pools(old_pools)
    mcp.backend_read_timeout(1)
    mcp.backend_connect_timeout(2)

    local b1 = mcp.backend('cache1', '10.0.0.11', 11211)
    local b2 = mcp.backend({ label = 'cache2', host = '10.0.0.12', port = 11211,
                             source = '10.0.0.1' })
    return {
        cache = mcp.pool({b1, b2}),
        slow  = mcp.pool({b2}, { iothread = true }),
    }
end
```

`mcp.backend` 支持两种形态：位置参数 `(label, host, port)`，或表参数 `{label, host, port, source, connections, down, connecttimeout, readtimeout, retrytimeout, failurelimit}`。`source` 用于绑定后端连接的源地址（1.6.47 新增能力）。

### `mcp_config_routes(pools)`

把命令挂到 handler 上。路由不是「正则匹配 URL」，而是**按命令类型注册回调**：

```lua
function mcp_config_routes(pools)
    local fg = mcp.funcgen_new()
    local cache_h = fg:new_handle(pools.cache)

    mcp.attach(mcp.CMD_GET, function(rctx)
        return cache_h(rctx)
    end)

    mcp.attach(mcp.CMD_ANY_STORAGE, function(rctx)
        return cache_h(rctx)
    end)
end
```

可用的命令常量包括 `mcp.CMD_GET`、`mcp.CMD_ANY_STORAGE`（所有写命令）、`mcp.CMD_ANY`（全部命令）等；`mcp.funcgen_new()` 生成的 handle 负责把请求投递到 pool 并接管响应拼装。

### Handler Capabilities

| 能力 | 用法 |
| :-- | :-- |
| 转发到 pool | 调用 funcgen handle |
| 本地命中 | `rctx:hit(value)` 直接构造响应 |
| 改写 key | 在 handler 里改写后重新投递 |
| 读参数/标志 | `rctx:command()`、`rctx:key()`、`rctx:has_flag()`、`rctx:flag_token()` |
| 控制响应 | `rctx:enqueue()`、`rctx:close()` |
| 统计 | `mcp.add_stat`、`mcp.server_stats` 暴露自定义指标 |

### Runtime Control

| 入口 | 作用 |
| :-- | :-- |
| `mcp.schedule_config_reload()` | 在 Lua 里安排一次配置重载 |
| `mcp.reload` 命令 | 手工触发重载，正在处理的请求不受影响 |
| `mcp.backend_failure_limit` / `flap_*` | 后端失败摘除与抖动抑制参数 |
| `mcp.active_req_limit` / `buffer_memory_limit` | 并发与内存上限，防止代理层自己成为瓶颈 |

1.6.47 的一组修复正好落在这层：后端连接关闭 Nagle（半可靠网络下吞吐显著改善）、修复重连期间新请求导致的连接挂起、`auth` 失败立即断连、配置重载失败不再退出进程。

## When to Use vs. When Not

### 适合

- 不改客户端就想做缓存分片或命名空间隔离。
- 需要在缓存层做一次轻量改写（key 前缀、TTL 兜底、命中判断）。
- 后端拓扑频繁变动的场景，改 Lua 配置即可。

### 不适合

- 跨 key 聚合、排序、事务——Lua 里做这些既慢又容易阻塞 worker。
- 强一致需求——代理层不提供任何跨后端一致性。
- 极致 P99 敏感的链路——多一层 hook 与可能的 batch 等待。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Protocol](/docs/CS/DB/Memcached/Protocol.md)
- [Distributed](/docs/CS/DB/Memcached/Distributed.md)

## References

1. [Memcached GitHub — proxy_lua.c](https://github.com/memcached/memcached/blob/master/proxy_lua.c) — `mcp.*` API 的权威定义
2. [Memcached GitHub — t/proxyconfig.lua](https://github.com/memcached/memcached/blob/master/t/proxyconfig.lua) — 官方测试用的完整配置示例
3. [Memcached Documentation — Proxy](http://docs.memcached.org/features/proxy/arch/) — 内建 proxy 架构文档
