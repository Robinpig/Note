> [!IMPORTANT]
> 本篇符号与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

一个 2 MB 的 SST 文件不是「一堆键值的压缩包」，而是**五段有明确边界的结构**：数据块序列、可选的过滤块、元索引块、索引块、48 字节的 footer。读路径的每一次「多读一块」都能在这个布局里找到原因，写路径的每一次「多切一块」也都能在这里找到代价。

先记住三条总原则，后面所有细节都是它们的展开：

1. **块是读写的原子单位**：4 KiB 是目标而不是硬约束，块内前缀压缩、块间各自带 CRC。
2. **后缀天然可以寻址，前缀必须重放**：所以每块带 restart 数组，让「从块中某处开始 seek」不必从头解压。
3. **索引与过滤都是旁路**：索引块指向数据块，过滤块按 2 KiB 的「数据偏移区」而不是按键区间划分。

![图 1. SST 的五段布局与 footer 48 字节：读法——数据块在前，过滤块紧随其后，元索引只指向过滤块，索引块指向全部数据块；footer 把「元索引」与「索引」两个入口钉在文件尾，magic 用来拒绝被误当表的文件](./img/leveldb-sst-layout.svg)

## File Layout

| 段 | 内容 | 是否压缩 | 谁写 |
| :--- | :--- | :--- | :--- |
| data block ×N | 键值条目 + restart 数组 | 按 `compression`（默认 Snappy，收益不足 12.5% 则存原始） | `TableBuilder::WriteBlock` |
| filter block（可选） | 每 2 KiB 数据区一个布隆 | 恒不压缩 | `FilterBlockBuilder::Finish` |
| metaindex block | `filter.<policy Name>` → 过滤块 `BlockHandle` | 压缩 | `Finish` |
| index block | 每数据块「最后 key 缩短后」→ `BlockHandle` | 压缩 | `Finish` |
| footer | 两个 `BlockHandle` + 补齐 + 8 字节 magic | — | `Footer::EncodeTo` |

footer 的长度是恒定的 **48 字节**：`2 × kMaxEncodedLength(20) + 8 = 48`。`BlockHandle` 用 varint64 编码 offset 与 size，各最多 10 字节，所以最坏情况正好撑满 40 字节，剩 8 字节放 `0xdb4775248b80fb57`。读侧先读尾部 48 字节、校验 magic，再按 varint 解出两个入口——这一步失败就是最常见的「文件不是 SST / 尾部被截断」。

## Block Format

数据块与索引块共用同一套块格式：

```text
+-------------------+------------------+------------------+---------------+
| entry 0 | entry 1 | ... | entry N-1 | restart[0..R-1] | R (fixed32)   |
+-------------------+------------------+------------------+---------------+
entry := shared(varint32) non_shared(varint32) value_len(varint32) key_delta value
```

| 项 | 语义 |
| :--- | :--- |
| `shared` | 与**前一条 key** 共享的前缀字节数 |
| `non_shared` | 本条 key 剩下的后缀字节数 |
| `key_delta` | 后缀本体；还原 key = 前一条 key 的前 `shared` 字节 + 本后缀 |
| restart 数组 | 每 16 条（`block_restart_interval`）记录一次「该条 key 完整、`shared` 必为 0」的偏移 |
| 尾部 4 字节 | restart 个数 |

两个设计后果：

- **顺序扫描极便宜**：绝大多数条目前缀重复，`shared` 吃掉重复字节；顺序读时只要维护一个「上一条 key」的缓冲区。
- **随机 seek 必须落到 restart 点**：块内 seek 先二分 restart 数组找到不大于目标的最后一个 restart，再从那里线性重放最多 16 条。这就是 `block_restart_interval` 的取舍——间隔越大，前缀压缩越好、seek 要重放的条目越多。

`restart` 点的存在也解释了另一个细节：块内**没有全局长度前缀或计数器**，条目只能靠 `shared/non_shared/value_len` 三个 varint 一路走到底，所以「块内任意位置跳转」在格式上不可行，只能靠 restart 数组近似。

## Filter Block

过滤块是唯一**按键偏移而不是按键**分区的结构：

| 项 | 值 |
| :--- | :--- |
| 分区粒度 | `kFilterBaseLg = 11`，即 2 KiB |
| 分区规则 | 数据块起始偏移 `offset / 2048` 决定它属于哪个过滤区 |
| 布局 | `[各区的布隆字节…][区偏移数组 fixed32…][数组起始偏移 fixed32][base_lg 1 字节]` |
| 尾部 | 最后一个字节是 `base_lg`，让读侧知道分区大小 |

