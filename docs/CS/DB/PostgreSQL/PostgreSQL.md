## Introduction

[PostgreSQL](https://www.postgresql.org/)（简称 Postgres）是一个功能强大的开源对象关系型数据库系统，以其稳定性、丰富的 SQL 兼容性和可扩展性著称。自 1996 年从加州大学伯克利分校的 POSTGRES 项目演化而来，PG 经过近 30 年持续演进，被广泛认为是开源 OLTP 数据库中"最像 Oracle"的代表。

这个枢纽页按 **形态 → 语句 → 上手 → 机制 → 数据保障 → 运维 → 边界** 的顺序组织：先知道一个实例长什么样，再跟一条 SQL 跑完全程，然后装一个能动手的实例，往下才是各子系统与运维动作。PG 的多数设计决策都能在这条链上找到位置，所以章节顺序本身就是一条推理链。

1. **形态**（本页 `## Architecture`）：一个实例由哪些进程、共享内存与目录构成——它决定了连接的代价、崩溃恢复的边界、参数该调哪里。
2. **语句**（`## SQL Execution Path`）：[Query](/docs/CS/DB/PostgreSQL/Query.md) 跟一条 SQL 走完五阶段；[Statistics](/docs/CS/DB/PostgreSQL/Statistics.md) 补上规划器唯一的输入。
3. **上手**（`## Installation`）：容器、包管理器、源码三种装法，装完可以对着 `## Architecture` 数进程、看目录。
4. **机制**（`## Core Mechanisms`）：存储、可见性、日志、索引、锁、清理，各自成册且互相咬合。
5. **数据保障**（`## Replication, Backup and Extensions`）：复制、备份、扩展。
6. **运维**（`## Operations and High Availability`）：连接与认证、性能、高可用、大版本升级。
7. **边界**（`## Partitioning and Semi-Structured Data` 起）：分区与半结构化数据、替代存储引擎、版本差异。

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

### Process Model

`postgres` 二进制启动后**自己就是 postmaster**，由它监听端口、派生 backend 与各类辅助进程：

| 进程 | 作用 |
| :--- | :--- |
| postmaster | 主进程，监听连接、按连接派生 backend；子进程异常退出时负责整组重启 |
| backend | 每个客户端连接对应一个后端进程，执行 SQL |
| WAL writer | 把 WAL 缓冲刷到磁盘 |
| Checkpointer | 周期性做 checkpoint（见 [WAL](/docs/CS/DB/PostgreSQL/WAL.md)） |
| Autovacuum launcher + workers | 自动 VACUUM / ANALYZE（见 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)） |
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

这一条链是理解其余分册的前提：`EXPLAIN` 打印的是规划器的产物，`Buffers` 计数来自执行器的取页路径，慢查询的归因也从这里分流——是规划选错了（回看统计），还是执行时等锁/等 IO（转看 [Lock](/docs/CS/DB/PostgreSQL/Lock.md) 与 [Performance](/docs/CS/DB/PostgreSQL/Performance.md)）。

- 全链路原理、真实源码片段、一条查询的端到端实测（含游标/COPY/MERGE 分支）：[Query](/docs/CS/DB/PostgreSQL/Query.md)
- 规划器的输入从哪来：ANALYZE 采样、选择率公式、估算跑偏的排查顺序：[Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)
- 源码布局、构建调试、内存上下文、catalog 缓存：[Internals](/docs/CS/DB/PostgreSQL/Internals.md)

## Installation

理解形态之后要有一个能动手的实例。三种装法覆盖不同场景，**版本要对齐**：容器镜像与 PGDG 仓库都能显式指定大版本，而发行版自带仓库往往落后一到两个大版本——装完先 `SELECT version();` 确认。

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

### Source Compilation

源码编译可指定 segment size、block size、WAL block size 等底层参数，方便定制化；`configure` 选项与调试方法见 Internals 分册的 Build & Debug。

> 生产环境建议优先使用发行版仓库中的稳定大版本，仅在需要实验新特性或内核级定制时自编译。跨大版本迁移的路径见 [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)。

