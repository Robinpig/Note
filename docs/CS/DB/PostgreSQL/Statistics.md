## Introduction

规划器不信"应该多少行"，它只信 `pg_statistic` 里那几个数：一张表有多少页、一列有多少 distinct 值、哪些值最常出现、值的分布长什么样。成本模型再精确，`rows` 估错了计划就必然错——所以 PG 的性能问题里，一大半的根因不在执行器，而在统计。

本文讲三件事：ANALYZE 到底采多少行、算出什么；规划器拿这些数怎么算选择率；估算跑偏时按什么顺序查。执行阶段与 `EXPLAIN` 每个字段的含义见 [Query](/docs/CS/DB/PostgreSQL/Query.md)，调优手段见 [Performance](/docs/CS/DB/PostgreSQL/Performance.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`） |
| 实测环境 | `docker run postgres:18`（18.6） |
| 核实日期 | 2026-12-20 |

## Three Layers of Statistics

统计不是一张表，而是三层，各有各的失效方式：

| 层 | 存放位置 | 内容 | 谁维护 | 典型失效 |
| :--- | :--- | :--- | :--- | :--- |
| 物理规模 | `pg_class` | `relpages`、`reltuples`、`allvisfrac` | VACUUM / ANALYZE / 插入路径增量更新 | 大批量导入后没跑 ANALYZE，`reltuples` 还停在旧值 |
| 列级分布 | `pg_statistic`（视图 `pg_stats`） | MCV、直方图、distinct 数、相关系数 | ANALYZE | 数据分布漂移，或列间相关 |
| 扩展统计 | `pg_statistic_ext` + `pg_statistic_ext_data` | 多列 ndistinct、函数依赖、多列 MCV | `CREATE STATISTICS` 后 ANALYZE | 建了但没 ANALYZE，`pg_statistic_ext_data` 为空 |

`pg_statistic` 里每列最多五组统计，用 `stakind1..5` 标类型，对应 `stavalues1..5`：

| stakind | 名称 | 内容 | 消费方 |
| :--- | :--- | :--- | :--- |
| 1 | MCV | 最常见值 + 各自频率 | 等值选择率（命中即用频率） |
| 2 | 直方图 | 等频分桶的桶边界 | 范围选择率（桶内线性插值） |
| 3 | correlation | 物理顺序与逻辑顺序的相关系数（-1~1） | 代价模型：在随机 IO 与顺序 IO 之间插值 |
| 4 | 元素 MCV | 数组/范围类型的元素频率 | 数组包含类操作符 |
| 5 | 范围长度直方图 | 范围类型的长度分布 | 范围重叠类操作符 |

`pg_stats` 把 `stavalues` 翻译成人能读的行，`most_common_vals`、`histogram_bounds`、`correlation`、`n_distinct` 都在这里看。

## How ANALYZE Samples

### Sample size: 300 × target

采样行数不是"表的百分比"，而是由统计目标推出的一个固定预算。每列的 `attstattarget` 默认取 `default_statistics_target`（100），`minrows` 是它的 300 倍：

```c
/* src/backend/commands/analyze.c（节选） */
targrows = 100;
for (i = 0; i < attr_cnt; i++)
{
    if (targrows < vacattrstats[i]->minrows)
        targrows = vacattrstats[i]->minrows;
}
```

```c
/* src/backend/commands/analyze.c（节选）：三处赋值相同 */
stats->minrows = 300 * stats->attstattarget;
```

所以默认预算 `targrows = 30000` 行；用 `ALTER TABLE ... ALTER COLUMN c SET STATISTICS 1000` 把目标调到 1000，预算就变成 30 万行。扩展统计对象也能定义自己的 target，`ComputeExtStatisticsRows()` 会把它算进来，取所有列与扩展对象里的最大值。表比预算小就全表扫，这也是小表估算总比大表准的原因。

### Sampling method

先按块随机抽样，再对块内元组做**蓄水池抽样**（Vitter 算法，`utils/misc/sampling.c`）。一次扫描同时喂给所有列，元组只进一次蓄水池，因此列越多越划算。

### Per-column algorithm

同一批样本，按列类型走不同的统计函数：

| 函数 | 触发条件 | 产出 |
| :--- | :--- | :--- |
| `compute_scalar_stats` | 类型有 btree 比较函数（绝大多数） | MCV + 直方图 + correlation |
| `compute_distinct_stats` | 可 hash 但无排序 | distinct 数、元素统计 |
| `compute_trivial_stats` | 两者都无 | 只有 null 比例 |

只有 `compute_scalar_stats` 才会产出直方图，所以自定义类型若忘了定义 btree opclass，范围查询就只能吃默认选择率。

### When it runs

| 方式 | 触发 | 说明 |
| :--- | :--- | :--- |
| 手工 | `ANALYZE tbl` | 大事务提交后必做，别指望 autovacuum 及时 |
| autovacuum | 变更行数超过 `autovacuum_analyze_threshold + autovacuum_analyze_scale_factor × reltuples` | 默认 50 + 10% |
| 建索引后 | `CREATE INDEX` 内部建表达式统计 | 表达式索引也能被估算命中 |
| 升级迁移 | `pg_upgrade` 默认搬运统计，`--no-statistics` 关闭 | 走 binary-upgrade 模式导出/恢复 `pg_statistic`，不是直接拷文件 |

<div style="text-align: center;">

![stats-three-layers-sampling](./img/stats-three-layers-sampling.svg)

</div>

<p style="text-align: center;">图 1. stats-three-layers-sampling：三层统计与一次采样。上面三张卡是 pg_class、pg_statistic、pg_statistic_ext 各自装什么、怎么失效；下面把 ANALYZE 的预算（300 × target，默认 30000 行）、按块随机加蓄水池抽样、按列类型分派函数串成一条链，并标出只有 scalar 分支才产出直方图。</p>

## How Selectivity Is Estimated

### Equality: MCV first, then a uniform guess

`WHERE col = 'x'` 走 `eqsel` → `var_eq_const`。命中 MCV 就直接用那个值的频率；不命中就假设"剩下的 distinct 值平均分配剩余概率"：

```c
/* src/backend/utils/adt/selfuncs.c（节选） */
if (match)
{
    /*
     * Constant is "=" to this common value.  We know selectivity
     * exactly (or as exactly as ANALYZE could calculate it, anyway).
     */
    selec = sslot.numbers[i];
}
else
{
    /*
     * Comparison is against a constant that is neither NULL nor any
     * of the common values.  Its selectivity cannot be more than
     * this:
     */
    double      sumcommon = 0.0;
    double      otherdistinct;

    for (i = 0; i < sslot.nnumbers; i++)
        sumcommon += sslot.numbers[i];
    selec = 1.0 - sumcommon - nullfrac;
    CLAMP_PROBABILITY(selec);

    /*
     * and in fact it's probably a good deal less. We approximate that
     * all the not-common values share this remaining fraction
     * equally, so we divide by the number of other distinct values.
     */
    otherdistinct = get_variable_numdistinct(vardata, &isdefault) -
        sslot.nnumbers;
    if (otherdistinct > 1)
        selec /= otherdistinct;
}
```

两个细节值得记住：`n_distinct` 为负时表示"distinct 数与行数成比例"（如 -0.1 表示约 10% 的行数），`get_variable_numdistinct` 会把它乘回行数；估出来还不能超过最小的那个 MCV 频率——否则等于声称"稀有值比常见值还常见"。

完全没有统计时（新表、临时表、外部表），兜底常量在 `selfuncs.h`：

```c
/* src/include/utils/selfuncs.h（节选） */
#define DEFAULT_EQ_SEL      0.005   /* 1/200 */
#define DEFAULT_INEQ_SEL    0.3333333333333333
#define DEFAULT_RANGE_INEQ_SEL  0.005
```

`DEFAULT_EQ_SEL = 0.005` 意味着"我什么都不知道，猜 200 分之一"。这个数在生产里经常错得离谱——新表第一次查询走错计划，多半就是它。

### Range: histogram interpolation

`<`、`>`、`BETWEEN` 走 `scalarltsel`/`scalargtsel`：在直方图里定位常量落在哪个桶，桶内按位置线性插值，再乘 `(1 - sumcommon - nullfrac)`。边界外（比直方图最小值还小）选择率接近 0，这也解释了"新写入的数据分布超出旧直方图范围"时估算系统性偏低。

同列多个范围条件不做独立相乘，而是先塞进 `rqlist` 成对合并（`addRangeClause`），再统一算——`a > 1 AND a < 10` 的估算因此不会退化成 `0.333 × 0.333`。

### Multiple clauses: independence by default

不同列的条件默认按**独立假设**连乘：

```c
/* src/backend/optimizer/path/clausesel.c（节选） */
                default:
                    /* Just merge the selectivity in generically */
                    s1 = s1 * s2;
                    break;
            }
            continue;       /* drop to loop bottom */
        }
    }

    /* Not the right form, so treat it generically. */
    s1 = s1 * s2;
