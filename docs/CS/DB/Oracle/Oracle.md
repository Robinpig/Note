> [!IMPORTANT]
> 基线：Oracle AI Database 26ai（文档 Release 26，2026-10 更新）。

## Introduction

Oracle Database 是商业关系数据库里体系最重、边界最清的一支：它不是「能存数据的服务器」，而是**一套把内存、进程、文件、网络、许可全部规定好的运行时**。这带来两个后果——它的故障模型与调优方法几乎全部可从架构推导，但每一处偏离官方模型的用法都会付出很高代价。

判断一个团队要不要用它，只需回答三个问题：

1. **是否真的需要 RAC 的「多实例共享一份数据」？** 这是开源生态里没有等价物的能力，也是许可费用的大头。只需要高可用的话，Data Guard 或云上的托管主备便宜得多。
2. **存量系统是否已在 Oracle 上？** 迁移的成本不在 SQL 语法（兼容层很多），而在 PL/SQL 包、物化视图刷新策略、`ROWID` 依赖、`''=NULL` 这类语义差异。
3. **有没有 DBA 能力？** 它的自动化（ASSM、ASMM、自动统计信息、自动索引）能覆盖日常，但 AWR 读法、undo 保留、归档空间、RAC 私网这些仍然需要专人。

## Version Baseline

| 项 | 值 |
|----|-----|
| 版本 | Oracle AI Database 26ai（长期支持版，Premier Support 至 2031-12-31） |
| 更名节点 | RU **23.26.0**（2025-10）起，23ai 实例打上该 RU 即成为 26ai，**无 upgrade、无需应用重新认证** |
| 本地部署 | Linux x86-64 自 RU **23.26.1**（2026-01）起提供；云与 Exadata 更早 |
| 文档 | `docs.oracle.com/.../oracle-database/26/`，本轮以 2026-10 更新的 New Features Guide 与 Concepts 为准 |
| 与 23ai 的差别 | 内部架构未变、API 未变；差异集中在 AI 能力、开发者特性与运维简化 |
| 能力门槛 | 部分新向量特性要求 `COMPATIBLE=23.6.0`（只升不降） |

一句话读法：**26ai 不是一次重写，而是 23ai 的能力收口 + 改名**。所以研究它的架构，等价于研究 23ai 的架构，再叠加一页「26ai 新增了什么」。

## Mental Model

判断一个 Oracle 问题落在哪一层，比记住任何参数都重要：

| 层 | 职责 | 出错时的典型表象 | 去哪一册 |
|----|------|------------------|----------|
| 接入层 | 监听、service、PDB 路由、连接池 | 连不上、连到错的 PDB、切换后连不回 | [多租户](/docs/CS/DB/Oracle/Multitenant.md) |
| SQL 层 | 解析、改写、估算、执行计划、行源 | 计划突变、硬解析高、同 SQL 忽快忽慢 | [优化器与 SQL](/docs/CS/DB/Oracle/Optimizer_and_SQL.md) |
| 内存层 | SGA 各池、PGA 工作区、向量内存 | 物理读高、ORA-04031、排序落盘、OOM | [内存与进程](/docs/CS/DB/Oracle/Memory_and_Processes.md) |
| 存储层 | 块/区/段/表空间/文件/ASM | 空间不释放、行迁移、IO 打满 | [存储结构](/docs/CS/DB/Oracle/Storage_and_Segments.md) |
| 保护层 | undo、redo、归档、Data Guard、RMAN | ORA-01555、归档卡住、恢复超预期 | [事务与一致性](/docs/CS/DB/Oracle/Transactions_and_Consistency.md)、[备份与容灾](/docs/CS/DB/Oracle/Data_Guard_and_Recovery.md) |

横向还有两条贯穿线：**RAC** 把内存层复制成多份并加一套全局缓存协议；**多租户**把存储层按 PDB 切分但共用同一套内存与进程。它们不是新的一层，而是对上面五层的「横向改造」——这也是为什么先立五层、再谈 RAC 与 PDB 才不会乱。

![图 1. Oracle 的五层账本：读法——先判断问题落在接入、SQL、内存、存储还是保护层，再去对应分册找机制](./img/oracle-mental-model.svg)

## Instance at a Glance

一个实例 = 一块共享内存 + 一组后台进程；一个数据库 = 三类文件。二者用「挂载」连接，启动分三步：`nomount`（读参数文件）→ `mount`（读控制文件）→ `open`（读数据文件与 redo）。

- **SGA**：buffer cache（数据块）、shared pool（SQL 与字典）、redo log buffer（redo 条目）、large pool（备份与并行）、java pool、fixed SGA；另有两块可选区（In-Memory 列存、memoptimize）。
- **PGA**：每进程私有，主要是排序区与哈希区，由 `pga_aggregate_target` 统一分配。
- **后台进程**：DBWn 懒写脏块、LGWR 同步写 redo、CKPT 推进检查点、ARCn 归档、SMON/PMON 做清理与恢复。

