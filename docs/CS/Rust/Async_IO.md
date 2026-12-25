## Introduction

`std::io` 的 `Read`/`Write` 是**阻塞**语义：没数据就睡在系统调用里，内核把线程挂起。异步 IO 层要做的不是换一套系统调用，而是把同一批调用（`read`/`write`/`accept`/`shutdown`）改写成"**只问我一次，没准备好就还我一个 Pending**"的形状。这一次改写牵出三个后果，也是本篇的主线：**就绪不等于有数据**，所以 `WouldBlock` 必须在 trait 内部被消化掉；**取消是常态**，所以"读满"与"写完"这种有状态的便利方法在 `select!` 里会丢数据；**文件与标准流没有就绪通知**，所以它们在异步运行时里只能借用阻塞线程池。

和 [Async](/docs/CS/Rust/Async.md) 的分工：那一篇讲 `Future`、`poll`、`Waker`、`Pin` 这套语言机制，[Async_Runtime](/docs/CS/Rust/Async_Runtime.md) 讲调度器与 reactor；这一篇只讲**trait 层**——`AsyncRead` / `AsyncWrite` / `AsyncBufRead` 的契约、缓冲与分帧、错误与取消语义。它们坐在 [Std_IO](/docs/CS/Rust/Std_IO.md) 定下的读写语义之上，把"谁负责重试"这件事从内核挪到了 waker。

> [!NOTE]
> 实测环境：`rustc 1.98.1`、`tokio 1.53.2`（`features = ["full"]`）、宿主 `aarch64-apple-darwin`。tokio 源码引文取自本机缓存的 `tokio-1.53.2` crate，行号不入正文。文中的 `os error 35` / `os error 32` 是 macOS 的 errno 数字，Linux 上 `WouldBlock` 是 11。

## Readiness, Not Completion: What poll_read Actually Does

先看清底层到底发生了什么。把一个 socket 设为非阻塞直接 `read`，没数据时拿到的不是 0、也不是错误中断，而是一个可以重试的信号：

```text
nonblocking read -> kind=WouldBlock raw_os_error=Some(35)
```

这就是**就绪模型**的全部秘密：系统调用照旧发起，只是"这次没有"变成了返回值。`AsyncRead::poll_read` 做的事，就是把这个返回值翻译成 `Poll::Pending` 并把 waker 挂到 reactor 上，等下一次可读事件再叫醒你。所以异步读的每一次 `Pending` 背后都对应一次**失败的系统调用**——这不是浪费，而是"我先猜一次，猜错就等通知"这个策略的成本。

三种模型值得放在一起对照，因为它们决定了整层的形状：

| 模型 | 谁在等 | 拿到的结果 | 代表 |
| :--- | :--- | :--- | :--- |
| 阻塞 | 内核挂起线程 | 数据或错误 | `std::io::Read`、`std::net::TcpStream::read` |
| 就绪 | reactor 等事件，用户重试 | "现在可读"，数据还要你再读一次 | tokio（epoll / kqueue / IOCP） |
| 完成 | 内核自己搬运 | "读了多少、放在哪" | io_uring（linux 5.1+，tokio 的 `uring` 模块仍在实验） |

就绪模型有一处必须由实现方承担的脏活：**事件与数据之间有时间差**。select 说可读了，但另一个人（另一个任务、另一个线程）可能已经把数据读走。tokio 的通用重试循环就长这样：

```rust
loop {
    let event = self.readiness(interest).await?;

    let coop = std::future::poll_fn(crate::task::coop::poll_proceed).await;

    match f() {
        Err(ref e) if e.kind() == io::ErrorKind::WouldBlock => {
            self.clear_readiness(event);
        }
        x => {
            coop.made_progress();
            return x;
        }
    }
}
```

读法有三层。**先等事件**，**再试一次真正的系统调用**，`WouldBlock` 说明这次事件是空欢喜，于是 `clear_readiness` 把"已就绪"标记抹掉、重新排队等下一次——这正是"就绪不等于有数据"的落地处理，也是使用方永远看不到 `WouldBlock` 的原因。中间那行 `poll_proceed` 是**协作预算**：一个任务连续做很多次 IO 会被要求让出一次，否则它在单线程运行时上会把别人都饿死。

`poll_read` 自己的形状因此极简，trait 只有一个必须实现的方法：

```rust
pub trait AsyncRead {
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut ReadBuf<'_>,
    ) -> Poll<io::Result<()>>;
}
```

三处细节值得盯一眼：`self: Pin<&mut Self>` 说明读状态**可能自引用**（`async` 块编出来的状态机就是），`Poll<io::Result<()>>` 说明"读了多少"不靠返回值而靠 `ReadBuf`，而 `cx` 是挂 waker 的唯一入口。手工验证一次，用 `poll_fn` 直接驱动：

