## Introduction

`VarHandle` 是 `java.lang.invoke` 下的一种**类型安全的变量引用**：它把「定位一个变量所需的坐标」与「以什么内存语义读写这个变量」拆成两个正交维度——前者是 `varType` 与 `coordinateTypes`，后者是 31 个访问模式（`AccessMode`）。它随 **JDK 9（JEP 193: Variable Handles）** 引入，目标是用标准 API 取代 `sun.misc.Unsafe` 里的字段偏移、数组基址和 `getIntVolatile` 一类零散操作，同时让 `java.util.concurrent.atomic`、`CompletableFuture`、`Exchanger` 等并发组件不必各自维护一套反射或 `Unsafe` 代码。

JEP 193 的动机很直接。在 VarHandle 之前，想对「自己类里的单个字段」做原子或有界操作，通常只有三条路，每条都有明显代价：

- 包一层 `AtomicInteger`：多一层对象间接、多一个并发状态，还改变字段布局；
- 用 `FieldUpdater`：基于反射，类型检查与访问检查在运行期重复做，开销常常大于操作本身；
- 直接上 [Unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)：没有类型安全、不可移植、不受支持，却因为能落到 intrinsic 而被大量复制。

JEP 193 为此提出四个目标：**Safety**（不会把 JVM 拖进损坏的内存状态，字段只能写入可转型的值，数组下标不能越界）、**Integrity**（遵守与 `getfield`/`putfield` 相同的访问规则，`final` 字段不能写）、**Performance**（生成码与等价的 `Unsafe` 操作基本一致）、**Usability**（API 比 `Unsafe` 完整、可理解）。这四点决定了下文会反复出现的两条设计线索：**运行时签名多态**解决「一份 API 如何覆盖任意字段类型与坐标类型」，**模板生成的实现子类 + 静态成员名**解决「调用如何落到零间接的 `Unsafe` 操作」。

> 本文事实以 **JDK 25（`jdk-25.0.5-ga`）** 源码核实：`java.lang.invoke.VarHandle`、`VarForm`、`VarHandles`、`MethodHandles`、`MethodHandleNatives`、`Invokers`、`VarHandleGuards`、`X-VarHandle.java.template`、`X-VarHandleByteArrayView.java.template`，以及 HotSpot 的 `linkResolver.cpp`、`rewriter.cpp`、`methodHandles.cpp`、`systemDictionary.cpp`。旧页面写的 `jdk-25+36` 不再作为核对基线。

## Architecture

JDK 25 中 `VarHandle` 的声明与几个关键字段如下（`VarHandle.java` 节选）：

```java
public abstract sealed class VarHandle implements Constable
    permits IndirectVarHandle, LazyInitializingVarHandle, SegmentVarHandle,
            VarHandleByteArrayAsChars.ByteArrayViewVarHandle,
            VarHandleByteArrayAsDoubles.ByteArrayViewVarHandle,
            VarHandleByteArrayAsFloats.ByteArrayViewVarHandle,
            VarHandleByteArrayAsInts.ByteArrayViewVarHandle,
            VarHandleByteArrayAsLongs.ByteArrayViewVarHandle,
            VarHandleByteArrayAsShorts.ByteArrayViewVarHandle,
            VarHandleBooleans.Array,
            VarHandleBooleans.FieldInstanceReadOnly,
            VarHandleBooleans.FieldStaticReadOnly,
            // ... 其余基础类型与 Reference 的 Array / FieldInstanceReadOnly / FieldStaticReadOnly
{
    final VarForm vform;
    final boolean exact;

    @Stable
    MethodType[] methodTypeTable;

    @Stable
    MethodHandle[] methodHandleTable;
}
```

`sealed` 直接表达了「用户不能继承 `VarHandle`」；`permits` 列出 **36 个包级私有实现类**，可以按职责归成四类：

| 实现家族 | 数量 | 作用 |
| --- | --- | --- |
| 字段/数组实现 `VarHandle<Type>s` | 9 种类型 × 3 种形态 = 27 | `Array`、`FieldInstanceReadOnly`、`FieldStaticReadOnly`，写入能力由子类 `FieldInstanceReadWrite` / `FieldStaticReadWrite` 提供 |
| 字节视图 `VarHandleByteArrayAs<Type>s` | 6 | `ByteArrayViewVarHandle` 抽象基类 + `ArrayHandle`（`byte[]`）+ `ByteBufferHandle`（`ByteBuffer`） |
| 内存段 `SegmentVarHandle` | 1 | FFM `MemorySegment` 视图，委托模板生成的 `VarHandleSegmentAs<Type>s` |
| 间接/延迟包装 | 2 | `IndirectVarHandle`（适配器）、`LazyInitializingVarHandle`（静态字段类初始化屏障） |

![VarHandle 三层结构](./img/varhandle-layers-sketch.svg)
<p style="text-align: center;">图 1. VarHandle 的三层结构：公开的 sealed API 与 31 个签名多态方法之下，是每个实现类各自持有的 VarForm 静态成员表；调用最终落到模板生成的静态方法，再进入 Unsafe 或 ScopedMemoryAccess。</p>

理解这张图要抓住一个关键点：**`VarHandle` 对象本身几乎不保存业务状态**。它只保存 `vform`（这张句柄支持的实现类与访问模式表）、`exact` 标志，以及按需填充的 `methodTypeTable` / `methodHandleTable` 缓存。真正的「这个字段在哪个偏移、这个数组的基址和步长是多少、字节序是什么」都放在各实现子类的 `final` 字段里。因此 VarHandle 是不可变的；创建后唯一会变化的是懒加载的解析缓存。

### Coordinate Types and Access Mode Types

一个 `VarHandle` 由三样信息刻画：

- **变量类型（varType）** `T`：被访问变量的类型；
- **坐标类型（coordinateTypes）** `CT1, ..., CTn`：定位变量所需要的表达式类型。实例字段的坐标是接收者，数组元素的坐标是「数组 + 下标」，静态字段没有坐标；
- **访问模式（AccessMode）**：读、写、CAS、数值更新、位运算更新，以及各自的内存排序变体。

例如：

```java
String[] sa = new String[16];
VarHandle avh = MethodHandles.arrayElementVarHandle(String[].class);
// 坐标类型是 (String[], int)，变量类型是 String
boolean r = avh.compareAndSet(sa, 10, "expected", "new");
```

`accessModeType(AccessMode)` 把这三者组合成一个 `MethodType`。`VarHandle.AccessType` 只有 5 个枚举值，它们决定参数模板（源码里的 `AccessType.accessModeType`）：

| `AccessType` | 形式 | 例子 |
| --- | --- | --- |
| `GET` | `(CT1, ..., CTn) -> T` | `get`、`getVolatile`、`getAcquire` |
| `SET` | `(CT1, ..., CTn, T) -> void` | `set`、`setVolatile`、`setRelease` |
| `COMPARE_AND_SET` | `(CT1, ..., CTn, T, T) -> boolean` | `compareAndSet`、`weakCompareAndSet*` |
| `COMPARE_AND_EXCHANGE` | `(CT1, ..., CTn, T, T) -> T` | `compareAndExchange` 及其 Acquire/Release 变体 |
| `GET_AND_UPDATE` | `(CT1, ..., CTn, T) -> T` | `getAndSet`、`getAndAdd`、`getAndBitwiseOr` 等 |

