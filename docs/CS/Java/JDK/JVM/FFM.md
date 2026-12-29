## Introduction

[FFM](/docs/CS/Java/JDK/Basic/FFM.md) 讲的是 `java.lang.foreign` 对外的契约：`Arena` 管生命周期、`MemorySegment` 管边界、`FunctionDescriptor` 管签名。本篇往下钻一层，回答一个具体问题：**一次 `downcallHandle(...).invokeExact(...)` 或者一个经 `upcallStub` 导出的函数指针，在 JVM 里究竟是怎样从「C 签名」变成「能执行的机器码」的**。

整套实现可以概括成一句流水线：

> Java 把 C 函数签名翻译成一份与机器无关的**绑定配方**（`CallingSequence`，由一串 `Binding` 组成），HotSpot 再按配方在运行期生成一段**桩代码**（downcall 是 `RuntimeStub`「`nep_invoker_blob`」，upcall 是 `UpcallStub`），跨边界调用本质上就是跳进这段桩；桩负责寄存器重排、线程状态切换、参数/返回值的搬运，以及返回 Java 之前的 safepoint 轮询。

这条流水线有四个明确的参与层，后文按这个顺序展开：

1. **入口层**：`jdk.internal.foreign.abi.AbstractLinker` —— native access 校验、描述符校验、选项校验、按 `(descriptor, options)` 缓存，再 `bindTo(symbol)`。
2. **ABI 翻译层**：各平台后端包里的 `CallArranger`（以 `x64.sysv.CallArranger` 为主例）—— 把 C 类型分类成寄存器/栈位置，产出 `CallingSequence`、`Binding` 配方与 `VMStorage` 位置描述。
3. **连接层**：`DowncallLinker` / `UpcallLinker` / `NativeEntryPoint` / `UpcallStubs` / `SharedUtils` —— 把配方接到 `MethodHandle` 链（`BindingSpecializer` 生成 hidden class 或用 `BindingInterpreter` 解释）并申请 VM 侧桩。
4. **HotSpot 层**：`nativeEntryPoint.cpp`、`downcallLinker(_x86_64/_aarch64).cpp`、`upcallLinker(_x86_64/_aarch64).cpp`、`upcallStubs.cpp`、`foreignGlobals.cpp` —— 解析 Java 侧传来的 `VMStorage`/`ABIDescriptor`，用 `MacroAssembler` 生成桩代码，并在桩内完成 `java→native→java` 或 `native→java→native` 的线程状态迁移。

<div style="text-align: center;">

![FFM 实现层的四层结构](./img/ffm-implementation-stack-sketch.svg)

<p style="text-align: center;">图 1. FFM 实现层的四层结构：Java 侧只做校验、翻译与句柄拼装，机器码全部由 HotSpot 的桩生成器在运行期产出，两侧通过 ABIDescriptor / VMStorage / StubLocations 这三组「共同语言」对接</p>

</div>

> [!NOTE]
> 本篇以 `jdk-25.0.5-ga` 为基线：Java 侧在 `java.base/share/classes/jdk/internal/foreign/` 与 `java/lang/invoke/NativeMethodHandle.java`，HotSpot 侧在 `src/hotspot/share/prims/foreignGlobals.*`、`downcallLinker.*`、`upcallLinker.*`、`upcallStubs.cpp`、`nativeEntryPoint.cpp`、`vmstorage.*` 以及 `cpu/x86/`、`cpu/aarch64/` 下的同名平台实现。源码引文只标文件名与函数名，不引行号。`java.lang.foreign` 在 JDK 22 转正，更早的预览期（21 及更早）内部类名与桩细节可能不同，本篇不作为对照依据。

## Two Boundaries

downcall 和 upcall 是两个方向相反、但共享同一套「配方 + 桩」机制的边界。先把两边的名词对齐，后面读源码才不会混：

| 维度 | downcall（Java → C） | upcall（C → Java） |
| :-- | :-- | :-- |
| 触发入口 | `Linker.downcallHandle(...)` 返回的 `MethodHandle` | `Linker.upcallStub(target, fd, arena)` 返回的函数指针 `MemorySegment` |
| 桩的形态 | `RuntimeStub`，名为 `nep_invoker_blob`，由 `NativeEntryPoint` 持有 | `UpcallStub`（CodeBlob），由 `Arena` 作用域持有 |
| 高层类型 | `callerMethodType`：强类型，参数/返回值可以是 `MemorySegment` 或结构体 | `calleeMethodType`：用户传入的 `target` MH 的类型 |
| 低层类型 | `calleeMethodType`：全 primitive，stub 与 Java 之间的契约 | `callerMethodType`：全 primitive，C 调用方看到的签名 |
| 配方的方向 | 参数：高层 → 低层（Unbox），`VMStore` 出现在参数配方末尾 | 参数：低层 → 高层（Box），`VMLoad` 出现在参数配方开头 |
| 线程状态 | 默认 `_thread_in_Java → _thread_in_native → _thread_in_Java` | `_thread_in_native → _thread_in_Java → _thread_in_native` |
| 释放时机 | `NativeEntryPoint` 不可达后由 `Cleaner` 释放 | `Arena.close()` 时通过 `MemorySessionImpl` 的资源清理回调释放 |

`CallingSequence` 的 javadoc 把方向差异写得最清楚：

```java
    /**
     * An important distinction is that downcalls have 1 recipe per caller parameter and
     * each callee parameter corresponds to a VM_STORE. Upcalls have 1 recipe per callee parameter and
     * each caller parameter corresponds to a VM_LOAD.
     *
     * The VM_STOREs are then implemented by the leaf handle for downcalls, and vice versa, the wrapper
     * stub that wraps an upcall handle implements the VM_LOADS. In both cases the register values are
     * communicated through Java primitives.
     *
     * The 'argumentBindingsCount' below corresponds to the number of recipes, so it is the
     * caller parameter count for downcalls, and the callee parameter count for upcalls.
     */
```

也就是说：**哪些值是寄存器里的原始 primitive、哪些值是 Java 高层对象，分界线就是配方里的 `VMStore` / `VMLoad`**；这条分界线的两侧各由一段代码负责实现，一边是 leaf / 用户回调，另一边就是 HotSpot 生成的桩。

## Class and File Map

| 层 | Java 侧（`jdk.internal.foreign.*`、`java.lang.invoke`） | HotSpot 侧（`src/hotspot/share/prims/` 与 `cpu/`） | 职责 |
| :-- | :-- | :-- | :-- |
| 入口 | `AbstractLinker`（sealed，11 个后端）、`LinkerOptions`、`CABI`、`SystemLookup` | —（native access 走 `Reflection.ensureNativeAccess`） | `downcallHandle` / `upcallStub` 模板方法、布局与选项校验、缓存 |
| 描述符 | `ABIDescriptor`、`VMStorage`、`StubLocations`、`CapturableState`、平台 `Architecture` | `vmstorage.{hpp,cpp}`、`foreignGlobals.{hpp,cpp}`、`cpu/x86/foreignGlobals_x86*`、`cpu/aarch64/foreignGlobals_aarch64*` | 「位置」与「寄存器表」这两套语言的 Java/C++ 镜像 |
| 翻译 | `x64.sysv.{SysVx64Linker, CallArranger, TypeClass, ArgumentClassImpl}`（以及 `x64.windows`、`aarch64.*`、`ppc64.*`、`riscv64.*`、`s390.*`）、`CallingSequence`、`CallingSequenceBuilder`、`Binding` | — | 把 `FunctionDescriptor` 分类、分配寄存器/栈槽、生成 `Binding` 配方 |
| downcall | `DowncallLinker`、`BindingSpecializer`、`BindingInterpreter`、`NativeEntryPoint`、`NativeMethodHandle` | `nativeEntryPoint.cpp`、`downcallLinker.{hpp,cpp}`、`cpu/x86/downcallLinker_x86_64.cpp`、`cpu/aarch64/downcallLinker_aarch64.cpp` | 申请 `nep_invoker_blob`、把配方与 `linkToNative` 接成 `MethodHandle` |
| upcall | `UpcallLinker`、`UpcallStubs`、`SharedUtils.arrangeUpcallHelper` | `upcallLinker.{hpp,cpp}`、`cpu/x86/upcallLinker_x86_64.cpp`、`cpu/aarch64/upcallLinker_aarch64.cpp`、`upcallStubs.cpp` | 生成 `UpcallStub`、`on_entry`/`on_exit` 线程附着与切换、Arena 释放 |
| 通用 | `SharedUtils`、`BufferStack`、`FallbackLinker`（libffi 回退） | `ArgumentShuffle`、`RegSpiller`、`StubLocations` 实现 | 线程局部临时内存、桩内寄存器分配与搬移顺序 |

三组「共同语言」是跨 Java/C++ 边界的关键，它们都靠约定式字段对齐，**修改时必须两侧同步**：

- **`ABIDescriptor`**：一种平台 ABI 的静态描述（入参寄存器表、返回寄存器表、volatile 寄存器表、栈对齐、shadow space、scratch 寄存器，外加三个 `StubLocations` 占位符）。Java 侧由 `X86_64Architecture.abiFor(...)` 构造，HotSpot 侧 `ForeignGlobals::parse_abi_descriptor` 解析成 C++ 的 `ABIDescriptor`。
- **`VMStorage`**：一个「位置」的抽象 —— 寄存器用 `(type, segment_mask, index)` 表示；栈槽用 `(STACK, size, offset)` 表示；`FRAME_DATA` 表示桩自己的帧内偏移；`PLACEHOLDER` 表示「这里先占个位，生成桩时再填」。两侧字段语义必须一致（`StorageType` 枚举在 Java 与 C++ 各写一份，并互相注释 “must keep in sync”）。
- **`StubLocations`**：只有三个值 `TARGET_ADDRESS`、`RETURN_BUFFER`、`CAPTURED_STATE_BUFFER`。Java 侧作为 enum 传入 `ABIDescriptor`，C++ 侧在生成桩时把它们 resolve 成具体位置（例如 x86_64 上 `TARGET_ADDRESS` 落到 `abi._scratch1 = r10`，另外两个落到栈帧里预留的两个槽）。

