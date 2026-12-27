# TSDB

> [!IMPORTANT]
> 本文以 DolphinDB **3.00.6** 为基线。

## Three Roles of sortColumns

TSDB 没有显式的 `CREATE INDEX`，索引来自建表参数 `sortColumns`。它同时决定三件事：

| 角色 | 具体含义 |
| :-- | :-- |
| 索引键 | 前 n−1 列的组合值即 sortKey（`sortKeyEntry`），是数据的唯一入口 |
| 排序 | 写入时按 sortColumns 排序；block 内部按最后一列（时间/整型）有序 |
| 去重 | 同 sortKey + 同时间列的行，按 `keepDuplicates` 决定留哪条 |

规则很硬，违反直接报错：

- 最后一列**必须是时间类型或整型**；
- **只有一列**时，该列就是 sortKey，此时 block 内部无序，只能遍历块内数据；
- 类型限 INTEGER / TEMPORAL / LITERAL（除 BLOB）/ DECIMAL；**sortKey 不能是 TIME、TIMESTAMP、NANOTIME、NANOTIMESTAMP**（这四种精度不够做索引键）；
- 列数建议 **≤ 4**，且每个分区的 sortKey 组合数宜 **< 1000**。

最后一条最容易踩。sortKey 的组合数决定每个分区里"索引条目"的数量，而每个条目都要维护 zonemap 与 block 索引：组合数爆炸时元数据跟着爆炸，官方给的极端值是**库膨胀 50 倍**。所以文档明确提醒：**不要把主键或唯一约束直接设成 sortColumns**——唯一性越强，组合数越大。

组合数压不下来时用降维：

```dolphindb
db = database("dfs://tick", VALUE, 2020.01.01..2026.12.31, engine="TSDB")
pt = db.createPartitionedTable(t, `pt, `date, sortColumns=`SecurityID`ts,
        sortKeyMappingFunction=[hashBucket{, 500}, hashBucket{, 500}])
```

`hashBucket{, 500}` 把索引列哈希到 500 个桶，5 万只标的的组合数就被压成 500。注意**每个 sortKey 字段都要给一个降维函数**，且降维后原值不再精确可定位，只能靠桶内扫描。检查降维结果用 `getTSDBSortKeyEntry`。

调优口诀还有一条：**高频过滤字段放前面**。索引键按组合值有序驻留内存，前置列命中的过滤能二分定位；放后面就只能遍历索引。

## Cache Engine: Two Stages

写入不直接落盘，而是先进 Cache Engine，且分两段：

1. **unsorted write buffer**：新数据直接 append，不排序；
2. **sorted write buffer**：缓存记录数达 `TSDBCacheTableBufferThreshold`（默认 16384）后，按 sortColumns 排序，转成只读、可在内存中压缩的 buffer；
3. **刷盘**：多个 sorted buffer 的总量达 `TSDBCacheEngineSize` 的 **50%** 时，按最后一列（时间）排序后写成 Level File；达到 100% 时**写入线程被阻塞**。

这个"unsorted → sorted"的两段设计与大多数 LSM 的 MemTable 不同：它把"排序"从刷盘时刻提前到了内存里，代价是要多一份内存占用与一次拷贝。

关键参数与它们的因果：

| 参数 | 默认 | 影响 |
| :-- | :-- | :-- |
| `TSDBCacheEngineSize` | 1 GB（且 ≤ `maxMemSize` 的 50%） | 太小则频繁刷盘，太大则崩溃后回放事务多、启动慢 |
| `TSDBAsyncSortingWorkerNum` | 1（0 = 写与排序同步） | 异步提升写入，但**查询要等该 chunk 排序完成**，会拉高查询尾延迟 |
| `TSDBCacheTableBufferThreshold` | 16384 | 批量排序的触发记录数 |
| `TSDBCacheFlushWorkNum` | = `volumes` 的卷数 | 刷盘并行度；小于卷数时按卷数取值 |

两个方向都要理解：`TSDBAsyncSortingWorkerNum` 调到 4 能让写入吞吐上升，但如果查询恰好落在"正在异步排序的 chunk"上，就要排队等排序结束——这是"写快读慢"的典型来源。

## Level Files

刷盘产物是 Level File，数据按 PAX 布局（同一 sortKey 内按列连续），分四级：

| 层 | 单文件上限 | block 行数 |
| :-- | :-- | :-- |
| Level 0 | 32 MB | 1k |
| Level 1 | 256 MB | 10k |
| Level 2 | 2048 MB | 22k |
| Level 3 | 16384 MB | 32k |

