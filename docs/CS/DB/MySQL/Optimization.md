## Introduction

优化是把「执行计划为什么这么选」看穿，再决定在哪一层动手。

同一条 SQL 慢，可能慢在三个完全不同的地方：语句本身取回了不该取的数据、优化器选了一条更差的路径、或者实例层面的 IO 与并发已经到顶。三者的处置手段互不通用——加索引治不了 buffer pool 太小，调常数也治不了 `SELECT *`。所以本页按「先看访问量、再看计划、最后才碰参数」的顺序组织。

| 层次 | 你改什么 | 典型手段 | 判断它是不是问题所在 |
| :--- | :--- | :--- | :--- |
| 语句 | 取多少行、多少列 | 只取需要的列、避免列上套函数、拆大查询 | `rows` 估出来很小但实际扫了很多 |
| 计划 | 优化器挑了哪条路径 | 加索引、`ANALYZE TABLE`、索引提示 | `possible_keys` 里有更好的索引却没被选 |
| 引擎 | 页在哪、事务多长 | buffer pool、长事务拆分、刷盘策略 | `type` 已是 `ref` 仍在慢日志里排前 |
| 实例 | 并发与资源上限 | 连接数、IO 容量、CPU 核数 | 单条变快但整体吞吐没提升 |

本页负责「计划」这一层以及与之交织的事务、可观测性话题；索引结构本身见 [Index](/docs/CS/DB/MySQL/Index.md)，代价模型的实现见 [Optimizer](/docs/CS/DB/MySQL/Optimizer.md)。

> [!IMPORTANT]
> 基线：MySQL 9.7.x LTS，源码锚点 tag `mysql-9.7.2`。

## Mental Model

### Two Failure Modes

排查一条慢查询只需要两步，而这两步对应两类完全不同的病：

1. **应用是不是取了用不上的数据**——行太多，或者列太多。`SELECT *` 带回一堆大字段、分页 `LIMIT 100000, 20` 让服务端先丢掉十万行，都属于这一类。这类问题优化器无能为力，它只会忠实地把你要的数据捞出来。
2. **服务端是不是分析了比需要更多的行**——语句只要 10 行，执行计划却先扫了 100 万行再过滤。这类才轮到索引、条件下推和统计信息。

先做第 1 步，因为它的收益最大且与版本、硬件无关；做完还慢，才有资格怀疑优化器。

### The Optimizer Only Compares Enumerated Paths

优化器的行为可以概括成一句话：**在它能想到的有限几条路径里，用近似的代价挑一条最便宜的**。「有限」和「近似」这两个词就是所有计划事故的来源，而每一个来源都有对应的旋钮。

![图 1. 优化器选错的原因与四个旋钮：上半是四类不确定性（统计信息、代价近似、枚举不全、看不见缓存与并发），下半是与之对应的干预手段，底部说明为什么必须按 ①→④ 的顺序用，以及语句层、结构层、实例层三个层次各自能解决什么。](img/mysql-optimization-layers.svg)

具体到 MySQL 9.7，选错计划的常见原因有五条：

- **统计信息不准**。行数由存储引擎上报，InnoDB 因为 MVCC 架构不维护精确行数，`information_schema.TABLES.TABLE_ROWS` 在频繁写入的表上可以差出数倍。
- **代价只是近似**。代价模型把一次页读取折算成 `io_block_read_cost = 1`，但顺序读和随机读、SSD 和 HDD 的真实成本差得远。
- **优化器不知道页在哪**。它只在 `page_read_cost()` 里按「buffer pool 中该类页的比例」猜内存命中率，而不是逐页判断。
- **它不看你之外的查询**。并发压力、锁等待、其他会话把 buffer pool 冲掉，都不在它的估算里。
- **它不总是基于代价**。有些规则是硬编码的，例如只要出现 `MATCH()` 就走 FULLTEXT 索引，哪怕另一个索引配合 `WHERE` 更快。

还有一类它无法估算的成本：存储函数、用户自定义函数、触发器里的逻辑，代价模型里没有这些项。

## Optimizing SQL Statements

### 从「访问量」入手

优化 SELECT 的绝大部分收益来自减少访问的数据量，而不是把访问做得更快。按影响从大到小：