## Entry: Linker Selection and Validation

`Linker.nativeLinker()` 本体只有一行，委托给 `SharedUtils.getSystemLinker()`：

```java
    public static Linker getSystemLinker() {
        return switch (CABI.current()) {
            case WIN_64 -> Windowsx64Linker.getInstance();
            case SYS_V -> SysVx64Linker.getInstance();
            case LINUX_AARCH_64 -> LinuxAArch64Linker.getInstance();
            case MAC_OS_AARCH_64 -> MacOsAArch64Linker.getInstance();
            case WIN_AARCH_64 -> WindowsAArch64Linker.getInstance();
            case AIX_PPC_64 -> AixPPC64Linker.getInstance();
            case LINUX_PPC_64 -> LinuxPPC64Linker.getInstance();
            case LINUX_PPC_64_LE -> LinuxPPC64leLinker.getInstance();
            case LINUX_RISCV_64 -> LinuxRISCV64Linker.getInstance();
            case LINUX_S390 -> LinuxS390Linker.getInstance();
            case FALLBACK -> FallbackLinker.getInstance();
            case UNSUPPORTED -> throw new UnsupportedOperationException("Platform does not support native linker");
        };
    }
```

`CABI.current()` 在 `CABI.computeCurrent()` 里只算一次：先看系统属性 `jdk.internal.foreign.CABI`（测试与调试用的强制覆盖）；没有覆盖时看 `ForeignLinkerSupport.isSupported()`（对应 HotSpot 的 `ForeignGlobals::is_foreign_linker_supported()`，由各 cpu 平台文件实现，x86 恒为 `true`），再按 `os.arch` + 地址宽度 + 操作系统分派：`amd64/x86_64`（8 字节地址）在 Windows 上返回 `WIN_64`、其它系统（含 macOS）返回 `SYS_V`；`aarch64` 按 macOS / Windows / Linux 三选一；`ppc64`、`ppc64le`、`riscv64`、`s390x` 只支持 Linux（ppc64 另有 AIX）。**VM 本身不支持该平台时**才回退到 `FallbackLinker.isSupported()`（libffi 实现，封装在 `jdk.internal.foreign.abi.fallback`），两条路都不行才是 `UNSUPPORTED`。

所有后端都继承同一个 sealed 基类 `AbstractLinker`，它把公共流程固定在两个 final 方法里：

```java
    @Override
    @CallerSensitive
    public final MethodHandle downcallHandle(MemorySegment symbol, FunctionDescriptor function, Option... options) {
        Reflection.ensureNativeAccess(Reflection.getCallerClass(), Linker.class, "downcallHandle", false);
        SharedUtils.checkSymbol(symbol);
        return downcallHandle0(function, options).bindTo(symbol);
    }

    @Override
    @CallerSensitive
    public final MethodHandle downcallHandle(FunctionDescriptor function, Option... options) {
        Reflection.ensureNativeAccess(Reflection.getCallerClass(), Linker.class, "downcallHandle", false);
        return downcallHandle0(function, options);
    }

    private MethodHandle downcallHandle0(FunctionDescriptor function, Option... options) {
        Objects.requireNonNull(function);
        Objects.requireNonNull(options);
        checkLayouts(function);
        function = stripNames(function);
        LinkerOptions optionSet = LinkerOptions.forDowncall(function, options);
        validateVariadicLayouts(function, optionSet);

        return DOWNCALL_CACHE.get(new LinkRequest(function, optionSet), linkRequest ->  {
            FunctionDescriptor fd = linkRequest.descriptor();
            MethodType type = fd.toMethodType();
            MethodHandle handle = arrangeDowncall(type, fd, linkRequest.options());
            handle = SharedUtils.maybeCheckCaptureSegment(handle, linkRequest.options());
            handle = SharedUtils.maybeInsertAllocator(fd, handle);
            return handle;
        });
    }
```

`upcallStub` 的模板方法同样短，但检查项不同：

```java
    @Override
    @CallerSensitive
    public final MemorySegment upcallStub(MethodHandle target, FunctionDescriptor function, Arena arena, Linker.Option... options) {
        Reflection.ensureNativeAccess(Reflection.getCallerClass(), Linker.class, "upcallStub", false);
        Objects.requireNonNull(arena);
        Objects.requireNonNull(target);
        Objects.requireNonNull(function);
        checkLayouts(function);
        SharedUtils.checkExceptions(target);
        function = stripNames(function);
        LinkerOptions optionSet = LinkerOptions.forUpcall(function, options);

        MethodType type = function.toMethodType();
        if (!type.equals(target.type())) {
            throw new IllegalArgumentException("Wrong method handle type: " + target.type());
        }

        UpcallStubFactory factory = UPCALL_CACHE.get(new LinkRequest(function, optionSet), linkRequest ->
            arrangeUpcall(type, linkRequest.descriptor(), linkRequest.options()));
        return factory.makeStub(target, arena);
    }
```

把这两段放在一起看，能读出五个设计点：

1. **native access 的唯一闸门**：`@Restricted` 的公开方法被标成 `@CallerSensitive`，入口第一句就是 `Reflection.ensureNativeAccess(callerClass, Linker.class, name, false)` —— 它根据调用方所在模块是否在 `--enable-native-access` 名单里决定放行、告警或拒绝。后面所有内部类都不再做这项检查。
2. **缓存键不依赖名字**：`stripNames(function)` 递归去掉 `ValueLayout` / `AddressLayout` / 组布局上的字段名，再把等价的布局重新组装成 `FunctionDescriptor`。这样「同结构、不同字段名」的描述符共享同一份句柄。
3. **`checkLayouts` 是严格版 ABI 校验**：只允许 `canonicalLayouts` 里的值布局（`ADDRESS` 先去掉 target layout 再比）；结构体/联合体必须自然对齐，成员偏移必须等于按对齐补齐后的位置，两个 `PaddingLayout` 不能相邻，尾部大小必须恰为对齐后的 unpadded 大小，顶层不允许 `SequenceLayout`。这些规则决定了后续 `CallArranger` 不必处理任意布局。
4. **变参的前置校验在入口**：`validateVariadicLayouts` 只扫 `FirstVariadicArg(index)` 之后的参数；其中出现 `JAVA_BOOLEAN`、`JAVA_BYTE`、`JAVA_CHAR`、`JAVA_SHORT`、`JAVA_FLOAT` 直接拒绝（C 的默认参数提升会把这些窄类型提升成 `int`/`double`，而无符号性在这里无法无歧义表达）。
5. **缓存值不是最终句柄**：`DOWNCALL_CACHE` 存的是「绑定符号地址之前」的模板句柄；带 `symbol` 的重载每次 `bindTo(symbol)`，带 `FunctionDescriptor` 的重载则由调用方自己 `bindTo`。缓存是 `SoftReferenceCache`，内存吃紧时可被 GC 清掉，下次重新 `arrangeDowncall`。

`LinkerOptions` 把三个公开选项收敛成三个 `LinkerOptionImpl`（sealed）实现，并用「按 class 去重」来拒绝重复选项：

```java
    public sealed interface LinkerOptionImpl extends Linker.Option
            permits CaptureCallState, FirstVariadicArg, Critical {
        default void validateForDowncall(FunctionDescriptor descriptor) {
            throw new IllegalArgumentException("Not supported for downcall: " + this);
        }

        default void validateForUpcall(FunctionDescriptor descriptor) {
            throw new IllegalArgumentException("Not supported for upcall: " + this);
        }
    }

    public record FirstVariadicArg(int index) implements LinkerOptionImpl {
        @Override
        public void validateForDowncall(FunctionDescriptor descriptor) {
            if (index < 0 || index > descriptor.argumentLayouts().size()) {
                throw new IllegalArgumentException("Index '" + index + "' not in bounds for descriptor: " + descriptor);
            }
        }
        // equals / hashCode 只比较 index
    }

    public record CaptureCallState(int mask) implements LinkerOptionImpl {
        @Override
        public void validateForDowncall(FunctionDescriptor descriptor) {
            // done during construction
        }
        // ...
    }

    public enum Critical implements LinkerOptionImpl {
        ALLOW_HEAP,
        DONT_ALLOW_HEAP;

        public boolean allowHeapAccess() {
            return ordinal() == 0; // this == ALLOW_HEAP
        }

        @Override
        public void validateForDowncall(FunctionDescriptor descriptor) {
            // always allowed
        }
    }
```

三者都只重写了 `validateForDowncall`，默认的 `validateForUpcall` 会抛出 `Not supported for upcall`。这解释了为什么 `upcallStub` 不能设置 `critical`、不能捕获 `errno`（没有 native 返回边界可捕获）、也没有变参概念 —— 这些在 Java 侧就被拒绝，不会进入 ABI 层。

`CaptureCallState` 的 mask 来自 `CapturableState.maskFromName(name)`，字段布局见 `CapturableState.LAYOUT`：非 Windows 只有 `errno`（bit 2）；Windows 有 `GetLastError`（bit 0）、`WSAGetLastError`（bit 1）、`errno`（bit 2）。该类注释明确写着要与 `downcallLinker.cpp` 里的 `DowncallLinker::capture_state` 的 `PreservableValues` 枚举保持同步。

## From C Signature to Binding Recipes

以 Linux/macOS x86_64 的 SysV 后端为例。`SysVx64Linker` 只是一层薄壳：`arrangeDowncall` / `arrangeUpcall` 都转调 `CallArranger`，唯一实例通过 `Holder` 懒加载。真正的「知识」全在 `CallArranger.CSysV` 这个 `ABIDescriptor` 与 `getBindings` 里：