`AccessMode` 一共 **31 个**，不是简单的「读写 × 4 种排序」因为 `compareAndSet` 没有 Acquire/Release 变体，而 `weakCompareAndSet` 独有 `Plain` 变体。完整清单见下文「Access Modes and Memory Effects」。

`varType()` 与 `coordinateTypes()` 也不是单独存储的，它们从访问模式类型反推：

```java
public Class<?> varType() {
    MethodType typeSet = accessModeType(AccessMode.SET);
    return typeSet.parameterType(typeSet.parameterCount() - 1);
}

public List<Class<?>> coordinateTypes() {
    MethodType typeGet = accessModeType(AccessMode.GET);
    return typeGet.parameterList();
}
```

### VarForm and AccessDescriptor

`VarForm` 是「一个 VarHandle 实现类支持哪些访问模式」的静态描述表。它的核心字段如下（`VarForm.java`）：

```java
final class VarForm {
    final Class<?> implClass;
    final @Stable MethodType[] methodType_table;
    final @Stable MemberName[] memberName_table;
    MethodType[] methodType_V_table;
}
```

构造时 `initMethodTypes` 会把 `varType` 和坐标类型先用 `MethodTypeForm.canonicalize(..., ERASE)` 擦除，再生成 5 种 `AccessType` 对应的 `MethodType`，填入 `methodType_table`。所以表里存的是**擦除后的方法类型**（引用统一为 `Object`），这正好与 `VarHandleGuards` 直接路径里的 `methodType_table[ad.type] == ad.symbolicMethodTypeErased` 比较对应。

`memberName_table` 有 31 个槽位，对应 31 个 `AccessMode`。它不预先填充，而是在第一次访问某个模式时由 `resolveMemberName(int mode)` 解析：

```java
@DontInline
MemberName resolveMemberName(int mode) {
    AccessMode value = AccessMode.valueFromOrdinal(mode);
    String methodName = value.methodName();
    MethodType type = methodType_table[value.at.ordinal()].insertParameterTypes(0, VarHandle.class);
    return memberName_table[mode] = MethodHandles.Lookup.IMPL_LOOKUP
        .resolveOrNull(REF_invokeStatic, implClass, methodName, type);
}
```

这里有三个值得注意的实现细节：

1. 解析的是 `implClass` 里的**静态方法**，引用类型是 `REF_invokeStatic`，第一个形式参数固定是 `VarHandle`，之后才是坐标和值参数；
2. 用 `Lookup.IMPL_LOOKUP` 绕过公开访问检查，因为这个方法是 JDK 内部基础设施；
3. 如果实现类没有这个访问模式（例如只读字段没有 `set`），`resolveOrNull` 返回 `null` 并缓存 `null`；`getMemberName` 看到 `null` 后抛出 `UnsupportedOperationException`，`isAccessModeSupported` 则通过 `getMemberNameOrNull` 返回 `false`。

`VarHandle.AccessDescriptor` 则是**一次调用点**的描述符，由 `MethodHandleNatives.varHandleOperationLinkerMethod` 在链接时构造：

```java
static final class AccessDescriptor {
    final MethodType symbolicMethodTypeExact;   // 调用点的精确符号类型
    final MethodType symbolicMethodTypeErased;  // 擦除引用后的类型
    final MethodType symbolicMethodTypeInvoker; // 第一个参数插入 VarHandle 后的 invoker 类型
    final Class<?> returnType;
    final int type;  // AccessType.ordinal()
    final int mode;  // AccessMode.ordinal()
}
```

`methodType_V_table` 是给返回 `void` 的访问模式（`SET`）准备的一份 `void` 返回类型变体；`VarHandleGuards` 在 void 分支里会先比较普通方法类型，再比较 `getMethodType_V(ad.type)`，避免为了 `void` 再创建一套独立的 guard 方法。

## Invocation Path

### Signature Polymorphic Calls

`VarHandle` 的 31 个访问模式方法在源码里都长这样（以 `get` 为例）：

```java
public final native
@MethodHandle.PolymorphicSignature
@IntrinsicCandidate
Object get(Object... args);
```

它们不是普通 Java 方法：`final` 表示不能覆写，`native` 表示没有 Java 方法体，`@MethodHandle.PolymorphicSignature` 告诉 javac 这是一个**签名多态**方法。javac 编译调用点时：

- 源码层面看起来可以传任意参数、返回值可以强转成任意类型；
- 但编译成字节码时，编译器把**实际参数类型**写进 `invokevirtual` 的符号类型描述符，并且**不做方法调用转换**——参数按自身未转换的类型压栈；
- 返回类型由强转或使用上下文决定；若调用表达式没有强转，则使用 `Object`；若只是语句，则使用 `void`。

例如 `vh.compareAndSet(holder, 0, 1)` 编译成 `invokevirtual VarHandle.compareAndSet:(LHolder;II)Z`，而不是 `([Ljava/lang/Object;)Ljava/lang/Object;`。这正是它与普通 `invokedynamic`/`MethodHandle` 调用容易混淆的地方：两者都使用签名多态，但 `VarHandle` 在 JVM 里走的是 `invokehandle` 链接路径，并使用 `AccessDescriptor` 作为 call-site appendix。

### HotSpot Linking

第一次执行到这条 `invokevirtual` 时，HotSpot 不会去找 `VarHandle` 里那个 `([Ljava/lang/Object;)Ljava/lang/Object;` 的 native 方法体。实际链路是：

1. `rewriter.cpp` 在类链接时识别出 `java/lang/invoke/VarHandle` 上的签名多态方法名，把 `invokevirtual` 改写为内部字节码 `invokehandle`，并为调用点预留 appendix 槽位；
2. `LinkResolver::lookup_polymorphic_method` 找到 intrinsic id `_invokeGeneric`，调用 `SystemDictionary::find_method_handle_invoker`；
3. HotSpot 通过 JNI 回转 Java：`MethodHandleNatives.linkMethod` → `linkMethodImpl` → `varHandleOperationLinkerMethod`；
4. `varHandleOperationLinkerMethod` 从方法名查出 `AccessMode`，构造 `AccessDescriptor(mtype, ak.at.ordinal(), ak.ordinal())` 作为 appendix，然后尝试解析与调用点形状匹配的 `VarHandleGuards.guard_<signature>` 静态方法；
5. 如果匹配不到 guard 方法（例如经过适配器后坐标数量超出 guard 模板，或 `java.lang.invoke.VarHandle.VAR_HANDLE_GUARDS=false`），回退到 `Invokers.varHandleInvokeLinkerMethod(mtype)` 生成的 LambdaForm 链接器。

`VarHandleGuards` 是构建期由 `VarHandles.GuardMethodGenerator` 生成的类，JDK 25 源码中共有 **117 个** `guard_*` 静态方法，覆盖 5 种坐标形状（`Object`、无坐标、`Object,int`、`Object,long`、`Object,long,long`）与 6 种返回形态（`Object/int/long/float/double/void`）及不同访问类型。它的 direct fast path 在 `VarHandleGuards.java` 里非常直白（以 `guard_L_L` 为例）：