- 只取需要的列。覆盖索引能不能生效，取决于 `SELECT` 列表是否都在索引里。
- 让 `WHERE` 里的列保持「裸」的。`WHERE DATE(created_at) = '2026-12-25'` 会退化成全表扫，改写成范围区间即可用索引。
- 避免隐式类型转换。字符串列与数字比较、`utf8mb4` 与 `utf8mb3` 列比较，都会让索引失效。
- 深分页改成「记住上一页的游标」。`WHERE id > ? ORDER BY id LIMIT 20` 是常数级成本。
- 大 `IN` 列表、`OR` 混用不同列，先看 `EXPLAIN` 是否退化成 `ALL`。

### optimizer_switch 的真实开关集

```sql
SHOW VARIABLES LIKE 'optimizer_switch';

-- 9.7 的关键开关（实际输出是一整行，这里按类折行；可选项随小版本增删，以实际输出为准）
index_merge=on, index_merge_union=on, index_merge_sort_union=on, index_merge_intersection=on,
index_condition_pushdown=on, engine_condition_pushdown=on,
mrr=on, mrr_cost_based=on, batched_key_access=off,
block_nested_loop=on, hash_join=on,
semijoin=on, materialization=on, firstmatch=on, loosescan=on, duplicateweedout=on,
derived_merge=on, derived_condition_pushdown=on, subquery_to_derived=off,
use_index_extensions=on, condition_fanout_filter=on, prefer_ordering_index=on, skip_scan=on
```

其中三个默认关闭或需要显式打开的值得记住：`batched_key_access`（BKA）、`subquery_to_derived`（子查询转派生表）、以及 `derived_condition_pushdown` 之外的各类派生表优化都要看具体形态。注意 flag 名字的写法：是 `loosescan`、`duplicateweedout`，没有下划线。

> [!WARNING]
> 网上流传的另一版 `optimizer_switch` 输出——以 `partial_match_rowid_merge`、`partial_match_table_scan`、`subquery_cache`、`mrr_sort_keys`、`outer_join_with_cache`、`semijoin_with_cache`、`join_cache_incremental`、`join_cache_bka`、`optimize_join_buffer_size` 开头的那段——是 **MariaDB 的**。这些 flag 在 MySQL 里根本不存在，照着设会得到 `Variable 'optimizer_switch' can't be set`。

#### Index Condition Pushdown Optimization

ICP 解决的是「回表之后才过滤」这种浪费：条件里有一部分只用到索引列，却要等整行读回来才判断。把这段判断下推到引擎层，回表次数就能按比例减少。

```sql
SET optimizer_switch = 'index_condition_pushdown=off';
SET optimizer_switch = 'index_condition_pushdown=on';
```

命中时 `EXPLAIN` 的 `Extra` 显示 `Using index condition`——注意**不是** `Using index`，因为整行仍然要读，覆盖索引没有成立。

没有 ICP 时的顺序是：读索引项 → 用索引项定位并读整行 → 用完整 `WHERE` 判定 → 留下或丢弃。
有 ICP 时的顺序是：读索引项 → 只用索引列判定 → 不满足就跳到下一个索引项 → 满足才回表读整行 → 判定剩余条件。

适用条件有明确的边界，踩线的地方就是它「不开工」的地方：

| 维度 | 条件 |
| :--- | :--- |
| 访问方式 | `range`、`ref`、`eq_ref`、`ref_or_null`，且需要回表 |
| 引擎 | InnoDB、MyISAM（含分区表） |
| InnoDB 范围 | **仅二级索引**；聚簇索引整行本来就在 buffer 里，下推不省 IO |
| 不支持 | 虚拟生成列上的二级索引、子查询条件、存储函数、触发器产生的条件 |

最后一条限制的根因是执行位置：下推发生在存储引擎内部，而引擎不能调用存储函数、也不能跑子查询。

#### Multi-Range Read Optimization

二级索引范围扫的痛点不是读索引，而是拿索引项回表时的**随机 IO**：索引按索引键排序，主键却是乱序的，于是回表变成一次次随机页访问。

Disk-Sweep MRR 的做法是把两件事拆开：先只扫索引，收集满足条件的行的主键；按主键排序；再按主键顺序回表。随机 IO 由此变成近似顺序扫。

