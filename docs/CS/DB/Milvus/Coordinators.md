# Coordinators

> [!IMPORTANT]
> 本文基线 **Milvus v3.0.8**（commit `5cb562ac`）。3.0 已把 RootCoord / DataCoord / QueryCoord / StreamingCoord 合进单进程 **MixCoord**，本页讲的是这个合体后的进程：它暴露什么、取号从哪来、主备怎么摆。2.x 那种四个独立协调器各自一套端口的形态只在 [Deploy 2.x Archive](/docs/CS/DB/Milvus/Deploy_2x_Archive.md) 里有意义。

## Introduction

在 2.x 里，四个协调器是四个进程、四个端口、四份会话：RootCoord 管 DDL 元数据，DataCoord 管段生命周期，QueryCoord 管副本与目标视图，StreamingCoord 管 WAL 归属。它们之间的每一次交互都是一次跨进程 RPC。

3.0 把四者合成一个 **MixCoord** 进程，动机不是"少几个容器"，而是**调用频率**：写路径上每条消息要取 TimeTick、每个集合要取 ID、每次 DDL 要广播、每次分配要问 Balancer——这些调用都发生在同一条请求的关键路径上。合体后它们变成进程内调用，跨进程只剩下 Proxy/QueryNode/DataNode/StreamingNode 与 MixCoord 之间那一层。

代价也很实在：**MixCoord 成了全集群的强单点**。所以它必须能被主备接管，而主备机制又必须覆盖"四个协调器各自的状态机"，这正是 `sessionutil.Session` 在这个进程里承担的角色。

## One Process, Four Services

`internal/coordinator/mix_coord.go` 的 `NewMixCoordServer` 依次建出三个子协调器，第四个（StreamingCoord）稍后由 builder 装配：

- `rootcoord.NewCore(ctx, factory)`；
- `querycoordv2.NewQueryCoord(c)`；
- `datacoord.CreateServer(c, factory, datacoord.WithIndexDefinitionsChanged(queryCoordServer.IndexDefinitionsChanged))`——注意这个注入：**DataCoord 的索引定义变化要直接通知 QueryCoord**，合并后才可能是函数调用而不是 RPC；
- `initStreamingCoord()` 用 `streamingcoord.NewServerBuilder().WithETCD(...).WithMetaKV(...).WithSession(...).WithMixCoordClient(...)` 装配，其中 MixCoordClient 用 `syncutil.Future` 提前塞进去，解决构造期的循环依赖。

对外只开**一个 gRPC server**，但注册四个服务（`internal/distributed/mixcoord/service.go`）：`rootcoordpb.RegisterRootCoordServer`、`querypb.RegisterQueryCoordServer`、`datapb.RegisterDataCoordServer`，再加 `mixCoord.RegisterStreamingCoordGRPCService`。拦截器链是集群校验 + ServerID 校验 + 内部 TLS（`utils.EnableInternalTLS("MixCoord")`），因此**同一个端口上，四种角色的 RPC 共享同一套准入规则**——这也是"合体"最容易出事的地方：一条规则写错，四个角色一起被拒。

## Session and Active-Standby

MixCoord 的会话有两处与普通角色不同，都在 `initSession` / `Register` 里：

1. `session.Init(typeutil.MixCoordRole, s.address, true)` 之后**无条件** `SetEnableActiveStandBy(true)`。也就是说 MixCoord 恒处于主备模式，配置里的 `mixCoord.enableActiveStandBy`（回退 `rootCoord.enableActiveStandBy`）管的是别的角色在 2.x 式的独立部署下的行为，不是这一个开关。
2. `SetMixCoordMode(true)`：四个子协调器各自的 `Stop()` 不许停会话，**会话生命周期由 MixCoord 统一收口**，顺序是先停子协调器、再 `SetMixCoordMode(false)`、最后 `Stop()`。

主备切换的入口是 `session.ProcessActiveStandBy(activateFunc)`：备副本停在这个调用里等接管，一旦成为 ACTIVE 才执行 `activateFunc`。源码里给这件事留了两条注释，都很关键：

- `onActive` 回调**只在副本成为 ACTIVE 后触发**，"A standby replica never fires them"——所以任何"启动就注册 watcher、只该在主上跑"的逻辑都必须挂在 `OnActive` 上，否则备副本会先跑一遍；
- `Stop()` 必须**先 cancel ctx 再停 session**：在备副本上，cancel session 会让 `ProcessActiveStandBy` 返回 `context.Canceled`，只有 `s.ctx` 已结束时这个返回值才被当作正常关闭。

## Timestamp Oracle: One Allocator, Two Products

写路径上的两个"号码"——TimeTick（TSO）与 RowID/CollectionID 等（ID）——在 3.0 里由**同一个分配器实现**产出：

