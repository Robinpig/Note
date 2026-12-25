## Introduction

redo log 是崩溃恢复用的物理日志：它记录「某个表空间的某一页、某个偏移，被改成了什么」，不记录 SQL。服务器意外退出时，数据文件里只落了一部分修改，InnoDB 启动后按 LSN 顺序把这些记录重放到数据页上，然后再接受连接。

它服务的目标只有一个：**已经提交的事务不能丢**。写数据页是随机的、可以拖；写 redo 是顺序的、必须快——这就是为什么一次修改要先写 redo 再慢慢刷页。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-10-07 |

写路径上它先在 [Log Buffer](/docs/CS/DB/MySQL/memory.md?id=log-buffer) 里攒，再刷到磁盘；刷盘之后 readiness 与数据页不一致的问题由 [Doublewrite Buffer](/docs/CS/DB/MySQL/Double-Buffer.md) 兜底。逻辑日志（可用于复制与时间点恢复）见 [binlog](/docs/CS/DB/MySQL/binlog.md)。

## Mental Model

### 物理日志为什么能重放，而语句日志不能

一条 redo 记录只含四样东西：操作码（`MLOG_*`）、表空间 ID、页号、以及 body（页内偏移 + 长度 + 字节，或整块压缩页的 payload）。它不含 `WHERE`、不含执行计划、不含会话状态。

这个设计带来两个直接后果：

- **重放是幂等的物理覆盖**。把同样的字节写到同样的偏移，做一次和做十次结果一致，所以恢复过程中途再崩也不怕。
- **重放与 SQL 语义解耦**。恢复时没有优化器、没有触发器、没有存储过程，只有一个线程在按顺序搬字节。

代价是 redo 与数据页格式强绑定：改了页格式就要改 redo 格式，跨大版本的 redo 不能直接拿来恢复。

### 三个 LSN 决定「现在安全到哪里」

LSN（log sequence number）是单调递增的字节偏移量，它标的是**日志里的一点**，与事务边界无关，可以落在某个事务中间。它在 5.6.3 变成 8 字节无符号整数，因为当时把 redo 上限从 4GB 提到了 512GB。

9.7 把几个关键位置直接暴露成状态变量，排查刷盘滞后时看的就是它们之间的差值：

| 状态变量 | 含义 |
| :--- | :--- |
| `Innodb_redo_log_current_lsn` | 当前 LSN，即 log buffer 里最后写入的位置 |
| `Innodb_redo_log_flushed_to_disk_lsn` | InnoDB 已知已经刷到磁盘的最后一个位置 |
| `Innodb_redo_log_checkpoint_lsn` | 检查点 LSN，崩溃恢复从这里开始重放 |
| `Innodb_redo_log_enabled` | redo 是否处于开启状态（仅用于离线导入等特殊场景） |

三个值的相对位置就是一张体检表：`current_lsn − flushed_to_disk_lsn` 是「还压在内存里、掉电就丢」的量，`flushed_to_disk_lsn − checkpoint_lsn` 是「已在盘上但数据页还没跟上」的量。后者长期接近容量上限，说明刷脏跟不上写入。

![图 1. redo 记录与 log block 的结构：上半是一条记录的四个字段（操作码、表空间、页号、body），中间是一个 512 字节块（块头 + 多条记录 + 校验），下半用它和 binlog 的分界说明为什么这份日志能直接重放。](img/mysql-redo-record.svg)

## Physical Layout

「环形复用固定文件组」这件事没变，变的是文件族本身：

- 9.7 的 redo log 文件位于数据目录下的 `#innodb_redo/`，命名规则是 `#ib_redo` 加序号（如 `#ib_redo0`），尚未投入使用的备用文件带 `_tmp` 后缀。
- 总容量由 `innodb_redo_log_capacity` 决定，默认 **100MB**（源码写作 `100 * 1024 * 1024`，`handler/ha_innodb.cc`），手册范围 8MB–512GB。InnoDB 尽量维持 **32 个**文件、每个约 `capacity / 32`，所以「单个文件多大」在 9.7 已不是可配置项。
- 用 `--innodb-dedicated-server` 启动时，`innodb_redo_log_capacity`（连同 `innodb_buffer_pool_size`）由 InnoDB 自动计算并改写默认值（`innodb_redo_log_capacity_init()`，`ha_innodb.cc`）。
- **`innodb_log_file_size` 与 `innodb_log_files_in_group` 在 9.7 已不存在**：两者在 8.0/8.4 手册里仍以 Deprecated 身份出现（8.4 的 `innodb_log_file_size` 默认 50331648 = 48MB），到 9.7.2 源码与 9.7 参数清单中都已消失。旧笔记里「两个 5MB 的 `ib_logfile0` / `ib_logfile1`」是 5.7 及更早的形态。

