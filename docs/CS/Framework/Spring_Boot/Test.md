## Introduction

`spring-boot-test` 在 Spring Test 的 TestContext 框架之上，提供 Boot 特有的**测试切片注解**与**测试期自动配置**。通用内容——注解矩阵、TestContext 缓存机制、事务回滚、MockMvc 用法——见 [Spring Test](/docs/CS/Framework/Spring/Test.md)；本篇聚焦 Boot 侧。

> **源码基线：`spring-boot-test`、`spring-boot-test-autoconfigure`、`spring-boot-webmvc-test`、`spring-boot-resttestclient` 4.2.1；`spring-test` 7.1.1。** 正文片段与包名均按该版本核对，不引用源码行号；Boot 侧测试默认使用 JUnit 6。

> [!WARNING]
> **Boot 4 的测试基础设施有若干破坏性变更**：
>
> - `@MockBean` / `@SpyBean` 已**移除**，改用 `@MockitoBean` / `@MockitoSpyBean`（来自 `org.springframework.test.context.bean.override.mockito`），不能写在 `@Configuration` 类里。
> - `@SpringBootTest` **不再自动配置** `MockMvc` / `RestTestClient` / `TestRestTemplate`，需要显式加 `@AutoConfigureMockMvc` / `@AutoConfigureRestTestClient` / `@AutoConfigureTestRestTemplate`。
> - `TestRestTemplate` 移到 `org.springframework.boot.resttestclient`，并新增流式的 `RestTestClient`（`org.springframework.test.web.servlet.client`）与 `@AutoConfigureRestTestClient`。
> - 切片注解与测试自动配置按技术拆到各模块，包名普遍从 `org.springframework.boot.test.autoconfigure.*` 迁到 `org.springframework.boot.<tech>.test.autoconfigure`。
> - 测试依赖按技术拆分 starter：`spring-boot-starter-webmvc-test`、`spring-boot-starter-data-jpa-test` 等；迁移期可用 `spring-boot-starter-test-classic` 兜底。

## Test Dependencies: From One Starter to Split by Technology

Boot 4 把 `spring-boot-autoconfigure` 拆成上百个模块，测试支持随之拆分。**用哪层就加哪个 test starter**：

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-webmvc-test</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-test</artifactId>
  <scope>test</scope>
</dependency>
```

| 用途 | 依赖 | 带来的能力 |
|---|---|---|
| Web MVC 层 | `spring-boot-starter-webmvc-test` | MockMvc、MockMvcTester、`@WebMvcTest`、`@AutoConfigureMockMvc` |
| WebFlux 层 | `spring-boot-starter-webflux-test` | `WebTestClient`、`@WebFluxTest`、`@AutoConfigureWebTestClient` |
| REST 客户端 | `spring-boot-starter-restclient-test` | `RestTestClient`、`MockRestServiceServer`、`@RestClientTest` |
| JPA 层 | `spring-boot-starter-data-jpa-test` | `@DataJpaTest`、TestEntityManager |
| JDBC 层 | `spring-boot-starter-jdbc-test` | `@JdbcTest`、`@AutoConfigureTestDatabase` |
| 安全 | `spring-boot-starter-security-test` | `spring-security-test`、`@WithMockUser` |

`spring-boot-starter-test` 仍保留，提供 JUnit 6、AssertJ、Mockito、Spring Test 等基础库；它本身不再把所有技术的测试自动配置都拉进来。迁移期 `spring-boot-starter-test-classic` 把所有 test 模块打成一个 POM，但不含第三方库，适合先让旧测试跑起来再按模块收窄。

> [!NOTE]
> `@AutoConfigureTestDatabase` 在 `org.springframework.boot.jdbc.test.autoconfigure`，`@DataJpaTest` 在 `org.springframework.boot.data.jpa.test.autoconfigure`，`TestEntityManager` 在 `org.springframework.boot.jpa.test.autoconfigure`。升级后 import 报错是正常现象，按新包改即可。

## Slice Testing

切片（slice）测试只启动应用的一层，是“速度”与“可信度”之间的调节旋钮。Boot 4.2.1 中 `@WebMvcTest` 的定义（省略 Javadoc）：

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@BootstrapWith(WebMvcTestContextBootstrapper.class)
@ExtendWith(SpringExtension.class)
@OverrideAutoConfiguration(enabled = false)
@TypeExcludeFilters(WebMvcTypeExcludeFilter.class)
@AutoConfigureWebMvc
@ImportAutoConfiguration
public @interface WebMvcTest {

    String[] properties() default {};

    @AliasFor("controllers")
    Class<?>[] value() default {};

    @AliasFor("value")
    Class<?>[] controllers() default {};

    boolean useDefaultFilters() default true;

    Filter[] includeFilters() default {};

    Filter[] excludeFilters() default {};

    @AliasFor(annotation = ImportAutoConfiguration.class, attribute = "exclude")
    Class<?>[] excludeAutoConfiguration() default {};

}
```

