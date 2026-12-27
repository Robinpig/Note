## Introduction

Spring Security 的响应式安全栈（WebFlux / `ServerHttpSecurity`）与 Servlet 栈共享认证、授权模型，但执行载体完全不同：请求上下文是 `ServerWebExchange`，安全上下文存在 Reactor `Context` 而不是 `ThreadLocal`，过滤器是 `WebFilter` 而不是 `Filter`，异步结果用 `Mono` / `Flux` 表达。

本页从装配入口讲到 `WebFilterChainProxy`、上下文传播、授权与方法安全，最后列出与 Servlet 栈的差异清单。

> [!NOTE]
> **基线：Spring Security 7.2.1**（2026-12-25 核对）。本页源码片段均摘自 `spring-security-config` / `spring-security-web` 7.2.1。

## Entry Annotations

```java
@Configuration
@EnableWebFluxSecurity
public class SecurityConfig { ... }
```

- `@EnableWebFluxSecurity` 位于 `org.springframework.security.config.annotation.web.reactive`，导入 `ServerHttpSecurityConfiguration` 与 `WebFluxSecurityConfiguration`；后者收集所有 `SecurityWebFilterChain` Bean，装配成 `WebFilterChainProxy`。
- 方法安全用 `@EnableReactiveMethodSecurity`（`org.springframework.security.config.annotation.method.configuration`），默认 `useAuthorizationManager = true`、`proxyTargetClass = false`；7.x 仍保留旧的 `useAuthorizationManager = false` 开关做兼容，新代码不要依赖。
- 与 Servlet 不同，响应式没有“必须声明 `SecurityFilterChain` 才退让”的 Boot 默认链逻辑；WebFlux 应用引入 starter 后若未声明任何 `SecurityWebFilterChain`，由 `WebFluxSecurityConfiguration` 的默认链提供兜底保护（全部请求需要认证）。

## ServerHttpSecurity and the Filter Chain

`ServerHttpSecurityConfiguration` 为每个 `SecurityWebFilterChain` 创建原型 `ServerHttpSecurity`，预装三个 Configurer：

```java
ServerHttpSecurity httpSecurity() {
    ContextAwareServerHttpSecurity http = new ContextAwareServerHttpSecurity();
    return http.authenticationManager(authenticationManager())
        .headers(withDefaults())
        .logout(withDefaults());
}
```

与 Servlet 的 `HttpSecurityConfiguration` 对比，有几项默认值不同：

| 配置 | Servlet `HttpSecurity` | Reactive `ServerHttpSecurity` |
| :-- | :-- | :-- |
| CSRF | 默认启用，`HttpSessionCsrfTokenRepository` | 字段默认初始化 `new CsrfSpec()`，即默认启用，`WebSessionServerCsrfTokenRepository` |
| SecurityContext 仓库 | `DelegatingSecurityContextRepository`（RequestAttribute + HttpSession） | `WebSessionServerSecurityContextRepository`；HTTP Basic 单独用 `NoOpServerSecurityContextRepository` |
| 默认 Form 登录 | 不自动启用，只有 `DefaultLoginPageConfigurer` | 不自动启用 |
| 默认退出 | `logout(withDefaults())` | `logout(withDefaults())` |

一个典型的响应式安全链：

```java
@Bean
SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
    return http
        .csrf(ServerHttpSecurity.CsrfSpec::disable)
        .httpBasic(ServerHttpSecurity.HttpBasicSpec::disable)
        .formLogin(ServerHttpSecurity.FormLoginSpec::disable)
        .authorizeExchange(exchange -> exchange
            .pathMatchers("/actuator/health").permitAll()
            .pathMatchers("/api/orders/**").hasAuthority("SCOPE_order:write")
            .anyExchange().authenticated())
        .oauth2ResourceServer(resourceServer -> resourceServer.jwt(Customizer.withDefaults()))
        .build();
}
```

