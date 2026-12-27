## Introduction

Spring Framework 提供了一致的事务管理抽象，带来这些收益：

> [!NOTE]
> **版本基线：Spring Framework 7.1.1 / Boot 4.2.1**（2026-12-25 按 spring-tx 7.1.1 与 spring-jdbc 7.1.1 源码核对）。本页按 7.x 声明式与编程式事务 API 整理。


- **跨事务 API 的一致编程模型**：JTA、JDBC、Hibernate、JPA、JDO 等都能用同一套方式编写事务代码。
- **声明式事务支持**：用 `@Transactional` 等注解替代命令式样板。
- **比 JTA 等复杂 API 更简单的编程式事务**：`TransactionTemplate` 封装了生命周期与异常。
- **与 Spring 数据访问抽象的良好集成**。

先回顾一下 Spring Boot 里声明数据源在 `application.yml` 中的样子：


```yaml
spring:
  datasource:
    url: ...
    username: ...
    password: ...
    driver-class-name: ...
```

Spring 把这些配置映射到 `org.springframework.boot.autoconfigure.jdbc.DataSourceProperties` 的实例。
因此，若要使用多个数据源，就需要在 Spring 应用上下文里声明多个对应不同映射的 Bean。


DataSourceAutoConfiguration

DataSourceTransactionManagerAutoConfiguration

JdbcTemplateAutoConfiguration



将给定的 `SQLException` 翻译成统一的 `DataAccessException`。

```java
public interface SQLExceptionTranslator {
	@Nullable
	DataAccessException translate(String task, @Nullable String sql, SQLException ex);
}
```
> `SQLErrorCodes` 这个 JavaBean 定义在 `spring-jdbc/src/main/resources/org/springframework/jdbc/support/sql-error-codes.xml`。
> 也可以在 classpath 根目录放一份 `sql-error-codes.xml` 来覆盖默认定义。


从 Spring Boot 2 起直到当前的 Boot 4，HikariCP 一直是默认连接池，由 `spring-boot-starter-jdbc` 或 `spring-boot-starter-data-jpa` 传递引入，通常无需额外声明依赖。
Spring Boot will expose Hikari-specific settings to `spring.datasource.hikari`. 



A transaction strategy is defined by the org.springframework.transaction.PlatformTransactionManager interface:
```java
public interface PlatformTransactionManager {

    TransactionStatus getTransaction(
            TransactionDefinition definition) throws TransactionException;

    void commit(TransactionStatus status) throws TransactionException;

    void rollback(TransactionStatus status) throws TransactionException;
}
```

The TransactionDefinition interface specifies:

- Isolation: The degree to which this transaction is isolated from the work of other transactions. For example, can this transaction see uncommitted writes from other transactions?
- Propagation: Typically, all code executed within a transaction scope will run in that transaction. However, you have the option of specifying the behavior in the event that a transactional method is executed when a transaction context already exists. For example, code can continue running in the existing transaction (the common case); or the existing transaction can be suspended and a new transaction created. Spring offers all of the transaction propagation options familiar from EJB CMT. To read about the semantics of transaction propagation in Spring, see Section 16.5.7, “Transaction propagation”.
- Timeout: How long this transaction runs before timing out and being rolled back automatically by the underlying transaction infrastructure.
- Read-only status: A read-only transaction can be used when your code reads but does not modify data. Read-only transactions can be a useful optimization in some cases, such as when you are using Hibernate.




## Programmatic transaction

The central method is execute, supporting transactional code that implements the TransactionCallback interface. 
This template handles the transaction lifecycle and possible exceptions such that neither the TransactionCallback implementation nor the calling code needs to explicitly handle transactions.


```java
public class TransactionTemplate extends DefaultTransactionDefinition
		implements TransactionOperations, InitializingBean {
		}
```

Gets called by `TransactionTemplate.execute` within a transactional context. Does not need to care about transactions itself, although it can retrieve and influence the status of the current transaction via the given status object, e.g. setting rollback-only.
A RuntimeException thrown by the callback is treated as application exception that enforces a rollback. An exception gets propagated to the caller of the template.


```java
@FunctionalInterface
public interface TransactionCallback<T> {

	@Nullable
	T doInTransaction(TransactionStatus status);

}

public abstract class TransactionCallbackWithoutResult implements TransactionCallback<Object> {

	@Override
	@Nullable
	public final Object doInTransaction(TransactionStatus status) {
		doInTransactionWithoutResult(status);
		return null;
	}

	protected abstract void doInTransactionWithoutResult(TransactionStatus status);

}
```


## Declarative transaction

The Spring Framework’s declarative transaction management is made possible with Spring [aspect-oriented programming](/docs/CS/Framework/Spring/AOP.md) (AOP).
The combination of AOP with transactional metadata yields an AOP proxy that uses a TransactionInterceptor in conjunction with an appropriate PlatformTransactionManager implementation to drive transactions around method invocations.

Conceptually, calling a method on a transactional proxy looks like this:

<div style="text-align: center;">

![声明式事务的调用链](img/tx-declarative-proxy.svg)

</div>

<p style="text-align: center;">图 1. 声明式事务的调用链：调用方拿到 AOP 代理，TransactionInterceptor 在目标方法前后通过 PlatformTransactionManager 开启、提交或回滚事务，并由 TransactionSynchronizationManager 绑定线程资源。</p>

 Declaring transaction semantics directly in the Java source code puts the declarations much closer to the affected code.



