## Introduction

协议本身（四种授权模式、PKCE、access token / refresh token、授权服务器与资源服务器的角色划分）见 [OAuth 2.0](/docs/CS/CN/HTTP/OAuth.md)；OIDC 的身份层语义同样以协议页为准。本页是 Spring 生态落地 OAuth 2.0 / OpenID Connect 1.0 的**总入口**：先厘清历史分界与角色分工，再给出版本基线、配置前缀、端到端流程，以及四个实现子册的阅读路径。

> [!NOTE]
> **版本基线：Spring Security 7.2.1（含已并入主线的 Authorization Server）/ Spring Boot 4.2.1**（2026-12-25 核对）。源码来自 `spring-security-oauth2-*` 7.2.1 与 `spring-boot-security` 4.2.1。

## Historical Boundaries

需要先厘清两个历史分界：

1. 独立的 **Spring Security OAuth**（`spring-security-oauth`）项目已于 2022 年 5 月结束维护（EOL）；从 Spring Security 5 开始，OAuth 2.0 的 Client / Resource Server 能力被收编进 Spring Security 主模块。
2. **Spring Authorization Server** 曾作为独立项目存在，从 **Spring Security 7.0 / Boot 4 起已并入 Spring Security 主线**：Maven 坐标仍是 `org.springframework.security:spring-security-oauth2-authorization-server`，但版本随 Spring Security（7.2.1），不再有独立的 2.x 版本线，也不需要单独声明版本。

7.x 还有两处**破坏性迁移**必须知道：

| 变更 | 旧写法（6.x 及以前） | 7.x 现行写法 |
| :-- | :-- | :-- |
| Authorization Server 配置类包名 | `org.springframework.security.oauth2.server.authorization.config.annotation.web.configuration.OAuth2AuthorizationServerConfiguration` | `org.springframework.security.config.annotation.web.configuration.OAuth2AuthorizationServerConfiguration` |
| Authorization Server Configurer 包名 | `org.springframework.security.oauth2.server.authorization.config.annotation.web.configurers.OAuth2AuthorizationServerConfigurer` | `org.springframework.security.config.annotation.web.configurers.oauth2.server.authorization.OAuth2AuthorizationServerConfigurer` |
| 请求匹配器 | `AntPathRequestMatcher` / `MvcRequestMatcher` | `PathPatternRequestMatcher`（`AntPathRequestMatcher` 已移除） |
| Boot starter 名 | `spring-boot-starter-oauth2-client` / `-resource-server` / `-authorization-server` | `spring-boot-starter-security-oauth2-client` / `-resource-server` / `-authorization-server`（旧名仍可解析，但 POM 明确标记 deprecated） |

旧 `OAuth.md` 中的 `.with(new OAuth2AuthorizationServerConfigurer(), ...)` 与 `AntPathRequestMatcher` 示例在 7.x 下已不能编译，子册全部按 7.2.1 现行 API 重写。

## Roles and Starters

现在的标准组合：

| 角色 | 实现模块 | Boot 4.2.1 starter | 子册 |
| :-- | :-- | :-- | :-- |
| 客户端 Client（发起授权、保存/刷新 token、访问下游、第三方登录） | Spring Security OAuth2 Client | `spring-boot-starter-security-oauth2-client` | [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md) |
| 资源服务器 Resource Server（校验 token、保护 API） | Spring Security OAuth2 Resource Server | `spring-boot-starter-security-oauth2-resource-server` | [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md) |
| 授权服务器 Authorization Server（签发 token、管理客户端与授权记录） | Spring Security OAuth2 Authorization Server | `spring-boot-starter-security-oauth2-authorization-server` | [Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md) |
| OIDC 身份层（ID Token、UserInfo、发现文档、单点登出） | 上述模块的 OIDC 扩展 | 同对应角色 starter | [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md) |

> [!WARNING]
> 旧 starter 名 `spring-boot-starter-oauth2-client` / `-resource-server` / `-authorization-server` 在 Boot 4 已弃用，新项目统一换成 `spring-boot-starter-security-oauth2-*`。Spring Boot 4.2.1 还提供 `spring-boot-starter-security`（表单/会话安全）与 `spring-boot-starter-webmvc`；不要混淆。

<div style="text-align: center;">