```text
poll #1 -> Pending
poll #2 -> Ready, n=5, data=[104, 101, 108, 108, 111]
```

第一次 `Pending`（对端还没发），50 ms 后数据到达，waker 把任务叫醒，第二次直接 `Ready` 拿到 `"hello"`。**这就是全部魔法**，剩下的都是调度器的活。

## The Four Traits and ReadBuf

| trait | 必须实现 | 语义要点 |
| :--- | :--- | :--- |
| `AsyncRead` | `poll_read(Pin<&mut Self>, &mut Context, &mut ReadBuf) -> Poll<Result<()>>` | 填多少由 `ReadBuf` 记录；`Ok(())` 且 fill 为 0 才是 EOF |
| `AsyncWrite` | `poll_write` / `poll_flush` / `poll_shutdown` | `poll_write` 返回 `0` 通常意味着对端已不可写；`poll_shutdown` 发 FIN |
| `AsyncBufRead` | `poll_fill_buf` + `consume` | 在 `AsyncRead` 之上加"我能看到未消费的缓冲" |
| `AsyncSeek` | `start_seek` + `poll_complete` | 拆成两步是因为定位本身可能异步 |

`ReadBuf` 是 async 世界里最容易被跳过、却最值得理解的一个类型：它同时携带**容量**、**已填充长度**与**已初始化长度**三份信息。为什么不能像 std 那样直接给 `&mut [u8]`？因为 std 的 `Read` 在实现里需要 `unsafe` 把 `&mut [u8]` 当未初始化内存用（读进未初始化的字节在 Rust 里是 UB 的灰色地带），而 `ReadBuf` 把"哪一段已经被写入、因而现在可以安全读"这件事变成显式状态。实测一次：

```text
filled=5 data=[97, 98, 99, 100, 101] tail_untouched=true
```

缓冲区预填 `0xAA`，读进 5 字节 `"abcde"` 之后，只有前 5 字节被改动，尾部仍是哨兵值。这条性质带来的实际好处是：**库作者不必对未初始化内存做假设**，`read_buf` 这类接口可以安全地"读多少算多少"，也不会把上一位使用者留下的旧数据当成新数据。

与 std 的对照表，差异全在"谁负责循环"：

| 能力 | std | tokio | 差异后果 |
| :--- | :--- | :--- | :--- |
| 读一次 | `read(&mut [u8]) -> Result<usize>` | `read(&mut [u8]).await -> Result<usize>` | 语义一致：都可能只给一部分 |
| 读满 | `read_exact` | `read_exact`（`async`） | 都不保证取消安全，见后文 |
| 写完 | `write_all` | `write_all`（`async`） | 同上 |
| 冲刷 | `flush` | `flush`（`async`） | 裸 `TcpStream` 上是空操作 |
| 关闭写端 | 无对应 | `shutdown` | 对应 `shutdown(SHUT_WR)` |

## Buffering and Framing

异步的 `BufReader` / `BufWriter` 与 std 版目的相同——把多次小调用合并成一次系统调用——但两个实现细节不一样，都会咬人。

第一，容量同样是 **8 KiB**，而且是写死的常量 `const DEFAULT_BUF_SIZE: usize = 8 * 1024;`，tokio 的 `BufReader` **没有** `capacity()` 访问器（std 有）。想知道它一次吞多少，只能观察：

```text
BufReader fill_buf=8192 (peer wrote 20000)
```

对端一次写了 20000 字节，`fill_buf` 只交出 8192——缓冲区满了就返回，剩下的留在内核里等下一轮。

第二，`BufWriter` 的"先收下、后发送"在异步里更危险。写 3000 字节后什么都不做：

```text
BufWriter: buffer=3000 before_flush=nothing (timeout) after_flush=3000
```

对端在 100 ms 内一个字节都没收到，`flush().await` 之后才收到 3000。这里必须补一条与 std 不同的硬事实：**tokio 的 `BufWriter` 没有 `Drop` 实现**（源码里就是没有），所以 std 那种"`Drop` 时尝试刷、失败了静默吞掉"（见 [Std_IO](/docs/CS/Rust/Std_IO.md)）在异步侧连"尝试"都没有——作用域结束，缓冲区里的字节直接丢弃，连错误都没有。异步世界里没有 `async Drop`，所以刷写只能由你显式做：`flush().await?`，或者在关闭前 `shutdown().await?`。

再往上就是**分帧**，这是异步网络编程里最容易被低估的一层。TCP 是字节流，没有消息边界：

