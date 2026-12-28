> [!IMPORTANT]
> 本篇的 TSO 编码、持久化窗口与调度组件取 **PD v26.9.1** 源码，行为对照官方文档 **v8.5 LTS**。

## Introduction

PD（Placement Driver）是 TiDB 集群的元数据与决策中枢。它对外提供两件不可替代的东西：**全局授时（TSO）**与**调度决策**；对内用 etcd 保存强一致的元信息。合起来它可以被理解为「时钟 + 大脑 + 记忆」，而三者失效的后果完全不同：

- 丢时钟 → 新事务无法开始（`Tso request failed`），已有事务可继续；
- 丢大脑 → 集群照常读写，但副本不再均衡、故障不再自愈；
- 丢记忆（etcd 多数派）→ 路由表无法更新，Region 变化后请求大面积失败。

这一页把三件事讲清楚：TSO 为什么必须持久化、调度决策怎么从心跳变成 operator、Placement Rules 如何把「放在哪」写成声明式约束。

## Why etcd

PD 自己是「建在 etcd 之上的服务层」：3 或 5 个 PD 节点各带一个 etcd 成员，Raft 保证元数据写入的多数派确认。选它的理由和 TiKV 选 Raft 同源：

- **强一致的元信息**：store 列表、Region 的副本分布、配置版本，做 leader 切换后不能丢也不能错；
- **Watch 语义**：TiKV 上报心跳、各内部角色订阅变化，不必轮询；
- **mini-transaction**：把一个 leader 从 A 迁到 B 这种「读-改-写」多步操作做成原子。

关键边界必须说清：**TiKV 之间不走 etcd**（TiKV 之间是 Raft，TiKV 与 PD 之间是 gRPC 心跳），etcd 里**不存用户数据**。

## TSO: Bits and Persistence

TSO 是一个 64 位整数，结构是定死的：

```
TS = physical_ms << 18 | logical      // logical ∈ [0, 2^18)
```

源码里就是一行 `uint64(physical)<<18 | uint64(logical)&0x3FFFF`（`pkg/utils/tsoutil`）。由此推三件事：

- **每毫秒最多 262144 个时间戳**（`maxLogical = 1 << 18`）。这既是并发上限，也是「同一毫秒内如何严格单调」的答案——逻辑位耗尽时强制把物理时间往后推 1 ms 再清零；
- **时间戳可以直接反解成人话**：`ParseTS` 取高 46 位即物理毫秒，所以 `SHOW TABLE ... REGIONS` 里那些长数字能算出真实时刻；
- **TSO 与墙钟绑定**，所以 PD 机器时钟漂移是正确性问题：`updateTimestampGuard = 1 ms` 要求「新取的物理时间至少比已持久化的时间大 1 ms」，`jetLagWarningThreshold = 150 ms` 用来在时钟回拨过大时告警。

持久化是 TSO 敢做单点授时的前提。每次推进不只把「当前时间」写进 etcd，而是写一个**未来窗口**：

1. 内存里的 TSO 物理时间推进到 `next`；
2. 计算 `save = next + saveInterval`，把 `save` 持久化到 etcd；
3. 内存里只允许发到 `save` 之前——**即「已发出」的时间戳永远落后于「已持久化」的窗口**。

`saveInterval` 的默认值是 `DefaultTSOSaveInterval = leaderLease(5 s)`，也就是**提前 5 秒把未来写进 etcd**。这样 leader 崩溃后新 leader 从 etcd 读到的下界已经超过任何已发出的时间戳，**不会出现两个 leader 发出同一段 ts**。这条设计是「PD 单点授时但不产生时间戳回退」的唯一保障。

![图 1. TSO 的位结构与持久化窗口：读法——上方 64 位被切成物理毫秒与 18 位逻辑，下方时间轴展示「已发出 < 已持久化」的 5 秒安全窗口，以及 leader 崩溃后新 leader 从持久化点继续授时](./img/tidb-pd-tso.svg)

**批量授时的真相**：TiDB 客户端并不是每次 `BEGIN` 都单独 RPC。TSO 请求在 PD 侧按批次合并（`tso` 包的 dispatcher / stream 实现），一个 gRPC 流里多个请求共享一次物理时间推进，这就是「PD 单点为什么没成为瓶颈」的原因。批量带来一个副产物：**同一批里取到的时间戳可能相同或极近**，所以不要用 ts 差值估事务耗时。

PD 还提供 **TSO keyspace group**（`pkg/keyspace`）——多租户场景下按 keyspace 分组授时，避免单租户把逻辑位吃满。

## What PD Stores

| 类别 | 内容 | 谁写 |
| :--- | :--- | :--- |
| 拓扑 | store 地址、label、状态（Up / Offline / Tombstone）、TiDB/TiFlash 节点注册 | TiKV 心跳、组件注册 |
| Region 元数据 | 每个 Region 的 range、epoch、副本分布、leader | TiKV region heartbeat |
| 规则与配置 | Placement Rules、Resource Groups、scheduler 配置、全局配置版本 | 用户 / scheduler |
| 协调状态 | DDL 的 `global_schema_version`、GC safepoint、TSO 持久化窗口 | TiDB / PD 自身 |

**不存**：表结构内容（在 TiKV 的 `m_` 前缀里）、用户 KV、统计信息本体。这三样都常被误认为在 PD。

## Scheduling Pipeline

调度是一条固定流水线，每一环都有独立源码目录，理解它比记住调度器名字更有用：

