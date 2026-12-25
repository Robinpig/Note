## Introduction

Spring Framework 的缓存抽象（见 [Spring Cache](/docs/CS/Framework/Spring/Cache.md)）只定义 `Cache` / `CacheManager` 接口与 `@Cacheable` 那层 AOP，**不提供实际存储**。Boot 的价值在于：根据 classpath 上出现了哪个缓存库，自动装配一个可用的 `CacheManager`。

> **源码基线：`spring-boot-cache`、`spring-boot-autoconfigure` 4.2.1 官方源码。** 包名、条件注解与默认值均按该版本核对；Boot 当前生态基线为 4.2.1（基于 Framework 7.1.1）。

触发条件是**必须先用 `@EnableCaching` 打开缓存**——它注册 `CacheAspectSupport`，而 `CacheAutoConfiguration` 的条件正是 `@ConditionalOnBean(CacheAspectSupport.class)`。没有这一行，整套缓存自动配置不会生效。

```java
@AutoConfiguration(afterName = {
        "org.springframework.boot.data.couchbase.autoconfigure.DataCouchbaseAutoConfiguration",
        "org.springframework.boot.data.redis.autoconfigure.DataRedisAutoConfiguration",
        "org.springframework.boot.hazelcast.autoconfigure.HazelcastAutoConfiguration",
        "org.springframework.boot.hibernate.autoconfigure.HibernateJpaAutoConfiguration" })
@ConditionalOnClass(CacheManager.class)
@ConditionalOnBean(CacheAspectSupport.class)
@ConditionalOnMissingBean(value = CacheManager.class, name = "cacheResolver")
@EnableConfigurationProperties(CacheProperties.class)
@Import({ CacheAutoConfiguration.CacheConfigurationImportSelector.class,
        CacheAutoConfiguration.CacheManagerEntityManagerFactoryDependsOnConfiguration.class })
public final class CacheAutoConfiguration {
    // ...
}
```

> [!NOTE]
> Boot 4 模块化后的搬迁：`CacheAutoConfiguration`、`CacheProperties`、`CacheManagerCustomizer` 的包名从 `org.springframework.boot.autoconfigure.cache` 改为 **`org.springframework.boot.cache.autoconfigure`**；依赖后置处理类改为 `CacheManagerEntityManagerFactoryDependsOnConfiguration`。`afterName` 用**字符串全限定名**而非 class 字面量，因为自动配置模块之间不再有编译期依赖。

### Starter Does Not Contain a Cache Implementation

`spring-boot-starter-cache` 只带 `spring-boot-starter`、自动配置模块 `spring-boot-cache`、`spring-context-support`（`CaffeineCacheManager`、`JCacheCacheManager` 这些实现类的家）。它**不带任何一种具体缓存库**：

- 用 Redis 当缓存，还要单独引 `spring-boot-starter-data-redis`；
- 用 Caffeine，要引 Caffeine 与 `com.github.ben-manes.caffeine:caffeine`；
- 用 JCache，要引实现（EhCache 3、Hazelcast 等）与 `javax.cache:cache-api`。

> [!WARNING]
> 只引 starter、classpath 上没有任何第三方缓存库时，Boot 会静默回落到 `ConcurrentMapCacheManager`（JVM 内存）。本地跑得通，上了集群才发现每个实例各缓存各的，而且没有任何报错。确认实际实现：打印 `CacheManager` 类型，或看 `/actuator/conditions` 里 `CacheAutoConfiguration` 的匹配结果。

## Provider Detection Order

容器里没有自定义 `CacheManager`、也没有名为 `cacheResolver` 的 `CacheResolver` 时，Boot 按 `CacheType` 枚举的**声明顺序**检测。4.2.1 的 `CacheType`：

```java
public enum CacheType {
    GENERIC,
    JCACHE,
    HAZELCAST,
    COUCHBASE,
    INFINISPAN,
    REDIS,
    CACHE2K,
    CAFFEINE,
    SIMPLE,
    NONE
}
```

`CacheConfigurationImportSelector` 按这个顺序返回各 `*CacheConfiguration` 的类名，每个配置类都带 `@ConditionalOnMissingBean(CacheManager.class)` 和 `CacheCondition`，因此**排在前面的优先**：

<div style="text-align: center;">

