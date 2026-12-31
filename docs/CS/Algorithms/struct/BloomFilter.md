## Introduction

Bloom Filter（布隆过滤器）是一种**空间效率极高**的概率型集合，用来回答「某元素**可能存在**还是**一定不存在**」。它不存储元素本身，只维护一个长度为 $m$ 的位数组和 $k$ 个哈希函数：插入时把元素经 $k$ 个哈希映射到的位全部置 1，查询时这些位全为 1 才报「可能存在」。

- 任一对应位为 0 → **一定不存在**（无假阴性，false negative 为 0）；
- 所有位都为 1 → **可能存在**，但可能是多个其它元素恰好把这些位填满了（假阳性，false positive）。

因此 Bloom Filter 适合「判不存在可快速拒绝、判存在还需回源确认」的场景，例如缓存穿透、SSTable 查找、爬虫去重。

## Operations

```text
add(x):   for i in 1..k: bit[ h_i(x) mod m ] = 1
maybe(x): all bit[ h_i(x) mod m ] == 1 ?
```

标准 Bloom Filter **不支持删除**（置 0 会误伤共享该位的其它元素）。需要删除可用 **Counting Bloom Filter**（位换成小计数器，插入 +1、删除 -1，计数器溢出是工程风险），代价是数倍空间；或者使用 **Cuckoo Filter**（支持删除、空间与误判率接近 Bloom，但插入可能失败需要踢出重定位），以及 **Xor Filter / Ribbon Filter**（更省空间）。

## Parameters and False Positive Rate

设插入元素数为 $n$、位数组长度为 $m$、哈希函数个数为 $k$。插入一个元素后，某一位仍为 0 的概率约为

$$
\left(1-\frac{1}{m}\right)^{kn} \approx e^{-kn/m}.
$$

查询时 $k$ 个位都被先前元素置 1 的概率为：

$$
p \approx \left(1-e^{-kn/m}\right)^k.
$$

工程取舍：

- $m$ 越大、$k$ 适中，假阳性越低；但 $k$ 过大会让位很快被填满，假阳性反而升高。
- 对给定的 $n$ 与目标 $p$，最优参数为

$$
m = -\frac{n\ln p}{(\ln 2)^2}, \qquad k = \frac{m}{n}\ln 2.
$$

- 直观记忆：每个元素约用 10 bit、$k\approx 7$ 时，假阳性率约 1%；约 14.4 bit、$k\approx 10$ 时可做到 0.1%。
- 哈希函数应相互独立且均匀；实现中常用双哈希或 MurmurHash / xxHash 派生多个位置，避免独立哈希函数的开销。

Guava 的 `BloomFilter.create(funnel, expectedInsertions, fpp)` 会按预期容量和目标假阳性率自动算好 $m$、$k$；Redis 的 `BF.ADD` / `BF.EXISTS`（RedisBloom 模块）也提供可扩展布隆过滤器。

## Implementation Sketch

```java
class BloomFilter {
    private final long[] bits;
    private final int m, k;

    BloomFilter(int expectedInsertions, double fpp) {
        this.m = (int) Math.ceil(-expectedInsertions * Math.log(fpp) / (Math.log(2) * Math.log(2)));
        this.k = Math.max(1, (int) Math.round((double) m / expectedInsertions * Math.log(2)));
        this.bits = new long[(m + 63) / 64];
    }

    void add(String s) {
        for (int i = 0; i < k; i++) {
            int idx = Math.floorMod(hash(s, i), m);
            bits[idx >>> 6] |= 1L << (idx & 63);
        }
    }

    boolean mightContain(String s) {
        for (int i = 0; i < k; i++) {
            int idx = Math.floorMod(hash(s, i), m);
            if ((bits[idx >>> 6] & (1L << (idx & 63))) == 0) return false;
        }
        return true;
    }

    private int hash(String s, int seed) { /* 使用独立种子 / 双哈希派生 */ return 0; }
}
```

实际实现要注意 `long[]` 的位偏移使用 `idx & 63`、桶下标 `idx >>> 6`，并用无符号右移避免符号位问题。

## Variants

- **Counting Bloom Filter**：每个位改为 4 bit 左右的小计数器，支持删除；计数器饱和后误判率上升。
- **Scalable Bloom Filter**：容量耗尽时追加一个更大、误判率更低的新过滤器，查询需依次检查所有层，支持动态增长。
- **Cuckoo Filter**：存储指纹而非位，支持删除，查询与插入 $O(1)$，高负载下空间效率优于计数 Bloom。
- **Xor / Binary Fuse Filter**：构建后只读，空间可接近信息论下界（约 1.2 倍），查询极快，适合静态集合（如 SSTable 索引）。

## Use Cases

- **缓存穿透防护**：在查 [Redis](https://redis.io) / DB 前先用 Bloom Filter 拦截对不存在 key 的请求，避免大量恶意 / 随机 key 直接打到底层存储；判「一定不存在」直接返回。
- **大数据去重**：爬虫 URL 去重、HBase / [Lucene](/docs/CS/Framework/ES/Lucene.md) 类系统判断某条目 / 段是否可能存在。
- **LSM 存储**：判断一个 key 是否可能在某个 SSTable 中，减少无效磁盘读取；RocksDB 为每层 SSTable 维护 Bloom Filter，见 [LSM](/docs/CS/Algorithms/tree/LSM.md)。
- **分布式成员 / 黑名单**：弱一致的「见过吗」判断，能容忍极小误判率即可；也可作为 Bitcoin SPV 节点轻量过滤交易 / 区块。
- **网络路由与安全**：URL 黑名单、垃圾邮件过滤、CDN 缓存键存在性预判。

## Trade-offs

| 维度 | Bloom Filter | HashSet / 完整存储 |
| :-- | :-- | :-- |
| 空间 | 每位 / 每元素极省 | 存整个对象，大 |
| 误判 | 有假阳性、无假阴性 | 精确 |
| 删除 | 标准版不支持 | 支持 |
| 取值 | 只能判存在性，不能取回元素 | 可取回 |
| 扩展 | 容量需预估，超容量误判率上升；动态扩容用 Scalable 变体 | 动态 |

## Links

- [Structure](/docs/CS/Algorithms/struct/Structure.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)
- [Hash](/docs/CS/Algorithms/struct/hash.md)
- [HyperLogLog](/docs/CS/Algorithms/HyperLogLog.md)
- [Count-Min Sketch](/docs/CS/Algorithms/Count_Min_Sketch.md)

## References

1. Bloom, B. H. *Space/Time Trade-offs in Hash Coding with Allowable Errors*, CACM 1970.
2. [Bloom Filter Calculator](https://krisives.github.io/bloom-calculator/)
3. Fan, L. et al. *Summary Cache: A Scalable Wide-Area Web Cache Sharing Protocol*, SIGCOMM 1998.
4. Graf, T. M. & Lemire, D. *Xor Filters: Faster and Smaller Than Bloom and Cuckoo Filters*, 2019.