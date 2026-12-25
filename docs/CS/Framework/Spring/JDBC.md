## Introduction

`spring-jdbc` 是 Spring 数据访问的地基：它把原生 JDBC 里最琐碎、最容易写错的那几段——拿连接、准备 `Statement`、绑定参数、遍历 `ResultSet`、关闭资源、把 `SQLException` 翻译成统一异常——收进模板与回调里；业务代码只留下 SQL 和结果映射。

理解这一层的关键，不是背 `JdbcTemplate` 的 API，而是先看清三件事：

1. **连接归谁管**：`JdbcTemplate` 本身不开启事务，它通过 `DataSourceUtils` 向当前线程查找已绑定的 `ConnectionHolder`；有事务就复用，没有就借一条、用完关闭。
2. **资源归谁关**：`ResultSet`、`Statement`、`Connection` 的关闭顺序与异常路径都在模板的 `try/finally` 里；回调只负责“填参数”或“读一行”，不拥有连接生命周期。
3. **异常怎么统一**：各数据库驱动的 `SQLException` 子类、SQL State、错误码千差万别，Spring 通过 `SQLExceptionTranslator` 链把它们归一成 `DataAccessException` 体系，让上层可以按“语法错 / 约束冲突 / 锁冲突 / 超时 / 连接失败”处理。

> [!NOTE]
> **版本基线：Spring Framework 7.1.1 / Spring Boot 4.2.1**（2026-12-25 按本地 `spring-jdbc-7.1.1`、`spring-tx-7.1.1`、`spring-boot-jdbc-4.2.1`、`spring-boot-sql-4.2.1` 源码核对）。本页不写源码行号；类名、默认值和分支条件均按这两个基线版本整理。

<div style="text-align: center;">

![JdbcTemplate 查询、更新、批处理的执行管线与资源归属](img/jdbc-template-execution.svg)

</div>

<p style="text-align: center;">图 1. JdbcTemplate 执行管线与资源归属：上方是一次查询从取连接、绑定参数、执行到结果映射的路径，下方对比普通更新、批量更新与自增主键的返回语义。</p>

## Module Map

`spring-jdbc` 的包结构基本对应它的职责分层：

| 包 | 核心类 | 职责 |
| :-- | :-- | :-- |
| `org.springframework.jdbc.core` | `JdbcTemplate`、`JdbcOperations`、`RowMapper`、`ResultSetExtractor`、`PreparedStatementCreator` | 模板方法、回调契约、查询/更新/批处理执行 |
| `core.namedparam` | `NamedParameterJdbcTemplate`、`NamedParameterUtils`、`SqlParameterSource` | 命名参数解析、参数源抽象、命名参数到 `?` 的改写 |
| `core.simple` | `JdbcClient`、`SimpleJdbcInsert`、`SimpleJdbcCall` | 流式门面、元数据驱动的插入与存储过程调用 |
| `datasource` | `DataSourceUtils`、`DataSourceTransactionManager`、`LazyConnectionDataSourceProxy`、`TransactionAwareDataSourceProxy` | 连接获取与释放、线程绑定、事务管理器、连接代理 |
| `datasource.lookup` | `AbstractRoutingDataSource`、`IsolationLevelDataSourceRouter` | 多数据源路由、按隔离级别切换 |
| `support` | `JdbcAccessor`、`JdbcUtils`、`SQLExceptionTranslator` 系列、`GeneratedKeyHolder` | 异常翻译、资源关闭、主键持有、LOB/XML 辅助 |
| `object` | `SqlQuery`、`SqlUpdate`、`StoredProcedure` | 把 SQL 封装成可复用对象（较老一代 API） |

与相邻模块的边界也要分清：

- **`spring-tx`** 提供 `PlatformTransactionManager`、`TransactionSynchronizationManager`、`TransactionDefinition`、`DataAccessException` 体系；`DataSourceTransactionManager` 和 `JdbcTransactionManager` 位于 `spring-jdbc`，负责把 JDBC 连接纳入这套事务抽象。
- **Spring Boot** 不实现 JDBC 机制，只负责按条件创建 `DataSource`、`JdbcTemplate`、`NamedParameterJdbcTemplate`、`JdbcClient`、事务管理器，并把 `spring.datasource.*`、`spring.jdbc.template.*` 绑定到它们。
- **Spring Data JDBC / JPA** 在 `JdbcTemplate` 或 `EntityManager` 之上再包一层 Repository 抽象；需要 Repository、派生查询与投影时看 [Data](/docs/CS/Framework/Spring/Data.md) 和 [JPA](/docs/CS/Framework/Spring/JPA.md)，本页只讲 JDBC 本身的执行机制。

## JdbcTemplate Execution Model

`JdbcTemplate` 是 JDBC 核心包的中心委托类（central delegate）。它把所有 SQL 操作拆成“模板控制的固定步骤 + 业务提供的回调”。源码注释明确说明：**配置完成后实例是线程安全的**，因此通常作为单例 Bean 注入各个 DAO，而不是每次查询 `new` 一个。

### Template State and Copy Constructor

`JdbcTemplate` 继承 `JdbcAccessor`，后者管理三样共享配置：`DataSource`、`SQLExceptionTranslator`、是否懒初始化翻译器。模板自身再持有 `fetchSize`、`maxRows`、`queryTimeout`、`ignoreWarnings`、`skipResultsProcessing` 等语句级设置。

7.0 新增了一个拷贝构造器 `JdbcTemplate(JdbcAccessor original)`，把原模板的 `DataSource`、异常翻译器、语句设置复制到新实例。它的用途不是“克隆一个 Bean 到处传”，而是给 `JdbcClient` 的链式语句做**局部覆盖**：`withFetchSize`、`withMaxRows`、`withQueryTimeout` 会先基于原模板拷贝出一个私有 `JdbcTemplate`，再改副本，避免污染共享单例。7.0 之前若并发修改模板设置，容易影响其他查询；这个拷贝语义正是为了避免那种共享可变状态。

`JdbcAccessor` 的默认值值得单独记住：

- `lazyInit = true`：默认不主动探测数据库元数据，第一次真正需要翻译异常时才初始化 `SQLExceptionTranslator`；设置为 `false` 时在 `afterPropertiesSet()` 中提前创建，能在启动阶段暴露数据源连接/元数据问题。
- 没有用户自定义 `sql-error-codes.xml` 时，默认翻译器是 **`SQLExceptionSubclassTranslator`**，不是老资料里常写的 `SQLErrorCodeSQLExceptionTranslator`。这是 6.0 起的变化，正文的异常翻译一节会展开。

### Connection Acquisition: DataSourceUtils and TransactionSynchronizationManager

`JdbcTemplate` 从不直接调用 `dataSource.getConnection()`，而是统一走 `DataSourceUtils.getConnection(dataSource)`。这个方法只做两件事：把 `SQLException` / `IllegalStateException` 包装成 `CannotGetJdbcConnectionException`，然后把真正的连接获取委托给 `doGetConnection`。

`DataSourceUtils.doGetConnection` 的核心分支如下（中间省略了 `ConnectionSynchronization` 的注册细节）：

```java
ConnectionHolder conHolder = (ConnectionHolder) TransactionSynchronizationManager.getResource(dataSource);
if (conHolder != null && (conHolder.hasConnection() || conHolder.isSynchronizedWithTransaction())) {
    conHolder.requested();
    if (!conHolder.hasConnection()) {
        conHolder.setConnection(fetchConnection(dataSource));
    }
    return conHolder.getConnection();
}
// 没有线程绑定连接：向 DataSource 借一条
Connection con = fetchConnection(dataSource);

if (TransactionSynchronizationManager.isSynchronizationActive()) {
    // 注册 ConnectionSynchronization，把连接绑定到当前线程的 resource map
    // ...
}
return con;
```

由此可以读出四条关键结论：

1. **线程绑定以 `DataSource` 实例为 key**：`TransactionSynchronizationManager` 底层是 `ThreadLocal<Map<Object, Object>>`，key 是 `DataSource` 对象本身，value 是 `ConnectionHolder`。同一个事务里多个 `JdbcTemplate` 只要引用同一个 `DataSource`，拿到的就是同一条物理连接。
2. **事务连接不关闭**：释放时走 `DataSourceUtils.releaseConnection(con, dataSource)`，它比较 `ConnectionHolder` 中的连接与传入连接是否相等；相等就只调用 `conHolder.released()`，把连接留给事务结束时的清理逻辑。只有非事务连接才会真正 `close()`（或按 `SmartDataSource.shouldClose` 决定是否关闭）。
3. **`JdbcTemplate` 不创建事务**：没有外层事务时，`synchronizationActive` 为 `false`，连接不会被绑定；每次查询各自从池里拿连接、各自关闭，自动提交由连接池/驱动的默认 `autoCommit` 决定。把多个 `JdbcTemplate` 调用放进事务，靠的是外层的 `@Transactional` / `TransactionTemplate`，不是模板本身。
4. **`ConnectionCallback` 拿到的是代理连接**：`execute(ConnectionCallback)` 会用 `ConnectionProxy` 包一层“抑制 close”的代理，并在代理里对回调新建的 `Statement` 自动套用 `fetchSize`、`maxRows`、`queryTimeout`。回调里调用 `connection.close()` 不会真的把连接还回池子，这是为了让回调可以假装自己拥有连接，而实际释放仍由模板与 `DataSourceUtils` 统一控制。

