## Introduction

PostgreSQL 的扩展机制分三层：**C 函数**（自定义类型、操作符、聚合、窗口函数）、**可插拔访问方法**（table AM / index AM）、**hook**（替换内核固定流程）。再往上一层是 FDW——它用同一套 C 函数接口把"外部数据源"伪装成表。

三层的门槛完全不同：函数最简单，index AM 中等（pgvector 就是这么进来的），table AM 最重（核心至今只有 `heap` 一个）。本文按"加载与权限 → hook → 访问方法 → pgvector 实例 → FDW 下推边界"的顺序展开，全部结论有实测支撑，环境为 `postgres:18`（18.6）与 `pgvector/pgvector:pg18`（vector 1.0.0）。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.4（`REL_18_STABLE`） |
| 实测环境 | `postgres:18`（18.6）、`pgvector/pgvector:pg18`（vector 1.0.0） |
| 注册表 | `pg_extension` / `pg_available_extensions` / `$sharedir/extension/<name>.control` |
| 核实日期 | 2026-12-22 |

## Loading Mechanism

一个扩展在磁盘上是三个文件：

| 文件 | 作用 |
| :--- | :--- |
| `<name>.control` | 元数据：版本、依赖、是否 trusted、`.so` 路径 |
| `<name>--<ver>.sql` | 安装脚本，建类型/函数/操作符/AM |
| `<name>.so` | 真正的 C 代码（`$libdir` 下） |

`.so` 里必须先声明 `PG_MODULE_MAGIC`：

```c
PG_MODULE_MAGIC;
```

这个宏往库里写一个魔数，内容与编译时的 PG major version 绑定。**加载时版本不匹配就直接拒绝**——这是"升大版本必须重编所有第三方扩展"的根本原因，也是 `pg_upgrade` 之后 `CREATE EXTENSION` 报错的第一嫌疑。`PG_FUNCTION_INFO_V1` 再为每个导出函数生成 `pg_finfo_<name>` 记录，`fmgr.c` 靠它找到函数。

**`_PG_init` 在库被加载进当前 backend 时执行一次**，是注册 hook、定义 GUC 的唯一入口：

```c
void
_PG_init(void)
{
	/* 保存旧 hook，再覆盖 */
	prev_ExecutorStart = ExecutorStart_hook;
	ExecutorStart_hook = my_ExecutorStart;
}
```

三种加载时机，决定了扩展能做到什么：

| 入口 | 何时加载 | 能做什么 | 典型用途 |
| :--- | :--- | :--- | :--- |
| `shared_preload_libraries` | postmaster 启动时，fork 前 | 申请共享内存、注册后台 worker、跨会话共享统计 | `pg_stat_statements`、`pg_prewarm`、`auto_explain` |
| `session_preload_libraries` | 每个新连接建立时 | 只有本会话范围的 hook/GUC | 按角色挂调试工具（`ALTER ROLE ... SET`） |
| `local_preload_libraries` | 同上，但只从 `$libdir/plugins` 加载 | 受限入口，非超级用户也能设 | 受控的调试/埋点插件 |

`shared_preload_libraries` 的门槛不是"建议"，是硬要求。在没预加载的实例上建 `pg_stat_statements`：

```text
CREATE EXTENSION pg_stat_statements;
-- CREATE EXTENSION
SELECT count(*) FROM pg_stat_statements;
-- ERROR:  pg_stat_statements must be loaded via "shared_preload_libraries"
```

扩展对象建出来了（catalog 里有），但 `pg_stat_statements` 视图背后的共享内存不存在，所以查不了。**"装了但没预加载"是扩展最常见的一类半失效状态**：`\dx` 显示已安装，功能实际不可用。

<div style="text-align: center;">

![ext-three-files-load](./img/ext-three-files-load.svg)

</div>

<p style="text-align: center;">图 1. ext-three-files-load：扩展的三副面孔。左边磁盘上只有三个文件：control 定边界、sql 建对象、so 是真代码且魔数与 major 版本绑定；中间三个加载入口按能力从大到小排（只有 shared_preload_libraries 能申请共享内存与注册 worker）；右边是装上但没预加载的半失效状态，catalog 里有对象、查一次就报 must be loaded。</p>

