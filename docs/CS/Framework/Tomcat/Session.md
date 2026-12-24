## Introduction

`HttpSession` 是 Servlet 规范里唯一由**容器**（而不是应用）持有的服务端状态：应用只拿到一个 ID 与一个 Map，谁创建、谁过期、谁在停机时把它写盘、谁在集群里复制，全在容器侧。所以「session 丢了」「session 打满内存」「改了 cookie 属性没生效」这些问题，基本都要落到 Tomcat 的 `Manager` 上才解释得清。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

本文覆盖 session 的创建与 ID 下发、`Manager` 的层次、过期与持久化的真实节奏、以及 cookie 属性由谁决定。事实基于 **Tomcat 11.0.26**。

## Creation and ID

`request.getSession()` 第一次被调用时，`Request` 走到 `Context` 的 `Manager`，由它创建 `StandardSession` 并登记；同一个请求内再取返回同一实例。ID 由 `SessionIdGenerator` 用 `SecureRandom` 生成——这也解释了为什么熵源会拖慢启动：JVM 卡在 `/dev/random` 上时，第一个 session 的创建会跟着卡住。

ID 的形状值得记住：`sessionIdLength` 默认 **16 字节**，渲染成 **32 位大写十六进制**，集群里再追加 `.jvmRoute` 后缀（`util/StandardSessionIdGenerator.java`）。所以日志里看到 `1A2B3C4D....node1` 这种串，点号后面那段是节点标识而不是 session 内容。熵源本身来自一个 `SecureRandom` 池（`util/SessionIdGeneratorBase.java`），池空时才新建实例，新建时优先走 `SHA1PRNG`；`secureRandomClass` / `secureRandomAlgorithm` / `secureRandomProvider` 三个参数可以把它换掉，容器化环境里熵不足时就是在这里调。`sessionIdLength` 小于 2 时只打一条 WARN 并保留原值，不会生效。

ID 的下发有两条路：默认走 `Set-Cookie: JSESSIONID=...`；另一条是 URL 重写（`;jsessionid=...`），但**只有应用显式调用 `response.encodeURL()` / `encodeRedirectURL()` 时才会出现**，不是容器自己偷偷加的。这条路径是「URL 里带 jsessionid 会泄露 session」的来源，不确定有没有被用到时，按「日志里 grep `jsessionid`」验证最快。

## Where getSession() Decides

`getSession()` 不是一层转发，它是 `Request.doGetSession(create)` 里一条**固定顺序的短路链**（`connector/Request.java`）：

1. 没有 `Context` → 直接 `null`（还没进容器就取 session 是不可能的）
2. 本请求已挂过 session 但已失效 → 丢弃，继续往下
3. 本请求已有有效 session → 直接返回，**不查 Manager**
4. 有 `requestedSessionId` → `manager.findSession(id)`，命中且有效则 `access()` 并 `setNew(false)`
5. 以上都没命中：`create` 为 false 就返回 `null`，否则新建

第 5 步里有一条容易撞上的硬约束：如果启用了 cookie 跟踪**且响应已经 committed**，新建 session 直接抛 `IllegalStateException`（`coyoteRequest.sessionCreateCommitted`）。表现是「先 `flush()` 再 `getSession()`」的接口在压力下偶发 500——因为是否已 committed 取决于缓冲区大小和前面的输出量。

还有一条隐藏规则：`sessionCookiePath` 被改成 `/` 时，Tomcat 会**复用客户端送来的 JSESSIONID**（`doGetSession` 里对根路径 cookie 的分支）。这在同域多应用共用一个 cookie 名时能省一次 Set-Cookie，但同时也让客户端可以自己选定 id——session fixation 的防线因此变薄，这也是下面把 `sessionCookiePath` 配小列为 Pitfall 的原因。

## Where the State Lives

应用拿到的 `HttpSession` 不是 `StandardSession` 本身，而是一层 `StandardSessionFacade`：两者实现同一个接口，facade 只是把调用转发给内部的 `StandardSession`，同时挡住 `instanceof StandardSession` 这种往容器实现里的强转。所以「注入一个 mock session」在 Tomcat 上总能成，而「把 session 强转成 Tomcat 的类」在跨容器代码里必然炸。

