## Introduction

MySQL server 的日志不是一件事，而是四条互不相干的管道：**错误日志**记录 mysqld 自己出了什么事，**通用查询日志**记录客户端发来了什么，**慢查询日志**记录哪些语句跑得慢，**二进制日志**记录数据被改成了什么样。前三条是诊断手段，可以随时开关；只有 binlog 是复制与按时间点恢复（PITR）的依据，必须一直开着。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |

## Mental Model

![图 1. 四条 server log：左列三条诊断日志可在线开关，右列 binlog 是复制与 PITR 的唯一依据；读法是先认「谁写」，再判断「能不能关」](img/mysql-server-logs.svg)

图 1. 四条 server log：读法是先看左列「谁写」，再看中间那条日志有没有开关，最后看右列落到文件还是表。三条诊断日志都能在线开关，binlog 不能关。

三条由此而来的推论：

| 推论 | 依据 | 实际影响 |
| :--- | :--- | :--- |
| 日志的开销差别在「写不写、写几次」，不在「写多大」 | general log 每条语句一次写，慢日志只在超阈值时写，binlog 每个事务一次组提交 | 开 general log 能把 QPS 打下来，开慢日志几乎无感 |
| 只有错误日志没有开关 | mysqld 起不来时没有别的通道可说话 | 排查启动失败只能靠它，所以它永远开着 |
| 能落表的只有 general 与 slow，且都是 CSV 引擎 | `log_output` 只作用于这两条 | 表不支持事务与索引，长期开着查表会全表扫 |

`log_output` 取 `FILE`（默认）、`TABLE`、`NONE`，也可写 `FILE,TABLE` 同时落两处。它**不影响**错误日志与 binlog：错误日志只写文件或 stderr，binlog 只写文件。

## Error Log

错误日志是 mysqld 的自述：启动参数回显、InnoDB 初始化的关键值（redo 容量、buffer pool 大小）、崩溃恢复的进度、运行期的警告（连接被掐、认证失败、磁盘满）。

自 8.0 起，它变成一条**组件化管线**，由 `log_error_services` 决定数据流，默认 `log_filter_internal; log_sink_internal`：先用内置过滤器按 `log_error_verbosity` 等规则筛，再由内置 sink 以文本写出。分号分隔的顺序就是执行顺序，所以「先过滤后落盘」还是「先落盘后加字段」由你排。

| 组件 | 作用 |
| :--- | :--- |
| `log_filter_internal` | 按 `log_error_verbosity` 与 `log_error_suppression_list` 过滤 |
| `log_filter_dragnet` | 用规则语言（`dragnet`）按错误码 / 消息内容改写或丢弃 |
| `log_sink_internal` | 传统文本格式，默认 sink |
| `log_sink_json` | 每条一行 JSON，便于采集进日志系统 |

`log_error_verbosity` 是三档开关，默认 `2`：

| 取值 | 写入级别 |
| :--- | :--- |
| `1` | 只写 error |
| `2`（默认） | error + warning |
| `3` | error + warning + note |

把默认的 `2` 当成「什么都记」是常见误判：启动过程的大量提示、组件加载明细都在 note 级别，默认是**不写**的，排查启动异常要先调到 `3`。

落点由 `log_error` 决定：设了路径就写文件，没设就写 stderr（systemd 下即 journal，Windows 可用 `--console` 强制前台）。读文件时先看时间戳对不对——`log_timestamps` 默认 `UTC`，与本地时间差 8 小时，这是「日志时间和事发时间对不上」的头号原因。

轮转单独一条命令：`FLUSH ERROR LOGS`（关闭并重新打开文件）。`FLUSH LOGS` 管的是 binlog、general、slow，不管错误日志。

## General Query Log

通用查询日志回答一个问题：**客户端到底发了什么过来**。它记录连接与断开、收到的每一条语句原文（预处理语句以 `Prepare` / `Execute` / `Close stmt` 的形式出现），但不记录结果集。

默认关闭（`general_log=OFF`），可在线开关。写入位置同样受 `log_output` 控制：落文件就是 `general_log_file`，落表就是 `mysql.general_log`（CSV 引擎）。

它的代价是四条日志里最高的——每条语句一次写，且不区分读还是写。定位完就必须关：

```sql
SET GLOBAL general_log = ON;
-- 复现一次，拿到客户端实际发送的原文
SET GLOBAL general_log = OFF;
```

落表时值得记住两点：CSV 引擎没有索引，按时间过滤也是全表扫；`mysql.general_log` 不会自动清空，短时开启才安全。它的用途集中在「客户端说它发了、服务端说没收到」这类扯皮场景，不适合当审计日志——审计要的是 `audit_log` 插件或外部采集。

## Slow Query Log

慢查询日志回答另一个问题：**时间花在哪条语句上**。判定条件是两条同时成立：执行时间 ≥ `long_query_time`，且检查行数 ≥ `min_examined_row_limit`。

社区版 9.7 的开关就这八项，没有别的：

