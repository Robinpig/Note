## Introduction

一条 SQL 从客户端字节流到第一行结果，在 PG 里固定经过五个阶段：**原始解析 → 语义分析 → 重写 → 规划 → 执行**。每一阶段只做一件事，产出一棵明确的数据结构；搞清这几种产物的差别，比背函数名有用得多——它们决定了错误在哪一层报、锁在哪一层拿、计划在哪一层定，以及 `EXPLAIN` 打印的到底是什么。

本页以一条具体的多表查询为线索走完全程，源码基线 **PostgreSQL 18.7（`REL_18_STABLE`）**，计划与计时在官方 `postgres:18` 容器上实测。源码导航、内存上下文与 catalog 缓存见 [枢纽页的 Source Map 章节](/docs/CS/DB/PostgreSQL/PostgreSQL.md?id=source-map)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`） |
| 实测环境 | `docker run postgres:18`（18.6） |
| 核实日期 | 2026-12-19 |

## Pipeline at a Glance

```dot
digraph query_pipeline {
  rankdir=LR;
  node [shape=box, style=rounded, fontsize=11];

  text [label="SQL 文本"];
  raw [label="RawStmt\n语法树"];
  query [label="Query\n查询树"];
  rw [label="Query 列表\n视图/规则已展开"];
  plan [label="PlannedStmt\n计划树"];
  state [label="PlanState 树\n执行状态"];
  slot [label="TupleTableSlot\n逐行"];
  out [label="DataRow / 结果集"];

  text -> raw [label="raw_parser"];
  raw -> query [label="parse_analyze"];
  query -> rw [label="QueryRewrite"];
  rw -> plan [label="standard_planner"];
  plan -> state [label="ExecutorStart"];
  state -> slot [label="ExecProcNode"];
  slot -> out [label="DestReceiver"];
}
```

| # | 阶段 | 入口 | 输入 → 输出 | 这一层会报什么错 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 原始解析 | `raw_parser` | 文本 → `RawStmt` | 语法错误（`syntax error at or near`） |
| 2 | 语义分析 | `parse_analyze_fixedparams` | `RawStmt` → `Query` | 表/列不存在、类型不匹配、权限不足 |
| 3 | 重写 | `QueryRewrite` | `Query` → `Query` 列表 | 视图/规则定义失效、RLS 表达式非法 |
| 4 | 规划 | `standard_planner` | `Query` → `PlannedStmt` | 基本不报错，只做估算与选择 |
| 5 | 执行 | `PortalRun` → `ExecutorRun` | `PlannedStmt` → tuple 流 | 约束/唯一键冲突、触发器异常、死锁 |

> [!NOTE]
>
> 五阶段是**逻辑**划分。简单查询协议下它们在 `exec_simple_query` 一次调用里连续发生；扩展查询协议下被拆到 Parse / Bind / Execute 三条消息里——同一套函数，两种节奏。

## Where a Statement Enters

`postmaster` fork 出的 backend 在 `PostgresMain` 里循环读 V3 协议消息，两个入口分叉：

- 消息 `'Q'`（Simple Query）→ `exec_simple_query`：文本里有多少条语句就整批跑完，一次往返。
- 消息 `'P'` / `'B'` / `'E'`（Parse / Bind / Execute）→ `exec_parse_message` / `exec_bind_message` / `exec_execute_message`：一条语句被拆成三段，中间可以复用。

`exec_simple_query` 对每条 `RawStmt` 做的事，就是本节后面所有阶段的调用顺序：

```
start_xact_command()                       -- 没有显式事务就开一个
  pg_parse_query(query_string)             -- 阶段 1，整串文本一次解析
  对每个 RawStmt：
    PushActiveSnapshot(GetTransactionSnapshot())    -- 分析与规划共用的快照
    pg_analyze_and_rewrite_fixedparams(...)         -- 阶段 2 + 3
    pg_plan_queries(...)                            -- 阶段 4
    PopActiveSnapshot()
    portal = CreatePortal("", true, true)           -- 未命名 portal
    PortalDefineQuery() → PortalStart()             -- 阶段 5 的准备
    PortalRun(portal, FETCH_ALL, ...)               -- 真正拉数据
    PortalDrop(portal, false)
```

三个容易漏掉的细节：

- **快照在分析/规划结束后就被弹掉**，执行时重新取。源码注释给的理由是：如果复用规划期的快照，那份快照是在给表加锁之前拿的，执行期会读到锁语义之外的旧版本，产生用户可见的异常。
- **多条语句共用一个隐式事务**（`use_implicit_block`），所以 `SELECT 1; SELECT 2;` 是一条消息、一个事务；中间的 `COMMIT` 才会切断。
- **扩展协议下规划发生在 Bind 而不是 Parse**：`exec_parse_message` 只做到“解析 + 分析 + 重写”并存进 `CachedPlanSource`（`CompleteCachedPlan`），`exec_bind_message` 里才调 `GetCachedPlan` 出计划、定义 portal，`exec_execute_message` 只负责 `PortalRun`。所以“prepare 只是登记语句、第一次 bind 才花钱”是字面意义上的事实。

## Stage 1: Raw Parsing

`src/backend/parser/` 下 `scan.l`（flex 词法）与 `gram.y`（bison 语法）编成 `scan.c` / `gram.c`，`raw_parser` 用 LALR(1) 文法把文本变成 `List *` of `RawStmt`：

```c
	raw_parsetree_list = raw_parser(query_string, RAW_PARSE_DEFAULT);

	if (log_parser_stats)
		ShowUsage("PARSER STATISTICS");