```text
one read() got 4 bytes: [65, 66, 67, 68]
```

两次 `write_all`（`"AB"`、`"CD"`）被一次 `read` 合并取回。反过来同样成立：一次 `write_all` 可能被对端拆成几次读。任何"一条消息一次读写"的假设都会在真实网络上碎掉，所以协议层必须自己给边界——长度前缀、分隔符、或者固定头 + 变长体。

需要边界时，正确的位置在 `AsyncBufRead` 之上：

```text
read_line -> 6 bytes "hello\n"; buffer_rest "rest"
```

对端先发 `"he"`、30 ms 后再发 `"llo\nrest"`，`read_line` 仍能拼出完整一行，而多读进来的 `"rest"` 留在 `BufReader` 自己的内部缓冲里（`buffer()` 可以直接看到）。这条性质解释了为什么"按行读"必须配缓冲读：**分帧的状态属于 reader，不属于某次调用**。

对比一下 UDP，同一个问题不存在：

```text
udp datagrams: first=[65] second=[66, 66]
```

两次 `send_to`（`"A"`、`"BB"`）对应两次 `recv_from`，边界由协议保留。代价是没有重传、没有顺序保证，缓冲给小了直接截断。

## Errors: WouldBlock Never Escapes

异步 IO 的错误处理比同步少一类、多一类。

**少的一类**是 `WouldBlock`：它在 `async_io` 的循环里被吃掉（前文的 `clear_readiness`），永远不会出现在 `poll_*` 的返回值里。所以业务代码里 `match err.kind()` 不需要考虑它——真看到了，说明有人把非阻塞 socket 直接塞进了同步路径。

**多的一类**是"取消产生的半成品状态"，它不表现为错误，而是表现为**下一次调用行为变了**（见下一节）。

剩下的语义与 std 一致，但有两点异步特有的细节：

- **`Interrupted` 仍然存在**。tokio 在部分路径上内部忽略它（例如 `read_line` 的文档明确写"忽略所有 `Interrupted`"），但自己写 `poll_read` 实现时仍要处理，否则信号会变成业务错误。
- **EOF 是 `Ok` 不是 `Err`**。`poll_read` 返回 `Ok(())` 且 `ReadBuf` 没填进任何字节，就是对端关了写端。`read` 层面表现为 `Ok(0)`。把它当成"空数据继续循环"是死循环的经典来源。

`io::Error` 的 `kind` 分类、`raw_os_error` 与平台差异（删目录在 macOS 是 `PermissionDenied`、Linux 是 `IsADirectory`）在 [Std_IO](/docs/CS/Rust/Std_IO.md) 里已经列表，异步侧完全复用同一套错误类型，没有自己的错误枚举。

## Cancellation: Which Calls Survive select!

这是异步 IO 最需要背下来的一张表，因为它的失败方式是**静默丢数据**而不是报错。判据只有一句：**状态存在哪里**。状态存在 reader/stream 自己身上的调用，被 drop 时状态还在，取消安全；状态存在 future 内部的调用，被 drop 时状态一起消失，取消不安全。

| 调用 | 状态在哪 | 取消安全 | 被取消时发生什么 |
| :--- | :--- | :--- | :--- |
| `read` / `read_buf` | 无（到位就返回） | 是 | 没数据就是没数据，无损 |
| `read_line` / `read_until`（在 `BufReader` 上） | `BufReader` 内部缓冲 | 是 | 已读字节留在缓冲里 |
| `write`（单次） | 无 | 是 | 要么写了要么没写 |
| `read_exact` | future 内部的进度与目标切片 | **否** | 已消耗的字节随 future 消失 |
| `read_to_end` / `read_to_string` | future 内部的 `Vec`/`String` | **否** | 同上 |
| `write_all` | future 内部的偏移量 | **否** | 对端收到前缀，你无法知道写了多少 |
| `copy` / `copy_bidirectional` | future 内部计数 | **否** | 已搬运部分不可重算 |

两个实测，把这件抽象的事变成数字。先看 `read_exact`：对端发 3 字节，`read_exact` 要 10 字节所以 `Pending`，`select!` 里的定时器赢：

```text
timer won, read_exact dropped after consuming 3 bytes
second read_exact timed out: peer sent 7 more, still short of 10
```

那 3 字节已经被从 socket 读进 future 里的切片，future 被 drop 时一起消失。对端后来又发了 7 字节，第二次 `read_exact` 仍然凑不满 10——**数据在应用层凭空少了 3 字节**，而这中间没有任何错误。

再看 `write_all`：4 MiB 写到一半被定时器打断，对端最终收到多少？

