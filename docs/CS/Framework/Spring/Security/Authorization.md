## Introduction

授权回答“你能做什么”。Spring Security 7.x 只有一套核心抽象——`AuthorizationManager<T>`——同时服务于两条路径：

- **请求级**：`AuthorizationFilter` 在过滤器链末端调用 `AuthorizationManager<HttpServletRequest>`；
- **方法级**：`@EnableMethodSecurity` 注册的 AOP 拦截器调用 `AuthorizationManager<MethodInvocation>`。

本页先讲清 `AuthorizationManager` / `AuthorizationResult` 的契约，再看请求授权如何匹配规则、拒绝如何变成 401/403，最后落到方法安全与 7.x 的多因素认证（MFA）。

> [!NOTE]
> **源码基线：Spring Security 7.2.1**（2026-12-25 核对）。源码片段摘自 7.2.1，只保留文件路径，不写行号。

## AuthorizationManager and AuthorizationResult

6.4 起 `AuthorizationManager` 的返回类型从 `AuthorizationDecision` 放宽为 `AuthorizationResult` 接口；7.0 起方法名从 `check` 改为 `authorize`（旧 `check` 已移除）：

```java
@FunctionalInterface
public interface AuthorizationManager<T extends @Nullable Object> {

    default void verify(Supplier<? extends @Nullable Authentication> authentication, T object) {
        AuthorizationResult result = authorize(authentication, object);
        if (result != null && !result.isGranted()) {
            throw new AuthorizationDeniedException("Access Denied", result);
        }
    }

    @Nullable AuthorizationResult authorize(Supplier<? extends @Nullable Authentication> authentication, T object);
}
```

类型关系：

| 类型 | 含义 |
| :-- | :-- |
| `AuthorizationResult` | 授权结果接口，核心方法 `boolean isGranted()`，可序列化 |
| `AuthorizationDecision` | 最常用的实现：`granted` 布尔值 + 可选原因 |
| `AuthorizationDeniedException` | 继承 `AccessDeniedException` 并实现 `AuthorizationResult`，本身就是一个“拒绝结果” |
| `null` 返回值 | 表示该 manager 无法判断（abstain）；`verify` 视 `null` 为不拒绝，由调用方决定是否继续 |

为什么要 `Supplier<Authentication>` 而不是直接传 `Authentication`？因为授权可能发生在认证之前（例如匿名请求访问需要登录的资源），延迟求值可以避免不必要的上下文读取，并让 `RequestMatcher` 匹配阶段不触发 `SecurityContextRepository.loadDeferredContext`。

组合工具在 `AuthorizationManagers`：

```java
AuthorizationManager<HttpServletRequest> readOrAdmin = AuthorizationManagers.anyOf(
        AuthorityAuthorizationManager.hasAuthority("report:read"),
        AuthorityAuthorizationManager.hasRole("ADMIN"));

AuthorizationManager<HttpServletRequest> readAndNotExpired = AuthorizationManagers.allOf(
        AuthorityAuthorizationManager.hasAuthority("report:read"),
        AuthorizationManagers.not(AuthorityAuthorizationManager.hasAuthority("account:expired")));
```

`allOf` / `anyOf` 对 `null`（abstain）的处理和旧投票器不同：`anyOf` 默认在所有 manager 都 abstain 时返回 `AuthorizationDecision(false)`（拒绝）；`allOf` 默认在所有 manager 都 abstain 时返回 `AuthorizationDecision(true)`（允许），因为它按“全部满足”语义把 abstain 视为不反对。需要收紧时显式传 `allAbstainDefaultDecision`：`allOf(new AuthorizationDecision(false), managerA, managerB)`。`DefaultAuthorizationManagerFactory` 包装 MFA 追加条件时用的正是后者。

## AuthorizationManagerFactory

7.0 引入 `AuthorizationManagerFactory<T>`（默认实现 `DefaultAuthorizationManagerFactory`），它把“角色前缀、角色继承、MFA 追加条件”等全局策略集中起来，供请求 DSL 与方法安全共用：

| 工厂方法 | 底层 manager | 语义 |
| :-- | :-- | :-- |
| `permitAll()` / `denyAll()` | `SingleResultAuthorizationManager` | 永远允许 / 永远拒绝 |
| `hasRole` / `hasAnyRole` | `AuthorityAuthorizationManager` | 角色自动拼 `ROLE_` 前缀（默认 `ROLE_`） |
| `hasAllRoles` | `AllAuthoritiesAuthorizationManager` | 必须同时具备所有角色 |
| `hasAuthority` / `hasAnyAuthority` / `hasAllAuthorities` | `AuthorityAuthorizationManager` / `AllAuthoritiesAuthorizationManager` | 直接匹配权限字符串 |
| `authenticated()` / `fullyAuthenticated()` / `rememberMe()` / `anonymous()` | `AuthenticatedAuthorizationManager` | 基于 `AuthenticationTrustResolver` 判断认证类型 |

