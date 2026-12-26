## Introduction

单体（monolith）这个词常年带着贬义，但真正让大型系统难以维护的从来不是“部署在一起”，而是**边界的丧失**：

- 任何类都能 import 任何类，几个月后依赖图变成一张网；
- 一个模块的改动会波及看起来毫不相干的模块；
- 想拆出微服务时，发现根本拆不动——连边界在哪都不知道；
- 甚至同一次提交里，两个团队改了同一批类，冲突不断。

[Spring Modulith](https://spring.io/projects/spring-modulith) 的思路是：**既不急着拆服务，也不要无边界**。它用 Spring Boot 的包结构表达模块边界，再由一组约定、校验、事件与文档工具强化这些边界，让单体保持“可拆而尚未拆”的状态。

它不是一个运行时容器，也不是要替换 Spring——本质是**一组包级约定 + 与之配套的静态校验、事件发布注册表、事件外发与架构文档工具**。模块划分不靠新配置文件，而是直接读包结构；模块之间不靠互相注入实现类，而是优先发事件。

### Version Baseline

> [!NOTE]
> 本文以 **Spring Modulith 2.2.0** 源码与参考文档为基线（配套 Spring Framework 7.1 / Spring Boot 4.2）。2.2 的核心增量是 Event Publication Registry 的完成时机原子化、失败放弃策略、状态查询接口与 JDBC 归档支持，见文末 Changes in 2.2。

Spring Modulith 2.x 把基线升到 Spring Boot 4 / Framework 7，并迁移到 JSpecify 空安全。2.0 重做了 Event Publication Registry 的状态模型（下文详述），移除了旧的 `@ApplicationEventListener` 注解；2.2 又在此之上补齐了失败处置闭环。

<div style="text-align: center;">

![Spring Modulith 模块边界、事件解耦与发布注册表](img/modulith-module-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Modulith 全景：上方是包级模块模型与校验入口，中部是模块经事件解耦并由 Event Publication Registry 持久化投递记录，下方是事件外发、运行时初始化与文档可视化。</p>

## Mental Model

在进入 API 之前，先建立四层心智模型。Spring Modulith 的所有能力都挂在这四层上：

| 层次 | 核心对象 | 解决的问题 | 失效方式 |
| :--- | :--- | :--- | :--- |
| 模块模型 | `ApplicationModules` / `ApplicationModule` | 用包结构定义模块、依赖与暴露面 | 包结构混乱，模块边界只是名字 |
| 边界校验 | `verify()` / `Violations` | 在测试或启动时拦住跨模块内部访问、循环依赖 | 仅写在文档里，没人执行 |
| 事件可靠性 | `PersistentApplicationEventMulticaster` / `EventPublicationRegistry` | 业务事务与异步监听之间不丢事件、可重试、可放弃 | 只发进程内事件，崩溃即丢 |
| 外发与文档 | `EventExternalizationConfiguration` / `Documenter` | 对内解耦、对外稳定契约，并让架构图随代码更新 | 手写文档与代码脱节 |

四层是递进的：**模块模型定义边界，校验让边界生效，事件让模块不必直接依赖彼此，注册表让异步协作可靠，文档让边界可见**。少掉校验，约定退化为君子协定；少掉注册表，事件驱动的解耦只适用于允许丢事件的场景。

## Application Module

### Package Boundary

Modulith 的模块是**单个 Spring Boot 应用内的包级划分**，不是 Maven 多模块，也不是微服务。默认策略下，主应用类所在包是根包，它的**直接子包**各自成为一个应用模块：

```text
com.example.shop
├── ShopApplication.java            ← 根包，不属于任何子模块
├── order/                          ← 模块 order（基础包）
│   ├── Order.java                  ← 基础包类型：默认对外可见
│   ├── OrderService.java
│   ├── api/                        ← 命名接口，显式对外
│   │   ├── package-info.java
│   │   └── OrderPlaced.java
│   └── internal/                   ← 子包中的内部实现，默认隐藏
│       └── OrderRepository.java
├── inventory/                      ← 模块 inventory
│   ├── InventoryService.java
│   └── package-info.java
└── shared/                         ← 可作为共享模块
    └── Money.java
```

这里有一个容易记反的细节：**模块基础包里的类型默认就是暴露的**，它们组成隐式的未命名接口（unnamed named interface）；真正默认隐藏的是基础包**之下**的子包类型，除非某个子包包上，或某些类型上，声明了 `@NamedInterface`。

模块也可以嵌套。`com.example.shop.order.internal` 如果被识别为子包，它可能形成嵌套模块；实际建模会结合 `ApplicationModuleDetectionStrategy` 与包上注解判断。

### Detection Strategies

`ApplicationModules.of(Class<?>)` 默认使用**直接子包**策略，但模块探测是可替换的：

```java
public interface ApplicationModuleDetectionStrategy {

	Stream<JavaPackage> getModuleBasePackages(JavaPackage basePackage);

	default NamedInterfaces detectNamedInterfaces(JavaPackage basePackage,
			ApplicationModuleInformation information) {
		return NamedInterfaces.of(basePackage, information);
	}

	static ApplicationModuleDetectionStrategy directSubPackage() {
		return pkg -> pkg.getDirectSubPackages().stream();
	}

	static ApplicationModuleDetectionStrategy explicitlyAnnotated() {
		return pkg -> Stream.of(ApplicationModule.class, JMoleculesTypes.getModuleAnnotationTypeIfPresent())
				.filter(Objects::nonNull)
				// …
```

- **`directSubPackage()`**：默认策略。根包下每个直接子包就是一个模块，适合大多数按业务分包的单体。
- **`explicitlyAnnotated()`**：只把显式标注 `@ApplicationModule`（或 jMolecules 的 `@Module`）的包认作模块，适合已有层次化包结构、只想圈出一部分模块边界的老项目。
- 自定义实现：通过 `spring.modulith.detection-strategy` 配置，取内置值 `direct-sub-packages` / `explicitly-annotated`，或填自定义策略类的全限定名；旧方式（在 `META-INF/spring.factories` 注册 `ApplicationModuleSourceFactory` / 探测策略）已被标记为弃用。

模块探测不是“扫描所有类”，而是先确定模块基础包，再用 ArchUnit 导入类型关系，最后归并依赖。嵌套模块的父子关系、`sharedModules`、`additionalPackages` 都在这一步进入模型。

### Module Metadata

`@SpringBootApplication` 是普通的 Boot 入口；如果希望启用 Modulith 的约定与元数据，使用 `@Modulith`（它是 `@SpringBootApplication` + `@Modulithic` 的组合）：

```java
@Modulith(
    systemName = "Shop",
    sharedModules = "shared",
    additionalPackages = "com.example.platform"
)
class ShopApplication {
    public static void main(String[] args) {
        SpringApplication.run(ShopApplication.class, args);
    }
}
```

也可以只用 `@Modulithic` 而不替换 `@SpringBootApplication`，两者区别如下：

| 注解 | 作用 | 常见用法 |
| :--- | :--- | :--- |
| `@Modulith` | `@SpringBootApplication` + `@Modulithic` 组合 | 普通 Modulith 应用入口 |
| `@Modulithic` | 声明系统名、共享模块、额外基础包、模块命名策略 | 已有 `@SpringBootApplication`，只想加 Modulith 配置 |
| `@ApplicationModule` | 包级：模块标识、显示名、允许依赖、开/闭类型 | `package-info.java` 中描述单个模块 |
| `@NamedInterface` | 包级或类型级：把包或类型标记为对外命名接口 | 暴露受限 API 子包 |

```java
@org.springframework.modulith.ApplicationModule(
    displayName = "Order Management",
    allowedDependencies = {
        "inventory::api",
        "payment",
        "shared"
    }
)
package com.example.shop.order;
```

`allowedDependencies` 的写法在 Visibility 一节展开。模块描述还可以写在 `package-info.java` 的 Javadoc 中，文档生成器会把它抽取为模块说明。

### Shared and Open Modules

- **共享模块（shared modules）**：通过 `@Modulithic(sharedModules = ...)` 声明。所有模块都被允许依赖共享模块，无需写进 `allowedDependencies`；共享模块仍参与可见性与循环依赖检测，若要跳过环检测需显式声明为 `OPEN`。它适合公共类型、Spring 配置与基础设施组件，不适合把业务逻辑塞进去。
- **开放模块（open module）**：在 `package-info.java` 上声明 `@ApplicationModule(type = Type.OPEN)`。开放模块不隐藏内部实现，也不参与循环依赖检测；它内部所有类型都属于未命名接口。默认是 `Type.CLOSED`。
- **额外基础包（additionalPackages）**：当主应用类所在包之外还有并列的根包（例如 `com.example.platform`）时，把它们一起纳入 Modulith 扫描范围。配合 `useFullyQualifiedModuleNames = true` 可以避免两个根包下同名子包的模块名冲突。

```java
@Modulithic(useFullyQualifiedModuleNames = true)
```

## Visibility and Dependencies

### Named Interfaces

这是 Modulith 最有特色的一点：**`public` 不等于“别的模块可以用”**。

JVM 的可见性单位是包，而一个模块内部往往需要跨子包使用 `public` 类。Modulith 在 Java 可见性之上加了一层**模块级可见性**：

- 模块**基础包**里的类型默认对外可见，组成隐式的 unnamed named interface；
- 基础包**子包**里的类型默认不可被其它模块访问；
- 包或类型上声明 `@NamedInterface` 后，它们成为显式对外契约；
- 模块内部跨包可以自由使用 `public`，出模块才受约束。

命名接口通常声明在子包的 `package-info.java` 上：

```java
@org.springframework.modulith.NamedInterface("api")
package com.example.order.api;
```

`@NamedInterface` 也支持直接标在类型上（`@Target({PACKAGE, TYPE})`），此时这个类型单独加入指定名称的命名接口；一个类型可以同时属于多个命名接口：

```java
@NamedInterface({"api", "events"})
public record OrderPlaced(Long orderId) {
}
```

2.0 起，类型级命名接口默认**自动传播**（`propagate = true`）：如果某个类型被显式标为命名接口，而它公开方法的参数或返回类型位于同一个包空间内，那些相关类型也会被纳入同一个命名接口。这个传播是沿着**公开方法签名**发生的，不是任意引用；不想要传播时显式写 `@NamedInterface(propagate = false)`。

需要特别区分：

- 在基础包里的类型上声明 `@NamedInterface` 但不写名称，是非法的——基础包类型已经有 unnamed 归属，显式命名必须写明名字。
- 基础包里的类型即使没有任何子包命名接口，也仍然通过 unnamed 接口对外可见；**“没有命名接口时连根包都不暴露”是常见误解**。
- 把子包声明为 `@NamedInterface` 后，该子包下的类型才进入对外暴露面，未声明的兄弟子包仍然隐藏。

<div style="text-align: center;">

![Spring Modulith 模块可见性与依赖规则](img/modulith-visibility.svg)

</div>

<p style="text-align: center;">图 2. 模块可见性与允许依赖：order 模块的基础包类型自动可见，api 子包通过 @NamedInterface 显式暴露，internal 与 repository 子包对外隐藏；inventory 只能按 allowedDependencies 中声明的目标消费；循环依赖与访问隐藏类型会被 verify() 判为违规。</p>

### Allowed Dependencies

`@ApplicationModule(allowedDependencies = ...)` 是一个**白名单**，语法支持四种粒度：

| 写法 | 含义 |
| :--- | :--- |
| `"inventory"` | 目标模块的默认暴露面（基础包 unnamed 接口 + 其显式命名接口中属于默认依赖的部分） |
| `"inventory::api"` | 明确只允许依赖 `inventory` 模块的 `api` 命名接口 |
| `"inventory::*"` | 允许依赖 `inventory` 的所有**显式**命名接口（不含基础包） |
| `"inventory::**"` | 允许依赖 `inventory` 暴露的一切：基础包 + 所有命名接口 |

几个边界语义必须记清：

- **不写 `allowedDependencies`**（默认 `{OPEN_TOKEN}`）表示不限制依赖，只受可见性规则和循环检测约束。
- **写空数组 `{}`** 表示不允许依赖任何其它模块，模块完全自洽。
- `sharedModules` 中声明的共享模块不需要也不应该写进 `allowedDependencies`，它们自动对所有模块允许。
- 依赖目标必须存在且命名接口名称匹配，否则校验会报告无对应目标的允许项。

### Verification and Violations

`ApplicationModules.of(ShopApplication.class).verify()` 使用 ArchUnit 类型图做三项核心检查：

1. **依赖合法性**：每个模块的出向依赖是否命中目标模块的允许列表与命名接口暴露面。
2. **循环依赖**：`CLOSED` 模块之间不允许形成依赖环；`OPEN` 模块被排除在环检测之外。
3. **允许项有效性**：`allowedDependencies` 里声明了不存在的模块或命名接口，会作为违规报告，避免清单悄悄失效。

验证输出是 `Violations`，每条违规包含违规类型、源模块、目标模块/类型以及依赖路径。它不只是布尔值，因此可以在 CI 日志里直接定位“谁动了哪条边界”。

```java
class ModularityTests {

    static final ApplicationModules modules = ApplicationModules.of(ShopApplication.class);

    @Test
    void verifiesModuleStructure() {
        modules.verify();
    }
}
```

`verify()` 在测试里跑是成本最低、反馈最快的方式；它读取字节码，不启动 Spring 容器，几秒内能覆盖整张模块依赖图。

## Runtime Verification and Initialization

2.0 起，Modulith 也可以在**应用启动时**做一次模块校验和模块初始化，但两者的开关与语义不同，不能混为一谈。

### Runtime Bootstrap

`SpringModulithRuntimeAutoConfiguration` 在运行时创建 `ApplicationModulesBootstrap`，把模块扫描放到 Boot 的 `bootstrapExecutor` 上异步执行：

```java
ApplicationModulesBootstrap(Class<?> applicationMainClass, @Nullable Executor executor) {

	Supplier<ApplicationModules> supplier = () -> initializeApplicationModules(applicationMainClass);

	this.modules = executor == null
			? withFallbackExecutor(supplier)
			: CompletableFuture.supplyAsync(supplier, executor);
}
```

没有 bootstrap executor 时，它会用 `SimpleAsyncTaskExecutor`，在 Java 21+ 上启用虚拟线程，以保证扫描期间能看到正确的类加载器。

**启动时校验默认关闭**，必须显式打开：

```yaml
spring:
  modulith:
    runtime:
      verification-enabled: true
```

打开后，`RuntimeApplicationModuleVerifier` 在 `afterSingletonsInstantiated()` 中 `join()` 扫描结果并调用 `verify()`，校验失败会阻止应用完成启动。这样做能拦住绕过测试就上线的情况，代价是启动多一次类扫描。

> [!WARNING]
> Spring Modulith 运行时支持依赖 ArchUnit。ArchUnit 在项目里通常是 `test` scope，只放在测试代码里；一旦引入了 Modulith 运行时能力，必须保证 ArchUnit 位于运行期 classpath，否则自动配置会直接抛出 `MissingRuntimeDependency`。

### ApplicationModuleInitializer

模块初始化逻辑实现 `ApplicationModuleInitializer`，它会在 `ApplicationStartedEvent` 时执行，并且**按模块依赖拓扑排序**：被依赖的基础模块先执行，依赖它们的模块后执行。

```java
@Component
class InventoryInitializer implements ApplicationModuleInitializer {

    @Override
    public void initialize() {
        // 只做模块级初始化，例如预热缓存、校验配置
    }
}
```

运行时有两种执行器：

- 没有 AOT 预计算元数据时，`DefaultApplicationModuleInitializerInvoker` 用 `modules.getComparator()` 对初始化器排序后逐个执行。
- 存在 `META-INF/spring-modulith/application-modules.json`（由构建期或文档生成期导出）时，`PrecomputedApplicationModuleInitializerInvoker` 按其中记录的初始化器类型顺序先执行已登记项，再执行未登记的剩余项。这样 AOT/原生镜像场景不必在启动时重新做完整的模块扫描。

### Per-Module Flyway Migrations

Modulith 支持**每个模块带自己的数据库迁移脚本**。运行时提供 `SpringModulithFlywayMigrationStrategy`，但需要显式开启：

```yaml
spring:
  modulith:
    runtime:
      flyway-enabled: true
```

开启后，策略会按模块标识筛选当前应用**实际激活的模块**以及确实包含迁移文件的模块，再交给 Flyway 执行。这样模块被排除时，它的表结构脚本也不会执行；多模块共享一个数据库时，每个模块的 schema 演进边界与代码边界一致。更完整的数据库迁移机制见 [Migration](/docs/CS/Framework/Spring/Migration.md)。

## Events: The Main Means of Module Decoupling

模块之间最健康的协作方式是**发事件而非直接调用**。Modulith 提供专门的监听注解：

```java
@Service
class OrderService {

    private final ApplicationEventPublisher events;
    private final OrderRepository orders;

    @Transactional
    void placeOrder(Cart cart) {
        Order order = orders.save(cart.toOrder());
        events.publishEvent(new OrderPlaced(order.id(), cart.items()));
    }
}

@Component
class InventoryListener {

    @ApplicationModuleListener
    void on(OrderPlaced event) {
        inventoryService.reserve(event.items());
    }
}
```

`@ApplicationModuleListener` 不是“另一个事件监听器”，而是三个注解的组合：

```java
@Async
@Transactional(propagation = Propagation.REQUIRES_NEW)
@TransactionalEventListener
public @interface ApplicationModuleListener {
	// readOnlyTransaction、id、condition、propagation 等属性转发
}
```

| 组成 | 作用 |
| :--- | :--- |
| `@TransactionalEventListener` | 默认 `phase = AFTER_COMMIT`，原事务提交后才把事件交给监听器，监听器能读到已提交数据 |
| `@Transactional(propagation = REQUIRES_NEW)` | 监听器在新事务中执行，自己失败不会回滚业务事务，也不会复用业务事务的连接 |
| `@Async` | 异步执行，业务线程不等待监听器结果 |

注解还提供 `id`、`condition`、`readOnlyTransaction` 与 `propagation` 属性；`id` 会进入注册表的监听器标识，`condition` 是 SpEL 条件，常用于事件级过滤。

> [!WARNING]
> 2.0 **移除了**已弃用的 `@ApplicationEventListener`，统一到 `@ApplicationModuleListener`。熟悉 [Spring Event](/docs/CS/Framework/Spring/Event.md) 的读者要区分：普通 `@EventListener` 是同步进程内调用；`@TransactionalEventListener` 是事务阶段回调；`@ApplicationModuleListener` 是“提交后 + 新事务 + 异步”的组合。

## Event Publication Registry

朴素的事件投递有个致命问题：`publishEvent` 只把事件交给了本 JVM 的内存投递。业务事务提交了、但监听器还没来得及跑，进程崩了——事件就永久丢了。典型故障是订单落库了、库存却没扣。

Event Publication Registry 把进程内事件变成可恢复的**事务性发件箱**：

1. 发布事件时，在**同一个业务事务**里为每个目标监听器写一条 publication 记录；
2. 业务事务提交后，监听器被触发，处理状态逐步流转；
3. 成功则在监听器事务内标记完成，失败则保留为失败记录等待重投；
4. 达到放弃策略后标记为 `ABANDONED`，不再自动重试。

### Multicaster Integration

Boot 默认的 `ApplicationEventMulticaster` 负责把事件分发给监听器；Modulith 在存在 `EventPublicationRepository` 时，用 `PersistentApplicationEventMulticaster` 替换它。它在真正调用监听器之前完成三件事：

```java
var candidates = super.getApplicationListeners(event, type);

if (candidates.isEmpty()) {
    return;
}

var eventToPersist = getEventToPersist(event);

var matchingListeners = candidates.stream()
        .filter(it -> matches(event, eventToPersist, it))
        .toList();

if (matchingListeners.isEmpty()) {
    return;
}

cache.computeIfAbsent(new CacheKey(type, getSourceType(event)),
        __ -> new TransactionalEventListeners(candidates, environment))
        .filter(matchingListeners::contains)
        .ifPresent(stream -> storePublications(stream, eventToPersist));

for (ApplicationListener listener : matchingListeners) {
    invokeListener(listener, event);
}
```

几个由此产生的关键语义：

- **一条 publication 对应一个监听器，而不是一个事件**。`storePublications` 把每个 `TransactionalApplicationListener` 的 `listenerId` 映射为 `PublicationTargetIdentifier`，再交给 `registry.store(event, identifiers)` 建记录。
- 如果事件载荷是 `PayloadApplicationEvent`，持久化的是其 `payload`，而不是外层包装对象。
- 只有真正匹配的监听器才会写入 publication；`matches` 会先执行监听器的 `shouldHandle` 与 `ConditionalEventListener.supports`，避免为不可能命中的监听器建记录。
- **默认的持久化触发条件是 `AFTER_COMMIT` 的 `TransactionalEventListener`**。也就是说，一个普通 `@EventListener` 不会被写入注册表；一个 `@TransactionalEventListener(phase = BEFORE_COMMIT)` 也不会。`@ApplicationModuleListener` 因为组合了 `@TransactionalEventListener`，天然命中。
- 可以用 `spring.modulith.events.registry-trigger-annotation` 指定一个自定义注解，把注册表收窄到只处理带该注解的监听器；未配置时所有 `AFTER_COMMIT` 事务监听器都会进入注册表。

### Storage and Schema

默认 JDBC 实现在 2.0 使用 **V2 表结构**。PostgreSQL 的建表脚本可以直观看出字段与状态机的关系：

```sql
CREATE TABLE IF NOT EXISTS event_publication
(
  id                     UUID NOT NULL,
  listener_id            TEXT NOT NULL,
  event_type             TEXT NOT NULL,
  serialized_event       TEXT NOT NULL,
  publication_date       TIMESTAMP WITH TIME ZONE NOT NULL,
  completion_date        TIMESTAMP WITH TIME ZONE,
  status                 TEXT,
  completion_attempts    INT,
  last_resubmission_date TIMESTAMP WITH TIME ZONE,
  PRIMARY KEY (id)
);

CREATE INDEX IF NOT EXISTS event_publication_serialized_event_hash_idx
    ON event_publication USING hash(serialized_event);
CREATE INDEX IF NOT EXISTS event_publication_by_completion_date_idx
    ON event_publication (completion_date);
```

- `status` 是 2.0 新增的状态字段，取值为 `PUBLISHED`、`PROCESSING`、`COMPLETED`、`FAILED`、`RESUBMITTED`、`ABANDONED`。
- `completion_attempts` 记录监听器被尝试完成的次数，重投时递增，是放弃策略的默认依据。
- `last_resubmission_date` 与 `publication_date` 一起决定“最近一次发布/重投时间”，staleness 监控会优先看 `last_resubmission_date`。
- `serialized_event` 保存事件序列化结果，用于重投时反序列化调用监听器；同一个事件发往两个监听器时，两行记录的 `serialized_event` 相同但 `listener_id` 不同。
- `spring.modulith.events.jdbc.use-legacy-structure=true` 可以退回 V1 表结构；新项目不应再使用。`spring.modulith.events.jdbc.schema` 可指定 schema 名，但并非所有数据库都支持。
- JDBC 自动配置会注册 `DatabaseSchemaInitializer` 执行建表脚本；其自动配置条件在属性缺省时生效（`matchIfMissing = true`），因此要关闭自动建表需显式设置 `spring.modulith.events.jdbc.schema-initialization.enabled=false`。生产环境更推荐关闭自动初始化，交由 Flyway / Liquibase 管理。
- 完成模式由 `spring.modulith.events.completion-mode` 控制：`UPDATE`（默认，回写完成时间）、`DELETE`（直接删记录）、`ARCHIVE`（把记录复制到 `_ARCHIVE` 表再删原记录，2.2 对终态归档做了补齐）。

除了 JDBC，Modulith 还提供 JPA、MongoDB、Neo4j 等存储实现。官方在 2.0 起推荐优先选择 **JDBC**：数据模型与业务表隔离，不要求 JPA 参与，事务边界也最直观。

### State Machine

2.0 的显式状态让重投、多实例与监控不再靠“完成时间为空”这种模糊条件：

```text
PUBLISHED ──监听器开始──▶ PROCESSING ──成功──▶ COMPLETED（终态）
    │                         │
    │                         ├─异常/超时──▶ FAILED
    │                         │               │
    └─超时未处理──────────────┴───────────────┤
                                              ├─resubmit──▶ RESUBMITTED ──▶ PROCESSING
                                              │                  │
                                              └─放弃策略满足──▶ ABANDONED（终态）
```

- `PUBLISHED`：记录已随业务事务写入，但监听器尚未开始。
- `PROCESSING`：监听器拦截器在调用前通过 `REQUIRES_NEW` 事务标记，表示已被某个实例接走。
- `COMPLETED`：监听器成功，记录完成时间；是否保留由完成模式决定。
- `FAILED`：监听器抛错、返回失败 future，或陈旧监控将悬挂记录判失败。
- `RESUBMITTED`：失败记录被 `markResubmitted` 抢占并即将再次投递；2.0 用它统计在途重投数量，也用它防止同一记录被多个实例同时重投。
- `ABANDONED`：2.2 新增终态，表示放弃策略判定不再自动重试，与“成功完成”的 `COMPLETED` 语义区分。

`Status.isTerminal()` 只对 `COMPLETED` 与 `ABANDONED` 返回 true。陈旧监控只扫描 `PUBLISHED`、`PROCESSING`、`RESUBMITTED` 三种非终态，不会把已经完成的记录重新拉回处理。

### Completion Timing and Atomicity

2.2 最重要的可靠性改进是**完成标记的时机**。默认值是 `IN_LISTENER`，可以通过 `spring.modulith.events.completion` 切换：

| 取值 | 完成位置 | 一致性含义 |
| :--- | :--- | :--- |
| `IN_LISTENER`（默认） | 监听器自己的事务里，`beforeCommit` 阶段 | 监听器业务写入与 `markCompleted` 同事务提交，要么都成功，要么都回滚 |
| `IN_INTERCEPTOR` | 监听器方法（及其事务）结束后，在独立新事务中完成 | 兼容旧行为；监听器提交成功但完成标记失败时，记录会保留并在重投时重复执行 |

`IN_LISTENER` 的实现由 `InTransactionCompletionRegisteringAdvisor` 完成：它注册一个 `TransactionSynchronization`，在 `beforeCommit` 回调中调用 `registry.markCompleted(event, identifier)`：

```java
TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {

	@Override
	public void beforeCommit(boolean readOnly) {
		registry.get().markCompleted(event, identifier);
	}
});
```

`markCompleted` 本身标注 `@Transactional(propagation = Propagation.REQUIRED)`，因此它加入监听器当前事务，不会另起事务。若监听器是异步的且返回 `CompletableFuture`，拦截器会先在事务内等待 future 完成，成功才注册 synchronization；失败则让监听器事务回滚，记录保持未完成。

与完成相反，`markProcessing` 与 `markFailed` 都是 `REQUIRES_NEW`：

```java
@Override
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void markProcessing(Object event, PublicationTargetIdentifier identifier) {
	propagateStateTransition(event, identifier, it -> events.markProcessing(it.getIdentifier()), () -> {});
}

@Override
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void markFailed(Object event, PublicationTargetIdentifier targetIdentifier) {
	propagateStateTransitionAndConclude(event, targetIdentifier, this::markFailedOrAbandoned, () -> {});
	inProgress.unregister(event, targetIdentifier);
}
```

原因很直接：监听器失败会回滚它自己的事务，但“把它标记为失败”必须落库，不能被同一个回滚卷走；`PROCESSING` 也要在监听器真正开始前对其他实例可见，才能让超时监控和多实例抢占有意义。

> [!NOTE]
> `markFailed` 里的 `markFailedOrAbandoned` 会在失败落库时顺带应用放弃策略。如果当前记录满足 `AbandonPolicies`，它直接进入 `ABANDONED`，而不是先写 `FAILED` 再等后台任务扫描。

### Failure, Staleness, and Resubmission

失败分为三类，处理路径不同：

1. **监听器抛异常或返回失败 future**：拦截器调用 `markFailed`，记录转为 `FAILED`（或按放弃策略直接 `ABANDONED`）。
2. **记录卡在 `PUBLISHED` / `PROCESSING` / `RESUBMITTED` 超过阈值**：例如进程在接单后崩溃、监听器线程被 kill，没人调用 `markFailed`。这由 staleness 监控兜底。
3. **重投时目标监听器已不存在**：`DefaultFailedEventPublications.invokeTargetListener` 会记录错误并再次调用 `markFailed`，不让记录静默消失。

Staleness 监控需要显式配置至少一个阈值才会启用，`checkInterval` 默认 1 分钟：

```yaml
spring:
  modulith:
    events:
      staleness:
        published: 5m
        processing: 10m
        resubmitted: 10m
        check-interval: 1m
```

`StalenessMonitorConfiguration` 注册一个固定延迟任务，周期性调用 `registry.markStalePublicationsFailed(staleness)`；每个状态按各自时长判断，比较的是 `getLastPublicationDate()`（最近一次重投时间优先于原始发布时间）。

**Modulith 不会自动定时重投失败记录。**它提供的是查询与重投能力，由应用决定调度策略：

```java
@Component
class FailedEventResubmission {

    private final FailedEventPublications failed;

    @Scheduled(fixedDelay = 30_000)
    void retry() {
        failed.resubmit(ResubmissionOptions.defaults()
            .withBatchSize(100)
            .withMinAge(Duration.ofSeconds(30)));
    }
}
```

`ResubmissionOptions.defaults()` 的默认值是：`maxInFlight = Integer.MAX_VALUE`、`batchSize = 100`、`minAge = Duration.ZERO`、`filter` 全匹配。3.0 之前也可以使用已弃用的 `IncompleteEventPublications`，但新代码应直接用 `FailedEventPublications`。

重启自动重投是另一个独立开关，**默认关闭**：

```yaml
spring:
  modulith:
    events:
      republish-outstanding-events-on-restart: true
```

打开后，`DefaultFailedEventPublications` 在单例初始化完成时回调 `resubmitIncompletePublications(__ -> true)`，把未完成记录全部交给监听器。生产环境使用前要考虑：重启时可能同时存在多个实例，且所有未完成记录会集中在一台实例上被重投。

### Multi-Instance Claim and Abandonment

多实例场景下，重投前必须先“抢到”记录。JDBC V2 的 `markResubmitted` 是一条带状态条件的乐观更新：

```sql
UPDATE event_publication
SET
    STATUS = 'RESUBMITTED',
    COMPLETION_ATTEMPTS = COMPLETION_ATTEMPTS + 1,
    LAST_RESUBMISSION_DATE = ?
WHERE
    ID = ?
    AND COMPLETION_DATE IS NULL
    AND (STATUS IS NULL OR STATUS != 'RESUBMITTED')
```

只有更新影响 1 行的实例才会调用监听器；其它实例看到 0 行就跳过。这就是“无需分布式锁即可安全重投”的底层机制：**不是分布式协调，而是数据库行级条件更新**。同理，`processFailedPublications` 先统计当前 `RESUBMITTED` 数量，用 `maxInFlight - count` 计算本次可抢的 headroom，再限制读取批量。

2.2 的放弃策略把“何时停止重试”变成可插拔规则：

```java
public interface AbandonPolicy {

    Decision shouldAbandon(EventPublication publication);

    enum Decision {
        ABANDON,
        RETAIN,
        DEFAULT
    }
}
```

- 多个 `AbandonPolicy` Bean 按 `@Order` / `Ordered` 排序依次询问。
- 第一个返回 `ABANDON` 的策略立即判定放弃；第一个返回 `RETAIN` 的策略立即判定保留，并短路后续策略与默认策略。
- 所有策略都返回 `DEFAULT`（或没有自定义策略）时，使用框架默认策略：`spring.modulith.events.resubmission.abandon-after-attempts`，默认 `-1` 表示永不因次数放弃。
- 失败落库时自动应用一次策略；也可以主动调用 `FailedEventPublications.applyAbandonPolicy()` 或 `applyAbandonPolicy(policy)` 对历史 `FAILED` 记录做一次批处理。
- 已放弃记录通过 `AbandonedEventPublications` 查询、按条件删除或清理过旧记录，与 `COMPLETED` 记录分开管理。

> [!WARNING]
> 投递语义仍是 **at-least-once**。监听器拿到事件前，`markProcessing` 已经提交；监听器业务事务提交与完成标记虽然同事务，但如果进程在调用外部系统（扣库存、发消息）之后、本地事务提交之前崩溃，重投仍会再次执行监听器。所有事件监听器都必须按事件标识或业务唯一键做幂等；`ABANDONED` 只是停止自动重试，不代表业务一定失败，仍需告警与人工补偿。

<div style="text-align: center;">

![Spring Modulith 事件发布注册表生命周期](img/modulith-event-lifecycle.svg)

</div>

<p style="text-align: center;">图 3. Event Publication Registry 生命周期：业务事务内按监听器写入 PUBLISHED 记录，提交后监听器以 REQUIRES_NEW 标记 PROCESSING；成功在监听器事务的 beforeCommit 内标记 COMPLETED，失败在独立事务写 FAILED，悬挂记录由 staleness 监控判失败；重投用条件 UPDATE 抢占为 RESUBMITTED 并递增尝试次数，达到放弃策略后进入 ABANDONED。</p>

## Event Externalization

模块内的事件在需要通知外部系统时，不必再写一套 MQ 发送代码。给事件类型加 `@Externalized`，并配置 `EventExternalizationConfiguration`，Modulith 会把符合条件的事件路由到外部基础设施。

```java
@Externalized("orders.placed.v1")
public record OrderPlaced(Long orderId, List<Item> items) {
}
```

`@Externalized` 的 `value` / `target` 是别名，支持两种格式：

- `target`：纯路由目标，例如 `orders.placed.v1`。
- `target::key`：用 `::` 分隔目标与路由键，例如 `orders.placed.v1::#{orderId}`。目标与路由键都可以写 SpEL 表达式（以 `#{` 开头），求值时**以当前事件实例为 root object**，因此可以直接写 `#{orderId}` 或 `#{#root.orderId()}`；求值上下文还注册了 `BeanFactoryResolver`，可以用 `@beanName` 引用容器中的 Bean。

默认配置由 `EventExternalizationConfiguration.defaults(packages)` 构建，规则是：

1. **先选包**：只考虑位于指定基础包内的事件类型。
2. **再选注解**：只考虑带 Spring Modulith `@Externalized` 或 jMolecules `@Externalized` 注解的事件。
3. **再定路由**：优先读取注解上的 `target` / `key`；注解没写 target 时，默认使用“模块本地类型名”，例如 `com.acme.myapp.order.OrderPlaced` 路由为 `order.OrderPlaced`；拿不到本地名时退回全限定类名。

需要更细粒度控制时，可以用建造器式配置：

```java
@Bean
EventExternalizationConfiguration externalization() {
    return EventExternalizationConfiguration.externalizing()
        .select(EventExternalizationConfiguration.annotatedAsExternalized())
        .mapping(OrderPlaced.class, event -> new OrderPlacedMessage(event.orderId(), event.items()))
        .headers(OrderPlaced.class, event -> Map.of("tenant", event.tenantId()))
        .route(OrderPlaced.class, event -> RoutingTarget.forTarget("orders.placed.v1")
            .andKey(event.orderId().toString()))
        .serializeExternalization(true)
        .build();
}
```

- `mapping` 把领域事件转换为对外消息模型，避免把内部字段直接暴露给外部。
- `headers` 提取消息头，适合放租户、追踪 ID 等元数据。
- `route` / `routeKey` / `routeMapped` / `routeOptional` 控制目标与路由键的解析。
- `serializeExternalization(true)` 让外发串行化，保证同一聚合的事件按发布顺序到达 broker，避免并发发送打乱顺序；默认是并行发送。
- 外部化本身不替代本地 publication 记录：对外发送由具体集成模块（Kafka、AMQP、Spring Integration 等）完成，底层通道见 [Spring Kafka](/docs/CS/Framework/Spring/Kafka.md) 与 [Spring AMQP](/docs/CS/Framework/Spring/AMQP.md)。

## Testing

### ApplicationModuleTest

`@ApplicationModuleTest` 是围绕“只启动当前模块”设计的 Boot 测试切片：

```java
@ApplicationModuleTest
class OrderModuleTests {

    @Test
    void verifiesModule() {
        // 默认 verifyAutomatically = true，启动前已校验整个模块结构
    }
}
```

它的行为由 `ModuleTestExecution` 实现：

| 属性 | 默认值 | 含义 |
| :--- | :--- | :--- |
| `mode` / `value` | `STANDALONE` | 只启动当前模块 |
| `verifyAutomatically` | `true` | 测试启动前自动调用 `ApplicationModules.verify()` |
| `extraIncludes` | `{}` | 显式加入的其它模块名 |
| `module` | `""` | 测试类不在模块包内时，显式指定要启动的模块逻辑名 |
| `classes` | `{}` | 显式指定主应用类，适用于测试类不在根包下的情况 |
| `webEnvironment` | `MOCK` | 若涉及 Web 层，默认 mock Web 环境 |

三种启动模式对应不同的依赖深度：

- **`STANDALONE`**：只扫描当前模块的基础包，上游依赖不启动；适合纯模块内单元级集成测试。
- **`DIRECT_DEPENDENCIES`**：当前模块 + 直接依赖模块，适合验证跨一个模块的事件或 API 协作。
- **`ALL_DEPENDENCIES`**：当前模块 + 全部传递上游依赖，适合端到端模块集成测试。

不管哪种模式，`ModuleTestExecution` 都会把 `sharedModules` 的基础包加入扫描范围，并把 `extraIncludes` 指定的模块一并纳入；它还会把模块的基础包作为组件扫描与自动配置扫描边界，而不是加载整个应用。

### Scenario and PublishedEvents

`Scenario` 是测试事件流的 DSL，作为 JUnit 方法参数注入：

```java
@ApplicationModuleTest
class OrderFlowTests {

    @Test
    void placingOrderReservesInventory(Scenario scenario) {
        scenario.stimulate(() -> orderService.placeOrder(cart))
            .andWaitForStateChange(() -> inventoryRepository.reserved(orderId))
            .andVerify(result -> assertThat(result).isTrue());
    }

    @Test
    void publishesOrderPlaced(Scenario scenario) {
        scenario.publish(new OrderPlaced(orderId, items))
            .andWaitForEventOfType(InventoryReserved.class)
            .matching(InventoryReserved::orderId, orderId)
            .toArrive();
    }
}
```

- `stimulate(...)` / `publish(...)` 触发被测行为；`publish` 会把事件发布包在 `REQUIRES_NEW` 事务里，确保 `@TransactionalEventListener` 真正被触发。
- `andWaitForEventOfType` / `andWaitForStateChange` 使用 Awaitility 异步等待，适合 `@Async` 监听器；`andWaitAtMost(Duration)` 可调整超时。
- `PublishedEvents` 收集测试期间所有 Spring 事件，支持 `ofType`、`ofSubType`、`matching`、`matchingValue` 做类型和字段级断言；`AssertablePublishedEvents` 还提供 AssertJ 风格的 `that(...)` 断言入口。

## Documentation and Visualization

Modulith 从代码模型直接生成架构文档，避免手写架构图随代码漂移：

- **`ApplicationModulesExporter`**：把 `ApplicationModules` 导出为 JSON，默认位置是 `META-INF/spring-modulith/application-modules.json`。导出内容包括每个模块的标识、显示名、基础包、父模块、嵌套模块、开/闭类型、是否共享、命名接口、初始化器、允许依赖与直接依赖（依赖带 `EVENT_LISTENER` 与 `DEFAULT` 类型区分）。
- **`Documenter`**：把模块模型转换为 Structurizr workspace，再生成 PlantUML 组件图与聚合 AsciiDoc。`writeDocumentation()` 一次产出整体模块关系图、每个模块及其上游依赖的组件图、每个模块的 Module Canvas、聚合文档 `all-docs.adoc` 与模块元数据。
- **Module Canvas**：从 `ApplicationModules` 生成的交互式 HTML 文档，展示模块的组件、暴露的命名接口、发布的事件、监听的事件与上下游依赖，适合作为团队日常入口。
- **文档即构建产物**：文档生成与测试、打包绑定，CI 中可以同时跑 `verify()` 与 `writeDocumentation()`；模块边界一改，图与 Canvas 随之更新。

这套能力的潜台词是：**架构如果不写在代码里，就没有人会维护它**。把模块边界放进包结构与注解，校验、事件路由和文档都从同一份模型推导，才不会出现“文档一套、代码一套”。

<div style="text-align: center;">

![Spring Modulith 运行时初始化与测试切片](img/modulith-runtime-testing.svg)

</div>

<p style="text-align: center;">图 4. 运行时初始化与测试切片：上方是启动期异步扫描、按开关执行的模块校验、初始化器拓扑排序执行以及可选的按模块 Flyway 迁移；下方是 @ApplicationModuleTest 三种 BootstrapMode 的扫描范围，以及 Scenario / PublishedEvents 的测试协作方式。</p>

## When It Is Not Suitable

Modulith 适合“单体，但有明确的领域边界”的场景。不太适合的：

- **规模很小的应用**：几个包的服务，引入额外约定徒增成本；
- **边界本来就模糊**：先把职责划清楚，再谈工具强化；
- **已经是微服务**：跨服务的边界要靠网络契约治理，不属于 Modulith 的范畴；
- **没有事务型存储却要求事件必达**：JDBC/JPA 等注册表实现依赖持久化存储；纯内存存储无法提供跨重启可靠性。

它也不是“不想做微服务”的托词——恰恰相反，它的价值在于让未来的拆分变得可行：模块事件是现成的服务间契约，命名接口是现成的 API 边界。

## Changes in 2.2

Spring Modulith 2.2.0 是 Boot 4.2 / Framework 7.1 的配套版本，变更集中在 Event Publication Registry 的可靠性与失败处置：

| 变更 | 说明 |
| :--- | :--- |
| 完成时机 `CompletionTiming` | 新增 `spring.modulith.events.completion`，默认 `IN_LISTENER`：借助监听器事务的 `TransactionSynchronization.beforeCommit` 原子完成 publication，避免“监听器已提交但完成标记失败”；`IN_INTERCEPTOR` 保留旧的独立事务完成行为 |
| `ABANDONED` 状态与 `AbandonPolicy` | 新增终态 `ABANDONED`；`AbandonPolicy#shouldAbandon` 返回 `ABANDON` / `RETAIN` / `DEFAULT`，多个策略按 `@Order` 依次询问，首个非 `DEFAULT` 短路；默认策略由 `spring.modulith.events.resubmission.abandon-after-attempts` 控制，默认 `-1`（不按次数放弃） |
| `AbandonedEventPublications` | 查询已放弃出版物，支持按条件删除与清理过老记录；与 `COMPLETED` 明确区分 |
| `RESUBMITTED` 状态 | 区分“失败后等待重投”和“正在重投”，并通过 `STATUS != 'RESUBMITTED'` 条件更新实现多实例无锁抢占 |
| 陈旧监控覆盖 | `published` / `processing` / `resubmitted` 三类非终态都能按阈值判失败；没有配置任一阈值时不启用监控任务 |
| 注册表触发范围可配 | `spring.modulith.events.registry-trigger-annotation` 可把注册表收窄到指定注解；默认所有 `AFTER_COMMIT` 事务监听器都进入注册表 |
| 按模块 Flyway 迁移 | `SpringModulithFlywayMigrationStrategy` 按激活模块与迁移文件过滤每个模块的迁移脚本，需 `spring.modulith.runtime.flyway-enabled=true` 开启 |
| JDBC 归档完成模式 | `completion-mode=ARCHIVE` 支持把终态记录写入归档表（按 `table + \"_ARCHIVE\"` 生成，默认即 `event_publication_archive`）再删除原记录；`ABANDONED` 也参与归档查询 |

### Abandoning Failed Publications

```java
@Bean
AbandonPolicy abandonNonRetryable() {
    return publication -> publication.getEvent() instanceof PaymentRejected
        ? AbandonPolicy.Decision.ABANDON
        : AbandonPolicy.Decision.DEFAULT;
}
```

```yaml
spring:
  modulith:
    events:
      resubmission:
        abandon-after-attempts: 5   # 默认 -1：不因次数主动放弃
      completion: in-listener      # 默认值
```

## Common Pitfalls

1. **以为“启动时自动校验”默认开启**：`spring.modulith.runtime.verification-enabled` 默认 `false`，不显式打开就只在测试里校验。
2. **把 ArchUnit 只留在 test scope**：引入 Modulith 运行时后 ArchUnit 必须在运行期 classpath，否则启动直接报 `MissingRuntimeDependency`。
3. **以为重启会自动补发失败事件**：`republish-outstanding-events-on-restart` 默认 `false`；不配置调度器调用 `FailedEventPublications.resubmit(...)`，`FAILED` 记录会一直躺着。
4. **以为失败记录会被自动定时重试**：staleness 监控只把悬挂记录标成 `FAILED`，不负责重投；重投时机由应用自己决定。
5. **误以为只有 `@ApplicationModuleListener` 会写注册表**：默认所有 `AFTER_COMMIT` 的 `@TransactionalEventListener` 都会写；只想让特定监听器进入注册表时，配置 `registry-trigger-annotation` 或在监听器上区分阶段。
6. **把 `@EventListener` 当成可靠事件**：非事务阶段的事件不会进入注册表，进程崩溃即丢；需要可靠投递时使用 `@ApplicationModuleListener` 或显式 `AFTER_COMMIT` 事务监听器。
7. **监听器没有幂等**：注册表是 at-least-once，崩溃窗口会重复调用；扣库存、发券、发消息必须按事件 ID 或业务键幂等。
8. **把 `@NamedInterface` 当成“根包默认不暴露”**：基础包里的 public 类型默认就在 unnamed 接口里；真正要隐藏的是子包类型。
9. **`allowedDependencies` 写了 `module::api` 却仍直接依赖基础包类型**：基础包类型属于默认暴露面，而 `module::api` 只授权命名接口；需要基础包时写 `module` 或 `module::**`。
10. **用 `allowedDependencies = {}` 想表示“不限制”**：空数组表示“不允许任何模块依赖”，不限制应保持默认不写。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring Event](/docs/CS/Framework/Spring/Event.md)
- [Spring Transaction](/docs/CS/Framework/Spring/Transaction.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [数据库迁移](/docs/CS/Framework/Spring/Migration.md)
- [Spring AMQP](/docs/CS/Framework/Spring/AMQP.md)

## References

1. [Spring Modulith Reference](https://docs.spring.io/spring-modulith/reference/)
2. [Spring Modulith 2.0 GA 发布公告](https://spring.io/blog/2025/11/21/spring-modulith-2-0-ga-1-4-5-and-1-3-11-released)
3. [Spring Modulith 2.0 M1 发布公告（Event Publication Registry 详解）](https://spring.io/blog/2025/07/26/spring-modulith-2-0-M1-released)
4. [Spring Modulith 2.2 Reference — Events](https://docs.spring.io/spring-modulith/reference/events.html)