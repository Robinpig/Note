## Introduction

Memcached 的多核扩展性不在「命令处理得快」，而在**连接从内核队列到某个 worker 的这段路足够短**：主线程只负责收连接与限流，worker 只处理自己那批连接，两者之间只靠一个队列加一次写操作衔接。

这段路也决定了两类常见故障的解释方式：「机器核数上去了 QPS 不动」和「客户端莫名其妙被断开」。前者要看向量是否退化成抢锁，后者多半发生在 accept 之后的那几道闸上。

> [!IMPORTANT]
> 本文基线 1.6.47（commit `0f8c174`），实现分布在 `thread.c`（递送与 worker 主循环）与 `memcached.c`（accept 闸门、空闲超时、暂停）。

![图 1. 一条连接的完整递送路径——读法：三段顺着走一遍，再记底部三条，它们解释了「多核上不去」与「连接被莫名关掉」。](./img/mc-threads-io.svg)

## Accept Gate

主线程在 `main_base` 上只等三类事件：监听 fd 可读、`clock` 定时器、以及连接数上限相关的事件。它不解析任何命令，accept 到 fd 后立刻转移给 worker。

accept 本身有两个细节：

- 优先用 `accept4(..., SOCK_NONBLOCK)` 一次拿到非阻塞 fd；系统不支持时退回 `accept()` + `fcntl(O_NONBLOCK)`。
- 监听 fd 上设了 `SO_REUSEADDR`、`SO_KEEPALIVE`、`SO_LINGER` 与 **`TCP_NODELAY`**。`TCP_NODELAY` 关掉 Nagle，对小响应（`END\r\n`、`STORED\r\n`）的延迟影响明显；这些选项由监听 fd 继承到接受的连接上。

accept 之后、进入队列之前还有**两道闸**，它们决定了「连接被接受过又被关掉」这类现象：

| 闸 | 触发条件 | 动作 | 计数 |
| :-- | :-- | :-- | :-- |
| EMFILE | `accept()` 返回 `EMFILE`（进程 fd 用尽） | `accept_new_conns(false)`：把监听 fd 从 event loop 摘掉，停止再收 | `listen_disabled_num` |
| 连接数上限 | `maxconns_fast` 开启且 `sfd >= maxconns - 1` | 直接写 `ERROR Too many open connections\r\n` 并 `close()` | `rejected_conns` |
| SSL 握手 | 编译了 TLS 且启用，`ssl_accept` 失败 | 关掉 fd | — |

`maxconns` 默认 **1024**（源码注释：把连接相关内存限制在约 5 MB），`maxconns_fast` 默认 **开**（`-o no_maxconns_fast` 可关）。注意判定用的是 `sfd` 与 `maxconns - 1` 比较，而不是活跃连接计数——`sfd` 就是 fd 号，所以这道闸本质上是**按 fd 号做的保守近似**：fd 号一旦涨到上限附近，即使实际连接数很少也会开始拒绝。

## Dispatch

`dispatch_conn_new` 做三件事：选线程、造 `CQ_ITEM`、唤醒。

**选线程**有两种策略：

| 策略 | 触发 | 细节 |
| :-- | :-- | :-- |
| 轮转 | 默认（`num_napi_ids == 0`） | `(last_thread + 1) % num_threads` |
| NAPI 亲和 | 开启了 NAPI id | `getsockopt(SO_INCOMING_NAPI_ID)` 取收包队列 ID，优先分配给持有同一 ID 的线程 |

NAPI 亲和针对的是「同一个网卡队列的中断固定落在同一个核」这个事实：让处理该连接的线程与软中断同核，能吃到缓存局部性。两条兜底计数要记住：取不到 NAPI id 时累加 `round_robin_fallback` 并回落轮转；所有线程都记过 ID 且都不匹配时累加 `unexpected_napi_ids`，然后**清空所有线程的 NAPI 记录重来**。

**造对象**用的是一个固定尺寸对象缓存（`cache_create("cq", sizeof(CQ_ITEM), ...)`，内部按 64 个一批分配），所以热路径上没有 `malloc`。`CQ_ITEM` 的 `mode` 字段不止「新连接」一种：

| mode | 用途 |
| :-- | :-- |
| `queue_new_conn` | 新连接交给 worker 建 `conn` |
| `queue_redispatch` | 侧线程（如 crawler 的 metadump 借用连接后）把连接还回原 worker |
| `queue_timeout` | 空闲超时线程请求关闭某连接 |
| `queue_pause` / `queue_stop` | 暂停 / 停止 worker |
| `queue_proxy_reload` | proxy 模块要求 reload 各 worker 的 Lua VM |

**唤醒**不是「往自管道写一个字节」这么单一：Linux 有 `eventfd` 时直接写一个 `uint64_t`（值即事件个数），没有才退回 pipe 写 1 字节。这个差别会一路影响到 worker 侧读到的 `ev_count` 语义。

## Worker Loop