```text
timer won, write_all cancelled mid-way
peer received 842008 of 4194304 bytes
```

同一段代码多次运行分别得到 842008、1799640、2175796 字节——取决于内核发送缓冲当时的状态。这三个数字都不等于 4 MiB，而且**你无法从 API 得知具体写了多少**。这就是为什么"用 `select!` 给 `write_all` 加超时"是一个 bug：超时之后既不安全重试（会重复前缀），也不能继续（偏移丢了）。

对策按成本从低到高：

1. **只在 `select!` 里放取消安全的调用**：`read`、`read_buf`、`read_line`（在缓冲读上）、单次 `write`。
2. **要"带超时的整块读"，就把状态搬进 reader**：用 `BufReader` + `read_line`/`fill_buf`，或自己维护 `Vec` 与偏移量，`select!` 里只投递单次 `read`。
3. **要"带超时的整块写"，就别取消它**：把超时放在外层（连接级 deadline），或者用 `write_all_buf` 配自己的进度记录。
4. **要"连不上就换目标"，把取消放在 `connect` 之后**：`connect` 本身取消是安全的，被 drop 的连接不会留下半开状态。

<div style="text-align: center;">

![取消安全取决于状态存在哪里](./img/async-cancel-safety.svg)

</div>

<p style="text-align: center;">图 1. 取消安全取决于状态存在哪里：左列进度写在 reader 上，future 被 drop 后进度还在；右列进度是这次调用的局部变量，future 一死就归零；下方是一次真实取消的逐步分解——3 字节被吞掉，且没有任何错误上报。</p>

`copy_bidirectional` 是唯一在取消语义上"友好"的组合器——它自己处理半关闭（一端 EOF 后把写端 shutdown，另一半继续），所以既是常用的代理骨架，也是 `select!` 里少数可以放心投递的高层工具。

## Half-Close, shutdown, and flush

TCP 的 `shutdown(Write)` 只发 FIN：**告诉对端我不再写了，但我还能读**。异步侧对应 `AsyncWrite::poll_shutdown`，tokio 的 `TcpStream` 实现是一行：

```rust
fn poll_shutdown(self: Pin<&mut Self>, _: &mut Context<'_>) -> Poll<io::Result<()>> {
    self.shutdown_std(std::net::Shutdown::Write)?;
    Poll::Ready(Ok(()))
}
```

实测这个"半"字是真的：

```text
peer read after shutdown: n=0 ([113])   # 对端收到 1 字节后读到 EOF
half-closed side still reads: n=3 [98, 121, 101]   # 本端仍能读回 "bye"
```

对端读到已发的 1 字节后返回 `Ok(0)`（EOF），而本端还能继续收到 `"bye"`。这条语义是所有"请求-响应后关闭"协议的基石：客户端 `shutdown` 写端表示"我的请求发完了"，服务端读到 EOF 才开始处理，处理完再回写——不需要额外的结束标记。

`flush` 在裸 `TcpStream` 上是纯粹的**空操作**，源码里就带着这句注释：

```rust
fn poll_flush(self: Pin<&mut Self>, _: &mut Context<'_>) -> Poll<io::Result<()>> {
    // tcp flush is a no-op
    Poll::Ready(Ok(()))
}
```

实测耗时 166 ns ~ 1.1 µs（就是函数调用本身）。但**套上 `BufWriter` 之后 `flush` 变成必须**：数据在用户态缓冲区里，不 `flush` 就一个字节都不会进内核，前文 3000 字节的实验已经证明了这一点。

`Drop` 的规则可以一句话总结：**异步 IO 的资源释放尽量交给显式的 `shutdown`，不要交给 `Drop`**。`Drop` 里没法 `await`，于是 `BufWriter` 的缓冲被丢、`shutdown` 的优雅关闭退化成直接 close（可能触发 RST）。连接池、代理、协议库都应该在正常路径上显式关闭。

## Files and Standard Streams Are Blocking Work

`tokio::fs` 与 `tokio::io::stdin/stdout` 看起来是异步的，实际上是**借线程**。所有 `tokio::fs` 函数最终都走同一个包装：

```rust
pub(crate) async fn asyncify<F, T>(f: F) -> io::Result<T>
where
    F: FnOnce() -> io::Result<T> + Send + 'static,
    T: Send + 'static,
{
    match spawn_blocking(f).await {
        Ok(res) => res,
        Err(_) => Err(io::Error::new(...)),
    }
}
```

`std::fs::canonicalize(path)`、`std::fs::copy(...)` 这些调用被整个搬进阻塞线程池执行。这带来三个可观测后果：

