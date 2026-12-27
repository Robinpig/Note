## Introduction

`HttpSecurity` 是 Servlet 安全的配置 DSL，也是构建 `SecurityFilterChain` 的工厂。它本身不执行任何安全检查：`http.build()` 时，各 Configurer 把过滤器和共享对象装配到 `DefaultSecurityFilterChain`，运行时由 `FilterChainProxy` 选链执行。

本页按“默认装配 → 授权规则 → CSRF / CORS / Headers / Session / Remember-me / Logout / HTTPS”的顺序，讲清每个防护的默认值、开关代价与 7.2.1 的现行 API。

> [!NOTE]
> **基线：Spring Security 7.2.1 / Spring Boot 4.2.1**（2026-12-25 核对）。Boot 相关结论来自 `spring-boot-security-4.2.1` 源码。

## HttpSecurity Default Assembly

`HttpSecurityConfiguration` 为每个 `SecurityFilterChain` 创建一个原型 `HttpSecurity`，并预装以下 Configurer：

```java
http
    .csrf(withDefaults())
    .addFilter(webAsyncManagerIntegrationFilter)
    .exceptionHandling(withDefaults())
    .headers(withDefaults())
    .sessionManagement(withDefaults())
    .securityContext(withDefaults())
    .requestCache(withDefaults())
    .anonymous(withDefaults())
    .servletApi(withDefaults())
    .with(new DefaultLoginPageConfigurer<>());
http.logout(withDefaults());
```

这段默认装配说明了三件事：

- **CSRF、Headers、Session、SecurityContext、RequestCache、Anonymous、ServletApi、Logout、ExceptionHandling 默认就在链上**，不需要显式写 `withDefaults()`；写出来只是为了覆盖某个子项。
- **默认登录页不是表单登录**：`DefaultLoginPageConfigurer` 只在检测到项目没有自定义登录页时生成一个 GET `/login` 页面；要处理 `POST /login`，仍需显式 `formLogin()`（或 Boot 默认链）。
- **CORS 是条件装配**：只有容器里存在 `UrlBasedCorsConfigurationSource` Bean 时，`applyCorsIfAvailable` 才调用 `http.cors(withDefaults())`；只在 `WebMvcConfigurer.addCorsMappings(...)` 里配置 CORS 不会让 Spring Security 自动启用 `CorsFilter`。

`HttpSecurity` 继承自 `AbstractConfiguredSecurityBuilder`，构建时依次执行 `SecurityConfigurer.init` → `configure`，再收集 `getFilters()` 并排序。因为它是原型 Bean，同一个应用里可以注入多次 `HttpSecurity` 来构造多条链；每次注入都是新实例，不会互相污染。

## Boot 4.2.1 Default Security Chain

Spring Boot 4.2.1 的 `ServletWebSecurityAutoConfiguration` 在**用户没有声明任何 `SecurityFilterChain` Bean** 时注册默认链：

```java
@Bean
@Order(SecurityFilterProperties.BASIC_AUTH_ORDER)
SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) {
    http.authorizeHttpRequests((requests) -> requests.anyRequest().authenticated());
    http.formLogin(withDefaults());
    http.httpBasic(withDefaults());
    return http.build();
}
```

它的行为：所有请求都要认证；浏览器访问时由 `formLogin` 的 `LoginUrlAuthenticationEntryPoint` 跳 `/login`（默认登录页由 `DefaultLoginPageConfigurer` 生成）；带 `Accept: application/json` 或命令行客户端时，由 `httpBasic` 的 `BasicAuthenticationEntryPoint` 返回 401 + `WWW-Authenticate`。只要用户声明了任意 `SecurityFilterChain` Bean，这套默认链就整体退让（`@ConditionalOnDefaultServletWebSecurity`），所以“我加了自定义链，但登录页还在/不在了”都能由此解释。

Boot 还为 MVC 应用自动提供一个 `PathPatternRequestMatcher.Builder` Bean，其 `basePath` 取自 `DispatcherServletPath`：

```java
PathPatternRequestMatcher.Builder builder = PathPatternRequestMatcher.withDefaults();
String path = dispatcherServletPath.getPath();
return (!path.equals("/")) ? builder.basePath(path) : builder;
```

在 `server.servlet.context-path` 或自定义 `DispatcherServlet` 路径下，直接 `PathPatternRequestMatcher.withDefaults()` 会拿不到这个前缀；注入 Builder 最稳妥。

