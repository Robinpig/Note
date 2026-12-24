## Introduction

> 版本基线：Redis 8.12.2。本文只讲 Pub/Sub 的使用语义与投递路径；Streams 的数据结构实现见 [Stream](/docs/CS/DB/Redis/struct/Stream.md)，把 Redis 当队列的模式对照见 [MQ](/docs/CS/DB/Redis/MQ.md)。

[SUBSCRIBE](https://redis.io/commands/subscribe)、[UNSUBSCRIBE](https://redis.io/commands/unsubscribe) 与 [PUBLISH](https://redis.io/commands/publish) 实现了 [发布/订阅（Publish/Subscribe）](http://en.wikipedia.org/wiki/Publish/subscribe) 消息范式：发送者（publisher）并不针对特定接收者（subscriber）发送消息，而是按频道（channel）分类发布；订阅者只接收自己感兴趣的频道消息，双方彼此解耦，从而得到更好的可扩展性与更动态的网络拓扑。

Pub/Sub 即发即弃、不持久化，离线订阅者会永久丢失消息，更适合"在线推送、丢一两条无妨"的场景（实时通知、行情广播、配置热更新等）。若需要持久化、ACK 与重投，应改用 [Streams（Redis 作为 MQ）](/docs/CS/DB/Redis/MQ.md)。

![Pub/Sub 的投递路径](img/pubsub-fanout.svg)

## Data Model

Pub/Sub 不碰 key 空间。它自己维护两组通道表，外加一张模式表，都挂在 `server` 全局结构上：

| 表 | 键 | 值 | 服务于 |
|---|---|---|---|
| `server.pubsub_channels` | 频道名 | `dict<client>` | `PUBLISH` / `SUBSCRIBE` |
| `server.pubsubshard_channels` | `slot` → 频道名 → `dict<client>` | 同左 | `SPUBLISH` / `SSUBSCRIBE` |
| `server.pubsub_patterns` | 模式串 | `dict<client>` | `PSUBSCRIBE` |

普通表与分片表在代码里由同一个 `pubsubtype` 参数化，两套命令族、两套回复名全靠这一个结构体的字段区分（`src/pubsub.c`）：

```c
pubsubtype pubSubType = {
    .shard = 0,
    .clientPubSubChannels = getClientPubSubChannels,
    .subscriptionCount = clientSubscriptionsCount,
    .serverPubSubChannels = &server.pubsub_channels,
    .subscribeMsg = &shared.subscribebulk,
    .unsubscribeMsg = &shared.unsubscribebulk,
    .messageBulk = &shared.messagebulk,
};

pubsubtype pubSubShardType = {
    .shard = 1,
    .clientPubSubChannels = getClientPubSubShardChannels,
    .subscriptionCount = clientShardSubscriptionsCount,
    .serverPubSubChannels = &server.pubsubshard_channels,
    .subscribeMsg = &shared.ssubscribebulk,
    .unsubscribeMsg = &shared.sunsubscribebulk,
    .messageBulk = &shared.smessagebulk,
};
```

于是 `pubsubSubscribeChannel(c, ch, pubSubType)` 与 `pubsubSubscribeChannel(c, ch, pubSubShardType)` 是同一个函数，差别只在写哪张表、回 `subscribe` 还是 `ssubscribe`。

### Database & Scoping

Pub/Sub 与 key space 完全无关，它在任何层面都不与 key 空间互相干扰，包括逻辑数据库编号（db number）。

在 db 10 上发布的消息，db 1 上的订阅者同样能收到。

如果确实需要隔离（如区分 test / staging / production 环境），只能在频道名上加前缀。

## Subscribe and Unsubscribe

订阅是纯内存操作：在表里为本连接建条目、把连接塞进对应 `dict<client>`，然后回一帧确认，第三元素是这条连接当前的**该族订阅总数**。

实测（RESP2）：

```
SUBSCRIBE news
*3
$9 subscribe
$4 news
:1
```

一次订阅多个频道时，回复按频道逐条发出，计数递增。`UNSUBSCRIBE` 不带参数表示退订全部普通频道，`SUNSUBSCRIBE` 同理作用于分片表。

订阅数归零时才退出订阅态：`markClientAsPubSub()` 在订阅时置 `CLIENT_PUBSUB`，`unmarkClientAsPubSub()` 在计数归零时清掉。这个标志直接决定连接还能执行哪些命令，见 [Client State and Limits](#client-state-and-limits)。

`RESET` 会清空该连接的全部订阅（普通、模式、分片三种计数一起归零）并退出订阅态，是从订阅态回到普通连接最干净的出口。用 `CLIENT INFO` 可以逐个核对，字段是 `sub=` / `psub=` / `ssub=`：

```
CLIENT INFO  → ... sub=1 psub=0 ssub=1 ...
RESET        → +RESET
CLIENT INFO  → ... sub=0 psub=0 ssub=0 ...
```

## Pattern Matching

`PSUBSCRIBE` 收的是 glob 模式（`*`、`?`、`[...]`），发布时对每个注册的模式跑一次 `stringmatchlen`，命中就给该模式下的所有客户端发一帧 `pmessage`。

模式匹配发生在直接订阅之外，属于**额外叠加**：同一条连接既 `SUBSCRIBE dup` 又 `PSUBSCRIBE du*` 时，`PUBLISH dup x` 返回 `2`，这条连接先后收到两帧：

```
*3 $7 message  $3 dup $1 x
*4 $8 pmessage $3 du* $3 dup $1 x
```

由此得到两个容易踩的口径：

- **`PUBLISH` 的返回值是"投递次数"，不是"客户端数"**。上面的例子里只有 1 个订阅者，却返回 2。
- **`PUBSUB NUMSUB` 不计模式订阅**。同一时刻 `PUBSUB NUMSUB dup` 返回 `1`，而 `PUBSUB NUMPAT` 返回 `1`——后者是**不同模式的数量**：两个客户端都 `PSUBSCRIBE p*` 时它仍是 `1`（实测），既不是订阅者数，也不是"客户端-模式对"的总数。

模式表是全局的、线性扫描的：模式越多，每次 `PUBLISH` 的匹配开销越大。把模式写窄，别用 `PSUBSCRIBE *` 接全量广播。

## Sharded PubSub

`SSUBSCRIBE` / `SPUBLISH` 是集群版的 Pub/Sub。它按频道名的 hash slot 把"谁能收到"缩小到一个 shard，避免普通频道那种"广播到全集群每个节点"的开销。

关键在于：**服务端不做 slot 校验，也不做 `MOVED` 重定向**。`SSUBSCRIBE` 与 `SPUBLISH` 的命令定义里，频道参数是 `NOT_KEY`（`src/commands/ssubscribe.json`、`spublish.json`），所以 cluster 的重定向逻辑对它们完全不起作用。路由责任在客户端：先用 `CLUSTER SLOTS` / `CLUSTER KEYSLOT <channel>` 定位到该 slot 的节点，再连过去订阅。

发布侧的动作也只是"发给本 shard"，不是"发给 slot owner"（`src/cluster_legacy.c`）：

```c
    list *nodes_for_slot = clusterGetNodesInMyShard(server.cluster->myself);
```

`clusterGetNodesInMyShard()` 取的是**发布者自己所在 shard** 的全部节点（主节点与它的副本），消息以 `PUBLISHSHARD` 类型逐点发出。所以：

- 发布者若连错了节点（频道不属于本 shard），消息照样发出去，只是那个 shard 上的订阅者根本不该收到它——**而且不会有任何报错**。
- 订阅者若连错节点，`SSUBSCRIBE` 一样成功返回，之后永久收不到消息。
- 主从切换后 shard 成员变化，客户端需要重新拉拓扑，否则仍在向旧节点发布。

频道名里的 hashtag 照常生效：`SPUBLISH {user1000}.news` 落在 `user1000` 的 slot 上，与该用户的 key 同槽，方便按用户维度做本地化，也让"按用户订阅"的客户端路由和普通 key 查询走同一套拓扑。

分片频道与普通频道是**两套命名空间，互不可见**。实测：`SSUBSCRIBE s1` 之后 `SPUBLISH s1 y` 返回 `1`；而另一个连接 `PUBLISH s1 z` 返回 `0`（没人订阅普通频道 `s1`）。反过来先在普通表订阅 `s1`，`SPUBLISH` 也投不到。

返回值也受这个语义约束：`SPUBLISH` 统计的只有**本节点**的命中数，`spublish.json` 的 reply schema 写得很明确——集群里只有与发布者连同一节点的客户端才计入。

分片频道**忽略模式订阅**。源码里 `pubsubPublishMessageInternal()` 查完分片表就直接返回（`src/pubsub.c`）：

```c
    if (type.shard) {
        /* Shard pubsub ignores patterns. */
        return receivers;
    }
```

所以要按模式收分片频道做不到，只能在客户端按前缀拆成多个 `SSUBSCRIBE`。

`PUBSUB` 的子命令按表分工：`CHANNELS` / `NUMSUB` / `NUMPAT` 看普通表与模式表；`SHARDCHANNELS` / `SHARDNUMSUB` 看分片表。

## Delivery and Protocol

投递路径很短：查表 → 对每个命中客户端写帧 → 计数。没有回写确认，帧写进 output buffer 就算完成。

RESP2 与 RESP3 的帧类型不同，这是 8.x 里 Pub/Sub 最容易出错的地方。`addReplyPubsubMessage()` 的做法（`src/pubsub.c`）：

```c
void addReplyPubsubMessage(client *c, robj *channel, robj *msg, robj *message_bulk) {
    uint64_t old_flags = c->flags;
    c->flags |= CLIENT_PUSHING;
    if (c->resp == 2)
        addReply(c,shared.mbulkhdr[3]);
    else
        addReplyPushLen(c,3);
    addReply(c,message_bulk);
    addReplyBulk(c,channel);
```

| 场景 | 帧头 | 元素 |
|---|---|---|
| RESP2 `message` | `*3` 数组 | `message` / 频道 / 载荷 |
| RESP2 `pmessage` | `*4` 数组 | `pmessage` / 模式 / 频道 / 载荷 |
| RESP2 `smessage` | `*3` 数组 | `smessage` / 频道 / 载荷 |
| RESP3 三种 | `>3` / `>4` push 类型 | 同上 |

RESP3 用 push 类型而非数组，表示"推送可以穿插在任意普通回复之间"——同一条连接既能订阅、又能正常发命令，客户端靠帧类型区分"这是推送"还是"这是我刚才那条命令的回复"。

## Client State and Limits

RESP2 的连接一旦进入订阅态，服务端在 `processCommand()` 入口就把绝大多数命令挡掉（`src/server.c`）：

```c
    /* Only allow a subset of commands in the context of Pub/Sub if the
     * connection is in RESP2 mode. With RESP3 there are no limits. */
    if ((c->flags & CLIENT_PUBSUB && c->resp == 2) &&
        c->cmd->proc != pingCommand &&
        c->cmd->proc != subscribeCommand &&
        c->cmd->proc != ssubscribeCommand &&
        c->cmd->proc != unsubscribeCommand &&
        c->cmd->proc != sunsubscribeCommand &&
        c->cmd->proc != psubscribeCommand &&
        c->cmd->proc != punsubscribeCommand &&
        c->cmd->proc != quitCommand &&
        c->cmd->proc != resetCommand) {
        rejectCommandFormat(c,
            "Can't execute '%s': only (P|S)SUBSCRIBE / "
            "(P|S)UNSUBSCRIBE / PING / QUIT / RESET are allowed in this context",
            c->cmd->fullname);
```

实测两版协议的分歧：

- RESP2 订阅态发 `GET k` → `-ERR Can't execute 'get': only (P|S)SUBSCRIBE / (P|S)UNSUBSCRIBE / PING / QUIT / RESET are allowed in this context`
- RESP3 订阅态发 `GET k` → 正常返回 `_\r\n`（null），毫无阻拦

另外两处细节：

- RESP2 订阅态下的 `PING` 不是普通 `+PONG`，而是 `*2 $4 pong $0` 的两元素数组，靠这个形状与消息帧区分。
- 带 `CLIENT_DENY_BLOCKING` 的连接不能订阅：`MULTI` 内的 `SUBSCRIBE` 因历史兼容被另行放行，脚本（`EVAL`）里调用则报 `SUBSCRIBE isn't allowed for a DENY BLOCKING client`。

订阅连接的内存风险集中在 output buffer：发布速度快于订阅者消费速度时，帧在服务端堆积，超限就断连。默认额度：

```
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit slave  268435456 67108864 60
client-output-buffer-limit pubsub 33554432 8388608 60
```

订阅连接单独一档：硬限 32MB、软限 8MB/60s。超限的处理是**关掉订阅连接**，堆积的帧全部丢弃——服务端不为慢消费者保留消息，也不会回头补发。

## Replication and Cluster

非集群模式下，`PUBLISH` / `SPUBLISH` 在本地投递完之后立刻把命令复制给副本（`forceCommandPropagation(c, PROPAGATE_REPL)`），所以挂在副本上的订阅者也能收到主节点的消息（`src/pubsub.c`）：

```c
    int receivers = pubsubPublishMessageAndPropagateToCluster(c->argv[1],c->argv[2],0);
    if (!server.cluster_enabled)
        forceCommandPropagation(c,PROPAGATE_REPL);
    addReplyLongLong(c,receivers);
```

注意返回的 `receivers` 只统计**本节点**的命中数，副本上的订阅者不计入。

集群模式下不发复制流，改走 cluster bus（`clusterPropagatePublish`）：

- 普通频道：消息广播到集群所有节点，每个节点在自己本地表里找订阅者，命中才写帧。这就是普通 Pub/Sub 在集群里"一条消息放大到 N 个节点"的由来。
- 分片频道：只发给**发布者所在 shard** 的其它节点（主与副本）。服务端不校验频道与 slot 是否匹配，路由完全依赖客户端先按 slot 连对节点。这也是 `SSUBSCRIBE` 被引入的原因——给广播找一条可水平扩展的替代路径。

另外，`PUBLISH` 在 sentinel 模式下会被 `sentinelPublishCommand()` 接管，语义与数据节点不同，别在 sentinel 上做业务广播。

## Access Control

频道也受 ACL 管辖，语法是 `&<pattern>`（glob，语义同 `PSUBSCRIBE` 的模式），配套别名 `allchannels`（=`&*`）与 `resetchannels`。

`acl-pubsub-default` 决定新建用户默认能碰哪些频道，默认值是 `resetchannels`——即**默认一个频道都不许**。实测：

```
> CONFIG GET acl-pubsub-default
1) "acl-pubsub-default"
2) "resetchannels"
```

所以给业务账号开 Pub/Sub 时必须显式写 `&news.*` 这类规则，否则 `SUBSCRIBE` / `PUBLISH` 都会被 ACL 拒掉。规则全集的写法见 [ACL](/docs/CS/DB/Redis/acl.md)。

## Operations

| 现象 | 原因 | 处置 |
|---|---|---|
| `PUBLISH` 返回 0 | 没有直接订阅者，也没有模式命中 | 先 `PUBSUB CHANNELS` / `NUMPAT` 确认；集群下确认发布到了正确节点 |
| `PUBLISH` 返回数大于订阅者数 | 同一连接既直接订阅又命中模式，一条消息算两次 | 属正常语义，别把它当连接数用 |
| 订阅端收到消息但业务没处理 | 客户端把 push 帧当成了普通回复（RESP3） | 按帧类型分流，不能沿用"下一条回复"的读法 |
| 订阅连接莫名断开 | output buffer 触到 `pubsub 33554432 8388608 60` | 提升消费速度或调高限额；已堆积的消息必丢 |
| `SSUBSCRIBE` 收不到 `PUBLISH` 的消息 | 两套命名空间互不相通 | 收发两端必须用同一族命令 |
| 集群里分片订阅者漏消息 | 频道参数是 `NOT_KEY`，服务端既不校验 slot 也不回 `MOVED`，连错节点则静默无消息 | 用 `CLUSTER KEYSLOT <channel>` 定位后连对应 shard；主从切换后要重新拉拓扑 |
| 业务账号 `SUBSCRIBE` 报 NOPERM | `acl-pubsub-default resetchannels` 且未开 `&pattern` | 补频道规则 |
| `redis-cli` 卡住不响应 | 已进入订阅态，RESP2 下只认少数命令 | `Ctrl-C` 或 `RESET` |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Redis 作为 MQ（Streams 消费者组、ACK 等）](/docs/CS/DB/Redis/MQ.md)
- [Keyspace Notify（复用同一套通道机制的键空间事件）](/docs/CS/DB/Redis/KeyspaceNotify.md)
- [ACL（`&pattern` 频道权限）](/docs/CS/DB/Redis/acl.md)
- [Replication（`PUBLISH` 的复制语义）](/docs/CS/DB/Redis/Replication.md)
- [Scheduled Task](/docs/CS/SE/Scheduled_Task.md)

## References

1. Redis Pub/Sub 官方文档：https://redis.io/docs/latest/develop/interact/pubsub/
2. SUBSCRIBE 命令参考：https://redis.io/commands/subscribe/
3. PUBLISH 命令参考：https://redis.io/commands/publish/
4. Sharded Pub/Sub：https://redis.io/docs/latest/develop/interact/pubsub/