- 收益一：回表顺序变成主键顺序，页命中率提高。
- 收益二：按批处理，不必等全部索引项收集完就开始回表。
- `EXPLAIN` 的 `Extra` 显示 `Using MRR`。
- 覆盖索引时不启用——不回表就没有随机 IO 可省。

```sql
-- 默认 mrr=on、mrr_cost_based=on；关掉 mrr_cost_based 就是「能推就推」
SET optimizer_switch = 'mrr=on,mrr_cost_based=off';
```

缓冲大小由 `read_rnd_buffer_size` 决定，引擎按这个上限决定单趟处理多少个 range。代价是多一次排序，所以当数据本来就在内存里、或者范围很小的时候，MRR 反而更慢——这正是 `mrr_cost_based` 存在的理由。

#### Batched Key Access Joins

BKA 是 MRR 在 join 上的用法：把驱动表的一批 key 交给被驱动表，让被驱动表按主键排序后批量回表。它能生效的前提是被驱动表走索引访问。

```sql
-- BKA 默认关闭，且依赖 MRR
SET optimizer_switch = 'mrr=on,batched_key_access=on';
```

`Extra` 里出现 `Using join buffer (Batched Key Access)` 即为命中。实践中很少打开它：8.0 引入 hash join 之后，等值 join 在无索引场景走 `hash join`，有索引场景走 `ref` + 覆盖索引，BKA 能赢的区间被压得很窄。它的价值主要在「被驱动表索引选择性一般、且回表页分散」的批处理型报表查询上。

### Counting Rows

`SELECT COUNT(*)` 看着最简单，却是最能暴露「InnoDB 与 MyISAM 不是一类引擎」的语句：

| 引擎 / 写法 | 结果从哪来 |
| :-- | :-- |
| `MyISAM` 不带 `WHERE` 的 `count(*)` | 直接读表元数据里记的行数 |
| `InnoDB` 的 `count(*)` | **遍历最小的那棵可用二级索引**逐个计数；没有二级索引才退化成扫聚簇索引 |
| `count(1)` | 与 `count(*)` 完全同一条路径，手册明确说没有性能差别 |
| `count(column)` | 要取列值，**用不了「最小索引」这条捷径**，且**不统计该列为 NULL 的行** |

`InnoDB` 不能像 `MyISAM` 那样读元数据，是因为并发事务各自「看到」的行数不同——`count(*)` 只统计**当前事务可见**的行，这才是它必须连着 read-view 一起理解的原因。

针对「不带 `WHERE`、不带 `GROUP BY` 的全表行数统计」的性能改进在 **8.0.13** 落地（WL #10398），9.7 手册按同一口径描述；需要指定索引时仍可用 `FORCE INDEX`。

### Limit

只要语句里有 `LIMIT row_count` 且没有 `HAVING`，优化器会额外做几件事：

- **为了少数几行改用索引**：平时它可能更愿意全表扫，有 `LIMIT` 时会倾向走索引早点拿到够用的行。
- **`ORDER BY` 找到够用的行就停**：如果排序能靠索引顺序完成，极其便宜；如果需要 filesort，则**必须先把所有匹配行取出来排序**，才能确定前 N 行——这正是「加了 LIMIT 反而慢」的常见原因。
- **`DISTINCT` 找到 N 个不同值就停**；`GROUP BY` 若能按索引顺序聚合，也不必算完多余的分组。
- **发够行数就中止查询**（`SQL_CALC_FOUND_ROWS` 除外——它为了算总数会把结果读完）。
- `LIMIT 0` 立即返回空集，可用来校验语句合法性或取结果列的元信息。

一个容易踩的语义坑：`ORDER BY` 列有重复值时，行序本身是**不确定**的，而 `LIMIT` 会影响执行计划——所以**同一条 `ORDER BY` 带不带 `LIMIT` 可能返回不同顺序**。要稳定就补一个唯一列进去。

8.0.21 起可以用 `optimizer_switch` 的 `prefer_ordering_index` 开关关掉「优先选有序索引」这个假设；更早的版本没有覆盖手段。

`SQL_CALC_FOUND_ROWS` / `FOUND_ROWS()` 自 **8.0.17** 起废弃，手册给的替代是两步查询：