层级越高，文件越大、block 越大：**大 block 换顺序扫描效率，小 block 换点查精度**。L0 直接来自 Cache Engine，是一次写入的产物；更高层由低层合并而来。

合并（compaction）的触发条件是二选一：

- 某层 Level File 数量 **> 10**；
- 该层文件总大小 **超过更高一层单个文件的大小**。

合并时按 sortColumns 重排并按 `keepDuplicates` 去重。这里有个必须知道的取舍：**去重发生在合并阶段，而不是写入阶段**。所以重复数据在合并前一直留在盘上，查询时要把它们读进内存再去重——去重策略越严格（`LAST`/`FIRST`），未合并前的查询代价越高。

三个操作要点：

1. **L3 合并默认不开**。3.00.1 起有 `allowTSDBLevel3Compaction`，且**只对 `keepDuplicates` 为 `FIRST`/`LAST` 的表生效**（`ALL` 没有去重需求，合并没有收益）；
2. **同一 volume 的合并是单线程**。合并任务多时耗时非常久，会抢 CPU 与磁盘 IO，造成写放大；建议用 `scheduleJob` 在业务低峰手动 `triggerTSDBCompaction`，进度查 `getTSDBCompactionTaskStatus`；
3. **更新/删除留下的旧版本分区文件默认 30 分钟回收**。删大分区后空间不会立刻释放，容量告警要留出这个滞后。

## Metadata: zonemap and indexes

每个 Level File 尾部挂两类元数据，这是"跳过无关数据"的全部依据：

| 元数据 | 内容 | 查询时怎么用 |
| :-- | :-- | :-- |
| zonemap | 每列、每 sortKey 的 min / max / sum / notnullcount | 用谓词与 min/max 比较，整块跳过 |
| indexes | sortKey 个数、每个 sortKey 的记录数、每列 block 的文件偏移、checksum | 先定位 sortKey，再由偏移直接读 block |

`sum` 与 `notnullcount` 不是顺带存的：`avg`、`count` 这类聚合可以在"整块都满足谓词"时直接用预聚合值，不必解压 block。

索引**惰性加载**：首次命中某个分区时把该分区的 indexes/zonemap 读进内存，之后常驻；容量由 `TSDBLevelFileIndexCacheSize` 控制，**默认 `5% × maxMemSize`**，不够时按 LRU 置换。配小了的症状很典型：点查延迟随分区数增长而上升，因为索引反复被换出再读回。

内存估算可以用文档给的公式：

```
zonemap 内存 ≈ 分区数 × sortKey 数 × (4 × 各字段字节数之和)
```

其中 `4` 就是 min/max/sum/notnullcount 四种预聚合指标。**排序字段越多、组合数越大，这个乘积涨得越快**——这就是"sortKey < 1000"那条建议的量化来源。

另有一份 SYMBOL 字典缓存（SymbolBase）：`TSDBSymbolBaseEvictTime` 默认 3600 秒，`TSDBCachedSymbolBaseCapacity` 默认 `5% × maxMemSize`（最小 128 MB）。SYMBOL 列多、分区多时，这份缓存被换出会让解压变慢。

## Query Path

一次点查走三步，不碰无关数据：

1. **indexes 定位 sortKey**：内存中的索引键有序，按组合值二分；
2. **zonemap 过滤 block**：谓词落在 [min, max] 之外的 block 直接跳过；
3. **读取并解压目标 block**：只解压命中的块。

反过来，如果 `sortColumns` 没覆盖查询条件，第 1 步就退化成分区级扫描——这正是"索引由排序列隐式产生"的代价：**没有第二索引可救**。

![图 4. TSDB 的写读两条路径：读法——上半是 cache engine 两段与刷盘阈值，下半是 indexes→zonemap→block 的三步定位](./img/dolphindb-tsdb.svg)

## Summary

- `sortColumns` 同时定义索引键、排序与去重；最后一列必须是时间/整型，列数 ≤ 4，组合数 < 1000。
- 组合数压不下来用 `sortKeyMappingFunction=hashBucket`，每个 sortKey 字段都要给。
- Cache Engine 两段：unsorted append → sorted 只读；达容量 50% 开始刷盘，达 100% 阻塞写。
- Level File 四级（32MB / 256MB / 2GB / 16GB），文件数 > 10 或超过上层单文件大小即合并。
- 去重在合并阶段完成，未合并前查询要把重复数据读进内存。
- 索引缓存默认 5% 堆，配小了点查随分区数变慢；zonemap 内存按"分区 × sortKey × 4 × 字段宽"估。
