## Introduction

Spring Authorization Server（SAS）在 **Spring Security 7.0 / Boot 4 起已并入 Spring Security 主线**，实现 OAuth 2.1 与 OpenID Connect 1.0 的授权服务器职责：客户端注册、授权端点、令牌签发、令牌内省与撤销、设备授权、PAR、动态客户端注册，以及 OIDC 的发现文档、UserInfo 与登出端点。

本页按“装配方式 → 端点与默认值 → 设置项 → 令牌生成与定制 → 持久化 → 安全边界”展开。

> [!NOTE]
> **基线：Spring Security 7.2.1 / Spring Boot 4.2.1**（2026-12-25 核对）。源码来自 `spring-security-oauth2-authorization-server` 7.2.1 与 `spring-security-config` 7.2.1。

## Dependency and Package Moves

Maven 坐标不变：

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-oauth2-authorization-server</artifactId>
</dependency>
```

版本由 Spring Security BOM 管理（7.2.1），**不再有独立的 2.x GA 版本线**。7.x 的包名迁移：

| 类 | 7.x 包名 |
| :-- | :-- |
| `OAuth2AuthorizationServerConfiguration` | `org.springframework.security.config.annotation.web.configuration` |
| `OAuth2AuthorizationServerConfigurer` | `org.springframework.security.config.annotation.web.configurers.oauth2.server.authorization` |
| `OAuth2AuthorizationServerConfigurer` 的 `with(...)` 用法 | 已移除；统一用 `http.oauth2AuthorizationServer(...)` DSL |

网上大量 6.x 及更早的示例仍使用旧包名或 `.with(new OAuth2AuthorizationServerConfigurer(), ...)`，在 7.2.1 下无法编译。

## Filter Chain Assembly

### Minimal configuration

`OAuth2AuthorizationServerConfiguration` 本身就是一份可直接 `@Import` 的最小配置：

```java
@Configuration(proxyBeanMethods = false)
public class OAuth2AuthorizationServerConfiguration {

    @Bean
    @Order(Ordered.HIGHEST_PRECEDENCE)
    public SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            .oauth2AuthorizationServer(Customizer.withDefaults())
            .authorizeHttpRequests((authorize) ->
                authorize.anyRequest().authenticated()
            );
        return http.build();
    }
}
```

但生产应用通常需要 OIDC 与自定义登录页，7.2 文档推荐的写法是两条链：

```java
@Configuration
@EnableWebSecurity
public class AuthorizationServerConfig {

    @Bean
    @Order(Ordered.HIGHEST_PRECEDENCE)
    SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            .oauth2AuthorizationServer(authorizationServer -> {
                http.securityMatcher(authorizationServer.getEndpointsMatcher());
                authorizationServer.oidc(Customizer.withDefaults());
            })
            .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated())
            .exceptionHandling(ex -> ex.defaultAuthenticationEntryPointFor(
                new LoginUrlAuthenticationEntryPoint("/login"),
                new MediaTypeRequestMatcher(MediaType.TEXT_HTML)));
        return http.build();
    }

    @Bean
    @Order(2)
    SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated())
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

读法：

- **第一条链只匹配授权服务器端点**：`http.securityMatcher(authorizationServer.getEndpointsMatcher())` 把链限定在授权服务器自己的路径上；`getEndpointsMatcher()` 返回的是延迟匹配器，真正的 `endpointsMatcher` 要到 `OAuth2AuthorizationServerConfigurer.init` 才构建完成，所以必须在 lambda 里调用，不能提前取出来复用。
- **第二条链负责登录页**：`formLogin(withDefaults())` 提供 `GET /login` 登录页与 `POST /login` 认证；授权服务器端点链在认证失败时按 `MediaTypeRequestMatcher(TEXT_HTML)` 跳转 `/login`，其余客户端（如 `/oauth2/token` 的机器调用）得到 401 JSON。
- `OAuth2AuthorizationServerConfigurer` 在 `init` 中做的事：