这里关闭 CSRF 与表单登录的原因是它作为纯 Bearer Token 资源服务器使用：不依赖 Cookie 会话，使用 `WebSessionServerSecurityContextRepository` 的 `WebSession` 也不会写入上下文。如果同一应用既服务浏览器页面又服务 API，不要一刀切禁用 CSRF，而应按路径或独立 `SecurityWebFilterChain` 分别配置。

## WebFilterChainProxy

`WebFilterChainProxy` 是响应式版的 `FilterChainProxy`，既是 `WebFilter` 又持有一组 `SecurityWebFilterChain`：

```java
private final List<SecurityWebFilterChain> filters;

private WebFilterChainDecorator filterChainDecorator = new DefaultWebFilterChainDecorator();

private ServerWebExchangeFirewall firewall = new StrictServerWebExchangeFirewall();

private ServerExchangeRejectedHandler exchangeRejectedHandler = new HttpStatusExchangeRejectedHandler();

@Override
public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
    return this.firewall.getFirewalledExchange(exchange)
        .flatMap((firewalledExchange) -> filterFirewalledExchange(firewalledExchange, chain))
        .onErrorResume(ServerExchangeRejectedException.class,
                (rejected) -> this.exchangeRejectedHandler.handle(exchange, rejected).then(Mono.empty()));
}

private Mono<Void> filterFirewalledExchange(ServerWebExchange firewalledExchange, WebFilterChain chain) {
    return Flux.fromIterable(this.filters)
        .filterWhen((securityWebFilterChain) -> securityWebFilterChain.matches(firewalledExchange))
        .next()
        .switchIfEmpty(Mono
            .defer(() -> this.filterChainDecorator.decorate(chain).filter(firewalledExchange).then(Mono.empty())))
        .flatMap((securityWebFilterChain) -> securityWebFilterChain.getWebFilters().collectList())
        .map((filters) -> this.filterChainDecorator.decorate(chain, filters))
        .flatMap((securedChain) -> securedChain.filter(firewalledExchange));
}
```

读法与 Servlet 版一一对应：

- **防火墙**：默认 `StrictServerWebExchangeFirewall`，拒绝路径穿越、编码斜杠等非法请求；7.2 起它不再把非规范大小写的 HTTP 方法当成不同值（底层使用 Framework 规范化后的 `HttpMethod`）。拒绝时默认 `HttpStatusExchangeRejectedHandler` 返回 400。
- **选链**：按 `filters` 声明顺序用 `filterWhen(chain.matches(exchange))` 找到第一条匹配链并 `next()`；`switchIfEmpty` 表示无链匹配时用空过滤器链放行（与 Servlet 的“无匹配直接 `chain.doFilter`”一致）。
- **组装**：`decorate(chain, filters)` 把安全过滤器按序包在原始 `WebFilterChain` 外层；与 `FilterChainProxy` 的 `filterChainDecorator` 是同一个设计意图，但响应式没有 `FilterChain` 的 `finally` 块，清理依赖 Reactor 的 `contextWrite` 作用域自然结束。

过滤器顺序由 `SecurityWebFiltersOrder` 枚举定义（`ordinal * 100`），主要顺序：`HTTP_HEADERS_WRITER` → `HTTPS_REDIRECT` → `CORS` → `CSRF` → `REACTOR_CONTEXT` → `HTTP_BASIC` → `FORM_LOGIN` → `AUTHENTICATION` → `ANONYMOUS_AUTHENTICATION` → `OAUTH2_AUTHORIZATION_CODE` → `ONE_TIME_TOKEN` → `SECURITY_CONTEXT_SERVER_WEB_EXCHANGE` → `SERVER_REQUEST_CACHE` → `LOGOUT` → `EXCEPTION_TRANSLATION` → `AUTHORIZATION`。注意响应式里 `EXCEPTION_TRANSLATION` 排在 `AUTHORIZATION` 之前：它通过 `onErrorResume` 包住下游异常，而不是像 Servlet 那样用 `try/catch` 包住整条 `filterChain.doFilter`。

## Authentication and Context Propagation

### How reactive authentication runs

`AuthenticationWebFilter` 是响应式认证的统一入口：