## Core Mechanisms

有了实例，接下来是"它凭什么可靠、凭什么快"。下面每一册只回答一个问题，但彼此咬合：**存储**决定页怎么读写，**MVCC** 决定同一行怎么被多个事务看见，**WAL** 决定这些改动怎么在崩溃后重放，**锁**决定并发事务怎么互相等待，**VACUUM** 决定旧版本何时被回收，**索引**决定能否少读页，**统计**决定规划器信不信自己。

- 存储与 Buffer Pool：[Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- 多版本与可见性：[MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- 预写日志与崩溃恢复：[WAL](/docs/CS/DB/PostgreSQL/WAL.md)
- 事务、隔离级别与子事务：[Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- 索引类型与四类 AM（B-Tree / GIN / GiST / BRIN 的写入路径与代价）：[Index](/docs/CS/DB/PostgreSQL/Index.md)
- 统计信息、ANALYZE 采样与选择率估算（规划器的唯一输入）：[Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)
- 锁层级与 Fast Path：[Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- VACUUM、autovacuum 与 freeze：[Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)

## Replication, Backup and Extensions

机制保证单机正确，接下来是"数据不能只在一台机器上、不能只有一份"。这三件事的顺序是因果的：**复制**把 WAL 送到别处，**备份**把某个时间点的全量加增量留成可回溯的副本，**扩展**让实例在不动内核的前提下长出新能力。

- 物理/逻辑复制、复制槽：[Replication](/docs/CS/DB/PostgreSQL/Replication.md)
- 逻辑/物理备份与 PITR：[Backup](/docs/CS/DB/PostgreSQL/Backup.md)
- 扩展机制、hook 与 FDW：[Extensions](/docs/CS/DB/PostgreSQL/Extensions.md)
- psql、EXPLAIN 与 SQL 特性：[SQL](/docs/CS/DB/PostgreSQL/SQL.md)

## Operations and High Availability

再往上是一天的运维视角：**怎么连进来**（连接与认证）、**怎么调快**（参数与监控）、**怎么不宕机**（高可用与池化）、**怎么换代**（大版本升级）。这四件事经常同时出问题，所以要按"连接 → 性能 → 可用性 → 升级"的顺序排查。

- 调优参数与监控指标：[Performance](/docs/CS/DB/PostgreSQL/Performance.md)
- 连接建立、pg_hba 匹配、认证、协议与池化边界：[Connections](/docs/CS/DB/PostgreSQL/Connections.md)
- Patroni/repmgr 高可用、连接风暴处置、监控：[HA](/docs/CS/DB/PostgreSQL/HA.md)
- 大版本升级（pg_upgrade 传输模式、逻辑复制蓝绿、升级后清单）：[Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)

## Partitioning and Semi-Structured Data

数据模型层面的两个扩展点，解决的是"单表太大"和"字段太自由"：

- 声明式分区（range/list/hash、剪枝、维护）：[Partition](/docs/CS/DB/PostgreSQL/Partition.md)
- JSON/JSONB 存储差异与全文检索：[JSONB](/docs/CS/DB/PostgreSQL/JSONB.md)

## Engine Alternatives

当 Heap 引擎的膨胀或扩展性成为硬约束时，才需要看这一节。它不属于 PG 主线，但决定了"要不要换存储引擎"的判断。

### OrioleDB

[OrioleDB](https://www.orioledata.com/) 是 PG 兼容的新型存储引擎，由 Alexander Korotkov 等核心贡献者主导，目标解决 Heap 引擎的表膨胀问题。它：

- 采用 undo log 而非原地 UPDATE，去掉 MVCC tuple 的版本冗余
- 内建覆盖索引（covering）机制
- 无 free space map，依靠 undo 列表管理空间

### Other Storage/Distribution Extensions

- [Citus](https://www.citusdata.com/)：分布式 / 多租户分片
- [TimescaleDB](https://www.timescale.com/)：时序优化
- [PGlite](https://github.com/electric-sql/pglite)：WASM 中运行的 PG（嵌入式 / 浏览器）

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
