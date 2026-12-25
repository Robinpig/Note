## Introduction

binlog 记录「改了什么」，GTID 记录「这是第几个事务」。前者是数据面，后者是控制面——复制能不能接上、切换后会不会丢、从库该从哪个事务开始要，全部由控制面回答。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2`（`sql/rpl_gtid*.cc`、`sql/sql_replica.cc`） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-12-25 |

## Mental Model

![图 1. GTID 的控制面：上层是一个 GTID 的构成（source uuid + 递增序号）与两条性质（同组共用一个序号、从库上序号不变），中层是 `gtid_executed`、`gtid_purged` 与两者之差的关系，下层是两类与数据面无直接关系的事故（errant transaction、`RESET MASTER`）与 `gtid_mode` 的迁移顺序。](img/mysql-gtid-sets.svg)

读法：**位置是相对的，集合是绝对的**。记 fileName:offset 的复制在切换时必须人工对齐；记集合的复制只要两边交换一下集合，缺口就是算出来的。

## Anatomy

一个 GTID 是 `<source_uuid>:<transaction_id>` 两段：

| 段 | 含义 | 谁决定 |
| :-- | :-- | :-- |
| `source_uuid` | 首次产生这个事务的实例标识，`server_uuid` 的一部分 | 实例初始化时生成，随数据一起走 |
| `transaction_id` | 在该 source 上单调递增的序号 | 提交时分配，每组提交占一个 |

需要注意两点：**序号在一组提交里只消耗一个**（组内多个事务共享 GTID 的说法不准确——组提交的每个事务各有自己的 GTID，但它们是连续分配的，组提交只影响 fsync 次数），以及**从库应用时序号不变**，从库只是把「这个 GTID 执行过了」记下来。

## The Three Sets

几乎所有 GTID 事故都能在三个量的关系里定位：

| 量 | 定义 | 典型误读 |
| :-- | :-- | :-- |
| `gtid_executed` | 本实例已执行的全部 GTID | 以为它只包含「当前 binlog 里有的」 |
| `gtid_purged` | 已执行、且对应 binlog 已被清理掉的部分 | 以为它是「被丢弃的事务」 |
| 两者之差 | 仍存在于现存 binlog 中、可以补发给别人的范围 | 以为差值越大越好（其实只说明 binlog 保留得久） |

由此得到一条硬判定：**从库的 `gtid_executed` 必须落在主库的「已执行」集合内，且缺口必须落在主库的「两者之差」内**。若从库需要的起点低于主库的 `gtid_purged`，主库手里已经没有那些事务，除了重建从库没有第二条路。

持久化位置有两处：开启 binlog 时从 binlog 反推；未开 binlog 的从库则写 `mysql.gtid_executed` 表，按区间压缩存储（`interval_start`/`interval_end` 一行一段），8.0.23 起压缩自动进行，旧的 `gtid_executed_compression_period` 已弃用。

## Auto Positioning

`SOURCE_AUTO_POSITION=1` 之后，从库不再需要 `SOURCE_LOG_FILE` / `SOURCE_LOG_POS`：

1. 从库在握手时把自己的 `gtid_executed` 发给主库（`COM_BINLOG_DUMP_GTID`）。
2. 主库用自己的集合减去它，得到要补发的区间。
3. 主库从现存 binlog 里定位到最早缺口，开始发送；区间内已被 purge 的部分直接报错。

代价是主库要为每个从库做一次集合运算，从库多时握手成本上升；收益是**位点不再需要人工维护**，这也是自动切换能成立的前提。

## Errant Transactions

errant transaction 指「在从库上本地执行了、但不在复制流里」的事务。它有三种来源：

| 来源 | 为什么危险 |
| :-- | :-- |
| 直接在从库上写业务数据（未 `sql_log_bin=0`） | 该 GTID 主库没有，切换后新主永远缺这一条 |
| 在从库上执行 DDL 维护 | 同上，而且 DDL 无法用「补一个空事务」之外的方式消除 |
| 从别的源复制过一段数据 | 集合里混进了第三方 uuid |

判定方法是比较集合：`gtid_executed` 里存在但主库 `gtid_executed` 里没有的 GTID 就是 errant。清理它们的手段是注入空事务——`SET GTID_NEXT='<uuid>:<n>'; BEGIN; COMMIT;`——让从库「记下这个序号但什么都不做」。

这也是为什么在 GTID 拓扑里，`sql_log_bin=0` 只能在明确知道后果时使用。

## Switching and Reset

切换时的选主逻辑本质上是「谁的 `gtid_executed` 最全」，而不是「谁的数据文件更新」：

| 动作 | 后果 |
| :-- | :-- |
| 比较各从库 `Executed_Gtid_Set` | 选包含关系最大的那个，避免丢事务 |
| 新主 `RESET MASTER` | **清空 binlog 并把 `gtid_executed` 一起清掉**，等于抹掉历史，切换流程里通常禁止 |
| 从库 `RESET MASTER` | 自毁：原有 GTID 记录消失，之后无法自证执行过什么 |
| 修改 `server_uuid` | 等于变成另一个 source，原有 GTID 的归属全部错位 |

`gtid_mode` 的迁移只能逐级走：`OFF → OFF_PERMISSIVE → ON_PERMISSIVE → ON`，两个方向都一样。跳级会被直接拒绝，原因是每一级都允许「新旧两种事务共存一段时间」，跳级会让共存窗口消失。同时 `enforce_gtid_consistency` 必须为 ON，它会拒绝那些无法用单个 GTID 表达的事务：事务内 `CREATE TEMPORARY TABLE` / `DROP TEMPORARY TABLE`、`sql_log_bin=0` 下更新非事务表等（早期版本还包含 `CREATE TABLE ... SELECT`，8.0 起在 `binlog_format=ROW` 下已放宽）。

## Observing

`SHOW REPLICA STATUS` 里与 GTID 直接相关的三个字段：

| 字段 | 含义 |
| :-- | :-- |
| `Retrieved_Gtid_Set` | 已经从主库收到的 GTID 区间 |
| `Executed_Gtid_Set` | 已经在从库执行完的区间（= 本机 `gtid_executed`） |
| `Auto_Position` | 是否启用自动定位 |

`Retrieved` 与 `Executed` 的差就是应用延迟在 GTID 层面的投影——比 `Seconds_Behind_Source` 更可靠，后者在长事务或空闲主库上会给出误导性数字。全局层面还可对比 `gtid_executed` 与 `gtid_purged` 判断 binlog 覆盖范围，`performance_schema.replication_applier_status_by_worker` 则能定位到具体工作线程卡在哪个事务。

## Failure Patterns

四条线上最常见的报错，以及它们各自指向哪个集合关系：

| 报错 | 根因 | 处置 |
| :-- | :-- | :-- |
| `The replica is connecting using CHANGE REPLICATION SOURCE TO SOURCE_AUTO_POSITION = 1, but the source has purged binary logs containing GTIDs that the replica requires` | 从库所需起点低于主库 `gtid_purged` | 重建从库，或从备份恢复后重设 |
| `Cannot execute statements with implicit commit inside a transaction when ... GTID` | `enforce_gtid_consistency` 拦下了无法用单个 GTID 表达的事务 | 拆事务：把 DDL / 临时表操作移到事务外 |
| 切换后新主上出现「多出来的 GTID」 | 旧从库有 errant transaction | 用空事务补齐到其余节点，或重建该节点 |
| `gtid_mode` 改不动 | 跳级迁移，或此时仍有活跃的匿名事务 | 逐级迁移，并确认 `ON_PERMISSIVE` 已稳定 |

第三条值得单独强调：切换前的必做动作是对比所有候选节点的 `Executed_Gtid_Set`，找出「只在某个节点上存在」的 GTID——那些就是 errant，必须在切换前消灭，否则新主写下的第一条事务就可能与该序号冲突。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Replication](/docs/CS/DB/MySQL/replica.md)
- [Binlog](/docs/CS/DB/MySQL/binlog.md)
- [Backup](/docs/CS/DB/MySQL/Backup.md)
- [Transaction Flow](/docs/CS/DB/MySQL/Transaction_Flow.md)

## References

- [MySQL 9.7 Reference Manual: Replication with Global Transaction Identifiers](https://dev.mysql.com/doc/refman/9.7/en/replication-gtids.html)
- [MySQL 9.7 Reference Manual: GTID Format and Storage](https://dev.mysql.com/doc/refman/9.7/en/replication-gtids-concepts.html)
- [MySQL 9.7 Reference Manual: GTID Auto-Positioning](https://dev.mysql.com/doc/refman/9.7/en/replication-gtids-auto-positioning.html)
- [MySQL 9.7 Reference Manual: Restrictions on Replication with GTIDs](https://dev.mysql.com/doc/refman/9.7/en/replication-gtids-restrictions.html)
