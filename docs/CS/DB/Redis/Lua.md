## Introduction

> 版本基线：Redis 8.12.2。脚本能力自 2.6 引入；3.2 起内置调试器；7.0 引入 `FUNCTION` 命令族（与 Lua 并行的一套服务端函数机制）。函数库的注册与生命周期见 [function.md](/docs/CS/DB/Redis/function.md)，本篇只讲脚本引擎本身。

Redis 的 Lua 能力让客户端可以用脚本在**服务端原子地**执行多步逻辑，避免「读出来→客户端算→写回去」的竞态，也是实现分布式锁（[Lock.md](/docs/CS/DB/Redis/Lock.md)）与原子计数增减的基础。

它的本质是：主线程里嵌一个 Lua 解释器，脚本执行期间**不处理任何其它客户端命令**——原子性来自"根本没机会插进来"，而不是来自锁。

![脚本的执行路径、BUSY 分支与缓存淘汰](img/lua-exec.svg)

## Execution Model

`EVAL script numkeys key... arg...` 的第一个参数是脚本正文，`numkeys` 声明后面有多少个参数是 key，其余进 `ARGV`：

```shell
EVAL "return 1+1" 0
```

`numkeys` 不是给人看的注释，它会被 `COMMAND GETKEYS` 解析出来，作为**集群路由与 ACL 鉴权的唯一依据**：

```
> COMMAND GETKEYS eval "return 1" 2 k1 k2
k1
k2
```

脚本编译通过后，会以 `f_<sha1>` 为名注册成 Lua 的一个函数（存在 registry 里），之后 `EVALSHA <sha1> numkeys ...` 直接按名取函数，跳过编译。三者的关系：

| 命令 | 是否编译 | 是否进脚本缓存 | 是否参与 LRU 淘汰 |
|---|---|---|---|
| `EVAL` | 每次（未命中缓存时） | 是 | **是** |
| `SCRIPT LOAD` | 是 | 是 | 否 |
| `EVALSHA` | 否（只查缓存） | 命中即用 | 否（不刷新位置） |

## Replication

8.x 的默认行为是 **effects replication**：脚本里每条写命令在执行时被单独包进 `MULTI/EXEC` 传播给副本与 AOF，而不是把整段脚本原文传播过去。

这带来两个直接后果：

- 副本重放的是**确定的命令序列**，不依赖 Lua 的随机数、时间与哈希遍历顺序，复制不会分歧。
- 写命令一旦执行就立刻进入复制流，**脚本中途出错也不会回滚**——已经写下的部分对副本与 AOF 都是事实。

历书上那句"要调 `redis.replicate_commands()` 才走逐条复制"已经过时，8.12.2 里它是个 no-op（`src/eval.c`）：

```c
/* redis.replicate_commands()
 *
 * DEPRECATED: Now do nothing and always return true.
 * Turn on single commands replication if the script never called
 * a write command so far, and returns true. Otherwise if the script
 * already started to write, returns false and stick to whole scripts
 * replication, which is our default. */
int luaRedisReplicateCommandsCommand(lua_State *lua) {
    lua_pushboolean(lua,1);
    return 1;
}
```

配套的 `lua-replicate-commands` 配置项也已进入废弃清单（`src/config.c` 的 `deprecatedConfig deprecated_configs[]` 里有一条 `{"lua-replicate-commands", 2, 2}`），写在配置文件里不再有任何效果。

## Timeout and Busy

脚本占住主线程后，唯一能打断它的机制是"超时后允许别人说话"——注意是**允许回复**，不是**中断执行**。

`busy-reply-threshold` 控制这个阈值，默认 5000 毫秒；`lua-time-limit` 是它保留的别名，两个名字都能 `CONFIG GET` 到同一个值：

```
> CONFIG GET lua-time-limit        → 5000
> CONFIG GET busy-reply-threshold  → 5000
```

超过阈值后，服务端在事件循环里照常接受新连接，但对任何非豁免命令一律回 BUSY。实测（脚本写成死循环）：

```
> GET k
BUSY Redis is busy running a script. You can only call SCRIPT KILL or SHUTDOWN NOSAVE.
> PING
BUSY Redis is busy running a script. You can only call SCRIPT KILL or SHUTDOWN NOSAVE.
> SCRIPT KILL
OK
```

被杀的脚本在发起方看到的错误是：