```java
    private static final ABIDescriptor CSysV = X86_64Architecture.abiFor(
        new VMStorage[] { rdi, rsi, rdx, rcx, r8, r9, rax },
        new VMStorage[] { xmm0, xmm1, xmm2, xmm3, xmm4, xmm5, xmm6, xmm7 },
        new VMStorage[] { rax, rdx },
        new VMStorage[] { xmm0, xmm1 },
        2,
        new VMStorage[] { r10, r11 },
        new VMStorage[] { xmm8, xmm9, xmm10, xmm11, xmm12, xmm13, xmm14, xmm15,
                          xmm16, xmm17, xmm18, xmm19, xmm20, xmm21, xmm22, xmm23,
                          xmm24, xmm25, xmm26, xmm27, xmm28, xmm29, xmm30, xmm31 },
        16,
        0, //no shadow space
        r10, r11 // scratch 1 & 2
    );
```

对应 `abiFor` 的参数顺序：整数入参寄存器表、向量入参寄存器表、整数返回寄存器表、向量返回寄存器表、x87 返回槽个数、额外的 volatile 整数寄存器、额外的 volatile 向量寄存器、栈对齐（16）、shadow space（SysV 为 0，Windows x64 为 32 字节）、scratch1、scratch2。两个细节：

- **整数入参表有 7 个寄存器，但 `StorageCalculator.MAX_INTEGER_ARGUMENT_REGISTERS = 6`**：正常参数只会用到 `rdi`…`r9` 六个；第 7 个 `rax` 留给变参调用的隐藏参数（见下）。
- **`volatile` 表决定 upcall 桩要保存哪些寄存器**：C++ 侧 `ABIDescriptor::is_volatile_reg` 判断一个寄存器是否在「入参表或额外 volatile 表」里；不在表里的（如 `rbx`、`r12`–`r15`，以及非 Windows 下的 `mxcsr` 控制状态）由桩在调用 Java 前保存、返回后恢复。

### getBindings

```java
    public static Bindings getBindings(MethodType mt, FunctionDescriptor cDesc, boolean forUpcall, LinkerOptions options) {
        CallingSequenceBuilder csb = new CallingSequenceBuilder(CSysV, forUpcall, options);

        BindingCalculator argCalc = forUpcall ? new BoxBindingCalculator(true) : new UnboxBindingCalculator(true, options.allowsHeapAccess());
        BindingCalculator retCalc = forUpcall ? new UnboxBindingCalculator(false, false) : new BoxBindingCalculator(false);

        boolean returnInMemory = isInMemoryReturn(cDesc.returnLayout());
        if (returnInMemory) {
            Class<?> carrier = MemorySegment.class;
            MemoryLayout layout = SharedUtils.C_POINTER;
            csb.addArgumentBindings(carrier, layout, argCalc.getBindings(carrier, layout));
        } else if (cDesc.returnLayout().isPresent()) {
            Class<?> carrier = mt.returnType();
            MemoryLayout layout = cDesc.returnLayout().get();
            csb.setReturnBindings(carrier, layout, retCalc.getBindings(carrier, layout));
        }

        for (int i = 0; i < mt.parameterCount(); i++) {
            Class<?> carrier = mt.parameterType(i);
            MemoryLayout layout = cDesc.argumentLayouts().get(i);
            csb.addArgumentBindings(carrier, layout, argCalc.getBindings(carrier, layout));
        }

        if (!forUpcall && options.isVariadicFunction()) {
            //add extra binding for number of used vector registers (used for variadic calls)
            csb.addArgumentBindings(long.class, C_LONG,
                    List.of(vmStore(rax, long.class)));
        }

        return new Bindings(csb.build(), returnInMemory, argCalc.storageCalculator.nVectorReg);
    }
```

这段代码把四个平台事实一次性说清：

- **内存返回（in-memory return）**：当返回值是「无法放进寄存器」的 `GroupLayout`（`TypeClass.classifyLayout(g).inMemory()`，例如超过两个 eightbyte 的结构体），ABI 规定由调用方传入一个隐藏指针来接收结果。`getBindings` 把它当成**第一个参数**（`MemorySegment`，`C_POINTER`），而 `CallArranger.arrangeDowncall` 之后调用 `SharedUtils.adaptDowncallForIMR` 把「void 返回 + 显式 buffer 指针」的句柄改写成「由 `SegmentAllocator` 分配并返回 `MemorySegment`」的句柄；upcall 方向则由 `SharedUtils.arrangeUpcallHelper` 在 Java 目标外层包一层 `bufferCopy`。
- **变参的系统 V 扩展**：System V x86_64 的变参函数要求 `al` 存放本次调用使用的向量寄存器个数。`getBindings` 在参数列表末尾追加一个 `vmStore(rax, long.class)` 的隐藏绑定，`arrangeDowncall` 之后用 `MethodHandles.insertArguments` 把「实际用了几个向量寄存器」（`bindings.nVectorArgs`）填进去。
- **方向反转**：downcall 的参数计算器是 `UnboxBindingCalculator`、返回值是 `BoxBindingCalculator`；upcall 恰好相反。这也对应到前面 `CallingSequence` 注释里「downcall 每个 caller 参数一条配方，upcall 每个 callee 参数一条配方」的说法。
- **堆访问开关只在 downcall 参数的一处生效**：`new UnboxBindingCalculator(true, options.allowsHeapAccess())`。

### Binding: Stack-Based Recipe Instructions

`Binding` 是一个 sealed interface，实现类可以看成一台小栈机的指令。javadoc 里的例子直接能当心智模型：

```java
 * void f(int i);
 *
 * Argument bindings:
 * 0: VM_STORE(rcx, int.class) // move an 'int' into the RCX register
 *
 * typedef struct { long long x; long long y; } MyStruct;
 * void f(MyStruct ms);   // For the SysV ABI:
 *
 * Argument bindings:
 * 0: DUP // duplicates the MemoryRegion operand
 *    BUFFER_LOAD(0, long.class) // loads a 'long' from offset '0'
 *    VM_STORE(rdx, long.class) // moves the long into the RDX register
 *    BUFFER_LOAD(8, long.class) // loads a 'long' from offset '8'
 *    VM_STORE(rcx, long.class) // moves the long into the RCX register
```

完整指令集按用途分组：

| 类别 | 指令 | 作用 |
| :-- | :-- | :-- |
| 寄存器边界 | `VMStore(storage, type)`、`VMLoad(storage, type)` | 高层值与低层 primitive 的分界：把栈顶写进/读出某个 `VMStorage` |
| 内存访问 | `BufferLoad`、`BufferStore`、`Copy(size, alignment)`、`Allocate(size, alignment)` | 对 `MemorySegment` 按偏移读写；大结构体按值传递时 `Copy` 一块临时内存；`Allocate` 在本次调用的临时 arena 里要一块 buffer |
| 指针拆装 | `SegmentBase`、`SegmentOffset(allowHeap)`、`BoxAddress(size, align, needsScope)`、`UnboxAddress`（`Cast` 转换） | 把 `MemorySegment` 拆成基址/偏移，或把寄存器里的地址值重新装箱成 `MemorySegment`（返回 `ADDRESS` 时） |
| 栈操作 | `Dup`、`ShiftLeft`、`ShiftRight` | 配方内部复制与位拼接 |
| 辅助 | `Cast` 枚举 | 尾部对齐、截断和符号扩展 |

指针参数在两种模式下的配方不同，这是堆访问安全的核心：

```java
                case POINTER -> {
                    VMStorage storage = storageCalculator.nextStorage(StorageType.INTEGER);
                    if (useAddressPairs) {
                        bindings.dup()
                                .segmentBase()
                                .vmStore(storage, Object.class)
                                .segmentOffsetAllowHeap()
                                .vmStore(null, long.class);
                    } else {
                        bindings.unboxAddress();
                        bindings.vmStore(storage, long.class);
                    }
                }
```

- 默认（`useAddressPairs = false`）：`unboxAddress` 先检查 segment 必须是 native（`SharedUtils.unboxSegment` → `checkNative`，堆 segment 直接报 `Heap segment not allowed: ...`），再取出裸地址填进一个寄存器槽。
- `Linker.Option.critical(true)`（`Critical.ALLOW_HEAP`）时：把一个指针参数变成**两个低层参数** `(Object, long)` —— 对象（堆中的基址引用）与偏移量。`vmStore(null, long.class)` 的 `storage` 为 `null`，按 `Binding.VMStore` 的 javadoc 表示「这个值要传给 VM stub，但没有显式目标寄存器（如 oop offset）」：`calleeMethodType` 仍按 `VMStore.type()` 把它算作一个参数，`argMoves` 对应位置是 `null` 洞；HotSpot 的 `NEP_makeDowncallStub` 跳过 `null` 不生成 `VMStorage`，`downcall_filter_offset_regs` 再把紧跟 `T_OBJECT` 的 offset 参数滤掉，`add_offsets_to_oops` 改为把堆基址加到 offset 上（后文详述）。

`CallingSequenceBuilder` 负责把「每个参数一组 Binding」拆成两张表：`argumentBindings`（每个参数一份配方）与 `returnBindings`；同时把 `needsReturnBuffer`、`returnBufferSize`、`allocationSize` 算出来：存在多个寄存器返回值（如 SysV 的 `rax+rdx` 或 `xmm0+xmm1` 同时有值）时返回 `true`，返回缓冲区大小是所有返回 `VMStorage` 大小之和；`allocationSize` 则是返回缓冲区加上 `Copy`/`Allocate` 等中间缓冲的总字节数。

### CallingSequence: Read-Only View of a Recipe

`CallingSequence` 只是把 `CallingSequenceBuilder` 的结果包成一个不可变对象，但它的派生方法把「Java 选项」翻译成了「VM 桩参数」：

```java
    public int capturedStateMask() {
        return linkerOptions.capturedCallStateMask();
    }

    public boolean needsTransition() {
        return !linkerOptions.isCritical();
    }

    public boolean usingAddressPairs() {
        return linkerOptions.allowsHeapAccess();
    }

    public int numLeadingParams() {
        return 2 + (linkerOptions.hasCapturedCallState() ? 1 : 0); // 2 for addr, allocator
    }
```

