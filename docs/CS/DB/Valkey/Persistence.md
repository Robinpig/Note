# Persistence

> [!IMPORTANT]
> 本文以 **Valkey 9.2.2** 为基线。

## Two Mechanisms

Valkey 沿用 Redis 的双持久化：**RDB 快照**与 **AOF（多部分 AOF，manifest 管理）**。两者的分工没变：

| 机制 | 写什么 | 适合什么 | 主要代价 |
|---|---|---|---|
| RDB | 某一时刻的全量数据快照 | 备份、全量同步、快速重启 | 生成时占内存与 CPU；两次快照之间会丢数据 |
| AOF | 写命令追加 + 重写压缩 | 尽可能少丢数据 | 长期写放大；重写期 IO 与 CPU 上升 |

一处已经分叉：**Valkey 使用独立的 RDB 版本号空间**（9.1 起写入版本 80，与 Redis 的版本号不重叠）。目的是让跨引擎加载时能明确识别"这是哪个引擎、哪个格式"——代价是把 Valkey 新版本写的 RDB 喂给不认识该版本的旧引擎会失败，跨引擎回灌前必须先核对。

## Fork And Its Cost

传统的 `BGSAVE` 靠 **fork 子进程**：子进程与父进程共享页表，父进程继续写入时触发写时复制（COW），被改动的页各自复制一份。

这带来一个反直觉的结论：**fork 的开销不在 CPU，而在内存**。写入越频繁，被复制的页越多，内存瞬时上涨越明显；而这份"峰值内存"必须提前预留，否则 OOM killer 会在快照期间动手。同样的问题也出现在从库做全量同步时——它也要生成一份快照。

## Forkless Snapshots in 9.2

9.2 引入 **opt-in 的 forkless 快照**：快照由后台线程直接写出，不再 fork 子进程，因此没有页表复制、没有 COW 放大。

![图 4. forkless 快照：读法——先看内存峰值是不是你的痛点，再看吞吐余量够不够付这笔账](./img/valkey-forkless-snapshot.svg)

官方实测：1.1 GB 数据集在持续写入下，fork 方式内存上涨 **354 MB**，forkless 仅 **9.9 MB**。代价是：

| 指标 | fork | forkless |
|---|---|---|
| 保存耗时 | 约 3 s | 约 5–6 s |
| 写入吞吐 | 基线 | 约 −15% |
| 最差 PING | 受 fork 卡顿影响 | 更好（无 fork 阻塞） |
| 内存峰值 | 需预留 COW 空间 | 基本平坦 |

## Enabling It

两个开关，缺一不可：

```text
forkless-infrastructure-enabled yes   # 启动时设置，每个 key 多占 4 字节
forkless-policy prefer-forkless       # 优先走 forkless，条件不满足回落 fork
```

第一个必须在启动时打开，并且会给每个 key 多占 4 字节——**省下的是峰值内存，付出的是常驻内存**。key 极多的实例要算这笔账：4 字节 × 1 亿 key ≈ 400 MB。

验证方式：执行 `BGSAVE` 后看 `INFO persistence` 里的 `rdb_last_bgsave_type` 是否为 `forkless`；仍是 `fork` 说明条件没满足（回落策略生效）。

适合开启的场景：写入持续、内存吃紧、备份窗口宽松的实例。不适合：对保存时长敏感、或吞吐已无余量的实例。

## Compression

9.2 在压缩上给了两个新选项：

- **RDB 整文件压缩**：`rdbcompression` 新增 `lz4` 与 `zstd`（默认仍是对单个字符串用 LZF；zstd 需构建时开启 `BUILD_ZSTD=yes`）。官方数据里 LZ4 的备份文件最多缩小 80%。
- **复制流压缩**：`repl-compression`，见 [Replication](/docs/CS/DB/Valkey/Replication.md)。

压缩省的是磁盘与跨区传输，付出的是 CPU。判断标准是"CPU 有余、盘贵或跨区"——两者都成立时才值得开。

## Recovery And Failure Modes

| 现象 | 原因 | 处理 |
|---|---|---|
| 快照期间内存暴涨甚至 OOM | fork + COW，写入频繁 | 评估 forkless；或错峰、降写入 |
| 删了数据后 RDB 不变小 | 快照只反映当前数据；磁盘占用还受文件碎片影响 | 看实际数据量而非文件大小 |
| 从库全量同步期间主库内存涨 | 主库为传输生成快照 | 开双通道与 forkless，或限速 |
| 用 Valkey 的 RDB 回灌旧引擎失败 | RDB 版本号空间独立 | 升级目标引擎，或先降级格式再导出 |
| 重启后丢失一段写入 | 只用 RDB，两次快照之间的写丢失 | 开 AOF，或缩短快照间隔并接受风险 |
