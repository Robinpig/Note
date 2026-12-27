## Introduction

文件读写看起来是 Python 里最简单的事，实际上每次出事都落在四个问题上：**路径怎么写**、**文本还是字节**、**缓冲在哪一层**、**怎样才能不写出半个文件**。四件事彼此独立，任一件没想清楚，症状都会延后很久才出现——比如"写入成功但断电后文件是空的"，或者"日志偶发缺最后几行"。

四条事实定了形状：

| 事实 | 后果 |
| :-- | :-- |
| 文本模式是"编码层 + 换行翻译 + 行缓冲"的复合体 | 同一个文件用文本模式和二进制模式读，字节数与内容都可能不同 |
| 写入先落到内核页缓存，`flush` 只到页缓存 | 不进 `fsync` 的写入，断电就丢；`close()` 也不保证落盘 |
| `os.replace` 在同一文件系统内是原子的 | 想"要么旧文件、要么新文件"，只有"临时文件 + 替换"这一条路 |
| 目录遍历有 `os.scandir` 与 `listdir` 两条路 | 后者要额外 `stat` 每个条目，2000 个文件慢 11 倍（本机实测） |

先校准几处直觉：

- 逐行 `write` 并不比 `writelines` 慢（本机实测写 5 MB 一万行：8.5 ms vs 9.8 ms），因为文本层与缓冲层已经把每次写合并了
- `pathlib` 比 `os.path.join` 慢约 3 倍（10 万次 220.4 ms vs 74.4 ms），但可读性远好；热路径外的代码不该为这点开销写裸字符串
- `open()` 的默认缓冲是 8192 字节（`io.DEFAULT_BUFFER_SIZE`），二进制模式下小 `write` 才有必要调 `buffering=`
- `f.flush()` 与 `os.fsync(f.fileno())` 是两件事：前者把 Python 缓冲交给内核，后者要求内核写盘

## Paths

`pathlib` 是程序内部处理路径的默认选择：`/` 拼接、`resolve()` 规范化、`relative_to()` 求相对路径、`glob()` 匹配、`with_suffix()` 换扩展名，这些用 `os.path` 写都要三四行且容易出错。

```python
from pathlib import Path

root = Path(__file__).resolve().parent
target = root / "data" / "input.csv"
print(target.relative_to(root))     # data/input.csv
```

几条容易踩的边界：

- **热循环里退回 `os.path`**：拼接十万次 `Path` 对象要 200 ms 以上，纯字符串拼接是 70 ms 量级。这不是"pathlib 不好"，而是"对象构造有成本"
- **`resolve()` 会访问文件系统**，对不存在的路径在旧版本上行为不同（严格模式），做纯字符串变换用 `PurePosixPath` / `PureWindowsPath`
- **Windows 长路径**（>260 字符）需要 `\\?\` 前缀或系统策略开启；`Path` 不会自动加
- 把路径传给外部命令时用 `str(path)` 或 `os.fspath(path)`，不要传 `Path` 对象给只认字符串的 C 接口

## Text or Bytes

选文本模式的前提是"这个文件是人读的、按行处理、编码固定"。其余情况都该走二进制：

| 需求 | 模式 | 原因 |
| :-- | :-- | :-- |
| 按行读日志、CSV | 文本（显式 `encoding`） | 换行与编码由库处理 |
| 随机访问固定长度记录 | 二进制 + `seek` | 文本模式的 `seek` 受解码与预读影响，位置不直观 |
| 精确控制字节（协议、压缩包） | 二进制 | 文本模式会翻译换行、可能改编码 |
| 大文件部分映射 | 二进制 + `mmap` | 只有字节视图能映射 |

文本模式还有两个隐式行为要知道：**universal newlines**（`\r\n`、`\r` 都读成 `\n`）与**写回时的平台翻译**（Windows 上 `\n` 写成 `\r\n`）。要字节级精确，用 `newline=""` 或二进制模式。编码的完整讨论见 [Text](/docs/CS/Python/Text.md)。

<div style="text-align: center;">

![文件 I/O 的三层栈与原子写路径](./img/file-io-stack.svg)

</div>

<p style="text-align: center;">图 1. 文件 I/O 的三层栈与原子写：读法——左侧自上而下是"文本层 → 缓冲层 → 原始层 → 内核"，每次 write 穿过这三层才到页缓存；右侧是原子写的四步（临时文件 → 写 → fsync → replace），少了 fsync 就会"重命名成功但内容是空的"。</p>

## Buffering

一次 `f.write("x")` 并不是一次系统调用，它要穿过三层缓冲（左侧那张图的上半部分）：

- `TextIOWrapper`：把 `str` 编码成字节，维护行缓冲；`isatty()` 时默认行缓冲，否则块缓冲
- `BufferedWriter`：默认 8192 字节，攒够才调一次 `os.write`
- `FileIO`：真正的一次 `write(2)`

所以"逐行写很慢"这个经验在 Python 3 上基本不成立（实测 8.5 ms 写 5 MB）。真正影响性能的是：

| 写法 | 64 MB 写入（本机实测） |
| :-- | :-- |
| `f.write(bytes)` | 53.5 ms |
| `f.write(memoryview)` | 48.1 ms |

差 10%，因为 `memoryview` 省掉了与 `bytes` 之间的拷贝。真正该避免的是**大量极小的系统调用**：二进制模式下把 `bufsize` 调大能显著减少 `write` 次数；文本模式下则几乎无感，因为上层已经缓冲。

`flush()` 的语义值得单独强调：它把 Python 缓冲交给操作系统，仅此而已。要"崩溃安全"，必须在 `flush()` 之后再 `os.fsync()`。

## Reading

按需求选三种读法，别一律 `read()`：

- **`for line in f`**：逐行，内存占用与最长行相关。这是读日志/配置的默认选择
- **`f.read(n)`**：定长块，处理二进制协议或大文件分片
- **`f.read()`**：整份读入。只在"文件确实小"或"后面要随机访问"时用

一个隐蔽行为：文本模式的 `tell()` 返回的是**不透明位置**，受解码器预读影响，不能与 `f.seek(字节偏移)` 混用。要按字节定位，用二进制模式打开。

## Atomic Writes

"写入要么完整生效，要么完全没有发生"只有一条路：写临时文件 → 落盘 → 原子替换。

```python
import os, tempfile

