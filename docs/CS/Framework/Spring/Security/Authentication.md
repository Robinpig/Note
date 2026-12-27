## Introduction

认证回答“你是谁”。Spring Security 把认证拆成三个可替换的协作方：

- `AuthenticationManager`：入口，接收未认证的 `Authentication`，返回已认证的 `Authentication` 或抛 `AuthenticationException`；
- `AuthenticationProvider`：具体认证方式（用户名密码、JWT、OAuth2、一次性令牌等），由 `AuthenticationManager` 按 `supports()` 选择；
- `UserDetailsService` / `PasswordEncoder`：用户名密码场景里“取用户”和“验密码”的两个扩展点。

本页从 `SecurityContextHolder` 讲到 `DaoAuthenticationProvider`，最后落到密码编码器的 7.2.1 默认值。

> [!NOTE]
> **源码基线：Spring Security 7.2.1**（2026-12-25 核对）。源码片段摘自 7.2.1，只保留文件路径，不写行号。

![SecurityContextHolder 与 SecurityContext](../img/security-context-holder.svg)

<p style="text-align: center;">图 1. SecurityContextHolder 默认按线程持有 SecurityContext，SecurityContext 再持有 Authentication；请求结束后由 SecurityContextHolderFilter 清理。</p>

## SecurityContextHolder and Authentication

`SecurityContextHolder` 不存储用户，它只负责**按策略存取 `SecurityContext`**。`SecurityContext` 里通常只有一个 `Authentication`。默认策略是 `MODE_THREADLOCAL`，对应 `ThreadLocalSecurityContextHolderStrategy`：

```java
public interface SecurityContextHolderStrategy {

    void clearContext();

    SecurityContext getContext();

    default Supplier<SecurityContext> getDeferredContext() {
        return this::getContext;
    }

    void setContext(SecurityContext context);

    default void setDeferredContext(Supplier<SecurityContext> deferredContext) {
        setContext(deferredContext.get());
    }

    SecurityContext createEmptyContext();
}
```

7.x 默认使用 `SecurityContextHolderFilter`，它会调用 `setDeferredContext(...)` 存一个 Supplier，直到第一次 `getContext()` 或 `getAuthentication()` 才真正触发 `SecurityContextRepository.loadDeferredContext(request)`；因此“未认证且不需要读上下文”的请求不会提前创建 `HttpSession`。

`Authentication` 在 7.2.1 的形状：

```java
public interface Authentication extends Principal, Serializable {

    Collection<? extends GrantedAuthority> getAuthorities();

    @Nullable Object getCredentials();

    @Nullable Object getDetails();

    @Nullable Object getPrincipal();

    boolean isAuthenticated();

    void setAuthenticated(boolean isAuthenticated) throws IllegalArgumentException;

    default Builder<?> toBuilder() {
        return new SimpleAuthentication.Builder(this);
    }
}
```

使用要点：

- **未认证请求**用 `UsernamePasswordAuthenticationToken.unauthenticated(principal, credentials)` 或 `new UsernamePasswordAuthenticationToken(...)`；**已认证结果**用 `authenticated(...)` 工厂或 provider 构造，不要自己 new 一个然后 `setAuthenticated(true)`——这等于绕过认证器伪造身份。
- `credentials` 只是“证明材料”（通常是密码），认证成功后若结果实现 `CredentialsContainer`，`ProviderManager` 会按 `eraseCredentialsAfterAuthentication`（默认 `true`）擦除它，避免密码在会话里长期驻留。
- 7.0 起 `Authentication` 增加 `toBuilder()`，`SimpleAuthentication` 是默认实现；7.2 的 MFA 登录正是靠它把“本次认证的权限”和“已有会话的权限”合并，而不是直接覆盖。
- `getAuthorities()` 返回 `GrantedAuthority` 集合；角色通常以 `ROLE_` 为前缀（`hasRole("ADMIN")` 对应 `ROLE_ADMIN`），权限字符串不加前缀（`hasAuthority("report:read")`）。

## AuthenticationManager and ProviderManager

`AuthenticationManager` 只有一个方法：

```java
public interface AuthenticationManager {

    Authentication authenticate(Authentication authentication) throws AuthenticationException;
}
```

默认实现 `ProviderManager` 的行为值得逐行理解，它决定了“认证失败时到底试了几个 provider、抛哪个异常”：

```java
for (AuthenticationProvider provider : getProviders()) {
    if (!provider.supports(toTest)) {
        continue;
    }
    // ...
    try {
        result = provider.authenticate(authentication);
        if (result != null) {
            copyDetails(authentication, result);
            break;
        }
    }
    catch (AccountStatusException ex) {
        prepareException(ex, authentication);
        // ...
        throw ex;
    }
    catch (InternalAuthenticationServiceException ex) {
        prepareException(ex, authentication);
        // ...
        throw ex;
    }
    catch (AuthenticationException ex) {
        ex.setAuthenticationRequest(authentication);
        // ...
        lastException = ex;
    }
}
```

