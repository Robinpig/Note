## Introduction

Spring Test 是 `spring-test` 模块提供的测试支持，核心是 **TestContext Framework**：它在 JUnit / TestNG 等测试框架之上，用 `TestContextManager` + 一组有序的 `TestExecutionListener` 统一管理测试期间的 `ApplicationContext` 创建、依赖注入、事务回滚、Mock Bean 覆盖、上下文缓存等横切能力。

在 Spring Boot 中，`spring-boot-starter-test` 把 TestContext、JUnit Jupiter、AssertJ、Hamcrest、Mockito、JSONassert 等打包在一起，并通过 `@SpringBootTest` 及各类切片测试注解提供开箱即用的装配；Boot 侧的切片测试、模块化 test starter、`RestTestClient`、Testcontainers 等细节见 [Spring Boot 测试](/docs/CS/Framework/Spring_Boot/Test.md)。

> 源码基线：`spring-test` **7.1.1** 官方源码。正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

> [!WARNING]
> Boot 4 的模块化同样拆分了测试依赖：单个 `spring-boot-starter-test` 不再覆盖各技术的测试支持，Web 层另需 `spring-boot-starter-webmvc-test`（响应式对应 `spring-boot-starter-webflux-test`）等。迁移期可先用 `spring-boot-starter-test-classic` 兜底。

<div style="text-align: center;">

![Spring Test 生命周期、默认监听器与上下文缓存](img/testcontext-lifecycle.svg)

</div>

<p style="text-align: center;">图 1. Spring Test 生命周期、默认监听器与上下文缓存：上方是 JUnit 到 ApplicationContext 的执行入口，中部是 7.1.1 默认注册的 12 个 TestExecutionListener 顺序，下方是缓存 key、上限与测试事务 / Web 环境的边界。</p>

## Architecture

TestContext Framework 把“测试类”和“Spring 容器”解耦，测试代码只需声明注解，框架负责其余横切能力。

| 角色 | 源码位置 | 作用 |
| :--- | :--- | :--- |
| `TestContextManager` | `org.springframework.test.context` | 每个测试类一个，串起测试生命周期与监听器回调 |
| `TestContext` | `org.springframework.test.context` | 持有测试类、`MergedContextConfiguration`、当前测试实例与异常 |
| `TestContextBootstrapper` | `org.springframework.test.context.support` | 构建 `TestContext`、解析 `@BootstrapWith`、提供默认监听器 |
| `ContextLoader` | `org.springframework.test.context` | 根据配置真正创建、加载、关闭 `ApplicationContext` |
| `ContextCache` | `org.springframework.test.context.cache` | 按 `MergedContextConfiguration` 缓存已加载上下文 |
| `TestExecutionListener` | `org.springframework.test.context` | 在准备类 / 实例 / 方法前后插入横切逻辑 |

`TestContextManager` 构造器体现了这条装配关系：

```java
	public TestContextManager(TestContextBootstrapper testContextBootstrapper) {
		this.testContext = testContextBootstrapper.buildTestContext();
		this.testContextHolder = ThreadLocal.withInitial(() -> copyTestContext(this.testContext));
		registerTestExecutionListeners(testContextBootstrapper.getTestExecutionListeners());
	}
```

可以看到：`TestContext` 由 bootstrapper 构建；监听器列表也由 bootstrapper 解析（合并 `spring.factories` 默认项与 `@TestExecutionListeners` 声明），随后注册进 `TestContextManager`。

## Execution Lifecycle

测试的每个阶段，外部框架（JUnit Jupiter 的 `SpringExtension`）都会调用 `TestContextManager` 的对应方法，再由它遍历所有 `TestExecutionListener`：

1. `beforeTestClass`：类级准备，监听器可决定是否提前加载上下文、标记类级 `@DirtiesContext`；
2. `prepareTestInstance`：实例化后向测试对象注入依赖，并执行 Bean 覆盖；
3. `beforeTestMethod` / `beforeTestExecution`：方法级准备；事务监听器在 `beforeTestMethod` 开启事务，`@Sql` 在 `beforeTestMethod` 执行，其他业务前置逻辑可放在 `beforeTestExecution`（在事务开启之后、测试方法之前）；
4. 执行测试方法；
5. `afterTestExecution` / `afterTestMethod`：执行 `@Sql` 后置脚本、决定事务提交或回滚、重置 Mock、记录应用事件；
6. `afterTestClass`：清理类级状态，处理类级 `@DirtiesContext`、关闭不需要保留的上下文。