```

现实里列往往相关（城市与邮编、品牌与价格、租户与业务线），独立假设会把结果低估几个数量级。PG 10 起提供扩展统计来打破这个假设：只要该表有 `statlist`，`clauselist_selectivity` 会先让扩展统计认领它能算的子句，剩下的才走连乘：

```c
/* src/backend/optimizer/path/clausesel.c（节选） */
if (use_extended_stats && rel && rel->rtekind == RTE_RELATION && rel->statlist != NIL)
{
    /*
     * Estimate as many clauses as possible using extended statistics.
     *
     * 'estimatedclauses' is populated with the 0-based list position
     * index of clauses estimated here, and that should be ignored below.
     */
    s1 = statext_clauselist_selectivity(root, clauses, varRelid,
                                        jointype, sjinfo, rel,
                                        &estimatedclauses, false);
}
```

三种扩展统计各管一类问题：`dependencies` 处理函数依赖（邮编决定城市）、`ndistinct` 修正多列组合的 distinct 数（影响 GROUP BY 与 join 估算）、`mcv` 记录多列组合的高频值。

### Join: distinct counts on both sides

join 选择率不看直方图，看两侧 join 列的 distinct 数：等值 join 的估算大致是 `1 / max(ndistinct_left, ndistinct_right)`，再按 join 类型（半连接、反连接）打折。这也是 `n_distinct` 错一点、join 顺序就敢整体翻面的原因。

## When Estimates Go Wrong

### A reproducible case

两列完全相关（邮编由城市决定），默认独立假设会把 10000 行估成 1000 行左右：

```sql
CREATE TABLE ev(id int, city text, zip text);
INSERT INTO ev SELECT g, 'city'||(g%10), 'zip'||(g%10)
  FROM generate_series(1, 100000) g;
