## Introduction

Servlet 应用的 Spring Security 只有**一个**注册到 Servlet 容器的 Filter，其余能力都挂在这一个入口后面。理解这一点，才能解释三个高频现象：为什么在别的 Filter 里拿不到认证信息、为什么加了 `SecurityFilterChain` 却“没有生效”、为什么明明配了权限却返回 401 而不是 403。

本页按请求路径拆开这条入口链：`DelegatingFilterProxy` → `FilterChainProxy` → `SecurityFilterChain` 匹配 → 过滤器顺序 → `SecurityContext` 加载与清理 → 异常翻译。

> [!NOTE]
> **源码基线：Spring Security 7.2.1**（2026-12-25 核对）。本页引用的源码片段均摘自 7.2.1，文件路径只作定位，不带行号。

## DelegatingFilterProxy

Servlet 容器只认识自己注册的 `Filter`，不认识 Spring Bean；而 `FilterChainProxy` 是一个普通 Spring Bean。`DelegatingFilterProxy` 负责把两者接起来：容器启动时先注册一个轻量代理，首次请求时才按 Bean 名（默认 `springSecurityFilterChain`）从 `WebApplicationContext` 取出真正的 `FilterChainProxy` 并委托执行。

![DelegatingFilterProxy 与 Servlet Filter 的关系](../img/security-delegating-filter-proxy.svg)

<p style="text-align: center;">图 1. DelegatingFilterProxy 位于容器 FilterChain 中，按名称查找 Spring Bean（FilterChainProxy），再把请求交给它。</p>

这种“延迟查找”也解释了为什么容器 Filter 的顺序（`DEFAULT_FILTER_NAME` / Boot 的 `DelegatingFilterProxyRegistrationBean`）决定了 Spring Security 相对其它 Filter 的先后：它在容器这一层只占一个位置，内部再细分出几十个安全过滤器。

## FilterChainProxy

`FilterChainProxy` 持有所有 `SecurityFilterChain`。它做四件事：按顺序找第一条匹配链、用防火墙包装请求与响应、执行链、在 `finally` 中清理 `SecurityContextHolder`。

```java
private @Nullable List<Filter> getFilters(HttpServletRequest request) {
    int count = 0;
    for (SecurityFilterChain chain : this.filterChains) {
        if (logger.isTraceEnabled()) {
            logger.trace(LogMessage.format("Trying to match request against %s (%d/%d)", chain, ++count,
                    this.filterChains.size()));
        }
        if (chain.matches(request)) {
            return chain.getFilters();
        }
    }
    return null;
}
```

`doFilterInternal` 的关键分支：没有匹配链（`filters == null || filters.isEmpty()`）时只做 `firewallRequest.reset()` 后直接 `chain.doFilter(...)` 放行；命中时用 `FilterChainDecorator` 包装原始链，并在退出安全链时再次重置防火墙路径剥离状态。

```java
private void doFilterInternal(ServletRequest request, ServletResponse response, FilterChain chain)
        throws IOException, ServletException {
    FirewalledRequest firewallRequest = this.firewall.getFirewalledRequest((HttpServletRequest) request);
    HttpServletResponse firewallResponse = this.firewall.getFirewalledResponse((HttpServletResponse) response);
    List<Filter> filters = getFilters(firewallRequest);
    if (filters == null || filters.isEmpty()) {
        if (logger.isTraceEnabled()) {
            logger.trace(LogMessage.of(() -> "No security for " + requestLine(firewallRequest)));
        }
        firewallRequest.reset();
        this.filterChainDecorator.decorate(chain).doFilter(firewallRequest, firewallResponse);
        return;
    }
    if (logger.isDebugEnabled()) {
        logger.debug(LogMessage.of(() -> "Securing " + requestLine(firewallRequest)));
    }
    FilterChain reset = (req, res) -> {
        if (logger.isDebugEnabled()) {
            logger.debug(LogMessage.of(() -> "Secured " + requestLine(firewallRequest)));
        }
        // Deactivate path stripping as we exit the security filter chain
        firewallRequest.reset();
        chain.doFilter(req, res);
    };
    this.filterChainDecorator.decorate(reset, filters).doFilter(firewallRequest, firewallResponse);
}
```

