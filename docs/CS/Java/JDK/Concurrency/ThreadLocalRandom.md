## Introduction

`ThreadLocalRandom` 是 JDK 提供的**线程隔离伪随机数生成器**：每个线程拥有自己的一份 64 位种子，调用 `ThreadLocalRandom.current().nextInt()` 时直接读写**当前线程对象**上的字段，不走 `ThreadLocalMap`，也没有共享 `Random` 那种 `AtomicLong` 竞争。

它和 `Random` 的关系在 JDK 25 中很直接：

```java
public final class ThreadLocalRandom extends Random {
    private static final ThreadLocalRandom instance = new ThreadLocalRandom();

    private ThreadLocalRandom() {
        initialized = true; // false during super() call
    }

    public static ThreadLocalRandom current() {
        if (U.getInt(Thread.currentThread(), PROBE) == 0)
            localInit();
        return instance;
    }
}
```

几个基本事实：

- `ThreadLocalRandom` 是 `final` 类，**没有公开构造器**；`current()` 永远返回静态单例 `instance`。
- 状态不在这个单例对象里，而在 `java.lang.Thread` 实例的三个包私有字段里：`threadLocalRandomSeed`、`threadLocalRandomProbe`、`threadLocalRandomSecondarySeed`。
- `current()` 里检查当前线程的 `threadLocalRandomProbe` 是否为 0；为 0 表示该线程还没初始化，调用 `localInit()` 生成种子和 probe，再返回单例。因此**单例引用可以共享，但随机序列按线程各走各的**。
- 它继承 `Random`（`Random implements RandomGenerator, Serializable`），所以拥有 `Random` 的全部 API（`nextInt`、`nextLong`、`nextDouble`、`nextGaussian`、`ints`/`longs`/`doubles` 流等），但覆写了核心方法，使用与 `SplittableRandom` 同风格的 64 位算法，周期为 \(2^{64}\)；不是 `Random` 的 48 位 LCG。
- 它**不可设置种子**：`setSeed(long)` 在构造完成后一律抛 `UnsupportedOperationException`；种子由静态 `seeder` 递增并混合时间生成，没有公开入口能让序列复现。
- 它**不是密码学安全的**：敏感场景应使用 `java.security.SecureRandom`。`-Djava.util.secureRandomSeed=true` 只影响类初始化时静态 `seeder` 的初值来源，不会把每次 `nextX` 变成 CSPRNG。

它最适合的场景是线程池、`ForkJoinTask`、虚拟线程等**多个任务在各线程内高频取随机数**：相比并发共享一个 `Random` 实例，它避免了争用同一份 `AtomicLong` 种子造成的缓存行/重试开销。标准写法应始终是 `ThreadLocalRandom.current().nextX(...)`，而不是把 `current()` 的返回值保存成字段跨线程调用。

### Random Hierarchy

JDK 25 的随机数类型层次如下：

```text
RandomGenerator (interface)
        ▲
     Random (48-bit LCG, AtomicLong seed, Serializable)
     ├── SecureRandom (Provider / SecureRandomSpi，密码学安全)
     ├── ThreadLocalRandom (final；状态在 Thread 字段，64-bit)
     └── ThreadLocalRandomProxy (内部类；流 API 用，委托 current())
```

![ThreadLocalRandom 架构：Random 继承链与 Thread 内字段](./img/threadlocalrandom-architecture-sketch.svg)

<p style="text-align: center;">图 1. ThreadLocalRandom 架构：RandomGenerator 接口之下，Random 以 AtomicLong 保存 48 位 LCG 种子；SecureRandom 通过 Provider 的 SecureRandomSpi 提供密码学随机；ThreadLocalRandom 继承 Random、持有静态单例 instance，真实状态是每个 Thread 对象上的 long threadLocalRandomSeed、int threadLocalRandomProbe（非 0 兼作已初始化标记）、int threadLocalRandomSecondarySeed；ThreadLocalRandom 静态区用 AtomicLong seeder 和 AtomicInteger probeGenerator 只在线程首次 localInit 时发号，热路径只通过 Unsafe 字段偏移读写当前线程的 seed，不经过 ThreadLocalMap、也不 CAS 共享种子；线程内部还维护 ThreadLocalRandomProxy 供流式 API 在消费线程上取当前线程随机源</p>

## Random

`java.util.Random` 是 JDK 1.0 就存在的伪随机数生成器。它使用一个 **48 位种子**和线性同余公式（LCG）推进状态：

\[
seed_{n+1} = (seed_n \times \text{0x5DEECE66D} + \text{0xB}) \bmod 2^{48}
\]

JDK 25 中它的核心状态和行为：

```java
public class Random implements RandomGenerator, java.io.Serializable {
    private final AtomicLong seed;
    private static final long multiplier = 0x5DEECE66DL;
    private static final long addend = 0xBL;
    private static final long mask = (1L << 48) - 1;

    public Random() {
        this(seedUniquifier() ^ System.nanoTime());
    }

    public Random(long seed) {
        if (getClass() == Random.class)
            this.seed = new AtomicLong(initialScramble(seed));
        else {
            // subclass might have overridden setSeed
            this.seed = new AtomicLong();
            setSeed(seed);
        }
    }

    protected int next(int bits) {
        long oldseed, nextseed;
        AtomicLong seed = this.seed;
        do {
            oldseed = seed.get();
            nextseed = (oldseed * multiplier + addend) & mask;
        } while (!seed.compareAndSet(oldseed, nextseed));
        return (int)(nextseed >>> (48 - bits));
    }
}
```

要点：