ANALYZE ev;

EXPLAIN (ANALYZE, TIMING OFF)
SELECT * FROM ev WHERE city = 'city3' AND zip = 'zip3';
```

```text
 Seq Scan on ev  (cost=0.00..2041.00 rows=1021 width=15) (actual rows=10000.00 loops=1)
   Filter: ((city = 'city3'::text) AND (zip = 'zip3'::text))
   Rows Removed by Filter: 90000
```

估 1021，实际 10000，差近 10 倍。补一条多列统计再 ANALYZE：

```sql
CREATE STATISTICS ev_cz (dependencies, ndistinct, mcv) ON city, zip FROM ev;
ANALYZE ev;

EXPLAIN (ANALYZE, TIMING OFF)
SELECT * FROM ev WHERE city = 'city3' AND zip = 'zip3';
```

```text
 Seq Scan on ev  (cost=0.00..2041.00 rows=10073 width=15) (actual rows=10000.00 loops=1)
   Filter: ((city = 'city3'::text) AND (zip = 'zip3'::text))
   Rows Removed by Filter: 90000
```

10073 对 10000。本例表小，走 Seq Scan 都一样；放大到千万行、条件再叠两个，1021 与 10073 就会把 Hash Join 换成 Nested Loop，差距从毫秒变成分钟。

<div style="text-align: center;">

![stats-selectivity-ladder](./img/stats-selectivity-ladder.svg)

</div>

<p style="text-align: center;">图 2. stats-selectivity-ladder：四条估算路径各用各的统计。等值看 MCV 命中与剩余概率均摊、范围看直方图桶内插值、多列默认独立连乘（相关列会低估几个数量级）、join 只看到两侧 distinct 数；底部是那个 1021 变 10073 的实测，说明补扩展统计比调 cost 参数更对症。</p>

### Triage order

估算离谱时按这个顺序查，别一上来就调 `random_page_cost`：

1. **先看 `actual rows` 与 `rows` 的比例**，再看 `loops`。内层节点 `loops` 是外层估算行数的函数，外层错一层，内层代价错一片。
2. **确认统计是否新鲜**：`pg_stat_all_tables.last_analyze`、`pg_class.reltuples` 与实际 `count(*)` 差多少。
3. **看 `pg_stats`**：`n_distinct` 是否常年不变、`most_common_vals` 是否还有已经消失的旧值、`correlation` 是否接近 1。
4. **看条件形态**：列上套了函数（`lower(email)`）、隐式类型转换（`varchar = int`）、`LIKE '%x'` 都会绕过普通统计。
5. **看列间相关性**：条件是否落在同一实体上；是就上扩展统计。
6. **看执行计划缓存**：预编译语句用通用计划时，参数值不参与估算（`plan_cache_mode`）。

| 症状 | 最可能原因 | 处置 |
| :--- | :--- | :--- |
| 新导入的表第一次查询计划很怪 | 没 ANALYZE，走 `DEFAULT_EQ_SEL` | `ANALYZE` 后重试 |
| 单列条件估算准，组合条件差十倍 | 列间相关 | `CREATE STATISTICS ... (dependencies, mcv)` |
| 范围条件总是偏小 | 直方图范围没覆盖新数据 | 提高该列 target 并 ANALYZE |
| 表达式条件估算为 0.5% | 没建表达式统计 | `CREATE STATISTICS ... ON lower(email)` |
| join 顺序反复横跳 | 两侧 `n_distinct` 偏差 | 提高 join 列 target，必要时手写 `MATERIALIZED` CTE 固定 |

## Reading pg_stats

```sql
-- 哪些表的统计最久没更新
SELECT relname, last_analyze, last_autoanalyze, n_live_tup
FROM pg_stat_all_tables
WHERE schemaname = 'public'
ORDER BY GREATEST(last_analyze, last_autoanalyze) NULLS FIRST
LIMIT 20;

