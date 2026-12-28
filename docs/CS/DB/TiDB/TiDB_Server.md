> [!IMPORTANT]
> 本篇的源码与默认值取 **TiDB v26.9.0**，行为对照官方文档 **v8.5 LTS**。

## Introduction

TiDB Server 是集群的 SQL 层，也是唯一对应用直接暴露的组件。它只做四件事：说 MySQL 协议、把 SQL 编译成分布式计划、把能下推的计算发给存储节点、把结果拼回 MySQL 结果集。它不存任何用户数据，因此节点之间完全对等、可任意扩缩。

无状态带来一个副作用必须提前说清：**会话状态不可迁移**。本地临时表、会话变量、`LAST_INSERT_ID`、显式事务的上下文都绑在单条 TCP 连接上，连接断开即消失。所以负载均衡层（TiProxy / LVS / HAProxy）要做连接保持，而不是无脑轮询；也是为什么「TiDB 无状态所以随便杀节点」这句话只对只读短连接成立。

本页按「一条 SQL 进来之后发生什么」展开：连接与协议 → 编译流水线 → 计划缓存的陷阱 → 执行器与 distsql → 下推边界 → 会话级内存与超时。KV 层如何承接这些请求见 [TiKV](/docs/CS/DB/TiDB/TiKV.md)，事务语义见 [Transaction](/docs/CS/DB/TiDB/Transaction.md)。

## Connection and Protocol

TiDB Server 的 4000 端口讲 MySQL 协议，握手、认证（`mysql_native_password` / `caching_sha2_password`）、`COM_QUERY` / `COM_STMT_PREPARE` / `COM_STMT_EXECUTE` 都是标准实现，这也是「MySQL 客户端与 ORM 直接能用」的原因。

几个容易被当成「TiDB 特性」的协议细节：

- **文本协议与二进制协议分家**：普通 `COM_QUERY` 返回文本结果集；`COM_STMT_EXECUTE` 走二进制协议，列值按 `ColumnType` 编码，二者的类型推断路径不同，驱动混用时会出现类型差异；
- **一个连接一个 session**：`SHOW PROCESSLIST` 里的 ID 是 `serverID << 32 | connectionID`，多实例下全局唯一，这是定位「这条慢 SQL 落在哪个节点」的第一入口；
- **连接数与并发是两件事**：`max_connections` 只限连接数；真正压垮 SQL 层的是执行并发与内存，后者由单语句配额与全局内存上限兜底（见 [Memory_And_Resource_Control](/docs/CS/DB/TiDB/Memory_And_Resource_Control.md)）。

## Row to Key-Value Mapping

关系模型到 KV 的映射是 SQL 层的地基，规则本身很短：

- 行数据 `t{TableID}_r{RowID}`，整数主键直接复用主键值当 `RowID`；
- 唯一索引 `t{TableID}_i{IndexID}_{索引列值}`，值是索引列本身；普通二级索引在 key 尾部再拼 `_{RowID}`，值为空；
- 库表元信息用 `m_` 前缀，与用户数据同存 TiKV。

由此得到两个硬结论：**任何索引查询都是 KV 范围扫描**，优化器选索引的本质是比较两段 key 区间谁更短；**编码顺序即列顺序**，所以加列是追加、`ADD INDEX` 要真扫一遍全表。映射细节与 MVCC 版本编码放在 [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md)。

## SQL Compilation Pipeline

![图 1. SQL 编译流水线与 task 分派：读法——自上而下是协议层与编译四段，底部三个出口分别是走 TiKV 的 cop task、留在 SQL 层的 root task、走 TiFlash 的 mpp task，箭头标注了每段产物](./img/tidb-sql-pipeline.svg)

四段编译，每段的产物不同：