- **算法被规范固定**：相同的 `Random` 种子和相同的方法调用序列必须产生相同的数字序列，这是 Java 可移植性要求的一部分。子类（包括 `ThreadLocalRandom`）只要满足各方法的通用契约，可以使用不同算法。
- **线程安全但共享有争用**：`Random` 用 `AtomicLong` 保存种子，`next(bits)` 用 CAS 循环更新；多个线程共享同一个 `Random` 实例时，在高并发下会对同一个 `AtomicLong` 反复 CAS 失败重试，性能下降。`ThreadLocalRandom` 正是为解决这个争用而设计。
- **`next(int bits)` 是模板方法**：`nextInt()` 等价于 `next(32)`，`nextBoolean()` 用 `next(1)`，`nextFloat()` 用 `next(24)`，`nextDouble()` 组合 `next(26)` 与 `next(27)`。子类覆写 `next(bits)` 就能替换整类随机源；`ThreadLocalRandom` 正是把 `next(bits)` 覆写为 `nextInt() >>> (32 - bits)`。
- **48 位状态的局限**：`Random.nextLong()` 由两次 `next(32)` 拼成，不能产生全部 \(2^{64}\) 个 long 值；`nextInt(bound)` 为避开 LCG 低位周期问题，对 2 的幂使用 `next(31)` 的高位相乘而不是取低位。`ThreadLocalRandom` 的 64 位种子/算法没有这个限制。
- **非密码学安全**：`Random` 的输出可预测，不能用于令牌、密钥等安全敏感场景；需要安全随机数用 `SecureRandom`。

## ThreadLocalRandom

`ThreadLocalRandom` 的类注释概括了它的设计：它实现 `Random` API，但用**一个静态单例**访问**每个线程各自持有的 64 位状态**；同时复用线程上的 `probe` 字段做初始化标记和自适应哈希，复用第二个 `int` 字段做内部次级随机源。它像“每个线程各自有一个 `SplittableRandom` 实例”，但没有 `split()` 方法；每个线程有不同的 gamma（由 thread id 计算），因此周期和统计质量与 `Random` 的 48 位 LCG 完全不同。

### Get ThreadLocalRandom instance

获取入口只有静态方法：

```java
public static ThreadLocalRandom current() {
    if (U.getInt(Thread.currentThread(), PROBE) == 0)
        localInit();
    return instance;
}
```

设计细节：

- **`instance` 是静态单例**：`private static final ThreadLocalRandom instance = new ThreadLocalRandom();`，构造器私有。无论多少线程调用 `current()`，拿到的对象引用都相同；线程隔离来自方法内部读取的 `Thread.currentThread()` 字段，而不是对象本身。
- **`probe == 0` 是未初始化标志**：`U.getInt(currentThread, PROBE) == 0` 时调用 `localInit()`；`localInit()` 生成的 probe 会避开 0（结果 0 时改成 1），所以非 0 一定表示已初始化。
- **为什么把初始化状态放在 `PROBE`**：`probe` 同时承担“已初始化标记”和“线程哈希 probe”两个用途；一个 `int` 字段两用，减少 Thread 对象字段数量。注意对虚拟线程，probe 与载体线程共享，而检查初始化时读的是**当前线程自己的** PROBE 字段。
- **`initialized` 实例字段**：仅用于支持 `Random` 父类构造期间调用 `setSeed`。`ThreadLocalRandom()` 构造器把 `initialized = true`；而 `Random(long)` 对子类会调用可覆写的 `setSeed(seed)`，此时 `initialized` 仍是 false，允许静默返回，否则静态单例都无法完成构造。
- **`setSeed` 拒绝外部调用**：

```java
public void setSeed(long seed) {
    // only allow call from super() constructor
    if (initialized)
        throw new UnsupportedOperationException();
}
```

  构造完成后 `initialized` 永远是 true，用户无法修改种子；这也意味着 `ThreadLocalRandom` 的序列不可复现，不能用于要求固定随机序列的测试，测试应注入 `Random` 或 `SplittableRandom`。

### localInit and Virtual Threads

JDK 25 的 `localInit()` 与老版本相比有一个重要变化：**虚拟线程的 probe 与载体线程（carrier thread）共享，但 seed 仍各自独立**。完整源码：

```java
static final void localInit() {
    long seed = RandomSupport.mixMurmur64(seeder.getAndAdd(SEEDER_INCREMENT));
    Thread t = Thread.currentThread(), carrier;
    U.putLong(t, SEED, seed);
    int probe = 0; // if virtual, share probe with carrier
    if ((carrier = JLA.currentCarrierThread()) != t &&
        (probe = U.getInt(carrier, PROBE)) == 0) {
        seed = RandomSupport.mixMurmur64(seeder.getAndAdd(SEEDER_INCREMENT));
        U.putLong(carrier, SEED, seed);
    }
    if (probe == 0 && (probe = probeGenerator.addAndGet(PROBE_INCREMENT)) == 0)
        probe = 1; // skip 0
    if (carrier != t)
        U.putInt(carrier, PROBE, probe);
    U.putInt(t, PROBE, probe);
}
```

按执行顺序拆解：

1. **给当前线程生成独立 seed**：`seeder.getAndAdd(SEEDER_INCREMENT)` 从全局静态 `AtomicLong seeder` 取一个递增的基准值，再经 `RandomSupport.mixMurmur64` 打散，写入当前线程字段 `SEED`。每个线程初始化只做一次 `getAndAdd`，不是每次随机取数都争这个原子变量。
2. **取载体线程**：`JLA.currentCarrierThread()` 对平台线程返回当前线程自身（所以 `carrier == t`）；对虚拟线程返回执行它的载体平台线程（`carrier != t`）。
3. **虚拟线程的载体初始化与 probe 读取**：
   - 若 `carrier != t` 且载体的 `PROBE` 还是 0（载体自己还没被初始化过），先给载体也生成一份独立 seed 写入载体 `SEED`。
   - 条件表达式 `(probe = U.getInt(carrier, PROBE)) == 0` 无论真假都会把载体当前的 probe 赋给局部变量 `probe`：如果载体已有非 0 probe，就直接复用它；如果为 0，则留在后面的 `probe == 0` 分支生成新的。