`DefaultAuthorizationManagerFactory` 的默认值：`rolePrefix="ROLE_"`、`roleHierarchy=NullRoleHierarchy`、`trustResolver=AuthenticationTrustResolverImpl`。`setAdditionalAuthorization(...)` 会把一个追加 manager 通过 `AuthorizationManagers.allOf(new AuthorizationDecision(false), additionalAuthorization, manager)` 包在 `hasRole` / `hasAnyRole` / `hasAllRoles` / `hasAuthority` / `hasAnyAuthority` / `hasAllAuthorities` / `authenticated` / `fullyAuthenticated` / `rememberMe` 外面；`permitAll`、`denyAll`、`anonymous` 不受影响。这正是 MFA 的挂载点。

## Request Authorization

`AuthorizationFilter` 是 7.x 的末端请求拦截器，替代 `FilterSecurityInterceptor`：

```java
public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain chain)
        throws ServletException, IOException {
    HttpServletRequest request = (HttpServletRequest) servletRequest;
    HttpServletResponse response = (HttpServletResponse) servletResponse;
    if (this.observeOncePerRequest && isApplied(request)) {
        chain.doFilter(request, response);
        return;
    }
    if (skipDispatch(request)) {
        chain.doFilter(request, response);
        return;
    }
    String alreadyFilteredAttributeName = getAlreadyFilteredAttributeName();
    request.setAttribute(alreadyFilteredAttributeName, Boolean.TRUE);
    try {
        AuthorizationResult result = this.authorizationManager.authorize(this::getAuthentication, request);
        this.eventPublisher.publishAuthorizationEvent(this::getAuthentication, request, result);
        if (result != null && !result.isGranted()) {
            throw new AuthorizationDeniedException("Access Denied", result);
        }
        chain.doFilter(request, response);
    }
    finally {
        request.removeAttribute(alreadyFilteredAttributeName);
    }
}
```

`getAuthentication()` 在上下文里没有 `Authentication` 时抛 `AuthenticationCredentialsNotFoundException`；正常情况下 `AnonymousAuthenticationFilter`（顺序 3700）会先补一个匿名令牌，所以走到 `AuthorizationFilter`（顺序 4200）时不会是 `null`。默认 `filterErrorDispatch=true`、`filterAsyncDispatch=true`、`observeOncePerRequest=false`：ERROR 与 ASYNC 派发默认也会再走授权，`observeOncePerRequest` 只在特殊包装场景才需要打开。

### authorizeHttpRequests Matching Semantics

`authorizeHttpRequests(...)` 构建的是 `RequestMatcherDelegatingAuthorizationManager`：按 DSL 注册顺序逐条匹配，第一条命中就返回，不再看后面的规则；如果没有任何 `RequestMatcher` 命中，返回 `DENY`。

```java
public @Nullable AuthorizationResult authorize(Supplier<? extends @Nullable Authentication> authentication,
        HttpServletRequest request) {
    for (RequestMatcherEntry<AuthorizationManager<? super RequestAuthorizationContext>> mapping : this.mappings) {
        RequestMatcher matcher = mapping.getRequestMatcher();
        MatchResult matchResult = matcher.matcher(request);
        if (matchResult.isMatch()) {
            AuthorizationManager<? super RequestAuthorizationContext> manager = mapping.getEntry();
            return manager.authorize(authentication,
                    new RequestAuthorizationContext(request, matchResult.getVariables()));
        }
    }
    return DENY;
}
```

由此有三个必须记住的结论：

1. **顺序敏感**：`.requestMatchers("/api/**").authenticated()` 写在 `.requestMatchers("/api/admin/**").hasRole("ADMIN")` 前面，后者永远不会被匹配；具体规则放前，`anyRequest()` 放最后。
2. **没有兜底就默认拒绝**：可以只写需要的几条规则而不写 `anyRequest()`；未命中的请求会被 `DENY`，不会像旧版那样意外放行。但显式写 `anyRequest().authenticated()` 或 `denyAll()` 更利于阅读。
3. **变量可用**：`PathPatternRequestMatcher` 的路径变量会放在 `RequestAuthorizationContext.getVariables()` 中，自定义 manager 可读取；普通 `hasRole` 等内置 manager 不使用变量。