```
ERR Script killed by user with SCRIPT KILL... script: 694a5fe1ddb97a4c6a1bf299d9537c7d3d0f84e7, on @user_script:1.
```

`SCRIPT KILL` 有四道闸门（`src/script.c` 的 `scriptKill()`），每道都对应一个真实场景：

| 条件 | 回复 | 含义 |
|---|---|---|
| 没有脚本在跑 | `-NOTBUSY No scripts in execution right now.` | 白杀 |
| 脚本来自主库的复制流 | `-UNKILLABLE ... sent by a master instance in the context of replication` | 从库不能单方面撕掉主库的写 |
| 脚本已经写过数据 | `-UNKILLABLE Sorry the script already executed write commands ...` | 杀掉会留下"写了一半"的状态，只能 `SHUTDOWN NOSAVE` |
| `SCRIPT KILL` 打 `FUNCTION`、`FUNCTION KILL` 打 `EVAL` | `slowscripterr` / `slowevalerr` | 两族命令的 kill 不通用 |

第三道闸门用实测确认过：先 `redis.call('set', ...)` 再死循环，`SCRIPT KILL` 直接返回 `UNKILLABLE`。这条设计也是"脚本必须短小、不要在里面做重活"的最硬理由——一旦写过数据，你就失去了软中断的退路。

## Read-only Scripts

`EVAL_RO` / `EVALSHA_RO` / `FCALL_RO` 声明"这段脚本不写"。声明不是建议，脚本内任何写命令都会当场失败：

```
> EVAL_RO "return redis.call('set','k','v')" 0
ERR Write commands are not allowed from read-only scripts. script: d223ed8c..., on @user_script:1.
```

它的用途是**把只读脚本安全地放到只读副本上执行**。配合函数侧的 `allow-stale`、`allow-cross-slot-keys` 这类 flag，才算完整的一套只读语义。

脚本内每条 `redis.call` 都要过一遍服务端校验（`src/script.c`），顺序是：

| 校验 | 失败文案（节选） |
|---|---|
| 命令存在 + arity | `Unknown Redis command called from script` / `Wrong number of args calling Redis command from script` |
| ACL | `ACL failure in script: ...` |
| 只读脚本禁写 | `Write commands are not allowed from read-only scripts.` |
| OOM | `OOM command not allowed when used memory > 'maxmemory'` |

ACL 这一条尤其要注意：脚本**以调用者的身份执行**，调用者没有的权限，脚本里 `redis.call` 同样没有。给业务账号开 `EVAL`，等于把它自己的全部权限打包交给它写的脚本。

## Script Cache

缓存是 `SHA1 → 脚本正文与 flags` 的 dict，同时维护一条 LRU 队列做容量控制。8.12.2 的关键常量与规则：

- LRU 队列长度上限 **500**（`src/eval.c` 的 `LRU_LIST_LENGTH`），超了就从队头淘汰，并累加 `evicted_scripts` 计数。
- **只有 `EVAL` 加载的脚本进队列**。`SCRIPT LOAD` 与 `EVALSHA` 传的是 `evalsha=1`，`luaScriptsLRUAdd()` 直接返回，不参与淘汰：

```c
listNode *luaScriptsLRUAdd(client *c, sds sha, int evalsha) {
    /* Script eviction only applies to EVAL, not SCRIPT LOAD. */
    if (evalsha) return NULL;
```

由此得出两条实践结论：

- `SCRIPT LOAD` 加载的脚本不会因 LRU 被挤掉，但也永远不会被"刷新"——它占着内存直到 `SCRIPT FLUSH`。
- 一个只用 `EVALSHA` 反复调用的脚本，**位置不会往前挪**，仍可能被后续 `EVAL` 引入的新脚本挤掉。所以客户端必须老老实实处理 `NOSCRIPT` 错误并回落到 `EVAL`。

`SCRIPT FLUSH [ASYNC|SYNC]` 清空缓存，`ASYNC` 把释放交给后台，避免大脚本库卡住主线程。

可观测字段：

| 位置 | 字段 | 含义 |
|---|---|---|
| `INFO memory` | `number_of_cached_scripts` | 当前缓存条数 |
| `INFO memory` | `used_memory_scripts` / `used_memory_scripts_eval` | 脚本正文占用（后者是 eval 引擎口径） |
| `INFO stats` | `evicted_scripts` | 因 LRU 被淘汰的次数 |

