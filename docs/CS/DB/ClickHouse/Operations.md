## Introduction

ClickHouse 的运维判据可以压成一句话：**先定级，再看表，最后动参数**。绝大多数线上问题落在四类——插入被拒、查询超限、副本落后、合并跟不上，而这四类各有一张 `system` 表直接对应。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

![图 1. 运维五问：四张 system 表分别对应慢查询、part 增长、合并进度与副本落后，先定级再动手。](./img/ch-operations.svg)

## The Four Tables

| 表 | 关键列 | 回答什么问题 |
| :--- | :--- | :--- |
| `system.query_log` | `read_rows`、`memory_usage`、`query_duration_ms` | 这次查询是"读多了"还是"算慢了" |
| `system.parts` | `active`、`rows`、`bytes_on_disk` | part 数是否失控、单 part 是否过碎 |
| `system.merges` | `progress`、`num_parts`、`elapsed` | 合并是否在推进、卡在哪一步 |
| `system.replicas` | `queue_size`、`absolute_delay`、`is_readonly` | 副本是否落后、是否只读 |

`system.query_log` 默认不是全量记录（受 `log_queries`、采样与 `query_log` 表配置影响），排障前先确认它真的在记。

## Insert Side

写入侧的问题几乎都归结为"part 太多"：

- **症状**：`Too many parts`、插入被降速（响应时间出现规律性抖动）；
- **判据**：`system.parts` 里 `active` 数接近 `parts_to_delay_insert`（默认 150）或 `parts_to_throw_insert`（默认 300）；
- **真正的病因**：写入侧频繁小批提交（每行一插、或每几十行一插），把合并能力压垮；
- **正解**：客户端攒批（几百 KB ~ 几 MB 一次）、或用异步插入让服务端合并小写；
- **错解**：调高阈值。它只把"插入被拒"延后成"查询被拖慢"。

另一个常见病因是**合并被限速**：并发合并数、合并线程池、磁盘 IO 三者任一不足，都会让 part 数只增不减。此时加阈值无用，要加的是磁盘吞吐或降低写入速率。

## Query Side

| 症状 | 判据 | 处置 |
| :--- | :--- | :--- |
| 查询慢、CPU 不高 | `read_rows` 远大于结果行数 | 排序键 / 分区键没被用上，见 [Indexing](/docs/CS/DB/ClickHouse/Indexing.md) |
| 查询慢、CPU 打满 | 线程跑满、`memory_usage` 正常 | 数据量本就大，考虑预聚合物化视图 |
| `Memory limit exceeded` | `memory_usage` 接近 `max_memory_usage` | 降 `max_threads`、减少分组基数、改字典 join |
| 并发上不去 | 单查询吃满核 | 加副本或配资源配额，而不是加线程 |
| 偶发超时 | 客户端读取慢导致反压 | 查网络与客户端消费速度 |

一条经验：**CPU 高但读得少**说明计算本身贵（正则、复杂表达式、大 join）；**读得多但 CPU 低**说明 IO 与解码是瓶颈。两者的优化方向完全相反。

## Replica Side

- `is_readonly = 1`：先查 Keeper 连通性与本地元数据，**不要在只读状态下反复重启**；
- `queue_size` 持续增长 + `absolute_delay` 上升：真落后，看复制队列与网络带宽；
- 队列涨但延迟不涨：突发写入，通常自行追上；
- `parts_to_check > 0` 长期不降：数据可疑，需要校验与 `SYSTEM RESTART REPLICA`。

## Merge Side

- `system.merges` 里 `elapsed` 很大而 `progress` 不动：磁盘 IO 打满或 part 太大；
- 合并长期排队：合并池额度（`background_pool_size` 等）不足，或分区过多导致每分区都在等；
- **不要手工 `OPTIMIZE TABLE ... FINAL`** 当成日常操作：它会重写全部 part，在大表上等于一次全量写。

## Backup and Restore

- `BACKUP TABLE ... TO Disk(...)` / `RESTORE`：官方原生备份，可增量；备份的是 part，天然自洽；
- **文件系统快照**：因为 part 不可变，快照一致性比行存库好做，但要同时快照元数据目录；
- **逻辑导出**（`INSERT INTO FUNCTION file(...) SELECT`）适合小表与迁移验证，不适合 TB 级；
- 恢复后必须核对 `system.parts` 与行数，不要只看"命令成功"。

## Upgrade

ClickHouse 的 minor 版本迭代很快，升级风险集中在三处：

1. **默认值反转**：异步插入、聚合器、join planner 相关设置在 26.x 有过调整，升级前用 `system.settings` 对比新旧默认；
2. **breaking changes**：changelog 中标注的移除项（函数、设置、引擎参数）；
3. **滚动升级顺序**：先升级副本中的一个、跑查询集验证、再扩到全部；跨分片时先升分片内的一个副本。

LTS 的意义就在于此：26.8 与 26.3 是仅有的两个受支持 LTS 线，选 stable 线意味着三个月后就要再升一次。

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Storage Engine](/docs/CS/DB/ClickHouse/StorageEngine.md)
- [Replication](/docs/CS/DB/ClickHouse/Replication.md)

## References

- [ClickHouse System Tables](https://clickhouse.com/docs/operations/system-tables)
- [ClickHouse Backup](https://clickhouse.com/docs/operations/backup)