每个 worker 有自己的 `event_base`，创建时带 `EVENT_BASE_FLAG_NOLOCK`——既然只有一个线程碰它，libevent 内部的锁就省掉。

worker 启动时准备四类资源：

| 资源 | 说明 |
| :-- | :-- |
| `ev_queue` | 连接队列（STAILQ + 互斥锁），配 `cq_init` 的对象缓存 |
| 两个 notify 通道 | `n`（连接事件）与 `ion`（延迟 IO），各有独立 fd 与回调 |
| `rbuf_cache` | 16 KB 读缓冲的对象缓存；`read_buf_mem_limit` 非 0 时按线程数均分 |
| `io_cache` + IO 队列 | `io_pending_t` 对象；extstore、proxy 各注册一条 IO 队列 |

主循环是 `event_base_loop(base, EVLOOP_ONCE)` 之后跟一次 `thread_io_queue_submit`——**先处理事件，再提交 IO**，这样 proxy 回调里重新提交的 IO 也能在同一轮被捡起来。

`thread_libevent_process` 被唤醒后，按读到的 `ev_count` 从队列弹相应次数：

- eventfd 路径读到一个真实计数，循环次数就是它；
- pipe 路径一次最多读 `MAX_PIPE_EVENTS = 32` 字节，**一次 read 最多处理 32 个连接**，剩下的留到下次可读事件。

这个不对称是排查「高并发下新连接堆积」时需要先确认的事：不同平台的批处理上限不同。

## Fairness

一个连接读完一条命令不等于该让出 CPU——pipeline 深的客户端会一直占着 worker。控制它的是一个预算 `nreqs`：

- 每次进入 `conn_new_cmd` 先 `--nreqs`，`nreqs >= 0` 就继续处理下一条命令；
- 预算耗尽（`settings.reqs_per_event`，默认 **20**）则 `conn_yields++`、置 `stop = true` 让回 event loop；
- 若此时缓冲区里还有未处理字节（`c->rbytes > 0`），libevent 不会再有可读事件，于是代码**把事件改成 `EV_WRITE` 强行触发一次回调**，借写事件把剩余命令带出去。

所以 `conn_yields` 高不是故障，而是「pipeline 很猛」或「单条命令很轻」的信号。真正要担心的是它伴随 `conn_yields` 增长而 QPS 不涨——那说明时间花在了调度而不是处理上。

## Idle Timeout

空闲连接清理是**另一个线程**，默认关闭（`-o idle_timeout` 默认 0）。打开后它按固定节奏扫 `conns[]` 数组：

- 每扫 `CONNS_PER_SLICE = 100` 个连接睡一次，整轮耗时按 `max_fds / 100` 切片，`timeslice = 1000000 / slices` 微秒——目的是不一次性攥住全局结构；
- 只看 TCP（`IS_TCP`）连接，且只处理状态为 `conn_new_cmd` 或 `conn_read` 的；
- 超过 `idle_timeout`（相对 `last_cmd_time`）就 `timeout_conn(c)`，也就是塞一个 `queue_timeout` 项回原 worker，由 worker 自己关。

一轮结束后它算「下一个可能超时的连接还差多久」，用 `pthread_cond_timedwait` 精确睡到那个时刻，而不是固定轮询。

## Pause and Shutdown

`pause_threads(PAUSE_ALL_THREADS)` 被哈希扩容、slab 重分配这类需要「世界静止」的操作调用，顺序是：

1. 暂停 slab 维护线程、LRU maintainer、crawler、extstore 压缩与写线程；
2. `pthread_mutex_lock(&worker_hang_lock)` 把所有 worker 挂在注册点上。

worker 在启动完成与退出前都会 `register_thread_initialized()`，而该函数最后会去抢 `worker_hang_lock`——这就是「挂住」的实现：主线程持有这把锁，worker 自然停在注册点。恢复时按相反顺序放开。

停机（`stop_threads`）的顺序值得记：先停 `assoc` 维护线程（它自己会调 `pause_threads`），再向所有 worker 发 `queue_stop`，然后逐个停 crawler / maintainer / slab mover / logger / 空闲超时线程，最后 `conn_close_all()` 并 `pthread_join` 每个 worker。顺序错了会卡在「等一个正在等锁的线程」。

## Buffers and Limits

| 项 | 默认 | 说明 |
| :-- | :-- | :-- |
| `READ_BUFFER_SIZE` | 16 KB | 每连接读缓冲；`READ_BUFFER_CACHED` 表示走对象缓存 |
| `read_buf_mem_limit` | 0（不限） | 非 0 时按 `limit / num_threads` 均分给各线程的 `rbuf_cache`；不足 16 KB 时退化为「每线程只留 1 个缓冲」 |
| `maxconns` | 1024 | 见上文的 accept 闸 |
| `backlog` | 1024 | `listen()` 的队列长度 |
| `reqs_per_event` | 20 | 每轮事件循环最多处理多少条命令 |

