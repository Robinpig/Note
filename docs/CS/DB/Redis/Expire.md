## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**。本页讲**过期语义**：过期时间怎么存、`EXPIRE` 的四组选项、被动过期与主动过期两条删除路径、主从差异，以及 7.4 之后新增的**成员级过期**（hash field / set member）。
> key 容器的整体结构见 [redisDb.md](/docs/CS/DB/Redis/redisDb.md)；`LISTPACK_EX` 编码细节见 [set.md](/docs/CS/DB/Redis/struct/set.md)；过期事件的通知位见 [KeyspaceNotify.md](/docs/CS/DB/Redis/KeyspaceNotify.md)。

过期的实现要点只有一个：**"过期"不是一个时刻发生的动作，而是三种不同触发路径共用的一个判定**。

- **被动过期**：key 被访问时顺手判一下，过期就地删。
- **主动过期**：没人访问也要回收，靠 `hz` 驱动的周期采样。
- **成员级过期**：hash / set 里的单个 field 或 member 到期，键本身还活着。

三条路径最终都落到同一个删除函数 `deleteExpiredKeyAndPropagate()`，也都发同一种通知 `NOTIFY_EXPIRED`（字符 `x`）。把它们分开看，才能解释"为什么 key 明明过期了还在占内存""为什么副本上还能读到已过期的值""为什么成员级过期扫得更慢"。

## Where TTL Lives

8.x 把过期时间放进 **kvobj 头部**（`kvobjGetExpire()` / `kvobjSetExpire()`），同时 `redisDb->expires` 仍是一张"只含带过期时间 key"的索引字典。两处并存的原因很实际：

| 结构 | 用途 | 代价 |
| :-- | :-- | :-- |
| kvobj 头部的 expire 字段 | 拿到 kvobj 就能判断，不必回查字典 | 每个 key 多几个字节 |
| `db->expires` 字典 | 主动过期需要一个"只扫带 TTL 的 key"的迭代器 | 多一份指针开销 |

所以 `INFO keyspace` 里 `expires` 与 `keys` 是两个数，`avg_ttl` 只对 `expires` 那部分统计。成员级过期则是第三张结构：`db->subexpires`（ebuckets），只装"有成员带 TTL 的 hash/set 键"。

## Command Family

| 命令 | 作用 | 备注 |
| :-- | :-- | :-- |
| `EXPIRE key seconds [NX\|XX\|GT\|LT]` | 设相对秒级 TTL | 最常用 |
| `PEXPIRE key ms [...]` | 相对毫秒 | 精度上限就是毫秒 |
| `EXPIREAT key ts [...]` | 绝对秒级时间戳 | 迁移场景常用 |
| `PEXPIREAT key ts [...]` | 绝对毫秒 | `RESTORE` 的 `ABSTTL` 与之对应 |
| `TTL` / `PTTL` | 剩余时间 | `-2` 不存在，`-1` 无 TTL |
| `EXPIRETIME` / `PEXPIRETIME` | 返回**绝对**到期时间 | 7.0 起 |
| `PERSIST` | 去掉 TTL | 已是持久键返回 0 |

四个选项的语义在 `expire.c` 里定义得很干净：

```c
/* Parse additional flags of expire commands
 *
 * Supported flags:
 * - NX: set expiry only when the key has no expiry
 * - XX: set expiry only when the key has an existing expiry
 * - GT: set expiry only when the new expiry is greater than current one
 * - LT: set expiry only when the new expiry is less than current one */
int parseExtendedExpireArgumentsOrReply(client *c, int *flags) {
```

互斥关系也在同一个函数后半段硬校验：`NX` 与 `XX/GT/LT` 不能同时给，`GT` 与 `LT` 不能同时给，报错文案是 `NX and XX, GT or LT options at the same time are not compatible`。

判定逻辑本身很短，以 `NX` 为例：

```c
    if (flag) {
        current_expire = kvobjGetExpire(kv);

        /* NX option is set, check current expiry */
        if (flag & EXPIRE_NX) {
            if (current_expire != -1) {
                addReply(c,shared.czero);
                return;
            }
```