## Authorize Requests

`authorizeHttpRequests` 的 DSL 在构建期生成 `RequestMatcherDelegatingAuthorizationManager`，规则按声明顺序匹配，第一条命中即返回，没有命中则拒绝。常用写法：

```java
http.authorizeHttpRequests(authorize -> authorize
        .dispatcherTypeMatchers(DispatcherType.FORWARD, DispatcherType.ERROR).permitAll()
        .requestMatchers("/", "/login", "/error", "/css/**", "/js/**").permitAll()
        .requestMatchers("/actuator/health").permitAll()
        .requestMatchers(EndpointRequest.to("health", "info")).permitAll()
        .requestMatchers(HttpMethod.POST, "/api/orders/**").hasAuthority("order:write")
        .requestMatchers("/admin/**").hasRole("ADMIN")
        .anyRequest().authenticated());
```

要点：

- **`dispatcherTypeMatchers`**：Servlet 的 FORWARD / ERROR / ASYNC 派发默认也会走 `AuthorizationFilter`（`filterErrorDispatch=true`、`filterAsyncDispatch=true`），错误页或 forwards 需要单独放行；`permitAll()` 放在最前避免错误页被二次拒绝。
- **`PathPatternRequestMatcher`**：7.x 统一使用 PathPattern 语法（`/api/**`、`/users/{id}`），`{id}` 会作为变量放进 `RequestAuthorizationContext`；路径相对于 `DispatcherServlet` 路径。不要用 `*` 匹配多段，多段用 `/**`。
- **顺序**：具体规则在前，`anyRequest()` 在最后；把 `.anyRequest().authenticated()` 写前面会让后面所有规则失效。
- **`access(...)`**：自定义 `AuthorizationManager<AuthorizationContext>` 时用 `access(...)`；注意 Web 侧 DSL 的 `AuthorizationContext` 与 Servlet 侧 `RequestAuthorizationContext` 是不同适配层，7.x 中请求级内部统一为 `ReactiveAuthorizationManager` / `AuthorizationManager` 时按各自 API 传参。
- **Actuator**：使用 `EndpointRequest.to(...)`（Boot Actuator 提供）而不是硬编码 `/actuator/**`，这样修改 `management.endpoints.web.base-path` 后权限规则不会错位。

## CSRF

CSRF 防护默认开启，防止浏览器在用户不知情时自动携带 Cookie 发出状态变更请求。7.2.1 的关键默认值：

| 项 | 默认值 |
| :-- | :-- |
| Token 仓库 | `HttpSessionCsrfTokenRepository` |
| 需要保护的方法 | 除 GET / HEAD / TRACE / OPTIONS 之外的所有方法（`CsrfFilter.DEFAULT_CSRF_MATCHER`） |
| Token 读取 | 默认 `XorCsrfTokenRequestAttributeHandler` 写入请求属性 `_csrf`（表单用 `${_csrf.token}`） |
| 失败处理 | `AccessDeniedHandler`（默认 403） |

纯 Bearer Token、无 Cookie、无浏览器会话的无状态 API，通常可以关闭 CSRF：

```java
http
    .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .csrf(csrf -> csrf.disable())
    .oauth2ResourceServer(resourceServer -> resourceServer.jwt(Customizer.withDefaults()));
```

但只要认证依赖 Cookie（包括 remember-me、JSESSIONID），就不能简单 `disable()`；7.0 提供的 `csrf.spa()` 面向前端分离场景：

```java
http.csrf(csrf -> csrf.spa());
```

`CsrfConfigurer.spa()` 做两件事：

```java
public CsrfConfigurer<H> spa() {
    this.csrfTokenRepository = CookieCsrfTokenRepository.withHttpOnlyFalse();
    this.requestHandler = new SpaCsrfTokenRequestHandler();
    return this;
}
```

1. 仓库换成 `CookieCsrfTokenRepository.withHttpOnlyFalse()`，前端 JS 能读到 `XSRF-TOKEN` Cookie 并放到 `X-XSRF-TOKEN` 请求头；
2. 请求处理器换成 `SpaCsrfTokenRequestHandler`，对请求头携带的值直接按原始 token 校验，对表单参数走 XOR 解码，兼容前后端两种提交方式。

