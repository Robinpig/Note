# Redis Set: Source Deep Dive

## Introduction

Set 是无序的成员集合，成员唯一。经典用法是关注关系、抽奖池、标签去重——这些场景只要「在不在」，不需要顺序，也不需要分数，所以 set 的结构一直比 zset 简单。

> 版本基线：Redis 8.12.2。以下编码、默认值与命令语法均以该 tag 为准。

8.12 给 set 加了一件新东西：**成员级过期**。集合本身仍然可以有整键 TTL，但现在每个成员也能各自带一个到期时间，为此新增了第 4 种编码与 10 条命令。这让「关注关系保留 7 天」「抽奖名额 30 秒有效」这类需求不必再靠外部定时任务清理。

## Four Encodings

| 编码 | 结构 | 触发条件（默认阈值） | 8.12 变化 |
| :-- | :-- | :-- | :-- |
| `intset` | 有序整数数组 | 成员全为整数且个数 ≤ `set-max-intset-entries`(512) | 不变 |
| `listpack` | 单块紧凑列表 | 小集合、成员不全是整数，或 `SADD` 一次带多个值 | 不变 |
| `LISTPACK_EX`(12) | listpack + 每成员 TTL + 外层 `listpackEx` 包装 | 小集合上有成员过期 | **8.12 新增** |
| `hashtable` | dict | 超出上述阈值 | 支持带过期成员（`SetEntry` + 私有 ebuckets） |

四种编码的差异被收敛到一张函数表里，`t_set.c` 头注释把整个文件的结构写得很清楚：

```c
 * Set type: structure of this file
 * The whole implementation of the set type is in this file, in these parts:
 *
 *   1. The interface of the encodings (setTypeOps).
 *   2. The shared primitives of the set type (setType*), which are independent of
 *      the encoding and dispatch to it through setTypeOps, and the member
 *      expiration logic that is shared by all the encodings.
 *   3. The implementation of each encoding: intset, listpack, listpack with
 *      member expirations (listpackex) and hashtable.
 *   4. The set commands.
 *   5. The member expiration commands (SEXPIRE, STTL, SPERSIST, SADDEX...).
```

`setTypeOps` 的意义在于：命令层不再写 `if (encoding == ...)` 长链，新加的 `LISTPACK_EX` 只要补一行表项即可接入——这也是为什么第 4 种编码能以较小改动落地。

## Creation and Growth

建 key 时按「首个成员是不是整数」与「本次写多少个」两项定型：

```c
robj *setTypeCreate(sds value, size_t size_hint) {
    if (isSdsRepresentableAsLongLong(value,NULL) == C_OK && size_hint <= server.set_max_intset_entries)
        return createIntsetObject();
    if (size_hint <= server.set_max_listpack_entries)
        return createSetListpackObject();

    /* We may oversize the set by using the hint if the hint is not accurate,
     * but we will assume this is acceptable to maximize performance. */
    robj *o = createSetObject();
    dictExpand(o->ptr, size_hint);
    return o;
}
```

key 已存在时走 `setTypeMaybeConvert()`，只在规模 hint 超过当前编码上限时才升级到 `HT`；`LISTPACK` 与 `LISTPACK_EX` 共用 `set_max_listpack_entries`(128) 这一道门槛，`intset` 用 `set_max_intset_entries`(512)。

## Adding a Member

`setTypeAdd()` 本身只是转发，真正的分派在 `setTypeAddAux()` 与 `setTypeOps->rawAdd()`。带过期的路径是 8.12 新增的 `setTypeAddExAux()`，它把「加成员」与「设过期」合成一次操作：

```c
    const setTypeOps *ops = setTypeGetOps(set->encoding);
    int64_t *llvalp = (str == tmpbuf) ? &llval : NULL;
    int target_enc;
    int added = ops->rawAddEx(set, str, len, llvalp, str_is_sds, 0, &target_enc, expire);
    if (added == -1) {
        /* Doesn't fit under the current encoding: convert it, keeping the
         * expirations, and retry there. */
        serverAssert(str);
        setTypeConvertAndExpand(set, target_enc, ops->size(set) + 1, 1);
        added = setTypeGetOps(target_enc)->rawAddEx(set, str, len, NULL, str_is_sds, 1, &target_enc, expire);
        serverAssert(added == 1);
        return added;
    }
    if (added == 0)
        ops->setExpire(set, str, len, llval, str_is_sds, expire);
    return added;
```

契约是 `rawAdd` 三态：`1` 加成功、`0` 已存在（此时只更新过期时间，不新建成员）、`-1` 当前编码装不下（此时对象**未被修改**，由上层换编码后重试）。`setTypeConvertAndExpand(..., 1)` 的最后一个参数就是「保留成员过期」，转换过程不能把 TTL 丢掉。

