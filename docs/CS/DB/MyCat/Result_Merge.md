# Result Merge

> [!IMPORTANT]
> 本页以 **MyCAT 1.6-RELEASE** 的出厂行为为基线；MyCAT2 走 Calcite 物理计划、归并语义不同，单独标注。文中不引行号，涉及源码类名处标注可核实程度。

## Introduction

分片把「一条 SQL」放大成「N 条 SQL + 一次归并」，真正的天花板不在路由，而在归并：路由只决定打到哪几个分片，归并决定**中间件要占多少内存、要把多少行拉回进程**。这一页回答三件事：一条带 `ORDER BY` 的查询在中间件里怎么合成有序流、聚合为什么必须拆开重算、`LIMIT` 跨库时为什么会变成 N 倍放大。

归并的位置在五段流水线的最后：各分片返回的结果集先进归并器，合成单一结果流再按 MySQL 协议回给客户端。

![图 1. 归并与跨分片放大：读法——上方是 N 个分片各自返回的结果集；中间归并器分两条路：可下推的聚合与纯流式投影走流式（逐行过，常驻内存小），需要全局有序或全局分页的走物化（先攒齐再排，内存与 N 同阶）；下方是跨库 LIMIT 的 N 倍放大——每个分片都得取 offset+limit 行，中间件才有可能截出正确的窗口](./img/mycat-merge.svg)

## Why Merge Is the Real Ceiling

设一条查询命中 N 个分片、返回 m 行：

- **网络与解析成本**按 N 线性增长：N 个后端连接、N 次往返、N 份结果报文。
- **中间件驻留行数**取决于归并策略：流式归并只驻留「每个分片当前一行」，物化归并驻留 m 行。
- **正确性成本**在跨库 `ORDER BY` + `LIMIT` 上突然跳一档：为了截出全局前 k 行，每个分片必须先给出自己的前 k 行，再在中间件做 k 路归并。

所以 MyCAT 的两条经验判据都非常朴素：**能下推就下推**（把 `WHERE`、`GROUP BY`、部分 `LIMIT` 压到分片），**不能下推就限定 N**（分片数一多，归并内存与排序成本同时失控）。

## Two Merge Strategies

### 流式归并

分片结果按行流入归并器，逐行输出，不在中间件攒全量。适用条件：分片间没有全局顺序要求，或顺序可由分片本地产生。典型场景是纯投影 + 过滤、以及「分片内已有序、中间件只做多路归并」的 `ORDER BY 分片列`。

流式归并的内存上界是「每分片一行 + 排序堆」，与结果总行数无关——这是 MyCAT 能把大结果集跑下来的唯一原因。

### 物化归并

需要全局视图时只能先攒齐：跨分片 `ORDER BY` 非分片列、`GROUP BY` 非分片列、`DISTINCT`、`UNION` 去重、跨库分页的最终截断。物化归并把结果攒在中间件内存里，1.6 起聚合计算可落到 Direct Memory（堆外）以缓解大结果集压力，但上界仍在中间件进程。

> [!WARNING]
> 物化归并的内存不进 MySQL 的账本，也不进客户端的账本。分片数从 4 扩到 16 时，同一查询的中间件驻留内存可能翻两番——**扩容前先压测归并侧内存**，而不是只看后端 QPS。

## ORDER BY Across Shards

跨分片排序在归并器里是一次 **k 路归并**（k = 命中分片数）：每个分片的结果流各自有序，归并器用一个大小为 k 的堆反复取最小队头，逐行吐出全局有序流。

这解释了三个常见现象：

- **`ORDER BY 分片列` 便宜**：分片内本地有序即可，中间件只做 k 路合并，无需物化。
- **`ORDER BY 非分片列` 贵**：分片内无序，归并器要么各分片全量返回后在中间件排序（物化），要么退化成「先全收起再排」。
- **`ORDER BY` + 乱序大结果集 + 小 `LIMIT`** 是最坏组合：中间件为了前 10 行可能要收下 10 万行。

## Aggregation Semantics

聚合能否二次合并，取决于函数是否**可结合**：

