## Introduction

声明式分区（PG 10 起）把一张大表按 range/list/hash 切成子表，由规划器做剪枝。语法五分钟能学完，真正决定它能不能上线的是五个机制层面的问题：**一行数据怎么找到自己的分区**、**分区边界存在哪**、**剪枝在规划期和执行期各做一次是什么意思**、**`ATTACH` 除了拿锁还悄悄做了什么**、**分区数涨上去后规划器要付多少**。

本文按这条顺序展开。锁级别与耗时全部实测（`postgres:18` / 18.6）。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（`REL_18_STABLE`，实测镜像 18.6） |
| 实测环境 | `docker run postgres:18`，8 / 64 分区两组 |
| 核实日期 | 2026-12-23 |

## Partition Types

| 类型 | 路由规则 | 典型场景 | 注意 |
| :--- | :--- | :--- | :--- |
| range | 按范围 | 日志、订单按月 | 边界是 `[FROM, TO)`，右开 |
| list | 按离散值 | 多租户按 tenant_id | 值必须显式列出，不在列表内插不进去 |
| hash | 按键哈希取模 | 均匀分布、无自然范围 | `MODULUS`/`REMAINDER` 建好后改动代价大；**不能有 DEFAULT 分区** |

```sql
-- range 分区
CREATE TABLE orders (id bigint, created_at date, amount numeric)
  PARTITION BY RANGE (created_at);
CREATE TABLE orders_2026_01 PARTITION OF orders
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

-- list 分区
CREATE TABLE events (id bigint, region text)
  PARTITION BY LIST (region);
CREATE TABLE events_east PARTITION OF events FOR VALUES IN ('east', 'north');

-- hash 分区
CREATE TABLE metrics (id bigint, payload jsonb)
  PARTITION BY HASH (id);
CREATE TABLE metrics_p0 PARTITION OF metrics FOR VALUES WITH (MODULUS 4, REMAINDER 0);
```

range 与 list 可以挂一个兜底分区，hash 不行：

```sql
CREATE TABLE orders_default PARTITION OF orders DEFAULT;
```

```text
CREATE TABLE h_def PARTITION OF h DEFAULT;
ERROR:  a hash-partitioned table may not have a default partition
```

原因在路由代码里——hash 分区的路由是"哈希值取模直接索引"，模数与余数已经把空间**完全划分**，不存在"落不进任何分区"的行，自然也不需要兜底；源码里那句话写得很直白：`HASH partitions can't have a DEFAULT partition`。

range/list 则有真空地带：range 的 **NULL 不属于任何区间**，list 里没列出的值也不属于任何分区。两者的 NULL 都归 DEFAULT 分区，源码注释是 `NULLs belong in the DEFAULT partition`。

没有 DEFAULT 又没有匹配分区时，`INSERT` 直接失败：

```text
ERROR:  no partition of relation "orders" found for row
DETAIL:  Partition key of the failing row contains (created_at) = (2026-03-01).
```

DEFAULT 分区的代价在下一节展开：`ATTACH` 新分区时它也要被检查（里面不能有属于新分区范围的行）。drop 掉 DEFAULT 再 `ATTACH` 是最快的路径。

## How a Row Finds Its Partition

分区的"路由"不是元数据查找，是**执行器里一段按元组求值的代码**。`INSERT` 的 `ModifyTable` 节点持有一个 `PartitionTupleRouting`，里面是一串 `PartitionDispatch`（每层一个，支持多级分区）：

```c
	PartitionDispatch *pd = proute->partition_dispatch_info;
	...
	/* start with the root partitioned table */
	dispatch = pd[0];
	while (dispatch != NULL)
	{
		...
		FormPartitionKeyDatum(dispatch, slot, estate, values, isnull);

		/*
		 * If this partitioned table has no partitions or no partition for
		 * these values, error out.
		 */
		if (partdesc->nparts == 0 ||
			(partidx = get_partition_for_tuple(dispatch, values, isnull)) < 0)
		{
			...
			ereport(ERROR,
					(errcode(ERRCODE_CHECK_VIOLATION),
					 errmsg("no partition of relation \"%s\" found for row",
```

