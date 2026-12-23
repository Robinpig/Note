# Redis Sorted Set (ZSET) Structure: Source Deep Dive

## Introduction

Sorted Set 是有序集合：成员唯一，每个成员挂一个 `double score`，顺序规则是「先比 score，score 相同再比成员字节序」。成员唯一像 Set，成员→score 像 Hash，但顺序是**结构自带的**，读取范围不需要额外排序。排行榜、延迟队列、带权去重集合都建在它上面。

> 版本基线：Redis 8.12.2。以下片段均取自该 tag，路径为 `src/` 相对路径。

8.12 把大集合的底层换掉了，这是本篇与旧资料差异最大的一条，其余三条是延续下来的偏差：

- **大对象不再落 skiplist**。`zsetTypeCreate()` 超过阈值后返回的是 `createZsetBtreeObject()`，编码 `OBJ_ENCODING_BTREE`，底层是一棵「哈希索引 + score B+ 树」的紧凑结构。8.10 及以前这里写的是 `createZsetObject()`（dict + skiplist）。
- **skiplist 退成遗留编码**。新建与扩张都不再往 skiplist 转；RDB 里的旧 zset 现在也**直接加载成 btree**。`zset` / `zskiplist` 结构只剩聚合的中间态（`ZUNION`/`ZINTER`/`ZDIFF` 无 STORE 时要沿跳表链表直接回包）与 `COPY` 能否命中旧对象的兼容分支。
- **小对象仍是 `listpack`**。`OBJ_ENCODING_ZIPLIST` 在 `object.h` 里标注 `No longer used: old list/hash/zset encoding`，旧笔记的 `createZsetZiplistObject` / `zset-max-ziplist-*` 属于 7.x 口径；配置主名已是 `zset-max-listpack-*`，旧名只作别名。
- **编码可以往下降级**。批量落库后若结果够小，会从 btree 转回 listpack，判据是元素数、单成员长度、总字节数三件套；单条 `ZADD` 走删除路径裁小则**不会**自动降级。

## Three Encodings, One Decision

8.12.2 的 zset 有三种编码，但只有两种是「正常落点」：

| 编码 | 结构 | 正常落点 | 8.12.2 里的角色 |
| :-- | :-- | :-- | :-- |
| `OBJ_ENCODING_LISTPACK` | 单块 listpack，交替存成员与 score | 小集合（成员数 ≤ 128 且单成员 ≤ 64 字节） | 仍是最省的形态，主路径 |
| `OBJ_ENCODING_BTREE` | `zbtreeSet`：哈希索引 + score B+ 树 | 大集合（超过任一阈值） | **8.12 新增，大集合默认落点** |
| `OBJ_ENCODING_SKIPLIST` | `zset`：`dict` + `zskiplist` | 新命令不再产生 | 遗留：聚合中间态（无 STORE 的 `ZUNION` 一族）、`COPY` 兼容分支 |

```c
#define OBJ_ENCODING_BTREE 5   /* Sorted set as a packed B+ tree */
#define OBJ_ENCODING_SKIPLIST 7  /* Encoded as skiplist */
#define OBJ_ENCODING_LISTPACK 11 /* Encoded as a listpack */
```

编码编号值得留意：`5` 号槽位在 8.10 及以前属于 `OBJ_ENCODING_ZIPLIST`，8.12 把 ZIPLIST 整条定义删掉，槽位给了 BTREE。所以「编码 5」这个数字在跨版本的工具里含义已经变了，读 `OBJECT ENCODING` 的字符串名才安全。

![ZSET 三种编码与转换路径](img/zset-convert.svg)

图读法：左路创建看 `size_hint` 与首个成员长度，中路插入看实时规模，右路批量落库后再做一次「够小就降级」的回判；skiplist 只作为聚合中间态存在，连 RDB 加载都不再经过它。

## Creation: zsetTypeCreate

`zaddGenericCommand` 建 key 时把「本次要写几个成员」和「第一个成员多长」当 hint 传进去，由 `zsetTypeCreate()` 一次定型：

```c
robj *zsetTypeCreate(size_t size_hint, size_t val_len_hint) {
    if (size_hint <= server.zset_max_listpack_entries &&
        val_len_hint <= server.zset_max_listpack_value)
    {
        return createZsetListpackObject();
    }

    return createZsetBtreeObject();
}
```

