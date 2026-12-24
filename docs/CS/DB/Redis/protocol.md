## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**。本页讲**协议层**：RESP2 与 RESP3 的差别、`HELLO` 协商、inline 命令与长度上限，以及 RESP3 才成立的**客户端缓存**（`CLIENT TRACKING` + 失效推送）。
> 命令回复怎么组织（`addReply*` 家族）见 [command.md](/docs/CS/DB/Redis/command.md)；缓存一致性策略见 [Cache.md](/docs/CS/DB/Redis/Cache.md)；本页只讲"协议上怎么把这件事做出来"。

RESP 是 Redis 的线格式，也是它最容易被低估的一层：命令语义、集群重定向、Pub/Sub、阻塞命令的"稍后再回"，全部压在同一个连接的同一种编码上。RESP2 的表达力不够，于是走了两条变通——**把 map 拆成扁平数组**、**把服务端主动消息塞进 Pub/Sub**。RESP3 补上了原生类型和 push，把这两条变通都收编成协议内的正常形态。

## RESP2 and RESP3

RESP 是自描述的：第一个字节决定后面怎么读。两版的差别集中在这张表：

| 类型 | RESP2 | RESP3 | 说明 |
| :-- | :-- | :-- | :-- |
| 简单字符串 | `+OK\r\n` | 同 | 状态回复 |
| 错误 | `-ERR ...\r\n` | 同 | 首字节即错误类别 |
| 整数 | `:1000\r\n` | 同 | |
| Bulk string | `$5\r\nhello\r\n` | 同 | `$-1` 表示 null |
| Array | `*2\r\n...` | 同 | `*-1` 表示 null |
| Null | `$-1` / `*-1` | `_\r\n` | RESP3 有了独立 null |
| Double | 退化成 bulk | `,3.14\r\n` | 不再需要客户端二次解析 |
| Boolean | 退化成 `:0` / `:1` | `#t\r\n` / `#f\r\n` | |
| Big number | 退化成 bulk | `(3492890328409238509324850943850943825024385\r\n` | 超出 int64 |
| Verbatim string | 无 | `=15\r\ntxt:...\r\n` | 自带格式提示（`txt:` / `mkd:`） |
| Map | **扁平化成 array** | `%2\r\n` | 键值对个数而非元素个数 |
| Set | **扁平化成 array** | `~2\r\n` | 无序语义显式化 |
| Push | 无（走 Pub/Sub 旁路） | `>3\r\n` | 与请求回复共用连接 |
| Attribute | 无 | `\|1\r\n` | 附在回复前的元信息 |

降级不是文档约定，而是代码里写死的：`setDeferredMapLen` 在 RESP2 下把长度乘二改成 array，`setDeferredSetLen` 直接换成 array 头：

```c
void setDeferredMapLen(client *c, void *node, long length) {
    int prefix = c->resp == 2 ? '*' : '%';
    if (c->resp == 2) length *= 2;
    setDeferredAggregateLen(c,node,length,prefix);
}

void setDeferredSetLen(client *c, void *node, long length) {
    int prefix = c->resp == 2 ? '*' : '~';
    setDeferredAggregateLen(c,node,length,prefix);
}

void setDeferredAttributeLen(client *c, void *node, long length) {
    serverAssert(c->resp >= 3);
    setDeferredAggregateLen(c,node,length,'|');
}

void setDeferredPushLen(client *c, void *node, long length) {
    serverAssert(c->resp >= 3);
    setDeferredAggregateLen(c,node,length,'>');
}
```

后两个函数的 `serverAssert(c->resp >= 3)` 是硬约束：**attribute 与 push 只能在 RESP3 上出现**。所以任何"给 RESP2 客户端发 push"的代码路径都必须自己降级，客户端缓存就是这么处理的（见下文）。

常见的长度头（`*2`、`%3`、`~4`）有共享对象缓存，避免每次 `snprintf`：