循环逐层下降，每层调 `get_partition_for_tuple` 求一个下标，`partdesc->is_leaf[partidx]` 为真时落到叶子。上面那条报错就是 `partidx < 0` 的分支。

三种策略在同一个 `switch` 里，代价完全不同。**hash 最便宜**，源码注释直接写 `hash partitioning is too cheap to bother caching`：

```c
		case PARTITION_STRATEGY_HASH:
			{
				uint64		rowHash;

				/* hash partitioning is too cheap to bother caching */
				rowHash = compute_partition_hash_value(key->partnatts,
													   key->partsupfunc,
													   key->partcollation,
													   values, isnull);

				return boundinfo->indexes[rowHash % boundinfo->nindexes];
			}
```

哈希值由每个分区键列的**类型专属哈希函数**算，再 `hash_combine64` 合成 64 位；NULL 不被哈希（`Nulls are just ignored`），空值因此永远落同一个模位。最后一步 `% nindexes` 是一次取模——这就是"hash 分区总量固定、扩分区要重新分布"的根。

**range / list 是二分查找**，而且带一个启发式缓存：连续 16 次命中同一个分区后，改成"先验证是不是还在上次那个分区，不是再二分"。

```c
/*
 * The number of times the same partition must be found in a row before we
 * switch from a binary search for the given values to just checking if the
 * values belong to the last found partition.  This must be above 0.
 */
#define PARTITION_CACHED_FIND_THRESHOLD			16
```

这条启发式是给**按当前时间写入**的时序表准备的：partition key 是 `now()`，连续插入几乎总落在同一个（或相邻的）月份分区，二分就被完全跳过。

路由成本实测（单事务内循环插入 20 万行，排除提交开销）：

| 表 | 耗时 | 每行 |
| :--- | :--- | :--- |
| 单表（无分区） | 443.710 ms | 2.22 µs |
| 8 分区 | 537.780 ms | 2.69 µs |
| 64 分区 | 571.424 ms | 2.86 µs |

路由本身每行不到 1 µs，即使 64 个分区也只是二分多两三层。**"分区表写得慢"通常不是路由的锅**——多出来的那点开销在真实负载里会被 fsync 与索引维护淹没（在 4 并发、每次提交都刷盘的 pgbench 里，单表 1588–2146 tps、8 分区 1536–1935 tps、64 分区 1434–2024 tps，差异完全落在噪声内）。

<div style="text-align: center;">

![partition-routing-dispatch](./img/partition-routing-dispatch.svg)

</div>

<p style="text-align: center;">图 1. partition-routing-dispatch：一行怎么找到分区。ModifyTable 持有 PartitionTupleRouting，逐层 dispatch 求 partidx，非叶子继续下探、叶子就落；下面三张卡分别是 hash 的一次取模、range 与 list 的二分加十六次命中启发式、以及 DEFAULT 与 NULL 的归属；底栏是 2.22 到 2.86 微秒每行的实测。</p>

## Partition Bounds Are Metadata, Not CHECKs

老式表继承靠 `CHECK` 约束 + `constraint_exclusion` 做"排除"，声明式分区把边界搬进了 catalog：

```text
relname    | relispartition | relpartbound
o_2026_01  | t              | {PARTITIONBOUNDSPEC :strategy r :is_default false :modulus 0 :remainder 0
                              :listdatums <> :lowerdatums ({PARTITIONRANGEDATUM :kind 0 :value {CONST ...}})
                              :upperdatums (...)}
```

`pg_class.relpartbound` 是 `pg_node_tree`，把 `PartitionBoundSpec`（策略、是否 default、模数/余数、上下界）整棵表达式树编码进去。三个直接后果：

- **分区约束不占用 `pg_constraint`**，`\d` 里看不到 `CHECK`，也不参与约束排除那套逻辑。
- **判定的权威是 `relpartbound`**，`ATTACH` 时拿它去校验"子表里有没有越界行"，而不是找一条等价的 `CHECK`。
- 但也因为它是元数据，**没有一条 `CHECK` 能"骗过"它**——除非那条 `CHECK` 的逻辑蕴含分区边界，`ATTACH` 才会跳过扫描（下一节）。

`pg_partition_tree()` 是这条元数据链的现成视角：

```sql
SELECT * FROM pg_partition_tree('o');
```