![Spring Boot 4.2.1 缓存 Provider 优先级](img/boot-cache-provider-order.svg)

</div>

<p style="text-align: center;">图 1. Spring Boot 4.2.1 缓存 Provider 优先级：按 CacheType 枚举顺序导入，先匹配先创建；显式 spring.cache.type 只匹配对应配置类。</p>

注意几个容易搞错的细节：

- **没有 EHCACHE 这个枚举值**：EhCache 3 通过 JCache 接入，走 `JCACHE`；
- **顺序是 Couchbase 在 Infinispan 之前**，不要照抄旧笔记；
- 同时引入 JCache 实现与 Caffeine 时，实际用的是 JCache——很可能不是想要的结果；
- `SIMPLE` 是兜底，`NONE` 是显式关闭缓存（`NoOpCacheManager`），但 `@Cacheable` 注解仍可解析，只是不存数据；
- `spring.cache.type` 一旦指定，`CacheCondition` 只让对应配置类匹配，不再走自动检测。

```yaml
spring:
  cache:
    type: caffeine
    cache-names: users, orders
    caffeine:
      spec: maximumSize=10000,expireAfterWrite=10m
```

`spring.cache.caffeine.spec` 的完整语法与 `CaffeineCacheManager` 的接口语义见 [Caffeine Integration](/docs/CS/SE/Caffeine/Integration.md)。

<div style="text-align: center;">

![Spring Boot 4.2.1 CacheAutoConfiguration 装配链路](img/boot-cache-autoconfig.svg)

</div>

<p style="text-align: center;">图 2. Spring Boot 4.2.1 CacheAutoConfiguration 装配链路：@EnableCaching 产生 CacheAspectSupport，CacheAutoConfiguration 再按 CacheType 顺序导入 provider 配置，并由 CacheManagerValidator 保证最终有可用实现。</p>

## Simple Fallback

```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnMissingBean(CacheManager.class)
@Conditional(CacheCondition.class)
class SimpleCacheConfiguration {

    @Bean
    ConcurrentMapCacheManager cacheManager(CacheProperties cacheProperties,
            CacheManagerCustomizers cacheManagerCustomizers) {
        ConcurrentMapCacheManager cacheManager = new ConcurrentMapCacheManager();
        List<String> cacheNames = cacheProperties.getCacheNames();
        if (!cacheNames.isEmpty()) {
            cacheManager.setCacheNames(cacheNames);
        }
        return cacheManagerCustomizers.customize(cacheManager);
    }
}
```

`SimpleCacheConfiguration` 是 fallback，适合起步与本地验证，**不建议用于生产**：没有容量上限与过期策略，缓存只增不减。通过 `spring.cache.cache-names` 预设名字可以约束缓存范围，也让“意外创建新缓存名”在启动期暴露。

## Customize CacheManager

```java
@Configuration(proxyBeanMethods = false)
public class MyCacheConfig {

    @Bean
    CacheManagerCustomizer<ConcurrentMapCacheManager> cacheManagerCustomizer() {
        return cacheManager -> cacheManager.setAllowNullValues(false);
    }
}
```

> [!WARNING]
> customizer 的**泛型参数决定它是否被调用**：上例的 `CacheManagerCustomizer<ConcurrentMapCacheManager>` 只在实际装配出 `ConcurrentMapCacheManager` 时执行。实际是 Caffeine 时会被完全跳过，且没有提示。多个 customizer 用 `@Order` 排序。

需要更强控制（例如按 cache 名字配不同 TTL）时，直接定义自己的 `CacheManager` Bean——这会让 `@ConditionalOnMissingBean(CacheManager.class)` 失效，整套自动配置退出，`spring.cache.*` 统一配置不再生效。

## Annotation Semantics

缓存抽象提供五个核心注解（定义在 [Spring Cache](/docs/CS/Framework/Spring/Cache.md)，Boot 只负责自动装配 provider）：

- `@Cacheable`：命中则直接返回缓存、不执行方法体。支持 `key`、`condition`（缓存前判断）、`unless`（缓存后排除，如 `#result == null`）、`cacheManager`、`cacheResolver`、`sync`。
- `@CachePut`：总是执行方法体并写缓存，不读缓存。与 `@Cacheable` 语义互斥，不要在同一方法上混用。
- `@CacheEvict`：默认在方法成功返回后清除；`allEntries=true` 清空整个缓存；`beforeInvocation=true` 改为方法执行前失效。
- `@Caching`：在一个方法上组合多个缓存注解。
- `@CacheConfig`：类级统一 `cacheNames`、`keyGenerator`、`cacheManager`。