```java
static final Object guard_L_L(VarHandle handle, Object arg0,
                              VarHandle.AccessDescriptor ad) throws Throwable {
    boolean direct = handle.checkAccessModeThenIsDirect(ad);
    if (direct && handle.vform.methodType_table[ad.type] == ad.symbolicMethodTypeErased) {
        Object r = MethodHandle.linkToStatic(handle, arg0,
                                             handle.vform.getMemberName(ad.mode));
        return ad.returnType.cast(r);
    } else {
        MethodHandle mh = handle.getMethodHandle(ad.mode);
        return mh.asType(ad.symbolicMethodTypeInvoker)
                 .invokeBasic(handle.asDirect(), arg0);
    }
}
```

这两条分支浓缩了整个 VarHandle 调用模型：

- **direct 快路径**：`handle` 是直接实现类，调用点符号类型擦除后与 `vform.methodType_table[ad.type]` 完全一致时，不再通过 `MethodHandle` 对象，而是 `MethodHandle.linkToStatic` 直接跳到 `vform.getMemberName(ad.mode)` 指向的静态实现方法；
- **fallback 慢路径**：走 `getMethodHandle(ad.mode)` 取出懒缓存的 `MethodHandle`，按 `ad.symbolicMethodTypeInvoker` 做 `asType` 适配，再 `invokeBasic`。适配器 `IndirectVarHandle`、类型不完全匹配的调用点以及未命中 guard 模板的调用点都走这里。

`checkAccessModeThenIsDirect` 本身有两层逻辑：

```java
@ForceInline
boolean checkAccessModeThenIsDirect(VarHandle.AccessDescriptor ad) {
    if (exact && accessModeType(ad.type) != ad.symbolicMethodTypeExact) {
        throwWrongMethodTypeException(ad);
    }
    // return true unless overridden in an IndirectVarHandle
    return true;
}
```

`IndirectVarHandle` 覆写它，在调用 `super` 完成 exact 检查后**总是返回 false**，因为间接句柄没有可直接链接的静态实现方法；它必须走 `getMethodHandle`，由 `getMethodHandleUncached` 根据 `handleFactory` 现场构造适配后的 `MethodHandle`。`LazyInitializingVarHandle` 则不需要覆写这个方法：静态字段的模板方法开头会调用 `ob.target()`，在 `LazyInitializingVarHandle` 上触发 `ensureInitialized()`，从而在执行 `Unsafe` 访问之前完成声明类的初始化。

### Invokers Fallback Path

如果 guard 不适用，`Invokers.varHandleMethodInvokerHandleForm` 或 `varHandleMethodGenericLinkerHandleForm` 会生成 LambdaForm。前者用于 `MethodHandles.varHandleInvoker` / `varHandleExactInvoker`，其中 `checkVarHandleGenericType` 的逻辑是：

```java
@ForceInline
static MethodHandle checkVarHandleGenericType(VarHandle handle, VarHandle.AccessDescriptor ad) {
    if (handle.hasInvokeExactBehavior() && handle.accessModeType(ad.type) != ad.symbolicMethodTypeExact) {
        throw newWrongMethodTypeException(...);
    }
    MethodHandle mh = handle.getMethodHandle(ad.mode);
    if (mh.type() != ad.symbolicMethodTypeInvoker) {
        return mh.asType(ad.symbolicMethodTypeInvoker);
    }
    return mh;
}
```

也就是说，**默认（invoke behavior）** 的 VarHandle 访问模式方法允许在运行时做引用强转、装箱/拆箱、基本类型拓宽等与 `MethodHandle.asType` 等价的适配；只有调用 `withInvokeExactBehavior()` 得到 `exact=true` 的句柄后，符号类型描述符才必须与 `accessModeType(ad.type)` **完全相等**，否则抛 `WrongMethodTypeException`。这一点是 JDK 16 引入的行为，不是 JEP 193 最初的默认语义。

![VarHandle 调用链接与分发路径](./img/varhandle-invoke-path-sketch.svg)
<p style="text-align: center;">图 2. 一次 VarHandle 访问的完整路径：javac 保留调用点符号描述符，HotSpot 改写为 invokehandle 并生成 AccessDescriptor，默认链接到 VarHandleGuards 的 direct 静态跳转，适配器/类型不匹配/超模板形状才回落到 MethodHandle 或 LambdaForm。</p>

### Why Reflective Invocation Fails

一个常见误解是「既然访问模式方法声明成 `native`，那总能用 `Method.invoke` 调」。事实恰好相反：HotSpot 在 `methodHandles.cpp` 中把 `VarHandle` 所有访问模式 native 方法统一登记到 `VH_UOE`：

```cpp
JVM_ENTRY(jobject, VH_UOE(JNIEnv* env, jobject vh, jobjectArray args)) {
  THROW_MSG_NULL(vmSymbols::java_lang_UnsupportedOperationException(),
                 "VarHandle access mode methods cannot be invoked reflectively");
  return nullptr;
}
JVM_END
```

反射拿到的 `Method` 只能看到声明签名 `([Ljava/lang/Object;)Ljava/lang/Object;`，无法携带调用点的符号类型描述符，因此 JVM 直接拒绝。需要以反射/动态方式调用 VarHandle 时，正确入口是 `vh.toMethodHandle(AccessMode)` 或 `MethodHandles.varHandleInvoker` / `varHandleExactInvoker`；它们会生成绑定好 `AccessDescriptor` 的 `MethodHandle`。

## Access Modes and Memory Effects

### The 31 Access Modes

按 JDK 25 的 `AccessMode` 枚举顺序与语义可以整理成下表。`默认` 一列表示不带后缀的方法；除了读写四种排序模式外，原子更新方法的默认版本使用 **volatile** 语义（即读侧 `getVolatile`、写侧 `setVolatile`）。

| 类别 | 方法 | 内存语义 | 备注 |
| --- | --- | --- | --- |
| 读写 | `get` / `set` | plain | 仅引用和 ≤32 位基本类型保证按位原子；不施加跨线程排序 |
| 读写 | `getOpaque` / `setOpaque` | opaque | 按位原子，且对**同一变量**的访问相干有序；不与其他变量建立 happens-before |
| 读写 | `getAcquire` / `setRelease` | acquire / release | 与匹配的 release/acquire 建立同步关系 |
| 读写 | `getVolatile` / `setVolatile` | volatile | 读侧 acquire + 写侧 release，且 volatile 读写进入同步顺序 |
| CAS | `compareAndSet` | 默认 volatile 读写 | 只有这一个 CAS 方法，没有 Acquire/Release 变体 |
| CAS | `compareAndExchange` | 默认 volatile 读写 | 返回**见证值（witness value）**，不是 boolean |
| CAS | `compareAndExchangeAcquire` | acquire 读 / plain 写 | 读侧 acquire，写侧 plain |
| CAS | `compareAndExchangeRelease` | plain 读 / release 写 | 读侧 plain，写侧 release |
| 弱 CAS | `weakCompareAndSetPlain` | 读 plain / 写 plain | 可能伪失败；**不建立 happens-before** |
| 弱 CAS | `weakCompareAndSet` | 默认 volatile 读写 | 可能伪失败；默认版本两侧为 volatile 语义 |
| 弱 CAS | `weakCompareAndSetAcquire` | acquire 读 / plain 写 | 可能伪失败 |
| 弱 CAS | `weakCompareAndSetRelease` | plain 读 / release 写 | 可能伪失败 |
| 原子更新 | `getAndSet`、`getAndSetAcquire`、`getAndSetRelease` | 默认 volatile；Acquire/Release 变体按读/写侧拆分 | 返回旧值 |
| 数值更新 | `getAndAdd`、`getAndAddAcquire`、`getAndAddRelease` | 默认 volatile；Acquire/Release 变体按读/写侧拆分 | 仅数值类型，见下 |
| 位运算更新 | `getAndBitwiseOr/And/Xor` 及各自 Acquire/Release | 默认 volatile；Acquire/Release 变体按读/写侧拆分 | 支持整数类型与 `boolean`；`boolean` 做逻辑运算 |