### Version and Upgrade

`.control` 里几个字段决定安装与升级的边界：

```ini
comment = 'data type for storing sets of (key, value) pairs'
default_version = '1.8'
module_pathname = '$libdir/hstore'
relocatable = true
trusted = true
```

| 字段 | 作用 |
| :--- | :--- |
| `default_version` | `CREATE EXTENSION` 不写版本时装哪个 |
| `relocatable` | 能否 `ALTER EXTENSION ... SET SCHEMA` |
| `superuser` / `trusted` | 谁有权安装（见下文） |
| `requires` | 硬依赖的其它扩展 |

升级走 `ALTER EXTENSION <name> UPDATE [TO '<ver>']`，实际执行的是 `<name>--<旧>--<新>.sql` 这条链；`SELECT * FROM pg_extension_update_paths('hstore')` 能看到所有可用路径。**没有对应脚本就没有升级路径**——这也是第三方扩展经常卡在旧版本的原因：作者只发新 `.so`，不发 `--x--y.sql`，`ALTER EXTENSION UPDATE` 不会自己改对象定义。

`pg_dump` 只导出 `CREATE EXTENSION <name> WITH SCHEMA ...`，**不导出扩展内部的对象**。扩展自己需要备份的配置表，要作者在脚本里调 `pg_extension_config_dump('表名', 'WHERE ...')` 声明，否则配置会随恢复一起丢掉。

## Pluggable Hooks

hook 就是内核里预留的函数指针变量，扩展把 `_PG_init` 里保存的旧值链起来：

| hook | 触发点 | 能改什么 | 现实中谁在用 |
| :--- | :--- | :--- | :--- |
| `planner_hook` | `pg_plan_queries` 里每条查询 | 整棵计划树 | Citus（分布式改写）、pg_hint_plan |
| `set_rel_pathlist_hook` | 每个 baserel 生成完路径 | 追加候选路径 | 索引推荐、自定义 AM 的路径 |
| `join_pathlist_hook` | 每次 join 组合 | 追加 join 路径 | 列存/分布式 join |
| `ExecutorStart_hook` | `ExecutorStart` | `QueryDesc`、`EState` | 资源组、审计、JIT 策略 |
| `ExecutorRun_hook` | `ExecutorRun` | 执行循环本身 | 中止、计时、采样 |
| `ProcessUtility_hook` | 所有非 DML 工具命令（DDL/`COPY`/`VACUUM`） | 拦截、改写、拒绝 | pgaudit、事件触发器替代方案 |
| `post_parse_analyze_hook` | 分析完成、重写之前 | `Query` 树 | 强制加租户过滤、SQL 改写 |
| `object_access_hook` | 每次对象访问权限判定 | 放行/拒绝 | 行级审计、细粒度权限 |
| `emit_log_hook` | 每条日志落地前 | 日志内容 | 脱敏、转发到外部系统 |
| `ExecutorCheckPerms_hook` | 执行期权限检查 | 权限判定 | 列级安全 |
| `shmem_request_hook` / `shmem_startup_hook` | 启动期申请/挂接共享内存 | 新增共享内存段 | 必须 `shared_preload_libraries` |

三条实践要点：

- **hook 在每个 backend 里各有一份**（fork 后的进程私有内存），所以 hook 里攒的计数只属于当前会话。要全局可见，必须 `shared_preload_libraries` + `shmem_request_hook` 申请共享内存。
- **后加载的扩展覆盖先加载的**。A 存了内核原函数、B 存了 A 的函数——B 忘了调 `prev_*` 就把 A 静默关掉。多个扩展抢同一 hook 时，"功能时有时无"通常就是这个链断了，排查靠 `SHOW shared_preload_libraries` 的顺序。
- **`ProcessUtility_hook` 拿不到"原始 SQL 文本"以外的上下文**：它在 parse 之后，`pstmt->queryString` 是原文，但对象名要自己从 `utilityStmt` 里取。这是审计类扩展必须自己处理的解析工作。

## Access Methods

PG 把"表怎么存"和"索引怎么找"抽象成两张函数指针表：

