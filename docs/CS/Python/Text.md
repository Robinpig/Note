## Introduction

Python 只有两种"看起来像字符串"的东西：`str` 与 `bytes`。前者的元素是 **Unicode 码点**，后者的元素是**字节**，两者之间没有隐式转换，只有显式编解码。几乎所有的乱码、`UnicodeDecodeError`、`len()` 对不上、"明明一样却不相等"，都源于把这两层混成一层。

它导致的形状是三条硬事实：

| 事实 | 后果 |
| :-- | :-- |
| `str` 按码点索引，`len()` 是码点数 | 一个"看起来一个字"的 emoji 可能是 7 个码点；`s[0]` 不一定是人眼看到的第一个字符 |
| 内部表示随内容变（PEP 393） | 存 ASCII 只占 1 字节/码点，存中日韩占 2 或 4 字节；`sys.getsizeof` 会随内容跳 |
| 编解码必须显式指定编码 | 依赖默认值就会随平台、环境变量、Python 版本漂移——3.15 正是把默认值改成 UTF-8 的那一版 |

先校准几处直觉：

- `len('👨‍👩‍👧‍👦')` 是 **7**（四个人的码点加三个 ZWJ），UTF-8 下 25 字节，用 GBK 编码直接失败
- `'e' + '\u0301'`（NFD）与 `'\u00e9'`（NFC）**不相等**，长度也不同；要比较先 `unicodedata.normalize`
- `open()` 的默认编码不是"系统默认"，而是 locale 决定，3.15 之前 Windows 上是 `cp936` 一类；唯一可靠写法是显式 `encoding="utf-8"`
- `str.lower()` 与 `casefold()` 不是一回事，做大小写无关比较要用 `casefold()`
- "f-string 比 `%` 快很多"是 3.6 时代的结论；3.12 重写了 f-string 解析器（PEP 701），三者如今在同一量级

## The Encoding Chain

文本进出的完整链路是：`str` —encode→ `bytes` —存储/传输→ `bytes` —decode→ `str`。每一步都可能失败，而失败点决定你看到什么错误：

```python
s = "中文"
b = s.encode("utf-8")        # b'\xe4\xb8\xad\xe6\x96\x87'，6 字节
b.decode("gbk")              # 不报错，但得到 '涓枃' 这类乱码
```

乱码与异常是两种不同的失败：`encode` 遇到目标编码表示不了的字符会抛 `UnicodeEncodeError`；`decode` 遇到非法字节序列会抛 `UnicodeDecodeError`；但如果字节序列**恰好**是另一种编码的合法序列，就不会报错，只是内容错了。后者无法自动发现，只能靠两端约定编码。

`errors=` 参数是这条链上的阀门：

| 策略 | 行为 | 适用 |
| :-- | :-- | :-- |
| `strict`（默认） | 遇错抛异常 | 常规 |
| `ignore` | 直接丢弃 | 只在确定可丢时用，会静默损坏数据 |
| `replace` | 替换成 `?` 或 `U+FFFD` | 展示、日志 |
| `backslashreplace` | 转成 `\xNN` 形式 | 调试、可逆性要求不高时 |
| `surrogateescape` | 把不可解码字节映射到 `U+DC80–U+DCFF` | 文件系统与 `os` 层的字节往返，`os.fsdecode` 用的就是它 |
| `surrogatepass` | 允许传递孤立代理项 | UTF-16 数据搬运，非常规场景 |

<div style="text-align: center;">

![str 与 bytes 之间的编码链与失败点](./img/text-encoding-chain.svg)

</div>

<p style="text-align: center;">图 1. str 与 bytes 之间的编码链：读法——上面一行是 `str`（码点），下面一行是 `bytes`，两侧箭头是唯一的两条通路；中间三个叉号是三类失败点（编码不可能、解码非法、解码"合法但错"），右下角是 NFC/NFD 这对"看起来一样"的分叉。</p>

## Representation and Length

`len(s)` 数的是码点，不是字节，也不是"用户感知的字符"。PEP 393 之后 CPython 按内容里最大的码点选内部宽度：

| 内容 | 每码点字节 | 例 |
| :-- | :-- | :-- |
| 全是 Latin-1 | 1 | `"café"` |
| 含 U+0800–U+FFFF | 2 | `"中文"` |
| 含 U+10000 以上 | 4 | `"😀"` |

好处是索引与 `len()` 都是 O(1)、内存不浪费；代价是同一个"字符串"的字节数完全取决于内容，跨语言对比时别拿 `len()` 当字节长度。

用户感知的"一个字符"叫字素簇（grapheme cluster），Python 标准库**没有**这个概念：`'é'`（NFC）是 1 个码点，NFD 是 2 个；家庭 emoji 是 7 个码点。真要按字素切分，得用 `regex` 模块的 `\X` 或第三方库 `grapheme`。这条边界值得记住——"按字符截断字符串"在 Python 里天然不安全。