```

（节选自 `pg_parse_query`，省略了 DEBUG 自检分支。）

这一层只有**语法**信息，没有任何数据库元数据：

- `SELECT * FROM no_such_table` 在这里是合法的，报“表不存在”要等到阶段 2。
- 节点是 `SelectStmt` / `InsertStmt` / `UpdateStmt`…，列只是个字符串，函数只是个名字，没有 OID、没有类型。

解析必须与后续阶段分开，原因是事务状态：aborted 事务里不能再做任何需要访问表的动作，但 backend 必须能解析出 `COMMIT` / `ROLLBACK`。所以简单查询协议先只做原始解析，判断这条语句是不是事务退出语句。

## Stage 2: Parse Analysis

语义分析把“语法树”变成“查询树”。入口是 `parse_analyze_fixedparams`，它创建 `ParseState`、按节点类型分派到 `transformSelectStmt` / `transformInsertStmt` / `transformUpdateStmt` / `transformDeleteStmt`：

```c
List *
pg_analyze_and_rewrite_fixedparams(RawStmt *parsetree,
								   const char *query_string,
								   const Oid *paramTypes,
								   int numParams,
								   QueryEnvironment *queryEnv)
{
	Query	   *query;
	List	   *querytree_list;

	TRACE_POSTGRESQL_QUERY_REWRITE_START(query_string);

	/*
	 * (1) Perform parse analysis.
	 */
	if (log_parser_stats)
		ResetUsage();

	query = parse_analyze_fixedparams(parsetree, query_string, paramTypes, numParams,
									  queryEnv);

	if (log_parser_stats)
		ShowUsage("PARSE ANALYSIS STATISTICS");

	/*
	 * (2) Rewrite the queries, as necessary
	 */
	querytree_list = pg_rewrite_query(query);

	TRACE_POSTGRESQL_QUERY_REWRITE_DONE(query_string);

	return querytree_list;
}
```

分析阶段做的事，逐条对应“为什么这个错误现在报”：

- **名字解析**：`search_path` + `pg_class` 定位表 OID，`pg_attribute` 定位列，`pg_proc` 定位函数——都走 `syscache`，不直接扫系统表堆。
- **展开 `*`**：`targetList` 在这一步定型，列的顺序、`Var` 的 `varno`/`varattno`/类型都确定。
- **类型与权限**：常量定类型、隐式转换插入 `CoerceViaIO`/`RelabelType`，`aclchk` 查权限。
- **加锁**：可优化的语句在此对每张被引用的表加锁（`SELECT` 拿 `AccessShareLock`，DML 拿 `RowExclusiveLock` 等），并持有到事务结束。这就是“一个长事务里跑过一条 SELECT，之后 `ALTER TABLE` 会排队”的由来。
- **递归子查询**：子查询、CTE 各自变成子 `Query`，挂在父节点上。

产物 `Query` 是规划器唯一认识的输入：`rtable`（`RangeTblEntry` 列表）、`jointree`（连接结构）、`targetList`、`hasAggs` / `hasWindowFuncs` 这类“需要特殊处理”的标志位。Utility 语句（`CREATE` / `SET` / `VACUUM`…）不分析，直接被塞进一个 `commandType = CMD_UTILITY` 的空壳 `Query`。

## Stage 3: Rewrite

重写阶段回答一个问题：**用户写的表，真的是一张表吗？** 视图、`CREATE RULE`、行级安全策略都在这里被展开成显式查询。`pg_rewrite_query` 的分支很短：

```c
	if (query->commandType == CMD_UTILITY)
	{
		/* don't rewrite utilities, just dump 'em into result list */
		querytree_list = list_make1(query);
	}
	else
	{
		/* rewrite regular queries */
		querytree_list = QueryRewrite(query);
	}
```

（节选自 `pg_rewrite_query`。）

- **视图**：`RangeTblEntry` 从 `RTE_RELATION` 变成 `RTE_SUBQUERY`，视图定义（`_RETURN` 规则）变成子查询塞进 `rtable`。所以 `EXPLAIN` 里永远看不到视图名，只有展开后的表。
- **规则系统**：`CREATE RULE ... DO INSTEAD` 可以一条语句变多条，函数返回 `List *` 而不是单个 `Query`，就叫这个原因。
- **行级安全**：`ENABLE ROW LEVEL SECURITY` 的策略在这里追加成 `securityQuals`，与用户写的 `WHERE` 分开保存。
- **结果**：一条语句可能产出多条 `Query`，后续 `pg_plan_queries` 逐条规划、逐条执行。

## Stage 4: Planning

规划器是唯一“做决策”的部件。外层入口 `standard_planner` 只做三件大事——预处理、找最便宜的路径、把路径变成计划：

```c
	final_rel = fetch_upper_rel(root, UPPERREL_FINAL, NULL);
	best_path = get_cheapest_fractional_path(final_rel, tuple_fraction);

	top_plan = create_plan(root, best_path);
```

（节选自 `standard_planner`。）

### Paths versus Plans

这是读 `EXPLAIN` 最该先分清的一对概念：

- **Path**：一个候选方案，只描述“怎么访问、怎么连接、代价多少、输出怎么排序”，不含具体表达式与目标列。同一张表可以同时挂着 `SeqScan` 路径、若干 `IndexScan` 路径、`BitmapHeapScan` 路径。
- **Plan**：选中路径的落地形态，是带 `targetlist` / `qual` / 子节点的算子树，也是 `EXPLAIN` 打印的东西。

路径生成的骨架是：

```
query_planner
├── add_base_rels_to_query / build_base_rel_tlists
├── deconstruct_jointree                    -- 把 WHERE 拆成每张表自己的限制条件与连接条件
└── make_one_rel
    ├── set_base_rel_pathlists → set_rel_pathlist → set_plain_rel_pathlist
    │     （SeqScan + 每个可用索引一条 IndexPath；分区表再走 Append）
    ├── make_rel_from_joinlist → standard_join_search
    │     （动态规划逐层连接：2 表组合 → 3 表组合 …，每步 add_paths_to_joinrel）
    └── 最终得到 UPPERREL_FINAL 上的候选路径集合