`StandardSession` 里放属性的是一张并发 Map（`ConcurrentHashMap`），这是「多线程同时 `setAttribute` 不会损坏结构」的来源——但**它保证的只是 Map 本身**，存进去的对象是不是线程安全，容器不管。

时间戳有两个，语义不同：

- `thisAccessedTime`：当前这次请求的时间，每次 `access()` 刷新
- `lastAccessedTime`：上一次请求的时间（`access()` 里先把 `thisAccessedTime` 挪过来，再写入当前时间）

`access()` 由 `Request` 在请求回收时触发一次，不是每次 `getAttribute` 都刷新；`accessCount` 统计的是访问次数，MBean 上的 `sessionMaxAliveTime` 之类统计都建立在这两个时间戳上。并发请求打到同一个 session 时，这两个值会互相追赶，所以拿它们做「用户最后活跃时间」的精确判断并不可靠。

## Manager Hierarchy

`Manager` 是一个接口，实现分三族，选哪一族决定了「session 存在哪、怎么容错」：

| 实现 | 位置 | 适用 |
| :-- | :-- | :-- |
| `StandardManager` | 默认，纯内存 + 停机落盘 | 单机；重启后 session 是否还在取决于 `pathname` |
| `PersistentManager` + `Store` | 内存 + 换出到 `FileStore` / `DataSourceStore` | 需要限制内存占用或跨重启保留 |
| `DeltaManager` / `BackupManager` | `ClusterManager`，走 tribes 复制 | 多节点会话复制，见 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md) |

三族共享 `ManagerBase` 的过期逻辑与统计（`activeSessions`、`sessionCounter`、`expiredSessions`），差异在「session 实例的生命周期挂在哪」。

<div style="text-align: center;">

![session 的一生](./img/session-lifecycle.svg)

</div>

<p style="text-align: center;">图 1. 一个 session 的一生：上面一行是创建、访问、空闲三条主干，左下是过期扫描的节流关系（虚线表示「扫描发现超时」才进入 expire()），右下是停机落盘的旁路。</p>

## Expiry

`maxInactiveInterval` 默认 **1800 秒**（`web.xml` 的 `<session-config>` 可以覆盖；`ManagerBase` 建 session 时按 `context.getSessionTimeout() * 60` 换算，也就是 Context 的 `sessionTimeout` 属性以**分钟**计）。关键点是**过期不是每个请求检查一遍**，而是两级节流：

```java
// org/apache/catalina/session/ManagerBase.java
@Override
public void backgroundProcess() {
    count = (count + 1) % processExpiresFrequency;
    if (count == 0) {
        processExpires();
    }
}

public void processExpires() {
    long timeNow = System.currentTimeMillis();
    Session[] sessions = findSessions();
    int expireHere = 0;
    for (Session session : sessions) {
        if (session != null && !session.isValid()) {
            expireHere++;
        }
    }
    ...
}
```

`backgroundProcess()` 并不是每次都扫，而是每 `processExpiresFrequency` 次才真正跑一轮 `processExpires()`；而 `backgroundProcess()` 自己由容器后台线程按 `backgroundProcessorDelay`（默认 10 秒）驱动。两级相乘，默认节奏是**约 60 秒扫一遍**，一轮里对每个 session 调 `isValid()` 判定是否超时。所以：

- 实际过期时刻会比 `maxInactiveInterval` 晚一点，最多晚一个扫描周期——写「30 分钟准点踢人」的验收用例会因此失败
- `backgroundProcess()` 自身的驱动者是容器的后台线程，它被卡住则过期整体停摆（线程侧的细节见 [threads](/docs/CS/Framework/Tomcat/threads.md)）
- 每次扫描是 `findSessions()` 全量遍历，session 数量上十万时这一步本身要考虑代价
- 反代或客户端仍持有旧 `JSESSIONID` 时，`getSession(false)` 返回 `null`、`getSession()` 新建一个，表现为「偶发掉登录」

## Persistence

