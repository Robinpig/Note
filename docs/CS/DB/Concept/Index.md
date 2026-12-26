## Introduction

索引设计的所有讨论最后都落到两件事上：**一个索引行里存了什么**，以及**一次查询要读几页**。前者决定能不能只读索引，后者决定这个索引值不值得建。

| 项 | 值 |
| :--- | :--- |
| 适用对象 | 关系库通用概念（MySQL、PostgreSQL、Oracle、SQL Server 同构） |
| 页大小 | 常见 4KB / 8KB / 16KB；页大小只改变「每页放几行」，不改变索引结构 |
| 相关页 | [MySQL Index](/docs/CS/DB/MySQL/Index.md)、[B-Link-Tree](/docs/CS/DB/Concept/BLink-Tree.md)、[WAL](/docs/CS/DB/Concept/WAL.md) |

## Index and Table Pages

索引行与表行都按页组织。一页是**一次 IO 的单位**：读一行和读一页的成本一样，所以「一页装多少行」直接决定一条查询要碰几个页。

页里通常不会塞满。装载或重组时会留出一部分空闲空间（MySQL 的 `innodb_fill_factor`、PostgreSQL 的 `fillfactor`），给后续插入留位置——留少了插入立刻分裂，留多了浪费 IO。

## Index Rows

![图 1. 索引行的构成与访问成本：上层是一个索引行的两段（key 列值 + 表行的物理指针），中层是从根页到叶页的三层结构与「每层多一次页读」，下层是三个成本档（buffer pool / OS 缓存 / 真读盘）与回表为什么可能变成随机 IO。](img/concept-index-row.svg)

读法：**索引行不存数据，只存 key 和「数据在哪」**。抓住这一点，覆盖索引、回表、随机 IO 三个概念就不用分别记。

一个索引行由两部分组成：

| 部分 | 内容 | 说明 |
| :--- | :-- | :-- |
| key | 从表里复制过来的排序键值 | 索引独立于表存一份，所以有写放大 |
| 指针 | 表行的物理位置（页号 + 页内槽位） | 有聚簇索引时退化为聚簇键值 |

唯一索引与非唯一索引的差别只体现在指针数量上：唯一索引一个 key 对应一个指针；非唯一索引一个 key 后面挂一串指针（一个 key 值 + 多个页号/行号），这也是「范围扫一个 key 返回多行」的物理来源。

## Index Structure

非叶页里存的是「**下层最大 key + 子页号**」这样的分隔项，逐层向下直到只剩一个根页。因为每一层都由分隔 key 界定范围，任意一个索引行到根的层数都相同——这就是「平衡树（balanced）」这个说法的来历，它说的是**深度一致**，不是「左右子树行数相等」。

一层能放多少分隔项决定了树的扇出：假设一页 16KB、一个分隔项 20 字节，一页能放约 800 个，那么三层就能定位 800³ ≈ 5 亿个叶页。这也是为什么即使数据到了 TB 级，索引深度通常也只有 3–4 层——层数少，意味着一次点查只需 3–4 次页读。

## Table Rows

索引行的指针最终指向表行。表行包含控制信息（用于插入删除的重组）与列值本身。

表的物理顺序**只能与一个索引一致**：

| 情形 | 物理效果 | 后果 |
| :--- | :-- | :-- |
| 按某个索引顺序组织表（聚簇 / 索引组织表） | 索引顺序即表顺序 | 沿该索引范围扫 = 顺序 IO，最快 |
| 通过其它索引访问 | 索引有序、表无序 | 每取一行都可能跳到不同页 → 随机 IO |
| 覆盖索引 | 所需列都在索引行里 | 不回表，随机 IO 完全消失 |

「索引扫得快、表却读得慢」是同一个查询里同时发生的两件事：索引侧永远顺序，表侧是否顺序取决于你用的是哪个索引。

## Buffer Pools and Disk I/Os

页的三种落点决定了数量级差异：

| 位置 | 典型延迟 | 什么时候命中 |
| :--- | :--- | :-- |
| 数据库 buffer pool | 纳秒–微秒 | 热数据，容量够 |
| OS / 磁盘控制器读缓存 | 微秒 | 冷热交替，缓存比 pool 大 |
| 真实读盘（HDD / 远端 SSD） | 百微秒–毫秒 | 首次访问、pool 太小 |

buffer pool 按「类型 / 表 / 页大小」可能分成多个池，每个池都在做同一件事：留下频繁访问的页，淘汰一次性的页。所以同一个查询在不同内存配置下，成本可能相差两个数量级——**这不是优化器换了计划，而是 IO 落点变了**。

## Choosing Indexes

索引设计的实际流程只有两步，但两步都容易做错：

1. **找出慢在哪**：`EXPLAIN` 的行数估算、`Handler_read_*` 计数、慢日志里的扫描行数，这三者能区分「索引选错」与「缺索引」。
2. **设计到「全部够快」**：不是让某一条查询最快，而是让所有 SELECT 达标的同时，写入（INSERT/UPDATE/DELETE）仍能承受——每个索引都要在写入时维护。

难点在于候选方案的组合爆炸：一条带 join 的查询，可能同时存在十几个「合理」的索引组合，逐个测代价太高，凭直觉又常出错。教材里的示例查询往往简单到「最佳索引一眼可见」，真实业务里几乎不是这样——**这也是优化器存在的理由，也是它必须依赖统计信息的原因**（见 [MySQL Statistics](/docs/CS/DB/MySQL/Stats.md)）。

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [MySQL Index](/docs/CS/DB/MySQL/Index.md)
- [MySQL B-Tree](/docs/CS/DB/MySQL/B-Tree.md)
- [B-Link-Tree](/docs/CS/DB/Concept/BLink-Tree.md)
- [Shard](/docs/CS/DB/Concept/Shard.md)

## References

1. [Relational database index design and the optimizers](https://book.douban.com/subject/2410000/)
2. [MySQL 9.7 Reference Manual: Optimization and Indexes](https://dev.mysql.com/doc/refman/9.7/en/optimization-indexes.html)
