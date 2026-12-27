# SQLite

> [!IMPORTANT]
> 本文以 **SQLite 3.55.0（2026-12-07）** 为基线。

## Version Baseline

| 版本 | 时间 | 要点 |
| :-- | :-- | :-- |
| 3.51.3 | 2026 | 修 WAL-reset 竞态（两连接并发写/checkpoint 时可能漏事务，影响 3.7.0~3.51.2） |
| 3.54.0 | 2026-10-09 | CLI 提示符可展开状态、`.diskused` 取代 `sqlite3_analyzer`、`%J/%j`、`weekday -N`；不再支持 Windows XP |
| 3.54.1 | 2026-10-16 | 修 32 位构建的堆越界与 3.54.0 的用户问题 |
| **3.55.0** | 2026-12-07 | `SQLITE_LIMIT_CTES`；CLI 的 `.if/.elseif/.else/.endif`、`.safe`、`--runtests`、`capable(X)`；默认 `SQLITE_MAX_MMAP_SIZE` 提到 64 GiB；部分索引可做覆盖索引；tree-tracker 连接优化 |

与所有「文档滞后于代码」的项目一样，这里也有两处著名的陈旧页面：`vdbe.html` 描述的仍是 2.8.0 的栈式虚拟机（3.x 起已是寄存器式），`amalgamation.html` 的代码行数停在 3.37.0。凡涉版本数字，分册里都标了出处时点。

## Introduction

SQLite 是一个**实现 SQL 数据库引擎的 C 语言库**：没有独立进程、没有监听端口，应用把 `sqlite3.c` 编进自己体内，通过函数调用直接读写数据库文件。官方定位原话是「small, fast, reliable, choose any three」，而它真正的竞争对手不是 MySQL、PostgreSQL，而是 `fopen()`——SQLite 解决的是「单个应用在一台设备上的本地数据存储」，与客户端/服务器数据库面对的问题本就不同。

三条常被忽略的底色：**源码公有领域**，可以嵌入任何商业产品而不产生许可义务；**部署形态是单个跨平台文件**，字节序与字长差异都被文件格式吸收；**部署量是主流数据库中最大的**——所有手机与大多数计算机里都有它。

## Mental Model

四层都在一个进程里，这是它与客户端/服务器数据库最根本的差别：

| 层 | 关键对象 | 决定什么 | 出问题的表象 |
|---|---|---|---|
| 编译 | Lemon 解析器、代码生成 | 语句怎么变成程序 | 预编译语句失效、schema cookie 变化 |
| 执行 | VDBE 寄存器机 | 每条语句实际干多少活 | 扫描行数、临时表、排序溢出 |
| 存储 | B-tree、Pager、页缓存 | 一次读写要碰多少页 | 页缓存不足、溢出链、碎片 |
| 文件 | VFS、锁、日志 | 并发与崩溃恢复的形状 | BUSY、热日志、`-wal` 膨胀 |

![图 1. 四层全在一个进程里：读法——任何一层出问题都表现为 SQL 变慢，先定位层再谈优化](./img/sqlite-mental-model.svg)

这条差别决定排障顺序：**先看锁，再看计划，最后看磁盘**。没有网络往返这一项，所以「慢」只剩 CPU、IO、锁等待三种可能。

## Architecture

一次查询在进程内走完四段流水线，中间没有任何网络边界：

```
应用代码
  │  sqlite3_prepare_v2() / sqlite3_step() / sqlite3_bind_*()
  ▼
SQL 编译器 ── tokenizer → Lemon 生成的 LALR(1) 解析器 → 代码生成器
  │            产出：一条 VDBE 字节码程序
  ▼
VDBE ── 寄存器虚拟机，逐条执行 OP_* 指令
  │
  ▼
B-tree + Pager ── 页缓存（默认约 2 MB）→ 文件锁 → OS 文件接口（VFS）
  │
  ▼
单个数据库文件（+ 可选的 -journal / -wal / -shm 伴随文件）
```

