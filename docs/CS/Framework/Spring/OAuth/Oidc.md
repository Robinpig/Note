## Introduction

OIDC（OpenID Connect 1.0）在 OAuth 2.0 之上增加身份层：**ID Token**（签名 JWT，描述“谁登录了”）、**UserInfo 端点**、**发现文档**与**单点登出**。Spring Security 的 OIDC 能力分布在客户端（`oauth2Login()` 自动识别 OIDC 提供方）与授权服务器（`authorizationServer.oidc(...)` 开启 OIDC Provider）两侧。

协议语义（ID Token claims、`nonce`、`at_hash`、`sub` 一致性）见 [OAuth 2.0 / OIDC 协议](/docs/CS/CN/HTTP/OAuth.md)；本页只讲 Spring 实现。

> [!NOTE]
> **基线：Spring Security 7.2.1 / Spring Boot 4.2.1**（2026-12-25 核对）。源码来自 `spring-security-oauth2-client`、`spring-security-oauth2-jose`、`spring-security-oauth2-authorization-server` 与 `spring-security-config` 7.2.1。

## OIDC Client

### Discovery

客户端只需要知道 `issuer-uri`，Spring Boot 就会在首次使用时拉取 `/.well-known/openid-configuration`，自动获得：

- `authorization_endpoint`、`token_endpoint`、`jwks_uri`；
- `userinfo_endpoint`、`end_session_endpoint`；
- `subject_types_supported`、`id_token_signing_alg_values_supported`、`scopes_supported` 等元数据。

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: orders-web
            client-secret: ${ORDERS_WEB_SECRET}
            scope: openid, profile, email
            authorization-grant-type: authorization_code
            client-authentication-method: client_secret_basic
        provider:
          keycloak:
            issuer-uri: https://sso.example.com/realms/orders
