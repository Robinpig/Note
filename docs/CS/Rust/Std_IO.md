## Introduction

`std::io` 是标准库里最薄的一层抽象：它把"读字节、写字节、定位"三件事抽象成 trait，然后所有东西——文件、标准输入输出、管道、TCP 流、内存缓冲区——都实现同一组 trait。薄的好处是适配器可以任意组合，代价是**所有错误都来自操作系统**，而操作系统的错误语义（EINTR、EAGAIN、部分写、EOF）必须由使用者正确对待。

这篇按"接口 → 缓冲 → 错误 → 组合 → 文本边界 → 标准流"的顺序走。核心结论只有三条：`write` 只保证"写了一些"而不是"全写完"；缓冲写入器的 `Drop` 会吞掉错误；`Read`/`Write` 的语义里没有"重试"这一步，`Interrupted` 必须由你处理（或者用替你把这件事做对的辅助方法）。

异步 IO 是另一套 trait（`AsyncRead`/`AsyncWrite`），不在 std 里，见 [Async](/docs/CS/Rust/Async.md)。错误类型的设计与 `?` 的转换链见 [Error_Handling](/docs/CS/Rust/Error_Handling.md)。

> [!NOTE]
> 实测环境：`rustc 1.98.1`，宿主 `aarch64-apple-darwin`。错误信息里的 `os error N` 是 errno，跨平台数字不同。

## The Four Traits and What They Own

| trait | 必须实现 | 语义要点 |
| :--- | :--- | :--- |
| `Read` | `read(&mut self, &mut [u8]) -> Result<usize>` | 返回 `Ok(0)` 表示 EOF；返回 `Ok(n)` 表示"这次给了 n 字节"，**不保证填满** |
| `Write` | `write(&mut self, &[u8]) -> Result<usize>` + `flush` | 返回 `Ok(n)` 表示"这次收下 n 字节"，`n < len` 是常态 |
| `Seek` | `seek(&mut self, SeekFrom) -> Result<u64>` | 有位置的流才实现；`TcpStream` 不实现，`File` 实现 |
| `BufRead` | `fill_buf` + `consume` | 在 `Read` 之上加"我能看到还没消费的缓冲" |

围绕这四个 trait 有一整套**免费方法**（`read_exact`、`read_to_end`、`read_to_string`、`write_all`、`write_fmt`、`bytes`、`lines`、`take`、`chain`、`by_ref`），它们都是在 trait 上提供的默认实现。理解这层关系很实用：`read_exact` 不是"另一个系统调用"，它就是一个循环调用 `read` 直到填满的函数。

`read` 与 `read_exact` 的差别正是"部分读"这件事的两种态度：

```rust
let mut buf = [0u8; 8];
let n = reader.read(&mut buf)?;      // 可能只读 3 字节，n == 3，其余仍是 0
reader.read_exact(&mut buf)?;        // 一定填满；读不够报 UnexpectedEof
```

`write` 与 `write_all` 同理。`write` 返回的 `n` 是"内核这次接受的字节数"，管道、socket、终端都可能只接受一部分——忽略 `n` 直接用 `write` 写大块数据，是丢数据的最经典写法。

`&mut R` 与 `&mut W` 本身也实现了 `Read`/`Write`，这是 `by_ref()` 惯用法的底层依据：`(&mut reader).take(10)` 不会把 `reader` 移走，之后还能继续用。

<div style="text-align: center;">

![图 1. std::io 是三层：接口、缓冲、系统调用](./img/io-three-layers.svg)

</div>

<p style="text-align: center;">图 1. std::io 是三层：接口、缓冲、系统调用：读法——上面三层是「谁负责什么」，中间两块是「算 syscall 的账」与「按症状定位错在哪层」，底部两条纪律可以直接落到代码。</p>

## Buffering: BufReader and BufWriter

无缓冲的 `File::read` 每次都是一次系统调用。`BufReader`/`BufWriter` 用一块内存把多次小读写合并成一次系统调用，默认容量实测都是 **8192 字节**：

```text
BufReader capacity = 8192
BufWriter capacity = 8192
```

先把"缓冲到底值多少"量出来，再谈纪律。20 万行、合计 4,930,157 字节（约 4.7 MiB）写进文件，四种写法实测（rustc 1.98.1，aarch64-apple-darwin，release，2026-12-25）：