```mysql
-- 已废弃
SELECT SQL_CALC_FOUND_ROWS * FROM t WHERE id > 100 LIMIT 10;
SELECT FOUND_ROWS();

-- 推荐：先取本页，再用同样的 WHERE 数总数
SELECT * FROM t WHERE id > 100 LIMIT 10;
SELECT COUNT(*) FROM t WHERE id > 100;
```

深分页（大 `offset`）的成本结构见 [Experiences](/docs/CS/DB/MySQL/Experiences.md)，那里给了三种写法与量级选型。

### Index Invalidation

索引失效的原因只有四类，全部可以用「条件能否在字典序上定位成一段」来解释：

| 原因 | 例子 | 为什么失效 |
| :-- | :-- | :-- |
| 不满足最左匹配 | 索引 `(id, price, age)`，条件只有 `age > 5` | 联合索引按 `(id, price, age)` 排序，缺前导列就无法定位 |
| 范围条件之后的列 | `id = 1 AND price BETWEEN 10 AND 20 AND age = 30` | `price` 是范围，`age` 在其后不再参与缩小范围 |
| 对索引列做函数运算 | `WHERE YEAR(create_time) = 2022` | 索引里存的是原值，不是函数结果 |
| 隐式转换 | `age` 是 `int`，写成 `WHERE age > '30'` | 转换发生在**索引列一侧**时，索引就用不上 |

第四条最隐蔽：隐式字符类型转换、隐式字符集转换都算。判断标准是「转换发生在哪一侧」——转换在常量侧通常无害，转换在索引列侧等于给列套了函数。

### Optimizer Trace

想知道优化器「当时在想什么」，用 trace 而不是猜。它记录的是候选计划的逐项代价、被淘汰的原因、以及每条 rewrite 规则是否生效。

```sql
SET optimizer_trace = 'enabled=on';
-- 在这里执行待分析的 SQL
SELECT * FROM information_schema.OPTIMIZER_TRACE;
SET optimizer_trace = 'enabled=off';
```

输出是嵌套 JSON，几个必看的节点：`rows_estimation`（各表估行数与可选索引的代价）、`considered_execution_plans`（join 顺序候选）、`attached_conditions`（哪些条件下推到了引擎）、`reconsidering_access_paths_for_index_ordering`（是否为了让 `ORDER BY` 走索引而换了访问路径）。trace 有大小上限 `optimizer_trace_max_mem_size`，超了会被截断成 `TRACE TRUNCATED`。

## Statement Lifecycle

一条语句在 Server 层依次经过这些阶段，每一阶段失败的症状完全不同：

![图 2. 语句七段路：上排是 Server 层四段、下排是执行器与引擎两段，每段下方标注这一段坏掉时最先看到的症状；下半是三个最容易错位的相邻段，以及各段的观测入口。](img/mysql-statement-lifecycle.svg)

| 阶段 | 做什么 | 出问题的样子 |
| :-- | :-- | :-- |
| connector | 建连、认证、加载权限 | 连接数打满、认证插件不匹配 |
| cache | 5.7 及更早的查询缓存所在位置，**8.0 已整体移除** | 老配置项报未知变量 |
| analysis | 词法与语法分析，构造解析树 | 语法错误 |
| preprocessor | 校验表名列名、展开 `*`、消解歧义 | 未知列、列名歧义 |
| optimizer | 按代价选访问路径与连接顺序 | 选错索引、统计信息失真 |
| executor | 按 handler 接口驱动引擎 | 执行计划对但结果慢 |
| engine | 存储引擎真正读写 | 锁等待、IO 瓶颈 |

三处容易被旧资料带偏的细节：

- **查询缓存没了**。`query_cache_type`、`query_cache_size` 随 8.0 一起消失；`SQL_CACHE` 已移除，`SQL_NO_CACHE` 仍能解析但被标为 deprecated 且**完全无效**。被移除的理由是失效粒度太粗：任一写操作都会清掉整表缓存，写多的库反而更慢。现在 Server 与引擎之间只剩表定义缓存，缓存的是表结构而不是结果集。
- **连接复用走 `COM_RESET_CONNECTION`**（`mysql_reset_connection`）：清会话变量、临时表、事务状态，但保留连接本身，比重新握手便宜得多。服务端对应 `wait_timeout`（默认 **28800** 秒）与交互客户端用的 `interactive_timeout`。
- **`rows_examined` 是 Server 层口径**。覆盖索引、索引下推、change buffer 合并都会让「Server 看到的行数」与「引擎真正执行的行数」偏离，不能拿它直接反推成本。