`zsetTypeCreate()` 里已经没有 skiplist 分支，也不再需要为 hash 表 `dictExpand`——预扩容搬进了 `zbtreeCreate()` 内部与后续的 `zbtreeReserve()`。key 已存在时走另一条路，只在 listpack 规模超标时才升级：

```c
int zsetTypeMaybeConvert(robj *zobj, size_t size_hint) {
    if (zobj->encoding == OBJ_ENCODING_LISTPACK &&
        size_hint > server.zset_max_listpack_entries)
    {
        zsetConvertAndExpand(zobj, OBJ_ENCODING_BTREE, size_hint);
        return 1;
    }
    return 0;
}
```

这里有个容易忽略的语义：`ZADD key s1 m1 s2 m2 ...` 的 hint 是**参数对的数量**，不是真实成员数。同一批里重复成员、或被 `NX`/`XX`/`GT`/`LT` 挡掉的成员都会让预分配偏大，所以调用方在写完这批之后还要调一次 `zbtreeShrinkToFit()` 把多要的内存还回去。hint 偏大不会影响正确性，只影响内存。

阈值两项的默认值与 8.10 一致，注册方式仍是「新名主、旧名别名」：

```c
createSizeTConfig("zset-max-listpack-entries", "zset-max-ziplist-entries", MODIFIABLE_CONFIG, 0, LONG_MAX, server.zset_max_listpack_entries, 128, INTEGER_CONFIG, NULL, NULL),
createSizeTConfig("zset-max-listpack-value", "zset-max-ziplist-value", MODIFIABLE_CONFIG, 0, LONG_MAX, server.zset_max_listpack_value, 64, MEMORY_CONFIG, NULL, NULL),
```

## The Score Tree: zbtreeSet in Two Indexes

zset 天然要回答两个问题，`zset_btree.c` 的头注释把它们写成了设计起点：

```c
 *  1. Given a member, what is its score?
 *  2. Given a score and member, where is it in the sorted order?
 *
 * The traditional Redis encoding uses a hash table for the first question
 * and a skiplist for the second. This file uses a small hash table and one B+
 * tree. Both are made for this exact pair of indexes, so they share
 * information and omit everything the sorted set does not need.
```

老结构里 dict 是通用哈希表（每个 entry 都带完整 key 指针、完整 hash、下一跳指针），skiplist 每个节点又是一次独立分配、平均 1.33 层指针。两套索引各存一遍成员，冗余很明显。新结构把「成员哈希索引」做成只服务于 zset 的窄表：每个 entry 只留**1 字节 hash 片段**加一个**指向 score leaf 的小编号**，成员本体归 score 树独占。

![zbtree 双索引结构](img/zset-btree.svg)

图读法：查分数走左侧哈希索引，8 个 entry 共用一个 bucket，先比 1 字节 tag 做快速排除，命中后按 leaf 编号进叶子比成员；查排名与范围走右侧 B+ 树，中间页带「子树最大 score」与「子树元素计数」，计数让排名也能在树上二分。

### 叶子布局

一个 score leaf 是一次连续分配，内部按「头 + 正向增长的 score/offset 区 + 反向增长的记录区」切分：

```c
 * +--------+---------------+-------------+------+------------+---------+
 * | header | packed scores | u16 offsets | tags | free space | records |
 * +--------+---------------+-------------+------+------------+---------+
```

几个关键量都定死在 `zset_btree.c` 顶部：

| 常量 | 值 | 含义 |
| :-- | :-- | :-- |
| `ZBT_SCORE_LEAF_MAX` | 96 | 单叶最多元素数 |
| `ZBT_SCORE_LEAF_BYTES` | 4095 | 单叶向分配器要的字节上限（含头与记录区） |
| `ZBT_SCORE_LEAF_MERGE` | 48 | 低于此值考虑与相邻叶合并 |
| `ZBT_SCORE_LEAF_MOVED_CHECK` | 24 | 批量移动后的重检水位 |
| `ZBT_EXTERNAL_MEMBER_AT` | 320 | 成员长度 ≥ 320 字节时改为独立分配 |

