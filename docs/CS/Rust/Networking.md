## Introduction

`tokio::net` 不是"另一套网络栈"。它拿的是同一批 socket、同一个 `bind`/`listen`/`accept`/`connect`，只是把每个调用的等待方式换成 reactor 通知。所以这一层真正需要理解的不是 API 列表，而是三件事：**连接是怎么被排队的**（backlog 与 accept 的关系）、**流的两端在什么情况下会说谎**（写成功不等于对方收到、读到 0 不等于对方关干净）、**哪些能力根本不在这一层**（TLS、DNS 缓存、连接超时、keepalive 都得自己补）。

trait 层的读写契约、缓冲与取消语义在 [Async_IO](/docs/CS/Rust/Async_IO.md)；本篇只讲 socket 这一侧的语义与工程形状。同步版本的同类 API 在 [Std_OS](/docs/CS/Rust/Std_OS.md) 的 `net` 一节，其错误 `kind` 与 errno 对照也可以在那里查。

> [!NOTE]
> 实测环境：`rustc 1.98.1`、`tokio 1.53.2`、`mio 1.2.4`、`socket2 0.6.5`，宿主 `aarch64-apple-darwin`，全部走本机回环。回环没有真实时延、没有丢包、没有 MTU 限制，涉及网络的结论在跨机房场景要重新验证。

## TcpListener: bind, backlog, accept

`bind` 的第一件事是解析地址，第二件事才是建 socket。tokio 自己只做后者，前面套了一层 `mio`：

```rust
fn bind_addr(addr: SocketAddr) -> io::Result<TcpListener> {
    let listener = mio::net::TcpListener::bind(addr)?;
    TcpListener::new(listener)
}
```

`mio` 那边做的事比想象中多，其中两条默认值经常被说错：

```rust
#[cfg(not(windows))]
set_reuseaddr(&listener.inner, true)?;

bind(&listener.inner, addr)?;
// Use the same backlog value as the standard library.
let backlog = if cfg!(target_os = "horizon") {
    20
} else if cfg!(target_os = "haiku") {
    32
} else {
    128
};
listen(&listener.inner, backlog)?;
```

**SO_REUSEADDR 在非 Windows 上是默认打开的**（Windows 上故意不设，因为它的语义允许"劫持"正在使用的端口，与 Unix 完全不同）。**默认 backlog 是 128，不是很多人以为的 1024**——这个值刻意与 `std` 保持一致。

backlog 到底卡在哪，测一次最清楚。用 `socket2` 手工 `listen(1)` 与 `listen(1024)`，然后**不 accept**、连发 8 个连接：

```text
backlog=1 without accept, 8 connects: ok=1 failed=7
backlog=1024 without accept, 8 connects: ok=8 failed=0
```

读法：backlog 是**已完成三次握手、但还没被 accept 取走的连接**的队列上限。队列满了以后内核不再回 `SYN-ACK`，`connect` 不会报错，而是**卡住**（实测里 7 个连接超时）。这解释了两类线上现象：服务端 accept 循环被慢逻辑堵住时，客户端表现为"连不上"而不是"服务器拒绝"；以及 backlog 太小 + 突发流量 = 连接超时率，而不是错误码。

`accept` 的实现就是"等事件 → 试一次 → 空欢喜就抹掉就绪标记"：

```rust
pub fn poll_accept(&self, cx: &mut Context<'_>) -> Poll<io::Result<(TcpStream, SocketAddr)>> {
    loop {
        let ev = ready!(self.io.registration().poll_read_ready(cx))?;

        match self.io.accept() {
            Ok((io, addr)) => {
                let io = TcpStream::new(io)?;
                return Poll::Ready(Ok((io, addr)));
            }
            Err(ref e) if e.kind() == io::ErrorKind::WouldBlock => {
                self.io.registration().clear_readiness(ev);
            }
        }
    }
}
```

`accept` 的取消安全性在 1.53.2 的文档里是明确承诺的：

```text
/// # Cancel safety
///
/// This method is cancel safe. If the method is used as a branch in
/// [`tokio::select!`] and another branch
/// completes first, then it is guaranteed that no new connections were
/// accepted by this method.
```