外层 `doFilter` 通过请求属性 `FilterChainProxy.class.getName() + ".APPLIED"` 防止同一次请求重复进入；最外层退出时在 `finally` 中 `clearContext()` 并移除该属性。因此**任何线程池复用场景都不需要手工清理 `SecurityContextHolder`**，前提是请求确实经过了 `FilterChainProxy`。

![FilterChainProxy 与 SecurityFilterChain 的关系](../img/security-filterchainproxy.svg)

<p style="text-align: center;">图 2. FilterChainProxy 按顺序询问每个 SecurityFilterChain.matches(request)，第一条命中的链决定本次请求要经过的过滤器和后续放行路径。</p>

几个容易出错的推论：

- **无匹配链等于无安全**：`getFilters` 返回 `null` 时请求直接放行，不会被任何认证或授权检查拦截。多条链时，`securityMatcher` 写窄了就会漏保护。
- **顺序即优先级**：`FilterChainProxy` 取第一条命中，不合并多条链；`@Order` 越小越先匹配。把 `/api/**` 通用链排在专用链前面会吃掉后者。
- **防火墙先于一切**：`StrictHttpFirewall` 默认拒绝未规范化路径、编码斜杠、反斜杠、控制字符等；被拒绝时抛 `RequestRejectedException`，由 `RequestRejectedHandler`（默认 `HttpStatusRequestRejectedHandler` 返回 400）处理，不会进入认证过滤器。

## SecurityFilterChain Matching

`DefaultSecurityFilterChain` 由两部分组成：一个 `RequestMatcher`（默认 `AnyRequestMatcher`，即匹配所有请求）和一组按序排列的 `Filter`。`securityMatcher(...)` 只是替换这个 `RequestMatcher`；它**不是**授权规则，只决定“这条链管哪些请求”，权限判定仍由链内的 `AuthorizationFilter` 完成。

```java
@Bean
@Order(1)
SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/oauth2/**", "/connect/**", "/userinfo", "/.well-known/**")
        .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated());
    return http.build();
}

@Bean
@Order(2)
SecurityFilterChain applicationSecurityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(authorize -> authorize
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```

> [!WARNING]
> 不要用 `securityMatcher` 做“路径放行”。需要公开的路径应写 `permitAll()`，需要完全绕过安全链才用 `WebSecurityCustomizer` / `web.ignoring()`；后者会让该路径连防火墙都跳过，通常只用于静态资源。

Boot 4.2.1 的默认安全链是 `anyRequest().authenticated()` + `formLogin()` + `httpBasic()`，它由一个 `@ConditionalOnDefaultServletWebSecurity` 条件注册；用户只要声明任意 `SecurityFilterChain` Bean，默认链就整体退让。

## Filter Order

`FilterOrderRegistration` 在构造时以 `INITIAL_ORDER = 100`、`ORDER_STEP = 100` 逐项登记默认过滤器；`HttpSecurity.addFilterBefore / addFilterAfter / addFilterAt` 可以覆盖某个过滤器的位置。7.x 的完整顺序较长，下面只保留主干与常用定位锚点：

<div style="text-align: center;">

![Spring Security 7 Filter 顺序与注册规则](../img/security-filter-order.svg)

</div>

<p style="text-align: center;">图 3. FilterOrderRegistration 的默认序号（100 起、每级 +100）与 7.x 主干：上下文加载在 700，认证过滤器集中在 1300–3100，异常翻译在 4000，授权在 4200。</p>