### Transactional

Describes a transaction attribute on an individual method or on a class.

When this annotation is declared at the class level, it applies as a default to all methods of the declaring class and its subclasses. 
Note that it does not apply to ancestor classes up the class hierarchy; inherited methods need to be locally redeclared in order to participate in a subclass-level annotation. 
For details on method visibility constraints, consult the Transaction Management  section of the reference manual.

This annotation type is generally directly comparable to Spring's org.springframework.transaction.interceptor.RuleBasedTransactionAttribute class, 
and in fact AnnotationTransactionAttributeSource will directly convert the data to the latter class, so that Spring's transaction support code does not have to know about annotations. 

**若未自定义回滚规则，事务只在遇到 RuntimeException 与 Error 时回滚，受检异常（checked exception）不会触发回滚。**

关于该注解各属性的语义细节，参见 `TransactionDefinition` 与 `org.springframework.transaction.interceptor.TransactionAttribute` 的 javadoc。

This annotation commonly works with thread-bound transactions managed by a `org.springframework.transaction.PlatformTransactionManager`, exposing a transaction to all data access operations within the current execution thread. 

**Note: This does NOT propagate to newly started threads within the method.**

Alternatively, this annotation may demarcate a reactive transaction managed by a org.springframework.transaction.ReactiveTransactionManager which uses the Reactor context instead of thread-local variables. 
As a consequence, all participating data access operations need to execute within the same Reactor context in the same reactive pipeline.


> [!NOTE]
>
> 使用代理模式时，`@Transactional` 应只标在 **public** 可见性的方法上。若标在 protected / private / 包级可见方法上，不会报错，但该方法**不会**表现出配置的事务行为。若确实需要给非 public 方法加事务，应考虑使用 AspectJ 织入（见下文）。


The @Transactional annotation is metadata that specifies that an interface, class, or method must have transactional semantics; 
for example, "start a brand new read-only transaction when this method is invoked, suspending any existing transaction". 
The default @Transactional settings are as follows:

- Propagation setting is PROPAGATION_REQUIRED.
- Isolation level is ISOLATION_DEFAULT.
- Transaction is read/write.
- Transaction timeout defaults to the default timeout of the underlying transaction system, or to none if timeouts are not supported.
- Any RuntimeException triggers rollback, and any checked Exception does not.

```java
//class TransactionalRepositoryProxyPostProcessor
private TransactionAttribute computeTransactionAttribute(Method method, Class<?> targetClass) {
   // Don't allow no-public methods as required.
   if (allowPublicMethodsOnly() && !Modifier.isPublic(method.getModifiers())) {
      return null;
   } 
}
```







### Propagation

Enumeration that represents transaction propagation behaviors for use TransactionDefinition interface.
 


> [!NOTE]
> 
> Note that isolation level and timeout settings will not get applied unless an actual new transaction gets started. 
As only `PROPAGATION_REQUIRED`, `PROPAGATION_REQUIRES_NEW` and `PROPAGATION_NESTED` can cause that, it usually doesn't make sense to specify those settings in other cases.

<!-- tabs:start -->
##### **PROPAGATION_REQUIRED**
`PROPAGATION_REQUIRED` enforces a physical transaction, either locally for the current scope if no transaction exists yet or participating in an existing 'outer' transaction defined for a larger scope. This is a fine default in common call stack arrangements within the same thread (for example, a service facade that delegates to several repository methods where all the underlying resources have to participate in the service-level transaction).

When the propagation setting is `PROPAGATION_REQUIRED`, a logical transaction scope is created for each method upon which the setting is applied. 
Each such logical transaction scope can determine rollback-only status individually, with an outer transaction scope being logically independent from the inner transaction scope. 
In the case of standard `PROPAGATION_REQUIRED` behavior, all these scopes are mapped to the same physical transaction. 
So a rollback-only marker set in the inner transaction scope does affect the outer transaction’s chance to actually commit.

However, in the case where an inner transaction scope sets the rollback-only marker, the outer transaction has not decided on the rollback itself, so the rollback (silently triggered by the inner transaction scope) is unexpected. 
**A corresponding `UnexpectedRollbackException` is thrown at that point.**
This is expected behavior so that the caller of a transaction can never be misled to assume that a commit was performed when it really was not. 
So, if an inner transaction (of which the outer caller is not aware) silently marks a transaction as rollback-only, the outer caller still calls commit. 
The outer caller needs to receive an `UnexpectedRollbackException` to indicate clearly that a rollback was performed instead.


##### **PROPAGATION_REQUIRES_NEW**

`PROPAGATION_REQUIRES_NEW`, in contrast to PROPAGATION_REQUIRED, always uses an independent physical transaction for each affected transaction scope, never participating in an existing transaction for an outer scope. In such an arrangement, the underlying resource transactions are different and, hence, can commit or roll back independently, with an outer transaction not affected by an inner transaction’s rollback status and with an inner transaction’s locks released immediately after its completion. Such an independent inner transaction can also declare its own isolation level, timeout, and read-only settings and not inherit an outer transaction’s characteristics.


##### **PROPAGATION_NESTED**

