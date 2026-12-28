# External Tables

> [!IMPORTANT]
> 本文基线 **Milvus v3.0.8**（commit `5cb562ac`）。文中「外部集合」指 v3.0.8 里由 `schema.ExternalSource` / `schema.ExternalSpec` 描述、由 DataNode 的 `internal/datanode/external/` 任务刷新、由 QueryNode 以外部段载入的只读集合；凡是本仓源码无法取证的第三方工具行为，一律标 Unverified。

## Introduction

普通集合的字节由 Milvus 自己产生：写入进 WAL，flusher 落成 StorageV3 的 manifest 与 binlog，索引再落到对象存储。**外部集合（external collection）把这条链路的前半段摘掉**：数据本来就在客户自己的对象存储里（Parquet 文件、Lance 表、Iceberg 表、Vortex 文件，甚至是另一个 Milvus 的表），Milvus 只保存 schema 与"这批文件对应哪些段"的映射，查询时按需从外部源把列读进内存。

这个方向与 bulk import 正好相反，也是它最容易和 import 混淆的地方：

| 对比项 | bulk import | 外部集合 |
| :--- | :--- | :--- |
| 数据最终归属 | 搬进 Milvus 的对象存储，成为普通段 | 留在原处，Milvus 只登记 manifest 引用 |
| 写路径 | 走 import 任务 + WAL（`CommitImport`） | 不走写路径，没有 insert/delete |
| 数据新鲜度 | 一次性快照 | 靠 refresh 任务重新扫描外部源 |
| 能否被 Milvus 压实/改写 | 可以 | 不产生新字节，压实无从谈起 |

一句话边界：**外部集合是「把对象存储里的列式数据当段来查」，不是「把数据导入 Milvus」，也不是「对源表做 CDC」**。

## What an External Collection Is

创建外部集合时，schema 里带两个结构：`ExternalSource`（去哪读）与 `ExternalSpec`（怎么读）。校验点在 Proxy 的 DDL 任务里——`internal/proxy/ddl/task.go` 调 `externalspec.ValidateSourceAndSpec(schema.ExternalSource, schema.ExternalSpec, CredentialBrokerPolicy())`，三个入参分别意味着校验源地址、校验规格、以及校验凭据代理是否被允许。

**支持的源地址 scheme**（`pkg/util/externalspec/external_spec.go`）：`aws`、`s3`、`s3a`、`gs`、`gcs`、`minio`、`oss`、`cos`、`obs`、`azure`。

**支持的文件/表格式**（同一文件的常量，注释写明要与 C++ FFI 层 `LOON_FORMAT_*` 保持同步）：

| 常量 | 形态 | 读法差异 |
| :--- | :--- | :--- |
| `FormatParquet` | 单文件列存 | 按 row group 读 |
| `FormatVortex` | 单文件列存 | 同上，格式由 FFI 层解释 |
| `FormatLanceTable` | 表目录 | 需要表级 manifest 解析 |
| `FormatIcebergTable` | 表目录 | 需要 Iceberg 元数据解析 |
| `FormatMilvusTable` | 另一个 Milvus 的存储 | 兼容 Milvus 自己的布局，支持增量刷新与 deltalog |

有一个容易踩的坑写在源码注释里：**`cloud_provider` 必须显式给出，不再从 scheme 推断**。原因是 `s3://` 既可能是 AWS S3，也可能是自建 MinIO，靠 scheme 推断会静默走错 endpoint；`CloudProviderMinIO` 这个取值的语义就是「把 URI 里的 host 当 endpoint」，专为 MinIO / Ceph RGW / Garage 这类自建 S3 兼容存储准备。同理，跨桶复制还需要 `dataCoord.snapshot.crossBucketEndpointAllowlist` 这类显式白名单（见 [Backup and Snapshot](/docs/CS/DB/Milvus/Backup_and_Snapshot.md)）。

## Refresh: Turning Files into Segments

外部文件本身不是段。把「一批外部文件」变成「Milvus 可调度的段」的动作叫 refresh，执行者是 DataNode 的 `internal/datanode/external/`，任务类型为 `RefreshExternalCollectionTask`。它的段 ID 分配方式写在源码注释里，是一段值得照抄的设计：

- DataCoord 先**批量预分配**段 ID（默认一次 1000 个，经 `allocator.AllocN()`），把 ID 区间通过 `RefreshExternalCollectionTaskRequest.PreAllocatedSegmentIds` 传给 DataNode；
- DataNode 按序消费这个区间，为每个新段分配一个真实 ID，**manifest 直接写到 StorageV3 的最终 insert_log 路径**；
- 因此没有临时路径、没有负数占位 ID、也就没有清理逻辑：失败的 manifest 会留在最终路径上，但**不会被登记进元数据**，DataCoord 只登记成功的那部分；
- 段内行数按「均衡」切分，切分依据是外部源的 fragment/row group 边界。

