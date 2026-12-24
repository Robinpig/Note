## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**。本页讲 **array 类型**：`OBJ_ARRAY`（类型 7）+ `OBJ_ENCODING_SLICED_ARRAY`（编码 13）、稀疏数组的内存布局、18 条 `AR*` 命令，以及它与 list / bitmap 的分工。
> 编码枚举总表见 [struct.md](/docs/CS/DB/Redis/struct/struct.md)；`TYPE` / `OBJECT ENCODING` 的返回口径见 [redisDb.md](/docs/CS/DB/Redis/redisDb.md)。

array 是 8.8 起新增的对外类型（`obj_type_name[]` 里排在 `stream` 之后、`bitmap` 之前），`TYPE key` 返回 `array`，`OBJECT ENCODING` 返回 `sliced-array`。

它解决的问题很具体：**索引空间是 64 位，但实际存的数据可能极度稀疏**。list 只能按下标紧凑追加，bitmap 只能按位且索引受字符串长度限制，两者都表达不了"我要在第 10 亿号位置放一个值，其余位置为空"。array 用两级目录 + 分片（slice）把这块空间切开，做到 `ARGET`/`ARSET` 是 O(1)，而内存只与实际填充量成正比。

## Compared with List and Bitmap

| 维度 | list | bitmap | array |
| :-- | :-- | :-- | :-- |
| 索引空间 | 0..N-1 紧凑 | 位偏移，受 512 MB 字符串限制 | 0..2^64-1 |
| 稀疏支持 | 不支持 | 支持但只能存 0/1 | 支持，空位不占内存 |
| 单点读写 | 头尾 O(1)，中间 O(N) | O(1) | O(1) |
| 值类型 | 二进制字符串 | 位 | 整数 / 浮点 / 短字符串 / 长字符串 |
| 典型用途 | 队列、时间线 | 签到、布尔标记 | 稀疏 ID、大索引滑窗、环形缓冲 |

一句话选型：**位置连续且元素多 → list；只要 0/1 → bitmap；位置稀疏或下标本身就是业务 ID → array**。

## Structure

`sparsearray.h` 的头注释把设计意图写全了：

```c
 * Sparse arrays are random-access sequences indexed by non-negative 64-bit
 * integers. They support O(1) get/set operations and efficient iteration.
 *
 * MEMORY LAYOUT
 * -------------
 * The array uses a two-level structure: a directory pointing to "slices",
 * which contain just a range of elements. For very large/sparse arrays, a
 * three-level "superdir" structure is used.
 *
 * SLICE TYPES
 * -----------
 * Each slice holds up to slice_size elements and can be:
 *
 * - Sparse: Sorted array of (offset, value) pairs. Memory-efficient when
 *   elements are scattered within the slice.
 *
 * - Dense: Contiguous array with a sliding window. Used when the slice
 *   has many elements.
```

外层句柄只有十来个字段，但每个都参与定位：

```c
typedef struct redisArray {
    uint64_t count;             /* Total non-empty items */
    uint64_t insert_idx;        /* Last insert index, or UINT64_MAX if none */
    uint64_t dir_alloc;         /* Flat directory length (flat mode) */
    uint64_t dir_highest_used;  /* Highest non-NULL slice index */
    uint64_t num_slices;        /* Number of allocated slices */
    size_t alloc_size;          /* Tracked total allocation (for slot stats) */
    uint32_t slice_size;        /* Slice size (power of two) */
    uint32_t sdir_len;          /* Superdir entries count */
    uint32_t sdir_cap;          /* Superdir capacity */
    uint32_t _pad;
    arSlice **dir;              /* Flat directory or NULL */
    arSDirEntry *superdir;      /* Super-directory or NULL */
} redisArray;
```

两个关键设计：

1. **`slice_size` 是 2 的幂**，所以"下标 → (分片号, 片内偏移)"就是一次移位和一次掩码，不需要除法。
2. **`dir` 与 `superdir` 二选一**。索引范围小的时候用扁平目录（一个指针数组），一旦最高下标把扁平目录撑得过大，就升级成三级结构：

```c
/* Superdir: fixed-size blocks of slice pointers. Each block holds 2048
 * pointers to actual array slices, which uses about 8 KB on 32-bit builds
 * and 16 KB on 64-bit builds. This keeps very large indices from forcing
 * catastrophic flat-directory growth. */
#define AR_SUPER_BLOCK_SLOTS      2048
```

没有这层，写入下标 `2^40` 会让扁平目录申请 8 TB 指针——这正是"稀疏"必须靠分片目录才成立的原因。

分片内部按"填充密度"自适应，阈值是一对参数：

