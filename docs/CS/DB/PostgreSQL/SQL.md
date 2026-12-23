## Introduction

`psql` 速查与 `EXPLAIN` 读法之外，这一页主要处理一个问题：**同样的 SQL 文本，在 PG 里的语义经常和直觉（或 MySQL 的习惯）不一样**。语法查手册就行，真正让人写出错结果的，是 NULL 的三值逻辑、隐式转换的缺失、collation 与索引的错配、`GROUP BY`/`LIMIT` 的不确定性、`MERGE` 与 `ON CONFLICT` 在并发下的分野，以及 CTE 到底有没有物化。

下面每一节都是"结论 + 实测证据"的形式，实测在官方 `postgres:18` 容器（18.6）上跑出。执行链路、代价模型见 [Query](/docs/CS/DB/PostgreSQL/Query.md)；可见性与隔离级别见 [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md) 与 [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.4（`REL_18_STABLE`） |
| 实测环境 | `docker run postgres:18`（18.6） |
| 核实日期 | 2026-12-22 |

## psql Common Commands

```sql
\l              -- 列出数据库
\c dbname       -- 切换数据库
\d              -- 列出表/视图/序列
\d+ tbl         -- 详细结构（含存储参数、TOAST 表）
\dt *.*         -- 按 schema 过滤表
\di             -- 索引
\dn             -- schema
\df             -- 函数
\dv             -- 视图
\dx             -- 扩展
\copy           -- 客户端 COPY（不是 SQL，读文件的是 psql 进程）
\timing         -- 显示语句耗时
\x              -- 扩展显示（宽结果集必开）
\watch 5        -- 每 5 秒重跑上一条语句
\gdesc          -- 只执行到解析/分析，打印结果列的类型，不取数据
\e              -- 把上一条语句放进 $EDITOR
\i file.sql     -- 执行脚本
```

`\gdesc` 是排查"这个表达式到底返回什么类型"最快的手段：它走完 parse analysis 就停，不执行，所以对写语句也安全。

## EXPLAIN

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT * FROM orders WHERE tenant_id = $1 AND created_at > now() - interval '1 day';
```

关注点：

- `Seq Scan` vs `Index Scan` / `Index Only Scan`
- `Buffers: shared hit=N` vs `read=N`：hit 说明走共享缓存（见 [Storage](/docs/CS/DB/PostgreSQL/Storage.md)）
- 实际行数（`actual rows=N`）与估算（`rows=N`）：差一个数量级就该怀疑统计信息或相关性
- 节点耗时及 `Execution Time`

可选开关按需叠加，每个都回答一个特定问题：

| 选项 | 回答什么 | 代价 |
| :--- | :--- | :--- |
| `ANALYZE` | 真实行数与耗时 | 真执行（写语句要包事务回滚） |
| `BUFFERS` | 页访问量与 `temp` 落盘 | 无 |
| `WAL` | 这条语句写了多少 WAL 记录/字节 | 无 |
| `SETTINGS` | 哪些非默认 GUC 影响了这条计划 | 无 |
| `MEMORY` | 各节点实际占用内存（`Memory: used=8kB allocated=16kB`） | 无 |
| `SERIALIZE` | 输出到客户端前的序列化耗时（文本/二进制格式） | 无 |

`cost` 是相对单位（锚点 `seq_page_cost = 1.0`，不是毫秒）、`rows` 是规划器的估算、`actual rows` 是本次被上层拉取的行数——这三个量最容易读错，完整读法与一条 SQL 的端到端链路见 [Query](/docs/CS/DB/PostgreSQL/Query.md)。

## Common SQL Features

| 特性 | 说明 |
| :--- | :--- |
| CTE / 递归 | `WITH` 子句；`WITH RECURSIVE` 处理树/图；物化策略见下文 |
| UPSERT | `INSERT ... ON CONFLICT (key) DO UPDATE`，只能处理唯一/排他约束冲突 |
| MERGE | PG 15+ 引入，按源表条件 INSERT/UPDATE/DELETE；PG 17+ 支持 `RETURNING` 与 `WHEN NOT MATCHED BY SOURCE` |
| 生成列 | `GENERATED ALWAYS AS (...) STORED`，不能引用其他生成列，不能是分区键 |
| 标识列 | `GENERATED ALWAYS AS IDENTITY`，比 `serial` 少一个隐式序列所有权问题 |
| 行级安全 | `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` + 策略（见 [Security](/docs/CS/DB/PostgreSQL/Security.md)） |
| 物化视图 | `CREATE MATERIALIZED VIEW`，`REFRESH MATERIALIZED VIEW [CONCURRENTLY]` 需要唯一索引 |
| LATERAL | 让右侧子查询能引用左侧的列，`CROSS JOIN LATERAL` 是"逐行调函数"的惯用法 |
| 分组扩展 | `GROUPING SETS` / `ROLLUP` / `CUBE`，配合 `GROUPING()` 区分"真 NULL"与"汇总行" |
| 聚合过滤 | `count(*) FILTER (WHERE ...)`，替代 `sum(CASE WHEN ...)` |
| 排队取任务 | `FOR UPDATE SKIP LOCKED`，多消费者不争同一行 |
| 返回修改行 | `INSERT/UPDATE/DELETE ... RETURNING *`，省一次回查 |

> [!NOTE]
>
> `MERGE` 在 PG 15 才正式可用，但它**不能替代 UPSERT**——没有 `ON CONFLICT`，并发下会撞唯一约束，见下文。

## NULL and Three-Valued Logic

`NULL` 在 PG 里是"未知"，不是"空值"。所有比较、算术、字符串拼接遇到它都返回 `NULL`，而 `WHERE` 只接受 `TRUE`：

```sql
CREATE TABLE tn(id int PRIMARY KEY, v int);
INSERT INTO tn VALUES (1, NULL), (2, 5), (3, 7);

SELECT count(*) AS all_rows, count(v) AS non_null FROM tn;   -- 3 | 2
SELECT (NULL = NULL) IS NULL AS unknown;                     -- t
SELECT sum(v), avg(v) FROM tn;                               -- 12 | 6.0（除以 2，不是 3）
SELECT count(*) FROM tn WHERE v <> 5;                         -- 1（只有 v=7，NULL 那行被排掉）
SELECT count(*) FROM tn WHERE v IS DISTINCT FROM 5;           -- 2（NULL 那行算"不同"）
```

四件事一次说清：`count(*)` 数行、`count(col)` 数非 NULL；聚合函数全部忽略 NULL，`avg` 的分母也是非 NULL 行数；`<>` 与 `=` 对 NULL 都给 `NULL`；要"把 NULL 当值比较"只能用 `IS DISTINCT FROM` / `IS NOT DISTINCT FROM`。

**`NOT IN` 的空集陷阱。** 这是最容易写出"结果莫名变空"的语法：

```sql
CREATE TABLE ta(v int); CREATE TABLE tb(x int);
INSERT INTO ta VALUES (1), (2), (NULL);
INSERT INTO tb VALUES (2), (NULL);

SELECT count(*) FROM ta WHERE v NOT IN (SELECT x FROM tb);                      -- 0
SELECT count(*) FROM ta WHERE v NOT IN (SELECT x FROM tb WHERE x IS NOT NULL);  -- 1
```

按"集合差"的直觉第一条该返回 1（`ta` 里有 1），实际是 0：子查询结果集含 `NULL` 后，`v NOT IN (2, NULL)` 展开成 `v <> 2 AND v <> NULL`，后半段恒为 `NULL`，整条谓词永远不为真。`NOT EXISTS` 没有这个问题：

| 写法 | 含 NULL 时的行为 |
| :--- | :--- |
| `x NOT IN (subquery)` | 子查询出现 NULL → 整体恒不为真 |
| `x NOT IN (1, 2)`（字面量列表） | 没有 NULL，正常 |
| `NOT EXISTS (SELECT 1 ... WHERE y = x)` | NULL 只让该行不匹配，不影响其他行 |
| `x <> ALL (array)` | 与 `NOT IN` 同病（`<> ALL` 就是 `NOT IN` 的数组版） |

**唯一约束里的 NULL。** 默认"NULL 彼此不相等"，所以唯一索引拦不住多行 NULL：

```sql
CREATE UNIQUE INDEX tn_v ON tn(v);
INSERT INTO tn VALUES (4, NULL);          -- 成功，第二个 NULL
CREATE UNIQUE INDEX tn_v2 ON tn(v) NULLS NOT DISTINCT;   -- PG 15+
-- ERROR:  could not create unique index "tn_v2"
-- DETAIL:  Key (v)=(null) is duplicated.
```

要"每租户一条软删除记录"这类语义，必须 `NULLS NOT DISTINCT`（或用 `WHERE deleted_at IS NULL` 的部分索引 + 非空哨兵值）。

## Type Conversion and Time Zones

PG 的隐式转换比 MySQL 保守得多：**没有 `varchar = integer` 的操作符**，也不做静默转换，直接报错。

```sql
SELECT '1'::varchar = 1;
-- ERROR:  operator does not exist: character varying = integer
-- HINT:  No operator matches the given name and argument types. You might need to add explicit type casts.
```

而 `SELECT '1' = 1` 是合法的——因为 `'1'` 是 **unknown 字面量**，会被推断成 `integer`。这条差别解释了两类线上事故：把参数当字符串拼进 SQL 没问题（unknown 字面量），一旦列是 `varchar`、参数是 `int`（或反之），就得显式 `::`，否则连索引都用不上（类型不匹配时规划器可能放弃索引，走隐式转换后的表达式）。

**`timestamp` 与 `timestamptz` 是两种数据类型，不是两种显示格式。**

| 类型 | 存什么 | 显示 |
| :--- | :--- | :--- |
| `timestamp`（without time zone） | 裸的日期时间，**不带时区** | 原样显示 |
| `timestamptz`（with time zone） | 内部统一存 UTC 微秒 | 按会话 `TimeZone` 换算后显示 |

真正的坑在于**字面量解析依赖会话时区**：

```sql
SET TimeZone = 'America/New_York';
SELECT '2026-03-08 02:30:00'::timestamptz;   -- 2026-03-08 03:30:00-04
SET TimeZone = 'Asia/Shanghai';
SELECT '2026-03-08 02:30:00'::timestamptz;   -- 2026-03-08 02:30:00+08
```

同一段文本、两个不同的时刻——因为不带偏移的字面量按当时的 `TimeZone` 解释。第二次不是"同一个时刻换个显示"，而是**换了个时刻**。三条实践规则：

1. 存时刻用 `timestamptz`，永远不用 `timestamp` 存"事件发生时间"。
2. 传值给 API/日志时总带偏移（`2026-03-08T02:30:00+08:00`），不给解析器猜的机会。
3. 展示用 `AT TIME ZONE 'Asia/Shanghai'` 显式换算，不要依赖客户端连接的 `TimeZone`。

夏令时还有两个静默行为：**不存在的本地时间被顺移**（上面 `02:30` 在纽约 3 月 8 日根本不存在，被解释成 `03:30-04`，**不报错**）；**重复的本地时间取先出现的那一个**（秋季回拨那一小时的 `01:30` 会被解析成 DST 偏移）。定时任务、账单周期这类"按本地墙上时间"的逻辑必须自己处理这两条，否则每年会漂一小时。

## Collation and Index Usability

排序规则由 collation 决定，而 collation 决定"`'a'` 和 `'B'` 谁在前"：

```sql
SELECT 'a' < 'B' COLLATE "C"        AS in_c,      -- f（按字节比较，'B'=66 < 'a'=97）
       'a' < 'B' COLLATE "en_US.utf8" AS in_en;    -- t（词典序，大小写不敏感地比较）
```

两个后果，一好一坏：

- **索引是按建索引时的 collation 排序的**，查询用另一个 collation 就用不上它：

```sql
CREATE INDEX ct_t ON ct(t);                    -- 默认 collation（en_US.utf8）
EXPLAIN (COSTS OFF) SELECT count(*) FROM ct WHERE t > 'f000';
--  Bitmap Index Scan on ct_t
EXPLAIN (COSTS OFF) SELECT count(*) FROM ct WHERE t > 'f000' COLLATE "C";
--  Seq Scan（Filter: t > 'f000'::text COLLATE "C"）
```

- **collation 变了，索引的物理顺序可能失效**：glibc 升级、`LC_COLLATE` 改动、从 glibc 迁到 ICU，都可能让既有 B-Tree 的"有序"不再是新 collation 下的有序，表现为索引查找返回错行或干脆全表扫。跨环境迁移（尤其是容器基础镜像换了 libc）之后必须 `REINDEX` 受影响的文本索引。

PG 16 起 `lc_collate` 不再是可以 `SHOW` 的 GUC，它是数据库属性：

```sql
SELECT datcollate, datlocprovider FROM pg_database WHERE datname = current_database();
--  en_US.utf8 | c
```

`datlocprovider` 为 `c`(libc) / `i`(ICU) / `b`(builtin)，`builtin` 提供不依赖 libc 的 `C.UTF-8`，是唯一"升级不变序"的选择——这也是 PG 17+ 新库的推荐 collation。

## GROUP BY, DISTINCT ON and LIMIT

**`GROUP BY` 的严格性有唯一一个放松口：函数依赖。** 选中列要么在 `GROUP BY` 里、要么在聚合函数里，除非分组列已经是某个候选键：

```sql
SELECT id, v FROM tn GROUP BY id;    -- 成功：id 是主键，v 由它函数决定
SELECT id, v FROM tn GROUP BY v;
-- ERROR:  column "tn.id" must appear in the GROUP BY clause or be used in an aggregate function
```

PG 是少数实现了函数依赖检测的数据库，所以"按主键分组、顺手取其他列"是合法的——但只对**基表的唯一约束/主键**成立，视图、子查询、外连接后的可空侧都不算。

**`DISTINCT ON` 只在 `ORDER BY` 前缀对齐时确定。** 它取每个分组的第一行，而"第一行"由 `ORDER BY` 决定：

```sql
SELECT DISTINCT ON (k) k, id FROM big ORDER BY k, id DESC LIMIT 3;  -- 每个 k 的最大 id
--  0 | 1999946 / 1 | 1999947 / 2 | 1999948
SELECT DISTINCT ON (k) k, id FROM big LIMIT 3;                      -- 任意一行
--  0 | 32495 / 1 | 1812349 / 2 | 772898
```

第二条没写 `ORDER BY`，返回的 `id` 是扫描碰到的第一行，**计划一变结果就变**。`DISTINCT ON` 的 `ORDER BY` 必须以 `DISTINCT ON` 的列开头，否则直接报错——这是 PG 唯一替你挡住的一步。

**`LIMIT` 不保证"前几行"。** 没有 `ORDER BY` 时它只表示"随便取几行"，小表看着像插入顺序，并行扫描或计划切换后立刻不同。

要"取前 N 名，并列的全都要"用 `FETCH FIRST ... WITH TIES`：

```sql
SELECT count(*) FROM (
  SELECT k, count(*) c FROM big GROUP BY k ORDER BY 2 DESC FETCH FIRST 2 ROWS WITH TIES
) s;
-- 54
```

`FETCH FIRST 2 ROWS` 返回了 **54 行**：最高的 `count` 是 20619，被 54 个 `k` 共享（另一档 20618 有 43 个），`WITH TIES` 把整个并列组都带上。排行、Top-N 榜单用 `WITH TIES` 能避免"第 10 名到底给谁"的争议，但**返回行数不可控**，分页要另想办法。

`LIMIT n OFFSET m` 的代价也不是 `n` 行：`OFFSET` 部分照样被扫出来再丢掉，深翻页的耗时随 `m` 线性增长，键集分页（`WHERE id > :last ORDER BY id LIMIT n`）才是可扩展的写法。

## UPSERT versus MERGE under Concurrency

两者都能"有则更新、无则插入"，并发语义完全不同。

**`ON CONFLICT` 走的是 speculative insertion**：先按插入路径写一条"试探性"元组，撞到唯一索引就去等冲突事务的 xid，等完再重新判定。所以在并发下它是安全的（会阻塞，不会报唯一冲突），代价是在 `REPEATABLE READ` 及以上可能撞串行化失败：

```text
-- 会话 A：UPDATE tn SET v=v+1 WHERE id=2;（RR，慢事务，2 秒后提交）
-- 会话 B：RR 下先读 id=2（快照读到旧值 5），再 UPSERT 同一行
ERROR:  could not serialize access due to concurrent update
```

**`MERGE` 没有 `ON CONFLICT`**，`WHEN NOT MATCHED THEN INSERT` 底下就是普通插入，并发下直接撞唯一约束：

```text
-- 两个会话同时对 id=10 执行 MERGE ... WHEN NOT MATCHED THEN INSERT
ERROR:  duplicate key value violates unique constraint "tn_pkey"
DETAIL:  Key (id)=(10) already exists.
```

（先提交的那个会话成功插入，另一个被唯一索引挡下。用 `INSERT ... ON CONFLICT (id) DO NOTHING` 写同一逻辑，后者会静默跳过。）

| 维度 | `INSERT ... ON CONFLICT` | `MERGE` |
| :--- | :--- | :--- |
| 并发同键插入 | 阻塞等待后重判，安全 | 报 `23505` |
| 冲突来源 | 仅唯一/排他约束 | 无（靠 `ON` 条件匹配） |
| 能否一条语句删+改+插 | 不能 | 能（含 `WHEN NOT MATCHED BY SOURCE THEN DELETE`） |
| `RETURNING` | 支持（只返回实际写入的行） | PG 17+ 支持 |
| 典型用途 | 幂等写入、计数器 | 批量对账、ETL 同步 |

两条额外限制：`ON CONFLICT` 只处理唯一/排他约束冲突，**CHECK、外键、NOT NULL 冲突一律直接报错**；同一条 `INSERT` 里出现两行相同键时 `DO UPDATE` 会失败：

```sql
INSERT INTO tn VALUES (2, 1), (2, 2) ON CONFLICT (id) DO UPDATE SET v = excluded.v;
-- ERROR:  ON CONFLICT DO UPDATE command cannot affect row a second time
-- HINT:  Ensure that no rows proposed for insertion within the same command have duplicate constrained values.
```

结论很直接：**要在并发下当 upsert 用，只能 `ON CONFLICT`；`MERGE` 是"单线程对账"工具**，跑在并发写入的表上必须自己加锁或接受重试。

## CTE Materialization

PG 12 起 CTE 默认**不物化**，能不能内联看三条：被引用几次、是否含易变函数、有没有写 `MATERIALIZED`。

```sql
EXPLAIN (COSTS OFF) WITH c AS (SELECT id FROM big WHERE k = 5) SELECT count(*) FROM c;
--  Finalize Aggregate → Gather → Partial Aggregate → Parallel Seq Scan on big
--  没有 CTE 节点：子查询被拍平进主查询

EXPLAIN (COSTS OFF) WITH c AS MATERIALIZED (SELECT id FROM big WHERE k = 5) SELECT count(*) FROM c;
--  Aggregate
--    CTE c
--      → Gather → Parallel Seq Scan
--    CTE Scan on c          ← 物化后单独扫一遍

EXPLAIN (COSTS OFF) WITH c AS (SELECT id FROM big WHERE k = 5)
  SELECT (SELECT count(*) FROM c) + (SELECT count(*) FROM c);
--  Result
--    CTE c                  ← 引用两次，自动物化
--    InitPlan 2 → CTE Scan on c
--    InitPlan 3 → CTE Scan on c c_1
```

判断标准只有一条：**`EXPLAIN` 里有没有 `CTE <name>` 节点**。有就是物化（算一次、存 tuplestore、后面反复扫），没有就是内联（每次引用重算）。

| 情形 | 默认行为 | 想改怎么办 |
| :--- | :--- | :--- |
| 引用一次、无易变函数 | 内联 | `AS MATERIALIZED` 强制物化 |
| 引用多次 | 物化 | `AS NOT MATERIALIZED` 强制内联（会算多次） |
| 含 `volatile` 函数 / 数据修改 CTE | 物化（语义要求） | 改不了 |
| `WITH RECURSIVE` | 永远不内联 | 改不了 |

物化不总是慢：它把"优化器可以重排的等价子查询"变成一道**优化栅栏**，在子查询本身很贵、或者内联后规划器选错连接顺序时，`MATERIALIZED` 反而更快。反过来，`NOT MATERIALIZED` 在 CTE 里有 `random()`、`now()` 之外的昂贵计算且被引用多次时，等于把开销乘上引用次数。唯一的可靠办法是把两种写法都 `EXPLAIN (ANALYZE, BUFFERS)` 一遍，比 `actual time` 与 `Buffers`，而不是比 `cost`。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Query](/docs/CS/DB/PostgreSQL/Query.md)
- [Transaction](/docs/CS/DB/PostgreSQL/Transaction.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)

## References

1. [PostgreSQL 官方文档: psql](https://www.postgresql.org/docs/18/app-psql.html)
2. [PostgreSQL 官方文档: Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)
3. [PostgreSQL 官方文档: Comparison Functions and Operators](https://www.postgresql.org/docs/18/functions-comparison.html)
4. [PostgreSQL 官方文档: Collation Support](https://www.postgresql.org/docs/18/collation.html)
5. [PostgreSQL 官方文档: INSERT](https://www.postgresql.org/docs/18/sql-insert.html)
6. [PostgreSQL 官方文档: MERGE](https://www.postgresql.org/docs/18/sql-merge.html)
7. [PostgreSQL 官方文档: WITH Queries](https://www.postgresql.org/docs/18/queries-with.html)
