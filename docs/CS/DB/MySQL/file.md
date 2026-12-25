## Introduction

这页回答一个问题：**一个 MySQL 实例在磁盘上到底有哪些文件、各归谁管**。同一个 data directory 里混着两套体系——Server 层写的日志族（error log、slow query log、general query log、binlog）与 InnoDB 自己写的物理文件族（表空间、redo、undo、doublewrite、临时表空间）。分不清归属层，就会把「binlog 是不是 InnoDB 的日志」这类问题问错。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |

## Mental Model

![图 1. 一个 data directory 里混着两套文件族：左半边归 mysqld、右半边归 InnoDB；读法是先按归属分清文件，再判断「这个文件能不能删」](img/mysql-datadir-files.svg)

图 1. 一个 data directory 里混着两套文件族：读法是先分左右（谁写），再看每类文件能不能手删。

| 推论 | 依据 | 后果 |
| :--- | :--- | :--- |
| 归属由「谁写」决定，不由「放在哪个目录」决定 | `my.cnf` 常在 `/etc`，`ib_buffer_pool` 在 datadir，但前者归运维、后者归引擎 | 按目录判断归属会把 binlog 划进 InnoDB |
| 删除权限跟着归属走 | InnoDB 的文件由引擎自己调度，Server 层不知道它们的内部结构 | 手删 redo / undo / ibdata1 直接让实例起不来 |
| 只有 binlog 能跨实例使用 | redo 是某个实例的物理日志，页号与表空间 ID 绑定 | redo 不能当备份，binlog 能（见 [Backup](/docs/CS/DB/MySQL/Backup.md)） |

## Config File

`mysqld` 与客户端按固定顺序读取若干 option file，后者覆盖前者。顺序随平台与编译期 `SYSCONFDIR` 变化，**不要凭记忆背，直接问二进制**：

```shell
mysqld --verbose --help | head -20
```

输出开头就是「Default options are read from the following files in the given order」，后面跟的才是这台机器上真实的清单。常见形态是 `/etc/my.cnf` → `/etc/mysql/my.cnf` → `$MYSQL_HOME/my.cnf` → `~/.my.cnf`。

三个控制手段：

| 手段 | 作用 |
| :--- | :--- |
| `--defaults-file=<path>` | 只读这一个文件，其余全部不读；必须是命令行第一个参数 |
| `--defaults-extra-file=<path>` | 在常规清单之前额外插入一个文件 |
| `!include` / `!includedir` | 在文件内部就地展开另一个文件或一个目录下的 `*.cnf` |

想确认「最终到底生效了什么」，用 `my_print_defaults mysqld` 或 `mysqld --print-defaults` 打印合并结果，比逐个文件读更快，也能看出后一个文件覆盖了前一个的哪一项。

## Log Files

Server 层四条日志的开关、出口与代价在 [serverlog](/docs/CS/DB/MySQL/serverlog.md) 里；这一页只关心它们在磁盘上的位置：error log 与 general / slow log 可以写文件或写表（`log_output`），binlog 只能写文件并自带一个 `binlog index` 记录清单。

InnoDB 写的是另外两类，与 Server 层日志没有文件级关系：

- [Redo Log](/docs/CS/DB/MySQL/redolog.md)：页级物理日志，保证已提交事务在崩溃后可重放
- [undo Log](/docs/CS/DB/MySQL/undolog.md)：回滚段，支撑回滚与 MVCC 读视图

### Binary Log vs Redo Log

这两者最容易被混为一谈，因为都叫「日志」、都与崩溃恢复有关。差别在**粒度与时机**：

| 维度 | binlog | redo log |
| :--- | :--- | :--- |
| 记录什么 | 事务级的逻辑变更（`ROW` 格式下是行镜像） | 页级物理变更（「某表空间某页第 N 字节起改成什么」） |
| 何时写 | 事务进入提交阶段，把该事务缓存的事件整段写出 | 事务执行中每次修改页就追加，可能早于提交落盘 |
| 一个事务对应几条 | 一个事务段（`GTID` + 若干事件 + `XID`） | 多条，且与其他事务交错 |
| 谁消费 | 副本、`mysqlbinlog`、PITR | 只有本实例的崩溃恢复 |
| 能否搬走 | 能，副本与备份都用它 | 不能，绑死表空间 ID 与页号 |

由此得到一个常被忽略的事实：**redo 文件里记录的先后顺序，不等于事务开始的顺序**。事务 A 先开、事务 B 后开，B 改的页可能先被刷进 redo，因为 redo 是按「页被修改」的时刻追加的，而并发事务的写页顺序本来就交错。

## Data Directory

```sql
SHOW VARIABLES LIKE 'datadir';
```

InnoDB 文件族（默认值取自 9.7 手册与 `mysql-9.7.2` 源码）：

