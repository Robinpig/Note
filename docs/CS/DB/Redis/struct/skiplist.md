# Redis Skiplist: Source Deep Dive

## Introduction

跳表是 Sorted Set 曾经的有序索引：按 `score` 排序，`score` 相同再按成员（sds）字节序。它与 dict 一起组成 `zset` 对象——dict 负责 O(1) 查成员，跳表负责范围查询与 rank。

> 版本基线：Redis 8.12.2。以下片段均取自该 tag，路径为 `src/` 相对路径。

8.12 起大集合改由 B+ 树承载（见 [Sorted sets](/docs/CS/DB/Redis/struct/zset.MD)），跳表本身没有改动，但**身份变了**：它不再是常规落点，只作为聚合的中间态存在。读它仍然有必要，理由有三个：

- 线上还会遇到它。带 STORE 的聚合在结果够小时先建跳表、收尾再转 listpack；不带 STORE 的 `ZUNION`/`ZINTER`/`ZDIFF` 生成的结果对象就是真跳表，`ZRANGE` 的返回顺序直接来自它的 level 0 链表。
- 存量 RDB 与老监控记忆里全是它。8.12.2 读取 `RDB_TYPE_ZSET` / `RDB_TYPE_ZSET_2` 时已经直接建 btree，但 8.10 及以前落盘的对象、以及旧版 `MEMORY USAGE` 基线数字仍然是跳表口径。
- 它是理解 btree 的参照物。跳表用「随机层数 + 指针」换实现简单，B+ 树用「定长页 + 计数」换内存与缓存局部性，两者解决的是同一个问题。

节点结构在 8.12.2 没有变化，三处旧版会踩空的细节都还在：

- **`ele` 不是独立字段**：sds 被嵌进节点分配（`node + level[] + embedded sds` 一块内存），`zskiplistNode` 里已没有 `sds ele`，靠 `zslGetNodeElement(node)` 按偏移取。
- **`level[0].span` 被复用**：普通节点 level 0 的 `span` 不存跨度，而存 `zskiplistNodeInfo`（内嵌 sds 偏移 + 层数）；真正的 level-0 跨度由代码推导。
- **`zskiplist` 多了 `alloc_size`**：整条跳表的分配字节数，`zslCreate`/`zslFree` 用 `zmalloc_usable` 系列记账。

## Where Skiplist Still Runs

`createZsetObject()`（返回 `dict + zskiplist`）在 8.12.2 的调用点只剩聚合这一处，而且带 STORE 的聚合还会主动绕开它：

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

翻译成运维能用的结论：

| 场景 | 8.12.2 内部实际编码 | 会不会看到 skiplist |
| :-- | :-- | :-- |
| `ZADD` 大集合 | 直接 `zbtreeSet` | 不会 |
| `ZRANGESTORE` 大结果 | 建 btree 后批量追加 | 不会 |
| `ZUNIONSTORE` / `ZINTERSTORE` / `ZDIFFSTORE` 大结果 | 排好序直接灌 btree，连跳表都不建 | 不会 |
| 同上，小结果 | 建跳表累积 → 收尾转 listpack | 建了又拆，看不到 |
| `ZUNION` / `ZINTER` / `ZDIFF`（无 STORE） | 真跳表，沿 `zsl` 链表回包 | **会**，临时对象不落库 |
| RDB 加载旧 zset | `createZsetBtreeObject` + 预扩容 | 不会 |
| `COPY` 已有 skiplist 键 | `zsetDup` 的 skiplist 分支保留 | 实际几乎不可达 |

`ZUNION` 那行是设计上不得不留的口子：结果要按分数顺序直接写给客户端，最省事的做法就是让聚合过程天然产出一条有序链表，跳表正好满足，且不需要像 B+ 树那样为「建完立刻销毁」再写一条批量构建路径。

## Structure: zskiplistNode / zskiplist

```c
/* Node info placed in level[0].span since it's unused at level 0 (static assert verified) */
typedef struct zskiplistNodeInfo {
    uint16_t sdsoffset;  /* Offset from node start to sds data (after sds header) */
    uint8_t levels;      /* Number of levels in this node (1-32) */
    uint8_t reserved;
} zskiplistNodeInfo;

typedef struct zskiplistNode {
    double score;
    struct zskiplistNode *backward;
    struct zskiplistLevel {
        struct zskiplistNode *forward;
        /* Span is the number of elements between this node and the next node at this level.
         * At level 0, span is repurposed to store zskiplistNodeInfo for regular nodes, */
        unsigned long span;
    } level[];
    /* sds ele is embedded after level[] array (assist zslGetNodeElement(node) to access it) */
} zskiplistNode;
```

