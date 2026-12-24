## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**（`notify.c`）。本页讲 keyspace notification：**位图配置**的每个字母、两类主通道与四类子键通道的命名与负载、模块旁路、以及它为什么默认关闭。
> 过期机制本身见 [Expire.md](/docs/CS/DB/Redis/Expire.md)；Pub/Sub 的订阅语义见 [PubSub.md](/docs/CS/DB/Redis/PubSub.md)；事件位与 `NOTIFY_BITMAP` 的编码背景见 [bitmap.md](/docs/CS/DB/Redis/struct/bitmap.md)。

keyspace notification 不是一个独立子系统，它就是**在写命令的关键节点上，往 Pub/Sub 里塞一条消息**。所以它有三个必须记住的性质：

1. **默认关闭**（`notify-keyspace-events ""`），因为每条通知都是一次频道查找 + 消息构造，写吞吐会掉。
2. **不持久、不重投**：订阅端掉线就丢，和 Pub/Sub 一样。
3. **按位图勾选**：一个字母代表一类事件，`A` 是"常用全集"，但**不包含** `m`/`n`/`o`/`c`/`r` 这几类。

## Flags Bitmap

`server.h` 里是 1 位一类事件，`notify.c` 的 `keyspaceEventsStringToFlags()` 是字母到位的翻译表：

| 字母 | 宏 | 含义 |
| :-- | :-- | :-- |
| `K` | `NOTIFY_KEYSPACE` | 开 `__keyspace@<db>__:<key>` 通道 |
| `E` | `NOTIFY_KEYEVENT` | 开 `__keyevent@<db>__:<event>` 通道 |
| `g` | `NOTIFY_GENERIC` | 通用命令（`DEL`/`EXPIRE`/`RENAME`…） |
| `$` | `NOTIFY_STRING` | string |
| `l` | `NOTIFY_LIST` | list |
| `s` | `NOTIFY_SET` | set |
| `h` | `NOTIFY_HASH` | hash |
| `z` | `NOTIFY_ZSET` | zset |
| `x` | `NOTIFY_EXPIRED` | 过期删除 |
| `e` | `NOTIFY_EVICTED` | 淘汰删除 |
| `t` | `NOTIFY_STREAM` | stream |
| `d` | `NOTIFY_MODULE` | 模块自定义事件 |
| `b` | `NOTIFY_BITMAP` | bitmap（8.12 加入 `A`） |
| `a` | `NOTIFY_ARRAY` | array 类型 |
| `m` | `NOTIFY_KEY_MISS` | 访问了不存在的 key |
| `n` | `NOTIFY_NEW` | 新键产生 |
| `o` | `NOTIFY_OVERWRITTEN` | 键被覆盖 |
| `c` | `NOTIFY_TYPE_CHANGED` | 键类型变化 |
| `r` | `NOTIFY_RATE_LIMIT` | 限流事件（`ENABLE_GCRA` 编译才有） |
| `S` `T` `I` `V` | `NOTIFY_SUBKEY*` | 成员级事件的四种通道 |

`A` 的组成写死在宏里，值得背下来它**排除**了什么：

```c
#define NOTIFY_ALL (NOTIFY_GENERIC | NOTIFY_STRING | NOTIFY_LIST | NOTIFY_SET | NOTIFY_HASH | NOTIFY_ZSET | NOTIFY_EXPIRED | NOTIFY_EVICTED | NOTIFY_STREAM | NOTIFY_MODULE | NOTIFY_BITMAP | NOTIFY_ARRAY) /* A flag */
```

`NOTIFY_KEY_MISS` / `NOTIFY_NEW` / `NOTIFY_OVERWRITTEN` / `NOTIFY_TYPE_CHANGED` / `NOTIFY_RATE_LIMIT` 都在 `A` 之外。前三类是 7.x 之后新增的"键生命周期"事件，量比普通写事件大得多——`m` 在缓存穿透场景下几乎等于把每次未命中都广播一遍——所以故意不并进 `A`，要用必须显式写字母。

`r` 那一位还套了 `#ifdef ENABLE_GCRA`：没开这个编译开关时写 `r` 会直接被判为非法字母（`default: return -1;`），`CONFIG SET` 报错。

## Main Channels

一条事件最多产生两条消息，取决于 `K` 与 `E` 哪位被打开：

```c
    /* __keyspace@<db>__:<key> <event> notifications. */
    if (server.notify_keyspace_events & NOTIFY_KEYSPACE) {
        chan = sdsnewlen("__keyspace@",11);
        chan = sdscatlen(chan, buf, len);
        chan = sdscatlen(chan, "__:", 3);
        chan = sdscatsds(chan, key->ptr);
        chanobj = createObject(OBJ_STRING, chan);
        pubsubPublishMessage(chanobj, eventobj, 0);
        decrRefCount(chanobj);
    }

    /* __keyevent@<db>__:<event> <key> notifications. */
    if (server.notify_keyspace_events & NOTIFY_KEYEVENT) {
        chan = sdsnewlen("__keyevent@",11);
        chan = sdscatlen(chan, buf, len);
        chan = sdscatlen(chan, "__:", 3);
        chan = sdscatsds(chan, eventobj->ptr);
        chanobj = createObject(OBJ_STRING, chan);
        pubsubPublishMessage(chanobj, key, 0);
        decrRefCount(chanobj);
    }
```

| 通道 | 频道名 | 消息体 | 适合 |
| :-- | :-- | :-- | :-- |
| 键视角（`K`） | `__keyspace@0__:user:42` | 事件名，如 `expired`、`hset` | 只关心某几个 key |
| 事件视角（`E`） | `__keyevent@0__:expired` | key 名 | 只关心某类事件 |

