> [!IMPORTANT]
> 本篇的内存动作链、优先级与默认值取 **TiDB v26.9.0** 源码（`pkg/util/memory/action.go`、`pkg/sessionctx/vardef`），行为对照官方文档 **v8.5 LTS**。

## Introduction

TiDB 的内存管理要同时防两类事故：**单条语句把节点打爆**（OOM kill，最致命）与**某些会话长期占着大量内存让其他会话饿死**（可用性问题）。前者的手段是「配额 + 超限动作」，后者是「全局水位 + 资源组」。

它比单机数据库复杂的地方在于：**内存消耗点分布在 SQL 层与存储层两侧**。SQL 层的算子树（hash join 的 build 侧、排序、聚合的中间结果）吃 TiDB 进程内存；预写集合（事务写集）、coprocessor 的中间结果吃 TiKV 内存。本页只讲 SQL 侧，存储侧的内存（BlockCache、MemTable）属 [TiKV](/docs/CS/DB/TiDB/TiKV.md)。

## Tracker Hierarchy

内存被组织成一棵 **Tracker 树**，每一层都能设配额，超限沿树向上冒泡：

| 层级 | 典型配额 | 超标后果 |
| :--- | :--- | :--- |
| 进程 / 实例 | `tidb_server_memory_limit` | 触发全局动作：GC 加速、找最大会话 kill |
| 会话 | — | 累计超限时成为「可被 kill 的候选」 |
| 语句（query） | `tidb_mem_quota_query`（默认 **1 GiB**） | 触发 `tidb_mem_oom_action` |
| 算子 / 子任务 | 由执行器自行申请 | 反压到上级，或触发 spill |

关键设计是**「先申请后使用」**：算子在使用内存前向 tracker `Consume`，被拒就自己想办法（spill 到磁盘或返回错误）。所以你会看到 `memory exceeds quota on xxx` 这样的错误信息——它来自 tracker，而不是操作系统。

## ActionOnExceed: A Chain, Not a Switch

`tidb_mem_oom_action` 只有两个取值（`CANCEL` / `LOG`），看起来很简单，但源码里的实现是一条**带优先级的动作链**（`ActionOnExceed` 接口 + `BaseOOMAction`）：

```go
type ActionOnExceed interface {
    Action(t *Tracker)
    SetFallback(a ActionOnExceed)   // 自己被触发过之后的后备动作
    GetFallback() ActionOnExceed
    GetPriority() int64
    SetFinished()
    IsFinished() bool
}
```

优先级常量（从低到高）：

| 优先级 | 动作 | 语义 |
| :--- | :--- | :--- |
| `DefPanicPriority` | **PanicOnExceed** | 向该会话发 `QueryMemoryExceeded` kill 信号，语句被中断 |
| `DefLogPriority` | **LogOnExceed** | 只记一条 warning，语句继续跑 |
| `DefSpillPriority` | 磁盘 spill | 把中间结果落盘换内存 |
| `DefCursorFetchSpillPriority` | 游标 fetch spill | 只写不读，换回的内存更多、性能损失更小 |
| `DefRateLimitPriority` | 反压限流 | 降速而不是报错 |

`GetFallback()` 那几行是关键：**已 finished 的后备动作会被跳过**，链被自动缩短。含义是——第一次超限用「日志」、第二次超限就用「kill」，同一句话不会反复只打日志而让进程真的 OOM。这是「一次超限不致命、持续超限才致命」的工程表达。

![图 1. 内存层级与超限动作链：读法——左侧是 Tracker 树（实例→会话→语句→算子），右侧是动作链按优先级依次 fallback，底部两个水位分别是单语句配额 1 GiB 与实例告警比例 0.7](./img/tidb-memory.svg)

## Server-Level Watermarks

| 变量 | 默认 | 作用 |
| :--- | :--- | :--- |
| `tidb_mem_quota_query` | **1 GiB** | 单条语句上限 |
| `tidb_mem_oom_action` | **`CANCEL`** | 单条语句超限动作（`LOG` 只记日志） |
| `tidb_server_memory_limit_gc_trigger` | **0.7** | 达到实例上限的 70% 就触发一次强制 GC |
| `tidb_server_memory_limit_sess_min_size` | **128 MiB** | 低于这个量的会话不进入「可 kill 候选」 |
| `tidb_memory_usage_alarm_ratio` | **0.7** | 触发内存告警日志与 metric 的比例 |

