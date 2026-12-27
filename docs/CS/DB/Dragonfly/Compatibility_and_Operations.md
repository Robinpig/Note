# Compatibility and Operations

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## API Compatibility

Dragonfly 对客户端说 **RESP2 / RESP3**，不要求改客户端代码（这是它相对其它新引擎最大的优势）。兼容性分三档看：

| 档位 | 含义 | 例子 |
|---|---|---|
| 语义完全一致 | 可以无脑迁移 | `GET/SET`、`HSET`、`ZADD`、`EXPIRE` |
| 语义一致但行为可配 | 需要按场景确认 flag | 过期（副本是否自删）、淘汰（`cache_mode`）、压扁 |
| 不提供或只提供子集 | 迁移前必须显式检查 | 模块系统、部分管理命令、部分集群子命令 |

第二档最容易被忽略：**同一个命令在主库与副本上的行为可以不同**（2.2 起副本默认不删过期键）。迁移一个依赖"副本也会清理过期键"的监控脚本，就会在升级后误报。

## Cluster Mode

`cluster_mode` 有三个取值，源码注释写得很干脆：

> Possible values are 'emulated', 'yes' or ''

| 值 | 行为 |
|---|---|
| `""`（默认） | 不模拟集群，但**仍然按 key 分片**，客户端不需要 `CLUSTER` 支持 |
| `emulated` | 对客户端**伪造成一个单节点集群**：`CLUSTER SLOTS`/`SHARDS` 都返回"所有槽在我这"，客户端正常走集群协议 |
| `yes` | 真实多节点集群，槽位可迁移 |

`emulated` 是迁移期最实用的档位：客户端代码不用改（它以为在连集群），但底层还是一台机器。它的边界是**不能真正扩缩容**——所有槽都在本节点。

`experimental_cluster_shard_by_slot=false` 时按 hash tag 分片——同一 tag 的键落在同一 shard，这样多 key 命令不需要跨 shard，代价是分片不均衡的风险转移给了客户端。

## Ports and Endpoints

| 端口 / 路径 | 默认 | 说明 |
|---|---|---|
| `--port` | 6379 | RESP 主端口 |
| HTTP on 主端口 | 开启 | 浏览器打开是控制台 |
| `/metrics` | — | Prometheus 指标 |
| `/healthz` | — | 健康检查（编排系统用这个） |
| `--admin_port` | 0（关） | 独立管理端口 |
| `--memcached_port` | 0（关） | 同时提供 Memcached 协议 |
| `--expose_http_api` | false | 开放 `POST /api` 执行命令 |
| `--version_check` | true | 启动时检查新版本 |

`/healthz` 与 `/metrics` 共用主端口，这是零配置可观测性的来源，但也意味着**主端口必须被网络策略保护**——尤其当 `--admin_nopass` 或 `--expose_http_api` 打开时，主端口等同于 root shell。

## Upgrade Path

升级顺序有硬约束，来自复制版本协商：

1. **先升所有副本**，确认它们都连上并在同步；
2. 再逐个升主库（或先做一次手动切换，把主换成已升级的节点）；
3. 升级后看 `INFO replication` 的版本号与 lag。

原因：主库按 `min(自己, 副本)` 降级能力，先升主库会让老副本收到读不懂的 opcode（VER6 的向量索引最典型）。RDB/DFS 快照格式同理——旧版本读不了新版本写的格式（`kAofManifestVersion` 也有版本号，不匹配就是 `kBadManifest`）。

## Operational Checklist

按"出事时先看什么"排序：

| 症状 | 先看 | 再看 |
|---|---|---|
| 写入报 `OOM` | `maxmemory` 与 `used_mem` | RSS 是否超 `1.25 × maxmemory`（RSS 守卫） |
| 延迟尖刺 | 是否在做快照（`background_snapshotting=false`） | `tx_queue_warning_len` 告警、是否有长事务不 conclude |
| 副本持续落后 | 单 shard `lag_records` | 5 秒 backlog 窗口是否被打穿（打穿就必然全量） |
| 内存不降 | `cache_mode` 是否开启 | defrag 是否被迭代/快照长期阻塞 |
| 启动直接退出 | `maxmemory` 是否 ≥ 线程数 × 256MiB | swap 是否开着 |
| tiering 吞吐上不去 | `pending_stash_bytes` 是否贴住 256KB | 是否还开着 `pipeline_squash` |

这张表的每一行都能在正文里找到对应的机制——**排障不是背命令，是知道每个数字背后的那条路径**。

## License: DSAL

从 2.1 起，许可证从 BUSL-1.1 改为 **DSAL**（Dragonfly Source-Available License）。三条要点：

| 条款 | 内容 |
|---|---|
| 适用版本 | 2.1 及之后（2.0.x 仍是 BUSL-1.1） |
| 生产用量上限 | **100 vCPU**，按 Licensee 及其关联方所有实例合计 |
| 非生产 | 不限 |
| 嵌入 | 可以嵌进自家应用，但不得作为独立的数据库/缓存产品分发 |

100 vCPU 这条对容量规划是硬约束：一台 128 核机器跑单实例就超了。要么分散到多台小机器（但每台都要算进合计），要么走商业授权。**升级前先把这条算清楚**，它比任何性能问题都更容易踩线。

## Migration Playbook

从 Redis 迁过来，推荐的顺序：

1. 先用 `emulated` 集群档位 + `cache_mode=false` 起一个只读副本，接一路影子流量比结果；
2. 确认命令覆盖（尤其 `SCAN` 系列、`KEYS`、`OBJECT ENCODING` 这类返回结构信息的命令）；
3. 打开 `--aof` 并配 `snapshot_cron`，验证"崩溃后能恢复到最后一秒"；
4. 切主，观察 `lag_records` 与 P99；
5. 需要缓存姿态时再开 `cache_mode`，并同步调 `maxmemory`（缓存姿态下容量规划完全不同）。

第 2 步最容易漏：`OBJECT ENCODING` 返回的编码名与 Redis 不完全一致（zset 大集合名义上仍是 `skiplist`），依赖编码名做逻辑的运维脚本会失效。

![图 11. 迁移与升级的决策顺序：读法——左列是"能不能跑"，右列是"能不能升"，两条路径的闸门不同](./img/dragonfly-compatibility.svg)

## Summary

- 说 RESP2/RESP3，客户端不改；但过期、淘汰、压扁三处行为可配，迁移前逐条确认。
- `cluster_mode` 三档：默认按 key 分片、`emulated` 伪装单节点集群、`yes` 真集群。
- `/metrics` 与 `/healthz` 在主端口上，主端口必须被网络策略保护。
- 升级先副本后主库，因为能力按 `min(自己, 副本)` 协商。
- DSAL 的生产上限是 100 vCPU（关联方合计），2.1 起生效。
- 迁移分五步，最易漏的是依赖 `OBJECT ENCODING` 返回值的那类脚本。
