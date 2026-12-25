## Introduction

OAuth2 Client 是 Spring Security 中“接收令牌并代表用户访问下游”的一端，覆盖三类能力：

1. **第三方登录**：基于授权码流程（`oauth2Login()`）完成浏览器重定向、code 换 token、用户信息映射；
2. **代表用户调用下游 API**：保存 `OAuth2AuthorizedClient`，自动刷新并在 WebClient / RestClient 请求上附加 `Authorization: Bearer`；
3. **机器对机器调用**：`client_credentials` 模式，无用户上下文。

本页按“注册配置 → 授权请求 → 登录与回调 → AuthorizedClient 管理 → 下游调用 → 集群与排错”展开。

> [!NOTE]
> **基线：Spring Security 7.2.1 / Spring Boot 4.2.1**（2026-12-25 核对）。源码来自 `spring-security-oauth2-client` 7.2.1。

## Client Registration and Provider

一个第三方提供方对应一个 `ClientRegistration`，Boot 配置结构是 `spring.security.oauth2.client.registration.<id>` 与 `client.provider.<id>`：

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope: read:user, user:email
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
          internal-m2m:
            client-id: order-service
            client-secret: ${ORDER_SERVICE_SECRET}
            authorization-grant-type: client_credentials
            client-authentication-method: client_secret_basic
            provider: internal
        provider:
          github:
            authorization-uri: https://github.com/login/oauth/authorize
            token-uri: https://github.com/login/oauth/access_token
            user-info-uri: https://api.github.com/user
            user-name-attribute: id
          internal:
            issuer-uri: https://auth.example.com
```

- **`registration`**：客户端身份与授权模式。`client-authentication-method` 默认 `client_secret_basic`；公共客户端（SPA / 原生 App）用 `none`，此时会自动启用 PKCE。`redirect-uri` 的 `{baseUrl}` 会按当前请求地址替换，反向代理下需配置 `server.forward-headers-strategy`，否则回调地址会错。
- **`provider`**：提供方端点。常见提供方（Google、GitHub、Okta、Facebook 等）有内置 `CommonOAuth2Provider` 默认值，只需 `registration` 部分；自研提供方直接配 `issuer-uri`，Spring Boot 会拉取 `/.well-known/openid-configuration` 自动补齐授权、token、JWK、userinfo 端点。
- 多个提供方用不同 registration id 区分；`ClientRegistrationRepository` 由 Boot 自动配置，也可以手动 `InMemoryClientRegistrationRepository` 或 JDBC 实现动态注册。

## Authorization Request: Redirect and PKCE

### Entry point and filter chain

开启客户端登录后，默认授权请求入口是 `/oauth2/authorization/{registrationId}`，回调地址是 `/login/oauth2/code/{registrationId}`：

```java
http.oauth2Login(oauth2 -> oauth2
    .authorizationEndpoint(endpoint -> endpoint.baseUri("/oauth2/authorization"))
    .redirectionEndpoint(endpoint -> endpoint.baseUri("/login/oauth2/code/*"))
    .loginPage("/login")                       // 可选：自定义登录页
    .defaultSuccessUrl("/")
    .failureUrl("/login?error"));