一张对照表能把这四个值一路追到 HotSpot：

| CallingSequence 派生值 | 来源 | 传入 `NativeEntryPoint.make` 后影响什么 |
| :-- | :-- | :-- |
| `needsReturnBuffer()` / `returnBufferSize()` | 返回值是否落在 ≥2 个 `VMStorage` | 是否在方法类型里插入 return buffer 地址；downcall 桩把输出寄存器写进 buffer；upcall 桩在栈上留出 ret_buf |
| `capturedStateMask()` | `CaptureCallState.mask` | 非 0 时 `NativeEntryPoint` 多接一个 capture 参数，桩内调用 `DowncallLinker::capture_state` |
| `needsTransition()` | `!critical` | 为假时桩**不写线程状态、不建 OopMap、不做 safepoint poll 与 reguard** |
| `usingAddressPairs()` | `critical(true)` | 为真时指针参数走 `(Object, long)` 双槽；capture 参数也变成 `(heap base, offset)` 两槽 |

## Downcall: From Recipe to MethodHandle

`CallArranger.arrangeDowncall` 依次做三件事：`new DowncallLinker(CSysV, bindings.callingSequence).getBoundMethodHandle()` → 变参函数抹掉末尾的 `nVectorArgs` 占位参数 → 内存返回走 `adaptDowncallForIMR`。核心是 `DowncallLinker.getBoundMethodHandle`：

```java
    public MethodHandle getBoundMethodHandle() {
        Binding.VMStore[] argMoves = argMoveBindingsStream(callingSequence).toArray(Binding.VMStore[]::new);
        Binding.VMLoad[] retMoves = retMoveBindings(callingSequence);

        MethodType leafType = callingSequence.calleeMethodType();

        NativeEntryPoint nep = NativeEntryPoint.make(
            abi,
            toStorageArray(argMoves),
            toStorageArray(retMoves),
            leafType,
            callingSequence.needsReturnBuffer(),
            callingSequence.capturedStateMask(),
            callingSequence.needsTransition(),
            callingSequence.usingAddressPairs()
        );
        MethodHandle handle = JLIA.nativeMethodHandle(nep);

        if (USE_SPEC) {
            handle = BindingSpecializer.specializeDowncall(handle, callingSequence, abi);
         } else {
            InvocationData invData = new InvocationData(handle, callingSequence);
            handle = insertArguments(MH_INVOKE_INTERP_BINDINGS.bindTo(this), 2, invData);
            MethodType interpType = callingSequence.callerMethodType();
            if (callingSequence.needsReturnBuffer()) {
                // Return buffer is supplied by invokeInterpBindings
                assert interpType.parameterType(0) == MemorySegment.class;
                interpType = interpType.dropParameterTypes(0, 1);
            }
            MethodHandle collectorInterp = makeCollectorHandle(interpType);
            handle = collectArguments(handle, 1, collectorInterp);
            handle = handle.asType(handle.type().changeReturnType(interpType.returnType()));
         }

        assert handle.type().parameterType(0) == SegmentAllocator.class;
        assert handle.type().parameterType(1) == MemorySegment.class;
        handle = foldArguments(handle, 1, SharedUtils.MH_CHECK_SYMBOL);

        handle = SharedUtils.swapArguments(handle, 0, 1); // normalize parameter order

        return handle;
    }
```

拆开看：

**第一步，从配方里抽出桩要知道的「落脚点」**。`argMoves` 是全部参数配方中的 `VMStore`（按配方顺序排列，就是 native 函数要接收的寄存器/栈槽序列）；`retMoves` 是返回配方中的 `VMLoad`（结果从哪些寄存器/槽取回）。`leafType` 是 `calleeMethodType()`：一个只含 primitive 的方法类型，前导参数由 `CallingSequence` 的约定决定（symbol 地址、可选的 return buffer 地址、可选的 capture state 地址或 `(heap base, offset)` 对，之后才是真正的低层参数）。`NativeEntryPoint.make` 的 `checkMethodType` 会用断言逐一核对这段前缀，例如 `"Multiple register return, but needsReturnBuffer was false"`、`"Function address expected at index 0"`。

**第二步，把 `NativeEntryPoint` 变成 `MethodHandle`**。`JLIA` 是内部访问接口，`nativeMethodHandle(nep)` 的实现只有一行 `NativeMethodHandle.make(nep)`。`NativeMethodHandle`（`java.lang.invoke` 包里的非 public 类）构造一个 LambdaForm：取出 `nep`，把原参数加上 `nep` 转发给 `MethodHandle.linkToNative`：

```java
    private static LambdaForm makePreparedLambdaForm(MethodType mtype) {
        MethodType linkerType = mtype
                .appendParameterTypes(Object.class); // NEP
        MemberName linker = new MemberName(MethodHandle.class, "linkToNative", linkerType, REF_invokeStatic);
        // ... 解析 MemberName，生成 LambdaForm 名表
        names[GET_NEP] = new LambdaForm.Name(Lazy.NF_internalNativeEntryPoint, names[NMH_THIS]);
        // ... outArgs 最后一个位置填入 nep，调用 linkToNative
        LambdaForm lform = LambdaForm.create(ARG_LIMIT, names, LAST_RESULT);
        // This is a tricky bit of code.  Don't send it through the LF interpreter.
        lform.compileToBytecode();
        return lform;
    }
```

`MethodHandle.linkToNative(Object... args)` 是 `@IntrinsicCandidate` 的 `static native` 方法。JIT（C1/C2）会把它的调用内联成一条跳向 `nep.downcallStubAddress` 的直接调用；没有内建时走同名 native 方法的慢路径。LambdaForm 被直接 `compileToBytecode()`，是为了不让这个特殊形态先经过 LambdaForm 解释器。

**第三步，把「摆参数」编掉**。`USE_SPEC` 来自系统属性 `jdk.internal.foreign.DowncallLinker.USE_SPEC`（默认 `true`）。打开时 `BindingSpecializer.specializeDowncall` 用 JDK 的 Class-File API（`java.lang.classfile.ClassFile`）现生成一个 hidden class，把一条条 `Binding` 直接展开成字节码，再用 `defineHiddenClassWithClassData(bytes, leafHandle, false)` 把 `leafHandle` 放进 class data、`findStatic` 拿到最终 `MethodHandle`。等价地，关掉 `USE_SPEC` 会走 `invokeInterpBindings(SegmentAllocator allocator, Object[] args, InvocationData invData)`：它用 `BindingInterpreter` 解释式地 box/unbox，临时内存取自 `SharedUtils.newBoundedArena(callingSequence.allocationSize())`（或 `DUMMY_ARENA`），对每个 `AddressLayout` 参数做 `sessionImpl().acquire0()` / 在 `finally` 里 `release0()`（保证调用期间 segment 所属会话不被关闭），并在返回多寄存器时把结果逐个写进 return buffer 再用 `allocator` 装箱。

**收尾，归一化**。`AbstractLinker.downcallHandle0` 在缓存之外又套了两层参数适配：`maybeCheckCaptureSegment` 对第 3 个参数（capture segment）做 `Objects.requireNonNull` + 非 `MemorySegment.NULL` 检查并切到 `CapturableState.LAYOUT` 大小（防止拿过小的 buffer 让桩越界写）；`maybeInsertAllocator` 在返回值不是 `GroupLayout` 时把第 2 个参数（`SegmentAllocator`）固定为 `THROWING_ALLOCATOR`。`getBoundMethodHandle` 最后 `foldArguments(handle, 1, MH_CHECK_SYMBOL)` 把符号非空检查折进第 1 个参数（这样即使有人拿到不带地址的模板句柄也不会传 `NULL` 进去），再 `swapArguments(handle, 0, 1)` 把参数顺序统一成 `(symbol, allocator, ...)`，于是 `downcallHandle(symbol, fd)` 只需 `bindTo(symbol)`。

## HotSpot: Generating the Downcall Stub

`NativeEntryPoint` 是 Java 侧一个很薄的对象：字段只有 `methodType` 与 `downcallStubAddress`（注释写着 “read by VM”），`static` 块 `registerNatives()`，`make(...)` 走 `SoftReferenceCache<CacheKey, NativeEntryPoint>` 缓存（`CacheKey` 由 `MethodType` 身份、`ABIDescriptor` 身份、`argMoves`/`retMoves` 列表、`needsReturnBuffer`、`capturedStateMask`、`needsTransition` 组成，`usingAddressPairs` 只参与参数类型校验、不进入缓存键），生成后由 `Cleaner` 注册 `() -> freeDowncallStub(downcallStub)`。`makeDowncallStub` 是 native 方法，落到 HotSpot 的 `nativeEntryPoint.cpp`：