## Member Expiration

### 命令面

10 条命令都围绕「一次操作多个成员，且必须显式给出数量」：

| 命令 | 作用 |
| :-- | :-- |
| `SADDEX key [EX\|PX\|EXAT\|PXAT] time MEMBERS n member...` | 加入成员并直接带上过期 |
| `SEXPIRE` / `SPEXPIRE` / `SEXPIREAT` / `SPEXPIREAT` | 给已有成员设相对/绝对过期 |
| `STTL` / `SPTTL` / `SEXPIRETIME` / `SPEXPIRETIME` | 查剩余/绝对过期时间 |
| `SPERSIST` | 摘掉成员的过期 |

`MEMBERS n` 这一段不能省，实测漏掉直接报 `wrong number of arguments`：

```text
SADDEX s EX 60 MEMBERS 2 a b
SEXPIRE s 100 MEMBERS 2 a b
STTL s MEMBERS 2 a b     → 100 100
```

还有一个语法坑：`SINTERSTORE` / `SUNIONSTORE` / `SDIFFSTORE` 是 `dest key [key ...]`，**没有** `numkeys`；只有 `Z*STORE` 与 `SINTERCARD` 才要数量。写成 `SINTERSTORE d 2 s1 s2` 会把 `2` 当成一个不存在的源集合，结果稳定返回 0——排查时很容易误判成「交集算错了」。

### 结构：listpackex

小集合带成员过期时用独立编码，内部是「成员与 TTL 成对、按 TTL 升序」：

```c
/* Backend of the listpackex encoding (OBJ_ENCODING_LISTPACK_EX).
 *
 * The set object points to a listpackEx (the wrapper that holds the ExpireMeta
 * used to register the set in db->subexpires, and the listpack). The listpack
 * holds (member, ttl) pairs ordered by ttl. A member without a ttl has the
 * ttl LPEX_NO_TTL (0) and is placed after all the members that have one. This
 * way the member that expires first is always the first one, and the expired
 * members are always a prefix of the listpack. The ttl is an absolute UNIX time
 * in milliseconds, stored as an integer, so a member without a ttl costs two
 * more bytes. */
```

「过期成员永远是前缀」是这套设计的核心收益：清扫时从头部顺序剥，不需要全表扫描，也不需要排序。代价是每次设/改 TTL 都要维持有序，无 TTL 成员固定排在尾部。

### 结构：hashtable

大集合不能靠排序维持前缀，改成「成员是 dict key，有 TTL 的成员换成 `SetEntry`（指针仍指向同一个 sds），并进一张私有 ebuckets 树」：

```c
 * The members are the keys of the dict (it has no values). A member without an
 * expiration is a plain sds, and a member that has one is a SetEntry (see
 * set_entry.h), whose pointer is the member sds as well. Once a member gets an
 * expiration, the dict (and its type) are replaced by one that has the metadata
 * of the expirations: a private ebuckets tree of the members that have one and
 * an ExpireMeta to register the whole set in db->subexpires.
 *
 * Both types must be the same in everything but the metadata and the release
 * callback, since the dict is changed from one to the other in place. In
 * particular, the destructor handles members of both forms.
```

「原地换 dictType」这个做法值得注意：不重新搬迁所有 entry，只把类型与元数据换掉，所以给一个百万级 set 加成员 TTL 不会瞬间翻倍内存，也不会长时间阻塞。

### 调度：db->subexpires

整个集合只往 db 层登记一个时间点——「集合里最早到期的成员」：

```c
/* Registers the set in db->subexpires with its earliest member expiration, or
 * updates or removes the registration, to match the set as it is now. Call it
 * after a change that can make a member expire earlier than the registered time,
 * and when the set may not be registered yet (a new TTL, a new object).
 *
 * Changes that can only make the earliest expiration later (removing a member,
 * lazy expiry) do not need it: the active expiry cycle visits the set at the
 * registered time, finds nothing to expire or less than expected, and registers
 * the right time. */
void setTypeUpdateSubexpiry(redisDb *db, kvobj *set) {
```

这段注释把维护策略讲透了：**只有「可能变早」才更新登记**。删除成员、惰性过期都只会让最早时间变晚，这时故意不改登记，让主动过期循环按老时间空跑一次，再顺手修正——用一次廉价空转换掉每次删除的维护开销。

![set 成员级过期的命令、结构与合并规则](img/set-member-expire.svg)

图读法：上面两条命令是入口（注意 `MEMBERS n`）；中间是两种存储形态，小集合靠「按 TTL 排序 + 前缀即过期」省扫描，大集合靠 dict + 私有 ebuckets；下面两块分别是 db 层调度与聚合落库时的 TTL 合并规则。

### 聚合落库时的 TTL 合并

