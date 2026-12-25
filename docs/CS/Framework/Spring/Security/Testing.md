## Introduction

Spring Security 测试支持（`spring-security-test`）解决两个问题：**在测试里以指定身份进入安全上下文**，以及**在 MockMvc / WebTestClient 请求里携带认证与 CSRF 凭证**。前者用注解（`@WithMockUser` 等），后者用请求后处理器与安全链配置器，不依赖真实登录流程。

本页按“测试身份 → MockMvc → WebTestClient → 常见陷阱”的顺序说明 7.2.1 的测试 API。

> [!NOTE]
> **基线：Spring Security 7.2.1**（2026-12-25 核对）。`spring-security-test` 随 `spring-boot-starter-security` 的测试作用域单独引入：`testImplementation("org.springframework.security:spring-security-test")`。

## Test Authentication Annotations

### @WithMockUser

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Test
    @WithMockUser(username = "alice", roles = {"ADMIN", "USER"})
    void adminCanDelete() throws Exception { ... }
}
```

| 属性 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `value` / `username` | `"user"` | 用户名；`username` 优先 |
| `password` | `"password"` | 密码，只放进 `UsernamePasswordAuthenticationToken`，不参与校验 |
| `roles` | `{"USER"}` | 自动加 `ROLE_` 前缀，生成 `ROLE_USER` |
| `authorities` | `{}` | 不自动加前缀；指定后忽略 `roles` |
| `setupBefore` | `TestExecutionEvent.TEST_METHOD` | 测试方法执行前建立上下文，方法结束后清理 |

`@WithMockUser` 直接往 `SecurityContext` 填一个已认证的 `UsernamePasswordAuthenticationToken`，**不会调用认证过滤器、`UserDetailsService` 或 `PasswordEncoder`**。它适合验证授权规则（`hasRole`、`hasAuthority`、`@PreAuthorize`），不适合验证登录失败、密码校验、账号锁定等认证过程。

### @WithUserDetails

```java
@Test
@WithUserDetails(value = "alice", userDetailsServiceBeanName = "userDetailsService")
void userCanReadOwnOrder() { ... }
```

`@WithUserDetails` 在测试执行前调用 `UserDetailsService.loadUserByUsername(value)`，再用其返回的 `UserDetails` 构造认证对象。它依赖容器里的 `UserDetailsService` Bean，适合验证“用户的权限确实来自数据库/内存配置”的场景。默认 Bean 名是 `userDetailsService`；有多个实现时用 `userDetailsServiceBeanName` 指定。

### Custom @WithSecurityContext

当测试需要特殊 `Authentication`（例如带 MFA 权限、`OAuth2AuthenticationToken`、OIDC `OidcUser`），写自定义注解并配一个 `WithSecurityContextFactory`：

```java
@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = WithMfaUserSecurityContextFactory.class)
public @interface WithMfaUser {
    String username() default "alice";
}

public class WithMfaUserSecurityContextFactory implements WithSecurityContextFactory<WithMfaUser> {
    @Override
    public SecurityContext createSecurityContext(WithMfaUser annotation) {
        Authentication auth = UsernamePasswordAuthenticationToken.authenticated(
            annotation.username(), "n/a",
            AuthorityUtils.createAuthorityList("ROLE_USER", FactorGrantedAuthority.PASSWORD_AUTHORITY));
        SecurityContext context = SecurityContextHolder.createEmptyContext();
        context.setAuthentication(auth);
        return context;
    }
}
```

`@WithSecurityContext` 还可指定 `setupBefore`（默认 `TEST_METHOD`）与 `testExecutionEvent` 相关的生命周期；`WithSecurityContextTestExecutionListener` 负责在 JUnit 测试前后应用/清理上下文。

## MockMvc Testing

### Wiring Spring Security into MockMvc

手工搭建 MockMvc 时，**必须**显式套上 Spring Security 的配置器，否则 `springSecurityFilterChain` 不会进入 MockMvc 的过滤器链，所有请求都像是“未开启安全”：

```java
MockMvc mockMvc;

@BeforeEach
void setup(WebApplicationContext context) {
    mockMvc = MockMvcBuilders.webAppContextSetup(context)
        .apply(springSecurity())
        .build();
}
```

Spring Boot 的 `@AutoConfigureMockMvc` 会自动完成这一步；如果测试结果“应该 401 却返回 200”，先检查是否漏了 `.apply(springSecurity())`。

### Sending credentials

`SecurityMockMvcRequestPostProcessors`（包 `org.springframework.security.test.web.servlet.request`）提供请求后处理器：

```java
mockMvc.perform(get("/orders/1").with(user("alice").roles("USER")))
       .andExpect(status().isOk());