score 的存法也做了两件事：先把 IEEE double 按「保序」重排成无符号整数（负数取反、正数翻符号位），再在叶内存一个 base、其余存与 base 的**位打包差值**；如果叶内所有差值的低位零比特相同，就把这个位移记一次、所有差值共享，连续整数 score（`ZADD key 1 a 2 b 3 c`）因此几乎不占空间。成员 ≥ 320 字节时改存「指针 + 长度 + hash」的短记录，叶子依然密，且该成员改 score 时不用重新分配成员本体。

### 哈希索引

成员索引是开放寻址哈希表，一个 bucket 八个 entry，每个 entry 只存 1 字节 hash 与 score leaf 编号（编号先用 2 字节，耗尽再升 4 字节）。查找时按完整 hash 定位 bucket，然后**一次性读出八个 tag 一起比**，通常全不匹配，昂贵的叶子访问就省了；tag 只是快速排除，撞了也会进叶子比真实成员，所以碰撞只增开销、不产生错误结果。

两处工程细节值得记：

- **删除留墓碑**。空槽 tag 为 0，删掉的槽保留 tag 并把 leaf 编号换成保留值，这样曾经路过该槽的探测链还能继续往后走，不必回填搬移；每个起始 bucket 另有一张「可能有哪些 tag 从这里起步」的过滤器，让多数「成员不存在」的查询在扫表前就停住。这个过滤器只会答「也许」，不会答「存在」。
- **扩容是增量的**。一次搬完一个 score leaf，搬过的叶在头里记下当前扩容轮次，查找据此判断该去旧表还是新表找自己的 entry。这和 Redis 字典的渐进式 rehash 是同一思路，只是单位从单个 bucket 换成了整片叶子。

### leaf 编号与指针失效

hash entry 里存的是**编号**而不是叶指针，`score_leaf_by_id` 数组负责编号→当前地址。原因很实在：叶子的插入分裂、删除合并、紧缩、主动碎片整理都会让叶换地址，存指针就得全表回填。规则是「替换保号、分裂左保号右给新号、合并保成员多的那侧」，只有真正搬到别的叶里的成员才需要改自己的记录。释放出来的编号用 `score_leaf_by_id` 内部的空闲链串起来——真实分配都是对齐的，指针最低位为 0，可以拿这一位标记「这是空闲链的下一个编号」。

中间页存三样东西：子指针、子树下最大 score、子树元素计数。第三样是排名查询的关键：`ZRANK` / `ZRANGE` 按序号取，都靠累加计数在树上定位，不需要像 skiplist 那样维护 `span`。

## Insertion: zsetAdd

`zsetAdd()` 按编码分三支，btree 分支把「查存在」与「查插入位置」合并成一次 `zbtreeFindForAdd()`：

```c
    } else if (zobj->encoding == OBJ_ENCODING_BTREE) {
        zbtreeSet *zs = zobj->ptr;
        zbtreeInsertPosition position;
        int exists = zbtreeFindForAdd(zs, ele, &curscore, &position);

        if (exists) {
            if (nx) {
                *out_flags |= ZADD_OUT_NOP;
                return 1;
            }
            ...
            if (newscore) *newscore = score;
            if (score != curscore) {
                zbtreeUpdateScore(zs, ele, score, &position);
                *out_flags |= ZADD_OUT_UPDATED;
            }
            return 1;
        } else if (!xx) {
            zbtreeInsertNew(zs, score, ele, &position);
            *out_flags |= ZADD_OUT_ADDED;
            if (newscore) *newscore = score;
            return 1;
        } else {
            *out_flags |= ZADD_OUT_NOP;
            return 1;
        }
    }
```

`zbtreeInsertPosition` 里同时记下「哈希 bucket 空槽位置」与「score 叶内的插入位置」：新增成员复用前者，改分数复用后者，一次查找够两条路径用——这与 skiplist 分支用 `dictFindLink()` 一次拿到 bucket 再 `dictSetKeyAtLink()` 是同一个优化思路。`ZADD ... INCR`、`GT`/`LT` 的判定顺序与老实现完全一致，升级不改语义。

listpack 分支保持原样：先 `zzlFind` 查重，分数变了就 `zzlDelete` + `zzlInsert`；新成员先做三项预检（元素数 +1、成员长度、`lpSafeToAdd` 总字节），任一超标就转 btree。

