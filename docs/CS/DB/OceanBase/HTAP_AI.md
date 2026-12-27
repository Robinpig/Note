# HTAP_AI

> [!IMPORTANT]
> 本文以 **社区版 4.4.2 LTS** 为主基线，4.5 / 4.6 / 5.0 的增量单列说明。

## What Fusion Means

4.4.2 是「TP/AP 大融合 LTS」：在一条版本线上同时集成 4.2.5 LTS 的事务处理能力与 4.3.5 LTS 的分析处理能力。

![图 7. HTAP 与 AI：读法——先看能力在不在你的版本线里，再看资源隔离是否真的把两类负载分开](./img/ob-htap-ai.svg)

但「同一集群既能 TP 又能 AP」不等于「两者互不影响」：

| 说法 | 事实 |
|---|---|
| 一套集群同时跑交易和报表 | 可以，但 AP 查询照样争 CPU 与内存 |
| 隔离靠什么 | 租户 + 资源池，靠 Unit 的 CPU/内存配额 |
| 需要两套存储吗 | LTS 不需要；4.6 起可加列存副本获得物理分工 |

所以落地的常见形态是：**TP 租户 + AP 租户**，或不同 Zone 承担不同负载。混淆这两种说法，会在规划阶段就埋下「报表跑起来把交易拖慢」的隐患。

## Analytical Path

分析查询在行存上跑得慢，原因是扫描要读整行。优化手段分三层：

1. **减少扫描**：分区裁剪、Skip Index（4.6）跳过不可能命中的块。
2. **换物理形态**：列存副本（4.6）让同一份数据有行存与列存两种布局，分析走列存。
3. **并行**：PX 并行执行，把大查询拆到多节点。

前两层省 IO，第三层省时间但吃资源。三者叠加才会得到「报表不再拖慢交易」的结果，单靠并行往往只是把压力放大到全集群。

## Version Deltas

| 版本 | HTAP / AI 相关增量 |
|---|---|
| 4.4.0 | 支持 Shared-Storage，引入独立 LogService |
| 4.4.2 | TP/AP 大融合 LTS（4.2.5 + 4.3.5 能力合并） |
| 4.5.0_CE | 面向 AI 场景的敏捷迭代 |
| 4.6.0 | 原生 SQL 混合检索、HNSW/IVF 向量索引、列存副本与强一致读路由、Skip Index、Append-Only 表与 Compaction TTL、Recursive CTE、物化视图、Iceberg / REST Catalog、`caching_sha2_password`、OBKV 弱读与 TTL、OBCDC 增量同步 |
| 5.0.1 | 4.6.0 的延续版本 |

社区版本页还提到 4.6.0 的若干量化收益（如复制表查询提升、内存分配效率提升）。这类数字与具体负载强相关，选型时应以自己的 POC 为准，不直接引用。

## Native Hybrid Search

4.6 起提供原生 SQL 混合检索接口，支持多模态融合查询，并增强 HNSW / IVF 向量索引：

```sql
-- 结构化过滤 + 向量召回写在同一个计划里
SELECT id, title, l2_distance(embedding, ?) AS dist
FROM docs
WHERE tenant_id = ? AND created_at > ?
ORDER BY dist
LIMIT 10;
```

与 Doris、Valkey 的路线类似：把过滤与召回放进同一个执行计划，**顺序决定成本**——先过滤再算距离，比先算距离再过滤便宜一个数量级。这也是为什么同一条 SQL，加了合适的过滤条件可能快百倍。

## Resource Isolation For Mixed Loads

混合负载的隔离做在三处，缺一处就会互相干扰：

| 位置 | 手段 | 效果 |
|---|---|---|
| 租户 | 独立 Unit 配额 | 限制 CPU/内存上限 |
| Zone | 负载分 Zone 部署 | 物理隔离 IO |
| 会话/语句 | 资源组与并发限制 | 限制单类查询的资源占用 |

只用租户隔离时，AP 租户跑满仍会通过共享的 IO 与网络影响 TP 租户，所以「同一集群」的隔离强度上限取决于是否真的把 Zone 与 IO 分开。

## AI Roadmap Boundary

三条边界要清楚，否则容易把「能向量检索」误解为「能替代向量数据库」：

1. **能力边界**：4.6 的混合检索是「数据库内建索引 + SQL 接口」，不是独立的向量数据库产品，规模与生态按数据库标准衡量。
2. **版本边界**：这些能力在 LTS 之外的敏捷线，生产采用前须确认版本线与支持策略。
3. **隔离边界**：向量索引同样吃内存与 CPU，与 TP 负载共集群时必须按上面的三层隔离规划。

## Reading Path

| 想确认的事 | 读哪一页 |
|---|---|
| 列存副本与行存的关系 | [Storage](/docs/CS/DB/OceanBase/Storage.md) |
| 租户配额怎么给 AP 划资源 | [Tenants](/docs/CS/DB/OceanBase/Tenants.md) |
| 存算分离怎么影响弹性 | [Architecture](/docs/CS/DB/OceanBase/Architecture.md) |