```

- 只要 `scope` 包含 `openid`，`OAuth2LoginAuthenticationFilter` 就从 `OAuth2UserService` 切换到 `OidcUserService` 路径，返回 `OidcAuthenticationToken` / `DefaultOidcUser`。
- 自定义 `ClientRegistration` Bean 时，`ClientRegistration.ProviderDetails` 要包含 `issuerUri` 或完整的 `authorizationUri` / `tokenUri` / `jwkSetUri`；只配 `issuerUri` 时会在首次请求时做发现。
- 发现文档里的 `issuer` 必须与配置的 `issuer-uri` 完全一致（协议、主机、端口、末尾无斜杠），否则启动/首次登录会报 issuer 不匹配。

### ID Token validation

`OidcAuthorizationCodeAuthenticationProvider` 在换取 token 后对 ID Token 做两层校验：

1. **签名与时间**：用发现文档的 JWK Set 验证签名，`OidcIdTokenValidator` 校验必需 claims（`iss`、`sub`、`aud`、`exp`、`iat`）、`aud` 包含本客户端 `client_id`、多 `aud` 时 `azp` 存在、`iat` 不过度超前（允许 `clockSkew`）。
2. **Nonce 绑定**：授权请求阶段在 `OAuth2AuthorizationRequest` 的 attributes 里保存了 `nonce`，回调时 `validateNonce` 将请求 `nonce` **哈希**后与 ID Token 的 `nonce` claim 比对，不一致抛 `invalid_nonce`。这是 7.x 的改动点：不要再假设 ID Token 里存的是原始 nonce 明文。

验证失败不会建立 `OidcAuthenticationToken`，而是走认证失败流程（重定向失败页或返回错误）。

### OidcUser and authorities

`OidcUserService.loadUser(OidcUserRequest)`：

```java
@Override
public OidcUser loadUser(OidcUserRequest userRequest) throws OAuth2AuthenticationException {
    Assert.notNull(userRequest, "userRequest cannot be null");
    OidcUserInfo userInfo = null;
    OAuth2User oauth2User = null;
    if (this.retrieveUserInfo.test(userRequest)) {
        oauth2User = this.oauth2UserService.loadUser(userRequest);
        Assert.notNull(oauth2User, "oauth2User cannot be null");
        Map<String, Object> claims = getClaims(userRequest, oauth2User);
        userInfo = new OidcUserInfo(claims);
        // https://openid.net/specs/openid-connect-core-1_0.html#UserInfoResponse
        // 1) The sub (subject) Claim MUST always be returned in the UserInfo Response
        if (userInfo.getSubject() == null) {
            OAuth2Error oauth2Error = new OAuth2Error(INVALID_USER_INFO_RESPONSE_ERROR_CODE);
            throw new OAuth2AuthenticationException(oauth2Error, oauth2Error.toString());
        }
        // 2) Due to the possibility of token substitution attacks (see Section 16.11),
        // the UserInfo Response is not guaranteed to be about the End-User identified by
        // the sub (subject) element of the ID Token.
        // The sub Claim in the UserInfo Response MUST be verified to exactly match the
        // sub Claim in the ID Token; if they do not match, the UserInfo Response values
        // MUST NOT be used.
        if (!userInfo.getSubject().equals(userRequest.getIdToken().getSubject())) {
            OAuth2Error oauth2Error = new OAuth2Error(INVALID_USER_INFO_RESPONSE_ERROR_CODE);
            throw new OAuth2AuthenticationException(oauth2Error, oauth2Error.toString());
        }
    }
    OidcUserSource source = new OidcUserSource(userRequest, userInfo, oauth2User);
    return this.oidcUserConverter.convert(source);
}
```

实际行为要点：

- `retrieveUserInfo` 默认是 `OidcUserRequestUtils::shouldRetrieveUserInfo`，只在 `ClientRegistration.ProviderDetails.userInfoEndpoint.uri` 非空且授权模式为 `authorization_code` 时返回 `true`；没有配 `userInfoEndpoint` 就只用 ID Token claims。它**不检查** scope 是否包含 `profile`/`email`，是否返回字段由 IdP 按 scope 决定。
- 如果调了 `/userinfo`，响应必须包含 `sub` 且与 ID Token 的 `sub` 完全一致，否则抛 `invalid_user_info_response`——这是防 token substitution 攻击的硬校验，不能通过配置关闭。
- 默认权限：`OidcUserAuthority`（authority 为 `OIDC_USER`）+ 每个 access token scope 的 `SCOPE_<scope>`；业务角色需自定义 `OidcUserService` 或 `GrantedAuthoritiesMapper`，把 `groups` / `realm_access.roles` 等 claim 映射成 `ROLE_*`。
- `DefaultOidcUser` 同时实现 `OidcUser` 与 `OAuth2User`；`getClaims()` 合并了 ID Token 与 UserInfo 的 claims（UserInfo 优先覆盖同名 claim，`sub` 必须与 ID Token 一致）。
- 控制器里用 `@AuthenticationPrincipal OidcUser user` 取 `getIdToken()`、`getClaims()`、`getUserInfo()`。

### RP-Initiated Logout

本地 `logout()` 只清本应用的 Session；要同时结束 IdP 会话，用 `OidcClientInitiatedLogoutSuccessHandler`：

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http, ClientRegistrationRepository repo) throws Exception {
    OidcClientInitiatedLogoutSuccessHandler logoutHandler =
        new OidcClientInitiatedLogoutSuccessHandler(repo);
    logoutHandler.setPostLogoutRedirectUri("{baseUrl}/logged-out");
    http
        .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated())
        .oauth2Login(Customizer.withDefaults())
        .logout(logout -> logout.logoutSuccessHandler(logoutHandler));
    return http.build();
}
```

- handler 从当前 `OidcAuthenticationToken` 的 registration 找到 `end_session_endpoint`，带上 `id_token_hint` 与 `post_logout_redirect_uri` 跳转；`post_logout_redirect_uri` 必须在 IdP 客户端登记，否则 IdP 会拒绝。
- 需要清 `JSESSIONID` 时，默认 `LogoutFilter` 的 `SecurityContextLogoutHandler` 已在前面执行；不要只在 handler 里跳转而漏掉会话失效。
- 多 registration 场景下 handler 会按当前认证的 issuer 选择对应客户端注册；没有 `OidcAuthenticationToken`（例如未登录访问 `/logout`）时不会跳 IdP。

### Back-Channel Logout

OIDC Back-Channel Logout 是 IdP 通过服务端 POST 通知 RP“某个 `sub` 的会话已登出”，适合用户关闭浏览器或 IdP 主动踢人的场景：

```java
http.oidcLogout(oidc -> oidc
    .backChannel(Customizer.withDefaults()));
```