![Spring Security OAuth2 三种角色与令牌流转](img/oauth2-roles-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Security OAuth2 三种角色与令牌流转：上方是 Client / Authorization Server / Resource Server 的职责与 starter，中部是授权码 + PKCE 的四步流转，下方是 JWT 本地校验与 opaque token 内省两条路径。</p>

## Architecture Overview

Spring Security 把 OAuth2 拆成两条相互独立的协议边：

```text
┌──────────┐   ① 授权端（浏览器重定向 / 后端通道）   ┌─────────────────────┐
│  Client  │ ───────────────────────────────────────▶ │ Authorization Server │
│  OAuth2  │ ◀─────────────────────────────────────── │  (Spring Security   │
│  Client  │        授权码 / access token / refresh    │   AS，签发 token)    │
└────┬─────┘                                          └─────────────────────┘
     │
     │ ② 资源端：Authorization: Bearer <token>
     ▼
┌──────────────────┐    JWT：本地验签 + claim 校验
│ Resource Server  │    Opaque：introspect 调用 AS
│ (保护业务 API)   │    ─────────────────────────────▶ AS /oauth2/introspect
└──────────────────┘
```

- **① 授权端**由 Client 侧的 `OAuth2AuthorizationRequestRedirectFilter`、`OAuth2LoginAuthenticationFilter`、`OAuth2AuthorizationCodeGrantFilter` 等承担；如果是服务间调用（client_credentials），没有浏览器跳转，直接由 `OAuth2AuthorizedClientManager` 走 token endpoint。
- **② 资源端**由 Resource Server 侧的 `BearerTokenAuthenticationFilter` 承担。它只关心 `Authorization: Bearer` 头，不关心 token 是怎么签发的；JWT 用 `JwtDecoder` 本地验证，opaque token 用 `OpaqueTokenIntrospector` 远程内省。
- **Client 与 Resource Server 可以共存于同一个应用**：例如 BFF 既接收浏览器登录（客户端），又保护自身 REST API（资源服务器）；此时需要两条 `SecurityFilterChain` 或明确区分请求匹配器，不能让 Bearer 过滤器误拦截登录回调路径。

## End-to-End Flows

### Authorization Code + PKCE

1. 浏览器请求受保护资源 → Spring Security 发现未认证，保存原请求到 `RequestCache`，重定向到 `/oauth2/authorization/{registrationId}`。
2. `OAuth2AuthorizationRequestRedirectFilter` 用 `ClientRegistrationRepository` 里的 `ClientRegistration` 构造授权请求（含 `state`、`nonce`、PKCE `code_challenge`），重定向到授权服务器的 `/oauth2/authorize`。
3. 用户在授权服务器登录并同意授权，授权服务器带 `code` + `state` 重定向回客户端的 `/login/oauth2/code/{registrationId}`。
4. `OAuth2LoginAuthenticationFilter` 用 `code` + `code_verifier` 到 token endpoint 换取 access token / ID token，交给 `OAuth2UserService` 映射为 `OAuth2User`，再存为 `OAuth2AuthorizedClient`（默认 `InMemoryOAuth2AuthorizedClientService`，集群换 `JdbcOAuth2AuthorizedClientService`），最后跳回原请求。
5. 后续调用下游 API 时，由 `OAuth2AuthorizedClientManager` 取出/刷新 token，WebClient 过滤器或 `OAuth2ClientHttpRequestInterceptor` 自动带上 `Authorization: Bearer`。

细节（`ClientRegistration` 配置、PKCE 自动启用条件、`DefaultOAuth2AuthorizedClientManager` 默认 provider、WebClient / RestClient 两种拦截器）见 [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md)。

### Client Credentials

服务间调用没有用户上下文：配置 `authorization-grant-type: client_credentials`，注入 `OAuth2AuthorizedClientManager` 或直接用 `OAuth2ClientHttpRequestInterceptor`；Boot 中默认的 `DefaultOAuth2AuthorizedClientManager` 已内置 `clientCredentials()` provider，token 过期时自动刷新并重新请求。适合机器对机器、内部定时任务、批量同步。

### Resource Server: JWT vs Opaque

| 维度 | JWT | Opaque Token |
| :-- | :-- | :-- |
| 校验方式 | 本地验签（对称 key 或 JWK Set）+ 校验 `exp` / `iss` / `aud` / `nbf` | 远程调用授权服务器 introspect 端点（RFC 7662） |
| 延迟 | 低，无网络往返 | 每次请求一次内省调用；需要缓存或本地策略 |
| 撤销 | 依赖短 TTL 或黑名单，token 在过期前始终有效 | 内省返回 `active: false` 可立即失效 |
| 体积 | 较大（携带 claims） | 短，但信息需要内省后才能拿到 |
| 默认转换 | `JwtAuthenticationConverter`：`scope`/`scp` → `SCOPE_` 前缀权限 | `OpaqueTokenAuthenticationConverter` 自定义映射 |
| 典型配置 | `oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))` | `oauth2ResourceServer(rs -> rs.opaqueToken(Customizer.withDefaults()))` |

细节（`JwtValidators.createDefault()` 的 7.2.1 校验器链、issuer 校验、多租户 `JwtIssuerAuthenticationManagerResolver`、`SpringOpaqueTokenIntrospector` 与 `RestClientOpaqueTokenIntrospector` 的差异）见 [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)。

### Provider Side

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
        http.authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated())
            .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