mockMvc.perform(post("/orders").with(csrf()).contentType(MediaType.APPLICATION_JSON).content(json))
       .andExpect(status().isCreated());

mockMvc.perform(get("/me").with(jwt().jwt(jwt -> jwt.claim("sub", "alice"))))
       .andExpect(status().isOk());

mockMvc.perform(get("/secured").with(httpBasic("alice", "password")))
       .andExpect(status().isOk());
```

常用方法：

| 方法 | 用途 |
| :-- | :-- |
| `user(String)` / `user(UserDetails)` | 以普通用户身份进入上下文，可链式 `.roles(...)` / `.authorities(...)` / `.password(...)` |
| `csrf()` | 为 POST/PUT/DELETE 附带合法 CSRF token（默认验证后从 request 属性读取） |
| `jwt()` | 为 OAuth2 Resource Server 构造 `BearerTokenAuthentication`，可链式定制 `jwt(...)` / `authorities(...)` |
| `opaqueToken()` | 构造不透明 token 认证 |
| `oidcLogin()` | 构造 OIDC 登录认证（`OidcUser`、`OidcIdToken`） |
| `authentication(Authentication)` | 直接塞入指定 `Authentication` |
| `securityContext(SecurityContext)` | 直接塞入安全上下文 |
| `anonymous()` | 以匿名身份发送请求 |
| `httpBasic(username, password)` | 生成 `Authorization: Basic ...` 头并让 Basic 过滤器处理 |
| `digest()` / `digest(username)` | Digest 认证测试 |

`SecurityMockMvcRequestBuilders.formLogin()` / `logout()` 则模拟表单登录与退出的**真实请求**（不是直接塞上下文），并且会自动带上 CSRF token：

```java
mockMvc.perform(formLogin().user("alice").password("secret"))
       .andExpect(authenticated().withUsername("alice"));

mockMvc.perform(logout())
       .andExpect(unauthenticated());
```

`formLogin()` 走 `UsernamePasswordAuthenticationFilter`，能覆盖认证提供者、失败处理器、成功处理器；`@WithMockUser` 则绕过这些环节。测试认证流程用 `formLogin()`，测试授权分支用 `@WithMockUser` 或 `.with(user(...))`。

### CSRF in MockMvc

开启 CSRF 后，POST/PUT/DELETE 默认需要 token，测试中两种处理方式：

```java
// 方式一：请求后处理器附带 token
mockMvc.perform(post("/orders").with(csrf()));

// 方式二：用 SecurityMockMvcRequestBuilders 的登录/退出 builders（自动带 token）
mockMvc.perform(formLogin());
```

`.with(csrf())` 会根据当前 `CsrfTokenRepository` 与 `CsrfTokenRequestHandler` 生成/设置 token；如果测试使用 `csrf.spa()`（Cookie 仓库），建议同时断言响应 Cookie 或使用真实前端同款 header：

```java
mockMvc.perform(post("/api/orders")
        .cookie(csrfCookie)
        .header("X-XSRF-TOKEN", tokenValue));
```

如果项目错误地把 CSRF 关闭了，`.with(csrf())` 不会报错，但测试也无法证明防护生效；应专门写一个“不带 token 的 POST 返回 403”的反向断言。

## WebTestClient Testing

响应式应用用 `WebTestClient` + `SecurityMockServerConfigurers`（包 `org.springframework.security.test.web.reactive.server`）：

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureWebTestClient
class OrderRouterTest {
    @Autowired WebTestClient client;

    @Test
    void userCanRead() {
        client.mutateWith(mockUser("alice").roles("USER"))
              .get().uri("/orders/1")
              .exchange()
              .expectStatus().isOk();
    }

    @Test
    void jwtIsAccepted() {
        client.mutateWith(mockJwt().jwt(jwt -> jwt.claim("sub", "alice")))
              .get().uri("/api/orders/1")
              .exchange()
              .expectStatus().isOk();
    }
}
```

常用配置器：`springSecurity()`（套用安全过滤器链）、`mockUser()`、`mockJwt()`、`mockOpaqueToken()`、`mockOidcLogin()`、`csrf()`。注意 `client.mutateWith(...)` 返回新的 `WebTestClient` 实例，不会污染共享的 `client`；多个测试并行时不要直接修改 `client` 的默认配置。