也就是说"`select!` 里同时等新连接和关闭信号"这种常见形状是安全的：没被接受时取消，不会丢连接。**但这不是可以跨版本假设的性质**——取消安全性是每个方法各自写进文档的契约，升级 tokio 时要按你依赖的那个版本重新读一遍（对照表见 [Async_IO](/docs/CS/Rust/Async_IO.md) 的取消一节）。

一个 accept 循环的最小正确形状，四件事都不能省：

```rust
loop {
    let (stream, peer) = tokio::select! {
        r = listener.accept() => r?,
        _ = shutdown.cancelled() => break,
    };
    let permit = semaphore.clone().acquire_owned().await?;   // 上限
    tokio::spawn(async move {
        let _permit = permit;
        let _ = serve(stream, peer).await;
    });
}
```

- **别在循环体里 `await` 业务逻辑**：那会把 accept 队列当成缓冲区用，等价于把 backlog 设成并发数。
- **必须设并发上限**：无上限 `spawn` 只会把队列压力换成内存压力。
- **必须处理 `EMFILE`**：文件描述符耗尽时 `accept` 会持续失败，正确的做法是退避（sleep 一小会儿）而不是热循环重试。
- **必须能被关闭信号打断**：否则进程无法优雅退出。

<div style="text-align: center;">

![连接的三个闸门](./img/tcp-connection-gates.svg)

</div>

<p style="text-align: center;">图 1. 一条连接的三个闸门：左端 connect 只等到握手完成，中段内核两道队列用 backlog 拦人，右端 accept 循环再受并发上限与 fd 数约束；底部三条是后面两节要拆的「成功说谎」，实测数字都来自本机回环。</p>

## TcpStream: connect, DNS, options

`connect` 有两段，而只有一段是异步的。先看源码：

```rust
fn to_socket_addrs(&self, _: sealed::Internal) -> Self::Future {
    use crate::blocking::spawn_blocking;

    let res: Result<SocketAddr, _> = self.parse();

    if let Ok(addr) = res {
        return MaybeReady(sealed::State::Ready(Some(addr)));
    }

    // Run DNS lookup on the blocking pool
    let s = self.to_owned();

    MaybeReady(sealed::State::Blocking(spawn_blocking(move || {
        std::net::ToSocketAddrs::to_socket_addrs(&s)
    })))
}
```

**DNS 解析是阻塞的，走的是阻塞线程池**——因为 `getaddrinfo` 没有异步版本。这带来两个实际结论：解析慢会占用一个阻塞线程（阻塞池打满时连文件操作都一起排队）；以及**不要用"连接超时"顺带当"解析超时"**，正确做法是把 `(host, port)` 的解析和连接分开计量。实测最简单的形状仍然可用：

```text
connect(("localhost", 52169)) -> 127.0.0.1:52169
```

`connect` 本身**没有内置超时**，必须自己套：

```rust
let stream = tokio::time::timeout(Duration::from_secs(3), TcpStream::connect(addr))
    .await
    .map_err(|_| io::Error::new(io::ErrorKind::TimedOut, "connect timeout"))??;
```

`connect` 被取消是安全的：连接要么还没建立、要么建立后 socket 被关，不会留下半开状态在应用层。

建好之后的默认选项，实测与直觉相反：

```text
accepted nodelay=false connector nodelay=false
after set_nodelay(true): true
```

**`TCP_NODELAY` 默认是关的**（Nagle 算法默认开）。tokio 不替你做决定，因为它不知道你的流量是"少量小包、延迟敏感"还是"批量大包、吞吐优先"。写 RPC、游戏、交互式协议时第一件事就该是 `set_nodelay(true)`；批量传输则保持默认。

`peek` 是这一层少数"看一眼不走"的能力，实测确认它不消费数据：

```text
peek got 4 [112, 101, 101, 107]
then read got 4 [112, 101, 101, 107]
```

`peek` 的正确用途是**协议嗅探**（同一端口上区分 HTTP / TLS / 自定义协议），而不是"先看看有没有数据"——判空用 `read` 的 `Ok(0)` 或 `try_read`。

