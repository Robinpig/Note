# Data Structures

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## The Compact Object

所有 value 都装在 `CompactObj` 里——一个 16 字节的联合体（`taglen_` 等位域）+ 可选的外部指针。它的设计目标很朴素：**小对象不要额外分配**。

| 状态 | 表示 | 何时使用 |
|---|---|---|
| 内联字符串 | `inline_str[16]` | 长度 ≤ `kInlineLen`（16 字节） |
| 外部 SDS | 指针 + tag | 超过 16 字节 |
| 集合 | `RObjPtr` 指向具体容器 | hash / set / zset / list / stream |
| JSON | `OBJ_JSON` + 指针 | `JSON.SET` |
| 带 TTL | key 里编了 `SDS_TTL_TAG` | 任何设了 `EXPIRE` 的 key |

"≤16 字节不分配"这条对缓存负载影响很大：大量 session token、短计数器、标志位都落在内联区，省掉一次 malloc + 一次指针解引用。

## String Encoding

字符串有两种"压缩"状态，枚举只有三个值：

```cpp
enum EncodingEnum : uint8_t {
  NONE_ENC = 0,
  ASCII1_ENC = 1,
  ASCII2_ENC = 2,
};
```

ASCII1/ASCII2 是**ASCII 位压缩**（把 8 bit 压到 7 bit，8 字节压成 7 字节）。两种状态的存在是因为压缩后长度不再能整除回原长：`ASCII1_ENC` 向下取整解码长度，`ASCII2_ENC` 向上取整。这个细节决定了解码时能不能正确算出原字符串长度——**枚举值本身就是长度修正信息**。

注意：2.x 把 Huffman 压缩变成了固定行为，旧的 `--huffman_table` flag 已废弃并被忽略（源码里标记为 retired）。

## Hash

hash 走 Redis 兼容的两级编码：

| 编码 | 条件 | 结构 |
|---|---|---|
| listpack | 单字段名/值 ≤ `listpack_max_field_len`（默认 64 字节）且总字节 ≤ `listpack_max_bytes`（默认 1KB） | 连续内存，O(n) 查找 |
| hashtable | 超过上面任一阈值 | 哈希表 |

阈值是**硬边界**，不是估算：源码在每次插入后比较 `lpBytes(lp) > server.max_listpack_map_bytes`，超了就整体转编码。所以一个小 hash 突然加了一个大 value，会发生一次全量转换（O(n) 拷贝）。

## Set

set 有三种编码，边界很清楚：

| 编码 | 条件 | 结构 |
|---|---|---|
| intset | 全部是整数且元素数 ≤ **256** | 有序整数数组，二分查找 |
| listpack | 小规模非整数集合 | 连续内存 |
| `DenseSet` | 超过阈值 | 开放寻址哈希 |

`kMaxIntSetEntries = 256` 是源码常量。`DenseSet` 值得单独看：它的注释直接把自己的账算给你听——

```cpp
// 100% utilized table requires: N*8 + 0.2N*16 = 11.2N bytes or ~20 bytes savings.
// 75% utilization: N*1.33*8 + 0.12N*16 = 13N or ~22 bytes savings per record.
```

对比对象是 Redis 的 `dict`（`dictEntry` 24 字节 + 桶指针 8 字节，满负载 32N）。DenseSet 每桶 8 字节，链式冲突时把桶改造成链，并且**只在邻居是空槽时才插邻居**——这把满负载下的空槽浪费从 36% 压到约 21%，代价是查找要探两次。

## Sorted Set

zset 的编码名沿用 `OBJ_ENCODING_SKIPLIST`（为了 RDB 兼容），但 v2.2 的实现**不是跳表**：

- 小 zset：listpack（连续存 member + score，`lpBytes` 超 `max_listpack_map_bytes` 就转编码）；
- 大 zset：`core/sorted_map`，内部是 **B+ 树（`bptree_set`）+ score map** 的组合——B+ 树按 (score, member) 排序支持范围查询，score map 支持按 member 快查分数。

为什么换掉跳表：跳表的节点是零散分配的，指针多、缓存不友好；B+ 树节点是连续数组，范围扫描时顺序访问内存。在 NVMe + 大内存的机器上，这个差别直接体现在 `ZRANGEBYSCORE` 的吞吐上。

代价是**实现复杂度**：B+ 树要处理节点分裂/合并，还要维护 score map 与树的一致性，所以 `sorted_map.cc` 是这个子树里最容易出 bug 的文件之一（历史上多个修复都在这里）。

## List

list 用 `QList`（quicklist 的重写版）：双向链表，每个节点装一个 listpack，节点可压缩。

qlist.h 里有一条微妙规则值得记：**深层 zone 的节点永不压缩，但一个被删除操作移进 zone 的已压缩节点会保持压缩，直到被读取或变成头尾**。这条规则的存在是为了避免"读一次就要解压-再压缩"的抖动，代价是压缩状态与位置相关，不再是节点的固有属性。

## TTL

TTL 不存独立表，而是**编进 key 本身**：

```cpp
// Embed expire time directly in the key by converting to SDS_TTL_TAG.
```

key 的 SDS 头部有一个 tag 位，置位后紧跟 4 或 8 字节的绝对过期毫秒。于是：

- 判断过期 = 解码 key 时顺手读一个整数，O(1) 且不额外访存；
- 不需要 `expires` 字典，省掉一份 key 拷贝与一次哈希；
- **代价**：没有"按过期时间排序"的索引，所以没有主动过期扫描线程；过期键靠**访问时判定 + 淘汰/GC 时顺带清理**。这与 Redis 的"惰性 + 定期采样"不同，语义上更接近"惰性删除"。

2.2.0 还改了一条：**副本默认不再自行删除过期键**（`replica_delete_expired=false`）。原因是副本可能落后，主库已经把 TTL 延长了，副本却按本地时钟把它删了——这会造成主从不一致。要恢复旧行为需要显式打开。

## Memory Accounting and Defrag

- 每个对象的内存占用由 `CompactObj::MallocUsed()` 估算，汇总到 shard 级的 `used_mem`；
- 碎片整理是**阈值触发、自动运行**：当"可回收比例"超过阈值时，对 DashTable 的段做原地搬迁（需要没有活跃迭代器）；
- 没有 Redis 的 `activedefrag` 开关，也没有 `jemalloc` 的 `purge` 语义——分配器是 mimalloc，释放策略由 `mi_option_purge_delay=0` 决定"立刻归还"。

![图 5. 各类型的编码与切换阈值：读法——看一个 key 从"内联"到"容器"会跨过哪几条硬边界](./img/dragonfly-data-structures.svg)

## Summary

- 一切都装在 16 字节的 `CompactObj` 里，≤16 字节的字符串完全内联。
- hash 用 listpack→hashtable，阈值是字段 64 字节 / 总量 1KB 的硬边界。
- set 有 intset（≤256 个整数）/ listpack / `DenseSet` 三档，`DenseSet` 用 8 字节桶换掉 `dictEntry`。
- zset 名义上是 skiplist 编码，实际是 B+ 树 + score map，换的是范围扫描的缓存友好度。
- TTL 编在 key 的 SDS tag 里，没有独立过期表，所以是纯惰性过期。
- 碎片整理阈值触发、自动运行，分配器是 mimalloc，没有 `activedefrag`。
