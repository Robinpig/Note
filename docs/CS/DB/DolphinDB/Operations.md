# Operations

> [!IMPORTANT]
> 本文以 DolphinDB **3.00.6** 为基线。

## Deployment Shapes

| 形态 | 进程 | 用途 |
| :-- | :-- | :-- |
| 单节点 | Controller + DataNode 合一 | 本地验证、小规模、开发 |
| 集群 | Controller（≥3）+ Agent + DataNode + 可选 ComputeNode | 生产 |

单节点的价值不只是"省机器"：它把 Raft、2PC、副本这些分布式路径都退化成单机路径，因此**性能数字不能从单节点外推到集群**——跨节点写入多了两次网络往返与一次 2PC 协调。

配置分两类文件：单节点用 `dolphindb.cfg`（`localSite=localhost:8900:local8900` 这种形式），集群用 `cluster.cfg` 按节点前缀覆盖（`node1.TSDBRedoLogDir=...`）。**同一台机器上多个节点必须配不同的 redo log 目录**，否则日志互相覆盖。

## Memory: Three Tiers

内存配置是运维里最需要算清楚的一块，因为它是**三级配额 + 各自的 cache**：

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `maxMemSize` | **0（不限）** | 节点可用内存上限；建议显式设成低于机器内存 |
| `reservedMemSize` | `5% × maxMemSize`（最小 64MB，最大 1GB） | 保命区：可用内存低于它时只分配小内存块，保证报错、回滚这类关键操作能完成 |
| `emergencyMemSize` | `5% × maxMemSize`（最小 512MB，最大 5GB） | 紧急区：更极端的兜底，用于把事务安全终止 |
| `maxBlockSizeForReservedMemory` | — | 进入保命区后允许分配的最大块 |

两条硬约束：`emergencyMemSize` **不得超过 `maxMemSize` 的 50%**，且 `emergencyMemSize + reservedMemSize` 合计也不得超过 50%。

为什么要有"保命区"：内存耗尽时最危险的不是"写不进去"，而是"写不进去还没法回滚"，这会留下不一致的数据。保留区的作用就是**牺牲新的分配、保住回滚路径**。

## Per-Engine Caches

三级配额之上，各引擎还有自己的缓存，彼此独立计账：

| 参数 | 默认 | 说明 |
| :-- | :-- | :-- |
| `TSDBCacheEngineSize` | 1 GB（≤ `maxMemSize` 的 50%） | TSDB 写缓存；一半开始刷盘，满则阻塞写 |
| `TSDBLevelFileIndexCacheSize` | `5% × maxMemSize` | zonemap + indexes 的索引缓存，配小会频繁置换 |
| `TSDBCachedSymbolBaseCapacity` | `5% × maxMemSize`（最小 128MB） | SYMBOL 字典缓存 |
| `TSDBSymbolBaseEvictTime` | 3600 秒 | 未被使用的 SYMBOL 字典最长驻留 |
| `TSDBCacheTableBufferThreshold` | 16384 | 批量排序触发记录数 |
| `TSDBAsyncSortingWorkerNum` | 1（0 = 同步） | 异步排序线程数 |
| `TSDBCacheFlushWorkNum` | = `volumes` 卷数 | 刷盘并行度 |
| `PKEYCacheEngineSize` | 1 GB | PKEY 写缓存；极端情况实际占用可达 2 倍 |
| `TSDBRedoLogDir` | `<HomeDir>/log/TSDBRedo` | redo log 目录，与 `TSDBMeta` 同级 |
| `PKEYMetaLogDir` / `PKEYRedoLogDir` | `<ALIAS>/log/PKEYMeta` / `<ALIAS>/log/PKEYRedo` | PKEY 的元数据与 redo log |

算容量时的正确顺序是：**先扣掉 reserved + emergency，再给各引擎 cache 分配，剩下的才是查询与运算的可用内存**。反过来配（先给 cache 大方，再指望查询能跑）的典型症状是"数据加载得好好的，一跑聚合就 OOM"。

## Compaction

合并是"必须做、但不能在高峰做"的运维动作：

| 动作 | 入口 | 说明 |
| :-- | :-- | :-- |
| 自动合并 | 系统按层触发 | 某层文件 > 10 个，或总大小超上层单文件大小 |
| 手动合并 | `triggerTSDBCompaction` | 写放大明显或查询变慢时主动收一次 |
| L3 合并 | `allowTSDBLevel3Compaction`（3.00.1+） | 只对 `keepDuplicates` 为 `FIRST`/`LAST` 的表生效 |
| 查进度 | `getTSDBCompactionTaskStatus` | 合并耗时长，必须能看到进度 |

