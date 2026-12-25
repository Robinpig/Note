## Introduction

binlog 是 Server 层的逻辑日志：它记的是「数据库发生了什么变更」，不是「哪一页的哪个字节被改了」。它的两个用途都很明确：

- **复制**：源库把 binlog 发给副本，副本重放同样的变更。
- **时间点恢复（PITR）**：备份恢复之后，把备份时刻之后产生的 binlog 重新执行一遍，把库推到指定时间点（完整流程与边界见 [Backup](/docs/CS/DB/MySQL/Backup.md)）。

不修改数据的语句不进 binlog——`SELECT`、`SHOW` 一概不记。但「可能改数据的语句」会记，比如 `DELETE` 一行都没匹配到、`UPDATE` 匹配不到行，在 `STATEMENT` 格式下同样会写进去（`ROW` 格式下不会产生行事件）。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-10-07 |

与 redo 的分界见 [Redo Log](/docs/CS/DB/MySQL/redolog.md)，副本侧的并行回放与延迟归因见 [replica](/docs/CS/DB/MySQL/replica.md)。

## Mental Model

### 三种格式，差在「记语句」还是「记行」

| 格式 | binlog 里存什么 | 什么时候用 |
| :--- | :--- | :--- |
| `STATEMENT` | 原始 SQL 语句 | 日志小，但非确定性语句会让副本与源库分叉 |
| `ROW` | 每行改前/改后的值 | 默认；确定性最强，日志可能很大 |
| `MIXED` | 默认按 `STATEMENT`，遇到不确定语句自动切 `ROW` | 兼容老系统的过渡选择 |

`STATEMENT` 的问题不是「偶尔不准」，而是**无法保证**：`UUID()`、`NOW()`、`RAND()`、带 `LIMIT` 而无 `ORDER BY` 的 `UPDATE`、依赖自增顺序的插入，都可能在副本上得到不同结果。所以服务端在判定一条语句「不能保证可安全复制」时会打一条警告 `Statement may not be safe to log in statement format`——看到它就说明这条语句的复制结果不可信。

`ROW` 格式把这个问题从根上消掉：副本不需要理解 SQL，只需要按行改数据。代价是日志体量与 IO。

![图 1. 同一条 UPDATE 的三种写法：上层是 STATEMENT / ROW / MIXED 各自的事件序列（Row 格式必须先用 Table_map 声明表、末尾用 Xid 对齐），中层是 `binlog_row_image` 三档（FULL / MINIMAL / NOBLOB）在「副本要不要靠自己的当前行」上的差别，下层是选型的一句话。](img/mysql-binlog-formats.svg)

三档 `binlog_row_image` 的取舍比格式本身更常被忽略：`MINIMAL` 只记主键做前镜像，副本必须靠自己现有的那一行才能算出改后的值——行不在、或已被别的路径改过，就会撞上 1032 或静默走偏。`FULL` 是默认值，也是唯一不依赖副本状态的选择。

### 一个事务在 binlog 里长什么样

`ROW` 格式下，一个事务的事件序列是固定的：

1. `Query`（`BEGIN`）开启事务。
2. `Table_map` 声明接下来要改哪张表——**它必在行事件之前**，因为行事件里只写表 ID，不写表名。
3. `Write_rows` / `Update_rows` / `Delete_rows` 记录行级变更，多条记录的变更可以共享一个事件。
4. `Xid` 事件标记提交，携带事务 ID，正是崩溃恢复时用来对齐 InnoDB 的凭据。

此外还有几类非事务事件：`Format_desc`（每个文件开头，声明版本与格式）、`Rotate`（切文件）、`Stop`（干净关库）、`GTID`（开启 GTID 时每个事务前一个）。

同一个事务产生的所有事件在 binlog 文件里**连续存放**，这是复制与恢复能按事务切分的前提。

## Version Coordinates

- 自 MySQL 8.0 起，binlog 默认开启（`log_bin=ON`，不再需要显式 `--log-bin`；此前默认关闭），复制与时间点恢复因此开箱可用。
- 默认的 `binlog_format` 为 `ROW`（`STATEMENT` / `MIXED` 仍可选）。
- `binlog_row_metadata` 控制 `ROW` 格式写入的列类型元数据量，取值 `MINIMAL`（默认，只记副本实际需要的元数据）或 `FULL`（记全部元数据）。9.7.2 源码 `sql/sys_vars.cc` 中确认存在。
- 8.0.x 时代控制并行回放依赖追踪的 `binlog_transaction_dependency_tracking`（COMMIT_ORDER / WRITESET / WRITESET_SESSION）在 9.7.2 源码树中已不存在——WRITESET 依赖追踪已是默认行为，不再由该开关选择。
- `binlog_row_image` 默认 `FULL`（记录改前与改后的完整行）；`MINIMAL` 只记主键与被改列，日志更小但部分回滚工具与审计需求会失效。

## Binlog Cache

事务不是每产生一个事件就往文件里写一次，而是先攒在会话自己的 binlog cache 里，提交时才整体写文件。每个会话有两个 cache：