持久化有三条完全不同的路线，混用会得到「看起来配了却不管用」的结果：

<div style="text-align: center;">

![session 持久化的三条路线](./img/session-persistence.svg)

</div>

<p style="text-align: center;">图 2. 左边是 StandardManager 的停机快照（一次写、一次读、读完即删），右边是 PersistentManager 的换出/换入（按空闲、按容量、按备份三个触发器各自独立），下边是 Store 家族。</p>

### Shutdown Snapshot

`StandardManager` 的 `pathname` 指向快照文件，路径相对该 Context 的 `work` 目录。这里有一个必须说清的双重事实：**类的默认值是 `null`（不做持久化）；而发行版 `conf/context.xml` 里那段 `<Manager pathname="SESSIONS.ser" />` 是注释掉的**，注释原文就是 `Uncomment this to enable session persistence across Tomcat restarts`。所以开箱即用的 Tomcat 重启后 session 全丢，要保留必须自己把这段取消注释——这是线上排查的第一嫌疑。

`unload()` 的写法和它的后果同样重要：

```java
// java/org/apache/catalina/session/StandardManager.java
try (FileOutputStream fos = new FileOutputStream(file.getAbsolutePath());
        BufferedOutputStream bos = new BufferedOutputStream(fos);
        ObjectOutputStream oos = new ObjectOutputStream(bos)) {
    synchronized (sessions) {
        oos.writeObject(Integer.valueOf(sessions.size()));
        for (Session s : sessions.values()) {
            StandardSession session = (StandardSession) s;
            list.add(session);
            session.passivate();
            session.writeObjectData(oos);
        }
    }
}
```

写完之后，**刚写进文件的那些 session 会被逐个 `expire(false)` 并 `recycle()`**——内存副本不保留，因为「已经落盘的 session 继续留在内存里」会在启动时产生两份状态。`passivate()` / `activate()` 这组回调也在这里触发：监听到 `HttpSessionActivationListener` 的对象可以据此释放/恢复非序列化资源。

读回侧的三个细节：

```java
// java/org/apache/catalina/session/StandardManager.java
try (ObjectInputStream ois = new CustomObjectInputStream(bis, classLoader, logger,
        getSessionAttributeValueClassNamePattern(), getWarnOnSessionAttributeFilterFailure())) {
```

- 反序列化用的是 `CustomObjectInputStream`，**绑定 webapp 的类加载器**，所以热部署后类换了一茬也能读回；同时受 `sessionAttributeValueClassNamePattern` / `warnOnSessionAttributeFilterFailure` 约束——这是 11 对反序列化面的收紧，别把这两个参数当成可选项。
- **读完即删**。`load()` 在 `finally` 里无条件 `file.delete()`，注释写明「重试没有意义」。于是「文件还在但 session 没回来」几乎只可能是读的时候抛了异常，去日志里找 `standardManager.managerLoad`。
- 反序列化进来的 session 会先 `isValidInternal()` 检查，已过期的会被 `expire()` 掉——所以停机很久再启动，session 不会「复活」成永不超时的老状态。

attribute 必须可序列化这一点没有例外：写的时候遇到不可序列化对象，`unload()` 抛 `IOException`、整次落盘失败，结果是**这一次重启的所有 session 都丢**，而不是只丢一条。这是它和「换出一部分」的本质差别——快照是全有全无的。

### Swap-Out with a Store

`PersistentManager` 不写快照，而是把 session 按需写进 `Store`、再从内存里移除，用一个 `Store` 换内存。它有三个互不干扰的触发器，默认值都是 `-1`（关闭）：

| 触发器 | 参数 | 默认 | 触发条件 |
| :-- | :-- | :-- | :-- |
| 空闲换出 | `maxIdleSwap` | `-1` | 空闲 ≥ `maxIdleSwap` 且 ≥ `minIdleSwap` |
| 容量换出 | `maxActiveSessions` + `minIdleSwap` | `-1` | 活跃数超过 `maxActiveSessions * 0.9`，按最后访问时间从旧到新换出 |
| 空闲备份 | `maxIdleBackup` | `-1` | 空闲 ≥ `maxIdleBackup`，写 Store 但**保留内存副本** |