```java
List<RequestMatcher> requestMatchers = new ArrayList<>();
this.configurers.values().forEach((configurer) -> {
    configurer.init(httpSecurity);
    requestMatchers.add(configurer.getRequestMatcher());
});
String jwkSetEndpointUri = authorizationServerSettings.isMultipleIssuersAllowed()
        ? OAuth2ConfigurerUtils.withMultipleIssuersPattern(authorizationServerSettings.getJwkSetEndpoint())
        : authorizationServerSettings.getJwkSetEndpoint();
requestMatchers.add(PathPatternRequestMatcher.withDefaults().matcher(HttpMethod.GET, jwkSetEndpointUri));
this.endpointsMatcher = new OrRequestMatcher(requestMatchers);

ExceptionHandlingConfigurer<HttpSecurity> exceptionHandling = httpSecurity
        .getConfigurer(ExceptionHandlingConfigurer.class);
if (exceptionHandling != null) {
    List<RequestMatcher> preferredMatchers = new ArrayList<>();
    preferredMatchers.add(getRequestMatcher(OAuth2TokenEndpointConfigurer.class));
    preferredMatchers.add(getRequestMatcher(OAuth2TokenIntrospectionEndpointConfigurer.class));
    preferredMatchers.add(getRequestMatcher(OAuth2TokenRevocationEndpointConfigurer.class));
    RequestMatcher preferredMatcher = getRequestMatcher(OAuth2DeviceAuthorizationEndpointConfigurer.class);
    if (preferredMatcher != null) {
        preferredMatchers.add(preferredMatcher);
    }
    preferredMatcher = getRequestMatcher(OAuth2PushedAuthorizationRequestEndpointConfigurer.class);
    if (preferredMatcher != null) {
        preferredMatchers.add(preferredMatcher);
    }
    exceptionHandling.defaultAuthenticationEntryPointFor(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED),
            new OrRequestMatcher(preferredMatchers));
}

httpSecurity.csrf((csrf) -> csrf.ignoringRequestMatchers(this.endpointsMatcher));
```

  这段 `init` 解释了三个常见现象：
  1. **授权服务器端点默认忽略 CSRF**：token、introspection、revocation 等端点按 OAuth 协议是机器调用，不带浏览器 CSRF token；`ignoringRequestMatchers(this.endpointsMatcher)` 自动放行，不需要手工 `.csrf(csrf -> csrf.ignoringRequestMatchers("/oauth2/**"))`。
  2. **机器端点的 401 而非 302**：`defaultAuthenticationEntryPointFor(HttpStatusEntryPoint(UNAUTHORIZED), ...)` 让 token / introspect / revoke / device / PAR 在认证失败时返回 401；授权端点 `/oauth2/authorize` 不在这个列表里，才会按内容协商跳转登录页。
  3. **OIDC 启用后**才初始化 `SessionRegistry` 并对 `openid` scope 的授权请求注册会话；未启用 OIDC 时，携带 `openid` scope 的授权请求会被 `invalid_scope` 校验器拒绝。

## Endpoints and Default Settings

`AuthorizationServerSettings.builder()` 的默认端点：

| 端点 | 默认 URI | 作用 |
| :-- | :-- | :-- |
| 授权端点 | `/oauth2/authorize` | 授权码流程签发 code（OAuth 2.1 不含隐式流程） |
| 令牌端点 | `/oauth2/token` | code、refresh_token、client_credentials、device_code 换 token |
| JWK Set | `/oauth2/jwks` | 公开签名公钥，资源服务器本地验签用 |
| 令牌内省 | `/oauth2/introspect` | RFC 7662，opaque token 校验 |
| 令牌撤销 | `/oauth2/revoke` | RFC 7009，撤销 access / refresh token |
| 设备授权 | `/oauth2/device_authorization` | RFC 8628 设备码申请 |
| 设备验证 | `/oauth2/device_verification` | 用户在浏览器输入用户码确认 |
| 推送授权请求（PAR） | `/oauth2/par` | RFC 9126，先在后台提交授权请求 |
| 动态客户端注册 | `/oauth2/register`、`/connect/register` | RFC 7591 / OIDC Dynamic Client Registration |
| OIDC UserInfo | `/userinfo` | OIDC 用户信息端点 |
| OIDC 登出 | `/connect/logout` | RP-Initiated Logout |

其他默认值：