tokio 的 socket 选项只覆盖了最常用的几个（`nodelay`、`ttl`、`broadcast` 等）。`SO_KEEPALIVE` 的间隔、`SO_LINGER`、`SO_RCVBUF`/`SO_SNDBUF`、`IP_TRANSPARENT` 这类要么自己用 `socket2` 建 socket 再 `TcpStream::from_std`，要么拿 `AsRawFd` 走 `setsockopt`。这也是 `TcpSocket` 存在的意义——它允许你在 `bind`/`connect` 之前设置选项：

```rust
let sock = TcpSocket::new_v4()?;
sock.set_reuseaddr(true)?;
sock.set_keepalive(...)?;   // 具体间隔仍是平台差异
let stream = sock.connect(addr).await?;
```

## Splitting: split vs into_split

读写要并发，就得把一条流转成两半。tokio 给了两种，代价不同：

```rust
pub fn split<T>(stream: T) -> (ReadHalf<T>, WriteHalf<T>)
where
    T: AsyncRead + AsyncWrite,
{
    let is_write_vectored = stream.is_write_vectored();

    let inner = Arc::new(Inner {
        stream: Mutex::new(stream),
        is_write_vectored,
    });

    let rd = ReadHalf { inner: inner.clone() };

    let wr = WriteHalf { inner };

    (rd, wr)
}
```

`split(stream)` 把流塞进 `Arc<Mutex<T>>`，读半与写半各持一份引用：**没有堆分配以外的复制，但每次 poll 都要抢一次锁**（临界区里没有 `await`，所以不会跨任务阻塞）。`stream.split()` 借 `&mut self` 的版本不抢锁，代价是两个半必须活在同一个作用域里。

`into_split` 走另一条路：

```text
/// Unlike [`split`], the owned halves can be moved to separate tasks, however
/// this comes at the cost of a heap allocation.
///
/// **Note:** Dropping the write half will shut down the write half of the TCP
/// stream. This is equivalent to calling [`shutdown()`] on the `TcpStream`.
```

| 方式 | 分配 | 同步开销 | 能否分到不同任务 | 适用 |
| :--- | :--- | :--- | :--- | :--- |
| `stream.split()` | 无 | 每次 poll 抢锁 | 否（借用） | 单任务内读写分离 |
| `stream.into_split()` | 一次堆分配 | 无锁（各自持有 half） | 是 | 读写两个任务长跑 |
| `tokio::io::split(stream)` | `Arc<Mutex>` | 每次 poll 抢锁 | 是 | 泛型代码里没有 `into_split` 时 |

最后一行那句 `Drop` 语义要特别注意：**丢掉写半等于 `shutdown(Write)`**。这既是便利（请求发完自动 FIN），也是坑（提前 drop 会让对端以为你说完了）。

## The Write Side: Backpressure and Closed Peers

写侧有三个"看起来成功、实际不确定"的层次，一层比一层隐蔽。

**第一层：`poll_write` 返回 `Pending` 表示内核发送缓冲满了。** 这不是错误，是背压。实测向一个不读的对端写 4 MiB：

```text
timer won, write_all cancelled mid-way
peer received 842008 of 4194304 bytes
```

能一口气被内核收下的量在 0.8–2.1 MiB 之间浮动（取决于发送缓冲与对端接收窗口）。这些字节**已经在你的进程之外**，所以你既不能回滚，也不能认为"没写成功"。这也是异步写天然背压的来源：`write_all` 卡在 `Pending` 就是在告诉你下游满了，不需要额外的信号量。

**第二层：对端优雅关闭后，写仍然会"成功"。** 对端 `drop` 了 socket（发 FIN），本端继续写：

```text
peer closed gracefully -> 50 writes x 4096 = 200 KiB all returned Ok
```

另一次同样的实验在第 47 次写时拿到 `kind=BrokenPipe os=Some(32)`。两次结果不同，原因很简单：**FIN 只表示"我不再发了"，不代表"我不收了"**。本端不知道对端是否已经关掉整个 socket，只有等内核拿到 RST 之后写才会失败。所以"写成功"永远只是"交给了内核"。

**第三层：对端带未读数据关闭会发 RST，写立刻失败。** 如果对端在缓冲区还有未读数据时 `close`，内核发 RST；本端下一次写直接报错：

```text
peer closed with unread data (RST) -> write #1 failed kind=BrokenPipe os=Some(32)
```