| 抽象 | 头文件 | 入口函数 | 核心方法 |
| :--- | :--- | :--- | :--- |
| `TableAmRoutine` | `src/include/access/tableam.h` | `heap_tableam_handler` | `slot_callbacks`、`scan_begin`、`tuple_insert`、`relation_size` |
| `IndexAmRoutine` | `src/include/access/amapi.h` | `bthandler` / `hashhandler` / … | `ambuild`、`aminsert`、`ambeginscan`、`amgettuple`、`amcostestimate` |

注册表是 `pg_am`，`amhandler` 列指向"返回 routine 的那个函数"。核心发行版只有 7 行：

```text
 amname | amtype |      amhandler
--------+--------+----------------------
 brin   | i      | brinhandler
 btree  | i      | bthandler
 gin    | i      | ginhandler
 gist   | i      | gisthandler
 hash   | i      | hashhandler
 spgist | i      | spghandler
 heap   | t      | heap_tableam_handler
```

**table AM 只有 `heap` 一个，而 index AM 有六个**——这个不对称不是历史包袱，是难度差异：

- 换 table AM 要自己实现 MVCC 可见性、TOAST、WAL 记录、`VACUUM` 协议、并行扫描、分区 routing、`pg_stat_io` 计数。核心内部到处 `#include "access/heapam.h"`，语义假设散落在几十个模块里，Greenplum/Citus 的列存都是 fork 或深度改核才做出来的。
- 换 index AM 只要满足一套 `IndexAmRoutine`：建索引、插入、扫描、代价估算。`CREATE INDEX ... USING hnsw` 与 `USING btree` 走的是同一条代码路径，规划器不知道也不关心谁实现的。

`CREATE TABLE ... USING <am>` 选表访问方法，`default_table_access_method` 设默认值（默认 `heap`）。目前生产可用性上，这个开关基本只有"等未来某个 columnar AM 成熟"的意义。

## pgvector as a Case Study

pgvector 是"不 fork 内核也能加存储能力"的最好样本：它新增一个类型 `vector`、四个 operator family，以及**两个真正注册进 `pg_am` 的 index AM**。

```sql
CREATE EXTENSION vector;
SELECT amname, amtype, amhandler::regproc FROM pg_am ORDER BY amtype, amname;
--  hnsw     | i | hnswhandler
--  ivfflat  | i | ivfflathandler
```

`pg_am` 从 7 行变 9 行，`CREATE INDEX ... USING hnsw (emb vector_l2_ops)` 就合法了。索引定义在 `\d` 里也是普通索引：

```text
Indexes:
    "items_emb_hnsw" hnsw (emb vector_l2_ops) WITH (m='16', ef_construction='64')
```

实测（5 万条 128 维向量，heap 28MB，单机容器）：

| 指标 | HNSW | IVFFlat |
| :--- | :--- | :--- |
| 构建耗时 | 7.9 s | 0.67 s |
| 索引大小 | 40 MB | 26 MB |
| 参数 → top-10 与精确结果的重合 | `ef_search=40` → **5/10** | `probes=1` → **1/10** |
| 提高参数 | `ef_search=200` → 7/10 | `probes=10` → 4/10；`probes=100` → 10/10 |
| 单次查询 | 4.0 ms | 1.9 ms（probes=1）/ 2.9 ms（probes=10） |
| 精确 top-10（关索引） | 10.2 ms | 10.2 ms |

五条只有实测才能得出的结论：

1. **索引可以比堆表还大**：HNSW 40MB > heap 28MB。向量索引不是"加个索引"那么便宜，容量规划要按 1.4 倍算。
2. **近似索引的召回必须自己测**，不能假设 100%。均匀随机数据上 `ef_search=40` 只有 50%——真实 embedding 有簇结构，召回会高得多，但"高多少"只能在你的数据上量：拿精确结果做 ground truth，求 top-k 交集。
3. **`probes = lists` 才等价精确**，那时它就是一次全扫（100/100 命中，成本也回到全扫量级）。IVFFlat 的 `lists` 决定"切几桶"，`probes` 决定"查几桶"，两者是独立的两个旋钮。
4. **EXPLAIN 里的 `InitPlan` 经常是耗时大头**：取查询向量那条 `SELECT emb FROM items WHERE id = ?` 在没有 `id` 索引时是全表扫（实测 146 ms，占了一条 172 ms 查询的绝大部分），真正的 ANN 扫描只有 0.6 ms 量级。"向量检索慢"先看这个。
5. **扩展 GUC 在库加载后才存在**：没碰过 `vector` 类型的会话里 `SHOW hnsw.ef_search` 直接报 `unrecognized configuration parameter`，用过一次向量运算后就变成 `40`。巡检脚本里读扩展 GUC 必须先触发一次库加载。