```sql
SHOW VARIABLES LIKE 'innodb_redo_log_capacity';
-- 104857600

SELECT FILE_ID, FILE_NAME, START_LSN, END_LSN, IS_FULL
FROM performance_schema.innodb_redo_log_files;
```

`performance_schema.innodb_redo_log_files` 的列是 `FILE_ID`、`FILE_NAME`、`START_LSN`、`END_LSN`、`SIZE_IN_BYTES`、`IS_FULL`、`CONSUMER_LEVEL`。`IS_FULL` 表示该文件是否已经写满，`CONSUMER_LEVEL` 属于备份与归档用途。

调整容量的过程不是原子的：InnoDB 会新建一批 `_tmp` 备用文件，然后切换、再删旧的，进度看 `Innodb_redo_log_resize_status`。扩容期间磁盘上会短暂同时存在两套文件，规划磁盘时要按「新旧容量之和」留余量。

## LSN

LSN 的含义是「redo 里的一个位置」，它不按事务对齐，所以不能用它判断「某个事务是否已持久化」——那要看该事务的提交 LSN 与 `flushed_to_disk_lsn` 的比较。

它在两处被当坐标用：

- **崩溃恢复**：从 `checkpoint_lsn` 开始正向扫描，把记录重放到数据页；重放到的位置就是恢复结束点。
- **buffer pool 管理**：每个页记着自己最后一次修改的 LSN，刷脏与 checkpoint 推进都靠比较 LSN 决定「这页还需不需要刷」。

刷盘的性能瓶颈通常不在写多少字节，而在「一次 fsync 要多久」。这也解释了为什么 redo 写入必须支持组提交——把多个事务的一次刷盘合并成一次。

## Format

redo 的最小写单位是 **512 字节的 log block**（`OS_FILE_LOG_BLOCK_SIZE`）：块头 12 字节（块号与块起始 LSN）、若干条 redo 记录、块尾 4 字节校验。一条记录可以跨块，但每次写入以块为单位，所以「一条记录写了一半」在物理上不会发生。

记录的操作码（`MLOG_*`）分几类，恢复器按操作码决定怎么搬字节：

| 类别 | 例子 | 含义 |
| :--- | :--- | :--- |
| 单字节 / 多字节覆盖 | `MLOG_1BYTE`、`MLOG_2BYTES` | 在指定偏移写固定长度的值 |
| 字符串写入 | `MLOG_WRITE_STRING` | 在指定偏移写一段变长字节 |
| 记录级操作 | `MLOG_COMP_REC_INSERT`、`MLOG_REC_UPDATE_IN_PLACE` | 索引页上的记录插入/更新，需要按页内格式解析 |
| 页级操作 | `MLOG_COMP_PAGE_CREATE`、`MLOG_PAGE_INIT` | 建页、初始化页 |
| 文件级操作 | `MLOG_FILE_CREATE`、`MLOG_FILE_DELETE` | 表空间文件的新建与删除 |

前两类是纯物理的，后三类带一点页内语义——但都仍然是「作用在确定页上的确定字节」，不需要 SQL 层参与。

### Group Commit for Redo Log Flushing

InnoDB 在事务提交前必须把该事务的 redo 刷到磁盘，否则就不满足 ACID 的持久性。但「每个提交都单独 fsync」会把吞吐压到设备的 IOPS 上限，所以它用组提交（group commit）：把几乎同时到达的一批提交合并成**一次**日志写入，一次 fsync 覆盖多个事务。

`innodb_flush_log_at_trx_commit` 决定每次提交时对 log buffer 做哪一步（默认 **1**）：

| 取值 | 每次 commit 时的行为 | 崩溃后果 |
| :--- | :--- | :--- |
| `0` | 提交时什么都不做，由后台线程**每秒**写入并刷盘 | 最多丢 1 秒事务 |
| `1` | 每次提交都 write + flush 到磁盘 | 完整 ACID，不丢已提交事务 |
| `2` | 每次提交只 write（交给 OS），由后台线程每秒 flush | 未 flush 的事务可能丢，手册口径同样约 1 秒 |

取 0 或 2 时那句「每秒一次」并不保证：DDL 与其他内部活动会独立触发刷日志，调度也可能让它更晚。刷盘频率由 `innodb_flush_log_at_timeout` 控制（默认 1 秒，范围 1–2700）。