`sync = true` 在并发未命中时只放行一个线程回源，其余等待共享结果，避免缓存击穿；限制是仅对单个缓存生效、不能配 `unless`，且只有部分 provider 真正支持。`KeyGenerator` 自定义 key 生成策略，`CacheResolver` 动态决定落到哪些缓存；自定义 `CacheResolver` 会让自动配置退出。

## Relationship with Transactions

- `@Cacheable` 命中时方法体不执行，自然不会进事务；未命中时方法执行、事务照常，方法返回后才写缓存。
- `@CacheEvict` 默认在方法成功返回后清除。如果方法在事务里且事务回滚，默认情况下缓存清除**不会回滚**——出现“数据库回滚了，缓存却被清掉”。
- `@CachePut` 写入也可能在事务回滚后留下脏缓存。

> [!WARNING]
> 在 `@Transactional` 方法上用 `@CacheEvict` 时，方法因异常回滚但缓存已清，下次读取会回源到回滚前的旧值。需要“事务提交后才清缓存”时，把清除逻辑移到事务边界之外，或监听 `TransactionSynchronization.afterCommit` 手动清理。缓存与数据库的一致性不能靠注解自动保证。

## Differentiate TTL by Cache

`spring.cache.redis.*` 只能给**所有** Redis 缓存设同一套默认 TTL；按 cache 名字区分 TTL 要自定义 `RedisCacheManager`：

```java
@Bean
RedisCacheManager cacheManager(RedisConnectionFactory factory) {
    RedisCacheConfiguration base = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10));

    Map<String, RedisCacheConfiguration> per = Map.of(
        "users",  base.entryTtl(Duration.ofHours(1)),
        "orders", base.entryTtl(Duration.ofMinutes(5)));

    return RedisCacheManager.builder(factory)
            .cacheDefaults(base)
            .withInitialCacheConfigurations(per)
            .build();
}
```

自定义 `CacheManager` 后 `CacheAutoConfiguration` 整体退出，`spring.cache.*` 不再生效，TTL、key 前缀、空值策略都交给上面的代码。

## Common Pitfalls

1. **`@EnableCaching` 不要加在主应用类上**：它会让缓存成为强制特性，测试也不得不装配缓存；单独放一个 `@Configuration` 类更干净。
2. **自调用失效**：同类方法内部调用带 `@Cacheable` 的方法走 `this` 而非代理，缓存不生效。
3. **Redis 连接与缓存行为混在一起排**：`spring.data.redis.*` 管连接，`spring.cache.*` 管缓存行为；连不上 Redis 查前者，缓存值不对查后者。
4. **误以为 null 默认不缓存**：4.2.1 的 `CacheProperties.redis.cacheNullValues` 默认是 `true`，Redis 会把 `null` 包装成 `NullValue` 写入；不希望缓存空结果时显式设 `spring.cache.redis.cache-null-values=false`。
5. **SIMPLE 用在生产**：没有容量上限与过期，运行久了会内存泄漏。
6. **provider 与 `spec` 不匹配**：`spring.cache.caffeine.spec` 只对 Caffeine 生效；换成 Redis 后该配置被忽略，TTL 要配 `spring.cache.redis.time-to-live`。

## Links

- [Spring Cache](/docs/CS/Framework/Spring/Cache.md)
- [Spring Boot 枢纽页](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Boot Actuator](/docs/CS/Framework/Spring_Boot/actuator.md)
- [Spring AOP](/docs/CS/Framework/Spring/AOP.md)
- [Caffeine Integration](/docs/CS/SE/Caffeine/Integration.md)

## References

1. [Spring Boot Reference：Caching](https://docs.spring.io/spring-boot/reference/io/caching.html)
2. [Spring Boot API：CacheAutoConfiguration](https://docs.spring.io/spring-boot/4.2/api/java/org/springframework/boot/cache/autoconfigure/CacheAutoConfiguration.html)
3. [Spring Framework Reference：Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)