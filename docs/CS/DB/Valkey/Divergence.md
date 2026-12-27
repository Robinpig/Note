# Divergence from Redis

> [!IMPORTANT]
> 本文以 **Valkey 9.2.2** 对照 **Redis 8.12.2**；两边命令与配置都在持续变化，结论按版本核对，不按"谁更新"推断。

## Four Kinds of Divergence

同源 7.2.4 之后，差异集中在四类，每一类的迁移风险不同：

![图 7. 分叉到哪里：读法——迁移前做三张清单（命令、配置键、默认值），许可只决定你能怎么分发](./img/valkey-divergence.svg)

| 类别 | 差异表现 | 迁移风险 |
|---|---|---|
| 命令集 | 各有独有命令，名字与语义都不重合 | 中：客户端调不到就报错，容易发现 |
| 配置键 | 改名 + 新增（如 `slowlog-*` → `commandlog-*`） | **高**：旧名仍作别名，能启动但行为变化 |
| 默认值 | 如 `lazyfree-lazy-expire` 默认开、淘汰策略数量不同 | **高**：静默改变内存与淘汰行为 |
| 数据结构 | Redis 内建 vs Valkey 走模块 | 中：能力可用性判断容易错 |

风险最高的是后两类中的"静默差异"：不报错、不告警，但在高负载下表现不同。

## Commands

**Valkey 独有**：

- `COMMANDLOG` 命令族（8.1 起，接替并扩展 slowlog）
- `CLUSTER MIGRATESLOTS` / `FLUSHSLOT` / `GETSLOTMIGRATIONS` / `CANCELSLOTMIGRATIONS`（9.0）
- `CLUSTER SCAN`（9.1）
- `DELIFEQ`（9.0）、`HGETEX` / `HSETEX`（9.0）
- `SCRIPT SHOW`、`CLIENT CAPA` / `IMPORT-SOURCE`
- Sentinel 专用命令（如 `SENTINEL GET-PRIMARY-ADDR-BY-NAME`）
- `HOTKEYS`（9.2 内建热 key 检测）

**Redis 独有**：

- Array 族 `AR*`（8.8 起）
- `BACKUP` 命令族（8.10 起，基于 MP-AOF）
- `HIMPORT` 命令族（8.10 起，compact hash）
- `HOTKEYS`（Redis 侧同名能力，实现与开关不同）、`LMOVEM` / `BLMOVEM`、`XACKDEL` / `XDELEX` / `XNACK`、`SFLUSH`、`INCREX`

两边的"同名命令"也要小心：名字一样不代表参数与返回值完全一致，涉及新特性的命令应逐条看各自文档。

## Config Keys

| 场景 | Redis | Valkey |
|---|---|---|
| 慢日志阈值 | `slowlog-log-slower-than` | `commandlog-execution-slower-than`（旧名作 deprecated 别名） |
| 慢日志长度 | `slowlog-max-len` | `commandlog-slow-execution-max-len` |
| I/O 线程数 | 不可变配置（需重启） | `io-threads` 可运行时修改 |
| 双通道复制 | 无 | `dual-channel-replication-enabled` |
| RDMA | 无 | `rdma-*` 共 4 个键 |

改名项仍保留旧名作为别名，所以"配置能加载"不等于"配置生效路径一致"——用旧名时行为可能落到新的实现上。

## Default Values

| 配置 | Valkey 9.2 | Redis 8.12.2 | 影响 |
|---|---|---|---|
| `lazyfree-lazy-expire` | **1（开）** | 0（关） | Valkey 默认用后台线程释放过期 key，主线程更顺，但内存回收有延迟感 |
| 淘汰策略数量 | 8 种 | 10 种（8.6 起含 `lrm` 系列） | 从 Redis 迁来的 `*-lrm` 配置在 Valkey 上不可用 |
| 集群迁移命令 | `CLUSTER MIGRATESLOTS` 族 | `CLUSTER MIGRATION` 族 | 运维脚本不通用 |

`lrm`（只在写时更新访问时间）是 Redis 8.6 起的新策略，Valkey 侧没有对应实现——把它当成"Valkey 缺一个功能"不准确，更准确的说法是"两边的淘汰启发式不同"。

## Data Structures

Redis 8 把 JSON、时序、概率结构（Bloom / Cuckoo / Count-min sketch / Top-k / t-digest）、向量集都做成内建；Valkey 走独立模块生态（如 Valkey Search）。

所以判断能力可用性不能按"Redis 8 有所以 Valkey 没有"来推，也不能按版本号大小推——要落到具体命令或模块是否存在。反过来，Valkey 9.2 的 `Path Hash`、内建热 key 检测在 Redis 侧也没有对等物。

## License

| 版本 | 许可 |
|---|---|
| Redis ≤ 7.2.x | BSD-3-Clause |
| Redis 7.4.0 起 | RSALv2 + SSPLv1 |
| Redis 8.0.0 起 | RSALv2 + SSPLv1 + AGPLv3 三选一 |
| Valkey 全系 | BSD-3-Clause |

许可影响分发与托管形态，不影响功能。把许可差异当成功能差异，是选型讨论里最常见的误读。

## Migration Checklist

1. **命令清单**：`COMMAND DOCS` / `COMMAND INFO` 逐条对比业务实际用到的命令。
2. **配置 diff**：把 `config get *` 的输出对比，重点看改名项与默认值项。
3. **数据格式**：跨引擎回灌前核对 RDB 版本号空间。
4. **压测**：用同一份数据与同一客户端库，比 P99 与内存占用，而不是比 QPS 峰值。