它的组件扫描范围由 `WebMvcTypeExcludeFilter` 限定为 Controller、ControllerAdvice、Converter、Filter、HandlerInterceptor、HttpMessageConverter、`SecurityFilterChain`、`WebMvcConfigurer` 等；业务 `@Service` / `@Repository` 不会进来，所以依赖要用 `@MockitoBean` 或 `@Import` 补。

| 注解 | Boot 4 包 | 启动范围 |
|---|---|---|
| `@WebMvcTest` | `org.springframework.boot.webmvc.test.autoconfigure` | Controller、Advice、校验、转换器、Filter、Security（不启数据库） |
| `@AutoConfigureMockMvc` | `org.springframework.boot.webmvc.test.autoconfigure` | 为 `@SpringBootTest` 补上 MockMvc 自动配置 |
| `@DataJpaTest` | `org.springframework.boot.data.jpa.test.autoconfigure` | JPA、Repository、嵌入式数据源 |
| `@JdbcTest` | `org.springframework.boot.jdbc.test.autoconfigure` | JdbcTemplate、嵌入式数据源 |
| `@RestClientTest` | `org.springframework.boot.restclient.test.autoconfigure` | RestClient + MockRestServiceServer |
| `@JsonTest` | `org.springframework.boot.test.autoconfigure.json` | Jackson / Gson 序列化测试 |

<div style="text-align: center;">

![Spring Boot 4.2.1 测试切片与启动成本](img/boot-test-slices.svg)

</div>

<p style="text-align: center;">图 1. Spring Boot 4.2.1 测试切片与启动成本：纯单元测试不启 Spring，切片只加载一层，全量集成测试加载完整上下文，并列出 Boot 4 测试注解与 4.2 的 TestRestTemplate 弃用变化。</p>

**选择顺序**：能不启 Spring 就不启（纯 JUnit）；逻辑只在 Web 层 → `@WebMvcTest`；只验证查询 → `@DataJpaTest`；跨层流程、过滤器链、认证授权 → `@SpringBootTest`。

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired MockMvc mockMvc;

    @MockitoBean OrderService orderService;

    @Test
    void returnsOrder() throws Exception {
        given(orderService.find("O-1")).willReturn(new OrderDto("O-1", "PENDING"));
        mockMvc.perform(get("/orders/O-1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.status").value("PENDING"));
    }
}
```

> [!NOTE]
> `@WebMvcTest` 不会扫描业务 `@Configuration` 类，自定义的 `SecurityFilterChain` 不会被自动带进来——切片里跑的是 Boot 默认安全链，表现为本该公开的 GET 返回 401、POST 返回 403。解决办法是 `@Import(SecurityConfig.class)` 把它和它依赖的 Bean 一起导入。

## Override Bean: @MockitoBean

```java
@SpringBootTest
class OrderServiceTest {

    @MockitoBean PaymentGateway gateway;
    @MockitoSpyBean InventoryClient inventory;