- 客户端暴露的接收路径是 `/logout/connect/back-channel/{registrationId}`（`OidcBackChannelLogoutFilter` 默认匹配），过滤器插在 `CsrfFilter` 之前，因为 IdP 的 POST 不会带 CSRF token，**不要手动把该路径塞进 CSRF 忽略列表而破坏其它端点的防护**。
- `OidcBackChannelLogoutTokenValidator` 校验 logout token 的签名、`iss`、`aud`、`events` claim（`http://schemas.openid.net/event/backchannel-logout`）以及必须提供 `jti`；它还拒绝携带 `nonce` 等 ID Token-only claim 的 token。
- 需要 `OidcSessionRegistry`（默认 `InMemoryOidcSessionRegistry`）维护“IdP 会话 ↔ 本地会话”的映射；**集群部署时内存实现无法让 B 节点收到 A 节点建立的会话映射**，需要共享存储实现并在各节点保持一致，否则 back-channel 通知只能登出单机会话。
- 默认 `OidcBackChannelLogoutHandler` 会向本应用的 `/logout` 发起内部 POST 来失效 session；如果应用在代理后内部地址不可达，用 `backChannel.logoutUri("https://internal.example.com/logout")` 或自定义 `LogoutHandler`。

## OIDC Provider

开启 OIDC Provider 只需在授权服务器链上启用 `oidc`：

```java
http.oauth2AuthorizationServer(authorizationServer -> {
    http.securityMatcher(authorizationServer.getEndpointsMatcher());
    authorizationServer.oidc(Customizer.withDefaults());
});
```

`OidcConfigurer` 的子配置器与默认端点：

| 子配置器 | 默认端点 | 说明 |
| :-- | :-- | :-- |
| `OidcProviderConfigurationEndpointConfigurer` | `GET /.well-known/openid-configuration` | OIDC 发现文档（`OidcProviderConfigurationEndpointFilter` 输出；`multipleIssuersAllowed` 时带 issuer 路径） |
| `OidcUserInfoEndpointConfigurer` | `/userinfo` | 返回 `sub` 与用户信息 claims，需要 access token；`OidcUserInfoAuthenticationProvider` 校验 scope 与 `sub` |
| `OidcClientRegistrationEndpointConfigurer` | `/connect/register` | OIDC 动态客户端注册；启用时 `OAuth2AuthorizationServerConfigurer` 自动挂 `oauth2ResourceServer(jwt)` 接受 access token |
| `OidcLogoutEndpointConfigurer` | `/connect/logout` | RP-Initiated Logout；`OidcLogoutEndpointFilter` 校验 `id_token_hint`、`post_logout_redirect_uri` 白名单并清会话 |

启用 OIDC 时，`OAuth2AuthorizationServerConfigurer.init` 还会：

- 创建或复用 `SessionRegistry`，在授权端点对包含 `openid` scope 的授权请求注册会话（用于 RP-Initiated Logout 与 Session Management）；
- 让 `OAuth2AuthorizationServerConfigurer` 暴露的 OIDC 端点自动加入 `endpointsMatcher`，因此它们同样免 CSRF 且按 401 JSON 处理认证失败。

### ID Token and UserInfo customization

授权服务器签发 ID Token 由 `JwtGenerator` 完成；默认 claims 包含 `iss`、`sub`、`aud`、`exp`、`iat`、`auth_time`、`nonce`、`azp`、`sid` 等。需要补充 profile / email 或自定义 claim：

```java
@Bean
OAuth2TokenCustomizer<JwtEncodingContext> oidcTokenCustomizer() {
    return context -> {
        if ("id_token".equals(context.getTokenType().getValue())) {
            Authentication principal = context.getPrincipal();
            if (principal.getPrincipal() instanceof UserDetails user) {
                context.getClaims().claim("email", user.getUsername());
                context.getClaims().claim("name", user.getUsername());
            }
        }
    };
}
```

UserInfo 端点的数据映射通过 `userInfoEndpoint(userInfo -> userInfo.userInfoMapper(...))` 提供，入参是 `Function<OidcUserInfoAuthenticationContext, OidcUserInfo>`：

```java
http.oauth2AuthorizationServer(authorizationServer -> {
    http.securityMatcher(authorizationServer.getEndpointsMatcher());
    authorizationServer.oidc(oidc -> oidc
        .userInfoEndpoint(userInfo -> userInfo.userInfoMapper(context -> {
            String sub = context.getAuthorization().getPrincipalName();
            return new OidcUserInfo(Map.of(
                "sub", sub,
                "name", sub,
                "email", sub + "@example.com"
            ));
        })));
});
```