计数：8 个读写 + 1 个 `compareAndSet` + 3 个 `compareAndExchange` + 4 个弱 CAS + 3 个 `getAndSet` + 3 个 `getAndAdd` + 9 个位运算更新 = **31**。源码中 `AccessMode.COUNT = GET_AND_BITWISE_XOR_ACQUIRE.ordinal() + 1`，并在静态初始化里断言等于 `values().length`。

![VarHandle 访问模式与内存序阶梯](./img/varhandle-access-modes-sketch.svg)
<p style="text-align: center;">图 3. 31 个访问模式的语义阶梯：plain → opaque → acquire/release → volatile，CAS 家族与更新/位运算各自的默认排序，以及静态 fences 和类型限制。</p>

不同 VarHandle 支持的模式并不相同：

- 普通可写字段/数组支持所有适用的 CAS、更新与位运算模式；
- **`final` 字段**创建出来的 VarHandle 是 read-only 子类，只支持读模式；写、CAS、更新模式调用时抛 `UnsupportedOperationException`；
- `byte[]` 的 `byteArrayViewVarHandle` **只支持 plain `get` 和 `set`**，其他模式抛 `UnsupportedOperationException`；
- `ByteBuffer` 的 `byteBufferViewVarHandle` 对 **堆内缓冲区**只支持 plain `get`/`set`，对原子模式的访问会抛 `IllegalStateException`；对**直接缓冲区**还要求按类型大小对齐，未对齐时原子模式同样抛 `IllegalStateException`；
- `SegmentVarHandle` 按底层 `MemoryLayout` 的布局、对齐与 session 生命周期检查。

### Type Support in Generated Implementations

模板生成器 `X-VarHandle.java.template` 在构建配置 `GensrcVarHandles.gmk` 中按类型打开不同能力开关，这决定了「哪些类型支持 `getAndAdd` / 位运算」：

```make
$1_ARGS += -KCAS
ifneq ($$(findstring $$($1_Type), Byte Short Char Int Long Float Double), )
  $1_ARGS += -KAtomicAdd
endif
ifneq ($$(findstring $$($1_Type), Boolean Byte Short Char Int Long), )
  $1_ARGS += -KBitwise
endif
```

因此：

- `getAndAdd` 及其变体支持 `byte`、`short`、`char`、`int`、`long`、`float`、`double`，不支持 `boolean` 与引用类型；
- 位运算更新支持 `boolean`、`byte`、`short`、`char`、`int`、`long`，不支持 `float`、`double` 与引用类型；
- CAS / 读写模式支持 9 种类型（含 `Reference` 与 `boolean`）。

这些模式在模板实现里几乎一对一地落到 `jdk.internal.misc.Unsafe`：

```java
static boolean compareAndSet(VarHandle ob, Object holder, int expected, int value) {
    FieldInstanceReadWrite handle = (FieldInstanceReadWrite) ob;
    return UNSAFE.compareAndSetInt(Objects.requireNonNull(handle.receiverType.cast(holder)),
                                   handle.fieldOffset, expected, value);
}
```

`get` / `getVolatile` / `getOpaque` / `getAcquire` 分别落到 `UNSAFE.getInt`、`getIntVolatile`、`getIntOpaque`、`getIntAcquire`；写侧对应 `putInt*`。在较新的 JDK 中 `Unsafe` 本身是 `jdk.internal.misc` 的实现细节，公开 API 侧不再允许 `sun.misc.Unsafe` 直接使用；VarHandle 是这套操作的标准门面。

### Atomicity and Ordering Details

下面几条是读源码和 Javadoc 时最容易混淆的边界：

1. **访问模式覆盖字段声明**。字段声明为 `volatile`，但用 `vh.get(...)`（plain 模式）访问，就按 plain 语义执行；混合使用不同访问模式时，JMM 允许看到与直觉不同的结果。声明上的 `volatile` 不会自动向上提升 VarHandle 访问模式的排序。
2. **plain 的原子性不是无条件 64 位**。`get` / `set` 只对引用与 ≤32 位基本类型保证按位原子；在 32 位平台上对 `long` / `double` 的 plain 访问不保证原子，这对应 JLS 17.7 的 non-atomic 64-bit 规则。`getOpaque` 及以上模式对所有支持的类型提供原子访问。
3. **`compareAndSet` 的返回值是 boolean，`compareAndExchange` 的返回值是见证值**。后者在失败时返回读到的当前值，适合在重试循环里少做一次读取；`compareAndExchange*` 对相等判断使用 `==`（引用）或按位比较（浮点原始位，见下）。
4. **弱 CAS 的「弱」在失败语义**。`weakCompareAndSet*` 即使见证值等于预期值也可能伪失败，通常因为内存竞争；失败时不能据此推断当前值不等于预期值。`weakCompareAndSetPlain` 只适合与排序无关的统计或提示性更新。
5. **浮点比较按原始位**。`float` / `double` 的 CAS 与交换使用 `Float.floatToRawIntBits` / `Double.doubleToRawLongBits` 的位表示进行比较，因此 `+0.0` 与 `-0.0`、不同 NaN 位模式都被视为不同的位模式；不要把 `==` 的浮点直觉套到 CAS 上。
6. **`boolean` 位运算做逻辑运算**。`getAndBitwiseAnd` 对 `boolean` 是逻辑与，`getAndBitwiseOr` 是逻辑或，`getAndBitwiseXor` 是逻辑异或；源码注释明确说明只有非整型的 `boolean` 会走 logical 分支，其余整数类型走位运算。

### Memory Fences

除了 31 个访问模式方法，`VarHandle` 还提供 5 个静态 fence 方法，定位是 `Unsafe` 非标准 fence 的标准替代：

| 方法 | 语义 | 源码落点 |
| --- | --- | --- |
| `fullFence()` | fence 前后的 load/store 不能重排 | `UNSAFE.fullFence()` |
| `acquireFence()` | fence 前的 load 不能与 fence 后的 load/store 重排 | `UNSAFE.loadFence()` |
| `releaseFence()` | fence 前的 load/store 不能与 fence 后的 store 重排 | `UNSAFE.storeFence()` |
| `loadLoadFence()` | fence 前的 load 不与 fence 后的 load 重排 | `UNSAFE.loadLoadFence()` |
| `storeStoreFence()` | fence 前的 store 不与 fence 后的 store 重排 | `UNSAFE.storeStoreFence()` |

Javadoc 的 `@apiNote` 把它们的语义对照到 C11 的 `atomic_thread_fence(memory_order_seq_cst / acquire / release)`，并提醒这忽略了 C/C++ 与 Java 内存模型之间的一些差别。实现上 `VarHandle` 仍然只是把调用委托给 `jdk.internal.misc.Unsafe`：