需要强调的是：**无论取哪个值，崩溃恢复都照常工作**，事务要么全部生效要么全部撤销。三个值的差别只是「已提交但未落盘的那一小段会不会丢」，不是「数据会不会坏」。

配合 binlog 的两阶段提交顺序是 `redo prepare → 写 binlog → redo commit`：redo 先记下 prepare 状态，崩溃恢复时以「binlog 里这个事务是否完整」决定它提交还是回滚，主库与从库因此不会长期背离。细节见 [Transaction_Flow](/docs/CS/DB/MySQL/Transaction_Flow.md)。

## Configuration

`innodb_log_write_ahead_size` 定义 redo 的「预写块大小」，用来避免 read-on-write：如果一次写入的字节数小于文件系统的 cache block，内核必须先把整块读出来、改一部分、再写回，这就是 read-on-write。

- 取值必须是 log block（512 字节）的整数倍。
- 9.7 默认 **8192**，最小 512，最大等于 `innodb_page_size`；填超过页大小的值会被截断到 `innodb_page_size`。
- 目标是匹配 OS / 文件系统的 cache block size：太小会触发 read-on-write，太大则每次覆盖写入的未改动数据变多。取最小值 512 时不做预写。

## Archiving

备份工具复制 redo 时可能跟不上 redo 的产生速度——尤其当服务器在备份期间很忙、而 redo 所在存储比备份目标存储快时，未复制的记录会被新记录覆盖掉。

redo 归档（8.0.17 引入）解决这个问题：除了写 redo 文件，还把记录顺序写进一个归档文件，备份工具从归档文件里取，不再有被覆盖的风险。

```sql
-- 开启 / 关闭归档
SELECT innodb_redo_log_archive_start('backup_user', 'archive_label');
SELECT innodb_redo_log_archive_stop('backup_user');
```

代价是额外的写活动。正常情况下归档不影响事务日志写入节奏，只有一个例外：归档文件所在存储比 redo 存储慢很多、且积压了大量待写块时，事务日志的写入速率会被**背压**到慢速介质能承受的水平。所以归档目录不要放在慢盘上。

## Optimization

五条仍成立的经验，以及它们在 9.7 的落点：

- **把 redo 调大，甚至调到和 buffer pool 一样大**。redo 写满就必须推进 checkpoint、把脏页刷到磁盘；redo 太小会造成大量不必要的写。历史上大 redo 会拖长恢复时间，如今恢复快得多，可以放心加大。9.7 里这意味着调 `innodb_redo_log_capacity`（最大 512GB），而不是单个文件大小。
- **加大 log buffer**。大事务（一次改几万行）可以在提交前把 redo 全攒在内存里，减少中途被迫写盘。默认已从 8.0 的 16MB 提到 64MB。
- **配 `innodb_log_write_ahead_size`**，避免 read-on-write。
- **调 spin delay**。等 redo 刷完的用户线程会自旋一小会儿以降低延迟；低并发时减少自旋更省电，极高并发时也可以少自旋，把 CPU 让给别的工作。
- **`innodb_log_writer_threads`**。8.0.11 引入专用日志写线程，负责把 log buffer 写到系统缓冲、再把系统缓冲刷到文件；此前这些活由用户线程自己干。高并发系统开专用线程更快，低并发系统关掉反而更好。

## Summary

> [!WARNING]
>
> **不要在生产库上关闭 redo logging。** `innodb_redo_log_enabled = OFF` 只适用于离线导入数据这类「崩溃可以直接重来」的场景，开着它跑业务等于放弃持久性。

## Links

- [InnoDB Storage Engine](/docs/CS/DB/MySQL/InnoDB.md?id=innodb-on-disk-structures)
- [Undo Log](/docs/CS/DB/MySQL/undolog.md)
- [binlog 二进制日志](/docs/CS/DB/MySQL/binlog.md)
- [Buffer Pool](/docs/CS/DB/MySQL/memory.md)
- [Doublewrite Buffer](/docs/CS/DB/MySQL/Double-Buffer.md)
- [Write-Ahead Logging](/docs/CS/DB/Concept/WAL.md)

## References

- [MySQL 9.7 Reference Manual: Redo Log](https://dev.mysql.com/doc/refman/9.7/en/innodb-redo-log.html)
- [MySQL 9.7 Reference Manual: Optimizing InnoDB Redo Logging](https://dev.mysql.com/doc/refman/9.7/en/optimizing-innodb-logging.html)
- [MySQL 9.7 Reference Manual: InnoDB Redo Log Archiving](https://dev.mysql.com/doc/refman/9.7/en/innodb-redo-log.html#innodb-redo-log-archiving)