- `OidcUserInfoAuthenticationContext` 提供 `getAuthorization()`、`getAccessToken()`，从 `OAuth2Authorization` 取授权主体与 attributes，再拼出 claims。
- `sub` 必须与 ID Token 的 `sub` 一致；否则客户端 `DefaultOidcUser` 合并 claims 时会报 `invalid_user_info_response`。
- 未配置 `userInfoMapper` 时使用默认映射，把授权主体信息转成 `OidcUserInfo`；如果 IdP 侧的用户数据在业务表里，自定义 mapper 查库补齐 `name` / `email` 即可。
- ID Token 的 TTL 在 7.2.1 的 `JwtGenerator` 中硬编码为 30 分钟（源码 TODO 标注尚未做成配置项）；`TokenSettings` 能配的是 access token / refresh token / auth code 的有效期。需要更短或更长的 ID Token 有效期时，只能通过 `OAuth2TokenCustomizer` 覆盖 `exp`，并同步告知 RP 侧时钟偏差与刷新策略。

<div style="text-align: center;">

![OIDC 授权码与 ID Token 流程](../img/oauth-oidc-flow.svg)

</div>

<p style="text-align: center;">图 1. OIDC 流程：授权码换 token 时同时返回 access token 与 id_token；客户端用 JWK Set 验签并校验 iss/aud/exp/nonce；需要时调 /userinfo 合并 claims；登出可走 RP-Initiated Logout 或 Back-Channel Logout。</p>

## Multi-Registration and Session

- **多提供方**：`ClientRegistrationRepository` 里放多个 registration，`oauth2Login(withDefaults())` 在只有唯一 registration 时自动重定向，多个时默认展示生成的选择页 `/login`；自定义选择页里写 `/oauth2/authorization/{registrationId}` 链接。
- **同一用户多 IdP**：不同 registration 的 `sub` 只在其 issuer 下唯一，不能把 `sub` 直接当全局用户主键；用 `(issuer, sub)` 联合键或自定义 `OidcUserService` 映射到内部用户 ID。
- **Session 固定保护**：OIDC 登录成功后同样走 `ChangeSessionIdAuthenticationStrategy` 更换 session id；自定义登录成功处理器时不要绕过 `SessionAuthenticationStrategy`。
- **OIDC Session Management（前端通道）**：7.2.1 提供 `OidcSessionRegistry` 与 RP-Initiated Logout / Back-Channel Logout；check_session_iframe 前端轮询方案需要应用自行集成，Spring Security 不内置前端轮询脚本。

## Troubleshooting

| 现象 | 常见原因 | 处理 |
| :-- | :-- | :-- |
| 启动报 `issuer` 不匹配 | 发现文档 issuer 与 `issuer-uri` 字符串不一致（尾部斜杠、http/https、端口） | 与 IdP 配置逐字符对齐；代理后配 `server.forward-headers-strategy` |
| 回调报 `invalid_nonce` | 授权请求的 nonce 未随 Session 保存或跨节点丢失；或 IdP 返回了错误 ID Token | 检查 Session 共享、`HttpSessionOAuth2AuthorizationRequestRepository` 粘性/共享 |
| `/userinfo` 返回 401 | access token 不是发给 UserInfo 端点的，或用错 scope | UserInfo 需要带 `openid` 的 access token；确认 scope 与 `OidcUserInfoMapper` 的 `sub` 一致 |
| 登出后再次访问直接登录 | 只做了本地登出，IdP 会话仍在 | 配置 `OidcClientInitiatedLogoutSuccessHandler` 跳 `end_session_endpoint` |
| Back-Channel Logout 不生效 | 未配置 `OidcSessionRegistry`、集群未共享映射，或 `logoutUri` 在代理后不可达 | 检查 `/logout/connect/back-channel/{registrationId}` 是否收到 POST；查看 logout token 校验日志 |
| 资源服务器 401 `invalid_token` | ID Token 被误当 access token 使用（`typ=JWT` 且 `aud=client_id`） | 资源服务器校验 `aud` 与 token 类型；客户端调下游要用 access token 而非 ID Token |

## Links

- [OAuth](/docs/CS/Framework/Spring/OAuth.md)
- [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md)
- [Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md)
- [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)
- [OAuth 2.0 / OIDC 协议](/docs/CS/CN/HTTP/OAuth.md)

## References

1. [Spring Security OIDC Login](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/advanced.html#oauth2login-advanced-oidc-provider)
2. [Spring Security OIDC Logout](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/logout.html)
3. [Spring Authorization Server OIDC](https://docs.spring.io/spring-security/reference/servlet/oauth2/authorization-server/oidc.html)
4. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)