| 写法 | 耗时 | 系统调用量级 |
| :--- | ---: | :--- |
| 直接对 `File` 逐行 `write!` | 1542.3 ms | 每行一次，约 20 万次（平均 7.7 µs） |
| `BufWriter` 逐行 `write!` | 15.2 ms | 按 8 KiB 合并，数百次 |
| 先 `format!` 攒成一个大 `String`，再一次 `write_all` | 13.7 ms（组装）+ 4.2 ms（写） | 一次 |
| `BufWriter` 一次写出整个 `String` | 4.8 ms | 一次 |

**101 倍**（1542.3 / 15.2）的差距几乎全部来自系统调用次数——两种写法搬的字节完全一样。这也点明了"日志慢"的真实成因：不是格式化慢，而是每一行都落到了上一次 `write`。

读侧同样反直觉：

| 写法 | 耗时 | 瓶颈 |
| :--- | ---: | :--- |
| `read_to_string` 后 `.lines().count()` | 2.4 ms | 一次读全量 + 内存里切分 |
| `BufReader::lines().count()` | 9.9 ms | 每行产出新 `String`，20 万次分配 |
| 64 KiB 手工 `read` + 逐字节数 `\n` | 2.8 ms | 零分配扫描 |

`BufReader` 明明有缓冲，却比一次 `read_to_string` 慢 4 倍：瓶颈已从 I/O 换成了**每行一次 `String` 分配**。`lines()` 的签名把代价写在明面上——`Item = io::Result<String>`，它必须给你一行拥有所有权的数据。只需要统计或查找时，`read_to_string` 加 `&str` 方法是更省的形状。

由此得到四条选型准则（与后面讲正确性的"落盘纪律"相互独立：前者管成本，后者管不丢数据）：

1. **逐条 `write!` 落到 `File` / `stdout` / socket 上，一律先包 `BufWriter`**，除非需要每条立即可见（交互式提示符）。
2. **容量不是越大越好**：默认 8 KiB 已消掉 99% 的系统调用；调到 1 MiB 只在大文件顺序写时有边际收益，代价是启动时一次大分配。
3. **不要用"先攒 `String` 再写"替代 `BufWriter`**：带宽一样，却多付了 20 万次 `format!` 的分配（上表第 3 行的组装阶段）。要攒就 `write!(&mut buf, ..)` 直接写进同一块缓冲。
4. **读侧先问要不要所有权**：只统计用 `read_to_string` + `&str`；要逐行处理且行很长，用 `BufRead::read_line` 复用同一个 `String`，而不是 `lines()`。

读侧的风险小，写侧有一个必踩的坑：**`BufWriter` 在 `Drop` 时会把缓冲区刷出去，但会吞掉刷写错误**。用一个"磁盘满"的假写入器可以把它完整复现出来：

```rust
struct DiskFull;
impl Write for DiskFull {
    fn write(&mut self, _b: &[u8]) -> io::Result<usize> {
        Err(io::Error::new(io::ErrorKind::StorageFull, "no space left on device"))
    }
    fn flush(&mut self) -> io::Result<()> { Ok(()) }
}
```

三种写法，三种结果，全部实测：

| 写法 | 结果 |
| :--- | :--- |
| 写 5 字节后离开作用域（`Drop`） | **不 panic、不报错**，只打印"写入 5 字节后 drop：没有错误传出" |
| 写 5 字节后 `into_inner()` | `into_inner = Err kind=StorageFull msg=no space left on device` |
| 一次 `write_all(&vec![0u8; 9000])`（超过 8192） | 当场 `Err kind=StorageFull` |

原因是数据还没到"必须刷"的程度时，`write_all` 只是把它拷进缓冲区就返回 `Ok`；真正的写发生在 `Drop` 里，而 `Drop` 不能返回错误，只能丢弃。缓冲一满（9000 > 8192），刷写发生在 `write_all` 内部，错误就能传出来。

纪律因此有三条：**要么显式 `flush()?`，要么 `into_inner()`，要么保证写入量足够大让错误尽早暴露**。数据落盘还要再走一步 `File::sync_all()`——`flush` 只保证"从用户态缓冲区交给了内核"，不保证落盘。

另外两个配套注意点：

- `BufWriter` 之后如果要 `seek`，必须先 `flush`，否则缓冲区里的字节还在用户态，内核文件位置与逻辑位置不一致。
- 不要嵌套 `BufReader<BufReader<File>>`，第二层的 8 KiB 只是多一次 memcpy。

## Errors: Kind, Retry, and Conversion

`io::Error` 由三部分组成：`ErrorKind`、可选的 OS 错误码、可选的说明。日常判断走 `kind()`，因为它是跨平台的分类；`raw_os_error()` 才拿去对照 errno。

实测一批常见错误的 `kind`（macOS）：

