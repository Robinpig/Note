# etcd in Comparison: ZooKeeper, Nacos and Consul

## Introduction

etcd、[ZooKeeper](/docs/CS/Framework/ZooKeeper/ZooKeeper.md)、[Nacos](/docs/CS/Framework/nacos/Nacos.md)、Consul 都能提供键值存储与协调能力，选型时容易混淆。它们的实质差异不在 API 形态，而在**一致性模型、数据模型、运维形态**三个层面的取舍。本篇以 etcd 为主轴做横向对照；[etcd.md](/docs/CS/Framework/etcd/etcd.md) 负责版本基线与 etcd 内部机制，这里补上共识算法、树模型、依赖栈、选型倾向等更完整的维度。

> 版本基线：etcd 3.7.4（commit 2e8a5c99，Go 1.26）。etcd 侧签名与行为以该 tag 源码为准；其余组件版本取 2026-11-30 官方发布页状态。以下两点是理解 etcd 3.7 对比定位的关键：
>
> - **Raft 是独立 module。** 本基线使用 `go.etcd.io/raft/v3 v3.7.0`，主仓库的调用侧在 `server/etcdserver/raft.go`；这不是 3.7 才首次引入模块边界。
> - **protobuf 大改。** 3.7 移除 gogo/protobuf，改用 `google.golang.org/protobuf`（3.7.4 为 v1.36.11）；新增 `RangeStream` RPC、支持 Unix socket（单成员）。

> [!NOTE]
> 选型第一性问题不是“哪个更好”，而是**数据能否丢失、读写需要怎样的一致性、客户端生态与运维成本能否接受**。注册中心的短暂分歧、配置中心的版本回滚和协调状态的丢失，是不同风险，不能只按“都是 KV 存储”归类。

## Version Baseline

| 组件 | 版本（取各自官方发布页） | 生态位置 |
| :--- | :--- | :--- |
| etcd | **3.7.4**（固定源码基线） | Kubernetes 默认 storage；通用强一致协调底座 |
| ZooKeeper | stable **3.9.7**；current **3.10.0** | 传统大数据组件（HBase、Kafka 等）的重要依赖 |
| Nacos | 最新 GA **3.3.1**；推荐 2.x **2.5.5** | 云原生配置中心 + 注册中心 |
| Consul | 以官方 releases 为准，不在本文固定易漂移小版本 | 服务发现 + 服务网格 + 多数据中心 |

> [!NOTE]
> Nacos 2.x 与 3.x 不能混谈：官方发布页标明 3.3.1 要求 Java 17，推荐的 2.5.5 要求 Java 8。版本号会继续变化，部署前应重新核对官方发布页与客户端兼容矩阵。

## Consistency Model

| 维度 | etcd | ZooKeeper | Nacos | Consul |
| :--- | :--- | :--- | :--- | :--- |
| 共识算法 | **Raft**（外置 `go.etcd.io/raft/v3`） | **Zab** | ephemeral naming 用 **Distro（AP）**；persistent naming 与 config 用 **JRaft（CP）** | Raft |
| 强一致操作 | 所有写 + 线性读（ReadIndex） | 写经 leader 广播；读可用 `sync()` 刷新视图 | config、persistent naming 走 CP；ephemeral naming 不保证强一致 | 所有写；HTTP 可要求一致性读 |
| 默认读 | 线性一致，可选 serializable | 本地顺序一致读，可能读到旧状态 | ephemeral naming 倾向本地 AP；persistent/config 走 CP | HTTP `default` 通常强一致；DNS 默认 `stale` |
| 读取最新状态 | 默认线性读即可 | 读取前调用 `sync()` | 选择 CP 路径并按 API 语义读取 | HTTP 使用 `consistent`，代价是额外 leader 确认往返 |
| 历史版本 | **MVCC，多版本可回溯** | 无（只有当前状态） | config 有版本治理，但不是 etcd 式 per-key MVCC | KV 无 etcd 式 revision 历史查询 |
| 写入确认 | 多数派（quorum） | 多数派 | 取决于 AP / CP 路径 | 多数派（quorum） |

**“读”是最大的差异点。** etcd 默认提供线性一致读（走 [ReadIndex](/docs/CS/Framework/etcd/raft.md)），需要吞吐时可显式请求 serializable——clientv3 的 `WithSerializable()` 正是这个开关。ZooKeeper 提供顺序一致性，follower 可以服务本地读，但读取前应调用 `sync()` 刷新该客户端与 leader 的视图。Consul HTTP 的 `default` 模式几乎总是强一致，但旧 leader 窗口仍可能返回 stale 数据；DNS 则默认 stale。Nacos 不能笼统归为 AP 或 CP：ephemeral naming 默认 AP/Distro，persistent naming 与 config 走 CP/JRaft。