注意"没有过期时间"用 `-1` 表示，所以 `GT`/`LT` 在无 TTL 的键上有隐含语义：**无 TTL 视为无穷大**，`GT` 永远不生效、`LT` 永远生效。这是运维脚本里最常见的踩坑点——`EXPIRE key 60 LT` 对一个本来不过期的键会成功，而 `GT` 会静默返回 0。

## Passive Expiration

`db.c` 的 `expireIfNeeded()` 是所有读取路径的闸门。它不用 bool，而用枚举，因为调用方需要区分"逻辑过期但没删"和"已经删了"：

```c
/* Flags for expireIfNeeded */
#define EXPIRE_FORCE_DELETE_EXPIRED 1
#define EXPIRE_AVOID_DELETE_EXPIRED 2
#define EXPIRE_ALLOW_ACCESS_EXPIRED 4
#define EXPIRE_ALLOW_ACCESS_TRIMMED 8

/* Return values for expireIfNeeded */
typedef enum {
    KEY_VALID = 0, /* Could be volatile and not yet expired, non-volatile, or even non-existing key. */
    KEY_EXPIRED, /* Logically expired but not yet deleted. */
    KEY_DELETED, /* The key was deleted now. */
    KEY_TRIMMED  /* Logically trimmed but not yet deleted. */
} keyStatus;
```

四种返回分别对应四种调用场景：

| 返回 | 含义 | 谁会拿到 |
| :-- | :-- | :-- |
| `KEY_VALID` | 没过期 / 本来就没 TTL / 允许访问过期值 | 绝大多数读命令 |
| `KEY_EXPIRED` | 逻辑上过期，但这次不删 | 副本、`EXPIRE_AVOID_DELETE_EXPIRED`、暂停过期期间 |
| `KEY_DELETED` | 这次调用把它删了 | 主库上的常规访问 |
| `KEY_TRIMMED` | 槽正在迁移，键在"已裁掉"状态 | cluster 迁移窗口 |

副本分支是本页最该记住的一段：

```c
    /* If we are running in the context of a replica, instead of
     * evicting the expired key from the database, we return ASAP:
     * the replica key expiration is controlled by the master that will
     * send us synthesized DEL operations for expired keys. The
     * exception is when write operations are performed on writable
     * replicas.
     *
     * In cluster mode, we also return ASAP if we are importing data
     * from the source, to avoid deleting keys that are still in use.
     * ...
     * When replicating commands from the master, keys are never considered
     * expired. */
    if (server.masterhost != NULL || server.cluster_enabled) {
        if (server.current_client && (server.current_client->flags & CLIENT_MASTER)) return KEY_VALID;
        if (server.masterhost != NULL && !(flags & EXPIRE_FORCE_DELETE_EXPIRED)) return KEY_EXPIRED;
    }
```

两个后果：

1. **副本不自己删**。副本读到逻辑过期的 key 会返回"不存在"，但物理删除等主库的 `DEL`/`UNLINK` 同步过来。所以副本的 `DBSIZE`/内存可能比主库"多"一批已过期的键。
2. **主库回放时不判过期**。`CLIENT_MASTER` 连接执行的命令一律视为有效，避免主从因为时钟差把一个"主库认为还有效"的写命令在副本上拒绝。

删除本身要**反向传播**，否则 AOF 与副本会各自保留这个 key：

```c
/* Propagate an implicit key deletion into replicas and the AOF file.
 * When a key was deleted in the master by eviction, expiration or a similar
 * mechanism a DEL/UNLINK operation for this key is sent
 * to all the replicas and the AOF file if enabled.
 * ...
 * This function may be called from:
 * 1. Within call(): Example: Lazy-expire on key access.
 *    In this case the caller doesn't have to do anything
 *    because call() handles server.also_propagate(); or
 * 2. Outside of call(): Example: Active-expire, eviction, slot ownership changed.
 *    In this the caller must remember to call
 *    postExecutionUnitOperations, preferably just after a
 *    single deletion batch, so that DEL/UNLINK will NOT be wrapped
 *    in MULTI/EXEC */
void propagateDeletion(redisDb *db, robj *key, int lazy) {
```

第 2 条注释解释了主动过期为什么必须紧跟着调 `postExecutionUnitOperations()`：一批删除要尽量**裸着**发出去，而不是被包成一个大 `MULTI/EXEC`，否则副本要等整批结束才能看到删除。