按段定位比按经验猜更省时间，三组最容易错位的边界值得记住：

| 边界 | 谁负责 | 症状落在哪一侧 |
| :-- | :-- | :-- |
| analysis / preprocessor | 语法形状 / 查数据字典 | 语法残缺报前者的错，写错表名列名报后者的错 |
| optimizer / executor | 打算怎么做 / 实际做了什么 | `rows` 偏差属前者，回表次数与 handler 计数属后者 |
| executor / engine | Server 层口径 / 引擎真实读写 | `rows_examined` 与真实扫描量不一致 |

最后一条是「计划看着没问题但就是慢」的常见归属：问题往往在执行器与引擎之间，而不是优化器又选错了。

`SHOW PROCESSLIST` 的 `State` 列直接给出当前卡在哪一段（`Sending data`、`Waiting for table metadata lock`、`Creating sort index`），比 `Time` 列更有指向性；`Handler_read_*` 系列计数器则是引擎层实际读了多少行、按什么方式读的唯一直接证据，`EXPLAIN` 的 `rows` 只是估算。

## Execution Plan

执行计划就是优化器挑出来的那组操作，`EXPLAIN` 是它的文本投影。`EXPLAIN` 支持 `SELECT`、`DELETE`、`INSERT`、`REPLACE`、`UPDATE`；`EXPLAIN FOR CONNECTION <id>` 可以看另一个会话正在跑的计划；`FORMAT=JSON` 给出更细的代价信息，`FORMAT=TREE` 在 8.0.16 之后更贴近执行器的树形结构。

### 输出列怎么读

| 列 | JSON 名 | 含义 | 容易误读的点 |
| :--- | :--- | :--- | :--- |
| `id` | `select_id` | 查询块编号 | 同一 `id` 内自上而下即 join 顺序 |
| `select_type` | 无 | 该查询块的类型 | 见下表 |
| `table` | `table_name` | 这一行对应的表 | `<derived2>`、`<subquery3>` 是临时结果 |
| `partitions` | `partitions` | 命中的分区 | 为空表示没分区或未裁剪 |
| `type` | `access_type` | 访问方式 | 是最该先看的一列 |
| `possible_keys` | `possible_keys` | 理论上可用的索引 | 与实际选中的可能不同 |
| `key` | `key` | 实际选中的索引 | 可能是覆盖索引，不在 `possible_keys` 里 |
| `key_len` | `key_length` | 用到的索引前缀字节数 | 小于索引全长说明只用了一部分 |
| `ref` | `ref` | 与索引比较的列或常量 | 值为 `func` 时用 `SHOW WARNINGS` 看具体函数 |
| `rows` | `rows` | 预估扫描行数 | 是估算值，不是实测 |
| `filtered` | `filtered` | 该表条件过滤后的剩余百分比 | `rows × filtered` 才是交给下一表的行数 |
| `Extra` | 无 | 附加信息 | 覆盖、排序、临时表、join 算法都在这 |

`key` 与 `possible_keys` 不一致未必是坏事：如果查询要的列刚好都在另一个索引里，优化器会选它做索引扫描而不是回表——对 InnoDB 尤其常见，因为二级索引里带着主键值，`SELECT` 主键也算覆盖。

### type：从最好到最差

| type | 含义 | 典型场景 |
| :--- | :--- | :--- |
| `system` | 表只有一行（系统表） | `const` 的特例 |
| `const` | 至多一行匹配，查询开始时就读取 | 主键或唯一索引的等值查询 |
| `eq_ref` | 每次与前表的行组合只读一行 | 被驱动表走主键/唯一索引 join |
| `ref` | 读出所有匹配索引值的行 | 非唯一索引等值、或只用最左前缀 |
| `fulltext` | 使用 FULLTEXT 索引 | `MATCH() ... AGAINST()` |
| `ref_or_null` | 同 `ref`，额外补一次 `NULL` 查找 | 条件写成 `col = ? OR col IS NULL` |
| `index_merge` | 合并多个索引的结果 | `OR` 连接两个各自有索引的列 |
| `unique_subquery` | `IN` 子查询返回唯一值 | `IN (SELECT pk ...)` |
| `index_subquery` | `IN` 子查询返回非唯一值 | `IN (SELECT 普通索引列 ...)` |
| `range` | 索引范围扫 | `BETWEEN`、`>`、`IN` |
| `index` | 扫整棵索引树 | 覆盖索引但无过滤条件；比 `ALL` 好一点 |
| `ALL` | 全表扫 | 无可用索引 |

