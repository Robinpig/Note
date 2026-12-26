## Introduction

向量检索要解决的是「在一个高维空间里，找出与查询点最接近的 K 个点」。它和 B+Tree 的根本差别在于：B+Tree 的相等/范围查询是**精确**的，而高维空间的最近邻几乎必然做成**近似**——精确解在大规模数据上没有可用的延迟。

| 项 | 值 |
| :--- | :--- |
| 定位 | 通用概念页；具体产品见 [Milvus](/docs/CS/DB/Milvus/Milvus.md)、[PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)（pgvector） |
| 核心指标 | recall@K（召回率）、P99 延迟、索引内存、构建耗时 |
| 相关页 | [Index](/docs/CS/DB/Concept/Index.md)、[WAL](/docs/CS/DB/Concept/WAL.md)、[Shard](/docs/CS/DB/Concept/Shard.md) |

## Why Approximate

三维空间的 KD-tree 能精确找最近邻；维度升到几百以后，它的剪枝几乎失效——原因是**距离集中**：在 768 维里，任意两点之间的距离都趋近同一个值，「谁更近」的区分度被摊平。这就是维度灾难的实际后果，不是理论玄学。

于是所有工程方案都改成同一句话：放弃「一定找到最近的」，接受「以 95%～99% 的概率找到最近的」，换取可预测的延迟。

## Three Index Families

![图 1. 三类 ANN 结构与取舍：上层是哈希（LSH）、树（KD-tree / 随机投影）与图（HNSW / DiskANN）三类结构及各自的失效条件，中层是 HNSW「内存换延迟」与 IVF-PQ「量化换内存」两条路线（M / efSearch、nlist / nprobe 各自控什么），下层是三个比选索引更常出事的工程坑（过滤顺序、更新膨胀、度量不一致）。](img/concept-ann-index.svg)

读法：**三类结构换的是不同资源**——哈希换实现简单、树换低维效率、图换高维召回；没有一种在高维、大规模、强过滤三个条件同时满足时还最优。

| 结构 | 代表 | 强项 | 退化条件 |
| :--- | :-- | :-- | :-- |
| 哈希 | LSH | 实现简单、可并行 | 召回随维度下降明显 |
| 树 | KD-tree、随机投影树 | 低维（< 50）精确或高召回 | 高维剪枝失效，退化成全扫 |
| 图 | HNSW、DiskANN | 高维高召回、查询快 | 内存吃紧、频繁更新 |

## HNSW and IVF-PQ

两种最常被放在一起比较的实现，优化的其实是不同资源：

| 维度 | HNSW | IVF-PQ |
| :--- | :-- | :-- |
| 结构 | 分层可导航小世界图 | 聚类分桶（IVF）+ 子空间量化（PQ） |
| 关键参数 | `M`（每点边数）、`efConstruction`（建图搜索宽度）、`efSearch`（查询搜索宽度） | `nlist`（桶数）、`nprobe`（查几个桶）、`m`（子量化器个数）、`nbits` |
| 内存 | 向量 + 图边（每点约 2M 个邻居指针） | 每条向量压成 m × nbits/8 字节 |
| 召回调节 | 调大 `efSearch`（延迟线性上升） | 调大 `nprobe`、增加码本精度 |
| 适合 | 内存充足、要低延迟 | 数据量大、内存紧张、能容忍近似距离 |

PQ 的本质是**把距离计算搬进码本空间**：不还原原始向量，直接用查表算近似距离。所以它的瓶颈不是 IO 而是码本精度，`m` 太小、`nbits` 太低，召回就塌。HNSW 的瓶颈是内存与图质量：`M` 太小会连不通「远处的簇」，出现召回断层。

## Distance and Normalization

度量函数必须和索引、和入库时的预处理一致：

| 度量 | 何时用 | 陷阱 |
| :--- | :-- | :-- |
| L2 | 向量未归一化、关心绝对距离 | 归一化后用 L2 与 cosine 排序等价，但仍会多算一次 |
| 内积（IP） | 已归一化，或分数本身有意义（推荐打分） | 未归一化时 IP 会偏好长向量 |
| cosine | 文本/图像嵌入的默认直觉 | 多数实现内部即「归一化 + IP」，重复归一化不改变结果但耗 CPU |

一条实用规则：**入库前统一归一化，之后只用 IP**。这样索引参数、召回评估、线上查询三处的口径一致，省掉大量「线下测得好、线上不准」的排查。

## Filtering

向量检索与标量过滤混用时，顺序决定召回：

| 方式 | 做法 | 后果 |
| :--- | :-- | :-- |
| pre-filter | 先按标量条件圈出候选，再在候选里搜 | 召回准，但要求过滤条件本身能走索引 |
| post-filter | 先搜 top-K，再丢掉不满足条件的 | K 不够大时结果大量为空 |
| 混合（in-graph filter） | 在图遍历时判断条件，跳过不合规节点 | 实现复杂，过滤选择性高时效率最好 |

绝大多数「查不到结果」的事故都属于 post-filter：过滤比例 1% 时，top-10 里可能一条都不剩。处置要么放大 K，要么把过滤条件下推到索引层（Milvus 的分区键/标量索引、pgvector 的部分索引都是这个思路）。

## Products in Context

| 形态 | 代表 | 适用 |
| :--- | :-- | :-- |
| 专用向量库 | [Milvus](/docs/CS/DB/Milvus/Milvus.md)、Qdrant、Weaviate、Pinecone | 亿级以上、独立扩缩容、多索引类型 |
| 关系库扩展 | PostgreSQL + pgvector、MySQL 生态的向量插件 | 已有关系数据、规模中等（千万级以内）、想避免双写 |
| 库/嵌入式 | FAISS、hnswlib | 离线批处理、研究评估、自建服务的内核 |
| 检索/分析引擎内置 | Elasticsearch/OpenSearch、ClickHouse | 已有全文或 OLAP，向量只作辅助召回 |

选型的分界线通常不是「谁更快」，而是**数据是否需要与业务表强一致**：需要事务一致就倾向关系库扩展（pgvector），需要独立扩缩容与多索引共存就倾向专用向量库。

## Engineering Checklist

1. 先定度量与归一化，再建索引——度量变了，索引必须重建。
2. 用 `recall@10` 与 P99 延迟一起验收，单独看任何一个都会误导。
3. 过滤比例超过 10% 时，先验证 pre-filter 路径，别信默认行为。
4. 频繁更新的集合按「批量重建」设计，而不是依赖增量删除（HNSW 的删除是标记，不会立刻回收内存）。
5. 索引参数（`M` / `efSearch` / `nprobe`）要写进配置并和压测数据绑定，换硬件就要重测。

## Links

- [BLink-Tree](/docs/CS/DB/Concept/BLink-Tree.md)
- [Index](/docs/CS/DB/Concept/Index.md)
- [DB](/docs/CS/DB/DB.md)
- [Milvus](/docs/CS/DB/Milvus/Milvus.md)
- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)

## References

1. [ANN-Benchmarks](https://ann-benchmarks.com/)
2. [facebookresearch/faiss](https://github.com/facebookresearch/faiss)
3. [Milvus: Index Types](https://milvus.io/docs/index.md)
4. [pgvector](https://github.com/pgvector/pgvector)