<div style="text-align: center;">

![ext-pgvector-recall](./img/ext-pgvector-recall.svg)

</div>

<p style="text-align: center;">图 2. ext-pgvector-recall：pgvector 的注册与代价。左边 pg_am 从 7 行变 9 行，hnsw 与 ivfflat 各自返回一份 IndexAmRoutine，CREATE INDEX 就认它们了；中间是两组参数与 top-10 重合率的关系，条长就是命中条数；右边是尺寸与耗时，索引 40 MB 比堆表 28 MB 还大。底下三行提醒 InitPlan 陷阱与扩展 GUC 的加载时机。</p>

## Common Extensions

```sql
SELECT * FROM pg_available_extensions WHERE name LIKE 'pg%';

CREATE EXTENSION pg_stat_statements;   -- SQL 统计，必须 shared_preload_libraries
CREATE EXTENSION pgcrypto;             -- 摘要/加解密函数（trusted）
CREATE EXTENSION uuid-ossp;            -- UUID 生成
CREATE EXTENSION pg_trgm;              -- 三元组相似度 + GIN 索引（模糊搜索）
CREATE EXTENSION citext;               -- 不区分大小写文本类型
CREATE EXTENSION hstore;               -- 键值对类型（trusted）
CREATE EXTENSION pageinspect;          -- 页级检查，仅超级用户
CREATE EXTENSION postgis;              -- 地理空间
CREATE EXTENSION vector;               -- pgvector 向量检索
```

选型上只提醒一件事：**能不放数据库进程里的，就别放**。`pg_cron`（后台 worker）、`postgis`、`vector` 都在 backend 进程内跑，一个扩展崩溃等于整个实例重启；放在外部的检索服务可以独立扩容、独立挂。

## Foreign Data Wrappers

FDW 用同一套函数指针接口（`FdwRoutine`）把外部数据源包装成表，`postgres_fdw` / `file_fdw` / `mysql_fdw` / `sqlite_fdw` 都是这一层的实现。

```sql
CREATE SERVER self FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host '10.0.0.5', port '5432', dbname 'app');
CREATE USER MAPPING FOR app SERVER self OPTIONS (user 'reader', password '***');
CREATE FOREIGN TABLE f_orders (id int, k int) SERVER self OPTIONS (table_name 'orders');
IMPORT FOREIGN SCHEMA public LIMIT TO (orders, customers) FROM SERVER self INTO public;
```

**性能全在下推（pushdown）上，唯一的可信证据是 `EXPLAIN (VERBOSE)` 里的 `Remote SQL:`**。三种典型形态：

| 查询 | `Remote SQL` | 含义 |
| :--- | :--- | :--- |
| `SELECT k, count(*) FROM fbig WHERE k = 5 GROUP BY k` | `SELECT k, count(*) FROM public.big WHERE ((k = 5)) GROUP BY 1` | 谓词 + 聚合**全部下推**，远端只回一行 |
| `SELECT id FROM fbig f JOIN tn t ON t.id = f.id` | `SELECT id FROM public.big` | 只下推**列裁剪**，join 在本地做 |
| `SELECT * FROM fbig ORDER BY random() LIMIT 5` | `SELECT id, k FROM public.big` | `random()` 不可下发，`LIMIT` 无法推，**全表拉回本地再排序** |

第三行是线上事故的常客：远端一亿行的表，`ORDER BY random() LIMIT 5` 会把一亿行全部搬过来。判断标准很机械——`Remote SQL` 里没有 `LIMIT` / `ORDER BY` / `GROUP BY`，就说明这部分在本地做。

