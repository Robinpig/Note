# Architecture

> [!IMPORTANT]
> 本文以 **OceanBase 社区版 4.4.2 LTS** 为基线。

## Cluster and Nodes

集群由多个**对等**节点（OBServer）组成：每个节点都是一个 `observer` 单进程，内部同时跑 SQL 引擎、事务引擎与存储引擎，节点之间通过 TCP/IP 通信。

对等的含义是「没有专职角色」：任何一个 OBServer 都能接 SQL、跑事务、存数据。这与很多架构里「协调节点 / 数据节点」分工不同，也让扩容与故障切换的边界更简单——不需要重建角色。

一组「具有相似硬件可用性」的节点构成可用区（Zone），Zone 带 IDC 与 Region 属性。容灾布局（同城三 Zone、两地三中心）就是围绕 Zone 表达的：

| 布局 | 副本分布 | 能容忍 |
|---|---|---|
| 同城三 Zone | 三副本分三个 Zone | 单 Zone 故障 |
| 两地三中心 | 主城两 Zone + 备城一 Zone | 单城故障（视副本数） |
| 单 Zone | 多副本同 Zone | 仅节点级故障，不抗机房 |

## Tablet

表可以水平拆分为分区，每个物理分区对应一个 **Tablet**（有序存储数据记录的载体）。DML 与强一致读都落到 Tablet 上，所以**分区键的选择直接决定一次查询要不要跨节点**：

- 分区键与查询条件对齐 → 单机完成；
- 分区键与查询条件无关 → 广播到所有分区，再汇聚。

改分区键在 OceanBase 里不是「调参」而是「重建表 + 搬数据」，所以要在建模阶段就定下来。

## Log Stream and Replication

4.x 用**日志流（Log Stream, LS）**统一日志与复制：每个 Tablet 归属一个确定的日志流，一个租户的日志流总数由 `primary_zone` 与 locality 配置决定。

![图 2. 集群、Zone、Tablet 与日志流：读法——先看 Zone 布局，再看 Tablet 分布，最后看日志流的主副本在哪](./img/ob-architecture.svg)

复制规则：

1. 日志流有多副本，分布在不同 Zone，副本间用自研 Paxos 维持共识。
2. 其中一个副本为主副本（Leader），**只有主副本接受写入**。
3. 主副本要等**多数派副本持久化成功**才确认 Redo 写入成功 —— RPO = 0 就是这条规则。
4. 主副本故障后重新选举新主继续服务（RTO < 8 秒）。
5. 均衡层通过日志流的分裂与合并完成负载均衡。

与 MySQL 的对比值得记住：MySQL 的复制是「一个实例一条 binlog 流」，OceanBase 的复制单位是日志流，粒度介于实例与分区之间。这既是它能把「多副本一致性」和「分区水平扩展」缝在一起的原因，也是「扩容要搬家」的来源。

## Shared-Storage

4.4.0 起，除经典 Shared-Nothing 外还支持 **Shared-Storage**：

| 维度 | Shared-Nothing | Shared-Storage |
|---|---|---|
| 数据 | OBServer 本地盘 | 共享存储（对象存储/分布式存储） |
| 日志 | 日志流自身多副本 Paxos | 独立 LogService 持久化 |
| OBServer | 有状态 | 无状态计算引擎，本地仅缓存 |
| 扩容 | 搬 Tablet | 加计算节点，不搬数据 |
| 跨 AZ 容灾 | 副本跨 Zone | 单副本 + LogService 即可跨 AZ |

关键差别在**日志也共享**：LogService 独立承担日志持久化后，计算节点可以快速扩缩容，而不必为每个新节点重建副本。这条路径对「弹性优先、成本敏感」的部署更合适；对「延迟极致、链路最短」的部署，Shared-Nothing 仍更直接。

## Access Layer

OBProxy（又称 ODP）是无状态的接入层代理：把客户端 SQL 路由到正确的 OBServer，主副本切换、扩缩容对应用透明。生产环境应连 OBProxy 而不是直连节点。

| 端口 | 归属 | 用途 |
| :-- | :-- | :-- |
| 2881 | OBServer | MySQL 协议 SQL 端口（直连节点） |
| 2882 | OBServer | 节点间 RPC 通信 |
| 2883 | OBProxy | 应用统一入口 |
| 2884 | OBProxy | Prometheus 监控指标 |

用户名格式也是差异点，直连与经代理两种写法不能混用：

```shell
# 直连 OBServer：用户名@租户
mysql -h10.0.0.1 -P2881 -uroot@my_tenant -p
# 经 OBProxy：用户名@租户#集群名
mysql -h10.0.0.1 -P2883 -uroot@my_tenant#obcluster -p
```

## Failure Modes

| 表象 | 更可能的层 | 先看什么 |
|---|---|---|
| 能连 sys、连不上业务租户 | 租户白名单 | `ob_tcp_invited_nodes` |
| 连接被路由到错节点、偶发报错 | OBProxy | 代理拓扑缓存、主副本位置 |
| 写入延迟周期性抬升 | 日志流 | Paxos 落盘延迟、多数派所在 Zone 的磁盘 |
| 选举频繁 | 日志流 / 网络 | 是否有 Zone 网络抖动或磁盘慢导致心跳超时 |
| 单节点磁盘/CPU 明显偏高 | Tablet 分布 | 分区是否倾斜、日志流主副本是否集中 |
| SS 形态下延迟忽高忽低 | 缓存 / 共享存储 | 本地缓存命中率、共享存储带宽 |