```c
    /* Things like *2\r\n, %3\r\n or ~4\r\n are emitted very often by the protocol
     * so we have a few shared objects to use if the integer is small
     * like it is most of the times. */
    const size_t hdr_len = OBJ_SHARED_HDR_STRLEN(length);
    const int opt_hdr = length < OBJ_SHARED_BULKHDR_LEN;
    if (prefix == '*' && opt_hdr) {
        setDeferredReply(c, node, shared.mbulkhdr[length]->ptr, hdr_len);
        return;
    }
    if (prefix == '%' && opt_hdr) {
        setDeferredReply(c, node, shared.maphdr[length]->ptr, hdr_len);
        return;
    }
```

## Handshake

`HELLO`（6.0 起）一次做完三件事：选协议版本、认证、给连接命名。

```
HELLO [protover [AUTH username password] [SETNAME clientname]]
```

- 不带参数时返回当前连接的协议版本、`id`、`mode`、`role`、`modules` 等信息。
- `protover` 只接受 2 或 3，其他值返回 `NOPROTO`。
- `AUTH` 内联在握手里，省一次往返；等价于先 `AUTH` 再 `HELLO`。
- `SETNAME` 等价于 `CLIENT SETNAME`。

连上之后还可以 `RESET` 把连接状态清干净（协议版本、认证身份、订阅、`MULTI`、`WATCH`、tracking 全部回默认），前提是普通客户端：

```c
void resetCommand(client *c) {
    uint64_t flags = c->flags;
    if (flags & CLIENT_MONITOR) flags &= ~(CLIENT_MONITOR|CLIENT_SLAVE);

    if (flags & (CLIENT_SLAVE|CLIENT_MASTER|CLIENT_MODULE)) {
        addReplyError(c,"can only reset normal client connections");
        return;
    }

    clearClientConnectionState(c);
    addReplyStatus(c,"RESET");
}
```

连接池里"借出前先 `RESET`"就是这个函数的用途；反过来，`replica`/`master`/`module` 连接不允许被重置，避免把复制流掐断。

**inline 命令**是没有 `*` 头的裸文本行（`PING\r\n`），方便 telnet 手敲。上限 `PROTO_INLINE_MAX_SIZE` 为 64 KB，超过直接断连；正常客户端请一律用 multibulk。bulk 参数的上限由 `proto-max-bulk-len` 控制，默认 512 MB，可调到 `LONG_MAX`，最小值 1 MB：

```c
createLongLongConfig("proto-max-bulk-len", NULL, DEBUG_CONFIG | MODIFIABLE_CONFIG, 1024*1024, LONG_MAX, server.proto_max_bulk_len, 512ll*1024*1024, MEMORY_CONFIG, NULL, NULL), /* Bulk request max size */
```

这条配置也是**安全边界**：客户端把一个超大 bulk 声明出来、却慢慢发数据，服务端会按声明长度预分配查询缓冲，所以公网暴露时通常调小而不是调大。

## Client-Side Caching

RESP3 之前，服务端没法在"这条请求的回复"之外主动说话；Pub/Sub 是唯一旁路。客户端缓存（client-side caching）需要的恰恰是这种"异步告知"：客户端把读到的值缓存在本地，服务端在 key 变更时通知它作废。

三张表撑起这套机制：

| 结构 | 键 | 值 | 用途 |
| :-- | :-- | :-- | :-- |
| `TrackingTable` | key 名 | 关心该 key 的 client id 列表 | 默认模式（按 key 追踪） |
| `PrefixTable` | prefix | `bcastState`（本周期被改的 key + 订阅该 prefix 的 client） | BCAST 模式 |
| 每个 client 的 `client_tracking_prefixes` | prefix | — | 该连接已订阅的前缀 |

开启追踪时三张表按需创建：