def atomic_write(path: str, data: str) -> None:
    fd, tmp = tempfile.mkstemp(dir=os.path.dirname(path) or ".")
    with os.fdopen(fd, "w", encoding="utf-8") as f:
        f.write(data)
        f.flush()
        os.fsync(f.fileno())      # 少了这句，断电后可能是空文件
    os.replace(tmp, path)         # 同一文件系统内原子
```

四条约束：临时文件必须与目标**同目录**（跨文件系统 `replace` 会失败或退化成复制）；`fsync` 在机械盘上很贵（一次 2.42 ms 量级，本机实测），所以批量写用"多次写一次替换"，不要每条记录都 fsync；POSIX 上严格来说还应 `fsync` 父目录，才能保证目录项也落盘；`os.replace` 在 Windows 上覆盖已存在文件是允许的（不同于 `os.rename`）。

反过来，日志文件才是**应该**追加写、不应该原子替换的场景——追加写是 O(1)，原子替换是 O(文件大小)。

## Walking Directories

`os.scandir` 返回的条目已经带了类型信息，避免了对每个名字再 `stat` 一次：

| 写法 | 2000 个文件计数（本机实测） |
| :-- | :-- |
| `os.scandir` + `entry.is_file()` | 1.19 ms |
| `os.listdir` + `os.path.isfile` | 13.75 ms |

`Path.glob()` / `rglob()` 底层同样走 `scandir`，可读性更好；但要注意 `rglob("**/*")` 会跟随符号链接导致循环，用 `os.walk(followlinks=False)` 或自定义遍历更安全。

大目录还有第二个问题：把结果 `list()` 起来会占内存，遍历应当保持惰性——`scandir` 是生成式的，`glob` 也是。

## mmap and Large Files

超过几百 MB、且需要随机访问的文件，`mmap` 比"读进内存"或"频繁 seek+read"都合适：它把文件映射成字节视图，页由内核按需加载，多个进程可共享同一份页缓存。

```python
import mmap

with open("big.bin", "rb") as f:
    with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm:
        header = mm[:16]
        value = int.from_bytes(mm[1024:1028], "little")
```

三个注意点：`ACCESS_READ` 下写入会 `SIGBUS`；文件被截断时访问映射区会崩；`mmap` 在 32 位进程里受地址空间限制。写入型映射改完要 `flush()` 才保证落盘。

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| 断电后文件是空的或半个 | 只 `flush` 没 `fsync`，或直接覆盖写 | 临时文件 + `fsync` + `os.replace` |
| Windows 上读到的行尾多 `\r` | 以 `newline=""` 打开但没自己处理 | 需要精确控制就二进制，否则别设 `newline=""` |
| `tell()` 与 `seek()` 位置对不上 | 文本模式解码器预读 | 用二进制模式 |
| 遍历目录很慢 | `listdir` + 逐个 `stat` | 换 `os.scandir` |
| 打开文件过多报 `Too many open files` | 循环里 `open` 未用 `with` | 用 `with`，或 `contextlib.ExitStack` 批量管理 |
| 路径拼接在 Windows 上错乱 | 手工拼 `"/"` | `pathlib` 或 `os.path.join` |
| `mmap` 读越界直接崩溃 | 映射区被截断或越界访问 | 校验文件长度，只读映射加边界检查 |

## Links

- [Python](/docs/CS/Python/Python.md)
- [Text](/docs/CS/Python/Text.md)
- [Serialization](/docs/CS/Python/Serialization.md)
- [FFI](/docs/CS/Python/FFI.md)
- [Concurrency](/docs/CS/Python/Concurrency.md)

## References

- [io 模块文档](https://docs.python.org/3/library/io.html)
- [pathlib 文档](https://docs.python.org/3/library/pathlib.html)
- [os.scandir 文档](https://docs.python.org/3/library/os.html#os.scandir)
- [mmap 文档](https://docs.python.org/3/library/mmap.html)
- [Linux 上 fsync 与页缓存](https://www.kernel.org/doc/html/latest/filesystems/)
