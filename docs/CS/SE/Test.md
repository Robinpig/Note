## Introduction

测试是用可重复、可自动判断的方式验证软件行为是否符合预期的活动。它的目标不是"证明没有 bug"（不可达），而是**让变更可承受**：有测试网兜底，重构和升级才敢做。测试设计的核心问题是在成本、速度与保真度之间分配资源——这就是测试金字塔要回答的问题。

先校准三处直觉：

- **测试是资产也是负债**：脆弱的测试会锁死实现细节，让人不敢重构；测试代码同样需要设计、维护与清理。
- **测试只能证伪**：通过测试说明"在已覆盖的场景下没发现问题"，不说明"没有 bug"；真正降低风险的是测试设计与生产反馈一起工作（见 [Quality](/docs/CS/SE/Quality.md)）。
- **验证要按风险分配**：核心链路、资金路径、复杂边界测得更厚；纯展示、低风险分支可以薄一些——平均用力等于关键处不够用。

![测试金字塔](./img/testing-pyramid.svg)

<p>图 1. 测试金字塔与契约测试的位置：底层单元测试最快最多，越往上越慢越少；契约测试横跨服务边界，验证接口演进不破坏调用方。</p>

## Test Pyramid

- **单元测试（底层，最多）**：针对单个类/函数，依赖全部隔离，毫秒级，无 IO。验证逻辑分支，是重构的主要安全网。
- **集成测试（中层，适量）**：多个真实组件协作——DAO 连数据库（Testcontainers）、Service 连真实 MQ/Redis，验证装配与边界行为。
- **端到端测试（顶层，少量）**：通过 UI/API 走完整链路，保真度最高但最慢、最脆、定位最难（一个环境抖动就红）。

反模式：冰激凌蛋筒——端到端测试占绝大多数，套件跑一小时、失败后不知道哪层坏了。实践中常补一层**契约测试**（见下文 Contract Testing），保证服务间接口演进不破坏调用方。

## Test Doubles

| 类型 | 行为 | 用途 |
| :-- | :-- | :-- |
| Stub | 返回预置答案 | 隔离被测逻辑，控制间接输入 |
| Mock | 预置期望并验证交互（调用次数/参数） | 验证"是否正确地调用了协作者" |
| Spy | 真实对象 + 记录调用 | 事后断言部分交互 |
| Fake | 可工作的简化实现 | 内存版 Repository、内存邮件服务器 |
| Dummy | 仅填充参数，不参与逻辑 | 编译需要 |

原则：**断言行为而非实现**。滥用 Mock 验证内部调用顺序会导致重构即改测试——测试反而成了枷锁。一个信号：如果方法调用没出错但测试因 mock 期望而红，说明测的是实现细节。

## Characteristics of Good Tests (FIRST)

Fast（快）、Independent（互不依赖、不依赖执行顺序）、Repeatable（任何环境结果一致）、Self-Validating（自动断言，不靠人眼看日志）、Timely（与生产代码同时甚至更早写）。其他实践：

- **AAA 结构**：Arrange（准备）→ Act（执行一次）→ Assert（断言），一个测试只验一个行为；
- 数据构造用 builder / fixture / factory，避免每个测试复制大段样板；
- 参数化测试覆盖边界值与等价类；
- 断言要有信息量（actual vs expected 可读），避免无断言的"跑过就算"。

## Unit Test

- [JUnit](/docs/CS/Java/JUnit.md)：Java 生态主流，JUnit 5 = Platform（启动）+ Jupiter（注解 API）+ Vintage（旧用例兼容）；断言库 AssertJ 表达力更强；Mock 用 Mockito（`@Mock`/`@InjectMocks`/`verify`）。
- 其他生态：pytest（Python，fixture + 参数化）、Go 内置 `testing`（表驱动测试是惯例）、Jest / Vitest（前端）。

## Contract Testing

微服务独立部署后，单元测试和集成测试都覆盖不了"调用方与服务方对接口的理解是否一致"：

- **消费者驱动契约（Consumer-Driven Contract）**：调用方（消费者）把对接口的期望写成契约，服务方在 CI 中验证自己的实现满足所有消费者契约；代表工具如 Pact、Spring Cloud Contract；
- **解决什么问题**：接口字段改名、必填性变化、状态码或错误体变化等破坏性变更在发布前被拦住，而不是在预发或线上炸掉；
- **与端到端测试的分工**：契约测试快、定位准、可在各自流水线跑；端到端只保留少量关键用户路径；
- **契约即演进约束**：新增字段可选、向后兼容；破坏性变更需版本化与新契约（见 [Evolution](/docs/CS/SE/Evolution.md)）。

## Property-Based and Fuzz Testing

基于示例的测试只能验证你想到的用例；属性测试与模糊测试用**生成输入**来寻找意想不到的失败：