`evicted_scripts` 持续增长，说明这个实例在用 `EVAL` 而不是 `EVALSHA`，属于该改的用法问题。

## Response Conversion

脚本里 `redis.call` 的返回值默认按 RESP2 转换（数组、整数、bulk、nil）。要拿到 RESP3 的 map / set / double / big number，用 `redis.setresp(3)` 切换，其后所有 `redis.call` 按 RESP3 解析。非法值当场报错：

```
> EVAL "redis.setresp(4) return 1" 0
ERR RESP version must be 2 or 3. script: 8db8cab0..., on @user_script:1.
```

注意切换是**单向生效**的：`setresp` 之后不会自动切回，长脚本里要自己管好边界。返回值从脚本回到客户端时还要再按**客户端本身**的 RESP 版本转换一次，两步不要混。

## Debugger

3.2 起内置的 Lua 调试器由 `SCRIPT DEBUG` 控制，三个取值对应两种会话模型：

| 取值 | 会话模型 | 改动是否保留 |
|---|---|---|
| `SCRIPT DEBUG NO` | 关闭调试 | — |
| `SCRIPT DEBUG YES` | **fork 出子进程**调试 | 会话结束**回滚** |
| `SCRIPT DEBUG SYNC` | 同步、非 fork | 保留，但**调试期间服务端阻塞** |

调试指令包括 `redis.breakpoint()`、`redis.debug()`，以及交互式控制台的 `s`（step）、`n`（next）、`c`（continue）、`list`、`print`、`abort`。`SCRIPT DEBUG` 不允许在 pipeline 里调用（源码对此有明确检查）。

> [!WARNING]
> 旧资料里的 `ldb` 命令在当前版本已不存在：8.x 的 `src/commands/*.json` 与 `debug.c` 里对 `ldb` / `lldb` 零命中，官方 `redis.io/topics/ldb` 那套独立交互式调试器已被移除。现行的入口只有 `SCRIPT DEBUG`，以及受 `enable-debug-command`（`IMMUTABLE_CONFIG`，默认 `no`）约束的 `DEBUG` 容器命令。

## Cluster

集群模式对脚本的约束只有一条，但很硬：**脚本声明的所有 key 必须落在同一个 slot**。

- 声明的 key 跨槽 → `CROSSSLOT Keys in request don't hash to the same slot`。
- 声明了 `numkeys` 但脚本里访问了未声明的 key → 集群下报错（节点不知道该把请求转给谁）。
- 想跨槽就只能用 hashtag 强制同槽：`{user1}.a`、`{user1}.b`。

`EVAL` 的 key 声明走的是 `keynum` 型 key spec（`src/commands/eval.json`），所以 `COMMAND GETKEYS` 能准确算出它会碰哪些 key——这也是排查集群报错时最快的自检手段。

## Where It Fits

| 维度 | `EVAL` 脚本 | `FUNCTION` 函数库 | `MULTI/EXEC` |
|---|---|---|---|
| 原子性 | 全程独占主线程 | 同左 | 事务块内连续执行 |
| 能否中途读结果决定下一步 | 能 | 能 | 不能 |
| 持久化与命名 | 脚本正文 / SHA1 | 库名 + 函数名，可随数据落盘 | 无 |
| 复制方式 | effects（逐条写命令） | 同左 | 逐条命令 |
| 出错回滚 | 不回滚 | 不回滚 | 不回滚 |
| 适合 | 一次性原子逻辑 | 可复用的服务端 API | 简单的批量原子提交 |

三条路都**没有回滚**，这是 Redis 的一贯立场：`MULTI` 不是事务，脚本也不是。需要"要么全成要么全败"时，唯一的办法是把校验写在前面、把失败可能性降到零。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [function（FUNCTION 命令族与库的持久化）](/docs/CS/DB/Redis/function.md)
- [Transaction（MULTI/EXEC 与 WATCH）](/docs/CS/DB/Redis/Transaction.md)
- [command（命令元数据与 NOSCRIPT 等 flag）](/docs/CS/DB/Redis/command.md)
- [Lock（用脚本实现分布式锁）](/docs/CS/DB/Redis/Lock.md)
- [Replication（effects replication 如何进复制流）](/docs/CS/DB/Redis/Replication.md)

## References

1. [EVAL](https://redis.io/commands/eval/)
2. [Scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/)
3. [Redis Lua debugger](https://redis.io/docs/latest/develop/programmability/lua-debugging/)