```text
slow_query_log                OFF
slow_query_log_file           <hostname>-slow.log
long_query_time               10.000000
min_examined_row_limit        0
log_queries_not_using_indexes OFF
log_slow_admin_statements     OFF
log_slow_replica_statements   OFF
log_slow_extra                OFF
log_output                    FILE
```

| 变量 | 作用与取舍 |
| :--- | :--- |
| `long_query_time` | 阈值，支持微秒（`0.1`），可会话级设置；`0` 表示全记 |
| `min_examined_row_limit` | 检查行数不到这个数就不记，用来滤掉「快但扫全表」的噪声 |
| `log_queries_not_using_indexes` | 无视耗时，只要没走索引就记；开了必须配 `log_throttle_queries_not_using_indexes` 限流 |
| `log_slow_admin_statements` | `ALTER TABLE`、`ANALYZE` 这类管理语句默认不记 |
| `log_slow_replica_statements` | replica 上回放的语句默认不记（旧名 `log_slow_slave_statements`） |
| `log_slow_extra` | 8.0.14 起，在每条语句后追加 `Rows_examined`、`Rows_sent`、`Tmp_tables`、`Sort_rows` 等字段 |
| `log_output` | `TABLE` 时写 `mysql.slow_log`（CSV），便于直接用 SQL 聚合 |

`log_slow_extra` 是这份日志从「字符串」变成「数据」的分界线：不开启时只能看到 `Query_time` 与 `Lock_time`，开启了才能直接判断是扫描多了还是排序多了，也才能对上 `performance_schema` 的口径。

> [!WARNING]
> 另一类常见的配置示例——`log_slow_filter = admin,filesort,...`、`log_slow_rate_limit`、`log_slow_verbosity`、`log_slow_disabled_statements`、`slow_launch_time`——属于 **Percona Server / MariaDB**。社区版执行 `SHOW VARIABLES LIKE 'log_slow%'` 只能看到上表那几项，写进 `my.cnf` 会以「未知系统变量」启动失败。同样，「把 EXPLAIN 计划写进慢日志」是云厂商与 Percona 的增强，社区版没有这个开关。

分析不要靠翻文件。`mysqldumpslow -s t -t 20 slow.log` 先按总耗时排前 20，需要按指纹归并、看单条语句的分布再上 `pt-query-digest`。

慢日志有个结构性盲区：它只在语句**执行结束后**写。被 `KILL` 掉的、还在跑的、把连接拖死的语句都不会出现——这类要用 `SHOW PROCESSLIST` 或 `performance_schema.events_statements_current` 现场看。

## Binary Log

从 server log 的角度，binlog 只需要记住三件事，实现细节全部在 [binlog](/docs/CS/DB/MySQL/binlog.md)：

| 维度 | binlog | 三条诊断日志 |
| :--- | :--- | :--- |
| 能否关闭 | 默认 ON，关掉就没有复制与 PITR | 除错误日志外都可在线开关 |
| 落点 | 只能写文件，没有 TABLE 形式 | general / slow 可落表 |
| 写入时机 | 事务提交时写 binlog cache，按 `sync_binlog` 决定 fsync | 事件发生即写 |
| 轮转 | `max_binlog_size`（默认 1G）+ `binlog_expire_logs_seconds`（默认 30 天） | `FLUSH LOGS` 手动轮转 |

`sync_binlog=1` 是默认值，也是最安全的取值：每次提交组都把 binlog fsync 到盘。把它调大能换取吞吐，代价是崩溃时可能丢掉最后若干个提交组——而这些提交在 InnoDB 里可能已经落盘，于是副本与源端出现偏差。

## Choosing Which to Open

排查时按症状选，别一次全开：

| 症状 | 开哪条 | 代价 | 记得 |
| :--- | :--- | :--- | :--- |
| 客户端坚持「我发了这条 SQL」 | general log | 高，会显著拖慢实例 | 复现后立刻 `SET GLOBAL general_log=OFF` |
| 接口变慢但看不出哪条 SQL | slow log + `log_slow_extra` | 低，可长期开 | 阈值别设 1s 以上，先看 0.1s 档 |
| 启动失败、连接被掐、认证失败 | error log | 无 | 先把 `log_error_verbosity` 调到 3 |
| 副本追不上、要恢复到某个时刻 | binlog | 常开 | 保留期由 `binlog_expire_logs_seconds` 决定 |

## Links

- [binlog 二进制日志](/docs/CS/DB/MySQL/binlog.md)
- [复制与主从延迟 replica](/docs/CS/DB/MySQL/replica.md)
- [优化器与执行计划 Optimization](/docs/CS/DB/MySQL/Optimization.md)
- [InnoDB 存储引擎](/docs/CS/DB/MySQL/InnoDB.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)

## References

- [MySQL 8.4 Reference Manual: The Error Log](https://dev.mysql.com/doc/refman/8.4/en/error-log.html)
- [MySQL 8.4 Reference Manual: The General Query Log](https://dev.mysql.com/doc/refman/8.4/en/query-log.html)
- [MySQL 8.4 Reference Manual: The Slow Query Log](https://dev.mysql.com/doc/refman/8.4/en/slow-query-log.html)
- [MySQL 8.4 Reference Manual: The Binary Log](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)