`index` 与 `ALL` 只差「扫索引还是扫表」，但因为索引页更小、且可能是覆盖索引，成本仍然低一档。看到 `index` 别急着认为没问题——它照样是线性成本。

### select_type：查询块的角色

| select_type | 含义 |
| :--- | :--- |
| `SIMPLE` | 不含 UNION 与子查询的简单查询 |
| `PRIMARY` | 最外层查询 |
| `UNION` | UNION 中第二个及之后的 SELECT |
| `DEPENDENT UNION` | 同上，但依赖外层查询的结果 |
| `UNION RESULT` | UNION 的结果集 |
| `SUBQUERY` | 子查询中的第一个 SELECT |
| `DEPENDENT SUBQUERY` | 同上，但依赖外层，**每行都要重算一次** |
| `DERIVED` | 派生表（FROM 子句里的子查询） |
| `DEPENDENT DERIVED` | 依赖其它表的派生表 |
| `MATERIALIZED` | 物化的子查询 |
| `UNCACHEABLE SUBQUERY` | 结果无法缓存、外层每行都要重算的子查询 |
| `UNCACHEABLE UNION` | 属于不可缓存子查询的 UNION 分支 |

`DEPENDENT SUBQUERY` 与 `UNCACHEABLE SUBQUERY` 是慢查询的高频标签：前者随外层行数线性放大，后者连结果复用都做不到。这两类通常应该改写成 join 或派生表。

### Extra 里的关键信号

| 值 | 含义 | 处置 |
| :--- | :--- | :--- |
| `Using index` | 覆盖索引，不回表 | 理想状态 |
| `Using index condition` | 索引条件下推，仍要回表 | 正常，说明 ICP 生效 |
| `Using where` | 服务端层再过滤 | 配合 `rows` 看过滤比 |
| `Using filesort` | 额外排序，未用索引顺序 | 排序量大时考虑加索引或改 `ORDER BY` |
| `Using temporary` | 建了临时表（不等于落盘） | `GROUP BY`/`DISTINCT`/`UNION` 常见，水位与落盘判定见 [Temp Table](/docs/CS/DB/MySQL/Temp_Table.md) |
| `Using join buffer (hash join)` | 无索引 join 走哈希 | 8.0.18 起的默认兜底 |
| `Using MRR` | 多范围读 | 随机回表被排序优化 |
| `Using index for skip scan` | 跳过索引前导列 | 8.0.13 起，前导列基数低时有效 |
| `Backward index scan` | 反向扫索引 | `ORDER BY ... DESC` 走索引 |
| `Impossible WHERE` | 条件恒假 | 检查逻辑或参数绑定 |
| `Select tables optimized away` | 由索引元信息直接得出结果 | `MIN()`/`MAX()` 走索引 |

## Cost Constants

优化器算钱用的单价存在两张表里，可以读也可以改。**改之前先想清楚：这些常数是出厂时按机械盘与单核性能定的，改错会让所有查询一起偏移。**

```sql
SELECT * FROM mysql.server_cost;
```

| cost_name | default_value | 含义 |
| :--- | ---: | :--- |
| `disk_temptable_create_cost` | 20 | 磁盘临时表创建 |
| `disk_temptable_row_cost` | 0.5 | 磁盘临时表每行 |
| `key_compare_cost` | 0.05 | 每次键比较（排序成本的主体） |
| `memory_temptable_create_cost` | 1 | 内存临时表创建 |
| `memory_temptable_row_cost` | 0.1 | 内存临时表每行 |
| `row_evaluate_cost` | 0.1 | 每判定一行条件（CPU） |

```sql
SELECT * FROM mysql.engine_cost;
```

| engine_name | device_type | cost_name | cost_value | default_value |
| :--- | ---: | :--- | ---: | ---: |
| `default` | 0 | `io_block_read_cost` | NULL | 1 |
| `default` | 0 | `memory_block_read_cost` | NULL | 0.25 |