### Callback Layers and Resource Ownership

`JdbcTemplate` 提供三组回调，粒度从粗到细：

| 回调 | 入口 | 业务控制范围 | 模板负责什么 |
| :-- | :-- | :-- | :-- |
| `ConnectionCallback<T>` | `execute(ConnectionCallback<T>)` | 自己创建/操作 Statement | 取连接、包 close-suppressing 代理、关闭 Statement、释放连接、翻译异常 |
| `StatementCallback<T>` | `execute(StatementCallback<T>)` | 直接拿到 `Statement` | 创建 Statement、设置语句参数、关闭 Statement、释放连接、翻译异常 |
| `PreparedStatementCreator` + `PreparedStatementCallback<T>` | `execute(PreparedStatementCreator, PreparedStatementCallback)` | 自己造 PreparedStatement 并执行 | 取连接、调用 creator、设置语句参数、关闭 Statement、清理 `ParameterDisposer`、释放连接 |

以最常用的 `execute(PreparedStatementCreator, PreparedStatementCallback, boolean)` 为例，源码骨架是：

```java
Connection con = DataSourceUtils.getConnection(obtainDataSource());
PreparedStatement ps = null;
try {
    ps = psc.createPreparedStatement(con);
    applyStatementSettings(ps);
    T result = action.doInPreparedStatement(ps);
    handleWarnings(ps);
    return result;
}
catch (SQLException ex) {
    if (psc instanceof ParameterDisposer parameterDisposer) {
        parameterDisposer.cleanupParameters();
    }
    if (ps != null) {
        handleWarnings(ps, ex);
    }
    String sql = getSql(psc);
    psc = null;
    JdbcUtils.closeStatement(ps);
    ps = null;
    DataSourceUtils.releaseConnection(con, getDataSource());
    con = null;
    throw translateException("PreparedStatementCallback", sql, ex);
}
finally {
    if (closeResources) {
        if (psc instanceof ParameterDisposer parameterDisposer) {
            parameterDisposer.cleanupParameters();
        }
        JdbcUtils.closeStatement(ps);
        DataSourceUtils.releaseConnection(con, getDataSource());
    }
}
```

这段代码解释了几个常见现象：

- **异常路径先关资源再翻译**：catch 块里先 `closeStatement`、`releaseConnection`，再调用 `translateException`，这样即使异常翻译器初始化时要访问数据库元数据，也不会因为连接未释放而死锁连接池。源码注释特别提到这一点。
- **`queryForStream` 走 `closeResources=false`**：它把 `ResultSet`、`Statement`、`Connection` 的关闭延迟到 `Stream.onClose()`；流一旦创建就必须用 `try-with-resources` 或显式 `close()`，否则连接不会归还。普通 `query` 则在 `finally` 里立刻关闭。
- **`ParameterDisposer` 清理的是参数资源**：像 `SqlLobValue` 内部持有的 `LobCreator` 需要调用 `cleanupParameters()`；这也是 LOB 参数为什么必须交给模板执行、不能自己手动 `PreparedStatement.setObject` 后就不管。
- **两条路径都会处理 `SQLWarning`**：正常返回前调用 `handleWarnings(ps)`；失败时把 warning 链到主 `SQLException` 上再翻译。默认 `ignoreWarnings=true`，warning 只记 debug 日志；改成 `false` 后，正常路径遇到 warning 会抛 `SQLWarningException`。

### Query Pipeline and Result Semantics

所有 `query` 重载最终都落到同一个入口：`query(PreparedStatementCreator, PreparedStatementSetter, ResultSetExtractor<T>)`。它执行 `ps.executeQuery()`，把 `ResultSet` 交给 `ResultSetExtractor`，并在 `finally` 里关闭 `ResultSet`、清理参数。基于这个入口，Spring 派生出多种结果形态：

| 方法 | 提取方式 | 空结果 / 多行语义 |
| :-- | :-- | :-- |
| `query(sql, RowMapper<T>, args...)` | `RowMapperResultSetExtractor`，每行映射一个对象 | 返回空 `List`；不会因多行报错 |
| `query(sql, ResultSetExtractor<T>, args...)` | 业务自己遍历 `ResultSet` | 返回值由 extractor 决定，可为 `null` |
| `query(sql, RowCallbackHandler, args...)` | 逐行回调，不保留结果集 | 无返回值；适合流式导出 |
| `queryForObject(sql, RowMapper<T>, args...)` | 映射后交给 `DataAccessUtils.nullableSingleResult` | 0 行抛 `EmptyResultDataAccessException`，多行抛 `IncorrectResultSizeDataAccessException`；映射结果为 `null` 时允许返回 `null` |
| `queryForObject(sql, Class<T>, args...)` | `SingleColumnRowMapper` + `nullableSingleResult` | 同上；列值为 SQL NULL 时返回 `null`，调用方不要直接拆箱 |
| `queryForMap(sql, args...)` | `ColumnMapRowMapper` + `queryForObject` | 0 行 / 多行都按上述单结果规则抛异常 |
| `queryForList(sql, Class<T>, args...)` | `SingleColumnRowMapper` | 空结果返回空列表；每行取第一列 |
| `queryForRowSet(sql, args...)` | `SqlRowSetResultSetExtractor` | 用 `CachedRowSet.populate(rs)` 把结果复制成**断开连接**的 `SqlRowSet` |
| `queryForStream(...)` | `ResultSetSpliterator` 包装 | 延迟消费；必须在流关闭时释放 ResultSet / Statement / Connection |

几个容易踩的点：

- `queryForObject` 的“单结果”检查发生在结果收集之后，**不是数据库侧的 `LIMIT 1`**。如果 SQL 本应唯一但实际返回多行，Spring 会抛 `IncorrectResultSizeDataAccessException`，而不是悄悄取第一行。
- `queryForObject(sql, Class<T>)` 返回 `null` 有两种来源：一行都没有（会抛异常），或者查到了行但该列是 SQL NULL（返回 `null`）。很多 `NullPointerException` 来自后者，尤其是把返回值赋给基本类型 `long` / `int` 时自动拆箱。
- `queryForMap` 在 7.1.1 的返回类型是 `Map<String, @Nullable Object>`，列值允许为 `null`；`ColumnMapRowMapper` 使用 `LinkedCaseInsensitiveMap` 保留列顺序并忽略大小写。
- `queryForRowSet` 的 `SqlRowSet` 是断连结果，适合在连接归还后继续读取小结果集；数据量大时不要用它复制全量结果。
- `RowMapper` 实现类通常是无状态的，可以复用；`RowMapperResultSetExtractor` 是有状态的，每次查询内部新建。自定义 `RowMapper` 时不要在字段里存当前行的数据，否则并发下会串行。

### Update, Batch and Generated Keys

`update` 系列最终调用 `PreparedStatement.executeUpdate()`，返回受影响行数；`JdbcTemplate` 不会替业务判断“应该更新几行”。如果需要强制期望行数，可以用 `SqlUpdate` 的 `setRequiredRowsAffected` / `setMaxRowsAffected`，或者自己在业务层检查返回值。

**批量更新**有两条路径：

1. `batchUpdate(String sql, List<Object[]> batchArgs)`：把整批参数交给 `BatchPreparedStatementSetter`，先逐条 `addBatch()`，最后 `executeBatch()`；如果驱动不支持批量（`JdbcUtils.supportsBatchUpdates(connection)` 为 `false`），Spring 退化为逐条 `executeUpdate()`，把结果拼成 `int[]`。
2. 7.1 起**弃用**了按 `batchSize` 分块的 `batchUpdate(String, Collection<T>, int, ParameterizedPreparedStatementSetter<T>)`。Javadoc 给出的理由是“现代数据库不再限制批大小”，直接用整批 `batchUpdate` 即可。分块重载在后续分块失败时会抛 `AggregatedBatchUpdateException`，携带此前已成功分块的 `int[][]` 计数和原始 `BatchUpdateException`；如果不用这个重载，就不会遇到这个聚合异常。

**自增主键**通过 `KeyHolder` 返回：

```java
GeneratedKeyHolder keyHolder = new GeneratedKeyHolder();
jdbcTemplate.update(con -> {
    PreparedStatement ps = con.prepareStatement(
            "INSERT INTO orders(customer_id, amount) VALUES (?, ?)",
            Statement.RETURN_GENERATED_KEYS);
    ps.setLong(1, customerId);
    ps.setBigDecimal(2, amount);
    return ps;
}, keyHolder);
Number id = keyHolder.getKey();
```

`GeneratedKeyHolder` 内部保存 `List<Map<String, Object>> keyList`，每个 Map 对应一行返回的主键列（列名大小写由驱动决定，常见驱动返回的列名并不统一）。语义如下：

- `getKey()`：空列表返回 `null`；如果 `keyList.size() > 1` 或第一行有多个 key 列，抛 `InvalidDataAccessApiUsageException`；第一行没有列值则抛 `DataRetrievalFailureException`。
- `getKeys()`：只允许单行多列，多行抛 `InvalidDataAccessApiUsageException`。
- `getKeyList()`：批量插入时按行读取所有 key；`JdbcTemplate` 在每次写入前会清空 `keyList`。