```c
void enableTracking(client *c, uint64_t redirect_to, uint64_t options, robj **prefix, size_t numprefix) {
    if (!(c->flags & CLIENT_TRACKING)) server.tracking_clients++;
    c->flags |= CLIENT_TRACKING;
    c->flags &= ~(CLIENT_TRACKING_BROKEN_REDIR|CLIENT_TRACKING_BCAST|
                  CLIENT_TRACKING_OPTIN|CLIENT_TRACKING_OPTOUT|
                  CLIENT_TRACKING_NOLOOP);
    c->client_tracking_redirection = redirect_to;

    /* This may be the first client we ever enable. Create the tracking
     * table if it does not exist. */
    if (TrackingTable == NULL) {
        TrackingTable = raxNew();
        PrefixTable = raxNew();
```

几个模式位的含义（`server.h`）：

```c
#define CLIENT_TRACKING (1ULL<<31) /* Client enabled keys tracking in order to
                                   perform client side caching. */
#define CLIENT_TRACKING_BROKEN_REDIR (1ULL<<32) /* Target client is invalid. */
#define CLIENT_TRACKING_BCAST (1ULL<<33) /* Tracking in BCAST mode. */
#define CLIENT_TRACKING_OPTIN  (1ULL<<34)  /* Tracking in opt-in mode. */
#define CLIENT_TRACKING_OPTOUT (1ULL<<35) /* Tracking in opt-out mode. */
#define CLIENT_TRACKING_CACHING (1ULL<<36) /* CACHING yes/no was given,
                                              depending on optin/optout mode. */
#define CLIENT_TRACKING_NOLOOP (1ULL<<37) /* Don't send invalidation messages
                                             about writes performed by myself.*/
```

`CLIENT TRACKING` 的完整语法：

```
CLIENT TRACKING <ON|OFF> [REDIRECT client-id] [PREFIX p ...] [BCAST] [OPTIN] [OPTOUT] [NOLOOP]
```

| 选项 | 语义 | 什么时候用 |
| :-- | :-- | :-- |
| 默认（都不写） | 读过的 key 自动进表 | 常规"读多写少"缓存 |
| `OPTIN` | 只有 `CLIENT CACHING YES` 之后的那条命令才追踪 | 偶尔读、不想污染表 |
| `OPTOUT` | 默认追踪，`CLIENT CACHING NO` 可单次豁免 | 大量读、少量例外 |
| `BCAST` | 不记具体 key，只按 `PREFIX` 广播 | 客户端明确知道自己的 key 空间 |
| `NOLOOP` | 自己写的 key 不通知自己 | 单连接既读又写，避免自打脸 |
| `REDIRECT id` | 失效消息发给另一个连接 | 连接池里"查询连接"与"收通知连接"分离 |

失效消息的构造在 `sendTrackingMessage()`，核心分支只有两种：

```c
    if (c->resp > 2) {
        addReplyPushLen(c,2);
        addReplyBulkCBuffer(c,"invalidate",10);
    } else if (using_redirection && c->flags & CLIENT_PUBSUB) {
        /* We use a static object to speedup things, however we assume
         * that addReplyPubsubMessage() will not take a reference. */
        addReplyPubsubMessage(c,TrackingChannelName,NULL,shared.messagebulk);
    } else {
        /* If are here, the client is not using RESP3, nor is
         * redirecting to another client. We can't send anything to
         * it since RESP2 does not support push messages in the same
         * connection. */
        if (!(old_flags & CLIENT_PUSHING)) c->flags &= ~CLIENT_PUSHING;
        goto done;
    }
```

三条路对应三种客户端：

1. **RESP3 直连**：`>2\r\n$10\r\ninvalidate\r\n*1\r\n$3\r\nfoo\r\n`，push 与普通回复共用一个连接，客户端按类型分流。
2. **RESP2 + REDIRECT**：只能把它变成 Pub/Sub 消息，投递到固定频道 `__redis__:invalidate`。所以被重定向的那条连接必须处于订阅状态，否则消息无处可发。
3. **RESP2 且没重定向**：什么也发不了，直接放弃——这就是"客户端缓存必须 RESP3 或重定向"的代码依据。

重定向目标消失时不是静默失败，而是给源连接发一条专门的 push：