## Normalization and Comparison

Unicode 允许同一段文本有多种等价表示。NFC/NFD 是最常见的两种：`é` 可以是一个码点，也可以是 `e` 加组合记号。

```python
import unicodedata
a = unicodedata.normalize("NFC", "e\u0301")   # 1 个码点
b = unicodedata.normalize("NFD", "\u00e9")    # 2 个码点
a == b          # False
```

三个现实影响：macOS 的文件系统历史上以 NFD 存文件名，从 macOS 拷来的文件名在 Windows 上可能"看起来一样却不相等"；用户输入的文本可能来自任何正规化形式，做唯一性约束（用户名、标签）前应统一 `NFC`；搜索与去重先正规化再比较，否则会漏。

大小写同理：`casefold()` 是"为比较而做的折叠"，`'ß'.casefold() == 'ss'` 为真而 `lower()` 不会；`'İ'.lower()` 会变成两个码点，长度都变了。

## Default Encodings

`open()` 不写 `encoding` 时用的是 `locale.getpreferredencoding(False)`。它在 Linux 上通常是 `UTF-8`，在中文 Windows 上是 `cp936`，在设置了 `PYTHONUTF8=1` 或 `-X utf8` 的进程里是 `UTF-8`。本机实测（CPython 3.13.16 / Windows）当前 shell 里这个值是 `utf-8`，因为环境里设了 `PYTHONUTF8=1`，`sys.flags.utf8_mode` 为 1——同一条命令去掉这个环境变量就会退回 `cp936`。这正是"默认值靠不住"的现场证据。

3.15 把这件事定下来了：PEP 686 让 UTF-8 模式成为默认，`open()` 不再随 locale 走。但**能显式写就显式写**——库代码要能在 3.10 上跑，显式 `encoding` 是唯一跨版本稳定的写法。

相关的还有三处：

- 换行：文本模式默认做 universal newlines（`\r\n`、`\r` 都读成 `\n`），写回时按平台翻译；要字节级精确就用 `newline=""` 或二进制模式
- BOM：Windows 记事本会写 UTF-8 BOM，读它要用 `encoding="utf-8-sig"`，否则第一个字符是 `\ufeff`
- 标准流：`sys.stdout` 的编码由 `PYTHONIOENCODING` 与终端决定，重定向到文件时可能变成 locale 编码，这是"终端里能打印、写进日志就乱码"的常见原因

## Formatting

格式化有三套语法，能力从弱到强是 `%` → `str.format` → f-string，但性能早已不是选择依据。实测（20 万次生成 `f"{i}-{i*2}"` 形态的字符串）：

| 写法 | 时间 |
| :-- | :-- |
| f-string | 28.7 ms |
| `"{}-{}".format` | 29.7 ms |
| `"%d-%d" %` | 32.1 ms |

三者差距在 10% 以内，选可读性即可。f-string 值得单独记的两点：PEP 701（3.12）之后它支持嵌套同种引号、多行表达式与反斜杠，不再有"引号不能复用"的限制；`=` 调试写法（`f"{x=}"`）会连变量名一起打印。

`format` 的 mini-language 是共用的：`[[fill]align][sign][#][0][width][,][.precision][type]`。数值格式化里最容易错的是 `:.2f` 与 `round()` 的舍入都基于二进制表示，`f"{2.675:.2f}"` 得到 `2.67` 而不是 `2.68`——原因在 [Numeric](/docs/CS/Python/Numeric.md)。

字符串拼接的实测（2 万次累加、共 20 万字符）：`"".join` 0.66 ms，`+=` 1.06 ms。CPython 对 `+=` 有就地扩容优化，所以没有传说的"平方级"那么糟，但仍是 join 更稳、更快、跨实现一致。

## Regular Expressions

`re` 是文本处理的另一层，边界要清楚：能被 `str` 方法解决的问题不要上正则。同一规模的替换实测：`re.sub(r"\d+", "x", ...)` 0.22 ms，而等价的 `str.replace` 在 0.01 ms 量级——差一到两个数量级。

正则本身的三条纪律：

- 用 `re.compile` 缓存模式对象（`re` 模块内部也有缓存，但显式更清晰），循环里不要重复编译
- 警惕灾难性回溯：嵌套量词 `(a+)+` 叠加长输入会指数爆炸；能用 `[^x]+` 就别用 `.*?`
- `re` 默认按码点工作、不做 Unicode 字素切分；`\w` 在 3.x 默认匹配 Unicode 字母，跨语言移植时容易出差异

需要结构化提取（嵌套、重复命名组）时，`re` 的表达力很快见底，换 `parsimonious`、`lark` 这类解析器库更省事——正则不该承担语法解析。

## Interned Strings and Identity

