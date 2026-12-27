# Operations

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## Topology

生产上的标准形状是三件套：

```
        ┌──────────────┐
 client │ Coordinator  │  解析 / 优化 / 调度 / 汇总
        └──────┬───────┘  不做重活，但要大堆 + 好 CPU
               │ HTTP
   ┌───────────┼───────────┐
   ▼           ▼           ▼
┌──────┐   ┌──────┐   ┌──────┐
│Worker│   │Worker│   │Worker│  内存 + 本地盘（spill）+ 网络
└──┬───┘   └──┬───┘   └──┬───┘
   ▼          ▼          ▼
 Hive/S3   MySQL/Kafka  Iceberg ...
```

三条硬约束决定了这个形状：

1. **coordinator 必须是单点**（或主备）。它持有全部查询状态与元数据缓存，多活需要外部协调。
2. **worker 必须有无本地盘的暂存空间**。spill 目录写网络盘等于把内存问题转移成网络问题。
3. **catalog 元数据只在 coordinator 侧**。worker 不知道表结构，只执行计划。

## Sizing

| 角色 | CPU | 内存 | 磁盘 | 网络 |
|---|---|---|---|---|
| Coordinator | 16~32 核（优化器吃单核，但并发多） | 大堆（64~128G），GC 是主要瓶颈 | 小 | 中等 |
| Worker | 与内存配比决定（通常 1 核 : 8~16G） | 决定单机能扛多少并发查询 | **本地 NVMe**，容量 ≥ spill 上限 | 高（exchange 是主要流量） |

配比的经验规则：**worker 的堆 = 单机能承受的 user memory / 0.4**。因为 node 级配额默认是可用堆的 10%，headroom 是 30%，剩下还要给 system memory 与框架。堆给太小会让配额算出来极小（一堆查询排不上），堆给太大则 GC 停顿不可控。

## Configuration Files

Presto 的配置是三个文件 + 一个目录：

| 文件 | 内容 | 最容易配错的项 |
|---|---|---|
| `config.properties` | 角色、端口、discovery 地址、各类配额 | `query.max-memory-per-node`（忘配就吃默认百分比） |
| `jvm.config` | 堆、GC、GC 日志 | `-Xmx` 与容器内存不一致 |
| `catalog/*.properties` | 每个数据源一份 connector 配置 | `hive.metastore.uri`、S3 凭证 |
| `log.properties` | 日志级别 | 排查时忘了开 `com.facebook.presto=DEBUG` |

`config.properties` 里几个必须显式确认的项：

| 配置 | 为什么必须确认 |
|---|---|
| `coordinator=true|false` | 配错会出现"worker 也在跑优化器"的畸形集群 |
| `discovery.uri` | worker 靠它找 coordinator，配错则永远 `INACTIVE` |
| `node-scheduler.include-coordinator` | 小集群常开，大集群必须关（否则大查询会把 coordinator 拖死） |
| `query.max-memory` / `query.max-memory-per-node` | 默认值对小集群太宽、对大集群太窄 |
| `experimental.spiller-spill-path` | 不配则落默认临时目录，可能落在系统盘 |
| `http-server.http.port` | 防火墙与安全组要一起改 |

## JVM

Presto 的性能问题有一半最终落到 GC 上，原因是它的内存形态：**大量中等大小对象、长生命周期哈希表、成批的 page 缓冲**。

| 项 | 建议 | 理由 |
|---|---|---|
| 堆大小 | 容器内存的 60~70%，留足堆外 | 堆外还有 Netty 缓冲与线程栈 |
| GC | G1（默认） | 大堆下停顿可控，不需要 CMS |
| GC 日志 | 必开，滚动 | 没有 GC 日志的内存问题只能靠猜 |
| `-XX:+ExitOnOutOfMemoryError` | 建议开 | OOM 后进程状态不可信，重启比带病运行好 |

一个反直觉的现象：**堆调大反而更容易内存不足**。因为配额是按堆的百分比算的，堆变大 → 单节点配额变大 → 单查询可以申请更多 → 单机总用量上升，而 GC 停顿同时变长。所以调堆必须和 `query.max-memory-per-node` 一起调。

## Spill

spill 是 Presto 唯一会写盘的地方，运维上要当一等公民对待：

