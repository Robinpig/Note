# Redis Vector Set

## Introduction

Vector Set 是 8.0 起随发行版内建的模块类型：一个 key 装一整张 **HNSW 近似最近邻图**，元素是「名字 + 向量 + 可选 JSON 属性」三元组，`VSIM` 按向量相似度取前 N 条，可以再用 `FILTER` 对属性做标量过滤——即**向量召回与标量过滤在同一条命令里完成**。

它不是一个外部 `.so`：`MODULE LIST` 里显示 `name vectorset` / `ver 1` / `path` 为空，说明模块编译在发行版内、由内置配置加载；`TYPE` 对这个 key 返回 `vectorset`，`OBJECT ENCODING` 返回 `raw`（内存里就是 HNSW + 量化字节，没有 listpack 之类的紧凑编码可选）。

```text
127.0.0.1:6394> MODULE LIST
name
vectorset
ver
1
path

127.0.0.1:6394> TYPE demo
vectorset
127.0.0.1:6394> OBJECT ENCODING demo
raw
```

版本节点：8.0 引入（`Redis.md` 版本表里标着 beta），8.2 补 `VISMEMBER`，8.4 补 `VRANGE`，到 8.12.2 共 13 条命令。**8.12.2 对它有两次加固**（都在模块源码里，不是命令层变化）：RDB 载入时对序列化节点参数个数做上界校验，以及 JSON 解析器对未终止转义序列的越界防护——详见 [Persistence](#persistence-and-replication)。

定位上要跟 [RediSearch](/docs/CS/DB/Redis/RediSearch.md) 的向量索引区分开：Vector Set 是**一个 key 一个扁平集合、零索引构建、写入即可查**；RediSearch 是**文档模型 + 多字段索引 + 混合查询**。两者的取舍见 [Where It Fits](#where-it-fits)。

![Vector Set 的分层图、量化与线程模型](img/vset-hnsw.svg)

图读法：左上是一个 key 的内部——三层 HNSW，第 0 层才是全集；右上放大单个节点，元素名、量化向量、JSON 属性分开存放；下方两条线是写与读的线程路径，写永远在主线程，读默认走模块线程、受 32 个读槽位约束。

## Type and Layout

一个 key 对应一个 `vsetObject`：图本体、元素名到节点的字典、可选的投影矩阵，另外挂一把销毁安全锁和两个计数。

```c
/* modules/vector-sets/vset.c */
struct vsetObject {
    HNSW *hnsw;                 // Proximity graph.
    RedisModuleDict *dict;      // Element -> node mapping.
    float *proj_matrix;         // Random projection matrix, NULL if no projection
    uint32_t proj_input_size;     // Input dimension after projection.
                                  // Output dimension is implicit in
                                  // hnsw->vector_dim.
    pthread_rwlock_t in_use_lock; // Lock needed to destroy the object safely.
    uint64_t id;                // Unique ID used by threaded VADD to know the
                                // object is still the same.
    uint64_t numattribs;        // Number of nodes associated with an attribute.
    atomic_int thread_creation_pending; // Number of threads that are currently
                                        // pending to lock the object.
};

/* Each node has two associated values: the associated string (the item
 * in the set) and potentially a JSON string, that is, the attributes, used
 * for hybrid search with the VSIM FILTER option. */
struct vsetNodeVal {
    RedisModuleString *item;
    RedisModuleString *attrib;
};
```

几个直接后果：

- **元素名是主键**。`dict` 让 `VEMB` / `VISMEMBER` / `VSETATTR` / `VREM` 都是 O(1) 查找，完全不走图；图只在 `VSIM` 时用。
- **属性是原始 JSON 字符串，模块不解析也不建索引**。`VSETATTR` 只是替换这个字符串，真正的解析发生在 `FILTER` 求值那一刻（表达式引擎内嵌的 `fastjson`）。所以给属性加字段不需要任何 DDL，也不占额外索引内存。
- **写入是「删了再插」**。同名元素再次 `VADD` 时走的是 `update` 分支：先 `hnsw_delete_node` 再 `hnsw_insert`，节点的图位置会重算——这不是原地改向量。

```c
/* modules/vector-sets/vset.c, vectorSetInsert() */
    hnswNode *node = RedisModule_DictGet(o->dict,val,NULL);
    if (node != NULL) {
        if (update) {
            /* Wait for clients in the background: background VSIM
             * operations touch the nodes attributes we are going
             * to touch. */
            vectorSetWaitAllBackgroundClients(o,0);

            struct vsetNodeVal *nv = node->value;
            /* Pass NULL as value-free function. We want to reuse
             * the old value. */
            hnsw_delete_node(o->hnsw, node, NULL);
            node = hnsw_insert(o->hnsw,vec,qvec,qrange,0,nv,ef);
```

- **首次创建时定的参数成了硬约束**。量化方式、`M`、维度、是否带投影，后续 `VADD` 必须完全一致，否则整条命令报错；`REDUCE` 也不能事后追加。这意味着**建错了 key 只能重建**（`VREM` 清空元素不会重置这些参数）。

```text
ERR asked quantization mismatch with existing vector set
ERR asked M value mismatch with existing vector set
ERR Vector dimension mismatch - got 2 but set has 3
ERR cannot add projection to existing set without projection
ERR projection dimension mismatch with existing set
```

## HNSW Graph

图是标准的多层 HNSW：上层稀疏、用来跳远，第 0 层装全集且邻居上限翻倍。节点结构里最值得注意的不是 `vector` 而是 `visited_epoch`——**它是每节点固定开销的大头**。

```c
/* modules/vector-sets/hnsw.h */
typedef struct hnswNode {
    uint32_t level;         /* Node's maximum level */
    uint64_t id;            /* Unique identifier, may be useful in order to
                             * have a bitmap of visited notes to use as
                             * alternative to epoch / visited_epoch.
                             * Also used in serialization in order to retain
                             * links specifying IDs. */
    void *vector;           /* The vector, quantized or not. */
    float quants_range;     /* Quantization range for this vector:
                             * min/max values will be in the range
                             * -quants_range, +quants_range */
    float l2;               /* L2 before normalization. */

    /* Last time (epoch) this node was visited. We need one per thread.
     * This avoids having a different data structure where we track
     * visited nodes, and costs memory per node. */
    uint64_t visited_epoch[HNSW_MAX_THREADS];
```

`HNSW_MAX_THREADS` 是 32，所以每个节点光这一项就是 `32 × 8 = 256` 字节，与维度无关。加上模块文档说的「平均每节点 `M*2 + M*0.33` 个指针」和元素名字符串，**小向量集合的每元素成本主要由图结构和线程槽决定，而不是向量本身**——这是 Vector Set 比想象中吃内存的根因，也是模块文档建议「先降 `M`、再用高 `EF` 补精度」的理由。

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `HNSW_DEFAULT_M` | 16 | `VADD` 未给 `M` 时的连接度；第 0 层上限 `M*2` |
| `HNSW_MAX_LEVEL` | 16 | 节点能到达的最大层数 |
| `HNSW_MAX_THREADS` | 32 | 并发读槽位，同时决定 `visited_epoch` 数组长度 |
| `VSET_MAX_VECTOR_DIM` | 65536 | 向量维度上限（`1<<16`） |
| `VSET_DEFAULT_C_EF` | 200 | 建图时的候选搜索努力度 |
| `VSET_DEFAULT_SEARCH_EF` | 100 | `VSIM` 未给 `EF` 时的默认值 |

`VSIM` 的 `EF` 不是照搬：实际取值是 `max(EF, COUNT)`，再被节点总数截断——`COUNT` 大于 `EF` 时自动放大，否则「要 100 条只搜 100 个候选」会明显掉召回。

```c
/* modules/vector-sets/vset.c, VSIM_execute() */
    if (ef == 0) ef = VSET_DEFAULT_SEARCH_EF;
    if (count > ef) ef = count;
```

图是**整体存盘、整体载回**的：RDB 里存的是图结构本身（节点索引 + 邻居关系），载入不需要重建索引。模块文档给的口径是「300 万条 300 维向量，载回内存约 15 秒」——这是模块自述数据，可作量级参考，但换机器要重测。

## Quantization

向量在进图之前就被量化，三档可选，**默认 `Q8`**（`VADD` 不写量化选项时 `quant_type` 初值即 `HNSW_QUANT_Q8`）。

| 选项 | 存储 | 相对 FP32 的向量内存 | 召回影响 | 适用 |
| :--- | :--- | :--- | :--- | :--- |
| `NOQUANT` | 4 字节/维 | 1× | 无损失 | 需要精确复现、维度很小的场景 |
| `Q8`（默认） | 1 字节/维 + 每向量一个 range | ÷4 | 模块文档称「几乎总是赢」，损失极小 | 绝大多数场景 |
| `BIN` | 1 比特/维 | ÷32 | 同样参数下可从 95% 掉到 80% | 超大集合、只求粗召回 |

量化不是「压缩后精度全丢」：`Q8` 存的是 int8 分量加一个 `quants_range`（节点结构里的 `quants_range` 字段），还原时按范围线性放大；`BIN` 把每维压成符号位，距离计算退化成对位做 popcount（模块里自带 `bit_count()` 的便携实现）。

`VINFO` 的 `quant-type` 直接回量化名（`int8` / `bin` / `fp32`），`VEMB ... RAW` 则把量化后的原始字节摊开给你看：

```c
/* modules/vector-sets/vset.c, VEMB_RedisCommand() */
    if (raw_output) {
        int output_qrange = vset->hnsw->quant_type == HNSW_QUANT_Q8;
        RedisModule_ReplyWithArray(ctx, 3+output_qrange);
        RedisModule_ReplyWithSimpleString(ctx, vectorSetGetQuantName(vset));
        RedisModule_ReplyWithStringBuffer(ctx, node->vector, hnsw_quants_bytes(vset->hnsw));
        RedisModule_ReplyWithDouble(ctx, node->l2);
        if (output_qrange) {
            RedisModule_ReplyWithDouble(ctx, node->quants_range);
        }
```

即 `RAW` 回 4 元组（`Q8`）或 3 元组（`NOQUANT` / `BIN`）：量化名、字节串、归一化前的 L2 范数、（`Q8`）量化范围。不带 `RAW` 时回的是**反量化后的 double 数组**，长度等于 `vector-dim`。

## Dimensionality Reduction

`REDUCE dim` 用随机投影把输入向量压到 `dim` 维后再进图：`projection-input-dim` 记原始维度，`vector-dim` 记压缩后维度，没有投影时前者为 0。**投影矩阵必须与 key 一起持久化**，否则载入后无法再接受原始维度的输入。

约束很硬：`REDUCE` 只能出现在 `VADD` 的向量之前（`VADD key REDUCE 50 VALUES ...`），且 `output_dim > input_dim` 直接判为非法投影矩阵；RDB 载入时报错串是 `Invalid projection matrix dimensions: input_dim=%u, output_dim=%u (max allowed %u)`。

代价要用实测说话。模块文档给了一组 word2vec 300 万条的对照（**模块文档口径，非本库实测**），同一份 ground truth 下 top-10 的平均召回：

| key | 平均召回 | 说明 |
| :--- | :--- | :--- |
| `word_embeddings_int8` | 95.98% | 不降维、`TRUTH` 之外的同 key 结果 |
| `word_embeddings_reduced_100` | 40.20% | 300 → 100 维，丢 66% 信息 |
| `word_embeddings_reduced_50` | 24.42% | 300 → 50 |
| `word_embeddings_reduced_25` | 14.31% | 300 → 25 |
| `word_embeddings_bin` | 35.48% | 同为 300 维，改用二值量化 |

结论很反直觉：**对本来就小的向量（300 维）做投影，省下的内存远小于召回损失**——因为默认 `Q8` 下每维只占 1 字节。投影真正的适用面是 1024/2048 维这类大向量；在同等的「省内存」目标下，二值量化往往比降维更划算（÷32 对 ÷3）。

## Commands

13 条命令，全部是**单 key 命令**（key 位置固定在第 1 个参数），所以 Cluster 下按那个 key 的 slot 路由，不需要跨节点聚合。

| 命令 | since | 作用 | key/元素不存在时 |
| :--- | :--- | :--- | :--- |
| `VADD` | 8.0.0 | 加元素（含 `REDUCE`/量化/`M`/`EF`/`SETATTR`/`CAS`） | 创建 key，返回 1 |
| `VREM` | 8.0.0 | 删元素 | 返回 0 |
| `VSIM` | 8.0.0 | 向量检索（`COUNT`/`EPSILON`/`EF`/`FILTER`/`TRUTH`/`NOTHREAD`） | 空数组 |
| `VDIM` | 8.0.0 | 维度 | `ERR key does not exist` |
| `VCARD` | 8.0.0 | 元素个数 | 返回 0 |
| `VEMB` | 8.0.0 | 取元素的向量（可 `RAW`） | `nil` |
| `VLINKS` | 8.0.0 | 取元素各层邻居（可 `WITHSCORES`） | `nil` |
| `VINFO` | 8.0.0 | 9 字段元信息 | `nil` 数组 |
| `VSETATTR` | 8.0.0 | 设属性，空串=删属性 | 返回 0 |
| `VGETATTR` | 8.0.0 | 取属性 | `nil` |
| `VRANDMEMBER` | 8.0.0 | 随机抽样，负数可重复 | 无 `count` 回 `nil`，有则空数组 |
| `VISMEMBER` | 8.2.0 | 判存 | 返回 0 |
| `VRANGE` | 8.4.0 | 按元素名**字典序**取区间 | 空数组 |

「不存在时」这一列并不统一，是设计上的历史遗留：`VDIM` 直接报错，`VINFO` / `VEMB` 回 nil，`VCARD` / `VISMEMBER` 回 0。客户端封装时别统一假设成空数组。

`VADD` 的完整形态：

```text
VADD key [REDUCE dim] (FP32 | VALUES num) vector element
         [CAS] [NOQUANT | Q8 | BIN] [EF n] [SETATTR json] [M n]
```

- `FP32` 是二进制形式传向量（客户端序列化 float 数组），`VALUES num v1 v2 …` 是文本形式，两者二选一；`num` 必须等于维度或投影后的维度。
- `CAS`：把**候选邻居搜索**放线程，插入仍在主线程。对已存在的元素会自动退化为主线程同步路径（删节点会让线程侧的 CAS 状态失效）。
- `SETATTR`：随插入一起写属性；空串表示这次更新顺手删掉属性。只改属性不改向量用 `VSETATTR`。
- 返回 1 表示确实写入（新建或更新），0 表示没有变化。

`VSIM` 的完整形态：

```text
VSIM key (ELE | FP32 | VALUES num) vector_or_element
         [WITHSCORES] [WITHATTRIBS] [COUNT n] [EPSILON d]
         [EF n] [FILTER expr] [FILTER-EF n] [TRUTH] [NOTHREAD]
```

`ELE` 是「以已有元素为查询向量」——这条路径让「找相似」可以直接从元素出发，不必由客户端持有向量。

**相似度语义**是这块最容易读错的地方。内部距离是 `d = 1 - cos`（0 相同、2 相反），对外分数做了一次线性映射：

```c
/* modules/vector-sets/vset.c, VSIM_execute() */
        if (distances[i]/2 > epsilon) break;
        struct vsetNodeVal *nv = neighbors[i]->value;
        RedisModule_ReplyWithString(ctx, nv->item);
        arraylen++;

        /* If the user asked for multiple properties at the same time using
         * the RESP3 protocol, we wrap the value of the map into an N-items
         * array. Two for now, since we have just two properties that can be
         * requested.
         *
         * So in the case of RESP2 we will just have the flat reply:
         * item, score, attribute. For RESP3 instead item -> [score, attribute]
         */
        if (resp3 && withscores && withattribs)
            RedisModule_ReplyWithArray(ctx,2);

        if (withscores) {
            /* The similarity score is provided in a 0-1 range. */
            RedisModule_ReplyWithDouble(ctx, 1.0 - distances[i]/2.0);
        }
```

于是：

- `score = 1 - d/2 = (1 + cos)/2`，落在 `[0, 1]`：同一向量 1.0，正交 0.5，反向 0.0。
- `EPSILON` 比较的是 **`d/2`**（即 `1 - score`），不是 `score`。结果按距离升序，所以一旦超限就直接 `break`，后面的不会更近。想「只要相似度 ≥ 0.8」就写 `EPSILON 0.2`。
- 返回形状取决于协议：RESP2 是扁平数组（`item, score, attrib` 依次排列），RESP3 在带 `WITHSCORES`/`WITHATTRIBS` 时返回 **map**，值再包成 `[score, attrib]` 数组。客户端按 RESP2 解析却在 RESP3 连接上拿到 map，是这类命令的典型错位。

`VINFO` 回 9 字段 map（键依次是 `quant-type`、`hnsw-m`、`vector-dim`、`projection-input-dim`、`size`、`max-level`、`attributes-count`、`vset-uid`、`hnsw-max-node-uid`），其中 `vset-uid` 是对象唯一 ID、`hnsw-max-node-uid` 是已用过的最大节点号——排查「图里到底有没有真的删掉」时，看 `size` 与 `hnsw-max-node-uid` 的差值即可。

## Filtered Search

`FILTER` 是对元素 JSON 属性的表达式求值，语法接近 JavaScript：支持 `.field` 路径、比较、`and` / `or` / `not`、四则与 `**`、`in` 数组、括号分组。只有求值为真的元素才进入结果，所以检索是「向量召回 + 标量过滤」一次完成。

```text
VSIM movies VALUES 3 0.5 0.8 0.2 FILTER '.year > 1950'
VSIM movies VALUES 3 0.5 0.8 0.2 FILTER '.year >= 1980 and .year < 1990'
VSIM movies VALUES 3 0.5 0.8 0.2 FILTER '.genre == "action" and .rating > 8.0'
VSIM movies VALUES 3 0.5 0.8 0.2 FILTER '.director in ["Spielberg", "Nolan"]'
VSIM movies VALUES 3 0.5 0.8 0.2 FILTER '(.year - 2000) ** 2 < 100 and .rating / 2 > 4'
```

两个必须知道的边界：

1. **没有属性的元素永远不命中**。过滤回调遇到 `attrib == NULL` 直接返回 0：

```c
/* modules/vector-sets/vset.c, vectorSetFilterCallback() */
    struct vsetNodeVal *nv = value;
    if (nv->attrib == NULL) return 0; // No attributes? No match.
```

所以「加了 `FILTER` 之后结果变少」并不一定是过滤条件太严——很可能是大部分元素压根没设属性。

2. **过滤会放大搜索成本**。图遍历本身是按距离贪心的，命中率低时得走更远；`FILTER-EF` 控制这次「努力度」，缺省值是 `COUNT × 100`（`VSIM_RedisCommand` 里紧挨着线程判定的一段）：

```c
/* modules/vector-sets/vset.c, VSIM_RedisCommand() */
    if (filter_ef == 0) filter_ef = count * 100; // Max filter visited nodes.
```

换句话说 `COUNT 10` + `FILTER` 默认最多探 1000 个节点。过滤条件越挑，越应该显式调大 `FILTER-EF`，否则返回条数会不足 `COUNT` 且不会报错。

表达式解析用模块内嵌的 `fastjson`，有 1000 层递归上限（防恶意 JSON 打爆栈）：

```c
/* modules/vector-sets/fastjson.c */
typedef unsigned short recursion_depth_t;

// Don't see much point in making the depth configurable by the caller
// Making it hardcoded to simplify the callers usage
// Used to avoid getting into a stack overflow in case of malicious json input
#define MAX_RECURSION_DEPTH_LIMIT 1000
```

## Threading Model

Vector Set 是 Redis 里少见的「模块自带线程池」的数据类型，其线程行为可以概括成一张对照表：

| 操作 | 默认线程 | 例外 |
| :--- | :--- | :--- |
| `VSIM` | 模块线程（每请求一个 pthread + 挂起客户端） | `NOTHREAD`、Lua、`MULTI`、复制路径、`vset-force-single-threaded-execution` 开启时退回主线程 |
| `VADD` | 主线程 | `CAS` 时**仅**候选邻居搜索走线程，插入仍主线程 |
| `VSETATTR` / 更新已有元素 | 主线程，但先等所有后台 `VSIM` 收尾 | — |

`VSIM` 的分支判定就是一行注释写明的四种情况：

```c
/* modules/vector-sets/vset.c, VSIM_RedisCommand() */
    int threaded_request = 1; // Run on a thread, by default.
    if (filter_ef == 0) filter_ef = count * 100; // Max filter visited nodes.

    /* Disable threaded for MULTI/EXEC and Lua, or if explicitly
     * requested by the user via the NOTHREAD option. */
    if (no_thread || VSGlobalConfig.forceSingleThreadExec ||
        (RedisModule_GetContextFlags(ctx) &
        (REDISMODULE_CTX_FLAGS_LUA | REDISMODULE_CTX_FLAGS_MULTI)))
    {
        threaded_request = 0;
    }
```

走线程时用 `BlockClient` 挂起客户端，主线程照常服务其它请求——**这就是 Vector Set 与「一个慢命令堵死 Redis」的分界**。但并发度有硬上限：HNSW 内部 32 个读槽位，先 `trylock` 全部，失败则按原子计数挑一个槽阻塞排队：

```c
/* modules/vector-sets/hnsw.c, hnsw_acquire_read_slot() */
    /* First try a non-blocking approach on all slots. */
    for (uint32_t i = 0; i < HNSW_MAX_THREADS; i++) {
        if (pthread_mutex_trylock(&index->slot_locks[i]) == 0) {
            if (pthread_rwlock_rdlock(&index->global_lock) != 0) {
                pthread_mutex_unlock(&index->slot_locks[i]);
                return -1;
            }
            return i;
        }
    }

    /* All trylock attempts failed, use atomic increment to select slot. */
    uint32_t slot = index->next_slot++ % HNSW_MAX_THREADS;
```

于是并发模型是「**线程数不封顶、入图并发封顶在 32**」：前 32 个请求并行，第 33 个开始排队，但**排的是模块线程，不是主线程**，主线程依旧不阻塞。真正的风险在于线程风暴——每请求一个 pthread，短查询打满时上下文切换成本会回来，这也是那个「强制单线程」配置存在的意义。

`NOTHREAD` 是反向操作：它让整条命令占住主线程直到搜索结束。模块文档的原话是「if you are in doubt, never use it」，只适合「极小集合 + 基准测试」两种场景。

锁的层次是「每槽位互斥锁 + 全局读写锁」：读请求拿全局读锁可并行，写（插入/删除）需要写锁。所以**大批量 `VADD` 与长 `VSIM` 会互相拖慢**，写入密集时把数据拆到多个 key 比调线程参数更有效。

## Persistence and Replication

Vector Set 走模块类型的标准三条通道：RDB 快照、AOF、复制。

```c
/* modules/vector-sets/vset.c, RedisModule_OnLoad() */
    RedisModuleTypeMethods tm = {
        .version = REDISMODULE_TYPE_METHOD_VERSION,
        .rdb_load = VectorSetRdbLoad,
        .rdb_save = VectorSetRdbSave,
        .aof_rewrite = NULL,
        .mem_usage = VectorSetMemUsage,
        .free = VectorSetFree,
        .digest = VectorSetDigest
    };

    VectorSetType = RedisModule_CreateDataType(ctx,"vectorset",0,&tm);
```

- 类型名 `"vectorset"`、编码版本 0；RDB 里存的是**图结构**（节点、邻居 ID、投影矩阵、每个节点的量化向量与属性），所以载入不重建索引。
- `aof_rewrite = NULL` 的含义要按模块 API 读：**AOF 重写时这个类型以 RDB 片段落盘**，而不是逐条命令重放。日常 AOF 追加仍是命令级（`VADD` 写成功后会 `ReplicateVerbatim`），两条路径并存。
- `digest` 让 `DEBUG DIGEST` 能覆盖它，主从校验时才看得见差异。
- 复制是**命令级传播**：`VSIM` 是只读命令不入 AOF/复制流；`VADD` / `VREM` / `VSETATTR` 按原命令传播，且**在复制路径上强制主线程执行**（见上节的 flag 判定），保证副本上的图状态与主库一致。

8.12.2 在这个模块上做了两处加固，都是「恶意/损坏输入」方向：

```c
/* modules/vector-sets/vset.c, VectorSetRdbLoad() */
        // Load node parameters back. Read as 64 bit (RedisModule_LoadUnsigned
        // returns uint64_t): truncating into a uint32_t here would let a
        // crafted count just above UINT32_MAX wrap to a small, valid-looking
        // value and bypass the bound check below.
        uint64_t params_count = RedisModule_LoadUnsigned(rdb);
        if (RedisModule_IsIOError(rdb)) {
            RedisModule_FreeString(NULL,ele);
            if (attrib) RedisModule_FreeString(NULL,attrib);
            RedisModule_Free(vector);
            goto ioerr;
        }

        /* Reject an implausible params_count from a corrupted or tampered
         * RDB before allocating: besides being invalid, params_count *
         * sizeof(uint64_t) would overflow size_t on 32 bit systems (leading
         * to an under-allocation and a heap overflow in the loop below) and
         * force a multi-gigabyte allocation on 64 bit systems. The bound is
         * the maximum a single node can legitimately encode; anything larger
         * is rejected by hnsw_insert_serialized() anyway. */
        if (params_count > HNSW_MAX_SERIALIZED_NODE_PARAMS) {
            RedisModule_LogIOError(rdb,"warning",
                "Invalid serialized node params count in RDB: %llu (max %llu)",
                (unsigned long long)params_count,
                (unsigned long long)HNSW_MAX_SERIALIZED_NODE_PARAMS);
            RedisModule_FreeString(NULL,ele);
            if (attrib) RedisModule_FreeString(NULL,attrib);
            RedisModule_Free(vector);
            goto ioerr;
        }
```

读成 64 位再比上界，避免「刚超过 `UINT32_MAX` 的计数截断成看起来合法的小值、绕过边界检查」，也避免 `params_count * 8` 在 32 位系统上溢出导致堆溢出。另一处是 JSON 解析器里对未终止转义序列的检查（`if (*p + 1 >= end) return 0;`），把越界读变成解析失败。

## Where It Fits

同样是「向量检索」，Vector Set 与 [RediSearch](/docs/CS/DB/Redis/RediSearch.md) 的向量字段是两套完全不同的取舍：

| 维度 | Vector Set | RediSearch `VECTOR` 字段 |
| :--- | :--- | :--- |
| 数据模型 | 一个 key = 一个扁平集合 | 一个索引 = 多个文档，每文档多字段 |
| 建索引 | 无，`VADD` 即可查 | `FT.CREATE` 声明 schema，写入后建索引 |
| 一致性 | 写完立刻可见 | 索引有滞后（异步索引时更明显） |
| 标量过滤 | `FILTER` 表达式打在元素 JSON 上 | `TAG` / `NUMERIC` / `TEXT` 索引，`FT.SEARCH` 组合条件 |
| 排序/聚合 | 只有相似度 | `SORTBY`、`FT.AGGREGATE` 分组统计 |
| 量化与降维 | 内建 `Q8`/`BIN` + `REDUCE` | 索引参数 `DIM`/`M`/`EF_CONSTRUCTION`，量化支持视版本而定 |
| 召回自检 | `TRUTH` 线性扫描直接算 recall | 无等价开关 |
| 规模上限 | 单 key 单图，靠客户端分片扩展 | 索引内部管理，支持多分片 |

选型上可以简化成一句话：**「只有向量 + 想立刻查 + 单集合」用 Vector Set；「已经是文档、要和文本/数值条件混查、要排序聚合」用 RediSearch。**

Vector Set 的扩展方式是显式的客户端分片：按元素名哈希拆到 `key0..keyN`（可分布在不同实例），检索时对每个 key 并发 `VSIM … WITHSCORES`，客户端按分数归并。模块文档把这套模式的收益边界写得很清楚——**读不线性扩**（每次查询都要问所有实例，只是小图更快），**写线性扩**（HNSW 插入比查询慢得多，分片能摊平）；同时它天然带来「部分实例不可达仍可返回近似结果」的可用性。

## Operations

**内存先算清楚**。`MEMORY USAGE` 实测（8.12.2，本机，两个 3 维元素）：

```text
127.0.0.1:6394> MEMORY USAGE demo
(integer) 4323
```

两个 3 维向量本身不到 10 字节，剩下的都是**对象骨架 + 每节点 256 字节的 `visited_epoch` + 邻居指针 + 元素名 sds**。所以小集合的单位成本几乎与维度无关；维度只在「每维 1 字节（`Q8`）」这一项上体现。做容量规划时按「节点数 × 常数项」估比按「向量字节数」估更准。

**唯一可调配置只有一条**，且是**不带前缀**注册的（`REDISMODULE_CONFIG_UNPREFIXED`），所以直接写 `CONFIG SET vset-force-single-threaded-execution yes`：

```c
/* modules/vector-sets/vset_config.c */
int RegisterModuleConfig(RedisModuleCtx *ctx) {
  // Numeric parameters
  RM_TRY(
    RedisModule_RegisterBoolConfig(
      ctx, "vset-force-single-threaded-execution", 0,
      REDISMODULE_CONFIG_UNPREFIXED,
      get_bool_config, set_bool_config, NULL,
      (void *)&(VSGlobalConfig.forceSingleThreadExec)
    )
  )
```

打开后 `VSIM` 与 `VADD CAS` 全部退回主线程，等于把「并发能力」和「延迟抖动」一起关掉——只在排查「到底是不是线程导致的问题」时临时开。

**权限要逐条授权**。模块命令不进入内置 ACL 分类：`ACL CAT write` / `read` / `slow` 里都搜不到 `VADD`（实测 8.12.2），`COMMAND INFO vadd` 的 flag 只有 `write denyoom module`。所以给业务账号授权必须点名命令，例如 `+vsim +vadd +vgetattr`，用 `+@write` 这种分类写法是授不到的。

**巡检三件套**：`VINFO` 看形态（量化、`M`、维度、`size`、`max-level`、`attributes-count`）；`VLINKS key element WITHSCORES` 看某节点的逐层邻居，能直接确认图有没有分层；`VSIM … TRUTH` 做 O(N) 线性扫描算真实 recall，与不带 `TRUTH` 的结果比对就是线上召回率。

**几个高频坑**：

| 现象 | 原因 | 处置 |
| :--- | :--- | :--- |
| 追加元素报量化/`M` 不匹配 | 建 key 时定的参数不可变 | 重建 key，或接受已有参数 |
| `FILTER` 后结果远少于 `COUNT` | 元素无属性，或 `FILTER-EF` 太小 | 补 `VSETATTR`；调大 `FILTER-EF` |
| 想用 `EPSILON 0.8` 卡相似度 | `EPSILON` 比的是 `1-score` | 改成 `EPSILON 0.2` |
| 写入高峰期延迟抖动 | 插入走主线程，与长 `VSIM` 争全局写锁 | 按元素哈希拆多 key/实例 |
| 内存远超向量体量 | 每节点 256B 的线程槽 + 邻居指针 | 降 `M`、提高 `EF` 换精度，或减少元素名长度 |
| `NOTHREAD` 之后整个实例卡住 | 它占主线程直到搜索完 | 生产禁写死该选项 |

## Links

- [RediSearch](/docs/CS/DB/Redis/RediSearch.md)
- [stack](/docs/CS/DB/Redis/stack.md)
- [struct 总纲](/docs/CS/DB/Redis/struct/struct.md)
- [memory](/docs/CS/DB/Redis/memory.md)
- [module](/docs/CS/DB/Redis/module.md)
- [Backup](/docs/CS/DB/Redis/Backup.md)

## References

- [Redis Vector sets](https://redis.io/docs/latest/develop/data-types/vector-sets/)
- [redis/redis 8.12.2 modules/vector-sets](https://github.com/redis/redis/tree/8.12.2/modules/vector-sets)
- [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320)