三条写路径必须分清：改数据只改内存并生成 undo/redo；**提交只等 LGWR 写 redo**；脏块由 DBWn 事后批量写盘。所以「提交成功」与「数据文件已更新」是两件事，「提交后断电丢数据」在单实例里不会发生。

![图 2. 实例全景：读法——内存三块（buffer cache、shared pool、redo buffer）、后台进程、四类文件之间的箭头就是三条写路径](./img/oracle-instance.svg)

## 一条 SQL 的旅程

把上面的零件串起来，一条语句的生命周期是：

1. **解析**：语法 → 语义（查字典，读 row cache）→ 在 library cache 里找可共享的游标；找不到就硬解析，生成执行计划。这一步消耗 shared pool 与 CPU，是高并发下的主要争用点。
2. **执行**：按计划逐行源取数。需要块就从 buffer cache 拿，缺失则从数据文件读入（`db file sequential/scattered read`）；需要旧版本就沿 ITL → undo 构造 CR 块。
3. **提交**（若有 DML）：redo 进 log buffer → LGWR 落盘 → 分配 SCN → 释放锁。此时数据块仍是脏的。
4. **回滚或恢复**：回滚用 undo 反向应用；崩溃恢复用 redo 前滚 + undo 回滚。

四个环节各有独立的「变慢点」，互不重叠：解析慢看绑定变量与 shared pool；执行慢看计划与 IO；提交慢看 `log file sync`；恢复慢看检查点与 redo 量。

![图 3. 一条 SQL 的四段旅程：读法——解析、执行、提交、恢复四段各自对应一类等待事件，先定位段再定位原因](./img/oracle-sql-journey.svg)

## 存储：逻辑四层与物理两类

表空间 → 段 → 区 → 块，是逻辑侧；数据文件与 ASM 磁盘组，是物理侧。理解它的价值在于两个高频问题：**块内 ITL 不足导致热块排队**、**行迁移导致读放大**——两者都只能从块结构解释，调参数解决不了。

细节见 [存储结构](/docs/CS/DB/Oracle/Storage_and_Segments.md)（块内部、ASSM、行格式、分区、LOB、压缩、ASM）。

## 事务与一致性：undo 现算旧版本

Oracle 不做「保留整行多版本」，而是原地保留最新版本、**用 undo 现算旧版本**（构造 CR 块）。这决定了它的三个特征：读不写 redo、长查询可能撞上 ORA-01555、锁极轻（无间隙锁、无锁升级）。

细节见 [事务与一致性](/docs/CS/DB/Oracle/Transactions_and_Consistency.md)（SCN、提交路径、隔离级别、undo 故障、闪回）。

## 多租户：一个实例装多个库

从 21c 起不再支持非 CDB，26ai 的「数据库」默认就是 CDB + 若干 PDB。它对应用几乎透明，对运维则是根本变化：内存与进程共享，隔离只能靠资源计划的份额。

细节见 [多租户](/docs/CS/DB/Oracle/Multitenant.md)（字典两套前缀、公共/本地用户、PDB 生命周期、lockdown、PDB 级 PITR）。

## RAC：共享存储上的多实例

RAC 买到的是可用性与读扩展，买不到写扩展。核心是 **Cache Fusion**：块在节点间直接传，靠 GRD（分散的资源目录）与 past image（发送前留底）保证不丢。

细节见 [RAC 与 Cache Fusion](/docs/CS/DB/Oracle/RAC_and_Cache_Fusion.md)（GCS/GES、1-hop/2-hop、`gc` 等待事件、服务与 FAN、序列与热点坑）。

## 保护层：redo、归档与备库

Data Guard 只做一件事——把 redo 送出去并应用。三种保护模式的差别就是「主库愿不愿意等备库」。RMAN 则决定「出事之后能恢复到哪个点」。

细节见 [备份与容灾](/docs/CS/DB/Oracle/Data_Guard_and_Recovery.md)（LGWR/ARCH、SRL、三种模式、FSFO、RMAN 四决策、归档卡死链条）。

## 优化器：基数估算是胜负手

CBO 的流水线是「改写 → 估算 → 生成计划 → 编译行源」，其中**基数估算**几乎决定了计划对错。计划不稳定的三套解法（SPM、自适应计划、ACS）各有边界，混用会互相抵消。

细节见 [优化器与 SQL](/docs/CS/DB/Oracle/Optimizer_and_SQL.md)（四步流水线、直方图与列组、绑定变量、26ai 的 SQL Transpiler）。

## AI 与 JSON：把新形态做成类型

26ai 的 AI 能力落在类型系统上：`VECTOR` 与 `NUMBER` 同级，因此天然拥有事务、分区、索引、备份。JSON 也一样——既可以是 `JSON` 列，也可以是「存在关系表里、以文档形态访问」的 Duality View。