4. **生成新 probe（仅当没有复用载体 probe）**：`probeGenerator.addAndGet(PROBE_INCREMENT)`，`PROBE_INCREMENT = 0x9e3779b9`；若结果恰好为 0 就改为 1，保证 0 永远保留给“未初始化”。`probeGenerator` 是静态 `AtomicInteger`，只在首次初始化时访问。
5. **把 probe 写回**：如果当前是虚拟线程，先写载体线程的 `PROBE`，再写虚拟线程自己的 `PROBE`；平台线程则只写自己的 `PROBE`。最终结果：
   - **平台线程**：`t.seed` 独立，`t.probe` 独立；
   - **虚拟线程**：`v.seed` 独立，`v.probe` 与载体 `c.probe` 相同；若载体尚未初始化，载体 `c.seed` 也会顺便生成，但虚拟线程的序列只用 `v.seed`。

为什么让虚拟线程共享载体 probe 而不是每个虚拟线程一个？`probe` 主要被并发容器/框架用作分散竞争的哈希提示，虚拟线程数量可能极大而载体线程数量等于并行度；让同一载体上的虚拟线程共享载体的非零 probe，可以把竞争分散的哈希空间与载体数量对齐，避免海量虚拟线程 probe 冲突率上升。同时，**随机数主序列仍由虚拟线程自己的 `seed` 前进**，不同虚拟线程之间不会共享随机序列。

`localInit()` 还依赖两个静态字段：

```java
private static final AtomicLong seeder
    = new AtomicLong(RandomSupport.mixMurmur64(System.currentTimeMillis()) ^
                     RandomSupport.mixMurmur64(System.nanoTime()));

private static final AtomicInteger probeGenerator = new AtomicInteger();

private static final long SEEDER_INCREMENT = 0xbb67ae8584caa73bL;
private static final int PROBE_INCREMENT = 0x9e3779b9;
```

类初始化末尾的静态块读取系统属性 `java.util.secureRandomSeed`：

```java
static {
    String sec = VM.getSavedProperty("java.util.secureRandomSeed");
    if (Boolean.parseBoolean(sec)) {
        byte[] seedBytes = java.security.SecureRandom.getSeed(8);
        long s = (long)seedBytes[0] & 0xffL;
        for (int i = 1; i < 8; ++i)
            s = (s << 8) | ((long)seedBytes[i] & 0xffL);
        seeder.set(s);
    }
}
```

它只在类加载初始化时执行一次：为 `seeder` 这个**静态种子发生器**换一个来自 `SecureRandom.getSeed(8)` 的初值，后续每个线程仍由 `seeder` 的 `getAndAdd` + `mixMurmur64` 派生种子，算法本身仍是可预测的 64 位 PRNG。这不是“把 `ThreadLocalRandom` 变成 `SecureRandom`”。

![ThreadLocalRandom 初始化与种子推进](./img/threadlocalrandom-init-seed-sketch.svg)

<p style="text-align: center;">图 2. ThreadLocalRandom 初始化与种子推进：current() 检查当前线程 PROBE 是否为 0，为 0 则 localInit：从全局 seeder getAndAdd 取数并经 mixMurmur64 写入当前线程 SEED；平台线程 carrier==t，只有自己的 seed/probe；虚拟线程先写自己的 seed，若 carrier 未初始化则同时给 carrier 生成 seed，probe 复用 carrier 已有值或新生成后同时写 carrier 和虚拟线程；之后 nextSeed 用 Unsafe 读当前线程 seed，加上 (threadId << 1) + GOLDEN_GAMMA 后写回并返回新 seed；mix32/next(bits) 把新 seed 混合为 int；次级种子走 xorshift，不消耗主 seed</p>

### Seed and Probe in Thread

`java.lang.Thread` 中由 `ThreadLocalRandom` 独占管理的三个字段（JDK 25 源码）：

```java
// The following three initially uninitialized fields are exclusively
// managed by class java.util.concurrent.ThreadLocalRandom. These
// fields are used to build the high-performance PRNGs in the
// concurrent code.
/** The current seed for a ThreadLocalRandom */
long threadLocalRandomSeed;
/** Probe hash value; nonzero if threadLocalRandomSeed initialized */
int threadLocalRandomProbe;
/** Secondary seed isolated from public ThreadLocalRandom sequence */
int threadLocalRandomSecondarySeed;
```

三个字段都是**包私有、非 volatile、非 AtomicLong** 的普通字段，由 `ThreadLocalRandom` 通过 `Unsafe` 字段偏移直接访问：

- **`threadLocalRandomSeed`（long）**：当前线程的主随机种子；每次 `nextSeed()` 读旧值、加 gamma、写新值并返回新值。字段不是 volatile，无需 CAS：约定只有该线程自己调用 `nextX` 修改它（虚拟线程写自己的 seed，不写载体的 seed，除首次初始化载体时）。
- **`threadLocalRandomProbe`（int）**：非 0 表示已初始化，同时作为线程的哈希 probe 用于并发代码的竞争分散（如哈希探测/分段）。`getProbe()` / `advanceProbe()` 在 JDK 25 中操作的是 `JLA.currentCarrierThread()` 的 `PROBE`，因此虚拟线程读到的是载体的 probe。
- **`threadLocalRandomSecondarySeed`（int）**：次级种子，和公开的 `ThreadLocalRandom` 序列隔离；给 JDK 内部临时随机需求（自适应自旋/阻塞等）使用，避免扰动用户可见序列。

需要特别纠正一个常见旧资料说法：很多文章写这三个字段带有 `@Contended("tlr")` 注解以隔离伪共享；但在 **JDK 25 的 `Thread.java` 源码中，这三个字段没有 `@Contended` 注解**，就是普通包私有字段。它们随每个 `Thread` 对象各自持有，字段访问通过 `Unsafe.objectFieldOffset` 定位；真正的性能收益来自“每线程一份字段 + 无共享原子变量”，不要按旧版源码把 `@Contended` 写进当前结论。

`ThreadLocalRandom` 中的偏移量定义也印证了当前字段集合：

