# Dubbo Extensions: Validation and Cache Filters

## Introduction

`dubbo-filter-validation` 与 `dubbo-filter-cache` 是两个可选插件：都是 `Filter` SPI 的扩展，都只在「方法级或服务级配置了对应键」时才生效，不配就是空转。
它们常被当成「框架默认行为」，实际都是需要显式开启的过滤器。

<div style="text-align: center;">

![两个可选过滤器的位置](./img/dubbo-extension-filters.svg)

</div>

<p style="text-align: center;">图 1. 缓存在外层、校验在内层；校验按类路径在两个注解家族间自动选。</p>

## Source Baseline

| 模块 | 内容 |
| :--- | :--- |
| `dubbo-filter-validation` | `ValidationFilter` + `Validation` SPI（4 个扩展名）+ `JValidator` / `JValidatorNew` |
| `dubbo-filter-cache` | `CacheFilter` + `CacheFactory` SPI（5 个扩展名）+ 5 个 Cache 实现 |

两个模块都只贡献扩展，不改主流程：过滤器由 `ProtocolFilterWrapper` 统一装配，校验与缓存只是链上的两个节点。

## Order: Cache Outside, Validation Inside

`@Activate(order)` 决定链上位置，数值小的在外层：

| 过滤器 | `@Activate` | 位置 |
| :--- | :--- | :--- |
| `CacheFilter` | `group = {CONSUMER, PROVIDER}`、`value = CACHE_KEY`，未写 `order` | 外层（默认 order 0） |
| `ValidationFilter` | `group = {CONSUMER, PROVIDER}`、`value = VALIDATION_KEY`、`order = 10000` | 内层 |

两个 `value` 都是「条件激活」：连接 URL 上没有这个键，扩展根本不会被装配进来。`value = CACHE_KEY` 意味着 `cache` 键存在时才激活，`validation` 同理。

顺序的实际后果：**缓存命中时校验不会执行**。排障时若发现「明明参数非法却返回了结果」，先看是不是缓存命中了。

## Validation: One Filter, Two Annotation Families

校验的入口只有一行判断：

```java
public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
    if (needValidate(invoker.getUrl(), invocation.getMethodName())) {
        try {
            Validator validator = validation.getValidator(invoker.getUrl());
            if (validator != null) {
                validator.validate(
                        invocation.getMethodName(), invocation.getParameterTypes(), invocation.getArguments());
            }
        } catch (RpcException e) {
            throw e;
        } catch (Throwable t) {
            return AsyncRpcResult.newDefaultAsyncResult(t, invocation);
        }
    }
    return invoker.invoke(invocation);
}
```

`needValidate` 里有三个条件，缺一不可：

```java
private boolean needValidate(URL url, String methodName) {
    return validation != null
            && !methodName.startsWith("$")
            && ConfigUtils.isNotEmpty(url.getMethodParameter(methodName, VALIDATION_KEY))
            && !"false".equalsIgnoreCase(url.getParameter(VALIDATION_KEY));
}
```

三个条件分别是：注入的 `Validation` 不为空、方法名不以 `$` 开头（排除代理生成的桥方法）、方法级 `validation` 键非空且整体配置不是 `false`。最后一条让 `validation=false` 能一键关掉整个服务。

### Four SPI Names, Two Implementations

`Validation` 的 SPI 文件在两个版本之外还有两个别名：

```properties
```properties
jvalidation=org.apache.dubbo.validation.support.jvalidation.AdapterValidation
jvalidationNew=org.apache.dubbo.validation.support.jvalidation.AdapterValidation
jvalidation-javax=org.apache.dubbo.validation.support.jvalidation.JValidation
jvalidation-jakarta=org.apache.dubbo.validation.support.jvalidation.JValidationNew
```

```

`jvalidation` 与 `jvalidationNew` 都指向 `AdapterValidation`，它在运行期按类路径挑一个能用的实现：

