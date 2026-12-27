# Redis Compat

> [!IMPORTANT]
> 本文以 SSDB **1.9.9** 为基线。

## Same Port, Two Protocols

SSDB 没有单独的 Redis 端口。连接建立后，解析器看首字节：

- `*` → 按 RESP 数组解析，交给 `RedisLink`；
- 其他字符 → 按 SSDB 私有文本协议解析（每行一个参数，空行结束）。

所以"能不能用 Redis 客户端连"这件事，答案永远是能——连上就是 RESP。真正的问题是**连上之后哪些命令被认识、被认识的那些语义是否一致**。

RESP 侧不做协议级转换，而是做**命令级翻译**：查一张 `redis_cmd → ssdb_cmd + 策略 + 回包类型` 的表，翻译完再走同一条 `proc_*` 路径。这意味着兼容性完全由这张表决定，源码里它就是 `cmds_raw` 那个数组。

## Command Table

### 直通（同名同义）

| Redis | SSDB | 备注 |
| :-- | :-- | :-- |
| `get` / `set` / `getset` / `setnx` | 同名 | 无 `EX` / `PX` / `NX` / `XX` 选项 |
| `exists` / `del` / `mset` | `exists` / `multi_del` / `multi_set` | `del` 支持多键 |
| `incr` / `decr` / `incrby` / `decrby` | `incr` / `decr` | 步长参数直接透传 |
| `ttl` / `expire` | 同名 | 仅 KV；`ttl` 沿用 Redis 2.6 语义，无过期返回 -1 |
| `getbit` / `setbit` / `strlen` / `bitcount` | 同名 | 1.9.5 起位序与 Redis 一致（LSB 为 0） |
| `getrange` / `substr` | `getrange` | `substr` 当别名 |
| `hset` / `hget` / `hexists` / `hdel` / `hlen` | `hset` / `hget` / `hexists` / `multi_hdel` / `hsize` | `hmdel` 也是 `multi_hdel` 的别名 |
| `hincrby` | `hincr` | |
| `zcard` / `zscore` / `zrem` / `zrank` / `zrevrank` / `zcount` | `zsize` / `zget` / `multi_zdel` / `zrank` / `zrrank` / `zcount` | |
| `lpush` / `rpush` / `lpop` / `rpop` / `llen` / `lindex` / `lset` / `lrange` | `qpush_front` / `qpush_back` / `qpop_front` / `qpop_back` / `qsize` / `qget` / `qset` / `qslice` | list 落到 queue 上 |

### 需要重排参数（特化策略）

| Redis | SSDB | 为什么要特化 |
| :-- | :-- | :-- |
| `zadd k s1 m1 s2 m2` | `multi_zset k m1 s1 m2 s2` | Redis 是"分数在前"，SSDB 是"成员在前" |
| `mget k1 k2` | `multi_get k1 k2` | 回包都要拼成 RESP 数组 |
| `hmget` / `hgetall` / `hkeys` / `hvals` | `multi_hget` / `hgetall` / `hkeys` / `hvals` | SSDB 返回的是扁平列表，要按 multi-bulk 转 |
| `setex k 10 v` | `setx k v 10` | 参数顺序不同 |
| `zrange k 0 -1` | `zrange k 0 -1` | 负数下标要做换算（1.9.6 修过这里的 bug） |
| `zrangebyscore` | `zscan` | 分数边界按字符串透传，不做浮点解析 |
| `zincrby` | `zincr` | Redis 回浮点串，SSDB 回整数 |
| `zremrangebyrank` / `zremrangebyscore` | 同名 | 负数下标同样要换算 |

### 不认识

`select`（只有 0 号库）、`type`、`flushall`（只有 `flushdb`）、`set` 的过期选项、`scan` 游标族、`keys` 的通配符形态（SSDB 的 `keys` 是 `start end limit` 三参数，直接发 `KEYS *` 会因参数个数不符被拒）、`eval`、`subscribe`、`multi/exec`、`info` 之外的运维命令族，以及全部新数据结构（set、stream、geo、hyperloglog、bitmap 之外的位图命令、模块）。

