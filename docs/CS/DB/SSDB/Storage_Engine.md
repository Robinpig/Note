# Storage Engine

> [!IMPORTANT]
> 本文以 SSDB **1.9.9** 为基线。

## Two Databases

一次启动会打开两个独立的 LevelDB 实例：

| 实例 | 目录 | 存什么 | 关键点 |
| :-- | :-- | :-- | :-- |
| 数据库 | `work_dir/data` | 业务数据 + binlog | 唯一承载写入与 compaction 的库 |
| 元数据库 | `work_dir/meta` | 服务自身的账本 | 用默认 `Options` 打开，与业务配置无关 |

元数据库只有一项重要内容：本实例允许的 KV 键区间（`key_range` 这个 hash 里的 `kv_s` / `kv_e`）。它存在这里而不是配置文件里，是为了运行期用 `set_kv_range` 改完立刻生效、重启不丢。

两个库的差别在参数上：数据库吃 `ssdb.conf` 里的 `leveldb.*` 配置，元数据库固定用默认值。所以调 `cache_size` 只会影响业务数据，别指望它给元数据加速——元数据本来也只有几行。

## Vendored LevelDB

依赖是源码内置的 LevelDB 1.20（`deps/leveldb-1.20`），不是系统库。这一点很重要：SSDB 改过它，改动集中在一处——**给 compaction 加了限速开关**。

`leveldb.compaction_speed`（单位 MB/s）会被塞进 `Options::compaction_speed`，编译进 `db_impl` 之后，每压完一兆就按速率算一次该睡多久：

```text
compaction_speed = 1000  → 每秒最多压实 1 GB，压得更快就暂停
compaction_speed <= 0    → 不限速
```

默认值来自 LevelDB 自己的 `util/options.cc`，是 4096 MB/s，也就是基本不限速。这个参数存在的原因很实际：磁盘带宽被 compaction 吃满时，读延迟会整片抬升；把它压到磁盘能力的六七成，是用"后台追得慢一点"换"前台稳一点"。

## Data Directory

```text
work_dir/
├── data/          # LevelDB：业务数据 + binlog
├── meta/          # LevelDB：key_range 等自身账本
├── log.txt        # 服务日志（按 rotate.size 切分）
└── ssdb.pid       # 进程号，-d 守护模式用
```

`work_dir` 可以写相对路径（相对 conf 文件所在目录），但目录必须**事先存在**——服务不会帮你创建，也不会因为找不到目录而给出友好提示，直接打一条 fatal 退出。

## Binlog in the Same Keyspace

binlog 不是独立文件，而是 `0x01` 前缀的一批键，混在 `data` 库里：

```text
key   = 0x01 | BE(seq)                     # 大端，所以序号序 = 字节序
value = seq(8B) | type(1B) | cmd(1B) | 业务key
```

这个设计一次性解决了三个问题：

- **顺序**：LevelDB 本身有序，`find_next(seq)` 就是一次 seek，不需要维护额外的索引；
- **原子性**：binlog 写入与数据变更在同一个 `WriteBatch` 里提交，"数据写了但日志没写"这种裂缝被消掉；
- **快照一致性**：`ssdb-dump` 复制的是同一个库，日志与数据必然同代。

代价也很直接：**binlog 与业务数据共享磁盘、共享 compaction、共享写放大**。一条 `set` 至少写两行（业务键 + 日志键），binlog 保留量大时，这部分空间与压实成本是纯开销。

![图 4. 磁盘布局：读法——先看目录里两个库的分工，再看键空间里 h 到 s 这一段为什么被复制模块圈走](./img/ssdb-storage.svg)

## Binlog Retention

保留策略是一道"水位线"，不是定时清理：

```text
capacity = replication.binlog.capacity
           release 构建默认 20000000，debug 构建只有 10000
清理线程每 50ms 醒一次：
  若 (max_seq - min_seq) >= capacity + 10000  → 删除 [min_seq, max_seq - capacity]
```

`+10000` 是滞回区间，避免在阈值附近来回抖。清理线程的注释里留了一句坦率的自我批评：启动时那次全量清理有性能问题，所以默认不执行——只在容量被调大时才有必要。

这条策略决定了复制的边界条件：**从库落后的条数一旦超过 capacity，就只能重做全量**。20 亿条听着多，但如果写入是每秒几万条、从库又断了几小时，缺口会真实出现。

## Compaction Control

`compact` 命令能手动触发一次全库压实，它在命令表里被标成只读、投读池执行——源码注释说明了原因：只有一条写线程，压实不能占着它，否则写入直接停摆。

日常不需要手动压。真正需要关注的是三个间接信号：

- **空间不回收**：先看 `dbsize` 与目录大小是否背离，再考虑 `compact`；
- **读延迟周期性抖动**：先看 `compaction_speed` 是否被设成 0（不限速），再看磁盘 util；
- **`ssdb-repair` 之后文件数暴涨**：修复工具用 32 MB 的小文件上限重建，需要一次 `compact` 合并。

## Key Range

`set_kv_range` / `get_kv_range` / `ignore_key_range` 三个命令加上 `key_range` 账本，支撑一个很朴素的分片方案：**同一个物理机上跑多个实例，各自负责一段 KV 键区间**。

写进区间外的键会被拒绝（`ignore_key_range` 可以临时放行），读同理。这是客户端分片之外的另一条路——分片逻辑放在服务端，业务侧不用改代码，代价是扩容时要搬数据、要改元数据。

注意它只管 KV：hash / zset / queue 的 name 不受区间约束。混用两类数据时，这条边界要自己记住。

## Backup Paths

| 方式 | 做什么 | 适用 |
| :-- | :-- | :-- |
| `ssdb-dump ip port /path` | 在线拉一份全量到目标目录 | 常规备份、迁移、给新从库打底 |
| `ssdb-repair old new` | 逐条读旧库、写新库，跳过损坏记录 | 库打不开、怀疑文件损坏 |
| `ssdb-migrate` | 按命令层迁移到另一个实例 | 跨版本、跨机器搬家 |
| `leveldb-import` | 直接灌入 LevelDB 格式数据 | 离线批量导入 |

`ssdb-dump` 走的是复制通道，拿到的是"某个 seq 之后的一致视图"，不是文件级快照，所以在跑着的主库上也能用。`ssdb-repair` 则是最后的救命工具：它不试图修复原地文件，而是**能读多少读多少、写到新目录**，所以恢复出来的库要自己核对 `dbsize`。

## Summary

- 两个 LevelDB 实例：`data` 承载一切读写，`meta` 只放 key_range 这类账本。
- 内置 LevelDB 1.20，唯一实质改造是 compaction 限速；默认 4096 MB/s 约等于不限。
- binlog 与业务数据同库同 batch，换来顺序、原子、快照一致，付出共享写放大。
- 保留靠 `capacity` 水位线 + 50ms 轮询清理；容量决定"从库能落后多久"。
- 备份走复制通道（`ssdb-dump`），抢救走重建（`ssdb-repair`）。
