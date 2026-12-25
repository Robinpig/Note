## Introduction

`std::os` 这个名字容易误导：它本身几乎不做事，只放平台扩展 trait（`std::os::unix::fs::PermissionsExt` 之类）。真正"与操作系统打交道"的能力散在五个模块里——`std::path`（路径）、`std::fs`（文件与目录）、`std::net`（阻塞套接字）、`std::process`（子进程）、`std::time`（两种时间）——外加 `std::env`。

这五个模块的共同设计原则是**只做薄封装，不做策略**：没有连接池、没有 DNS 缓存、没有 TLS、没有异步、没有文件监听。它给你的是"能把 POSIX/Win32 调用跑通"的最小面，剩下的全交给 crate。理解这条边界，就不会在 std 里找根本不存在的东西。

`std::io` 那一层（`Read`/`Write`/`BufReader`）是这五个模块的公共底座，见 [Std_IO](/docs/CS/Rust/Std_IO.md)。本篇按"路径 → 文件 → 网络 → 进程 → 时间 → 环境"的顺序走，每一节只讲 std 能做什么、以及它刻意没做什么。

> [!NOTE]
> 实测环境：`rustc 1.98.1`，宿主 `aarch64-apple-darwin`。涉及平台差异的地方会标明 macOS 实测值与 Linux 的常见值。

<div style="text-align: center;">

![图 1. std::os 的三扇门](./img/std-os-three-doors.svg)

</div>

<p style="text-align: center;">图 1. std::os 的三扇门：读法——上面三格按「优先用哪个」排入口，中间两块是「何时真要下平台层」与「下去要还的四笔债」，底部是把 cfg 收拢到一层的写法。</p>

## Paths: Path, PathBuf, OsString

`Path` 是 `str` 的姊妹：一个**未定长的视图类型**，`&Path` 借用别人的字节；`PathBuf` 对应 `String`，拥有所有权。两者都不保证 UTF-8——路径在 Unix 上是任意字节，在 Windows 上是 UTF-16，这是 `OsStr` 存在的理由。

四个必须记住的行为，全部实测：

| 表达式 | 结果 | 含义 |
| :--- | :--- | :--- |
| `Path::new("/a/b/../c.txt").components().count()` | `5` | 组件是 RootDir、`a`、`b`、`..`、`c.txt`，`..` 是**组件**不是语法糖 |
| `Path::new("/a").join("b").join("c.txt")` | `/a/b/c.txt` | `join` 只拼字符串，绝不做规范化 |
| `Path::new("/a/b/../c.txt").to_string_lossy()` | `/a/b/../c.txt` | `..` 原样保留 |
| `fs::canonicalize("/tmp/../tmp")` | `/private/tmp` | 唯一会规范化并**解析符号链接**的函数 |

`canonicalize` 的结果值得单独说：macOS 的 `/tmp` 是指向 `/private/tmp` 的符号链接，所以规范化之后路径变了。这意味着"用 `canonicalize` 做路径比较"会把符号链接解掉，"用 `join` + `..` 做路径比较"则可能被目录穿越绕过。安全边界上的正确做法是先 `canonicalize`，再判断结果是否落在允许的前缀里。

`Path::exists()` 会吞掉错误：实测对一个不存在的文件，`exists() == false`，而 `fs::metadata()` 返回 `NotFound`。**"不存在"和"没权限看"在 `exists()` 里是同一个 `false`**，需要区分时必须直接调 `metadata()`。

跨平台差异集中在三处：