```java
protected Validator createValidator(URL url) {
    List<Class<? extends Validator>> validatorList = Arrays.asList(JValidator.class, JValidatorNew.class);
    for (Class<? extends Validator> instance : validatorList) {
        try {
            Validator validator = instance.getConstructor(URL.class).newInstance(url);
            if (validator.isSupport()) {
                return validator;
            }
        } catch (Throwable ignore) {
        }
    }
    throw new IllegalArgumentException(
            "Failed to load jakarta.validation.Validation or javax.validation.Validation from env. "
                    + "Please import at least one validator");
}
```

`isSupport()` 是「这个注解包在不在类路径上」的探测。因此同一份配置在 javax 与 jakarta 环境里都能跑，不需要改配置。

### Why JValidatorNew Copies the Interface

`JValidatorNew` 里有一段容易被忽略的机制：它用 Javassist 重新生成一份带注解的接口类。原因是 Dubbo 的代理对象实现了接口，但校验器读注解时要能与参数类型对上；直接拿原接口在部分场景下拿不到可用的注解元数据，于是复制一份「注解齐全」的接口来做校验。

校验本身的判定过程：

```java
public void validate(String methodName, Class<?>[] parameterTypes, Object[] arguments) throws Exception {
    List<Class<?>> groups = new ArrayList<>();
    Class<?> methodClass = methodClass(methodName);
    if (methodClass != null) {
        groups.add(methodClass);
    }

    Method method = clazz.getMethod(methodName, parameterTypes);
    Class<?>[] methodClasses;
    if (method.isAnnotationPresent(MethodValidated.class)) {
        methodClasses = method.getAnnotation(MethodValidated.class).value();
        groups.addAll(Arrays.asList(methodClasses));
    }
    // add into default group
    groups.add(0, Default.class);
    groups.add(1, clazz);

    // convert list to array
    Class<?>[] classGroups = groups.toArray(new Class[0]);

    Set<ConstraintViolation<?>> violations = new HashSet<>();
    Object parameterBean = getMethodParameterBean(clazz, method, arguments);
    if (parameterBean != null) {
        violations.addAll(validator.validate(parameterBean, classGroups));
    }

    for (Object arg : arguments) {
        validate(violations, arg, classGroups);
    }

    if (!violations.isEmpty()) {
        logger.info("Failed to validate service: " + clazz.getName() + ", method: " + methodName + ", cause: "
                + violations);
        throw new ConstraintViolationException(
                "Failed to validate service: " + clazz.getName() + ", method: " + methodName + ", cause: "
                        + violations,
                violations);
    }
}
```

三点值得记住：

1. **分组顺序**：`Default.class` 与接口本身一定在 `groups` 里，`MethodValidated` 声明的分组再追加。
2. **参数 Bean 与逐参校验并存**：方法参数会先拼成一个 Bean 交给校验器，再逐个参数单独校验。
3. **失败抛 `ConstraintViolationException`**，被 `ValidationFilter` 捕获后转成 `AsyncRpcResult` 里的异常返回，不是直接 `throw` 到调用方。

## Cache: Five Implementations and One Key Rule

`CacheFilter` 的判定同样很短：

```java
public Result invoke(Invoker<?> invoker, Invocation invocation) throws RpcException {
    if (cacheFactory == null
            || ConfigUtils.isEmpty(invoker.getUrl().getMethodParameter(invocation.getMethodName(), CACHE_KEY))) {
        return invoker.invoke(invocation);
    }
    Cache cache = cacheFactory.getCache(invoker.getUrl(), invocation);
    if (cache == null) {
        return invoker.invoke(invocation);
    }
    String key = StringUtils.toArgumentString(invocation.getArguments());
    Object value = cache.get(key);
    return (value != null)
            ? onCacheValuePresent(invocation, value)
            : onCacheValueNotPresent(invoker, invocation, cache, key);
}
```

命中与未命中分两条路：

- **命中**：把缓存值包成 `AsyncRpcResult` 直接返回，不再发远程调用。
- **未命中**：先 `invoker.invoke`，**结果有异常就不写缓存**；正常才 `cache.put(key, new ValueWrapper(value))`。

`ValueWrapper` 存在的意义是区分「缓存里存的是 `null`」和「没有缓存」——`ConcurrentHashMap` 风格的存储不允许 `null` 值。