| 阶段 | 产物 | 关键动作 |
| :--- | :--- | :--- |
| 解析 | AST | `parser` 生成语法树，语义检查补齐库名、表名、列引用与类型 |
| 逻辑优化 | 逻辑计划 | 等价变换：谓词下推、列裁剪、常量折叠、外连接转内连接、`IN` 转半连接 |
| 物理优化 | 物理计划 | 按统计信息估代价：索引选择、join 顺序（贪心 + 动态规划）、join 算法（hash / index / merge） |
| 执行 | 算子树 | 按 task 切成 root / cop / batchCop / mpp 四类，交给 distsql 或 TiFlash 客户端 |

物理计划按 task 落地，这是 TiDB 与单机数据库最大的结构差异：

- **root task**：在 TiDB Server 本地执行，负责跨 Region 的聚合、join 的 build 侧、最终排序与 limit；
- **cop task**：下推到 TiKV（或 TiFlash 表扫描模式），算子是白名单（TableScan / IndexScan / Selection / Limit / TopN / 部分聚合）；
- **batchCop task**：TiFlash 上的批量下推，一个请求可覆盖多个 Region；
- **mpp task**：TiFlash 上的跨节点并行，含 Exchange 算子（见 [Coprocessor_And_MPP](/docs/CS/DB/TiDB/Coprocessor_And_MPP.md)）。

`EXPLAIN` 里 `cop[tikv]` / `cop[tiflash]` / `mpp[tiflash]` 的标注就是这套分派的可见结果；出现 `ExchangeSender` / `ExchangeReceiver` 即代表走了 MPP。

## Plan Cache

`PREPARE` 语句的执行计划可以缓存，省掉重复编译。缓存键是「语句文本 + schema 版本 + 相关变量」，所以 DDL 一改 schema 版本，旧计划自动失效重编——这解释了「加完索引为什么立即生效」。

v26.9.0 的默认值：

| 变量 | 默认 | 含义 |
| :--- | :--- | :--- |
| `tidb_prepared_plan_cache_size` | **100** | 单 session 缓存条数上限（旧名 `tidb_session_plan_cache_size`） |
| `tidb_prepared_plan_cache_memory_guard_ratio` | **0.1** | 缓存超过内存上限的 10% 起开始淘汰 |
| `tidb_enable_prepared_plan_cache_memory_monitor` | 开 | 是否启用上面的内存监控 |

**计划缓存不是无脑收益**。对「值分布极端倾斜」的参数化 SQL 它有反效果：一条语句缓存了走索引的计划，换一组参数本该全表扫描却复用了旧计划，典型表现是「同一模板时快时慢」。判断不能靠猜——用 `EXPLAIN` 核对实际执行，或用 `tidb_ignore_plan_cache` hint 做对照实验。

## Executor and DistSQL

执行器把物理算子实例化成算子树，叶子节点基本都是「向存储节点要数据」，统一走 `distsql`：

- **PointGet / BatchPointGet**：主键或唯一索引等值查询，直接算出 key，一条 RPC 拿一行（或多行），**不生成 cop 请求**。这是 OLTP 点查的主路径，也是唯一绕开 Region 扫描的读；
- **TableReader / IndexReader**：按 key 区间做 cop 请求，区间按 Region 边界切成 `copTask`，一个 task 只落在一个 Region 内；
- **IndexLookup**：先在索引上扫出 `RowID` 集合再回表，两段都可能跨 Region，是「扫索引便宜、回表贵」的落点；
- **IndexMerge**：多个索引扫描结果求并集，用于单索引区分度不足的谓词组合。

distsql 的几个真实常量（v26.9.0 `pkg/store/copr/coprocessor.go`）：

| 常量 | 取值 | 作用 |
| :--- | :--- | :--- |
| `rangesPerTask` | **25000** | 单个 cop task 最多携带的 key range 数，超出再切任务 |
| `CopNextMaxBackoff` | **20000**（ms） | 拉取下一个 cop 结果的最大退避，长退避意味着 Region 在分裂或迁移 |
| `copBuildTaskMaxBackoff` | **5000**（ms） | 建 task 时（需向 PD 要路由）的最大退避 |
| `CopSmallTaskRow` | **32** | 小任务行数基准，与 TiKV 初始 batch size 对齐 |
| `smallConcPerCore` | **20** | 小任务额外并发的单核上限 |