## Active Expiration

`expire.c` 头部的注释把两套周期讲得很清楚：

| 周期 | 触发点 | 时限 | 停止条件 |
| :-- | :-- | :-- | :-- |
| 慢周期 | `serverCron`，频率 = `hz` | 不超过 `hz` 周期的 25% CPU | 采样的过期比例低于阈值 |
| 快周期 | `beforeSleep`，每个事件循环 | 1000 微秒 | 上一轮慢周期因超时被中断时不启动 |

对应的常量：

```c
#define ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP 20 /* Keys for each DB loop. */
#define ACTIVE_EXPIRE_CYCLE_FAST_DURATION 1000 /* Microseconds. */
#define ACTIVE_EXPIRE_CYCLE_SLOW_TIME_PERC 25 /* Max % of CPU to use. */
#define ACTIVE_EXPIRE_CYCLE_ACCEPTABLE_STALE 10 /* % of stale keys after which
                                                   we do extra efforts. */

#define SUBEXPIRES_BASE_ACTIVE_EXPIRE_ELEMENTS_PER_SEC 10000
```

`active-expire-effort`（默认 1，范围 1–10）不是"每秒删多少个"，而是**按比例放大上面这套基线参数**：effort 越大，每轮扫的 key 更多、允许占用的 CPU 更多、对"残留过期比例"的容忍度更低。调大它的收益是内存回收更快，代价是命令延迟抖动变大。

采样算法本身是"每轮抽 20 个带 TTL 的 key，过期比例超过 10% 就继续抽"，但 8.x 加了两道前置过滤：

```c
static inline int expirySamplingShouldSkipDict(dict *d, int didx) {
    long long numkeys = dictSize(d);
    unsigned long buckets = dictBuckets(d);
    /* When there are less than 1% filled buckets, sampling the key
     * space is expensive, so stop here waiting for better times...
     * The dictionary will be resized asap. */
    if (buckets > DICT_HT_INITIAL_SIZE && (numkeys * 100/buckets < 1)) {
        return 1;
    }

    /* During atomic slot migration, keys that are being imported are in an
     * intermediate state. we cannot expire them and therefore skip them. */
    if (!clusterCanAccessKeysInSlot(didx)) return 1;

    return 0;
}
```

第一条是**扩容中的字典**（rehashing 导致桶大量空置）采样代价高、收益低，直接跳过等它缩容；第二条是**槽迁移中**的键不能删，否则源节点与目标节点会各删一次、语义错乱。

`hz` 本身默认 10，`dynamic-hz yes` 会在客户端变多时自动提高频率（让 `serverCron` 跟得上连接数），但**不改**过期采样的比例参数。

## Subkey Expiration

hash 侧 7.4 起有 `HEXPIRE`/`HPEXPIRE`/`HEXPIREAT`/`HPEXPIREAT`/`HTTL`/`HPTTL`/`HEXPIRETIME`/`HPEXPIRETIME`/`HPERSIST`（`HGETEX`/`HGETDEL` 8.0 起），把 TTL 下沉到 field；set 侧这套是 **8.12 才补齐**的 10 条，全部 `since 8.12.0`：

| 命令 | 作用 |
| :-- | :-- |
| `SADDEX key [MNX\|MXX] [EX s\|PX ms\|EXAT ts\|PXAT ts] MEMBERS n m...` | 加成员时带 TTL |
| `SEXPIRE` / `SPEXPIRE` | 相对秒 / 毫秒设置成员 TTL，支持 `NX/XX/GT/LT` |
| `SEXPIREAT` / `SPEXPIREAT` | 绝对时间戳 |
| `STTL` / `SPTTL` | 读成员剩余 TTL |
| `SEXPIRETIME` / `SPEXPIRETIME` | 读成员绝对到期时间 |
| `SPERSIST` | 去掉成员 TTL |

读 / 写都要带 `MEMBERS n member...` 这一段（hash 侧对应 `FIELDS n field...`），少写计数会被当成成员名解析。它们的存储与主键 TTL 完全分开：