读这两张表的正确姿势是看比例而不是看绝对值：内存页比磁盘页便宜 4 倍，磁盘临时表比内存临时表贵 20 倍、每行贵 5 倍。如果你的存储是 NVMe 且全闪存，把 `io_block_read_cost` 从 1 降到 0.25 左右有时能让优化器更愿意走索引；但更常见的情况是——这个坑不值得动，先把统计信息和索引弄对。

`cost_value` 为 `NULL` 表示使用 `default_value`；`device_type` 只有 0 表示不区分设备类型，要区分就得先在 `mysql.engine_cost` 里插入对应 `(engine_name, device_type)` 的行。

## Optimizing for InnoDB Tables

### Optimizing InnoDB Transaction Management

事务优化的本质是找「事务特性的内存与 IO 开销」和「业务写入量」之间的平衡点：每秒提交几千次和几小时提交一次，坏的地方不一样。

**默认 `autocommit=1` 在繁忙写入场景是性能限制项。** 因为 `innodb_flush_log_at_trx_commit=1` 时每次提交都要把 redo 刷到盘，每秒可提交次数被存储设备的写 IOPS 直接封顶。把若干相关写操作包进一个事务（`SET autocommit=0` 或 `START TRANSACTION` ... `COMMIT`），能把这几次刷盘合并成一次。

反过来，**纯读的事务应该让 `autocommit` 打开**，InnoDB 才能把它识别成只读事务并少做版本与锁相关的工作。

**大事务的回滚比正向执行更慢，而且杀不掉。** 插/改/删几百万行之后想回滚，代价可能是正向操作的好几倍——回滚要按 undo 逆向逐条恢复，且是随机访问；`KILL` 掉进程也没用，下次启动时会从断点继续回滚。避免它的三条路：

- 加大 buffer pool，让改动尽量在内存里完成，减少回滚时要读的页。
- 保持 `innodb_change_buffering=all`（默认值），让二级索引的插入、更新、删除都先进 change buffer。
- 把一个大操作拆成多次提交，每批一个可控的行数。

真炸了之后能做的也就是：扩 buffer pool 让回滚变成 CPU-bound 跑完，或者极端情况下用 `innodb_force_recovery` 启动把数据先导出来。

**刷盘策略的取舍。** 能接受意外宕机丢最后若干次提交，就把 `innodb_flush_log_at_trx_commit` 设为 0（每秒刷一次，不保证），这是最直接的一档性能换持久性。

**长事务的四个连带影响**，它们不出现在这条 SQL 的执行计划里，却会让整库变慢：

| 影响 | 机制 |
| :--- | :--- |
| undo 无法回收 | 老事务的读视图还在，purge 线程不敢清理它之后产生的 undo |
| 版本链变长 | `READ COMMITTED`/`REPEATABLE READ` 读到被改过的行时，要沿 undo 回溯更长的链 |
| 覆盖索引失效 | 长事务改过的表，其他事务的查询不再能用覆盖索引，必须回表取真实值 |
| 二级索引回查 | 二级索引页的 `PAGE_MAX_TRX_ID` 太新、或记录被 delete-mark，InnoDB 要回聚簇索引确认可见性 |

覆盖索引失效这一条最反直觉：索引没变，查询也没变，只因为另一个会话里有个长事务在改这张表，原本的覆盖索引查询就退化成回表查询。

### Table Size, Fragmentation and Online DDL

大表的代价是双份的：读写同时消耗 IO 与 CPU，而且 DDL 窗口越来越难排。对策只有两条——**拆**（分库分表）或**回收空洞**。

`DELETE` 是逻辑删除：行被标记为可复用，空间并不会立刻还给操作系统，要等后续插入复用；长期增删之后数据页会变得分散，扫描同样行数要读更多页。判断标准是空间利用率，低到影响扫描时用重建表回收：

```mysql
ALTER TABLE t ENGINE = InnoDB;
```

这条语句在 8.0 之后走 Online DDL，重建期间仍允许增删改。它的内部可以拆成四步：扫描原表数据页写入临时文件 → 期间并发修改记入 row log → 临时文件生成后把 row log 回放上去 → 用新文件替换旧表数据。理解这四步就能判断风险点：row log 大小取决于重建期间的写入量，写入越猛越容易先把磁盘写满。