| 项 | 建议 |
|---|---|
| 目录 | 本地 NVMe，**不要用网络盘/系统盘** |
| 容量 | ≥ `experimental.max-spill-per-node`，并留 20% 余量 |
| 压缩 | 默认 `NONE`；磁盘紧张时改 ZSTD |
| 加密 | 多租户或合规场景开 `experimental.spill-encryption-enabled` |
| 监控 | 目录使用率、spill 吞吐、spill 失败次数 |

spill 写满不是"变慢"，是**查询直接失败**。所以这两个上限（节点级与查询级）必须小于实际磁盘可用空间，而不是"配个看起来很大的数"。

## Monitoring

要盯的指标不多，但每个都有明确含义：

| 指标 | 异常含义 |
|---|---|
| Running / Queued queries | 排队数持续升高 = 准入或内存不足 |
| Cluster user memory 使用率 | 长期 > 80% = 配额偏松或查询太大 |
| Blocked drivers 数量 | 大量阻塞 = 下游不拉 / 内存等不到 |
| Split 队列各档长度 | 低档堆积 = CPU 不够；高档堆积 = 长尾严重 |
| GC 停顿与频率 | 停顿升高 = 堆或对象分配速率有问题 |
| Spill 速率与失败数 | 速率高 = 内存不足；失败 = 磁盘不够 |
| Worker 心跳 / 节点状态 | `INACTIVE` 增多 = 网络或 worker 过载 |

coordinator 的 Web UI 与查询详情接口能直接看到 stage 时间线，这是排查"慢在哪"的第一手材料。

## Troubleshooting Playbook

| 现象 | 第一步看什么 | 常见根因 |
|---|---|---|
| 查询一直 `QUEUED` | 资源组的 `hardConcurrencyLimit`、`softMemoryLimit` | 并发配额太小、内存软限已满 |
| `Too many queries` | `query.max-queued-queries` | 队列打满，负载超出集群容量 |
| `RUNNING` 但 CPU 空闲 | Blocked drivers、节点内存 | 等 exchange、等内存、下游不拉 |
| `Exceeded memory limit` | 查询的 user memory 峰值、broadcast 大小 | 大表广播、聚合基数爆炸、无统计信息 |
| 某个 stage 明显慢 | split 分布（是否倾斜）、单 split 大小 | 不可切分大文件、数据倾斜 |
| 大量 worker 空闲 | split 数、`task_concurrency` | split 太少、并发配置太小 |
| 查询莫名消失 | 客户端心跳、`query.client.timeout` | 客户端超时被判定失联 |
| worker 频繁 `INACTIVE` | GC 停顿、网络、磁盘 IO | 节点过载导致心跳延迟 |

排查顺序建议固定为：**查询状态 → stage 时间线 → split 分布 → 内存峰值 → GC**。跳步会让人过早怀疑优化器，而实际上问题常在 split 分布上。

## Upgrade

0.300 的模块搬家是**编译期结构变化**，对运行期没有影响：部署包、配置项、HTTP 接口都没变。所以升级判断看的是功能与兼容性，不是目录。

滚动升级的顺序：**先 worker，后 coordinator**。因为 coordinator 会向旧 worker 派新版本的 task 协议，反过来则可能出现旧 coordinator 不认识新 worker 的字段。升级前必须确认：

- 自定义 connector 是否按新 SPI 重新编译（SPI 变更通常是源码级不兼容）；
- `config.properties` 里被废弃的项是否还有引用（Presto 对废弃项通常只警告，但少数会直接启动失败）；
- spill 目录、临时目录在新版本是否换了默认路径。

![图 8. 部署形状与排障定位：读法——先看查询停在哪一层，再决定看哪个指标，别一上来就怀疑优化器](./img/presto-operations.svg)

## Summary

- coordinator 单点、worker 无共享，catalog 元数据只在 coordinator 侧。
- 堆与配额是联动的：改 `-Xmx` 必须同步改 `query.max-memory-per-node`，否则配额会自己漂移。
- spill 目录必须是本地盘，容量必须小于真实磁盘可用空间。
- 监控盯六个指标就够：运行/排队数、内存使用率、阻塞 driver、split 档位分布、GC、spill。
- 排障顺序固定：查询状态 → stage 时间线 → split 分布 → 内存峰值 → GC。
- 0.300 的模块搬家不影响部署，滚动升级先 worker 后 coordinator。
