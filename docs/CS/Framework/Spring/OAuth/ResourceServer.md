## Introduction

OAuth2 Resource Server 的职责只有一件：**保护本应用的 API，验证请求携带的 access token，并把 token 中的权限映射成 Spring Security 的 `GrantedAuthority`**。它不负责签发 token，也不发起授权；那是 [Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md) 与 [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md) 的职责。

本页按“入口过滤器 → JWT 解码与校验 → 权限转换 → Opaque Token → 多租户 → 异常处理 → 测试”展开。

> [!NOTE]
> **基线：Spring Security 7.2.1 / Spring Boot 4.2.1**（2026-12-25 核对）。源码来自 `spring-security-oauth2-resource-server` 与 `spring-security-oauth2-jose` 7.2.1。

## Bearer Token Resolution

开启资源服务器：

```java
http.oauth2ResourceServer(resourceServer -> resourceServer
    .jwt(Customizer.withDefaults()));
```

这条链会加入 `BearerTokenAuthenticationFilter`。它本身不校验 token，只做三件事：

1. 用 `BearerTokenResolver` 从请求中提取 token；
2. 把 token 交给 `AuthenticationManager`（`JwtAuthenticationProvider` 或 `OpaqueTokenAuthenticationProvider`）认证；
3. 认证成功后写入 `SecurityContext`，失败按 `AuthenticationEntryPoint` 返回 401。

默认 `DefaultBearerTokenResolver` 只读 `Authorization: Bearer <token>`：

- `allowFormEncodedBodyParameter` 默认 `false`（不允许 `access_token` 表单参数）；
- `allowUriQueryParameter` 默认 `false`（不允许 `?access_token=`，避免 token 进访问日志）；
- `bearerTokenHeaderName` 默认 `Authorization`。

```java
@Bean
BearerTokenResolver bearerTokenResolver() {
    DefaultBearerTokenResolver resolver = new DefaultBearerTokenResolver();
    resolver.setAllowUriQueryParameter(false);
    resolver.setAllowFormEncodedBodyParameter(false);
    return resolver;
}
```

如果前面有网关已经做完鉴权、把用户信息放进自定义头（如 `X-User-Id`、`X-Scopes`），正确做法是写一个自定义 `BearerTokenResolver` 或 `AuthenticationFilter` 转成 `Authentication`；**不要**同时保留资源服务器的 Bearer 过滤器又伪造 `Authorization` 头，否则会出现两套认证结果互相覆盖。

## JWT Resource Server

### Auto-configuration

Boot 配置只给 issuer 或 jwk-set 即可：

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
          # 或（无法访问发现端点时）jwk-set-uri: https://auth.example.com/oauth2/jwks
```

- **`issuer-uri`**：Boot 启动时访问 `/.well-known/openid-configuration` 取 `jwks_uri`（以及支持的签名算法），并用 `NimbusJwtDecoder.withIssuerLocation(issuer)` 构造 decoder，同时通过 `JwtValidators.createDefaultWithValidators(...)` 追加 `JwtIssuerValidator(issuer)`，即包含 `iss` 校验。
- **`jwk-set-uri`**：Boot 用 `NimbusJwtDecoder.withJwkSetUri(...)` 构造，未配置 `issuer-uri` / `audiences` / 额外 `OAuth2TokenValidator<Jwt>` 时使用 `JwtValidators.createDefault()`，**不包含** `iss` 校验；需要 `iss` 校验时补 `JwtIssuerValidator`（或直接配 `issuer-uri`），需要 `aud` 校验时配置 `audiences` 或提供额外 validator。
- **自定义 `JwtDecoder` Bean**：一旦容器里存在 `JwtDecoder`，Boot 自动配置退让；适合需要自定义 key、多个 JWK、代理或额外校验器的场景。

### What the default validators check

`JwtValidators.createDefault()` 在 7.2.1 里返回：

```java
public static OAuth2TokenValidator<Jwt> createDefault() {
    return new DelegatingOAuth2TokenValidator<>(Arrays.asList(JwtTypeValidator.jwt(), new JwtTimestampValidator(),
            new X509CertificateThumbprintValidator(
                    X509CertificateThumbprintValidator.DEFAULT_X509_CERTIFICATE_SUPPLIER)));
}
```

- **`JwtTypeValidator.jwt()`**：若 JWT header 带 `typ`，必须是 `JWT` / `at+jwt` 等可接受类型，防止把 ID Token 当 access token 用。
- **`JwtTimestampValidator`**：校验 `exp` 与 `nbf`，默认允许 60 秒时钟偏差（`DEFAULT_MAX_CLOCK_SKEW = 60s`）。
- **`X509CertificateThumbprintValidator`**：校验 `cnf`/`x5t#S256` 证书绑定（RFC 8705 mTLS 场景）；普通 Bearer token 没有该 claim 时直接通过。
- **不包含 `iss` 与 `aud`**：`createDefaultWithIssuer(issuer)` 才追加 `JwtIssuerValidator`；`aud` 默认不校验，多受众系统必须加 `JwtAudienceValidator`（7.2.1 中的 `org.springframework.security.oauth2.jwt.JwtAudienceValidator`）并显式设置允许的 audience，否则同一签发方给别的服务签发的 token 也能访问本 API。

