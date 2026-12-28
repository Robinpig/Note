## Introduction

Memcached 一个端口同时说三种语言：经典文本协议、二进制协议、以及 1.6.0 起的 Meta 文本协议。三者共享同一条 TCP 连接模型，区别只在「怎么划定一条请求的边界」——文本靠 `\r\n`，二进制靠定长 24 字节头，Meta 靠两字符命令加单字符标志。

![图 1. 同一端口上的三种帧格式——读法：先看一条请求的字节怎么排，再看三种协议各自把边界放在哪。](./img/mc-protocol.svg)

| 协议 | 边界如何确定 | 适用 |
| :-- | :-- | :-- |
| 文本 | 命令行以 `\r\n` 结束，value 按 `bytes` 精确读取 | 调试、脚本、绝大多数客户端 |
| 二进制 | 24 字节头里的 `bodylen` | 低延迟、强类型客户端 |
| Meta | 两字符命令 + 空格分隔的标志 | 需要 TTL/CAS/重缓存语义的现代客户端 |

## Protocol Detection

识别发生在连接的第一个字节上，而不是每一条命令：

- 首字节 `0x80` → 二进制协议（响应 magic 是 `0x81`）。
- 其他字节 → ASCII 协议，其中 Meta 命令只是 ASCII 解析器认得的另一种命令形式（两字符 token），**不是独立协议族**。
- 也可以在监听端口上用 `-B ascii` / `-B binary` 强制绑定，或用 `-B auto` 让服务端协商（默认行为）。

这条规则解释了一个常见困惑：为什么「Meta 协议」没有自己的 magic——它就是文本协议的一种命令写法，`mg foo v` 与 `get foo` 走的是同一个状态机。

## Text Protocol

### Request Format

```text
<command> <key> <flags> <exptime> <bytes> [noreply]\r\n
<data block>\r\n
```

非存储命令没有 data 块：

```text
<command> [args...]\r\n
```

响应以单行状态开头：`STORED`、`NOT_STORED`、`EXISTS`、`NOT_FOUND`、`DELETED`、`TOUCHED`、`OK`；取值类命令返回 `VALUE <key> <flags> <bytes>\r\n<data>\r\nEND\r\n`。

### Key and Value Constraints

| 约束 | 值 | 说明 |
| :-- | :-- | :-- |
| key 最大长度 | 250 字节 | `KEY_MAX_LENGTH`；超长直接 `CLIENT_ERROR bad command line format` |
| key 字符集 | 不含空格与换行 | 协议用空格分词，含空格必然切错 |
| value 上限 | 1 MB（`-I` 可调） | 超限回 `SERVER_ERROR object too large for cache` |
| value 语义 | 完全不透明 | 服务端不解析，序列化由客户端负责 |

`noreply` 是文本协议的性能开关：带上它服务端不回任何响应，批量写时能省掉一半往返。

### Error Responses

| 文本响应 | 含义 |
| :-- | :-- |
| `ERROR` | 命令不存在 |
| `CLIENT_ERROR <msg>` | 请求格式错（key 过长、bytes 非法等） |
| `SERVER_ERROR <msg>` | 服务端错误（OOM、value 过大、临时失败） |

## Binary Protocol

### Header Format

固定 24 字节，字段全部大端：

| 偏移 | 长度 | 字段 |
| :-- | :-- | :-- |
| 0 | 1 | magic（请求 `0x80` / 响应 `0x81`） |
| 1 | 1 | opcode |
| 2 | 2 | key length |
| 4 | 1 | extras length |
| 5 | 1 | data type（通常 0） |
| 6 | 2 | status（仅响应） |
| 8 | 4 | total body length |
| 12 | 4 | opaque（原样回传） |
| 16 | 8 | CAS |

body 顺序固定为 `extras | key | value`，三段长度由 `extlen`、`keylen`、`bodylen - extlen - keylen` 推出——这就是它能零分隔符解析的原因。

### Opcode Map

| opcode | 命令 | opcode | 命令 |
| :-- | :-- | :-- | :-- |
| 0x00 | GET | 0x11 | SETQ |
| 0x01 | SET | 0x12 | ADDQ |
| 0x02 | ADD | 0x13 | REPLACEQ |
| 0x03 | REPLACE | 0x14 | DELETEQ |
| 0x04 | DELETE | 0x15 | INCREMENTQ |
| 0x05 | INCREMENT | 0x16 | DECREMENTQ |
| 0x06 | DECREMENT | 0x17 | QUITQ |
| 0x07 | QUIT | 0x18 | FLUSHQ |
| 0x08 | FLUSH | 0x19 | APPENDQ |
| 0x09 | GETQ | 0x1a | PREPENDQ |
| 0x0a | NOOP | 0x1c | TOUCH |
| 0x0b | VERSION | 0x1d | GAT |
| 0x0c | GETK | 0x1e | GATQ |
| 0x0d | GETKQ | 0x23 | GATK |
| 0x0e | APPEND | 0x24 | GATKQ |
| 0x0f | PREPEND | — | — |
| 0x10 | STAT | — | — |