批量插入 + 自增主键时，不同数据库驱动返回的 key 行数、列名可能不同；不要假设 `getKey()` 一定能拿到，批量场景优先用 `getKeyList()` 并在集成测试里验证驱动行为。

### Statement Settings and Timeouts

`applyStatementSettings(Statement stmt)` 统一应用三个设置：

```java
int fetchSize = getFetchSize();
if (fetchSize != -1) {
    stmt.setFetchSize(fetchSize);
}
int maxRows = getMaxRows();
if (maxRows != -1) {
    stmt.setMaxRows(maxRows);
}
DataSourceUtils.applyTimeout(stmt, getDataSource(), getQueryTimeout());
```

`DataSourceUtils.applyTimeout` 有一个优先级：**如果当前线程存在事务，且事务定义了超时，则用事务剩余超时覆盖模板的 `queryTimeout`**；没有事务超时才使用模板设置的秒数。也就是说，`@Transactional(timeout = 5)` 会让事务内所有通过 `JdbcTemplate` 执行的语句获得剩余超时；这比只给单个查询设 `queryTimeout` 更接近“整笔事务最晚多久结束”的语义。

`maxRows` 与 `queryForObject` 的单结果检查也不是一回事：`maxRows` 直接调用 `Statement.setMaxRows`，由驱动限制返回行数；`queryForObject` 使用的是结果映射后的列表大小检查。一个设置 `maxRows=1` 的模板执行 `queryForObject`，如果 SQL 实际返回多行，驱动只返回第一行，Spring 看不到“多行”，也就不会抛 `IncorrectResultSizeDataAccessException`。需要严格单结果校验时，不要靠 `maxRows`。

## Parameter Binding

### Indexed Parameters

位置参数由 `ArgumentPreparedStatementSetter` / `ArgumentTypePreparedStatementSetter` 绑定，最终都调用 `StatementCreatorUtils.setParameterValue`。绑定规则按优先级展开：

1. 参数值是 `SqlParameterValue`：用它携带的 `sqlType` / `typeName` 覆盖调用方传入的类型信息，再取出其中的真实值。
2. 参数值是 `SqlTypeValue`：不直接当普通对象处理，而是调用它的 `setTypeValue(ps, paramIndex, sqlType, typeName)`，用于数组、LOB、自定义数据库类型。
3. 参数值是 `null`：进入 `setNull` 分支，先尝试确定 SQL 类型。
4. 其他普通值：按 `sqlType` 选择 `setObject`、`setString`、`setTimestamp` 等具体方法；类型未知时由 `StatementCreatorUtils` 根据 Java 类型推断（`Integer` → `INTEGER`，`String` → `VARCHAR`，日期时间类型有专门映射，`Number` 兜底 `NUMERIC`）。

`setNull` 分支是 JDBC 跨库差异最集中的地方：

- 如果显式给了 `sqlType` 且不是 `TYPE_UNKNOWN`，直接 `ps.setNull(index, sqlType)`（有 `typeName` 时用三参重载）。
- 如果类型未知，默认会先看驱动名：PostgreSQL 直接用 `Types.NULL`；SQL Server 用 `setObject(index, null)`；其他驱动调用 `ps.getParameterMetaData().getParameterType(index)` 探测列类型，失败后再按数据库名兜底（DB2 / Derby / jConnect 用 `VARCHAR`，Informix / SQL Server 用 `setObject`，其余用 `Types.NULL`）。
- 在某些连接池或 PostgreSQL 场景下，`getParameterMetaData()` 可能触发额外的 round trip、性能问题甚至驱动异常。Spring 提供了系统属性 `spring.jdbc.getParameterType.ignore=true` 跳过探测，直接走兜底逻辑；这是排查“参数为空时慢 / 报错”的常用开关，但代价是可能失去精确类型。

### SqlParameterValue and SqlTypeValue

`SqlParameterValue` 是“值 + SQL 类型”的轻量包装，常用于：

```java
jdbcTemplate.update("UPDATE orders SET paid_at = ? WHERE id = ?",
        new SqlParameterValue(Types.TIMESTAMP, timestamp), orderId);
```

`SqlTypeValue` 则是“会自己写参数的策略对象”，典型实现包括：

- `SqlArrayValue`：把数组值绑定为 `java.sql.Array`；
- `SqlBinaryValue` / `SqlCharacterValue`：6.1.4 起用于替代 `SqlLobValue` 的 BLOB/CLOB 参数处理，兼容 `LONGVARBINARY` / `LONGVARCHAR`；
- `SqlLobValue`：老一代 LOB 包装，内部持有 `LobCreator`；类注释明确说明 6.1.4 起它已被 `SqlBinaryValue` / `SqlCharacterValue` 有效取代，只有需要自定义 `LobHandler` 时才继续用；
- `SqlXmlValue`：绑定 SQLXML。

这些类型都实现 `DisposableSqlTypeValue` 或可被 `ParameterDisposer` 识别，模板会在执行结束的 `finally` 里调用 `cleanupParameters()`；因此不要把 `SqlLobValue` 复用给多次执行，也不要绕过模板自己 `ps.setObject` 后忘记关闭 `LobCreator`。

### Named Parameters

`NamedParameterJdbcTemplate` 在 `JdbcTemplate` 之上加了一层 SQL 改写：把 `:name`、`:name` 形式的命名参数替换成 JDBC 的 `?`，同时把参数值按出现顺序重排成位置数组。解析交给 `NamedParameterUtils.parseSqlStatement`，返回 `ParsedSql`（原始 SQL、参数名列表、每个参数在 SQL 中的起止位置、命名参数数量与未命名参数数量）。

解析器的几个边界行为在源码里写得很明确：

- **跳过字符串、标识符与注释**：`'...'`、`"..."`、`` `...` ``、`-- ... \n`、`/* ... */` 里的 `:` 不会被当成命名参数；这也是 `'2026-12-25 10:00:00'` 这类 SQL 字面量不会误解析的原因。
- **跳过 PostgreSQL 的 `::` 类型转换与 `?` 运算符**：`created_at::date` 不会被当成 `:date`；`?|`、`?&`、`??` 这类 JSONB 运算符不会被计成未命名占位符。
- **命名参数与 `?` 不能混用**：`ParsedSql` 同时统计 `namedParameterCount` 与 `unnamedParameterCount`，如果两者都大于 0，`buildValueArray` 直接抛 `InvalidDataAccessApiUsageException("Not allowed to mix named and traditional ? placeholders...")`。
- **缺失参数在构建数组时失败**：某个 `:name` 在 `SqlParameterSource` 中取不到值，会抛 `InvalidDataAccessApiUsageException("No value supplied for the SQL parameter '...'")`，不会静默绑定为 `null`。
- **集合参数会展开成多个 `?`**：值实现了 `Iterable<?>` 时，SQL 中的 `:ids` 会被展开成 `?, ?, ?`；集合元素如果本身是 `Object[]`，每个元素展开成 `(?, ?, ...)` 这样的元组。这个特性适合 `IN (:ids)`，但不适合把集合值当单个数据库数组使用（那应该用 `SqlArrayValue`）。

参数源由 `SqlParameterSource` 抽象，常见实现：

| 实现 | 取值方式 | 适用场景 |
| :-- | :-- | :-- |
| `MapSqlParameterSource` | 显式 `addValue` 或构造时传 `Map` | 参数少、动态拼装 |
| `BeanPropertySqlParameterSource` | 按 JavaBean 属性名（getter）读取 | 命令对象 / DTO |
| `SimplePropertySqlParameterSource` | 6.1 起，按构造器参数名、setter、字段依次查找 | `JdbcClient.paramSource(Object)` 与 record / 简单对象 |
| `EmptySqlParameterSource` | 无参数 | 配合 `IN` 空集合等需要显式空源的场景 |

`NamedParameterJdbcTemplate` 的 `query` / `update` / `batchUpdate` 最终都把 `ParsedSql` 和 `Object[]` 交给底层 `JdbcTemplate`，所以连接获取、资源释放、异常翻译与位置参数版本完全共用同一套代码。它没有独立的连接生命周期。

## JdbcClient

`JdbcClient` 是 6.1 引入的流式门面，官方定位是 `JdbcTemplate` 之上的“更聚焦、更方便”的入口。它不替代 `JdbcTemplate`，而是把“命名参数 + 链式调用 + `Optional` / `Stream` 返回”组合成更接近现代 Java 的写法。

`JdbcClient` 的静态工厂有三个入口：`create(DataSource)`、`create(JdbcOperations)`、`create(NamedParameterJdbcOperations)`（以及带 `ConversionService` 的重载）。默认实现 `DefaultJdbcClient` 内部持有 `NamedParameterJdbcOperations` 与一个 `ConversionService`；`sql(String)` 返回一次性的 `StatementSpec`，后续的 `param`、`paramSource`、`query`、`update`、`batch` 都挂在这个 spec 上。

### Parameter Styles

`JdbcClient` 同时支持位置参数和命名参数，但**不允许在同一条语句里混用**：