`@BeforeEach` / `@AfterEach`（JUnit 生命周期）夹在 Spring 监听器回调之间：`beforeEach` 在 `beforeTestMethod` 之后、`beforeTestExecution` 之前执行；`afterEach` 在 `afterTestExecution` 之后、`afterTestMethod` 之前执行。需要“事务已开启后、测试方法前”执行的逻辑，应使用 `beforeTestExecution` 阶段的监听器或在测试方法内显式处理，而不是 `@BeforeEach`。

## Default Listeners

默认监听器不是硬编码在 `TestContextManager` 里，而是由 `spring-test` 的 `META-INF/spring.factories` 声明，按声明顺序加载。7.1.1 的默认顺序如下：

| 顺序 | Listener | 职责 |
| :--- | :--- | :--- |
| 1 | `ServletTestExecutionListener` | 把 `MockHttpServletRequest` 等绑定到 `RequestContextHolder`，让 `@Autowired HttpServletRequest` 在测试里可用 |
| 2 | `DirtiesContextBeforeModesTestExecutionListener` | 处理 `BEFORE_CLASS` / `BEFORE_TEST_CLASS` 等前置 `@DirtiesContext` |
| 3 | `ApplicationEventsTestExecutionListener` | 支持 `@RecordApplicationEvents` 注册事件记录器 |
| 4 | `BeanOverrideTestExecutionListener` | 处理 `@MockitoBean` / `@MockitoSpyBean` / `@TestBean` 等覆盖并重新注入测试实例 |
| 5 | `DependencyInjectionTestExecutionListener` | 执行测试实例的 `@Autowired` / `@Resource` 注入 |
| 6 | `MicrometerObservationRegistryTestExecutionListener` | 为测试注入 / 清理 `ObservationRegistry` |
| 7 | `DirtiesContextTestExecutionListener` | 处理方法级 `@DirtiesContext`（默认 `AFTER_TEST_METHOD`）与类级收尾 |
| 8 | `CommonCachesTestExecutionListener` | 上下文被标记脏时清理相关缓存 |
| 9 | `TransactionalTestExecutionListener` | 开启测试事务、默认回滚、支持 `@Commit` / `@Rollback` / `TestTransaction` |
| 10 | `SqlScriptsTestExecutionListener` | 执行 `@Sql` / `@SqlGroup` 脚本 |
| 11 | `EventPublishingTestExecutionListener` | 把测试期间的应用事件记录到 `ApplicationEvents` |
| 12 | `MockitoResetTestExecutionListener` | 方法结束后重置 `@MockitoBean`，避免测试间串扰 |

第三方模块也会按需追加自己的监听器：Spring Security 通过自己的 `spring.factories` 注册 `WithSecurityContextTestExecutionListener` 与 `WithSecurityMockMvcRequestPostProcessorsTestExecutionListener`；Spring 响应式测试提供 `ReactorContextTestExecutionListener`。Boot 的 `@SpringBootTest` 还通过自定义 `TestExecutionListener` 完成 `SpringBootContextLoader` 等相关工作。

扩展自定义监听器时有两种方式：

```java
@ContextConfiguration
@TestExecutionListeners(
        listeners = MyListener.class,
        mergeMode = TestExecutionListeners.MergeMode.MERGE_WITH_DEFAULTS)
class MyTest {
}
```

`mergeMode` 默认是 `REPLACE_DEFAULTS`：**只写 listener 不写 mergeMode 会把上面 12 个默认监听器全部替换掉**，典型后果是 `@Autowired` 注入失效、`@Transactional` 不回滚。需要追加时应显式设置 `MERGE_WITH_DEFAULTS`。

## Context Caching

TestContext Framework 为加载过的 `ApplicationContext`（或 `WebApplicationContext`）维护缓存，供同一 JVM 中配置相同的后续测试复用。

- 缓存 key 是 `MergedContextConfiguration`，包含：配置类 / XML 位置、`contextInitializerClasses`、active profiles、property sources、`ContextCustomizer`（如 `@MockitoBean`、`@DynamicPropertySource` 产生的定制）、`ContextLoader`、`parent` 等；
- 只要以上有一项不同，就视为不同上下文并新建条目；
- `DefaultContextCache` 的默认上限是 `32`，由 `ContextCache.DEFAULT_MAX_CONTEXT_CACHE_SIZE` 定义，可用系统属性 / Spring 属性 `spring.test.context.cache.maxSize` 调整；超过上限时按 LRU 关闭最久未使用的上下文；
- `@DirtiesContext` 会把对应 key 标记为脏并在指定时机关闭、移除，后续测试重新创建上下文；
- JUnit 参数化测试的不同参数组合共用同一个类级配置 key，因此复用同一个上下文，不会按参数各起一份；
- `@Nested` 内部类如果配置与外部类不同（例如额外的 `@MockitoBean`、`@TestPropertySource`），会产生新的 key 与上下文。