- **SQL 编译器**把每条语句编译成 VDBE 程序，文法在 `src/parse.y`；同一条 SQL 只需编译一次（prepared statement）。
- **VDBE** 是 SQLite 的心脏，3.x 是寄存器式虚拟机，每条指令带 5 个操作数。观测手段见 [Query_Planner](/docs/CS/DB/SQLite/Query_Planner.md)。
- **Pager** 以页为单位读写、管页缓存与文件锁，把 B-tree 与文件系统隔开；VFS 可替换，因此能跑在内存、压缩文件或自定义介质上。
- **扩展以虚表形态挂进来**：FTS5、JSON、RTREE、dbstat 都是模块，编译开关见 [Configuration](/docs/CS/DB/SQLite/Configuration.md)，接口见 [Extensions](/docs/CS/DB/SQLite/Extensions.md)。

源码分发形态是 **amalgamation**：100 多个源文件拼成单个 `sqlite3.c`（内含 `sqlite3.h`），单翻译单元让编译器做跨过程内联，官方实测快 5%~10%。调试器受不了行长号时可用 split amalgamation。

## Map of This Section

八个分册对应八类问题，也对应使用 SQLite 时八种不同的翻车方式：

- **[File_Format](/docs/CS/DB/SQLite/File_Format.md)**——「库文件到底长什么样」。100 字节头、b-tree 页、记录 serial type、varint、溢出阈值，以及 `-wal` 与 `-journal` 的二进制布局。
- **[Transactions_and_Locking](/docs/CS/DB/SQLite/Transactions_and_Locking.md)**——「并发为什么是这个形状」。五档锁、热日志回滚、WAL 快照与 checkpoint、`SQLITE_BUSY` 家族。
- **[Query_Planner](/docs/CS/DB/SQLite/Query_Planner.md)**——「SQL 是怎么跑的」。VDBE、嵌套循环规划、覆盖索引 / LIKE / OR 三类优化、自动索引、N3 规划器。
- **[Type_System](/docs/CS/DB/SQLite/Type_System.md)**——「为什么本地全绿、上线即炸」。柔性类型、五档亲和性、三种行模型、官方怪癖清单。
- **[Configuration](/docs/CS/DB/SQLite/Configuration.md)**——「哪些开关值得拧」。PRAGMA 的三种作用域、三档线程模型、编译期选项表。
- **[Operations](/docs/CS/DB/SQLite/Operations.md)**——「日常怎么养」。备份三条路、VACUUM 与 auto_vacuum、checkpoint、体检与 `.recover`、CLI。
- **[Extensions](/docs/CS/DB/SQLite/Extensions.md)**——「能力从哪来」。虚表接口、FTS5 / JSON / R-Tree / dbstat / zip，以及 blob I/O、serialize、session 四类编程接口。
- **[C_API](/docs/CS/DB/SQLite/C_API.md)**——「怎么正确嵌进宿主程序」。对象图、语句五步、错误码归属、自定义函数与钩子、限制与 VFS。

## Applicable Scenarios

官方判据朴素得可爱：**数据与应用是否被网络分开、是否有许多并发写者、数据是否大到放不进单个文件**——三个都答「否」，就选 SQLite。

适合：手机/机顶盒/车载/工控/医疗设备等无人值守环境的嵌入式存储；桌面应用的**应用文件格式**（File/Open 就是 `sqlite3_open`，Save 变多余）；中低流量网站（保守线约 10 万次/天，SQLite 官网自身每天 40~50 万请求）；本地数据分析（CSV 导入 + SQL，结果单文件可邮件）；企业库的本地缓存；数据传输与归档（SQLAR 可平替 ZIP）。

不适合：多客户端跨网写同一库文件（POSIX advisory lock 在许多 NFS 上有缺陷，官方明说不要在网络文件系统上用）、写密集型高并发（任意时刻单写者，写事务典型几十毫秒，靠 `busy_timeout` 排队）、接近 TB 级且还要继续长的数据集。

| 条件 | 选择 |
| :--- | :--- |
| 数据与应用通过网络分离？ | 客户端/服务器 |
| 许多并发写入者？ | 客户端/服务器 |
| 数据量大到无法放入单个磁盘文件？ | 客户端/服务器 |
| 其他情况（设备本地存储、低写入并发、小于 1TB） | SQLite |

体积硬顶约 **281 TB**（2^48 字节），但多数文件系统对单文件的上限先到。

## Comparison

同一格里最常见的两个邻居，差别不在功能多少，而在于「谁是进程」：