| cache | 收什么 |
| :--- | :--- |
| `stmt_cache` | 修改**不支持事务**的表（如 `MyISAM`）产生的事件 |
| `trx_cache` | 修改**支持事务**的表产生的事件 |

`trx_cache` 本身分两级：

- 第一级是内存 buffer，大小由 `binlog_cache_size` 控制，默认 **32K**。
- 第二级是操作系统的临时文件（位于 tmp 目录，文件名以 `ML` 开头），事务大到内存装不下时溢出到这里。

两级合起来还有一个总上限 `max_binlog_cache_size`；超过它事务直接报错，这是「大事务打爆 binlog」的第一道闸。

事件粒度上还有个细节：**一条记录写进去不必然产生一个新事件**。一条记录各字段都很小时，多条记录可以共享同一个行事件，单个行事件最多装 `binlog_row_event_max_size` 字节（默认 **8192**）；如果某条记录本身就超过这个值，它会独享一个事件，此时事件大小不再受该变量限制。

## Two-Phase Commit

binlog 与 redo 是两份独立日志，各自能写成功、也能各自崩溃。要保证「binlog 里说提交的事务」与「InnoDB 里实际提交的事务」永远一致，只能靠两阶段提交。

### 四段：prepare → flush → sync → commit

| 段 | 做什么 | 谁在做 |
| :--- | :--- | :--- |
| 1 prepare | 引擎写 redo 的 prepare 记录；undo 段状态改为 `TRX_UNDO_PREPARED`，事务 XID 写进 undo 头；内存事务对象状态改为 `TRX_STATE_PREPARED` | `ha_prepare_low()` → 各引擎 `prepare` |
| 2 flush | 把 `trx_cache` 里的事件写进 binlog 文件的 page cache（尚未 fsync） | binlog group commit 的 flush 阶段 |
| 3 sync | 按 `sync_binlog` 决定是否立即 fsync | 同上，sync 阶段 |
| 4 commit | 引擎真正提交事务，undo 标记为已提交 | 引擎 `commit` |

第 1 段有一个刻意的设计：prepare 阶段**故意不刷 redo**。`MYSQL_BIN_LOG::prepare()` 在调用引擎 prepare 之前把会话的 `durability_property` 置成 `HA_IGNORE_DURABILITY`：

```cpp
/*
  Prepare the transaction in the transaction coordinator.

  This function will prepare the transaction in the storage engines
  (by calling @c ha_prepare_low) what will write a prepare record
  to the log buffers.
*/
int MYSQL_BIN_LOG::prepare(THD *thd, bool all) {
  DBUG_TRACE;

  thd->durability_property = HA_IGNORE_DURABILITY;

  CONDITIONAL_SYNC_POINT_FOR_TIMESTAMP("before_prepare_in_engines");
  int error = ha_prepare_low(thd, all);

  CONDITIONAL_SYNC_POINT_FOR_TIMESTAMP("after_ha_prepare_low");
  // Invoke `commit` if we're dealing with `XA PREPARE` in order to use BCG
  // to write the event to file.
  if (!error && all && is_xa_prepare(thd)) return this->commit(thd, true);

  return error;
}
```

之所以要这样，是因为 prepare 阶段刷一次 redo、commit 阶段再刷一次 binlog，等于让一次提交付两次 fsync。置成忽略持久性之后，redo 的刷盘被推迟到 binlog group commit 的 flush 阶段，与 binlog 的写合并成一批——这就是「组提交」在跨日志场景下的实际收益。

引擎侧的 prepare 对只读事务直接跳过，只有真正写过数据的引擎才参与两阶段提交：

```cpp
int ha_prepare_low(THD *thd, bool all) {
  DBUG_TRACE;
  int error = 0;
  Transaction_ctx::enum_trx_scope trx_scope =
      all ? Transaction_ctx::SESSION : Transaction_ctx::STMT;
  auto ha_list = thd->get_transaction()->ha_trx_info(trx_scope);

  if (ha_list) {
    for (auto const &ha_info : ha_list) {
      if (!ha_info.is_trx_read_write() &&  // Do not call two-phase commit if
                                           // transaction is read-only
          !thd_holds_xa_transaction(thd))  // but only if is not an XA
                                           // transaction
        continue;

      auto ht = ha_info.ht();
      int err = ht->prepare(ht, thd, all);
      /* ... */
    }
    DBUG_EXECUTE_IF("crash_commit_after_prepare", DBUG_SUICIDE(););
  }

  return error;
}
```

第 4 段之前还有一步 `trx_flush_logs()`——它才是把 redo 真正刷盘的地方，并且尊重刚才那个 `HA_IGNORE_DURABILITY`：被置成忽略时不刷，等 binlog 侧一起刷。

```cpp
static void trx_flush_logs(trx_t *trx, lsn_t lsn) {
  if (lsn == 0) {
    return;
  }
  switch (thd_requested_durability(trx->mysql_thd)) {
    case HA_IGNORE_DURABILITY:
      break;
    case HA_REGULAR_DURABILITY:
      trx->ddl_must_flush = false;
      trx_flush_log_if_needed(lsn, trx);
  }
}
```