- `param(Object value)` / `params(Object... values)`：位置参数，内部维护 `List<Object> indexedParams`；如果传入的单个值是 `Iterable`，会直接抛 `IllegalArgumentException("Invalid positional parameter value of type Iterable... Parameter expansion is only supported with named parameters")`。
- `param(String name, Object value)` / `params(Map<String, ?>)` / `paramSource(Object)`：命名参数，内部维护 `MapSqlParameterSource` 或外部 `SqlParameterSource`；命名参数支持 `Iterable` 展开。
- `param(int jdbcIndex, Object value)` 允许按 1 起始的 JDBC 下标设置参数，中间缺失的位置补 `null`；下标小于 1 抛异常。
- `useNamedParams()`（`DefaultJdbcClient` 的内部方法）在真正执行前检查：如果既有命名参数又有位置参数，抛 `IllegalStateException("Configure either named or indexed parameters, not both")`；如果既逐个 `param(name, ...)` 又给了 `SqlParameterSource`，也抛异常。

### Query Mapping and Result Semantics

`query(Class<T> mappedClass)` 的映射器选择逻辑是：

- 如果 `mappedClass` 是简单属性类型（`BeanUtils.isSimpleProperty`，如 `String`、`Integer`、日期等），用 `SingleColumnRowMapper<T>`（并传入 client 的 `ConversionService`）；
- 否则用 `SimplePropertyRowMapper<T>`，按“构造器参数名 → setter → 字段”的优先级映射，并优先匹配下划线列名（`first_name` → `firstName`），再匹配直接列名；
- `RowMapper<?>` 按 `mappedClass` 缓存在 `ConcurrentHashMap` 中，同一个 `JdbcClient` 重复查询同一类型不会反复创建映射器。`DefaultJdbcClient` 本身因此是可复用的线程安全门面；但 `StatementSpec` 是一次性可变对象，不要跨线程共享。

返回形态与 `JdbcTemplate` 的对应关系：

| `JdbcClient` | 底层语义 | 空结果 / 多行 |
| :-- | :-- | :-- |
| `query().listOfRows()` | `queryForList(sql, args)` | 空列表；不报错 |
| `query().singleRow()` | `queryForMap(...)` | 0 行 `EmptyResultDataAccessException`，多行 `IncorrectResultSizeDataAccessException` |
| `query().singleColumn()` | `queryForList(sql, Object.class, args)` | 每行第一列组成列表 |
| `query().singleValue()` | `DataAccessUtils.requiredSingleResult(singleColumn())` | 0 行 / 多行 / 单值为 `null` 都抛异常（空结果 `EmptyResultDataAccessException`，多行 `IncorrectResultSizeDataAccessException`，`null` 值 `TypeMismatchDataAccessException`） |
| `query().optionalValue()` | `DataAccessUtils.optionalResult(singleColumn())` | 0 行或单值为 `null` 返回 `Optional.empty()`，多行抛异常 |
| `query(Class<T>).list()` | `query(sql, rowMapper, args)` | 空列表 |
| `query(Class<T>).single()` | `DataAccessUtils.requiredSingleResult(list())` | 0 行 / 多行 / 单条映射结果为 `null` 都抛异常 |
| `query(Class<T>).optional()` | `DataAccessUtils.optionalResult(list())` | 0 行或单条结果为 `null` 返回 `Optional.empty()`，多行抛异常 |
| `query(Class<T>).stream()` | `queryForStream(...)` | 必须关闭流，否则连接不释放 |

`single()` / `singleRow()` 与 `optional()` 的区别是语义上的：前者表达“必须恰有一条且值非空，否则是数据错误”，后者表达“可能没有，或者唯一一条的值就是 `null`，但至多一条”。6.2 起 `single()` / `singleValue()` 明确强制非空；不要把 `single()` 当成 `optional().orElse(null)` 的简写，也不要在 `singleValue()` 上期待“查到行但列为 NULL 时返回 null”。

### Local Settings and Batch

`StatementSpec` 的 `withFetchSize`、`withMaxRows`、`withQueryTimeout` 不是修改共享模板，而是调用 `enforceCustomTemplate()` 复制一个私有 `JdbcTemplate`，再在副本上设置；这条语句执行完，副本不会被其他语句看到。这样既能按语句覆盖设置，又不需要为每个查询手工构造 `JdbcTemplate`。

`batch()` 返回 `BatchSpec`，支持逐条 `entry(List)`、`entry(Map)` 或 `entry(consumer)`，最后 `update()` 返回 `int[]`。源码要求整批条目使用同一种参数风格（全部命名或全部位置），中途切换会抛 `IllegalStateException("Configure either named or indexed parameters for all batch entries, not both")`。批量插入需要主键时，可传 `GeneratedKeyHolder` 与可选的主键列名；底层最终仍落到 `JdbcTemplate.batchUpdate(...)` 或 `NamedParameterJdbcTemplate.batchUpdate(...)`。

## Exception Translation

JDBC 驱动抛出的 `SQLException` 类型、SQL State、错误码高度依赖数据库和驱动版本。Spring 的目标不是“把异常包一层”，而是**把可移植的语义提取出来**：无论底层是 MySQL、PostgreSQL 还是 Oracle，上层都能用同一组 `DataAccessException` 子类判断“约束冲突”“锁冲突”“语法错”“连接失败”“查询超时”。

<div style="text-align: center;">

![Spring JDBC 异常翻译链与 DataAccessException 体系](img/jdbc-exception-translation.svg)

</div>

<p style="text-align: center;">图 2. Spring JDBC 异常翻译链：左上是 JdbcAccessor 选择默认翻译器的分叉，中部是 subclass → SQL State → 错误码的兜底顺序，右下是常见 SQLException 到 DataAccessException 的映射与继承关系。</p>

### Translator Selection

`JdbcTemplate.translateException(task, sql, ex)` 的逻辑只有三行：

```java
DataAccessException dae = getExceptionTranslator().translate(task, sql, ex);
return (dae != null ? dae : new UncategorizedSQLException(task, sql, ex));
```

也就是说，模板保证一定抛 `DataAccessException`；如果翻译器链返回 `null`，就归入 `UncategorizedSQLException`（继承 `UncategorizedDataAccessException`）。

默认翻译器由 `JdbcAccessor.getExceptionTranslator()` 决定：

1. 如果显式设置了 `exceptionTranslator`，用显式设置的那个；
2. 否则检查 classpath 根目录是否存在**用户提供的 `sql-error-codes.xml`**（`SQLErrorCodeSQLExceptionTranslator.hasUserProvidedErrorCodesFile()`）；
3. 存在则创建 `SQLErrorCodeSQLExceptionTranslator(dataSource)`，由错误码表驱动翻译；
4. 不存在则创建 `SQLExceptionSubclassTranslator`——这是 Spring 6.0 起的默认值，也是 7.1.1 的默认值。

必须强调这个默认值变化：很多老文章说“Spring 默认用 `SQLErrorCodeSQLExceptionTranslator`，加载 `sql-error-codes.xml`”，这在 6.0 以后已经不准确。框架自带的 `org/springframework/jdbc/support/sql-error-codes.xml` 仍然存在，但只有用户自定义文件覆盖时才默认启用错误码翻译器；普通应用默认走 JDBC 4 的 `SQLException` 子类，再兜底到 SQL State。

### Fallback Chain and Mapping

三个翻译器都继承 `AbstractFallbackSQLExceptionTranslator`。它们的 `translate` 方法共享同一套优先级：

1. `customTranslator`（6.1 起支持）：先让自定义翻译器尝试；返回非 `null` 就采用，返回 `null` 则继续。
2. `doTranslate`：当前翻译器自身的匹配逻辑。
3. `fallbackTranslator`：当前翻译器返回 `null` 时，委托给兜底翻译器。
4. 全部返回 `null`：调用方（`JdbcTemplate`）包装成 `UncategorizedSQLException`。

默认链的关系是：

- `SQLExceptionSubclassTranslator` → fallback 到 `SQLStateSQLExceptionTranslator`；
- `SQLErrorCodeSQLExceptionTranslator` → fallback 到 `SQLExceptionSubclassTranslator`（后者再 fallback 到 SQL State）；
- `AbstractFallbackSQLExceptionTranslator` 的 `customTranslator` 不是“替换”，而是“优先尝试”；如果它只处理某几个错误码，其他异常仍会落回默认链。

`SQLExceptionSubclassTranslator` 按 JDBC 4 的 `SQLException` 子类分派：

| `SQLException` 子类 | 翻译结果 |
| :-- | :-- |
| `SQLTransientConnectionException` | `TransientDataAccessResourceException` |
| `SQLTransactionRollbackException` | SQL State 为 `40001` 时 `CannotAcquireLockException`，否则 `PessimisticLockingFailureException` |
| `SQLTimeoutException` | `QueryTimeoutException` |
| 其他 `SQLTransientException` | 返回 `null`，交给 SQL State 兜底 |
| `SQLNonTransientConnectionException` | `DataAccessResourceFailureException` |
| `SQLDataException` | `DataIntegrityViolationException` |
| `SQLIntegrityConstraintViolationException` | SQL State 为 `23505`，或 `23000` 且错误码命中重复键集合（Oracle `1`、MySQL/MariaDB `1062`、SQL Server `2601`/`2627`、HANA `301`、Informix `-239`/`-268`）时 `DuplicateKeyException`；否则 `DataIntegrityViolationException` |
| `SQLInvalidAuthorizationSpecException` | `PermissionDeniedDataAccessException` |
| `SQLSyntaxErrorException` | SQL State 为 `42501` 且错误码不为 `-5501` 时 `PermissionDeniedDataAccessException`，否则 `BadSqlGrammarException` |
| `SQLFeatureNotSupportedException` | `InvalidDataAccessApiUsageException` |
| `SQLRecoverableException` | `RecoverableDataAccessException` |