`SINTERSTORE` 一族要把源成员的过期合并到目标成员上，规则写在 `setTypeAddMergeExpire()` 的注释里：

```c
 * Adds a member to the destination set of a STORE command, merging the
 * expiration with member's expiration if it is there already. In the expiration
 * merge process, a source without an expiration is ignored: the member gets the
 * one of the expiration values from sources that have expiration. If more than
 * one source has expiration, the values is set by the 'farthest' flag:  the
 * nearest value if it is false (as in SINTERSTORE), or the farthest with if it
 * is true (as in SUNIONSTORE).
```

三条语义合成一句话：**没有过期的源不参与比较；多个源都有过期时，交集取最近、并集取最远**。

| 场景 | 实测结果 |
| :-- | :-- |
| `sa` 剩 81 秒、`sb` 剩 281 秒，`SINTERSTORE i1 sa sb` | 目标 `listpackex`，成员 TTL 均为 81（最近） |
| 同上两源，`SUNIONSTORE i2 sa sb` | 目标 `listpackex`，成员 TTL 均为 281（最远） |
| `sa`（81 秒）+ `sc`（无 TTL），`SUNIONSTORE` / `SINTERSTORE` | 结果 TTL 均为 81（无期源被忽略） |

## Runtime Semantics

实测（8.12.2，默认阈值）能观察到的行为：

| 观察点 | 结果 |
| :-- | :-- |
| `SADD s 1 2 3` | `intset` |
| 对上述 key 执行 `SEXPIRE s 100 MEMBERS 3 1 2 3` | 立刻转 `listpackex`，`STTL` 回 `100 100 100` |
| `SADDEX s2 EX 60 MEMBERS 2 a b`（新键） | 直接 `listpackex`，`STTL` 回 `60 60` |
| 203 个成员全部带 TTL | `hashtable`（成员带 `SetEntry`） |
| 成员刚过期、清扫还没跑到 | key 仍在：`EXISTS`=1、`SCARD`=1，但 `STTL` 已回 `-2`（按有效位判断） |
| 清扫跑到、集合变空 | 整键删除：`EXISTS`=0、`SCARD`=0、`SISMEMBER`=0 |
| `DEBUG RELOAD` | 成员 TTL 保留（`STTL` 仍回 `60 60`），说明 subexpires 写入 RDB |
| 成员不存在 | `STTL` 回 `-2`（与「已过期」同码，需要 `SISMEMBER` 辅助区分） |

`STTL -2` 的语义是「这个成员对客户端不可见」，而不是「键不存在」——这也是「逻辑过期但未清扫」窗口里 `SCARD` 仍计数、`STTL` 却已否定的原因。写监控时不要用 `SCARD > 0` 判断集合是否还在用，要用 `SISMEMBER` 或 `STTL`。

## Aggregation Cost

差集、并集、交集的复杂度都不低。`SINTERSTORE` 这类命令在源集合很大时会长时间占用主线程，Redis 保证的是「单命令原子」，不是「单命令廉价」。生产上的常规做法有两条：把聚合压到专门的副本上跑（主库只承接写与点查），或把成员拉回客户端做聚合、只把结果写回一个小 key。8.12 的成员过期不改变这一点——`SINTERSTORE` 在动手前还会先对源集合做一次惰性过期清理，源越大这一步也越贵。

## Summary

- 8.12 起 set 有 4 种编码：`intset`、`listpack`、`listpackex`(12)、`hashtable`；分派统一走 `setTypeOps` 函数表。
- 成员级过期新增 10 条命令，语法上 `MEMBERS n` 必填；`S*STORE` 不接受 `numkeys`。
- 小集合用 `listpackex`：成员与 TTL 成对按 TTL 升序，过期成员天然是前缀，清扫只剥头部。
- 大集合用 dict + `SetEntry` + 私有 ebuckets，原地换 dictType，不搬 entry；整个集合只向 `db->subexpires` 登记「最早到期」。
- 维护策略是「只提前才更新」，删除与惰性过期交给主动过期循环空跑一次修正。
- 聚合落库的 TTL 合并：无过期源忽略，多源有期时交集取最近、并集取最远。

## Links

- [Redis Struct](/docs/CS/DB/Redis/struct/struct.md?id=sets)
- [Hash](/docs/CS/DB/Redis/struct/hash.md)
- [Intset](/docs/CS/DB/Redis/struct/intset.md)
- [Redis 键过期与淘汰](/docs/CS/DB/Redis/redisDb.md)

## References

- <https://github.com/redis/redis/blob/8.12.2/src/t_set.c>
- <https://github.com/redis/redis/blob/8.12.2/src/set_entry.h>
- <https://redis.io/docs/latest/develop/data-types/sets/>
- <https://redis.io/docs/latest/commands/saddex/>
