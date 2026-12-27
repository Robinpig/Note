# Operations

> [!IMPORTANT]
> 本文以 SSDB **1.9.9** 为基线。

## Build and Install

```bash
make                # 编译内置 leveldb / snappy / jemalloc，再产出 ssdb-server
make install        # 装到 /usr/local/ssdb
```

源码内置三个依赖（LevelDB 1.20、snappy 1.1.0、jemalloc 4.1.0），不需要系统预装，也不需要联网。官方 Dockerfile 就是用 `ubuntu` 基础镜像现场编译，最后只留 `ssdb-server` 二进制与 `/etc/ssdb.conf`。

编译产物不止服务端：`tools/` 下会一起生成 `ssdb-cli`、`ssdb-bench`、`ssdb-dump`、`ssdb-repair`、`ssdb-migrate`、`leveldb-import`。部署时这几个工具建议一起带上——出了事现场没有 `ssdb-dump`，就只能停库拷文件。

## Configuration

`ssdb.conf` 有两个硬性约定：**必须用 TAB 缩进**，`work_dir` 指定的目录必须事先存在。

| 段 | 键 | 默认 | 说明 |
| :-- | :-- | :-- | :-- |
| 顶层 | `work_dir` | `./var` | 相对 conf 文件所在目录；目录必须已存在 |
| 顶层 | `pidfile` | `./var/ssdb.pid` | `-d` 模式写入 |
| `server` | `ip` / `port` | `127.0.0.1` / `8888` | 填 IPv6 地址即开启 IPv6 |
| `server` | `deny` / `allow` | 无 | `all` 或 IP 前缀，可多条 |
| `server` | `auth` | 无 | 密码至少 32 字符；1.9.8 起可配多组 |
| `server` | `readonly` | `no` | `yes` 时所有写命令返回 `Forbidden Command` |
| `server` | `slowlog_timeout` | `0` | 单位毫秒，超过按 WARN 记录 |
| `replication` | `binlog` | `no` | 不开 binlog 就没有增量复制 |
| `replication` | `binlog.capacity` | 2000 万条 | 决定从库能落后多久 |
| `replication` | `sync_speed` | `-1` | MB/s 限速，`-1` 不限 |
| `replication` | `slaveof.{id,type,host,port,auth,recv_timeout}` | — | `type` 取 `sync` / `mirror` |
| `logger` | `level` / `output` / `rotate.size` | `debug` / `log.txt` / 1 GB | 生产建议 `info` |
| `leveldb` | `cache_size` | 16 MB | block cache |
| `leveldb` | `write_buffer_size` | 16 MB | memtable 大小，决定 L0 文件数与写停顿频率 |
| `leveldb` | `block_size` | 32 KB | 块大小 |
| `leveldb` | `compaction_speed` | 4096 MB/s | 压实限速，调低换前台稳定 |
| `leveldb` | `compression` | `yes` | snappy |
| `leveldb` | `max_open_files` | 由 cache 推算 | 落在 [500, 1000] 区间 |

`max_open_files` 的默认值不是常数：源码用 `cache_size / 1024 * 300` 推算，再夹到 500～1000 之间。所以改 `cache_size` 会连带改文件句柄数，两件事一起看。

![图 8. 起、看、备、修：读法——先把启动三件套过一遍，再记三个会直接咬人的默认值](./img/ssdb-operations.svg)

## Start, Stop, Inspect

```bash
./ssdb-server -d /etc/ssdb.conf              # 守护模式启动
./ssdb-server -d /etc/ssdb.conf -s stop      # 停止
./ssdb-server -d /etc/ssdb.conf -s restart   # 重启
./ssdb-cli -p 8888                           # 交互式客户端
```

`ssdb-cli` 既能说私有协议也能说 Redis 协议，日常排障够用；想看 RESP 行为，直接 `redis-cli -p 8888` 更直观。

`info` 是唯一的全局视图，字段不多但都关键：

| 字段 | 含义 |
| :-- | :-- |
| `version` | 编译期宏，1.9.9 的包会自报 1.9.8 |
| `links` | 当前连接数 |
| `total_calls` | 进程启动以来的命令总调用次数（累计值，不是速率） |
| `dbsize` | 数据规模估算 |
| `binlogs` | `capacity` / `min_seq` / `max_seq`，复制健康度的核心 |
| `replication` | 每个从库连接的状态与游标 |
| `serv_key_range` | 本实例负责的 KV 区间 |

`info range` 会额外给出真实 key 区间（十六进制），排查"数据到底在不在本实例范围里"时用这个。

## Runtime Admin