如果是手工搭建的 WebTestClient：

```java
WebTestClient client = WebTestClient.bindToApplicationContext(context)
    .apply(springSecurity())
    .build();
```

同样，漏掉 `springSecurity()` 会让安全链完全不执行。

## Testing Method Security

`@WithMockUser` 对 `@PreAuthorize` / `@PostAuthorize` 有效，但前提是测试经过 Spring 代理调用 Bean（不要在测试里 `new OrderService()`，否则拦截器不生效）：

```java
@SpringBootTest
class OrderServiceSecurityTest {
    @Autowired OrderService orderService;

    @Test
    @WithMockUser(username = "bob", authorities = "order:read")
    void readerCanFind() {
        assertThat(orderService.findById("1")).isNotNull();
    }

    @Test
    @WithMockUser(username = "bob")
    void anonymousCannotDelete() {
        assertThatThrownBy(() -> orderService.delete("1"))
            .isInstanceOf(AccessDeniedException.class);
    }
}
```

测试方法安全时注意：

- **`@PostAuthorize` 依赖方法正常返回**：方法返回 `Mono` 时要在 `StepVerifier` 里订阅并断言 `AccessDeniedException` 错误信号；未订阅的 `Mono` 不会触发 `@PostAuthorize`。
- **`@WithMockUser` 只填上下文，不触发 `@PreAuthorize` 之外的方法级校验**：例如 MFA 条件（`@EnableMultiFactorAuthentication`）要求 `FactorGrantedAuthority`，普通 `@WithMockUser` 的权限列表不包含 factor authority，会被判定为缺少因子；需要自定义 `@WithSecurityContext` 或在请求里带齐 factor。
- **`@WithMockUser` 与真实认证的差异**：`Authentication.getName()`、`getAuthorities()` 一致，但没有 `Credentials`、`Details` 与 provider 信息；依赖 `WebAuthenticationDetails` 的代码（IP、sessionId）在注解测试里为空。

<div style="text-align: center;">

![Spring Security 测试工具](../img/security-testing.svg)

</div>

<p style="text-align: center;">图 1. Spring Security 测试工具选择：注解建立测试身份，MockMvc / WebTestClient 后处理器模拟真实请求携带的凭证，方法安全通过代理调用验证。</p>

## Common Pitfalls

| 现象 | 原因与处理 |
| :-- | :-- |
| 测试里所有请求都是 200，未认证也能访问 | MockMvc / WebTestClient 没套 `springSecurity()`；或测试用的 `SecurityFilterChain` 被 `@WebMvcTest` 切片排除了，需要 `@Import(SecurityConfig.class)` |
| POST 返回 403 | 开启了 CSRF 但测试没带 `.with(csrf())`；测试 SPA 的 Cookie 仓库时还要带 `X-XSRF-TOKEN` |
| `@WithMockUser` 不生效 | 在非 Spring 代理对象上直接调用方法；或使用了自定义 `SecurityContextHolderStrategy` / `@DirtiesContext` 清理时机不对；检查是否被 `@WebMvcTest` 排除过滤链 |
| `@WithUserDetails` 报找不到 Bean | 测试切片没有加载 `UserDetailsService`；用 `@Import` 引入配置或改用 `@SpringBootTest` |
| `@WithMockUser` 用户有 `ROLE_ADMIN`，但 `hasAuthority("ADMIN")` 失败 | `roles` 会自动加 `ROLE_` 前缀；要精确控制权限用 `authorities = "ADMIN"` |
| 响应式测试拿不到认证信息 | 在 `flatMap` 里取 `ReactiveSecurityContextHolder` 但 `contextWrite` 写在订阅链上游；`@WithMockUser` 不适用于 WebTestClient，它是基于 Reactor 上下文的另一套机制 |

## Links

- [Security](/docs/CS/Framework/Spring/Security.md)
- [Authentication](/docs/CS/Framework/Spring/Security/Authentication.md)
- [Authorization](/docs/CS/Framework/Spring/Security/Authorization.md)
- [Reactive](/docs/CS/Framework/Spring/Security/Reactive.md)
- [Spring Test](/docs/CS/Framework/Spring/Test.md)

## References

1. [Spring Security Testing](https://docs.spring.io/spring-security/reference/servlet/test/index.html)
2. [Spring Security Testing WebTestClient](https://docs.spring.io/spring-security/reference/reactive/test/web/webtestclient.html)
3. [Spring Security 7.2.1 Source](https://github.com/spring-projects/spring-security/tree/7.2.1)