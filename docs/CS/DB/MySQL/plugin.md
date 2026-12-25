## Introduction

MySQL 与「一个数据库只有一种存储实现」的 DBMS 不同，采用**插件式存储引擎架构**：Server 层负责连接管理、SQL 解析与优化、表达式求值、binlog 记录等通用逻辑，而数据如何存储、如何建索引、如何加锁、如何实现事务，交给可插拔的**存储引擎**。

引擎是**按表**而非按库指定的——同一个库的不同表可以用不同引擎，这正是「插件」二字在实际使用中的体现。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2` |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |

## Mental Model

![图 1. 插件式引擎：上层 Server 只认 Handler API、不认具体引擎；读法是从上往下——同一句 SQL 落到同一组 ha_* 接口，差别全在下面的实现里](img/mysql-engine-plugin.svg)

图 1. 插件式引擎的调用关系：读法是看 Server 层与引擎之间的那条窄接口——接口越窄，引擎越好替换。

| 推论 | 依据 | 后果 |
| :--- | :--- | :--- |
| Server 层不认识任何具体引擎 | 执行器只调 `handler` 的虚函数 | 换引擎不用改 SQL 层，但引擎能提供的能力也被这层接口限死 |
| 能力边界由引擎决定 | 事务、外键、行锁、崩溃恢复都是引擎自己实现的 | 「MySQL 支持事务」这句话严格说只对 InnoDB 成立 |
| 换引擎等于重建表 | `ALTER TABLE ... ENGINE=X` 按新引擎重写全部数据 | 大表换引擎要按重建停机窗口预估，不是元数据变更 |

## Architecture

四层分工，越往下越靠近数据：

| 层 | 负责 |
| :--- | :--- |
| 连接层 | 连接处理、授权认证、线程复用、SSL |
| 服务层 | SQL 接口、解析器、[优化器](/docs/CS/DB/MySQL/Optimizer.md)、内置函数、存储过程/触发器/视图（查询缓存已于 8.0 移除） |
| 引擎层 | 数据的存取与索引实现，通过 Handler API 向服务层提供统一的行读写接口 |
| 存储层 | 落在文件系统上的数据文件、索引文件、redo / undo / binlog |

## Handler API

「插件式」的技术实质是一个抽象基类 `handler`：Server 层只持有 `handler*`，从不关心背后是 InnoDB 还是 MyISAM。执行器想拿一行数据、想全表扫、想写一行，调的都是这个基类上的虚函数：

| 接口 | 执行器什么时候调 |
| :--- | :--- |
| `ha_open` / `ha_close` | 打开、关闭一张表 |
| `ha_index_read_map` | 按索引键读一行（点查与范围扫都走它） |
| `ha_rnd_next` | 全表扫的「读下一行」 |
| `ha_write_row` / `ha_update_row` / `ha_delete_row` | 插入、更新、删除一行 |
| `ha_external_lock` | 语句级加解锁（表锁语义的挂载点） |

这组接口解释了三件事：

- **为什么索引结构可以完全不同**：接口只承诺「按 key 读一行」「按顺序读下一行」，B+Tree、Hash、堆表都能实现，Server 层不需要知道。
- **为什么事务语义由引擎给**：`handler` 上并没有 `begin` / `commit`，事务走的是引擎注册的 `handlerton` 回调；不支持事务的引擎直接回报「不支持」。
- **为什么跨引擎 JOIN 能跑**：执行器对每张表各持一个 `handler`，逐行取、逐行比，与引擎无关。

## Plugin Registration

引擎本身是一个 `MYSQL_STORAGE_ENGINE_PLUGIN`，在启动时把自己的 `handlerton`、初始化/反初始化函数、状态变量与系统变量注册进 Server。InnoDB 的声明如下（节选，`innobase` 为插件名）：

```cpp
mysql_declare_plugin(innobase){
    MYSQL_STORAGE_ENGINE_PLUGIN,
    &innobase_storage_engine,
    innobase_hton_name,
    PLUGIN_AUTHOR_ORACLE,
    "Supports transactions, row-level locking, and foreign keys",
    PLUGIN_LICENSE_GPL,
    innodb_init,   /* Plugin Init */
    nullptr,       /* Plugin Check uninstall */
    innodb_deinit, /* Plugin Deinit */
    INNODB_VERSION_SHORT,
    innodb_status_variables_export, /* status variables */
    innobase_system_variables,      /* system variables */
    nullptr,                        /* reserved */
    0,                              /* flags */
},
    i_s_innodb_trx, i_s_innodb_cmp, i_s_innodb_cmp_reset, i_s_innodb_cmpmem,
    i_s_innodb_cmpmem_reset, i_s_innodb_cmp_per_index,
    i_s_innodb_cmp_per_index_reset, i_s_innodb_buffer_page,
    i_s_innodb_buffer_page_lru, i_s_innodb_buffer_stats,
    i_s_innodb_temp_table_info, i_s_innodb_metrics,
    i_s_innodb_ft_default_stopword, i_s_innodb_ft_deleted,
    i_s_innodb_ft_being_deleted, i_s_innodb_ft_config,
    i_s_innodb_ft_index_cache, i_s_innodb_ft_index_table, i_s_innodb_tables,
    i_s_innodb_tablestats, i_s_innodb_indexes, i_s_innodb_tablespaces,
    i_s_innodb_columns, i_s_innodb_virtual, i_s_innodb_cached_indexes,
    i_s_innodb_session_temp_tablespaces

    mysql_declare_plugin_end;
