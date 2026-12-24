## Introduction

`java.lang.Process` 与 `java.lang.ProcessBuilder` 是 JDK 启动和控制**本地操作系统进程**的入口（`Runtime.exec` 是 JDK 1.0 的老接口，内部仍委托给 `ProcessBuilder`，新代码不要用）。JDK 9 引入的 `ProcessHandle`（[JEP 102](https://openjdk.org/jeps/102)）补齐了另一侧能力：按 PID 查询**任意进程**（不只是自己启动的）的父子关系、命令行、启动时间、CPU 消耗，并在进程退出时收到 `CompletableFuture` 通知。

这组 API 的复杂度不在方法数量，而在**操作系统边界**：Unix 上启动进程默认走 `posix_spawn` + `lib/jspawnhelper`，每个子进程有 stdin/stdout/stderr 三条管道；父进程不读输出、不写输入时，管道缓冲区满会让子进程阻塞甚至死锁。本页以 **JDK 25 LTS** 为准，讲清 API 语义、Unix 启动/回收实现与常见坑。

<div style="text-align: center;">

![Process API：ProcessBuilder、进程启动与 ProcessHandle 回收](./img/process-api-sketch.svg)

</div>

<p style="text-align: center;">
图 1. Process API：ProcessBuilder 生成 Unix 子进程（posix_spawn + jspawnhelper）、三条管道与重定向，ProcessHandle 侧由 reaper 线程池完成退出通知。
</p>

## ProcessBuilder and Process

### Building and Starting

`ProcessBuilder` 是可复用的「进程描述」：命令、参数列表、工作目录、环境变量与重定向规则在 `start()` 之前配置好；每次 `start()` 都会启动一个新进程并返回 `Process`。

```java
ProcessBuilder pb = new ProcessBuilder("git", "rev-parse", "--short", "HEAD");
pb.directory(new File("/path/to/repo"));
pb.redirectErrorStream(true);                       // stderr 合并到 stdout，避免双管道死锁

Process p = pb.start();
try (BufferedReader reader = p.inputReader()) {     // JDK 17+
    String line = reader.readLine();
}
int exit = p.waitFor();
```

关键 API：

| 方法 | 语义 |
| :-- | :-- |
| `new ProcessBuilder(String...)` / `(List<String>)` | 第一个元素是可执行文件，后续是 `argv`；**不经过 shell** |
| `command(...)` | 替换命令与参数 |
| `environment()` | 返回该 Builder 独立的环境变量 `Map`（初始为当前进程环境副本）；修改只在 `start()` 前生效 |
| `directory(File)` | 子进程工作目录；`null` 表示继承当前目录 |
| `redirectInput/Output/Error(...)` | 重定向到文件、管道、`INHERIT` 或 `DISCARD` |
| `redirectErrorStream(boolean)` | 把 stderr 合并进 stdout 流 |
| `inheritIO()` | 三条标准流都继承父进程（终端交互场景） |
| `start()` | 启动并返回 `Process`；失败抛 `IOException` |
| `startPipeline(List<ProcessBuilder>)` | JDK 9：把多个 Builder 用管道串联，等价于 shell 管道（`a | b`），中间阶段自动设成 `PIPE` |

`Process` 是对子进程的控制句柄（抽象类，实现类随平台不同）：

```java
long pid = p.pid();                      // JDK 9+，等价于 p.toHandle().pid()
InputStream in = p.getInputStream();     // 子进程 stdout
InputStream err = p.getErrorStream();    // 子进程 stderr
OutputStream out = p.getOutputStream();  // 子进程 stdin
int exit = p.exitValue();                // 未退出时抛 IllegalThreadStateException
boolean done = p.waitFor(5, TimeUnit.SECONDS); // 超时返回 false，不杀进程
p.destroy();                             // 正常终止（Unix 默认 SIGTERM）
p.destroyForcibly();                     // 强制终止（Unix SIGKILL）
```

JDK 17 起 `Process` 增加了流式字符桥接方法 `inputReader()` / `inputReader(Charset)`、`errorReader(...)`、`outputWriter(...)`，优先用它们而不是手工套 `InputStreamReader`；JDK 24 起新增 `waitFor(Duration)`（`waitFor(long, TimeUnit)` 自 JDK 8 就有）。

### Shell Semantics and Environment

- `ProcessBuilder` **不经过 shell**：`new ProcessBuilder("echo hi")` 会把 `"echo hi"` 当成一个可执行文件名而失败；需要管道、通配符、内建命令（`cd`、`export`）时显式启动 shell：`new ProcessBuilder("sh", "-c", "cat a.txt | grep foo")`；
- **参数不要拼成单个字符串**：直接把参数作为列表传给 `ProcessBuilder`，不要拼接后交给 `sh -c`；若必须交给 shell，对参数做严格转义或白名单，防止命令注入；
- **环境变量**：`environment()` 返回的是 Builder 私有的可变映射，修改不会影响 `System.getenv()` 或其它 Builder；子进程启动后环境快照固定，运行中再改没有效果。不要假设 `System.getenv()` 返回的 Map 可写（它通常是不可变的）；
- **工作目录**：`directory` 不存在时 `start()` 抛 `IOException`；子进程的 `user.dir` 系统属性不会因此改变（Java 侧系统属性属于父 JVM）；
- **退出码**：Unix 上正常退出码 0–255，被信号杀死时通常为 `128 + signal`（JVM 自身不额外编码）；`waitFor()` 返回该值，`exitValue()` 仅在进程已结束时可用；
- **启动事件**：`ProcessBuilder.start()` 在启用 JFR 时会发射 `ProcessStartEvent`（`jdk.ProcessStart`），可录制进 JFR 做审计与排障。

### Pipes, Redirection and Deadlock

`ProcessBuilder` 默认把三条标准流都接到父进程的管道（`Redirect.PIPE`），由 `Process` 的流对象读写。Unix 管道缓冲区通常是 64 KB 左右：**父进程若不及时读取 stdout/stderr，子进程写满后阻塞在 `write`，永远不会退出**；父进程若在 `waitFor()` 里等到子进程退出，而子进程在等父进程读输出，就形成死锁——这是 Java 调外部命令最经典的问题。

三种可靠处理方式：

1. **合并 stderr 到 stdout + 单线程读取**：`redirectErrorStream(true)` 后只需读一个流；
2. **并发读取两个流**：stdout/stderr 各自交给独立线程或 `CompletableFuture` 读取，或使用 `ProcessBuilder` 的 `redirectOutput(File)` / `redirectError(File)` 落到文件；
3. **不关心输出时丢弃**：`Redirect.DISCARD`（JDK 9）或 `inheritIO()`（交互/终端），避免管道占用。

`Process` 文档还强调资源释放：进程对象及其流持有父子两端的文件描述符与句柄，流不用时要 `close()`（`try-with-resources`）；进程退出或被杀后由 JVM 的 ProcessHandle 机制回收子进程状态，避免僵尸进程。关闭子进程 stdin（`p.getOutputStream().close()`）通常会让期待 EOF 的子进程退出；关闭 stdout 流只是父进程放弃读，子进程不会自动被杀。

## ProcessHandle and Process Lifecycle

### ProcessHandle API

`ProcessHandle`（JDK 9）代表一个本机进程的标识与元信息，不要求该进程由当前 JVM 启动；可以通过 `Process.toHandle()` 或 `ProcessHandle.of(pid)` 获取：

```java
ProcessHandle h = ProcessHandle.current();
long pid = h.pid();

Optional<ProcessHandle> parent = h.parent();
h.children().forEach(child ->
    System.out.println(child.pid() + " " + child.info().commandLine().orElse("?")));
h.descendants().forEach(d -> System.out.println(d.pid()));

ProcessHandle.Info info = h.info();
Optional<String> cmd = info.command();
Optional<String[]> args = info.arguments();
Optional<Instant> started = info.startInstant();
Optional<Duration> cpu = info.totalCpuDuration();
Optional<String> user = info.user();
```

注意：

- `ProcessHandle.Info` 的所有字段都是 `Optional`，**可能为空**（权限不足、进程已退出、平台不支持）；
- `ProcessHandle.of(pid)` 返回 `Optional<ProcessHandle>`，进程不存在或权限不足时为空；拿到句柄后 PID 可能被复用，`destroy` 实现会用启动时间做校验，降低误杀风险，但业务侧仍要记录并核对 PID + 启动时间；
- `current().onExit()` 抛 `IllegalStateException`（不能等待自己退出）；`ProcessHandle.onExit()` 返回 `CompletableFuture<ProcessHandle>`，适合做退出回调，不要 `get()` 阻塞在 IO 线程上；
- Unix 上 `destroy()` 发送 SIGTERM（可被子进程捕获做优雅关闭），`destroyForcibly()` 发送 SIGKILL；`supportsNormalTermination()` 表示当前平台/进程是否支持正常终止。杀死进程只杀死它自身，不会递归杀子进程，需要自己遍历 `descendants()`；
- 与 `Process.waitFor()` 不同，`ProcessHandle` 可用于**外部进程**，但查询信息受操作系统权限限制（Linux 上 `/proc/<pid>` 可读性、不同用户权限）。

### Startup on Unix

`ProcessBuilder.start()` 最终调用平台实现 `ProcessImpl.start(...)`。在 Unix 平台类 `src/java.base/unix/classes/java/lang/ProcessImpl.java` 中，启动机制由 `jdk.lang.Process.launchMechanism` 系统属性选择（默认 `POSIX_SPAWN`）：

```java
private static enum LaunchMechanism {
    // order IS important!
    FORK,
    POSIX_SPAWN,
    VFORK
}

private static LaunchMechanism launchMechanism() {
    String s = System.getProperty("jdk.lang.Process.launchMechanism");
    if (s == null) {
        return LaunchMechanism.POSIX_SPAWN;
    }
    ...
}
```

`posix_spawn` 路径不是直接 fork：JDK 先启动 `$JAVA_HOME/lib/jspawnhelper` 这个极小的 native 程序，由它在子进程里完成重定向、设置环境与 `execve`，把「fork 后在子进程里执行 Java/受限操作」的风险移到独立可执行文件；`jdk.lang.Process.launchMechanism=FORK` 可用于回退到传统 `fork`，`VFORK` 在 Linux 上已标记弃用并在启动时打印警告。底层 native 代码在 `src/java.base/unix/native/libjava/ProcessImpl_md.c` 与 `childproc.c`，注释里详细比较了 `fork` / `vfork` / `clone` / `posix_spawn` 的取舍，排查「启动慢」「fork 内存语义」或容器内进程创建失败时值得读。

启动前 `ProcessBuilder.start(...)` 会做基础校验：命令为空抛 `IndexOutOfBoundsException`，参数含 `\u0000` 抛 `IOException`（`invalid null character in command`）；随后 `ProcessImpl.start(...)` 才创建 `Process` 对象，启动失败时抛出的 `IOException` 会带上命令与工作目录上下文，而不是挂起。

### Exit Notification and Reaping

`ProcessHandleImpl` 维护退出通知。每个等待 `onExit()` 或 `waitFor()` 的进程会由一个 **process reaper** 守护线程接收退出状态，然后完成 `ExitCompletion`（`CompletableFuture<Integer>` 的子类）：

```java
private static class ExitCompletion extends CompletableFuture<Integer> {
    final boolean isReaping;
    ...
}
```

对当前 JVM 的子进程，reaper 线程阻塞在 `waitForProcessExit0(pid, shouldReap)`，拿到退出码后 `complete(exitValue)` 并清缓存；对**非子进程**（`ProcessHandle.of(pid)` 拿到但无法 `waitpid`），reaper 线程会按退避间隔轮询 `isAlive0(pid)`，最长 5 秒一次，直到进程消失或 PID 被复用（启动时间变化）为止。这解释了两件事：

- `ProcessHandle.onExit()` 对非子进程是**轮询近似通知**，不是内核级事件；
- 大量不同 PID 的并发 `onExit()` 会在 JVM 里创建等量的 reaper 线程（缓存线程池，用完回收），高频短命进程场景要控制同时等待的数量。

## Version Baseline

| 版本 | 变化 |
| :-- | :-- |
| JDK 7 | `ProcessBuilder.Redirect` 与 `inheritIO()`；支持重定向文件/管道 |
| JDK 9 | `ProcessHandle` / `ProcessHandle.Info`（JEP 102）、`Process.pid()`、`toHandle()`、`children()`、`descendants()`、`onExit()`；`ProcessBuilder.startPipeline`；`Redirect.DISCARD` |
| JDK 17 | `Process.inputReader()` / `errorReader()` / `outputWriter()` 及 Charset 重载 |
| JDK 24 | `Process.waitFor(Duration)` 重载 |
| JDK 25 | 仍以 `POSIX_SPAWN` + `jspawnhelper` 为 Unix 默认启动路径；`ProcessHandle` 仍为 JDK 9 以来的 API |

`Runtime.exec` 自 JDK 1.0 存在，JDK 25 仍保留但内部委托 `ProcessBuilder` 且不支持重定向/清空环境等能力，新代码统一用 `ProcessBuilder`。

## Common Pitfalls

- **不读输出就 `waitFor()`**：子进程写满管道缓冲区后阻塞，父进程等退出 → 死锁；总是消费或重定向 stdout/stderr，或 `redirectErrorStream(true)`；
- **把 `destroy()` 当可靠的强制终止**：`ProcessHandle.destroy()` 只能尽力而为，权限不足或进程忽略信号时返回 `false` 且进程仍活着；需要强制终止时用 `destroyForcibly()` 并检查 `isAlive()`；
- **以为 `destroy()` 会杀进程树**：只杀目标进程，子进程仍在运行；先 `descendants()` 收集再逐个终止，或交给 cgroup / systemd 的统一生命周期管理；
- **命令注入**：把外部参数拼进 `sh -c` 字符串等于把注入面交给输入；优先直接传 `argv`，必须调 shell 时严格转义并用白名单；
- **把 `Process.exitValue()` 当非阻塞查询**：未结束时抛 `IllegalThreadStateException`；用 `isAlive()` 或 `waitFor(timeout)`；
- **忘记关闭流**：长期运行的子进程会持有文件描述符，父进程侧流不关会造成 FD 泄漏；用 `try-with-resources` 包住 `inputReader()` / `getInputStream()`；
- **依赖 `environment()` 修改父进程环境**：它只改当前 Builder 的副本，启动后不可变；
- **用 `ProcessHandle.of(pid)` 当权限控制**：Linux 上能查到其它用户进程信息的情况因 `/proc` 挂载与权限而异，不能把「查不到」当作隔离保障；
- **在 `onExit()` 回调里做重活**：`ProcessHandleImpl.onExit()` 用 `handleAsync` 把完成结果切到 `ForkJoinPool.commonPool()`，在该 Future 的回调里阻塞会占住公共池线程、连累其它并行任务；耗时操作应显式提交到自己的业务线程池。

## Links

- [JDK basics](/docs/CS/Java/JDK/Basic/Basic.md)
- [JDK](/docs/CS/Java/JDK/JDK.md)
- [IO](/docs/CS/Java/JDK/IO/IO.md) — 管道与 NIO 通道的底层 I/O 模型
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md) — `CompletableFuture` 与线程池语义
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md) — 进程退出、shutdown hooks 与 `destroy`

## References

1. [Java SE 25 API: java.lang.Process](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Process.html)
2. [Java SE 25 API: java.lang.ProcessBuilder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ProcessBuilder.html)
3. [Java SE 25 API: java.lang.ProcessHandle](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ProcessHandle.html)
4. [JEP 102: Process API Updates](https://openjdk.org/jeps/102)
5. [JDK 25 Source: ProcessImpl (Unix)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/unix/classes/java/lang/ProcessImpl.java)
6. [JDK 25 Source: ProcessImpl_md.c](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/unix/native/libjava/ProcessImpl_md.c)