```java
public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
    return this.requiresAuthenticationMatcher.matches(exchange)
        .filter((matchResult) -> matchResult.isMatch())
        .flatMap((matchResult) -> this.authenticationConverter.convert(exchange))
        .switchIfEmpty(chain.filter(exchange).then(Mono.empty()))
        .flatMap((token) -> authenticate(exchange, chain, token))
        .onErrorResume(AuthenticationException.class, (ex) -> this.authenticationFailureHandler
            .onAuthenticationFailure(new WebFilterExchange(exchange, chain), ex));
}

private Mono<Void> authenticate(ServerWebExchange exchange, WebFilterChain chain, Authentication token) {
    return this.authenticationManagerResolver.resolve(exchange)
        .flatMap((authenticationManager) -> authenticationManager.authenticate(token))
        .switchIfEmpty(Mono
            .defer(() -> Mono.error(new IllegalStateException("No provider found for " + token.getClass()))))
        .flatMap(
                (authentication) -> onAuthenticationSuccess(authentication, new WebFilterExchange(exchange, chain)))
        .doOnError(AuthenticationException.class,
            (ex) -> logger.debug(LogMessage.format("Authentication failed: %s", ex.getMessage()), ex));
}
```

关键差异：

- **`ServerAuthenticationConverter`** 从 `ServerWebExchange` 提取凭证（默认 `ServerHttpBasicAuthenticationConverter`，OAuth2 资源服务器使用 `ServerBearerTokenAuthenticationConverter`），返回 `Mono<Authentication>`；空表示“不是本过滤器的请求”，直接放行到 `chain.filter(exchange)`。
- **`ReactiveAuthenticationManager`** 返回 `Mono<Authentication>`；`ReactiveAuthenticationManagerResolver` 支持按请求选择 manager（多租户签发者场景常用，见 [OAuth2 Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)）。
- **`ReactiveAuthenticationManager` 找不到 provider 时会抛 `IllegalStateException("No provider found for ...")`**，而不是 Servlet `ProviderManager` 的 `ProviderNotFoundException`；调用方拿到的是错误信号，而不是同步异常。

### SecurityContext in Reactor Context

响应式没有“当前线程”可挂，`SecurityContext` 存在 Reactor `Context` 中，通过 `ReactiveSecurityContextHolder` 读写：

```java
ReactiveSecurityContextHolder.getContext()
    .map(SecurityContext::getAuthentication)
    .flatMap(authentication -> orderRepository.findByOwner(authentication.getName()))
    .contextWrite(ReactiveSecurityContextHolder.withAuthentication(authentication));
```

- `AuthenticationWebFilter.onAuthenticationSuccess` 中：

```java
protected Mono<Void> onAuthenticationSuccess(Authentication authentication, WebFilterExchange webFilterExchange) {
    ServerWebExchange exchange = webFilterExchange.getExchange();
    SecurityContextImpl securityContext = new SecurityContextImpl();
    securityContext.setAuthentication(authentication);
    return this.securityContextRepository.save(exchange, securityContext)
        .then(this.authenticationSuccessHandler.onAuthenticationSuccess(webFilterExchange, authentication))
        .contextWrite(ReactiveSecurityContextHolder.withSecurityContext(Mono.just(securityContext)));
}
```

  成功认证后，先按 `ServerSecurityContextRepository` 持久化，再用 `contextWrite` 把上下文写入 Reactor 链，同时把成功处理交给 `ServerAuthenticationSuccessHandler`（默认 `WebFilterChainServerAuthenticationSuccessHandler` 直接继续过滤器链）。

- **`NoOpServerSecurityContextRepository`**：`AuthenticationWebFilter` 默认使用，不保存上下文；它只在当前请求的 Reactor 链里有效。`httpBasic` 的默认仓库也是 `NoOp`；`formLogin` 与 `oauth2Login` 默认换成 `WebSessionServerSecurityContextRepository`，把上下文放进 `WebSession` 以便后续请求复用。
- **自定义 `contextWrite` 的位置很关键**：Reactor 的上下文只对**下游操作符**可见，向上游反向订阅的数据流看不到你在末尾 `contextWrite` 的内容；要让某个 `flatMap` 能看到认证信息，`contextWrite` 必须写在它之后（更靠近最终订阅）。常见错误是在 `flatMap` 内部调用 `ReactiveSecurityContextHolder.getContext()` 却把 `contextWrite` 写在它的上游。