`requestMatchers(...)` 在 7.x 统一走 `PathPatternRequestMatcher`（7.0 已移除 `AntPathRequestMatcher` / `MvcRequestMatcher`），路径相对于 `DispatcherServlet` 路径解析；Boot 自动提供的 `PathPatternRequestMatcher.Builder` 已把 `basePath` 设为 Servlet 路径，MVC 应用优先注入它：

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http, PathPatternRequestMatcher.Builder mvc) throws Exception {
    http
        .authorizeHttpRequests(authorize -> authorize
            .requestMatchers(mvc.matcher("/public/**")).permitAll()
            .requestMatchers(mvc.matcher(HttpMethod.POST, "/orders/**")).hasAuthority("order:write")
            .requestMatchers(mvc.matcher("/admin/**")).hasRole("ADMIN")
            .anyRequest().authenticated());
    return http.build();
}
```

<div style="text-align: center;">

![Spring Security 授权链路与异常分流](../img/security-authorization-chain.svg)

</div>

<p style="text-align: center;">图 1. 请求授权链路：AuthorizationFilter → RequestMatcherDelegatingAuthorizationManager（第一条匹配，无匹配即拒绝）→ AuthorizationManagerFactory 产出的 manager；拒绝异常由外层 ExceptionTranslationFilter 分流为 401 或 403。</p>

### Rejection to 401 / 403

`AuthorizationFilter` 抛出的 `AuthorizationDeniedException` 沿过滤链向上传，由排在前面的 `ExceptionTranslationFilter`（顺序 4000）捕获并分流：

- 当前 `Authentication` 为匿名或 remember-me → 包装成 `InsufficientAuthenticationException`，交给 `AuthenticationEntryPoint`（401 或跳登录页）；
- 已认证用户 → 交给 `AccessDeniedHandler`（默认 403）。

注意 `AuthorizationManager` 自己也可能在 `authorize` 内抛 `AuthorizationDeniedException`；`AuthorizationManagerBeforeMethodInterceptor` 会把它交给 `MethodAuthorizationDeniedHandler`，而请求侧最终仍由 `ExceptionTranslationFilter` 兜底，因此请求侧无论 manager 返回拒绝结果还是直接抛异常，对客户端表现一致。

## Method Security

```java
@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {
}
```

`@EnableMethodSecurity` 的默认属性：

| 属性 | 默认值 | 作用 |
| :-- | :-- | :-- |
| `prePostEnabled` | `true` | 启用 `@PreAuthorize` / `@PostAuthorize` / `@PreFilter` / `@PostFilter` |
| `securedEnabled` | `false` | 启用 `@Secured` |
| `jsr250Enabled` | `false` | 启用 `@RolesAllowed` / `@PermitAll` / `@DenyAll` |
| `proxyTargetClass` | `false` | JDK 动态代理优先；类无接口或需要代理类本身时设 `true` |
| `mode` | `PROXY` | Spring AOP 代理；`ASPECTJ` 走 AspectJ 织入 |
| `offset` | `0` | 多个 `@EnableMethodSecurity` 共存时调整通知顺序 |

拦截器装配：

- `AuthorizationManagerBeforeMethodInterceptor.preAuthorize()`：`@PreAuthorize`，调用前用 `PreAuthorizeAuthorizationManager` 求值；
- `AuthorizationManagerBeforeMethodInterceptor.secured()` / `jsr250()`：`@Secured` 与 JSR-250；
- `AuthorizationManagerAfterMethodInterceptor.postAuthorize()`：`@PostAuthorize`，调用后基于返回值求值；
- `PreFilterAuthorizationMethodInterceptor` / `PostFilterAuthorizationMethodInterceptor`：对集合参数/返回值逐元素过滤；
- `@AuthorizeReturnObject`（6.3 引入）：把方法返回值包装成带方法级鉴权 advice 的代理，适合把“返回值对象交给调用方后仍要校验”的场景。

拦截器的核心分支：

```java
AuthorizationResult result;
try {
    result = this.authorizationManager.authorize(this::getAuthentication, mi);
}
catch (AuthorizationDeniedException denied) {
    return handle(mi, denied);
}
if (result != null) {
    this.eventPublisher.publishAuthorizationEvent(this::getAuthentication, mi, result);
}
if (result != null && !result.isGranted()) {
    return handle(mi, result);
}
return proceed(mi);
```

`handle` 的逻辑：如果当前 `AuthorizationManager` 本身实现了 `MethodAuthorizationDeniedHandler`（例如 `PreAuthorizeAuthorizationManager`），调用它的 `handleDeniedInvocation`；否则交给默认的 `ThrowingMethodAuthorizationDeniedHandler`，重新抛出 `AuthorizationDeniedException`。`getAuthentication()` 在上下文中没有认证对象时抛 `AuthenticationCredentialsNotFoundException`，因此**未认证请求调用带 `@PreAuthorize` 的方法得到的是这个异常，而不是 403**。

表达式上下文由 `MethodSecurityExpressionHandler` 构建，常用内置对象：`authentication`、`principal`、`#参数名`、`#p0`、`@beanName`、`returnObject`（`@PostAuthorize`）、`filterObject`（`@PreFilter` / `@PostFilter`）。`@PreAuthorize("hasRole('ADMIN') or #userId == authentication.name")` 里的 `hasRole` 等方法来自 `MethodSecurityExpressionRoot`，角色前缀同样受 `AuthorizationManagerFactory` 影响。