```java
@ForceInline
public static void fullFence() {
    UNSAFE.fullFence();
}
```

`VarHandle` 源码还保留了用于替换 `vform` 的 `updateVarForm`，它用一次 `putReference + fullFence` 发布新的 `VarForm`（JDK 25 的 `java.base` 中目前未见调用点，但 fence 用法本身与 `Unsafe` 实现一致）：

```java
final void updateVarForm(VarForm newVForm) {
    if (vform == newVForm) return;
    UNSAFE.putReference(this, VFORM_OFFSET, newVForm);
    UNSAFE.fullFence();
}
```

在 x86-TSO 上，load-acquire / store-release 通常不需要额外的内存屏障指令（硬件模型已保证相应顺序），`fullFence` 才需要 `lock` 前缀或 `mfence` 级别的开销；这也是「无竞争同步几乎免费」的硬件基础之一。但不要把 x86 的便宜当成所有架构的保证：ARM/POWER 等弱内存模型上，release/acquire 会生成真正的屏障或带序指令。

## Factories and Implementation Selection

### Lookup Factory and Access Checks

实例字段与静态字段通过 `MethodHandles.Lookup` 查找：

```java
public VarHandle findVarHandle(Class<?> recv, String name, Class<?> type)
        throws NoSuchFieldException, IllegalAccessException {
    MemberName getField = resolveOrFail(REF_getField, recv, name, type);
    MemberName putField = resolveOrFail(REF_putField, recv, name, type);
    return getFieldVarHandle(REF_getField, REF_putField, recv, getField, putField);
}
```

`getFieldVarHandleCommon` 的访问检查有一个刻意的不对称：

```java
checkField(getRefKind, refc, getField);

if (!putField.isFinal()) {
    // A VarHandle does not support updates to final fields ...
    checkField(putRefKind, refc, putField);
}
```

读访问检查必须通过；写访问检查只有在字段不是 `final` 时才做，因为 `final` 字段根本不会生成可写实现类。随后调用 `VarHandles.makeFieldHandle(getField, refc, allowedModes == TRUSTED && !getField.isTrustedFinalField())`：普通 `Lookup` 的 `allowedModes` 不是 `TRUSTED`，所以即使是同一类里的 `final` 字段也得到只读句柄；`IMPL_LOOKUP` 可写非 trusted-final 字段，但 record 组件、隐藏类字段等 trusted final 仍只读。

受保护（`protected`）字段还会触发 receiver 收窄：若 `restrictProtectedReceiver` 为真，`refc` 被替换为 `lookupClass()`，并要求 `lookupClass` 是字段声明类的子类；这让 `Lookup` 不能借 `protected` 字段句柄访问任意父类实例。

### Field Handles

`VarHandles.makeFieldHandle` 的逻辑可以概括为「先取偏移，再按类型和是否只读选子类」：

```java
static VarHandle makeFieldHandle(MemberName f, Class<?> refc, boolean isWriteAllowedOnFinalFields) {
    if (!f.isStatic()) {
        long foffset = MethodHandleNatives.objectFieldOffset(f);
        Class<?> type = f.getFieldType();
        if (!type.isPrimitive()) {
            return maybeAdapt(f.isFinal() && !isWriteAllowedOnFinalFields
                    ? new VarHandleReferences.FieldInstanceReadOnly(refc, foffset, type)
                    : new VarHandleReferences.FieldInstanceReadWrite(refc, foffset, type));
        }
        else if (type == boolean.class) { ... }
        // byte / short / char / int / long / float / double 同理
    } else {
        Class<?> decl = f.getDeclaringClass();
        VarHandle vh = makeStaticFieldVarHandle(decl, f, isWriteAllowedOnFinalFields);
        return maybeAdapt((UNSAFE.shouldBeInitialized(decl) || CDS.needsClassInitBarrier(decl))
                ? new LazyInitializingVarHandle(vh, decl)
                : vh);
    }
}
```

几个实现细节：

- 实例字段使用 `MethodHandleNatives.objectFieldOffset(f)` 取得对象内偏移；静态字段使用 `staticFieldBase(f)` + `staticFieldOffset(f)` 得到「基址对象 + 偏移」；
- 每个实现子类都保存 `receiverType` / `fieldOffset`（实例）或 `declaringClass` / `base` / `fieldOffset`（静态），模板 static 方法入口做 `Objects.requireNonNull(handle.receiverType.cast(holder))`，所以错误接收者类型抛 `ClassCastException`，`null` 接收者抛 `NullPointerException`；
- 静态字段如果声明类尚未初始化，或者 CDS 需要类初始化屏障，就包一层 `LazyInitializingVarHandle`；它共享 `target.vform` 与 `target.exact`，`asDirect()` 返回 target，`target()` 在执行实际访问前调用 `UNSAFE.ensureClassInitialized(refc)`；
- `LazyInitializingVarHandle` 在 `initialize()` 时把 `target.methodHandleTable` 赋给自己的缓存，之后 `withInvokeExactBehavior()` / `withInvokeBehavior()` 在已初始化后直接返回 target 的对应变体，避免继续包壳。

`LazyInitializingVarHandle` 是静态字段语义的关键：JVM 规范要求访问静态字段触发类初始化；如果直接通过 `Unsafe` 读写 `staticFieldBase` 指向的内存而不做这一步，可能读到类初始化前的默认值。源码里静态字段模板方法的 `ob.target()` 就是这个屏障。

### Array Handles

`MethodHandles.arrayElementVarHandle(Class<?>)` 委托给 `VarHandles.makeArrayElementHandle`：

```java
int aoffset = (int) UNSAFE.arrayBaseOffset(arrayClass);
int ascale = UNSAFE.arrayIndexScale(arrayClass);
int ashift = 31 - Integer.numberOfLeadingZeros(ascale);
```

- `aoffset` 是数组对象头之后第一个元素相对对象基址的偏移；
- `ascale` 是元素大小（如 `int[]` 为 4，引用数组为引用宽度）；
- `ashift` 是 `ascale` 的以 2 为底对数（假设是 2 的幂），元素地址计算为 `((long) index << ashift) + abase`。

模板里的每次访问都先做边界检查：

```java
UNSAFE.getIntVolatile(array,
        (((long) Preconditions.checkIndex(index, array.length, Preconditions.AIOOBE_FORMATTER)) << handle.ashift) + handle.abase);
```

`Preconditions.checkIndex` 是 JVM intrinsic，边界检查与普通数组访问一样是热点优化对象；传入 `AIOOBE_FORMATTER` 使数组越界抛 `ArrayIndexOutOfBoundsException`。引用数组的写入还会做 `runtimeTypeCheck(handle, array, value)`，若写入值不是数组运行时组件类型的实例则抛 `ArrayStoreException`，与普通 `a[i] = v` 语义一致。

### Byte Array and ByteBuffer Views

`MethodHandles.byteArrayViewVarHandle(Class<?> viewArrayClass, ByteOrder byteOrder)` 与 `byteBufferViewVarHandle(...)` 都委托给 `VarHandles`：