```java
private static final Unsafe U = Unsafe.getUnsafe();
private static final long SEED
    = U.objectFieldOffset(Thread.class, "threadLocalRandomSeed");
private static final long PROBE
    = U.objectFieldOffset(Thread.class, "threadLocalRandomProbe");
private static final long SECONDARY
    = U.objectFieldOffset(Thread.class, "threadLocalRandomSecondarySeed");
private static final long THREADLOCALS
    = U.objectFieldOffset(Thread.class, "threadLocals");
private static final long INHERITABLETHREADLOCALS
    = U.objectFieldOffset(Thread.class, "inheritableThreadLocals");
```

其中 `THREADLOCALS` / `INHERITABLETHREADLOCALS` 只用于 `eraseThreadLocals(Thread)`（把 `threadLocals` 与 `inheritableThreadLocals` 置 null）；JDK 25 中已经**没有**旧页写的 `INHERITEDACCESSCONTROLCONTEXT` 偏移量。

两个 probe 工具方法：

```java
static final int getProbe() {
    return U.getInt(JLA.currentCarrierThread(), PROBE);
}

static final int advanceProbe(int probe) {
    probe ^= probe << 13;
    probe ^= probe >>> 17;
    probe ^= probe << 5;
    U.putInt(JLA.currentCarrierThread(), PROBE, probe);
    return probe;
}
```

- `getProbe()` 不强制初始化：如果载体 probe 是 0 就返回 0；调用 `current()` 会触发初始化。它读载体线程的原因和 `localInit()` 共享 probe 的规则一致：同一载体上的虚拟线程看到同一 probe。
- `advanceProbe` 是 Marsaglia xorshift（13、17、5），用低成本操作更新哈希 probe，避免每次重新走原子生成器；它修改的是载体线程的 PROBE，不只是当前虚拟线程。

### Fields in ThreadLocalRandom

除了字段偏移量，`ThreadLocalRandom` 的静态常量和全局辅助对象如下：

```java
private static final long GOLDEN_GAMMA = 0x9e3779b97f4a7c15L;
private static final int PROBE_INCREMENT = 0x9e3779b9;
private static final long SEEDER_INCREMENT = 0xbb67ae8584caa73bL;

private static final AtomicInteger probeGenerator = new AtomicInteger();
private static final ThreadLocalRandom instance = new ThreadLocalRandom();
private static final AtomicLong seeder
    = new AtomicLong(RandomSupport.mixMurmur64(System.currentTimeMillis()) ^
                     RandomSupport.mixMurmur64(System.nanoTime()));
private static final JavaLangAccess JLA = SharedSecrets.getJavaLangAccess();
```

- `GOLDEN_GAMMA = 0x9e3779b97f4a7c15L`：黄金比例的 64 位小数部分，且是奇数；`nextSeed()` 用它配合 `threadId << 1` 构造每个线程的偶数步长增量（奇数 + 偶数 = 奇数），保证 \(2^{64}\) 满周期。
- `PROBE_INCREMENT = 0x9e3779b9`：生成新 probe 时每次加这个常量，结果 0 时替换成 1；`0` 被保留为未初始化。
- `SEEDER_INCREMENT = 0xbb67ae8584caa73bL`：从全局 `seeder` 取下一个线程初始 seed 的递增量。
- `probeGenerator` / `seeder` 是**静态原子变量**：线程初始化需要全局唯一递增基数，所以用 `AtomicInteger` / `AtomicLong` 的 `addAndGet` / `getAndAdd`；每个线程只访问它们一次，不进入 `nextX` 热路径。
- `JLA`（`JavaLangAccess`）用于访问 `currentCarrierThread()` 等 JDK 内部能力；`ThreadLocalRandom` 还通过内部类 `Access` 注册 `SharedSecrets.setJavaUtilConcurrentTLRAccess(...)`，向其他 JDK 内部类暴露 `nextSecondarySeed()`、`getProbe()`、`advanceProbe()`。
- 类中另有 `eraseThreadLocals(Thread thread)` 供内部清理线程 ThreadLocal 映射；它和随机数主路径无关，只是放在同一个工具宿主类里。

### nextSeed and Mixing Function

主序列的推进函数（JDK 25）：

```java
final long nextSeed() {
    Thread t; long r; // read and update per-thread seed
    U.putLong(t = Thread.currentThread(), SEED,
              r = U.getLong(t, SEED) + (t.threadId() << 1) + GOLDEN_GAMMA);
    return r;
}
```

几个容易讲错的点：

1. **返回的是更新后的新 seed，不是旧 seed**。`r = old + gamma` 算出新值，先作为 `putLong` 的实参写入，再 `return r`；`nextInt()` / `nextLong()` 混合的是这个新值。等价于“先推进状态，再输出混合值”。
2. **每个线程的 gamma 不同**：`gamma = GOLDEN_GAMMA + (threadId << 1)`。`GOLDEN_GAMMA` 是奇数，`threadId << 1` 是偶数，和永远为奇数，满足 2 的幂周期 Weyl 序列对奇数步长的要求；不同线程的 `threadId` 不同，gamma 也不同。类注释解释说，线程 id 从 0 连续分配，在常规数量级下 gamma 高 32 位与 `GOLDEN_GAMMA` 相同，整体至少有 14 次 01/10 位跳变，能提供足够的统计质量（与 `SplittableRandom.mixGamma` 的判据一致）。
3. **只做普通读写**：`U.getLong` / `U.putLong` 非 volatile、非 CAS；每个线程只改自己的 `Thread.threadLocalRandomSeed`，不存在多线程同时写同一字段的竞态，因此不需要原子指令。
4. **不需要 `ThreadLocalMap`**：若用普通 `ThreadLocal<Random>`，每次 `get()` 都要查当前线程的 `ThreadLocalMap`、可能触发哈希探测/扩容/清理；`ThreadLocalRandom` 直接偏移访问字段，几乎零额外开销。

混合函数（JDK 25 `ThreadLocalRandom` 内定义 `mix32`，`nextLong` 使用 `RandomSupport.mixMurmur64`）：