`Q` 后缀是 quiet 变体：成功时不回包，只在出错时回。批量取几百个 key 时，`GETQ` + 末尾一个 `NOOP` 是经典写法——正常路径只收到数据块与一个 NOOP 响应。

### Status Codes

| status | 含义 |
| :-- | :-- |
| 0x0000 | 成功 |
| 0x0001 | key 不存在 |
| 0x0002 | key 已存在（add 冲突） |
| 0x0003 | value 过大 |
| 0x0004 | 参数非法 |
| 0x0005 | item 未存储（非 CAS 类原因） |
| 0x0006 | incr/decr 作用于非数字 value |
| 0x0081 | 未知命令 |
| 0x0082 | 内存不足 |
| 0x0083 | 不支持 |

## Meta Text Protocol

Meta 命令是 ASCII 协议里的两字符命令，语法统一为：

```text
<cm> <key> <datalen> <flag1> <flag2> ...\r\n
```

| 命令 | 作用 |
| :-- | :-- |
| `mg` | meta get，取数据与元信息 |
| `ms` | meta set，写入并指定 TTL/CAS/模式 |
| `md` | meta delete |
| `ma` | meta arithmetic（incr/decr） |
| `mn` | meta no-op，用作流水线栅栏 |
| `me` | meta debug，dump item 的全部内部元数据 |

### Flags

标志是单字符，带参数时紧跟参数，例如 `T30`、`C123`、`Oabc`：

| 标志 | 方向 | 含义 |
| :-- | :-- | :-- |
| `v` | 请求 | 返回值本体 |
| `k` | 请求 | 响应里带上 key |
| `t` | 请求 | 返回剩余 TTL |
| `c` | 请求 | 返回 CAS |
| `f` | 请求 | 返回客户端 flags |
| `h` | 请求 | 返回是否命中过（`ITEM_FETCHED`） |
| `q` | 请求 | quiet：命中不回包，未命中回 `EN` |
| `O<token>` | 请求 | opaque，原样回传 |
| `N<ttl>` | 请求 | miss 时预建空 item（vivify） |
| `R<ttl>` | 请求 | 剩余 TTL 小于阈值时允许重缓存 |
| `T<ttl>` | 请求 | 更新剩余 TTL（`ms`/`md` 用） |
| `C<cas>` | 请求 | 比对 CAS，不匹配即失败 |
| `E<cas>` | 请求 | **把新 CAS 值设为指定 token**，而不是自增计数器 |
| `I` | 请求 | 使旧数据失效（`ms` 的 invalidate 模式） |
| `M<mode>` | 请求 | 写入模式：`E` 添加、`A` 追加、`P` 前置、`R` 替换、`S` 设置 |

`E` 标志常被误解为「条件写入」，实际语义是**改写 CAS 值**：正常写入的 CAS 来自进程内自增计数器，`E<token>` 允许调用方指定一个 8 字节值，从而让客户端自己维护版本序列。条件写入要用 `C<cas>`（比对），两者常配合使用。

### Example

```text
mg foo v f t\r\n
VA 2 f0 t29\r\n
hi\r\n

ms bar 2 T30 C9\r\n
hi\r\n
HD\r\n
```

返回码是两字符：`HD`（已存）、`VA`（有值）、`NS`（未存）、`EX`（已存在/CAS 冲突）、`NF`（未找到）、`EN`（quiet 模式未命中）。

### When to Use

适合「需要精确控制缓存语义」的场景：批处理时用 `mn` 做栅栏、用 `mg ... q` 压掉响应；需要知道 TTL 余量做提前刷新（`R`）；需要客户端自管版本（`E` + `C`）。纯 get/set 场景用经典命令更直白。

## Framing Pitfalls

| 现象 | 根因 |
| :-- | :-- |
| 连接被重置、后续命令全乱 | value 长度与实际字节不符，服务端按 `bytes` 读多/读少 |
| `CLIENT_ERROR bad data chunk` | data 块没有以 `\r\n` 结束 |
| 二进制客户端收到 `ERROR` | 首字节不是 `0x80`，被当成 ASCII |
| Meta 命令回 `ERROR` | 命令码拼错（必须是两字符，如 `mg` 而不是 `mget`） |
| 大批量写入后连接卡住 | 用了 `noreply` 却仍等响应，或 quiet 变体没配 `NOOP` 栅栏 |

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Commands](/docs/CS/DB/Memcached/Commands.md)
- [Proxy](/docs/CS/DB/Memcached/Proxy.md)

## References

1. [Memcached GitHub — doc/protocol.txt](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — 文本与 Meta 协议的权威规范
2. [Memcached GitHub — protocol_binary.h](https://github.com/memcached/memcached/blob/master/protocol_binary.h) — opcode 与状态码定义
3. [Memcached GitHub — doc/protocol-binary.xml](https://github.com/memcached/memcached/blob/master/doc/protocol-binary.xml) — 二进制协议规范
