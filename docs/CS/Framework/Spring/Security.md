## Introduction

[Spring Security](https://spring.io/projects/spring-security) 是 Spring 生态里负责**认证（Authentication）**与**授权（Authorization）**的框架：在 Servlet 应用里它表现为一条独立的过滤器链，在 WebFlux 里表现为一组 `WebFilter`，在方法调用上则回到 AOP 拦截器。它同时覆盖 OAuth 2.0 / OIDC 的客户端、资源服务器与授权服务器三种角色，以及测试支撑。

> [!NOTE]
> **版本基线：Spring Security 7.2.1 / Spring Boot 4.2.1 / Spring Framework 7.1.1**（2026-12-25 按 Maven Central 与源码核对）。
> 本页是枢纽页，只保留主干与阅读路线；机制细节拆到 `Security/` 与 `OAuth/` 子册，各子册以 7.2.1 源码为准。

### Version Evolution

5.x → 6.x → 7.x 的迁移，核心是**从“继承配置类 + 投票器”转向“声明 `SecurityFilterChain` + `AuthorizationManager`”**，并在 7.0 删除全部遗留 API：

| 能力 | 5.x（旧） | 6.x / 7.x（现行） |
| :-- | :-- | :-- |
| 配置入口 | 继承 `WebSecurityConfigurerAdapter` | 声明 `SecurityFilterChain` Bean |
| DSL 风格 | `and()` 链式拼接 | lambda DSL；`and()` 在 7.0 已移除 |
| 请求授权 | `authorizeRequests()` + `AccessDecisionManager` / `AccessDecisionVoter` | `authorizeHttpRequests()` + `AuthorizationManager`；7.0 移除 `authorizeRequests` |
| 末端拦截器 | `FilterSecurityInterceptor` | `AuthorizationFilter` |
| Context 读 | `SecurityContextPersistenceFilter`（读 + 自动写回） | `SecurityContextHolderFilter`（只读；保存必须显式调 `SecurityContextRepository.saveContext`） |
| 方法安全 | `@EnableGlobalMethodSecurity` | `@EnableMethodSecurity` |
| 请求匹配器 | `AntPathRequestMatcher` / `MvcRequestMatcher` | `PathPatternRequestMatcher`；7.0 移除旧匹配器 |
| 多因素认证 | 自行拼装 | 7.0 起一等公民：`@EnableMultiFactorAuthentication` + `FactorGrantedAuthority` |

### Release Notes 7.0 to 7.2

- **7.0（2025-11 GA，随 Boot 4）**：删除 `WebSecurityConfigurerAdapter`、`HttpSecurity.and()`、`authorizeRequests()`、`AntPathRequestMatcher` / `MvcRequestMatcher`、Password Grant、OpenSAML 4、`ApacheDsContainer`；把 Spring Authorization Server 与 Kerberos 并入主线；`AccessDecisionManager` / `AccessDecisionVoter` 迁到独立的 `spring-security-access` 模块；新增 `csrf.spa()`、`AuthorizationManagerFactory`、`FactorGrantedAuthority` 与 `Authentication.toBuilder()`。
- **7.1**：给 `@EnableMultiFactorAuthentication` 增加 `when()` 条件（多个条件按 AND 组合，支持 `WEBAUTHN_REGISTERED`）；7.0 引入的 `RequiredFactor`（支持 `authority` 与 `validDuration`）继续用于表达多因素要求与有效期。
- **7.2**：一次性令牌（OTT）的账号状态检查改为显式开启（`OneTimeTokenAuthenticationProvider` 预认证检查）；Reactive Resource Server DSL 新增 `authenticationSuccessHandler`；`SpringOpaqueTokenIntrospector` 与 `RestClientOpaqueTokenIntrospector` 显式发送 `Content-Type: application/x-www-form-urlencoded` 并新增 `setRequestBodyCustomizer`；CSP nonce 支持覆盖默认登录页与 WebAuthn 注册页。

## Module Map

7.x 的 Spring Security 由一组职责明确的 jar 组成，排错时先确认问题落在哪一层：

| 模块 | 职责 | 关键类型 |
| :-- | :-- | :-- |
| `spring-security-core` | 认证/授权抽象、密码编码、用户模型 | `Authentication`、`AuthenticationManager`、`AuthorizationManager`、`UserDetailsService`、`PasswordEncoder` |
| `spring-security-web` | Servlet 过滤链与 Web 防护 | `FilterChainProxy`、`AuthorizationFilter`、`ExceptionTranslationFilter`、`CsrfFilter` |
| `spring-security-config` | Java 配置 DSL | `HttpSecurity`、`ServerHttpSecurity`、`@EnableWebSecurity`、`@EnableMethodSecurity` |
| `spring-security-access` | 遗留访问决策 API 与 URL 工具 | `AccessDecisionManager`、`AccessDecisionVoter`（7.0 从 core 迁出，仅兼容） |
| `spring-security-crypto` | 密码哈希与密钥派生 | `BCryptPasswordEncoder`、`Argon2PasswordEncoder`、`DelegatingPasswordEncoder` |
| `spring-security-oauth2-core` / `-jose` | OAuth2 与 JOSE 基础模型 | `OAuth2AccessToken`、`Jwt`、`JwtDecoder`、`JWKSource` |
| `spring-security-oauth2-client` | OAuth2 / OIDC 客户端 | `ClientRegistration`、`OAuth2AuthorizedClientManager`、`OAuth2LoginAuthenticationFilter` |
| `spring-security-oauth2-resource-server` | Bearer Token 校验 | `BearerTokenAuthenticationFilter`、`NimbusJwtDecoder`、`SpringOpaqueTokenIntrospector` |
| `spring-security-oauth2-authorization-server` | 内置授权服务器（原 SAS，7.0 并入） | `RegisteredClient`、`AuthorizationServerSettings`、`JwtGenerator` |
| `spring-security-test` | 测试支撑 | `@WithMockUser`、`SecurityMockMvcRequestPostProcessors`、`SecurityMockServerConfigurers` |

## Request Flow

Servlet 应用的安全性由**一个物理 Filter**承担：Boot 把容器里的 `DelegatingFilterProxy` 注册到 `springSecurityFilterChain`，它再委托给 Spring 容器里的 `FilterChainProxy`；后者按顺序匹配第一条 `SecurityFilterChain`，命中后执行该链上的安全过滤器，未命中则直接放行到下一个 Servlet Filter。

<div style="text-align: center;">

![Spring Security 7 Servlet Filter Chain 主干](img/security-filter-chain.svg)

</div>

<p style="text-align: center;">图 1. Spring Security 7 Servlet Filter Chain 主干：DelegatingFilterProxy 把容器 Filter 桥接到 FilterChainProxy，后者按请求匹配 SecurityFilterChain，再依次穿过上下文加载、认证、异常翻译与授权节点。</p>

7.x 默认链上有两条主线要记住：

- **上下文主线**：`SecurityContextHolderFilter` 只从 `SecurityContextRepository` **加载**（延迟 Supplier），请求结束 `finally` 里一定 `clearContext()`；认证成功后由认证过滤器显式调用 `saveContext`，不再自动写回。
- **授权主线**：`ExceptionTranslationFilter` 包在 `AuthorizationFilter` 外层；下游抛出的 `AccessDeniedException` 在这里分流为 401（匿名 / remember-me 认证）或 403（已认证用户权限不足）。`AuthorizationFilter` 内部只做一件事：让 `AuthorizationManager` 给出 `AuthorizationResult`，非 null 且拒绝就抛 `AuthorizationDeniedException`。

过滤器的默认序号来自 `FilterOrderRegistration`（从 100 开始、每级 +100），`addFilterBefore` / `addFilterAfter` 只是相对定位；完整序号、防火墙与异常翻译细节见 [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)。

## Core Model

Spring Security 的认证模型可以压缩成四句话：

1. **身份载体**：`Authentication` 持 `principal`、`credentials`、`authorities`、`details`；未认证时 `isAuthenticated()` 为 `false`，由 `AuthenticationManager` 认证后返回可信实例。7.0 起提供 `toBuilder()` 与 `SimpleAuthentication.Builder`，便于在不丢自定义字段的前提下派生新实例。
2. **认证入口**：`AuthenticationManager` 通常实现为 `ProviderManager`，按 `supports()` 选择 `AuthenticationProvider`；`DaoAuthenticationProvider` 负责用户名密码，内部委托 `UserDetailsService` 与 `PasswordEncoder`。
3. **上下文存放**：`SecurityContextHolder` 默认 `MODE_THREADLOCAL`；异步 Servlet 请求靠 `WebAsyncManagerIntegrationFilter` 传播，WebFlux 则改放 Reactor `Context`。
4. **授权抽象**：`AuthorizationManager<T>` 接收 `Supplier<Authentication>` 与受保护对象，返回 `AuthorizationResult`（6.4 起），由 `AuthorizationManagers.allOf / anyOf / not` 组合；`DefaultAuthorizationManagerFactory` 提供 `hasRole` / `hasAuthority` / `authenticated` 等工厂方法并挂载可选的 MFA 追加条件。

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

注意返回类型是 `AuthorizationResult` 而不是旧文里常见的 `AuthorizationDecision`：`AuthorizationDecision` 是它的一个实现，`AuthorizationDeniedException` 也实现了 `AuthorizationResult`，因此异常本身可以携带拒绝原因。

## Configuration Model

一个 `SecurityFilterChain` Bean 就是一条独立过滤链；多条链按 `@Order` 排序，`FilterChainProxy` 取第一条 `matches(request)` 命中的链。`HttpSecurity` 是原型 Bean，`http.build()` 时把已装配的 Configurer 转成有序 Filter 列表。

```java
@Bean
@Order(2)
SecurityFilterChain apiSecurityFilterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated())
        .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(csrf -> csrf.disable())
        .oauth2ResourceServer(resourceServer -> resourceServer.jwt(Customizer.withDefaults()));
    return http.build();
}
```

几个 7.x 的默认值需要记清：

- `HttpSecurityConfiguration` 默认启用 `csrf`、`exceptionHandling`、`headers`、`sessionManagement`、`securityContext`、`requestCache`、`anonymous`、`servletApi`、`DefaultLoginPageConfigurer`、`logout`，并加入 `WebAsyncManagerIntegrationFilter`；只有容器里存在 `UrlBasedCorsConfigurationSource` Bean 时才自动启用 `cors`。
- `HttpSecurity` 本身**不默认启用** `formLogin()` / `httpBasic()`；Boot 4.2.1 的默认安全链才固定加上它们，并在用户声明任意 `SecurityFilterChain` Bean 时整体退让。
- `securityContext` 默认 `requireExplicitSave=true`，默认仓库是 `DelegatingSecurityContextRepository(RequestAttributeSecurityContextRepository, HttpSessionSecurityContextRepository)`：先看请求属性，再落到 `HttpSession`。
- CSRF 默认开启，默认 `HttpSessionCsrfTokenRepository`，只放行 GET / HEAD / TRACE / OPTIONS；前后端分离可改用 `csrf.spa()`，它切换为 `CookieCsrfTokenRepository.withHttpOnlyFalse()` + `SpaCsrfTokenRequestHandler`，并给登出挂上 `CsrfLogoutHandler`。
- 7.0 起请求匹配统一用 `PathPatternRequestMatcher`；Boot 还会自动提供 `PathPatternRequestMatcher.Builder`，其 `basePath` 取自 `DispatcherServlet` 路径，MVC 应用应优先注入它。

## Method Security and MFA

`@EnableMethodSecurity` 默认 `prePostEnabled=true`、`securedEnabled=false`、`jsr250Enabled=false`、`mode=PROXY`、`proxyTargetClass=false`。它注册 `AuthorizationManagerBeforeMethodInterceptor` / `AuthorizationManagerAfterMethodInterceptor` 与前后置过滤拦截器，把 `@PreAuthorize`、`@PostAuthorize`、`@PreFilter`、`@PostFilter`（以及可选的 `@Secured`、JSR-250）接到同一个 `AuthorizationManager` 抽象上。`@AuthorizeReturnObject` 可把返回值包装成带方法级鉴权的代理。

多因素认证在 7.0 进入主框架：认证提供者在成功时追加 `FactorGrantedAuthority`（如表单登录的 `FACTOR_PASSWORD`、一次性令牌的 `FACTOR_OTT`、WebAuthn 的 `FACTOR_WEBAUTHN`），`@EnableMultiFactorAuthentication(authorities = {...})` 则让 `DefaultAuthorizationManagerFactory` 给 `hasRole` / `hasAuthority` / `authenticated` 等结果追加“必须同时满足的因素”条件。它不是全局 filter：对 `permitAll()`、`anonymous()`、`denyAll()` 不生效；响应式栈在 7.2.1 尚不支持 MFA。

## OAuth

Spring Security 7.x 同时提供 OAuth 2.0 / OIDC 的三种角色，Spring Authorization Server 已并入主线，但 Maven 坐标仍是 `org.springframework.security:spring-security-oauth2-authorization-server`：

| 角色 | 核心能力 | 入口 |
| :-- | :-- | :-- |
| Client | 第三方登录、授权码 + PKCE、令牌获取/刷新、携带 Bearer Token 调下游 | `oauth2Login()`、`OAuth2AuthorizedClientManager` |
| Resource Server | 校验 JWT 或 opaque token，映射 `SCOPE_*` 与自定义权限 | `oauth2ResourceServer(jwt/opaqueToken)` |
| Authorization Server | 注册客户端、签发授权码 / access / refresh / ID token、OIDC 发现与登出 | `oauth2AuthorizationServer(...)`、`RegisteredClientRepository`、`JWKSource` |

协议本身（授权码、PKCE、令牌语义）见 [OAuth 2.0](/docs/CS/CN/HTTP/OAuth.md)；Spring 侧总览见 [OAuth](/docs/CS/Framework/Spring/OAuth.md)，三块实现分别见 [Client](/docs/CS/Framework/Spring/OAuth/Client.md)、[Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)、[Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md)、[OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)。

## Reactive Security

WebFlux 使用另一套栈：`@EnableWebFluxSecurity` + `ServerHttpSecurity` + `SecurityWebFilterChain`，入口是 `WebFilterChainProxy`。它同样“第一条匹配链生效”，但默认值与 Servlet 差异很大——`ServerHttpSecurity` 字段默认初始化 `new CsrfSpec()`，即默认启用 CSRF；`ServerHttpSecurityConfiguration` 不默认开表单登录或 HTTP Basic；`ServerSecurityContextRepository` 默认是 `WebSessionServerSecurityContextRepository`；认证信息放在 Reactor `Context` 里，通过 `ReactiveSecurityContextHolder` 读取。详见 [Reactive](/docs/CS/Framework/Spring/Security/Reactive.md)。

## Subpage Map

Security 子树按“入口 → 认证 → 授权 → Web 配置 → 响应式 → 测试”拆分，每册只深挖一个机制维度：

| 子册 | 回答的问题 |
| :-- | :-- |
| [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md) | 请求如何进入 `FilterChainProxy`、链如何匹配、Filter 顺序与上下文加载/清理、异常如何翻译 |
| [Authentication](/docs/CS/Framework/Spring/Security/Authentication.md) | `SecurityContextHolder` 策略、`ProviderManager` / `DaoAuthenticationProvider`、`UserDetailsService`、`PasswordEncoder` |
| [Authorization](/docs/CS/Framework/Spring/Security/Authorization.md) | `AuthorizationManager` / `AuthorizationResult`、请求与方法授权、`@EnableMethodSecurity` 与 MFA |
| [WebSecurity](/docs/CS/Framework/Spring/Security/WebSecurity.md) | `HttpSecurity` 默认装配、`authorizeHttpRequests`、CSRF / CORS / Headers / Session / Logout / HTTPS |
| [Reactive](/docs/CS/Framework/Spring/Security/Reactive.md) | `WebFilterChainProxy`、`ServerHttpSecurity`、Reactor Context、响应式方法安全 |
| [Testing](/docs/CS/Framework/Spring/Security/Testing.md) | `@WithMockUser` / `@WithUserDetails`、MockMvc 与 WebTestClient 的请求后处理器 |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [OAuth](/docs/CS/Framework/Spring/OAuth.md)
- [Spring MVC](/docs/CS/Framework/Spring/MVC.md)
- [Spring Session](/docs/CS/Framework/Spring/Session.md)
- [Spring WebFlux](/docs/CS/Framework/Spring/webflux.md)

## References

1. [Spring Security Reference](https://docs.spring.io/spring-security/reference/index.html)
2. [What's New in Spring Security 7.2](https://docs.spring.io/spring-security/reference/whats-new.html)
3. [Spring Security 7.0 Migration Guide](https://docs.spring.io/spring-security/reference/migration-7/index.html)
4. [Spring Security Source (7.2.1)](https://github.com/spring-projects/spring-security/tree/7.2.1)