| 函数形态 | 能否在分片先算再合并 | 陷阱 |
| :--- | :--- | :--- |
| `count(*)`、`sum(x)`、`max`、`min` | 能，直接对各分片结果再算一次 | `sum` 的类型宽度要够，分片先算可能溢出 |
| `avg(x)` | **不能直接合并** | 必须改写成 `sum(x) / count(x)` 两列分别归并后再相除 |
| `count(distinct x)` | 只能合并「去重集合」 | 中间件要为每个分组维护一个集合，内存按基数走 |
| `group by 非分片列` | 需要上层再分组 | 分片先做局部 group by，中间件做二次分组（map-reduce 形态） |
| `having` | 只能在上层做 | 局部 group by 之后的条件依赖全局聚合值，不能下推 |

## LIMIT Across Shards

跨库分页是 MyCAT 最容易被误判为「性能问题」的正确性问题。要正确返回第 `offset+1` 到 `offset+limit` 行，中间件必须让每个分片返回**自己的前 `offset+limit` 行**，再归并截断：

```
客户端: SELECT ... ORDER BY c LIMIT 100000, 10
分片改写: SELECT ... ORDER BY c LIMIT 0, 100010   （N 个分片各取 100010 行）
归并:      k 路归并后截掉前 100000 行，取 10 行
```

于是深翻页的代价是 `N × (offset + limit)` 行——`LIMIT 1000000, 10` 打到 8 个分片就是 800 万行的搬运。可行对策只有两类：**改成按键游标翻页**（`WHERE 分片键 > last ORDER BY 分片键 LIMIT 10`，可精确路由到单分片），或**业务侧收敛深翻页**。

`ORDER BY` 与 `LIMIT` 可以分开下推，但不能各自独立下推：只下推 `LIMIT` 会让结果错，只下推 `ORDER BY` 不能减少搬运。

## UNION and DISTINCT

`UNION` 在 1.6 里按集合语义归并，`UNION ALL` 直接拼接。`UNION`（去重）与 `DISTINCT` 都要在中间件维护去重集合——内存按结果基数走，和 `count(distinct)` 是同一个约束。分片数多、基数高时，这两个算子比 `ORDER BY` 更容易把中间件拖死。

## Distributed Aggregation in MyCAT2

MyCAT2 把归并交给 Calcite 生成的物理执行计划，聚合与排序变成计划里的算子节点，能否下推由优化器按代价决定，而不是像 1.6 那样由路由阶段硬编码规则。语义结论不变（`avg` 仍要拆、`count(distinct)` 仍要集合），但「哪些查询会被物化」变得依赖统计信息——这也是 MyCAT2 与 1.6 在压测里表现不一致的常见原因。

## Failure Signatures

| 表象 | 归并侧的根因 | 先看什么 |
| :--- | :--- | :--- |
| 中间件 OOM / 长时间 Full GC | 物化归并攒全量 | 慢日志里带 `ORDER BY`/`GROUP BY` 非分片列、`UNION`、`DISTINCT` 的语句 |
| 单条查询后端耗时正常、端到端很慢 | 归并侧排序或 k 路堆 | 命中分片数与返回行数之比 |
| 深翻页越翻越慢 | `N × (offset+limit)` 放大 | `LIMIT` 的 offset 值、分片数 |
| 聚合结果偏高或偏低 | `avg` / `count(distinct)` 被错误下推 | 是否出现「分片先 avg 再平均」这类改写 |

## Links

- [MyCat](/docs/CS/DB/MyCat/MyCat.md)
- [SQL_Routing](/docs/CS/DB/MyCat/SQL_Routing.md)
- [Sharding_Rules](/docs/CS/DB/MyCat/Sharding_Rules.md)
- [Concept: Shard](/docs/CS/DB/Concept/Shard.md)

## References

1. [MyCATApache/Mycat-Server](https://github.com/MyCATApache/Mycat-Server)
2. [MyCAT 官方网站 · 关键特性](https://www.mycat.org.cn)
3. [MyCATApache/Mycat2](https://github.com/MyCATApache/Mycat2)