同一份代码落成两种错误 `kind`（`BrokenPipe` EPIPE 与 `ConnectionReset` ECONNRESET，取决于平台与到达时机），所以**判断"对端走了"不能 `match` 具体 kind**，应该按"这类错误不可恢复、直接结束这条连接"处理。这与 [Std_IO](/docs/CS/Rust/Std_IO.md) 里"按 kind 分支时不要假设平台一致"是同一条纪律。

工程上的三条结论：

- 把 `write_all(...).await` 的返回值当"对端收到"是错的，它只代表"内核收下"。
- 长连接要**主动**探活（应用层心跳或 `SO_KEEPALIVE`），不能指望"写失败"及时发现对端消失。
- 代理类程序必须在**两个方向都**处理 `Ok(0)` 与写错误，否则会留下半死的连接占着资源。

## Reading: EOF, RST, and peek

读侧只有两个返回值需要读懂：

- `Ok(0)` 是 EOF：对端发了 FIN，或本地已 `shutdown(Read)`。
- `Err(e)` 里的 `ConnectionReset` / `BrokenPipe`：对端是被 RST 干掉的（进程被杀、机器掉线、带未读数据 `close`）。

`Ok(0)` 之后不要继续读——会立刻再拿到 `Ok(0)`，形成忙等。这与 [Async_IO](/docs/CS/Rust/Async_IO.md) 里"EOF 是 `Ok` 不是 `Err`"是同一条。

读侧更容易被忽略的是**边界**：`read` 给出的是"这次有多少字节"，不是"这条消息"。实测两次 `write`（`"AB"`、`"CD"`）被一次 `read` 合并取回 4 字节；反过来一次写也可能被拆成多次读。所以任何协议都要么有长度前缀，要么有分隔符，要么两者都有——这就是 `BufReader` + `read_until` 或 `tokio_util::codec` 存在的理由。

## UDP and Unix Sockets

UDP 在 tokio 里是 `UdpSocket`，语义与 TCP 的差别不在 API 而在**边界与不可靠性**：

```text
udp datagrams: first=[65] second=[66, 66]
```

两次 `send_to` 对应两次 `recv_from`，边界天然保留。代价是三件事必须自己兜：丢包（没有重传）、乱序（没有排序保证）、以及**接收缓冲不够时数据被截断丢弃**——`recv_from` 的返回值是"这次放进缓冲的字节数"，超出的部分不会告诉你丢了多少。所以 UDP 协议的头部要么定长小、要么先读长度再按长度分配。

Unix 域套接字（`UnixListener` / `UnixStream`）的 API 与 TCP 版几乎一一对应，`split`/`into_split` 也都在。两个实践差异：路径是文件系统对象，进程崩溃会留下**僵尸 socket 文件**导致下次 `bind` 报 `AlreadyExists`（要显式 `remove_file`，注意这不是"清空"，而是会踩到其他存活进程的 socket）；路径长度受 `sockaddr_un` 限制（Linux 约 108 字节、macOS 约 104 字节），超长路径会以 `InvalidInput` 失败，长路径场景要用 Linux 的抽象命名空间或先 `chdir`。

## What tokio::net Leaves Out

这一层刻意不管的东西，往往才是生产环境要补的：

| 缺口 | 现状 | 补法 |
| :--- | :--- | :--- |
| TLS | 完全不在 `tokio::net` 里 | `tokio-rustls`（`TlsAcceptor` / `TlsConnector` 包在 TCP 之上） |
| DNS 缓存 | 每次 `connect(host)` 都解析 | `hickory-resolver`，或连接池按 IP 复用 |
| 连接超时 | 没有内置 | `tokio::time::timeout` 包 `connect` |
| keepalive 间隔 | 只有平台默认，没有高层 API | `socket2` / `TcpSocket` + `setsockopt` |
| `SO_LINGER` | 没有 | `socket2`，且要清楚它会让 `close` 阻塞 |
| 优雅关闭 | 没有 | `CancellationToken` + 停止 accept + 等在飞请求（`JoinSet`） |
| 代理协议 / 透明代理 | 没有 | 应用层实现；或走 [Nginx](/docs/CS/CN/nginx/nginx.md) 这类前置 |