两层语义必须分清：

- **实例级上限**（`tidb_server_memory_limit`）超限时的动作不是「杀当前语句」，而是「**找出占用最大的若干会话并 kill**」——因为此时进程已经危险，牺牲几个会话比整体 OOM 更划算；
- **单语句上限**超限时只影响这一条语句，其他会话不受牵连。所以「调大 `tidb_mem_quota_query` 能救大查询」是错的，正确做法是让它能 spill，或拆批处理。

## Resource Control and RU

资源管控（Resource Control）把「谁可以用多少」从变量级提升到**资源组级**，计量单位是 **RU（Request Unit）**。

RU 是对「一次请求消耗了多少资源」的统一折算，大致按 CPU、读写字节数、KV 请求数加权。它的两个用途：

| 用途 | 机制 |
| :--- | :--- |
| **限流** | 资源组设 `RU_PER_SEC` 上限，超限的请求被排队而不是失败 |
| **隔离** | 不同组之间配额独立，避免 OLTP 被 OLAP 拖垮 |

`tidb_enable_resource_control` 在 v26.9.0 的 `vardef` 里默认 **true**（变量存在即生效，但需要有资源组定义才实际起作用）。默认的 `default` 组不设限，等于「不开管控」。

一个常被忽略的细节：**RU 限流点位于 TiKV 侧与 SQL 层的 token 桶**，所以它既管得住大查询的 CPU，也管得住它对存储层的冲击——这是它比 `max_execution_time` 更可靠的根因。对照 TiKV 侧的限流（`storage.rate-bytes-per-sec` 等）是「按存储节点」限，而 RU 是「按租户/业务」限，两者互补而非替代。

## Practical Patterns

| 场景 | 配置 | 理由 |
| :--- | :--- | :--- |
| 报表/ETL 与在线业务混跑 | 两个资源组，报表组设 `RU_PER_SEC` | 隔离 CPU 与 KV 请求，避免报表打崩 OLTP |
| 大查询频繁超内存 | 让它 spill（`tidb_mem_quota_query` 适度加大 + `tidb_enable_tmp_storage_on_oom`） | 用磁盘换内存，代价可控 |
| 实例频繁 OOM | 设 `tidb_server_memory_limit` = 物理内存 80% | 让 TiDB 自己 kill 会话，比 OOM killer 更可控 |
| 单条语句跑太久 | `max_execution_time`（仅 SELECT）+ 资源组限流 | 两者组合覆盖读与写 |
| 想定位「谁吃内存」 | `INFORMATION_SCHEMA.MEMORY_USAGE` / `MEMORY_USAGE_OPS_HISTORY` | 按会话/语句看 Tracker 快照 |

## Symptom to Cause

| 现象 | 机制原因 | 处理 |
| :--- | :--- | :--- |
| `memory exceeds quota on hashAgg` | 聚合中间结果超单语句配额 | 加 `tidb_mem_quota_query`，或改流式聚合 |
| TiDB 进程被 OOM killer 杀掉 | 未设实例级上限，或上限高于物理内存 | 设 `tidb_server_memory_limit` 并留 OS 余量 |
| 会话被无故 kill | 实例超限时按占用排序 kill | 查 `MEMORY_USAGE_OPS_HISTORY` 定位大户 |
| 大查询一直排队不返回 | 资源组 RU 超限被限流 | 提高 `RU_PER_SEC` 或调整分组 |
| GC 频繁触发 | 内存接近实例上限，`gc_trigger = 0.7` 反复命中 | 提升上限或降低并发，别关 GC 触发 |

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [Transaction](/docs/CS/DB/TiDB/Transaction.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [TiDB_Server](/docs/CS/DB/TiDB/TiDB_Server.md)
- [PD](/docs/CS/DB/TiDB/PD.md)

## References

- [TiDB 内存控制](https://docs.pingcap.com/zh/tidb/v8.5/configure-memory-usage)
- [资源管控（RU）](https://docs.pingcap.com/zh/tidb/v8.5/tidb-resource-control-ru-groups)
- https://github.com/pingcap/tidb/blob/v26.9.0/pkg/util/memory/action.go
