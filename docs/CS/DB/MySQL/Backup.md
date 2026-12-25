## Introduction

备份要回答的从来不是「有没有备份」，而是两个问题：**这份备份的一致性从哪来**，以及**出事后能恢复到哪一个瞬间**。两条都对上了，备份才成立。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2`（`sql/sql_dump.cc`、`plugin/clone/src/clone.cc`） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-10-08 |

本篇只讲「怎么备、怎么还、边界在哪」。日志本身的格式与落盘顺序见 [Redo Log](/docs/CS/DB/MySQL/redolog.md) 与 [Binlog](/docs/CS/DB/MySQL/binlog.md)，复制链路的位点与延迟见 [Replication](/docs/CS/DB/MySQL/replica.md)。

## Mental Model

![图 1. 备份的两条轴：上半是三条备份路线与各自的一致性来源（快照 / 拷页+redo / 引擎快照），中间是 PITR 的四段流程，底部是两个「备份看起来成功、其实还原不了」的陷阱。](img/mysql-backup-paths.svg)

读法：先看上半选路线（要不要在线、输出 SQL 还是数据文件），再看中间确认「全量 + binlog」是否接得上，最后用底部两条自查——它们不体现在备份成功率里，只体现在真出事那天。

一条容易被忽略的推论：**InnoDB 没有增量备份**。所谓「增量」只有一种，就是 binlog——它记录的是逻辑变更，不是页的增量。所以「备份能追多远」这件事，等于「binlog 保留多久」，两者必须在同一份策略里定。

| 备份形态 | 恢复的是什么 | 典型耗时 | 适用 |
| :--- | :--- | :--- | :--- |
| 逻辑导出（SQL 文本） | 重建库表与数据 | 小时级到天级 | 小库、跨版本迁移、单表找回 |
| 物理备份（数据文件） | 直接还原数据目录 | 分钟级到小时级 | 大库主力方案 |
| 克隆（整实例） | 整实例复制到另一台 | 与数据量成正比 | 建新副本、搭测试环境 |

## Where Consistency Comes From

「备份能不能用」只取决于一件事：**它是不是某个时间点的一致视图**。三条路线达成一致的机制完全不同，失效条件也完全不同。

![图 2. 上半是逻辑备份的一致性来源（开头短暂加锁拿位点、随后全程复用同一个 ReadView），中间是物理备份的一致（记 start LSN → 拷页 → 拷 redo 覆盖窗口 → `--prepare` 前滚对齐），下半是两种一致性各自的失效条件。](img/mysql-backup-consistency.svg)

读法：**先问一致性由什么保证，再问什么会让它失效**。两问都能答上，备份频率与保留策略才有意义。

| 路线 | 一致性由什么保证 | 什么时候失效 |
| :--- | :-- | :-- |
| 逻辑（`mysqldump --single-transaction`） | 一个从开头建立、全程不变的 ReadView | 备份窗口内有 DDL；有非事务表；长事务把 undo 撑到快照不可用 |
| 物理（XtraBackup） | start LSN 到 end LSN 的 redo 区间 + `--prepare` 前滚 | 拷贝窗口的 redo 被 checkpoint 覆盖；期间表被 DDL 重建 |
| 引擎（Clone Plugin） | 引擎内部的一致性快照 | 目标实例被覆盖；源实例在拷贝期间有不适配的操作 |

## Logical Backup

`mysqldump` 是唯一「不需要额外组件、输出人类可读」的路线。它的三个开关决定了备份的性质：

```shell
mysqldump --single-transaction --source-data=2 --set-gtid-purged=ON \
  --routines --events --default-character-set=utf8mb4 \
  -u root -p --databases db1 db2 > backup.sql