```cpp
JNI_ENTRY(jlong, NEP_makeDowncallStub(JNIEnv* env, jclass _unused, jobject method_type, jobject jabi,
                                      jobjectArray arg_moves, jobjectArray ret_moves,
                                      jboolean needs_return_buffer, jint captured_state_mask,
                                      jboolean needs_transition))
  ResourceMark rm;
  const ABIDescriptor abi = ForeignGlobals::parse_abi_descriptor(jabi);

  oop type = JNIHandles::resolve(method_type);
  objArrayOop arg_moves_oop = oop_cast<objArrayOop>(JNIHandles::resolve(arg_moves));
  objArrayOop ret_moves_oop = oop_cast<objArrayOop>(JNIHandles::resolve(ret_moves));
  int pcount = java_lang_invoke_MethodType::ptype_count(type);
  int pslots = java_lang_invoke_MethodType::ptype_slot_count(type);
  BasicType* basic_type = NEW_RESOURCE_ARRAY(BasicType, pslots);

  GrowableArray<VMStorage> input_regs(pcount);
  for (int i = 0, bt_idx = 0; i < pcount; i++) {
    oop type_oop = java_lang_invoke_MethodType::ptype(type, i);
    BasicType bt = java_lang_Class::as_BasicType(type_oop);
    basic_type[bt_idx++] = bt;
    oop reg_oop = arg_moves_oop->obj_at(i);
    if (reg_oop != nullptr) {
      input_regs.push(ForeignGlobals::parse_vmstorage(reg_oop));
    }
    if (bt == BasicType::T_DOUBLE || bt == BasicType::T_LONG) {
      basic_type[bt_idx++] = T_VOID;
      // we only need these in the basic type
      // NativeCallingConvention ignores them, but they are needed
      // for JavaCallingConvention
    }
  }

  jint outs = ret_moves_oop->length();
  GrowableArray<VMStorage> output_regs(outs);
  oop type_oop = java_lang_invoke_MethodType::rtype(type);
  BasicType  ret_bt = java_lang_Class::primitive_type(type_oop);
  for (int i = 0; i < outs; i++) {
    // note that we don't care about long/double upper halfs here:
    // we are NOT moving Java values, we are moving register-sized values
    output_regs.push(ForeignGlobals::parse_vmstorage(ret_moves_oop->obj_at(i)));
  }

  RuntimeStub* stub = DowncallLinker::make_downcall_stub(basic_type, pslots, ret_bt, abi,
                                                         input_regs, output_regs,
                                                         needs_return_buffer, captured_state_mask,
                                                         needs_transition);
  if (stub == nullptr) {
    return 0;
  }
  return (jlong) stub->code_begin();
JNI_END
```

几个容易忽略的要点：

- **`long`/`double` 要占两个 `BasicType` 槽**：第二个槽填 `T_VOID`，因为接下来要用 `SharedRuntime::java_calling_convention` 算 Java 侧怎么传这些参数（Java slot 是不定长编码，64 位值占两 slot）。
- **`arg_moves_oop->obj_at(i)` 允许为 `null`**：`InputRegs` 只收集非空位置；`input_regs` 与 `argMoves` 的对应关系由「配方里 `VMStore` 的序列」保证。
- **stub 是一个 `RuntimeStub`**：`DowncallLinker::make_downcall_stub` 用 `CodeBuffer code("nep_invoker_blob", 256 + num_args * 16, 1)` 分配代码缓冲，`StubGenerator::generate()` 填充后 `RuntimeStub::new_runtime_stub("nep_invoker_blob", &code, g.frame_complete(), g.framesize(), g.oop_maps(), false, false)`。`g.oop_maps()` 只在 `needs_transition` 时 `new OopMapSet()`，否则是 `nullptr`。
- **释放**：`freeDowncallStub0(long)` → `NEP_freeDowncallStub` → `CodeCache::find_blob((char*) invoker)` → `RuntimeStub::free(cb->as_runtime_stub())`。

### Stub Frame Layout

x86_64 的 `DowncallLinker::StubGenerator::generate()` 先算一块 16 字节对齐的栈帧，结构（从高地址到低地址）是：

```text
FP ->  |                     |
       |---------------------| = frame_bottom_offset
       | capture state buf   |   （可选，needs captured_state_mask != 0）
       |---------------------| = StubLocations::CAPTURED_STATE_BUFFER
       | return buffer       |   （可选，needs_return_buffer）
       |---------------------| = StubLocations::RETURN_BUFFER
       | out/stack args      |   |  ret. val. spill area
       |---------------------| or|  （spill 区与前面的 out args 复用同一块空间，
SP ->  | shadow space        |   |   因为两者使用时刻不重叠）
```

尺寸由三部分决定：`_abi._shadow_space_bytes`（SysV 为 0，Windows x64 为 32）+ `compute_out_arg_bytes(_input_registers)`（出参中落在栈上的槽的最大末端偏移，向上取 8 对齐）+ 可选的 return buffer / capture buffer（各 8 字节）。当 `!_needs_return_buffer` 时，返回寄存器里的结果在后续 runtime 调用（`capture_state`、safepoint 慢路径）前后需要跨调用保存，这时用 `RegSpiller` 生成一块 spill 区，位置恰好可以与 out args / shadow space 复用。

### Stub Execution Sequence

**① 建立栈帧、进入 native 状态**。`__ enter()` 后按 `allocated_frame_size` 减 `rsp`；`_frame_complete` 取在减栈之后（供栈回溯定位帧）。若 `needs_transition`，在写入线程状态之前先登记 OopMap：

```cpp
  if (_needs_transition) {
    __ block_comment("{ thread java2native");
    address the_pc = __ pc();
    __ set_last_Java_frame(rsp, rbp, (address)the_pc, rscratch1);
    OopMap* map = new OopMap(_frame_size_slots, 0);
    _oop_maps->add_gc_map(the_pc - start, map);

    // State transition
    __ movl(Address(r15_thread, JavaThread::thread_state_offset()), _thread_in_native);
    __ block_comment("} thread java2native");
  }
```

**② 处理堆访问的地址对**。`has_objects` 由 `downcall_filter_offset_regs` 判断（只有 `allowsHeapAccess` 的指针参数才会贡献 `T_OBJECT` 槽）；`assert(!(_needs_transition && has_objects), "can not pass objects when doing transition")` —— 这行断言说明为什么堆访问必须搭 `critical`：`critical(true)` 时 `needs_transition` 为假，线程名义上仍在 Java 状态，才允许把「堆里的 oop 基址」当参数传来，并在调用前由 `add_offsets_to_oops` 现场合成实际地址（`pd_add_offset_to_oop` 对寄存器/栈槽分别做 `addptr`）。

**③ 参数 shuffle 与调用**。`out_regs = replace_place_holders(_input_registers, locs)` 把配方里的 `PLACEHOLDER` 替换成真实位置：`TARGET_ADDRESS` → `locs.set(StubLocations::TARGET_ADDRESS, _abi._scratch1)`，它正好是 `r10`（`r10`/`r11` 在 SysV 里是 scratch，跨调用不会被依赖，因此可直接当目标地址寄存器）；`RETURN_BUFFER` / `CAPTURED_STATE_BUFFER` 用 `set_frame_data(...)` 指向栈帧内偏移。然后 `ArgumentShuffle arg_shuffle(filtered_java_regs, out_regs, shuffle_reg)` 与 `arg_shuffle.generate(_masm, shuffle_reg, 0, _abi._shadow_space_bytes)` 生成搬移指令：源是 Java calling convention 下的参数位置，目标是 native ABI 的寄存器/栈槽；遇到寄存器的环依赖时，`ArgumentShuffle::ComputeMoveOrder` 用临时寄存器 `rbx` 打断环（`break_cycle(shuffle_temp)`）。之后：

```cpp
  __ block_comment("{ argument shuffle");
  arg_shuffle.generate(_masm, shuffle_reg, 0, _abi._shadow_space_bytes);
  __ block_comment("} argument shuffle");

  __ call(as_Register(locs.get(StubLocations::TARGET_ADDRESS)));
  assert(!_abi.is_volatile_reg(r15_thread), "Call assumed not to kill r15");
```

**④ 返回缓冲区与错误码捕获**。若 `needs_return_buffer`，把输出寄存器（`output_registers` 里的 INTEGER 按 8 字节、VECTOR 按 16 字节）逐个写回栈帧中 return buffer 指向的内存；若 `captured_state_mask != 0`，把返回寄存器先 spill、以 `captured_state_buffer` 与 mask 为参 `runtime_call` 进 `DowncallLinker::capture_state`，返回后再 fill：

```cpp
JVM_LEAF(void, DowncallLinker::capture_state(int32_t* value_ptr, int captured_state_mask))
  // keep in synch with jdk.internal.foreign.abi.CapturableState
  enum PreservableValues {
    NONE = 0,
    GET_LAST_ERROR = 1,
    WSA_GET_LAST_ERROR = 1 << 1,
    ERRNO = 1 << 2
  };
#ifdef _WIN64
  if (captured_state_mask & GET_LAST_ERROR) {
    *value_ptr = GetLastError();
  }
  value_ptr++;
  if (captured_state_mask & WSA_GET_LAST_ERROR) {
    *value_ptr = WSAGetLastError();
  }
  value_ptr++;
#endif
  if (captured_state_mask & ERRNO) {
    *value_ptr = errno;
  }
JVM_END
```

`capture_state` 是 `JVM_LEAF`（不进入 VM、不分配、不 safepoint），所以可以在 native 状态里直接调用；它读的 `errno` / `GetLastError` 是线程局部值，必须在**从 C 函数返回之后、再次进入 Java 之前**读取，这个时间窗口就是桩里这两行排列的原因。

**⑤ 回到 Java：检查 safepoint、异常、栈 guard**。`needs_transition` 时进入 native2java 段：

```cpp
    __ block_comment("{ thread native2java");
    __ restore_cpu_control_state_after_jni(rscratch1);

    __ movl(Address(r15_thread, JavaThread::thread_state_offset()), _thread_in_native_trans);

    // Force this write out before the read below
    if (!UseSystemMemoryBarrier) {
      __ membar(Assembler::Membar_mask_bits(
              Assembler::LoadLoad | Assembler::LoadStore |
              Assembler::StoreLoad | Assembler::StoreStore));
    }

    __ safepoint_poll(L_safepoint_poll_slow_path, true /* at_return */, false /* in_nmethod */);
    __ cmpl(Address(r15_thread, JavaThread::suspend_flags_offset()), 0);
    __ jcc(Assembler::notEqual, L_safepoint_poll_slow_path);

    __ bind(L_after_safepoint_poll);

    // change thread state
    __ movl(Address(r15_thread, JavaThread::thread_state_offset()), _thread_in_Java);

    __ block_comment("reguard stack check");
    __ cmpl(Address(r15_thread, JavaThread::stack_guard_state_offset()), StackOverflow::stack_guard_yellow_reserved_disabled);
    __ jcc(Assembler::equal, L_reguard);
    __ bind(L_after_reguard);

    __ reset_last_Java_frame(true);
    __ block_comment("} thread native2java");
```

