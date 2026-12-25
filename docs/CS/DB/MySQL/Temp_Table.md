## Introduction

临时表在 MySQL 里有两个完全不同的东西同名：**用户临时表**（`CREATE TEMPORARY TABLE`）和**内部临时表**（优化器为排序、分组、去重、物化悄悄建的）。前者是给应用用的表，后者是执行计划的副作用。

线上遇到的「临时表把磁盘撑爆」「`Using temporary` 就慢」全部属于后者。这一篇只关心后者：它在哪一级水位、什么时候落盘、怎么判定。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 核实基线 | tag `mysql-9.7.2`（`storage/temptable/`、`sql/sql_tmp_table.cc`） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10）；5.7 的内部临时表走 MEMORY 引擎，与今天不同 |
| 核实日期 | 2026-10-08 |

## Mental Model

![图 1. 上半是内部临时表的三级水位（内存 `temptable_max_ram` 1G → 匿名 mmap `temptable_max_mmap` 1G → InnoDB 会话临时表空间），中间列出谁在偷偷建临时表，下半对比三种不同的落盘路径（临时表、filesort 溢出、binlog 缓存）。](img/mysql-temp-table.svg)

读法：**临时表是溢出的产物，不是磁盘的产物**。绝大多数慢查询里的临时表根本没落盘，真正出事的是第三级水位。判断落没落盘只看 `Created_tmp_disk_tables` 的增量，`Using temporary` 只说明建了。

## Two Kinds Of Temporary Table

| 维度 | 用户临时表 | 内部临时表 |
| :--- | :-- | :-- |
| 创建方式 | `CREATE TEMPORARY TABLE` | 执行计划推导，用户不可见 |
| 可见性 | 仅当前会话，可遮蔽同名普通表 | 仅当前语句 |
| 引擎 | `default_tmp_storage_engine`，默认 **InnoDB** | `internal_tmp_mem_storage_engine`，默认 **TempTable** |
| 写 binlog | 不写（因此副本上没有这张表） | 不写 |
| 生命周期 | 会话结束或显式 `DROP` | 语句结束 |
| 磁盘位置 | `#innodb_temp` 会话表空间 | 会话表空间（仅溢出时） |
| 崩溃后 | 消失 | 消失 |

第一行与第五行合起来有个常被忽略的后果：**主从切换后临时表一定丢**，依赖临时表中转的业务逻辑（比如分页游标、批量中间结果）在切换后必然出错。这也是规范里「禁止使用临时表」这条的由来，见 [Database Standards](/docs/CS/DB/MySQL/Database_Standards.md)。

`MEMORY` 引擎作为**表引擎**仍然存在，但它早就不承载内部临时表了。把「内部临时表改用 TempTable」误读成「MEMORY 引擎已废弃」，是旧资料带来的常见错误——这一点在 [Storage Engines](/docs/CS/DB/MySQL/plugin.md) 里也点过。

## Watermarks

内部临时表由 TempTable 引擎承载（8.0.16 起默认），它在内存里用「块 + 变长」的方式组织数据，按列存与行存混合以减少 VARCHAR 浪费。三级水位：

| 级 | 载体 | 控制参数 | 默认值 |
| :--- | :-- | :-- | :-- |
| 1 | 内存块 | `temptable_max_ram` | 1 GiB |
| 2 | 匿名 mmap | `temptable_use_mmap` / `temptable_max_mmap` | ON / 1 GiB |
| 3 | 磁盘 | InnoDB 会话临时表空间（`innodb_temp_tablespaces_dir`，默认 `#innodb_temp`） | 无上限，按会话分配 |

第二级值得单独理解：`mmap` 的部分**不计入 TempTable 的内存统计**，但实实在在占着进程的 RSS。所以「`memory/sql/Temptable` 只有几百 M，机器却被 OOM 打死」是可能的——去看 `ps` 的 RSS 而不是 performance_schema 的内存表。

第三级的表空间不是用完就删：会话结束时归还池子、文件保留，只有 `innodb_temp_tablespaces_dir` 下的文件被删才会真正回收空间。磁盘被打满之后即使查询结束，空间也不会自动回来。

## Inside TempTable

TempTable 是 8.0.16 起内部临时表的默认载体，它替换 MEMORY 引擎的理由只有一个：**MEMORY 按最大宽度定长分配**，一行 `VARCHAR(8000)` 不管实际塞了几个字符都占 8KB。

![图 2. 上半是 TempTable 的三层分配（块 → chunk → 行与列数据），中间是定长列整列连续、变长列行内只留指针的混合布局，下半说明它与磁盘临时表的分界落在字节而不是行数上。](img/mysql-temptable-layout.svg)

读法：**定长列按列排、变长列按行排**。这条设计决定了它在「短键、多行」场景极省内存，在「少量宽列」场景退化得比预期快。

| 层 | 事实 |
| :--- | :-- |
| 块（block） | 向系统申请内存的单位；`temptable_max_ram` 统计的是这一层的累计 |
| chunk | 块内切出的片段；释放后回到空闲链，**不还给系统** |
| 行 | 定长列的数据整列连续存放；变长列在行内留指针，超长部分单独占 chunk |
| 短字符串 | 不超过内联阈值的直接在行内一块小缓冲里，不单独分配 |

两处与 MEMORY 的实质差别：

