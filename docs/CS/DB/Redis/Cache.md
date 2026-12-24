## Introduction

> 版本基线：Redis 8.12.2。

![三种缓存失效的流量路径与各自解法](img/cache-failures.svg)

图读法：三种故障各占一列——雪崩是「面」（大面积同时失效），穿透是「无」（查的 key 根本不存在），击穿是「点」（单个热 key 过期的瞬间）。对策完全不同，所以先判断是哪一种再动手。下半部分是更新缓存与数据库的一致性手段，以及三条通用原则。

## Problem

### Cache Avalanche

缓存雪崩-缓存数据同一时刻大规模不可用(失效或或更新)

可能原因:

- 设置缓存时，key都采用了相同expire
- 更新策略
- 数据热点
- 缓存服务宕机

解决方案

- 更新策略在时间上做到比较均匀
- 使用的热数据尽量分散到不同的机器上
- 多台机器做主从复制或者多副本，实现高可用
- 实现熔断限流机制，对系统进行负载能力控制
- 原有失效时间基础上增加一个随机值，降低过期时间重复率

### Cache Penetration

缓存穿透-大量并发查询**不存在的KEY**，直接将压力透传到数据库

原因

- 缓存未区分 KEY 不存在和查询到一个空值 被查询绕过

解决方案

- 缓存空值的KEY，占用空间大
- Bloom 过滤器或 RoaringBitmap 判断 KEY 是否存在

- 完全以缓存为准，使用 延迟异步加载 的策略2，这样就不会触发更新。

### Cache Breakdown

缓存击穿-某 KEY 失效时，正好有大量并发请求访问该 KEY 对数据库造成压力

但如下问题若同时出现，可能对系统致命：

- 为热点key，访问量非常大
- 缓存的构建是需要时间（可能是个复杂过程，例如复杂SQL、多次I/O、多个接口依赖）

于是就会导致： 在缓存失效瞬间，有大量线程构建缓存，导致后端负载加剧，甚至可能让系统崩溃。

解决方案

- 限制处理线程的数量，即 KEY 的更新操作添加全局互斥锁
- 使用异步线程负责维护缓存的数据，定期或根据条件触发更新，这样就不会触发更新
- 限流 如使用 hystrix 或者 sentinel

## Cache Update/Data Consistency

**Cache Aside Pattern**

**Read Through Pattern**

**Write Through Pattern**

**Write Behind Caching Pattern**

## Links

- [Concurrency](/docs/CS/DB/Redis/Concurrency.md)
- [Jedis](/docs/CS/DB/Redis/Jedis.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)
- [Lock](/docs/CS/DB/Redis/Lock.md)
- [Lua](/docs/CS/DB/Redis/Lua.md)
- [PubSub](/docs/CS/DB/Redis/PubSub.md)


## References

1. [Redis Client-Side Caching](https://redis.io/docs/latest/develop/reference/client-side-caching/)
2. [Redis Documentation](https://redis.io/docs/)