两者是**同一事件的两个投影**，同时开 `KE` 会收到两条消息。生产中一般是"要么 `K` 要么 `E`"，按 key 订阅用 `K`（pattern 订阅 `__keyspace@0__:user:*`），按事件类型做统计或联动用 `E`。

## Subkey Channels

成员级 TTL、以及 `SADDEX` 这类"按成员写"的命令，需要告诉订阅方"哪个 key 的哪个成员变了"。8.x 为此加了四条通道，负载格式在 `notify.c` 头部注释里：

```
 * For subkey notifications (4 channel types):
 * - __subkeyspace@<db>__:<key>                  payload: <event>|<subkeys>
 * - __subkeyevent@<db>__:<event>                payload: <key_len>:<key>|<subkeys>
 * - __subkeyspaceitem@<db>__:<key>\n<subkey>    payload: <event>
 * - __subkeyspaceevent@<db>__:<event>|<key>     payload: <subkeys>
 *
 * Where <subkeys> is in length-prefixed format: <len>:<subkey>[,<len>:<subkey>...]
 * Example: 3:foo,5:hello
```

四个字母 `S`/`T`/`I`/`V` 与四条通道一一对应：

| 字母 | 通道 | 粒度 |
| :-- | :-- | :-- |
| `S` | `__subkeyspace@0__:<key>` | 一个 key 下的成员变更，可以批量 |
| `T` | `__subkeyevent@0__:<event>` | 按事件类型看成员变更 |
| `I` | `__subkeyspaceitem@0__:<key>\n<subkey>` | 单个成员一条，频道里带成员名 |
| `V` | `__subkeyspaceevent@0__:<event>\|<key>` | 单个成员一条，按事件+key |

**负载不是原始成员名，而是长度前缀**（`3:foo,5:hello`）。这样成员名里含逗号、冒号、换行都不会破坏解析——这点和 `CLUSTER NODES` 的字段编码是同一套思路。

`S` 那一支还有个防御：事件名里若含 `|` 就跳过，否则负载里"事件|成员"的切分会歧义：

```c
        /* __subkeyspace@<db>__:<key> <event>|<len>:<subkey>[,...] notifications.
         * Skip if the event contains '|' to avoid parsing ambiguity since '|'
         * is used as a separator between event and subkeys in the payload. */
        if (server.notify_keyspace_events & NOTIFY_SUBKEYSPACE && !strchr(event, '|')) {
```

## Early Returns

`notifyKeyspaceEventImpl()` 里有两处短路，直接决定这套机制的**开销上限**：

```c
    /* If any modules are interested in events, notify the module system now.
     * This bypasses the notifications configuration, but the module engine
     * will only call event subscribers if the event type matches the types
     * they are interested in. Subkeys are passed through so that subscribers
     * with a subkey callback receive them. */
    moduleNotifyKeyspaceEvent(type, event, key, dbid, subkeys, count);

    /* If notifications for this class of events are off, return ASAP. */
    if (!(server.notify_keyspace_events & type)) return;

    /* If there are no Pub/Sub subscribers (neither pattern nor channel),
     * skip the remaining notification work since nobody would receive it. */
    if (dictSize(server.pubsub_patterns) == 0 && kvstoreSize(server.pubsub_channels) == 0)
        return;
```

三条结论：

1. **模块事件先于位图检查**。`moduleNotifyKeyspaceEvent` 不看 `notify-keyspace-events`，模块订了就能收到——这是模块开发者最常踩的"为什么我没开配置也能收到事件"。
2. 位图没开对应类，直接返回，代价是一次按位与。
3. **没有任何 Pub/Sub 订阅者时直接跳过**，连频道名都不拼。这一条很关键：不开通知且没人订阅时，开销接近零；一旦有人订阅，每条写命令都要拼字符串、做频道查找。

## Cost and Trade-offs

| 现象 | 原因 |
| :-- | :-- |
| 开了 `KEA` 后写吞吐下降 | 每条写命令一次 `pubsubPublishMessage`，含 pattern 匹配；降幅随订阅者与 pattern 数量放大 |
| 订阅端积压 | 通知走的是客户端输出缓冲，慢消费者会撑 `client-output-buffer-limit pubsub` |
| 收到重复 `expired` | 主从各自触发（副本侧由主库 `DEL` 触发）；只应在一处消费 |
| 成员级事件丢了 | 只配了 `K`/`E`，没配 `S`/`T`/`I`/`V`；成员级要走子键通道 |

实践口径：

- **按 key 精确订阅**用 `K` + pattern，别开 `E`；按类型统计用 `E` + 具体类型字母。
- **别用通知做可靠投递**，它是"尽力而为"的旁路；要可靠就把事件写进 Stream（见 [struct/Stream.md](/docs/CS/DB/Redis/struct/Stream.md)）。
- **成员级事件按需开**：`S`/`T` 是批量投影，`I`/`V` 是逐成员投影，后者在高频写场景会产生消息风暴。
- **`m`（key miss）只在排查穿透时临时开**，它的量等于"所有未命中读"。

![事件位图与通道投影](img/notify-channels.svg)

图读法：一次写操作先过模块回调（不看配置），再过位图闸门（`K`/`E` 决定投影），最后按 `S`/`T`/`I`/`V` 决定是否再发子键通道；任一层没开就提前返回。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [PubSub](/docs/CS/DB/Redis/PubSub.md)
- [Expire](/docs/CS/DB/Redis/Expire.md)
- [struct/Stream](/docs/CS/DB/Redis/struct/Stream.md)
- [module](/docs/CS/DB/Redis/module.md)

## References

1. [Keyspace notifications](https://redis.io/docs/latest/develop/use/keyspace-notifications/)
2. [redis/src/notify.c](https://github.com/redis/redis/blob/8.12.2/src/notify.c)