```java
static VarHandle byteArrayViewHandle(Class<?> viewArrayClass, boolean be) {
    Class<?> viewComponentType = viewArrayClass.getComponentType();
    if (viewComponentType == long.class)   return maybeAdapt(new VarHandleByteArrayAsLongs.ArrayHandle(be));
    if (viewComponentType == int.class)    return maybeAdapt(new VarHandleByteArrayAsInts.ArrayHandle(be));
    // short / char / double / float
    throw new UnsupportedOperationException();
}
```

视图支持的类型是 `short`、`char`、`int`、`long`、`float`、`double`（不含 `byte` 与引用），坐标类型是 `(byte[]/ByteBuffer, int)`，第二个坐标是**绝对字节下标**，不是 `ByteBuffer.position()`。

#### `byte[]` 视图

`ArrayHandle` 的边界检查和访问如下：

```java
static final int ALIGN = $BoxType$.BYTES - 1;

static int index(byte[] ba, int index) {
    return Preconditions.checkIndex(index, ba.length - ALIGN, Preconditions.AIOOBE_FORMATTER);
}

static $type$ get(VarHandle ob, Object oba, int index) {
    byte[] ba = (byte[]) oba;
    return UNSAFE.get$Type$Unaligned(ba,
            ((long) index(ba, index)) + Unsafe.ARRAY_BYTE_BASE_OFFSET,
            handle.be);
}
```

- 因为读一个 `int` 需要 4 个字节，`length - ALIGN` 保证 `index <= length - size`，越界抛 `ArrayIndexOutOfBoundsException`；
- 使用 `UNSAFE.get$Type$Unaligned` / `put$Type$Unaligned`，根据 `handle.be` 决定是否翻转字节序；不需要对齐；
- `ArrayHandle` 只生成 plain `get` / `set`，没有 volatile/CAS/数值更新模式；对这些模式的调用会因 `VarForm` 找不到对应静态成员而抛 `UnsupportedOperationException`。

#### `ByteBuffer` 视图

`ByteBufferHandle` 比 `ArrayHandle` 复杂得多，源码中保留了一组 `VarHandleByteArrayBase` 的字段偏移：

```java
static final long BUFFER_ADDRESS = UNSAFE.objectFieldOffset(Buffer.class, "address");
static final long BUFFER_LIMIT   = UNSAFE.objectFieldOffset(Buffer.class, "limit");
static final long BYTE_BUFFER_HB = UNSAFE.objectFieldOffset(ByteBuffer.class, "hb");
static final long BYTE_BUFFER_IS_READ_ONLY = UNSAFE.objectFieldOffset(ByteBuffer.class, "isReadOnly");
```

- **边界**：`index(bb, index)` 用 `UNSAFE.getInt(bb, BUFFER_LIMIT) - ALIGN` 做 `checkIndex`，所以越界抛 `IndexOutOfBoundsException`（不是数组异常）；
- **只读**：写路径先走 `indexRO`，若 `isReadOnly` 为真抛 `ReadOnlyBufferException`；
- **堆内 vs 直接**：`hb` 非空表示堆内缓冲区。plain `get` / `set` 通过 `SCOPED_MEMORY_ACCESS.get$Type$Unaligned(session(bb), hb, index + address, be)` 访问，可以不对齐；而 volatile、CAS、`getAndAdd`、位运算等原子模式统一调用 `checkNullHeapBase(hb)`，对堆内缓冲区抛 `IllegalStateException("Atomic access not supported for heap buffer")`；
- **类型能力**：`short` / `char` 只生成读写与 volatile 等读写排序模式；CAS（含 `compareAndExchange`、弱 CAS、`getAndSet`）、`getAndAdd` 只对 `int` / `long` / `float` / `double` 生成，位运算只对 `int` / `long` 生成；
- **对齐**：原子模式走 `address(bb, index)`，检查 `((long) index + BUFFER_ADDRESS) & ALIGN != 0` 时抛 `IllegalStateException("Misaligned access at index: ...")`；
- **session**：`session(bb)` 通过 `NIO_ACCESS.bufferSegment(bb)` 取内存段并返回 `MemorySessionImpl`，传给 `ScopedMemoryAccess` 做 scope 存活检查；这样由 FFM `MemorySegment` 支撑的 `ByteBuffer` 在 session 关闭后访问会被拒绝；
- **非本地字节序的更新**：本机字节序与请求字节序相反时，`int` / `long` 的 `getAndAdd*` 与位运算无法用一条原生原子指令完成，源码改为 CAS 重试循环：

```java
static int getAndAddConvEndianWithCAS(ByteBuffer bb, int index, int delta) {
    int nativeExpectedValue, expectedValue;
    Object base = checkNullHeapBase(UNSAFE.getReference(bb, BYTE_BUFFER_HB));
    long offset = address(bb, indexRO(bb, index));
    do {
        nativeExpectedValue = SCOPED_MEMORY_ACCESS.getIntVolatile(session(bb), base, offset);
        expectedValue = Integer.reverseBytes(nativeExpectedValue);
    } while (!UNSAFE.weakCompareAndSetInt(base, offset,
            nativeExpectedValue, Integer.reverseBytes(expectedValue + delta)));
    return expectedValue;
}
```

这里用的是 `weakCompareAndSetInt` 原生 CAS 自旋，而不是把整个操作包成锁；`float` / `double` 的 CAS 路径则通过 `convEndian` 做原始位转换，保证 `-0.0` 与 NaN 位模式不被数值转换破坏。

### MemorySegment Handles

FFM 的 `MemorySegment` 视图由内部 `VarHandles.memorySegmentViewHandle(...)` 构造（经 `MethodHandleImpl.MemoryAccessVarHandleFactory` 暴露给内存布局 API）。方法签名表达了它的约束：

```java
static VarHandle memorySegmentViewHandle(Class<?> carrier, MemoryLayout enclosing,
                                         long alignmentMask, boolean constantOffset,
                                         long offset, ByteOrder byteOrder) {
    boolean be = byteOrder == ByteOrder.BIG_ENDIAN;
    boolean exact = VAR_HANDLE_SEGMENT_FORCE_EXACT;

    VarForm form = VarHandleSegmentAsInts.selectForm(alignmentMask, constantOffset);
    // ... byte / char / short / int / float / long / double / boolean
    return maybeAdapt(new SegmentVarHandle(form, be, enclosing, offset, exact));
}
```

- `carrier` 支持 `boolean`、`byte`、`char`、`short`、`int`、`long`、`float`、`double`；
- `VarForm` 由 `selectForm(alignmentMask, constantOffset)` 选择：常量偏移的句柄坐标是 `(MemorySegment, long)`，带额外动态偏移的句柄坐标是 `(MemorySegment, long, long)`，后者由调用方保证第三参数已经过布局校验；
- `SegmentVarHandle.accessModeTypeUncached` 根据 `vform.methodType_table[0]` 的参数数量决定坐标是 2 元还是 3 元；`checkSegment` 调 `AbstractMemorySegmentImpl.checkEnclosingLayout(base, enclosing, ro)` 检查布局兼容性与只读属性；`offset` 通过 `segment.unsafeGetOffset() + base + offset` 计算；
- 实际内存访问仍走 `ScopedMemoryAccess`，从而检查 session 是否 still alive 以及线程 confinement 规则；
- `VAR_HANDLE_SEGMENT_FORCE_EXACT` 默认 `false`；设为 `true` 时，`SegmentVarHandle` 以 `exact=true` 构造，调用点必须精确匹配访问模式类型。

