## Introduction

优化器不知道表里有什么，它只知道**统计信息说了什么**。一条索引明明可用却不被选中，绝大多数时候不是优化器有 bug，而是它手里的三个数——记录数、选择率、过滤比例——已经和真实数据脱节。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2`（`storage/innobase/handler/ha_innodb.cc` 的 stats 参数、`sql/sql_analyze.cc` 的直方图实现） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10） |
| 核实日期 | 2026-12-25 |

## Mental Model

![图 1. 统计信息的一生：上层是采集端（变更计数 → 超过约 10% 触发 → 采样 20 个索引页 → 异步执行），中层是三张落盘表的各自职责，下层是优化器实际消费的三个数（records、selectivity、filtered）。](img/mysql-stats-flow.svg)

读法：**采集是采样的、存储是持久化的、消费全在优化器**。三步里任何一步错位，症状都长成同一副样子——「选错索引」，所以排查必须按 ①→③ 的顺序倒查，而不是直接怀疑优化器。

## Collection

InnoDB 的统计信息不是「实时真值」，而是**在合适的时机、采少量页**估算出来的。

| 参数 | 默认 | 含义 |
| :--- | :-- | :-- |
| `innodb_stats_persistent` | ON | 统计落盘到 `mysql.innodb_*_stats`，重启不丢 |
| `innodb_stats_persistent_sample_pages` | 20 | 持久化统计每次采样的索引页数 |
| `innodb_stats_transient_sample_pages` | 8 | 非持久化（内存）统计的采样页数 |
| `innodb_stats_auto_recalc` | ON | 变更行数超过约 10% 时异步重算 |
| `innodb_stats_on_metadata` | OFF | 查 `information_schema` 时是否顺手刷新统计 |

三处容易被误读：

- **20 页不是 20%**。16KB 页 × 20 = 320KB 的采样量，对一张几百万行的表连千分之一都不到；对一张百来页的小表则等于全表扫描。同一条查询在小库上计划正确、上了量就翻转，往往就是这个原因。
- **`innodb_stats_on_metadata` 默认 OFF**。老资料里「查 `information_schema.TABLES` 会触发统计更新」说的是 5.6 之前的行为；现在查元数据不会替你刷新统计。
- **自动重算按变更比例触发，不按时间**。一张只读表统计可以永远不更新，而一张高频写入的表可能刚算完就又过时——`STATS_AUTO_RECALC`、`STATS_SAMPLE_PAGES` 可以在建表时按表覆盖这两个默认。

这三个默认值都可以按表覆盖，写在建表语句里比全局调参安全得多：

```sql
CREATE TABLE orders (
  ...
) ENGINE=InnoDB
  STATS_PERSISTENT=1
  STATS_AUTO_RECALC=1
  STATS_SAMPLE_PAGES=64;
