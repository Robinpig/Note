## Introduction

[nginx](https://nginx.org/en/)（`engine x`）是 Igor Sysoev 于 2002 年开始编写、2004 年开源的 HTTP 服务器与反向代理，最初是为了解决 C10K 问题：同样一台机器，Apache 的 `prefork` 模型在几千并发连接时内存与上下文切换开销就压垮了系统，而 nginx 用**一个单线程事件循环 + 少量进程**就能稳住数万长连接。今天它的角色早已超出 Web Server：反向代理、负载均衡、API 网关、静态资源与缓存层、TLS 终结点，以及通用的 TCP/UDP（`stream`）与邮件（`mail`）代理。

nginx 快的原因不是某一个魔法优化，而是一组彼此咬合的设计选择：

| 设计 | 带来的直接后果 |
| :-- | :-- |
| 事件驱动 + 非阻塞 I/O | 一个 worker 单线程同时维持数万连接，没有 per-connection 线程/进程开销 |
| 多进程（每核一个 worker） | 进程间不共享状态（除共享内存），无需锁就能吃满多核；一个 worker 崩溃不影响其他 |
| 连接与请求使用内存池 | 分配即追加、请求结束整池销毁，没有碎片整理与逐块 `free` |
| 零拷贝链路 | `sendfile`、`aio`、`directio`、`accept4`、`TCP_CORK` 全部按平台能力启用 |
| 模块化的流水线 | 阶段（phase）+ 过滤链（filter chain），第三方能力以模块挂载而非改核心 |

> [!NOTE]
> **基线：1.31.11（mainline）/ 1.30.9（stable）。** 奇数版本是主线，偶数版本只收 bugfix，新特性先进主线。各专题页的默认值、行号均以此版本实测；但涉及**历史**的表述——CVE 的修复版本、「某版本已修 X」——按当时版本原样记录，不随基线改写（否则会把历史读成现在）。
>
> **读之前先校准几处直觉**（默认值常与传言相反，细节见 [Common Pitfalls](#common-pitfalls) 与各专题页）：
> - `server` 的 `max_fails` 默认 **1**，不是 0——单个节点的失败比多数人以为的更早被判定
> - `ssl_session_cache` 默认 **none**，**不等于 off**；不写 `shared:` 就退化成每 worker 各自缓存
> - `proxy_ssl_verify` 默认 **off**——回源 TLS 默认**不校验证书**
> - **开源版没有** `slow_start` / `queue` / `state` / `proxy_cache_purge` / `health_check`（均属 Plus）
> - `init_master` / `init_thread` / `exit_thread` **从未被调用**，写了也不生效
> - `worker_connections` 不足**不会启动失败**，而是走 `ngx_drain_connections()` 回收连接；`access_log buffer=` 要攒满或 reload 才落盘
> - **`stream` / `mail` 是平行实现，不是 http 的子集**：stream 没有 loc_conf/rewrite/location，同端口 http+stream 混用 `nginx -t` 不报错
> - `ngx_shmtx` 不用 futex——原子 CAS + 指数退避自旋 + POSIX 信号量

## Quick Start

先把一个能跑的骨架立起来——后面所有讨论都挂在这套结构的某个钩子上。把 nginx 当作反向代理跑起来，只需要这些：

```nginx
# main 上下文：进程与全局参数
user  nginx;
worker_processes  auto;              # 每核一个 worker
worker_rlimit_nofile  100000;        # 提高 fd 上限，别让 worker 撞 EMFILE
error_log /var/log/nginx/error.log warn;

events {
    worker_connections  10240;       # 单个 worker 的最大连接数（含上游连接！）
    use  epoll;                      # Linux 上通常可省略，configure 阶段已择优
    multi_accept  on;                # 一次事件循环里尽可能多地 accept
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    access_log    /var/log/nginx/access.log;    # 默认 combined 格式

    # 定义上游服务器组
    upstream backend {
        server 127.0.0.1:8080 weight=2 max_fails=3 fail_timeout=10s;
        server 127.0.0.1:8081                max_fails=3 fail_timeout=10s;
        keepalive 64;                        # 上游长连接池（1.29.7 起默认开启）
    }

    server {
        listen 80 reuseport;             # 每 worker 独立监听队列；代价见 Performance
        server_name example.com;

        location / {
            proxy_pass http://backend;
            proxy_http_version 1.1;          # 1.29.7 起已是默认值
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

<div style="text-align: center;">

![三层配置块与两种合并规则](./img/conf-merge.svg)

</div>

<p style="text-align: center;">
图 1. 花括号就是上下文：标量指令子块没写则继承，数组指令子块一写就整体顶掉父块。
</p>

配置与运维动作都走命令行和**信号**，nginx 没有"重启"这个概念：

```shell
nginx -V                 # 编译参数与已加载模块（排"某模块没编进去"的第一手段）
nginx -t                 # 只做语法检查（-q 静默），CI 里必跑
nginx -s reload          # SIGHUP：新配置生效，旧 worker 处理完现存请求后退出
nginx -s quit            # SIGQUIT：优雅退出，拒绝新连接但处理完存量
nginx -s stop            # SIGTERM：立即退出
nginx -s reopen          # SIGUSR1：重开日志文件（配合 logrotate）
kill -USR2 $(cat /run/nginx.pid)   # 热升级：换成新二进制而不中断服务
```

上面是最小骨架。缓存、限流、灰度、TLS 落地的完整配置组合可以直接抄 [recipes](/docs/CS/CN/nginx/recipes.md)；放进容器怎么跑（`daemon off` 前台、PID 1 信号语义、滚动更新怎么排空、Ingress NGINX 退役后往哪迁）见 [practice](/docs/CS/CN/nginx/practice.md)。

## Architecture

Quick Start 里那句 `worker_processes auto` 到底拉起几个进程、谁听谁的命令？先把骨架摆清楚——后面讲的每个行为，最终都落在这几条进程和它们的事件循环上。这一节只讲**你会观察到什么**；`fork` 怎么走、fd 怎么继承、信号怎么置标志，见 [process](/docs/CS/CN/nginx/process.md)——那里对 `ngx_spawn_process()` 的 socketpair、channel 命令为什么替代 `kill`、`ngx_reap_children()` 的补进程规则都做了逐行对照，文末还有进程相关的[调优建议](/docs/CS/CN/nginx/process.md?id=tuning-processes-and-shutdown)与[线上故障速查](/docs/CS/CN/nginx/process.md?id=production-incidents)。

<div style="text-align: center;">

![nginx 的整体架构](./img/architecture.png)

</div>

<p style="text-align: center;">
图 2. nginx 的整体架构：一个 master 管理 N 个 worker 与两个缓存辅助进程。
</p>

### Process Model

nginx 启动时是**一个 master + N 个 worker**，另外按需拉起两个辅助进程：

| 进程 | 数量 | 职责 |
| :-- | :-- | :-- |
| master | 1 | 读配置、bind 端口、**不处理任何业务**；负责 fork/监控 worker、接收信号、reload 与热升级 |
| worker | `worker_processes`（建议 `auto`，即 CPU 核数） | 全部实际工作：accept 连接、读写磁盘、与上游通信。单线程事件循环 |
| cache manager | 0 或 1 | 周期性清理磁盘缓存，使其不超过 `max_size` |
| cache loader | 0 或 1 | 启动时把磁盘上已有的缓存索引载入共享内存，**载入完就退出** |

三条设计取舍，决定了后面很多"为什么只能这样"：

- **单线程事件循环**：处理请求的代码天然不需要加锁，也没有线程切换开销；代价是**任何一个 worker 内的阻塞操作会卡住这个 worker 上的所有连接**——`aio threads` 线程池就是为文件 I/O 准备的逃生门。
- **一核一个 worker**：让调度器的缓存亲和性自然生效，配合 `worker_cpu_affinity auto` 可进一步绑核；连接分发交给内核（`SO_REUSEPORT` / `EPOLLEXCLUSIVE`）或 nginx 自己的 accept mutex，见 [event](/docs/CS/CN/nginx/event.md)。
- **进程间只共享共享内存**：cache、`limit_req`/`limit_conn` 的 zone、upstream zone、SSL 会话缓存都在共享内存里，访问用 `ngx_shmtx_t`（自旋 + 可选 `sem_t`），页内分配走 slab，见 [Memory](/docs/CS/CN/nginx/memory.md) 与 [slab](/docs/CS/CN/nginx/slab.md)。

#### Connection Limit

`worker_connections` 是**每个 worker 的连接对象总数**，而"连接"不只是客户端连接：

- 纯静态服务：1 个客户端连接 = 1 个 connection；
- 反向代理：1 个客户端连接 = **2 个**（下游 + 上游）；
- HTTP/2 到下游：1 个 TCP 连接可承载 N 个并发 stream（受 `http2_max_concurrent_streams` 限制，默认 128），但仍是 1 个 connection。

```
最大并发请求 ≈ worker_processes × worker_connections ÷ 2      # 反向代理场景
```

同时必须保证 `worker_rlimit_nofile` ≥ `worker_connections × 2`（还要留日志、上游、临时文件的额度），否则会看到 `accept4() failed (24: Too many open files)`，且 nginx 会主动暂停 accept 一段时间。

这套模型就是内核进程机制的落地：master 用 [fork](/docs/CS/OS/Linux/proc/process.md?id=fork) 创建 worker，用[信号](/docs/CS/OS/Linux/proc/signal.md)（`SIGHUP` reload、`SIGQUIT` 优雅退出、`SIGUSR2` 热升级）管理其生命周期，平滑升级靠 [exec](/docs/CS/OS/Linux/proc/process.md?id=exec) 替换映像；worker 之间靠共享内存 + mutex 共享状态，并用 accept mutex 规避 [惊群](/docs/CS/OS/Linux/proc/thundering_herd.md)。完整对照表见 [Processes 知识地图 × Nginx](/docs/CS/OS/Linux/proc/README.md)。

### Reload: Configuration Replacement Without Service Interruption

`nginx -s reload`（SIGHUP）比"重新读一遍配置"精细得多，**四条结论**：

1. **监听 fd 被继承而不是重建**：新 cycle 逐个 `ngx_listening_t` 去旧 cycle 里按同类型同端口找，找到就直接搬 `fd`——所以 reload 期间**没有端口空窗期**，也不会丢 SYN（`cycle` 级的实现见 [process](/docs/CS/CN/nginx/process.md)）。**例外是 `reuseport`**：listen socket 由各 worker 自建自关，交接瞬间会有极短窗口丢 SYN。
2. **新旧 worker 并存再交接**：新 worker 用 `NGX_PROCESS_JUST_RESPAWN` 拉起，旧 worker 收到 `SHUTDOWN` 后停止 accept、处理完存量请求才退出。
3. **失败是安全的**：新配置有语法错时 `ngx_init_cycle()` 返回 NULL，master 回滚，旧 cycle 继续跑。
4. **共享内存按"名字 + tag + 大小"复用**：同名同大小的 zone 直接把旧地址接过来，`limit_req`/`limit_conn` 的计数、缓存索引都**不会**清零；只有改了 `size` 才真正重建。反过来，改了 zone 的 key 却留着同名同大小，reload 会直接失败（两个模块都报 `EMERG`，见 [process](/docs/CS/CN/nginx/process.md?id=reload-what-the-new-cycle-inherits)）。

<div style="text-align: center;">

![reload 的时间线](./img/reload-sequence.svg)

</div>

<p style="text-align: center;">
图 3. reload 的时间线：语法错就地回滚；成功则新旧 worker 短暂并存，旧 worker 排空后才退出。
</p>

两个实践要点：

- 旧 worker 的退出时机取决于它手上的连接。长连接（WebSocket、SSE、长轮询）不释放，旧 worker 就一直不走，表现为 `ps` 里 worker 数量翻倍。`worker_shutdown_timeout 30s;` 是唯一的硬上限（默认 0，即不限）。
- 把结论变成可执行的发布流程（摘流量、排空、回滚判据）见 [practice](/docs/CS/CN/nginx/practice.md)。

### Hot Upgrade: Swap Binary Without Dropping Connections

```shell
kill -USR2 $(cat /run/nginx.pid)           # 1. master fork+exec 新二进制，pid 文件改名 .oldbin
                                           #    此时新旧两套 master+worker 同时存在
kill -WINCH $(cat /run/nginx.pid.oldbin)   # 2. 旧 master 让其 worker 优雅退出
kill -QUIT  $(cat /run/nginx.pid.oldbin)   # 3. 确认新版本没问题后，退出旧 master
# 回滚：kill -HUP 旧 master（重新拉起旧 worker）+ kill -QUIT 新 master
```

能"两边同时听同一个端口"，是因为监听 fd 不走重新 bind，而是从旧 master 用环境变量（`NGINX="6;7;8;"`）传给新进程，细节见 [process](/docs/CS/CN/nginx/process.md)。

### Signal Table

信号处理函数统一是 `ngx_signal_handler()`，它只负责给全局标志位置 1，真正的动作在 master 主循环里执行。表定义在 `os/unix/ngx_process.c`：

| 信号 | `nginx -s` | master 收到 | worker 收到 |
| :-- | :-- | :-- | :-- |
| `SIGHUP` | `reload` | `ngx_reconfigure`：重新加载配置 | 忽略 |
| `SIGUSR1` | `reopen` | `ngx_reopen`：重开日志文件 | `ngx_reopen`：重开日志文件 |
| `SIGWINCH` | — | `ngx_noaccept`：停止接受新连接（热升级第 2 步） | 调试模式下视为 QUIT |
| `SIGTERM` | `stop` | `ngx_terminate`：立即退出 | 立即退出 |
| `SIGINT` | — | 同 `SIGTERM` | 立即退出 |
| `SIGQUIT` | `quit` | `ngx_quit`：优雅退出 | 优雅退出 |
| `SIGUSR2` | — | `ngx_change_binary`：热升级 | 忽略 |
| `SIGCHLD` | — | `ngx_reap`：回收子进程 | — |
| `SIGALRM` | — | `ngx_sigalrm`：延时退出计时 | `timer_resolution` 的心跳 |
| `SIGIO` | — | `ngx_sigio` | 忽略 |
| `SIGSYS`、`SIGPIPE` | — | 安装为 `SIG_IGN` | 同 |

> **TERM 与 QUIT 的区别是面试与事故现场的高频考点**：`TERM` 会让 worker 立刻 `ngx_worker_process_exit()`，正在处理的请求被中断（客户端看到 502 或连接重置）；`QUIT` 先关监听、再等所有活动连接自然结束。kill 掉 nginx 之前请想清楚用哪个。

## Request Lifecycle

进程模型回答了「谁在处理」，这一节回答「一个请求怎么被处理」。下图是主干，每个节点都对应一篇专题页；这里只讲走到那一步会遇到什么、最容易错在哪。

<div style="text-align: center;">

![一次请求在 nginx 内部的主干路径](./img/request-lifecycle.svg)

</div>

<p style="text-align: center;">
图 4. 一次请求从 accept 到 keepalive 的主干路径，橙底为框架内置阶段，紫底为上游交互。
</p>

1. **accept**：连接从监听套接字被收进某个 worker 的连接池。多个 worker 抢同一个 listen fd 会惊群，nginx 靠 accept mutex 或内核的 `SO_REUSEPORT` / `EPOLLEXCLUSIVE` 分摊；`worker_connections` 不足时不会是 OOM，而是 `accept4() failed (24: Too many open files)`，之后 nginx 主动暂停 accept 一段时间。→ [Event](/docs/CS/CN/nginx/event.md)

2. **定配置**：先按 `listen` + `server_name` 定虚拟主机，再按 URI 选 `location`（精确 → `^~` → 正则按书写顺序 → 最长前缀）。这一跳最容易错的是**继承**：标量指令子块没设才继承父块，数组型（`add_header`、`proxy_set_header`）是整体覆盖——子块写一条就顶掉父块全部。→ [Configuration](/docs/CS/CN/nginx/config.md)

3. **过阶段**：`POST_READ → SERVER_REWRITE → FIND_CONFIG → REWRITE → POST_REWRITE → PREACCESS → ACCESS → POST_ACCESS → PRECONTENT → CONTENT → LOG`。CONTENT 只能有一个 handler，其余阶段可挂多个；内部重定向只把 `phase_handler` 拨回 `SERVER_REWRITE`，不是"重走一遍"。→ [HTTP](/docs/CS/CN/nginx/HTTP.md)、报文解析见 [parser](/docs/CS/CN/nginx/parser.md)

4. **限流**：`PREACCESS` 是访问控制的第一道闸，`limit_req`（漏桶）与 `limit_conn`（并发数）都在这一步；两者默认状态码都是 503，对客户端和监控都不友好，建议改 429。→ [security](/docs/CS/CN/nginx/security.md)

5. **回源**：`proxy_pass` 把请求交给 `upstream`。默认是平滑加权轮询而非 `i % n`；`max_fails` 默认 **1**、且是**被动**健康检查；POST 默认不重试。上游写域名时**一次解析、长期不变**——要跟着 DNS 走必须配 `zone` + `resolver` + `resolve`，否则改 IP 只能 reload。→ [Upstream](/docs/CS/CN/nginx/upstream.md)，gRPC 上游见 [grpc](/docs/CS/CN/nginx/grpc.md)

6. **缓存**：命中就省掉第 5 步。对外只有 7 个状态，`proxy_cache_lock` 挡击穿，`use_stale` 决定上游挂掉时是否先送旧内容。→ [Cache](/docs/CS/CN/nginx/cache.md)

7. **TLS**：整条链路跑在 TLS 上时，握手在 accept 之后、读请求之前完成（`listen 443 ssl;` 之后 `http2 on;` 即开 HTTP/2；HTTP/3 是另一条 `listen 443 quic reuseport;`）。三处反直觉的默认值：`ssl_session_cache` 是 `none`（声明支持复用但不真存，不等于 `off`）、`ssl_session_tickets` 开着、`proxy_ssl_verify` 是 off（回源默认不校验证书）。→ [tls](/docs/CS/CN/nginx/tls.md)，QUIC 见 [http3](/docs/CS/CN/nginx/http3.md)

8. **记日志**：LOG 阶段不进阶段循环，它在请求销毁时被直接遍历调用。`$request_time` 与 `$upstream_response_time` 之差就是 nginx 自己的开销；线上定位先用 `error_log ... debug` + `debug_connection`，再考虑 [strace](/docs/CS/OS/Linux/Tools/strace.md)。→ [log](/docs/CS/CN/nginx/log.md)

再往外一圈：[stream](/docs/CS/CN/nginx/stream.md)（四层代理，与 http 平行、没有 location）与 [mail](/docs/CS/CN/nginx/mail.md) 是另外两套框架，同一套进程与事件模型，换了一份配置语法。

这一路上真正吃的是内存与缓冲：连接对象来自连接池，请求体躺在 buf 链里，共享内存走 slab——见 [Memory](/docs/CS/CN/nginx/memory.md)、[buffer](/docs/CS/CN/nginx/buffer.md)、[slab](/docs/CS/CN/nginx/slab.md)。

## Performance Tuning Checklist

看得见瓶颈之后，再谈把参数往哪边推。下面是按子系统归类的起点，不是教条：

**进程与连接**

- `worker_processes auto;` + `worker_cpu_affinity auto;`
- `worker_rlimit_nofile` 抬高，并同步系统 `ulimit -n` 与 `fs.file-max`
- `worker_connections` 按上文公式估算，别只看客户端数
- `worker_shutdown_timeout 30s;`（reload 时防止旧 worker 被长连接拖住）

**accept 路径**

- Linux 4.5+ 且多 worker：默认走 `EPOLLEXCLUSIVE`，不需要额外配置
- 想要每个 worker 独立监听队列：`listen ... reuseport;`（注意 reload 时旧 socket 关闭可能丢少量 SYN）
- `accept_mutex` 自 1.11.3 起默认 **off**，只有在 EPOLLEXCLUSIVE 不可用或特殊场景下才需要打开
- 高并发新连接：`multi_accept on;`
- 系统侧：`net.core.somaxconn`（默认 128 常常是瓶颈，nginx 的 `listen ... backlog=` 默认 511 会被它截断）

**传输**

- 静态文件：`sendfile on; tcp_nopush on; tcp_nodelay on;`（`nopush` 与 `nodelay` 并不矛盾，前者管响应头+首块一起发，后者管后续小块不再攒）
- 大文件：`sendfile_max_chunk 2m;`（防止单个大连接独占 worker）、`aio threads;` + `directio 8m;`（线程池的任务队列与 eventfd 完成路径见 [threadpool](/docs/CS/CN/nginx/threadpool.md)）
- 文件描述符缓存：`open_file_cache max=10000 inactive=30s;`
- 响应体缓冲：`output_buffers`、`postpone_output`（默认 1460，凑一个 MSS）

**上游**

- `proxy_http_version 1.1;`（1.29.7 起默认）+ upstream `keepalive`
- `proxy_buffering on;`（默认开）让 nginx 尽快把上游响应收完、释放上游连接
- 客户端慢：`proxy_request_buffering on;`（默认开）先把请求体收完再发给上游，避免上游被慢客户端拖住

**内核参数配合**

```shell
# /etc/sysctl.conf（常见起点，按业务调整）
net.core.somaxconn = 65535
net.ipv4.ip_local_port_range = 1024 65535     # 反代场景上游端口消耗大
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
fs.file-max = 1000000
```

这些开关各自的收益量级，看 [benchmark](/docs/CS/CN/nginx/benchmark.md)：8 组对照实验，顺带标出哪些差异其实落在噪声里——比记住一堆"调优建议"更有用。

## Common Pitfalls

> [!WARNING]
> 下面每一条都是"配置看起来没问题，但行为与直觉不符"的类型，排查时优先怀疑它们。

1. **数组型指令跨层是覆盖，不是合并。** 在 `server` 里写了 `add_header X-A 1;`，又在 `location` 里写 `add_header X-B 2;`，最终响应里只有 `X-B`。`proxy_set_header` 同理（这是"上游收不到 Host 头"的经典原因）。1.29.3 起可以用 `add_header_inherit merge;` 改成合并。
2. **`if` 在 location 里会创建隐式嵌套 location**（"if is evil"），导致 `proxy_pass`、`try_files` 行为异常。能用 `map`、`location`、`return` 表达的逻辑都不要用 `if`。
3. **`root` 与 `alias` 的语义不同**：`root` 是拼接（`root + URI`），`alias` 是替换（把 location 前缀换成 alias）。`alias` 与 `try_files` 组合有历史 bug，需要 `try_files` 时用 `root`。
4. **`proxy_pass` 结尾带不带 URI 完全不同**：`proxy_pass http://backend;` 原样透传 URI；`proxy_pass http://backend/;` 会把 location 前缀替换成 `/`。
5. **`accept_mutex` 默认值变过。** 大量中文资料仍写"nginx 默认开启 accept mutex 解决惊群"——1.11.3 起默认是 `off`，因为内核的 `EPOLLEXCLUSIVE` 更优雅。
6. **upstream keepalive 默认开关变过。** 1.29.7 起 upstream `keepalive` 默认启用（默认池 32），`proxy_http_version` 默认 1.1 且不再发送 `Connection` 头。老配置显式写 `proxy_set_header Connection "";` 在 1.29.7 之后是多余甚至有害的。
7. **开源版没有主动健康检查。** `max_fails/fail_timeout` 是被动的，只有真实请求失败才会标记节点不可用。
8. **`limit_req` 的 `burst` 与 `nodelay` 一起用等于"允许突发但按速率放行"**；不加 `nodelay` 时突发请求会被排队，客户端看到的是延迟而非 503。
9. **reload 不会重置共享内存里的限流计数与缓存索引**：同名同大小的 zone 会被复用。看到"reload 后限流好像没生效"，先查 zone 的 `key` 与 `size` 是否改过，别急着归因于清零。
10. **长连接会拖住 reload 的旧 worker**，表现为内存持续增长、worker 数量不收敛：`worker_shutdown_timeout` 是唯一的硬约束。
11. **`worker_connections` 不够时不是 OOM，而是 `EMFILE`** —— nginx 会打印 `accept4() failed (24: Too many open files)` 并暂停 accept，客户端表现为连接超时。
12. **HTTP/2 的 GOAWAY 不是错误**：`http2_max_requests` 达到后正常换连接。
13. **`$request_uri` 是可缓存变量，`$uri` 才是不可缓存的**（内部重定向会改后者），日志里取错会得到改写前/后的 URI。
14. **1.31.9 起对畸形请求更严格**：请求头行不带冒号（以前被容忍）现在**直接拒绝**；chunked 请求体分帧开销异常大时也直接拒绝。升级后 400/501 变多，先怀疑这条而不是业务。

## Source Reading and Debugging

踩完这些坑，如果还想追到代码里：读源码从两处入手——**容器**与**模块**。容器是 `ngx_queue_t` / `ngx_rbtree_t` / `ngx_radix_tree_t` / `ngx_hash_t`，全部侵入式——节点嵌在宿主结构体里，取宿主靠偏移宏反算，见 [struct](/docs/CS/CN/nginx/struct.md)；模块是 `ngx_modules[]`，它在 `configure` 阶段生成，**数组顺序就是优先级**，同一阶段内后注册的模块先执行，见 [module](/docs/CS/CN/nginx/module.md)。这两层看懂，剩下的官方模块基本是填空；不想动 C 的话，官方 njs 能直接在配置里跑 JS（`js_content`、`js_set`），见 [njs](/docs/CS/CN/nginx/njs.md)。

真要动手，是这样把它跑起来、打断点：

### Compile Time

```shell
./configure --with-debug --with-http_ssl_module --with-http_v2_module --with-stream
vim objs/Makefile        # 把 -O 改成 -O0，方便 gdb 单步
make && make install
```

### Runtime Debugging

```shell
nginx -t                 # 配置语法检查
nginx -T                 # 打印合并后的完整配置（排"配置没生效"的第一手段）

# gdb 调试 worker（master 不处理业务，必须跟子进程）
gdb /usr/local/nginx/sbin/nginx
(gdb) set follow-fork-mode child
(gdb) set detach-on-fork off
(gdb) b ngx_event_accept
(gdb) r
```

打开 coredump：

```nginx
worker_rlimit_core 500m;
working_directory /tmp;
```

```shell
ulimit -c unlimited      # systemd 下还需 LimitCORE=infinity
gdb /usr/sbin/nginx <core file>
```

线上出问题的第一动作通常不是 gdb，而是拿状态码和日志关键字去对剧本：见 [troubleshooting](/docs/CS/CN/nginx/troubleshooting.md)。

## Upgrade Checklist

换版本前按这五条过一遍，能挡住绝大多数"升级完才出事"：

1. **先把差异打出来**：新配置 `nginx -T` 与线上跑的那份 diff，再 `nginx -V` 确认编译参数没丢（`--with-http_v2_module`、`--with-http_v3_module`、`--with-debug`、`--with-control-api`）。
2. **查默认值有没有变**：1.29.7 起 upstream `keepalive` 默认开启、`proxy_http_version` 默认 1.1 —— 老配置里那句 `proxy_set_header Connection "";` 现在是多余甚至有害的；`add_header_inherit` 默认仍是 `off`，想跨层合并必须显式写 `merge`。
3. **警惕更严的解析**：1.31.9 起，请求头行不带冒号、chunked 分帧开销异常大的请求会被**直接拒绝**——升级后 400/501 变多，先怀疑这条而不是业务（见 [Common Pitfalls](#common-pitfalls) 第 14 条）。
4. **别在流量高峰做 reload**：reload 本身不丢连接、也不清限流计数（同名同大小 zone 复用），但新旧 worker 并存期间内存会短时接近翻倍，旧 worker 还可能被长连接钉住——发布前确认 `worker_shutdown_timeout` 有值。
5. **尽量一步到位**：1.31.6 → 1.31.11 之间累计 117 个提交、22 项 CVE 相关修复，卡在中间小版本等于把已知问题留在线上；升完用 [benchmark](/docs/CS/CN/nginx/benchmark.md) 的同款压测对比一轮再放量。

## New Capabilities Since 1.29

正文到这里结束，接下来的四节是索引。

1.29 之后陆续进场的一批能力，不少是把以前只有 Plus 才有的东西放进开源版。它们散在各分册里，这里按进场顺序列一张索引，「起始版本」一列回答的是「这东西从哪版开始能用」：

| 能力 | 起始版本 | 落点 |
| :-- | :-- | :-- |
| `early_hints` 透传 103 Early Hints | 1.29.0 | [HTTP](/docs/CS/CN/nginx/HTTP.md) |
| `ssl_certificate_compression` 证书压缩 | 1.29.1 | [tls](/docs/CS/CN/nginx/tls.md) |
| `add_header` 跨层合并（`add_header_inherit merge`） | 1.29.3 | [config](/docs/CS/CN/nginx/config.md) |
| `ssl_ech_file`（ECH，需 OpenSSL 4.0+） | 1.29.4 | [tls](/docs/CS/CN/nginx/tls.md) |
| upstream 侧 sticky 会话 | 1.29.6 | [upstream](/docs/CS/CN/nginx/upstream.md) |
| `least_time` 负载均衡（`header` / `last_byte`） | 1.31.0 | [upstream](/docs/CS/CN/nginx/upstream.md) |
| `location $var` 谓词匹配 | 1.31.5 | [config](/docs/CS/CN/nginx/config.md) |
| Control API（master 进程的 REST 接口） | 1.31.5 | [practice](/docs/CS/CN/nginx/practice.md) |
| `client_body_early_read` 提前读请求体 | 1.31.5 | [HTTP](/docs/CS/CN/nginx/HTTP.md) |
| `ngx_http_json_module` 请求体 JSON 取变量 | 1.31.5 | [HTTP](/docs/CS/CN/nginx/HTTP.md) |

## Ecosystem

nginx 很少是唯一选项：同一条链路上通常还站着下面这些项目，选型与排障时值得对照。

| 项目 | 与 nginx 的关系 |
| :-- | :-- |
| [OpenResty](/docs/CS/CN/nginx/OpenResty.md) | nginx + LuaJIT + 大量 lua-nginx-module，把 nginx 变成可编程应用服务器 |
| Tengine | 淘宝 fork，增加了主动健康检查、动态模块等国内常用能力 |
| [Kong](/docs/CS/CN/nginx/Kong.md) | 基于 OpenResty 的 API 网关 |
| NGINX Plus | 官方商业版：主动健康检查、dashboard API、动态 upstream、session persistence 增强等 |
| [HAProxy](/docs/CS/CN/Tools/HAProxy.md) | 同为事件驱动代理，L4/L7 负载均衡更细，统计与可观测性更强 |
| Envoy / [Pingora](/docs/CS/CN/Pingora.md) | 云原生 / Rust 时代的新一代代理，xDS 动态配置、HTTP/2 上游为一等公民 |

各代代理的系统性对比（nginx / HAProxy / Envoy / Caddy / Pingora）单独成篇：[compare](/docs/CS/CN/nginx/compare.md)。

## Links

- [Computer Network](/docs/CS/CN/CN.md)
- [HTTP](/docs/CS/CN/HTTP/HTTP.md)
- [TCP](/docs/CS/CN/TCP/TCP.md)
- [Socket](/docs/CS/CN/Socket.md)
- [Caddy](/docs/CS/CN/Caddy.md)
- [F5](/docs/CS/CN/f5/f5.md)

## References

1. [nginx documentation](https://nginx.org/en/docs/)
2. [nginx 源码（1.31.11）](https://nginx.org/download/nginx-1.31.11.tar.gz)
3. [Inside NGINX: How We Designed for Performance & Scale](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
4. [The Architecture of Open Source Applications — nginx](https://www.aosabook.org/en/nginx.html)
5. [Nginx 教程](https://dunwu.github.io/nginx-tutorial/#/README)
6. [NGINX Tuning For Performance](https://www.nginx.com/blog/tuning-nginx/)