这是 7.2 文档推荐的“授权服务器端点链 + 登录页链”写法：`OAuth2AuthorizationServerConfigurer` 在 `init` 阶段收集各 endpoint 的匹配器并暴露 `getEndpointsMatcher()`，同时自动对 token / introspection / revocation / device / PAR 等端点忽略 CSRF、对需要认证的端点设置 401 entry point；`JwtDecoder` 用授权服务器自己的 `JWKSource<SecurityContext>` 构造，确保自签发的 JWT 资源服务器与授权服务器密钥一致。默认配置、`AuthorizationServerSettings` / `TokenSettings` / `ClientSettings` 的默认值、自定义 claims（`OAuth2TokenCustomizer`）与持久化（`OAuth2AuthorizationService` / JDBC）见 [Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md)。

### OIDC on Top of OAuth2

- **Client 侧**：`oauth2Login()` 在检测到 issuer 或显式配置 `oidcLogin()` 时使用 `OidcUserService`，解析 `id_token`（`OidcIdToken`），校验 nonce、签名、`exp`、`iss`、`aud` 等；`OidcClientInitiatedLogoutSuccessHandler` 负责在本地登出后跳转到 IdP 的 `end_session_endpoint`。
- **Provider 侧**：`authorizationServer.oidc(withDefaults())` 启用 `OidcConfigurer`，暴露 `/.well-known/openid-configuration`、`/userinfo`、`/connect/register`、`/connect/logout` 等端点，并在签发 access token / ID token 时使用 `JwtGenerator` 与 `OidcUserInfoAuthenticationProvider`。
- 协议细节（ID Token 的 `nonce` / `at_hash`、UserInfo 的 `sub` 一致性、Back-Channel Logout 的 token 校验）见 [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)。

## Configuration Map

Spring Boot 的 OAuth2 配置按角色分三个前缀，互不重叠：

```yaml
spring:
  security:
    oauth2:
      client:        # Client 侧：registration.* / provider.*
        registration:
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope: read:user, user:email
        provider:
          github:
            authorization-uri: https://github.com/login/oauth/authorize
            token-uri: https://github.com/login/oauth/access_token
            user-info-uri: https://api.github.com/user
            user-name-attribute: id
      resourceserver: # Resource Server 侧：jwt.* / opaquetoken.*（注意前缀无连字符）
        jwt:
          issuer-uri: https://issuer.example.com
      authorizationserver: # 授权服务器自身设置（注意前缀无连字符；也可用 Java DSL / Settings Bean 配置）
        issuer: https://auth.example.com
```

- `client.registration.*` 定义客户端身份，`client.provider.*` 定义提供方端点；GitHub、Google、Okta 等常见提供方有内置默认值，通常只需 `client-id` / `client-secret`。
- `resourceserver.jwt.issuer-uri` 会触发 OIDC 发现（拉取 `/.well-known/openid-configuration` 得到 `jwks_uri`）并自动配置 `JwtDecoder`；如果授权服务器在内网或发现端点不可达，改用 `jwk-set-uri` 或显式 `JwtDecoder` Bean。
- Boot 4.2.1 的授权服务器属性前缀是 `spring.security.oauth2.authorizationserver`（没有连字符），由 `OAuth2AuthorizationServerAutoConfiguration` 导入的配置读取并映射为 `AuthorizationServerSettings`（`issuer`、各 endpoint 路径）与 `RegisteredClientRepository`（`client.*` 注册客户端）；需要多 issuer 或完全自定义时，直接声明 `AuthorizationServerSettings` / `RegisteredClientRepository` Bean，不要再用旧版的 `ProviderSettings`（已随 1.x 废弃）。

## Reading Path

| 你在做什么 | 先读 | 再读 |
| :-- | :-- | :-- |
| 接入第三方登录（GitHub / Google / 自研 IdP） | [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md) | [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md) |
| 保护后端 API，只接受 Bearer token | [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md) | [Security / Architecture](/docs/CS/Framework/Spring/Security/Architecture.md) |
| 自建认证中心，签发 JWT / opaque token | [Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md) | [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md) |
| 排查 401 / 403、token 转换与权限映射 | [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md) | [Security / Authorization](/docs/CS/Framework/Spring/Security/Authorization.md) |
| 写 OAuth 相关测试 | [Security / Testing](/docs/CS/Framework/Spring/Security/Testing.md) | 各子册的测试小节 |

## Links

- [Spring Security](/docs/CS/Framework/Spring/Security.md)
- [OAuth 2.0 协议](/docs/CS/CN/HTTP/OAuth.md)
- [OAuth2 Client](/docs/CS/Framework/Spring/OAuth/Client.md)
- [Resource Server](/docs/CS/Framework/Spring/OAuth/ResourceServer.md)
- [Authorization Server](/docs/CS/Framework/Spring/OAuth/AuthorizationServer.md)
- [OIDC](/docs/CS/Framework/Spring/OAuth/Oidc.md)

## References

1. [Spring Security OAuth2](https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html)
2. [Spring Security 7.2 Authorization Server Getting Started](https://docs.spring.io/spring-security/reference/servlet/oauth2/authorization-server/getting-started.html)
3. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)
4. [Spring Boot 4.2 OAuth2 Reference](https://docs.spring.io/spring-boot/4.2/reference/web/spring-security.html#web.security.oauth2)