| 维度 | SQLite 3.55 | H2 | DuckDB |
|---|---|---|---|
| 形态 | C 库，编进宿主进程 | Java 库，可嵌入也可起 server | C++ 库，进程内 |
| 存储 | 单文件 + B-tree，格式冻结二十年 | MVStore（copy-on-write 日志结构） | 列式文件 + 向量化执行 |
| 并发 | 多读单写，文件锁 | 多连接，MVCC | 多读单写，写入受限 |
| 强项 | 部署量、格式稳定、零配置 | Java 生态、双模式 | 分析查询，直接读 Parquet/CSV |
| 弱项 | 写并发、分析大扫描 | 生态偏 Java | OLTP 与高并发写 |

选型问一句：负载是「小事务读写」还是「大范围扫描」。前者 SQLite / H2，后者 DuckDB；而「数据在另一台机器上」直接出局，换成客户端/服务器。

## Facts Worth Pinning Down

最容易被默认值坑到的几条，完整清单在 [Type_System](/docs/CS/DB/SQLite/Type_System.md)：

1. **`foreign_keys` 默认 OFF**。每个连接都要单独 `PRAGMA foreign_keys=ON`——ORM 连接池换连接即失效，最经典的「本地全绿、上线失约束」。
2. **PRIMARY KEY 允许 NULL**（历史 bug，太多库依赖故保留），要真约束须显式 `NOT NULL`。
3. **`SELECT 1='1'` 为 false**：整数字面量与文本字面量是两类，主流引擎都返回 true。
4. **`upper()/lower()` 只折叠 ASCII**；完整 Unicode 支持须编译进 ICU。
5. **WAL 的 `-wal` 必须和库一起拷贝**，删除它的唯一安全方式是开库即关库。
6. **WAL 下 `synchronous=NORMAL` 会丢最近提交**——是特性不是 bug，但当成「全持久」用就是事故。
7. **`page_size` 与 `auto_vacuum` 是创建时决策**，事后改只能 `VACUUM` 重建（见 [Operations](/docs/CS/DB/SQLite/Operations.md)）。
8. **默认没有 busy handler**（等价超时 0），锁冲突直接 `SQLITE_BUSY`；并发写必须显式设 `busy_timeout`。
9. **未 reset / 未 finalize 的语句持着读事务**：VACUUM 失败、checkpoint 被挡，先查这里（见 [C_API](/docs/CS/DB/SQLite/C_API.md)）。

## Reading Path

| 想解决的问题 | 读哪一页 |
|---|---|
| 手工排障要看文件里的字节 | [File_Format](/docs/CS/DB/SQLite/File_Format.md) |
| 并发写报 BUSY，或 WAL 一直涨 | [Transactions_and_Locking](/docs/CS/DB/SQLite/Transactions_and_Locking.md) |
| 慢查询要看计划、要加索引 | [Query_Planner](/docs/CS/DB/SQLite/Query_Planner.md) |
| 从 MySQL/PG 迁过来，类型对不上 | [Type_System](/docs/CS/DB/SQLite/Type_System.md) |
| 某个 PRAGMA 设了不生效 | [Configuration](/docs/CS/DB/SQLite/Configuration.md) |
| 备份、VACUUM、怀疑文件损坏 | [Operations](/docs/CS/DB/SQLite/Operations.md) |
| 要用全文检索 / JSON / 大对象 | [Extensions](/docs/CS/DB/SQLite/Extensions.md) |
| 嵌进 C/C++ 程序，语句怎么写 | [C_API](/docs/CS/DB/SQLite/C_API.md) |

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [H2](/docs/CS/DB/h2/H2.md)
- [DuckDB](/docs/CS/DB/DuckDB/DuckDB.md)
- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Indexes](/docs/CS/DB/Concept/Index.md)

## References

1. [Appropriate Uses For SQLite](https://sqlite.org/whentouse.html)
2. [Release History Of SQLite](https://sqlite.org/changes.html)
3. [The SQLite Amalgamation](https://sqlite.org/amalgamation.html)
4. [Using SQLite In Multi-Threaded Applications](https://sqlite.org/threadsafe.html)
5. [SQLite Copyright](https://sqlite.org/copyright.html)