方法安全的边界与 `@Transactional` 一致：

- **自调用不生效**：同类内部 `this.method()` 不经过代理；需要自调用时注入自身代理或拆分 Bean。
- **private / final 方法不被代理**：CGLIB 也无法代理 final 方法；`final` 类在 `proxyTargetClass=true` 时同样会失败。
- **接口上的注解**：默认会被代理类继承读取；如果接口与实现类注解冲突，以更具体的方法为准，建议只在一处声明。
- **测试**：`@WithMockUser` 放进上下文后直接调用代理 Bean；但自调用仍绕过拦截器，测试覆盖不到时不是“安全注解失效”，而是根本没过代理。

## Multi-Factor Authentication

7.0 把 MFA 纳入主框架，7.1 增加条件控制。开启方式：

```java
@Configuration
@EnableMultiFactorAuthentication(authorities = {
        FactorGrantedAuthority.PASSWORD_AUTHORITY,
        FactorGrantedAuthority.OTT_AUTHORITY
})
public class MfaConfig {
}
```

工作方式：

1. 认证提供者在认证成功时把“使用了哪种因素”写进 `Authentication.getAuthorities()`。已内置的因素常量在 `FactorGrantedAuthority`：`FACTOR_PASSWORD`、`FACTOR_OTT`、`FACTOR_WEBAUTHN`、`FACTOR_X509`、`FACTOR_SAML_RESPONSE`、`FACTOR_AUTHORIZATION_CODE`、`FACTOR_BEARER`、`FACTOR_CAS`。
2. `@EnableMultiFactorAuthentication` 的 `authorities` 指定“除普通权限外还必须具备哪些因素权限”。启用后，配置类会注册一个 `DefaultAuthorizationManagerFactory` Bean，把所有适用授权规则的额外条件挂上去。
3. 7.1 的 `when` 属性可以限定 MFA 触发条件（多个条件按 AND）；例如 `MultiFactorCondition.WEBAUTHN_REGISTERED` 表示只有用户注册了 WebAuthn 才要求 MFA，此时 `authorities()` 必须包含 `FactorGrantedAuthority.WEBAUTHN_AUTHORITY`，否则启动期配置校验抛 `IllegalArgumentException`。
4. 也可以用 `Customizer<AuthorizationManagerFactories.AdditionalRequiredFactorsBuilder<Object>>` Bean 做动态条件，例如只对 `admin` 用户要求第二个因素。

`RequiredFactor` 提供了“因素时效”语义：`RequiredFactor.builder().authority(...).validDuration(Duration.ofMinutes(10)).build()` 要求对应的 `FactorGrantedAuthority` 在有效时间窗口内签发；`AllRequiredFactorsAuthorizationManager` 负责校验所有必需因素（包含时效）。这适合“敏感操作要求 10 分钟内做过二次验证”的场景。

> [!WARNING]
> `additionalAuthorization` 只额外作用在 `hasRole` / `hasAnyRole` / `hasAllRoles` / `hasAuthority` / `hasAnyAuthority` / `hasAllAuthorities` / `authenticated` / `fullyAuthenticated` / `rememberMe` 上。`permitAll()`、`anonymous()`、`denyAll()` 不受 MFA 影响——把管理接口写成 `permitAll()` 不会触发多因素校验。另外，7.2.1 的响应式栈尚不支持 MFA，`@EnableMultiFactorAuthentication` 的 Javadoc 明确说明只影响 Servlet 与方法安全。

## Links

- [Security](/docs/CS/Framework/Spring/Security.md)
- [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)
- [Authentication](/docs/CS/Framework/Spring/Security/Authentication.md)
- [WebSecurity](/docs/CS/Framework/Spring/Security/WebSecurity.md)
- [Spring SpEL](/docs/CS/Framework/Spring/SpEL.md)

## References

1. [Spring Security Authorization](https://docs.spring.io/spring-security/reference/servlet/authorization/index.html)
2. [Spring Security Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
3. [Spring Security Multi-Factor Authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/mfa.html)
4. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)