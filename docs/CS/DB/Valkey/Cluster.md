# Cluster

> [!IMPORTANT]
> 本文以 **Valkey 9.2.2** 为基线；集群命令与 Redis 侧实现不通用。

## No Center

Valkey Cluster 没有中心节点：16384 个 slot 按 key 的哈希分配，节点之间用 Gossip 互相探活并传播拓扑。这意味着**集群元数据没有一个权威查询点**，客户端必须自己缓存拓扑、并处理 `MOVED` / `ASK` 重定向。

这个设计决定了三件事：

1. 客户端库质量比集群本身更影响体验（拓扑刷新不准就频繁重定向）。
2. 拓扑变更靠传播，存在短暂的不一致窗口。
3. 运维脚本不能假设"连一个节点就能拿到全局状态"。

![图 6. 集群三件事：读法——先分清是"slot 归属错""迁移卡住"还是"客户端拓扑过期"](./img/valkey-cluster-slot.svg)

## Per-Slot Observability

8.0 给每个 slot 引入独立字典与 per-slot 指标（key 数、CPU 时间、网络吞吐），`CLUSTER SLOT-STATS` 可以直接看到热点分布。

价值在于把"哪个 slot 在烧 CPU"这种以前只能猜的问题变成可查询项；代价是官方量到约 **0.7% QPS** 的额外开销。

注意它的粒度是 slot 而非 key：一个 slot 里可能有几万个 key，看到某 slot CPU 高之后仍要往下定位具体 key（用 `HOTKEYS` 或大 key 分析）。

## Migration

slot 迁移是三段式：`IMPORTING` → 搬运 key → `NODE`/`STABLE` 归属切换。中间任何一步中断，都会留下"半迁移"状态。

8.0 起，**迁移状态在执行 `CLUSTER SETSLOT` 之前先同步复制到副本**，故障切换后可接着把迁移做完，缩小空窗。在这之前，主节点迁移中途挂掉，副本并不知道哪些 slot 正在迁，只能人工判断重来。

9.0 把迁移做成了服务端原语：

| 命令 | 作用 |
|---|---|
| `CLUSTER MIGRATESLOTS` | 发起一批 slot 的迁移 |
| `CLUSTER GETSLOTMIGRATIONS` | 查看进行中的迁移 |
| `CLUSTER CANCELSLOTMIGRATIONS` | 取消迁移 |
| `CLUSTER FLUSHSLOT` | 清空某个 slot 的数据 |

9.1 再补 `CLUSTER SCAN`，客户端不必自己拼 slot 遍历。这套命令 Redis 侧没有对应实现（它走另一套 `CLUSTER MIGRATION`），**运维脚本不能照抄**。

## Distributed KV Caching

9.2 GA 同时上线了"分布式 KV 缓存"能力（配套 Valkey Search 1.3，2026-11-18 GA）：把缓存做成跨整个 GPU 机群的共享层，服务于推理场景。

它改变的是集群的角色定位：不只做"分片的键值存储"，还承担"跨节点的语义检索/前缀复用"。要不要用取决于负载——普通缓存与会话存储用不上这套检索能力，反而多一层模块依赖。

## Reading Failures

| 现象 | 更可能的原因 | 先查 |
|---|---|---|
| 大量 `MOVED` | 客户端拓扑过期 | 客户端是否按重定向刷新拓扑 |
| 大量 `ASK` 持续不退 | 迁移未收尾 | `CLUSTER GETSLOTMIGRATIONS`、节点日志 |
| 某个 slot 请求变慢 | 热点 slot 或大 key | `CLUSTER SLOT-STATS` → 具体 key |
| 少数节点内存明显偏高 | slot 分布不均 | slot 归属表与 key 数量分布 |
| 切换后部分 key 不可达 | 半迁移 + 拓扑未收敛 | 等待收敛，或按迁移状态续做 |
| 跨 slot 命令报错 | 命令本身不支持多 slot | 拆命令或改 hash tag 让 key 落同 slot |

最后一条是最常见的"迁移即报错"来源：`MGET` 跨 slot、Lua 里跨 slot 操作、事务跨 slot，都需要用 hash tag 把相关 key 固定在同一个 slot 上。
