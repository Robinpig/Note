## Introduction

Spring Session 解决的是分布式 / 集群部署下的**会话共享**问题，并把 session 管理从 Servlet 容器（Tomcat、Jetty 的内存 `HttpSession`）中解耦出来：
"Spring Session makes it trivial to support clustered sessions without being tied to an application container specific solution."

在单体、单实例时代，`HttpSession` 由 Web 容器保存在本地内存里即可。一旦一个服务横向扩成多个实例、由负载均衡器分发请求，就必须解决“下一次请求落到另一台机器时还能不能读到同一份 session”的问题。

> [!NOTE]
> 当前生态基线为 Boot 4.2.1 托管的 Spring Session **4.2.0**（2026-12-25 按 4.2.0 sources 复核：`SessionRepositoryFilter` 的包装与 `commitSession`、`HttpSessionIdResolver` 默认 `SESSION` cookie、`AbstractRedisHttpSessionConfiguration` 的 `springSessionDefaultRedisSerializer` 限定符、`FlushMode.ON_SAVE` / `SaveMode.ON_SET_ATTRIBUTE` 默认值、Redis namespace `spring:session`、分钟桶过期与 `SpringSessionBackedSessionRegistry` 均与正文一致）。

<div style="text-align: center;">

![Spring Session Filter + Request Wrapper 与集群会话存储](img/session-cluster-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Session 集群会话模型：上方是 SessionRepositoryFilter 包装请求、SessionRepository 持久化的链路，中部是 Redis / JDBC / 其他 Store 的取舍与并发控制，下方是 SecurityContext 随会话共享的边界与常见坑。</p>

## Cluster Session Strategies

业界常见三种集群会话方案：

| 方案 | 做法 | 缺点 |
| ---- | ---- | ---- |
| Sticky Session（会话保持） | 负载均衡器按 JSESSIONID / cookie 把同一用户始终路由到同一实例 | 实例宕机会话即丢；负载不均；扩缩容/迁移不友好 |
| Session Replication（会话复制） | 容器之间互相同步 session（如 Tomcat cluster） | 网络与内存开销随实例数平方级增长，规模一大不可行 |
| Centralized Session（集中式存储） | session 统一存到 Redis / JDBC / Hazelcast 等外部存储，所有实例共享 | 多一次外部存储访问；这正是 Spring Session 的方案 |

集中式存储兼顾了水平扩展与可靠性，是微服务主流做法。

## Principle: Filter + Request Wrapper

Spring Session 的核心机制是 Servlet 规范里的 **Filter 拦截 + 请求包装（装饰器模式）**：

1. `DelegatingFilterProxy`（bean 名 `springSessionRepositoryFilter`）拦截所有请求，顺序足够靠前以保证先于业务读写 session 执行。
2. 它把原始 `HttpServletRequest` 包装成 `SessionRepositoryRequestWrapper`，把响应包装成 `SessionRepositoryResponseWrapper`。
3. 包装类重写了 `getSession()`：返回的不是容器的 `HttpSession`，而是 Spring Session 自己的 `HttpSessionAdapter`，背后由 `SessionRepository` 从 Redis 等存储读写。

于是业务代码照常调用 `request.getSession()`，完全无感知，但 session 的存取已经"偷梁换柱"地交给了 Spring 和外部存储，与具体 Web 容器无关。

响应时用 `HttpSessionIdResolver` 把 session id 写回客户端，默认实现是 cookie（名为 `SESSION`）。

### Request Lifecycle: Resolve, Wrap, Commit

把 `SessionRepositoryFilter` 放进 4.2.0 的源码里看，它继承 `OncePerRequestFilter`，`@Order` 值是 `DEFAULT_ORDER = Integer.MIN_VALUE + 50`，比大多数业务 Filter 都靠前，确保后面的业务代码不会越过 Spring Session 直接拿到容器原生 `HttpSession`。一次请求的骨架只有三步：

```java
// SessionRepositoryFilter#doFilterInternal（4.2.0）
request.setAttribute(SESSION_REPOSITORY_ATTR, this.sessionRepository);
SessionRepositoryRequestWrapper wrappedRequest = new SessionRepositoryRequestWrapper(request, response);
SessionRepositoryResponseWrapper wrappedResponse = new SessionRepositoryResponseWrapper(wrappedRequest, response);
try {
    filterChain.doFilter(wrappedRequest, wrappedResponse);
}
finally {
    wrappedRequest.commitSession();
}
```

1. **解析 session id**：`getSession()` 先看请求属性里是否已经缓存了当前 `HttpSessionWrapper`；没有则调用 `HttpSessionIdResolver.resolveSessionIds(request)` 拿到候选 id 列表（Header/多 Cookie 方案可能返回多个），再逐个 `sessionRepository.findById(id)`。命中后更新 `lastAccessedTime`、调用 `markNotNew()` 并包装成 `HttpSessionWrapper`（父类是 `HttpSessionAdapter<S>`）；未命中则缓存“无效 id”结果，`create=false` 返回 `null`。
2. **创建 session**：`getSession(true)` 且没有找到现有会话时，调用 `sessionRepository.createSession()` 生成新 `Session` 并设置 `lastAccessedTime`。如果使用 `CookieHttpSessionIdResolver` 而响应已经 committed，会直接抛 `IllegalStateException("Cannot create a session after the response has been committed")`。
3. **提交写回**：`SessionRepositoryResponseWrapper` 继承 `OnCommittedResponseWrapper`，在响应真正提交（write/flush）之前先调用 `request.commitSession()`；`finally` 里再兜底调用一次，所以无论是正常返回、异常退出还是响应先提交，session 都能在请求结束前落库。内部 include 分发由 `SessionCommittingRequestDispatcher` 在 include 前提交，防止被包含的 Servlet 修改未保存。

`commitSession()` 的逻辑对应三类结果：

- 当前请求有 `HttpSessionWrapper`：`sessionRepository.save(session)`；如果请求带来的 session id 无效或发生变化（例如登录后防会话固定攻击轮换 id），再通过 `httpSessionIdResolver.setSessionId(request, response, sessionId)` 把新 id 写回客户端。默认 `CookieHttpSessionIdResolver` 写出的 cookie 名是 `SESSION`，不是容器默认的 `JSESSIONID`；
- 当前请求没有 session 且之前调用过 `invalidate()`：调用 `expireSession(request, response)` 通知客户端清除 cookie / 请求头；
- 当前请求既没有 session 也没有 invalidate：什么都不保存，不会无端创建会话。

<div style="text-align: center;">

![Spring Session 请求生命周期与集群并发控制](img/session-request-lifecycle.svg)

</div>

<p style="text-align: center;">图 2. Spring Session 请求生命周期与集群并发控制：上半部是 Filter 包装与 commitSession 的提交时机，中部是 getSession 解析候选 ID 与创建分支，下半部是 SpringSessionBackedSessionRegistry 如何借助 principal 索引跨实例统计会话。</p>

### Write-Back Timing: flushMode and saveMode

两个容易混淆的配置，管的是"什么时候把 session 写回存储"：

| 配置 | 取值 | 含义 |
| ---- | ---- | ---- |
| `flushMode` | `ON_SAVE`（默认） | 请求结束前才一次性写回。中途改了 session 不写 |
| | `IMMEDIATE` | 每次 `setAttribute` 立即写回。可靠但写放大明显 |
| `saveMode` | `ON_SET_ATTRIBUTE`（默认） | 属性发生变化才写 |
| | `ON_GET_ATTRIBUTE` | 连读取都触发写——用于需要刷新过期时间的场景（如登录后要看活跃度） |
| | `ALWAYS` | 无条件写 |

> [!WARNING]
> 典型的静默 Bug 是**分布式下 session 属性更新丢失**：两个请求并发修改同一 session，默认的 `ON_SAVE` 让后完成的那次整体覆盖前者。这类问题不会报错，只会表现为"偶发的登录态/购物车内容回滚"。session 一旦承担写状态，就要按共享可变状态来审视，必要时换成把状态放到 DB / Redis 自己维护的数据结构里。

### Carrier of Session ID Transmission

默认用 cookie（`CookieHttpSessionIdResolver`）。移动端 / 前后端分离场景常用 Header：

```java
@Bean
HttpSessionIdResolver httpSessionIdResolver() {
    return HeaderHttpSessionIdResolver.xAuthToken();  // 头名 X-Auth-Token
}
```

同理也支持自定义 cookie 名、SameSite、domain。注意改成 Header 之后，**浏览器不再自动携带**，所有客户端代码必须显式带上这个头。

## Storage

Spring Session 按底层存储提供不同模块，Boot 下由 `spring.session.store-type` 选择：

| store-type | 模块 | 说明 |
| ---- | ---- | ---- |
| `redis` | `spring-session-data-redis` | 最常用。`RedisIndexedSessionRepository`（支持按 principal 查询该用户的所有 session）或轻量的 `RedisSessionRepository` |
| `jdbc` | `spring-session-jdbc` | 表 `SPRING_SESSION` / `SPRING_SESSION_ATTRIBUTES`，适合已有关系库、不想多引入 Redis 的系统 |
| `hazelcast` | `spring-session-hazelcast` | 内存网格，本地进程性访问快 |
| `mongodb` | `spring-session-data-mongodb` | 文档型存储 |
| `none` | — | 关闭 Spring Session，退回容器原生 session |

```yaml
spring:
  session:
    store-type: redis
    timeout: 30m
    redis:
      flush-mode: on_save
      save-mode: on_set_attribute
      namespace: spring:session       # Redis key 前缀
  data:
    redis:
      host: localhost
      port: 6379
```

> [!NOTE]
> `RedisIndexedSessionRepository` 额外实现 `FindByIndexNameSessionRepository` 与 `MessageListener`：依赖 Redis **keyspace notification** 捕获 `expired` / `del` 事件来触发 `SessionDestroyedEvent`，进而清理 principal 索引、关闭关联 WebSocket、通知 `@EventListener` 等。Redis 侧若禁用 keyspace notification（`notify-keyspace-events` 未包含 `Kx`/`Eg` 等），**session 数据本身仍会按 TTL 过期，但过期/删除事件不会触发、principal 索引可能残留**；而 `RedisSessionRepository`（非索引版）本身就不发布 session 事件。

### Redis Session Structure Notes

Spring Session 4.2.0 的 Redis 存储有两层 key（以默认 namespace `spring:session` 为例）：

- **session 主数据**：`spring:session:sessions:<id>` 是 hash，字段包含 `creationTime`、`maxInactiveInterval`、`lastAccessedTime` 以及 `sessionAttr:<name>`；`SaveMode.ON_SET_ATTRIBUTE` 下只写变更属性（delta），不是每次整份覆盖；
- **过期与事件**：`RedisIndexedSessionRepository` 为每个 session 维护 `spring:session:sessions:expires:<id>` 空值 key，TTL 等于 `maxInactiveInterval`；Redis 对 expires key 的过期/删除事件会触发 `SessionDestroyedEvent`。主 session key 的 TTL 比实际过期时间多 5 分钟，保证过期事件处理时原数据仍可读取；
- **分钟桶兜底**：Servlet 版 `RedisIndexedSessionRepository` 默认用 `MinuteBasedRedisSessionExpirationStore`，把 session 到期时间向上取整到分钟，写入 `spring:session:expirations:<epochMinute>` 这个 Set（成员形如 `expires:<sessionId>`），并由后台任务按分钟访问对应 `expires` key，触发 Redis 惰性删除与过期事件；Reactive 版则使用 `SortedSetReactiveRedisSessionExpirationStore`；
- **principal 索引**：`RedisIndexedSessionRepository` 维护 `spring:session:index:<PRINCIPAL_NAME_INDEX_NAME>:<principalName>` 集合，供 `findByPrincipalName` 与集群并发会话控制使用；`RedisSessionRepository` 不维护这个索引，也不支持 `findByPrincipalName`；
- session id 由 `SessionIdGenerator` 生成（默认 UUID，写入 Cookie 时经过 Base64/编码），写到 cookie 时要注意网关/中间件对长度的限制。

### Serialization Selection

默认 **JDK 序列化**：同版本应用集群可用，但跨语言读不了、类名或字段变更会导致反序列化失败、且二进制不可读难以排障。

推荐换成 JSON，只需注册一个**名字必须叫 `springSessionDefaultRedisSerializer`** 的 Bean（这个名字是框架约定的查找键，改名无效）：

```java
@Bean
RedisSerializer<Object> springSessionDefaultRedisSerializer() {
    return RedisSerializer.json();   // Jackson + 开启默认类型信息
}
```

> [!WARNING]
> **Jackson 3 迁移要点**：Boot 4 一代默认用 Jackson 3（`tools.jackson`），Spring Data Redis 4.0 起已把带 "2" 的序列化器标为废弃（`@Deprecated(since="4.0", forRemoval=true)`），对应关系为 `GenericJackson2JsonRedisSerializer` → **`GenericJacksonJsonRedisSerializer`**、`Jackson2JsonRedisSerializer` → **`JacksonJsonRedisSerializer`**。
>
> 换的时候要留意两点：一是 **JSON 反序列化需要类型信息**，默认类型信息未开启时会把对象还原成 `LinkedHashMap`，取字段时抛 `ClassCastException`；二是已有 Redis 里的存量会话是按旧格式写的，**灰度期必须兼容读写，否则升级瞬间所有在线用户被踢下线**。稳妥做法是先用新的 namespace 双写一段时间，或直接接受一次全量登出。

## Spring Session and Security

Spring Security 默认基于 `HttpSession` 保存 `SecurityContext`，接入 Spring Session 后登录态也随之集中化，天然支持集群下的登录共享。

### Session Creation Strategy

```java
http.sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```

四个取值：`ALWAYS` / `IF_REQUIRED`（默认，需要时才建）/ `NEVER`（不主动建，有则用）/ `STATELESS`（既不建也不用，会跳过 `HttpSessionSecurityContextRepository` 等会话相关 filter）。

注意这套策略**只约束 Spring Security 自己**，不约束业务代码——应用照样可以 `getSession()` 创建会话。`STATELESS` 配 JWT/OAuth2 时常见，此时 Spring Session 基本无用武之地。

### Concurrent Session Control

限制同一账号同时在线的会话数：

```java
http.sessionManagement(session -> session
        .sessionConcurrency(concurrency -> concurrency
                .maximumSessions(1)
                .maxSessionsPreventsLogin(true)     // 达到上限时拒绝新登录（默认 false：踢掉旧的）
                .expiredUrl("/login?expired")));
```

要点：

- 必须注册 `HttpSessionEventPublisher`，否则 session 销毁时 `SessionRegistry` 收不到通知，计数只增不减——表现为"用着用着就登不上去了，且重启前无法恢复"。
- 默认的 `SessionRegistryImpl` 是**内存实现**。集群下每个实例各存一份计数，`maximumSessions(1)` 在 N 个实例上实际允许 N 个会话。要真正跨实例生效，必须换成 `SpringSessionBackedSessionRegistry` 这类基于 Spring Session 的存储实现。
- `maxSessionsPreventsLogin` 为 false（默认）时新登录会踢掉旧会话，旧会话的用户下次请求被导向 `expiredUrl`。

集群场景的接法如下（Spring Session 4.2.0 的 `SpringSessionBackedSessionRegistry` 构造参数是 `FindByIndexNameSessionRepository<S>`）：

```java
@Bean
public SpringSessionBackedSessionRegistry<?> sessionRegistry(
        RedisIndexedSessionRepository sessionRepository) {   // 必须实现 FindByIndexNameSessionRepository
    return new SpringSessionBackedSessionRegistry<>(sessionRepository);
}
```

它的行为有两点边界需要注意：`getAllSessions(principal, includeExpiredSessions)` 走 `findByPrincipalName` 查询，principal 名称按 `SessionAuthentication` 规则与 `Authentication.getName()` 对齐；`getAllPrincipals()` 不受支持（调用会抛异常），因为 Spring Session 没有“列举所有 principal”的索引。因此这里必须用索引仓库——`RedisIndexedSessionRepository` 或 JDBC 索引实现，不能换成非索引的 `RedisSessionRepository`；响应式栈对应的是 `SpringSessionBackedReactiveSessionRegistry`。

另外要分清两层职责：`SessionRegistry` 只负责认证时统计“同一 principal 已有多少会话”，超过 `maximumSessions` 后按策略让旧会话过期；session 的存储、过期和跨实例清理仍由 Spring Session 的 `SessionRepository` 负责。

> [!NOTE]
> Security 6.5 起提供了函数式重载 `maximumSessions(SessionLimit)`，可以按 authentication 动态返回上限（例如管理员不限、普通用户限 1），替代过去只能写死整数的做法。

### WebSocket Association

Spring Session 还能把 HTTP session 与 WebSocket 会话关联起来，让长连接复用同一份登录态。做法是让 `WebSocketHandshakeInterceptor` 在握手阶段从 HTTP session 取出认证信息，效果是 STOMP 的 `@MessageMapping` 方法里能拿到同一个 Principal。

这里有个容易忽略的安全点：WebSocket **握手走 HTTP**，因此能用 cookie 带 session；一旦握手完成进入消息阶段，就不再依赖 cookie，所以**鉴权必须在握手时做完**，事后没有补票机会。详见 [WebSocket 与 STOMP](/docs/CS/Framework/Spring/WebSocket.md)。

## Changes in 4.2

Spring Session 4.2.0 是 Boot 4.2 / Framework 7.1 的配套版本，运行时 API 相对 4.1 没有破坏性变化：

- 依赖升级到 Spring Framework 7.1.1、Spring Data 2026.1.1、Spring Security 7.2.1 一代；Jackson 3 序列化器命名沿用 `*Json*`（`GenericJacksonJsonRedisSerializer` / `JacksonJsonRedisSerializer`）。
- 构建侧接入 Spring Security Settings Plugin 与 Security Maven Plugin，统一发布与依赖管理元数据。
- `RedisSessionRepository` / `RedisIndexedSessionRepository`、WebFlux 的 `ReactiveRedisSessionRepository` / `ReactiveRedisIndexedSessionRepository` 四套实现都在；响应式栈用 `WebSession`，Servlet 栈用 `HttpSession`，网络层无关。
- 过期清理实现分两套：Servlet 端 `RedisIndexedSessionRepository` 默认使用内部类 `MinuteBasedRedisSessionExpirationStore`（分钟桶 Set），另有可替换的 `SortedSetRedisSessionExpirationStore`；Reactive 端 `ReactiveRedisIndexedSessionRepository` 使用 `SortedSetReactiveRedisSessionExpirationStore`（ZSet）。排查“session 已过期但事件/索引清理滞后”时，要按这层结构分别查 `expirations:*` 的 Set 或 ZSet。

> [!NOTE]
> 4.2 的 Redis 存储仍依赖 `spring-session-data-redis` 的序列化器约定：自定义序列化器 Bean 名为 `springSessionDefaultRedisSerializer`，不是随便一个 `RedisSerializer` Bean 就能生效（源码用 `@Qualifier("springSessionDefaultRedisSerializer")` 注入）。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring Security](/docs/CS/Framework/Spring/Security.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Cache](/docs/CS/Framework/Spring/Cache.md)

## References

1. [Spring Session Reference](https://docs.spring.io/spring-session/reference/)
2. [Spring Session - Redis](https://docs.spring.io/spring-session/reference/guides/boot-redis.html)