```

| 开关 | 作用 | 漏了会怎样 |
| :--- | :-- | :--- |
| `--single-transaction` | 内部执行 `START TRANSACTION WITH CONSISTENT SNAPSHOT`，全程不锁表 | 退化成 `--lock-tables`，备份期间业务写入被阻塞 |
| `--source-data=2`（旧名 `--master-data`） | 把备份时刻的 binlog 位点写成注释 | PITR 时找不到起点 |
| `--set-gtid-purged=ON` | 输出 `SET @@GLOBAL.gtid_purged` | 用它重建的副本 `gtid_executed` 不完整，接不上源 |
| `--routines` / `--events` | 导出存储过程、函数、事件 | 只导出了表，逻辑对象全丢 |
| `--default-character-set=utf8mb4` | 指定连接字符集 | 非 ASCII 数据被转码损坏 |

**一致性的来源是 ReadView，不是「不加锁」**：快照事务在开头建立一次 ReadView，之后所有表都读这个视图里的版本，所以十几张表被依次扫描的时间差不会造成「表 A 是旧的、表 B 是新的」。它挡不住 DDL——快照保证数据版本一致，不保证表结构在窗口内不变，备份期间要禁 DDL。

三个必须知道的边界：

1. **一致性只覆盖事务引擎**。`--single-transaction` 对 MyISAM 之类的非事务表无效，混用引擎时只能退回 `--lock-all-tables`——那就不是在线备份了。
2. **`--single-transaction` 与 `--lock-tables` 互斥**，写了前者就不再锁表；反过来说，指望「既在线又对非事务表一致」是矛盾的。
3. **触发器默认导出，存储过程与事件默认不导**。这是 `mysqldump` 的历史行为，很多「恢复后定时任务全没了」的事故都源于此。

性能上的现实：导出是单线程的，恢复更是逐条执行 SQL，**恢复耗时通常是导出的数倍**。大库不要指望这条路，它更适合单表找回与跨版本搬迁。`mysqlpump` 曾经想做并行导出，但已在 8.0.34 被标记弃用，不要再作为新方案选型。

## Physical Backup

物理备份的思路与逻辑导出相反：**直接拷数据文件，用 redo 补上拷贝期间产生的改动**。

Percona XtraBackup 是这条路线的事实标准（Percona 按 MySQL 大版本给出对应分支，选型时按目标实例版本对齐）。它做两件并行的事：

1. 拷贝表空间文件（`ibd` 等），拷贝过程中页可能仍在被修改，所以拷下来的文件**天然是不一致的**。
2. 同时持续拷贝 redo log，记住拷贝的起止 LSN。

一致性不来自「拷的时候没人写」，而来自**事后对齐**：start LSN 与 end LSN 之间的 redo 足以把每个页推到同一时点，所以页被拷到一半、新旧混杂都不影响结果——唯一的前提是**这段 redo 必须完整**。这也是物理备份最隐蔽的失效条件：备份跑得太久或源库写入太猛，checkpoint 把窗口内的 redo 覆盖掉，备份当场作废；该盯的是 redo 生成速度与 checkpoint 推进，不是剩余磁盘。

拷完之后还要 `--prepare`：用第 2 步拿到的 redo 对第 1 步的文件做一次**崩溃恢复**（前滚已提交、回滚未提交），文件才回到一致状态。这也解释了为什么「备份期间不能删 redo」——redo 是这份备份能不能自洽的唯一凭据。

物理备份的限制同样明确：

- **只能在同版本或兼容版本之间还原**，跨大版本要靠逻辑导出或升级流程。
- **数据文件不可读**，你无法「从备份里捞一行出来」；单行找回仍然要走逻辑导出或 binlog 定位。
- **不是快照**。真正的瞬时快照要靠文件系统或存储层（LVM、云盘快照），XtraBackup 只是「在线且尽量短」的拷贝方案。

## Clone Plugin

克隆是引擎内建的能力（8.0.17 起），把整个实例的数据搬过去，用于建副本或搭新环境：

```sql
-- 本地克隆到指定目录（不覆盖当前实例）
CLONE LOCAL DATA DIRECTORY = '/data/clone/mysql';
-- 远程克隆：目标实例主动拉取源实例，需 BACKUP_ADMIN 权限
CLONE INSTANCE FROM 'donor'@'10.0.0.11':3306 IDENTIFIED BY '***';
```

它与前两条路线的关键差别是**语义**：远程克隆会**覆盖目标实例的数据目录并重启目标实例**——它是「把一台机器变成另一台的副本」，不是「拷一份出来放着」。所以克隆只能用于新建副本或可丢弃的实例，不能在承载业务的库上随手执行。

## Point-in-Time Recovery

PITR 是「全量 + binlog」的组合，四步不能换序：

1. **还原全量备份**到目标实例（含 `gtid_purged`，否则后续 GTID 对不齐）。
2. 确认 `log_bin` 已开启、`binlog_format=ROW`——只有 ROW 才能保证重放结果与原始执行一致（`STATEMENT` 下的 `NOW()`、`RAND()` 之类不可重现）。
3. **按顺序重放 binlog**，在目标点停下。
4. 校验：关键表行数、抽样比对、以及应用的冒烟用例。

三种「停在哪」的写法：

```shell
# 按位置：备份时 --source-data 记下的起点 → 事故前最后一个事务
mysqlbinlog --start-position=1234 --stop-position=98765 binlog.000042 | mysql -u root -p