etcd 的 MVCC 让同一个 key 的历史版本可按 revision 读取，并支撑 [watch](/docs/CS/Framework/etcd/watch.md) 从指定 revision 回溯——Kubernetes 的 `resourceVersion` 增量同步建立在这类能力上。这不是“etcd 独有 MVCC”的证明：Nacos config 的版本治理是另一套产品语义，ZooKeeper znode 与 Consul KV 也不提供 etcd 式 revision 历史。

> [!TIP]
> ZooKeeper 用 **znode 树模型**（`/a/b/c` 层级 + `persistent`/`ephemeral`/`container` 节点类型），etcd 用**扁平 key + 前缀范围查询**模拟层级。前者父子关系是数据结构的一部分，后者的 `/` 只是 key 的一部分——前缀查询与逐层 `getChildren` 可以解决相似问题，但 etcd 没有“父节点必须存在”的约束。

## Data Model and Capabilities

| 能力 | etcd | ZooKeeper | Nacos | Consul |
| :--- | :--- | :--- | :--- | :--- |
| 键值存储 | ✅ | ✅ | ✅ | ✅ |
| 层级命名空间 | 前缀模拟 | ✅ 原生树 | namespace + dataId/group | key 前缀 + namespace |
| Watch 机制 | gRPC 双向流，**支持历史回溯** | 标准 watch 一次性；3.6 起支持 persistent recursive watch | 2.x 使用长连接 gRPC 事件 | blocking query |
| 分布式锁 | ✅（`Concurrency` / [lease](/docs/CS/Framework/etcd/lease.md) + CAS） | ✅ 临时顺序节点 | ✅ | ✅ `lock` API |
| Leader 选举 | ✅ | ✅ 临时顺序节点 | 不以此为核心能力 | ✅ |
| 服务发现 | 需自行封装 | ✅ 原生（注册 / 订阅） | ✅ **原生主打** | ✅ **原生主打** |
| 配置管理 | KV 用法 | 非专用 | ✅ **原生主打** | KV 用法 |
| 原子多操作 | ✅ **Txn**（条件 + 原子操作） | ✅ **multi**（all-or-nothing，可带版本检查） | 不提供同类通用 KV Txn | ✅ **`/v1/txn`**（原子，最多 64 个操作） |
| 多租户 / 命名空间 | RBAC + key 前缀 / proxy 前缀；**无原生 tenancy** | 路径 + ACL | ✅ 显式 namespace | namespace + ACL |
| 权限模型 | RBAC + [TLS 双向认证](/docs/CS/Framework/etcd/security.md) | digest / IP ACL | 认证与权限控制 | ACL + token |

**服务发现与配置管理**是选型的分水岭：

- 要**通用协调底座**（自己做上层）→ etcd
- **开箱即用的注册中心**（Java 生态如 Dubbo 用 ZooKeeper）→ ZooKeeper / Nacos
- **服务发现 + 服务治理一体化** → Consul / Nacos

**原子多操作不是 etcd 独有。** etcd `Txn` 支持 `If...Then...Else` 条件分支；ZooKeeper `multi` 保证 all-or-nothing，并可做版本前置检查；Consul `/v1/txn` 同样是原子接口。Nacos 的配置与 naming API 是产品级能力，不能把它们当作通用分布式事务接口。

## Architecture and Dependencies

| 维度 | etcd | ZooKeeper | Nacos | Consul |
| :--- | :--- | :--- | :--- | :--- |
| 语言 | Go | Java | Java | Go |
| 外部依赖 | 无外部数据库 | 无外部数据库 | standalone 默认 Derby；cluster 推荐 MySQL；存在其他 DB/plugin | 无外部数据库 |
| 部署形态 | 单进程，`etcd`/`etcdctl`/`etcdutl` | 单进程，QuorumPeer | standalone / cluster | Server 集群 + 多数据中心 gossip |
| 存储 | bbolt backend + WAL/Snapshot | 快照 + 事务日志 | datasource plugin（Derby、MySQL、PostgreSQL、Oracle 等） | Raft 日志 + 服务目录状态 |
| 客户端协议 | gRPC（[HTTP/JSON 网关](/docs/CS/Framework/etcd/client.md) 兼容） | TCP 自定义协议（Jute）+ Curator | 2.x 长连接 gRPC；1.x HTTP long polling | HTTP/JSON + DNS |