容量换出的实现值得看一眼，因为它决定了「被换出的是谁」：

```java
// java/org/apache/catalina/session/PersistentManagerBase.java
int limit = (int) (getMaxActiveSessions() * 0.9);
if (limit >= sessions.length) {
    return;
}
int toswap = sessions.length - limit;
Arrays.sort(sessions, SessionComparators.comparingLongSnapshot(Session::getLastAccessedTimeInternal));
```

三个可操作的结论：**换出目标水位是 90% 而不是 100%**（避免每次扫描都刚好踩线）；**按最后访问时间升序**，最久没动的先走；**正在被访问的 session 不会被换出**（`accessCount` 大于 0 直接跳过），所以不会出现「请求打到一半 session 被搬走」。

`swapOut()` 的顺序是 `passivate()` → `store.save()` → 从内存移除 → `recycle()`，写库失败会抛 `IOException` 并记录 `persistentManager.serializeError`。换入侧则相反，并且**只在 `findSession` 真的需要时才读 Store**：

```java
// java/org/apache/catalina/session/PersistentManagerBase.java
session = loadSessionFromStore(id);
if (session != null) {
    if (!session.isValid()) {
        log.error(sm.getString("persistentManager.swapInInvalid", id));
        session.expire();
        removeSession(id);
        session = null;
    }
}
```

换入时先判有效：**已经过期的 session 不会被复活**，而是直接从 Store 里删掉。另一处容易误判的点是启动行为——`PersistentManagerBase.startInternal()` 并不调用 `load()`（`load()` 的注释明确写着默认不被调用），启动后内存是空的；`getSessions()` 会把 `store.keys()` 合并进来，所以「有多少 session」这件事仍然准，只是它们还躺在 Store 里。

### Choosing a Store

`Store` 家族都在 `catalina/session/` 下，共享 `StoreBase` 的键集与过期扫描：

| Store | 落点 | 关键参数 | 适用 |
| :-- | :-- | :-- | :-- |
| `FileStore` | 目录里的一个文件一个 session | `directory`（默认 `.`，相对 `work` 目录） | 单机、想限制堆内存 |
| `DataSourceStore` | 数据库表，session 序列化进 `LONGVARBINARY` 列 | `dataSourceName`（JNDI 名）+ 七个列名参数 | 单机、需要跨进程重启保留 |

`DataSourceStore` 的配置模型值得单独提醒：它**不自带 JDBC 连接信息**，只收一个 `dataSourceName`，从 JNDI 取 `DataSource`（`javax.naming` + `javax.sql.DataSource`），连接池与驱动交给 `<Resource>` 定义。所以「配了 Store 却连不上库」通常是 JNDI 名对不上，或者 `Resource` 的 `auth` / `type` 写错，而不是 SQL 问题。列名参数（`sessionTable` / `sessionIdCol` / `sessionDataCol` / `sessionValidCol` / `sessionMaxInactiveCol` / `sessionLastAccessedCol` / `sessionAppCol`）必须与建表语句一致，`sessionAppCol` 在多应用共库时用来区分应用。

最后一条边界必须划清：**`Store` 不是集群共享会话**。多个节点指向同一个库时，各自把 session 写进同一行，谁后写谁覆盖，`lastAccessedTime` 也会互相踩；要共享就上 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md) 的 `DeltaManager` / `BackupManager`，`Store` 只解决「单节点的内存与重启」。

## ID Change and Fixation

「登录前后换一个 session id」是防 session fixation 的标准动作，Tomcat 侧有两层：

- **框架自动做**：`FormAuthenticator` 在认证成功后调用 `request.changeSessionId()`，所以表单登录不用自己写
- **应用自己做**：Servlet 3.1 起 `HttpServletRequest.changeSessionId()` 是规范方法，自定义登录逻辑里要显式调它

`changeSessionId()` 换的是 id 与 cookie，`StandardSession` 的属性和 `creationTime` 都保留——这正是它和「旧 session 失效 + 新建一个」的区别，后者会把用户刚填的状态一起丢掉。集群下换 id 还要广播一次 `EVT_CHANGE_SESSION_ID`（见 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md)），否则其他节点还拿着旧 id。