```text
 relid      | parentrelid | isleaf | level
 o          |             | f      |     0
 o_2026_01  | o           | t      |     1
 o_2026_02  | o           | t      |     1
```

顺带一条容易被误传的能力：**PG 18 没有 `ALTER TABLE ... SPLIT PARTITION` / `MERGE PARTITIONS`**（实测在两个版本语法上都直接报 `syntax error at or near "SPLIT"`）。拆分现有分区只能"建新分区表 → 搬数据 → `ATTACH` → `DETACH` 老分区"，合并则更麻烦。分区粒度一旦按天定下，改回按月要付一次全量搬运。

## Partition Pruning

剪枝在**两个时机**各做一次，证据形态不同：

| 时机 | 谁的活 | 证据 |
| :--- | :--- | :--- |
| 规划期 | `prune_partitions` / `get_matching_partitions` | 计划里根本看不到被排除的分区 |
| 执行期 | `ExecFindMatchingSubPlans`（`Append` 首趟） | `Subplans Removed: N` |

规划期的剪枝被表达成一组 `pruning_steps`：每个 `op` 步骤对某个分区键求一次"边界比较"，再做 `combine`（AND/OR）合并。没有步骤时"全部分区都匹配"：

```c
	/* If there are no pruning steps then all partitions match. */
	if (num_steps == 0)
	{
		Assert(context->nparts > 0);
		return bms_add_range(NULL, 0, context->nparts - 1);
	}
```

执行期剪枝是为**通用计划**准备的。`WHERE d = $1` 被缓存的通用计划无法在规划时知道 `$1`，计划里保留全部子计划，等实际参数到了再裁：

```text
 Finalize Aggregate
   ->  Partial Aggregate
         ->  Parallel Append
               Subplans Removed: 63
               ->  Parallel Seq Scan on p64_10 p64_1
```

64 分区、`plan_cache_mode = force_generic_plan`：规划时 64 个子计划全在，执行首趟裁掉 63 个，只扫 1 个。**"通用计划会不会导致全分区扫描"——不会，剪枝在运行期照样发生。**

两种时机的代价差得很远（64 分区实测）：

| 查询 | 规划时间 | 执行时间 | 说明 |
| :--- | :--- | :--- | :--- |
| `WHERE d = '2026-03-15'`（常量） | 0.289 ms | 0.356 ms | 规划期剪到 1 个分区 |
| 同上但走通用计划 | **12.873 ms** | 31.902 ms | 64 个子计划全建一遍再裁 |
| `WHERE v = 42`（非分区键） | 0.524 ms | 11.042 ms | 无法剪枝，64 个都要扫 |

通用计划的 12.873 ms 是"参数化剪枝"的真实价码：省下了每次重新规划，但每次执行前要为 64 个分区重建剪枝状态。分区数上千时，这条路径会变成主要开销。

剪枝失效的四种常见写法：

| 写法 | 能否剪枝 | 原因 |
| :--- | :--- | :--- |
| `WHERE d = '2026-02-15'` | 能（静态） | 常量直接对分区边界求值 |
| `WHERE d >= $1 AND d < $2` | 能（动态） | 运行期求值，但要付 `Subplans Removed` 的代价 |
| `WHERE date_trunc('month', d) = '2026-02-01'` | **不能** | 分区键被函数包住，边界不可比 |
| `WHERE d::text LIKE '2026-02%'` | **不能** | 同上，且多了类型转换 |

`enable_partition_pruning = off` 可以关掉剪枝做对照实验，线上不要关。

<div style="text-align: center;">

![partition-pruning-two-times](./img/partition-pruning-two-times.svg)

</div>

<p style="text-align: center;">图 2. partition-pruning-two-times：剪枝的两个时机。左边常量条件在规划期就被裁到 1 个子计划，计划里看不到被排除的分区；右边通用计划把 64 个子计划全建出来，等 Append 首趟再裁 63 个，代价是十二毫秒级规划时间。下面四行对照能剪与不能剪的写法，关键只看分区键有没有被函数或类型转换包住。</p>

## Indexes on Partitioned Tables