大事务与它们是同一条线上的问题：长时间持有 undo 与锁，拉长 purge 落后与主从延迟，回滚代价还随时长线性增长——具体的四个连带影响见上文 `Optimizing InnoDB Transaction Management`。

## Performance Schema

Performance Schema 是 MySQL 内置的低开销观测层，全内存、不落盘。理解它只需要两个概念：

- **instrument（采集点）**：被埋点的代码位置。例如要观测元数据锁，就打开 `wait/lock/metadata/sql/mdl`。
- **consumer（消费表）**：存放采集结果的地方。开了 instrument 而不开 consumer，数据采了但没人收。

表按生命周期分四族：`setup_*` 配置、`*_current` 当前状态、`*_history` 短历史、`*_history_long` 长历史，另有 `*_summary_*` 做聚合。

| 事实 | 9.7 现状 |
| :--- | :--- |
| 默认是否开启 | 开启，但绝大多数 instrument 关闭 |
| 默认开启的埋点 | 全局、线程、语句、事务；8.0 起增加元数据锁与内存 |
| 存储引擎 | `PERFORMANCE_SCHEMA`，数据全在内存 |
| 自身不被采集 | `mysql`、`information_schema`、`performance_schema` 三个库不埋点 |
| `*_history` 容量 | 每线程最近 10 个事件 |
| `*_history_long` 容量 | 每线程最近 10000 个事件 |
| SQL 文本与 digest 截断 | 各 1024 字节，超出右截断 |

开销来自埋点本身：`setup_instruments` 全开会让简单查询慢几倍。正确用法是按诊断目标逐项打开——排查锁就开 `wait/lock`，排查 IO 就开 `wait/io/file`，查完关掉。

## What Limits MySQL's Performance?

最常见的瓶颈是 CPU 饱和，而不是 IO。原因在于 MySQL 的一条查询默认只用到一个核：慢查询是「一个核跑很久」，高并发是「很多查询抢核」。

两个目标对应两种硬件取向：

- **低延迟**：靠单核性能。单条查询再快也只能用一个 CPU 的算力。
- **高吞吐**：靠核数。能同时跑的查询越多，多核越有用。

如果负载用不满所有核，多出来的核会被后台任务吃掉——purge、刷脏页、网络收发——但这些相对查询执行是小数。

**IO 饱和仍然会发生，但比过去少得多。** SSD 比机械盘快一个数量级（10~20 倍），「数据不在内存就去查盘」这条惩罚被削弱了，所以当代 MySQL 的性能问题更多是「查询本身写得重」而不是「盘太慢」。

**内存的目的不是装下数据，而是避免磁盘 IO。** 一次逻辑读若命中 buffer pool，就没有物理读；读可以被缓存完全吸收，写不行——写只能被延迟和合并，迟早要落盘。

缓存对写的两个真实贡献：

- **多写一次刷**：同一个数据页在内存里被改多次，只有最后一次落盘，中间所有修改都合并掉了。
- **IO 合并**：多个不同位置的小修改相邻时，可以合并成一次更大的物理写。

这也解释了为什么 `innodb_flush_log_at_trx_commit`、`sync_binlog`、`innodb_io_capacity` 这几个参数总是在「延迟写入」和「宕机丢数据」之间谈判——它们调节的正是「合并多少、什么时候认账」。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Optimizer](/docs/CS/DB/MySQL/Optimizer.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [memory](/docs/CS/DB/MySQL/memory.md)
- [Transaction](/docs/CS/DB/MySQL/Transaction.md)
- [Experiences](/docs/CS/DB/MySQL/Experiences.md)

## References

1. [MySQL 9.7 Reference Manual: Optimization](https://dev.mysql.com/doc/refman/9.7/en/optimization.html)
2. [MySQL 9.7 Reference Manual: EXPLAIN Output Format](https://dev.mysql.com/doc/refman/9.7/en/explain-output.html)
3. [MySQL 9.7 Reference Manual: Optimizer Cost Model](https://dev.mysql.com/doc/refman/9.7/en/cost-model.html)
4. [MySQL 9.7 Reference Manual: Performance Schema](https://dev.mysql.com/doc/refman/9.7/en/performance-schema.html)
