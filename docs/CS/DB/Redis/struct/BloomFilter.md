## Introduction

布隆过滤器（Bloom filter）用极小空间回答「一个元素是否在集合中」，代价是存在假阳性（false positive），且传统实现无法删除元素。Redis 从 **8.0 起**通过 `BF.*` 命令提供该能力。

> 版本基线：Redis 8.12.2。8.0.0 起 Bloom 随 Redis 发行版提供。

最容易写错的一点（也是本页旧版的错误）：

- **旧口径「Redis 本体不提供，必须外挂 RedisBloom module」只在 8.0 以前成立**。8.0.0 官方 release notes 原文：*"Stand alone RediSearch, RedisJSON, RedisTimeSeries, and RedisBloom modules are no longer needed as they are now part of Redis."*、*"Redis Query Engine and 8 new data structures are now an integral part of Redis 8 … These nine components are included in all binary distributions."*
- **准确表述**：这些组件是**随二进制发行版捆绑、由 `redis-full.conf` 加载的内建能力**，不是「编译进 `redis-server` 核心」。它们仍以独立 module 形式构建，因此：
  - 主仓库 `src/commands.def` 里搜不到 `BF.*`（8.10.2 已核实为 0 条）；
  - **从源码自行编译的 `redis-server` 不含这些组件**——`src/modules/` 下只有 `helloworld`、`hellotype`、`helloblock` 等示例模块，实测 8.12.2 源码编译实例执行 `BF.RESERVE` 返回 `ERR unknown command 'BF.RESERVE'`。要用 `BF.*` 必须用官方发行包，或单独编译并 `--loadmodule` RedisBloom。
- 随发行版新增的 ACL 类别包括 `@search`、`@json`、`@timeseries`、`@bloom`、`@cuckoo`、`@cms`、`@topk`、`@tdigest`（同样随组件提供，不在核心 `acl.c` 中）。

这条区别在运维上很实际：容器镜像换成「自己编译的 Redis」后 `BF.*` 会突然消失，报错是 `unknown command`，而不是配置问题。

## How It Works

A Bloom filter is a data structure that may report it contains an item that it does not (a false positive), but is guaranteed to report correctly if it contains the item ("no false negatives").

核心是 bit array + 多个 hash 函数：

- memory size $m$：位数组长度（bit）
- hash function number $k$：哈希函数个数
- entity number $n$：预期元素个数

插入时用 $k$ 个独立哈希算出 $k$ 个位置，全置 1；查询时同样算出 $k$ 个位置，**全为 1 则「可能存在」，任一为 0 则「一定不存在」**。

误判率随填充率上升：

$$
p \approx \left(1 - e^{-kn/m}\right)^{k}
$$

给定 $m/n$ 时最优哈希函数个数：

$$
k=\frac{m}{n}\ln2
$$

反过来，给定 $n$ 与目标误判率 $p$，所需位数为：

$$
m = -\frac{n \ln p}{(\ln 2)^2}
$$

据此估算容量：$n=1000$ 万、$p=0.01$ 时 $m \approx 9.6\times10^{7}$ bit ≈ **11.4 MB**，$k \approx 7$。同样的集合用 `SET` 存（按每个元素 50 字节算）要 500 MB 量级——这就是布隆过滤器的价值所在。

`BF.RESERVE` 的 `error_rate` 与 `capacity` 两个参数，正是在解上面两个公式。

![k 个哈希落到一排位上：插入置 1，查询看有没有 0](img/bloom-bits.svg)

图读法：同一套哈希既用于插入也用于查询——插入把 k 个位置全置 1；查询时**只要有一个位置是 0 就一定不存在**，全为 1 只能说「可能存在」。红色格子里有一部分是被别的元素顺带点亮的，这就是误判的来源；也正因为位是共享的，清掉一个 1 会连带抹掉别人的证据，所以传统布隆过滤器不能删。右侧两栏说明三个参数如何定一个过滤器，以及扩容为什么会把误判率叠上去。

## Commands

8.0 起 `BF.*` 由发行版组件提供。命令族：

