# Tenants

> [!IMPORTANT]
> 本文以 **OceanBase 社区版 4.4.2 LTS** 为基线。

## What A Tenant Is

租户是集群内相互隔离的逻辑实例：CPU、内存、IO 全部隔离。对使用者而言，**一个租户就是一个独立的数据库**；对物理机而言，一套集群承载了很多个租户。

这是 OceanBase 与 MySQL 最根本的模型差异：

| 维度 | MySQL | OceanBase |
|---|---|---|
| 隔离单位 | 实例（独立进程 + 独立端口） | 租户（同一进程内的资源切片） |
| 装 50 个小库 | 50 个实例 | 1 套集群 + 50 个租户 |
| 隔离强度 | 进程级 | 配额级（CPU/内存/日志盘） |
| 元数据 | 各自独立 | 集群统一，`sys` 租户承载 |

隔离强度是这层设计的取舍点：配额级隔离意味着**一个租户跑满 CPU 仍可能与邻居争抢**（尽管 Unit 有 MIN/MAX CPU 约束）。所以「多租户便宜」的代价是「隔离不如独立实例硬」。

## Three Layers

资源按 **Unit → 资源池 → 租户** 三层分配：

![图 4. 三层资源模型：读法——先看池绑了哪些 Zone，再看每个 Zone 几个 Unit](./img/ob-tenants.svg)

| 层 | 是什么 | 关键参数 |
|---|---|---|
| Unit | observer 进程内按租户切出的虚拟容器 | `MAX_CPU`、`MIN_CPU`、`MEMORY_SIZE`、`LOG_DISK_SIZE` |
| Pool | 分布在各节点的 Unit 集合 | `UNIT_NUM`、`ZONE_LIST` |
| Tenant | 绑定 Pool 的隔离实例 | `RESOURCE_POOL_LIST`、`ob_tcp_invited_nodes` |

两个参数的语义值得单独说：

- `UNIT_NUM` 决定这个租户在**每个 Zone** 里铺几个 Unit。它同时是该租户的分区并行上限来源——Unit 越多，能并行的分区越多。
- `ZONE_LIST` 决定数据落在哪些 Zone。漏配 Zone 会让副本数不足，直接影响可用性而不是性能。

## Creating A Tenant

三步顺序不能乱：

```sql
CREATE RESOURCE UNIT unit_web MAX_CPU 4, MIN_CPU 2, MEMORY_SIZE '16G', LOG_DISK_SIZE '50G';
CREATE RESOURCE POOL pool_web UNIT = 'unit_web', UNIT_NUM = 2, ZONE_LIST = ('zone1','zone2');
CREATE TENANT web_tenant RESOURCE_POOL_LIST = ('pool_web') SET ob_tcp_invited_nodes='%';
```

`ob_tcp_invited_nodes` 是租户级 IP 白名单，漏配的典型表现是「能连上 sys，连不上业务租户」——这条错通常被误判成网络或防火墙问题。

建完租户只是有了容器，还要建用户与库：

```sql
-- 以 root@web_tenant 登录后
CREATE DATABASE app DEFAULT CHARACTER SET utf8mb4;
CREATE USER 'app_user' IDENTIFIED BY 'xxx';
GRANT ALL ON app.* TO 'app_user';
```

## Sizing

容量规划的顺序是「先算 Unit，再算 Pool，最后算能不能塞下」：

1. 单租户峰值需要多少 CPU 与内存 → `MAX_CPU` / `MEMORY_SIZE`。
2. 要不要跨 Zone 容灾 → `ZONE_LIST`。
3. 需要多少并行度 → `UNIT_NUM`。
4. 把各租户的 `MIN_CPU` 加总，不能超过物理核数（否则邻居会互相挤压）。

`MIN_CPU` 是保底、`MAX_CPU` 是上限：超卖发生在 MAX 之间，稳定性风险藏在 MIN 之和里。这一点与容器资源限额的思维一致。

## Operations

| 操作 | 命令要点 |
|---|---|
| 查看租户 | `SELECT * FROM oceanbase.DBA_OB_TENANTS;` |
| 查看 Unit 分布 | `SELECT * FROM oceanbase.DBA_OB_UNITS;` |
| 扩容租户 CPU/内存 | `ALTER RESOURCE UNIT unit_web MAX_CPU 8;` |
| 增删 Unit | `ALTER RESOURCE POOL pool_web UNIT_NUM = 3;` |
| 租户扩 Zone | 先建资源池包含新 Zone，再 `ALTER TENANT ... RESOURCE_POOL_LIST` |

三个易错点：

1. **不要在 sys 租户上跑业务**：sys 承载元数据与集群管理，业务负载会直接威胁整个集群。
2. 改 Unit 规格后要确认新的 Unit 已在各 Zone 落地（`DBA_OB_UNITS` 的 `STATUS`），否则租户处于中间态。
3. 租户间不共享连接池，应用侧连接数要按租户分别评估——「一套集群」不等于「一个连接池」。

## Comparison With Other Isolation Models

| 方案 | 隔离手段 | 成本 | 隔离强度 |
|---|---|---|---|
| 独立实例（MySQL） | 进程 | 高（内存按实例计） | 强 |
| 容器 + 独立实例 | 进程 + cgroup | 中 | 强 |
| OceanBase 租户 | 进程内配额 | 低 | 中（受 MIN/MAX 约束） |
| 同实例多 schema | 无 | 最低 | 无 |

选择时问一句：邻居跑满时，我能不能接受性能抖动？不能接受就用独立实例，能接受就用租户。