`PROPAGATION_NESTED` uses a single physical transaction with multiple savepoints that it can roll back to. 
**Such partial rollbacks let an inner transaction scope trigger a rollback for its scope, with the outer transaction being able to continue the physical transaction despite some operations having been rolled back.** 
This setting is typically mapped onto JDBC savepoints, so it works only with JDBC resource transactions.

<!-- tabs:end -->

```java
public interface TransactionDefinition {

	int PROPAGATION_REQUIRED = 0;

	int PROPAGATION_SUPPORTS = 1;

	int PROPAGATION_MANDATORY = 2;

	int PROPAGATION_REQUIRES_NEW = 3;

	int PROPAGATION_NOT_SUPPORTED = 4;

	int PROPAGATION_NEVER = 5;

	int PROPAGATION_NESTED = 6;

	int ISOLATION_DEFAULT = -1;

	int ISOLATION_READ_UNCOMMITTED = 1;  // same as java.sql.Connection.TRANSACTION_READ_UNCOMMITTED;

	int ISOLATION_READ_COMMITTED = 2;  // same as java.sql.Connection.TRANSACTION_READ_COMMITTED;

	int ISOLATION_REPEATABLE_READ = 4;  // same as java.sql.Connection.TRANSACTION_REPEATABLE_READ;

	int ISOLATION_SERIALIZABLE = 8;  // same as java.sql.Connection.TRANSACTION_SERIALIZABLE;

	int TIMEOUT_DEFAULT = -1;
 
}
```

## Transaction Lifecycle

`PlatformTransactionManager` 只暴露 `getTransaction`、`commit`、`rollback` 三个入口，真正的生命周期编排在 `AbstractPlatformTransactionManager`：基类用模板方法固定传播判定、挂起/恢复、同步回调与清理顺序，子类只实现 `doGetTransaction`、`isExistingTransaction`、`doBegin`、`doCommit`、`doRollback`、`doSuspend`、`doResume` 等资源相关动作。

<div style="text-align: center;">

![事务生命周期与同步回调](img/tx-lifecycle-synchronization.svg)

</div>

<p style="text-align: center;">图 2. 事务生命周期与同步回调：上半部是 getTransaction 按传播行为分派，中部是 commit 与 rollback 的同步回调顺序，下半部是 TransactionSynchronizationManager 的线程绑定与同步器回调。</p>

一次 `getTransaction(definition)` 的主线：

1. **取当前事务对象**：`doGetTransaction()` 从线程绑定或资源中取出事务对象，例如 JDBC 的 `DataSourceTransactionObject`（内部持有 `ConnectionHolder`）。
2. **判断是否已有事务**：`isExistingTransaction(transaction)`。
   - **没有现有事务**：`MANDATORY` 直接抛 `IllegalTransactionStateException`；`REQUIRED` / `REQUIRES_NEW` / `NESTED` 走 `startTransaction` 开启新物理事务（先 `suspend(null)` 拿到空挂起句柄，开启失败时 `resume` 恢复）；`SUPPORTS` / `NOT_SUPPORTED` / `NEVER` 返回“空事务”`TransactionStatus`——不开启物理事务，但仍可能激活事务同步。`timeout < TIMEOUT_DEFAULT` 时抛 `InvalidTimeoutException`。
   - **已有事务**：进入 `handleExistingTransaction`。`NEVER` 抛异常；`NOT_SUPPORTED` 挂起外层事务后返回空事务；`REQUIRES_NEW` 挂起外层事务并开启独立物理事务；`NESTED` 要求 `nestedTransactionAllowed=true`（`DataSourceTransactionManager` 默认允许，并走 JDBC savepoint；JTA 等实现走嵌套 begin），不允许时抛 `NestedTransactionNotSupportedException`；`REQUIRED` / `SUPPORTS` / `MANDATORY` 加入现有事务，`validateExistingTransaction=true` 时还会校验隔离级别与只读属性是否兼容。
3. **开启新事务**：`startTransaction` 先调用 `doBegin`（资源级开启并绑定连接 / EntityManager，例如 `DataSourceTransactionManager` 在 `doBegin` 中把 `ConnectionHolder` 绑定到 `TransactionSynchronizationManager`），随后 `prepareSynchronization` 写入事务名、隔离级别、只读标记并执行 `initSynchronization()`。
4. **提交或回滚**：`commit` 先检查 `isLocalRollbackOnly()`（局部回滚标记直接走 `processRollback`），再检查全局回滚标记（实现不允许提交时走 `processRollback(..., true)`），否则进入 `processCommit`；`rollback` 进入 `processRollback`。
5. **参与外层事务时的回滚**：内层方法没有独立物理事务，`rollback` 不会真正回滚资源，而是把外层事务标记为 rollback-only（默认 `globalRollbackOnParticipationFailure=true`）。这就是 `REQUIRED` 内层标了 `setRollbackOnly()` 后，即使外层 catch 住异常，最终 commit 仍会抛 `UnexpectedRollbackException` 的原因。
6. **清理**：`cleanupAfterCompletion` 清理同步器与线程绑定资源，并对 `REQUIRES_NEW`、`NOT_SUPPORTED` 等场景 `resume` 之前挂起的外层事务。