![图 2. 一个事务怎么同时落进 binlog 与 redo：上半是提交的四段（prepare / flush / sync / commit），中间两条数据流分别是 trx_cache → binlog 文件 → fsync 与 log buffer → redo 文件 → fsync，下半用三个崩溃点说明「落在哪一段」如何决定事务是提交还是回滚。](img/mysql-binlog-2pc.svg)

### 没有 binlog 时不需要两阶段提交

这条边界解释了很多「为什么内部事务看起来不受两阶段提交约束」的疑问：

- 如果 binlog 没开，改表数据不产生 binlog，也就不需要保证 binlog 与数据一致，用户事务不必走两阶段提交。
- **InnoDB 内部事务是特例**：无论 binlog 开不开，内部事务都不写 binlog，因此也不需要两阶段提交。

## File Sync and Crash Recovery

binlog 默认每次写都同步到磁盘（`sync_binlog=1`）。如果它没开、或者机器（不只是 MySQL 进程）崩了，最后几条语句可能丢——`sync_binlog=N` 表示每 N 个提交组同步一次，N 越大吞吐越高、丢的窗口越大。

即使 `sync_binlog=1`，早期版本仍可能让表数据与 binlog 不一致：如果服务器在处理 `COMMIT` 时把若干预备事务依次写进 binlog、同步 binlog、然后才在 InnoDB 里提交，而在这两步之间异常退出，InnoDB 重启后会回滚该事务，但 binlog 里它还在。这个问题的正解就是给 XA 两阶段提交提供引擎支持——**8.0.0 起 InnoDB 的这项支持始终开启**，不再需要开关。

恢复时的一致性是这样拿回来的：重启后 InnoDB 先回滚未提交事务，Server 层再扫描最新的 binlog 文件、收集其中的 `Xid`，算出「最后一个有效位置」，然后让 InnoDB 把所有已经完整写入 binlog 的预备事务提交掉，并把 binlog 截断到该位置。结果是 binlog 精确反映 InnoDB 的数据，副本不会收到已被回滚的事务。

如果服务器发现 binlog 比它应有的长度短——丢了至少一个已成功提交的 InnoDB 事务——它会报错 `The binary log file_name is shorter than its expected size`。这条错误意味着这份 binlog 不可信，**复制必须从源库的新快照重新开始**，不能接着往下追。它只在 `sync_binlog=1` 且磁盘/文件系统确实执行了 sync 的前提下才不该出现（有些存储会假装 sync 完成）。

## File Rotation and Expiry

两个参数决定「binlog 占多少磁盘」：

| 参数 | 9.7 默认 | 作用 |
| :--- | :--- | :--- |
| `max_binlog_size` | 1G | 单个文件上限；事务跨越该边界时不切分，所以实际文件可能略大于 1G |
| `binlog_expire_logs_seconds` | 2592000（30 天） | 超过这个时间的文件被自动清理 |

自动清理之外，也可以显式清：`PURGE BINARY LOGS TO 'mysql-bin.000123'` 或 `PURGE BINARY LOGS BEFORE '2026-12-01 00:00:00'`。清理前必须确认所有副本都已经消费到该位置——把副本还没读的文件删掉，副本会直接断掉，只能重建。

## Canal and ES

用 Canal 把 MySQL 的增量变更同步到 ES，配置上要三件事：

1. 开启 binlog，`binlog_format=ROW`，`binlog_row_image=FULL`（Canal 需要完整行才能算出文档的最终形态）。
2. 给 Canal 一个能当副本读 binlog 的账号。
3. 给账号 `REPLICATION REPLICA` 与 `REPLICATION CLIENT` 权限（8.0.26 起 `REPLICATION SLAVE` 改名，旧名仍作别名可用）。

```mysql
CREATE USER canal IDENTIFIED BY 'canal';
-- 8.0.26 起权限改名为 REPLICATION REPLICA，旧名仍作别名可用
GRANT SELECT, REPLICATION REPLICA, REPLICATION CLIENT ON *.* TO 'canal'@'%';
FLUSH PRIVILEGES;
```

`REPLICATION CLIENT` 是给 `SHOW MASTER STATUS` 这类元信息查询用的，`,` 缺了它 Canal 拿不到位点。Canal 的服务端细节见 [Canal](/docs/CS/DB/Middleware/canal.md)。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [redo log](/docs/CS/DB/MySQL/redolog.md)
- [undo log](/docs/CS/DB/MySQL/undolog.md)
- [复制与主从延迟 replica](/docs/CS/DB/MySQL/replica.md)
- [Backup](/docs/CS/DB/MySQL/Backup.md)
- [InnoDB 存储引擎](/docs/CS/DB/MySQL/InnoDB.md)

## References

- [MySQL 9.7 Reference Manual: The Binary Log](https://dev.mysql.com/doc/refman/9.7/en/binary-log.html)
- [MySQL 9.7 Reference Manual: Binary Logging Formats](https://dev.mysql.com/doc/refman/9.7/en/binary-log-formats.html)
- [MySQL 9.7 Reference Manual: Replication Implementation](https://dev.mysql.com/doc/refman/9.7/en/replication-implementation.html)