小任务并发那段公式值得记住形状：`extraConc = tasks / (1 + 0.5 × sqrt(2 × ln(tasks)))`，再夹到 `20 × numCPU`。它表达的工程含义是——**大量小 Region 的扫描不该 1:1 开 goroutine**，并发要随任务数亚线性增长，否则调度开销吃掉收益。

Region 路由本身有缓存：key→Region 的映射存在本地，Region 发生 split/merge/迁移时 epoch 变化导致请求失败，退避后重取。所以**稳态查询不访问 PD**，PD 只在缓存缺失或失效时出场。

## Pushdown Boundary

下推不是「越深越好」，它有明确的收益条件与失效场景：

- 收益在于省网络与省 SQL 层 CPU：谓词、`LIMIT`、`TopN`、可分解聚合（`COUNT`/`SUM`/`MIN`/`MAX`）都能先在存储节点算局部结果；
- 失效点是**算子白名单**：窗口函数、相关性强的子查询、TiKV 侧未实现的函数会回退到 SQL 层，数据得先拉上来再算；
- 单 Region 并行度受 Region 大小限制（默认 256 MiB，见 [TiKV](/docs/CS/DB/TiDB/TiKV.md)）：小表被切成一个 Region，再怎么加 cop 并发也只有一路；
- 「能下推到 TiKV」与「只在 TiFlash 支持」是两类表达式能力，`EXPLAIN` 里算子带 `cop[tikv]` 才真的落到存储层。

## Session Timeouts and Limits

SQL 层把「一条语句能跑多久、能占多少」拆成几组旋钮，混用会互相打架：

| 项 | 默认 | 说明 |
| :--- | :--- | :--- |
| `max_execution_time` | 0（不限） | 单条 `SELECT` 的执行时间上限，不覆盖 DML |
| `tidb_mem_quota_query` | 1 GiB | 单条语句内存上限，超限触发 `tidb_mem_oom_action` |
| `tidb_mem_oom_action` | `CANCEL` | 超限动作，`LOG` 只记日志继续跑 |
| `innodb_lock_wait_timeout` | 50 s | 悲观事务等锁上限，超时报 1205 |
| `tidb_distsql_scan_concurrency` | 15 | 单个 cop 请求的并发度上限 |

一个常见误判：把 `max_execution_time` 当集群级保护。它只管 `SELECT` 且以语句为单位，真正兜底的是内存配额与[资源管控](/docs/CS/DB/TiDB/Memory_And_Resource_Control.md) 的 RU 限流。

## DDL at a Glance

DDL 由 SQL 层发起，但执行权在**全局唯一的 DDL owner** 手上：任意 TiDB 节点可竞选（`run-ddl` 可关闭），owner 把任务写进 `mysql.tidb_ddl_job`，再由本节点的 scheduler/worker 推进状态机。`ADMIN SHOW DDL` 看当前 owner 与队首任务。完整机制见 [DDL](/docs/CS/DB/TiDB/DDL.md)。

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [Transaction](/docs/CS/DB/TiDB/Transaction.md)
- [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [Coprocessor_And_MPP](/docs/CS/DB/TiDB/Coprocessor_And_MPP.md)
- [Statistics_And_Optimizer](/docs/CS/DB/TiDB/Statistics_And_Optimizer.md)
- [MySQL Optimizer](/docs/CS/DB/MySQL/Optimizer.md)

## References

- [TiDB 数据库的计算](https://docs.pingcap.com/zh/tidb/v8.5/tidb-computing/)
- [SQL 优化流程](https://docs.pingcap.com/zh/tidb/v8.5/sql-optimization-concepts/)
- [EXPLAIN 语句](https://docs.pingcap.com/tidb/v8.5/sql-statement-explain)
- [执行计划缓存](https://docs.pingcap.com/zh/tidb/v8.5/statement-execution-plan-cache)
- [系统变量](https://docs.pingcap.com/zh/tidb/v8.5/system-variables)
- https://github.com/pingcap/tidb/tree/v26.9.0/pkg/store/copr