主要旋钮：

| 选项 / 参数 | 作用 | 代价 |
| :--- | :--- | :--- |
| `use_remote_estimate` | 让远端 `EXPLAIN` 出代价，本地据此选计划 | 每次规划多一次往返 |
| `fetch_size` | 单批取回多少行（默认 100） | 太小 → 往返次数爆炸；太大 → 本地内存 |
| `async_capable` | 多个 foreign scan 并发取数（append 场景） | 远端连接数上升 |
| `parallel_commit` | 远端提交并入本地事务的 2PC（PG 15+） | 依赖远端 prepared transaction |
| `keep_connections` | 连接是否常驻 | 常驻 → 远端连接数 = 本地 backend 数 |

一个语义边界必须记住：**FDW 不参与本地 MVCC**。foreign table 上读到的是"远端语句执行那一刻"的快照，本地事务的隔离级别管不到它；跨库的"可重复读"只能靠远端也开事务（`postgres_fdw` 在同一个本地事务里复用同一个远端连接，但没有跨库的快照同步）。

## Security and Operational Caveats

- **扩展 = backend 进程内的任意代码**。`.so` 能读任何内存、能替换任何 hook，权限模型只有一档：`CREATE EXTENSION` 默认要超级用户。
- **`trusted = true` 是唯一的例外**，允许数据库 owner 安装。实测同一个普通角色：

```text
SET ROLE u1; CREATE EXTENSION hstore;      -- CREATE EXTENSION（trusted = true）
SET ROLE u1; CREATE EXTENSION pageinspect; -- ERROR: permission denied to create extension
                                           -- HINT:  Must be superuser to create this extension.
```

  trusted 的含义是"安装脚本以超级用户身份执行"，所以它等于给 DB owner 一个受控的提权面——只有官方审核过的 contrib 才敢打这个标记，第三方扩展基本没有。
- **升级链是脆的**：`.so` 的 ABI 绑 major version，`pg_upgrade` 后所有第三方扩展必须重编并 `ALTER EXTENSION UPDATE`；缺 `--x--y.sql` 就只能卸了重装，而重装会丢扩展内的数据表（除非它声明了 `pg_extension_config_dump`）。
- **`shared_preload_libraries` 配错会起不来**：库不存在、ABI 不符、`_PG_init` 崩，都是 postmaster 启动失败。改这个参数要留一份"注释掉"的退路，或者用 `postgres -C shared_preload_libraries` 先验证。

## contrib Modules

官方源码 `contrib/` 目录（`pg_stat_statements`、`pgcrypto`、`pageinspect`、`postgres_fdw`、`amcheck`、`pg_walinspect`）随 PG 发行，是学扩展开发最好的范本：每个都是完整的 `.control` + `.sql` + `.c` 三件套，规模从几百行到几千行不等。

排查页/索引损坏时，`amcheck` 的 `bt_index_check` / `bt_index_parent_check` 与 `pageinspect` 的 `heap_page_items` / `bt_page_items` 是唯一能在不改内核的前提下看到物理结构的手段（见 [Index](/docs/CS/DB/PostgreSQL/Index.md) 与 [Storage](/docs/CS/DB/PostgreSQL/Storage.md)）。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [Replication](/docs/CS/DB/PostgreSQL/Replication.md)
- [Security](/docs/CS/DB/PostgreSQL/Security.md)

## References

1. [PostgreSQL 官方文档: Packaging Related Objects into an Extension](https://www.postgresql.org/docs/18/extend-extensions.html)
2. [PostgreSQL 官方文档: Writing a Table Sampling Method](https://www.postgresql.org/docs/18/sampling.html)
3. [PostgreSQL 官方文档: Index Access Method Interface](https://www.postgresql.org/docs/18/indexam.html)
4. [PostgreSQL 官方文档: Foreign Data Wrapper Callback Routines](https://www.postgresql.org/docs/18/fdwhandler.html)
5. [PostgreSQL 官方文档: postgres_fdw](https://www.postgresql.org/docs/18/postgres-fdw.html)
6. [pgvector README](https://github.com/pgvector/pgvector)