etcd 的**零外部数据库依赖**是运维优势：一个二进制 + 一个 [data-dir](/docs/CS/Framework/etcd/cluster.md)，不需要额外数据库服务。Nacos 不能概括为“必须 MySQL”：standalone 默认内置 Derby；cluster 官方推荐 MySQL，但 datasource plugin 还支持 PostgreSQL、Oracle，并允许社区或自定义插件。ZooKeeper 同样无外部数据库，但需要 JVM 与配套运维。

**客户端协议**决定调试与集成方式。ZooKeeper 通常使用 Java/Curator 客户端，etcd v3 使用 gRPC + protobuf 并提供 HTTP/JSON gateway，Consul 直接提供 HTTP/JSON 与 DNS。Nacos 2.x 已使用长连接 gRPC，不能再把它描述为 1.x 的 HTTP long polling。

## Selection Tendency

| 场景 | 推荐 | 理由 |
| :--- | :--- | :--- |
| Kubernetes 后端 | **etcd** | 上游默认；当前默认 factory 仅内建 etcd3，但 `storage.Interface` 允许其他实现 |
| 云原生通用协调 | **etcd** | RBAC、事务、lease、gRPC；租户隔离需自行设计前缀/权限/集群边界 |
| Java 微服务注册中心 | Nacos | 服务发现 + 配置开箱即用，Spring 生态成熟 |
| 大数据组件依赖 | **ZooKeeper** | HBase、Kafka 等既有集成与运维惯性强 |
| 服务网格 | **Consul** | 服务目录、治理与 Envoy 集成成熟 |
| 需要跨语言、HTTP 调试 | **etcd / Consul** | etcd 提供 gRPC + HTTP/JSON gateway；Consul 提供 HTTP/JSON + DNS |

## ZooKeeper Capabilities

ZooKeeper 的几项能力与常见误解值得单独说明：

- **ephemeral 节点（临时节点）**：会话结束自动删除，是它实现分布式锁、Leader 选举的基础——锁 = 创建临时顺序节点 + watch 前驱。etcd 里对应的是 [lease](/docs/CS/Framework/etcd/lease.md) 过期自动删除 key。
- **标准 watch 是一次性的**：触发后需重新注册；但 `addWatch` 从 3.6 起支持 `PERSISTENT_RECURSIVE`，一次注册后持续监听指定路径及子路径，直到显式移除。etcd 的 watch 是可续的流，配合 MVCC 还能从指定 revision 续接。
- **follower 可服务本地读**：ZooKeeper 的顺序一致性不保证每次读都看到最新状态，读取前可调用 `sync()` 刷新客户端与 leader 的视图。不能写成“followers 不能服务读”。Raft 本身也不自动让 follower 提供线性读；etcd 的线性读依赖 ReadIndex 等机制。
- **原子 multi**：`multi` 中的操作 all-or-nothing，并可通过版本条件做前置检查；原子多操作并非 etcd 独有。

## Consul Unique Capabilities

Consul 在服务发现之上补了 etcd 与 ZooKeeper 都不内置的东西：**服务网格**（Service Mesh）、多数据中心（WAN gossip）、ACL token 体系，以及原生 KV 的**阻塞查询**（blocking query，不提供 etcd 式 revision 历史回溯）。HTTP API 默认 `default` 一致性，DNS 默认 `stale`；需要消除 default 的旧 leader 窗口时可使用 `consistent`。`/v1/txn` 提供原子 KV 多操作，单次最多 64 个操作。

## Nacos Unique Capabilities

Nacos 走出一条“配置 + 注册中心一体化”的路线，有几点其他组件没有或不主打：

- **ephemeral naming 默认 AP（Distro）**：网络分区时各节点可独立响应并允许短暂分歧；persistent naming 与 config 走 CP/JRaft。不能把整个 Nacos 简单归为 AP 或 CP。
- **配置中心是原生主打**：配置（dataId + group + namespace，版本化、支持灰度 / 回滚）是产品级能力；etcd 的配置只是 KV 的一层用法，没有同样的版本化治理。
- **存储不强制 MySQL**：standalone 默认内置 Derby；cluster 官方推荐 MySQL，但支持其他 datasource plugin，也允许社区或自定义插件。它不是“嵌入式存储 + MySQL 双写”。
- **2.x 客户端使用长连接 gRPC**：HTTP long polling 是 1.x 形态；2.x 默认客户端/服务端端口为 9848/9849，主端口仍为 8848。
- **Spring / Dubbo 生态开箱**：与 Spring Cloud Alibaba、Dubbo 深度集成；etcd 需要业务自行封装上层。

## Pitfall List

> [!WARNING]
> 跨组件对比最容易踩的不是技术差异，而是**版本事实抄错**与**默认值误植**：

