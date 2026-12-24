# Redis Bitmap: Source Deep Dive

## Introduction

Bitmap 曾是「定义在 String 上的一组位操作」：字符串二进制安全、单值上限 512 MB，用递增 ID 当 offset 就能把「是/否」压成一位。

> 版本基线：Redis 8.12.2。以下片段均取自该 tag，路径为 `src/` 相对路径。

8.12 改了这一点：bitmap 多了一个**独立对象类型** `OBJ_BITMAP`（编号 8），底层用 CRoaring 的 64 位 roaring bitmap。开启 `bitmap-default-roaring` 之后新建的位图不再落成字符串，而是落成这个新类型，`TYPE` 返回 `bitmap`、`OBJECT ENCODING` 返回 `bitmap-roaring`——这正是最容易踩的坑：**同一个 key 名，从字符串命令看过去整条命令都变成 WRONGTYPE**。

三种形态并存，读文档前先分清：

| 观感 | `TYPE` | `OBJECT ENCODING` | 谁能读写 |
| :-- | :-- | :-- | :-- |
| 老式平铺字符串 | `string` | `raw` / `embstr` / `int` | 字符串命令 + bitmap 命令 |
| 新式 roaring 位图 | `bitmap` | `bitmap-roaring` | **只有** bitmap 命令族 |
| 老配置下的位图 | `string` | `raw` | 同老式 |

![bitmap 的两种形态与命令面](img/bitmap-roaring.svg)

图读法：左边是写入时的形态决策（开关 + 本机角色 + 传播上下文），中间是两种存储形态的差别（平铺 vs 稀疏 chunk），下面两张表是「哪些命令还能用」——这是升级后最先炸的地方。

## Two Representations

字符串形态不用多说：一个字节数组，`bitoffset >> 3` 找字节、`7 - (bitoffset & 7)` 找位，越界写会扩容并补零。

roaring 形态由 `bitroar.c` 支撑，头注释写明了它的目标——「用 roaring 存位，但对外保持字符串位图的语义」：

```c
 * bitroar backs the OBJ_ENCODING_BITMAP_ROARING encoding of bitmap objects
 * with a 64-bit Roaring bitmap (CRoaring). It exposes the operations the
 * bitmap commands (SETBIT, GETBIT, BITCOUNT, BITPOS, BITFIELD, BITOP, ...)
 * and the object machinery (dup, free, defrag, dismiss, RDB persistence)
 * need, while keeping the string-bitmap semantics: a logical byte length,
 * bit offsets addressed from the most significant bit of byte 0, and
 * materialization back to a flat string when required.
```

三件事被保留下来：逻辑字节长度（`bitroarLen()` 与 `STRLEN` 口径一致）、位序仍从字节 0 的最高位起算、需要时能 materialize 回平铺字符串。roaring 自己的组织方式是按 2^16 位（8 KB 逻辑）切 chunk，空 chunk 不占内存，只有含置位的 chunk 才存容器——这就是稀疏位图能省三个数量级的原因。

上限有两层：命令层仍是 `proto-max-bulk-len`（默认 512 MB），内部另有一条 `BITROAR_MAX_BYTES` 防溢出（`INT64_MAX >> 3`）。超过内部上限会直接报 `bit offset is out of range`，不会把 key 改坏。

## When the Roaring Path Is Taken

不是「开关打开就一定 roaring」。`SETBIT` / `BITFIELD` 写之前会调 `bitroarResolveTarget()`，真正的判定在 `bitroarDefaultEnabled()`：

```c
static int bitroarDefaultEnabled(client *c) {
    if (!server.bitmap_default_roaring || server.masterhost || mustObeyClient(c))
        return 0;
    if (server.current_client && mustObeyClient(server.current_client)) return 0;
    return (server.allowed_propagate_targets & (PROPAGATE_AOF|PROPAGATE_REPL)) ==
           (PROPAGATE_AOF|PROPAGATE_REPL);
}
```

四项条件同时成立才走 roaring：开关为 `yes`、本机是 master（`masterhost` 为空）、不是必须服从的客户端（副本连接、AOF 加载等）、且 AOF 与副本两条传播链都可用。最后一条的用意是**保证复制与 AOF 重放的可重复性**：如果主库凭开关自行切换表示，而副本上的开关状态不同，主从就会对同一串命令得到不同的内部编码。

副本与 AOF 侧因此始终按字符串形态执行，靠一个内部命令 `BITCONVERT` 把表示追平：