| 顺序 | 过滤器 | 作用 |
| ---: | :-- | :-- |
| 100 | `DisableEncodeUrlFilter` | 禁止容器对 URL 做 `jsessionid` 重写 |
| 400 | `HttpsRedirectFilter` | 按需把 HTTP 重定向到 HTTPS |
| 600 | `WebAsyncManagerIntegrationFilter` | 把 `SecurityContext` 集成进 `WebAsyncManager` 的 Callable / DeferredResult |
| 700 | `SecurityContextHolderFilter` | 从 `SecurityContextRepository` 延迟加载上下文，`finally` 清理 |
| 900 | `HeaderWriterFilter` | 写安全响应头 |
| 1000 | `CorsFilter` | 处理跨域与预检请求 |
| 1100 | `CsrfFilter` | 校验 CSRF Token |
| 1200 | `LogoutFilter` | 处理登出 |
| 1300 | `OAuth2AuthorizationRequestRedirectFilter` | 发起 OAuth2 / OIDC 授权请求 |
| 1900 | `OAuth2LoginAuthenticationFilter` | 处理授权码回调 |
| 2100 | `UsernamePasswordAuthenticationFilter` | 表单登录 |
| 2500 | `DefaultLoginPageGeneratingFilter` | 未自定义登录页时生成默认登录页 |
| 3000 | `BearerTokenAuthenticationFilter` | 解析并认证 Bearer Token |
| 3100 | `BasicAuthenticationFilter` | HTTP Basic 认证 |
| 3600 | `RememberMeAuthenticationFilter` | remember-me 自动登录 |
| 3700 | `AnonymousAuthenticationFilter` | 为未认证请求补 `AnonymousAuthenticationToken` |
| 4000 | `ExceptionTranslationFilter` | 把下游认证/授权异常翻译成 entry point 或 403 |
| 4200 | `AuthorizationFilter` | 请求级授权 |
| 4300 | `SwitchUserFilter` | 切换用户（需显式配置） |

旧版的两个节点仍在表里但不再是默认主干：`SecurityContextPersistenceFilter` 在 800（兼容保留），`FilterSecurityInterceptor` 在 4100（兼容保留）。7.x 默认使用 700 的 `SecurityContextHolderFilter` 与 4200 的 `AuthorizationFilter`。

几个排序上的硬约束：

- 认证过滤器必须排在 `SecurityContextHolderFilter` 之后，否则拿不到已加载的上下文；必须排在 `ExceptionTranslationFilter` 之前，认证失败抛出的 `AuthenticationException` 才会被翻译成登录跳转或 401。
- `AuthorizationFilter` 必须在 `ExceptionTranslationFilter` 之后，它抛出的 `AuthorizationDeniedException` 才能被外层捕获。
- 同一类过滤器可以注册多次（如多租户场景的多个 `BearerTokenAuthenticationFilter`），位置由各自 `addFilter*` 决定，`FilterOrderRegistration` 只提供“默认值”，不是唯一键。

## SecurityContext Loading and Saving

`SecurityContextHolderFilter` 的职责非常克制：加载、设置延迟上下文、清理，**不保存**。

```java
Supplier<SecurityContext> deferredContext = this.securityContextRepository.loadDeferredContext(request);
try {
    this.securityContextHolderStrategy.setDeferredContext(deferredContext);
    chain.doFilter(request, response);
}
finally {
    this.securityContextHolderStrategy.clearContext();
    request.removeAttribute(FILTER_APPLIED);
}
```

`SecurityContextConfigurer` 在 7.x 默认 `requireExplicitSave=true`，因此注册的是 `SecurityContextHolderFilter`；如果显式调用 `requireExplicitSave(false)` 才会注册旧的 `SecurityContextPersistenceFilter`（读 + 自动写回）。默认仓库为：

```java
new DelegatingSecurityContextRepository(
        new RequestAttributeSecurityContextRepository(),
        new HttpSessionSecurityContextRepository())
```

也就是说，`saveContext` 先尝试写请求属性（同一次请求内后续 Filter / 异步派发可读），再落到 `HttpSession`。登录认证成功后由认证过滤器显式调用 `saveContext`；其它需要“记住登录态”的场景（例如自定义认证过滤器、程序化登录）也必须自己调用 `SecurityContextRepository.saveContext(context, request, response)`，否则本次请求结束上下文就被清理。

`SecurityContextHolder` 的三种策略：

| 策略 | 行为 | 适用 |
| :-- | :-- | :-- |
| `MODE_THREADLOCAL`（默认） | 每个线程独立的 `SecurityContext` | 常规 Servlet 同步请求 |
| `MODE_INHERITABLETHREADLOCAL` | 子线程继承创建时的上下文 | 手工创建线程；线程池复用不保证 |
| `MODE_GLOBAL` | 全局共享同一个 `SecurityContext` | 极少数工具场景，不要用于请求处理 |