`read_buf_mem_limit` 是一个容易被忽略的旋钮：它限制的是**闲置缓冲的缓存池**，不是正在用的连接缓冲。连接持有缓冲期间不受该上限约束，所以它防的是「空闲连接把内存钉住」而不是「大并发把内存吃光」。

## Knobs

| 参数 | 默认 | 影响 |
| :-- | :-- | :-- |
| `-t <n>` | 4 | worker 数；`item_locks` 的档位也随之变化（见 [Hash_Table](/docs/CS/DB/Memcached/Hash_Table.md)） |
| `-c <n>` | 1024 | `maxconns`，配合 `maxconns_fast` 决定拒绝行为 |
| `-b <n>` | 1024 | listen backlog |
| `-R <n>` | 20 | `reqs_per_event`，越小越公平、越大吞吐越高 |
| `-o maxconns_fast` / `no_maxconns_fast` | 开 | 超限时立刻回 ERROR 还是排队等 |
| `-o idle_timeout=<s>` | 0 | 空闲连接回收 |
| `-o read_buf_mem_limit=<MB>` | 0 | 闲置读缓冲缓存上限 |
| `-o num_napi_ids=<n>` | 0 | 开启 NAPI 亲和 |
| `-o ssl_wbuf_size=<KB>` | 16 KB | TLS 每线程写缓冲（参数以 KB 计，内部 `*1024`） |

## Observability

| 指标 | 位置 | 读法 |
| :-- | :-- | :-- |
| `conn_yields` | `stats` | 预算耗尽次数；随 QPS 同步涨是正常的 |
| `listen_disabled_num` | `stats` | 监听被摘掉的次数（EMFILE 或达上限）；非 0 就说明 fd 不够 |
| `rejected_conns` | `stats` | 被 `maxconns_fast` 直接回 ERROR 的连接数 |
| `total_connections` | `stats` | 累计接受数，用来算「拒绝率」 |
| `round_robin_fallback` | `stats` | NAPI id 取不到而回落轮转的次数 |
| `unexpected_napi_ids` | `stats` | NAPI 记录被清空重来的次数；持续增长说明网卡队列在漂 |
| `stats conns` | 命令 | 逐连接快照（不加锁，见 [Stats_And_Observability](/docs/CS/DB/Memcached/Stats_And_Observability.md)） |

## Failure Modes

| 现象 | 大概率原因 | 先看 |
| :-- | :-- | :-- |
| 客户端偶发 `ERROR Too many open connections` | fd 号接近 `maxconns`，`maxconns_fast` 直接拒 | `rejected_conns`、`maxconns`、`ulimit -n` |
| 新连接建立不了，日志 `Too many open connections` | `EMFILE`：进程 fd 用尽，监听被摘 | `listen_disabled_num`、`ulimit -n`、extstore 是否开了大量文件 |
| 加核数 QPS 不动 | 锁竞争（item 锁 / LRU 锁）或 `-t` 未调 | `stats` 的 `conn_yields`、线程级 stats、[Hash_Table](/docs/CS/DB/Memcached/Hash_Table.md) |
| 空闲连接长期占着 fd | `idle_timeout` 未开 | `stats conns` 的 `secs_since_last_cmd` |
| 方括号里延迟抖动 | `pause_threads` 触发（扩容 / 搬页） | `hash_power_level` 变化、`slabs_moved` |
| 大量 `conn_yields` 但吞吐上不去 | 单连接 pipeline 过深，预算被一条连接吃掉 | 客户端是否该限制 pipeline 深度 |

## Two Misreadings to Fix

这两条在旧资料里反复出现，按 1.6.47 源码都不成立：

- **「主线程与 worker 之间是无锁环形队列 + 自管道」**：实际是 `STAILQ` + 每队列一把 `pthread_mutex_t`，省掉的是 `malloc`（对象缓存）而不是锁；唤醒在 Linux 上走 `eventfd`，pipe 只是回退路径。
- **「`settings.lru_crawler=false` 意味着周期性自动爬行关闭」**：该标志只反映线程是否在跑，maintainer 的自动爬行不看它（见 [Crawler](/docs/CS/DB/Memcached/Crawler.md)）。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Crawler](/docs/CS/DB/Memcached/Crawler.md)
- [Hash_Table](/docs/CS/DB/Memcached/Hash_Table.md)
- [Protocol](/docs/CS/DB/Memcached/Protocol.md)
- [Stats_And_Observability](/docs/CS/DB/Memcached/Stats_And_Observability.md)
- [Configuration](/docs/CS/DB/Memcached/Configuration.md)

## References

1. [memcached — doc/threads.txt](https://github.com/memcached/memcached/blob/master/doc/threads.txt) — 线程模型与队列的官方说明
2. [memcached — doc/protocol.txt](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — `stats conns` 等观测命令
3. [libevent — event_base flags](https://www.monkey.org/~provos/libevent/doxygen-2.0.1/group__evbase.html) — `EVENT_BASE_FLAG_NOLOCK` 语义