自定义 decoder 的完整写法：

```java
@Bean
JwtDecoder jwtDecoder() {
    NimbusJwtDecoder decoder = NimbusJwtDecoder.withJwkSetUri("https://auth.example.com/oauth2/jwks")
        .jwsAlgorithm(SignatureAlgorithm.RS256)
        .build();
    OAuth2TokenValidator<Jwt> validator = new DelegatingOAuth2TokenValidator<>(
        JwtValidators.createDefaultWithIssuer("https://auth.example.com"),
        jwt -> jwt.getAudience().contains("orders-api")
            ? OAuth2TokenValidatorResult.success()
            : OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "aud mismatch", null)));
    decoder.setJwtValidator(validator);
    return decoder;
}
```

注意 `withJwkSetUri(...).jwsAlgorithm(...)` 只会在**显式指定算法**时才约束算法集合；如果不指定，decoder 会按 JWK Set 中 `alg` 或 key 类型选择。生产上建议明确列出允许的签名算法，防止算法降级。

### Authorities conversion

`JwtAuthenticationProvider` 默认用 `JwtAuthenticationConverter`，内部 `JwtGrantedAuthoritiesConverter` 的默认行为：

- 读取 `scope` 与 `scp` 两个 claim（按顺序取第一个存在的）；
- 按空格切分 scope 字符串；
- 每个 scope 加 `SCOPE_` 前缀作为 `GrantedAuthority`。

因此：

```java
http.authorizeHttpRequests(authorize -> authorize
    .requestMatchers(HttpMethod.GET, "/orders/**").hasAuthority("SCOPE_order:read")
    .anyRequest().authenticated());
```

如果要使用 `hasRole("ADMIN")` 或基于自定义 claim：

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter authorities = new JwtGrantedAuthoritiesConverter();
    authorities.setAuthoritiesClaimName("roles");    // 读取 roles claim
    authorities.setAuthorityPrefix("ROLE_");          // 转成 ROLE_ 前缀
    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(authorities);
    converter.setPrincipalClaimName("preferred_username");
    return converter;
}
```

对应配置：

```java
http.oauth2ResourceServer(resourceServer -> resourceServer
    .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter())));
```

如果 token 同时带 `scope` 和业务 `roles`，可以组合多个 `JwtGrantedAuthoritiesConverter`（例如自定义 `Converter<Jwt, AbstractAuthenticationToken>` 先跑默认 scope 转换，再合并 roles）。

### `aud` and multi-tenant

单租户服务配置 `issuer-uri` + 审计 `aud` 即可。多租户（每个租户一个 issuer）用 `JwtIssuerAuthenticationManagerResolver`：

```java
@Bean
SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    JwtIssuerAuthenticationManagerResolver resolver =
        JwtIssuerAuthenticationManagerResolver.fromTrustedIssuers(
            "https://tenant-a.example.com", "https://tenant-b.example.com");
    http.oauth2ResourceServer(resourceServer ->
        resourceServer.authenticationManagerResolver(resolver));
    http.authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated());
    return http.build();
}
```

`fromTrustedIssuers` 只接受白名单里的 issuer，并为每个 issuer 懒创建 `JwtDecoder`（拉取各自的 JWK Set）；**不要**用未经验证的 `iss` 值直接拼接 JWK Set URL，否则攻击者可以让资源服务器访问任意地址（SSRF）或信任伪造的签发者。

<div style="text-align: center;">

![OAuth2 Resource Server JWT 与 Opaque Token 校验](../img/oauth-resource-server.svg)

</div>

<p style="text-align: center;">图 1. Resource Server 校验路径：BearerTokenAuthenticationFilter 提取 token；JWT 路径经 NimbusJwtDecoder 本地验签与默认校验器，opaque 路径经 OpaqueTokenIntrospector 远程内省，统一转换成 Authentication 后交给 AuthorizationFilter。</p>

## Opaque Token Resource Server

不是所有 token 都是 JWT。自省型 token（随机串）需要资源服务器拿客户端凭证去授权服务器的 introspection 端点（RFC 7662）查询 token 是否有效、对应哪些 scope。

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        opaquetoken:
          introspection-uri: https://auth.example.com/oauth2/introspect
          client-id: orders-api
          client-secret: ${INTROSPECTION_SECRET}
```

```java
http.oauth2ResourceServer(resourceServer -> resourceServer
    .opaqueToken(opaque -> opaque.introspector(opaqueTokenIntrospector())));
```

