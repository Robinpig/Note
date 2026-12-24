## Introduction

> 版本基线：**Jedis 7.5.2**。本篇讲连接的建立、初始化与销毁：一次 `borrow` 之后到底发了哪些命令、两个超时怎么切换、什么情况下这条连接只能被销毁。连接池的调度见 [Pool](/docs/CS/DB/Redis/jedis/Pool.md)，集群路由见 [Cluster](/docs/CS/DB/Redis/jedis/Cluster.md)。

Jedis 的连接是可以被"读"的：`Connection` 这个类把 socket、读写流、协议版本、超时、broken 标记全摆在一起，没有任何隐藏的状态机。理解它之后，"为什么超时之后延迟变高"这类问题就不需要猜。

## The Connect Sequence

![Jedis 的连接建立与两个超时](/docs/CS/DB/Redis/img/jedis-connect-chain.svg)

图读法：上半是建连到就绪的四步，第三步的一批命令值得逐个看；下半是两个超时各自的归属，以及 broken 一旦置位后的唯一去向。

`initializeFromClientConfig` 的执行顺序是固定的：

1. 记下 `soTimeout`（普通命令）与 `infiniteSoTimeout`（阻塞命令）两个值
2. `connect()`：建 socket，必要时套 TLS
3. 记下协议版本，选凭证来源
4. `helloAndAuth(...)`：协商协议 + 认证，一步或两步
5. 一批 **fire-and-forget** 命令：`CLIENT SETNAME`、`CLIENT SETINFO`、`READONLY`、`SELECT`

第 5 步的"fire-and-forget"是关键：这一批只写不等回执，节省往返；代价是其中任何一条失败都不会在建连阶段暴露，而是以之后的 `ERR` 形式出现在第一条业务命令上。

## Initialization Commands

| 命令 | 触发条件 | 作用 |
| :-- | :-- | :-- |
| `HELLO <ver> AUTH <user> <pass>` | 指定了协议且有用户名 | 协商 RESP3 + 认证，一次往返 |
| `HELLO <ver>` | 指定了协议、无凭证 | 只协商协议 |
| `AUTH <pass>` / `AUTH <user> <pass>` | 未指定协议、有密码 | 传统认证路径 |
| `CLIENT SETNAME <name>` | 配置了 `clientName` | 让 `CLIENT LIST` 里能看到业务名 |
| `CLIENT SETINFO LIB_NAME` | 未禁用 `ClientSetInfoConfig` | 标记客户端库名 |
| `CLIENT SETINFO LIB_VER` | 同上，且类路径能读到版本 | 标记客户端版本 |
| `READONLY` | 开启"读集群副本" | **逐连接生效**，不发就是写主节点 |
| `SELECT <db>` | `database != 0` | 切库 |

两个容易踩的点：

- `READONLY` 是连接级状态，不是客户端级配置。自己拼连接、绕过 `initializeFromClientConfig` 时漏了它，读请求会静默打到主节点。
- `SELECT` 在集群模式下没有意义（集群只有 db 0），配了非 0 的库号会在连接初始化阶段报错。

## Two Timeouts

| 项 | 配置 | 默认 | 用途 |
| :-- | :-- | :-- | :-- |
| `socketTimeoutMillis` | `soTimeout` | 2000ms | 普通命令等回包 |
| `blockingSocketTimeoutMillis` | `infiniteSoTimeout` | **0（无限）** | 阻塞命令等回包 |

切换发生在执行入口，而不是命令实现里：

```text
executeCommand(CommandObject):
  sendCommand(args)
  if (!args.isBlocking())  → 按 soTimeout 读
  else                     → setTimeoutInfinite()（改成 infiniteSoTimeout）
                             finally rollbackTimeout()（恢复 soTimeout）
```

`args.isBlocking()` 来自**代码生成的命令元数据**里的 `BLOCKING` flag——不是手写的命令名单。这也是 7.x 一个隐性的正确性收益：新增阻塞命令时标记会自动带上。

实践含义：`BLPOP`/`BRPOP`/`BLMOVE`/`XREAD BLOCK` 这些不再需要"单独一条连接改超时"，`blockingSocketTimeoutMillis` 已经替你做了。但**订阅（SUBSCRIBE）不同**：它走的是 `JedisPubSubBase` 自己调 `setTimeoutInfinite()`，与命令元数据无关。

## Broken: One-Way Door

`broken` 是一个单向标记，置位后这条连接只能被销毁：

| 触发 | 来源 |
| :-- | :-- |
| 读超时 / 读中断 | 读回包时抛 IO 异常 |
| 协议解析失败 | `protocolRead` 解析异常 |
| 写失败 | `sendCommand` flush 或 write 抛异常 |
| 主动断开 | `disconnect()` / `forceDisconnect()` |