    @Autowired OrderService orderService;
}
```

与旧 `@MockBean` 的差异：

- 包从 `org.springframework.boot.test.mock.mockito` 迁到 Spring Framework 的 `org.springframework.test.context.bean.override.mockito`。
- 不能标注在 `@Configuration` 类里；写在测试字段或测试方法参数上。
- 每个测试方法结束后自动 reset。
- **会影响上下文缓存 key**：不同的 mock 类型 / 字段组合对应不同的上下文，直接拉长测试套件时间。可复用的 mock 配置应收敛到抽象父类。

## Web Layer and REST Client Testing

四种方式，按“启动成本”排序：

| 方式 | 启用注解 | 是否起服务器 | 适用 |
|---|---|---|---|
| `MockMvc` | `@AutoConfigureMockMvc` | 否 | MVC 请求全流程、过滤器链 |
| `RestTestClient` + MockMvc | `@AutoConfigureRestTestClient` + MockMvc | 否 | 流式断言但不启服务器 |
| `RestTestClient` + 真实端口 | `@SpringBootTest(webEnvironment = RANDOM_PORT)` + `@AutoConfigureRestTestClient` | 是 | 端到端、真实序列化与网络栈 |
| `TestRestTemplate` + 真实端口 | 同上 + `@AutoConfigureTestRestTemplate` | 是 | **4.2 已弃用，计划 4.4 移除**，只用于遗留代码 |

4.2.1 源码里的弃用声明非常明确：

```java
@Deprecated(since = "4.2.0", forRemoval = true)
public class TestRestTemplate {
    // ...
}
```

同一时期 `RestTemplate` 本身也被 Framework 7.1 标记为弃用，Boot 4.2 提供了 `RestClient` 与 `RestTestClient` 作为替代。新测试不要再用 `TestRestTemplate`：

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureRestTestClient
class OrderApiTest {

    @Autowired RestTestClient client;

    @Test
    void createsOrder() {
        client.post().uri("/orders")
              .body(new CreateOrderRequest("p-1", 2))
              .exchange()
              .expectStatus().isCreated()
              .expectHeader().location("/orders/1");
    }
}
```

> [!TIP]
> `MockMvcTester`（`org.springframework.test.web.servlet.assertj.MockMvcTester`）是 MockMvc 的 AssertJ 封装，写法是 `assertThat(mvc.get().uri("/orders")).hasStatusOk()`；在 `@WebMvcTest` 或加了 `@AutoConfigureMockMvc` 的测试里可直接注入。4.2 没有移除 `andExpect` 风格，两种可并存。

## Data Layer Testing

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class OrderRepositoryTest {

    @Autowired TestEntityManager em;
    @Autowired OrderRepository repository;

    @Test
    void findsByPublicId() {
        em.persistAndFlush(new Order("O-1", PENDING));
        em.clear();
        assertThat(repository.findByPublicId("O-1")).isPresent();
    }
}
```

两个默认值要记住：

- **切片默认替换数据源**为嵌入式内存库。查询里用了 MySQL 函数、PostgreSQL `jsonb` 等厂商语法时，跑在 H2 上等于没验证；用 `replace = Replace.NONE` 保留真实配置，配合 Testcontainers。
- **切片默认事务回滚**。`@SpringBootTest` 不自带回滚，需要自己加 `@Transactional`。

```java
@SpringBootTest
@Transactional
class UserServiceIntegrationTest {

    @Autowired UserService userService;