-- 单列统计：关注 n_distinct、correlation、MCV 是否过期
SELECT attname, n_distinct, correlation, most_common_vals
FROM pg_stats
WHERE tablename = 'orders' AND attname IN ('status', 'created_at');

-- 已建的扩展统计与其定义
SELECT stxname, stxkeys, stxkind FROM pg_statistic_ext
WHERE stxrelid = 'orders'::regclass;
```

判断"统计是否够用"有个简单口径：**该列的 distinct 数远超 target，且查询经常命中尾部值**，就该调高 target；反之，`n_distinct` 只有几十列而 target 是 100，调再高也没用。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [Vacuum](/docs/CS/DB/PostgreSQL/Vacuum.md)

## References

1. [PostgreSQL 官方文档: Statistics Used by the Planner](https://www.postgresql.org/docs/18/planner-statistics.html)
2. [PostgreSQL 官方文档: ANALYZE](https://www.postgresql.org/docs/18/sql-analyze.html)
3. [PostgreSQL 官方文档: Routine Vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
4. [PostgreSQL 官方文档: Row Estimation Examples](https://www.postgresql.org/docs/18/row-estimation-examples.html)
5. [PostgreSQL 官方文档: pg_stats](https://www.postgresql.org/docs/18/view-pg-stats.html)
6. [PostgreSQL 源码（REL_18_STABLE）](https://git.postgresql.org/gitweb/?p=postgresql.git;a=tree;hb=REL_18_STABLE)