三个退出路径很直白：先 `restore_cpu_control_state_after_jni`（恢复 x87 控制字/MXCSR 等），把状态改成 `_thread_in_native_trans` 并插内存屏障，然后 `safepoint_poll` 检查是否有待处理的 safepoint 或 suspend；命中就走 `L_safepoint_poll_slow_path`（`JavaThread::check_special_condition_for_native_trans`，必要时同样 spill/fill 返回值）；回到 `_thread_in_Java` 后检查栈 guard 是否处于 yellow 区间被禁用的状态，若是则调 `SharedRuntime::reguard_yellow_pages`；最后 `reset_last_Java_frame(true)` 清掉第①步设的 `last_Java_frame`，`leave(); ret(0)`。慢路径里调用 `runtime_call` 前都统一 `vzeroupper` + 记录 `rsp` + `subptr(rsp, frame::arg_reg_save_area_bytes)`（Windows 保留给参数寄存器的 shadow）+ 16 字节对齐 + `call` + 恢复 `rsp` + `reinit_heapbase()`。

**⑥ 另一套架构与另一种实现**。aarch64 的 `DowncallLinker::StubGenerator::generate()` 结构逐段对应：`blr` 调目标、shuffle 临时寄存器换成 `r19`、`rt_call` 调 `capture_state` / `reguard_yellow_pages`；`foreignGlobals_aarch64` 提供自己的 `ABIDescriptor::is_volatile_reg` 与寄存器解析。Windows x64、ppc64、riscv64、s390 各自有自己的 `ABIDescriptor` 与 `CallArranger`（在各自 `abi` 子包里），但共享同一套 `DowncallLinker` / `StubLocations` / `ArgumentShuffle` 骨架。VM 不支持原生 linker 时走的 `FallbackLinker` 则是另一条路：把调用交给 libffi（`fallback.LibFallback` / `FFIABI`），不生成 HotSpot 桩，也不在本篇展开。

### What critical Actually Eliminates

把 `Linker.Option.critical` 的 javadoc 与上面的生成代码对照，就能看清它到底改变了什么：

- `CallingSequence.needsTransition() = !isCritical()` → 桩里**整段 `java2native` 与 `native2java` 都不生成**：不写 `thread_state_offset`，不建 `OopMapSet`（`oop_maps == nullptr`）。
- 因而也**没有 safepoint poll、suspend 检查、栈 guard reguard 与 `reset_last_Java_frame`**；`capture_state` 那段的 spill/fill 也只在需要时才有。
- `critical(true)` 额外打开 `allowsHeapAccess`：指针参数变成地址对，`has_objects` 成立，才能要求 JVM 把堆里的 `MemorySegment` 临时暴露成 native 地址；这个机制要求线程**没有经历状态切换**（否则 GC 会把 oop 移走而桩不知道）。这就是断言 `can not pass objects when doing transition` 的由来。

所以「critical 不是性能开关」：它换掉的是 JVM 对这次调用的全部可见性承诺。目标函数只要耗时较长、阻塞、或回调进 Java（upcall），线程就会带着过期的 `_thread_in_Java` 状态和缺失的 safepoint 点停留在 native 里，GC 与 safepoint 协调随之出错 —— 正是 javadoc 里 “likely to have adverse effects, such as loss of performance or JVM crashes” 的机制来源。

## Upcall: Letting C Safely Call Back into Java

### From upcallStub to UpcallStubFactory

`CallArranger.arrangeUpcall` 的流程是 `getBindings(mt, cDesc, true, options)` 之后再交给 `SharedUtils.arrangeUpcallHelper`：

```java
    public static UpcallStubFactory arrangeUpcall(MethodType mt, FunctionDescriptor cDesc, LinkerOptions options) {
        Bindings bindings = getBindings(mt, cDesc, true, options);
        final boolean dropReturn = true; /* drop return, since we don't have bindings for it */
        return SharedUtils.arrangeUpcallHelper(mt, bindings.isInMemoryReturn, dropReturn, CSysV,
                bindings.callingSequence);
    }
```

`arrangeUpcallHelper` 先处理内存返回（`isInMemoryReturn` 时用 `adaptUpcallForIMR` 在外层做 buffer copy），再调 `UpcallLinker.makeFactory(targetType, abi, callingSequence)`。方向反转体现在 `UpcallLinker.makeFactory` 里：`argMoves` 取的是 `Binding.VMLoad`（C 传进来的寄存器值要被读出来、box 成 Java 参数），`retMoves` 取的是 `Binding.VMStore`（Java 返回值要写回寄存器）。配方有两种执行方式：

```java
        UnaryOperator<MethodHandle> doBindingsMaker;
        if (USE_SPEC) {
            MethodHandle doBindings = BindingSpecializer.specializeUpcall(targetType, callingSequence, abi);
            doBindingsMaker = target -> {
                MethodHandle handle = MethodHandles.insertArguments(doBindings, 0, target);
                assert handle.type() == llType;
                return handle;
            };
        } else {
            Map<VMStorage, Integer> argIndices = SharedUtils.indexMap(argMoves);
            Map<VMStorage, Integer> retIndices = SharedUtils.indexMap(retMoves);
            int spreaderCount = callingSequence.calleeMethodType().parameterCount();
            if (callingSequence.needsReturnBuffer()) {
                spreaderCount--; // return buffer is dropped from the argument list
            }
            final int finalSpreaderCount = spreaderCount;
            InvocationData invData = new InvocationData(argIndices, retIndices, callingSequence, retMoves, abi);
            MethodHandle doBindings = insertArguments(MH_INVOKE_INTERP_BINDINGS, 2, invData);
            doBindingsMaker = target -> {
                target = target.asSpreader(Object[].class, finalSpreaderCount);
                MethodHandle handle = MethodHandles.insertArguments(doBindings, 0, target);
                handle = handle.asCollector(Object[].class, llType.parameterCount());
                return handle.asType(llType);
            };
        }

        VMStorage[] args = Arrays.stream(argMoves).map(Binding.Move::storage).toArray(VMStorage[]::new);
        VMStorage[] rets = Arrays.stream(retMoves).map(Binding.Move::storage).toArray(VMStorage[]::new);
        CallRegs conv = new CallRegs(args, rets);
        return (target, scope) -> {
            assert target.type() == targetType;
            MethodHandle doBindings = doBindingsMaker.apply(target);
            checkPrimitive(doBindings.type());
            doBindings = insertArguments(exactInvoker(doBindings.type()), 0, doBindings);
            long entryPoint = makeUpcallStub(doBindings, abi, conv,
                    callingSequence.needsReturnBuffer(), callingSequence.returnBufferSize());
            if (entryPoint == 0) {
                throw new OutOfMemoryError("Failed to allocate upcall stub");
            }
            return UpcallStubs.makeUpcall(entryPoint, scope);
        };
```

要点：

- **`USE_SPEC` 默认 `true`**（`jdk.internal.foreign.UpcallLinker.USE_SPEC`）。`BindingSpecializer.specializeUpcall` 生成的 hidden class **必须立即初始化**（`defineHiddenClass(bytes, true)`），源码注释解释了原因：upcall stub 没有 clinit 屏障，而它最终调用到的 c2i adapter 慢路径处理不了「调用者就是 upcall stub」这种代码形态。downcall 的 hidden class 则是 `defineHiddenClassWithClassData(..., false)`、不急着初始化。
- **`checkPrimitive(doBindings.type())`**：低层 MH 类型必须「返回值是 primitive，且每个参数都是 primitive」，否则 `IllegalArgumentException("MethodHandle type must be primitive: ...")`。
- **`exactInvoker` 包装**：`insertArguments(exactInvoker(doBindings.type()), 0, doBindings)` 得到签名仍为 `llType`（低层全 primitive）的 MH。这一步把「参数个数任意的低层调用」统一成一个标准的 MethodHandle 调用形态，桩只需要认一种 callee。
- **`CallRegs`**：`record CallRegs(VMStorage[] argRegs, VMStorage[] retRegs)`，与 HotSpot 的 `struct CallRegs { GrowableArray<VMStorage> _arg_regs; GrowableArray<VMStorage> _ret_regs; }` 一一对应；它告诉桩：C 侧会从哪些寄存器（`arg_regs`，首项是 `TARGET_ADDRESS` 占位符）取参、要把结果放回哪些寄存器（`ret_regs`）。
- **native 入口**：`makeUpcallStub` 是 `UpcallLinker` 的 native 方法，落到 `upcallLinker.cpp` 的 `UL_MakeUpcallStub`：为 `doBindings`（receiver）建一个 **global JNI handle**（桩比 Java 调用活得久，不能只存局部引用），把 `MethodHandle.type` 转成 `out_sig_bt` 数组（第 0 位 `T_OBJECT` 是 receiver，`long`/`double` 补 `T_VOID` 槽），然后调 `UpcallLinker::make_upcall_stub(...)`。

### UpcallStub Frame Layout and Call Sequence

x86_64 的 `UpcallLinker::make_upcall_stub` 分配一个 `UpcallStub` CodeBlob（非 PRODUCT 构建下名字带签名 `upcall_stub_<sig>`），栈帧从高到低：

```text
FP ->  |                     |
       |---------------------| = frame_bottom_offset
       | ret_buf（可选）     |   多寄存器返回时由桩持有、传给 Java 侧写结果
       |---------------------| = ret_buf_offset
       | FrameData           |   UpcallStub::FrameData：thread / 新旧 handle block / frame anchor
       |---------------------| = frame_data_offset
       | reg_save_area       |   按 ABI 保存的非 volatile 寄存器（+ 非 Windows 的 mxcsr）
       |---------------------| = reg_save_area_offset
       | arg_save_area       |   C 传参寄存器的 spill 区
       |---------------------| = arg_save_area_offset
       | res_save_area       |   返回寄存器的 spill 区
       |---------------------| = res_save_area_offset
SP ->  | out_arg_area        |   Java 调用参数区；兼作 native 调用的 shadow space
```

