# Replication

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## Shard-Wise, Not Global

Redis 的复制是"一条流"：主库把写命令按执行顺序追加到单一 backlog，副本按字节偏移拉。Dragonfly 的复制是"**每 shard 一条流**"：

- 每个 shard 有自己的 journal（与 AOF 共用同一份数据源）；
- 副本为每个 shard 起一个独立的同步 fiber；
- 因此"某个 shard 落后"是正常状态，全局只有一个 `master_link_status` 无法表达这种差异。

好处是天然的并行度：16 核主库对 16 核副本，同步带宽可以吃满 16 条流。代价是**没有全局顺序**，跨 shard 的因果关系要靠"每条命令自身原子 + 最终收敛"来兜底。

## What Gets Replicated

复制的是**写命令及其执行结果**，而不是原始参数。这一点决定了主从一致性的边界：

| 内容 | 怎么复制 |
|---|---|
| 普通写命令 | journal 记录命令名 + 键 + 效果 |
| 过期 | 惰性判定，不复制 `DEL`（副本自行判定；2.2 起副本默认不主动删） |
| 随机命令（`SPOP`、`SRANDMEMBER` 带写） | 复制**被选中的具体成员**，而不是随机命令本身 |
| 集合类写（`SADD`/`HSET`） | 复制实际生效的字段，跳过未变更项 |
| 脚本 | 复制脚本调用（效果确定性由脚本保证） |

"复制效果不复制命令"是让它能支持 `SPOP` 这类非确定性命令的唯一办法，但也意味着**命令实现必须在 journal 里如实记录"我改了什么"**——这条约束和 AOF 完全一致，因为二者共用 journal。

## Version Negotiation

副本在握手时上报版本，主库据此决定能发什么。`src/server/version.h` 里是一份递增的能力表：

| 版本 | 引入 | 能力 |
|---|---|---|
| VER1 | 1.4 – 1.10 | 副本 ACK、`REPLCONF capa` 回版本 |
| VER2 | 1.11+ | 有限的部分同步 |
| VER3 | 1.15+ | ACL 随复制下发 |
| VER4 | — | 周期性 lag 检查 |
| VER5 | — | 跨 master 的部分同步 |
| VER6 | 1.37+ | 每 shard 搜索索引定义 + HNSW 序列化（`RDB_OPCODE_VECTOR_INDEX`） |
| VER7 | — | Valkey 的 hash 字段过期编码 |
| `CURRENT_VER` | — | = VER7 |

这张表解释了升级顺序的硬约束：**先升副本、后升主库**。主库按 `min(自己, 副本)` 决定行为，反过来先升主库会让老副本收到它读不懂的 opcode（尤其是 VER6 的向量索引）。

## Full Sync and Partial Sync

全量同步用快照（与 Persistence 同一条序列化路径），部分同步用 journal 的 `lsn`：

| 参数 | 默认 | 作用 |
|---|---|---|
| `replication_timeout` | 30000 ms | 多久没 ACK 判定断链 |
| `replication_stream_output_limit` | 1 MB | 单次同步输出上限（背压） |
| `shard_repl_backlog_len` | 0 | 每 shard backlog 长度 |
| `shard_repl_backlog_time_ms` | 5000 | backlog 保留时长 |
| `shard_repl_backlog_max_bytes` | 0（自动） | backlog 字节上限 |
| `replication_dispatch_threshold` | 1500 | 攒多少字节再发一次 |
| `replicaof_no_one_start_journal` | true | 启动即建 journal，不等第一个副本连上 |
| `tls_replication` | false | 复制链路是否走 TLS |

三个 backlog 参数要一起看：`shard_repl_backlog_len=0` 表示"按时间与字节预算自动决定"，`shard_repl_backlog_time_ms=5000` 是硬保留窗口。于是**副本断线 5 秒内能部分同步，超过就必然全量**——这是一个明确可算的恢复窗口，不是"看情况"。

`replication_dispatch_threshold=1500` 是吞吐与延迟的折中：攒 1.5KB 发一次，避免每条命令一次系统调用；但它也意味着**主库写入到副本可见之间存在一个小于 1.5KB 的延迟窗口**，`WAIT` 的语义正是在这个窗口上做同步等待。

## Slot Migration vs Replication

两者长得很像但完全不同，排障时经常混淆：

| 维度 | 复制 | 槽迁移（集群模式） |
|---|---|---|
| 触发 | `REPLICAOF` | 集群协调器分配槽位 |
| 单位 | 每 shard 一条流 | 单个槽（或槽区间） |
| 数据方向 | 全量 + 增量持续 | 一次性搬运 + 短窗口追平 |
| 参数 | 见上表 | `migration_buckets_sleep_usec`、`migration_buckets_cpu_budget` |

槽迁移的参数说明它是"轻量后台任务"而非"同步操作"：每搬完一批 bucket 睡 `500 μs`，CPU 预算占 `0.2`（即 20%），一次最多序列化 10 个 bucket（`migration_buckets_serialization_threshold`）。**迁移期间主流程只承受两成 CPU**，代价是迁移变慢。

2.0.9 修的一条是"槽迁移一致性"——迁移中源端与目标端的视图不一致会导致丢键或重复。这类问题只能靠"迁移期间该槽的写必须被拦截"来解决，`incoming_slot_migration` / `outgoing_slot_migration` 两个类的存在就是为了这个。

## Failing Over

Dragonfly 自己**不做选主**。`REPLICAOF` 只是一个客户端命令，没有哨兵、没有 Raft：

- 主库挂了，副本会一直重试（按 `replication_timeout` 判定断链后进入重连循环）；
- 要切主，得由外部（编排系统、运维脚本）对某个副本发 `REPLICAOF NO ONE`，再让其他副本指向它；
- 因此**脑裂风险由外部承担**：如果两个节点都认为自己该是主，Dragonfly 不会替你仲裁。

这是刻意的取舍：把选主交给 K8s Operator、Redis Sentinel 兼容层或自研控制面，Dragonfly 只提供"可靠的从"这一半。

## Observability

复制健康度看三组指标：

- `dragonfly_connected_replica_lag_records`：每 shard 的 lag（记录数），这是最直接的落后度量；
- `dragonfly_replication_...`：全量同步次数、部分同步次数、失败次数；
- `INFO replication`：`master_link_status`、每个副本的 `slaveX` 行——但记住它是"聚合视图"，看不出单 shard 落后。

排障口诀：**全局正常但延迟抖动 → 看单 shard lag；单 shard 长期落后 → 看 backlog 是否已被挤出（即 5 秒窗口是否被打穿）。**

![图 9. 每 shard 一条同步流的拓扑：读法——注意"全局一个 link status"和"每 shard 一个 lsn"之间的落差](./img/dragonfly-replication.svg)

## Summary

- 复制按 shard 分多条流，没有全局顺序，靠单命令原子 + 最终收敛。
- 复制的是"效果"而非原始命令，所以 journal 必须如实记录改动。
- 版本表 VER1–VER7 决定能力，升级必须先副本后主库。
- 部分同步窗口由 `shard_repl_backlog_time_ms=5s` 硬性界定，超出即全量。
- 槽迁移是"低 CPU 预算的一次性搬运"，与复制是两套设施。
- 不提供选主，脑裂责任在外部控制面。