`DefaultTransactionStatus` 中几个布尔值决定了后续行为：`newTransaction`（是否新物理事务）、`newSynchronization`、`readOnly`、`hasSavepoint`，以及 `SuspendedResourcesHolder`。理解这些标记，比只记“七种传播行为”的表格更能解释异常与回滚结果。

## TransactionProxyFactoryBean

早期 XML 风格的代理工厂 Bean，现在基本被 `@Transactional` + 自动代理取代，了解即可。

## TransactionManager

实现方包括 MyBatis、Hibernate、JTA。响应式场景下还有 `ReactiveTransactionManager`，它配合 Reactor 的 `Context` 而非 ThreadLocal 来传递事务状态（见下文「响应式事务」）。

```java
public interface PlatformTransactionManager extends TransactionManager {

    TransactionStatus getTransaction(TransactionDefinition definition) throws TransactionException;

    void commit(TransactionStatus status) throws TransactionException;

    void rollback(TransactionStatus status) throws TransactionException;
}
```

AOP Alliance MethodInterceptor for declarative transaction management using the common Spring transaction infrastructure (PlatformTransactionManager/ org.springframework.transaction.ReactiveTransactionManager).
Derives from the TransactionAspectSupport class which contains the integration with Spring's underlying transaction API. 
TransactionInterceptor simply calls the relevant superclass methods such as invokeWithinTransaction in the correct order.
TransactionInterceptors are thread-safe.
```java
public class TransactionInterceptor extends TransactionAspectSupport implements MethodInterceptor, Serializable {
}
```

```java
// TransactionAspectSupport
	protected TransactionInfo prepareTransactionInfo(@Nullable PlatformTransactionManager tm,
			@Nullable TransactionAttribute txAttr, String joinpointIdentification,
			@Nullable TransactionStatus status) {

        TransactionInfo txInfo = new TransactionInfo(tm, txAttr, joinpointIdentification);
        if (txAttr != null) {
            // We need a transaction for this method...
            if (logger.isTraceEnabled()) {
                logger.trace("Getting transaction for [" + txInfo.getJoinpointIdentification() + "]");
            }
            // The transaction manager will flag an error if an incompatible tx already exists.
            txInfo.newTransactionStatus(status);
        } else {
            // The TransactionInfo.hasTransaction() method will return false. We created it only
            // to preserve the integrity of the ThreadLocal stack maintained in this class.

            // We always bind the TransactionInfo to the thread, even if we didn't create
            // a new transaction here. This guarantees that the TransactionInfo stack
            // will be managed correctly even if no transaction was created by this aspect.
            txInfo.bindToThread();
            return txInfo;
        }
    }
```

### TransactionInterceptor

`TransactionInterceptor` 是 Spring AOP 的 `MethodInterceptor`，本身不直接操作数据库，只把调用转给父类 `TransactionAspectSupport.invokeWithinTransaction`。7.1.1 的调用主线可以拆成四步：

1. **解析事务属性**：`TransactionAttributeSource` 根据方法 / 类上的 `@Transactional` 算出 `TransactionAttribute`（没有则为 `null`，按非事务方法执行）；随后 `determineTransactionManager(txAttr)` 选出 `PlatformTransactionManager` 或 `ReactiveTransactionManager`；
2. **选择执行分支**：若目标是 `ReactiveTransactionManager` 且方法返回 `Mono` / `Flux`（或 Kotlin `suspend` / `Flow`），交给内部类 `ReactiveTransactionSupport`；否则按命令式事务处理；
3. **命令式标准路径**：`createTransactionIfNecessary` 调 `getTransaction` 并把 `TransactionInfo` 压入线程栈 → `invocation.proceedWithInvocation()` 执行目标方法 → 正常返回走 `commitTransactionAfterReturning`，抛异常走 `completeTransactionAfterThrowing` 按回滚规则决定 rollback 或 commit；
4. **回调优先路径**：若 `PlatformTransactionManager` 实现 `CallbackPreferringPlatformTransactionManager`（如 JTA 的某些实现），改走 `execute(txAttr, callback)`，由事务管理器把 `TransactionCallback` 包进自身事务生命周期。

`TransactionInfo` 会按线程维护一个栈，`cleanupTransactionInfo` 在 `finally` 里恢复上一层 `TransactionInfo`/`TransactionStatus`；因此嵌套调用（REQUIRED 加入已有事务）不会把外层状态覆盖丢失。开启 TRACE 日志可以看到每一步的 `Getting transaction`、`Completing transaction` 与回滚原因：

```properties
logging.level.org.springframework.transaction.interceptor.TransactionAspectSupport=TRACE
```