| 命令 | 作用 | 要点 |
|---|---|---|
| `BF.RESERVE key error_rate capacity [EXPANSION n] [NONSCALING]` | 建过滤器 | 必须先建后加，`capacity` 估小了会扩容 |
| `BF.ADD key item` | 加一个元素 | 返回 1 表示新加，0 表示可能已存在 |
| `BF.MADD key item [item ...]` | 批量加 | 返回每个元素的 0/1 |
| `BF.EXISTS key item` | 查存在性 | 1=可能存在，0=**一定不存在** |
| `BF.MEXISTS key item [item ...]` | 批量查 | 同上，逐项返回 |
| `BF.INSERT key [CAPACITY c] [ERROR e] [EXPANSION n] [NOCREATE] [NONSCALING] ITEMS item ...` | 建 + 加一体 | `NOCREATE` 时 key 不存在直接报错 |
| `BF.CARD key` | 已加入的元素数 | 是**插入计数**，不是去重后的精确基数 |
| `BF.INFO key` | 容量、误判率、层数、内存占用 | 排查扩容与膨胀的第一手数据 |
| `BF.SCANDUMP key iter` / `BF.LOADCHUNK key iter data` | 导出/导入位数组 | 大过滤器迁移或备份用，避免一次性 `DUMP` 过大 |

典型用法：

```shell
BF.RESERVE url_seen 0.001 10000000
BF.MADD url_seen https://a.example/1 https://a.example/2
BF.EXISTS url_seen https://a.example/1     # 1
BF.INFO url_seen
```

`BF.INFO` 返回的字段是排查扩容与膨胀的第一手数据：

| 字段 | 含义 | 怎么用 |
|---|---|---|
| `Capacity` | 当前层设计的元素上限 | 与 `Number of items inserted` 对比看余量 |
| `Size` | 位数组字节数 | 与下面的公式估算交叉验证是否超预期 |
| `Number of filters` | 层数（扩容了几次） | **大于 1 说明初始 capacity 估小了** |
| `Number of items inserted` | 累计插入次数 | 注意它不是去重后的基数 |
| `Expansion rate` | 扩容倍数（`NONSCALING` 时不存在） | 默认 2 |

按公式核对 `Size`：1000 万容量、0.1% 误判率时 $m \approx 1.44\times10^{8}$ bit ≈ 18 MB；误判率放宽到 1% 则约 12 MB。若 `Size` 明显大于这个估算，通常是因为已经扩过层。

同一发行版还捆绑 Cuckoo filter（`CF.*`）、Count-min sketch（`CMS.*`）、Top-K（`TOPK.*`）、t-digest（`TDIGEST.*`）等新数据结构。它们的取舍见下一节对比。

历史用法（8.0 以前）：需要自行编译 RedisBloom 并 `--loadmodule` 加载：

```shell
git clone https://github.com/RedisBloom/RedisBloom.git
cd RedisBloom && make
./redis-server redis.conf --loadmodule ./redisbloom.so
```

> [!NOTE]
> 上面这段 `--loadmodule` 仅作历史留档；8.0+ 二进制发行版已捆绑该组件并用 `redis-full.conf` 加载。但**源码自编译版仍需手动加载**，见 Introduction 的核实结论。

## Sizing and Expansion

`BF.RESERVE` 之后不是"容量固定不变"。默认 `EXPANSION 2` 表示：当当前层填满，会**新建一个容量为上一层 2 倍的子过滤器**，查询时逐层检查。

这带来两个必须知道的后果：

| 配置 | 行为 | 代价 |
|---|---|---|
| 默认（`EXPANSION 2`） | 满了自动加层 | 误判率**高于**设定值：每层各自有误判率，多层查下来叠加；内存也可能翻倍增长 |
| `NONSCALING` | 满了 `BF.ADD` 直接报错 | 误判率严格可控，但插入会失败 |

所以 `capacity` 不是"建议值"，而是**误判率的锚点**。估小了，要么误判率悄悄变差（默认），要么写入开始报错（`NONSCALING`）。工程上的做法是按预期峰值 × 2~3 倍预留，用 `BF.INFO` 的 `Number of filters` 监控是否已经扩容——大于 1 就说明估小了。