| 设置类 | 字段 | 默认值 |
| :-- | :-- | :-- |
| `AuthorizationServerSettings` | `multipleIssuersAllowed` | `false`（默认单 issuer；多 issuer 时端点路径要带 `{issuer}` 模式） |
| `AuthorizationServerSettings` | `issuer` | 空，通常设置为外部可访问的 `https://auth.example.com` |
| `TokenSettings` | authorization code TTL | 5 分钟 |
| `TokenSettings` | access token TTL | 5 分钟 |
| `TokenSettings` | access token format | `SELF_CONTAINED`（JWT） |
| `TokenSettings` | refresh token TTL | 60 分钟 |
| `TokenSettings` | `reuseRefreshTokens` | `true`（刷新时不轮换 refresh token；高安全场景可设 `false` 开启轮换） |
| `TokenSettings` | device code TTL | 5 分钟 |
| `TokenSettings` | `x509CertificateBoundAccessTokens` | `false`（开启后签发 RFC 8705 mTLS 绑定 token） |
| `TokenSettings` | ID token 签名算法 | `RS256` |
| `ClientSettings` | `requireProofKey` | `true`（新注册客户端默认要求 PKCE） |
| `ClientSettings` | `requireAuthorizationConsent` | `false`（默认不弹授权同意页） |

`JwtGenerator` 的 ID Token 有效期在 7.2.1 中仍硬编码为 30 分钟（源码注释 `Allow configuration for ID Token time-to-live`）；access token 的有效期取 `TokenSettings.accessTokenTimeToLive()`。需要自定义 ID Token 过期时间时，目前只能用 `OAuth2TokenCustomizer<JwtEncodingContext>` 覆盖 `exp`，但要清楚框架其余校验仍按默认设置工作。

## Registered Clients

客户端的唯一模型是 `RegisteredClient`，存放在 `RegisteredClientRepository`：

```java
@Bean
RegisteredClientRepository registeredClientRepository(PasswordEncoder passwordEncoder) {
    RegisteredClient ordersWeb = RegisteredClient.withId(UUID.randomUUID().toString())
        .clientId("orders-web")
        .clientSecret(passwordEncoder.encode("change-me"))
        .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
        .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
        .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
        .redirectUri("https://orders.example.com/login/oauth2/code/orders")
        .postLogoutRedirectUri("https://orders.example.com/")
        .scope(OidcScopes.OPENID)
        .scope(OidcScopes.PROFILE)
        .scope("order:read")
        .clientSettings(ClientSettings.builder()
            .requireProofKey(true)
            .requireAuthorizationConsent(true)
            .build())
        .tokenSettings(TokenSettings.builder()
            .accessTokenTimeToLive(Duration.of(15, ChronoUnit.MINUTES))
            .refreshTokenTimeToLive(Duration.of(8, ChronoUnit.HOURS))
            .reuseRefreshTokens(false)
            .build())
        .build();

    RegisteredClient reportJob = RegisteredClient.withId(UUID.randomUUID().toString())
        .clientId("report-job")
        .clientSecret(passwordEncoder.encode("change-me-too"))
        .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
        .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
        .scope("report:generate")
        .build();

    return new InMemoryRegisteredClientRepository(ordersWeb, reportJob);
}
```

要点：

- **client secret 不写明文**：用 `PasswordEncoder`（推荐 `PasswordEncoderFactories.createDelegatingPasswordEncoder()`）编码后存储；`{noop}` 只适合本地演示。
- **client 认证方式**：`client_secret_basic`（默认）、`client_secret_post`、`client_secret_jwt`、`private_key_jwt`、`none`（公共客户端，必须配 PKCE）。
- **授权模式**：`AuthorizationGrantType` 支持授权码、refresh token、client_credentials、设备码（`DEVICE_CODE`）、`JWT_BEARER`（RFC 7523）与 `TOKEN_EXCHANGE`（RFC 8693）；隐式模式已移除，不存在 `AuthorizationGrantType.IMPLICIT`，不要配置。
- **持久化**：`InMemoryRegisteredClientRepository` 适合开发与单实例；集群部署换成 `JdbcRegisteredClientRepository`（依赖 `JdbcTemplate`，需初始化 SAS 提供的表结构）。`requireAuthorizationConsent=true` 时用户首次授权会进入同意页，同意记录存 `OAuth2AuthorizationConsentService`（默认 `InMemoryOAuth2AuthorizationConsentService`，集群换 `JdbcOAuth2AuthorizationConsentService`）。

## JWK Source and JwtDecoder

授权服务器用 `JWKSource<SecurityContext>` 签发 JWT，资源服务器用同一把公钥验签：