`SQLStateSQLExceptionTranslator` 按 SQL State 前两位分类：

| SQL State 类 | 翻译结果 |
| :-- | :-- |
| `07`、`21`、`2A`、`37`、`42`、`65` | 通常 `BadSqlGrammarException`；`42501` 且错误码不为 `-5501` 时 `PermissionDeniedDataAccessException` |
| `01`、`02`、`22`、`23`、`27`、`44` | 通常 `DataIntegrityViolationException`；`23505` 或 `23000` + 重复键错误码时 `DuplicateKeyException` |
| `40`、`61` | `40001` 时 `CannotAcquireLockException`，其余 `PessimisticLockingFailureException` |
| `08`、`53`、`54`、`57`、`58` | `57014` 时 `QueryTimeoutException`，其余 `DataAccessResourceFailureException` |
| `JW`、`JZ`、`S1` | `TransientDataAccessResourceException` |
| `28` | `PermissionDeniedDataAccessException` |
| 异常类名包含 `Timeout` | `QueryTimeoutException`（兼容 MySQL 不抛 `SQLTimeoutException` 的情况） |

两个补充细节：

- **批量异常会解包**：`SQLExceptionSubclassTranslator` 与 `SQLStateSQLExceptionTranslator` 遇到 `BatchUpdateException` 时，会先看 `getNextException()`，取其中更具体的 `SQLException` 再翻译；6.2.12 起 subclass 翻译器也加入了这个逻辑，避免批量失败被笼统归为“未知”。
- **`SQLErrorCodeSQLExceptionTranslator` 的优先级**：`doTranslate` 先看 XML 中为当前数据库配置的自定义 `SQLExceptionTranslator`，再按数据库错误码表匹配，最后 fallback 到 `SQLExceptionSubclassTranslator`；错误码表可以按数据库产品名从 `sql-error-codes.xml` 加载，也可以自定义。它适合数据库错误码与 Spring 异常映射不准确的场景，但需要维护映射文件。

### DataAccessException Hierarchy

`DataAccessException` 是 `NestedRuntimeException` 的子类，所有 Spring 数据访问异常都是运行时异常。主干分为：

- `NonTransientDataAccessException`：重试通常没有意义，例如 `BadSqlGrammarException`、`DataIntegrityViolationException`、`PermissionDeniedDataAccessException`、`InvalidDataAccessApiUsageException`、`DataRetrievalFailureException`；
- `TransientDataAccessException`：可能重试成功，例如 `ConcurrencyFailureException`、`QueryTimeoutException`、`TransientDataAccessResourceException`；
- `RecoverableDataAccessException`：驱动认为可恢复，但未必是瞬时故障，需要结合业务判断；
- `UncategorizedDataAccessException`：翻译器无法归类时兜底，例如 `UncategorizedSQLException`、`SQLWarningException`。

常见的具体继承关系：

- `DuplicateKeyException` → `DataIntegrityViolationException` → `NonTransientDataAccessException`
- `EmptyResultDataAccessException` → `IncorrectResultSizeDataAccessException` → `DataRetrievalFailureException` → `NonTransientDataAccessException`
- `BadSqlGrammarException` → `InvalidDataAccessResourceUsageException` → `NonTransientDataAccessException`
- `CannotAcquireLockException` / `CannotSerializeTransactionException` / `DeadlockLoserDataAccessException` → `PessimisticLockingFailureException` → `ConcurrencyFailureException` → `TransientDataAccessException`
- `OptimisticLockingFailureException` → `ConcurrencyFailureException`
- `CannotGetJdbcConnectionException` → `DataAccessResourceFailureException` → `NonTransientDataAccessResourceException` → `NonTransientDataAccessException`
- `JdbcUpdateAffectedIncorrectNumberOfRowsException` → `IncorrectUpdateSemanticsDataAccessException` → `InvalidDataAccessResourceUsageException`

这个层次结构决定了重试与补偿策略：`TransientDataAccessException` 才适合配合 `RetryTemplate` / `@Retryable` 做有限重试；`DuplicateKeyException` 通常应转成业务冲突或幂等成功，而不是重试；`BadSqlGrammarException` 应该直接暴露为开发期错误。

### Custom Translator

自定义翻译器有三种粒度：

1. 实现 `SQLExceptionTranslator`，通过 `setExceptionTranslator` 替换整个翻译器；
2. 子类化 `SQLErrorCodeSQLExceptionTranslator` 并覆盖 `doTranslate`，先处理特殊错误码，再调用 `super.doTranslate`；
3. 用 `setCustomTranslator` 给现有翻译器加一个“前置钩子”，返回 `null` 表示不处理，继续走默认链；这适合只补少数错误码而不想接管全部翻译逻辑。

## DataSource and Connection Proxies

<div style="text-align: center;">

![DataSource 代理链、连接延迟获取与 Boot 4 自动配置](img/jdbc-datasource-proxy.svg)

</div>

<p style="text-align: center;">图 3. DataSource 代理链与 Boot 4 装配：上半部是 TransactionAwareDataSourceProxy、LazyConnectionDataSourceProxy、路由/凭据适配器与连接池的推荐顺序，下半部是 Boot 4.2.1 中 DataSource、JdbcTemplate、JdbcClient 与事务管理器的自动配置关系。</p>

### DataSource Implementations

`spring-jdbc` 自带的 `DataSource` 分成三类，定位不要混淆：

| 实现 | 是否连接池 | 用途与边界 |
| :-- | :-- | :-- |
| `DriverManagerDataSource` | 否 | 每次 `getConnection()` 都新建连接，适合测试 / 独立脚本，不要用于生产 |
| `SimpleDriverDataSource` | 否 | 直接持有 `java.sql.Driver` 实例，绕过 `DriverManager` 的类加载器查找，适合 OSGi 或特殊类加载环境 |
| `SingleConnectionDataSource` | 否（单连接复用） | 始终返回同一个物理连接，测试事务、测试连接复用；关闭由使用方负责 |
| `EmbeddedDatabaseBuilder` | 内嵌库 | 创建 H2 / HSQL / Derby 内存库，可指定 `generateUniqueName`、初始化脚本、连接属性 |
| `LazyConnectionDataSourceProxy` | 代理 | 延迟到第一条 Statement 才真正取物理连接 |
| `TransactionAwareDataSourceProxy` | 代理 | 让直接使用原生 JDBC API 的代码参与 Spring 事务 |
| `AbstractRoutingDataSource` | 路由 | 按 `determineCurrentLookupKey()` 在多个目标数据源间选择 |
| `IsolationLevelDataSourceRouter` | 路由 | 按当前事务隔离级别选择目标数据源 |
| `ShardingKeyDataSourceAdapter` | 适配 | 通过 `ShardingKeyProvider` 为每次 `getConnection` 构造分片连接 |
| `UserCredentialsDataSourceAdapter` | 适配 | 按线程绑定的用户名/密码切换连接凭据 |

生产环境通常由连接池（Boot 默认 HikariCP）提供真正的 `DataSource`，上面这些代理/适配器按需叠在池子外面。

### LazyConnectionDataSourceProxy

`LazyConnectionDataSourceProxy` 解决的是“事务开启了，但事务里可能没有真正执行 SQL”的场景。默认的 `DataSourceTransactionManager` 在 `doBegin` 里就会调用 `dataSource.getConnection()`，如果连接池配置较小，大量“只开了事务但只做了缓存命中 / 只读拦截返回”的方法会白占连接。

加上 `LazyConnectionDataSourceProxy` 后：

- `getConnection()` 返回的是一个实现 `ConnectionProxy` 的 JDK 动态代理，不立即取物理连接；
- 代理把 `autoCommit`、`transactionIsolation`、`readOnly`、`catalog`、`schema`、`holdability`、`networkTimeout`、`clientInfo` 等设置先记录在代理字段里；
- 这些调用在物理连接创建前就返回，`commit()` / `rollback()` 在没有 Statement 时直接被忽略；
- 直到第一次创建 `Statement` / `PreparedStatement` / `CallableStatement`，`getTargetConnection` 才真正向目标 `DataSource` 取连接，并把之前记录的设置一次性应用到物理连接上；
- 取连接失败时，会把异常原样抛出；如果连接在超时后被关闭，6.2.6 起对 `rollback` 调用做了宽容处理，直接忽略而不是再报关闭异常。

6.1.2 起支持 `readOnlyDataSource`：事务标记为只读且配置了独立的只读数据源时，代理会从只读数据源取连接，并跳过 `setReadOnly(true)` / 重置，因为只读数据源本身已按只读配置；这适合读写分离场景下的只读事务路由。注意 `LazyConnectionDataSourceProxy` 返回的连接是代理，需要原生连接时用 `Connection.unwrap(...)`。