```java
private static int mix32(long z) {
    z = (z ^ (z >>> 33)) * 0xff51afd7ed558ccdL;
    return (int)(((z ^ (z >>> 33)) * 0xc4ceb9fe1a85ec53L) >>> 32);
}

// jdk.internal.util.random.RandomSupport
public static long mixMurmur64(long z) {
    z = (z ^ (z >>> 33)) * 0xff51afd7ed558ccdL;
    z = (z ^ (z >>> 33)) * 0xc4ceb9fe1a85ec53L;
    return z ^ (z >>> 33);
}
```

- 这是 MurmurHash3 的 64 位 finalizer（fmix64）：两次“异或右移 + 乘法常数”做雪崩混合，让相邻 seed（只差一个奇数 gamma）的输出在统计上不可区分。
- `mix32(z)` 与 `mixMurmur64(z)` 的差别只在最后一步：64 位 finalizer 最后 `return z ^ (z >>> 33)`，但 `z >>> 33` 只影响低 31 位，不影响高 32 位；所以取 `>>> 32` 得到高 32 位时可以直接省略最后那次异或，得到相同的 32 位结果。这就是为什么 `nextInt()` 用 `mix32(nextSeed())`，而 `nextLong()` 直接用 `mixMurmur64(nextSeed())`。
- 注意 `mixMurmur64(0) == 0`；主序列 seed 为 0 时第一次 `nextSeed()` 会加奇数 gamma 变成非零，不影响后续；次级种子初始化时显式避免 0，probe 也显式跳过 0。

### nextInt

JDK 25 中 `nextInt()` 的实现很直接：

```java
@Override
public int nextInt() {
    return mix32(nextSeed());
}
```

每次调用推进一次当前线程 seed，返回其 64 位新值的 Murmur 混合高 32 位；`nextLong()` 同理：

```java
@Override
public long nextLong() {
    return RandomSupport.mixMurmur64(nextSeed());
}
```

与 `Random.nextLong()` 用两次 `next(32)` 拼接不同，`ThreadLocalRandom.nextLong()` 一次 `mixMurmur64(nextSeed())` 就能利用完整 64 位状态并返回 64 位混合结果，周期为 \(2^{64}\)。

**带边界的 `nextInt(int bound)` 在 JDK 25 中改成了委托父类**：

```java
@Override
public int nextInt(int bound) {
    return super.nextInt(bound);
}

@Override
public int nextInt(int origin, int bound) {
    return super.nextInt(origin, bound);
}
```

`Random.nextInt(int bound)` 的 JDK 25 实现：

```java
public int nextInt(int bound) {
    if (bound <= 0)
        throw new IllegalArgumentException("bound must be positive");
    int r = next(31);
    int m = bound - 1;
    if ((bound & m) == 0)  // power of two
        r = (int)((bound * (long)r) >> 31);
    else {  // reject over-represented candidates
        for (int u = r;
             u - (r = u % bound) + m < 0;
             u = next(31))
            ;
    }
    return r;
}
```

在 `ThreadLocalRandom` 上，`next(31)` 被覆写为 `nextInt() >>> (32 - 31) = nextInt() >>> 1`，因此：

1. **每次尝试取混合后 `nextInt()` 的高 31 位**（非负的 `[0, 2^31)` 值），不是旧的 `mix32(nextSeed())` 直接再取模；每次重试同样消耗一次 `nextSeed()`。
2. **`bound` 是 2 的幂时**：`(bound * (long) r) >> 31` 把 31 位随机值映射到 `[0, bound)`，取的是乘法高位，无拒绝循环、不偏向低位。这和 `Random` 的注释一致：不能直接 `r & (bound-1)` 取低位，因为底层/混合低位统计性质与高位不同（虽然 TLRA 的 Murmur 混合低位也不错，但保持 `Random` 契约实现统一）。
3. **`bound` 不是 2 的幂时**：先 `u % bound` 得候选 `r`，条件 `u - r + m < 0` 检查 `u - r + (bound - 1)` 是否溢出 int；溢出说明该余数对应的候选在 `2^31` 中多出现了一次，拒绝并重新 `next(31)`。这样保证 `[0, bound)` 每个值概率相等。
4. **拒绝概率有上界**：最坏 `bound = 2^30 + 1` 时拒绝概率约 \(1/2\)，期望迭代 2 次；因此 `nextInt(bound)` 不是严格单次 `nextSeed` 开销，最坏会多次推进 seed。
5. **范围参数校验与另一条路径**：`bound <= 0` 抛 `IllegalArgumentException`；`nextInt(origin, bound)` 要求 `origin < bound`，两个参数均包含 `origin`、不包含 `bound`。注意 **`nextInt(0, bound)` 与 `nextInt(bound)` 在 JDK 25 源码里不是同一条路径**：
   - `nextInt(bound)` 调用 `Random.nextInt(bound)` → `next(31)`（高 31 位）+ 乘法高位/拒绝采样；
   - `nextInt(origin, bound)` 委托 `super.nextInt(origin, bound)`，而 `Random` 没有覆写这个重载，最终走 `RandomGenerator` 接口的默认实现：`RandomSupport.checkRange` 后调用 `RandomSupport.boundedNextInt(this, origin, bound)`。它先取完整的 `rng.nextInt()` 32 位值，2 的幂用 `(r & m) + origin` 取低位，非 2 的幂用 `u = r >>> 1`（31 位非负）+ `u % n` 拒绝采样；若 `bound - origin` 溢出为负数（范围无法用一个 int 表示），则循环重新 `nextInt()` 直到落在 `[origin, bound)`。
   - 因此 `origin = 0` 时这两个入口的取位方式、拒绝条件和消耗的 seed 次数都可能不同；不要假设它们等价，更不要在复现测试中互换。