1. **版本事实会漂移** —— 本文只把 etcd 3.7.4 作为固定源码基线；Nacos 3.3.1 / 2.5.5、ZooKeeper stable 3.9.7 / current 3.10.0 是 2026-11-30 官方发布页状态，部署前必须重新核对。
2. **etcd 主仓库只保留 raft 调用侧** —— 本基线的算法实现位于独立 module `go.etcd.io/raft/v3 v3.7.0`，调用侧是 `server/etcdserver/raft.go`。想读 `RawNode` / `Ready` 实现要去该模块。
3. **v2 代码保留不等于 v2 API 可用** —— 3.7 已移除 v2 HTTP/active 数据面，但 3.7.4 仍有 `v2store`、`EventHistory` 与 membership snapshot 兼容代码。
4. **Nacos 的存储与客户端不能照搬旧资料** —— standalone 默认 Derby，cluster 推荐 MySQL；2.x 使用长连接 gRPC，不是 1.x 的 HTTP long polling。
5. **读默认值不能互相移植** —— etcd 默认线性读；ZooKeeper 本地读可能旧，需 `sync()`；Consul HTTP `default` 通常强一致但有小窗口，DNS 默认 stale。
6. **原子多操作不是 etcd 独有** —— ZooKeeper `multi` 与 Consul `/v1/txn` 都是原子接口。
7. **Kubernetes 默认 etcd，不等于架构上只能 etcd** —— apiserver 依赖 `storage.Interface` 抽象，但上游当前默认 factory 只内建 etcd3；etcd 自身也没有原生多租户。
8. **etcd 3.7 的 RPC 与 protobuf 已非旧形态** —— 改用 `google.golang.org/protobuf`；新增 `RangeStream`、支持 Unix socket。按旧资料写集成代码会编译不过或行为不符。

## Links

- [request](/docs/CS/Framework/etcd/request.md)
- [Core_Mechanisms](/docs/CS/Framework/etcd/Core_Mechanisms.md)
- [read](/docs/CS/Framework/etcd/read.md)
- [features](/docs/CS/Framework/etcd/features.md)
- [concurrency](/docs/CS/Framework/etcd/concurrency.md)
- [gateway](/docs/CS/Framework/etcd/gateway.md)

## References

1. [etcd versus other key-value stores](https://etcd.io/docs/v3.7/learning/why/)
2. [Upgrade etcd from v3.6 to v3.7](https://etcd.io/docs/v3.7/upgrades/upgrade_3_7/)
3. [Announcing etcd v3.7.0](https://etcd.io/blog/2026/announcing-etcd-3.7/)
4. [Apache ZooKeeper Releases](https://zookeeper.apache.org/releases.html)
5. [Apache ZooKeeper Programmer's Guide](https://zookeeper.apache.org/doc/r3.9.7/zookeeperProgrammers.html)
6. [Apache ZooKeeper JavaDoc（sync / multi / addWatch）](https://zookeeper.apache.org/doc/r3.9.7/apidocs/zookeeper-server/org/apache/zookeeper/ZooKeeper.html)
7. [Apache ZooKeeper AddWatchMode JavaDoc](https://zookeeper.apache.org/doc/r3.9.7/apidocs/zookeeper-server/org/apache/zookeeper/AddWatchMode.html)
8. [Nacos Release History](https://nacos.io/en/download/release-history/)
9. [Nacos Standalone Deployment](https://nacos.io/en/docs/latest/manual/admin/deployment/deployment-standalone/)
10. [Nacos Cluster Deployment](https://nacos.io/en/docs/latest/manual/admin/deployment/deployment-cluster/)
11. [Nacos Datasource Plugin](https://nacos.io/en/docs/latest/plugin/datasource-plugin/)
12. [Nacos 2.0 Compatibility（gRPC 长连接）](https://nacos.io/en-us/docs/v2/upgrading/2.0.0-compatibility.html)
13. [Nacos Consistency and Consensus（Distro / JRaft）](https://nacos.io/en/docs/ebook/agxdnq/)
14. [Consul API Consistency Modes](https://developer.hashicorp.com/consul/api-docs/features/consistency)
15. [Consul Transaction API](https://developer.hashicorp.com/consul/api-docs/txn)
16. [Consul Documentation - Introduction](https://developer.hashicorp.com/consul/docs/intro)
17. [Kubernetes v1.37.2 storagebackend factory](https://github.com/kubernetes/kubernetes/blob/v1.37.2/staging/src/k8s.io/apiserver/pkg/storage/storagebackend/factory/factory.go)
18. [Kubernetes v1.37.2 storage.Interface](https://github.com/kubernetes/kubernetes/blob/v1.37.2/staging/src/k8s.io/apiserver/pkg/storage/interfaces.go)
