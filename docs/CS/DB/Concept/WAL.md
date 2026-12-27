## Introduction

预写日志（write-ahead logging, WAL）是一族用「先写日志、后改数据」来保证原子性与持久性的技术。它换个角度看就是事件溯源（event sourcing）：系统的当前状态是「从初始状态开始，逐个应用事件」的结果，而日志就是那份事件流。

规则只有一条：**任何修改在写进数据文件之前，必须先写进日志并落到稳定存储**。这条顺序一旦成立，崩溃后就能靠日志把半途的状态补完或撤回。

| 项 | 值 |
| :--- | :--- |
| 归属 | 通用机制，非某个产品专有；ARIES 是其中最著名的一套实现规范 |
| 相关页 | [MySQL Redo Log](/docs/CS/DB/MySQL/redolog.md)、[MySQL Undo Log](/docs/CS/DB/MySQL/undolog.md)、[MySQL Bindog](/docs/CS/DB/MySQL/binlog.md)、[B-Link-Tree](/docs/CS/DB/Concept/BLink-Tree.md) |

## What WAL Buys

| 收益 | 机制 |
| :--- | :-- |
| 写放大更小 | 提交时只需把日志刷盘，不必把随机分布的数据页逐个刷下去 |
| fsync 更便宜 | 日志是追加写、顺序布局，一次 fsync 能覆盖多个事务（组提交） |
| 前滚（redo）快 | 崩溃后用日志重放，不必回滚到备份再重跑业务 |
| 可做备份与 PITR | 归档日志 + 全量备份，就能把库推回任意时间点 |

它的替代方案是**影子分页（shadow paging）**：改数据时写到新页、最后原子地切换根指针，不覆盖原位置。影子分页崩溃安全，但每次修改都要动索引与空闲页列表，写放大严重——这就是绝大多数数据库选择 WAL 的原因。

## Write Order

![图 1. WAL 的顺序与恢复：上层是一次提交的四步（改内存页 → 写日志缓冲 → 日志 fsync → 数据页稍后刷）与「顺序 IO 换随机 IO」的收益，中层是 checkpoint 的三个要素（checkpoint LSN、脏页表、恢复起点）以及拖住它的两件事，下层是 ARIES 的 analysis / redo / undo 三段。](img/concept-wal-order.svg)

读法：**日志先落盘，数据页可以晚**。这一条顺序定了 durability 的边界；其余（checkpoint、ARIES）都是为了在「数据页落后于日志」的前提下还能正常恢复和回收空间。

三个细节决定了实现的复杂度：

1. **日志必须能描述「已经发生了什么」，而不是「应该发生什么」**。物理日志（页号 + 偏移 + 字节）可以直接重放；逻辑日志（语句）在某些场景（如非确定性函数）无法重放，这也是 binlog 从 STATEMENT 转向 ROW 的原因。
2. **提交点就是日志 fsync 完成的那一刻**。此后即使数据页全丢，重放也能补回；此前即使数据页已经写了一部分，也必须靠 undo 退回。
3. **写入顺序不等于写入次数**。组提交把多个事务的日志合并成一次 fsync，吞吐提升一个量级，而顺序约束不受影响。

## Checkpoint

checkpoint 的作用是把「日志」和「数据文件」重新对齐：它记录一个位置，表示**该位置之前的修改都已经写进数据文件**，恢复可以从此处开始，日志空间也可以回收。

推进它需要两个条件：

- 脏页表（DPT）里所有页的最早修改 LSN 都大于候选点——也就是这些页即使丢失，也不需要靠日志重放；
- 没有长事务拿着更早的快照不放（旧快照需要旧版本，旧版本需要更早的日志）。

两件事都会卡住它：**大事务长时间不提交**、**长读**。卡住的直接后果是日志不能回收、磁盘持续增长，而不是「checkpoint 变慢」这么温和。

checkpoint 与读可以并发：它只需要记录「当时哪些页是脏的」，不需要停下来等所有刷盘完成。真正需要等待的是「本轮 checkpoint 之前的所有页都刷完」，这一步才是后台刷脏线程的活。

## ARIES in Three Phases

WAL 不只是「写日志」，完整的一套恢复规范是 ARIES，分三段：

| 阶段 | 做什么 | 关键点 |
| :--- | :-- | :-- |
| analysis | 从最后一个 checkpoint 扫日志，重建脏页表，找出崩溃时仍活着的事务（loser） | 确定 redo 起点与 undo 名单 |
| redo | 从最早待重放 LSN 起重复历史 | **幂等**：按页上的 LSN 判断这页是否已包含该改动，重复重放不出错 |
| undo | 反向撤销 loser 事务 | 每撤销一步写一条补偿日志（CLR），让「恢复过程本身」也能被再次恢复 |

三个设计选择值得记住：redo 重复历史而不是「只重放已提交的事务」（简化判断）、undo 写 CLR 而不是直接改回去（可重入）、checkpoint 记录脏页表而不是等所有页刷完（不必停写）。

## Where It Shows Up

WAL 的形态在各系统里不同，但顺序约束一致：

| 系统 | 日志形态 |
| :--- | :-- |
| 共识算法（Raft / ZooKeeper） | 复制日志本身就是 WAL，先落盘再应用到状态机 |
| Kafka | 分区日志是「提交日志」，顺序追加 + 位点消费 |
| LSM 引擎（RocksDB / LevelDB） | memtable 前的 WAL，保证未落 SST 的写入不丢 |
| 关系库（MySQL / PostgreSQL） | redo 日志 + undo 段；PostgreSQL 的 WAL 同时承担复制流 |
| 内存库（Redis AOF） | 命令重放式日志，`appendfsync` 决定提交点 |

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [H2](/docs/CS/DB/h2/H2.md)
- [H2 MVStore](/docs/CS/DB/h2/MVStore.md)
- [Milvus WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md)
- [Redo Log](/docs/CS/DB/MySQL/redolog.md)
- [SQLite](/docs/CS/DB/SQLite/SQLite.md)

## References

1. [Write-Ahead Logging - SQLite](https://sqlite.org/wal.html)
2. [Mohan et al., ARIES: A Transaction Recovery Method (1992)](https://dl.acm.org/doi/10.1145/128765.128770)
