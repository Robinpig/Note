## Introduction

与事务支持类似，Spring 的缓存抽象让我们用一致的方式接入各种缓存方案，对业务代码侵入极小。和其他 Spring 服务一样，缓存服务**只是一层抽象（不是缓存实现）**，必须配合真实的存储后端才能存放数据——抽象帮你省掉了手写缓存逻辑，但不提供实际的数据仓库。这层抽象由两个核心接口承载：`org.springframework.cache.Cache` 与 `org.springframework.cache.CacheManager`。

使用缓存抽象要处理两件事：

- **缓存声明**：哪些方法需要缓存、key 怎么生成、命中条件、失效时机；
- **缓存配置**：底层使用哪种 `CacheManager`、什么存储后端、TTL / 容量 / 淘汰策略由谁配置。

Spring 提供多种抽象实现：JDK `ConcurrentMap` 支撑的内存缓存、Caffeine（本地缓存首选）、Ehcache 3.x（JCache 兼容）、GemFire、Redis 等。Ehcache 2.x 已停止维护，实践中如仍见到，通常是老项目遗留。

> 源码基线：`spring-context`、`spring-context-support` **7.1.1** 官方源码。正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![Spring Cache 拦截顺序与一致性边界](img/cache-interceptor-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Cache 拦截顺序与一致性边界：上方是注解解析到缓存后端的调用链；中部是 CacheAspectSupport.execute 的固定步骤；下方是 sync=true 的限制与事务一致性风险。</p>

## Quick Start

### EnableCaching

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Import(CachingConfigurationSelector.class)
public @interface EnableCaching {

    boolean proxyTargetClass() default false;

    AdviceMode mode() default AdviceMode.PROXY;

    int order() default Ordered.LOWEST_PRECEDENCE;
}
```

`@EnableCaching` 导入 `CachingConfigurationSelector`：默认注册基于 AOP 代理的缓存拦截器；`mode = AdviceMode.ASPECTJ` 才会尝试 AspectJ 织入（需要额外依赖与织入配置）。

### CacheManager

```java
public interface CacheManager {

    @Nullable
    Cache getCache(String name);

    Collection<String> getCacheNames();
}
```

`AbstractCacheManager` 实现了统一的生命周期管理：启动时 `afterPropertiesSet()` 调用 `initializeCaches()` 加载已定义的缓存；`getCache(name)` 先查已注册的 `cacheMap`，未命中再调用 `getMissingCache(name)` 支持按需创建，最后通过 `decorateCache(cache)` 留给子类包装（例如 `TransactionAwareCacheManagerProxy`）。

### Cacheable

`@Cacheable` 本身**不支持直接设置过期时间**——TTL 由具体后端（Caffeine spec、Ehcache XML、Redis 配置）控制，而不是注解层面。需要按缓存名设置不同过期策略时，通常配置多个 `CacheManager`，或在后端按 cache name 设置不同配置。

Spring 提供五个缓存注解：

| 注解 | 作用 |
| :--- | :--- |
| `@Cacheable` | 方法执行前查缓存，命中则直接返回；未命中才执行方法并缓存结果 |
| `@CachePut` | **始终执行方法**，并把结果放入缓存，用于缓存更新，不优化方法调用路径 |
| `@CacheEvict` | 触发缓存回收，可按 key 或清空整个 cache |
| `@Caching` | 在方法上叠加多个缓存操作（多个 `@Cacheable` / `@CacheEvict`） |
| `@CacheConfig` | 类级别抽取公共设置（`cacheNames`、`keyGenerator`、`cacheManager`） |

`@Cacheable` 可以声明多个 cache 名，执行方法前会逐个检查，任一命中即返回；未命中的缓存也会在方法返回后补写该值：

```java
@Cacheable({"books", "isbns"})
public Book findBook(ISBN isbn) { ... }
```

### Key Generation

默认的 `SimpleKeyGenerator` 规则：

- 无参 → `SimpleKey.EMPTY`；
- 单参 → 该参数本身；
- 多参 → 包含全部参数的 `SimpleKey`。

因此参数需要有正确的 `hashCode()` / `equals()`。多参数但只有部分适合做缓存 key 时，用 SpEL 显式指定：

```java
@Cacheable(cacheNames = "books", key = "#isbn")
public Book findBook(ISBN isbn, boolean checkWarehouse, boolean includeUsed) { ... }

@Cacheable(cacheNames = "books", key = "#isbn.rawNumber")
public Book findBook(ISBN isbn) { ... }
```

也可以实现 `org.springframework.cache.interceptor.KeyGenerator` 并通过 `keyGenerator = "myKeyGenerator"` 指定。注意 `key` 与 `keyGenerator` 互斥，同时设置会抛出异常。

### Conditional Cache

- `condition`：方法执行**前**求值，为 `false` 则完全不走缓存（既不查也不存）；
- `unless`：方法执行**后**求值（可用 `#result`），为 `true` 则不缓存本次结果。

```java
@Cacheable(cacheNames = "book", key = "#name",
           condition = "#name.length() < 32", unless = "#result.hardback")
public Book findBook(String name) { ... }
```

`#result` 指向业务实体本身而非 `Optional` 包装器；返回值可能为 `null` 时用安全导航 `#result?.field`。常用 SpEL 上下文还有 `#root.methodName`、`#root.target`、`#root.args[0]`、`#root.caches[0].name`。参数名引用依赖编译保留 `-parameters`，详见 [SpEL](/docs/CS/Framework/Spring/SpEL.md)。

### Synchronous Loading

默认缓存抽象不加锁，并发下同一 key 可能被多个线程重复计算。`sync = true` 让底层 Cache 提供方在计算期间锁定该条目：

```java
@Cacheable(cacheNames = "foos", sync = true)
public Foo executeExpensiveOperation(String id) { ... }
```

7.1.1 的 `CacheAspectSupport` 会在执行前校验 `sync = true` 的限制，违反时抛 `IllegalStateException`：

| 限制 | 说明 |
| :--- | :--- |
| 只能有一个 `@Cacheable` 操作 | 不能在同一方法上同时叠加 `@CachePut` / `@CacheEvict` |
| 只能指定一个 `cache name` | 不支持多个缓存名 |
| 不支持 `unless` | `unless` 与同步加载互斥 |
| 依赖 provider 实现 | 底层需实现 `Cache#get(Object, Callable)`（或 6.1+ 的 `retrieve`）的同步加载语义 |

### CachePut and CacheEvict

- 不要在同一方法上混用 `@CachePut` 与 `@Cacheable`：后者会跳过方法执行，前者强制执行，语义冲突；
- `@CacheEvict(allEntries = true)` 一次清空整个缓存区，此时指定的 key 会被忽略；
- `@CacheEvict(beforeInvocation = true)` 让回收发生在方法执行之前；默认 `false`，方法成功返回后才回收，方法被缓存跳过或抛异常则不回收；
- `void` 方法可以配合 `@CacheEvict` 使用（只作触发器），但不能配 `@Cacheable`。

### JCache (JSR-107)

Spring 也支持标准 JSR-107 注解（`@CacheResult`、`@CachePut`、`@CacheRemove`、`@CacheKey` 等），通过 `@EnableCaching` 自动启用，语义与 Spring 原生注解相近但不完全相同（如 JCache 没有 `sync`，key 用 `@CacheKey` 标注参数）。

## Cache and CacheManager API

`Cache` 代表一个**命名缓存**，`CacheManager.getCache(name)` 拿到它。7.1.1 的关键方法：

| 方法 | 语义 |
| :--- | :--- |
| `String getName()` | 缓存名称 |
| `Object getNativeCache()` | 拿到底层真实存储（如 `ConcurrentMap`、Caffeine `Cache`），做抽象未覆盖的底层操作 |
| `ValueWrapper get(Object key)` | 返回包装器；返回 `null` 表示**没有映射**，包装器内可以为 `null`（缓存了 null 值） |
| `<T> T get(Object key, Class<T> type)` | 带类型检查；找不到与缓存了 null 都返回 `null`，类型不匹配抛 `IllegalStateException` |
| `<T> T get(Object key, Callable<T> valueLoader)` | 原子“取或加载”；并发下尽量只调用一次 loader，异常包装为 `ValueRetrievalException` |
| `CompletableFuture<?> retrieve(Object key)` / `retrieve(key, Supplier<CompletableFuture<T>>)` | 6.1+ 异步/响应式加载扩展；默认实现抛 `UnsupportedOperationException`，由 provider 覆写 |
| `void put(Object key, Object value)` | 写入/覆盖 |
| `ValueWrapper putIfAbsent(Object key, Object value)` | 原子写入；默认实现是 `get` + `put`，provider 可覆写为真正原子 |
| `void evict(Object key)` | 删除单个 key |
| `boolean evictIfPresent(Object key)` | 删除并尽可能返回此前是否存在 |
| `void clear()` | 清空整个缓存 |
| `boolean invalidate()` | 清空并尽可能确定此前是否有内容 |

`CacheManager` 在 7.0.2 还新增了 `default void resetCaches()`：默认对每个已注册缓存调用 `clear()`，实现类可以覆写为更彻底的 provider 级重置（丢弃缓存区域并按需重建）。

```java
Cache books = cacheManager.getCache("books");
Book book = books.get(isbn, () -> loadFromDatabase(isbn));   // 原子 get-or-load
```

`Cache` 的默认 `get(key, Callable)` 依赖实现类提供原子语义；自己实现 `Cache` 时若不覆写，可能退化为非原子的 get-then-put。

## Interceptor Execution Order

`CacheInterceptor` 是一个 AOP `MethodInterceptor`，`invoke` 把调用包装成 `CacheOperationInvoker` 后交给 `CacheAspectSupport.execute`。7.1.1 的入口与主流程（`CacheAspectSupport.java`）：

```java
	private @Nullable Object execute(CacheOperationInvoker invoker, Method method, CacheOperationContexts contexts) {
		if (contexts.isSynchronized()) {
			// Special handling of synchronized invocation
			return executeSynchronized(invoker, method, contexts);
		}

		// Process any early evictions
		processCacheEvicts(contexts.get(CacheEvictOperation.class), true,
				CacheOperationExpressionEvaluator.NO_RESULT);

		// Check if we have a cached value matching the conditions
		Object cacheHit = findCachedValue(invoker, method, contexts);
		if (cacheHit == null || cacheHit instanceof Cache.ValueWrapper) {
			return evaluate(cacheHit, invoker, method, contexts);
		}
		return cacheHit;
	}
```

普通方法的完整顺序：

1. **`sync = true` 分支**：走 `executeSynchronized`，单缓存单 key 委托 `Cache#get(key, Callable)` 或 `retrieve`，不执行下面的通用流程；
2. **早回收**：`beforeInvocation = true` 的 `@CacheEvict` 先清缓存；
3. **查缓存**：`findCachedValue` 对所有 `@Cacheable` 缓存逐个 `get`；
4. **命中短路**：命中且方法上没有 `@CachePut` 时直接返回缓存值（`evaluate` 中 `cacheHit != null && !hasCachePut(contexts)`）；
5. **调用方法**：未命中或存在 `@CachePut` 时调用目标方法；目标方法抛异常则后续写回与晚回收都不执行；
6. **写回缓存**：`@Cacheable` 未命中的 put 请求 + `@CachePut` 显式写入逐个 apply；
7. **晚回收**：`beforeInvocation = false`（默认）的 `@CacheEvict` 在方法成功返回后执行。

### CacheErrorHandler

缓存后端异常默认会被 `SimpleCacheErrorHandler` 原样抛出，导致业务请求失败。缓存本质是旁路加速，通常更希望“缓存挂了回源”，这时实现 `CacheErrorHandler`：

```java
@Bean
public CacheErrorHandler cacheErrorHandler() {
    return new CacheErrorHandler() {
        @Override public void handleCacheGetError(RuntimeException ex, Cache cache, Object key) {
            log.warn("cache get failed: {}", cache.getName(), ex);
        }
        @Override public void handleCachePutError(RuntimeException ex, Cache cache, Object key, Object value) {
            log.warn("cache put failed: {}", cache.getName(), ex);
        }
        @Override public void handleCacheEvictError(RuntimeException ex, Cache cache, Object key) {
            log.warn("cache evict failed: {}", cache.getName(), ex);
        }
        @Override public void handleCacheClearError(RuntimeException ex, Cache cache) {
            log.warn("cache clear failed: {}", cache.getName(), ex);
        }
    };
}
```

`CacheInterceptor.setErrorHandler(...)` 可配置；`SimpleCacheErrorHandler` 的四个方法全部 `throw exception`，这是默认策略。是否降级要结合业务：读缓存失败通常可回源；写缓存/失效失败若被吞掉，会造成后续读到旧值，应至少告警并配合 TTL 兜底。

## Storage Backends

缓存抽象本身不提供存储，需要配置具体的 `CacheManager`：

| 后端 | 说明 |
| :--- | :--- |
| JDK `ConcurrentMap` | `ConcurrentMapCacheManager`，内存 Map，无 TTL/淘汰，仅适合开发测试 |
| Caffeine | 高性能本地缓存，支持大小/时间/引用淘汰；`CaffeineCacheManager` 在 `setAsyncCacheMode(true)` 后支持 `Cache#retrieve` 的异步加载 |
| Ehcache 2.x / 3.x | 2.x 有专用集成；3.x 走 JSR-107 |
| JSR-107 兼容实现 | 符合 JCache 标准的任意 provider（Ehcache 3、Hazelcast、Infinispan 等） |
| GemFire / 分布式缓存 | 适合多节点共享缓存的场景 |
| Redis | 通过外部 Spring Data Redis 的 `RedisCacheManager` 接入；见 [Redis](/docs/CS/DB/Redis/Redis.md) |

Spring Boot 下只要引入对应 starter 并配 `spring.cache.type` / `spring.cache.cache-names` 即可自动装配；本地缓存与分布式缓存的组合可用 `CompositeCacheManager`。

> 抽象不为多线程/多进程做特殊处理，一致性由具体实现负责。多进程部署时，要么接受各节点独立副本，要么配置额外的传播/失效机制（或直接用分布式缓存）。经典的 get-if-absent-then-put 流程默认无锁，可能并发加载同一 key；需要防击穿用 `sync = true`。

关于 TTL/TTI/淘汰策略：Spring 抽象不提供统一 API，这些特性由具体后端配置（如 Caffeine spec、Ehcache XML、Redis 配置）。

## Cache Consistency and Transactions

缓存与数据源的一致性是缓存抽象**不替你解决**的部分，需要应用层自己设计：

- **写后失效（Cache-Aside）**：更新数据库后主动 `@CacheEvict` 或 `@CachePut`，最常用。注意 `@CacheEvict` 默认在方法**返回后**执行，若方法位于 `@Transactional` 内且事务回滚，缓存清除**不会回滚**——会出现“数据库回滚了但缓存已被清空”的窗口，下一次请求回源读到旧数据又写回缓存，产生短暂不一致甚至脏读。
- **事务感知缓存装饰器**：`TransactionAwareCacheDecorator` 与 `TransactionAwareCacheManagerProxy` 会把 `put` / `evict` / `clear` 推迟到事务提交后执行；事务回滚时这些缓存操作不会执行。也可以自己用 `TransactionSynchronization.afterCommit()` 或 `@TransactionalEventListener(phase = AFTER_COMMIT)` 在提交后清缓存（见 [Event](/docs/CS/Framework/Spring/Event.md)）。
- **并发加载（缓存击穿）**：`sync = true` 让底层 provider 对同一 key 加锁，但限制多（单缓存、无 `unless`）；分布式缓存需要 provider 自己的分布式锁或逻辑过期方案。
- **多进程 / 多节点**：抽象本身不做跨进程同步，要么接受各节点独立副本（可能短暂不一致），要么用分布式缓存（Redis 等），或在更新时主动广播失效（如 Redis Pub/Sub、消息队列）。
- **读写策略选择**：读多写少、可容忍短暂不一致的场景适合缓存；强一致要求的写入路径不宜引入缓存。
- **缓存穿透 / 雪崩**：空值缓存或布隆过滤器防穿透；TTL 加随机抖动防同一时刻批量失效；缓存不可用时用 `CacheErrorHandler` 回源并限制并发。

## Common Pitfalls

- 同一方法混用 `@Cacheable` 与 `@CachePut`，或把 `@Cacheable` 用在 `void` 方法上：语义冲突或返回 `null` 导致缓存空值。
- 参数 key 依赖的对象没有实现 `equals` / `hashCode`，导致缓存永远不命中或误命中。
- SpEL 引用了运行时不可用的参数名（未保留 `-parameters`），启动或首次调用报错。
- `sync = true` 同时写多个 cache / `unless` / 其他缓存注解，运行时抛 `IllegalStateException`。
- `@Cacheable` 与 `@Transactional` 顺序不当：缓存拦截器若在事务外层，可能把回滚前的中间状态写进缓存；一般让事务先提交再更新缓存。
- 类内自调用 `this.cachedMethod()` 绕过 AOP 代理，缓存注解不生效（与 [AOP](/docs/CS/Framework/Spring/AOP.md) 同一条代理限制）。
- 缓存后端异常默认直接抛出，未评估是否该降级；或配置了吞异常的 `CacheErrorHandler` 却没有告警与 TTL 兜底。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)
- [AOP](/docs/CS/Framework/Spring/AOP.md)
- [SpEL](/docs/CS/Framework/Spring/SpEL.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Spring Boot 缓存](/docs/CS/Framework/Spring_Boot/cache.md)

## References

1. [Spring Framework Reference - Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
2. [Spring Framework 7.1 Javadoc - Cache](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/cache/Cache.html)
3. [Spring Framework 7.1 Javadoc - CacheAspectSupport](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/cache/interceptor/CacheAspectSupport.html)
4. [JCache (JSR-107)](https://www.jcp.org/en/jsr/detail?id=107)