其中"优雅关闭"最值得单独说一句：`tokio::net` 只提供 `TcpListener` 和 `TcpStream`，而"停止接受新连接、把已有连接处理完、再退出"是一段必须自己编排的状态机——停止 accept 是第一步（`select!` 里打断循环），等在飞请求是第二步（`JoinSet::join_all` 或计数信号量），最后才是 `shutdown` 各条连接的写端。漏掉第二步的表现是进程退出时正在处理的请求被腰斩。

## Choosing the Right Shape

| 需求 | 用什么 | 注意 |
| :--- | :--- | :--- |
| 客户端一次请求 | `TcpStream::connect` + `timeout` | `connect` 无内置超时；DNS 走阻塞池 |
| 长连接 RPC | `set_nodelay(true)` + 长度前缀分帧 | 默认 Nagle 开着 |
| 服务端 accept 循环 | `select!` + 信号量 + `spawn` | 别在循环体里 `await` 业务逻辑 |
| 读写并发 | `into_split`（跨任务）/ `split`（同任务） | `into_split` 的写半 `drop` 等于 `shutdown` |
| 双向代理 | `copy_bidirectional` | 自带半关闭 |
| 同端口多协议 | `peek` 嗅探 | `peek` 不消费数据 |
| 低延迟小包 | `UdpSocket` | 无重传、无排序、缓冲不足即截断 |
| 本机进程间通信 | `UnixStream` | 路径长度受限，崩溃留僵尸文件 |
| 需要自定义 socket 选项 | `TcpSocket` / `socket2` + `from_std` | 选项必须在 `connect` 之前设 |

## Common Pitfalls

1. **以为 backlog 默认 1024**：mio（以及 std）用的是 128；队列满了 `connect` 是超时而不是报错（实测 `listen(1)` 时 8 个连接只有 1 个成功）。
2. **在 accept 循环里 `await` 处理请求**：accept 队列被当成缓冲，吞吐塌到"一次一个连接"。
3. **不设并发上限就 `spawn`**：队列压力变成内存压力，最终 OOM 而不是变慢。
4. **不处理 `EMFILE`**：fd 耗尽时 `accept` 持续失败，热循环重试会把 CPU 打满，必须退避。
5. **给 `connect` 加超时就算完事**：DNS 解析在阻塞池里，超时语义要单独考虑；频繁按域名连接还会每次重新解析。
6. **忘了 `set_nodelay`**：默认 Nagle 开着，小包请求-响应会多出延迟（实测默认 `nodelay=false`）。
7. **把 `write_all` 返回 `Ok` 当成对端收到**：对端优雅关闭后仍可写 200 KiB 全部成功（实测），只有 RST 才会报错。
8. **`match` 写错误的 `kind` 区分"对端关闭"**：同一场景在 macOS 是 `BrokenPipe`、在其他时机可能是 `ConnectionReset`，按可恢复性分类而不是按 kind 分类。
9. **`Ok(0)` 之后继续读**：立刻再拿到 `Ok(0)`，变成忙等。
10. **`into_split` 之后提前 `drop` 写半**：等价于 `shutdown(Write)`，对端会以为你的请求已经发完。
11. **以为 `tokio::net` 带 TLS 或连接池**：两者都要额外 crate，`tokio::net` 只提供 socket 与就绪等待。

## Links

- [异步运行时](/docs/CS/Rust/Async_Runtime.md)
- [异步编程](/docs/CS/Rust/Async.md)
- [错误处理](/docs/CS/Rust/Error_Handling.md)

## References

1. [`tokio::net` module docs](https://docs.rs/tokio/latest/tokio/net/index.html)
2. [`TcpListener`](https://docs.rs/tokio/latest/tokio/net/struct.TcpListener.html)
3. [`TcpStream`](https://docs.rs/tokio/latest/tokio/net/struct.TcpStream.html)
4. [`TcpSocket`](https://docs.rs/tokio/latest/tokio/net/struct.TcpSocket.html)
5. [`tokio-rustls`](https://docs.rs/tokio-rustls/latest/tokio_rustls/)
6. [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
7. [`socket2` crate docs](https://docs.rs/socket2/latest/socket2/)