- 每次文件操作都是**一次任务投递 + 一次线程唤醒 + 一次系统调用**，比同步版本贵一个数量级的调度开销。小文件密集读写时，`tokio::fs` 通常比"在一个 `spawn_blocking` 里写完整段同步代码"更慢。
- 阻塞线程池默认上限是 512，被占满后文件操作会排队——它不是无限的。
- 标准输入输出同理由阻塞池承载。`tokio::io::stdout` 的每次写都要跨线程，所以批量输出应该在自己的缓冲上合并后再交出去（与 [Std_IO](/docs/CS/Rust/Std_IO.md) 里 `StdoutLock` + `BufWriter` 的结论一致，只是换成了异步包装）。

判据：**有就绪通知的（socket、管道、`eventfd`）用 tokio 原生类型；没有就绪通知的（普通文件、终端）用 `spawn_blocking` 打包一段同步代码**，而不是逐个 API 调 `tokio::fs`。

## Choosing the Right Shape

| 需求 | 用什么 | 理由 |
| :--- | :--- | :--- |
| 读协议帧 | `BufReader` + `read_until` / `fill_buf` + `consume` | 状态在 reader 上，取消安全 |
| 一次性的定长头 | `read_exact`（不放进 `select!`） | 没状态可保，但取消不安全 |
| 大块上传 | `write_all_buf` + 自己记进度 | `write_all` 取消即丢偏移 |
| 双向转发 | `copy_bidirectional` | 自带半关闭处理 |
| 逐行处理日志 | `BufReader::lines()` | 内部处理 `Interrupted`，遇非 UTF-8 报 `InvalidData` |
| 自定义内存缓冲 | `DuplexStream` / `tokio::io::duplex` | 测试里替代真实 socket |
| 文件批量处理 | 一个 `spawn_blocking` 里跑同步代码 | 逐个 `tokio::fs` 调用更贵 |
| 需要在 `select!` 里超时 | 只投递 `read` / `write` 单次调用 | 这两个没有中间状态 |

## Common Pitfalls

1. **把 `WouldBlock` 当业务错误处理**：它不会从 tokio 的 `poll_*` 出来；真遇到说明有非阻塞 socket 混进了同步路径。
2. **`read` 返回 `Ok(0)` 后继续循环**：那是 EOF，继续读会立刻再拿到 `Ok(0)`，变成忙等。
3. **用 `select!` 给 `read_exact` 加超时**：实测被取消时已读字节随 future 消失，后续读会少数据。
4. **用 `select!` 给 `write_all` 加超时**：实测 4 MiB 只发出 0.8–2.1 MiB，且无法得知边界，重试会重复前缀。
5. **指望 `BufWriter` 在 `Drop` 时刷写**：tokio 的 `BufWriter` 没有 `Drop` 实现，缓冲直接丢弃，连错误都没有。
6. **裸 `TcpStream` 上 `flush` 求安心**：它是空操作（源码注释写着 no-op），真正的缓冲在你的 `BufWriter` 里。
7. **假设"一次 `write` 对应一次 `read`"**：实测两次写被一次读合并；协议必须自己给边界。
8. **给 `BufReader` 传了 `&mut TcpStream` 却在外面再读**：缓冲里可能已经预读了数据，绕过 `BufReader` 读会丢帧。要绕过就用 `get_mut`/`into_inner` 并处理好残留。
9. **在异步代码里逐次调用 `tokio::fs`**：每次都是一次线程池往返；批量文件操作应该在一个 `spawn_blocking` 里做完。
10. **以为 `shutdown` 等于关闭连接**：它只发 FIN 关掉写方向，读方向仍然可用（实测），这正是"请求发完、等响应"的正确姿势。

## Links

- [标准库与操作系统](/docs/CS/Rust/Std_OS.md)
- [网络编程](/docs/CS/Rust/Networking.md)
- [错误处理](/docs/CS/Rust/Error_Handling.md)

## References

1. [`tokio::io` module docs](https://docs.rs/tokio/latest/tokio/io/index.html)
2. [`AsyncRead` trait](https://docs.rs/tokio/latest/tokio/io/trait.AsyncRead.html)
3. [`AsyncWrite` trait](https://docs.rs/tokio/latest/tokio/io/trait.AsyncWrite.html)
4. [`ReadBuf`](https://docs.rs/tokio/latest/tokio/io/struct.ReadBuf.html)
5. [tokio tutorial — Async in depth](https://tokio.rs/tokio/tutorial/async)
6. [tokio `select!` 与取消安全](https://docs.rs/tokio/latest/tokio/macro.select.html)
7. [io_uring 官方文档](https://kernel.dk/io_uring.pdf)