```

前半段是引擎能力声明（含事务与行锁的文案、初始化函数、状态变量与系统变量表），后半段是它顺带注册的 `INFORMATION_SCHEMA` 表——`INNODB_TRX`、`INNODB_TABLESPACES`、`INNODB_BUFFER_PAGE` 这些表之所以存在，是因为 InnoDB 插件把它们一起注册了进来。

> [!NOTE]
> 插件是个更大的概念：引擎只是插件类型之一，此外还有 UDF、审计、认证、复制、`SEMISYNC` 等。8.0 起另有一套 **component** 体系（`INSTALL COMPONENT 'file://component_validate_password'`，注册信息落在 `mysql.component`），与 plugin 并存而互不替代。

## Common Engines

### InnoDB

MySQL **5.5 之后**的默认引擎，也是唯一提供完整事务能力的引擎。细节见 [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)，这里只列与「选型」相关的特征：

- 支持 ACID 事务（[redo](/docs/CS/DB/MySQL/redolog.md) / [undo](/docs/CS/DB/MySQL/undolog.md)、MVCC）、行级锁、外键；
- 聚簇索引组织表（[Index](/docs/CS/DB/MySQL/Index.md)）：数据即主键索引的叶子，二级索引叶子存主键值；
- 物理文件：file-per-table 下是 `xxx.ibd`（数据与索引同一文件，受 `innodb_file_per_table` 控制），另加 `ibdata1`、redo、undo、doublewrite 等引擎级文件，见 [tablespace](/docs/CS/DB/MySQL/tablespace.md) 与 [file](/docs/CS/DB/MySQL/file.md)。

### MyISAM

MySQL 5.5 之前的默认引擎，今天只适合极窄的场景：

- **不支持事务、不支持外键、只有表锁**，并发写能力弱；只读或纯追加场景下访问快、占用空间小；
- 文件三件套：`xxx.MYD`（数据）、`xxx.MYI`（索引）、`xxx.sdi`（表结构，8.0 前是 `.frm`），索引与数据分离、非聚簇；
- 崩溃后可能长时间 `REPAIR TABLE`，这也是它在核心业务里被淘汰的主因。

### MEMORY

- 数据全部放内存，默认 **Hash 索引**（也可建 B-Tree），重启即丢，容量受 `max_heap_table_size` / `tmp_table_size` 约束；
- 磁盘上只有表结构 `xxx.sdi`，没有数据文件；
- 它用内存做存储，与 InnoDB 拿内存做 [Buffer Pool](/docs/CS/DB/MySQL/memory.md) 完全是两件事：前者是「表就活在内存里」，后者是「磁盘表的缓存」。

### Built-in Others

| 引擎 | 用途 | 注意 |
| :--- | :--- | :--- |
| `CSV` | 数据存为逗号分隔文本，可直接被外部程序读写 | 无索引、无事务；`mysql.general_log` / `slow_log` 的落表形式就是它 |
| `ARCHIVE` | 高压缩比归档，只支持 `INSERT` 与 `SELECT` | 无索引、无更新删除 |
| `BLACKHOLE` | 写入即丢弃，读永远为空 | 常用于复制中继与压测 |
| `MERGE` | 把多个 MyISAM 表当成一个逻辑表 | 依赖 MyISAM，限制多 |
| `FEDERATED` | 访问远端 MySQL 表 | 默认 `DISABLED`，需启动时显式开启 |
| `PERFORMANCE_SCHEMA` | 性能采集，表是内存结构 | 只读，不作为业务表引擎 |

### Comparison

| 特点 | InnoDB | MyISAM | MEMORY |
| :--- | :--- | :--- | :--- |
| 事务 | **支持（ACID）** | 不支持 | 不支持 |
| 锁粒度 | **行锁**（也可表锁） | 表锁 | 表锁 |
| 外键 | **支持** | 不支持 | 不支持 |
| B+Tree 索引 | 支持 | 支持 | 支持 |
| Hash 索引 | 不直接建（有自适应 Hash） | 不支持 | **默认支持** |
| 全文索引 | 5.6 起支持 | 支持 | 不支持 |
| 索引组织方式 | 聚簇（数据即主键索引叶子） | 非聚簇（`.MYI` / `.MYD` 分离） | 内存结构 |
| 崩溃后 | 靠 redo 前滚 + undo 回滚 | 可能需 `REPAIR TABLE` | 数据全丢 |
| 典型用途 | 几乎所有 OLTP | 只读 / 归档边缘场景 | 会话级临时表、维表缓存 |

**InnoDB vs MyISAM 的三句话**：① 是否支持事务；② 行锁还是表锁；③ 是否支持外键。再补一句聚簇索引与崩溃恢复（redo）的差别就够了。

## Choosing an Engine

- **默认就选 InnoDB**：需要事务、外键、高并发读写、要求崩溃恢复的业务。现代 MySQL 几乎没有主动选 MyISAM 的理由。
- **MyISAM**：只读或纯追加、几乎不更新删除、不要求事务的边缘场景；且要接受崩溃后的修复代价。
- **MEMORY**：会话内临时数据、小维表缓存，要接受易失与容量限制；需要持久化的缓存优先考虑 [Redis](/docs/CS/DB/Redis/Redis.md)。
- **CSV / ARCHIVE**：数据交换与归档，不要指望它们承担查询。

查现状用 `SHOW ENGINES`（`Support` 列为 `DEFAULT` / `YES` / `NO` / `DISABLED`），或直接查表：

```sql
SELECT ENGINE, SUPPORT FROM information_schema.ENGINES ORDER BY ENGINE;
```

## Links

- [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [tablespace](/docs/CS/DB/MySQL/tablespace.md)
- [file](/docs/CS/DB/MySQL/file.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)

## References

- [MySQL 9.7 Reference Manual: Alternative Storage Engines](https://dev.mysql.com/doc/refman/9.7/en/storage-engines.html)
- [MySQL 9.7 Reference Manual: The InnoDB Storage Engine](https://dev.mysql.com/doc/refman/9.7/en/innodb-storage-engine.html)
- [MySQL 9.7 Reference Manual: MySQL Server Plugins](https://dev.mysql.com/doc/refman/9.7/en/server-plugins.html)