- `LISTPACK_EX` 编码里每个元素后面跟一个 TTL 字段，且**按 TTL 升序**排列，过期元素天然是前缀。
- hashtable 编码的 set 用私有 ebuckets 存"成员 → 到期时间"。
- 只有"可能变早"的写入才更新 `db->subexpires` 的索引（`setTypeUpdateSubexpiry()`），避免每次写都动全局结构。

主动回收走另一条路径 `activeSubexpires()`，回调按类型分派：

```c
    kvobj *kv = (kvobj *) item;

    uint64_t nextExpTime;
    switch (kv->type) {
    case OBJ_HASH:
        nextExpTime = hashTypeExpire(subexCtx->db, kv, &subexCtx->elementsToExpireQuota, 0, 1);
        break;
    case OBJ_SET:
        nextExpTime = setTypeExpire(subexCtx->db, kv, &subexCtx->elementsToExpireQuota, 0, 1);
        break;
    default:
        serverPanic("Unexpected type in subexpires: %d", kv->type);
    }
```

`elementsToExpireQuota` 是**每轮的元素预算**，基线 `SUBEXPIRES_BASE_ACTIVE_EXPIRE_ELEMENTS_PER_SEC 10000`（每秒一万个元素），再按 `active-expire-effort` 放大。所以成员级过期是"按元素计费"的：一个 100 万成员的 hash 全部带 TTL，在默认 effort 下要一百秒才能扫完一圈，这期间读到过期 field 靠**被动**路径兜底。

`default:` 分支的 `serverPanic` 说明这张表只允许 hash 与 set——将来若给 zset 加成员级 TTL，这里必须先改。

## Accuracy and Clocks

| 现象 | 原因 | 处理 |
| :-- | :-- | :-- |
| `TTL` 比设定值小 1 | 秒级 TTL 向下取整 | 用 `PTTL` 看毫秒 |
| 设了 1 秒，`GET` 还能读到 | 主库被动过期有判定的时钟快照，同一命令内一致 | 属正常，跨命令即可见 |
| 副本读到已过期值 | 副本等主库 `DEL` | 读副本时业务侧容忍，或开 `replica-read-only no` 慎用 |
| `EXPIRE ... GT` 静默失败 | 原键无 TTL，被当作无穷大 | 先 `TTL` 判断，或用 `XX` |
| 内存不降 | 主动过期没扫到 / `maxmemory` 未触顶 | 看 `expired_keys` 与 `expired_keys_active` 两个计数器 |

`INFO stats` 里有两个容易混的计数：`expired_keys` 是**总数**，`expired_keys_active` 只统计主动周期删掉的。两者差距大说明流量稀疏、全靠被动过期兜底，内存回收会滞后。

## Interactions

- **暂停**：`CLIENT PAUSE ... WRITE` 或故障切换期间的 `PAUSE_ACTION_EXPIRE` 会让 `expireIfNeeded()` 直接返回 `KEY_EXPIRED` 而不删——这是为了让新主库接手后统一处理，避免"老主刚删、新主还没同步"。
- **BLESS（8.12）**：`BLESS SET key NO-EVICT` 保护的是**淘汰**，不保护过期。blessed 键到期照删，两者不冲突。
- **淘汰**：`volatile-*` 策略只在 `db->expires` 里挑 victim，所以给 key 加 TTL 会改变它是否参与淘汰——这也是"给热 key 设 TTL"要谨慎的原因。

![三条过期路径与删除传播](img/expire-paths.svg)

图读法：左边是访问路径上的 `expireIfNeeded`（四种返回），中间是 `hz` 驱动的主动采样（慢周期 + 快周期），右边是成员级的 ebuckets 回收；三条路径都汇到 `deleteExpiredKeyAndPropagate`，再向 AOF 与副本发 `DEL`/`UNLINK`。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [redisDb](/docs/CS/DB/Redis/redisDb.md)
- [memory](/docs/CS/DB/Redis/memory.md)
- [Replication](/docs/CS/DB/Redis/Replication.md)
- [KeyspaceNotify](/docs/CS/DB/Redis/KeyspaceNotify.md)

## References

1. [EXPIRE](https://redis.io/docs/latest/commands/expire/)
2. [redis/src/expire.c](https://github.com/redis/redis/blob/8.12.2/src/expire.c)
3. [redis/src/db.c](https://github.com/redis/redis/blob/8.12.2/src/db.c)