- `internal/tso/global_allocator.go` 的 `GlobalTSOAllocator` 包着一个 `timestampOracle`，后者只依赖 `kv.TxnKV`：它把"已分配到的物理时间窗口"持久化在 KV 的一个键里，`saveInterval` 默认 **3s**（源码里带着 `TODO: remove saveInterval` 的注释，说明这个周期语义正在被淘汰），`maxResetTSGap` 默认 **3s** 用于防止重启后时间回拨。
- `GenerateTSO(count)` 用「物理时间 + 逻辑计数」拼成 hybrid timestamp；逻辑位有上限 `maxLogical = 1 << 18`（262144）。当 `LimitMaxLogic` 打开且逻辑位用尽时，分配器会**睡到下一个物理 tick 再试**，而不是把逻辑位溢出到下一秒——这保证了同一物理毫秒内的时间戳严格单调、且不会跳变。
- `internal/allocator/global_id_allocator.go` 的 `GlobalIDAllocator` 就是 `NewGlobalTSOAllocator(key, base)` 加一句 `SetLimitMaxLogic(false)`：**ID 取的是同一个 hybrid timestamp 的逻辑位区间**（`Alloc(count)` 返回 `(start, end)`），因为逻辑位不再受限，一次可以取一大段。于是 ID 与 TSO 的单调性同源，Proxy 的 `rowIDAllocator` 批量预取 ID 才不会与 TimeTick 打架。

这个设计有一个必须讲清的后果：**ID 不是"序号"，而是"时间戳逻辑段"**。它数值上随时间增长、可批量、可比较大小，但不要拿它当"插入顺序"使用——真正的顺序仍然由 WAL 的 TimeTick 定义（见 [WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md)）。

## Metadata Plane

四个子协调器共用一套元数据 KV：MixCoord 持有 `metaKVCreator`，RootCoord 与 DataCoord 拿同一个 `kv.MetaKv`（`initStreamingCoord` 里也把它交给 StreamingCoord 的 builder）。逻辑根路径由 `etcd.rootPath`（默认 `by-dev`）确定，容量与后端选择的讨论见 [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md)。

这不只是省一个连接：**广播与元数据写入必须在同一个 KV 上**才可能做到"消息落 WAL + 元数据落 KV"的原子顺序（Broadcaster 的 ack 回调就在这条链上，见 [WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md) 的 Atomic Broadcast Path）。

## Management Plane

MixCoord 还额外承担一个与业务无关的面：`adminAuthEnabled` 打开时，9091 端口上的 `/management/*` 由 `adminauth.CachedRootVerifier` 做 HTTP Basic 认证（`mixCoordImpl` 里持有 `rootCredentialVerifier`，在 `initInternal` 注册、`Stop` 注销）。默认关闭，等于**内部端口默认不鉴权**——这一点在安全册里展开，见 [Security and Access](/docs/CS/DB/Milvus/Security_and_Access.md)。

![图 1. MixCoord 的内部构成：读法——最上面是一个 gRPC server 注册四个服务；中间四个子协调器共用同一份元数据 KV；左下是 TSO 与 ID 共用同一个 timestampOracle（逻辑位上限只对 TSO 生效）；右下是会话的主备语义，备副本停在 ProcessActiveStandBy 里，onActive 回调只在成为 ACTIVE 后触发](./img/milvus-mixcoord.svg)

## Configuration Surface

| 配置键 | 默认值 | 语义 |
| :--- | :--- | :--- |
| `mixCoord.enableActiveStandby` | 回退 `rootCoord.enableActiveStandby`，`refreshable:"false"` | MixCoord 形态下的主备开关；注意 MixCoord 进程本身恒走主备会话 |
| `rootCoord.enableActiveStandby` | false | RootCoord 独立部署时的主备开关 |
| `queryCoord.enableActiveStandby` | — | QueryCoord 独立部署时的主备开关，`session.SetEnableActiveStandBy` 的入参 |
| `dataCoord.enableActiveStandby` | false | DataCoord 独立部署时的主备开关 |
| `proxy.timeTickInterval` | 200 ms | Proxy 侧同步 TimeTick 的周期；3.0 里时序信号主要转由 StreamingNode 发出 |
| `rootCoord.dmlChannelNum` | 16 | DML PChannel 的数量，决定 VChannel 分配的物理上限 |
| `etcd.rootPath` | `by-dev` | 元数据逻辑根路径，四个子协调器共用 |

## Links

- [Milvus](/docs/CS/DB/Milvus/Milvus.md)
- [WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md)
- [Security and Access](/docs/CS/DB/Milvus/Security_and_Access.md)
- [Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md)
- [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md)

## References

- [Milvus v3.0.8 mix coord](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/coordinator/mix_coord.go)
- [Milvus v3.0.8 mixcoord grpc service](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/distributed/mixcoord/service.go)
- [Milvus v3.0.8 global tso allocator](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/tso/global_allocator.go)
- [Milvus v3.0.8 timestamp oracle](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/tso/tso.go)
- [Milvus v3.0.8 global id allocator](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/allocator/global_id_allocator.go)
- [Milvus v3.0.8 session util](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/util/sessionutil/session_util.go)
- [Milvus v3.0.8 paramtable component_param.go](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/paramtable/component_param.go)