对比旧版 `ThreadLocalRandom` 源码：在更早的 JDK 版本里，`ThreadLocalRandom` 自己实现过 `nextInt(int bound)`（直接用 `mix32(nextSeed())`，2 的幂用 `r &= m`，非 2 的幂用 `u = r >>> 1` 做拒绝采样）。**JDK 25 的源码已经不是那个版本**，而是委托 `Random.nextInt(bound)` 并经 `next(31)` 回到 `nextInt()`；阅读/引用时应以当前 `super.nextInt(bound)` 路径为准，不要照搬旧文章的 `r &= m` 代码。

`nextLong(long bound)` / `nextLong(long origin, long bound)` 同样委托 `super`；`Random` 没有覆写这两个带界重载，它们走 `RandomGenerator` 接口默认实现（`RandomSupport.boundedNextLong`）：先调用 `nextLong()` 得到 64 位随机值，再按“2 的幂取低位掩码、非 2 的幂做 64 位拒绝采样、范围不可表示时循环拒绝到区间内”的规则处理；在 `ThreadLocalRandom` 上 `nextLong()` 又走 `mixMurmur64(nextSeed())`，每次尝试消耗一次 `nextSeed`。

### Streams and ThreadLocalRandomProxy

`ints()` / `longs()` / `doubles()` 等流方法并不直接把静态单例 `instance` 交给 `AbstractSpliteratorGenerator`，而是交给一个内部代理：

```java
private static final class ThreadLocalRandomProxy extends Random {
    static final Random PROXY = new ThreadLocalRandomProxy();
    public int nextInt() {
        return ThreadLocalRandom.current().nextInt();
    }
    public long nextLong() {
        return ThreadLocalRandom.current().nextLong();
    }
    public double nextDouble() {
        return ThreadLocalRandom.current().nextDouble();
    }
}

public IntStream ints(long streamSize) {
    return AbstractSpliteratorGenerator.ints(ThreadLocalRandomProxy.PROXY, streamSize);
}
```

为什么需要多一层 `PROXY`：

- 流是**惰性**的：`ThreadLocalRandom.current().ints(1000)` 只是在创建 `Spliterator`/`Stream`，真正生成随机数发生在终端操作（`forEach`、`toArray`、`collect` 等）消费时；消费可能发生在另一个线程。
- 若直接把 `ThreadLocalRandom` 单例作为 generator 捕获，流消费时会读取“当时消费线程”的 `current()`（如果 generator 方法内部用 current 则还好），但 `AbstractSpliteratorGenerator` 需要的是一个 `RandomGenerator` 对象并调用其 `nextInt()`/`nextLong()`/`nextDouble()`；让 `PROXY` 的实现每次转发到 `ThreadLocalRandom.current()`，就能保证**哪个线程消费这个流，就用哪个线程的 TLRA 种子**，而不是在创建流时固定某个线程的种子。
- 这对并行流/线程池中传递流尤其重要：每个拆分任务所在的线程各自调用 `PROXY.nextInt()`，各自消耗自己的线程 seed，无需锁，也不会误用其他线程的序列。
- 反过来，流因此没有跨线程可复现性：同一流在单线程消费与 `parallel()` 消费得到的数字顺序/值都可能不同；而且无限流（`ints()` 无 `streamSize`）必须用 `limit` 截断，否则永远不会结束。

![ThreadLocalRandom 方法映射、流代理与边界](./img/threadlocalrandom-methods-bounds-sketch.svg)

<p style="text-align: center;">图 3. ThreadLocalRandom 方法边界：核心 nextInt()/nextLong() 分别走 mix32/mixMurmur64(nextSeed())，next(bits) 取 nextInt() 高 bits 位供 Random 的 boolean/float/double 等方法使用；带边界的 nextInt(bound) 委托 super，经 next(31) 进入 Random 的乘以高位/拒绝采样算法（最坏拒绝概率约 1/2）；流方法通过 ThreadLocalRandomProxy 延迟到消费线程调用 current()；底部列出 setSeed 拒绝、序列化 readResolve 返回当前线程单例、不可复现、非密码学安全以及 -Djava.util.secureRandomSeed 只改静态 seeder 初值等边界</p>

### Serialization and setSeed

虽然 `ThreadLocalRandom` 的设计是“静态单例”，但它通过 `Random` 间接 `Serializable`，源码仍维护序列化兼容字段：

```java
private static final long serialVersionUID = -5851777807851030925L;

private static final ObjectStreamField[] serialPersistentFields = {
    new ObjectStreamField("rnd", long.class),
    new ObjectStreamField("initialized", boolean.class),
};

private void writeObject(java.io.ObjectOutputStream s)
    throws java.io.IOException {
    java.io.ObjectOutputStream.PutField fields = s.putFields();
    fields.put("rnd", U.getLong(Thread.currentThread(), SEED));
    fields.put("initialized", true);
    s.writeFields();
}

private Object readResolve() {
    return current();
}
```

- 写出时，`rnd` 记录的是**写出线程当前的 seed**，`initialized` 写 true。
- 读回时 `readResolve()` 直接返回 `current()`，也就是**反序列化线程自己的 `ThreadLocalRandom` 静态单例**；不会把写出时的 `rnd` 恢复成读取线程的 seed，也不会保留旧的随机序列快照。因此不要用 Java 序列化来跨线程/跨进程传递随机序列或恢复随机状态。
- `setSeed` 在构造完成后永远抛 `UnsupportedOperationException`，所以“反序列化后设置种子复现”也不成立。

### Secure

`ThreadLocalRandom` 不是密码学安全的：

- 算法是公开的 64 位 Weyl + Murmur 混合，种子只来自静态 `seeder`（时间/纳秒混合）、递增 `SEEDER_INCREMENT` 和线程 `threadId`，知道大致初始化时间和线程 ID 就能预测输出。
- `-Djava.util.secureRandomSeed=true`（源码读取 `VM.getSavedProperty("java.util.secureRandomSeed")`）只在类初始化时用 `SecureRandom.getSeed(8)` 重置静态 `seeder` 的 8 至 64 位初值；之后的每个线程种子、每次 `nextSeed` 仍是普通 PRNG 运算，**不是**密码学安全随机数。
- 不要用 `ThreadLocalRandom` 生成密码、令牌、会话 ID、加密盐、验证码或任何对不可预测性有要求的场景；这些一律用 `java.security.SecureRandom`。