此外，`CsrfConfigurer.configure` 在链上存在 `LogoutConfigurer` 时会自动挂 `CsrfLogoutHandler`（清 Cookie 中的 token），并把 CSRF 的会话认证策略加进 `SessionManagementConfigurer`——这是 `csrf(spa())` 之外对所有 CSRF 配置都生效的行为。

如果 CSRF 保护被浏览器缓存/SameSite 配置绕过，优先检查：`CookieCsrfTokenRepository` 的 `sameSite` 设置、反向代理是否改写 `Path`、前端是否把 token 放在 query string（不应这样做）。

## CORS

`CorsFilter` 在顺序 1000，排在 `CsrfFilter`（1100）之前，保证预检请求（`OPTIONS` + `Access-Control-Request-Method`）在 CSRF 检查之前被处理。启用方式：

```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://app.example.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-XSRF-TOKEN"));
    config.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

注册为 `UrlBasedCorsConfigurationSource` Bean 后，Boot 的 `HttpSecurityConfiguration` 会自动加上 `cors(withDefaults())`；也可以显式 `http.cors(withDefaults())` 强调依赖。CORS 是**浏览器**的同源策略约束：它只决定浏览器是否允许 JS 读取跨域响应，不能替代认证授权；预检请求不带 Cookie/Authorization，因此不能让 `OPTIONS` 走进需要认证的规则（`CorsFilter` 命中预检时会直接返回，但如果你的链顺序被改坏，就会得到 401/403）。

## Security Headers

`headers(withDefaults())` 会写入一组响应头，默认包含 `Cache-Control`、`Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、`Referrer-Policy`、`Cross-Origin-Opener-Policy` 等。可按需覆盖：

```java
http.headers(headers -> headers
        .contentSecurityPolicy(csp -> csp.policyDirectives("default-src 'self'; frame-ancestors 'none'"))
        .frameOptions(frame -> frame.sameOrigin())
        .referrerPolicy(referrer -> referrer.policy(ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN))
        .permissionsPolicyHeader(permissions -> permissions.policy("camera=(), microphone=()"))
        .httpStrictTransportSecurity(hsts -> hsts.includeSubDomains(true).maxAgeInSeconds(31536000))
        .crossOriginOpenerPolicy(coop -> coop.policy(CrossOriginOpenerPolicy.SAME_ORIGIN)));
```

注意：

- HSTS 只在**安全通道**（HTTPS）响应上下发，HTTP 明文请求不会带 `Strict-Transport-Security`；TLS 通常在反向代理终止时，要确保上游看到 `X-Forwarded-Proto: https` 并配置 `ForwardedHeaderFilter` / `server.forward-headers-strategy`。
- 7.2 对 CSP nonce 的支持覆盖默认登录页与 WebAuthn 注册页；自定义登录页需自己把 nonce 写进模板，不能依赖 Security 自动注入。
- 如果使用 Swagger UI / GraphiQL 等需要内联脚本或 iframe 的页面，按路径配置不同的 `HeaderWriter`，而不是全局关闭 `frameOptions`。

## Session Management

`SessionManagementConfigurer` 的默认值：

| 项 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `sessionCreationPolicy` | `IF_REQUIRED` | 需要时创建会话；token API 常设 `STATELESS` |
| 会话固定保护 | `ChangeSessionIdAuthenticationStrategy` | 登录成功后更换 session id，不新建会话 |
| 并发会话控制 | 未启用 | 配置 `maximumSessions(...)` 才注册 `ConcurrentSessionControlAuthenticationStrategy` 与 `ConcurrentSessionFilter` |
| 无效会话 | 不跳转 | 配置 `invalidSessionUrl(...)` 后默认使用 `SimpleRedirectInvalidSessionStrategy` |

```java
http.sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
        .maximumSessions(1)
        .maxSessionsPreventsLogin(true) // true：第二处登录被拒绝；false：挤掉旧会话
        .sessionRegistry(sessionRegistry()));
```

集群环境下 `HttpSession` 只在单机有效：需要共享会话时用 [Spring Session](/docs/CS/Framework/Spring/Session.md)（Redis / JDBC），并确保 `SessionRegistry` 与 Session 事件（`HttpSessionEventPublisher`）在各节点同步，否则并发会话控制与过期事件不会一致。纯 JWT API 设 `STATELESS` 后，Spring Security 不会创建或读取 `HttpSession`，但自定义代码仍可能通过 `request.getSession()` 创建会话——需要用过滤器或 ArchUnit 规则约束。