- **属性测试（Property-Based Testing）**：描述对任意合法输入都应成立的不变量（如"排序结果长度不变且有序""序列化再反序列化等于原对象"），由框架自动生成数百组输入并缩小到最小反例；代表工具 Hypothesis（Python）、fast-check（JavaScript）、jqwik（Java）；
- **模糊测试（Fuzzing）**：向解析器、协议、序列化等输入边界喂随机/变异数据，观察崩溃、超时、内存错误；Go 内置 fuzzing；C/C++/Rust 常配合 sanitizer；
- **适用场景**：编解码、解析、校验、状态机、并发数据结构等输入空间大且规则明确的模块；不适合业务 UI 流程。

## Mutation Testing

覆盖率只说明代码被执行过，不说明断言真的能发现错误：

- **做法**：在源码中制造小变异（改比较符、删语句、改常量、取反条件），若测试仍全绿，说明测试没有检测到这种错误（"存活的变异体"）；
- **价值**：衡量测试质量、发现"跑过但没断言"的假测试；常用工具有 PIT（Java）、Stryker（JS/TS/C#）；
- **成本**：变异数量大、运行慢，通常只对核心模块与关键逻辑按版本定期跑，而非每次 CI 全量执行。

## Testing in Production

测试环境无法完全复现生产流量、依赖与故障，生产验证是最后一道防线：

- **灰度与金丝雀**：按比例放量，用指标判断是否继续（见 [Release](/docs/CS/SE/Release.md)）；
- **影子流量**：复制生产流量到新版本，比对输出但不影响真实用户；
- **合成监控**：模拟关键用户路径定时执行，主动发现不可用；
- **混沌实验**：受控注入故障验证韧性（见 [Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)）；
- **可观测性联动**：发布与实验都必须有指标、告警与回滚方案（见 [APM](/docs/CS/SE/APM.md)）。

## Test Environments and Data

- **环境一致性**：用容器镜像/Testcontainers 固定依赖版本；"测试环境没问题"多数源于环境与生产不一致；
- **临时环境**：按 PR 创建按需销毁的环境，减少共享环境互相干扰；
- **测试数据**：Factory/Builder 构造数据；生产数据脱敏后再用；敏感数据禁止出安全边界（见 [Security Engineering](/docs/CS/SE/Security_Engineering.md)）；
- **隔离与清理**：每个测试独立准备与清理数据，不依赖其他测试的遗留状态；并行测试时用唯一前缀隔离；
- **外部依赖替身**：第三方支付/短信等不可控依赖用 WireMock 或沙箱环境，避免测试依赖外部服务可用性。

## Advanced Practice

- **TDD（测试驱动开发）**：红（先写失败测试表达需求）→ 绿（最小实现）→ 重构；价值主要在"先想清楚接口与可测性"，而非测试本身。
- **覆盖率**：分支覆盖率比行覆盖率有意义；覆盖率只告诉你哪些没被测，不代表测得好——100% 覆盖仍可能漏掉边界。把它当**漏网检查**而非质量目标。
- **flaky test（不稳定测试）**：同一代码忽红忽绿，多源于时间/随机/共享状态/异步等待；必须隔离或修复，放任不管会让整个 CI 失去公信力。
- **性能/压测**：功能正确之外的验证见 [Stress_testing](/docs/CS/SE/Stress_testing.md) 与 [Performance](/docs/CS/SE/Performance.md)。
- CI 中测试应在合并前强制执行，并与静态检查、契约测试组成合并门禁（见 [Release](/docs/CS/SE/Release.md)）。

## Common Pitfalls

| 坑 | 表现 | 正确做法 |
| :-- | :-- | :-- |
| 冰激凌蛋筒 | 大量 E2E，慢且定位难 | 金字塔分配，E2E 只留关键路径 |
| 测实现细节 | mock 每个内部调用，重构即红一片 | 断言行为与契约，只在跨进程边界用替身 |
| 覆盖率崇拜 | 写无断言测试凑数字 | 关注关键路径、断言质量与变异测试 |
| 放任 flaky test | 红了就重跑，最后没人看 CI | 隔离或修复，禁止长期屏蔽 |
| 只有测试环境验证 | 生产差异导致灰度/发布翻车 | 灰度、影子流量与合成监控兜底 |
| 测试数据依赖共享环境 | 并行跑互相污染，结果不可重复 | 每个测试独立数据与清理，Testcontainers 隔离 |

## Links

- [Engineering](/docs/CS/SE/Engineering.md)
- [Quality](/docs/CS/SE/Quality.md)
- [Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)
- [Stress_testing](/docs/CS/SE/Stress_testing.md)
- [Refactoring](/docs/CS/SE/Refactoring.md)
- [Bug](/docs/CS/SE/Bug.md)

## References

1. [Google Testing Blog: Test Sizes](https://testing.googleblog.com/2010/12/test-sizes.html)
2. [Martin Fowler: TestPyramid](https://martinfowler.com/bliki/TestPyramid.html)
3. [Pact Contract Testing](https://pact.io/)
4. [Hypothesis: Property-Based Testing](https://hypothesis.readthedocs.io/)
5. [PIT Mutation Testing](https://pitest.org/)
6. [fast-check](https://fast-check.dev/)