## Authorization in Reactive

`authorizeExchange` 生成 `ReactiveAuthorizationManager<AuthorizationContext>` 并装入 `AuthorizationWebFilter`：

```java
http.authorizeExchange(exchange -> exchange
    .pathMatchers(HttpMethod.GET, "/books/**").permitAll()
    .pathMatchers("/books/**").hasAuthority("book:write")
    .pathMatchers("/admin/**").hasRole("ADMIN")
    .anyExchange().authenticated());
```

`ReactiveAuthorizationManager` 7.x 的接口只有两个方法：

```java
default Mono<Void> verify(Mono<Authentication> authentication, T object) {
    return authorize(authentication, object)
            .filter(AuthorizationResult::isGranted)
            .switchIfEmpty(Mono.defer(() -> Mono.error(new AccessDeniedException("Access Denied"))))
            .flatMap((decision) -> Mono.empty());
}

Mono<AuthorizationResult> authorize(Mono<Authentication> authentication, T object);
```

- **空结果也按拒绝处理**：`verify` 在 `authorize` 返回空 `Mono` 时同样走 `switchIfEmpty(...AccessDeniedException)`；自定义 manager 返回 `Mono.empty()` 不会“放行”。
- **自定义校验**：`access((authentication, context) -> ...)` 返回 `Mono<AuthorizationDecision>`；`AuthorizationContext` 里能取到 `ServerWebExchange` 与路径变量。
- **拒绝后的行为**：`ExceptionTranslationWebFilter` 捕获 `AccessDeniedException`，匿名用户转给 `ServerAuthenticationEntryPoint`（通常 401 或重定向登录），已认证用户转给 `ServerAccessDeniedHandler`（默认 403）。
- **`hasRole("ADMIN")` 依赖 `ROLE_` 前缀**：JWT 资源服务器默认把 `scope`/`scp` claim 转成 `SCOPE_` 前缀权限，不能直接 `hasRole`；需要 `hasAuthority("SCOPE_read")` 或自定义 `ReactiveJwtAuthenticationConverter` 生成 `ROLE_` 权限。

## Reactive Method Security

```java
@Configuration
@EnableReactiveMethodSecurity
public class MethodSecurityConfig { }

@Service
public class OrderService {
    @PreAuthorize("hasAuthority('order:read')")
    public Mono<Order> findById(String id) { ... }

    @PostAuthorize("returnObject != null && returnObject.owner == authentication.name")
    public Mono<Order> findOwned(String id) { ... }
}
```

实现与 Servlet 的方法安全一一对应，但拦截器是响应式版本：`AuthorizationManagerBeforeReactiveMethodInterceptor`、`AuthorizationManagerAfterReactiveMethodInterceptor`、`PreFilterAuthorizationReactiveMethodInterceptor`、`PostFilterAuthorizationReactiveMethodInterceptor`。

- **方法必须返回 `Mono` / `Flux`（或 `CompletableFuture` 等可适配类型）**：`@PreAuthorize` 在调用前校验，方法体是否执行由拦截器决定；`@PostAuthorize` 在订阅并拿到结果后校验，返回类型不是响应式对象时拦截器无法正确包裹（会退化为同步校验，或者直接不生效）。不要在返回 `Mono` 的方法里 `block()` 获取认证信息或远程结果，这会破坏非阻塞模型并可能造成线程池饥饿。
- **MFA**：7.2.1 的响应式栈尚未提供与 Servlet `@EnableMultiFactorAuthentication` 等价的完整支持；多因子约束目前落在 Servlet 栈，响应式资源服务器应通过 token 中的 `acr`/`amr` claim 或自定义 `ReactiveAuthorizationManager` 校验。
- **异常映射**：`@PreAuthorize` 拒绝抛 `AccessDeniedException`，在 WebFlux 中由 `ExceptionTranslationWebFilter` 或 `@RestControllerAdvice` 转成 403；不要让 `AccessDeniedException` 被通用 `onErrorResume` 吞掉，否则客户端会看到 200 空响应。

