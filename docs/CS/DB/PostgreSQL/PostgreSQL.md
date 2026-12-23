## Introduction

[PostgreSQL](https://www.postgresql.org/)（简称 Postgres）是一个功能强大的开源对象关系型数据库系统，以其稳定性、丰富的 SQL 兼容性和可扩展性著称。自 1996 年从加州大学伯克利分校的 POSTGRES 项目演化而来，PG 经过近 30 年持续演进，被广泛认为是开源 OLTP 数据库中"最像 Oracle"的代表。

这个枢纽页按 **形态 → 语句 → 上手 → 机制 → 数据保障 → 运维 → 边界** 的顺序组织：先知道一个实例长什么样，再跟一条 SQL 跑完全程，然后装一个能动手的实例，往下才是各子系统与运维动作。PG 的多数设计决策都能在这条链上找到位置，所以章节顺序本身就是一条推理链。

1. **形态**（`## Architecture`）：一个实例由哪些进程、共享内存与目录构成——它决定了连接的代价、崩溃恢复的边界、参数该调哪里。
2. **语句**（`## SQL Execution Path`）：跟一条 SQL 走完五阶段，再补上规划器唯一的输入（统计）。
3. **源码地图**（`## Source Map`）：要读代码时，目录、模块→文件、内存上下文与 catalog 缓存从哪进。
4. **上手**（`## Installation`）：容器、包管理器、源码三种装法；源码那条路顺带给出编译与 GDB 调试姿势。
5. **机制**（`## Core Mechanisms`）：存储、可见性、日志、索引、锁、清理，各自成册且互相咬合。
6. **数据保障**（`## Replication and Backup`）：复制、备份。
7. **运维**（`## Operations and High Availability`）：连接与认证、性能、高可用、大版本升级。
8. **边界**（`## Partitioning and Semi-Structured Data` 起）：分区、半结构化数据、扩展与替代引擎、版本差异。

![枢纽页的阅读顺序：八步是一条推理链](./img/reading-map.svg)

PG 的核心特性如下，后面的分册都在展开其中某一项：

- 完整的 ACID 事务、严格的 SQL 标准兼容（支持 CTE、窗口函数、UPSERT、MERGE 等）
- 多版本并发控制（MVCC），读写不阻塞，写不阻塞读（见 [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)）
- 丰富的索引类型：B-Tree、Hash、GiST、SP-GiST、GIN、BRIN（见 [Index](/docs/CS/DB/PostgreSQL/Index.md)）
- 强大的扩展机制（extension）：PostGIS、pgvector、pg_stat_statements、TimescaleDB 等（见 [Extensions](/docs/CS/DB/PostgreSQL/Extensions.md)）
- 物理流复制 + 逻辑复制，原生支持主备、同步复制、级联（见 [Replication](/docs/CS/DB/PostgreSQL/Replication.md)）
- 程序语言扩展：PL/pgSQL、PL/Python、PL/Perl、PL/Tcl 等
- 表继承、声明式分区表、行级安全（RLS）、JSON/JSONB、生成列（见 [Partition](/docs/CS/DB/PostgreSQL/Partition.md)、[JSONB](/docs/CS/DB/PostgreSQL/JSONB.md)）

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`），实测 `postgres:18` 容器 |
| 连接模型 | one-process-per-connection（多进程） |
| 核实日期 | 2026-12-20 |

## Architecture

一个 PG 实例不是"一个进程 + 一块缓存"，而是**一组进程 + 一片共享内存 + 一个目录**。先把这三样讲清，后面所有的性能与故障现象才有落点：连接贵是因为每个连接一个进程，崩溃恢复的起点在 `pg_wal/` 与 `pg_control`，而 `shared_buffers`、锁表、CLOG 缓冲全在同一片共享内存里争用。

![一个实例的形态：进程、共享内存、数据目录](./img/instance-shape.svg)

### Process Model

`postgres` 二进制启动后**自己就是 postmaster**，由它监听端口、派生 backend 与各类辅助进程：

| 进程 | 作用 |
| :--- | :--- |
| postmaster | 主进程，监听连接、按连接派生 backend；子进程异常退出时负责整组重启 |
| backend | 每个客户端连接对应一个后端进程，执行 SQL |
| WAL writer | 周期性把 WAL 缓冲写盘；异步提交时替 backend 兜底 fsync（同步提交的 fsync 由 backend 自己做） |
| Checkpointer | 周期性做 checkpoint（见 [WAL](/docs/CS/DB/PostgreSQL/WAL.md)） |
| Autovacuum launcher + workers | 自动 VACUUM / ANALYZE |
| Background writer | 把脏页刷到磁盘，平滑后端写入压力 |
| Logical replication launcher | 逻辑复制 worker 的派生器 |
| Archiver | WAL 归档 |

> [!NOTE]
>
> 多进程模型稳定性高、调试简单（一个 backend 崩了不会带走整个实例），但连接数膨胀时内存吃紧——每个 backend 私有的 relcache/syscache 与 MemoryContext 会随连接数线性增长。高并发前务必在前面加连接池（机制与池化模式见 [Connections](/docs/CS/DB/PostgreSQL/Connections.md)，HA 部署见 [HA](/docs/CS/DB/PostgreSQL/HA.md)）。
>
> PG 15 起**不再有独立的 stats collector 进程**：累积统计改为写共享内存并由 backend 自行汇总，所以老资料里"stats collector 是性能瓶颈"的说法已经不成立。

### Shared Memory

实例启动时按 `shared_buffers` 与各参数算出一块共享内存，backend 全部挂在其上：

- **shared_buffers**：缓存表与索引的数据页，经验起点是系统内存的 25%（见 [Storage](/docs/CS/DB/PostgreSQL/Storage.md)）
- **WAL buffers**：WAL 的环形缓冲，事务提交时刷盘
- **CLOG buffers**：事务提交状态缓冲（见 [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)）
- **lock space**：锁管理器内存，`max_locks_per_transaction` 决定其规模（见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)）
- **predicate locks**：可串行化隔离级别的谓词锁

### Data Directory Structure

目录里的 OID 层级决定了"一个实例能挂多少个库、数据落在哪个文件"：**实例（cluster）→ 数据库（`base/<dboid>`）→ 表/索引（`relfilenode`）**。数据库之间不共享数据文件，跨库查询必须走 `dblink`/`postgres_fdw`；所谓"schema"只是库内的命名空间，不产生新目录。表被 `TRUNCATE`/`REWRITE` 后 `relfilenode` 会变，这也是"文件系统上看到一堆孤立大文件"的来源。

```text
$PGDATA/
├── base/<dboid>/         # 普通表与索引的数据文件（按 relfilenode 命名）
├── global/               # 集群级系统表
├── pg_wal/               # WAL 日志（PG 10 前为 pg_xlog）
├── pg_xact/              # 事务提交状态（PG 10 前为 pg_clog）
├── pg_multixact/         # 多事务状态
├── pg_subtrans/          # 子事务状态
├── pg_snapshots/         # 导出快照
├── pg_notify/            # LISTEN/NOTIFY 队列
├── pg_serial/            # 序列
├── pg_twophase/          # 两阶段事务状态
├── pg_replslot/          # 复制槽
├── pg_dynshmem/          # 动态共享内存
├── postgresql.conf       # 主配置
├── pg_hba.conf           # 客户端认证
└── pg_ident.conf         # 用户映射
```

目录里有三样东西直接决定运维动作：`pg_wal/` 决定 PITR 能不能做到位（见 [Backup](/docs/CS/DB/PostgreSQL/Backup.md)）；`pg_xact/` 的清理进度决定 freeze 是否紧迫（见 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)）；`pg_replslot/` 里残留的槽会把 WAL 永久钉住（见 [Replication](/docs/CS/DB/PostgreSQL/Replication.md)）。

### Background Workers

`src/backend/postmaster/` 与 `src/backend/storage/bgworker/` 提供通用 worker 框架，启动顺序在 `PostmasterMain` 中：先回放 WAL 完成崩溃恢复，再 fork 自定义 bgworker。除内置的 bgwriter / checkpointer / autovacuum / 逻辑复制 launcher 外，扩展可用 `RegisterBackgroundWorker` / `RegisterDynamicBackgroundWorker` 注册自己的 worker——并行查询也是临时派生 dynamic bgworker 实现的（见 [Query](/docs/CS/DB/PostgreSQL/Query.md)）。

## SQL Execution Path

形态确定之后，第二条主线是"一条语句在这套形态里怎么走"。PG 固定走五步：**原始解析 → 语义分析（名字/类型/权限/加锁）→ 重写（视图与规则展开）→ 规划（路径生成 + 代价比较，产出计划树）→ 执行（火山模型逐行拉取）**。

![一条 SQL 的五阶段与每步产物](./img/sql-pipeline.svg)

这一条链是理解其余分册的前提：`EXPLAIN` 打印的是规划器的产物，`Buffers` 计数来自执行器的取页路径，慢查询的归因也从这里分流——是规划选错了（回看统计），还是执行时等锁/等 IO（转看 [Lock](/docs/CS/DB/PostgreSQL/Lock.md) 与 [Performance](/docs/CS/DB/PostgreSQL/Performance.md)）。

- 全链路原理、真实源码片段、一条查询的端到端实测（含游标/COPY/MERGE 分支），以及并行度公式、`Gather` 无 work stealing、`PARALLEL UNSAFE` 陷阱与 JIT 的代价阈值和编译开销：[Query](/docs/CS/DB/PostgreSQL/Query.md)
- 规划器的输入从哪来：ANALYZE 采样、选择率公式、估算跑偏的排查顺序：[Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)
- psql 与 `EXPLAIN` 速查，以及六组语义差异：NULL/`NOT IN`、隐式转换与时区、collation 与索引可用性、`GROUP BY`/`DISTINCT ON`/`WITH TIES`、`ON CONFLICT` vs `MERGE` 并发、CTE 物化：[SQL](/docs/CS/DB/PostgreSQL/SQL.md)

## Source Map

语句的每一步都落在具体文件里。第三个问题是：真要读代码时从哪进——先给一张目录与模块的底图，细节交给各专题分册。以下路径相对源码根目录 `src/`，基线 `REL_18_STABLE`。

### Repository Layout

```text
postgresql/
├── configure                     # autotools 编译入口（PG 16 起另有 meson.build）
├── contrib/                      # 扩展模块（pg_stat_statements、pgcrypto 等）
├── src/
│   ├── backend/                  # 【核心】parser / optimizer / executor / access / storage / postmaster
│   ├── bin/                      # 工具程序（pg_ctl / initdb / pg_dump / psql）
│   ├── common/                   # 前后端共享（日志、配置解析、字符串）
│   ├── interfaces/               # 客户端接口（libpq / ecpg）
│   ├── port/                     # 平台适配层（Linux / Darwin / Win32）
│   ├── test/                     # 回归与隔离测试
│   └── timezone/                 # 时区数据与解析
└── Makefile.global.in
```

### Module to File

定位源码与下 GDB 断点的速查表（只列主干，专题分册里有各自更细的入口）：

| 模块 | 关键文件 | 入口函数 |
| :--- | :--- | :--- |
| 主进程 | `backend/postmaster/postmaster.c` | `PostmasterMain` / `ServerLoop` |
| 连接与启动 | `backend/tcop/backend_startup.c`、`libpq/hba.c`、`libpq/auth.c` | `BackendInitialize` / `ClientAuthentication` |
| 解析 | `backend/parser/gram.y`、`scan.l` | `raw_parser` |
| 分析重写 | `backend/parser/analyze.c`、`rewrite/rewriteHandler.c` | `pg_analyze_and_rewrite_fixedparams` |
| 规划 | `optimizer/plan/planner.c`、`optimizer/path/allpaths.c` | `standard_planner` / `set_rel_pathlist` |
| 执行 | `executor/execMain.c`、`executor/execProcnode.c` | `ExecutorRun` / `ExecProcNode` |
| 缓冲管理 | `storage/buffer/bufmgr.c` | `ReadBuffer` / `BufferAlloc` |
| 事务与 CLOG | `access/transam/xact.c`、`access/transam/clog.c` | `StartTransaction` / `TransactionIdSetCommitTs` |
| WAL | `access/transam/xlog.c`、`access/transam/xloginsert.c` | `XLogInsert` / `XLogFlush` |
| 索引 AM | `access/nbtree/`、`access/gin/`、`access/brin/` | 见 [Index](/docs/CS/DB/PostgreSQL/Index.md) |
| 锁 | `storage/lmgr/lock.c`、`proc.c` | `LockAcquire` / `ProcSleep` |
| Catalog | `catalog/*.c`、`catalog/pg_*.dat` | `genbki.pl` 生成系统表 |
| 内存 | `utils/mmgr/mcxt.c`、`aset.c` | `MemoryContextAlloc` / `palloc` |

### Memory Context

`utils/mmgr/` 里 `mcxt.c` 是框架，`aset.c` 是默认分配器（另有 `generation.c`、`slab.c`、`dsa.c`）。每次查询在 `ExecutorStart` 建 `ExecutorState`，`ExecutorEnd` 整个删掉——这就是"语句结束内存一定回收"的机制保证。

典型进程内层级：`TopMemoryContext` → `CacheMemoryContext`（syscache/relcache）/ `TopTransactionContext`（提交或回滚时销毁）/ `PortalContext` / `ExecutorState`（子 `ExprContext` 每 1000 行重置）。`AllocSetContext` 按 chunk 大小分 12 个 freelist 桶（16B 起翻倍），`palloc` 对小 chunk 只是从桶里弹一个块，`MemoryContextReset` 一行清空整棵树而无需逐个 `free`。

### Catalog and Caches

`backend/catalog/` 里系统表定义是数据驱动的：`pg_class`/`pg_attribute` 等 schema 在 `system_views.h`，`pg_proc.dat`、`pg_operator.dat` 这类 `.dat` 文件由 `genbki.pl` 编译期转成 C 数组。这正是"系统表即 catalog、元数据与用户数据同构"的落点。

`utils/cache/` 是 backend 私有的元数据缓存，避免每条查询都扫系统表：

- **syscache**：按 OID 哈希缓存系统表行，`SearchSysCache` 是解析器/执行器最常见的查元数据入口
- **relcache**：缓存 `RelationData`（表结构、属性、索引、约束），`table_open` 走它
- **typcache**：类型缓存（IO 函数、数组/域信息）
- **inval**：失效广播，DDL 改系统表后通知所有 backend 丢弃本地缓存

> [!NOTE]
>
> syscache/relcache 是**每个 backend 私有**的：这既解释了"新连接才看到表结构变更"（失效消息还没被处理），也解释了连接数暴涨时内存为什么线性增长——每个 backend 都有一份自己的缓存。

## Installation

形态、链路与源码入口都有了，接下来要有一个能动手的实例——前面讲的进程、目录、内存都能亲眼看到。三种装法覆盖不同场景，**版本要对齐**：容器镜像与 PGDG 仓库都能显式指定大版本，而发行版自带仓库往往落后一到两个大版本——装完先 `SELECT version();` 确认。

### Docker

```bash
docker run -d --name postgres \
     -v pgdata_v18:/var/lib/postgresql \
     -p 5432:5432 \
     -e POSTGRES_PASSWORD=yourpassword \
     postgres:18
```

默认账号 `postgres`，默认数据库 `postgres`，默认端口 `5432`。数据卷要挂到 `/var/lib/postgresql`（镜像内部的 `PGDATA` 在其下的版本子目录），挂错位置升级时会丢库。

### Package Manager

```bash
# Debian/Ubuntu
sudo apt install postgresql postgresql-contrib

# RHEL/Fedora
sudo dnf install postgresql-server postgresql-contrib
sudo postgresql-setup --initdb
sudo systemctl enable postgresql --now
```

`pg_ctl` 与本地 `psql` 默认走 `local` + `peer` 认证，所以切换到 `postgres` 系统用户才能免密连上——这是新装实例最常见的"连不上"原因（机制见 [Connections](/docs/CS/DB/PostgreSQL/Connections.md)）。

### Source Compilation and Debugging

源码编译可指定 segment size、block size、WAL block size 等底层参数，也是唯一能开断言（`--enable-cassert`）与调试符号的装法：

```bash
git clone https://git.postgresql.org/git/postgresql.git
cd postgresql && git checkout REL_18_STABLE

./configure --prefix=/usr/local/pgsql \
  --enable-debug --enable-cassert \
  --with-openssl --with-perl --with-python --with-tcl \
  CFLAGS="-O0 -g3"
make -j"$(nproc)" && sudo make install
```

依赖包（RHEL/Fedora）：`gcc make readline-devel zlib-devel flex bison libxml2-devel libxslt-devel openssl-devel perl-devel perl-ExtUtils-Embed python3-devel tcl-devel openldap-devel pam-devel systemd-devel uuid-devel`。

调试单条 SQL 最省事的是**单用户模式 + GDB**；调服务器模式则 `gdb -p <backend_pid>`：

```bash
/usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data
/usr/local/pgsql/bin/postgres --single -D /usr/local/pgsql/data   # 单用户模式

# 常用断点
break exec_simple_query      # SQL 总入口
break standard_planner       # 规划
break ExecProcNode           # 执行器逐节点
break heap_insert            # 堆写入
break BufferAlloc            # 共享缓冲
break XLogInsert             # WAL
```

读源码的顺序建议按链路走：`postmaster → tcop → parser` → `optimizer → executor` → `storage/buffer` → `access/transam`（WAL）→ `access/nbtree + lmgr`。

> 生产环境建议优先使用发行版仓库中的稳定大版本，仅在需要实验新特性或内核级定制时自编译。跨大版本迁移的路径见 [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)。

## Core Mechanisms

有了实例，接下来是"它凭什么可靠、凭什么快"。下面每一册只回答一个问题，但彼此咬合：**存储**决定页怎么读写，**MVCC** 决定同一行怎么被多个事务看见，**WAL** 决定这些改动怎么在崩溃后重放，**锁**决定并发事务怎么互相等待，**VACUUM** 决定旧版本何时被回收，**索引**决定能否少读页，**统计**决定规划器信不信自己。

![几个机制怎么咬在一起](./img/mechanism-web.svg)

- 页与 tuple 布局、`fillfactor` 留白、TOAST 分块链、FSM/VM 两个 fork、checksum 何时才有值：[Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- 行头五个字段（`t_xmin`/`t_xmax`/`t_cid`/`t_ctid`/`t_infomask`）与 `t_xmax` 的四种含义、`SnapshotData` 的 `xmin:xmax:xip:curcid` 四个边界、`HeapTupleSatisfiesMVCC` 的 xmin/xmax 两条分支与九种判定函数、`xip` 的"黑名单"语义（`xmin` 可以等于 `xmax`）、hint bit 的 LSN 闸门、index-only scan 的 `Heap Fetches` 与可见性映射、combo CID 何时出现、快照从哪来与只读事务为何仍钉住回收边界：[MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- 预写日志与崩溃恢复：LSN 的三个位置（insert/write/flush，只有两个能从 SQL 看到）、`XLogRecord` 物理布局与 `rec`/`tot` 两级长度、提交路径上的组提交与 fsync 归属、Full Page Writes 的判定条件（`page_lsn <= RedoRecPtr`）与它占掉的 WAL 体积、checkpoint 与 WAL 膨胀排查：[WAL](/docs/CS/DB/PostgreSQL/WAL.md)
- 四种隔离级别各自的快照口径、`cmin/cmax` 与 combo CID、子事务 xid、SSI 危险结构与 `40001` 重试：[Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- 索引页填充与去重（posting list）、CIC 三阶段与 `indisvalid` 三种状态、`REINDEX CONCURRENTLY` 的边界与 `_ccnew` 残留、四类 AM 的写入路径：[Index](/docs/CS/DB/PostgreSQL/Index.md)
- 统计信息、ANALYZE 采样与选择率估算（规划器的唯一输入）：[Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)
- 五层锁、8×8 冲突矩阵、行锁落在 tuple 的 `xmax`、等待队列公平性与死锁检测：[Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- VACUUM：`OldestXmin` 与"看见了但没资格动"的四类钉子、三趟扫描（prune → index cleanup → vacuum heap）、空间只回 FSM 不回文件系统、尾部截断的条件锁、HOT 的留白代价、freeze 是置位而非改写 `xmin`、autovacuum 阈值随表线性上升：[Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)

## Replication and Backup

机制保证单机正确，接下来是"数据不能只在一台机器上、不能只有一份"。这两件事是因果的：**复制**把 WAL 持续送到别处，**备份**把某个时间点的全量加增量留成可回溯的副本；两者合起来才支撑 PITR 与故障切换，升级与迁移也建立在这条链上。

- 物理流复制与逻辑解码链路、大事务流式 vs 落盘、两阶段解码、槽的三态与 failover slot、订阅端冲突计数：[Replication](/docs/CS/DB/PostgreSQL/Replication.md)
- 逻辑/物理备份与 PITR：[Backup](/docs/CS/DB/PostgreSQL/Backup.md)

## Operations and High Availability

再往上是一天的运维视角：**怎么连进来**（连接与认证）、**怎么调快**（参数与监控）、**怎么不宕机**（高可用与池化）、**怎么换代**（大版本升级）。这四件事经常同时出问题，所以要按"连接 → 性能 → 可用性 → 升级"的顺序排查。

- 参数基线 + 五层观测口径（等待事件 → 语句 → 块 → `pg_stat_io` → 进程）、PG 17 的 `pg_stat_bgwriter` 拆分：[Performance](/docs/CS/DB/PostgreSQL/Performance.md)
- 连接建立、pg_hba 匹配、认证、协议与池化边界：[Connections](/docs/CS/DB/PostgreSQL/Connections.md)
- 三层权限门、默认权限、行级安全、`SECURITY DEFINER` 提权、审计口径：[Security](/docs/CS/DB/PostgreSQL/Security.md)
- 切主的物理层（timeline 递增、`pg_rewind` 回归、同步复制 quorum、备库读冲突、客户端重连）、Patroni/repmgr、连接风暴：[HA](/docs/CS/DB/PostgreSQL/HA.md)
- 大版本升级（`pg_upgrade` 五种传输模式、逻辑复制蓝绿、collation 版本漂移与 `REINDEX`、升级后清单）：[Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)

## Partitioning and Semi-Structured Data

数据模型层面的三个扩展点，解决的是"单表太大"、"字段太自由"和"文本要按词搜"：

- 声明式分区：`ExecFindPartition` 的逐层 `PartitionDispatch` 与三种策略的路由（hash 取模、range/list 二分 + `PARTITION_CACHED_FIND_THRESHOLD` 的 16 次命中缓存）、边界存在 `pg_class.relpartbound` 而非 `CHECK`、规划期 `pruning_steps` 与执行期 `Subplans Removed` 两次剪枝、`ATTACH` 的三件事（NOT NULL 校验、校验扫描、`AttachPartitionEnsureIndexes` 克隆索引与外键）、`DETACH CONCURRENTLY` 的 `inhdetachpending` 两阶段、每分区约 20 µs 的规划开销与 `enable_partitionwise_aggregate` 的 2.2 倍收益、PG 18 没有 SPLIT/MERGE：[Partition](/docs/CS/DB/PostgreSQL/Partition.md)
- 全文检索三段拼装（`tsvector` 存有序 lexeme + 位置与权重、`tsquery` 四种构造器、GIN 存 lexeme→TID 倒排）、位置换来的短语与 `<N>` 及其体积代价、`strip()` 的单向取舍、`ts_rank`/`ts_rank_cd` 与 `{0.1,0.2,0.4,1.0}` 权重、选择性决定是否走 GIN（全命中退化为顺序扫描）、`pg_trgm` 兜底子串与模糊、中文无分词词典时整句一个 lexeme：[FullText](/docs/CS/DB/PostgreSQL/FullText.md)
- JSON/JSONB 两份契约（`json` 保原文、`jsonb` 解析成树，`->>` 过滤实测 8.4 倍差）、二进制布局（容器头 28 位计数 + `JB_FOBJECT`/`JB_FARRAY`/`JB_FSCALAR`、根节点无 JEntry、对象是 2N 个孩子且键在前）、`JEntry` 的 28 位长度或偏移 + 3 位类型 + `HAS_OFF`、每 32 个孩子一个绝对偏移换压缩率的取舍、按字节算的体积公式（`'{"a":1}'` = 28 字节）、`numeric` 最小 8 字节、键的"长度优先 + 字节序"与二分查找（对象二分、数组线性）、`@>` 三档语义、GIN 两种 opclass（`jsonb_ops` 的 flag 字节与 125 字节哈希阈值、`jsonb_path_ops` 的循环左移 XOR 哈希链）与支持矩阵（`@?`/`@@` 两者都支持）、数组下标被忽略导致的 recheck 假阳性、通配符与 `like_regex` 退化顺序扫描、`jsonb_set` 的整文档写放大：[JSONB](/docs/CS/DB/PostgreSQL/JSONB.md)

## Extensions and Ecosystem

最后一层是"不动内核能长多大、长不动时换什么"。PG 的扩展机制让 hook、FDW、自定义类型/索引都能挂在扩展里；真到了 Heap 引擎的膨胀或扩展性成为硬约束时，才需要考虑替代存储引擎与分布式方案。

- 扩展机制（三种加载入口与 `shared_preload_libraries` 硬要求）、hook 链、table/index AM 的难度差异、pgvector 两个索引 AM 的实测、FDW 下推边界：[Extensions](/docs/CS/DB/PostgreSQL/Extensions.md)

### OrioleDB

[OrioleDB](https://www.orioledata.com/) 是 PG 兼容的新型存储引擎，由 Alexander Korotkov 等核心贡献者主导，目标解决 Heap 引擎的表膨胀问题。它：

- 采用 undo log 而非原地 UPDATE，去掉 MVCC tuple 的版本冗余
- 内建覆盖索引（covering）机制
- 无 free space map，依靠 undo 列表管理空间

### Other Storage/Distribution Extensions

- [Citus](https://www.citusdata.com/)：分布式 / 多租户分片
- [TimescaleDB](https://www.timescale.com/)：时序优化
- [PGlite](https://github.com/electric-sql/pglite)：WASM 中运行的 PG（嵌入式 / 浏览器）

## Scope Notes

这套笔记的重心是**内核机制 + 单实例运维**，不追求 PG 全栈手册。下面几类主题只在相关分册里带过一句，需要时直接找专门资料，别在这里翻：

| 主题 | 本库现状 | 建议入口 |
| :--- | :--- | :--- |
| 权限、角色与行级安全 | [Security](/docs/CS/DB/PostgreSQL/Security.md) 讲三层权限门、`ALTER DEFAULT PRIVILEGES` 的三个限定、RLS 的 `USING`/`WITH CHECK` 与 owner 绕过、`SECURITY DEFINER` 的 `search_path` 劫持、审计口径（`log_statement` / `pgaudit`） | 企业级权限治理（LDAP/AD 组映射、审批流）、第三方审计平台 |
| 审计与合规落地 | 只给"能记什么、记不到什么"的边界与自建审计表要求 | `pgaudit` 生产配置、SIEM 对接、留存与脱敏策略 |
| 监控与可观测性栈 | [Performance](/docs/CS/DB/PostgreSQL/Performance.md) 与 [HA](/docs/CS/DB/PostgreSQL/HA.md) 给指标清单，不给采集链路 | `pg_stat_statements`、pg_exporter / Prometheus 生态 |
| 客户端驱动与 ORM 行为 | 不涉及；只在 [Connections](/docs/CS/DB/PostgreSQL/Connections.md) 讲协议与通用计划的成因 | 各驱动文档 |
| 备份/高可用产品的完整配置 | [Backup](/docs/CS/DB/PostgreSQL/Backup.md)、[HA](/docs/CS/DB/PostgreSQL/HA.md) 讲机制与主流方案骨架 | pgBackRest、Patroni、repmgr 官方文档 |

## Version Notes

PG 的若干关键能力按版本逐步引入，影响"能用什么"的判断：

| 版本 | 关键能力 |
| :--- | :--- |
| 9.4 | `jsonb` 类型、逻辑解码基础 |
| 10 | 声明式分区、逻辑复制、`pg_basebackup -R` |
| 11 | LLVM JIT、存储过程（`CREATE PROCEDURE`）、并行分区扫描 |
| 12 | 内联 CTE、生成列（实验） |
| 13 | 并行 VACUUM、B-Tree 去重（`deduplicate_items`） |
| 14 | 流水线模式（pipeline）、并行查询增强 |
| 15 | `MERGE`、逻辑复制行列级过滤 |
| 16 | 逻辑复制订阅备库、`pg_stat_` 增强 |
| 17 | 增量备份（`pg_basebackup --incremental`）、JSONB 查询增强 |
| 18 | 当前写作基线（REL_18_STABLE）：异步 IO、`initdb` 默认开 data checksums、`pg_upgrade` 保留统计 |

> [!NOTE]
>
> 版本断点以官方 release notes 为准；跨大版本升级前务必核对 `pg_upgrade` 兼容性与废弃特性（见 [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)）。上游 **PG 19 已于 2026-11 发布**，本库源码笔记仍以 18（`REL_18_STABLE`）为基线，读 19 新特性前先核对 [release notes](https://www.postgresql.org/docs/19/release-19.html)。

## Links

- [Database 综述](/docs/CS/DB/DB.md)
- [B-Link Tree](/docs/CS/Algorithms/tree/B_Link_Tree.md)
- [MySQL Server](/docs/CS/DB/MySQL/MySQL.md)
- [MySQL Optimizer](/docs/CS/DB/MySQL/Optimizer.md)
- [MySQL Mvcc](/docs/CS/DB/MySQL/Mvcc.md)

## References

1. [PostgreSQL 官方文档](https://www.postgresql.org/docs/current/)
2. [PostgreSQL 官方文档: The Database Cluster](https://www.postgresql.org/docs/18/creating-cluster.html)
3. [PostgreSQL 官方文档: Server Configuration](https://www.postgresql.org/docs/18/runtime-config.html)
4. [PGlite - Postgres in WASM](https://github.com/electric-sql/pglite)
5. [OrioleDB](https://www.orioledata.com/)
6. [pgBackRest](https://pgbackrest.org/)