# 按时间：最直观，但依赖两台机器的时钟一致
mysqlbinlog --start-datetime='2026-10-08 02:00:00' --stop-datetime='2026-10-08 02:29:00' binlog.* | mysql -u root -p

# 按 GTID：最精确，也不受文件名滚动影响
mysqlbinlog --include-gtids='3e11fa47-71ca-11e1-9e33-c80aa9429562:1-100' binlog.* | mysql -u root -p
```

`--include-gtids` / `--exclude-gtids` 在「误删一批数据、但想保留同一时间段其它事务」的场景里几乎是唯一可行的手段：把误操作那个 GTID 排除掉，其余照放。前提是你能从 binlog 或审计日志里精确定位到那个 GTID。

## Boundaries

四条边界决定了「备份到底能救什么」，它们都不体现在备份成功率里：

| 边界 | 后果 |
| :--- | :-- |
| `sql_log_bin=0` 的会话 | 这些变更**不进 binlog**，PITR 永远补不回来 |
| binlog 保留期（`binlog_expire_logs_seconds` 默认 30 天） | 过期即断，能回追的时间窗到此为止 |
| 备份期间的长事务 | 挡住 DDL，DDL 又挡住其后的写入，备份窗口与变更窗口必须错开 |
| 没演练过的备份 | 恢复脚本第一跑就是在事故现场，RTO 完全不可估 |

最后一条是实践里最贵的：备份的验收标准不是「文件生成成功」，而是「在另一台机器上还原过一次，并记下了耗时」。演练记录与备份本身同等重要。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Binlog](/docs/CS/DB/MySQL/binlog.md)
- [Redo Log](/docs/CS/DB/MySQL/redolog.md)
- [Replication](/docs/CS/DB/MySQL/replica.md)
- [Doublewrite Buffer](/docs/CS/DB/MySQL/Double-Buffer.md)
- [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md)

## References

1. [MySQL 9.7 Reference Manual: Backup and Recovery](https://dev.mysql.com/doc/refman/9.7/en/backup-and-recovery.html)
2. [MySQL 9.7 Reference Manual: mysqldump](https://dev.mysql.com/doc/refman/9.7/en/mysqldump.html)
3. [MySQL 9.7 Reference Manual: Point-in-Time Recovery Using Binary Log](https://dev.mysql.com/doc/refman/9.7/en/point-in-time-recovery-binlog.html)
4. [MySQL 9.7 Reference Manual: Cloning Plugins](https://dev.mysql.com/doc/refman/9.7/en/clone-plugin.html)
5. [Percona XtraBackup Documentation](https://docs.percona.com/percona-xtrabackup/)