```c
typedef struct zskiplist {
    struct zskiplistNode *header, *tail;
    unsigned long length;
    int level;
    size_t alloc_size;
} zskiplist;

typedef struct zset {
    dict *dict;
    zskiplist *zsl;
} zset;
```

![跳表的层、跨度与节点布局](img/skiplist-levels.svg)

图读法：竖着看是节点的层数（随机），横着看是每层的有序单链；每条箭头上的数字是该层的 `span`，从 header 一路把 span 加起来就是目标的名次。下方是最容易看错的地方——`span` 只有 level ≥ 1 才真的是跨度。

## Create: zslCreate / zslCreateHeaderNode

表头用 `ZSL_OFFSET_NO_ELE` 哨兵表示「无内嵌 sds」，并对 `alloc_size` 记账；普通节点 `zslCreateNode` 把 sds 用 `sdsnewplacement` 嵌进同一块分配。

```c
/* Create a skiplist header node with ZSKIPLIST_MAXLEVEL levels */
static zskiplistNode *zslCreateHeaderNode(zskiplist *zsl) {
    size_t usable;
    zskiplistNode *zn = zmalloc_usable(sizeof(*zn) + ZSKIPLIST_MAXLEVEL * sizeof(struct zskiplistLevel), &usable);

    /* Initialize all fields */
    zn->score = 0;
    zn->backward = NULL;

    /* Initialize all level pointers and spans */
    for (int j = 0; j < ZSKIPLIST_MAXLEVEL; j++) {
        zn->level[j].forward = NULL;
        zn->level[j].span = 0;  /* Will be overwritten for level[0] below */
    }

    /* Use ZSL_OFFSET_NO_ELE as sentinel to indicate no embedded sds (header node) */
    zslSetNodeInfo(zn, ZSKIPLIST_MAXLEVEL, ZSL_OFFSET_NO_ELE);

    /* Track allocation size */
    zsl->alloc_size += usable;

    return zn;
}
```

```c
/* Create a new skiplist. */
zskiplist *zslCreate(void) {
    zskiplist *zsl;
    size_t zsl_size;

    zsl = zmalloc_usable(sizeof(*zsl), &zsl_size);
    zsl->level = 1;
    zsl->length = 0;
    zsl->alloc_size = zsl_size;
    zsl->header = zslCreateHeaderNode(zsl);
    zsl->header->backward = NULL;
    zsl->tail = NULL;
    return zsl;
}
```

## Insert: zslInsert

插入拆成两步：`zslCreateNode` 分配节点并生成随机层数，`zslInsertNode` 找位置、改 forward/backward/span，`zslInsert` 只做编排。聚合里那条「dict 已填满、只需按 dict 顺序逐个上链」的路径直接调 `zslInsertNode`，省掉一次重复查重。

```c
zskiplistNode *zslInsert(zskiplist *zsl, double score, sds ele) {
    int level;

    serverAssert(!isnan(score));

    /* we assume the element is not already inside, since we allow duplicated
     * scores, reinserting the same element should never happen since the
     * caller of zslInsert() should test in the hash table if the element is
     * already inside or not. */
    level = zslRandomLevel();
    zskiplistNode *node = zslCreateNode(zsl, level, score, ele);
    zslInsertNode(zsl, node);
    return node;
}
```

`zslInsertNode` 用 `update[]` 记录每层待改前驱、`rank[]` 累加跨度：

```c
    zskiplistNode *update[ZSKIPLIST_MAXLEVEL];  /* Nodes that will point to the new node at each level */
    unsigned long rank[ZSKIPLIST_MAXLEVEL];     /* Rank (0-based) at each level during traversal */
    zskiplistNode *x;
    int i, level;
    double score = node->score;
    sds ele = zslGetNodeElement(node);
    level = zslGetNodeInfo(node)->levels;
    serverAssert(!isnan(score));
```

## Random Level

```c
/* Returns a random level for the new skiplist node we are going to create.
 * The return value of this function is between 1 and ZSKIPLIST_MAXLEVEL
 * (both inclusive), with a powerlaw-alike distribution where higher
 * levels are less likely to be returned. */
static int zslRandomLevel(void) {
    static const int threshold = ZSKIPLIST_P*RAND_MAX;
    int level = 1;
    while (random() < threshold)
        level += 1;
    return (level<ZSKIPLIST_MAXLEVEL) ? level : ZSKIPLIST_MAXLEVEL;
}
```