- **变长列不再按最大宽度预留**，`TEXT` / `VARCHAR(8000)` 只按实际长度占空间。
- **数字列整列连续**，`SUM`、`AVG` 一类需要扫单列的算子局部性更好；MEMORY 做不到，因为它每行是一块定长记录。

推论也直接：同一份查询，**列更宽会比行更多更早落盘**。所以调 `temptable_max_ram` 之前先判断是「宽行」还是「多行」——前者要从 SQL 上裁列，后者才轮到调参数。

## Who Creates Them

| 场景 | 为什么建 | 能不能消除 |
| :--- | :-- | :-- |
| `GROUP BY` / `DISTINCT` | 需要按分组键排序或去重，索引给不出顺序 | 加匹配的索引可以消掉 |
| `UNION`（非 `UNION ALL`） | 去重需要统一容器 | 改 `UNION ALL` 或拆成两次查询 |
| 派生表 | 无法合并进外层时物化（`derived_merge` 关掉或含聚合/`LIMIT`） | 改写 `JOIN` 或子查询 |
| `IN` 子查询半连接退化 | 半连接策略不适用时物化成临时表 | 改 `EXISTS` 或加索引让半连接生效 |
| 排序 + 大结果集 | `ORDER BY` 无索引可用 | 见下一节，这条走的是另一条落盘路径 |

`EXPLAIN` 的 `Extra` 出现 `Using temporary` 就是这张表里前四行的信号。它和 `Using filesort` 常常同时出现，但**两者落的是不同的盘**。

## Three Spill Paths

这是最容易被混为一谈的一处，三条路径的参数、目录、代价都不一样：

| 路径 | 触发 | 位置 | 参数 |
| :--- | :-- | :-- | :-- |
| 内部临时表溢出 | 超过两级内存水位 | `#innodb_temp` 会话表空间 | `temptable_max_ram`、`temptable_max_mmap` |
| filesort 溢出 | 待排序数据超过排序缓冲 | `tmpdir` 下的临时文件 | `sort_buffer_size`（默认 256K） |
| binlog cache 溢出 | 事务的 binlog 事件超过缓存 | `tmpdir` 下的 cache 文件 | `binlog_cache_size`（默认 32K） |

区别在于：第一条由**执行计划**决定，第二、三条由**数据量**决定。所以调 `tmp_table_size` 只影响第一条的一个侧面（兼容旧参数，见下），对 filesort 完全无效。

一个常被误读的现象：跑完大查询后内存占用不下降。原因是 chunk 释放后回到 TempTable 的空闲链，等下一次同会话的临时表复用，而内存统计按「已向系统申请」累加。要看真实占用，得同时看 `memory/sql/Temptable` 与进程 RSS。

`tmp_table_size` 与 `max_heap_table_size` 这两个老参数今天的作用范围已经收窄：它们主要约束 MEMORY 引擎表（用户临时表若用 MEMORY 引擎），对 TempTable 承载的内部临时表不再起决定作用。看到旧调优文章写「把 `tmp_table_size` 调大到 1G 解决临时表落盘」，要按上面的三级水位重新判断。

## Observing

| 入口 | 看什么 |
| :--- | :-- |
| `SHOW GLOBAL STATUS LIKE 'Created_tmp%'` | `Created_tmp_tables`（建了多少）、`Created_tmp_disk_tables`（其中多少落盘）、`Created_tmp_files`（`tmpdir` 下的文件数） |
| `EXPLAIN` 的 `Extra` | 是否 `Using temporary` / `Using filesort` |
| `performance_schema.memory_summary_global_by_event_name` | `memory/sql/Temptable/...` 各级内存占用 |
| `INFORMATION_SCHEMA.INNODB_TEMP_TABLE_INFO` | **用户**临时表（InnoDB 承载的那些）的清单 |
| `ls $tmpdir`、`ls datadir/#innodb_temp` | 落到磁盘的实际文件 |

一个实用的判定式：`Created_tmp_disk_tables / Created_tmp_tables` 的比值才是「临时表落盘率」，两个绝对值都会随 QPS 一起涨，单看没有意义。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Optimization](/docs/CS/DB/MySQL/Optimization.md)
- [Storage Engines](/docs/CS/DB/MySQL/plugin.md)
- [memory](/docs/CS/DB/MySQL/memory.md)
- [File](/docs/CS/DB/MySQL/file.md)
- [Database Standards](/docs/CS/DB/MySQL/Database_Standards.md)

## References

1. [MySQL 9.7 Reference Manual: Internal Temporary Table Use in MySQL](https://dev.mysql.com/doc/refman/9.7/en/internal-temporary-tables.html)
2. [MySQL 9.7 Reference Manual: temptable_max_ram and Related Variables](https://dev.mysql.com/doc/refman/9.7/en/server-system-variables.html#sysvar_temptable_max_ram)
3. [MySQL 9.7 Reference Manual: CREATE TEMPORARY TABLE Statement](https://dev.mysql.com/doc/refman/9.7/en/create-temporary-table.html)
4. [MySQL 9.7 Reference Manual: InnoDB Temporary Tablespaces](https://dev.mysql.com/doc/refman/9.7/en/innodb-temporary-tablespace.html)
5. [MySQL 9.7 Reference Manual: Server Status Variables](https://dev.mysql.com/doc/refman/9.7/en/server-status-variables.html)