`close()` 是唯一的分岔口：属于池（`memberOf != null`）时按 `broken` 走 `returnResource` 或 `returnBrokenResource`，不属于池就直接断 socket。

`forceDisconnect()` 的顺序值得单独记：**先 `setBroken()` 再关 socket**。反过来写的话，并发 close 可能看到"连接还连着"，把它当成健康连接归还进池，下一次借出就是一次必然失败——这类 bug 只在并发关闭时出现，极难复现。

销毁的真实成本：下一次 `borrow` 要重走完整初始化链（TCP + TLS + HELLO + AUTH + SETNAME + SETINFO + SELECT）。所以"偶发超时后整体延迟抬高"不是服务端慢，是连接在被批量重建。

## TLS

7.x 把 SSL 参数收敛成 `SslOptions` 对象，与 `SslVerifyMode` 搭配：

| 配置 | 作用 |
| :-- | :-- |
| `SslOptions.sslSocketFactory` | 自定义 socket 工厂（双向认证、国密等） |
| `SslOptions.sslParameters` | 协议版本、套件、SNI、端点识别 |
| `SslOptions.hostnameVerifier` | 主机名校验 |
| `SslVerifyMode.FULL` / `CA` / `NONE` | 三档校验强度 |

`SSLSocketWrapper` 负责把普通 socket 包成 TLS socket，握手发生在 `connect()` 里，也就是**连接超时覆盖 TLS 握手时间**。TLS 握手慢导致的 `connectionTimeout`，看起来像"Redis 连不上"，实际是握手中途超时。

## Credentials

三条凭证路径，优先级从高到低：

| 路径 | 机制 | 适用 |
| :-- | :-- | :-- |
| `AuthXManager` | 启动时拉取 token，订阅过期事件并在连接上重认证 | 云上 IAM / 临时凭证 |
| `RedisCredentialsProvider` | `prepare()` → `get()` → `cleanUp()` 三步取凭证 | 每次建连都要换凭证 |
| `user` / `password` | 静态字符串 | 常规 ACL |

`AuthXManager` 的特别之处在**重认证**：`reAuthenticate()` 会在既有连接上重新发 `AUTH`，而不是重建连接；失败时回调 `AuthXEventListener.onConnectionAuthenticationError`。这解决了"token 有效期 15 分钟、连接池里的连接却活了 8 小时"的冲突。

## Client Identity

`CLIENT SETINFO` 是 7.x 新增能力，由 `ClientSetInfoConfig` 控制，有两种模式：

| 模式 | 传参 | 结果 |
| :-- | :-- | :-- |
| 预格式化 | 自己拼好的字符串 | 完全控制 `lib-name` |
| `DriverInfo` | 库名 + 上游驱动列表 | 由客户端拼成标准格式 |

它和 `CLIENT SETNAME` 的分工是：`name` 是**业务标识**（谁在用），`lib-name`/`lib-ver` 是**实现标识**（用什么连的）。监控里按 `lib-name` 拆分指标，比按连接 IP 猜客户端要可靠得多——这也正是 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md) 里比较客户端身份的依据。

## Failure Modes

| 现象 | 根因 | 证据 |
| :-- | :-- | :-- |
| 建连超时 | TLS 握手慢或 DNS 慢 | `connectionTimeout` 报错，`CLIENT LIST` 无这条连接 |
| 认证失败 | cause 链底部 `NOAUTH` / `WRONGPASS` | 池里始终没有可用连接 |
| 读请求打到主节点 | 漏发 `READONLY` | `CLIENT LIST` 的 `flags` 列无 `O` |
| `CLIENT LIST` 里认不出客户端 | `ClientSetInfoConfig.isDisabled()` | `lib-name` 为空 |
| 阻塞命令 2 秒超时 | 显式把 `blockingSocketTimeoutMillis` 设成了 2000 | 报错类型是 `JedisSocketTimeoutException` 而非数据异常 |
| 偶发超时后延迟抬高 | 连接被销毁后批量重建 | 池 `createdCount` 陡增 |

## Links

- [Jedis 枢纽页](/docs/CS/DB/Redis/Jedis.md)
- [Pool（连接池调度与耗尽诊断）](/docs/CS/DB/Redis/jedis/Pool.md)
- [Cluster（槽缓存与重试机）](/docs/CS/DB/Redis/jedis/Cluster.md)
- [Commands（命令元数据与模块命令）](/docs/CS/DB/Redis/jedis/Commands.md)
- [protocol（HELLO 与 RESP 版本协商）](/docs/CS/DB/Redis/protocol.md)

## References

1. [redis/jedis](https://github.com/redis/jedis)
2. [CLIENT SETINFO](https://redis.io/docs/latest/commands/client-setinfo/)
3. [Jedis 文档](https://redis.github.io/jedis/)