`ZSKIPLIST_P = 0.25`，期望层数 $E = 1/(1-p) \approx 1.33$：绝大多数节点只有一层，能上到三层以上的约 1/16。这也是跳表内存开销的来源——10 万成员时约 8.5 MB，比同规模的 btree 多三倍以上。

## Delete / Update: zslUnlinkNode / zslDelete / zslUpdateScore

删除拆成「断链」与「释放」：`zslUnlinkNode` 改 span/forward/backward 并可能降低跳表高度，`zslDelete` 定位后断链再 `zslFreeNode`。跨度通过 `zslIncrNodeSpanAtLevel` / `zslDecrNodeSpanAtLevel` 操作，不直接读写 `span`（level 0 的槽位已被复用）。

```c
static void zslUnlinkNode(zskiplist *zsl, zskiplistNode *x, zskiplistNode **update) {
    int i;
    for (i = 0; i < zsl->level; i++) {
        if (update[i]->level[i].forward == x) {
            zslIncrNodeSpanAtLevel(update[i], i, zslGetNodeSpanAtLevel(x, i) - 1);
            update[i]->level[i].forward = x->level[i].forward;
        } else {
            zslDecrNodeSpanAtLevel(update[i], i, 1);
        }
    }
    if (x->level[0].forward) {
        x->level[0].forward->backward = x->backward;
    } else {
        zsl->tail = x->backward;
    }
    while(zsl->level > 1 && zsl->header->level[zsl->level-1].forward == NULL) {
        zsl->header->level[zsl->level-1].span = 0;
        zsl->level--;
    }
    zsl->length--;
}
```

`zslUpdateScore(zskiplist *zsl, zskiplistNode *node, double newscore)` 直接传节点指针：新 score 不改变位置就原地更新，否则断链重插；**节点指针始终不变**，所以 dict 不需要更新。

## Skiplist vs B+ Tree

同一件事的两种做法，差异集中在「内存怎么花」和「顺序怎么维护」：

| 维度 | skiplist（`zset`） | B+ tree（`zbtreeSet`） |
| :-- | :-- | :-- |
| 查分数 | dict，O(1) | 窄哈希索引，O(1)，entry 只存 1B tag + leaf 编号 |
| 范围与 rank | 每层指针 + `span` 累加 | 内页存「子树计数」，树上二分 |
| 单元素开销 | 节点独立分配、平均 1.33 层指针、dict entry 带完整 key/hash | 记录塞进 4095 字节的页，成员 ≥ 320 字节才独立分配 |
| 10 万成员实测 | 8,507,260 B | 2,145,621 B（−74.8%） |
| 缓存行为 | 指针跳转，随机访问 | 页内连续，范围扫描友好 |
| 实现成本 | 低，随机层数天然平衡 | 高，分裂/合并/defrag/增量扩容都要写 |
| 8.12.2 角色 | 聚合中间态 | 大集合唯一落点 |

两者在 8.12.2 共享同一个对外语义：编码换了，`ZADD` 的 `NX`/`XX`/`GT`/`LT`/`INCR` 判定顺序、`ZRANGE` 的边界规则、`ZRANK` 的名次口径都没变。所以升级后能观察到的差异只有两个：`OBJECT ENCODING` 从 `skiplist` 变成 `btree`，以及同一份数据的内存占用明显下降。

## Summary

- 8.12.2 里跳表不再是常规编码：大集合直接落 btree，RDB 加载也直接建 btree。
- 跳表残留的位置是聚合：无 STORE 的 `ZUNION`/`ZINTER`/`ZDIFF` 必须用真跳表回包；带 STORE 的大结果会跳过跳表直接灌 btree。
- 节点结构未变——sds 内嵌、`level[0].span` 复用存节点信息、`alloc_size` 记账，读 `span` 必须走 `zslGetNodeSpanAtLevel`。
- 相对 btree，跳表的优势只剩实现简单；同规模内存多三倍以上，这是 8.12 换实现的主要动因。

## Links

- [Sorted sets](/docs/CS/DB/Redis/struct/zset.md)
- [SDS](/docs/CS/DB/Redis/struct/SDS.md)
- [Redis Struct 总纲](/docs/CS/DB/Redis/struct/struct.md)
- [Listpack](/docs/CS/DB/Redis/struct/listpack.md)

## References

- <https://github.com/redis/redis/blob/8.12.2/src/t_zset.c>
- <https://github.com/redis/redis/blob/8.12.2/src/server.h>
- <https://github.com/redis/redis/blob/8.12.2/src/zset_btree.c>
