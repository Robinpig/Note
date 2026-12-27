# TTL

> [!IMPORTANT]
> 本文以 SSDB **1.9.9** 为基线。

## Expiration Is an Index, Not an Engine Feature

LevelDB 没有"过期"这件事，它只会按 key 存取。SSDB 想在 KV 上提供 TTL，只有一条路：**把到期时间当成数据存起来，再让一个线程定期去看谁到点了**。

所以 TTL 在这套系统里的真实形态是：

- 一个**隐藏 zset** 当时间轮，成员是业务 key，分数是到期毫秒；
- 一个**进程内有序表**（`fast_keys`）当近似缓存，最多 1000 项；
- 一个**后台线程**每 10 毫秒轮询一次，到期就删。

它不做被动过期（读的时候发现过期再删），只有主动删除这一条路径。这意味着"过期键已经不占空间"这句话成立的前提是后台线程真的跑到位了。

## The Hidden ZSet

时间轮的 key 是一个带五个 `0xFF` 前缀的特殊名字：

```text
name  = "\xff\xff\xff\xff\xff|EXPIRE_LIST|KV"
member = 业务 key
score  = 到期时刻（Unix 毫秒）
```

前面那串 `0xFF` 不是装饰：它让这个名字在字节序上排在几乎所有正常 key 之后，用户即使手贱 `scan` 也不容易先扫到它（但**不是扫不到**——`scan` 是可以列出它的，别把它当系统保留字）。

`expire` 的动作因此非常轻：算出 `now_ms + ttl * 1000`，往这个 zset 里写一条。真正的删除发生在后台。

## Fast Keys

每次都去 zset 里读最早到期项，等于每个 10 毫秒都打一次磁盘读。为此进程内维护 `fast_keys`——一个按分数排序的小集合：

```text
set_ttl：
  zset(EXPIRE_LIST, key, expired)
  若 expired <= fast_keys 当前最大分数  → 加入 fast_keys（超过 1000 项则 pop_back）
  否则                                  → 从 fast_keys 移除该 key（它太晚了，还轮不到）

del_ttl：
  zdel(EXPIRE_LIST, key) + fast_keys.del(key)
```

`fast_keys` 是**近似**结构，不是全量索引：只有"最近的 1000 个到期点"在内存里，其余靠回表加载。这个取舍带来的边界很清楚——到期键很多且很分散时，后台线程会退化成"一次加载 1000 个、删一个、再加载"，删除速率上限由 zscan 决定。

## Expire Loop

线程主体是一个两段式循环：

```text
while not quit:
    if fast_keys 为空:
        从 EXPIRE_LIST 顺序加载 1000 项进 fast_keys
    if fast_keys 仍为空:
        first_timeout = 无穷大
    if first_timeout > now:
        sleep 10ms; continue
    peek 最早一项:
        若 score <= now:
            del(业务 key)
            zdel(EXPIRE_LIST, key)
            pop_front
```

`first_timeout` 是这条路线上唯一的"预判"：它记住当前最早到期时刻，只要还没到就整轮睡过去，避免空转。写入侧（`set_ttl`）如果发现新到期时间更早，会顺手把它压下去，让线程立刻醒来。

加载那里有一个版本兼容分支：**分数小于 20 亿的按秒处理、乘 1000**。老版本存的是秒级时间戳，20 亿这个阈值正好把"秒"和"毫秒"分开——这是升级时不用清洗数据的代价，永久留在代码里。

![图 6. TTL 的真实形态：读法——从 expire 出发，数据的删除发生在最下面的红色一步，中间那层缓存只是为了让轮询不必读盘](./img/ssdb-ttl.svg)

## Delete Semantics

到期删除走的是完全正常的写路径：`del` 业务键 + `zdel` 索引，两次变更各自产生 binlog。所以：

- **过期会复制到从库**，从库不需要自己跑时间轮；
- **过期是普通删除**，从库侧同样触发计数与索引变化。

由此推出一个容易被忽略的现象：从库上的键可能"比主库多活几十毫秒"。主库删了、binlog 还没到，这期间的读会读到已过期但未同步的值。SSDB 不提供"读时校验 TTL"来补偿这个窗口。

## What TTL Does Not Cover

| 能力 | 状态 | 说明 |
| :-- | :-- | :-- |
| KV 的 `expire` / `setx` / `ttl` | 支持 | 唯一有 TTL 的类型 |
| hash 字段级过期 | 不支持 | 没有 `hexpire` 一类命令 |
| zset / queue 元素级过期 | 不支持 | 只能整结构 `*clear` |
| 读时惰性过期 | 不支持 | 只有后台主动删 |
| `SET` 自动清除 TTL | **不支持** | `set` 走的是纯 KV 写路径，不碰 `EXPIRE_LIST` |

最后一行与 Redis 的差异最危险，值得展开：Redis 里 `SET` 会无条件清掉旧 TTL；SSDB 的 `set` 不通知过期模块，于是**旧的到期时间仍然有效**，到点后后台线程会把刚写进去的新值删掉。业务侧的正确写法是：重写一个带 TTL 的 key，要么用 `setx`，要么先 `del` 再 `set`。

还有一个源码里自己承认的小裂缝：`del_ttl` 里留着一段注释，说明"`fast_keys` 为空不代表整个 TTL 队列为空"，原始写法因此有 bug——现在的实现改成只在 `first_timeout` 不是无穷大时才走快速删除分支，靠"先删 zset 再靠回表兜底"来收口。

## Operations Pointers

- 想确认过期线程在动：看 `fast_keys` 是否长期为空、以及日志里有没有持续 `expired` 记录；
- TTL 键很多时，`EXPIRE_LIST` 会成为一个热点 zset，它的 compaction 与业务数据共享磁盘；
- 迁移 / 备份不影响 TTL：`ssdb-dump` 搬的是 KV 与索引，到期时间一并带过去；
- 从库提升为主库后时间轮立刻可用，因为它读的是同一份 `EXPIRE_LIST`。

## Summary

- TTL 是"隐藏 zset + 1000 项内存缓存 + 10ms 轮询线程"三件套，不是引擎能力。
- 删除是主动的、走正常写路径，所以会复制、也会触发索引与计数变更。
- 只有 KV 有过期；`set` 不清 TTL 是与 Redis 最需要提防的一处差异。
- 到期精度取决于轮询间隔与 `fast_keys` 命中率，秒级业务够用，亚秒级不要指望。