## SecureRandom

`java.security.SecureRandom` 与 `ThreadLocalRandom` 虽然都继承 `Random`，但目标完全相反：`Random`/`ThreadLocalRandom` 追求**统计均匀与性能/可复现**（`Random` 还有固定算法契约），`SecureRandom` 追求**不可预测性**。它内部不直接实现某个具体 PRNG，而是委托给安全 Provider 提供的 `SecureRandomSpi`：

- 通过 `SecureRandom.getInstance(algorithm, provider)` 或 `new SecureRandom()` 遍历已注册 Provider，选择支持对应算法的 `SecureRandomSpi` 实现；无参构造器选择默认算法/provider。
- 具体实现由 Provider 决定（JDK 自带的 SUN Provider 使用其默认安全随机算法，也可由其他 Provider 提供 DRBG、NativePRNG 等实现），算法细节和安全强度随 JDK 版本与配置变化，代码不应依赖某个具体输出序列。
- `setSeed(long)` / `setSeed(byte[])` 是**补充种子熵**，不会像 `Random.setSeed` 那样重置并得到确定序列；每次补充种子通常只是把新熵混入内部状态。
- 默认 `SecureRandom` 的弱强度实例适合一般场景；需要满足 FIPS/强安全配置时用 `SecureRandom.getInstanceStrong()`，但它可能因熵不足而阻塞，需评估启动/请求路径阻塞风险。
- `SecureRandom` 对象本身可能不是线程安全的（取决于 Provider 的 `SecureRandom.<algorithm> ThreadSafe` 属性），多线程共享时应确认线程安全属性或使用每线程实例/合适封装，不能因为“继承 Random 是线程安全的”就假定所有实现都无争用。

简表对比：

| 维度 | Random | ThreadLocalRandom | SecureRandom |
| :-- | :-- | :-- | :-- |
| 算法 | 48-bit LCG 固定契约 | SplittableRandom 风格 64-bit Weyl + Murmur | Provider 的 `SecureRandomSpi` |
| 周期 | \(2^{48}\) | \(2^{64}\) | 取决于算法 |
| 状态位置 | 对象内 `AtomicLong` | 每个 `Thread` 的字段 | 对象内 `SecureRandomSpi` 状态 |
| 多线程共享 | 线程安全但 CAS 争用 | 无共享争用（按调用线程取种子） | 视 Provider 线程安全属性而定 |
| 可设置种子/复现 | 是 | 否 | `setSeed` 仅补充熵，通常不可控 |
| 密码学安全 | 否 | 否 | 是（设计目标） |

## Summary

- `ThreadLocalRandom` 是 `final` 类，继承 `Random`，静态单例 `instance` 由 `current()` 返回；状态放在 `Thread` 实例的包私有字段 `threadLocalRandomSeed`（long）、`threadLocalRandomProbe`（int，0 表示未初始化）、`threadLocalRandomSecondarySeed`（int）中，通过 `Unsafe` 字段偏移访问。
- `current()` 检查当前线程 `PROBE == 0` 时调用 `localInit()`：从静态 `AtomicLong seeder` 取 `getAndAdd(SEEDER_INCREMENT)` 并经 `RandomSupport.mixMurmur64` 生成线程 seed；重新生成 probe（避开 0）；对虚拟线程，`JLA.currentCarrierThread()` 返回载体线程，虚拟线程拥有独立 seed，但 probe 与载体共享；载体未初始化时顺便生成载体 seed。
- `Thread.java` 中三个字段在 JDK 25 没有 `@Contended` 注解；热路径读/写当前线程 seed 使用普通 Unsafe get/put，不用 CAS；`seeder` 与 `probeGenerator` 只在线程首次初始化时访问。
- `nextSeed()` 计算 `r = oldSeed + (t.threadId() << 1) + GOLDEN_GAMMA`，写回并**返回新 seed**；每线程 gamma 为奇数且互不相同，保证 \(2^{64}\) 周期与统计质量。
- `nextInt()` 返回 `mix32(nextSeed())`；`nextLong()` 返回 `RandomSupport.mixMurmur64(nextSeed())`；`mix32` 是 64 位 Murmur3 finalizer 的高 32 位（省略不影响高半部的末次异或），`next(bits)` 为 `nextInt() >>> (32 - bits)`，供继承自 `Random` 的 `nextBoolean`/`nextFloat`/`nextDouble`/`nextBytes` 等使用。
- JDK 25 的带界方法委托 `super`：`nextInt(bound)` 走 `Random.nextInt(bound)`，调用 `next(31)`（即 `nextInt() >>> 1`），2 的幂用 `(bound * (long) r) >> 31`，非 2 的幂用 `u % bound` + int 溢出拒绝采样，最坏拒绝概率约 1/2；不再使用旧版 TLRA 的 `r &= m` / `u = r >>> 1` 代码。`nextInt(origin, bound)` 则走 `RandomGenerator` 默认实现 `RandomSupport.boundedNextInt`，取完整 `nextInt()` 32 位，2 的幂用 `(r & m) + origin`、非 2 的幂用 `u = r >>> 1` 拒绝采样；`nextLong` 带界重载同理走默认实现。
- `ints`/`longs`/`doubles` 流通过内部 `ThreadLocalRandomProxy` 把 `nextInt`/`nextLong`/`nextDouble` 延迟转发到消费线程的 `current()`，保证流跨线程惰性消费时使用消费线程的种子；流不可复现，无限流需 `limit`。
- `setSeed` 在构造完成后永远抛 `UnsupportedOperationException`（`initialized` 字段只为放行父类构造期间的调用）；`writeObject` 把当前线程 seed 写成 `rnd`，`readResolve()` 返回 `current()`，反序列化拿到的是当前线程单例而非保存序列。
- `ThreadLocalRandom` 非密码学安全；`-Djava.util.secureRandomSeed=true` 只在类初始化时给静态 `seeder` 换 8 字节 `SecureRandom.getSeed(8)` 初值，不会把 `nextX` 变成 CSPRNG；安全场景用 `SecureRandom`。