读侧先算出目标数据块偏移属于哪个区，再只解析那一段布隆。这样的设计让「一个过滤区覆盖多个数据块」成为常态——一个 4 KiB 的块恰好落在两个区的交界处时，它的键会被写进两个区（`StartBlock` 在块边界处切换区，键写进「当前区」）。**代价是一次读可能查两个区**，收益是过滤块本身可以很小、且不随块数线性膨胀。

`filter_policy` 默认是 **nullptr**：不开就不写过滤块，metaindex 里也不会出现 `filter.` 条目。metaindex 的键是 `"filter." + policy->Name()`，读侧按自己配置的策略名去查——名字不匹配就当作没有过滤器，这是「换了策略名后旧文件过滤器失效但不会报错」的来源。

## Index Block

索引块的键有两次缩短，且**缩短的时机不同**：

| 场景 | 调用 | 结果 |
| :--- | :--- | :--- |
| 一个数据块被写完后，等到下一个键到来 | `FindShortestSeparator(last_key, next_key)` | 把 `last_key` 缩短到「仍大于本块所有键、且小于 next_key」的最短形式 |
| 整个文件收尾 | `FindShortSuccessor(last_key)` | 把最后一个键缩到「仍 ≥ 它」的最短形式 |

缩短的意义是把「本块最后一个键」逼近到刚好够用的长度，索引块因此显著变小；保留的意义是**索引键仍是完整内部键**（含 8 字节尾），所以「用某个 `(user_key, seq, type)` seek 索引」时，序号降序的排序天然把它放到了正确位置。

索引块同样走前缀压缩，所以它的 `block_restart_interval` 生效；一条索引条目的大小约等于「缩短键 + 两个 varint」。

## Checksums

每个块（含过滤块）后面跟 5 字节 trailer：1 字节压缩类型 + 4 字节 CRC32C。

| 步骤 | 做法 |
| :--- | :--- |
| 计算 | `crc32c(block_contents)`，再 `Extend(crc, &type, 1)` 把类型字节并入 |
| 存储 | `crc32c::Mask(crc)` 后小端写入 |
| 校验 | 读侧先解 mask，再重算比对；不一致即 `Status::Corruption` |
| 为什么 mask | 避免 CRC 值本身在数据里出现规律性字节（掩码是 `((crc >> 15) \| (crc << 17)) + 0xa282ead8`） |

把类型字节纳入校验范围，是为了让「压缩类型被改」也能被发现：否则一个只改类型字节的损坏会让读侧用错解压器，得到一串看似合法的乱码。

## Read Amplification

一次点查在这个布局上的真实读块数：

| 步骤 | 读什么 | 备注 |
| :--- | :--- | :--- |
| 1 | footer（48 字节） | 文件打开时读一次，之后常驻 |
| 2 | 索引块 | 通常整块读入并缓存；大文件时索引块本身也是块 |
| 3 | 过滤块的一个区 | 仅当配置了过滤器且未被缓存 |
| 4 | 一个数据块 | 命中即返回；未命中继续到下一层 |

所以「一层一次读」的代价约等于「索引命中缓存 + 一次数据块读」，而**L0 要乘上重叠文件数**。这也是为什么过滤器收益在深层最大：深层的索引与数据块都冷，一次假阳性就多一次真读盘。

## Pitfalls

- **以为块是 4 KiB 固定**：4 KiB 是「估算超过就切」的目标，含前缀压缩与 restart 数组后的实际大小会偏离；单条超大 value 也会撑出超大块。
- **把过滤块当成按键区间**：它按数据偏移分区，块边界与键区间无关；一个区可能覆盖多个块，一个块也可能被两个区覆盖。
- **改了 `filter_policy` 的 Name 却指望旧文件继续过滤**：metaindex 里的 `filter.` 名变了，旧文件的过滤块就查不到，等于关闭过滤。
- **把 footer magic 失败当成「数据损坏」**：更常见的原因是文件被截断、或根本不是 SST（比如把 `LOG` 当表读）。
- **关掉 `paranoid_checks` 后以为能读到坏数据**：默认 `paranoid_checks=false` 会跳过一部分读侧校验，但 CRC 不一致仍会报 `Corruption`，不会静默返回脏值。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Write_Path](/docs/CS/DB/LevelDB/Write_Path.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)
- [BloomFilter](/docs/CS/DB/LevelDB/BloomFilter.md)
- [RocksDB Table_Format](/docs/CS/DB/RocksDB/Table_Format.md)

## References

- 源码：`table/table_builder.cc`、`table/block_builder.cc`、`table/block.cc`、`table/format.{h,cc}`、`table/filter_block.cc`、`include/leveldb/table_builder.h`（v1.23）
- 设计文档：`doc/table_format.md`（随源码分发）
- Wiki: LevelDB Wiki → https://github.com/google/leveldb/wiki