![图 2. PD 调度流水线：读法——最左是 TiKV 的 store/region 心跳流（hbstream），中间是 checker 发现偏差、scheduler 生成 operator、operator 控制器限流，最右是 operator 的 step 随心跳响应下发给 TiKV 执行](./img/tidb-pd-schedule.svg)

1. **心跳收集**（`pkg/schedule/hbstream`）：TiKV 的 store heartbeat 与 region heartbeat 走长连接流式上传，PD 汇总成内存中的集群视图；
2. **Checker** 发现问题（`pkg/schedule/checker`）：`replica_checker`（副本数不足/多余）、`rule_checker`（违反 Placement Rules）、`split_checker`（Region 该分裂）、`merge_checker`（相邻小 Region 可合并）、`learner_checker`、`joint_state_checker`、`label_checker`；
3. **Scheduler** 生成方案（`pkg/schedule/schedulers`）：`balance-leader`（读流量均衡）、`balance-region`（容量与写流量均衡）、`balance-hot-region`（热点专项）、`evict-leader` / `grant-leader`（下线与集中）、`evict-slow-store`（慢节点隔离）、`shuffle-*`（打散）、`split-scatter`；
4. **Operator** 把方案变成有序 step（`pkg/schedule/operator`）：典型链是 `AddLearner → PromoteLearner → TransferLeader → RemovePeer`，每一步都可中断、可回滚；
5. **Operator Controller** 做限流与排队（`operator_controller.go`、`operator_queue.go`）：同时运行的 operator 数量、单个 store 的并发、优先级（高优先级如 `admin` 可插队）；
6. **下发执行**：operator 的当前 step 挂在 region heartbeat 的响应里带回 TiKV，TiKV 执行完下一次心跳上报结果。

这套「决策在 PD、执行在 TiKV、状态靠心跳回传」的异步闭环，决定了两个运维事实：**（1）调度永远滞后于真实状态，突发流量下看到「调度慢半拍」是正常的；（2）PD 停摆时集群仍可读写，只是不再自愈**。

## Placement Rules

Placement Rules 是声明式的副本放置策略（`pkg/schedule/placement`：`rule.go` / `rule_manager.go` / `fit.go` / `region_rule_cache.go`）。它取代了早期的 `replica.config` 静态配置，GA 后在 v8.5 是唯一推荐方式。

一条规则的构成：

| 字段 | 含义 |
| :--- | :--- |
| `group_id` + `id` | 规则分组与唯一标识，支持多组规则叠加 |
| `start_key` / `end_key` | 作用范围，可精确到某张表、某个索引 |
| `role` | `voter` / `learner`（TiFlash 副本就是 learner 规则） |
| `count` | 该组内副本数 |
| `label_constraints` | 拓扑约束，如 `zone in [z1, z2]`、`host != ""` |
| `location_labels` | 隔离维度，如 `["zone","rack","host"]` |

三点必须理解到位：

- **规则定义目标，调度器负责逼近**：写规则不会搬数据，只是让 `rule_checker` 发现偏差、生成 operator；
- **`location_labels` 不是「尽量」而是「优先」**：TiKV 的 label 决定什么叫「同一个故障域」，label 配错（例如忘了 host）会让「跨机架隔离」形同虚设；
- **`fit.go` 做的是匹配与计数**：一条 Region 是否满足规则、还差几个副本、哪个 store 能放，都是在这里算的，`region_rule_cache` 缓存结果避免每次心跳重算。

## Failure Modes

| 场景 | 表现 | 机制原因 | 应对 |
| :--- | :--- | :--- | :--- |
| PD leader 切换 | 秒级 `Tso request failed`，事务开始失败 | etcd 选主期间无授时 | 3 节点、同机房低延迟部署 |
| 单个 PD 节点宕 | 无感 | 多数派仍在 | 尽快补齐节点 |
| PD 全不可用 | 新事务起不来；存量读靠本地缓存 ts 继续；调度停止 | 授时与路由更新中断 | 先恢复 PD，不要重启 TiKV |
| TSO 慢但 PD 活着 | `BEGIN` 延迟上升 | 批量流拥塞、或 etcd 写慢 | 看 `tso` 相关 metric 与 etcd fsync 延迟 |
| 调度不收敛 | Region 副本长期不均衡 | 限流过低、或规则互相矛盾 | `pd-ctl operator show`、检查规则冲突 |
| 时钟回拨 | 告警 `system time may be incorrect` | 物理时间与持久化值差 < 1 ms | 校准 NTP，PD 与 TiKV 必须同源 |

最后一条是这套设计里最容易被低估的风险：**TSO 的正确性建立在时钟单调上**。虚拟机热迁移、容器节点时间同步异常，都可能让 `updateTimestampGuard` 触发，届时 PD 会拒绝推进并持续告警——这不是 bug，而是宁可停也不发错时间戳的取舍。

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [Transaction](/docs/CS/DB/TiDB/Transaction.md)
- [TiFlash](/docs/CS/DB/TiDB/TiFlash.md)

## References

- [PD 调度](https://docs.pingcap.com/zh/tidb/v8.5/schedule-replicas-by-topology-labels/)
- [Placement Rules](https://docs.pingcap.com/zh/tidb/v8.5/configure-placement-rules/)
- [PD 配置文件](https://docs.pingcap.com/zh/tidb/v8.5/pd-configuration-file/)
- https://github.com/tikv/pd/tree/v26.9.1/pkg/tso
- https://github.com/tikv/pd/tree/v26.9.1/pkg/schedule