## Conversion: expand and after bulk insert

`zsetConvertAndExpand()` 是唯一的总入口，8.12 支持的方向是 listpack→btree、skiplist→btree、btree/skiplist→listpack：

```c
void zsetConvertAndExpand(robj *zobj, int encoding, unsigned long cap) {
    ...
    if (zobj->encoding == OBJ_ENCODING_LISTPACK) {
        ...
        if (encoding == OBJ_ENCODING_BTREE) {
            zbtreeSet *bt = zbtreeCreate();
            /* ZADD's hint counts its arguments, which can be fewer than the
             * existing members after a listpack limit is lowered. */
            unsigned long length = zzlLength(zl);
            if (cap < length) cap = length;
```

注意这段注释点出的坑：把 `zset-max-listpack-entries` 调小之后，存量 listpack 里已有的成员数可能比 `ZADD` 传进来的 hint 还多，所以扩容前要取 `max(cap, 实际长度)`，否则哈希索引会按偏小的容量建表。

批量落库后的收尾是 `zsetConvertAfterBulkInsert()`，`ZRANGESTORE`、`ZUNIONSTORE`、`ZINTERSTORE`、`ZDIFFSTORE` 与 GEO 写路径都走它：

```c
void zsetConvertAfterBulkInsert(robj *zobj, size_t maxelelen, size_t totelelen) {
    if (zobj->encoding == OBJ_ENCODING_LISTPACK) return;
    unsigned long length = zsetLength(zobj);
    if (length <= server.zset_max_listpack_entries &&
        maxelelen <= server.zset_max_listpack_value &&
        lpSafeToAdd(NULL, totelelen))
    {
        zsetConvert(zobj,OBJ_ENCODING_LISTPACK);
    } else if (zobj->encoding == OBJ_ENCODING_SKIPLIST) {
        zsetConvert(zobj,OBJ_ENCODING_BTREE);
    }
}
```

两个结论：结果够小就降回 listpack（三件套同时满足才降）；结果不够小、但中间态是 skiplist 的，收尾时补一次 skiplist→btree。

聚合这条路上还有一个更狠的优化：`ZUNIONSTORE` 一族在 dict 填满、score 定型之后就先判编码，如果结果注定进不了 listpack，它连跳表都不建，直接把成员排一遍序批量灌进 btree：

```c
        /* Step 2: dict is fully filled and scores are final, so length,
         * maxelelen and totelelen already reflect the final result -- decide
         * the encoding now, before paying for a skiplist link pass.
         ...
         * Only safe when dstkey is set (ZUNIONSTORE): the STORE-less ZUNION
         * variant reuses this exact accumulation code but replies straight
         * off dstzset->zsl's linked list a few lines below, so it must keep
         * getting a real, linked skiplist. */
```

这段注释把 skiplist 在 8.12 的残留位置讲清楚了：**带 STORE 的聚合不再需要跳表**，能省掉「先建跳表、再整表重走一遍灌 btree、最后拆跳表」的两趟；**不带 STORE 的 `ZUNION`/`ZINTER`/`ZDIFF` 仍然要真跳表**，因为它们直接沿 `zsl` 的链表把结果回给客户端。

RDB 这条路也不再经过 skiplist。加载旧 `RDB_TYPE_ZSET` / `RDB_TYPE_ZSET_2` 时直接建 btree 并预扩容，边读边插，最后统一收尾：

```c
        /* Decide listpack eligibility only after seeing every member. A
         * temporary listpack would normalize -0 before a later long member
         * promotes the object, changing the final B+tree's score bits. */
        o = createZsetBtreeObject();
        if (!zbtreeTryReserve(o->ptr, zsetlen)) {
```

注释里那个 `-0` 的细节值得一读：如果先塞临时 listpack、超阈值再升 btree，中间那次 listpack 往返会把 `-0` 归一成 `0`，score 的位模式就变了。8.12 选择「一律先建 btree、最后够小才降 listpack」，路径单向，不产生中间形态。加载结束仍会调一次 `zsetConvertAfterBulkInsert()`，把小于阈值的结果降回 listpack——所以 RDB 里的大 zset 读出来是 btree，小 zset 读出来还是 listpack。