- **父表上建的索引不是"一个全局索引"，而是每个分区各一份**（`pg_index` 里每个分区一行）。`CREATE INDEX ON ONLY parent` 不级联，会留下 `indisvalid = false` 的父索引。
- **唯一约束/主键必须包含分区键**，因为唯一性检查由每个分区自己的 B-Tree 完成，跨分区无法保证。按 `created_at` 分区的表，主键只能是 `(id, created_at)`——按 `id` 单列查会退化成"扫所有分区"。
- **PG 没有全局索引**。要"按非分区键唯一"，只能靠应用侧或额外的映射表；`ON CONFLICT` 在分区表上也只保证分区内的幂等。
- 每个分区的索引可以独立 `REINDEX` / `DROP` / 改 `fillfactor`，这是分区相对单表最大的运维优势（见 [Index](/docs/CS/DB/PostgreSQL/Index.md)）。

## Attaching and Detaching Partitions

这是分区表最容易出事的地方：**锁级别不同，线上表现天差地别**（在另一个会话里查 `pg_locks`）：

| 操作 | 父表锁 | 子表锁 | 阻塞读写 | 实测片段 |
| :--- | :--- | :--- | :--- | :--- |
| `ATTACH PARTITION` | `ShareUpdateExclusiveLock` | `AccessExclusiveLock` | 否 | `p=ShareUpdateExclusive` `p_g=AccessExclusive` |
| `DETACH PARTITION` | `AccessExclusiveLock` | `AccessExclusiveLock` | **是** | `p=AccessExclusive` `p_g=AccessExclusive` |
| `DETACH PARTITION CONCURRENTLY` | `ShareUpdateExclusiveLock` | `ShareUpdateExclusiveLock`（短窗口 `AccessExclusive`） | 否 | `p=ShareUpdateExclusive` `p_e=ShareUpdateExclusive` |

`ATTACH` 拿父表的 `ShareUpdateExclusive` 与 `SELECT`/`INSERT`/`UPDATE`/`DELETE` 都兼容，所以"不阻塞业务"。但它**与其它 DDL、`VACUUM`、`ANALYZE` 冲突**——"ATTACH 不锁表"只对 DML 成立。

### ATTACH Is Three Operations in One

`ATTACH` 远不止"改一条 `pg_inherits`"。它在同一条语句里做三件事，每件都可能失败或变慢。

**第一件：NOT NULL 的一致性检查。** 父表上有主键时列必须 `NOT NULL`，子表也必须已经是 `NOT NULL`，否则直接拒绝：

```text
ALTER TABLE fk ATTACH PARTITION fk_01 FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
ERROR:  column "id" in child table "fk_01" must be marked NOT NULL
```

这条报错来自 `ATExecAttachPartition` 里逐列比对父表上的 `NOT NULL` 约束，`CREATE TABLE child (LIKE parent INCLUDING ...)` 漏了 `NOT NULL` 是最常见来源。

**第二件：校验扫描。** 它要确认被挂载的表里没有越界行，默认全表扫一遍。200 万行实测：

| 做法 | `ATTACH` 耗时 |
| :--- | :--- |
| 直接 `ATTACH`（全表校验） | 222.593 ms |
| 先 `ADD CONSTRAINT ... CHECK (...) NOT VALID` + `VALIDATE CONSTRAINT`，再 `ATTACH` | **82.961 ms** |

省下的就是那次扫描。`VALIDATE CONSTRAINT` 自己也要扫一遍，但它持 `ShareUpdateExclusive`、可以提前在低峰做，而且**只要存在一条蕴含分区约束的已校验 `CHECK`，`ATTACH` 就跳过扫描**。标准动作：

```sql
-- 1) 在独立表上加 CHECK，先不校验（瞬时）
ALTER TABLE orders_2026_02 ADD CONSTRAINT orders_2026_02_range
  CHECK (created_at >= '2026-02-01' AND created_at < '2026-03-01') NOT VALID;
-- 2) 低峰期单独校验（ShareUpdateExclusive，不阻塞 DML）
ALTER TABLE orders_2026_02 VALIDATE CONSTRAINT orders_2026_02_range;
-- 3) 挂载：跳过扫描
ALTER TABLE orders ATTACH PARTITION orders_2026_02
  FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- 4) 分区约束已经写上去了，CHECK 变冗余，可删（也可留着做剪枝提示）
ALTER TABLE orders_2026_02 DROP CONSTRAINT orders_2026_02_range;
```