| 文件 / 目录 | 归属与内容 | 由什么控制 |
| :--- | :--- | :--- |
| `ibdata1`（可多文件） | 系统表空间，change buffer 的落盘位置 | `innodb_data_file_path`，默认 `ibdata1:12M:autoextend` |
| `数据库目录/表名.ibd` | file-per-table 表空间，内含该表的 B-tree 与一份 SDI | `innodb_file_per_table`，默认 ON |
| `mysql.ibd` | 数据字典表空间；8.0 起承载原先 `.frm` 里的表定义 | 不直接操作 |
| `#innodb_redo/#ib_redo N` | redo log 文件族，环形复用，备用文件带 `_tmp` 后缀 | `innodb_redo_log_capacity`，默认 100MB，维持 32 个文件 |
| `undo_001` / `undo_002`（或自定义 `.ibu`） | undo 表空间，回滚段与 undo 日志 | 只能走 `CREATE UNDO TABLESPACE`；`innodb_undo_directory` 决定位置 |
| doublewrite 文件（默认 2 个） | 双写缓冲的落盘区，8.0.20 起独立于系统表空间 | `innodb_doublewrite_files`，默认 2、范围 1–256 |
| `ibtmp1` 与 `#innodb_temp/` | 临时表空间，会话级内部临时表 | `innodb_temp_data_file_path` / `innodb_temp_tablespaces_dir` |
| `ib_buffer_pool` | 关机时 dump、启动时装回的热点页清单 | `innodb_buffer_pool_filename` |

要看哪张表占了最多空间，不用 `du` 猜，直接查：

```sql
SELECT NAME,
       ROUND(FILE_SIZE / 1024 / 1024)      AS file_mb,
       ROUND(ALLOCATED_SIZE / 1024 / 1024) AS alloc_mb
FROM INFORMATION_SCHEMA.INNODB_TABLESPACES
ORDER BY FILE_SIZE DESC
LIMIT 20;
```

`FILE_SIZE` 是文件当前长度，`ALLOCATED_SIZE` 是文件系统实际分配的大小——两者差得多，说明文件里有大量空洞，通常来自大批量 `DELETE` 之后没有重建表。

## Ownership and Deletion

「能不能删」这一列比「是什么」更容易出事，因为大部分错误是不可逆的：

| 文件 | 谁创建 | 正确清理方式 | 手删的后果 |
| :--- | :--- | :--- | :--- |
| `ibdata1` | 初始化时 | 不能单独清；要变大小只能整实例重建 | 实例起不来 |
| `*.ibd` | `CREATE TABLE` | `DROP TABLE` / `TRUNCATE TABLE` | 数据字典仍指向它，表损坏且无法访问 |
| `mysql.ibd` | 初始化时 | 不能清 | 实例起不来 |
| `#innodb_redo/*` | 初始化 / 扩容 | 调 `innodb_redo_log_capacity` 由引擎自己增减 | 崩溃恢复失败，只能靠备份重建 |
| `undo_001` / `undo_002` | 初始化 | `ALTER UNDO TABLESPACE ... SET INACTIVE` 后 `DROP` | 恢复失败 |
| doublewrite 文件 | 启动时 | 不能清 | 崩溃恢复时丢页 |
| `ibtmp1` | 启动或首次需要时 | 停机后直接删，重启重建 | 停机状态下删无害 |
| `ib_buffer_pool` | 正常 shutdown 时 | 直接删，只丢预热 | 无 |
| `binlog.*` | 运行期 | `PURGE BINARY LOGS TO '<file>'` 或等 `binlog_expire_logs_seconds` 到期 | index 与实际文件不符，需 `PURGE` 或 `RESET BINARY LOGS AND GTIDS` 修正 |

## Table File

8.0 之前，每张表在数据库目录下还有一个 `.frm` 文件，由 Server 层用来存表定义；InnoDB 只负责数据与索引。

8.0 起 **`.frm` 被取消**：表定义进入**事务型数据字典**（落在 `mysql.ibd`），因此 DDL 可以与所影响的表数据在同一事务里原子提交。此外每个**持久**表空间文件内部还保存一份 SDI（serialized dictionary information）：9.7 手册明确 SDI 存在于 file-per-table 与 general tablespace 的 `.ibd`、系统表空间的 `ibdata*` 以及 `mysql.ibd` 中，而临时表空间与 undo 表空间没有 SDI。

所以「`.frm` 合并进 `.ibd`」这种说法并不准确——定义本体在数据字典表里，`.ibd` 内的 SDI 是一份便于表空间离线识别的副本。

```shell
ibd2sdi --dump-file=a.txt a.ibd
```

`ibd2sdi` 是提取 SDI 的官方工具，可在实例运行时或离线使用；它不支持临时表空间与 undo 表空间文件。当数据字典损坏、只剩 `.ibd` 文件时，它是唯一能读回表结构的官方途径。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Tablespace](/docs/CS/DB/MySQL/tablespace.md)
- [Server Log](/docs/CS/DB/MySQL/serverlog.md)
- [Redo Log](/docs/CS/DB/MySQL/redolog.md)
- [InnoDB Storage Engine](/docs/CS/DB/MySQL/InnoDB.md)
- [Double-Buffer](/docs/CS/DB/MySQL/Double-Buffer.md)

## References

- [MySQL 9.7 Reference Manual: Data Directory](https://dev.mysql.com/doc/refman/9.7/en/data-directory.html)
- [MySQL 9.7 Reference Manual: Using Option Files](https://dev.mysql.com/doc/refman/9.7/en/option-files.html)
- [MySQL 9.7 Reference Manual: ibd2sdi — InnoDB Tablespace SDI Extraction Utility](https://dev.mysql.com/doc/refman/9.7/en/ibd2sdi.html)
- [MySQL 9.7 Reference Manual: The MySQL Data Dictionary](https://dev.mysql.com/doc/refman/9.7/en/data-dictionary.html)
