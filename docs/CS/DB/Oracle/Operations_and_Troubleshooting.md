> [!IMPORTANT]
> 基线：Oracle AI Database 26ai（文档 Release 26，2026-10 更新）。

## 性能诊断的唯一入口：DB Time

Oracle 的性能方法论可以压缩成一个公式：

```
DB Time = DB CPU + 所有前台会话的等待时间
AAS（平均活跃会话）= DB Time / 采样时长
```

`AAS` 与 CPU 核数的比较决定一切：

- `AAS ≈ 核数`：系统刚好跑满，属于健康上限。
- `AAS >> 核数`：有排队，**去看等待事件**，不要看 CPU。
- `AAS << 核数`：资源闲置，慢的可能是应用侧或网络。

这条判断能避免最常见的错误：CPU 利用率 30% 却「数据库很慢」——那不是数据库慢，是某条 SQL 在等锁、等 IO、等提交。

## 三件观测工具的分工

| 工具 | 采样方式 | 用途 | 局限 |
|------|----------|------|------|
| **AWR** | MMON 每小时快照（默认保留 8 天） | 时段对比、Top SQL、Top 事件、趋势 | 粒度粗，抓不到瞬时尖峰 |
| **ASH** | 每秒采样活跃会话（内存中保留约 1 小时） | 定位「哪一秒、哪个会话、在等什么」 | 只覆盖活跃会话，短事务可能漏采 |
| **ADDM** | 基于 AWR 快照自动分析 | 给出「问题是什么、建议怎么改」 | 结论偏经验规则，要人工确认 |

使用顺序是：**AWR 定方向 → ASH 定时刻 → `DISPLAY_CURSOR` 定执行细节**。反过来（先看执行计划）会在错误的方向上花掉大量时间。

![图 12. 三层观测的采样粒度：读法——AWR 是小时级快照看趋势，ASH 是秒级采样抓尖峰，执行计划是单条 SQL 的算子级证据](./img/oracle-observability.svg)

## 等待事件：读法比清单更重要

等待事件不是「错误列表」，而是「时间花在哪」的分类。按性质分四类，定位手法完全不同：

| 类别 | 典型事件 | 根因方向 |
|------|----------|----------|
| **IO 类** | `db file sequential read`（单块读）、`db file scattered read`（多块读）、`direct path read` | 索引回表过多、全扫、并行直读；先看是否「读得太多」而不是「读得慢」 |
| **并发类** | `buffer busy waits`、`enq: TX - row lock contention`、`library cache: mutex X`、`cursor: pin S wait on X` | 热块、锁冲突、硬解析；加索引/打散热点/绑定变量 |
| **日志类** | `log file sync`（提交等 LGWR）、`log file parallel write`（LGWR 自己慢） | 提交频繁 → 批量提交；磁盘慢 → 换低延迟盘 |
| **集群类** | `gc cr block 2-way/3-way`、`gc buffer busy` | 见 [Cache Fusion](/docs/CS/DB/Oracle/RAC_and_Cache_Fusion.md) |

`log file sync` 与 `log file parallel write` 的区别是判断责任方关键：前者是「前台等」，后者是「LGWR 慢」。前者高而后者低，说明瓶颈在提交频率（应用问题）；两者都高，才是存储问题。

## 空间与内存的日常检查

- **表空间**：`DBA_TABLESPACE_USAGE_METRICS` 看真实使用率（不是 `DBA_FREE_SPACE` 的碎片视图）。临时表空间满了报 ORA-01652，要单独看 `DBA_TEMP_FREE_SPACE`。
- **归档与 FRA**：`V$RECOVERY_FILE_DEST` 的 `SPACE_LIMIT / SPACE_USED` 与 `V$ARCHIVE_DEST_STATUS` 的 `ERROR` 字段，必须一起看——前者满了会挂库，后者出错会静默停止传输。
- **段膨胀**：`DBMS_SPACE` 与 Segment Advisor 找可回收空间；26ai 强化了「回收表空间空闲空间」的自动化能力，但 `SHRINK SPACE` 与 `MOVE ... ONLINE` 仍要评估索引失效与回滚成本。
- **undo**：`V$UNDOSTAT` 看 `UNEXPIRED BLOCKS` 与 `ORA-01555` 计数；`TUNED_UNDORETENTION` 是当前实际保留时间，它是被空间倒逼的结果，不等于你设的 `UNDO_RETENTION`。

## True Cache：读扩展的另一条路

26ai 反复强调的 **True Cache** 是一个**只读的中间层缓存实例**：它通过网络接收主库的 redo 并持续应用，因此持有的是「几乎最新」的数据副本，读请求可以完全不走主库。

它的定位与三条边界：

- **只读**：写请求仍回主库，它不参与事务提交。
- **最终一致**：应用 redo 有微秒到毫秒级延迟，不能用于「读己之写」的强一致读。
- **与 RAC 不同**：RAC 是多实例共享同一份存储；True Cache 是每个缓存实例各有一份数据副本，因此没有 Cache Fusion 的跨节点块传输开销，扩展读更便宜。

选择逻辑：读多写少、能接受毫秒级延迟、又不想为 RAC 付私网与许可成本时，True Cache 是更轻的方案。

## 升级路径与不可逆点

| 当前版本 | 到 26ai 的路径 | 备注 |
|----------|----------------|------|
| 19c 及更早 | 必须**升级**（DBUA / 手工升级） | 跨多个大版本，需完整回归 |
| 23ai | 打 2025-10 的 Release Update（23.26.0）即成为 26ai | **无需升级、无需应用重新认证** |
| 26ai | 打季度 RU | 常规补丁节奏 |

26ai 明确了三件事：架构未变、API 未变、从 23ai 过来不需要 upgrade。真正需要警惕的是两处**不可逆**：

1. **`COMPATIBLE` 升级**：升上去就无法回退打开（部分 AI 向量新特性要求 `23.6.0`）。
2. **多租户与 local undo 的选择**：PDB 级 PITR、PDB 拔插都依赖它，后期改代价很高。

## 排障七步

| 步骤 | 看什么 | 结论 |
|------|--------|------|
| 1 | `AAS` vs CPU 核数 | 是否真的在排队 |
| 2 | AWR Top 10 前台事件 | 瓶颈类别（IO / 并发 / 日志 / 集群） |
| 3 | ASH 按 `SQL_ID` 聚合 | 哪条 SQL 贡献了 DB Time |
| 4 | `DISPLAY_CURSOR(allstats last)` | 计划对不对、基数估得准不准 |
| 5 | 对象级统计（`V$SEGMENT_STATISTICS`） | 是否集中在少数热对象 |
| 6 | 变化点（统计信息、DDL、升级、数据量） | 计划突变的诱因 |
| 7 | 处置：统计信息 → SQL 改写 → 索引 → SPM 固定 | 按成本从低到高 |

最后一条经验：Oracle 的绝大多数「性能问题」在证据链上是可闭合的——AWR 给时段、ASH 给会话、执行计划给算子。真正难的不是工具，而是**先怀疑数据分布和 SQL 写法，而不是先怀疑数据库**。