## Pitfalls Checklist

1. **必须使用 `ThreadLocalRandom.current().nextX(...)` 形态**：`current()` 返回的是静态单例，方法读写的是调用者线程的字段；把 `current()` 结果缓存到别的线程或跨线程约定“共享同一个序列”不符合 Javadoc 的仅当前线程调用约束，也得不到预期的顺序。
2. **不能用它复现随机序列**：`setSeed` 构造完成后恒抛 `UnsupportedOperationException`，种子来自时间/`seeder`/`threadId`；测试需要固定序列时注入 `Random`（`new Random(seed)`）或 `SplittableRandom`。
3. **它不是线程安全的“共享 PRNG”**：线程隔离来自每个线程自己的 `Thread` 字段；同一个线程内连续调用共享同一 seed 流，但不同线程之间不共享序列，也不提供跨线程同步保证。
4. **不要用 Java 序列化传递或恢复随机状态**：`writeObject` 虽然写出 `rnd`，`readResolve()` 却返回 `current()`；反序列化结果总是当前线程的静态单例，写出时的 seed 不会恢复。
5. **不要把它用于安全敏感场景**：`-Djava.util.secureRandomSeed=true` 只改静态 `seeder` 初值，不改变算法可预测性与 64 位状态；令牌、密钥、盐、验证码用 `SecureRandom`。
6. **`nextInt(bound)` 可能多次消耗 seed**：非 2 的幂会拒绝采样，最坏（如 `bound = 2^30 + 1`）拒绝概率约 1/2，期望调用 2 次 `next(31)`；性能敏感路径如果对固定 bound 有要求，可选 2 的幂上界或 `nextLong` 后自行缩放，但要评估偏差。
7. **`bound <= 0` 抛 `IllegalArgumentException`**：`nextInt(bound)` 要求 `bound > 0`；`nextInt(origin, bound)` 要求 `origin < bound`；`nextLong(bound)` 同理要求正上界。
8. **JDK 25 的 `nextInt(bound)` 不再走旧 TLRA 算法**：旧资料中的 `int r = mix32(nextSeed()); r &= m; u = mix32(nextSeed()) >>> 1;` 已不适用；当前源码是 `super.nextInt(bound)` → `next(31)` → `Random` 的乘法高位/拒绝采样，阅读源码时不要混淆。
9. **`nextDouble()` 等会消耗多次 `nextSeed()`**：`nextDouble()` 组合 `next(26)` 与 `next(27)`，需要两次 `nextInt()`（两次 `nextSeed`）；`nextFloat()` 一次 `next(24)`；`nextBytes` 每 4 字节一次 `nextInt()`。若业务假设“一次 API 调用只推进一次 seed”，在可复现模拟/测试中会算错序列。
10. **流是惰性的，跨线程消费用消费线程的种子**：`current().ints()` 返回的流通过 `PROXY` 在消费时调用 `current()`；创建线程和消费线程不同时，结果取决于消费线程。无限流 `ints()`/`longs()`/`doubles()` 必须 `limit`，并行流结果顺序不可复现。
11. **虚拟线程共享载体 probe，但不要误以为共享 seed**：`localInit` 中虚拟线程有独立 `SEED`（以及必要时顺便初始化载体 seed），只是 `PROBE` 写到载体并复用之；`getProbe()`/`advanceProbe()` 操作载体线程的 PROBE；修改/依赖 probe 的代码要考虑同一载体上多虚拟线程看到同一哈希值。
12. **`Thread.java` 字段在 JDK 25 没有 `@Contended`**：不要把旧版文章里的 `@Contended("tlr")` 当成当前源码；字段的无竞争收益来自每线程各自持有，而不是字段注解。
13. **`probe` 为 0 仅表示未初始化**：`localInit()` 生成 probe 时若 `probeGenerator.addAndGet(...)` 为 0 会改成 1；不要在自己的代码中用 `0` 作为合法 probe 或覆盖 `threadLocalRandomProbe`。
14. **不要依赖 `seeder` 初值/时序做安全或确定性假设**：`seeder` 是静态 `AtomicLong`，初值由当前时间与纳秒混合（可被 `java.util.secureRandomSeed` 覆盖）；不同 JVM 启动、不同线程 id 分配顺序都会改变序列。
15. **高频调用 `nextGaussian()` 注意单例锁**：JDK 25 的 `ThreadLocalRandom.java` 实际没有覆写 `nextGaussian()`，它继承 `Random` 的 `public synchronized double nextGaussian()`（内部通过被 TLRA 覆写的 `nextDouble()` 取随机数）。`synchronized` 锁的是静态单例 `instance`，多线程高频调用高斯分布会在这个方法上串行化；高并发场景应评估使用 `RandomGenerator` 默认/自实现的 ziggurat 方法或其他方案，不要把类注释里“使用 ziggurat”的说明当成源码已覆写。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md)
- [Atomic](/docs/CS/Java/JDK/Concurrency/Atomic.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [CompletableFuture](/docs/CS/Java/JDK/Concurrency/CompletableFuture.md)
- [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)

## References

1. [OpenJDK jdk25u: ThreadLocalRandom.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/ThreadLocalRandom.java)
2. [OpenJDK jdk25u: Thread.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/Thread.java)
3. [OpenJDK jdk25u: Random.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/Random.java)
4. [OpenJDK jdk25u: RandomSupport.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/jdk/internal/util/random/RandomSupport.java)
5. [OpenJDK jdk25u: RandomGenerator.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/random/RandomGenerator.java)
6. [Java SE 25 API: java.util.concurrent.ThreadLocalRandom](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadLocalRandom.html)