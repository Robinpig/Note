## Introduction

MQL（MongoDB Query Language）是面向文档的查询语言：`find` 负责点查与过滤，聚合管道负责变换与统计。它看起来像 JavaScript 对象字面量，但语义上有不少与 SQL 不同的地方——数组匹配、null 与缺失字段、类型括号、排序方向，这些细节决定查询是走索引还是全表扫描。

## CRUD

```javascript
// 插入
db.users.insertOne({ _id: 1, name: "Ada", tags: ["math", "cs"], age: 36 });

// 查询 + 投影（1 包含，0 排除，_id 默认包含）
db.users.find(
  { age: { $gte: 18 }, tags: "cs" },
  { name: 1, age: 1, _id: 0 }
).sort({ age: -1 }).limit(20);

// 更新：只改指定字段
db.users.updateOne(
  { _id: 1 },
  { $inc: { age: 1 }, $addToSet: { tags: "ai" } }
);

// upsert：不存在则按过滤条件 + 更新操作插入
db.carts.updateOne(
  { uid: 7 },
  { $setOnInsert: { createdAt: new Date() }, $addToSet: { items: "sku_1" } },
  { upsert: true }
);

// 原子读改写
db.counters.findOneAndUpdate(
  { _id: "order" },
  { $inc: { seq: 1 } },
  { returnDocument: "after", upsert: true }
);
```

## Operators

| 类别 | 常用操作符 |
| :--- | :--- |
| 比较 | `$eq` `$ne` `$gt` `$gte` `$lt` `$lte` `$in` `$nin` |
| 逻辑 | `$and` `$or` `$nor` `$not` |
| 元素 | `$exists` `$type` |
| 求值 | `$expr` `$regex` `$mod` `$text` `$where` |
| 数组 | `$all` `$elemMatch` `$size` |
| 更新 | `$set` `$unset` `$inc` `$mul` `$min` `$max` `$rename` `$currentDate` `$push` `$addToSet` `$pop` `$pull` `$pullAll` |
| 数组更新 | `$`（首个匹配）、`$[]`（全部）、`$[<ident>]` + `arrayFilters` |

`$where` 与 `$function`/`$accumulator` 在 8.0 被标记废弃，9.0 换用 WASM 沙箱后重新启用；生产环境仍应优先用原生操作符，服务端 JS 无法走索引且难以审计。

## Semantics Traps

- **数组字段的隐式展开**：`{ tags: "cs" }` 命中 `tags` 数组中任意一个元素；要同时约束同一个元素的多条件，必须用 `$elemMatch`。
- **null 匹配缺失字段**：`{ a: null }` 同时匹配 `a` 不存在与 `a` 为 null 的文档；只要存在性用 `$exists`。
- **类型括号**：`{ age: 36 }` 只匹配 int32/long/double 中数值相等的值，但 `{ age: "36" }` 不匹配数字；数组与标量的匹配规则也不对称。
- **点号路径**：`"address.city"` 可进入嵌套文档与数组内部；路径中的数字索引不保证稳定。
- **正则**：非锚定 `$regex` 无法有效利用索引；前缀锚定 `^abc` 可以，大小写不敏感仍需 collation 索引。

## Cursor and Pagination

`find()` 返回游标，服务端按批返回：首批最多 101 个文档或 16MB（取先到者），之后由 `getMore` 拉取。游标默认空闲 10 分钟超时（`cursorTimeoutMillis`）。

分页要避免深度 `skip`：

```javascript
// 差：越往后越慢，skip 仍要扫描并丢弃
db.events.find().sort({ _id: 1 }).skip(100000).limit(20);

// 好：基于上一页最后一个键做范围查询
db.events.find({ _id: { $gt: lastId } }).sort({ _id: 1 }).limit(20);
```

排序在内存中默认受 32MB 限制，超限报错；要么建支撑排序的索引，要么显式允许落盘（聚合用 `allowDiskUse`）。

## Query Planner and Execution

查询进入服务端后：

1. **规范化查询形状**（query shape）并查 plan cache；
2. 未命中时进入 multi-planner，各候选计划试跑一小段，胜出者缓存；
3. 7.0 起优先交给 **SBE** 执行，不支持的形状回退 classic 引擎；
4. 执行阶段从 WiredTiger 取文档，必要时回表（FETCH）。

索引是否被用上，看 `explain("executionStats")`：

```javascript
db.users.find({ city: "BJ", age: { $gte: 18 } }).explain("executionStats")
```

关键字段：

