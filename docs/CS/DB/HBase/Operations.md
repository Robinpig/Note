## Introduction

HBase 的运维有两条容易混淆的链：**修复链**（判断 meta 是否可信，再决定动不动手）与**备份链**（快照捕获到哪个时间点）。两者都挂在 `hbase:meta` 的健康状况上——meta 不可信时，修复是在放大损坏，快照也恢复不出正确的寻址。

> [!IMPORTANT]
> 基线：HBase 3.0.0 与 2.6.x 双线对照。

![图 1. 运维两条链：修复链先体检 meta 再交给 HBCK2 执行，备份链用快照记录文件列表、用 ExportSnapshot 搬数据。](./img/hbase-ops-repair.svg)

## Repair Chain

- **HBCK1 只读化**：自 2.0 起 `hbck` 是只读诊断工具，它读不懂 hbase2 的内部状态；修复必须换独立发布的 **HBCK2**（hbase-operator-tools）。
- **HBCK Report**：Master UI 上的不一致清单自 2.0.6 / 2.1.6 / 2.2.1 起可用，把问题分成 meta 与实际不符、未知 RegionServer、孤儿 region 目录几类。
- **CatalogJanitor** 是"体检"工具：它对比 meta 与 HDFS 实际内容并给出差异，`catalogjanitor_run` 应当先于任何修复动作执行。
- 常见三类不一致与对应动作：

| 现象 | 含义 | 先做什么 |
| :--- | :--- | :--- |
| Region 长期 RIT | procedure 卡住或 RS 假死 | 看 Master 日志中的 procedure，不要反复 assign |
| meta 有、HDFS 无 | 数据真的丢了 | 评估是否从快照 / peer 恢复，别急着 fixMeta |
| HDFS 有、meta 无 | 孤儿目录 | 确认归属后再清，可能是失败的写入残留 |

一条纪律：**没有 HBCK2 之前不要手工改 meta**。meta 是寻址权威，一次错误的改写会让整个表不可达。

## Snapshot

`snapshot` 是 HBase 的**在线、零拷贝**备份机制：只记录"当前有哪些 HFile"的元数据，不复制数据、不阻塞读写。所以它有三个明确的能力边界：

- **只覆盖已 flush 的 HFile**。MemStore 里未 flush 的数据不在快照内，它**不是时间点一致的备份**；
- **`clone_snapshot` 秒级建表**，复用底层 HFile，之后各自 compaction 才逐步分家——与 Region 分裂是同一套"引用而非拷贝"的思路；
- **`restore_snapshot` 在 2.x 需要表先 disable**，是短时不可用操作；把它当在线回滚工具会踩到表不可写。

跨集群搬运用 `ExportSnapshot`：它是一个 MapReduce 作业，把快照数据复制到目标 HDFS / 集群，不占用线上 RegionServer 的读写路径。

## Routine Operations

| 需求 | 动作 | 注意事项 |
| :--- | :--- | :--- |
| 均衡负载 | `balancer` 或开启 Normalizer | Normalizer 会 merge / split，需评估短时不可用 |
| 热点治理 | 看 Region 级读写量，配合 BusyRegionSplitPolicy | 分裂只解决"一个大 Region"，不解决"一个热 key" |
| 滚动重启 | 逐台 RS，先 decommission 式迁移或直接重启等 region 重新分配 | 重启期间 WAL replay 决定恢复时长 |
| 空间回收 | 手工 major compaction | 会重写全量数据，务必放低峰 |
| 容量评估 | HFile 大小分布 + 压缩比 + 副本数 | 直接看表大小会低估 compaction 的临时空间 |

## Links

- [HBase](/docs/CS/DB/HBase/HBase.md)
- [Architecture](/docs/CS/DB/HBase/Architecture.md)
- [Write Path](/docs/CS/DB/HBase/Write_Path.md)
- [Security](/docs/CS/DB/HBase/Security.md)

## References

1. [Apache HBase Reference Guide](https://hbase.apache.org/book.html)
2. [Apache HBase Operator Tools - HBCK2](https://github.com/apache/hbase-operator-tools)