## Reply Mapping

四种回包类型，决定翻译层怎么拼 RESP：

| 类型 | 形态 | 典型 |
| :-- | :-- | :-- |
| `REPLY_STATUS` | `+OK` | `set`、`mset` |
| `REPLY_INT` | `:N` | `incr`、`hset`、`zcard` |
| `REPLY_BULK` | `$len\r\n...` | `get`、`zscore` |
| `REPLY_MULTI_BULK` | `*N` + 元素 | `mget`、`zrange`、`hgetall` |

SSDB 的原生回包都以 `ok` 或 `not_found` 开头，翻译层剥掉状态词、按上表重塑。所以 `redis-cli` 里看到的错误通常是 `-client_error Unknown Command: xxx` 或 `-client_error Forbidden Command: xxx`，而不是 SSDB 自己的错误码。

![图 7. RESP 进来之后发生了什么：读法——左侧是协议识别，中间是三种翻译方式，右侧下面是真正会咬人的语义差异](./img/ssdb-redis-compat.svg)

## Semantic Gaps That Bite

| 场景 | Redis | SSDB | 后果 |
| :-- | :-- | :-- | :-- |
| `SET k v` 之后旧 TTL | 自动清除 | **保留** | 到点后新值被后台线程删掉 |
| `ZADD k 1.5 m` | 分数 1.5 | 截断为 1 | 小数排序失效 |
| `ZINCRBY` 回包 | 浮点字符串 | 整数 | 客户端按 double 解析可能异常 |
| `KEYS *` | 通配符 | 需要 `start end limit` | 直连报错 |
| `SCAN` 游标 | 支持 | 无 | 大库遍历只能自己分页 |
| 空 key / 超 255 字节 key | 允许 | 拒绝，且返回 `ok 0` | 客户端看到"成功但没写进去" |
| `DEL` 不存在的 key | 返回 0 | 返回 0 | 一致 |
| `PING` | `+PONG` | 有专门策略回 `+PONG` | 一致 |

第一行是唯一会导致**数据被误删**的差异，其余多是"结果不对但看得见"。迁移前建议把业务里的 `set` 全部审一遍：凡是在 `expire` 之后又 `set` 同一 key 的地方，都要改成 `setx`。

## Auth

`server.auth` 打开后，未认证连接只允许 `auth` 与 `ping`。1.9.8 起支持配置多组密码（滚动更换时新旧并存），配置里对密码长度有要求——注释写的是至少 32 字符，短密码会在启动时报错。

认证状态是**连接级**的：换连接要重新 `auth`，连接池因此必须保证每条连接都被认证过。这也是很多 Redis 客户端接 SSDB 时第一个踩的坑——它们通常只在建连时认证一次，重连后忘了重来。

## Migration Checklist

1. 命令清点：跑一遍 `cmds_raw` 的覆盖表，把不在表里的命令挑出来；
2. 语义核对：小数分数、`set` 后的 TTL、`keys` 参数、空 key 与长 key；
3. 客户端替换点：连接池认证、重连逻辑、`SCAN` 族的分页替代方案；
4. 容量与延迟基线：先按 1:1 流量压一遍，观察 compaction 期间的 P99；
5. 复制方案：SSDB 无 Cluster，分片要么客户端做，要么用 `key_range` 在一台机器上切。

## Summary

- 同端口双协议，RESP 靠首字节识别，兼容性由一张命令翻译表决定。
- 认识的都是四类结构上的命令，参数顺序差异集中在 `zadd`、`setex`、`zrangebyscore` 三处。
- 最危险的不是"不支持"，而是"支持但语义不同"：`set` 不清 TTL、分数截断、长 key 静默丢弃。
- 迁移动手前先过一遍命令清点与语义核对，再谈压测。