**第三件：克隆索引、约束与外键。** 父表上的索引/主键/外键不会"自动共享"，`ATTACH` 会逐个比对子表，找到等价索引就把它挂到父索引下面，找不到就**当场建一个**：

```c
		/*
		 * If no suitable index was found in the partition-to-be, create one
		 * now.  Note that if this is a PK, not-null constraints must already
		 * exist.
		 */
		if (!found)
		{
			IndexStmt  *stmt;
			Oid			conOid;

			stmt = generateClonedIndexStmt(NULL,
										   idxRel, attmap,
										   &conOid);
			DefineIndex(RelationGetRelid(attachrel), stmt, InvalidOid,
						RelationGetRelid(idxRel),
						conOid,
						-1,
						true, false, false, false, false);
		}
```

注意这里是 `DefineIndex`，不是 `CREATE INDEX CONCURRENTLY`——**建索引期间子表不可写**（此刻它还没真正挂上，业务通常也没在写它，但脚本里要清楚这一点）。外键同理，由 `CloneFkReferencing` 克隆到子表，并连带触发器的创建。

一次成功 `ATTACH` 之后，子表上凭空多了这些东西（父表 `PRIMARY KEY (id, d)` + `REFERENCES ref(id)`）：

| 对象 | 类型 | 来源 |
| :--- | :--- | :--- |
| `fk_01_pkey` | 主键索引 | 克隆父表主键 |
| `fk_rid_fkey` | 外键约束 | `CloneFkReferencing` |
| `fk_01_id_not_null` / `fk_01_d_not_null` | NOT NULL | 需自己先加 |
| `fk_01_range` | CHECK | 自己加的，ATTACH 后冗余 |

只建了一张表、没建索引的情况也一样：父表有 `GIN`/B-Tree 索引时，`ATTACH` 会在子表上补建同等定义的索引（实测 20 万行的子表补建出一个 1352 kB 的 `b_2026_01_v_idx`）。

### DETACH

`DETACH PARTITION` 默认是 `AccessExclusive`，等于短时锁全表；要不停机必须 `CONCURRENTLY`（PG 14+）：

```sql
ALTER TABLE orders DETACH PARTITION orders_2025_12 CONCURRENTLY;
```

它的代价与限制：

- **不能在事务块里执行**：`ERROR:  ALTER TABLE ... DETACH CONCURRENTLY cannot run inside a transaction block`。迁移脚本里的 `BEGIN ... COMMIT` 包住它就会失败。
- 它是两阶段的：先在父表上标记"待卸载"（`pg_inherits.inhdetachpending = true`），然后**等所有可能看到这个分区的事务结束**，最后才真正移除。长事务、长查询会把它一直挂住——这是它最常见的"卡住"原因。
- 中途失败会留下 `inhdetachpending = t` 的残留，可以用 `SELECT inhrelid::regclass FROM pg_inherits WHERE inhdetachpending;` 找到，重跑一次 `DETACH ... CONCURRENTLY` 即可。

## Planning Cost Grows with Partition Count

分区数不是免费的。规划器要为每个分区打开 relcache、拿锁、估行数，**这部分开销与数据量无关，只与分区数成正比**。实测（同一台机器，`ANALYZE` 之后）：

| 表 | 查询 | 规划时间 |
| :--- | :--- | :--- |
| 单表（100 万行） | `count(*)` | 0.069 ms |
| 8 分区（100 万行） | `count(*)` | 0.445 ms |
| 64 分区（20 万行） | `count(*)` | 1.351 ms |
| 64 分区 | `count(*) WHERE d = 常量`（剪枝后 1 个） | 0.289 ms |
| 512 分区（早前实测） | `count(*) WHERE v = 42`（无法剪枝） | 9.11 ms |

折算下来**每个分区 20 µs 上下**：从单表到 64 分区，一条 `count(*)` 的规划从 0.069 ms 抬到 1.351 ms；512 个分区就是 9 ms 量级。按这个斜率，5000 个分区是 50–85 ms 的纯规划开销——比很多 OLTP 查询的执行时间还长。

两条经验规则：