可通过系统属性 `spring.security.strategy` 或 `SecurityContextHolder.setStrategyName(...)` 切换，也可以实现 `SecurityContextHolderStrategy`。`@Async` 线程不会自动继承——这与 `WebAsyncManagerIntegrationFilter` 处理的 Servlet 异步派发是两回事。

## Exception Translation

`ExceptionTranslationFilter` 包在 `AuthorizationFilter` 外面，只处理两类异常：`AuthenticationException` 和 `AccessDeniedException`。

```java
private void handleAccessDeniedException(HttpServletRequest request, HttpServletResponse response,
        FilterChain chain, AccessDeniedException exception) throws ServletException, IOException {
    Authentication authentication = this.securityContextHolderStrategy.getContext().getAuthentication();
    boolean isAnonymous = this.authenticationTrustResolver.isAnonymous(authentication);
    if (isAnonymous || this.authenticationTrustResolver.isRememberMe(authentication)) {
        AuthenticationException ex = new InsufficientAuthenticationException(
                this.messages.getMessage("ExceptionTranslationFilter.insufficientAuthentication",
                        "Full authentication is required to access this resource"), exception);
        ex.setAuthenticationRequest(authentication);
        sendStartAuthentication(request, response, chain, ex);
    }
    else {
        this.accessDeniedHandler.handle(request, response, exception);
    }
}
```

分流规则：

- **未登录 / 匿名 / remember-me 用户访问受限资源**：统一转成 `InsufficientAuthenticationException`，交给 `AuthenticationEntryPoint`。表单登录默认是 `LoginUrlAuthenticationEntryPoint`，把原始请求存进 `RequestCache` 后跳登录；Bearer Token 资源服务器默认是 `BearerTokenAuthenticationEntryPoint`，返回 401 + `WWW-Authenticate`。
- **已认证用户权限不足**：交给 `AccessDeniedHandler`，默认 `AccessDeniedHandlerImpl` 返回 403（若配置了 `errorPage` 则转发到错误页）。
- **注意**：如果请求没有经过 `AnonymousAuthenticationFilter`，上下文里可能是 `null`，此时 `isAnonymous` 为 false，会错误地走 403 分支；排错时先确认过滤链顺序与 `anonymous()` 是否被意外关闭。

## Request Firewall

`FilterChainProxy` 在执行任何安全过滤器之前，先用 `HttpFirewall` 包装请求/响应。默认的 `StrictHttpFirewall` 做路径规范化、拒绝危险字符与方法，防止路径穿越、分号绕过、双重编码等请求走私式攻击。被拒绝时捕获 `RequestRejectedException` 并交给 `RequestRejectedHandler`：

```java
catch (Exception ex) {
    Throwable[] causeChain = this.throwableAnalyzer.determineCauseChain(ex);
    Throwable requestRejectedException = this.throwableAnalyzer
            .getFirstThrowableOfType(RequestRejectedException.class, causeChain);
    if (!(requestRejectedException instanceof RequestRejectedException)) {
        throw ex;
    }
    this.requestRejectedHandler.handle((HttpServletRequest) request, (HttpServletResponse) response,
            (RequestRejectedException) requestRejectedException);
}
```

踩坑提示：如果应用自己写了 Filter 并注册在 `DelegatingFilterProxy` 之前，它看到的是**未被防火墙包装**的请求；如果它修改了请求路径，防火墙和 `PathPatternRequestMatcher` 看到的可能不是你以为的路径。需要改写路径时，优先使用 Spring 的 `ForwardedHeaderFilter` 或明确的 `HttpFirewall` 配置，而不是手工 `HttpServletRequestWrapper`。

## Links

- [Security](/docs/CS/Framework/Spring/Security.md)
- [Authentication](/docs/CS/Framework/Spring/Security/Authentication.md)
- [Authorization](/docs/CS/Framework/Spring/Security/Authorization.md)
- [WebSecurity](/docs/CS/Framework/Spring/Security/WebSecurity.md)
- [Reactive](/docs/CS/Framework/Spring/Security/Reactive.md)

## References

1. [Spring Security Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
2. [Spring Security Servlet HttpFirewall](https://docs.spring.io/spring-security/reference/servlet/exploits/firewall.html)
3. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)