### Indirect Adapters (since 22)

JDK 22 把 `VarHandle` 适配器从内部 API 提升为 `MethodHandles` 的公开静态方法（`@since 22`）：

| 方法 | 作用 |
| --- | --- |
| `MethodHandles.filterValue(target, filterToTarget, filterFromTarget)` | 在写入前用 `filterToTarget`、读取后用 `filterFromTarget` 转换值，并可增加由过滤器参数提供的前置坐标 |
| `MethodHandles.filterCoordinates(target, pos, filters...)` | 把位置 `pos` 开始的坐标逐个经 `filter` 转换 |
| `MethodHandles.insertCoordinates(target, pos, values...)` | 固定一个或多个坐标为常量 |
| `MethodHandles.permuteCoordinates(target, newCoordinates, reorder)` | 重排坐标顺序并可扩展坐标类型 |
| `MethodHandles.collectCoordinates(target, pos, filter)` | 用 `filter` 把多个参数折叠成一个坐标 |
| `MethodHandles.dropCoordinates(target, pos, valueTypes...)` | 丢弃若干坐标参数 |

它们都返回 `IndirectVarHandle`，构造时传入 `(target, value, coordinates, handleFactory)`，`handleFactory` 在真正用到某个访问模式时才被调用，根据模式把目标 `MethodHandle` 与过滤器组合：

```java
final class IndirectVarHandle extends VarHandle {
    private final VarHandle directTarget;
    private final VarHandle target;
    private final BiFunction<AccessMode, MethodHandle, MethodHandle> handleFactory;

    @Override
    boolean checkAccessModeThenIsDirect(VarHandle.AccessDescriptor ad) {
        super.checkAccessModeThenIsDirect(ad);
        return false;
    }

    @Override
    MethodHandle getMethodHandleUncached(int mode) {
        MethodHandle targetHandle = target.getMethodHandle(mode);
        return handleFactory.apply(AccessMode.valueFromOrdinal(mode), targetHandle);
    }
}
```

延迟构造有两个好处：不是所有访问模式都会被调用，避免为没用的模式 spin 一堆 `MethodHandle`；适配器可以串联（一个 `IndirectVarHandle` 包另一个），每个模式的最终适配器只在首次使用时形成。`filterValue` 的实现还要处理 CAS/`compareAndExchange` 的重复值参数：例如 `compareAndExchange` 的目标句柄会接收 expected、new 两个值，而适配器对外仍只暴露「过滤前」的 expected、new，源码用 `joinDuplicateArgs` 把同一过滤结果复用到两个参数位置，保证过滤只算一次且两个位置拿到同一个转换值。

需要注意：`VarHandles.maybeAdapt` 默认**不**把直接句柄包成 `IndirectVarHandle`（`VAR_HANDLE_IDENTITY_ADAPT` 默认 `false`）。所以直接字段/数组句柄仍然走 `VarHandleGuards` 的 direct 快路径；只有显式调用适配器、`withInvokeExactBehavior` 包装出来的间接变体（若是 indirect）或超模板形状才付出 `MethodHandle` 间接调用的代价。

![VarHandle 工厂与实现选择](./img/varhandle-implementation-selection-sketch.svg)
<p style="text-align: center;">图 4. 工厂到实现的映射：Lookup 查字段得到偏移，数组工厂算 base/scale/shift，字节视图区分 byte[] 与 ByteBuffer 的边界、对齐、堆内外和字节序路径，内存段按布局生成 SegmentVarHandle，适配器包成 IndirectVarHandle。</p>

### VarHandleDesc

`VarHandle` 实现了 `Constable`（since 12），对应嵌套类 `VarHandle.VarHandleDesc extends DynamicConstantDesc<VarHandle>`。它支持三种常量描述：

- `VarHandleDesc.ofField(declaringClass, name, fieldType)`；
- `VarHandleDesc.ofStaticField(declaringClass, name, fieldType)`；
- `VarHandleDesc.ofArray(arrayClass)`。

`resolveConstantDesc(Lookup)` 会回到 `lookup.findVarHandle` / `findStaticVarHandle` / `MethodHandles.arrayElementVarHandle`。模板里的字段实现与数组实现覆写 `describeConstable()`，通过 `Field` / 数组类型反射得到描述符；`LazyInitializingVarHandle` 委托 target；而 `IndirectVarHandle`、`SegmentVarHandle`、字节视图实现不覆写，沿用 `VarHandle.describeConstable()` 返回 `Optional.empty()`，因为它们的构造参数（过滤器、内存布局、字节序）并不能都由一个简单的字段/数组描述符表达。

## JDK Usage Facts vs Myths

「JDK 9 之后并发包内部都改用 VarHandle 了」只对了一半。核对 JDK 25 源码后的实际情况：

| 类 | JDK 25 实际实现 | 依据 |
| --- | --- | --- |
| `AtomicIntegerArray` / `AtomicLongArray` / `AtomicReferenceArray` | **VarHandle**（`MethodHandles.arrayElementVarHandle(...)`） | 源码 `private static final VarHandle AA` |
| `CompletableFuture` | **VarHandle**（`RESULT` / `STACK` / `NEXT`，经 `MhUtil.findVarHandle` 获取） | `CompletableFuture.java` |
| `Exchanger` | **VarHandle**（`BOUND` / `MATCH` / `ENTRY` / `AA` 四个） | `Exchanger.java` |
| `AtomicInteger` / `AtomicLong` / `ThreadLocalRandom` / `Striped64` | **仍是 `jdk.internal.misc.Unsafe`** | `AtomicInteger.java` 注释原文 |

`AtomicInteger` 源码里的注释把原因写得很清楚：

```java
/*
 * This class intended to be implemented using VarHandles, but there
 * are unresolved cyclic startup dependencies.
 */
private static final Unsafe U = Unsafe.getUnsafe();
```

即：不是不想用，而是 `VarHandle` 依赖 `MethodHandle` / `MethodType` / `VarForm` 等 `java.lang.invoke` 设施，而 `java.util.concurrent.atomic` 的基础类在 JVM 启动早期就会被初始化，存在循环启动依赖。所以「VarHandle 已全面取代 Unsafe」在 JDK 25 仍不成立；判断某个类实际用什么，要读字段声明，不能只看 API 表面。

另一个容易过时的点是 `AtomicInteger.lazySet`：它的 Javadoc/规格口径与 `VarHandle#setRelease` 对齐，实现是 `U.putIntRelease(...)`；把 `lazySet` 理解成「不知道什么时候写进去的 lazy 写」只是早期直觉，不应当作内存序推理的规格依据。

## Examples

**原子计数器**——`getAndAdd` 替代 `AtomicLong` 包装，排序由访问模式全权决定：

```java
public class Counter {
    private static final VarHandle COUNT;
    static {
        try {
            COUNT = MethodHandles.lookup().findVarHandle(Counter.class, "count", long.class);
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }
    private long count;            // 不需要声明 volatile，模式决定语义

    public long next() {
        return (long) COUNT.getAndAdd(1L);
    }
}
```