`compute_reg_save_area_size` 按 `abi.is_volatile_reg` 逐个问 ABIDescriptor：非 volatile 的通用寄存器按 8 字节、非 volatile 的 XMM 寄存器按 `UseAVX` 级别（3 则 64 字节、1 则 32、否则 16）算空间；`#ifndef _WIN64` 还加上 8 字节的 `mxcsr`。执行序列：

1. `enter()`；若 `abi._stack_alignment_bytes % 16 != 0`（例如 macOS 的 16 字节对齐约定下的调用方 16 对齐差异）先 `andptr(rsp, -StackAlignmentInBytes)` 强制对齐，再 `subptr(rsp, frame_size)`。
2. **总是先 spill 全部传参寄存器**（`arg_spiller.generate_spill`）：因为接下来要 `call` C++ 的 `on_entry`，C++ 约定可能破坏传参寄存器；spill 后恢复寄存器值再 shuffle。随后 `preserve_callee_saved_registers`。
3. `on_entry`：把 `FrameData` 地址传进去，返回值放到 `r15_thread`，`reinit_heapbase()`。
4. 从 `arg_save_area` fill 回寄存器；如果 `needs_return_buffer`，把 `RETURN_BUFFER` 占位符（在 `locs` 里是 `abi._scratch1`）设成栈上 `ret_buf` 地址；然后 `arg_shuffle.generate(_masm, shuffle_reg, abi._shadow_space_bytes, 0)` 把 C ABI 的实参搬进 Java calling convention 的入参布局（`in_regs` → `filtered_out_regs`，后者已经用 `upcall_filter_receiver_reg` 去掉恒为 receiver 的第一项）。
5. **加载目标并调用**：

```cpp
  __ block_comment("{ load target ");
  __ movptr(j_rarg0, (intptr_t)receiver);
  __ call(RuntimeAddress(StubRoutines::upcall_stub_load_target())); // puts target Method* in rbx
  __ block_comment("} load target ");

  __ push_cont_fastpath();

  __ call(Address(rbx, Method::from_compiled_offset()));

  __ pop_cont_fastpath();
```

`StubRoutines::upcall_stub_load_target()` 从 `j_rarg0`（即第 0 个 Java 参数，receiver MH）取出 `Method*` 放进 `rbx`；`call [rbx + Method::from_compiled_offset()]` 直接跳到该 MH 的**编译入口**。`push_cont_fastpath` / `pop_cont_fastpath` 成对出现，是因为回调进入 Java 后可能切到虚拟线程（continuation），这里给栈上残留的 fastpath 缓存做保护。

6. **返回结果**：非内存返回且只有 1 个返回寄存器时，Java 侧约定返回位置（INTEGER 型 `rax`、浮点 `xmm0`）与 C ABI 的目标位置一致（`#ifdef ASSERT` 里直接断言）；内存返回时，桩把 `ret_buf` 里的返回值按 8/16 字节重新读入 `call_regs._ret_regs` 指定的寄存器。随后结果先 spill 到 `res_save_area`。
7. `on_exit`（恢复线程状态、还原 handle block 与 frame anchor），`restore_callee_saved_registers`，fill 返回寄存器，`leave(); ret(0)`。

### on_entry and on_exit: Thread Attachment and State Transitions

upcall 的「从 native 线程进入 Java」比 downcall 的进入复杂，因为**调用方可能是根本没附着到 VM 的 native 线程**（典型场景：libc / 线程池回调）。`maybe_attach_and_get_thread` 用一个 C++ 线程局部对象解决附着/分离的生命周期问题：

```cpp
struct UpcallContext {
  Thread* attachedThread;

  ~UpcallContext() {
    if (attachedThread != nullptr) {
      JavaVM_ *vm = (JavaVM *)(&main_vm);
      vm->functions->DetachCurrentThread(vm);
    }
  }
};

APPROVED_CPP_THREAD_LOCAL UpcallContext threadContext;

JavaThread* UpcallLinker::maybe_attach_and_get_thread() {
  JavaThread* thread = JavaThread::current_or_null();
  if (thread == nullptr) {
    JavaVM_ *vm = (JavaVM *)(&main_vm);
    JNIEnv* p_env = nullptr; // unused
    jint result = vm->functions->AttachCurrentThreadAsDaemon(vm, (void**) &p_env, nullptr);
    guarantee(result == JNI_OK, "Could not attach thread for upcall. JNI error code: %d", result);
    thread = JavaThread::current();
    threadContext.attachedThread = thread;
    assert(!thread->has_last_Java_frame(), "newly-attached thread not expected to have last Java frame");
  }
  return thread;
}
```

源码注释解释了「不在每次 upcall 结束后立即 detach」的原因：同一个 native 线程之后可能反复回调 Java；立刻 detach 再 attach 会让 VM 为同一个 native 线程反复创建 Java 视图。改为用线程局部存储记住附着状态，**等线程真正退出、TLS 析构时**才 `DetachCurrentThread`。附着方式是 `AttachCurrentThreadAsDaemon`（后台线程，不阻止 JVM 退出）。

`on_entry` 的完整步骤（`upcallLinker.cpp`）：拿到 JavaThread → 断言当前状态是 `_thread_in_native` → 断言 `thread->can_call_java()` → 在状态切换**之前**分配 `JNIHandleBlock`（这一步可能阻塞，不能在刚切到 Java 的状态里做）→ `ThreadStateTransition::transition_from_native(thread, _thread_in_Java, false /* check_asyncs */)`（内含 safepoint 检查，所以 macOS 上还包了 `ThreadWXEnable wx(WXWrite, thread)`）→ `thread->clear_pending_exception()`（清掉残留的 pending exception，避免回调被 JNI 调用留下的异常干扰）→ 保存旧的 `active_handles`、备份并清空 `frame_anchor` → 装上新的 `JNIHandleBlock` 作为 active handles。`on_exit` 是严格逆序：恢复 active handles → 减 `java_call_counter` → 恢复 frame anchor → `transition_from_java(thread, _thread_in_native)` → 回到 native 后才 `JNIHandleBlock::release_block`（同样可能阻塞）。

**异常处理**是最需要记住的边界规则：

- `AbstractLinker.upcallStub` 先调 `SharedUtils.checkExceptions(target)`：如果 `target` 的 `MethodHandle.type().exceptionTypes()` 非空（声明了受检异常），直接 `IllegalArgumentException("Target handle may throw exceptions: ...")`。
- 即便如此，回调里仍可能抛运行时异常（如 NPE）。HotSpot 侧 `UpcallLinker::handle_uncaught_exception(oopDesc* exception)` 打印 “Uncaught exception:” 和栈，然后 `fatal("Unrecoverable uncaught exception encountered")`；未能特化的解释路径里，`invokeInterpBindings` 的 `catch (Throwable t)` 会交给 `SharedUtils.handleUncaughtException(t)`：`printStackTrace()` + “The VM will now exit” + `System.exit(1)`。

两种路径的措辞不同，但结论一致：**Java 异常不能穿过 C 栈帧**；回调必须在自己的 Java 代码里 `catch (Throwable)` 并转成返回值/错误码。

### UpcallStub Lifecycle

`UpcallStubs.makeUpcall(entry, arena)` 把「释放桩」挂到 Arena 的会话清理列表上：

```java
    @SuppressWarnings("restricted")
    static MemorySegment makeUpcall(long entry, Arena arena) {
        MemorySessionImpl.toMemorySession(arena).addOrCleanupIfFail(new MemorySessionImpl.ResourceList.ResourceCleanup() {
            @Override
            public void cleanup() {
                freeUpcallStub(entry);
            }
        });
        return MemorySegment.ofAddress(entry).reinterpret(arena, null); // restricted
    }
```

返回的 `MemorySegment` 是带「受限」标记、没有边界的裸地址封装，作用域绑定到 `arena`：`arena.close()` 时会触发 `cleanup()` → `freeUpcallStub(entry)` → native `freeUpcallStub0` → `UpcallStub::free(cb->as_upcall_stub())`；`CodeCache::find_blob((char*) addr)` 找不到对应 blob 时抛 `IllegalStateException("Not a stub address: ...")`。如果传入的 arena 已经关闭，`addOrCleanupIfFail` 会立刻执行清理，不会泄漏桩。

downcall 桩的生命周期则挂在 `NativeEntryPoint` 上：`NativeEntryPoint.make` 的缓存里 `CLEANER.register(nep, () -> freeDowncallStub(downcallStub))`，句柄随 `NativeEntryPoint` 一起不可达后由 Cleaner 线程释放 `RuntimeStub`；`NEP_CACHE` 是软引用缓存，GC 压力下缓存条目可以先行消失，但真正持有 stub 地址的对象只要还被谁引用着，stub 就活着。

## Where the Safety Checks Live

把 Basic/FFM 里那套「空间/时间/类型安全」的承诺，逐条落到实现层的落点：