```c
#define AR_SLICE_SIZE_DEFAULT     4096
#define AR_SLICE_SIZE_MIN         256
#define AR_SLICE_SIZE_MAX         65536
#define AR_SPARSE_KMAX_DEFAULT    10
#define AR_SPARSE_KMIN_DEFAULT    5
```

| 形态 | 存储 | 适合 |
| :-- | :-- | :-- |
| sparse | 有序的 `(offset, value)` 数组 | 片内元素少、散 |
| dense | 连续数组 + 滑动窗口 | 片内元素多、密 |

`kmax`/`kmin` 是滞回区间：元素数超过 `kmax` 才转 dense，低于 `kmin` 才退回 sparse，避免在临界点反复搬数据。

## Tagged Pointers

array 的元素不是统一的 `robj`，而是**指针大小的字**，低 2 位当 tag：

```c
 * 64-bit builds:
 *   Tag 00: arString pointer (heap-allocated, 8+ byte strings)
 *   Tag 01: Immediate signed integer in the 62-bit payload
 *   Tag 10: Immediate double (low 2 bits of the IEEE-754 payload cleared)
 *   Tag 11: Inline small string (0-7 bytes)
 *
 * 32-bit builds:
 *   Tag 00: arString pointer
 *   Tag 01: Immediate signed integer in the 30-bit payload
 *   Tag 10: Immediate float (low 2 bits of the IEEE-754 payload cleared)
 *   Tag 11: Inline small string (0-3 bytes)
 *
 * RDB persistence is architecture-neutral: values are saved as logical ints,
 * doubles and strings, never as raw tagged words.
```

三点要注意：

- **整数与短字符串零分配**。8 字节以内的字符串直接塞进字里，不额外 `malloc`；整数与 double 同理。这让"大量小值"的 array 比"每个元素一个 `robj`"省一个数量级的开销。
- **double 的 tag 会改掉最低两位**。所以读出来必须按 tag 复原，不能把字直接当 IEEE-754 用。
- **RDB 里存的是逻辑值**，不是 tagged word。所以 32 位与 64 位实例之间 RDB 可以互通——但短字符串的"内联阈值"不同（7 字节 vs 3 字节），加载后可能变成堆分配，语义不变。

## Configuration

| 配置 | 默认 | 范围 | 约束 |
| :-- | :-- | :-- | :-- |
| `array-slice-size` | 4096 | 256–65536 | 必须是 2 的幂 |
| `array-sparse-kmax` | 10 | 0–256 | 非 0 时必须大于 `kmin` |
| `array-sparse-kmin` | 5 | 0–256 | 必须小于 `kmax` |

三条校验的报错文案在 `config.c` 里：`array-slice-size must be a power of two`、`array-sparse-kmax must be greater than array-sparse-kmin when non-zero`、`array-sparse-kmin must be less than array-sparse-kmax`。都是 `MODIFIABLE_CONFIG`，可以运行时改，但**只影响之后新建的分片**——已存在的分片按创建时的 `slice_size` 布局，不会重排。

## Commands

| 命令 | 复杂度 | 说明 |
| :-- | :-- | :-- |
| `ARSET key index value...` | O(N) | 从 index 起连续写多个值 |
| `ARGET key index` | O(1) | 读单点 |
| `ARMGET key index...` | O(N) | 批量读 |
| `ARMSET key index value ...` | O(N) | 批量写（成对给） |
| `ARINSERT key value...` | O(N) | 从游标位置连续插入 |
| `ARSEEK key index` | O(1) | 把插入游标移到指定下标 |
| `ARNEXT key` | O(1) | 查游标下一个可用下标 |
| `ARRING key size value...` | O(M) | 定长环形缓冲，写满回绕覆盖 |
| `ARGETRANGE key start end` | O(区间长度) | 取区间，空位返回 null |
| `ARDEL key index...` | O(N) | 删指定下标 |
| `ARDELRANGE key start end [start end ...]` | 与实际元素/分片数相关 | 删区间，**代价与数值跨度无关** |
| `ARSCAN key start end [LIMIT n]` | O(已填充元素) | 只返回存在的元素 |
| `ARGREP key start end <exact\|match\|glob\|re> ...` | O(遍历位置) | 文本谓词检索，支持 `AND/OR/LIMIT/WITHVALUES/NOCASE` |
| `AROP key start end <SUM\|MIN\|MAX\|AND\|OR\|XOR\|MATCH\|USED>` | O(遍历位置) | 区间聚合 |
| `ARLEN key` | O(1) | 最大下标 + 1 |
| `ARCOUNT key` | O(1) | 非空元素个数 |
| `ARLASTITEMS key count [REV]` | O(N) | 最近插入的若干元素 |
| `ARINFO key [FULL]` | O(1) / O(分片数) | 元信息 |