`FormatMilvusTable` 多两条支路：`milvus_table_refresh.go` 处理从另一个 Milvus 表拉取新数据，`milvus_table_deltalog.go` 处理删除日志——后者是唯一能让外部集合"看见删除"的通道，其他格式只能靠 refresh 后段集合的变化体现。

于是外部集合的段状态与普通段有一处根本差别：普通段的 `growing → sealed` 由 WAL 的 shard interceptor 驱动，外部段的生命周期由 **refresh 任务的 manifest 登记**驱动，没有 growing 阶段，也不进 WAL。

## Query Side: Virtual Primary Key and External Segments

查询侧要知道「这个主键可能落在哪个段」，普通集合靠 Bloom Filter 与 min/max 统计。外部集合没有 binlog 可供建 BF，于是换了一套方案：**虚拟主键**。

`internal/querynodev2/pkoracle/external_segment_candidate.go` 把规则写得很直白：外部集合的主键是 `(segmentID << 32) | offset`，判断「某主键是否可能在本段」就是比较 `pk >> 32 == segmentID & 0xFFFFFFFF`。代价同样写明了：**只保留 segmentID 的低 32 位**，且只支持 int64 虚拟主键——字符串主键的外部集合在这条路径上直接返回 false（即候选过滤退化为「不命中」）。这不是精度问题，而是该实现明确的能力边界。

载入侧则围绕"内存放大"设了一圈旋钮（`queryNode.externalCollection.*`）：

| 配置键 | 默认值 | 语义 |
| :--- | :--- | :--- |
| `queryNode.externalCollection.useTakeForOutput` | true | 输出字段用 `take()` 从外部存储取，而不是 `bulk_subscript`；内部集合对应键默认 false |
| `queryNode.takeForOutput.resultCountLimit` | 内置常量 | 允许走 `take()` 的输出行数上限，0 表示不限 |
| `queryNode.externalCollection.samplePerSegment` | false | 段大小估算按段采样还是按集合采样一次 |
| `queryNode.externalCollection.sampleRows` | 100 | 估算时用 `take()` 读多少行 |
| `queryNode.externalCollection.rawDataFactor` | 2.0 | 未开分层驱逐时的峰值内存放大系数；开了分层驱逐则由缓存层承担瞬态开销 |

`rawDataFactor` 这一项值得单独解释：外部段的字节不在 Milvus 的本地盘上，载入时只能把列搬进内存再算，所以「估算段大小」与「实际峰值内存」是两个数，前者靠采样，后者靠这个系数兜底。把它调小会省内存但更容易触发 OOM，调大则相反——它不是一个"性能参数"，而是**容量承诺与 OOM 风险之间的对冲**。

![图 1. 外部集合的三段链路：读法——左边是建集合时校验 source 与 spec；中间是 refresh 把外部文件变成登记在案的段（段 ID 预分配、manifest 直写最终路径）；右边是查询时按虚拟主键做候选过滤、按需 take 列进内存；两条虚线表示「字节始终不落到 Milvus 的 binlog」](./img/milvus-external-collection.svg)

## Operational Boundaries

把外部集合当生产方案之前，需要先认清四条边界，它们都不是配置能绕过的：

1. **只读**：没有 insert/delete 写路径，`FormatMilvusTable` 之外的格式连删除都表达不了；需要"写入 + 实时可见"的场景仍是普通集合。
2. **新鲜度由 refresh 决定**：源端新增文件不会自动出现，必须重跑 refresh；因此它的延迟语义是「上次 refresh 的时刻」，不是 WAL 的 TimeTick。
3. **主键过滤弱化**：Bloom Filter 换成虚拟主键的段位比较，字符主键直接不参与候选过滤——这会让宽查询多吃一些段。
4. **内存模型不同**：普通段的字节从本地盘 mmap，外部段靠 take 拉列，峰值与 `rawDataFactor`、采样策略强相关。

与"向量数据库要不要自己存数据"这一选型问题相关的对照，见 [Milvus](/docs/CS/DB/Milvus/Milvus.md) 的 Comparison 一节；对象存储布局与 StorageV3 的 manifest 语义见 [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md)。

## Links

- [Milvus](/docs/CS/DB/Milvus/Milvus.md)
- [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md)
- [Query Path](/docs/CS/DB/Milvus/Query_Path.md)
- [Backup and Snapshot](/docs/CS/DB/Milvus/Backup_and_Snapshot.md)
- [Schema and DDL](/docs/CS/DB/Milvus/Schema_and_DDL.md)

## References

- [Milvus v3.0.8 external spec](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/externalspec/external_spec.go)
- [Milvus v3.0.8 external collection refresh task](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/datanode/external/task_update.go)
- [Milvus v3.0.8 milvus table refresh](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/datanode/external/milvus_table_refresh.go)
- [Milvus v3.0.8 external segment candidate](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/querynodev2/pkoracle/external_segment_candidate.go)
- [Milvus v3.0.8 packed reader with external filesystem](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/storagev2/packed/packed_reader.go)
- [Milvus v3.0.8 paramtable component_param.go](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/paramtable/component_param.go)