误判率还会被 `capacity` 与 `error_rate` 的组合放大：`error_rate` 越小，同样容量的位数组越大。它不是"越准越好"的参数，0.01（1%）与 0.001 之间的内存差接近 1.5 倍，按业务能容忍的漏判代价选。

## Why No Deletion

传统布隆过滤器不能删除：把某个位置的 1 清 0，可能同时抹掉别的元素共享的位，制造**假阴性**——而假阴性是它唯一的硬保证。

需要删除时有两条路：

| 方案 | 机制 | 代价 |
|---|---|---|
| Cuckoo filter（`CF.*`） | 存元素指纹、允许踢出重排 | 支持 `CF.DEL`；空间效率低于 Bloom |
| 计数布隆过滤器 | 每位用计数器替代单 bit | 空间 × 计数器位宽；Redis 未内建 |

因此选型很直接：**只增不删的场景（URL 去重、垃圾邮件指纹、缓存穿透拦截）用 Bloom；需要删的场景用 Cuckoo**。

## Consistency and False Negatives

单机语义之外，布隆过滤器在分布式下有一个容易被忽略的性质：**它的假阴性只可能来自数据丢失**。

主从复制是异步的。如果主节点执行了一批 `BF.ADD` 后崩溃，从节点提升时可能丢掉这最后一批——于是"这个元素一定不存在"的判断变成错误的。这比假阳性严重得多：假阳性只是多查一次数据库，假阴性是**把真实存在的数据判成不存在**。

两个缓解方向：

- 数据可以从别处重建（如全量 `SCAN` 源表重建过滤器）时，丢失窗口可以接受；
- 不能重建时，布隆过滤器只用于"优化路径"，判定不存在后仍然回源一次再决定，不要把它当成唯一依据。

另一个细节：`BF.ADD` 是写命令，会进 AOF 与复制流；`BF.EXISTS` 是读命令，可以在只读副本上执行。因此**读副本上的过滤器可能比主节点旧**，读到的是"可能不存在"——同样是假阴性方向，跨副本读时要意识到这一点。

## Comparison

| 结构 | 回答的问题 | 空间 | 能否删除 | 精度 |
|---|---|---|---|---|
| Bloom（`BF.*`） | 元素在不在 | 极省（~10 bit/元素） | 否 | 有假阳性、无假阴性 |
| Cuckoo（`CF.*`） | 元素在不在 | 省 | 是 | 有假阳性、无假阴性 |
| [HyperLogLog](/docs/CS/DB/Redis/struct/HyperLogLog.md) | 有多少个不同元素 | 固定 12KB | 否 | 基数估算，误差约 0.81% |
| [bitmap](/docs/CS/DB/Redis/struct/bitmap.md) | 第 N 位是不是 1 | 按最大偏移线性 | 是 | 精确 |
| `SET` | 元素在不在 | 最大 | 是 | 精确 |
| `CMS.*` | 元素出现了几次 | 省 | 只减不删 | 计数有正向偏差 |
| `TOPK.*` | 谁出现得最多 | 省 | 滑动窗口 | 近似排名 |

The opposite of a Bloom filter is a data structure that may report a false negative, but can never report a false positive. That is, it may claim that it has not seen an item when it has, but will never claim to have seen an item it has not.

经典使用场景：垃圾邮件过滤、爬虫 URL 去重、判断一个元素是否在亿级数据中，以及最工程化的一种——**缓存穿透防护**：查询前先 `BF.EXISTS`，返回 0 就直接返回空，不再打数据库。

## Links

- [HyperLogLog](/docs/CS/DB/Redis/struct/HyperLogLog.md)
- [bitmap](/docs/CS/DB/Redis/struct/bitmap.md)
- [Redis Struct 总纲](/docs/CS/DB/Redis/struct/struct.md)
- [RediSearch（Query Engine）](/docs/CS/DB/Redis/RediSearch.md)
- [module（内建组件与动态模块的关系）](/docs/CS/DB/Redis/module.md)

## References

1. <https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/>
2. <https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/release-notes/redisce/redisos-8.0-release-notes>
3. <https://github.com/RedisBloom/RedisBloom>（历史独立模块）