三个反直觉点：

**其一，`ARLEN` 与 `ARCOUNT` 不是一回事。** `ARLEN` 是"最高下标 + 1"，`ARCOUNT` 是"实际有值的个数"。写一个下标 `1000000` 的元素，`ARLEN` 是 1000001，`ARCOUNT` 是 1。

**其二，`ARGETRANGE` 有 100 万项的硬上限，而且直接报错而不是截断：**

```c
    /* ARGETRANGE is a special command: it can trigger a huge reply blocking
     * the server (basically forever) even if there is no actual data. This
     * is unlike an SMEMBERS against a very big key: somebody added so many
     * elements inside, before asking for a huge amount of elements. But, in the
     * case of ARGETRANGE, you can just trigger a huge amount of NULLs to be
     * sent to the client. In ARSCAN this was optimized to be O(N) with the
     * actual populated elements, but in this case it can't be done because
     * of the semantic of the command, and the Redis protocol inability to reply
     * with run-length ranges (a, b, c, 1293455 NULLs, d, e).
     *
     * Because of all that, we put an hard limit in the range size, and this
     * limit must be part of the Redis culture, so it should not be tuned in
     * any way: 1 million items, with a hard error if the range is bigger than
     * that, not just a silent trimming at this length, that would cause hard
     * to track bugs. */
    if (len > AR_MAX_REPLY_ITEMS) {
        addReplyErrorFormat(c, "range exceeds maximum of %u items",
            AR_MAX_REPLY_ITEMS);
        return;
    }
```

原因写在注释里：`ARGETRANGE` 必须按**下标跨度**回 null，协议没法压缩成一串"跳过 N 个"。所以跨度 1 亿的请求即使一个值都没有，也要发 1 亿个 null——只能硬拒绝。要遍历稀疏内容请用 `ARSCAN`，它的代价只看"已填充位置"。

**其三，`ARDELRANGE` 的复杂度按"碰到的元素/分片"算，不按数值跨度算。** 删 `1..100000000` 这种空区间几乎不花钱，这与 `ARGETRANGE` 的限制正好互补。

## ARINFO

`ARINFO key` 返回 7 个字段：`count`、`len`、`next-insert-index`、`slices`、`directory-size`、`super-dir-entries`、`slice-size`。

`ARINFO key FULL` 返回 12 个，多出的 5 个是布局质量指标：`dense-slices`、`sparse-slices`、`avg-dense-size`、`avg-dense-fill`、`avg-sparse-size`。判读方法：

| 指标 | 健康值 | 异常含义 |
| :-- | :-- | :-- |
| `avg-dense-fill` | 接近 1 | 远小于 1 说明 dense 分片里空洞多，本可以留在 sparse |
| `sparse-slices` 占比高 | 稀疏写入的正常形态 | 若同时 `count` 很大，说明 `kmax` 设置偏大挡住了 densify |
| `super-dir-entries` | 0（扁平目录） | 非 0 说明下标跨度已迫使升级，属于预期但要注意目录开销 |
| `directory-size` | 与 `len / slice_size` 同量级 | 远大于该值说明分片过度碎片化 |

注意 `next-insert-index` 在"没有游标"时返回 0——它不是"下一个空位"，而是"`ARINSERT` 会用哪个下标"。`ARSEEK`/`ARNEXT` 就是围绕这个游标的一对配套命令。

## Persistence and Replication

- RDB 里 array 有独立类型；因为存逻辑值，跨架构可加载。
- `COPY` 命令走 `arrayTypeDup()`，`arDup()` 做结构级复制（分片会被重建，不是共享指针）。
- 命名空间是一个 key，天然满足 cluster 单槽约束；但**它不能像 bitmap 那样按 key 分片**，超大稀疏结构在 cluster 里仍是单槽热点。

![稀疏数组：两级目录、分片与 tagged pointer](img/array-slices.svg)

图读法：上层是 `dir`（扁平目录）与 `superdir`（2048 槽一块的三级目录）二选一；中层每个分片要么是 sparse 的有序 `(offset,value)` 数组，要么是 dense 的滑动窗口；下层是元素字的 4 种 tag。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [struct](/docs/CS/DB/Redis/struct/struct.md)
- [list](/docs/CS/DB/Redis/struct/list.md)
- [bitmap](/docs/CS/DB/Redis/struct/bitmap.md)
- [command](/docs/CS/DB/Redis/command.md)

## References

1. [Redis array data type](https://redis.io/docs/latest/develop/data-types/array/)
2. [redis/src/sparsearray.h](https://github.com/redis/redis/blob/8.12.2/src/sparsearray.h)
3. [redis/src/t_array.c](https://github.com/redis/redis/blob/8.12.2/src/t_array.c)