### TransactionAwareDataSourceProxy

普通 JDBC 代码（或者无法改成 `JdbcTemplate` 的遗留 DAO）直接调用 `dataSource.getConnection()` 时，不会自动加入 Spring 事务。`TransactionAwareDataSourceProxy` 把 `getConnection()` 和返回连接的 `close()` 都接到 `DataSourceUtils` 上：

- 在事务中，`getConnection()` 返回的是事务绑定的连接，`close()` 只减少引用计数，不真正关闭；
- 不在事务中时，行为退化为普通 `DataSource`；
- 返回的连接同样实现 `ConnectionProxy`，并且创建 Statement 时会套用事务剩余超时。

官方注释给出了两条关键约束：

1. **`DataSourceTransactionManager` 必须配置底层的真实 `DataSource`，不能配置这个代理**。否则事务管理器自己也会走 `getConnection()` 的代理逻辑，资源绑定 key 会混乱。
2. **`TransactionAwareDataSourceProxy` 必须是代理链的最外层**。如果同时使用 `LazyConnectionDataSourceProxy`，推荐顺序是：业务代码 → `TransactionAwareDataSourceProxy` → `LazyConnectionDataSourceProxy` → 目标连接池。这样业务代码看到的关闭语义由最外层负责，延迟取连接由内层负责。

### Routing and Adapter DataSources

`AbstractRoutingDataSource` 在 `afterPropertiesSet()` 时把 `targetDataSources` 的 value 解析成 `DataSource`（可以是实例，也可以是 JNDI 名称等，由 `DataSourceLookup` 解析），并单独解析 `defaultTargetDataSource`。每次 `getConnection()` 都调用 `determineCurrentLookupKey()`：

```java
Object lookupKey = determineCurrentLookupKey();
DataSource dataSource = this.resolvedDataSources.get(lookupKey);
if (dataSource == null && (this.lenientFallback || lookupKey == null)) {
    dataSource = this.resolvedDefaultDataSource;
}
if (dataSource == null) {
    throw new IllegalStateException("Cannot determine target DataSource for lookup key [" + lookupKey + "]");
}
return dataSource;
```

其中 `lenientFallback` 默认是 `true`：key 为空或查不到时都回退到默认数据源；设为 `false` 后，只有 key 为 `null` 时才回退，未知 key 直接抛异常。这个默认值适合“读多写少、某个节点未配置灰度数据源”的场景，但也容易把路由配置错误静默吞掉，生产上建议按需关闭宽松回退。

路由发生在**取连接时**，不是每条 SQL 执行时。如果当前线程已经在一个事务里，连接已在 `doBegin` 阶段获取并绑定，事务中途再改 `ThreadLocal` 里的路由 key 不会切换连接；需要在事务开始前决定路由 key，或把不同路由键的写入拆到独立事务里。

`IsolationLevelDataSourceRouter` 是 `AbstractRoutingDataSource` 的现成子类，按 `TransactionSynchronizationManager.getCurrentTransactionIsolationLevel()` 选择目标数据源，常见于 JTA 不支持事务级隔离级别、只能按 JNDI 数据源预置隔离级别的环境。`ShardingKeyDataSourceAdapter` 则在每次 `getConnection()` 时用 `ShardingKeyProvider` 构建分片键，通过 `DataSource.createConnectionBuilder()` 直接拿指定分片的连接；目标 `DataSource` 必须支持 `createConnectionBuilder`。

## Transaction Integration

### DataSourceTransactionManager Lifecycle

`DataSourceTransactionManager` 继承 `AbstractPlatformTransactionManager`，实现 `ResourceTransactionManager`。它的 `doGetTransaction` 会从 `TransactionSynchronizationManager.getResource(dataSource)` 读取当前线程是否已有 `ConnectionHolder`：

```java
DataSourceTransactionObject txObject = new DataSourceTransactionObject();
txObject.setSavepointAllowed(isNestedTransactionAllowed());
ConnectionHolder conHolder =
        (ConnectionHolder) TransactionSynchronizationManager.getResource(obtainDataSource());
txObject.setConnectionHolder(conHolder, false);
return txObject;
```

`doBegin` 的连接与事务设置顺序是：

1. 如果当前没有 `ConnectionHolder`，或已有 holder 但已 `synchronizedWithTransaction`（说明是嵌套/并行场景需要新连接），向 `DataSource` 取物理连接并包成 `ConnectionHolder`；
2. 调用 `DataSourceUtils.prepareConnectionForTransaction(con, isolationLevel, readOnly && !defaultReadOnly)`：数据源默认不是只读且事务 `readOnly=true` 时设 `Connection.setReadOnly(true)`；`isolationLevel` 不为 `DEFAULT` 时记录旧隔离级别并设置新级别；
3. 如果 `con.getAutoCommit()` 为 `true`，记录 `mustRestoreAutoCommit` 并调用 `setAutoCommit(false)`；如果连接池已配置好手动提交，则跳过这一步，避免昂贵的驱动调用；
4. 调用 `prepareTransactionalConnection(con, definition)`：默认只有在 `enforceReadOnly=true` 且事务 `readOnly=true` 时执行 `SET TRANSACTION READ ONLY`，这是比 `Connection.setReadOnly` 更强的数据库级只读约束；
5. 设置事务超时（如果定义了），把 `ConnectionHolder` 标记为 `transactionActive`，并绑定到当前线程的 `TransactionSynchronizationManager`。

提交 / 回滚直接调用 `con.commit()` / `con.rollback()`；`doCleanupAfterCompletion` 负责收尾：

- 解绑线程资源；
- 如果开始时改过 `autoCommit`，恢复 `setAutoCommit(true)`；
- 恢复隔离级别；如果开始时把连接设为只读且不是默认只读，恢复 `setReadOnly(false)`；
- 释放连接（或让连接池回收）；
- 清空 `ConnectionHolder`。

因此，`@Transactional(readOnly = true)` 在 JDBC 默认只是一个**提示**：Spring 会调用 `Connection.setReadOnly(true)`，但很多驱动/数据库并不阻止写操作。需要强制只读时，配置 `DataSourceTransactionManager.setEnforceReadOnly(true)`，让 Spring 在事务开始时执行 `SET TRANSACTION READ ONLY`；注意这依赖数据库支持该语法，且对 Oracle 等数据库还会带来事务级读一致性语义。

`DataSourceTransactionManager` 默认 `nestedTransactionAllowed=true`，`NESTED` 传播通过 JDBC `Savepoint` 实现：`JdbcTransactionObjectSupport.createSavepoint()` 调用 `ConnectionHolder.createSavepoint()`；如果驱动不支持保存点（`ConnectionHolder.supportsSavepoints()` 为 `false`），抛 `NestedTransactionNotSupportedException`。保存点回滚后 `rollbackToSavepoint` 还会重置 `rollbackOnly` 标记；释放保存点时对 Oracle 的 `SQLFeatureNotSupportedException` 和 HSQLDB/PostgreSQL/DB2 的“保存点已释放”错误码做了容错。

### JdbcTransactionManager and Boot 4

`JdbcTransactionManager` 是 `DataSourceTransactionManager` 的增强子类，新增的是**提交/回滚阶段的异常翻译**：

- 父类 `translateException(task, ex)` 把 commit/rollback 的 `SQLException` 包成 `TransactionSystemException`；
- `JdbcTransactionManager` 先尝试 `SQLExceptionTranslator.translate(task, null, ex)`，如果得到 `DataAccessException` 就返回它，否则才回退到父类的 `TransactionSystemException`；
- 典型收益：PostgreSQL 可串行化事务在 `commit()` 时才抛序列化冲突，`JdbcTransactionManager` 能把它翻译成 `ConcurrencyFailureException` 及其子类，调用方可以按并发冲突处理，而不是只看到一个笼统的事务系统异常。

Boot 4.2.1 的 `DataSourceTransactionManagerAutoConfiguration` 默认创建的就是 `JdbcTransactionManager`：

```java
boolean translateExceptions = environment.getProperty("spring.persistence.exceptiontranslation.enabled",
        Boolean.class, Boolean.TRUE);
return translateExceptions ? new JdbcTransactionManager(dataSource)
        : new DataSourceTransactionManager(dataSource);
```

所以：

- `spring.persistence.exceptiontranslation.enabled` 默认 `true`，Boot 自动配置的事务管理器是 `JdbcTransactionManager`；
- 设为 `false` 才退回普通 `DataSourceTransactionManager`；
- 只要容器里存在任意 `TransactionManager` Bean，自动配置整体退让（`@ConditionalOnMissingBean(TransactionManager.class)`）。

### Proxy Ordering and Multi-DataSource Boundaries

把代理与事务组合时，记住下面这张顺序表：