- **`SpringOpaqueTokenIntrospector`**：基于 `RestClient`（7.x 重构）实现，构造方式有 `new SpringOpaqueTokenIntrospector(introspectionUri, clientId, clientSecret)`、`new SpringOpaqueTokenIntrospector(introspectionUri, RestOperations)`，或通过 `SpringOpaqueTokenIntrospector.withIntrospectionUri(...).clientId(...).clientSecret(...).build()`。7.2 起请求体使用 `Content-Type: application/x-www-form-urlencoded`（RFC 7662 要求），并可用 `setRequestEntityConverter` 定制。
- **`RestClientOpaqueTokenIntrospector`**：可复用现有 `RestClient` 的构造方式，通过 `withIntrospectionUri`、`setRequestBodyCustomizer` 调整请求，适合需要统一代理、超时、重试配置的工程。
- **响应映射**：默认转换器是 `OpaqueTokenAuthenticationProvider::convert`，把 `active=true` 的 introspection 结果转成 `BearerTokenAuthentication`；introspector 负责把 `scope` 字段按空格切分并映射为 `SCOPE_` 前缀权限。需要自定义 principal 或权限（例如从 `username`、`groups` 构造）时，提供 `OpaqueTokenAuthenticationConverter`。
- **性能与可用性**：每个带 token 的请求都会调用 introspection；授权服务器变慢或不可用会直接放大到所有 API 请求。生产上至少要做：内省结果短时缓存（按 token 哈希，TTL 不超过 token 剩余有效期）、HTTP 客户端超时与熔断、必要时降级策略（不得在失败时默认放行）。

## Error Handling

资源服务器的错误分为三类，默认行为各不相同：

| 场景 | 默认入口/处理器 | 响应 |
| :-- | :-- | :-- |
| 缺少 Bearer 头、token 解析/验签/校验失败 | `BearerTokenAuthenticationEntryPoint` | 401 + `WWW-Authenticate: Bearer error="invalid_token", ...` |
| 认证成功但 scope/authority 不足 | `BearerTokenAccessDeniedHandler` | 403 + `WWW-Authenticate: Bearer error="insufficient_scope", ...` |
| 认证成功但访问被 `AuthorizationFilter` 拒绝 | `AccessDeniedHandler` 默认 403 | 403 |

```java
http.oauth2ResourceServer(resourceServer -> resourceServer
    .jwt(Customizer.withDefaults())
    .authenticationEntryPoint(new BearerTokenAuthenticationEntryPoint())
    .accessDeniedHandler(new BearerTokenAccessDeniedHandler()));
```

- 返回 `invalid_token` 时，`WWW-Authenticate` 头可以带 `error_description`，但不要把内部异常栈或 JWK URL 暴露出去。
- 401 与 403 的区分对客户端重试逻辑很关键：401 表示 token 缺失/失效，应重新获取 token；403 表示 token 有效但权限不足，重试没有意义。
- 如果前置网关已经返回了 401/403，确保网关不要把这些响应改写成 200；后端资源服务器直接对外时，按上述默认入口即可。

## Reactive Resource Server

WebFlux 下的配置几乎对称：

```java
@Bean
SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
    return http
        .csrf(ServerHttpSecurity.CsrfSpec::disable)
        .authorizeExchange(exchange -> exchange
            .pathMatchers("/api/orders/**").hasAuthority("SCOPE_order:read")
            .anyExchange().authenticated())
        .oauth2ResourceServer(resourceServer -> resourceServer
            .jwt(Customizer.withDefaults()))
        .build();
}
```

差异点：

- 过滤器是 `ServerBearerTokenAuthenticationFilter`，`AuthenticationManager` 是 `ReactiveAuthenticationManager`（`ReactiveJwtAuthenticationManager` / `ReactiveOpaqueTokenAuthenticationManager`）；
- 7.2.1 的 Reactive Resource Server DSL 新增 `authenticationSuccessHandler`，可以在认证成功后插入审计或指标逻辑，而不必再写额外 WebFilter；
- `ServerBearerTokenAuthenticationConverter` 同样默认只读取 `Authorization: Bearer` 头；
- 多租户用 `JwtIssuerReactiveAuthenticationManagerResolver`；
- 自定义 `ReactiveOpaqueTokenIntrospector`（7.2.1 的实现是 `SpringReactiveOpaqueTokenIntrospector`，支持 `withIntrospectionUri(...).build()` 构造），行为与 Servlet 版一致。

## Testing JWT Resource Server

`spring-security-test` 里的 `jwt()` 后处理器可以绕过真实签发与解码，直接构造认证对象：

```java
mockMvc.perform(get("/orders/1").with(jwt()
        .jwt(jwt -> jwt.claim("scope", "order:read").claim("sub", "alice"))))
       .andExpect(status().isOk());

mockMvc.perform(get("/admin").with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_admin"))))
       .andExpect(status().isForbidden());
```

注意 `jwt()` 会跳过 `JwtDecoder` 的验签与自定义 validator；如果测试目标是“过期 token 被拒”“错误 audience 被拒”，需要直接用 `NimbusJwtDecoder` + 真实签名密钥构造 token 做集成测试，或者对 `JwtDecoder` 做单元测试，而不是用 `jwt()` 后处理器。

## Links

- [OAuth](/docs/CS/Framework/Spring/OAuth.md)
- [Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md)
- [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md)
- [Security / Authorization](/docs/CS/Framework/Spring/Security/Authorization.md)
- [Security / Testing](/docs/CS/Framework/Spring/Security/Testing.md)

## References

1. [Spring Security OAuth2 Resource Server](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html)
2. [Spring Security JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
3. [Spring Security Opaque Token](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/opaque-token.html)
4. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)