```

- **`OAuth2AuthorizationRequestRedirectFilter`** 拦截 `/oauth2/authorization/{registrationId}`，用 `OAuth2AuthorizationRequestResolver` 构造授权请求并 302 到提供方的授权端点；同时把授权请求（含 `state`、PKCE verifier）存进 `HttpSessionOAuth2AuthorizationRequestRepository`，供回调时取回。
- **`OAuth2LoginAuthenticationFilter`** 拦截回调，校验 `state` 后取出授权请求，用 `code` 调 token endpoint，再用 `OAuth2UserService` 加载用户信息，构造 `OAuth2AuthenticationToken`。
- 注意回调路径常量：`DefaultOAuth2AuthorizationRequestResolver.DEFAULT_AUTHORIZATION_REQUEST_BASE_URI = "/oauth2/authorization"`，`OAuth2LoginAuthenticationFilter.DEFAULT_FILTER_PROCESSES_URI = "/login/oauth2/code/*"`；两者改一处时要同步改 `redirect-uri` 和提供方控制台里登记的回调地址。

### PKCE is automatic in two cases

`DefaultOAuth2AuthorizationRequestResolver` 在构造授权请求时，按以下条件决定是否附加 PKCE 参数（`code_challenge`、`code_challenge_method=S256`、回调时带 `code_verifier`）：

```java
if (ClientAuthenticationMethod.NONE.equals(clientRegistration.getClientAuthenticationMethod())
        || clientRegistration.getClientSettings().isRequireProofKey()) {
    DEFAULT_PKCE_APPLIER.accept(builder);
}
```

也就是说：**公共客户端（`client-authentication-method: none`）自动启用 PKCE**；保密客户端要强制 PKCE 时设置 `ClientSettings.requireProofKey=true`（yml 中 `client-settings` 一般通过 `ClientRegistration` Bean 或 `spring.security.oauth2.client.registration.<id>.client-authentication-method` + 自定义配置完成；Boot 的属性绑定对 `ClientSettings` 的覆盖有限，推荐 Java 配置）。不需要额外写 `OAuth2AuthorizationRequestCustomizers.withPkce()`，除非你要对 resolver 做完全自定义。

### Login page vs authorization endpoint

| 场景 | 配置 | 说明 |
| :-- | :-- | :-- |
| 只对接一个 OAuth 提供方，直接跳过去 | `oauth2Login()`，未认证请求自动跳 `/oauth2/authorization/{id}` | 最简；默认自动重定向到唯一的 registration |
| 多个提供方，需要选择页 | `oauth2Login(loginPage("/login"))`，登录页里放 `/oauth2/authorization/github` 等链接 | `loginPage` 是自定义登录页 URL；Security 不再自动重定向 |
| 已有表单登录，额外提供第三方登录 | 同时配置 `formLogin()` 与 `oauth2Login()` | 共用 `/login` 时由表单处理 POST，OAuth 入口仍走 `/oauth2/authorization/*` |

## OAuth2User Mapping

`OAuth2LoginAuthenticationFilter` 换到 access token 后，调用 `OAuth2UserService` 加载用户信息并生成 `OAuth2User`：

```java
@Bean
OAuth2UserService<OidcUserRequest, OidcUser> oidcUserService() {
    OidcUserService delegate = new OidcUserService();
    return request -> {
        OidcUser user = delegate.loadUser(request);
        Collection<GrantedAuthority> authorities = new LinkedHashSet<>(user.getAuthorities());
        Object roles = user.getClaims().get("roles");
        if (roles instanceof Collection<?> list) {
            for (Object role : list) {
                authorities.add(new SimpleGrantedAuthority("ROLE_" + role));
            }
        }
        return new DefaultOidcUser(authorities, user.getIdToken(), user.getUserInfo());
    };
}
```

- **普通 OAuth2 提供方**：默认 `DefaultOAuth2UserService`，按 `ClientRegistration.userInfoUri` 调 `userinfo` 端点，用 `userNameAttributeName` 取用户名；得到 `DefaultOAuth2User`。
- **OIDC 提供方**：`OidcUserService` 解析 `id_token` 得到 `OidcIdToken`，再调 `userinfo` 得到 `OidcUserInfo`，返回 `DefaultOidcUser`；`OidcUser` 同时携带 ID Token 与用户信息。
- **默认权限映射**：`DefaultOAuth2UserService` 返回的 `DefaultOAuth2User` 携带一个 `OAuth2UserAuthority`（authority 为 `OAUTH2_USER`）以及按 access token 的 `scope` 逐项生成的 `SCOPE_<scope>` 权限；**不会**自动加 `ROLE_` 前缀，也不会读取用户信息里的 `roles` 字段。业务角色需要自己在 `OAuth2UserService` 里把 claims（如 `groups`、`roles`）转成 `ROLE_` 开头的 `GrantedAuthority`，再挂到 `userInfoEndpoint.userService(...)` / `oidcUserService(...)`。
- **自定义 principal**：实现 `OAuth2UserService` 返回自己的 `OAuth2User` 实现，控制器里用 `@AuthenticationPrincipal` 取字段，避免到处 `authentication.getAttributes()`。

## OAuth2AuthorizedClient Management

### Manager vs Service

| 类型 | 是否依赖 HTTP 上下文 | 用途 |
| :-- | :-- | :-- |
| `OAuth2AuthorizedClientManager`（默认实现 `DefaultOAuth2AuthorizedClientManager`） | 是：需要 `HttpServletRequest` / `HttpServletResponse` 保存到 `OAuth2AuthorizedClientRepository`（Session / Cookie） | Web 请求内代表用户调用下游 |
| `AuthorizedClientServiceOAuth2AuthorizedClientManager` | 否：使用 `OAuth2AuthorizedClientService`（内存 / JDBC） | 定时任务、消息消费者、非 HTTP 线程，或无用户上下文的 client_credentials |

`DefaultOAuth2AuthorizedClientManager` 的默认 provider 链是：

```java
private static final OAuth2AuthorizedClientProvider DEFAULT_AUTHORIZED_CLIENT_PROVIDER = OAuth2AuthorizedClientProviderBuilder.builder()
        .authorizationCode()
        .refreshToken()
        .clientCredentials()
        .build();
```

`authorize(OAuth2AuthorizeRequest)` 的关键片段（摘自 7.2.1，省略末尾 re-authorization 兜底返回）：

```java
String clientRegistrationId = authorizeRequest.getClientRegistrationId();
OAuth2AuthorizedClient authorizedClient = authorizeRequest.getAuthorizedClient();
Authentication principal = authorizeRequest.getPrincipal();
HttpServletRequest servletRequest = getHttpServletRequestOrDefault(authorizeRequest.getAttributes());
Assert.notNull(servletRequest, "servletRequest cannot be null");
HttpServletResponse servletResponse = getHttpServletResponseOrDefault(authorizeRequest.getAttributes());
Assert.notNull(servletResponse, "servletResponse cannot be null");
OAuth2AuthorizationContext.Builder contextBuilder;
if (authorizedClient != null) {
    contextBuilder = OAuth2AuthorizationContext.withAuthorizedClient(authorizedClient);
}
else {
    authorizedClient = this.authorizedClientRepository.loadAuthorizedClient(clientRegistrationId, principal,
            servletRequest);
    if (authorizedClient != null) {
        contextBuilder = OAuth2AuthorizationContext.withAuthorizedClient(authorizedClient);
    }
    else {
        ClientRegistration clientRegistration = this.clientRegistrationRepository
            .findByRegistrationId(clientRegistrationId);
        Assert.notNull(clientRegistration,
                "Could not find ClientRegistration with id '" + clientRegistrationId + "'");
        contextBuilder = OAuth2AuthorizationContext.withClientRegistration(clientRegistration);
    }
}
// @formatter:off
OAuth2AuthorizationContext authorizationContext = contextBuilder.principal(principal)
        .attributes((attributes) -> {
            Map<String, Object> contextAttributes = this.contextAttributesMapper.apply(authorizeRequest);
            if (!CollectionUtils.isEmpty(contextAttributes)) {
                attributes.putAll(contextAttributes);
            }
        })
        .build();
// @formatter:on
try {
    authorizedClient = this.authorizedClientProvider.authorize(authorizationContext);
}
catch (OAuth2AuthorizationException ex) {
    this.authorizationFailureHandler.onAuthorizationFailure(ex, principal,
            createAttributes(servletRequest, servletResponse));
    throw ex;
}
if (authorizedClient != null) {
    this.authorizationSuccessHandler.onAuthorizationSuccess(authorizedClient, principal,
            createAttributes(servletRequest, servletResponse));
}
```

默认成功回调把 `OAuth2AuthorizedClient` 存入 `OAuth2AuthorizedClientRepository`；默认失败回调是 `RemoveAuthorizedClientOAuth2AuthorizationFailureHandler`：遇到 `invalid_grant`（典型是 refresh token 失效）时移除已保存的客户端，下次请求会重新走授权码流程，而不是反复用坏 refresh token 重试。

### Choose a provider chain explicitly

如果应用只有 client_credentials 或只做代表用户调用，显式构造 provider 链，少一层“为什么会跳浏览器”的困惑：

```java
@Bean
OAuth2AuthorizedClientManager authorizedClientManager(
        ClientRegistrationRepository registrations, OAuth2AuthorizedClientRepository clients) {
    OAuth2AuthorizedClientProvider provider = OAuth2AuthorizedClientProviderBuilder.builder()
        .authorizationCode()
        .refreshToken()
        .build();
    DefaultOAuth2AuthorizedClientManager manager =
        new DefaultOAuth2AuthorizedClientManager(registrations, clients);
    manager.setAuthorizedClientProvider(provider);
    return manager;
}
```

如果 `refreshToken()` 被关掉，access token 过期后 manager 不会再刷新，而是尝试重新授权；在非 HTTP 上下文里这通常会失败，所以只要拿得到 refresh token，就保留 `refreshToken()` 并配置 `OAuth2AuthorizedClientProvider` 的 `clockSkew`（提前刷新时间）。

### Token storage

- **`OAuth2AuthorizedClientRepository`**（Web 层）默认实现是 `AuthenticatedPrincipalOAuth2AuthorizedClientRepository` + `HttpSessionOAuth2AuthorizedClientRepository`：把客户端存在用户的 `HttpSession`。默认 `InMemoryOAuth2AuthorizedClientService` 作为容器里的 `OAuth2AuthorizedClientService` 时，主要给 `AuthorizedClientServiceOAuth2AuthorizedClientManager` 用。
- **集群部署**：Session 存储的客户端在节点间不可见；需要共享时用 `HttpSessionOAuth2AuthorizedClientRepository` 配 Spring Session（Redis），或改用 `JdbcOAuth2AuthorizedClientService` + 自定义 `OAuth2AuthorizedClientRepository` 把 token 落库。记住：refresh token 落库后要按敏感数据保护（加密、最小权限），不要把 serialized token 放进明文 Cookie。
- **`@RegisteredOAuth2AuthorizedClient`**：控制器参数直接注入已保存的客户端：

```java
@GetMapping("/repos")
public Flux<Repo> repos(@RegisteredOAuth2AuthorizedClient("github") OAuth2AuthorizedClient client) {
    return webClient.get().uri("https://api.github.com/user/repos")
        .attributes(ServletOAuth2AuthorizedClientExchangeFilterFunction.oauth2AuthorizedClient(client))
        .retrieve().bodyToFlux(Repo.class);
}
```

## Calling Downstream Services

### WebClient

```java
@Bean
WebClient webClient(OAuth2AuthorizedClientManager authorizedClientManager) {
    ServletOAuth2AuthorizedClientExchangeFilterFunction oauth2 =
        new ServletOAuth2AuthorizedClientExchangeFilterFunction(authorizedClientManager);
    oauth2.setDefaultClientRegistrationId("github");
    return WebClient.builder()
        .filter(oauth2)
        .build();
}
```

- **Servlet 应用**用 `ServletOAuth2AuthorizedClientExchangeFilterFunction`；**WebFlux 应用**用 `ServerOAuth2AuthorizedClientExchangeFilterFunction`。两者都会在请求前通过 manager 取有效 token、必要时刷新，并附加 `Authorization: Bearer`。
- `setDefaultClientRegistrationId` 适合单客户端应用；多客户端时在请求上显式 `.attributes(oauth2AuthorizedClient(...))` 或传入 `OAuth2AuthorizeRequest`。
- 不要把 `WebClient` 的 `filter` 与 `oauth2ResourceServer` 混在同一个 inbound 请求上下文：前者用于**出站**调用，后者用于**入站** API 校验。

### RestClient

Spring 6.1+ 的同步 `RestClient` 使用 `OAuth2ClientHttpRequestInterceptor`（包 `org.springframework.security.oauth2.client.web.client`）：

```java
@Bean
RestClient restClient(OAuth2AuthorizedClientManager authorizedClientManager) {
    return RestClient.builder()
        .baseUrl("https://api.example.com")
        .requestInterceptor(new OAuth2ClientHttpRequestInterceptor(authorizedClientManager))
        .build();
}
```

拦截器内部调用 `authorizedClientManager.authorize(...)`，把得到的 access token 作为 Bearer 头写入请求；如果下游返回 401 且配置了重试/刷新策略，由 manager 的 `refreshToken()` provider 在下次调用前刷新（同一个请求不会自动重放，业务需要按幂等性决定是否重试）。

### Non-HTTP / client credentials

```java
@Bean
OAuth2AuthorizedClientManager m2mManager(
        ClientRegistrationRepository registrations, OAuth2AuthorizedClientService clients) {
    OAuth2AuthorizedClientProvider provider = OAuth2AuthorizedClientProviderBuilder.builder()
        .clientCredentials()
        .build();
    AuthorizedClientServiceOAuth2AuthorizedClientManager manager =
        new AuthorizedClientServiceOAuth2AuthorizedClientManager(registrations, clients);
    manager.setAuthorizedClientProvider(provider);
    return manager;
}

public String callInternal() {
    OAuth2AuthorizeRequest request = OAuth2AuthorizeRequest
        .withClientRegistrationId("internal-m2m")
        .principal("scheduler")
        .build();
    OAuth2AuthorizedClient client = m2mManager.authorize(request);
    return restClient.get().uri("/internal/orders")
        .header(HttpHeaders.AUTHORIZATION, "Bearer " + client.getAccessToken().getTokenValue())
        .retrieve().body(String.class);
}
```

client_credentials 没有 refresh token，过期后 provider 直接重新向 token endpoint 申请；`AuthorizedClientServiceOAuth2AuthorizedClientManager` 把结果缓存到 `OAuth2AuthorizedClientService`，适合单例定时任务复用。

<div style="text-align: center;">

![OAuth2 Client 授权与调用流程](../img/oauth-client-flow.svg)

</div>

<p style="text-align: center;">图 1. OAuth2 Client 端到端流程：/oauth2/authorization 发起授权 → 授权服务器回 code → 回调换 token 并保存 OAuth2AuthorizedClient → WebClient / RestClient 通过 AuthorizedClientManager 取 token 调用下游。</p>

## Logout and Session

- **本地登出**：`logout()` 清 `SecurityContext` 与 Session；如果 `OAuth2AuthorizedClient` 存在 Session 中会随之失效，但**授权服务器侧的会话仍然存在**，用户再次访问可能直接静默重新登录。
- **RP 发起登出（OIDC）**：用 `OidcClientInitiatedLogoutSuccessHandler` 替代默认成功处理器，本地登出后跳转到 IdP 的 `end_session_endpoint`：

```java
http.logout(logout -> logout
    .logoutSuccessHandler(oidcClientInitiatedLogoutSuccessHandler));
```

```java
@Bean
LogoutSuccessHandler oidcClientInitiatedLogoutSuccessHandler(ClientRegistrationRepository repo) {
    OidcClientInitiatedLogoutSuccessHandler handler =
        new OidcClientInitiatedLogoutSuccessHandler(repo);
    handler.setPostLogoutRedirectUri("{baseUrl}");
    return handler;
}
```

- 回调的 `post_logout_redirect_uri` 必须在 IdP 客户端配置里登记；多个 registration 场景下 handler 会按当前认证的 issuer 选择对应 registration。

## Troubleshooting

| 现象 | 常见原因 | 排查 |
| :-- | :-- | :-- |
| 回调 401 / `invalid_state_parameter` | 授权请求存在 Session，但回调请求没带同一个 Session（负载均衡无粘性、Session 丢失、SameSite Cookie 被拦） | 检查 Session 共享、`Cookie SameSite`、反向代理 `X-Forwarded-Proto` |
| `redirect_uri_mismatch` | `{baseUrl}` 在代理后解析成 http 或内网地址 | 配 `server.forward-headers-strategy=framework`，或显式写死 `redirect-uri` |
| 登录成功但下游调用 401 | `OAuth2AuthorizedClient` 未保存/未注入，或 WebClient 没挂 `oauth2` filter | 检查 `OAuth2AuthorizedClientRepository` 里是否有记录；确认 filter 用的是 Servlet 还是 Reactive 版本 |
| access token 过期后不断跳登录 | refresh token 没拿到（提供方未授予 `offline_access` / `refresh_token` scope）或 `refreshToken()` provider 被移除 | 查看 token response 是否含 `refresh_token`；检查 provider 链与 `ClientSettings.authorizationGrantType` |
| 非 HTTP 线程调用 `DefaultOAuth2AuthorizedClientManager` 报缺少 request | 该 manager 需要 Servlet 请求上下文 | 改用 `AuthorizedClientServiceOAuth2AuthorizedClientManager` + `OAuth2AuthorizedClientService` |
| 集群里偶发重复登录 | token 存在单机 Session | 使用 Spring Session + Redis 或 JDBC `OAuth2AuthorizedClientService` |

## Links

- [OAuth](/docs/CS/Framework/Spring/OAuth.md)
- [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)
- [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)
- [Security / Architecture](/docs/CS/Framework/Spring/Security/Architecture.md)
- [RestClient](/docs/CS/Framework/Spring/RestClient.md)

## References

1. [Spring Security OAuth2 Client](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/index.html)
2. [Spring Security OAuth2 Login](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/index.html)
3. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)