实践建议：

- 尽量统一测试的 context 配置，避免为每个类写不同的 `@TestPropertySource`、`@ActiveProfiles` 或 `@MockitoBean` 组合；
- `@DynamicPropertySource` 注入的端口、地址在相同值下共享上下文；Testcontainers 场景要保证容器按静态方式复用；
- 只有确实污染了单例 Bean 状态时才用 `@DirtiesContext`，它非常昂贵；
- 测试变慢时，打开 `DEBUG` 日志查看 `DefaultContextCache` 的缓存统计，定位是哪些 key 把上下文数量撑大。

## Transactions

测试方法上标注 `@Transactional` 时，`TransactionalTestExecutionListener` 会在测试前开启事务，并在测试结束后默认**回滚**：

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired UserRepository repository;

    @Test
    @Transactional
    void shouldSaveUser() {
        repository.save(new User("alice"));
        // 方法结束默认 rollback，不会真正落库
        assertThat(repository.findByName("alice")).isPresent();
    }
}
```

- 改成真实提交用 `@Commit` 或 `@Rollback(false)`；
- 在事务内手动控制提交 / 回滚用 `TestTransaction`：`start()`、`end()`、`commit()`、`rollback()`、`flagForRollback()`、`flagForCommit()`、`isActive()`；
- `@Sql` 脚本默认加入测试事务并在回滚时一起撤销；`@SqlConfig(transactionMode = SqlConfig.TransactionMode.ISOLATED)` 可让脚本在独立事务中执行并提交，适合准备“测试回滚也撤不掉”的数据；
- `@Transactional` 只在测试线程开启事务。`webEnvironment = RANDOM_PORT` / `DEFINED_PORT` 时，HTTP 请求由容器线程处理并自行提交，测试线程的事务无法覆盖，**不会回滚**；`MOCK` 环境（`@WebMvcTest`、`@DataJpaTest` 默认）才会加入测试事务。

`@Rollback` 的值只影响当前测试方法；类级 `@Transactional` 与 `@Rollback` 可以合并使用。被 `@Transactional` 测试调用的业务方法如果传播行为是 `REQUIRES_NEW`，会开启独立事务并真实提交，需要注意。

## Bean Overrides

`@MockitoBean` 与 `@MockitoSpyBean` 由 Spring Framework 6.2 引入，位于 `org.springframework.test.context.bean.override.mockito`，用来取代 Boot 的 `@MockBean` / `@SpyBean`（后者在 Boot 3.4 弃用、Boot 4 已移除）。

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired MockMvc mvc;

    @MockitoBean UserService userService;

    @Test
    void getUser() throws Exception {
        when(userService.findById(1L)).thenReturn(new User(1L, "alice"));
        mvc.perform(get("/users/1"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.name").value("alice"));
    }
}
```

- 覆盖发生在上下文刷新阶段：`BeanOverrideContextCustomizerFactory` 把被覆盖的 Bean 名称与类型纳入 `ContextCustomizer`，因此会进入上下文缓存 key；
- 被覆盖的 Bean 如果已经被其他 Bean 注入，会触发依赖重建 / 重新注入；
- `@MockitoBean` 默认按类型匹配，也可用 `name` 指定 Bean 名；对应 Bean 不存在时会自动创建并注册一个 mock，若要求必须覆盖已有 Bean 可设 `enforceOverride = true` 让测试失败；`@MockitoSpyBean` 包装真实 Bean；
- `@TestBean` 更轻量，允许用静态工厂方法或 `Supplier` 提供测试用的替代实例，不依赖 Mockito；
- `MockitoResetTestExecutionListener` 在每个测试方法后重置 mock，避免跨测试累积交互；
- `@MockitoBean` 的覆盖发生在 BeanFactory 后处理阶段：类型能匹配到已有定义则替换，匹配不到则新增一个 mock Bean；对切片测试里 Controller 依赖但完全没进上下文的 Bean，应补充 `@Import` 或 `@TestConfiguration`，或设 `enforceOverride = true` 尽早暴露配置偏差。