| 场景 | `kind()` | 消息 |
| :--- | :--- | :--- |
| 打开不存在的文件 | `NotFound` | `No such file or directory (os error 2)` |
| 把非 UTF-8 字节读成 `String` | `InvalidData` | `stream did not contain valid UTF-8` |
| 把目录当文件读 | `IsADirectory` | `Is a directory (os error 21)` |
| `create_dir` 一个已存在的目录 | `AlreadyExists` | — |
| 非阻塞 `accept` 没有连接 | `WouldBlock` | — |
| 连接一个已关闭的端口 | `ConnectionRefused` | `Connection refused (os error 61)` |
| `remove_file` 一个目录（macOS） | `PermissionDenied` | `Operation not permitted (os error 1)` |
| 写满的磁盘 | `StorageFull` | `no space left on device` |

两条读法。第一，`ErrorKind` 是 `#[non_exhaustive]` 枚举，`match` 必须带 `_` 分支——不然新增错误种类会变成破坏性变更。第二，同一件事在不同平台可能落到不同 `kind`：上表里"删目录"在 macOS 是 `PermissionDenied`（EPERM），在 Linux 通常是 `IsADirectory`（EISDIR）。所以**按 `kind` 分支时不要假设平台一致**，能按"可恢复/不可恢复"分就按这个粒度分。

`ErrorKind::Interrupted`（EINTR）是最容易被忽略的一种：信号打断了系统调用，操作本身没有失败，**正确做法是重试**。std 的 `read_to_end`、`write_all` 这些默认实现内部已经处理了它；自己写 `loop { match read(..) }` 时必须显式处理，否则程序会在收到 SIGCHLD、SIGWINCH 这类信号时随机报错。

`?` 在 `io::Result<T>` 的函数里直接可用；返回 `Box<dyn Error>` 时也自动转换，因为 `io::Error: Error`。代价是 `io::Error` 不实现 `Clone` 与 `PartialEq`——想比较两个错误只能比 `kind()`。

## Copies, Adapters, and Composition

`io::copy` 是最常用的组合器，实测把 `"hello world"` 复制到 `Vec` 返回 **11**：

```rust
let mut src = Cursor::new(b"hello world");
let mut dst = Vec::new();
let n = io::copy(&mut src, &mut dst)?;   // n == 11
```

据文档，`io::copy` 在 Linux 上会特化到 `copy_file_range` / `sendfile`，在 macOS 上特化到 `fcopyfile`——也就是说"文件到文件"的复制可能完全不经过用户态缓冲区。这类特化对使用者透明，但解释了为什么大文件复制用 `io::copy` 比自己写 8 KiB 循环快。

适配器一览（都返回实现 trait 的新类型，零分配）：

| 适配器 | 作用 | 典型用途 |
| :--- | :--- | :--- |
| `read.take(n)` | 最多读 n 字节后 EOF | 读定长头、限制上传大小 |
| `read.chain(other)` | 先读完前者再读后者 | 拼接文件与内存缓冲 |
| `read.bytes()` | 逐字节迭代 `Result<u8>` | 解析二进制格式 |
| `read.lines()` | 逐行迭代 `Result<String>` | 读文本行，自动去 `\n` / `\r\n` |
| `read.by_ref()` | 取 `&mut self` 的适配器 | 借出读端后还能继续用 |
| `writer.by_ref()` | 同上 | 同上 |

`lines()` 实测遇到非 UTF-8 会返回 `InvalidData`：

```text
lines() 第一个 = Some(Err((InvalidData, "stream did not contain valid UTF-8")))
```

同一份数据用 `read_until(b'\n', &mut buf)` 就不会失败——它给的是 `Vec<u8>`，编码判断留给上层。**解析二进制或未知编码的数据时不要用 `lines()`**，这条错误信息会在处理头几行之后突然出现。

## Text vs Bytes: the Encoding Boundary

std 只认 UTF-8，而且只在两个地方强制检查：`read_to_string` 与 `BufRead::lines`。其余全是字节。这带来一个清晰的分层：

- 要 `String` → `read_to_string`，非 UTF-8 报 `InvalidData`；
- 要字节 → `read_to_end` / `read_exact`，永不失真；
- 要"尽力而为的文本" → `String::from_utf8_lossy`，坏字节变 `U+FFFD`（[Collections](/docs/CS/Rust/Collections.md) 里有 `Cow` 是否分配的实测）。

GBK、Shift-JIS 这类编码 std 一概不管，需要 `encoding_rs`。这条边界值得写进设计：**io 层不做编码转换**，谁引入的编码谁负责解码，转换点越集中越好。

## Standard Streams and Locking