两条经验：**同一 volume 的合并是单线程**，任务多时会跑很久；**合并抢 CPU 与磁盘 IO**，所以官方建议用 `scheduleJob` 在低峰定时触发，而不是等自动合并在写入高峰撞上来。

## Backup and Restore

备份以**分区**为单位，产物是目录结构 + 两类文件：

```
<backupDir>/<dbName>/<tbName>/_metaData.bin
<backupDir>/<dbName>/<tbName>/<chunkID>.bin
```

| 函数 | 作用 | 注意 |
| :-- | :-- | :-- |
| `backup` | 备份指定表的分区，支持全量与增量 | 目标可以是本地目录或 S3（S3 需 `preloadModules=plugins::awss3`，且只支持按分区备份） |
| `checkBackup` | 逐分区校验 checksum | 耗时与备份相当；发现问题用 `force=true` 重备 |
| `restoreDB` | 恢复到新库/新集群 | **支持断线续恢复**：中断后重跑会从断点分区继续 |

`restoreDB` 会按备份里的元数据**自动建库建表**，所以"恢复到另一个集群"不需要先手工建 schema。这也是它比"拷文件"更可靠的原因——元数据与数据一起走。

## License and Scaling

许可是运维的硬边界，三档见枢纽页；场地授权时用 **license server** 形态：

- 专用节点配 `isLicenseServer=true`，必须搭配 **type 3** 许可证或 ROCKEY-ARM 加密狗；
- 服务端按心跳监控客户端资源占用，**动态分配与回收** CPU 核数与内存配额；
- 只有 type 3 许可证才能这么用，普通文件许可仍按节点本地生效。

扩缩容支持在线与离线两种；扩容后由 Controller 做分区再平衡（数据迁移），跨地域容灾靠跨集群异步复制（异步，不阻塞主集群写入）。

## Monitoring

三处可观测面：

| 面 | 内容 |
| :-- | :-- |
| Web 集群管理器 | 节点状态、分区分布、作业与流订阅 |
| Grafana / Prometheus | 指标可视化与告警（官方提供 Dashboard 模板） |
| 库内运维函数 | 合并状态、订阅状态、作业日志（`jobLogRetentionTime` 控制作业输出保留） |

监控的重点不是"看曲线"，而是**盯四个会自己变坏的量**：索引缓存置换率、compaction 排队长度、流订阅 lag、各引擎 cache 的刷盘阻塞次数。

## Troubleshooting

| 症状 | 先看 | 再看 |
| :-- | :-- | :-- |
| 写入周期性卡顿 | `TSDBCacheEngineSize` 是否到 100% | `TSDBCacheFlushWorkNum` 是否小于卷数 |
| 点查越来越慢 | `TSDBLevelFileIndexCacheSize` | 分区数与 sortKey 组合数（元数据是否膨胀） |
| 查询尾延迟高 | 是否有异步排序未完成 | 是否正在 compaction |
| 内存缓慢上涨后 OOM | 各 cache 之和是否超预算 | `reservedMemSize` 是否被击穿 |
| 恢复很慢 | redo log 回放量（cache 设太大） | `restoreDB` 是否中断过 |
| 副本频繁 recovery | 节点是否不稳定（HA 不覆盖"慢"） | 网络与磁盘错误 |
| 社区版跑不出性能 | 2 节点 × 2 核 8GB 的上限 | 是否该换企业版环境评估 |

![图 9. 内存三级配额与各引擎 cache 的关系：读法——先扣保命区，再分 cache，剩的才是查询可用](./img/dolphindb-operations.svg)

## Summary

- 单节点与集群的性能不可外推；同机多节点必须分开 redo log 目录。
- 内存三级：`maxMemSize` 总闸、`reservedMemSize` 保命区、`emergencyMemSize` 紧急区，后两者合计 ≤ 50%。
- 各引擎 cache 独立计账，容量规划要先扣保命区再分 cache。
- 合并单 volume 单线程、抢 IO，宜低峰 `triggerTSDBCompaction`；L3 合并只对 `FIRST`/`LAST` 生效。
- 备份按分区，`checkBackup` 校验，`restoreDB` 自动建库建表并支持断线续恢复。
- 许可可用 license server（type 3 / 加密狗）动态分配；扩缩容后由 Controller 再平衡。