```java
public class TransactionInterceptor extends TransactionAspectSupport implements MethodInterceptor, Serializable {
@Override
	@Nullable
	public Object invoke(MethodInvocation invocation) throws Throwable {
		// Work out the target class: may be {@code null}.
		// The TransactionAttributeSource should be passed the target class
		// as well as the method, which may be from an interface.
		Class<?> targetClass = (invocation.getThis() != null ? AopUtils.getTargetClass(invocation.getThis()) : null);

		// Adapt to TransactionAspectSupport's invokeWithinTransaction...
		return invokeWithinTransaction(invocation.getMethod(), targetClass, new CoroutinesInvocationCallback() {
			@Override
			@Nullable
			public Object proceedWithInvocation() throws Throwable {
				return invocation.proceed();
			}
			@Override
			public Object getTarget() {
				return invocation.getThis();
			}
			@Override
			public Object[] getArguments() {
				return invocation.getArguments();
			}
		});
	}
}

public abstract class TransactionAspectSupport implements BeanFactoryAware, InitializingBean {
@Nullable
	protected Object invokeWithinTransaction(Method method, @Nullable Class<?> targetClass,
			final InvocationCallback invocation) throws Throwable {

		// If the transaction attribute is null, the method is non-transactional.
		TransactionAttributeSource tas = getTransactionAttributeSource();
		final TransactionAttribute txAttr = (tas != null ? tas.getTransactionAttribute(method, targetClass) : null);
		final TransactionManager tm = determineTransactionManager(txAttr);

		if (this.reactiveAdapterRegistry != null && tm instanceof ReactiveTransactionManager rtm) {
			boolean isSuspendingFunction = KotlinDetector.isSuspendingFunction(method);
			boolean hasSuspendingFlowReturnType = isSuspendingFunction &&
					COROUTINES_FLOW_CLASS_NAME.equals(new MethodParameter(method, -1).getParameterType().getName());
			if (isSuspendingFunction && !(invocation instanceof CoroutinesInvocationCallback)) {
				throw new IllegalStateException("Coroutines invocation not supported: " + method);
			}
			CoroutinesInvocationCallback corInv = (isSuspendingFunction ? (CoroutinesInvocationCallback) invocation : null);

			ReactiveTransactionSupport txSupport = this.transactionSupportCache.computeIfAbsent(method, key -> {
				Class<?> reactiveType =
						(isSuspendingFunction ? (hasSuspendingFlowReturnType ? Flux.class : Mono.class) : method.getReturnType());
				ReactiveAdapter adapter = this.reactiveAdapterRegistry.getAdapter(reactiveType);
				if (adapter == null) {
					throw new IllegalStateException("Cannot apply reactive transaction to non-reactive return type [" +
							method.getReturnType() + "] with specified transaction manager: " + tm);
				}
				return new ReactiveTransactionSupport(adapter);
			});

			InvocationCallback callback = invocation;
			if (corInv != null) {
				callback = () -> KotlinDelegate.invokeSuspendingFunction(method, corInv);
			}
			return txSupport.invokeWithinTransaction(method, targetClass, callback, txAttr, rtm);
		}

		PlatformTransactionManager ptm = asPlatformTransactionManager(tm);
		final String joinpointIdentification = methodIdentification(method, targetClass, txAttr);

		if (txAttr == null || !(ptm instanceof CallbackPreferringPlatformTransactionManager cpptm)) {
			// Standard transaction demarcation with getTransaction and commit/rollback calls.
			TransactionInfo txInfo = createTransactionIfNecessary(ptm, txAttr, joinpointIdentification);

			Object retVal;
			try {
				// This is an around advice: Invoke the next interceptor in the chain.
				// This will normally result in a target object being invoked.
				retVal = invocation.proceedWithInvocation();
			}
			catch (Throwable ex) {
				// target invocation exception
				completeTransactionAfterThrowing(txInfo, ex);
				throw ex;
			}
			finally {
				cleanupTransactionInfo(txInfo);
			}

			if (retVal != null && txAttr != null) {
				TransactionStatus status = txInfo.getTransactionStatus();
				if (status != null) {
					if (retVal instanceof Future<?> future && future.isDone()) {
						try {
							future.get();
						}
						catch (ExecutionException ex) {
							if (txAttr.rollbackOn(ex.getCause())) {
								status.setRollbackOnly();
							}
						}
						catch (InterruptedException ex) {
							Thread.currentThread().interrupt();
						}
					}
					else if (vavrPresent && VavrDelegate.isVavrTry(retVal)) {
						// Set rollback-only in case of Vavr failure matching our rollback rules...
						retVal = VavrDelegate.evaluateTryFailure(retVal, txAttr, status);
					}
				}
			}

			commitTransactionAfterReturning(txInfo);
			return retVal;
		}

		else {
			Object result;
			final ThrowableHolder throwableHolder = new ThrowableHolder();

			// It's a CallbackPreferringPlatformTransactionManager: pass a TransactionCallback in.
			try {
				result = cpptm.execute(txAttr, status -> {
					TransactionInfo txInfo = prepareTransactionInfo(ptm, txAttr, joinpointIdentification, status);
					try {
						Object retVal = invocation.proceedWithInvocation();
						if (retVal != null && vavrPresent && VavrDelegate.isVavrTry(retVal)) {
							// Set rollback-only in case of Vavr failure matching our rollback rules...
							retVal = VavrDelegate.evaluateTryFailure(retVal, txAttr, status);
						}
						return retVal;
					}
					catch (Throwable ex) {
						if (txAttr.rollbackOn(ex)) {
							// A RuntimeException: will lead to a rollback.
							if (ex instanceof RuntimeException runtimeException) {
								throw runtimeException;
							}
							else {
								throw new ThrowableHolderException(ex);
							}
						}
						else {
							// A normal return value: will lead to a commit.
							throwableHolder.throwable = ex;
							return null;
						}
					}
					finally {
						cleanupTransactionInfo(txInfo);
					}
				});
			}
			catch (ThrowableHolderException ex) {
				throw ex.getCause();
			}
			catch (TransactionSystemException ex2) {
				if (throwableHolder.throwable != null) {
					logger.error("Application exception overridden by commit exception", throwableHolder.throwable);
					ex2.initApplicationException(throwableHolder.throwable);
				}
				throw ex2;
			}
			catch (Throwable ex2) {
				if (throwableHolder.throwable != null) {
					logger.error("Application exception overridden by commit exception", throwableHolder.throwable);
				}
				throw ex2;
			}

			// Check result state: It might indicate a Throwable to rethrow.
			if (throwableHolder.throwable != null) {
				throw throwableHolder.throwable;
			}
			return result;
		}
	}
}	
```