细节见 [AI 与 JSON](/docs/CS/DB/Oracle/AI_and_JSON.md)（向量格式与内存、四种索引、库内 ONNX、`COMPATIBLE` 门槛、Duality 与 ETag）。

## 运维：从 DB Time 出发

Oracle 的性能方法论只有一个入口：`DB Time = DB CPU + 等待时间`，用 `AAS` 与核数比较判断有没有排队，再用 AWR → ASH → 执行计划逐级下钻。等待事件的读法比清单重要。

细节见 [运维与排障](/docs/CS/DB/Oracle/Operations_and_Troubleshooting.md)（AWR/ASH/ADDM 分工、四类等待、空间与 undo 检查、True Cache、升级路径、排障七步）。

## Comparison

| 维度 | Oracle 26ai | MySQL / InnoDB | PostgreSQL |
|------|-------------|----------------|------------|
| 进程模型 | 多进程（每连接一个影子进程） | 单进程多线程 | 多进程 |
| 集群 | RAC（共享存储 + Cache Fusion） | 主从 / Group Replication | 流复制 / Patroni |
| 旧版本 | undo 现算 CR 块 | undo 表空间 + 回滚段 | 元组多版本 + VACUUM |
| 锁 | 行锁走 ITL，无间隙锁、无锁升级 | 行锁 + 间隙锁（RR 下） | 行锁，写冲突报错 |
| 默认隔离 | READ COMMITTED（语句级） | REPEATABLE READ | READ COMMITTED |
| 多租户 | CDB/PDB（同实例共享内存） | 多库同实例，无资源隔离 | 多库同实例 |
| DDL 事务性 | 否（隐含提交） | 否 | 是 |
| 空字符串 | `''` 即 NULL | `''` 是空串 | `''` 是空串 |
| 优化器 | CBO + SPM + 自适应 | CBO + hint / optimizer trace | CBO + extended stats |
| 扩展读 | RAC / Active DG / True Cache | 只读副本 | 只读副本 |
| 成本 | 商业许可 | 开源 | 开源 |

## Facts

| 项 | 值 |
|----|-----|
| 默认块大小 | 8KB（建库时定死，可另建 2K/4K/16K 表空间） |
| 默认隔离级别 | READ COMMITTED |
| 提交延迟来源 | LGWR 写 redo（`log file sync`） |
| 归档默认保留 | RMAN 保留策略决定；FRA 容量决定能否继续归档 |
| AWR 快照 | 默认每小时一次，保留 8 天 |
| ASH 采样 | 每秒一次，内存中约 1 小时 |
| 只读备库 | Active Data Guard（需选件） |
| 本地 undo | 12.2 起新建 CDB 默认开启，PDB 级 PITR 的前提 |
| 向量内存 | `VECTOR_MEMORY_SIZE`，独立于 SGA |
| 新向量特性门槛 | `COMPATIBLE=23.6.0` |
| 26ai 部署 | 云 / Exadata 已可用；Linux x86-64 自 RU 23.26.1 |

## Reading Path

- 想搞清「实例里到底有什么」→ [内存与进程](/docs/CS/DB/Oracle/Memory_and_Processes.md)
- 想搞清「块里有什么、为什么热块排队」→ [存储结构](/docs/CS/DB/Oracle/Storage_and_Segments.md)
- 想搞清「为什么不加锁也能读一致」→ [事务与一致性](/docs/CS/DB/Oracle/Transactions_and_Consistency.md)
- 想知道「一套实例怎么装多个库」→ [多租户](/docs/CS/DB/Oracle/Multitenant.md)
- 想知道「多节点共享一份数据靠什么」→ [RAC 与 Cache Fusion](/docs/CS/DB/Oracle/RAC_and_Cache_Fusion.md)
- 想知道「备库怎么保证不丢数据」→ [备份与容灾](/docs/CS/DB/Oracle/Data_Guard_and_Recovery.md)
- 想知道「为什么计划会突然变」→ [优化器与 SQL](/docs/CS/DB/Oracle/Optimizer_and_SQL.md)
- 想知道「向量检索为什么放进库里」→ [AI 与 JSON](/docs/CS/DB/Oracle/AI_and_JSON.md)
- 线上出问题要定位 → [运维与排障](/docs/CS/DB/Oracle/Operations_and_Troubleshooting.md)

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)

## References

1. [Oracle AI Database 26ai 官方文档（Release 26）](https://docs.oracle.com/en/database/oracle/oracle-database/26/)
2. [Oracle AI Database 26ai New Features Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/nfcoa/)
3. [Database Concepts — Memory Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/memory-architecture.html)
4. [Database Concepts — Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/data-concurrency-and-consistency.html)
5. [Introducing Oracle AI Database 26ai（Oracle Blog）](https://blogs.oracle.com/database/oracle-announces-oracle-ai-database-26ai)
6. [Release Schedule of Current Database Releases（Note 742060.1）](https://support.oracle.com/knowledge/Oracle%20Database%20Products/742060_1.html)
7. [AI Vector Search User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/)