## Web Testing

### MockMvc

`MockMvc` 不启动 Servlet 容器，直接驱动 `DispatcherServlet` 与 MVC 基础设施，可对状态码、响应头、JSON、视图、Flash 属性、请求属性做断言：

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired MockMvc mvc;
    @MockitoBean UserService userService;

    @Test
    void getUser() throws Exception {
        when(userService.findById(1L)).thenReturn(new User(1L, "alice"));
        mvc.perform(get("/users/1"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.name").value("alice"));
    }
}
```

> [!WARNING]
> `@WebMvcTest` 的组件扫描并不覆盖普通 `@Configuration`（除非用 `@TestConfiguration` 显式导入或 `@Import`），自定义的 `SecurityFilterChain` 不会自动生效，切片里跑的是 Boot 默认安全链——表现为本该公开的 GET 变 401、POST 变 403。需要真实安全配置时应 `@Import(SecurityConfig.class)`。

### End-to-End Client

需要真正监听端口做端到端调用时：

- 响应式（WebFlux）：注入 `WebTestClient`（`@AutoConfigureWebTestClient`）；
- Servlet（Boot 4）：使用 `RestTestClient` 替代迁移后的 `TestRestTemplate`，它基于 `RestClient`，是 Boot 4 的新默认：

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
class UserApiTest {

    @Autowired RestTestClient rest;

    @Test
    void getUser() {
        rest.get().uri("/users/1").exchange()
            .expectStatus().isOk()
            .expectBody(User.class).isEqualTo(new User(1L, "alice"));
    }
}
```

## JUnit Integration

Spring 7 起，`SpringExtension` 默认使用**测试方法作用域**的 `ExtensionContext`，在 `@Nested` 嵌套测试里注入行为更一致。需要退回“整个测试类共享一个 `ExtensionContext`”的旧行为时：

```java
@SpringExtensionConfig(useTestClassScopedExtensionContext = true)   // Spring 7 新增
class MyTest { … }
```

也可全局设置 `spring.test.extension.context.scope=test_class`（Spring 7.0.7+）一次性切换。注解上的配置优先级高于全局属性；如果顶层类使用 `@TestInstance(PER_CLASS)`，`SpringExtension` 会自动采用类级作用域的 `ExtensionContext`，无需显式配置。

## Common Pitfalls

| 现象 | 常见原因 | 处理 |
| :--- | :--- | :--- |
| `@Autowired` 字段为 null | `@TestExecutionListeners` 没写 `MERGE_WITH_DEFAULTS`，默认监听器被替换 | 加上 `mergeMode = MERGE_WITH_DEFAULTS`，或别手写该注解 |
| 测试套件越跑越慢、上下文数量多 | 每个类配置不同的 property / profile / Mock 组合，缓存命中率低 | 合并测试配置、减少 `@DirtiesContext`，查看缓存统计 |
| `@Transactional` 测试改了库却没回滚 | 用了真实端口（`RANDOM_PORT` / `DEFINED_PORT`），或业务方法 `REQUIRES_NEW` | 改为 `MOCK` 环境；或显式清理数据、用独立事务 |
| `@Sql` 脚本执行但数据在回滚后消失 | 脚本默认执行在测试事务内 | 需要持久数据时用 `@SqlConfig(transactionMode = SqlConfig.TransactionMode.ISOLATED)` |
| 预期 401/403 但测试里实际不同 | `@WebMvcTest` 未导入自定义安全配置 | `@Import(SecurityConfig.class)` 或补 `@TestConfiguration` |
| `@MockitoBean` 没有替换到目标 Bean | 类型不匹配，或上下文里有多个同类型候选 | 用 `name` 指定 Bean 名；必要时设 `enforceOverride = true` 检查是否真的覆盖到已有 Bean |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring Boot Testing](/docs/CS/Framework/Spring_Boot/Test.md)
- [IoC Container](/docs/CS/Framework/Spring/IoC.md)
- [Spring Web MVC](/docs/CS/Framework/Spring/MVC.md)
- [Spring JPA](/docs/CS/Framework/Spring/JPA.md)
- [Spring Security](/docs/CS/Framework/Spring/Security.md)

## References

1. [Spring Framework Reference - Testing](https://docs.spring.io/spring-framework/reference/testing.html)
2. [Spring Framework Javadoc - TestContext Framework](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/test/context/package-summary.html)
3. [Spring Boot Reference - Testing](https://docs.spring.io/spring-boot/reference/testing/index.html)
4. [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