## What Each Encoding Costs

同一台机器自编译两个版本，`ZADD` 逐个写入后看 `MEMORY USAGE`：

| 规模 | 8.10.2（skiplist） | 8.12.2（btree） | 变化 |
| :-- | :-- | :-- | :-- |
| 10 万成员（成员名 `m1…m100000`） | 8,507,260 B | 2,145,621 B | −74.8% |
| 20 万成员 | —（仍是 skiplist） | 4,342,005 B | — |

省下来的主要是三块：哈希 entry 不再各存成员指针与完整 hash、成员本体只存一份、score 用位打包差值。代价是复杂度从「跳表随机层数」变成 B+ 树的分裂合并，代码量与边界条件都更多——这也是它晚了这么多年才进主线的现实原因。

## Which Encoding You Get

`OBJECT ENCODING` 实测（8.12.2，默认阈值 128 / 64）：

| 操作 | 结果编码 | 说明 |
| :-- | :-- | :-- |
| `ZADD` 2 个成员 | `listpack` | 阈值内 |
| `ZADD` 逐个灌 2 万 / 10 万 | `btree` | 建库即超标，`zsetTypeCreate` 直接给 btree |
| `ZRANGESTORE` 源 1000 成员 | `btree` | 结果集超标 |
| `ZRANGESTORE` 源裁到 50 成员 | `listpack` | `zsetConvertAfterBulkInsert` 降级 |
| `ZUNIONSTORE` 源 1000 / 50 成员 | `btree` / `listpack` | 同上，聚合落库后回判 |
| 原键 `ZREMRANGEBYRANK` 裁到 50 | `btree` | 删除路径不降级，只减元素 |
| `GEOADD` 小集合 | `listpack` | GEO 就是 zset，共用同一套编码 |
| `COPY` 一个大 zset | 与原键一致 | `zsetDup()` 显式保持编码，btree 走 `zbtreeDup()` |

最后两行值得单独记：**「删到很小」和「算出来很小」是两种命运**。想真正把大键收回 listpack，要么重建（`ZRANGESTORE` 到新键再改名），要么等一次 RDB 加载——RDB 里 btree 与 skiplist 都以元素列表形式落盘，加载时按规模重新定型。

## Summary

- 8.12.2 的 zset 三种编码：`LISTPACK`（小对象）、`BTREE`（大对象默认）、`SKIPLIST`（遗留，只在聚合中间态与 `COPY` 兼容分支出现）。
- `zsetTypeCreate()` 只看两个 hint：成员数与首个成员长度；超阈值直接给 `zbtreeSet`，不再建 dict + skiplist。
- `zbtreeSet` 是「窄哈希索引 + score B+ 树」：索引 entry 只存 1 字节 tag 与 leaf 编号，成员本体归树独占；叶内 score 用保序整数 + 位打包差值。
- 转换有两条收口：插入期 `zsetConvertAndExpand`（listpack→btree），批量落库后 `zsetConvertAfterBulkInsert`（太小降 listpack、skiplist 补转 btree）；`ZUNIONSTORE` 一族在结果注定超阈值时直接批量灌 btree，跳过跳表。
- RDB 加载直接建 btree（避免 `-0` 被 listpack 归一），收尾再决定是否降回 listpack。
- 10 万成员场景 btree 比 skiplist 省约 75% 内存；删除裁小不会自动降级。

## Links

- [Redis Struct 总纲](/docs/CS/DB/Redis/struct/struct.md?id=sorted-sets)
- [Skiplist（遗留编码）](/docs/CS/DB/Redis/struct/skiplist.MD)
- [Listpack](/docs/CS/DB/Redis/struct/listpack.md)
- [Hash](/docs/CS/DB/Redis/struct/hash.md)
- [Geo（基于 zset 实现）](/docs/CS/DB/Redis/struct/geo.md)

## References

- <https://github.com/redis/redis/blob/8.12.2/src/t_zset.c>
- <https://github.com/redis/redis/blob/8.12.2/src/zset_btree.c>
- <https://github.com/redis/redis/blob/8.12.2/src/zset_btree.h>
- <https://github.com/redis/redis/blob/8.12.2/src/object.h>
- <https://redis.io/docs/latest/develop/data-types/sorted-sets/>