```java
@Bean
JWKSource<SecurityContext> jwkSource() {
    KeyPair keyPair = generateRsaKey();
    RSAKey rsaKey = new RSAKey.Builder((RSAPublicKey) keyPair.getPublic())
        .privateKey((RSAPrivateKey) keyPair.getPrivate())
        .keyID(UUID.randomUUID().toString())
        .build();
    JWKSet jwkSet = new JWKSet(rsaKey);
    return new ImmutableJWKSet<>(jwkSet);
}

@Bean
JwtDecoder jwtDecoder(JWKSource<SecurityContext> jwkSource) {
    return OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource);
}
```

- `OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource)` 用 `DefaultJWTProcessor` + `JWSVerificationKeySelector`（支持 RSA、EC、HMAC_SHA 家族）构造 `NimbusJwtDecoder`，与授权服务器签发端共用同一个 `JWKSource`，这样资源服务器也能通过 `/oauth2/jwks` 拿到公钥。
- **不要在代码里每次启动生成新 RSA 密钥**：重启后密钥变化会让所有已签发的 token 校验失败，也会让资源服务器缓存失效。生产上应把密钥放进 KeyStore / KMS，并用 `keyID` 支持轮换。
- **多 issuer**：`multipleIssuersAllowed=true` 时，`/oauth2/jwks` 等端点路径会带 issuer 模式；每个 issuer 需要自己的 `JWKSource` / `RegisteredClientRepository` / `OAuth2AuthorizationService`（多租户授权服务器属于定制扩展，7.2.1 内置的是单租户默认实现）。
- `OAuth2AuthorizationServerConfiguration` 还通过 `RegisterMissingBeanPostProcessor` 注册默认 `AuthorizationServerSettings`：用户没有自定义 Bean 时，启动即用 `AuthorizationServerSettings.builder().build()`，不会因为缺 Bean 报错。

## Token Generation and Customization

### Generator chain

默认令牌生成器是 `DelegatingOAuth2TokenGenerator`：

- `JwtGenerator`：当存在 `JWKSource` 时生成自包含 JWT（access token / ID token）；
- `OAuth2AccessTokenGenerator`：无 `JWKSource` 时生成不透明 token，或用于 `REFERENCE` 格式；
- `OAuth2RefreshTokenGenerator`：生成 refresh token。

`JwtGenerator` 的默认 claims：

- **ID Token**：`iss`、`sub`、`aud`、`exp`、`iat`、`auth_time`、`nonce`、`azp`、`sid` 等，签名算法取 `TokenSettings.idTokenSignatureAlgorithm()`；
- **Access Token**：`iss`、`sub`、`aud`、`iat`、`exp`、`nbf`、`jti`、`scope` 等。

### OAuth2TokenCustomizer

需要加业务 claim（租户、角色、部门）时，注册 `OAuth2TokenCustomizer<JwtEncodingContext>`：

```java
@Bean
OAuth2TokenCustomizer<JwtEncodingContext> tokenCustomizer() {
    return context -> {
        if ("access_token".equals(context.getTokenType().getValue())) {
            Authentication principal = context.getPrincipal();
            context.getClaims().claim("tenant", principal.getName().split("@")[0]);
            context.getClaims().claim("roles", principal.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .filter(a -> a.startsWith("ROLE_"))
                .toList());
        }
        if ("id_token".equals(context.getTokenType().getValue())) {
            context.getJwsHeader().header("kid", "id-token-key-1");
        }
    };
}
```

- `context.getTokenType().getValue()` 用字符串 `"access_token"` / `"id_token"` 判断（`OAuth2TokenType` 只定义了 `ACCESS_TOKEN` / `REFRESH_TOKEN`，ID Token 常量在 `OidcParameterNames.ID_TOKEN`）。
- `context.getAuthorization()` 可取 `OAuth2Authorization`（包含授权时的 attributes、authorized scopes）；`context.getRegisteredClient()` 取客户端配置；`context.getClaims()` 直接追加 claim。
- 不要在 access token 里放敏感数据（手机号、身份证、权限明细之外的个人信息）：JWT 只签名不加密，客户端和日志都能解码。

### Metadata and discovery

- 授权服务器元数据默认暴露在 `/.well-known/oauth-authorization-server`（由 `OAuth2AuthorizationServerMetadataEndpointFilter` 输出），OIDC 启用后追加 `/.well-known/openid-configuration`（`OidcProviderConfigurationEndpointFilter`）。
- 元数据里的 `issuer` 来自 `AuthorizationServerSettings.issuer`；如果为空会按当前请求地址推断，在反向代理/多域名环境下会不一致，**生产必须显式设置**。
- 资源服务器用 `issuer-uri` 自动发现时，会校验发现文档里的 `issuer` 与请求的 issuer 字符串完全一致（含 `https` 与端口），不一致会启动失败。