### TransactionSynchronizationManager

`TransactionSynchronizationManager` 是命令式事务的“线程上下文账本”，核心是几组 `NamedThreadLocal`：

| ThreadLocal | 存放内容 | 用途 |
| :--- | :--- | :--- |
| `resources` | `Map<Object, Object>` | 当前线程绑定的资源，例如 `DataSource` → `ConnectionHolder`、`EntityManagerFactory` → `EntityManagerHolder` |
| `synchronizations` | `Set<TransactionSynchronization>` | 当前事务注册的同步器，回调时按 `Ordered` 排序执行 |
| `currentTransactionName` | 事务名（通常是全限定方法名） | 监控、日志与调试 |
| `currentTransactionReadOnly` | 是否只读事务 | 驱动 / ORM 优化只读路径 |
| `currentTransactionIsolationLevel` | 隔离级别（未指定则为 `null`） | 资源绑定与兼容性校验 |
| `actualTransactionActive` | 是否真的有物理事务 | 区分“空事务”与真实事务 |

资源管理代码（如 `DataSourceUtils.getConnection`、`EntityManagerFactoryUtils`）通过 `bindResource` / `getResource` / `unbindResource` 把连接与线程关联，因此同一个 `@Transactional` 方法内多次 DAO 调用会复用同一个连接；`registerSynchronization` 前必须已经 `initSynchronization`，否则抛 `IllegalStateException`。响应式栈里没有可靠的“当前线程”，对应的 `org.springframework.transaction.reactive.TransactionSynchronizationManager` 改为在 Reactor `Context` 中保存 `TransactionContext`，不再使用这些 `ThreadLocal`。

```java
public abstract class TransactionSynchronizationManager {

    private static final ThreadLocal<Map<Object, Object>> resources =
            new NamedThreadLocal<>("Transactional resources");

    private static final ThreadLocal<Set<TransactionSynchronization>> synchronizations =
            new NamedThreadLocal<>("Transaction synchronizations");

    private static final ThreadLocal<String> currentTransactionName =
            new NamedThreadLocal<>("Current transaction name");

    private static final ThreadLocal<Boolean> currentTransactionReadOnly =
            new NamedThreadLocal<>("Current transaction read-only status");

    private static final ThreadLocal<Integer> currentTransactionIsolationLevel =
            new NamedThreadLocal<>("Current transaction isolation level");

    private static final ThreadLocal<Boolean> actualTransactionActive =
            new NamedThreadLocal<>("Actual transaction active");

    public static void registerSynchronization(TransactionSynchronization synchronization)
            throws IllegalStateException {
        Set<TransactionSynchronization> synchs = synchronizations.get();
        if (synchs == null) {
            throw new IllegalStateException("Transaction synchronization is not active");
        }
        synchs.add(synchronization);
    }
}
```

#### TransactionSynchronization

`TransactionSynchronization` 是事务边界上的扩展点：数据库会话 flush、`@TransactionalEventListener` 的事件延迟投递、事务内缓存清理等，都通过它挂到事务生命周期上。7.1.1 中它继承 `Ordered`（默认 `LOWEST_PRECEDENCE`，数值越小越先执行）和 `Flushable`，除传统回调外还提供 6.2 引入的 `savepoint` / `savepointRollback`：

```java
public interface TransactionSynchronization extends Ordered, Flushable {

    int STATUS_COMMITTED = 0;
    int STATUS_ROLLED_BACK = 1;
    int STATUS_UNKNOWN = 2;

    @Override
    default int getOrder() {
        return Ordered.LOWEST_PRECEDENCE;
    }

    default void suspend() {}
    default void resume() {}
    default void flush() {}
    default void savepoint(Object savepoint) {}
    default void savepointRollback(Object savepoint) {}

    default void beforeCommit(boolean readOnly) {}
    default void beforeCompletion() {}
    default void afterCommit() {}
    default void afterCompletion(int status) {}
}
```

回调顺序与异常语义由 `AbstractPlatformTransactionManager` 直接决定，容易记混：

- **提交路径**：`beforeCommit(readOnly)` → `beforeCompletion()` → `doCommit`（或释放保存点）→ `afterCommit()` → `afterCompletion(STATUS_COMMITTED)` → `cleanupAfterCompletion`；
- **回滚路径**：`beforeCompletion()` → `doRollback`（或回滚到保存点）→ `afterCompletion(STATUS_ROLLED_BACK)` → `cleanupAfterCompletion`；回滚路径不会调用 `beforeCommit`；
- `beforeCommit` 可以执行 flush，抛出的运行时异常会传播给调用方并触发回滚；
- 即使 `beforeCommit` 抛异常，`beforeCompletion` 仍会被调用，适合集中关闭资源；
- `afterCommit` 表示物理事务已经提交，异常会继续向调用方传播，但事务不会因此回滚；`afterCompletion` 中的异常只记录日志、不向外传播；
- `afterCommit` / `afterCompletion` 执行时原始事务资源可能仍然绑定在线程上；此时若要通过新事务写库，必须显式声明 `PROPAGATION_REQUIRES_NEW`，否则“写入”可能落在一个已经提交、不会再提交的连接上。