```c
/* BITCONVERT is an internal propagation primitive. It changes only the value
 * representation, so replacing a string retains the key's TTL and module
 * metadata in its existing kvobj. Missing keys become empty native bitmaps;
 * native bitmaps are already in the requested representation. */
void bitconvertCommand(client *c) {
```

`BITCONVERT` 不在 `COMMAND LIST` 里，客户端调不到。这也解释了一个常见困惑：「我明明把开关打开了，为什么这个 key 还是 `raw`？」——因为它是在副本上、或是在 AOF 重放过程中建出来的。反过来，已有的 `raw` 键也不会因为改开关而自动升级，要等下一次写入触发 `transition`。

## SETBIT on a Native Bitmap

roaring 目标上的 `SETBIT` 走单独的实现，只碰 roaring 容器，不碰字节数组：

```c
/* SETBIT against an already installed Roaring bitmap target. */
static void setbitCommandBitmap(client *c, robj *roaring,
                                uint64_t bitoffset, long on,
                                int transitioned)
{
    uint64_t oldlen = bitroarLen(roaring);
    uint64_t byte = bitoffset >> 3;
    int changed = 0;
    int bitval;
    size_t oldAllocSize = 0;

    bitval = bitroarGetBit(roaring, bitoffset);
    if (byte >= oldlen || (!!bitval != on)) {
        if (server.memory_tracking_enabled)
            oldAllocSize = kvobjAllocSize(roaring);
        /* bitroarResolveTarget() already checked the internal bound. */
        serverAssert(bitroarSetBit(roaring, bitoffset, on) == C_OK);
        changed = 1;
    }
```

两个细节：`byte >= oldlen` 时即使写 0 也算「改动」（因为要扩逻辑长度）；返回的仍是**原值**，与字符串形态一致。读侧 `getbitCommand` 用 `checkStringOrBitmapType()` 同时接受两种类型：

```c
    kvobj *kv = lookupKeyReadOrReply(c, c->argv[2], shared.czero);
    if (kv == NULL || checkStringOrBitmapType(c,kv)) return;

    /* Offsets past the end of the value read as 0, like any other unset bit. */
    byte = bitoffset >> 3;
    bit = 7 - (bitoffset & 0x7);
    if (kv->type == OBJ_BITMAP) {
        bitval = bitroarGetBit(kv, bitoffset);
    } else if (sdsEncodedObject(kv)) {
```

## Command Surface

类型分家带来的第一道坎：**哪些命令还认这个 key**。

| 命令 | `string` 位图 | `bitmap`（roaring） | 说明 |
| :-- | :-- | :-- | :-- |
| `SETBIT` / `GETBIT` | 支持 | 支持 | 位序、越界读 0、返回原值都不变 |
| `BITCOUNT` / `BITPOS` | 支持 | 支持 | |
| `BITFIELD` / `BITFIELD_RO` | 支持 | 支持 | 多子命令仍保证整条原子 |
| `BITOP` | 支持 | 支持 | 结果类型看写入侧判定 |
| `BITRANGEINTARRAY` | 支持 | 支持 | 8.12 新增，返回目标位下标数组 |
| `GET` / `STRLEN` / `APPEND` | 支持 | **WRONGTYPE** | `TYPE` 已是 bitmap，不再是字符串 |
| `GETRANGE` / `SETRANGE` | 支持 | **WRONGTYPE** | 同上 |

实测（8.12.2，开关 `yes` 建出的键）：

| 命令 | 结果 |
| :-- | :-- |
| `TYPE bm1` | `bitmap` |
| `OBJECT ENCODING bm1` | `bitmap-roaring` |
| `BITCOUNT bm1` | 正确计数 |
| `BITFIELD bm1 GET u8 0` | 正常返回 |
| `STRLEN bm1` / `GET bm1` / `APPEND bm1 x` / `GETRANGE bm1 0 0` | 四条都是 `WRONGTYPE Operation against a key holding the wrong kind of value` |
| `BITRANGEINTARRAY bm1 0 -1` | 返回置位下标，如 `3 100000` |

`BITRANGEINTARRAY` 的语法是 `BITRANGEINTARRAY key start end [BYTE|BIT] [LIMIT n] [ZEROS]`：默认返回值为 1 的位下标，`ZEROS` 改看 0，`LIMIT` 限回包规模。实测 `BITRANGEINTARRAY sp 0 8000000 LIMIT 5` 回 `8000000`；`LIMIT 4 ZEROS` 回 `0 1 2 3 4 5 6 7`——说明 `LIMIT` 是按内部区间粒度截断，不保证恰好 n 个下标。