由此得到几条排错规则：

- `supports(toTest)` 不匹配的 provider 直接跳过；如果你自定义的 `AuthenticationProvider` 没覆盖 `supports`，它永远不会被调用。
- `AccountStatusException`（`DisabledException`、`LockedException`、`AccountExpiredException`、`CredentialsExpiredException`）与 `InternalAuthenticationServiceException` **立即上抛**，不再轮询下一个 provider，避免把禁用/锁定账号当作普通密码错误继续尝试。
- 其它 `AuthenticationException`（典型是 `BadCredentialsException`）记住最后一个，继续尝试后续 provider；全部失败且没有 parent 结果时抛最后一个，若一个都没有则抛 `ProviderNotFoundException`。
- `parent` 是 `ProviderManager` 的父级（通常由 `AuthenticationManagerBuilder` 的 `parentAuthenticationManager` 注入）；子级全部失败后会再问 parent，parent 成功时不再重复发布 `AuthenticationSuccessEvent`。
- 认证成功后，若 `eraseCredentialsAfterAuthentication=true` 且结果实现 `CredentialsContainer`，会调用 `eraseCredentials()`；然后通过 `AuthenticationEventPublisher` 发布成功/失败事件。默认发布器是 `DefaultAuthenticationEventPublisher`，它把常见异常映射为具体事件（如 `AuthenticationFailureBadCredentialsEvent`），也可以替换成自己的 Bean。

## AbstractAuthenticationProcessingFilter

表单登录、HTTP Basic、OAuth2 登录、OIDC 登录等认证过滤器都继承 `AbstractAuthenticationProcessingFilter`。它的 `doFilter` 是认证流程的骨架：

```java
Authentication authenticationResult = attemptAuthentication(request, response);
if (authenticationResult == null) {
    if (this.continueChainWhenNoAuthenticationResult) {
        chain.doFilter(request, response);
        return;
    }
    return;
}
Authentication current = this.securityContextHolderStrategy.getContext().getAuthentication();
if (shouldPerformMfa(current, authenticationResult)) {
    authenticationResult = authenticationResult.toBuilder()
        .authorities((a) -> {
            Set<String> newAuthorities = a.stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.toUnmodifiableSet());
            for (GrantedAuthority currentAuthority : current.getAuthorities()) {
                if (!newAuthorities.contains(currentAuthority.getAuthority())) {
                    a.add(currentAuthority);
                }
            }
        })
        .build();
}
this.sessionStrategy.onAuthentication(authenticationResult, request, response);
if (this.continueChainBeforeSuccessfulAuthentication) {
    chain.doFilter(request, response);
}
successfulAuthentication(request, response, chain, authenticationResult);
```

`successfulAuthentication` 才是“登录成功并记住状态”的地方：

```java
protected void successfulAuthentication(HttpServletRequest request, HttpServletResponse response, FilterChain chain,
        Authentication authResult) throws IOException, ServletException {
    SecurityContext context = this.securityContextHolderStrategy.createEmptyContext();
    context.setAuthentication(authResult);
    this.securityContextHolderStrategy.setContext(context);
    this.securityContextRepository.saveContext(context, request, response);
    this.rememberMeServices.loginSuccess(request, response, authResult);
    if (this.eventPublisher != null) {
        this.eventPublisher.publishEvent(new InteractiveAuthenticationSuccessEvent(authResult, this.getClass()));
    }
    this.successHandler.onAuthenticationSuccess(request, response, authResult);
}
```

对照 [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md) 的 `SecurityContextHolderFilter`：后者只负责清理，**真正把登录态写进仓库的是这里**。自定义认证过滤器如果自己设置 `SecurityContextHolder` 却忘了 `saveContext`，会出现“当次请求有登录态、下一次请求又变成匿名”的现象。失败分支 `unsuccessfulAuthentication` 会先清空上下文，再调用 `rememberMeServices.loginFail` 与 `failureHandler`。

`AbstractAuthenticationProcessingFilter` 在 7.2.1 还多了两个与 MFA 相关的开关：`mfaEnabled` 决定是否合并已有权限；`continueChainWhenNoAuthenticationResult` 允许 `attemptAuthentication` 返回 `null` 时继续走后续过滤器（例如某些只做前置校验的认证方式）。

<div style="text-align: center;">

![Spring Security 认证主流程](../img/security-authentication-flow.svg)

</div>

<p style="text-align: center;">图 2. 认证主流程：表单登录过滤器 → ProviderManager → DaoAuthenticationProvider，成功分支显式保存 SecurityContext，失败分支清理上下文并交给失败处理器。</p>