| 字段 | 关注点 |
| :--- | :--- |
| `winningPlan.stage` | `IXSCAN` 正常；`COLLSCAN` 全表扫描；`SORT` 内存排序 |
| `keysExamined` | 扫描的索引键数 |
| `docsExamined` | 回表的文档数，越接近 `nReturned` 越好 |
| `nReturned` | 实际返回数 |
| `totalKeysExamined / totalDocsExamined` | 多计划试跑后的总量 |

**覆盖查询**（covered query）指查询与投影涉及的字段全在索引里，不需要回表，`docsExamined` 为 0。复合索引的设计规则见 [Index](/docs/CS/DB/MongoDB/Index.md)。

8.0 引入按查询形状的 **query settings**（`setQuerySettings`），可以对某类查询固定索引、设置 `maxTimeMS`；9.0 进一步支持在单次命令里传 `querySettings` 与 `queryKnobs`，并让 `$queryStats` 默认按 1% 采样统计读写查询。

![图 1. 计划选择与诊断：上半段是「形状 → 缓存 → multi-planner → 入缓存」的四步，中间是用三个数值定位问题，下面列出缓存失效的三个原因。](./img/mongo-planner.svg)

### 缓存的是形状，不是语句

plan cache 的键是**查询形状**：过滤字段集合、操作符结构、排序方向、投影结构；**字面值不参与**。因此 `{city: "BJ", age: {$gte: 18}}` 与 `{city: "SH", age: {$gte: 30}}` 共用一条缓存，第二次直接复用第一次选出的计划。

这条设计的收益是缓存条目少，代价是**数据分布变化不会被感知**：如果某个 `city` 值从 10 条涨到 100 万条，缓存的计划仍按旧分布选，可能一直走错路。此时用 `$queryStats` 找出这类高频形状，再用 `setQuerySettings` 定向纠正，比全局清缓存精确得多。

### 三个数值的因果关系

`explain("executionStats")` 里三个数不是并列指标，而是**逐级收敛**的关系：

```text
索引扫描量 keysExamined  ≥  回表量 docsExamined  ≥  返回量 nReturned
```

- `keysExamined` 大而 `nReturned` 小 → 索引没把数据切开，问题在**索引选择性**（字段顺序、是否缺高基数等值字段）。
- `docsExamined` 大而 `nReturned` 小 → 索引只能定位到候选，过滤要在文档里做，问题在**谓词没进索引**。
- 三者接近且都小 → 计划是健康的；此时查询慢要去查 IO、锁或网络，而不是索引。
- `docsExamined = 0` → 覆盖查询，连文档页都不用碰，这是最理想形态。

### 谓词写法让索引失效的常见几种

索引是否可用不仅看字段，还看**写法**：

- `$regex` 不带 `^` 前缀锚定，无法用 B-tree 做前缀查找；
- `$ne`、`$nin`、`$not` 通常是"排除式"条件，无法收窄区间；
- 类型不匹配（字段是字符串、查询给数字）会退化为全扫描，且不报错；
- `$or` 每个分支都要有可用索引，否则整体退化为 `COLLSCAN`；分支各有索引时可能走索引交集，但通常不如一个合适的复合索引。

## Read Path Options

查询的可见性与路由由两套选项控制，细节在 [Replication](/docs/CS/DB/MongoDB/Replication.md)：

- **read preference**：`primary` / `primaryPreferred` / `secondary` / `secondaryPreferred` / `nearest`，决定读发给谁；
- **read concern**：`local` / `available` / `majority` / `linearizable` / `snapshot`，决定读到多"新"的数据。

两者正交：从 secondary 读 + `local` 可能读到会被回滚的数据；要"读到自己刚写"需因果一致会话。

## Links

- [MongoDB](/docs/CS/DB/MongoDB/MongoDB.md)
- [Aggregation](/docs/CS/DB/MongoDB/Aggregation.md)
- [Index](/docs/CS/DB/MongoDB/Index.md)
- [Data Model](/docs/CS/DB/MongoDB/DataModel.md)
- [Transaction](/docs/CS/DB/MongoDB/Transaction.md)

## References

- [MongoDB Query Documents](https://www.mongodb.com/docs/manual/tutorial/query-documents/)
- [Query Optimization](https://www.mongodb.com/docs/manual/core/query-optimization/)
- [Explain Results](https://www.mongodb.com/docs/manual/reference/explain-results/)
- [Query Settings](https://www.mongodb.com/docs/manual/reference/command/setQuerySettings/)