1. **按月分区，不要按天**。一年 12 个、五年 60 个还在舒适区；按天分区五年就是 1800 个，规划开销开始压过收益（而且 PG 18 没有 SPLIT/MERGE，粒度改不回来）。
2. **分区数上千时，务必让查询条件命中分区键**，否则每条查询都在为"能不能剪枝"付全量规划的代价。

两个默认关闭的开关，在分区数多、且查询会在分区间做聚合/连接时值得打开：

| GUC | 默认 | 打开后 |
| :--- | :--- | :--- |
| `enable_partitionwise_aggregate` | `off` | 每个分区先本地聚合，再汇总——`GROUP BY 分区键` 能快一个量级 |
| `enable_partitionwise_join` | `off` | 分区对齐的两表连接变成逐分区连接，避免全量 Append + Hash |

64 分区、`GROUP BY d`（按周分区，440 个分组）实测：

| 设置 | 计划形态 | 规划 | 执行 |
| :--- | :--- | :--- | :--- |
| `off` | `Finalize GroupAggregate` → `Partial HashAggregate` → `Parallel Append` | 0.308 ms | **61.189 ms** |
| `on` | `Parallel Append` 下每个分区一个 `HashAggregate` | 0.6 ms 量级 | **27.705 ms** |

差 2.2 倍。机制很直白：`off` 时 20 万行先被 `Append` 汇总到上层再聚合；`on` 时每个分区先在本地把 3185 行压成 7 组，跨节点只搬 64×7 行。它们默认关闭的原因是"分区数少时规划开销不划算"，与上面的斜率正好互为取舍。

## Maintenance

日常维护按分区做，不要按父表做：

```sql
-- 只对某个分区 VACUUM/ANALYZE（父表上的 VACUUM 会遍历所有分区）
VACUUM (ANALYZE) orders_2026_01;

-- 归档：先 CONCURRENTLY 卸载，再单独处理
ALTER TABLE orders DETACH PARTITION orders_2025_12 CONCURRENTLY;
```

`VACUUM` 父表等价于对每个分区各跑一次，`autovacuum` 也是按分区独立判断阈值的——阈值公式里的 `live tuples` 取的是**该分区自己的行数**，于是**小分区被反复 vacuum、大分区迟迟不触发**，这是分区表 `age` 与膨胀不均衡的根源（见 [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)）。

排查分区结构用 `pg_partition_tree()`、`pg_partition_ancestors()`、`pg_partition_root()`；查"哪个分区在膨胀"则把 `pg_total_relation_size` 与 `pg_stat_user_tables.n_dead_tup` 按分区聚合。

## Counterintuitive Points

- hash 分区**不能有** DEFAULT 分区（`a hash-partitioned table may not have a default partition`），因为模数已把空间完全划分。
- range 的 NULL 不属于任何区间，会落进 DEFAULT；list 里没列出的值同理。
- `ATTACH` 会在子表上**自动建索引**（`DefineIndex`，非并发），并在子表上克隆外键与主键。
- `ATTACH` 前子表的列必须已经 `NOT NULL`，否则 `column ... must be marked NOT NULL`——即使父表和子表"看起来"一样。
- 分区边界是 `pg_class.relpartbound` 里的 `pg_node_tree`，不是 `CHECK` 约束，`\d` 里看不到。
- 通用计划的剪枝发生在执行期：`Subplans Removed: 63`，但代价是每次执行前的状态重建（规划 12.873 ms）。
- 单行插入的路由开销不到 1 µs，分区写入慢的原因几乎从来不是路由。
- PG 18 **没有** `SPLIT PARTITION` / `MERGE PARTITIONS`，粒度定错了只能搬数据。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [Lock](/docs/CS/DB/PostgreSQL/Lock.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)

## References

1. [PostgreSQL 18 Docs: Table Partitioning](https://www.postgresql.org/docs/18/ddl-partitioning.html)
2. [PostgreSQL 18 Docs: ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html)
3. [PostgreSQL 18 Docs: Partition Pruning](https://www.postgresql.org/docs/18/runtime-config-query.html)
4. [源码: src/backend/executor/execPartition.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/executor/execPartition.c)
5. [源码: src/backend/partitioning/partbounds.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/partitioning/partbounds.c)
6. [源码: src/backend/commands/tablecmds.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/commands/tablecmds.c)