| 命令 | 作用 |
| :-- | :-- |
| `auth <pwd>` | 连接级认证 |
| `add_allow_ip` / `del_allow_ip` / `list_allow_ip` | 运行期改白名单 |
| `add_deny_ip` / `del_deny_ip` / `list_deny_ip` | 运行期改黑名单 |
| `slaveof id host port [auth] [seq] [key]` | 改主从关系 |
| `add_slave` / `del_slave` | 1.9.8 新增，运行期增减下游 |
| `set_kv_range` / `get_kv_range` / `ignore_key_range` | 调整本实例负责的 KV 区间 |
| `compact` | 手动触发压实（跑在读池，不占写线程） |
| `clear_binlog` | 清空 binlog，会让所有从库无法增量追 |
| `flushdb` | 清空数据，等同于重建 |

`clear_binlog` 与 `flushdb` 都是不可逆操作，没有任何二次确认——这是 SSDB 与 Redis 一致的风格，权限必须靠网络层（`deny` / `allow` / `readonly`）兜住。

## Backup and Recovery

| 场景 | 做法 |
| :-- | :-- |
| 日常备份 | `ssdb-dump 127.0.0.1 8888 /backup/2026-12-27`，在线、按 seq 一致 |
| 库打不开 | `ssdb-repair /var/lib/ssdb /var/lib/ssdb.new`，能读多少救多少 |
| 跨机迁移 | `ssdb-migrate` 按命令层搬，或先 dump 再让从库追 |
| 批量导入 | `leveldb-import` 直接写 LevelDB 格式，绕过命令层 |

`ssdb-repair` 与 `ssdb-dump` 内部把 `max_file_size` 压到 32 MB（1.9.8 的改动），换来"中断后损失更小"，代价是文件数暴涨，恢复完记得跑一次 `compact`。

`leveldb-import` 绕过命令层，意味着**索引与计数不会自动重建**，导完要跑 `hfix` / `zfix` / `qfix`。

## Capacity and Latency

三个杠杆，按影响面排序：

1. **`binlog.capacity`**：决定"从库断多久还能救"。写入 5 万/秒时，2000 万条只够 6～7 分钟；跨机房链路要认真算。
2. **`compaction_speed`**：默认约等于不限速，磁盘 util 被打满时读延迟整片抬升，调到磁盘能力的 60%～70% 通常更稳。
3. **`write_buffer_size`**：调大减少 L0 文件与写停顿，但崩溃恢复要重放更多 WAL，内存也更吃紧。

还有一个不算杠杆但常被忽略的事实：**写线程只有一个**。单条慢写（大 value、`zclear`、`hclear`）会把后面的写全排住，所以这里的 P99 抖动常常是"某条命令太慢"，不是"系统太忙"。

## Upgrade

1. 先从库升：停从库 → 换二进制 → 起 → 确认 `info` 的 `replication` 追平；
2. 再切主：主库降级或停机窗口内升主库；
3. 跨版本注意 1.9.6 的 `SSDB_KEY_LEN_MAX` 收紧（KV 也受限）与 1.9.5 的位序变更（`setbit` 存量数据语义会变）；
4. 升级后跑一遍 `hfix` / `zfix` / `qfix`，把历史上复制 bug 留下的偏差清掉。

数据文件格式在 1.x 内兼容，可以直接用新二进制打开旧目录；但**不要用旧二进制打开新版本写过的目录**——没有版本号校验，会静默读错。

## Common Failures

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| 启动即退出，日志 `could not open data db` | 目录不存在 / 权限 / 上次未正常退出 | 建目录、改权限、清 `LOCK` |
| 配置不生效 | 用了空格缩进 | 改成 TAB |
| `Unknown Command` | 命令不在表里，或客户端发了 Redis 特有命令 | 查 [Redis_Compat](/docs/CS/DB/SSDB/Redis_Compat.md) |
| 写入"成功"但读不到 | key 为空或超 255 字节，返回 `ok 0` | 业务侧校验 key 长度 |
| 磁盘只涨不降 | 删的是逻辑数据，物理回收靠 compaction | 观察一段时间，必要时 `compact` |
| 从库追不上 | 落后超 `capacity` 或 `sync_speed` 限得太死 | 加容量、放开限速、必要时重做全量 |
| 过期键不消失 | TTL 线程被 `fast_keys` 回表拖慢 | 看日志有无 `expired`，评估到期键密度 |

## Summary

- 构建零外部依赖；conf 要 TAB 缩进、`work_dir` 必须预先存在。
- 默认值里三个最容易踩：`binlog` 默认关、`cache_size` 只有 16 MB、`compaction_speed` 约等于不限速。
- `info` 的 `binlogs` 与 `replication` 是复制健康度的唯一入口，`total_calls` 是累计值。
- 备份走 `ssdb-dump`，抢救走 `ssdb-repair`，绕过命令层的导入必须补 `*fix`。
- 升级先从后主；1.9.5 的位序与 1.9.6 的 key 长度是两个会改语义的点。