## Username and Password

### DaoAuthenticationProvider

7.2.1 的 `DaoAuthenticationProvider` **只有一个公开构造函数**：

```java
public DaoAuthenticationProvider(UserDetailsService userDetailsService) {
    Assert.notNull(userDetailsService, "userDetailsService cannot be null");
    this.userDetailsService = userDetailsService;
}
```

没有无参构造，也不再允许“先 new 再 setUserDetailsService”；迁移旧代码时直接用构造器注入，或交给 `AuthenticationManagerBuilder.userDetailsService(...)` 自动装配。

`retrieveUser` 在用户不存在时做了时序攻击缓解：

```java
protected final UserDetails retrieveUser(String username, UsernamePasswordAuthenticationToken authentication)
        throws AuthenticationException {
    prepareTimingAttackProtection();
    try {
        UserDetails loadedUser = this.getUserDetailsService().loadUserByUsername(username);
        if (loadedUser == null) {
            throw new InternalAuthenticationServiceException(
                    "UserDetailsService returned null, which is an interface contract violation");
        }
        return loadedUser;
    }
    catch (UsernameNotFoundException ex) {
        mitigateAgainstTimingAttack(authentication);
        throw ex;
    }
    catch (InternalAuthenticationServiceException ex) {
        throw ex;
    }
    catch (Exception ex) {
        throw new InternalAuthenticationServiceException(ex.getMessage(), ex);
    }
}
```

两个细节：`UserDetailsService` 找不到用户时应抛 `UsernameNotFoundException`，抛别的异常或返回 `null` 会被当成内部错误（通常表现为 500 而不是 401）；`mitigateAgainstTimingAttack` 会用预编码的假密码再跑一次 `PasswordEncoder.matches`，让“用户不存在”和“密码错误”的耗时更接近，降低用户名枚举风险。

密码校验本身在 `additionalAuthenticationChecks`：

```java
String presentedPassword = authentication.getCredentials().toString();
if (!this.passwordEncoder.get().matches(presentedPassword, userDetails.getPassword())) {
    throw new BadCredentialsException(this.messages
        .getMessage("AbstractUserDetailsAuthenticationProvider.badCredentials", "Bad credentials"));
}
```

7.x 还支持在认证成功前做两件额外检查：

- **泄露密码检查**：设置 `CompromisedPasswordChecker` 后，`createSuccessAuthentication` 会先检查明文密码是否已泄露；命中则抛 `CompromisedPasswordException`。Web 模块提供 `HaveIBeenPwnedRestApiPasswordChecker`，也可自定义实现。
- **编码自动升级**：如果配置了 `UserDetailsPasswordService` 且当前编码满足 `PasswordEncoder.upgradeEncoding(encodedPassword)`，会用新编码重新 `encode` 并调用 `updatePassword(user, newPassword)`，实现 `{bcrypt}` → 更强算法的平滑迁移。

### UserDetailsService

`UserDetailsService` 只有一个方法：

```java
public interface UserDetailsService {

    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```

`UserDetails` 的职责是承载账号状态与权限，供 `AbstractUserDetailsAuthenticationProvider` 在密码校验前后检查：

| 方法 | 不满足时抛出的异常 |
| :-- | :-- |
| `isEnabled()` | `DisabledException` |
| `isAccountNonLocked()` | `LockedException` |
| `isAccountNonExpired()` | `AccountExpiredException` |
| `isCredentialsNonExpired()` | `CredentialsExpiredException` |
| `getPassword()` / `getUsername()` / `getAuthorities()` | 后续密码或权限处理使用 |

常见实现：

| 实现 | 说明 |
| :-- | :-- |
| `InMemoryUserDetailsManager` | 内存用户，适合示例与测试；同时实现 `UserDetailsManager`（支持增删改） |
| `JdbcUserDetailsManager` | 基于 JDBC 的标准用户/权限表，支持用户管理 |
| `JdbcDaoImpl` | 只读 JDBC 查询，默认表结构为 `users` / `authorities` |
| `MapReactiveUserDetailsService` | 响应式栈的内存实现，返回 `Mono<UserDetails>` |

自定义实现时要保证：按登录名精确查询（注意大小写与前后空格策略）、把 `ROLE_` 前缀加到角色权限上、不要在 `UserDetails` 里放可变集合后被并发修改；密码字段只返回编码后的值。

### PasswordEncoder

```java
public interface PasswordEncoder {

    String encode(CharSequence rawPassword);

    boolean matches(CharSequence rawPassword, String encodedPassword);

    default boolean upgradeEncoding(String encodedPassword) {
        return false;
    }
}
```