## Persistence and Operations

| 数据 | 默认实现 | 集群/持久化实现 |
| :-- | :-- | :-- |
| 客户端注册 | `InMemoryRegisteredClientRepository` | `JdbcRegisteredClientRepository` |
| 授权记录（code、access token、refresh token、device code） | `InMemoryOAuth2AuthorizationService` | `JdbcOAuth2AuthorizationService` |
| 用户授权同意记录 | `InMemoryOAuth2AuthorizationConsentService` | `JdbcOAuth2AuthorizationConsentService` |

- **授权记录是会话状态的真相**：`OAuth2Authorization` 保存已签发 token、授权时 principal、attributes、code 等；集群部署必须落 JDBC（或自定义 Redis 实现），否则 A 节点签发的 code 到 B 节点换 token 会报 `invalid_grant`。
- **清理**：过期授权记录不会自动删除（内存实现靠 JVM 重启，JDBC 会不断增长）；需要定时任务按 `expires_at` / token 过期时间清理，或按 token 状态归档。`OAuth2AuthorizationService.findByToken(...)` 是内省与撤销的查询入口，表设计要保证 token 索引。
- **表结构**：JDBC 实现依赖 SAS 提供的 schema（`oauth2_registered_client`、`oauth2_authorization`、`oauth2_authorization_consent` 等）；升级 Spring Security 时对照 [官方 schema](https://github.com/spring-projects/spring-security/tree/7.2.1/oauth2/oauth2-authorization-server/src/main/resources/org/springframework/security/oauth2/server/authorization) 检查列变更。
- **密钥轮换**：在 `JWKSource` 中保留旧公钥、加入新私钥，通过 `kid` 区分；等旧 token 全部过期后再移除旧密钥。

<div style="text-align: center;">

![Spring Authorization Server 端点与令牌签发](../img/oauth-authorization-server.svg)

</div>

<p style="text-align: center;">图 1. Authorization Server 内部结构：两条 SecurityFilterChain 分别处理授权服务器端点与登录页；OAuth2AuthorizationServerConfigurer 收集端点匹配器并统一忽略 CSRF；JwtGenerator 用 JWKSource 签发 JWT，OAuth2AuthorizationService 持久化授权记录。</p>

## Security Boundary

- **不要把授权服务器端点链与业务 API 混在一条链**：授权服务器端点已自动忽略 CSRF、并对机器端点使用 401 entry point；把业务 API 加进同一条链会继承这些宽松配置。
- **登录页与授权端点同源**：`/login` 由第二条链处理，授权端点由第一条链处理；`LoginUrlAuthenticationEntryPoint("/login")` 必须是第二条链实际提供的路径。
- **OIDC 启用前想清楚**：`authorizationServer.oidc(Customizer.withDefaults())` 会启用 OIDC 端点与 `SessionRegistry`，并让 `openid` scope 的授权请求走会话跟踪；不需要 OIDC 时不要开，避免多暴露 `/userinfo`、`/connect/register`、`/connect/logout`。
- **同意页**：`requireAuthorizationConsent` 默认 `false`，第三方客户端会静默获得 scope 权限；面向外部第三方应开启同意页，至少对敏感 scope 要求显式同意。
- **client credentials 的 scope**：服务间 token 只授予最小 scope；资源服务器端仍要按 `SCOPE_` 权限逐接口授权，不要因为“内部服务”就 `permitAll`。
- **传输安全**：除本地开发外，issuer 与所有端点必须走 HTTPS；反向代理下正确设置 `server.forward-headers-strategy`，否则 issuer 推断成 `http://`，资源服务器验签时会因 `iss` 不匹配拒绝。

## Links

- [OAuth](/docs/CS/Framework/Spring/OAuth.md)
- [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)
- [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)
- [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md)
- [Security / Testing](/docs/CS/Framework/Spring/Security/Testing.md)

## References

1. [Spring Authorization Server Reference](https://docs.spring.io/spring-security/reference/servlet/oauth2/authorization-server/index.html)
2. [Spring Security 7.2 Authorization Server Getting Started](https://docs.spring.io/spring-security/reference/servlet/oauth2/authorization-server/getting-started.html)
3. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)