| 场景 | 推荐顺序 / 配置 | 原因 |
| :-- | :-- | :-- |
| 普通 JDBC 代码参与 Spring 事务 | `TransactionAwareDataSourceProxy` 在最外层，事务管理器用底层真实 `DataSource` | 代理只负责 `getConnection` / `close` 接入 `DataSourceUtils`，事务管理器不能看到代理 |
| 事务延迟取连接 + 普通 JDBC 代码 | 业务 → `TransactionAwareDataSourceProxy` → `LazyConnectionDataSourceProxy` → 连接池 | 最外层统一关闭语义，内层才延迟物理连接 |
| 读写分离 | `AbstractRoutingDataSource` 或 `LazyConnectionDataSourceProxy` + `readOnlyDataSource` | 路由键需在事务开始前确定；只读事务可走独立只读库 |
| 多数据源写操作 | 每个数据源一个 `DataSourceTransactionManager`，用 `@Transactional("txName")` 指定 | 单事务管理器只绑定一个 `DataSource` key；跨库一致性需要 JTA 或最终一致方案 |
| JPA + JDBC 混合 | 用 `JpaTransactionManager` 同时暴露 JDBC 连接，或让 JPA 与 `JdbcTemplate` 共用同一个 `DataSource` | 保证 `EntityManager` 与 JDBC 操作共享同一事务连接 |

`TransactionSynchronizationManager` 的资源 key 是 `DataSource` 实例，所以“同一个数据库、两个不同 `DataSource` 对象”在 Spring 看来就是两个独立资源，`@Transactional` 只会绑定其中一个；这也是多数据源场景下出现“部分 SQL 不回滚”的常见原因。需要跨库事务时，本文不展开 JTA / 分布式事务细节，见 [Transaction 的 Multi-DataSource](/docs/CS/Framework/Spring/Transaction.md?id=multi-datasource)。

## Boot 4 Auto-Configuration

### DataSource Auto-Configuration and JdbcConnectionDetails

Boot 4.2.1 的 `DataSourceAutoConfiguration` 在 classpath 有 `DataSource` 与 `EmbeddedDatabaseType`、且没有 `io.r2dbc.spi.ConnectionFactory` 时生效。它分成两个分支：

- **内嵌数据库分支**：没有用户 `DataSource` / `XADataSource` Bean，且 classpath 有 H2 / HSQL / Derby 等内嵌驱动时，由 `EmbeddedDataSourceConfiguration` 创建内嵌数据源；只有内嵌库可用且没有显式池配置时才会走这里。
- **池化数据源分支**：按 `spring.datasource.type` 和 classpath 依次尝试 Hikari、Tomcat JDBC、DBCP2、Oracle UCP、通用 `DataSourceBuilder` 创建；每个池配置都带 `@ConditionalOnMissingBean(DataSource.class)`，所以只要用户自己声明了 `DataSource`，自动配置就退让。`spring-boot-starter-jdbc` 传递引入 HikariCP 7.1.0，因此默认是 Hikari。

Boot 4 把“连接凭据从哪来”抽象成 `JdbcConnectionDetails`：`getJdbcUrl()`、`getUsername()`、`getPassword()`、`getDriverClassName()` 等。默认实现 `PropertiesJdbcConnectionDetails` 从 `spring.datasource.*` 读取；测试容器 / Docker Compose / 云服务可以注册自己的 `JdbcConnectionDetails` Bean 覆盖连接信息，而不必篡改 `DataSourceProperties`。这是 Boot 4 相对 Boot 3 的一个结构变化：连接信息与连接池类型解耦，`DataSourceBuilder` 根据 `JdbcConnectionDetails` 构建数据源。

常用的连接池配置仍然在：

- `spring.datasource.url` / `username` / `password` / `driver-class-name`；
- `spring.datasource.type` 显式指定池实现；
- `spring.datasource.hikari.*` 配置 Hikari 专有参数。

`LazyConnectionDataSourceConfiguration` 用属性 `spring.datasource.connection-fetch` 控制是否把自动配置的 `dataSource` Bean 包一层 `LazyConnectionDataSourceProxy`：默认 `eager`，设为 `lazy` 时通过 `BeanPostProcessor` 在初始化后替换为延迟代理，并在需要时把原始数据源注册到 JMX。这个开关就是给 Boot 用户准备的“无代码开启延迟取连接”。

### JdbcTemplate, NamedParameterJdbcTemplate and JdbcClient

Boot 4.2.1 的 `JdbcTemplateAutoConfiguration` 条件是：classpath 有 `DataSource` 与 `JdbcTemplate`，容器中存在唯一的 `DataSource` 候选。它导入两个配置类：

- `JdbcTemplateConfiguration`：在不存在 `JdbcOperations` Bean 时创建 `@Primary JdbcTemplate`，把 `spring.jdbc.template.*` 绑定到模板；
- `NamedParameterJdbcTemplateConfiguration`：在存在唯一 `JdbcTemplate` 且不存在 `NamedParameterJdbcOperations` Bean 时创建 `@Primary NamedParameterJdbcTemplate`。

`JdbcProperties` 的前缀是 `spring.jdbc`，模板设置位于 `spring.jdbc.template`：

| 属性 | 默认值 | 作用 |
| :-- | :-- | :-- |
| `ignore-warnings` | `true` | 是否忽略 `SQLWarning`；设为 `false` 时遇到 warning 抛 `SQLWarningException` |
| `fetch-size` | `-1` | 传给 `Statement.setFetchSize`；`-1` 表示用驱动默认 |
| `max-rows` | `-1` | 传给 `Statement.setMaxRows`；`-1` 表示用驱动默认 |
| `query-timeout` | 未设置 | 模板级查询超时（`Duration`，未写单位按秒）；事务超时会覆盖它 |
| `skip-results-processing` | `false` | 跳过 `CallableStatement` 的结果处理 |
| `skip-undeclared-results` | `false` | 跳过未声明的存储过程结果 |
| `results-map-case-insensitive` | `false` | 存储过程返回的 Map 是否忽略参数名大小写 |

`JdbcTemplateConfiguration` 还会注入 `ObjectProvider<SQLExceptionTranslator>`，如果容器里**恰好有一个** `SQLExceptionTranslator` Bean，就把它设到模板上；有多个时不注入，避免歧义。

`JdbcClientAutoConfiguration` 在 `JdbcTemplateAutoConfiguration` 之后处理：当存在唯一的 `NamedParameterJdbcTemplate`、且不存在 `JdbcClient` Bean 时，创建一个 `JdbcClient.create(namedParameterJdbcTemplate)`。因此注入 `JdbcClient` 即可使用，不需要手动声明；要自定义 `ConversionService` 或映射行为时，自己声明 `JdbcClient` Bean 即可覆盖自动配置。

### SQL Initialization and Embedded Database

Boot 的 SQL 初始化由 `spring.sql.init.*` 控制，`DataSourceInitializationAutoConfiguration` 在存在唯一 `DataSource` 且没有用户 `ApplicationScriptDatabaseInitializer` 时生效：

- 默认脚本位置是 `optional:classpath*:schema-${platform}.sql`、`optional:classpath*:schema.sql`，以及同样规则的 `data-${platform}.sql`、`data.sql`；`platform` 默认 `all`；`optional:` 前缀表示文件不存在不报错；
- `spring.sql.init.mode` 默认是 `EMBEDDED`，只有内嵌数据库才执行初始化；生产库要显式设为 `ALWAYS`，或者用 Flyway / Liquibase 接管（见 [Migration](/docs/CS/Framework/Spring/Migration.md)）；
- `separator` 默认 `;`，`continue-on-error` 默认 `false`，`encoding` 可选；
- 脚本由 `ResourceDatabasePopulator` / `ScriptUtils` 解析执行：默认跳过 `--` 行注释和 `/* ... */` 块注释，支持语句分隔符、引号与转义处理；`ScriptUtils` 把单条语句执行失败包装成 `ScriptStatementFailedException`，默认遇到错误就终止。

初始化与 Bean 创建的先后关系由 `DatabaseInitializationDependencyConfigurer` 处理：它注册 `DependsOnDatabaseInitializationPostProcessor`，扫描 `DatabaseInitializerDetector` 与 `DependsOnDatabaseInitializationDetector`，把依赖数据库初始化的 Bean 自动设为依赖初始化器 Bean，或者按 `@DependsOnDatabaseInitialization` 注解建立依赖。这样 `JdbcTemplate` / `JPA EntityManagerFactory` 不会在 `schema.sql` 执行完之前就去查表。自定义的、需要在表创建后才能使用的 Bean，可以加 `@DependsOnDatabaseInitialization`。

`EmbeddedDatabaseBuilder` 是纯 Framework 的内嵌库入口：`new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.H2).addScript("schema.sql").build()`；它返回的 `EmbeddedDatabase` 实现了 `DataSource`，并在 `shutdown()` 时关闭；`generateUniqueName(true)` 可以避免测试间数据库名冲突。Spring 7.1.1 也提供了 `EmbeddedDatabaseFactoryRuntimeHints`，为 AOT / native image 注册内嵌数据库驱动的反射提示。

## Higher-Level JDBC Helpers

### SimpleJdbcInsert and SimpleJdbcCall