`PasswordEncoderFactories.createDelegatingPasswordEncoder()` 是 Spring Security 的默认工厂，它把 `{id}` 前缀映射到不同实现，默认 `encodingId = "bcrypt"`：

```java
String encodingId = "bcrypt";
Map<String, PasswordEncoder> encoders = new HashMap<>();
encoders.put(encodingId, new BCryptPasswordEncoder());
encoders.put("ldap", new org.springframework.security.crypto.password.LdapShaPasswordEncoder());
encoders.put("MD4", new org.springframework.security.crypto.password.Md4PasswordEncoder());
encoders.put("MD5", new org.springframework.security.crypto.password.MessageDigestPasswordEncoder("MD5"));
encoders.put("noop", org.springframework.security.crypto.password.NoOpPasswordEncoder.getInstance());
encoders.put("pbkdf2", Pbkdf2PasswordEncoder.defaultsForSpringSecurity_v5_5());
encoders.put("pbkdf2@SpringSecurity_v5_8", Pbkdf2PasswordEncoder.defaultsForSpringSecurity_v5_8());
encoders.put("scrypt", SCryptPasswordEncoder.defaultsForSpringSecurity_v4_1());
encoders.put("scrypt@SpringSecurity_v5_8", SCryptPasswordEncoder.defaultsForSpringSecurity_v5_8());
encoders.put("SHA-1", new org.springframework.security.crypto.password.MessageDigestPasswordEncoder("SHA-1"));
encoders.put("SHA-256", new org.springframework.security.crypto.password.MessageDigestPasswordEncoder("SHA-256"));
encoders.put("sha256", new org.springframework.security.crypto.password.StandardPasswordEncoder());
encoders.put("argon2", Argon2PasswordEncoder.defaultsForSpringSecurity_v5_2());
encoders.put("argon2@SpringSecurity_v5_8", Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8());
return new DelegatingPasswordEncoder(encodingId, encoders);
```

几个容易讲错的地方：

- 默认算法是 **BCrypt**，不是 Argon2；`{bcrypt}` 是默认编码 ID。
- 默认工厂里的 `argon2` / `scrypt` 实现就是 Spring Security 自带的 `Argon2PasswordEncoder` / `SCryptPasswordEncoder`（Argon2 默认走 BouncyCastle 实现），**不是 Password4j**。Password4j 实现位于 `org.springframework.security.crypto.password4j` 包（如 `Argon2Password4jPasswordEncoder`、`ScryptPassword4jPasswordEncoder`、`BcryptPassword4jPasswordEncoder`），需要单独引入并替换编码器，不是默认工厂的一部分。
- `DelegatingPasswordEncoder` 匹配时按存储值的 `{id}` 选实现，因此可以同时存在旧 MD5 / 新 bcrypt 的存量密码；`upgradeEncoding` 对默认编码返回 `false`，只有显式配置的编码器（如更高 cost 的 BCrypt）才可能返回 `true`。
- `{noop}` 只用于迁移前临时对照，生产禁用；`MD4` / `MD5` / `SHA-1` / `StandardPasswordEncoder` 也都不应作为新密码算法。
- `DaoAuthenticationProvider` 默认使用 `PasswordEncoderFactories::createDelegatingPasswordEncoder` 的惰性 Supplier；如果容器里有 `PasswordEncoder` Bean，`HttpSecurityConfiguration` 会通过 `LazyPasswordEncoder` 优先使用它，而不是工厂默认值。

## Reactive Authentication

WebFlux 里没有 `ProviderManager` 的同步阻塞语义，认证入口是 `ReactiveAuthenticationManager.authenticate(Authentication)`，返回 `Mono<Authentication>`。常见实现：

- `UserDetailsRepositoryReactiveAuthenticationManager`：委托 `ReactiveUserDetailsService`（如 `MapReactiveUserDetailsService`）与 `PasswordEncoder`，对应 Servlet 的 `DaoAuthenticationProvider`；
- `ReactiveAuthenticationManagerAdapter`：把同步 `AuthenticationManager` 适配成响应式，适合复用既有 provider；
- 资源服务器侧有 `JwtReactiveAuthenticationManager` / `OpaqueTokenReactiveAuthenticationManager`，分别对应 Servlet 的 `JwtAuthenticationProvider` / `OpaqueTokenAuthenticationProvider`。

筛选顺序与上下文存储的差异见 [Reactive](/docs/CS/Framework/Spring/Security/Reactive.md)。

## Links

- [Security](/docs/CS/Framework/Spring/Security.md)
- [Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)
- [Authorization](/docs/CS/Framework/Spring/Security/Authorization.md)
- [Testing](/docs/CS/Framework/Spring/Security/Testing.md)
- [Spring Session](/docs/CS/Framework/Spring/Session.md)

## References

1. [Spring Security Servlet Authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/index.html)
2. [Spring Security Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
3. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)