短标识符会被驻留（intern），所以 `"abc" is "abc"` 常常为真，但这是实现细节，不是语言保证。运行时拼接出来的字符串几乎一定不驻留。规则只有一条：**比较内容用 `==`，`is` 永远只用于 `None`、`True`、`False` 与自定义哨兵**。`sys.intern()` 在需要大量重复键（如字典键解析）时才有意义。

## Bytes at the Boundary

一旦文本离开 Python 进程（协议帧、文件格式、网络包），手里的就是 `bytes`，这时不要用字符串拼接去拼二进制。三层工具各管一段：

- `struct`：定长结构体，`unpack_from(fmt, buf, off)` 直接在偏移处解析，不切片
- `int.from_bytes` / `to_bytes`：单个整数的端序转换，处理长度前缀最省事
- `memoryview`：切片不拷贝，适合在大缓冲区上反复取片段；`bytearray` 则用于就地修改

```python
import struct

def frames(buf):
    off = 0
    while off + 4 <= len(buf):
        (n,) = struct.unpack_from(">I", buf, off)
        off += 4
        yield buf[off:off + n]
        off += n
```

如果调用方传进来的是 `memoryview`，`buf[off:off + n]` 得到的是**视图**而不是副本，整条解析链零拷贝；传 `bytes` 则每取一段复制一次。这个差别在解析 GB 级文件时才显形，但写法一开始就该定下来。

`struct` 的 `fmt` 里 `>` 表示大端、`<` 小端、`=` 本机；网络协议一律显式写 `>`，不要依赖本机端序。

## Text Across Boundaries

文本进出进程的每个口子都有自己的编码约定，逐个记比记"统一用 UTF-8"更实用：

| 面 | 实际编码 | 注意 |
| :-- | :-- | :-- |
| `sys.argv`、环境变量 | 解释器按文件系统编码解码（3.15 起 UTF-8） | Windows 上由系统 API 给出宽字符，Python 再转；非 UTF-8 的旧参数可能已损坏 |
| 文件路径 | `str` 即可，`os` 负责 `fsencode`/`fsdecode` | 不要自己 `encode()` 再传，`surrogateescape` 会把不可解码字节原样往返 |
| JSON | UTF-8（RFC 8259） | `json.dumps` 默认 `ensure_ascii=True`，中文被转成 `\uXXXX`；要直出中文用 `ensure_ascii=False` |
| `subprocess` | 默认字节流 | `text=True` 用 locale 编码，跨平台脚本应显式 `encoding="utf-8", errors="replace"` |
| HTTP | 头是 latin-1，体看 `Content-Type` | 别假设 body 是 UTF-8；`charset` 缺失时按规范该由应用约定 |
| 数据库驱动 | 由连接参数决定 | 建连接时显式 `charset`/`client_encoding`，别吃默认值 |

这张表最有用的一行是 JSON 与 `subprocess`：前者是"内容对但体积大、中文不可读"，后者是"部署到另一台机器就乱码"，两者都不抛异常，只能靠约定查。

## Pitfalls

| 现象 | 根因 | 处理 |
| :-- | :-- | :-- |
| `UnicodeDecodeError: 'gbk' codec can't decode byte ...` | 用错编码打开文件 | 显式 `encoding="utf-8"`，先确认源文件真实编码 |
| 读进来的第一个字符是 `\ufeff` | UTF-8 BOM | `encoding="utf-8-sig"` |
| 两个字符串"看着一样"却不等 | NFC/NFD 差异 | 入库前 `unicodedata.normalize("NFC", s)` |
| `len()` 与显示宽度不符 | 数的是码点，不是字素 | 用 `regex` 的 `\X` 或按需求放弃按字符切分 |
| 终端正常、写日志乱码 | 标准流编码与文件编码不一致 | 日志 handler 显式 `encoding="utf-8"` |
| 按字节截断后解码失败 | 在多字节字符中间切断 | 按码点切，或流式解码（`codecs.getincrementaldecoder`） |
| 正则跑满 CPU | 灾难性回溯 | 改写模式、加长度上限、换解析器 |

## Links

- [Python](/docs/CS/Python/Python.md)
- [Numeric](/docs/CS/Python/Numeric.md)
- [Bytecode](/docs/CS/Python/Bytecode.md)
- [Function](/docs/CS/Python/Function.md)
- [Import](/docs/CS/Python/Import.md)

## References

- [PEP 393 – Flexible String Representation](https://peps.python.org/pep-0393/)
- [PEP 686 – Make UTF-8 Mode Default](https://peps.python.org/pep-0686/)
- [PEP 701 – Syntactic formalization of f-strings](https://peps.python.org/pep-0701/)
- [Unicode 标准化形式常见问题](https://unicode.org/faq/normalization.html)
- [Python 文档：Unicode 支持](https://docs.python.org/3/howto/unicode.html)
- [Python 文档：字符串格式化](https://docs.python.org/3/library/string.html#format-specification-mini-language)