| 约束 | 检查位置 | 行为 |
| :-- | :-- | :-- |
| native access 授权 | `AbstractLinker.downcallHandle` / `upcallStub` 首句 `Reflection.ensureNativeAccess(调用方类, Linker.class, 名称, false)` | 未放行按运行时策略告警或拒绝；后文不再重复校验 |
| 函数地址非空 | `AbstractLinker.downcallHandle` 的 `SharedUtils.checkSymbol(symbol)`；句柄内 `foldArguments(..., MH_CHECK_SYMBOL)` | `null` 或 `MemorySegment.NULL` → `IllegalArgumentException("Symbol is NULL: ...")` |
| 描述符布局合法 | `AbstractLinker.checkLayouts` | 非 canonical 值布局、非自然对齐、偏移/尾部大小不符、相邻 padding、顶层 `SequenceLayout` 均被拒绝 |
| 变参不能出现窄类型 | `AbstractLinker.validateVariadicLayouts` | 变参位上的 boolean/byte/char/short/float → `IllegalArgumentException` |
| 堆内 segment 不能直接当指针 | `SharedUtils.unboxSegment` → `checkNative`（默认路径与 `unboxAddress` 指令） | `IllegalArgumentException("Heap segment not allowed: ...")`；只有 `critical(true)` 的地址对模式例外 |
| capture segment 必须够大 | `SharedUtils.maybeCheckCaptureSegment` → `checkCaptureSegment` | 非 null、非 `NULL`，并 `asSlice(0, CapturableState.LAYOUT)` 截成规定大小后再交给桩 |
| 调用期间 segment 不被关 | 解释路径对 `AddressLayout` 参数调 `sessionImpl().acquire0()` / `finally release0()` | 关闭中的 arena 会因为仍有 active 引用而抛 `IllegalStateException`，不会在 native 使用中途被释放 |
| 中间缓冲的大小与复用 | `SharedUtils.LINKER_STACK`（`BufferStack`，`CarrierThreadLocal`，默认 256 字节、`-Djdk.internal.foreign.LINKER_STACK_SIZE` 可调） | 栈顶放不下本次 `allocationSize`（返回缓冲 + 配方拷贝缓冲）时退回 `Arena.ofConfined()`，不无限增长 |
| upcall 目标签名匹配 | `AbstractLinker.upcallStub` 的 `type.equals(target.type())` 与 `UpcallLinker.checkPrimitive` | 类型不匹配 → `Wrong method handle type`；非 primitive 低层类型 → `MethodHandle type must be primitive` |
| upcall 的回调边界 | `SharedUtils.checkExceptions`（构造期）+ `handle_uncaught_exception` / `handleUncaughtException`（运行期） | 受检异常在构造期拒绝；未捕获运行期异常打印栈并终止 VM |
| stub 的释放 | 会话清理列表（upcall）/ `Cleaner`（downcall） | 分别随 Arena 关闭或 `NativeEntryPoint` 回收释放 CodeBlob，避免可执行内存泄漏 |

## Debugging and Diagnostics

实现层留了不少开关，都是系统属性而非 `-XX` 参数，线上排查 ABI 粘合问题时很有用：

| 开关 | 作用位置 | 用途 |
| :-- | :-- | :-- |
| `-Djdk.internal.foreign.DowncallLinker.USE_SPEC=false` | `DowncallLinker.USE_SPEC`（默认 `true`） | 关闭 downcall 的 Binding 特化，退回 `invokeInterpBindings` 解释执行；怀疑 `BindingSpecializer` 生成的字节码有问题时做 A/B 对照 |
| `-Djdk.internal.foreign.UpcallLinker.USE_SPEC=false` | `UpcallLinker.USE_SPEC`（默认 `true`） | 同上，针对 upcall |
| `-Djdk.internal.foreign.UpcallLinker.DEBUG=true` | `UpcallLinker.invokeInterpBindings` | 解释路径下打印 `Java arguments:` 与 `Java return:`（对象数组 + 缩进） |
| `-Djdk.internal.foreign.abi.Specializer.DUMP_CLASSES_DIR=<dir>` | `BindingSpecializer.DUMP_CLASSES_DIR` | 把生成的 hidden class 字节码写到指定目录，配合 `javap -c -p` 逐条对照 `Binding` 配方 |
| `-Djdk.internal.foreign.abi.Specializer.PERFORM_VERIFICATION=true` | `BindingSpecializer.PERFORM_VERIFICATION` | 生成后额外跑 `ClassFile.of().verify(bytes)`，把 VerifyError 提前暴露 |
| `-Djdk.internal.foreign.CABI=SYS_V`（枚举名） | `CABI.computeCurrent()` | 强制指定 ABI 后端（测试与跨平台调试） |
| `-Djdk.internal.foreign.LINKER_STACK_SIZE=<bytes>` | `SharedUtils.LINKER_STACK_SIZE`（默认 256） | 调整线程局部中间缓冲栈大小；大结构体调用多时可调大以减少回退 `Arena.ofConfined()` |
| `-Xlog:foreign+downcall=trace` / `-Xlog:foreign+upcall=trace` | `DowncallLinker::StubGenerator::generate()`、`UpcallLinker::make_upcall_stub` 的 `LogTarget(Trace, foreign, downcall/upcall)` | 打印 `ArgumentShuffle::print_on` 的 move 列表；`stub->print_on` / `blob->print_on` 的反汇编输出受 `#ifndef PRODUCT` 保护，需要 debug/slowdebug 构建 |

## FFM and JNI: Implementation-Level Comparison

| 维度 | JNI | FFM |
| :-- | :-- | :-- |
| 入口与签名 | `native` 方法 + `javac -h` 生成头文件；`JNIEnv*` 显式传递 | `Linker.downcallHandle` 按 `FunctionDescriptor` 生成 `MethodHandle`；无头文件 |
| 参数封送 | 每个参数单独 JNI 转换（`jint`/`jlong`/`jobject` …），由 JNI wrapper 与声明式胶水逐项处理 | 一次描述符翻译成一套 `Binding` 配方；`BindingSpecializer` 生成字节码或 `BindingInterpreter` 解释 |
| 调用目标形态 | `JNIEnv` 函数表 + native 方法入口 | `NativeMethodHandle` → `linkToNative` 内建 → `nep_invoker_blob`（运行期生成的 `RuntimeStub`） |
| 线程状态 | 每个 `JNI` native 调用由 JNI wrapper 做 `java2native`/`native2java`；`GetPrimitiveArrayCritical` 等有单独约束 | stub 内联写线程状态、safepoint、reguard；`critical` 可整段省略这些步骤（代价是不能长跑/回调） |
| 回调 Java | `CallStatic*Method` 等经 `JavaCalls` 进入 Java；线程附着由 `AttachCurrentThread` 管 | `upcallStub` 生成 `UpcallStub` CodeBlob；`on_entry`/`on_exit` 做线程附着、handle block、状态切换 |
| 堆内存访问 | `Get*ArrayElements`/`Release*`、`GetPrimitiveArrayCritical` 等成对 API，越界是未定义行为 | `MemorySegment` + Arena；默认只允许堆外；`critical(true)` 时以 `(Object, long)` 地址对暴露堆内存 |
| 符号解析 | `RegisterNatives` / 动态导出 | `SymbolLookup` 把名字解析成 `MemorySegment`；`checkSymbol` 在入口与句柄内双重非空检查 |
| 释放 | `UnregisterNatives`、引用表手工释放 | `NativeEntryPoint` 的 `Cleaner` 释放 downcall 桩；Arena 清理列表释放 upcall 桩与内存 |
| 非主流平台 | 依赖 JNI 实现 | `ForeignLinkerSupport` 不支持时回退到 libffi 的 `FallbackLinker` |

## Common Misconceptions

- **「downcall 每调一次都重新生成机器码」**：`nep_invoker_blob` 按 `(MethodType, ABI, moves, ...)` 缓存在 `NativeEntryPoint.NEP_CACHE`，`AbstractLinker.DOWNCALL_CACHE` 再按 `(descriptor, options)` 缓存模板句柄；只有首次遇到新签名/新选项组合的代码生成与布局翻译才会发生。
- **「`critical` 只是一个性能开关，写错最多变慢」**：它让 `needsTransition` 变为 `false`，桩不再写线程状态、不建 OopMap、不做 safepoint poll 与 reguard。标在长耗时或会回调 Java 的函数上，结果是 GC/safepoint 失效和 VM 崩溃，而不是性能回退。
- **「`critical(true)` 是把堆 segment 的地址直接传给 C」**：传的是 `(堆基址引用, 偏移)` 两个槽；HotSpot 在生成桩时才把堆基址加到偏移上（`add_offsets_to_oops`），这样在「线程仍视为 Java 状态」的前提下才能安全地短时访问会移动的堆对象。
- **「upcall stub 就是普通函数指针，存哪都行」**：它是带生命周期管理的 CodeBlob，作用域绑定传给 `upcallStub` 的 `Arena`；Arena 关闭后清理回调释放 blob，再调用就是跳进已释放的可执行内存。
- **「回调里抛异常会和普通 Java 一样被上层接住」**：受检异常在 `upcallStub` 构造期就被 `checkExceptions` 拒绝；运行期未捕获异常走 `fatal` 或打印栈后 `System.exit(1)`，因为 C 栈帧上不存在 Java 异常传播的通道。
- **「FFM 实现 = JNI 的包装」**：两者共享线程状态机与 JNI 句柄表这些基础设施，但调用路径完全不同 —— JNI 是固定的 wrapper + 声明式胶水，FFM 是按描述符现场生成桩 + 配方特化。

## Links

- [FFM](/docs/CS/Java/JDK/Basic/FFM.md) — API 契约、Arena 生命周期与 Linker 选项
- [JNI](/docs/CS/Java/JDK/Basic/JNI.md) — 传统 native 方法与 `JNIEnv` 体系
- [MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md) — `java.lang.invoke`、LambdaForm 与 `linkToNative`
- [JVMTI](/docs/CS/Java/JDK/JVM/JVMTI.md) — 另一套 native 接口：环境、事件与线程状态切换
- [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md) — `JavaCalls` 与 Java 调用入口
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md) — HotSpot 总览与本目录导航

## References

1. [JEP 454: Foreign Function & Memory API](https://openjdk.org/jeps/454)
2. [JEP 472: Prepare to Restrict the Use of JNI](https://openjdk.org/jeps/472)
3. [Java SE 25 API: Linker](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Linker.html)
4. [OpenJDK jdk25u: java/lang/foreign](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/foreign)
5. [OpenJDK jdk25u: jdk/internal/foreign/abi](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/java.base/share/classes/jdk/internal/foreign/abi)
6. [OpenJDK jdk25u: hotspot/share/prims](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/hotspot/share/prims)