```c
        if (!redir) {
            c->flags |= CLIENT_TRACKING_BROKEN_REDIR;
            /* We need to signal to the original connection that we
             * are unable to send invalidation messages to the redirected
             * connection, because the client no longer exist. */
            if (c->resp > 2) {
                addReplyPushLen(c,2);
                addReplyBulkCBuffer(c,"tracking-redir-broken",21);
                addReplyLongLong(c,c->client_tracking_redirection);
            }
```

客户端收到 `tracking-redir-broken` 就应当停止信任本地缓存，否则会一直读旧值。

BCAST 模式的记账方式不同：写命令先把 key 塞进对应 prefix 的 `bcastState.keys`，等到事件循环回到 `beforeSleep` 再统一发，避免一次 `MSET` 触发上万条推送：

```c
void trackingRememberKeyToBroadcast(client *c, char *keyname, size_t keylen) {
    raxIterator ri;
    raxStart(&ri,PrefixTable);
    raxSeek(&ri,"^",NULL,0);
    while(raxNext(&ri)) {
        if (ri.key_len > keylen) continue;
        if (ri.key_len != 0 && memcmp(ri.key,keyname,ri.key_len) != 0)
            continue;
        bcastState *bs = ri.data;
        /* We insert the client pointer as associated value in the radix
         * tree. This way we know who was the client that did the last
         * change to the key, and can avoid sending the notification in the
         * case the client is in NOLOOP mode. */
        raxInsert(bs->keys,(unsigned char*)keyname,keylen,c,NULL);
    }
    raxStop(&ri);
}
```

注意 `raxInsert(..., c, NULL)` 存的是**最后修改该 key 的 client**，`NOLOOP` 就靠这个值判断"是不是我自己写的"。

内存侧有硬上限 `tracking-table-max-keys`，默认 100 万：

```c
createSizeTConfig("tracking-table-max-keys", NULL, MODIFIABLE_CONFIG, 0, LONG_MAX, server.tracking_table_max_keys, 1000000, INTEGER_CONFIG, NULL, NULL), /* Default: 1 million keys max. */
```

超限后新 key 不再进表（旧条目保留），客户端会"少收到"失效通知——这类问题不会报错，只会表现为缓存陈旧，是本机制最难排查的失效模式。排查入口是 `CLIENT TRACKINGINFO`（看 `flags`、`redirect`、`prefixes`）与 `INFO clients` 的 `tracking_clients`。

![RESP2 / RESP3 与客户端缓存的失效推送](img/resp-tracking.svg)

图读法：上半张是两版协议的表达力对照，箭头标出 RESP2 的三种降级；下半张是失效消息的三条出口——RESP3 走 push、RESP2 走 `__redis__:invalidate` 频道、都没有就丢弃。

## Practical Notes

| 场景 | 结论 |
| :-- | :-- |
| 自研客户端 | 先 `HELLO 3`，再按类型分派；map/set 在 RESP2 下要自己还原成 k-v |
| 用 RESP3 但走代理 | 代理必须能解析 `>` push 与 `\|` attribute，否则会被当成"多余的回复"错位 |
| 客户端缓存 | 只对"能容忍短暂陈旧"的读用；写路径必须能在收到失效后立即清缓存 |
| 公网暴露 | `proto-max-bulk-len` 调小、inline 命令在网关层直接拒绝 |
| 连接复用 | 借出前 `RESET`，但不要把复制/模块连接混进业务池 |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [command](/docs/CS/DB/Redis/command.md)
- [Cache](/docs/CS/DB/Redis/Cache.md)
- [Jedis](/docs/CS/DB/Redis/Jedis.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)
- [acl](/docs/CS/DB/Redis/acl.md)

## References

1. [Redis protocol specification](https://redis.io/docs/latest/develop/reference/protocol-spec/)
2. [Client-side caching](https://redis.io/docs/latest/develop/clients/client-side-caching/)
3. [redis/src/tracking.c](https://github.com/redis/redis/blob/8.12.2/src/tracking.c)