`BITOP` 的结果类型跟随写入侧判定：开关 `yes` 时 `BITOP OR` 的结果直接是 `bitmap-roaring`；开关 `no` 时结果是 `string` / `raw`。跨形态混算（一个 raw 源、一个 roaring 源）由 `bitroar` 侧统一到同一表示再算，结果仍按判定落型。另外 `BITOP NOT` 在 roaring 侧要补齐「逻辑区间内所有空 chunk」，代码给这个放大设了硬上限：

```c
#define BITROAR_BITOP_NOT_MAX_MISSING_CHUNKS (1ULL << 16)
```

即最多补 65536 个空 chunk（约 512 MB 逻辑），够覆盖默认 `proto-max-bulk-len`，又不会让一条命令凭空吃满内存。

## Memory: Sparse Wins, Dense Loses

同机 8.12.2、只改 `bitmap-default-roaring` 开关，`MEMORY USAGE` 实测：

| 数据形态 | `string` + `raw` | `bitmap` + roaring | 结论 |
| :-- | :-- | :-- | :-- |
| 单点置位，offset = 8,000,000（逻辑 1 MB） | 1,015,829 B | 325 B | roaring 省约 3100 倍 |
| 连续置位 1,000,000 位（逻辑 125 KB） | 131,093 B | 140,549 B | roaring **更费约 7%** |

这就是 roaring 的取舍：省的是「稀疏」，稠密位图反而是 raw 更省——容器本身有元数据开销，且连续区间虽然用 bitmap container 压得住，仍比裸字节略贵。所以判断要不要开这个开关，得看业务位分布：签到、活跃标记、布隆式存在位这类天然稀疏的场景收益最大；如果是「前 N 位全 1」的稠密掩码，保持默认 `no` 更划算。

## Persistence and Compatibility

roaring 位图在 RDB 里有自己的类型，不是字符串：

```c
#define RDB_TYPE_BITMAP 33                    /* [logical byte length][RDB string with CRoaring64 portable blob] */
```

沿用「逻辑字节长度 + 序列化容器」两段式，`DEBUG RELOAD` 之后类型与计数都不变（实测 reload 后仍是 `bitmap-roaring`，`BITCOUNT` 一致）。但这里有个跨版本硬门槛：

| 项 | Redis 8.10.2 | Redis 8.12.2 |
| :-- | :-- | :-- |
| RDB 版本号 | 15 | 17 |
| 位图落盘类型 | 字符串 | `RDB_TYPE_BITMAP`(33) |
| 8.12 写的 RDB 能否被 8.10 加载 | — | **不能**，日志报 `Can't handle RDB format version 17` 后退出 |

升级前三件事可以按顺序做：把 `bitmap-default-roaring` 显式写进配置（默认值 8.12 是 `no`，不要依赖默认变化）；确认没有「`SETBIT` 和 `GET` 混用同一个 key」的代码路径，否则开开关当天就会开始报 WRONGTYPE；把回滚方案从「换回旧二进制」改成「用 `DEBUG RELOAD` 前的备份、或用新版本导出数据」，因为 RDB 版本只升不降。

## Summary

- 8.12 起 bitmap 有独立类型 `OBJ_BITMAP`（编号 8），roaring 编码为 `OBJ_ENCODING_BITMAP_ROARING`（16），`TYPE` 返回 `bitmap`。
- 是否落 roaring 由 `bitroarDefaultEnabled()` 四项条件决定：开关、master 身份、非 mustObey、AOF 与副本可传播；副本与 AOF 一律走字符串，靠内部 `BITCONVERT` 追平。
- 命令面分家：bitmap 命令族（含新增 `BITRANGEINTARRAY`）照常，字符串命令（`GET`/`STRLEN`/`APPEND`/`GETRANGE`）全部 WRONGTYPE。
- 稀疏省三个数量级（1 MB 逻辑 325 B），稠密反而更费（1e6 位多 7%），按数据分布决定是否开启。
- 持久化用独立 `RDB_TYPE_BITMAP`(33)，RDB 版本 15 → 17，8.10 无法加载 8.12 的 RDB，升级不可回退。

## Links

- [SDS](/docs/CS/DB/Redis/struct/SDS.md)
- [Redis Struct 总纲](/docs/CS/DB/Redis/struct/struct.md?id=bitmaps)
- [String 与对象编码](/docs/CS/DB/Redis/Redis.md)

## References

- <https://github.com/redis/redis/blob/8.12.2/src/bitops.c>
- <https://github.com/redis/redis/blob/8.12.2/src/bitroar.c>
- <https://github.com/redis/redis/blob/8.12.2/src/bitroar.h>
- <https://redis.io/docs/latest/develop/data-types/bitmaps/>
