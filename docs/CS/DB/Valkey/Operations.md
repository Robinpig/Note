# Operations

> [!IMPORTANT]
> 本文以 **Valkey 9.2.2** 为基线。

## Three Kinds of Evidence

Valkey 的运维观测按"问题类型"分工，用错工具会得到"看起来正常"的错误结论：

![图 8. 观测三件套：读法——先定问题类型再选命令，别用一把 scan 去回答所有疑问](./img/valkey-operations.svg)

| 问题 | 工具 | 给出什么 |
|---|---|---|
| 哪些命令慢 | `COMMANDLOG` | 长耗时命令及其参数、耗时、客户端 |
| 哪些 key 热 | `HOTKEYS`（9.2） | 采样估算的高频 key |
| 哪个 slot 贵 | `CLUSTER SLOT-STATS` | per-slot 的 key 数、CPU、网络 |
| 哪个连接异常 | `CLIENT LIST` | 每连接的命令数、缓冲、阻塞状态 |

## COMMANDLOG

8.1 起，`COMMANDLOG` 接替并扩展 slowlog，原来的两个配置也随之改名：

- `slowlog-log-slower-than` → `commandlog-execution-slower-than`
- `slowlog-max-len` → `commandlog-slow-execution-max-len`

单位是微秒；旧名保留为 deprecated 别名，所以老配置能启动，但要看新名生效情况。

读的时候注意三点：

1. **阈值要按 P99 定，不要按平均值**。平均 0.1 ms 的实例，阈值设在 1 ms 就能抓住长尾。
2. **看命令参数长度**。同一条命令慢，可能是参数里带了大集合范围（`LRANGE 0 -1`）。
3. **区分执行慢与排队慢**。`COMMANDLOG` 记录的是执行耗时，排队时间要靠延迟指标推断。

## HOTKEYS

9.2 引入内建热 key 检测：节点侧采样 key 访问频次来估算热点，不需要扫全库，也不需要开 LFU 淘汰策略。默认关闭。

它的定位与 `CLUSTER SLOT-STATS` 互补：前者定位"哪个 key"，后者定位"哪个 slot"。组合使用才完整——先看 slot 级 CPU 异常，再用热 key 检测落到具体 key。

热 key 的处理通常是客户端本地缓存、key 打散（加后缀分片）、或读写分离。

## ACL Roles

9.2 新增 ACL 角色：**一次定义权限策略，多个用户共享，改角色等于同时改全部用户**。

好处是不必逐个用户授权；风险是一次误改会波及一整批用户。管理方式：

1. 把角色当成"权限模板"，按业务线划分而不是按人划分。
2. 改之前用 `ACL GETUSER` / `ACL LIST` 核对实际生效范围。
3. 变更后抽查一个角色内用户的真实权限，而不是只看配置。

## Upgrade And Security

9.2.2（2026-12-09）与 9.1.5 同日发布，性质都是安全修复：

- 脚本调试器启用连接断开后的 UAF、调试器 `print` 命令的堆溢出
- `RESTORE` 加载含重复过期字段的 hash 时 UAF
- 参数切分器对超过 4 GiB 参数的堆缓冲区溢出（可经 `FUNCTION RESTORE` 触达）
- **Sentinel hello 消息泄露主库密码、可把监控重定向到攻击者地址**

最后一条对使用 Sentinel 的部署最要紧：它是一个"配置被悄悄改掉"的风险，而不是崩溃。

升级顺序建议：

1. 先升从库，观察复制偏移、`COMMANDLOG` 与错误率。
2. 再切主库（或滚动重启集群节点）。
3. 跨大版本前核对 RDB 版本号空间、配置改名项与集群命令差异。

## Resource Tuning Starters

| 场景 | 起点 | 验证方式 |
|---|---|---|
| I/O 线程 | 物理核数的一半 | QPS 与 P99 同时改善才保留 |
| 复制 backlog | 最长可接受断线时间 × 写入速率 | 故意断连一秒，看是否部分重同步 |
| 慢日志阈值 | current P99 × 5 | 日志里既有长尾又不被噪声淹没 |
| forkless | 写入持续、内存吃紧时开 | `rdb_last_bgsave_type` 与 `INFO memory` 峰值 |
| 复制压缩 | 跨区复制 | 带宽与全量同步耗时对比 |