`@TransactionalEventListener` 就是注册一个 `TransactionSynchronization`，在 `afterCommit` 或指定阶段把事件交给监听器；这也解释了为什么监听器里默认拿不到原事务的未提交数据、以及为什么 `fallbackExecution=true` 只适用于“没有事务时立即执行”。

## Multi-DataSource

多数据源场景下，Spring 不替你做事务跨库协调。常见做法有两种：用 `AbstractRoutingDataSource` 做读写分离 / 分库路由（一个 `DataSource` 内部按 key 切换真实数据源，事务仍在同一库内）；跨库分布式事务则需引入 JTA / Seata 等外部协调器。

### Rollback Rules

默认规则由 `TransactionAttribute.rollbackOn(Throwable)` 给出：`RuntimeException` 与 `Error` 回滚，受检异常（checked exception）不回滚。`@Transactional` 上的 `rollbackFor` / `noRollbackFor`（以及字符串版本 `rollbackForClassName` / `noRollbackForClassName`）会转成有序的回滚规则列表，由 `RuleBasedTransactionAttribute.rollbackOn` 匹配：

```java
@Transactional(
        rollbackFor = IOException.class,
        noRollbackFor = IllegalArgumentException.class,
        timeout = 5)
public void importFile() throws IOException {
    // IOException 触发回滚；IllegalArgumentException 命中 noRollbackFor，按正常返回提交
}
```

匹配规则不是简单的 `contains()`，而是按异常的继承层次计算深度：

- 每条 `RollbackRuleAttribute` 调用 `getDepth(throwable)`：在当前异常类上直接匹配深度为 `0`，父类为 `1`，依此类推，未匹配返回 `-1`；
- `RuleBasedTransactionAttribute` 选择**深度最小（离当前异常最近）**的规则作为 winner；`NoRollbackRuleAttribute` 也是 `RollbackRuleAttribute` 的子类，一旦成为 winner 就返回 `false`（提交）；
- 没有任何规则命中时，退回默认的“运行时异常 / Error 回滚”。因此给 `rollbackFor = Exception.class` 配一个更具体的 `noRollbackFor = IllegalArgumentException.class`，子类异常会按更具体的 `noRollbackFor` 提交。

XML 时代可以用 `TransactionAttributeEditor` 解析的前缀语法：`-java.lang.RuntimeException` 表示该异常回滚（`PREFIX_ROLLBACK_RULE = "-"`），`+java.lang.IllegalArgumentException` 表示该异常不回滚（`PREFIX_COMMIT_RULE = "+"`），匹配逻辑与注解版本一致。注意回滚规则只在**异常从代理方法抛出**时生效：方法内部 catch 掉异常且没有重新抛出或 `setRollbackOnly()`，事务拦截器不会知道发生了错误。

## Reactive Transactions

在 WebFlux / R2DBC 这类响应式栈里，没有可靠的“当前线程”承载事务，Spring 用 Reactor 的 `Context` 而不是 `ThreadLocal` 传递事务状态。对应接口是 `ReactiveTransactionManager`，它的方法都返回 `Mono`，最终状态由响应式 `TransactionContext` 放进 Reactor `Context`：

- `@Transactional` 标注的响应式方法（返回 `Mono` / `Flux`，或 Kotlin `suspend` / `Flow`）仍由 `TransactionInterceptor` 进入 `TransactionAspectSupport.invokeWithinTransaction`；检测到 `ReactiveTransactionManager` 与响应式返回类型后，改由内部的 `ReactiveTransactionSupport` 通过 `ReactiveAdapter` 包装返回值的订阅与取消，而不是另换一个 `ReactiveTransactionInterceptor`；
- 编程式事务入口是 `TransactionalOperator`，它把“开启事务 → 订阅业务流 → 提交 / 回滚”包成一层：
  
  ```java
  TransactionalOperator tx = TransactionalOperator.create(transactionManager);

  Mono<Order> saved = tx.transactional(
          orderRepository.findById(id)
                  .flatMap(order -> orderRepository.save(order)));
  ```
  
- **所有参与的数据访问操作必须处在同一个 Reactor `Context` / 同一条响应式 pipeline 内**。不要在其中途 `subscribe()` 到独立链，也不要手动 `contextWrite` 覆盖掉 `TransactionContext`；一旦事务 `Context` 丢失，R2DBC / 响应式 Mongo 等操作就不会加入事务；
- 回滚规则与传播行为（`REQUIRED`、`REQUIRES_NEW`、`NESTED` 等）语义与命令式事务一致，但实现上基于 Reactor 算子；不要在执行过程中取消已订阅的事务流，取消会触发响应式清理与回滚路径，且 `fire-and-forget` 式的 `subscribe()` 会让事务边界不可控；
- 响应式事务同步由 `org.springframework.transaction.reactive.TransactionSynchronizationManager` 管理，`TransactionSynchronization` 回调同样通过 Reactor `Context` 传播，而不是绑定线程。