三个标准流的行为各不相同：

| 流 | 缓冲 | 备注 |
| :--- | :--- | :--- |
| `io::stdin()` | 行缓冲（内部包 `BufReader`） | 每次 `read_line` 都取一次锁 |
| `io::stdout()` | 行缓冲（`LineWriter`） | 遇 `\n` 就刷，**重定向到文件也如此** |
| `io::stderr()` | 无缓冲 | 立刻可见，适合诊断输出 |

`stdout` 的 `LineWriter` 是个容易踩的点：Rust 不像 C 那样在重定向时切成块缓冲，所以"程序输出到管道、结果迟迟不来"通常不是 Rust 的问题，而是下游进程没读。反过来，这也意味着**逐行 `println!` 到文件比想象中慢**——每行一次系统调用。

批量输出正确姿势是取锁：

```rust
let out = io::stdout();
let mut w = BufWriter::new(out.lock());
for line in lines { writeln!(w, "{line}")?; }
w.flush()?;
```

`println!` 每次调用都要取一次全局锁——在单线程里这不算事，在多线程日志密集场景下就是争用点。`StdoutLock` 把锁的持有期拉长到整个循环，再套一层 `BufWriter` 把系统调用合并。

最后是 SIGPIPE。据文档，Rust 运行时在启动时把 SIGPIPE 设为忽略，于是"往已关闭的管道写"返回 `ErrorKind::BrokenPipe` 而不是让进程被信号杀死。这给了程序自己决定退出的机会（例如 `head` 关闭管道后，上游可以选择安静退出），代价是所有写操作都必须检查错误——忽略 `BrokenPipe` 的写法会让进程继续跑到下一次写才失败。

## Choosing the Right Shape

| 需求 | 用什么 |
| :--- | :--- |
| 读整个小文件 | `fs::read` / `fs::read_to_string` |
| 流式处理大文件 | `BufReader::new(File::open(..)?)` + `read_until` / `chunks` |
| 写文本日志 | `BufWriter` + `writeln!` + 显式 `flush` |
| 一次复制 | `io::copy`（享受平台特化） |
| 定长协议头 | `read_exact` |
| 限制读入量 | `read.take(limit)` |
| 解析二进制 | `read_exact` / `bytes()`，不要用 `lines()` |
| 多线程输出 | `StdoutLock` + `BufWriter` |

## Common Pitfalls

1. **用 `write` 写大块数据**：返回值只表示"这次收下多少"，剩下的字节静默丢失；用 `write_all`。
2. **指望 `BufWriter` 在 `Drop` 时告诉你写失败**：实测错误被丢弃；显式 `flush()?` 或 `into_inner()`。
3. **`flush()` 当成"落盘"**：它只把用户态缓冲交给内核；持久化要 `sync_all()`。
4. **`BufWriter` 后直接 `seek`**：缓冲区未刷，内核位置与逻辑位置错位；先 `flush`。
5. **忽略 `ErrorKind::Interrupted`**：自己写读循环时信号会打断系统调用，必须重试。
6. **用 `lines()` 读二进制或未知编码**：实测在非 UTF-8 行上返回 `InvalidData`，且错误位置在读到那一行时才出现。
7. **按 `kind` 假设跨平台一致**：删目录在 macOS 是 `PermissionDenied`、Linux 是 `IsADirectory`。
8. **`match io::ErrorKind` 不带 `_`**：它是 `#[non_exhaustive]`，新增变体会编译失败。
9. **把 `&mut reader` 传进适配器后还想用**：`take`/`chain` 会按值拿走；用 `by_ref()`。
10. **多线程里逐行 `println!`**：每行一次全局锁加一次系统调用；用 `StdoutLock` + `BufWriter`。

## Links

- [所有权](/docs/CS/Rust/Ownership.md)
- [并发](/docs/CS/Rust/Concurrency.md)
- [No_Std](/docs/CS/Rust/No_Std.md)
- [集合类型](/docs/CS/Rust/Collections.md)

## References

1. [`std::io` module docs](https://doc.rust-lang.org/std/io/index.html)
2. [`std::io::Read`](https://doc.rust-lang.org/std/io/trait.Read.html)
3. [`std::io::Write`](https://doc.rust-lang.org/std/io/trait.Write.html)
4. [`std::io::BufWriter`](https://doc.rust-lang.org/std/io/struct.BufWriter.html)
5. [`std::io::ErrorKind`](https://doc.rust-lang.org/std/io/enum.ErrorKind.html)
6. [`std::io::copy`](https://doc.rust-lang.org/std/io/fn.copy.html)