`SimpleJdbcInsert` 在 `JdbcTemplate` 之上利用 `DatabaseMetaData` 读取表结构：配置 `withTableName`、`usingColumns`、`usingGeneratedKeyColumns` 后，`compile()` 会生成 `INSERT INTO ... VALUES (?, ...)` 的 SQL 与参数类型数组；第一次执行时自动编译，之后复用编译结果。`execute` 返回受影响行数，`executeAndReturnKey` / `executeAndReturnKeyHolder` 返回主键。注意它在编译时访问数据库元数据，启动期或首次执行时会依赖数据库连接和表已存在；表结构变化后需要重新创建/编译实例。`quoteIdentifiers=true` 时必须显式提供列名，否则源码直接抛 `InvalidDataAccessApiUsageException`。

`SimpleJdbcCall` 用同样的元数据机制解析存储过程/函数参数，支持 `IN` / `OUT` / `INOUT`、游标结果集、`withoutProcedureColumnMetaDataAccess` 跳过元数据读取。它适合存储过程参数较多、需要按名称绑定的场景；复杂存储过程或数据库特有类型仍建议直接用 `CallableStatement` + `CallableStatementCreator`。

### SqlUpdate, BatchSqlUpdate and MappingSqlQuery

`org.springframework.jdbc.object` 包是较老一代的“SQL 对象”抽象：`MappingSqlQuery` 把 SQL + `RowMapper` 封装成可执行对象，`SqlUpdate` 封装更新并可设置 `requiredRowsAffected` / `maxRowsAffected`，`BatchSqlUpdate` 累积参数后批量执行，`StoredProcedure` 封装带参数的存储过程调用。它们仍然建立在 `JdbcTemplate` 和 `DataSourceUtils` 之上，连接、事务、异常翻译行为与模板一致；新代码优先用 `JdbcClient` / `JdbcTemplate`，只有在需要“把一条 SQL 声明成可复用对象”或兼容老代码时才考虑它们。

### SqlRowSet

`queryForRowSet` 返回的 `SqlRowSet` 是对 `CachedRowSet` 的 Spring 封装：`SqlRowSetResultSetExtractor` 调用 `CachedRowSet.populate(rs)` 把当前结果集复制到内存，然后断开与数据库的连接。它的优点是调用方可以在连接归还后继续按游标读取；代价是结果集全量进内存、类型支持受 `CachedRowSet` 实现限制，而且它不是线程安全的。大结果集应使用 `queryForStream` 或 `RowCallbackHandler` 逐行消费，而不是 `queryForRowSet`。

## Changes in 7.x

- **`JdbcClient` 成为官方推荐的高层门面**：6.1 引入，7.1.1 已成为 `spring-jdbc` 文档和 Boot 自动配置的一等公民；`JdbcTemplate` 继续作为底层核心，二者不是替代关系。
- **默认异常翻译器**：6.0 起默认是 `SQLExceptionSubclassTranslator`，只有存在用户自定义 `sql-error-codes.xml` 时才默认使用 `SQLErrorCodeSQLExceptionTranslator`；6.2.12 起 subclass 翻译器会解包 `BatchUpdateException` 的 `getNextException()`。
- **`JdbcTemplate` 拷贝构造器**：7.0 新增 `JdbcTemplate(JdbcAccessor original)`，支撑 `JdbcClient` 按语句覆盖设置而不污染共享模板。
- **批量分块重载弃用**：7.1 起 `batchUpdate(String, Collection<T>, int, ParameterizedPreparedStatementSetter<T>)` 标记 `@Deprecated`，改为一次性整批执行；旧分块路径失败时的部分成功信息通过 `AggregatedBatchUpdateException` 暴露。
- **`SqlLobValue` 被替代**：6.1.4 起 `SqlBinaryValue` / `SqlCharacterValue` 能处理 BLOB/CLOB 与 `LONGVARBINARY` / `LONGVARCHAR`，`SqlLobValue` 只在自定义 `LobHandler` 时保留。
- **Boot 4 的 `JdbcConnectionDetails` 与 `spring.persistence.exceptiontranslation.enabled`**：连接凭据与连接池解耦；Boot 自动配置默认创建 `JdbcTransactionManager` 而非普通 `DataSourceTransactionManager`，让提交阶段的并发冲突也能翻译成 `DataAccessException`。
- **`JdbcClient` 的位置参数限制**：位置参数不接受 `Iterable`，集合展开只支持命名参数；这一点和 `NamedParameterJdbcTemplate` 的 `:ids` 行为不同。

## Common Pitfalls

1. **以为 `JdbcTemplate` 自己会开事务**：`JdbcTemplate` 只负责拿连接/释放连接；没有 `@Transactional` 时每条 SQL 各自提交。把多条更新放在一个方法里但忘了事务注解，失败时前面已提交的不会回滚。
2. **在事务里捕获 `SQLException` 后继续执行**：异常被吞掉后事务不会自动回滚（除非异常穿透代理或手动 `setRollbackOnly()`）；`JdbcTemplate` 把 `SQLException` 翻译成 `DataAccessException` 后仍需让异常穿过事务边界，或显式标记回滚。
3. **把 `DataSource` 代理交给事务管理器**：`TransactionAwareDataSourceProxy` 的官方约束是事务管理器使用底层真实 `DataSource`；配反了会出现连接绑定 key 不一致、事务看似开启但 JDBC 代码没加入事务。
4. **`LazyConnectionDataSourceProxy` 与 `TransactionAwareDataSourceProxy` 顺序反了**：`TransactionAwareDataSourceProxy` 必须在最外层；反过来时普通 JDBC 代码的 `close()` 可能直接落到延迟代理上，事务参与语义不完整。
5. **`queryForObject` 返回 `null` 就直接拆箱，或把 `JdbcClient.single()` 当成可空 API**：行存在但列为 SQL NULL 时，`queryForObject(sql, Long.class)` 返回 `null` 而不是抛异常；用基本类型接收会 NPE。`JdbcClient.single()` / `singleValue()` 则相反，单条结果为 `null` 时会抛 `TypeMismatchDataAccessException`；需要“允许空值”时用 `optional()` / `optionalValue()`，需要“必须非空”时再配合 `Objects.requireNonNull`。
6. **用 `maxRows=1` 充当唯一性校验**：`maxRows` 限制驱动返回行数，不会让 `queryForObject` 感知到多行；要检测多行，使用 `queryForObject` 且不要设置 `maxRows=1`，或直接在 SQL 里用 `COUNT` / 唯一索引保证。
7. **`queryForStream` 忘记关闭**：流未关闭时 `ResultSet`、`Statement`、`Connection` 都不会归还；用 `try (Stream<T> stream = ...)` 包住，并确保终止操作在 try 块内完成。
8. **自定义 `RowMapper` 持有可变状态**：`RowMapper` 通常被复用；把当前行数据写到实例字段会在并发查询间串数据，映射逻辑应只依赖方法参数并在局部变量中完成。
9. **`GeneratedKeyHolder.getKey()` 用在批量插入**：批量插入返回多行 key 时 `getKey()` 会抛 `InvalidDataAccessApiUsageException`；批量场景用 `getKeyList()`，并且不要假设不同驱动的列名/大小写一致。
10. **对命名参数和 `?` 混用抱有侥幸**：`NamedParameterJdbcTemplate` 明确禁止混用；动态 SQL 拼接时尤其容易在某个分支里混入 `?`，启动时不会报错，运行时才抛 `InvalidDataAccessApiUsageException`。
11. **`IN (:ids)` 传空集合**：展开后变成 `IN ()`，多数数据库报语法错误；需要单独处理空集合分支，或使用 `SqlArrayValue` 绑定数据库数组（前提是数据库支持数组类型）。
12. **把 LOB 大对象直接传给 `JdbcTemplate`**：`byte[]` / `String` 会被驱动按普通参数处理，大对象可能走 `setBytes` / `setString` 造成内存复制或长度限制；需要流式 BLOB/CLOB 时用 `SqlBinaryValue` / `SqlCharacterValue` 或自定义 `LobHandler`。
13. **`@Transactional(readOnly = true)` 当成写保护**：默认只是调用 `Connection.setReadOnly(true)` 的提示，很多数据库仍允许写入；要强制只读，配置 `setEnforceReadOnly(true)` 或使用只读数据源/只读账号。
14. **多个 `DataSource` 共用一个事务管理器**：`TransactionSynchronizationManager` 以 `DataSource` 实例为 key；两个数据源需要各自的事务管理器，并用 `@Transactional("beanName")` 指定，否则只有一个数据源的连接会进入事务。
15. **在 `BeanPostProcessor` 或 `@PostConstruct` 里用 `JdbcTemplate` 查库**：此时数据库初始化脚本可能还没执行，或数据源还没就绪；依赖初始化顺序的 Bean 要标注 `@DependsOnDatabaseInitialization` 或改为 `ApplicationRunner`。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)
- [Data](/docs/CS/Framework/Spring/Data.md)
- [JPA](/docs/CS/Framework/Spring/JPA.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Migration](/docs/CS/Framework/Spring/Migration.md)

## References

1. [Spring Framework Reference - Data Access with JDBC](https://docs.spring.io/spring-framework/reference/data-access/jdbc.html)
2. [Spring Boot Reference - Data](https://docs.spring.io/spring-boot/reference/data/index.html)
3. [Spring Boot Reference - SQL Databases](https://docs.spring.io/spring-boot/reference/data/sql.html)
4. [Spring Framework API - JdbcTemplate](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/core/JdbcTemplate.html)