### CacheFactory: One Instance per Service + Method

`CacheFactory` 五个实现，`AbstractCacheFactory` 统一负责实例管理：

```java
public Cache getCache(URL url, Invocation invocation) {
    url = url.addParameter(METHOD_KEY, invocation.getMethodName());
    String key = url.getServiceKey() + invocation.getMethodName();
    Cache cache = caches.get(key);

    // get from cache first.
    if (null != cache) {
        return cache;
    }

    synchronized (MONITOR) {
        // double check.
        cache = caches.get(key);
        if (null != cache) {
            return cache;
        }

        cache = createCache(url);
        caches.put(key, cache);
    }

    return cache;
}
```

- **键是 `serviceKey + methodName`**：`serviceKey` 由 group / interface / version 组成，不含 host、port 与参数，所以同一服务在同一进程里只有一份缓存。
- **双重检查 + 同步块**：`caches` 是 `ConcurrentHashMap`，`MONITOR` 只用于首次创建，避免重复构造缓存实例。

| 实现 | 存储 | 关键参数 |
| :--- | :--- | :--- |
| `lru` | `LRU2Cache` | `cache.size`，默认 1000 |
| `lfu` | 频次淘汰 | `cache.size`（默认 1000）、`cache.evictionFactor`（默认 0.75） |
| `expiring` | 带过期时间 | `cache.seconds`（默认 180 秒）、`cache.interval`（默认 4 秒清扫间隔） |
| `threadlocal` | 线程本地 | 无上限，随线程存活 |
| `jcache` | 外部缓存（JSR-107） | `jcache` 指定 provider、`cache.write.expire` 写超时（默认 60 秒） |

`threadlocal` 是最容易误用的一个：它在消费端意味着「同一线程的重复调用命中」，线程池复用会让不同请求看到彼此的缓存结果，只适合幂等且与线程上下文强相关的场景。

## Where They Stop

- **不做分布式缓存**：五个实现都是进程内或外接 JSR-107，Dubbo 不提供跨节点缓存一致性。
- **不做参数级缓存键**：键是 `serviceKey + methodName`，方法参数只用于缓存内部的 `StringUtils.toArgumentString` 生成的 entry key。
- **不替代幂等设计**：缓存是读取优化，写方法与有副作用的方法不该开缓存。

## Pitfall List

| 常见说法 | 3.3.6 的真实情况 | 后果 |
| :--- | :--- | :--- |
| 「`validation` 默认开启」 | 必须方法级或服务级配 `validation` 键才会装配过滤器 | 以为有校验，其实没生效 |
| 「`jvalidation` 只支持 javax」 | `jvalidation` / `jvalidationNew` 都走 `AdapterValidation`，按类路径自动选 | 配错版本名，落到不存在的扩展 |
| 「缓存命中也会走校验」 | `CacheFilter` 在外层，命中直接返回 | 误判校验失效 |
| 「缓存会缓存异常结果」 | 有异常时不写缓存 | 误以为失败会被缓存住 |
| 「`cache` 的键含参数」 | 实例键是 `serviceKey + methodName`，参数只进 entry key | 想在实例级区分参数，做不到 |
| 「`threadlocal` 适合所有场景」 | 线程池复用会串请求 | 拿到别的请求的缓存值 |

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Filter](/docs/CS/Framework/Dubbo/Filter.md)
- [Provider](/docs/CS/Framework/Dubbo/Provider.md)
- [Consumer](/docs/CS/Framework/Dubbo/Consumer.md)
- [Invocation](/docs/CS/Framework/Dubbo/Invocation.md)
- [Governance](/docs/CS/Framework/Dubbo/Governance.md)

## References

1. [Apache Dubbo 3 官方文档](https://cn.dubbo.apache.org/zh-cn/overview/what/)
2. [dubbo-filter-validation 源码](https://github.com/apache/dubbo/tree/3.3/dubbo-plugin/dubbo-filter-validation)
3. [dubbo-filter-cache 源码](https://github.com/apache/dubbo/tree/3.3/dubbo-plugin/dubbo-filter-cache)