- 分隔符：Windows 接受 `/` 与 `\`，Unix 只认 `/`；`Path::new("a\\b")` 在 Unix 上是一个含反斜杠的**文件名**。
- 前缀：Windows 有盘符与 UNC 前缀，`Path::new(r"C:\x").has_root()` 与 Unix 的 `/x` 不是一回事。
- 非 UTF-8：`to_str()` 返回 `Option<&str>`，拿不到时用 `to_string_lossy()`（有损）或直接按 `OsStr` 处理（无损）。

## Files and Directories

### Opening and Modes

三个入口的语义差别是踩坑重灾区：

```rust
File::create("d.txt")?;                                     // 创建或**截断**
OpenOptions::new().write(true).open("d.txt")?;              // 只写，不截断
OpenOptions::new().append(true).open("d.txt")?;             // 追加写
```

对内容 `"abc"` 的文件先写入 `"XY"`，实测：

```text
write 无 truncate 后 = "XYc"
append 后 = "XYcZZ"
```

`write(true)` 从偏移 0 开始覆盖，剩下的 `c` 留着——这个行为经常被误认为"打开即清空"。`append(true)` 把写位置强制到末尾（`O_APPEND`），是日志文件的正确姿势，也是多进程追加时唯一安全的方式（每次写都由内核定位到末尾）。

### Metadata and Permissions

`fs::metadata` **跟随**符号链接，`fs::symlink_metadata` **不跟随**。实测 `/tmp`：

```text
/tmp metadata.is_dir = true
/tmp symlink_metadata.is_symlink = true
/tmp mode=41777
```

两个函数给出完全不同的答案，因为 `/tmp` 本身是符号链接。这条区别在"判断一个路径是不是目录"时很关键：用 `metadata` 得到的是链接目标的信息，用 `symlink_metadata` 得到的是链接自身。

权限的可移植面只有 `permissions().readonly()` 与 `set_readonly()` 两个。Unix 上要看完整 mode 必须引入扩展 trait（实测 `mode=41777`，其中高位是文件类型位，低位是权限与 sticky 位）：

```rust
use std::os::unix::fs::PermissionsExt;
let mode = fs::metadata(path)?.permissions().mode();
```

### Reading, Writing, Walking

便捷函数 `fs::read` / `fs::read_to_string` / `fs::write` 适合小文件；大文件必须走流式（[Std_IO](/docs/CS/Rust/Std_IO.md) 的 `BufReader`）。`fs::read_to_string` 遇到非 UTF-8 报 `InvalidData`——很合理，因为它承诺返回 `String`。

目录遍历只有 `fs::read_dir`，它返回一个迭代器，**顺序未定义**，也不包含 `.` 与 `..`。递归要自己写，或者用 `walkdir`；要按名字排序得先收集再 `sort`。

错误种类实测（同一操作在不同平台可能落在不同 kind）：

| 操作 | macOS 实测 | Linux 常见 |
| :--- | :--- | :--- |
| `fs::read_to_string("/tmp")`（目录当文件） | `IsADirectory` | `IsADirectory` |
| `fs::remove_file("/tmp")`（删目录） | `PermissionDenied` | `IsADirectory` |
| `fs::create_dir("/tmp")`（已存在） | `AlreadyExists` | `AlreadyExists` |
| `fs::metadata("不存在")` | `NotFound` | `NotFound` |

### Durability

`write` 成功只说明"数据交给了内核"。要保证崩溃后还在，必须 `File::sync_all()`（数据 + 元数据）或 `sync_data()`（只数据）。要保证"要么看到旧内容要么看到新内容"，用 `fs::rename`——同一文件系统内它是原子的；跨设备会失败（`EXDEV`），这时只能复制 + 删除，也就没有原子性可言。

## Networking: the Blocking Baseline

std 的网络只有 TCP/UDP 的阻塞套接字，这是个刻意的下限：够写工具、够做健康检查、够当异步运行时的底座，但不足以写高并发服务。

### Listen, Accept, Echo

```rust
let listener = TcpListener::bind("127.0.0.1:0")?;   // 端口 0 = 让内核挑
let addr = listener.local_addr()?;                   // 取回真实端口
let (mut stream, peer) = listener.accept()?;         // 阻塞到有连接
```

实测一轮 ping-pong（客户端 `write_all(b"ping!")`，服务端 `read_exact` 后回 `b"pong!"`）：

```text
listener = 127.0.0.1:49474
server: peer=127.0.0.1:49475 got="ping!"
client got = "pong!"
```

端口 `0` 是测试与"让系统分配"的标准写法，`local_addr()` 是拿回实际端口的方式。`accept` 返回的 `SocketAddr` 是**对端**地址，服务端自己的地址要用 `local_addr()`。

### Non-blocking and Timeouts

`set_nonblocking(true)` 之后 `accept` 在无连接时立刻返回 `WouldBlock`（实测）：

```text
非阻塞 accept: kind=WouldBlock
```

`WouldBlock` 与 `Interrupted` 是两种完全不同的"没成功"：前者是"现在没有，等会儿再来"，后者是"被打断了，重试即可"。两者都不该被当成致命错误。

不想改非阻塞模式时，用 `set_read_timeout` / `set_write_timeout` 给阻塞调用加超时，超时的错误 kind 是 `WouldBlock`（Unix）或 `TimedOut`（Windows）——又是一处不能假设跨平台一致的地方。

### Connection Failures

连接一个已关闭的端口，实测：

```text
连接被拒: kind=ConnectionRefused msg=Connection refused (os error 61)
```

`ConnectionRefused` 来自三次握手的 RST，含义明确；而"超时"（对端不可达、丢包）会一直阻塞到系统默认超时，这在高并发重试逻辑里是完全不同的两类失败，必须分开处理。

### What std Leaves Out

| 缺失 | 替代 |
| :--- | :--- |
| TLS | `rustls` / `native-tls` |
| 异步 IO | `tokio` / `async-std` / `mio` |
| socket 选项（`SO_REUSEADDR`、`TCP_NODELAY`） | `socket2` |
| DNS 缓存、自定义解析 | `hickory-resolver` |
| UDP 之外更多协议 | 各种专库 |

`ToSocketAddrs` 已经能解析域名（`"example.com:80".to_socket_addrs()`），但**没有缓存**，每次调用都可能走一次 DNS。

## Processes

`std::process::Command` 是 `fork` + `exec` 的封装，三种用法对应三种控制粒度：

| 方法 | 拿到什么 | 实测 |
| :--- | :--- | :--- |
| `status()` | `ExitStatus`，stdout/stderr 继承父进程 | `sh -c "exit 3"` → `code = Some(3)`, `success = false` |
| `output()` | `Output`，stdout/stderr 被捕获进内存 | `printf hi; printf err >&2` → `stdout="hi" stderr="err"` |
| `spawn()` | `Child`，可配 `Stdio::piped()` 流式读写 | `printf streamed` → 从管道读到 `"streamed"`，`code=Some(0)` |

三条纪律：

1. **`Command` 不走 shell**。`Command::new("ls").arg("-l")` 直接 exec `ls`；要管道、重定向、通配符必须显式 `sh -c "..."`。这也是注入风险的来源——把用户输入拼进 `sh -c` 等于把 shell 交给用户。
2. **`Stdio::piped()` 会死锁**。父进程等子进程退出、子进程等管道被读空，而管道缓冲区有限（写满即阻塞）。要么用 `wait_with_output()`（它并发读两个管道），要么自己开线程读。
3. **退出码不总是有**。被信号杀死的进程 `code()` 返回 `None`，Unix 上要用 `ExitStatusExt::signal()` 取信号号。日志里只打 `code` 会丢失这类失败。

环境与工作目录用 `env` / `env_clear` / `current_dir` 控制。`env_clear()` 之后子进程看不到任何继承变量，容器与沙箱场景常用；注意 PATH 被清掉之后子进程可能找不到可执行文件。

## Time: Two Clocks, Two Purposes

`std` 提供两个时钟，用途完全不同：

| 类型 | 性质 | 用途 |
| :--- | :--- | :--- |
| `Instant` | 单调，不受系统时间调整影响 | 测量耗时、超时判断 |
| `SystemTime` | 墙上时间，可被 NTP 回拨、可被用户改 | 显示时间、与外部世界对齐 |

实测：

```text
Instant 经过 35 ms
SystemTime since epoch = 1798167693 s
```

`sleep(30ms)` 测出 35 ms——`Instant` 的精度受调度影响，这是正常现象，不是时钟不准。**计时一律用 `Instant`**：用 `SystemTime` 算耗时，在 NTP 校时或夏令时切换时会得到负数。

`SystemTime` 的脆弱之处在签名里就写着：`duration_since` 返回 `Result`，因为"现在早于过去"在墙上时间上是可能的。`Instant` 的 `elapsed` 直接返回 `Duration`，因为单调时钟保证不会倒退。

std 没有时区、没有格式化、没有日历运算（`chrono` / `time` 的领域），只有 `UNIX_EPOCH` 与 `Duration` 的算术。

## Environment and Platform Extensions

`env::args()` 返回 `Iterator<Item = String>`，遇到非 UTF-8 参数会 panic（实测正常情况 `args count=1`）。生产工具应该用 `args_os()` 拿 `OsString`——Linux 上命令行参数是任意字节，路径参数完全可能不是 UTF-8。

`env::var` 的失败有两种：`VarError::NotPresent`（没设置）与 `VarError::NotUnicode`（设置了但不是 UTF-8）。同样的道理，读配置优先 `var_os`。

平台扩展集中在两个模块，按 `cfg` 条件编译使用，**不要运行期判断**：

```rust
#[cfg(unix)]
use std::os::unix::fs::PermissionsExt;
#[cfg(windows)]
use std::os::windows::fs::MetadataExt;
```

常用扩展 trait 一览：

| 模块 | 提供 |
| :--- | :--- |
| `std::os::unix::fs` | `PermissionsExt`（mode）、`MetadataExt`（inode、uid、gid）、`FileTypeExt`（socket/fifo 判断） |
| `std::os::unix::process` | `CommandExt`（`exec`、`uid`、`pre_exec`） |
| `std::os::unix::net` | `UnixListener` / `UnixStream`（Unix domain socket） |
| `std::os::windows::fs` | `symlink_file` / `symlink_dir`、`OpenOptionsExt`（`FILE_FLAG_*`） |

`std::os::unix::net::UnixStream` 值得单独提一句：它比 TCP loopback 快得多（不经过网络栈），本机进程间通信优先用它。

## What std Deliberately Leaves Out

| 能力 | 为什么不在 std | 用什么 |
| :--- | :--- | :--- |
| 文件锁（`flock` / `fcntl`） | 语义在平台间差异太大 | `fs2`、`fd-lock` |
| `mmap` | 与 `unsafe` 别名模型强耦合 | `memmap2` |
| 事件循环（epoll / kqueue / IOCP） | 属于运行时设计 | `mio`、`tokio` |
| 文件变更通知（inotify / FSEvents） | 平台原语差异大 | `notify` |
| 信号处理 | 与运行时的信号屏蔽交互复杂 | `signal-hook` |
| 递归遍历、glob | 策略而非原语 | `walkdir`、`glob` |
| 时区与日历 | 需要 tzdata | `chrono`、`time` |

这条边界对设计的启示是：**std 提供原语，crate 提供策略**。凡是"要不要缓存""要不要重试""要不要并发"这类决策，std 一律不做，因为它们属于应用而不是语言运行时。

## Common Pitfalls

1. **`File::create` 之后惊讶文件被清空**：它就是 `O_CREAT | O_TRUNC`；只想覆盖开头用 `OpenOptions::write(true)`（实测留下尾部字节）。
2. **`Path::join` 之后直接比较路径**：`join` 不规范化，`/a/../b` 与 `/b` 是不同字符串；要比较先 `canonicalize`。
3. **用 `exists()` 判断权限**：它把 `PermissionDenied` 也变成 `false`；要区分就调 `metadata()`。
4. **`canonicalize` 之后路径"变了"**：它会解析符号链接（实测 `/tmp` → `/private/tmp`）；做前缀校验时这恰恰是需要的。
5. **`metadata` 与 `symlink_metadata` 混用**：前者跟随链接，后者不跟随；判断"是不是目录"时先想清要哪一个。
6. **开了 `append` 又手动 `seek` 到中间写**：`O_APPEND` 下每次写都被内核挪到末尾，`seek` 无效。
7. **`write` 成功就当数据安全**：内核缓冲与磁盘之间还隔一层；要持久化用 `sync_all()`，要原子替换用 `rename`。
8. **`Stdio::piped()` 只读一个管道**：另一个管道写满时子进程阻塞、父进程等 `wait()`，双方互等；用 `wait_with_output()`。
9. **用 `SystemTime` 算耗时**：校时会导致负数或巨大值；计时只用 `Instant`。
10. **`env::args()` 处理路径参数**：非 UTF-8 会 panic；用 `args_os()`。

## Links

- [并发](/docs/CS/Rust/Concurrency.md)
- [FFI](/docs/CS/Rust/FFI.md)
- [No_Std](/docs/CS/Rust/No_Std.md)
- [性能](/docs/CS/Rust/Performance.md)

## References

1. [`std::path` module docs](https://doc.rust-lang.org/std/path/index.html)
2. [`std::fs` module docs](https://doc.rust-lang.org/std/fs/index.html)
3. [`std::net` module docs](https://doc.rust-lang.org/std/net/index.html)
4. [`std::process::Command`](https://doc.rust-lang.org/std/process/struct.Command.html)
5. [`std::time::Instant`](https://doc.rust-lang.org/std/time/struct.Instant.html)
6. [The Rust Platform Support page](https://doc.rust-lang.org/rustc/platform-support.html)