```

`STATS_SAMPLE_PAGES` 只对持久化统计生效，且上限受 `innodb_stats_persistent_sample_pages` 之外的独立约束；对写多读少的大表，把它调到 64～128 通常就够，再多只是拖慢后台重算。

采样之外还有一条精确路径：**index dive**。等值条件里的 range 数不超过 `eq_range_index_dive_limit`（默认 200）时，优化器会真的去索引里数不同值，结果精确，代价是一次索引扫描；超过 200 就退回统计估算，因为再 dive 下去估计划的成本会追上执行本身。

## Storage

统计落在三处，各自回答一个问题：

| 位置 | 内容 | 谁写 |
| :-- | :-- | :-- |
| `mysql.innodb_table_stats` | `n_rows`、聚簇索引页数、其它索引总页数 | 采样重算 |
| `mysql.innodb_index_stats` | 每个索引前缀的不同值个数（`n_diff_pfx01`…）、叶页数与 `sample_size` | 采样重算 |
| `information_schema.COLUMN_STATISTICS` | 列的直方图，JSON 格式 | `ANALYZE TABLE ... UPDATE HISTOGRAM` |

`innodb_index_stats` 里的 `sample_size` 是排查时最该先看的一列：它告诉你这次统计到底采了多少页。若它是 20，而表有几十万页，就不要指望 `n_diff_pfx` 有多准。

`information_schema.STATISTICS` 里的 `CARDINALITY` 就是 `n_diff_pfx` 的投影，两者一致性可以互相印证：`SHOW INDEX FROM t` 看到的基数，本质上是采样结果，不是 `COUNT(DISTINCT)`。

一个易踩的细节：`innodb_stats_include_delete_marked` 默认 OFF，统计时**不把带 delete-mark 的行算进去**。批量删除但尚未 purge 的表，`n_rows` 会比 `SELECT COUNT(*)` 小，这是设计如此，不是统计坏了。

## Histograms

直方图是 8.0 才有的另一套统计，和上面的索引统计**不共享存储、也不共享更新时机**。

![图 2. 两条估选择率的路：上层是 `eq_range_index_dive_limit` 划分的 index dive 与统计估算，直方图只服务无索引列；中层是 singleton 与 equi-height 两种桶型的差别；下层是三个容易被当成 bug 的行为（不自动更新、内存超限降级采样、索引列上不参与）。](img/mysql-stats-histogram.svg)

| 桶型 | 切法 | 适用 |
| :-- | :-- | :-- |
| `singleton` | 每个不同值一桶（上限 1000） | 低基数列：状态、类型、枚举 |
| `equi-height` | 每桶行数相等（默认 100 桶） | 高基数列：金额、时间、ID 段 |

用法固定成两句：

```sql
ANALYZE TABLE orders UPDATE HISTOGRAM ON status, amount WITH 64 BUCKETS;
ANALYZE TABLE orders DROP HISTOGRAM ON status, amount;
```

三个行为值得记住：

1. **不会自动更新**。数据变了直方图还是旧的，得再跑一次 `ANALYZE`；没有「自动重算」这回事。
2. **会降级**。生成时若超出 `histogram_generation_max_mem_size`（默认 20MB），会退化为采样统计，结果里带 `sampling-rate` 字段，精度随之下降。
3. **对索引列基本无效**。列上有索引时优化器优先用 index dive 或索引统计，直方图不参与——给索引列建直方图通常是白建。

`COLUMN_STATISTICS` 的 JSON 里 `histogram-type`、`buckets`、`null-values`、`last-updated` 四个字段，就是判断「这份统计还能不能信」的全部依据。

## Debugging a Wrong Plan

「明明有索引却不走」按这个顺序查，比反复加 `FORCE INDEX` 更快找到根：

1. `EXPLAIN ANALYZE` 比对估算与实测行数。差一个数量级以上，就是统计问题，不是计划问题。
2. `SHOW INDEX FROM t` 看 `CARDINALITY`，与 `SELECT COUNT(DISTINCT col)` 比。差得离谱说明采样不足或统计过期。
3. 查 `mysql.innodb_index_stats` 的 `last_update` 与 `sample_size`：统计多久没算了、采了多少页。
4. 手动 `ANALYZE TABLE t` 再看计划。计划翻转就确认是统计；没翻转则说明问题在代价常数或访问路径枚举，转到 [Optimizer](/docs/CS/DB/MySQL/Optimizer.md)。
5. 仍不合理才考虑 `FORCE INDEX`、改写查询或补索引——这三条都是绕过优化器，不解决根因。

倾斜列另有一条路：建 `equi-height` 直方图让优化器知道「95% 的行都是同一个值」。但对索引列无效，所以它解决的是 `WHERE` 里没有索引可用时的过滤估算。

### One Worked Example

一张 500 万行的表，`status` 列 95% 是 `'done'`：

| 现象 | 数值 | 结论 |
| :-- | :-- | :-- |
| `SHOW INDEX` 里 `idx_status` 的 `CARDINALITY` | 3 | 采样只看到 3 个不同值 |
| 真实 `COUNT(DISTINCT status)` | 3 | 基数本身没错 |
| `WHERE status='done'` 的 `EXPLAIN` `rows` | 约 1.6 万 | 优化器以为只有 0.3% 命中 |
| 实际命中行数 | 约 475 万 | 差 300 倍 |
| 计划 | `ref` 走 `idx_status` 再回表 | 回表次数被严重低估 |

这时 `ANALYZE TABLE` 不会救你——基数是对的，错的是「均匀分布」这个隐含假设。正确处置是把查询改成走覆盖索引、或干脆不让优化器选这条索引（`WHERE status='done' AND id > ?` 的游标分页），而不是反复重算统计。

## Anti-patterns

| 做法 | 为什么错 |
| :-- | :-- |
| 高峰期定时 `ANALYZE TABLE` 全库 | 采样本身要读索引页，全库重算会持续占用 IO；按表按需更划算 |
| 把 `innodb_stats_persistent_sample_pages` 调到几百 | 精度上去了，但每次重算的代价同步上升，写多的库会把后台线程拖住 |
| 关掉 `innodb_stats_auto_recalc` 靠人工 `ANALYZE` | 变更频繁的表会长期用过期统计；除非你有明确的调度 |
| 给索引列建直方图 | 优化器根本不用它 |

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Optimizer](/docs/CS/DB/MySQL/Optimizer.md)
- [Optimization](/docs/CS/DB/MySQL/Optimization.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [B-Tree](/docs/CS/DB/MySQL/B-Tree.md)

## References

- [MySQL 9.7 Reference Manual: InnoDB Persistent Statistics](https://dev.mysql.com/doc/refman/9.7/en/innodb-performance-optimizer-statistics.html)
- [MySQL 9.7 Reference Manual: Optimizer Statistics](https://dev.mysql.com/doc/refman/9.7/en/optimizer-statistics.html)
- [MySQL 9.7 Reference Manual: ANALYZE TABLE](https://dev.mysql.com/doc/refman/9.7/en/analyze-table.html)
- [MySQL 9.7 Reference Manual: The column_statistics Table](https://dev.mysql.com/doc/refman/9.7/en/information-schema-column-statistics-table.html)