## Monitoring

`Manager` 在 JMX 上注册为 `Catalina:type=Manager,context=<path>,host=<host>`，常用的属性：

| 属性 | 含义 | 怎么读 |
| :-- | :-- | :-- |
| `activeSessions` | 当前登记的 session 数 | 含尚未被扫描到的过期项，不等于在线人数 |
| `sessionCounter` | 累计创建过的 session 数 | 与 `activeSessions` 的比值约等于「用户回访率」 |
| `expiredSessions` | 累计过期数 | 长期为 0 通常是扫描没跑或超时配得太长 |
| `sessionMaxAliveTime` | 历史最长存活秒数 | 判断 `maxInactiveInterval` 是否配得过长 |
| `processingTime` | 累计过期扫描耗时 | 上量后能看出 `findSessions()` 的代价 |

## Cookie Attributes

`JSESSIONID` 的 `HttpOnly` / `Secure` / `SameSite` 不是 Session 代码硬编码的，而是由 Context 的 `CookieProcessor` 与 `useHttpOnly` 决定：

- `useHttpOnly` 默认 `true`，即默认就挡住 JS 读取
- `Secure` 取决于请求是否走 TLS（或显式配置），在 TLS 终结于反代时必须让 Tomcat 知道这是 https，否则 cookie 不带 `Secure`
- `SameSite` 由 `CookieProcessor` 的 `sameSiteCookies` 控制，默认不设置；跨站场景（前后端不同域）漏配它，表现是「登录接口 200 但后续请求 401」

## Common Pitfalls

- **热部署会清空 session**：`autoDeploy` 销毁整个 `Context`，`Manager` 跟着销毁；只有 `reloadable=true` 的热加载（新建 `WebappClassLoader` 而 Context 不销毁）才保留 session
- **session 里放大对象**：`Manager` 只负责持有引用，不负责压缩；复制族还会把它序列化后广播，直接把网络与 GC 拖下水
- **`StandardManager` 不清理 attribute**：应用 `removeAttribute` 之外没有任何「自动瘦身」，长期存活的 session 会持续持有引用链，进而钉住 classloader（见 [memory](/docs/CS/Framework/Tomcat/memory.md)）
- **`activeSessions` 不等于在线用户数**：它包含所有未过期的 session，包括过期扫描还没跑到的那些
- **`maxActiveSessions` 默认 `-1`（不限）**：一旦设成正数，触顶后 `createSession` 直接抛 `TooManyActiveSessionsException`（`IllegalStateException` 的子类），表现是「随机一部分用户登录失败」，日志里只有一句 `createSession: Too many active sessions`
- **响应已 committed 后再 `getSession()` 会抛异常**：cookie 跟踪下 `doGetSession` 直接抛 `IllegalStateException`；先 `flush()` 后取 session 的写法在缓冲区小的响应上必炸
- **把容器对象塞进 session**：`HttpServletRequest`、`ServletContext` 这类引用既不可序列化、也会把容器内部结构钉住；持久化族直接丢弃整条 session，复制族在序列化处报错
- **用共享文件系统放 `pathname`**：`SESSIONS.ser` 是「单机重启快照」，不是共享存储；多节点指向同一文件会互相覆盖，且写入不是原子的
- **`sessionCookiePath` 配小**：默认是 Context path，改写成 `/` 会在同域多应用间共享 cookie，多个应用各有一套 session 时表现为「互相踢下线」；根路径下 Tomcat 还会复用客户端送来的 ID

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Container](/docs/CS/Framework/Tomcat/Container.md)
- [Security](/docs/CS/Framework/Tomcat/Security.md)

## References

- [Jakarta Servlet 6.1 Specification](https://jakarta.ee/specifications/servlet/6.1/)
- [The Manager Component](https://tomcat.apache.org/tomcat-11.0-doc/config/manager.html)
- [Apache Tomcat 11.0.26 源码](https://github.com/apache/tomcat/tree/11.0.26)