    @Test
    void shouldCreateUser() {
        userService.register("alice");
        // 方法结束后回滚，不污染数据库
    }
}
```

> [!WARNING]
> **`RANDOM_PORT` 下 `@Transactional` 不回滚**。请求由 Tomcat 工作线程处理，事务绑定在服务端线程上；测试线程的回滚管不到它。默认 `MOCK` 环境下请求跑在测试线程里，才能加入测试事务并回滚。切到 `RANDOM_PORT` 后必须显式清理数据；事务回滚也只覆盖数据库，文件、邮件、消息不会回滚。

## External Dependency: Testcontainers

真实依赖（数据库、Kafka、Redis）用 `spring-boot-testcontainers` + `@ServiceConnection`：

```java
@Testcontainers
@DataJpaTest
class OrderRepositoryIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:18");
}
```

需要自定义属性时用 `@DynamicPropertySource`：

```java
@DynamicPropertySource
static void props(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
}
```

`@DynamicPropertySource` 也参与上下文缓存 key 的计算——不同测试类各自写就会各建上下文。

## Context Cache

TestContext 框架加载完 `ApplicationContext` 后会缓存复用，**缓存 key 由 `MergedContextConfiguration` 唯一确定**：`locations`、`classes`、`contextInitializerClasses`、`contextCustomizers`（含 `@MockitoBean`、`@DynamicPropertySource`、`@SpringBootTest` 的 `classes` / `webEnvironment`）、`activeProfiles`、`propertySourceProperties`。任一不同都会新建上下文。

<div style="text-align: center;">

![Spring Boot 4.2.1 TestContext 缓存键与生命周期](img/boot-test-context-cache.svg)

</div>

<p style="text-align: center;">图 2. Spring Boot 4.2.1 TestContext 缓存键与生命周期：合并配置相同才命中同一个上下文；默认最多缓存 32 个，按 LRU 淘汰并关闭旧上下文。</p>

```java
@AutoConfigureMockMvc
@SpringBootTest
public abstract class AbstractIntegrationTest {
    // 统一配置，子类继承同一套缓存 key
}
```

`@DirtiesContext` 会把上下文标记为脏，下次重建——代价是重建成本，别滥用。

## JUnit 6 and @Nested

Boot 4 默认 JUnit 6，Spring 7 的 `SpringExtension` 要求 JUnit Jupiter 6.0+；JUnit 4 支持（`SpringRunner`、`SpringClassRule` 等）在 7.0 起弃用。

Spring 7 改了 `@Nested` 层次结构里的扩展上下文作用域：**默认改为测试方法作用域**（`ExtensionContextScope.TEST_METHOD`），嵌套类字段和构造参数注入从当前测试方法的上下文取值。第三方 `TestExecutionListener` 不兼容新语义时，可以退回旧行为：

```java
@SpringExtensionConfig(useTestClassScopedExtensionContext = true)
@SpringBootTest
class OrderTest {
    // @Nested ...
}
```

也可以全局设置 `spring.test.extension.context.scope=test_class`（7.0.7+ 支持，可用 `-D` 传入）；`@SpringExtensionConfig` 优先级更高。测试类用了 `@TestInstance(Lifecycle.PER_CLASS)` 时始终是类作用域，配置不生效。

## Testing of Auto-Configuration Itself

写 starter 或自动配置时，用 `ApplicationContextRunner`（及其 Web / Reactive 变体）断言条件装配结果，并用 `ImportCandidates` 断言类确实登记进了 `.imports` 清单——细节见 [SPI](/docs/CS/Framework/Spring/SPI.md)。

## Common Pitfalls

| 陷阱 | 现象 | 处理 |
|---|---|---|
| 只加 `@AutoConfigureMockMvc` 却没加 test starter | 注解无法解析 / 缺少类 | 补 `spring-boot-starter-webmvc-test` |
| `@SpringBootTest` 里 `@Autowired MockMvc` 为 null | Boot 4 不再自动配置 | 显式加 `@AutoConfigureMockMvc` |
| `@WebMvcTest` 里自定义 SecurityFilterChain 不生效 | 401 / 403 | `@Import(SecurityConfig.class)` |
| 仍用 `TestRestTemplate` | 编译告警，4.4 将移除 | 迁到 `RestTestClient` + `@AutoConfigureRestTestClient` |
| `@DataJpaTest` 跑在 H2 上“通过”但生产库失败 | 厂商 SQL 差异 | `replace = NONE` + Testcontainers |
| `RANDOM_PORT` 下事务不回滚 | 数据残留 | 显式清理，或改回 `MOCK` |
| 测试套件越来越慢 | 上下文数量膨胀 | 收敛配置到抽象父类，减少 profile / mock 组合 |
| `@Nested` 里注入行为异常 | 字段为 null 或取到旧值 | 加 `@SpringExtensionConfig(useTestClassScopedExtensionContext = true)` |

## Links

- [Spring Boot 枢纽页](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Boot 启动流程](/docs/CS/Framework/Spring_Boot/Start.md)
- [Spring Boot Actuator](/docs/CS/Framework/Spring_Boot/actuator.md)
- [Spring Test](/docs/CS/Framework/Spring/Test.md)
- [H2](/docs/CS/DB/h2/H2.md)
- [H2 Compatibility Modes](/docs/CS/DB/h2/Compatibility_Modes.md)

## References

1. [Spring Boot Reference - Testing](https://docs.spring.io/spring-boot/reference/testing/index.html)
2. [Spring Boot Appendix - Test Slices](https://docs.spring.io/spring-boot/appendix/test-auto-configuration/slices.html)
3. [Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
4. [Spring Framework Reference - Spring JUnit Jupiter Testing Annotations](https://docs.spring.io/spring-framework/reference/testing/annotations/integration-junit-jupiter.html)