```

`add_path` 是这些候选路径的唯一登记口：它把新路径与已有路径逐条比较，**只保留互不支配的**（代价更低的留下，被支配的丢掉，代价接近但排序不同则共存）。

<div style="text-align: center;">

![query-path-pool](./img/query-path-pool.svg)

</div>

<p style="text-align: center;">图 1. query-path-pool：Path 与 Plan 的分界。同一张表先挂在路径池里（左），add_path 逐条比较只留互不支配的（中），赢家才被 create_plan 变成带 targetlist 与 qual 的算子树（右）。读 EXPLAIN 先看选了哪条路径，再看估算与实际差多少。</p>

### Cost Model

代价是相对单位，锚点是 `seq_page_cost = 1.0`（一次顺序页读）。顺序扫描的三段式最直白：

```c
	/*
	 * disk costs
	 */
	disk_run_cost = spc_seq_page_cost * baserel->pages;

	/* CPU costs */
	get_restriction_qual_cost(root, baserel, param_info, &qpqual_cost);

	startup_cost += qpqual_cost.startup;
	cpu_per_tuple = cpu_tuple_cost + qpqual_cost.per_tuple;
	cpu_run_cost = cpu_per_tuple * baserel->tuples;
```

（节选自 `cost_seqscan`。）

- `total_cost = startup_cost + cpu_run_cost + disk_run_cost`，默认 `cpu_tuple_cost = 0.01`、`cpu_operator_cost = 0.0025`、`random_page_cost = 4.0`。
- **startup / total 的分离**是 `LIMIT` 能改变计划的原因：只要前几行，就只该看 `startup_cost`。
- 参数化路径（如 `Nested Loop` 内层 `Index Scan`）的代价乘 `loop_count`，所以“外层估算 20 行、实际 2 万行”会让内层代价整体低估几个数量级。

路径比较不是精确比较，而是**带模糊因子的支配判断**：

```c
	if (unlikely(path1->disabled_nodes != path2->disabled_nodes))
	{
		if (path1->disabled_nodes < path2->disabled_nodes)
			return COSTS_BETTER1;
		else
			return COSTS_BETTER2;
	}

	/*
	 * Check total cost first since it's more likely to be different; many
	 * paths have zero startup cost.
	 */
	if (path1->total_cost > path2->total_cost * fuzz_factor)
	{
```

（节选自 `compare_path_costs_fuzzily`。）

- `STD_FUZZ_FACTOR` 让 1% 以内的差距视为“同价”，避免统计噪声导致计划抖动；同价时再比 `pathkeys`（输出顺序）、`required_outer`（参数化依赖）、行数。
- PG 18 里 `enable_seqscan = off` 这类开关折成 `disabled_nodes` 计数，**优先于所有代价比较**：被禁用的算子只在没有别的选择时才用，不是“代价加一万”。

### Statistics Decide Everything

规划器对表的全部认知来自两处：表的物理规模和列的数据分布。

```c
	if (!inhparent)
		estimate_rel_size(relation, rel->attr_widths - rel->min_attr,
						  &rel->pages, &rel->tuples, &rel->allvisfrac);
```

（节选自 `get_relation_info`。）

- `pages` / `tuples` 来自 `pg_class.relpages` / `reltuples`，缺失时按文件大小和行宽**推算**——`reltuples = -1` 就是这个推算结果，不是错误。
- `allvisfrac` 是 VM 标记全可见的页比例，直接决定 `Index Only Scan` 划不划算（见 [Index](/docs/CS/DB/PostgreSQL/Index.md)）。
- 列的分布（MCV 列表、直方图、相关性、null 比例）来自 `pg_statistic`，由 `ANALYZE` 填充（采样预算、选择率公式与估算纠偏见 [Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)）；`clauselist_selectivity` 用它把 `status = 'PAID'` 折算成选择率。**没有统计就没有正确的 `rows`，也就没有正确的计划**——这是“同一个查询昨天还快、今天全表扫”的最常见原因。
- 索引本身的信息（有几个索引、几列、是否唯一、能否做 index-only）来自 `plancat` 对 `pg_index` / `pg_class` 的读取，同样是每张表一份 `IndexOptInfo`。

`tuple_fraction` 是规划器对“这条语句大概要取多少比例的行”的预判：普通语句是全部（`0.0`），游标按 `cursor_tuple_fraction`，`LIMIT` 会推出一个小分数。`get_cheapest_fractional_path` 据此偏向 `startup_cost` 低的路径——这就是 `LIMIT` 把 `Hash Join` 换成 `Nested Loop` 的机制来源。

## Stage 5: Execution

执行器把计划树变成 tuple 流。分三步：`ExecutorStart` 建状态树，`ExecutorRun` 拉数据，`ExecutorFinish` / `ExecutorEnd` 收尾；对外的门面是 Portal。

```
PortalRun                     -- 按 ChoosePortalStrategy 分派
└── PortalRunSelect
    ├── PushActiveSnapshot(queryDesc->snapshot)   -- 执行期快照在这里生效
    ├── ExecutorRun → standard_ExecutorRun → ExecutePlan
    └── PopActiveSnapshot()
```

`Plan` 树与 `PlanState` 树一一对应：`InitPlan` 递归调用 `ExecInitNode`，为每个算子建状态（打开表、准备 `TupleTableSlot`、编译表达式 `ExprState`）。

### Volcano Model

执行是自顶向下的“拉取”：每个算子实现 `Exec<Name>Node(PlanState *)`，返回一个 `TupleTableSlot` 或 NULL。`ExecutePlan` 的循环就是整个模型的全部：

```c
	for (;;)
	{
		/* Reset the per-output-tuple exprcontext */
		ResetPerTupleExprContext(estate);

		/*
		 * Execute the plan and obtain a tuple
		 */
		slot = ExecProcNode(planstate);

		/*
		 * if the tuple is null, then we assume there is nothing more to
		 * process so we just end the loop...
		 */
		if (TupIsNull(slot))
			break;
```

（节选自 `ExecutePlan`。）

`ExecProcNode` 本身是个内联函数，真正的分派是一次函数指针调用：

```c
static inline TupleTableSlot *
ExecProcNode(PlanState *node)
{
	if (node->chgParam != NULL) /* something changed? */
		ExecReScan(node);		/* let ReScan handle this */

	return node->ExecProcNode(node);
}
```

- **每行一次函数调用**：百万行的查询就是百万次间接跳转 + 每次 `ResetPerTupleExprContext`。这是表达式求值开销的物理来源。
- **`ExecReScan` 由 `chgParam` 触发**：参数化路径外层换一个参数值，内层 `Index Scan` 就重扫，`Nested Loop` 的“每行一次内层查找”就是靠这个实现的。
- **特化省掉分支**：PG 18 把 `SeqScan` 拆成有/无 `qual` 两个入口，无过滤条件的扫描直接走不带表达式求值的路径：

```c
TupleTableSlot *
ExecSeqScan(PlanState *pstate)
{
	SeqScanState *node = castNode(SeqScanState, pstate);

	Assert(pstate->state->es_epq_active == NULL);
	Assert(pstate->qual == NULL);
	Assert(pstate->ps_ProjInfo == NULL);

	return ExecScanExtended(&node->ss,
							(ExecScanAccessMtd) SeqNext,
							(ExecScanRecheckMtd) SeqRecheck,
							NULL,
							NULL,
							NULL);
}
```

再往下就出了执行器的边界：`SeqNext` → `table_scan_getnextslot` → 表访问方法（默认 `heapam`）→ Buffer Pool 取页。每取一行都要过可见性判定（`HeapTupleSatisfiesMVCC`，见 [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)）；每读一页要么命中 `shared_buffers`（`shared hit`），要么真读盘（`read`）。`EXPLAIN (ANALYZE, BUFFERS)` 的 `Buffers:` 行就是这条路径的计数器。

<div style="text-align: center;">

![query-volcano-pull](./img/query-volcano-pull.svg)

</div>

<p style="text-align: center;">图 2. query-volcano-pull：火山模型的一行生命周期。蓝色箭头是 slot 自底向上返回一行，红色虚线是 ExecProcNode 自顶向下的调用；每一行都要重置表达式上下文并付一次间接调用，Nested Loop 的内层“每行查一次”靠 chgParam 触发 ExecReScan，DML 则在最顶上多挂一个 ModifyTable。</p>

### Where DML Differs

写语句多一个 `ModifyTable` 顶层节点：它不自己扫表，而是拉子节点产出的 slot，再逐行写入。`ExecInsert` 里最关键的两句是“写堆”和“写索引”：

```c
		{
			/* insert the tuple normally */
			table_tuple_insert(resultRelationDesc, slot,
							   estate->es_output_cid,
							   0, NULL);

			/* insert index entries for tuple */
			if (resultRelInfo->ri_NumIndices > 0)
				recheckIndexes = ExecInsertIndexTuples(resultRelInfo,
													   slot, estate, false,
													   false, NULL, NIL,
													   false);
		}
```

（节选自 `ExecInsert`。）

- `table_tuple_insert` 落到 `heap_insert`：找空闲空间（FSM）、写页、写 WAL（`XLogInsert`，见 [WAL](/docs/CS/DB/PostgreSQL/WAL.md)）、必要时触发页分裂。
- `ExecInsertIndexTuples` 对每个索引调各自的访问方法，唯一索引在这里查冲突——`ON CONFLICT` 走的是 `table_tuple_insert_speculative` 加冲突后的 `ExecCheckIndexConstraints`。
- 所有写入行插入完成后，`ExecutorFinish` 才触发 AFTER 行触发器与延迟约束；`ExecutorEnd` 释放 `PlanState`、关闭表，`PortalDrop` 回收整个执行期的内存上下文。

### Parallel Query

并行是"规划期定形状、执行期才见分晓"的典型：规划器只往计划树里插 `Gather` / `Gather Merge`，真正派 worker 是 `ExecGather` 建 `ParallelContext`、开 DSM、给每个 worker 挂一条 `shm_mq` 队列时的事。

**并行度是"每大三倍加一个"。** 每个可并行的 baserel 由 `compute_parallel_worker` 决定切几份：

```c
			heap_parallel_threshold = Max(min_parallel_table_scan_size, 1);
			while (heap_pages >= (BlockNumber) (heap_parallel_threshold * 3))
			{
				heap_parallel_workers++;
				heap_parallel_threshold *= 3;
				if (heap_parallel_threshold > INT_MAX / 3)
					break;		/* avoid overflow */
			}
```

（节选自 `compute_parallel_worker`，`src/backend/optimizer/path/allpaths.c`。）

注意循环体里是 `heap_parallel_workers++` 而不是 `*= 3`：**表每变大三倍，worker 才加一个**。26688 页（约 209MB）的表实测：

| `min_parallel_table_scan_size` | 有效阈值 | Workers Planned | 为什么 |
| :--- | :--- | :--- | :--- |
| 8MB（默认） | 1024 页 | 3 | 26688 ≥ 1024×3，≥ 3072×3，< 9216×3 |
| 32MB | 4096 页 | 2 | 26688 ≥ 4096×3，< 12288×3 |
| 64MB | 8192 页 | 2 | 同上 |
| 1GB | 131072 页 | 无 `Gather` | `relpages < 阈值` 在函数开头直接 `return 0` |

`max_parallel_workers_per_gather`（默认 2）是另一道上限，所以"物理机 64 核、计划里只切 2 份"是默认配置的必然结果，不是没生效。

**三个代价旋钮决定"值得不值得"。** `parallel_setup_cost`（默认 1000，付一次 DSM 与 worker 启动）、`parallel_tuple_cost`（默认 0.1，**每个 tuple 过一次队列**的代价）、以及上面两个 `min_parallel_*_size`。由此分出两类查询的命运：

- 聚合、`LIMIT`、过滤后行数少的：tuple 传输少，并行稳赚。
- `SELECT * FROM big` 这种"扫全表返回全部行"的：每行都要经 `shm_mq` 复制一遍，`parallel_tuple_cost` 累积到抵掉省下的 IO，规划器直接选串行——不是不能并行，是不划算。

**Planned 与 Launched 是两件事。** 抽干 worker 池（`max_parallel_workers=0`）和关掉开关（`max_parallel_workers_per_gather=0`）得到的计划形状完全不同：

| 设置 | 计划形状 | 谁在干活 |
| :--- | :--- | :--- |
| 默认 | `Gather Merge` → `Partial HashAggregate` → `Parallel Seq Scan`，`Planned: 2` / `Launched: 2` | 两个 dynamic bgworker |
| `max_parallel_workers=0` | 同样的树，`Planned: 2` / `Launched: 0` | **leader 自己**：`Parallel Seq Scan` 的 `loops=1`、`actual rows` 是每 worker 的两倍 |
| `max_parallel_workers_per_gather=0` | 退化成 `Seq Scan` + `HashAggregate` | leader，串行 |

中间那一行是关键：计划**没有**被降级，只是 leader 把整份子计划自己跑了一遍，而代价估算仍按"切 2 份"给出（`37104.67`，串行等价是 `51688`）——所以"并行计划跑得比串行还慢"时，先看 `Workers Launched`。

**`PARALLEL UNSAFE` 是用户函数的默认值。** 这是线上并行"悄悄消失"的头号原因：

```sql
SELECT proname, proparallel FROM pg_proc WHERE proname IN ('abs', 'now', 'nextval');
--  abs     | s
--  now     | s
--  nextval | u
```

自建函数不写 `PARALLEL` 子句就是 `u`（unsafe）。实测同一个 200 万行聚合：

| 写法 | 计划 | 耗时 |
| :--- | :--- | :--- |
| `WHERE myabs(id) > 0`（默认 `proparallel='u'`） | `Seq Scan` + `HashAggregate`，无 `Gather` | 337 ms |
| 之后 `ALTER FUNCTION myabs(int) PARALLEL SAFE` | `Gather Merge` + `Parallel Seq Scan` | 118 ms |

不报错、不警告，只是回不到并行。

**`Gather` 没有 work stealing。** 每个 worker 一条独立队列，leader 从一条队列连续读到"必须阻塞"为止：

```c
		/*
		 * Advance nextreader pointer in round-robin fashion.  Note that we
		 * only reach this code if we weren't able to get a tuple from the
		 * current worker.  We used to advance the nextreader pointer after
		 * every tuple, but it turns out to be much more efficient to keep
		 * reading from the same queue until that would require blocking.
		 */
```

（节选自 `ExecGather`，`src/backend/executor/nodeGather.c`。）

所以并行查询的耗时由**最慢那个 worker** 决定，不是平均值。`Parallel Seq Scan` 按块把表切给各 worker，倾斜的数据（某段全是宽行、或只有某些块需要回表）会让一个 worker 拖住全部；`Gather Merge` 更明显，它还要等每个 worker 有序吐完。这是"并行反而更慢"最常见的成因，也是 `parallel_leader_participation` 之外唯一能解释"worker 都闲着、查询还在跑"的机制。

**写语句不并行。** `ModifyTable` 不是 parallel-aware 节点，partial path 只生成在 `CMD_SELECT` 的扫描侧。实测 `INSERT INTO t2 SELECT id FROM big WHERE k=5`：计划里没有 `Gather`，`Seq Scan` 单进程扫完 200 万行（172 ms），`Insert` 逐行写入。`CREATE TABLE AS` / `REFRESH MATERIALIZED VIEW` 是例外——它们是 SELECT 直接接 DestReceiver，没有 `ModifyTable`。

### JIT

JIT 看起来是执行期的事，决策点却在规划期，`standard_planner` 收尾时一次定死：

```c
	result->jitFlags = PGJIT_NONE;
	if (jit_enabled && jit_above_cost >= 0 &&
		top_plan->total_cost > jit_above_cost)
	{
		result->jitFlags |= PGJIT_PERFORM;

		/*
		 * Decide how much effort should be put into generating better code.
		 */
		if (jit_optimize_above_cost >= 0 &&
			top_plan->total_cost > jit_optimize_above_cost)
			result->jitFlags |= PGJIT_OPT3;
		if (jit_inline_above_cost >= 0 &&
			top_plan->total_cost > jit_inline_above_cost)
			result->jitFlags |= PGJIT_INLINE;
```

（节选自 `standard_planner`，`src/backend/optimizer/plan/planner.c`。）

`EXPLAIN` 的 `Options:` 行就是这三个 flag 的打印结果，因此**不执行也能预判**。三个阈值的默认值：`jit_above_cost=100000` 开户、`jit_inline_above_cost` / `jit_optimize_above_cost` 各 500000 才进一步内联与 O3。

**编的只有两样东西。** `Expressions` 把 `ExecInterpExpr` 的 `switch` 调度换成机器码；`Deforming` 把 tuple deform（按 `attlen/attalign` 从页里抠列）编掉。算子本身不编——仍然是每行一次 `ExecProcNode`，并行也一样。

**四段耗时的量级很反直觉。** 一条串行 hash join（代价约 210000，越过 100000 阈值）：

```text
 JIT:
   Functions: 13
   Options: Inlining false, Optimization false, Expressions true, Deforming true
   Timing: Generation 0.343 ms (Deform 0.119 ms), Inlining 0.000 ms, Optimization 0.294 ms, Emission 4.552 ms, Total 5.188 ms
 Execution Time: 354.346 ms
```

Generation（生成 LLVM IR）只要 0.343 ms，**Emission（把 IR 落成机器码）4.552 ms，是前者的 13 倍**。同一查询 `jit=off` 是 376.855 ms，JIT 净赚约 22 ms、6%。注意 `Options: Optimization false` 与 `Optimization 0.294 ms` 并存：基础 opt pass 总会跑，`PGJIT_OPT3` 才是"多跑几轮"的开关。

**编译时间算在 `Execution Time` 里**：`Total 5.188 ms` 是 `Execution Time` 的一部分，不是额外项。所以"开了 JIT 更慢"几乎都是编译开销砸在短查询上：

| 场景（同一 1000 行 `count(*)`） | 耗时 |
| :--- | :--- |
| `jit=off` | 0.308 ms |
| `jit_above_cost=0`，同会话第二次 | 1.469 ms（其中 JIT 1.272 ms） |
| `jit_above_cost=0`，首次执行 | 22.093 ms |

稳态慢 4.8 倍、首次慢 70 倍。阈值就是为此存在的——但阈值本身也是陷阱：**比的是代价，不是毫秒**。上面那条 200 ms 级的并行 join 总代价约 70000，**不到 100000，JIT 从不触发**；把并行关掉把代价抬到 210000，`JIT:` 段才出现。判断"该不该开"要看 `EXPLAIN` 的 `cost`，不是 `pg_stat_statements` 的 `mean_exec_time`。

**还得真装上。** `jit=on` 与"JIT 生效"是两件事：编译期要 `--with-llvm`，运行期要能加载 provider 动态库（Debian/Ubuntu 下 `postgresql-18` 与 `postgresql-18-llvmjit` 是两个包）。缺 provider 时 `jit=on` 静默无效，`EXPLAIN` 里干脆没有 `JIT:` 段，也没有任何警告——"容器里明明开了 JIT 却看不到效果"多半是这里。`SHOW jit_provider` 返回 `llvmjit` 才算配好。

### Statements Outside the Row Pipeline

有三类语句看起来不像 `SELECT`，但要么复用同一条链路，要么刻意绕过其中几段。分清楚它们在哪一段分叉，能解释很多"同样的数据，为什么这个入口快十倍"的问题。

**游标：把一次执行拉长成多次调用。** `DECLARE` 不执行任何东西，只建一个 portal 存下 `PlannedStmt`；`FETCH` 才真正推进执行器，而且执行器状态跨语句存活：

```c
/* src/backend/commands/portalcmds.c（节选） */
	/* get the portal from the portal name */
	portal = GetPortalByName(stmt->portalname);
	if (!PortalIsValid(portal))
	{
		ereport(ERROR,
				(errcode(ERRCODE_UNDEFINED_CURSOR),
				 errmsg("cursor \"%s\" does not exist", stmt->portalname)));
		return;					/* keep compiler happy */
	}

	/* Adjust dest if needed.  MOVE wants destination DestNone */
	if (stmt->ismove)
		dest = None_Receiver;

	/* Do it */
	nprocessed = PortalRunFetch(portal,
								stmt->direction,
								stmt->howMany,
								dest);
```

这带来两个真实后果：一是**事务必须一直开着**，快照与锁都不释放，长游标等于长事务；二是 `WITH HOLD` 游标在提交时会被整体物化——`PersistHoldablePortal` 把执行器跑到结束，结果塞进 tuplestore：

```c
/*
 * PersistHoldablePortal
 *
 * Prepare the specified Portal for access outside of the current
 * transaction. When this function returns, all future accesses to the
 * portal must be done via the Tuplestore (not by invoking the
 * executor).
 */
```

所以 `WITH HOLD` 的"还能继续读"的代价是：结果集（可能上百万行）在提交时写满临时文件，而且那一刻的写放大发生在 commit 路径上。

**COPY：两个方向根本不是一条路。**

| 方向 | 是否经过规划器 | 执行入口 | 关键行为 |
| :--- | :--- | :--- | :--- |
| `COPY tbl FROM` | **否** | `CopyFrom`（`commands/copyfrom.c`） | 直接批量插堆，不经 `ModifyTable` 节点 |
| `COPY (SELECT ...) TO` | 是 | `DoCopyTo`（`commands/copyto.c`） | 正常规划，从 `PlanState` 拉 tuple |

`COPY FROM` 快的原因不是"特殊优化"，而是它跳过了整条流水线：不解析、不规划、不建 `PlanState`，直接把输入流转成元组批量写入。批量写能不能开，取决于一堆前置条件：

```c
/* src/backend/commands/copyfrom.c（节选） */
	else if (cstate->volatile_defexprs)
	{
		/*
		 * Can't support multi-inserts if there are any volatile default
		 * expressions in the table.  Similarly to the trigger case above,
		 * such expressions may query the table we're inserting into.
		 *
		 * Note: It does not matter if any partitions have any volatile
		 * default expressions as we use the defaults from the target of the
		 * COPY command.
		 */
		insertMethod = CIM_SINGLE;
	}
```

只要表上有 BEFORE/INSTEAD OF 触发器、有易变的默认表达式、或目标是没开批处理的 FDW，`insertMethod` 就退化成 `CIM_SINGLE`，`COPY` 立刻掉到逐行插入的速度。这解释了"同一份文件，在测试库飞快、在有触发器的生产库慢十倍"的经典差异。

**MERGE：没有独立节点，寄生在 ModifyTable 里。** `src/backend/executor/` 下并不存在 `nodeMerge.c`，MERGE 的执行逻辑在 `nodeModifyTable.c`：

```c
/* src/backend/executor/nodeModifyTable.c（节选） */
ExecMerge(ModifyTableContext *context, ResultRelInfo *resultRelInfo,
		  ItemPointer tupleid, HeapTuple oldtuple, bool canSetTag)
{
	TupleTableSlot *rslot = NULL;
	bool		matched;
```

它把"匹配/不匹配"的判定与动作选择放在 `ExecMergeMatched` / `ExecMergeNotMatched` 里逐行做，而 `WHEN NOT MATCHED BY SOURCE` 这类分支需要反向扫目标表，因此 MERGE 的代价模型比等价的 `INSERT ... ON CONFLICT` + `UPDATE` 复杂得多；并发冲突走 `EvalPlanQual` 重检，和普通 UPDATE 一致。

**Utility 语句是另一条分支。** `CREATE`、`ALTER`、`VACUUM`、`SET` 不走规划器，从 `ProcessUtility` 直接进各命令实现，但它们和 DML 共享事务与 WAL——所以 DDL 也会阻塞、也会回滚、也会写日志。

## Prepared Statements and Plan Cache

同一份 SQL 反复执行时，PG 缓存的是**查询树加计划**，不是文本。计划选择逻辑在 `choose_custom_plan`：

- 没有参数、或规划本身是空操作（纯 utility）→ 直接用通用计划。
- 有参数时，**前 5 次一律按具体参数值规划**（custom plan），把规划耗时与真实执行代价一起累计。
- 第 6 次起比较：`generic_cost < 平均 custom 代价` 就用通用计划，否则继续逐次规划。
- `plan_cache_mode = force_generic_plan | force_custom_plan` 可以强制压过上面的判断。

这解释了一类经典故障：参数化查询稳定跑几次后突然变慢——通用计划不感知参数分布，一旦某个参数值命中“极少数行”或“几乎所有行”的极端情形，通用计划就是错的。对策不是关掉缓存，而是让统计足够细（提高 `default_statistics_target`、按需 `CREATE STATISTICS`），或对关键查询强制 custom。

## Walkthrough: One Query End to End

实测数据集（`postgres:18` 容器，单机）：

```sql
CREATE TABLE customers(id int primary key, name text, city text);
CREATE TABLE orders(id int primary key, customer_id int, status text,
                    amount numeric(10,2), created_at timestamptz);
CREATE INDEX idx_orders_status_created ON orders(status, created_at);

-- 5,000 customers / 200,000 orders；status 三值不等（PAID 25% / NEW 50% / CANCEL 25%），created_at 散布在近 180 天
VACUUM ANALYZE customers;
VACUUM ANALYZE orders;
```

查询：

```sql
SELECT o.id, o.amount, c.name
  FROM orders o
  JOIN customers c ON c.id = o.customer_id
 WHERE o.status = 'PAID'
   AND o.created_at >= now() - interval '7 days'
 ORDER BY o.created_at DESC
 LIMIT 20;
```

五个阶段各自产出了什么：

| 阶段 | 产物 | 这条语句的具体形状 |
| :--- | :--- | :--- |
| 解析 | `SelectStmt` | 两个 `RangeVar`、一个 `JoinExpr`、两个 `A_Expr`、`sortClause` + `limitCount` |
| 分析 | `Query` | `rtable` 两项（orders / customers），`jointree` 带内连接，`targetList` 三列，`limitCount` 已转成表达式 |
| 重写 | 一个 `Query` | 无视图无规则，原样返回（列表长度 1） |
| 规划 | `PlannedStmt` | 估算 `status='PAID'` 约 25%、7 天内约 4%，合计约 2,003 行；`LIMIT 20` 推出极小的 `tuple_fraction` |
| 执行 | tuple 流 | 只要 20 行，但要不要排序取决于计划：走索引序就不用排 |

实测计划（`EXPLAIN (ANALYZE, BUFFERS)` 原文）：

```text
 Limit  (cost=0.72..52.36 rows=20 width=26) (actual time=0.345..1.667 rows=20.00 loops=1)
   Buffers: shared hit=80 read=3
   ->  Nested Loop  (cost=0.72..5173.03 rows=2003 width=26) (actual time=0.345..1.647 rows=20.00 loops=1)
         Buffers: shared hit=80 read=3
         ->  Index Scan Backward using idx_orders_status_created on orders o  (cost=0.42..4466.95 rows=2003 width=22) (actual time=0.244..1.263 rows=20.00 loops=1)
               Index Cond: ((status = 'PAID'::text) AND (created_at >= (now() - '7 days'::interval)))
               Index Searches: 1
               Buffers: shared hit=20 read=3
         ->  Memoize  (cost=0.29..0.41 rows=1 width=12) (actual time=0.018..0.018 rows=1.00 loops=20)
               Cache Key: o.customer_id
               Cache Mode: logical
               Hits: 0  Misses: 20  Evictions: 0  Overflows: 0  Memory Usage: 3kB
               Buffers: shared hit=60
               ->  Index Scan using customers_pkey on customers c  (cost=0.28..0.40 rows=1 width=12) (actual time=0.016..0.016 rows=1.00 loops=20)
                     Index Cond: (id = o.customer_id)
                     Index Searches: 20
                     Buffers: shared hit=60
 Planning:
   Buffers: shared hit=252 read=3
 Planning Time: 2.102 ms
 Execution Time: 1.731 ms
```

怎么读这份计划：

- **`Limit` 只拉 20 次**，所以下层 `actual rows` 全是 20.00，而估算 `rows=2003` 是“满足条件的全部行数”——两者不矛盾，`actual` 是本次被拉取的行数，`rows` 是规划器的估算。
- **`Index Scan Backward`** 是 `ORDER BY created_at DESC` 被索引顺序吃掉的证据：`(status, created_at)` 复合索引在 `status` 等值后天然按 `created_at` 有序，倒着扫即可，**不需要 Sort 节点**。这是数量级差异的来源——`LIMIT 20` 只要读 20 个索引项。
- **`Memoize`** 缓存内层按 `customer_id` 查找的结果（`Cache Mode: logical`），20 次查找 20 次 miss 是因为示例里顾客都不重复；真实业务里热门顾客会命中。
- **`Buffers: shared hit=80 read=3`** 是“索引 + 堆 + 索引”的真实页访问量；`read` 那 3 页是首次读盘。
- **`Index Searches`** 是 PG 18 新增的 EXPLAIN 字段，直接给索引查找次数（外层 1 次、内层 20 次）。
- **`Planning Time` 只含规划器**，解析/分析/重写不在里面；这条 20 行结果的查询，规划（2.1 ms）比执行（1.7 ms）还贵——短查询里规划开销常常是大头。

把 `LIMIT 20` 去掉，同一条 SQL 的计划立刻换路：

```text
 Sort  (cost=1901.56..1906.56 rows=2003 width=26)
   Sort Key: o.created_at DESC
   ->  Hash Join  (cost=197.46..1791.71 rows=2003 width=26)
         Hash Cond: (o.customer_id = c.id)
         ->  Bitmap Heap Scan on orders o  (cost=52.96..1641.95 rows=2003 width=22)
               Recheck Cond: ((status = 'PAID'::text) AND (created_at >= (now() - '7 days'::interval)))
               ->  Bitmap Index Scan on idx_orders_status_created  (cost=0.00..52.46 rows=2003 width=0)
                     Index Cond: ((status = 'PAID'::text) AND (created_at >= (now() - '7 days'::interval)))
         ->  Hash  (cost=82.00..82.00 rows=5000 width=12)
               ->  Seq Scan on customers c  (cost=0.00..82.00 rows=5000 width=12)
```

同一个 `Query`、同一个规划器，输出需求从“前 20 行”变成“全部 2 千行”之后：索引序不再够用（要倒序输出全部行），代价模型改用 `Bitmap Index Scan` 一次捞完再 `Hash Join`、最后 `Sort`。**`total_cost` 从 52.36 涨到 1906.56，而 `startup_cost` 从 0.72 涨到 1901.56**——正是 startup/total 的分离让规划器在 `LIMIT` 存在时选了那条“总量更贵、起步更快”的路。

## Observing the Pipeline

| 手段 | 看什么 | 注意 |
| :--- | :--- | :--- |
| `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` | 计划形状、估算 vs 实际行数、页访问 | `ANALYZE` 会真执行，写语句要包事务回滚 |
| `auto_explain` | 线上慢查询的自动计划捕获 | `log_analyze` 让每条慢查询都带真实耗时，`sample_rate` 控采样，避免日志爆炸 |
| `debug_print_parse` / `debug_print_rewritten` / `debug_print_plan` | 阶段产物本身（`nodeToString` 格式） | 会话级开关，输出进日志；这是唯一能直接看 `Query` 树的手段 |
| `pg_stat_statements` | 归一化后的 SQL 级耗时、`queryId` | 同一 SQL 文本的不同计划会归到同一个 `queryId`，要按计划区分得自己记录 `EXPLAIN` |
| `pg_stat_activity` | `wait_event` 定位卡在 IO / 锁 / 客户端 | 能区分“执行慢”和“等锁” |
| GDB 断点 | `exec_simple_query` / `standard_planner` / `ExecProcNode` | 单用户模式调试最省事，见 [Source Map](/docs/CS/DB/PostgreSQL/PostgreSQL.md?id=source-map) |

复现示例数据的做法：把上面的建表与 `VACUUM ANALYZE` 跑一遍，再 `SET debug_print_plan = on` 执行查询，日志里就能看到与 `EXPLAIN` 同源的 `Plan` 树文本——`EXPLAIN` 只是把这棵树格式化输出。

## Counterintuitive Points

- **解析阶段就加锁、就可能报“拒绝访问/不存在”**：`SELECT` 的 `AccessShareLock` 在分析时就拿了，长事务 + DDL 的阻塞从这里开始，不是执行时。
- **规划期与执行期用不同的快照**：规划用分析时取的那份快照，执行前弹掉、重新取一次；所以“估算依据的可见行集合”与“执行时实际看到的版本”可以不一致——这是设计，不是 bug。
- **`LIMIT` 改的是计划，不只是少取行**：`tuple_fraction` 让规划器偏向 `startup_cost` 低的路，`Nested Loop` + 索引序常常因此胜出。
- **有索引 ≠ 用索引**：用不用由统计信息与代价决定；`Index Only Scan` 还额外要求 VM 里标记全可见，否则照样回表。
- **`cost` 不是毫秒**：它是相对单位，只能横向比较；唯一能用绝对值解释的是 `seq_page_cost = 1.0` 这个锚点。
- **`actual rows` 不是“真实行数”**：它是本次被上层拉取的行数，`LIMIT`、`Nested Loop`、`Merge Join` 都只拉一部分。
- **每行一次函数调用是固定成本**：百万行查询的主要开销是表达式求值与页访问，JIT 只在 `jit_above_cost` 之上才介入。
- **表再大也不会自动多切几份**：worker 数是"每大三倍加一个"的加法，且被 `max_parallel_workers_per_gather`（默认 2）封顶。
- **`Workers Planned` 不是承诺**：worker 池被占满时 `Launched: 0`，leader 照并行计划自己跑完，代价估算却仍按多 worker 计。
- **一个没写 `PARALLEL SAFE` 的自建函数就能让整条查询回单进程**：默认 `proparallel='u'`，不报错、不警告。
- **JIT 的编译时间算在 `Execution Time` 里**：`JIT: Timing` 的 `Total` 是 execution 的一部分，短查询上 JIT 是纯亏损。
- **`jit_above_cost` 比的是代价不是毫秒**：一条 200 ms 的并行查询总代价可能只有 70000，永远不会触发 JIT。
- **通用计划会“学会”一条错误的计划**：前 5 次 custom plan 之后切通用，参数分布一变就可能长期劣化，`pg_prepared_statements` 与 `EXPLAIN EXECUTE` 是排查入口。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [SQLite Query_Planner](/docs/CS/DB/SQLite/Query_Planner.md)

## References

1. [PostgreSQL 官方文档: Overview of PostgreSQL Internals](https://www.postgresql.org/docs/18/overview.html)
2. [PostgreSQL 官方文档: Planner/Optimizer](https://www.postgresql.org/docs/18/planner-optimizer.html)
3. [PostgreSQL 官方文档: Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)
4. [PostgreSQL 官方文档: Row Estimation Examples](https://www.postgresql.org/docs/18/row-estimation-examples.html)
5. [PostgreSQL 官方文档: Parallel Query](https://www.postgresql.org/docs/18/parallel-query.html)
6. [PostgreSQL 官方文档: Just-in-Time Compilation](https://www.postgresql.org/docs/18/jit.html)
5. [PostgreSQL 源码（REL_18_STABLE）](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;hb=REL_18_STABLE)