这里 `(long)` 不是多余强转：访问模式方法是签名多态的，`getAndAdd` 的返回类型由调用点类型描述符决定；加上 `(long)` 才让编译出的 `invokevirtual` 描述符以 `long` 为返回类型。

**发布 / 订阅**——release 写与 acquire 读配对，数据发布无需锁：

```java
// 发布方：先写数据，再 release 写标志位
data = payload;
READY.setRelease(this, 1L);

// 订阅方：acquire 读标志位，成功后必见 data
if ((long) READY.getAcquire(this) == 1L) {
    use(data);                    // 不会看到旧的 data
}
```

**数组元素的 CAS 重试**：

```java
private static final VarHandle SLOTS =
        MethodHandles.arrayElementVarHandle(Node[].class);

void install(int index, Node expected, Node replacement) {
    Node cur = expected;
    while (!SLOTS.compareAndSet(this.slots, index, cur, replacement)) {
        cur = (Node) SLOTS.getVolatile(this.slots, index);
        if (cur != expected) {
            // 竞争失败且已经被别人改成别的值，按业务决定是否重试
            return;
        }
    }
}
```

这段代码展示两个源码级事实：数组元素的坐标是 `(Node[], int)`，返回值/参数都经过 `VarHandleGuards` 的 `guard_LI_Z` 形状；`getVolatile` 与 `compareAndSet` 的排序由访问模式决定，不依赖字段声明。

**使用 `toMethodHandle` 绕过反射限制**：

```java
VarHandle vh = MethodHandles.arrayElementVarHandle(int[].class);
MethodHandle cas = vh.toMethodHandle(VarHandle.AccessMode.COMPARE_AND_SET);
int[] arr = {0};
boolean ok = (boolean) cas.invoke(arr, 0, 0, 1);   // 通过 MethodHandle 调用，而非 Method.invoke
```

`toMethodHandle` 内部拿 `getMethodHandle(mode)` 并 `bindTo(asDirect())`；对于只读/不支持的模式，它会返回一个绑定到 `varHandleInvoker` 的句柄，使调用时抛 `UnsupportedOperationException`，而不是在获取方法句柄时就抛错。

## Pitfalls

1. **混淆 `compareAndSet` 的失败与弱 CAS 的伪失败**。`compareAndSet` 返回 `false` 只说明见证值不等于 expected；`weakCompareAndSet*` 即使相等也可能 false，spurious failure 不能用于判断当前值。
2. **用 plain `get`/`set` 访问 `volatile` 字段**。字段声明上的 `volatile` 会被 VarHandle 的访问模式覆盖；如果忘记用 `getVolatile`，等于绕过了 volatile 语义，写出的并发代码在 JMM 下没有保证。
3. **在 `byte[]` 上使用原子模式**。`byteArrayViewVarHandle` 只支持 plain `get`/`set`；需要 volatile/CAS/更新时，使用 `ByteBuffer` 的直接缓冲区（且注意对齐）或 FFM `MemorySegment`，或者自己用 `AtomicIntegerArray` 等对象。
4. **对堆内 `ByteBuffer` 调原子模式**。`ByteBufferHandle` 的原子路径要求 `hb == null`，堆内缓冲区会抛 `IllegalStateException`；直接缓冲区还要满足地址对齐，否则同样抛 `IllegalStateException`。
5. **把字节视图的坐标当成 `ByteBuffer.position()`**。视图坐标是相对于缓冲区起始的绝对字节索引，不会自动读取或推进 `position`；而且原子模式的越界是 `IndexOutOfBoundsException`，`byte[]` 视图与数组元素是 `ArrayIndexOutOfBoundsException`。
6. **认为 `final` 字段也能用 `Lookup.findVarHandle` 写**。普通 Lookup 对 `final` 字段只返回只读句柄，写模式调用抛 `UnsupportedOperationException`；record 组件等 trusted final 即使 `IMPL_LOOKUP` 也不能写。
7. **忽略 `LazyInitializingVarHandle` 的类初始化屏障**。静态字段 VarHandle 可能被 `LazyInitializingVarHandle` 包装，模板方法通过 `ob.target()` 触发类初始化；如果你自己用 `Unsafe.staticFieldBase/Offset` 绕过 VarHandle，就要自己保证初始化顺序。
8. **把 `VarHandle` 当作可反射调用的普通方法**。`Method.invoke` 会触发 `VH_UOE` 抛 `UnsupportedOperationException("VarHandle access mode methods cannot be invoked reflectively")`；需要动态调用时使用 `toMethodHandle` 或 `varHandleInvoker`。
9. **在适配器上期待 direct 快路径**。`IndirectVarHandle.checkAccessModeThenIsDirect` 永远返回 false，所有访问都要走 `getMethodHandle`；大量高频访问点使用 `filterValue` 等适配器前，应评估 `MethodHandle` 间接调用与 `asType` 的成本。
10. **误判 `byteBufferViewVarHandle` 的字节序行为**。字节序参数覆盖 `ByteBuffer` 自身 order；非本地字节序的 `int`/`long` 更新走 CAS 自旋，不是单条原子指令，`float`/`double` 的 CAS 按原始位比较。

## Summary

- `VarHandle` 是 JDK 9 引入、JDK 25 中声明为 `sealed` 的变量引用抽象；`varType` + `coordinateTypes` 定位变量，31 个 `AccessMode` 决定原子性与内存序；用户不能继承，36 个实现类由模板生成或内部包装。
- 访问模式方法是 `final native` + `@MethodHandle.PolymorphicSignature`；javac 保留调用点符号类型描述符，HotSpot 将调用点链接到 `AccessDescriptor` + `VarHandleGuards.guard_*`，常见形状走 `MethodHandle.linkToStatic` 的 direct 快路径，其余走 `MethodHandle.asType` / `IndirectVarHandle` / LambdaForm。
- `VarForm` 缓存 `AccessType` 方法类型与 `AccessMode` 静态 `MemberName`；`isAccessModeSupported` 与调用时的 `UnsupportedOperationException` 都来自 `memberName_table` 中是否存在对应静态实现。
- 工厂实现按字段/数组/字节视图/内存段/适配器分流：字段用偏移，数组用 base+scale+shift，字节视图处理边界、对齐、只读、堆内外与字节序，FFM 段用布局与 `ScopedMemoryAccess`，适配器用 `IndirectVarHandle` 懒组合 `MethodHandle`。
- 使用时优先用 `getAcquire`/`setRelease` 表达发布订阅，用 `getVolatile`/`setVolatile` 或 `compareAndSet` 表达强同步；不要把 plain 访问与字段 `volatile` 声明混用；弱 CAS 只用于可容忍伪失败的场景；`byte[]`/堆内 `ByteBuffer` 的原子限制要在设计阶段避开。

## Links

- [volatile](/docs/CS/Java/JDK/Concurrency/volatile.md)
- [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)
- [Atomic](/docs/CS/Java/JDK/Concurrency/Atomic.md)
- [unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)
- [MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)

## References

1. [JEP 193: Variable Handles](https://openjdk.org/jeps/193)
2. [VarHandle (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/VarHandle.html)
3. [MethodHandles (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/MethodHandles.html)
4. [MethodHandles.Lookup (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/MethodHandles.Lookup.html)
5. [JDK-8046183: JEP 193: Variable Handles](https://bugs.openjdk.org/browse/JDK-8046183)