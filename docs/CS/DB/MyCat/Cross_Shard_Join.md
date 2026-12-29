# Cross-Shard Join

> [!IMPORTANT]
> 本页以 **MyCAT 1.6-RELEASE** 为基线，hint 语法取自官方文档（`/*!mycat:catlet=... */`）。MyCAT2 的跨库 join 由 Calcite 优化器与 BKAJOIN 负责，另节说明。

## Introduction

跨库 join 是分片中间件能力上限的分水岭：能做到「所有 join 都正确」，做不到「所有 join 都高效」。MyCAT 的答案是五条路径，按代价从低到高排：**让数据不跨库**（ER 分片、全局表两条）→ **让中间件按分片键改写**（同分片 join）→ **让一条语句在中间件里做归并式 join**（ShareJoin hint）→ **让一段自定义逻辑在中间件里跑**（Catlet）。五条路径的正确性与成本完全不同，选错的表现是「结果对但慢十倍」或「快但对不上」。

![图 1. 跨库 join 的五条路径：读法——自上而下代价递增；最上面两条让 join 不跨库（ER 子表跟父表同分片、全局表每分片全量），第三条把跨库 join 交给中间件的归并式执行，第四条允许用自研逻辑替换执行；越往下中间件介入越深，可预测性越差](./img/mycat-join.svg)

## Path 1: ER Sharding (childTable)

父表与子表**用同一个分片列**、落到同一分片，join 就在分片内完成——这是唯一「零中间件成本」的方案。schema.xml 里用 `childTable` 声明子表并指定 `joinKey`，父表插入时 MyCAT 会把子表数据一并路由。

- 前提：父子表必须有天然相同的分片维度（订单 + 订单明细按订单 ID）。
- 代价：子表不能独立分片、不能独立扩容；子表的所有查询都必须带分片键，否则退化为广播。
- 边界：**多级 childTable**（三级以上）会显著增加路由复杂度与写入开销，官方建议不超过两层。

## Path 2: Global Table

`type="global"` 的表在每个分片都存一份全量（字典表、配置表），任意 join 都变成分片内 join。

- 前提：表小（千行级）、写少、一致性要求可放宽。
- 代价：每次写要广播到所有分片，写放大 = 分片数；一致性靠「双写 + 后台一致性检查」（`useGlobleTableCheck` 打开后由后台线程比对各分片行数与 CRC）。
- 边界：**全局表不是复制表**，没有主从概念，任何一次广播写失败都会留下分片间不一致，需要人工修。

## Path 3: Same-Shard Join

两张分片表用同一套分片算法与同一列，join 条件又正好是分片列时，路由能把两张表都定位到同一分片，join 在 MySQL 内完成。这是**最容易被误认为「MyCAT 支持任意 join」**的一档：它依赖分片列在 join 条件里出现，`a.id = b.other_id` 这类跨维度的条件会直接掉到下一档。

## Path 4: ShareJoin (hint)

给一条 SQL 加 hint，让 MyCAT 把跨库 join 拆成「分别取两侧数据、在中间件做归并式 join」：

```sql
/*!mycat:catlet=io.mycat.catlets.ShareJoin */
select a.*, b.name from orders a join users b on a.user_id = b.id
```

- 工作机制：按 join key 把一侧结果分批拉回、另一侧按键回查，在中间件做 hash 匹配；本质是**中间件侧的 nested-loop/hash join**。
- 收益：把「必须改写业务 SQL」变成「加一个 hint」。
- 边界：参与 join 的数据量受中间件内存约束；大表 join 大表会把中间件变成内存瓶颈；分页与排序在 join 之后还要再归并一次（见 [Result_Merge](/docs/CS/DB/MyCat/Result_Merge.md)），成本叠加。

## Path 5: Catlet

Catlet 是 MyCAT 的「中间件内自定义执行单元」：实现指定接口后打包进 MyCAT，用 hint 指定类名（`ShareJoin` 本身就是出厂 Catlet 之一）。它把「跨库 join 怎么做」的决策权交给开发者。

- 适用：ShareJoin 覆盖不了的形态（多维 join、外部服务回查、特殊聚合）。
- 代价：逻辑在中间件进程内跑，出错即全局；升级 MyCAT 要重新验证自定义 Catlet；可观测性比普通 SQL 差。

## Decision Order

排查「join 为什么慢 / 为什么错」时按这个顺序问：

1. join 条件里有没有**共同的分片列**？有 → 应该走同分片 join，检查路由是否真的收窄（是不是被广播了）。
2. 父子关系是否天然同维？是 → 改 ER 分片，一劳永逸。
3. 小表字典？是 → 全局表。
4. 前三条都不成立 → 才考虑 ShareJoin / Catlet，并接受「中间件内存与延迟」的代价。

**最后一条经验**：跨库 join 的多数「性能问题」其实是**路由问题**——广播之后每条 SQL 都打全分片，join 慢只是表象。

## What MyCAT2 Changes

MyCAT2 把 join 交给 Calcite：优化器按代价选择 join 顺序与算法（含 BKAJOIN），并支持全局二级索引来减少广播。语义边界不变（跨实例的 join 仍需中间件搬运数据），但「哪些 join 能下推」从硬编码规则变成代价决策，因此同一 SQL 在 1.6 与 2.x 上的执行计划可能完全不同——迁移时必须重跑执行计划而不是只跑结果比对。

## Failure Signatures

| 表象 | 根因 | 先看什么 |
| :--- | :--- | :--- |
| join 结果正确但极慢 | 广播 + 中间件 join | 命中分片数（应为 1 却为 N） |
| 子表写入变慢 | 多级 childTable 或全局表广播 | childTable 层数、全局表写频率 |
| 全局表分片间不一致 | 广播写部分失败 | `useGlobleTableCheck` 的报告、各分片 CRC |
| ShareJoin 触发 OOM | 参与 join 的数据量超过中间件内存 | 两侧结果行数、是否同时带排序 |
| 迁移到 2.x 后结果不一致 | join 语义/执行计划变化 | 两版执行计划与 `EXPLAIN` 输出 |

## Links

- [MyCat](/docs/CS/DB/MyCat/MyCat.md)
- [SQL_Routing](/docs/CS/DB/MyCat/SQL_Routing.md)
- [Sharding_Rules](/docs/CS/DB/MyCat/Sharding_Rules.md)
- [Result_Merge](/docs/CS/DB/MyCat/Result_Merge.md)

## References

1. [MyCATApache/Mycat-Server](https://github.com/MyCATApache/Mycat-Server)
2. [MyCAT 官方网站](https://www.mycat.org.cn)
3. [MyCATApache/Mycat2](https://github.com/MyCATApache/Mycat2)