## HTTP Basic, Form Login, Logout

```java
http
    .httpBasic(basic -> basic.authenticationEntryPoint(new HttpStatusServerEntryPoint(HttpStatus.UNAUTHORIZED)))
    .formLogin(form -> form.loginPage("/login"))
    .logout(logout -> logout.logoutUrl("/logout"));
```

- **`formLogin`**：默认登录页由 `DefaultLoginPageGeneratingWebFilter` 生成；`FormLoginSpec` 默认把 `SecurityContext` 保存到 `WebSessionServerSecurityContextRepository`，登录成功默认重定向到原请求页面（`RedirectServerAuthenticationSuccessHandler`）。
- **`logout`**：`LogoutWebFilter` 默认处理 `POST /logout`（CSRF 开启时）；默认 `SecurityContextServerLogoutHandler` 清空会话上下文并失效 WebSession，成功跳 `/login?logout`。
- **OIDC 客户端登出**：`OidcClientInitiatedServerLogoutSuccessHandler`（响应式）配合 `OidcClientInitiatedLogoutSuccessHandler`（Servlet），见 [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)。

<div style="text-align: center;">

![Spring Security 响应式安全链](../img/security-reactive-chain.svg)

</div>

<p style="text-align: center;">图 1. WebFlux 安全链：WebFilterChainProxy 选链 → 防火墙 → 认证 WebFilter → Reactor Context 传播 → 授权 WebFilter；与 Servlet 栈最大的区别是上下文在 Reactor Context 中随订阅传递。</p>

## Servlet vs Reactive Checklist

| 维度 | Servlet | Reactive |
| :-- | :-- | :-- |
| 安全链入口 | `FilterChainProxy` + `SecurityFilterChain` | `WebFilterChainProxy` + `SecurityWebFilterChain` |
| 安全上下文 | `SecurityContextHolder`（`ThreadLocal` / 可继承） | `ReactiveSecurityContextHolder`（Reactor `Context`） |
| 默认上下文仓库 | `DelegatingSecurityContextRepository` | `WebSessionServerSecurityContextRepository`；`httpBasic`/`AuthenticationWebFilter` 默认 `NoOp` |
| 认证过滤器 | `UsernamePasswordAuthenticationFilter`、`BasicAuthenticationFilter` 等 | `AuthenticationWebFilter` + `ServerAuthenticationConverter` |
| 授权管理器 | `AuthorizationManager<T>`（同步） | `ReactiveAuthorizationManager<T>`（`Mono<AuthorizationResult>`） |
| 过滤器顺序常量 | `FilterOrderRegistration`（散落的 `@Order`） | `SecurityWebFiltersOrder` 枚举（`ordinal * 100`） |
| 方法安全拦截器 | `AuthorizationManagerBeforeMethodInterceptor` 等 | `AuthorizationManagerBeforeReactiveMethodInterceptor` 等 |
| CSRF SPA 简化入口 | `csrf.spa()`（7.0） | 无 `spa()`；手动使用 `CookieServerCsrfTokenRepository` + `XorServerCsrfTokenRequestAttributeHandler` |
| MFA 支持 | `@EnableMultiFactorAuthentication`（7.0+） | 7.2.1 不支持，需要自定义校验 |

## Links

- [Security](/docs/CS/Framework/Spring/Security.md)
- [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)
- [OAuth2 Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)
- [WebFlux](/docs/CS/Framework/Spring/webflux.md)

## References

1. [Spring Security Reactive Applications](https://docs.spring.io/spring-security/reference/reactive/index.html)
2. [Spring Security Reactive Method Security](https://docs.spring.io/spring-security/reference/reactive/authorization/method.html)
3. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)