`@TransactionalEventListener` 同时支持命令式与响应式事务，但两者取事务上下文的方式不同：命令式从线程绑定隐式读取，响应式没有线程上下文，需要用 `org.springframework.transaction.reactive.TransactionalEventPublisher.publishEvent(...)` 把当前 `TransactionContext` 作为事件源一起发布。这也意味着响应式事件发布必须发生在同一响应式链、同一事务上下文内，脱离该链单独发布时监听器的阶段回调不会按预期触发。

## Tuning

### Transaction Invalidity

事务不生效通常不是 Spring 的 bug，而是调用没有经过事务代理，或事务边界没有按预期闭合。按排查顺序可以分成几类：

1. **Bean 没被 Spring 管理**：`new` 出来的对象、自己创建但没注册成 Bean 的类，不会经过 AOP 代理。
2. **代理无法拦截的方法**：
   - `private` / 包级可见方法不会被基于代理的声明式事务拦截（`@Transactional` 只对 `public` 方法生效；非 public 需 AspectJ 织入）；
   - `final`、`static` 方法无法被 CGLIB 子类代理覆盖，也不会生效；
   - **同类自调用**：`this.methodB()` 直接走对象内部调用，不经过代理对象，所以 `methodB` 上的 `@Transactional` 被绕过。常见解法是拆到另一个 Bean、注入自身代理（`@Lazy` 自注入）、开启 `exposeProxy=true` 后用 `AopContext.currentProxy()`，或改用 `TransactionTemplate`/`TransactionalOperator` 把事务边界写进代码。
3. **异常被提前吞掉**：方法内部 `catch` 后不重新抛出也不 `setRollbackOnly()`，拦截器只看到正常返回，自然提交。
4. **回滚规则不匹配**：默认只对 `RuntimeException` 与 `Error` 回滚，受检异常要配 `rollbackFor`；反过来 `noRollbackFor` 可能让运行时异常按提交处理。
5. **传播行为与多线程边界**：`@Async`、线程池、手动 `new Thread` 不会继承当前线程的事务；`SUPPORTS` / `NOT_SUPPORTED` / `NEVER` 在无事务或需要挂起事务的场景下可能根本不是你想要的行为；`REQUIRED` 内层标 rollback-only、外层 catch 后仍会 `UnexpectedRollbackException`。
6. **事务管理器/资源不匹配**：多个 `DataSource` 时 `@Transactional` 默认只绑定一个 `PlatformTransactionManager`，跨数据源不会自动成为一个事务；表引擎不支持事务（例如 MySQL 的 MyISAM）、连接自动提交配置错误也会导致事务失效。
7. **只读不是写保护**：`readOnly=true` 是给 ORM / JDBC 驱动的优化提示（如 Hibernate 关闭脏检查、设置 FlushMode.MANUAL），不是权限校验；绕过 ORM 直接写库依然可能成功。

### Long Transactions

长事务的危害会沿着连接池和数据库放大：

- 事务从 `getTransaction` 到提交前一直占用数据库连接（JDBC 下连接由 `TransactionSynchronizationManager` 绑定在当前线程），连接池很容易被占满，表现为 `CannotGetJdbcConnectionException` 或获取连接超时；
- 持有行锁 / 间隙锁的时间变长，并发写入更容易死锁，回滚段与大事务 undo 也会拖慢数据库；
- 主从架构下，长事务造成主从复制延迟变大，甚至拖垮只读副本；
- 应用侧线程与数据库连接双重占用，故障时容易形成雪崩。

控制原则是**让事务只包住真正需要原子性的数据库写操作**：

- 查询、远程调用（HTTP / RPC）、发 MQ、Redis / Mongo 操作尽量放到事务外；需要最终一致性时使用事务外发送、重试、补偿，或 `@TransactionalEventListener(phase = AFTER_COMMIT)` / outbox 表在提交后再投递；
- 使用 `TransactionTemplate` 或 `TransactionalOperator` 精确控制边界，避免大方法上挂一个宽泛的 `@Transactional`；
- 批量处理时分批提交，不要 accumulate 几十万行后再一次性提交；
- 为事务设置 `@Transactional(timeout = ...)` 或 `PlatformTransactionManager.setDefaultTimeout(...)`（底层资源不支持超时时只是提示），并监控长事务、连接池活跃数与锁等待；
- 对只读查询显式使用只读事务 / 只读数据源，避免在事务里做无谓的写路径加锁。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Transaction](/docs/CS/SE/Transaction.md)
- [Transaction - MySQL](/docs/CS/DB/MySQL/Transaction.md)
- [Spring JPA](/docs/CS/Framework/Spring/JPA.md)
- [Spring 事件](/docs/CS/Framework/Spring/Event.md)
- [Spring 缓存抽象](/docs/CS/Framework/Spring/Cache.md)


## References
1. [Transaction Management - Spring](https://docs.spring.io/spring-framework/docs/current/reference/html/data-access.html#transaction)
2. [Spring Boot项目业务代码中使用@Transactional事务失效踩坑点总结](https://mp.weixin.qq.com/s/S0-LUjC_f6ybYQi-dfK_sA)