## Login / Logout / Remember-me

### Form Login and HTTP Basic

```java
http
    .formLogin(form -> form
        .loginPage("/login")            // GET，返回自定义登录页
        .loginProcessingUrl("/login")   // POST，由 UsernamePasswordAuthenticationFilter 处理
        .defaultSuccessUrl("/", true)
        .failureUrl("/login?error"))
    .httpBasic(basic -> basic.realmName("api"));
```

不写 `loginPage` 时，`DefaultLoginPageGeneratingFilter` 会生成一个极简登录页（默认用户名 `user`，密码取 `UserDetailsService` 配置）；启用 `formLogin()` 后 `UsernamePasswordAuthenticationFilter` 接管 `POST /login`，认证成功按 `SavedRequest` 跳回原页面或 `defaultSuccessUrl`，失败跳 `failureUrl`。HTTP Basic 适合服务间调用/调试，不适合浏览器表单交互；两者可以同时启用，由内容协商决定 entry point。

### Remember-me

```java
http.rememberMe(remember -> remember
    .tokenValiditySeconds(14 * 24 * 3600)
    .key("change-me-in-production"));
```

默认是 `TokenBasedRememberMeServices`（Cookie 存 `username:expiry:signature`，用 key 做 HMAC）；需要服务端注销能力时改用持久化令牌：

```java
@Bean
PersistentTokenRepository persistentTokenRepository(DataSource dataSource) {
    JdbcTokenRepositoryImpl repository = new JdbcTokenRepositoryImpl();
    repository.setDataSource(dataSource);
    return repository;
}
```

配置后使用 `PersistentTokenBasedRememberMeServices`，每次自动登录都轮换 token，数据库里可撤销。remember-me 认证出来的用户在 `AuthorizationManagerFactory` 中只满足 `rememberMe()` 与 `authenticated()`，不满足 `fullyAuthenticated()`；敏感操作应要求 `fullyAuthenticated()` 或走 MFA。

### Logout

`logout(withDefaults())` 默认处理 `POST /logout`（CSRF 开启时；CSRF 关闭时默认允许 GET，不推荐）。处理链：`LogoutFilter` → 依次执行 `SecurityContextLogoutHandler`（清上下文 + invalidate session）、`CookieClearingLogoutHandler`（清 `JSESSIONID`、remember-me Cookie）、`CsrfLogoutHandler`（清 CSRF Cookie）→ `LogoutSuccessHandler`（默认跳 `/login?logout`）。OAuth2/OIDC 客户端需要把用户也登出 IdP 时，换成 `OidcClientInitiatedLogoutSuccessHandler`，见 [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)。

## HTTPS and Channel Security

```java
http.requiresChannel(channel -> channel
        .requestMatchers("/admin/**").requiresSecure()
        .anyRequest().requiresInsecure()); // 测试或内部明文场景才这样用
```

7.x 提供独立的 `HttpsRedirectFilter`（顺序 400），`ChannelProcessingFilter`（300）仍保留兼容。反向代理终止 TLS 时，`requiresSecure()` 依赖请求的 `isSecure()` 或 `X-Forwarded-Proto`；在 Boot 中配置：

```yaml
server:
  forward-headers-strategy: framework
```

让 `ForwardedHeaderFilter` 在安全链之前处理转发头，否则 `HttpsRedirectFilter` 会把已经终止 TLS 的请求误判为 HTTP，造成无限重定向。

<div style="text-align: center;">

![Spring Security Web 层默认防护](../img/security-web-defenses.svg)

</div>

<p style="text-align: center;">图 1. HttpSecurity 的默认装配与 Web 防护边界：CSRF、Headers、Session、CORS、登录/登出/Remember-me 各自的默认值，以及 Boot 4.2.1 默认链的退让条件。</p>

## Links

- [Security](/docs/CS/Framework/Spring/Security.md)
- [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)
- [Authorization](/docs/CS/Framework/Spring/Security/Authorization.md)
- [Spring Session](/docs/CS/Framework/Spring/Session.md)
- [Spring MVC](/docs/CS/Framework/Spring/MVC.md)

## References

1. [Spring Security Servlet Configuration](https://docs.spring.io/spring-security/reference/servlet/configuration/index.html)
2. [Spring Security CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
3. [Spring Security CORS](https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html)
4. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)