## Introduction

`java.lang.instrument.Instrumentation` 是 Java Agent 的能力入口。它对外提供「在类加载时或加载后改写字节码」「追加类搜索路径」「测量对象大小」「枚举已加载类」等能力，对内只是 **JVMTI 的一层薄封装**——真正改字节码的不是 `Instrumentation`，而是它背后那两个 JVMTI 环境（JvmtiEnv）与 JVM 的类定义替换机制。

理解这一页的关键，是先纠正一个常见简化：`Instrumentation` 并不「基于 `RedefineClasses`」。字节码进入 JVM 其实有三条路，其中只有一条与重定义有关：

| 入口 | 触发时机 | JVMTI 事件 / 函数 | 是否重新解析并校验 |
| :-- | :-- | :-- | :-- |
| 类加载期改写 | 每次 `defineClass`，字节流进 `ClassFileParser` 之前 | `ClassFileLoadHook` 事件 | 是，且强制验证 |
| 加载后重转换 | agent 调 `retransformClasses` | `RetransformClasses` 函数，内部仍回到上面那道 hook | 是，生成 scratch class |
| 加载后重定义 | agent 调 `redefineClasses` | `RedefineClasses` 函数 | 是，但不再回调非重转换转换器 |

三者最后都收敛到同一处：把一段新的 class 字节变成 `InstanceKlass`，再决定要不要替换正在使用的那个。理解了这一点，`Instrumentation` 的 API 就只是「把调用翻译成 JVMTI 请求，并维护一张转换器表」的工作。

> [!NOTE]
> 本篇以 `jdk-25.0.5-ga` 源码为基线，涉及 `java.instrument`（Java 层与 `libinstrument` 本地层）、`hotspot/share/prims` 与 `hotspot/share/classfile`。源码引文只标文件名与函数名，不引行号；同一函数在不同小版本中的位置会变，函数名与调用关系更稳。

## Layered Responsibilities

一条 `addTransformer` 调用要穿过四层，每一层的职责都很窄：

| 层 | 代表类型 / 文件 | 职责 |
| :-- | :-- | :-- |
| Java API | `java.lang.instrument.Instrumentation` | 定义能力契约，声明哪些方法可能抛 `UnsupportedOperationException` |
| Java 实现 | `sun.instrument.InstrumentationImpl`、`TransformerManager` | 维护两张转换器表，按顺序调用，做模块解析与入口方法反射 |
| 本地桥 | `libinstrument`：`JPLISAgent`、`InvocationAdapter` | 建 JVMTI 环境、注册事件回调、把 JNI 调用转成 JVMTI 调用 |
| 虚拟机 | `JvmtiEnv`、`KlassFactory`、`VM_RedefineClasses` | 派发事件、解析字节码、在 safepoint 里替换类定义 |

最容易被忽略的是第二层的两张表：普通转换器与可重转换器分开存放，最终分别落到两个不同的 JVMTI 环境上。后面「两个环境」一节会解释为什么必须这样拆。

## Loading Paths

`Instrumentation` 实例不会凭空出现，只有两条装载路径，且都走同一个 `JPLISAgent` 骨架。区别只在「谁在什么阶段触发 Java 入口方法」。

<div style="text-align: center;">

![Java Agent 的两条加载路径](./img/instrumentation-agent-load-sketch.svg)

<p style="text-align: center;">图 1. Java Agent 的两条加载路径：启动期靠 VMInit 事件接力到 premain，运行期靠 attach 线程直接调用 agentmain</p>

</div>

### The Startup Path

命令行 `-javaagent:agent.jar=opts` 由启动器解析后交给 `libinstrument` 的 `Agent_OnLoad`。这一步做四件事：解析 `jarfile[=options]`、读 manifest、按 `Can-*` 属性申请能力、把入口类名与参数记下来。真正创建 `InstrumentationImpl` 不在这里。

`createNewJPLISAgent` 先 `GetEnv(JVMTI_VERSION_1_1)` 拿到一个新环境，再进入 `initializeJPLISAgent`。这个函数把两个环境都初始化成「空壳」，然后判断当前阶段：

```c
    /* check what capabilities are available */
    checkCapabilities(agent);

    /* check phase - if live phase then we don't need the VMInit event */
    jvmtierror = (*jvmtienv)->GetPhase(jvmtienv, &phase);
    /* can be called from any phase */
    jplis_assert(jvmtierror == JVMTI_ERROR_NONE);
    if (phase == JVMTI_PHASE_LIVE) {
        return JPLIS_INIT_ERROR_NONE;
    }

    if (phase != JVMTI_PHASE_ONLOAD) {
        /* called too early or called too late; either way bail out */
        return JPLIS_INIT_ERROR_FAILURE;
    }

    /* now turn on the VMInit event */
    if ( jvmtierror == JVMTI_ERROR_NONE ) {
        jvmtiEventCallbacks callbacks;
        memset(&callbacks, 0, sizeof(callbacks));
        callbacks.VMInit = &eventHandlerVMInit;
```

注意这里的分支语义：`LIVE` 直接返回成功——那是 attach 路径复用的情形；`ONLOAD` 才继续注册 `VMInit`；其它阶段（`PRIMORDIAL`、`START`、`DEAD`）一律失败。所以「`initializeJPLISAgent` 必须在 OnLoad 阶段调用」这种说法只对 `-javaagent` 成立，对 attach 不成立。

`VMInit` 到来时，`processJavaStart` 按固定顺序推进，顺序本身就是设计：

```c
    /*
     *  First make our fallback InternalError throwable.
     */
    result = initializeFallbackError(jnienv);
    jplis_assert_msg(result, "fallback init failed");

    /*
     *  Now make the InstrumentationImpl instance.
     */
    if ( result ) {
        result = createInstrumentationImpl(jnienv, agent);
        jplis_assert_msg(result, "instrumentation instance creation failed");
    }

    /*
     *  Register a handler for ClassFileLoadHook (without enabling this event).
     *  Turn off the VMInit handler.
     */
    if ( result ) {
        result = setLivePhaseEventHandlers(agent);
        jplis_assert_msg(result, "setting of live phase VM handlers failed");
    }

    /*
     *  Load the Java agent, and call the premain.
     */
    if ( result ) {
        result = startJavaAgent(agent, jnienv,
                                agent->mAgentClassName, agent->mOptionsString,
                                agent->mPremainCaller);
        jplis_assert_msg(result, "agent load/premain call failed");
    }
```

先有兜底异常类型（否则 agent 自身抛错时无法向应用报告），再有 Java 侧实例，再「换装」回调，最后才调 `premain`。`setLivePhaseEventHandlers` 的注释写得很直白——把不需要的 `VMInit` 处理器换成 agent 真正需要的 `ClassFileLoadHook`，并且**只注册、不启用**：

```c
    /* first swap out the handlers (switch from the VMInit handler, which we do not need,
     * to the ClassFileLoadHook handler, which is what the agents need from now on)
     */
    memset(&callbacks, 0, sizeof(callbacks));
    callbacks.ClassFileLoadHook = &eventHandlerClassFileLoadHook;

    jvmtierror = (*jvmtienv)->SetEventCallbacks( jvmtienv,
                                                 &callbacks,
                                                 sizeof(callbacks));
```

这段顺序解释了三个常见现象。其一，`premain` 里调 `addTransformer` 时 `ClassFileLoadHook` 刚装好，此后加载的类都能被拦到；其二，`main` 之前必须让 `premain` 返回，否则应用不会启动；其三，`premain` 抛异常会让 JVM 直接退出，因为此时还没有任何业务代码接管。

### The Attach Path

运行期注入走的是另一条完全不同的通道。`HotSpotVirtualMachine.loadAgent` 把 `jar` 与 `options` 拼成 `"jar=opts"`，然后调 `loadAgentLibrary("instrument", args)`，最终发出 attach 协议里的 `load` 命令：

```text
load instrument false <options>
```

目标进程侧，`AttachListener::load_agent` 看到库名是 `instrument` 就先加载 `java.instrument` 模块，再交给 `JvmtiAgentList::load_agent` 去 `dlopen` 并寻找 `Agent_OnAttach`。在调用之前有一道闸门，它决定了动态挂载默认能不能成功：

```cpp
static bool invoke_Agent_OnAttach(JvmtiAgent* agent, outputStream* st) {
  if (!EnableDynamicAgentLoading) {
    st->print_cr("Dynamic agent loading is not enabled. "
                 "Use -XX:+EnableDynamicAgentLoading to launch target VM.");
    return false;
  }
```

`EnableDynamicAgentLoading` 在 JDK 25 里仍是 `product(bool, EnableDynamicAgentLoading, true, ...)`，也就是默认**允许**；但如果命令行没有显式写过这个开关，加载后还会打印一串警告，提示「未来版本会默认禁止」。这段警告的判定条件藏在 `JVM_PrintWarningAtDynamicAgentLoad`：

```cpp
JVM_LEAF(jboolean, JVM_PrintWarningAtDynamicAgentLoad(void))
  return (EnableDynamicAgentLoading && !FLAG_IS_CMDLINE(EnableDynamicAgentLoading)) ? JNI_TRUE : JNI_FALSE;
JVM_END
```

`Agent_OnAttach` 与 `Agent_OnLoad` 同构，但顺序不同：先 `createNewJPLISAgent`、读 manifest 找 `Agent-Class`、把 agent jar 追加到 **system class path**，再申请能力、建 `InstrumentationImpl`、装 `ClassFileLoadHook`，最后调 `agentmain`。

```c
        /*
         * Add the jarfile to the system class path
         */
        if (appendClassPath(agent, jarfile)) {
            fprintf(stderr, "Unable to add %s to system class path "
                "- not supported by system class loader or configuration error!\n",
                jarfile);
            free(jarfile);
            if (options != NULL) free(options);
            freeAttributes(attributes);
            return AGENT_ERROR_NOTONCP;
        }
```

这里的 `appendClassPath` 走 `AddToSystemClassLoaderSearch`，失败信息里会提到 `appendToClassPathForInstrumentation`——那是老式自定义类加载器必须实现的方法。它与启动路径的差异值得记一笔：`-javaagent` 时 agent jar 也是进 system class path，但 `Boot-Class-Path` 还能把额外的 jar 送进 boot 搜索路径；attach 阶段同样处理 `Boot-Class-Path`，只是在 live phase 只接受 jar 文件。

写入失败会以三个错误码回到调用方，被 `AgentLoadException` 的三条文案分别接管：

| 返回码 | 含义 | 典型原因 |
| :-- | :-- | :-- |
| 100 | `AGENT_ERROR_BADJAR` | 打不开 jar，或 manifest 缺 `Agent-Class` |
| 101 | `AGENT_ERROR_NOTONCP` | 无法把 jar 追加到 system class path |
| 102 | `AGENT_ERROR_STARTFAIL` | 找到类但入口方法调用失败 |

## Manifest To Capability

manifest 里的布尔属性不是「配置项」，而是「能力申请」。`convertCapabilityAttributes` 是唯一入口：

```c
void
convertCapabilityAttributes(const jarAttribute* attributes, JPLISAgent* agent) {
    /* set redefineClasses capability */
    if (getBooleanAttribute(attributes, "Can-Redefine-Classes")) {
        addRedefineClassesCapability(agent);
    }

    /* create an environment which has the retransformClasses capability */
    if (getBooleanAttribute(attributes, "Can-Retransform-Classes")) {
        retransformableEnvironment(agent);
    }
```

三条属性对应三种不同动作，这正是很多人误解的地方：

| 属性 | 动作 | 结果 |
| :-- | :-- | :-- |
| `Can-Redefine-Classes` | `addRedefineClassesCapability` | 在**普通环境**上加 `can_redefine_classes` |
| `Can-Retransform-Classes` | `retransformableEnvironment` | **新建第二个环境**并加 `can_retransform_classes` |
| `Can-Set-Native-Method-Prefix` | `addNativeMethodPrefixCapability` | 两个环境上都加前缀能力 |

申请之前先做一次可用性探测，因为「manifest 声明了」不等于「本 VM 支持」：

```c
    jvmtierror = (*jvmtienv)->GetPotentialCapabilities(jvmtienv, &potentialCapabilities);
    check_phase_ret(jvmtierror);
    jplis_assert(jvmtierror == JVMTI_ERROR_NONE);

    if ( jvmtierror == JVMTI_ERROR_NONE ) {
        if ( potentialCapabilities.can_redefine_classes == 1 ) {
            agent->mRedefineAvailable = JNI_TRUE;
        }
        if ( potentialCapabilities.can_set_native_method_prefix == 1 ) {
            agent->mNativeMethodPrefixAvailable = JNI_TRUE;
        }
    }
```

`Instrumentation.isRedefineClassesSupported()` 报的就是这个探测结果，而不是 manifest 的原文。所以「写了 `Can-Redefine-Classes: true` 但接口说 false」并不矛盾——那是 JVM 侧没给这项能力（例如运行在受限的调试环境里）。

## Two JVMTI Environments

一个 `JPLISAgent` 里躺着两个 `JPLISEnvironment` 结构，而不是一个：

```c
    agent->mNormalEnvironment.mJVMTIEnv              = jvmtienv;
    agent->mNormalEnvironment.mAgent                 = agent;
    agent->mNormalEnvironment.mIsRetransformer       = JNI_FALSE;
    agent->mRetransformEnvironment.mJVMTIEnv         = NULL;        /* NULL until needed */
    agent->mRetransformEnvironment.mAgent            = agent;
    agent->mRetransformEnvironment.mIsRetransformer  = JNI_FALSE;   /* JNI_FALSE until mJVMTIEnv is set */
```

第二个环境是惰性创建的，且一旦创建就带着完整回调与本地存储：

```c
retransformableEnvironment(JPLISAgent * agent) {
    jvmtiEnv *          retransformerEnv     = NULL;
    ...
    if (agent->mRetransformEnvironment.mJVMTIEnv != NULL) {
        return agent->mRetransformEnvironment.mJVMTIEnv;
    }
    jnierror = (*agent->mJVM)->GetEnv(  agent->mJVM,
                               (void **) &retransformerEnv,
                               JVMTI_VERSION_1_1);
    if ( jnierror != JNI_OK ) {
        return NULL;
    }
    ...
    desiredCapabilities.can_retransform_classes = 1;
    ...
    jvmtierror = (*retransformerEnv)->AddCapabilities(retransformerEnv, &desiredCapabilities);
    if (jvmtierror != JVMTI_ERROR_NONE) {
         /* cannot get the capability, dispose of the retransforming environment */
        jvmtierror = (*retransformerEnv)->DisposeEnvironment(retransformerEnv);
        jplis_assert(jvmtierror == JVMTI_ERROR_NOT_AVAILABLE);
        return NULL;
    }
```

为什么不复用同一个环境？因为 JVMTI 有一条**一次性判定**规则，写在 `JvmtiEnvBase::record_first_time_class_file_load_hook_enabled` 里：

```cpp
  if (!_class_file_load_hook_ever_enabled) {
    _class_file_load_hook_ever_enabled = true;

    if (get_capabilities()->can_retransform_classes) {
      _is_retransformable = true;
    } else {
      _is_retransformable = false;

      // cannot add retransform capability after ClassFileLoadHook has been enabled
      get_prohibited_capabilities()->can_retransform_classes = 1;
    }
  }
```

一个环境**第一次启用** `ClassFileLoadHook` 的那一刻，它的「可重转换」身份就被钉死了：当时没有 `can_retransform_classes`，这个能力立刻进入 `prohibited` 集合，后面再申请只会得到 `JVMTI_ERROR_NOT_AVAILABLE`。而 manifest 里的能力申请发生在 `Agent_OnLoad`，远早于 `premain` 里的第一次 `addTransformer`——如果没有第二个环境，`Can-Retransform-Classes` 就会永远申请不到。这就是「必须两个环境」的真正原因，而不是为了代码整洁。

两个环境在派发时的分工，由 `JvmtiClassFileLoadHookPoster::post_all_envs` 决定：

```cpp
  void post_all_envs() {
    if (_load_kind != jvmti_class_load_kind_retransform) {
      // for class load and redefine,
      // call the non-retransformable agents
      JvmtiEnvIterator it;
      for (JvmtiEnv* env = it.first(); env != nullptr; env = it.next(env)) {
        if (!env->is_retransformable() && env->is_enabled(JVMTI_EVENT_CLASS_FILE_LOAD_HOOK)) {
          // non-retransformable agents cannot retransform back,
          // so no need to cache the original class file bytes
          post_to_env(env, false);
        }
      }
    }
    JvmtiEnvIterator it;
    for (JvmtiEnv* env = it.first(); env != nullptr; env = it.next(env)) {
      // retransformable agents get all events
      if (env->is_retransformable() && env->is_enabled(JVMTI_EVENT_CLASS_FILE_LOAD_HOOK)) {
        // retransformable agents need to cache the original class file
        // bytes if changes are made via the ClassFileLoadHook
        post_to_env(env, true);
      }
    }
  }
```

把这四行条件翻译成人话：

- 普通环境只在「类加载」和「redefine」时被投递，retransform 时被跳过——因为它没有回头路，让它看到重转换后的字节没有意义。
- 可重转换环境总是被投递，包括 retransform 自身；并且一旦它改了字节，poster 会立刻把**改前**的原始字节缓存下来，供下一次 `retransformClasses` 当输入。

`Agent.md` 里那句「Agent 是加载层，Instrumentation 是能力层」到这里可以再精确一层：**启动期 agent 的每一次类加载都要过两个环境**，只是绝大多数类只被第一个环境看到。

## Transformer Chain

Java 侧的转发逻辑很短，但三个决定都在这里：

```java
    public void addTransformer(ClassFileTransformer transformer, boolean canRetransform) {
        trace("addTransformer");
        if (transformer == null) {
            throw new NullPointerException("null passed as 'transformer' in addTransformer");
        }
        synchronized (this) {
            if (canRetransform) {
                if (!isRetransformClassesSupported()) {
                    throw new UnsupportedOperationException(
                        "adding retransformable transformers is not supported in this environment");
                }
                if (mRetransfomableTransformerManager == null) {
                    mRetransfomableTransformerManager = new TransformerManager(true);
                }
                mRetransfomableTransformerManager.addTransformer(transformer);
                if (mRetransfomableTransformerManager.getTransformerCount() == 1) {
                    setHasRetransformableTransformers(mNativeAgent, true);
                }
            } else {
                mTransformerManager.addTransformer(transformer);
                if (mTransformerManager.getTransformerCount() == 1) {
                    setHasTransformers(mNativeAgent, true);
                }
            }
        }
    }
```

第一，两个 manager 分开建；第二，可重转换 manager 是**惰性创建**的，没装过就不会占资源；第三，只有数量从 0 变 1 时才通知本地层。最后这一点很关键：`setHasTransformers` 才是真正 `SetEventNotificationMode(JVMTI_ENABLE, JVMTI_EVENT_CLASS_FILE_LOAD_HOOK)` 的那个调用。换句话说，**没有转换器的 agent 对类加载路径零开销**，因为 hook 事件压根没开。

真正跑转换器的是 `TransformerManager.transform`：

```java
        boolean someoneTouchedTheBytecode = false;

        TransformerInfo[]  transformerList = getSnapshotTransformerList();

        byte[]  bufferToUse = classfileBuffer;

        // order matters, gotta run 'em in the order they were added
        for ( int x = 0; x < transformerList.length; x++ ) {
            TransformerInfo         transformerInfo = transformerList[x];
            ClassFileTransformer    transformer = transformerInfo.transformer();
            byte[]                  transformedBytes = null;

            try {
                transformedBytes = transformer.transform(   module,
                                                            loader,
                                                            classname,
                                                            classBeingRedefined,
                                                            protectionDomain,
                                                            bufferToUse);
            }
            catch (Throwable t) {
                // don't let any one transformer mess it up for the others.
                // This is where we need to put some logging. What should go here? FIXME
            }

            if ( transformedBytes != null ) {
                someoneTouchedTheBytecode = true;
                bufferToUse = transformedBytes;
            }
        }
```

三个语义点：转换器按 `addTransformer` 的顺序串行调用；单个转换器抛出的 `Throwable` 被吞掉（源码里还留着 `FIXME`），既不影响其他转换器，也不会让应用崩；返回 `null` 表示「我不改」，只有非 `null` 才覆盖缓冲区，最终没人改就整体返回 `null`，表示「无转换」。

`mTransformerList` 被刻意做成**不可变数组快照**：每次增删都整体复制，读的时候直接拿引用。注释里给了理由——这段代码运行在类定义系统内部，它引用的任何类都不能被 Java 代码转换，所以宁可不用集合框架，把依赖压到最少。

还有一层模块解析，藏在 `InstrumentationImpl.transform` 里：

```java
    private byte[]
    transform(  Module              module,
                ClassLoader         loader,
                String              classname,
                Class<?>            classBeingRedefined,
                ProtectionDomain    protectionDomain,
                byte[]              classfileBuffer,
                boolean             isRetransformer) {
        TransformerManager mgr = isRetransformer?
                                        mRetransfomableTransformerManager :
                                        mTransformerManager;
        // module is null when not a class load or when loading a class in an
        // unnamed module and this is the first type to be loaded in the package.
        if (module == null) {
            if (classBeingRedefined != null) {
                module = classBeingRedefined.getModule();
            } else {
                module = (loader == null) ? jdk.internal.loader.BootLoader.getUnnamedModule()
                                          : loader.getUnnamedModule();
            }
        }
```

这里的 `isRetransformer` 参数就是两个环境的分水岭：同一个 Java 方法，被哪个环境调用，就用哪张表。字段名 `mRetransfomableTransformerManager` 少了一个 `r`，是历史拼写，读到不要以为看错了。

## The ClassFileLoadHook Pipeline

类加载期的改写是全链路最长的一段。起点在 `KlassFactory::create_from_stream`：

```cpp
  JvmtiCachedClassFileData* cached_class_file = nullptr;

  ClassFileStream* old_stream = stream;

  // increment counter
  THREAD->statistical_info().incr_define_class_count();

  // Skip this processing for VM hidden classes
  if (!cl_info.is_hidden()) {
    stream = check_class_file_load_hook(stream,
                                        name,
                                        loader_data,
                                        cl_info.protection_domain(),
                                        &cached_class_file,
                                        CHECK_NULL);
  }
```

注意 `is_hidden()` 这个前置条件：**隐藏类在定义阶段不经过 `ClassFileLoadHook`**。这解释了为什么 lambda 生成的隐藏类、`MethodHandles.Lookup.defineHiddenClass` 造出来的类没法用普通 agent 在加载期改写——它们只在被 retransform 时才可能被看到，而 retransform 又要求先有一个 `Class` 对象。

`check_class_file_load_hook` 里有三个动作。第一，判断是否需要投递（一个静态开关）；第二，在 retransform 场景下把「原始字节」从 `JvmtiThreadState` 里取出来当输入；第三，如果 agent 改了字节，就用新缓冲区重建流并打上标记：

```cpp
    JvmtiThreadState* state = jt->jvmti_thread_state();

    if (state != nullptr) {
      Klass* k = state->get_class_being_redefined();
      if (k != nullptr && state->get_class_load_kind() == jvmti_class_load_kind_retransform) {
        InstanceKlass* class_being_redefined = InstanceKlass::cast(k);
        *cached_class_file = class_being_redefined->get_cached_class_file();
      }
    }
    ...
    if (ptr != stream->buffer()) {
      // JVMTI agent has modified class file data.
      // Set new class file stream using JVMTI agent modified class file data.
      stream = new ClassFileStream(ptr,
                                   pointer_delta_as_int(end_ptr, ptr),
                                   stream->source(),
                                   /* from_boot_loader_modules_image */ false,
                                   /* from_class_file_load_hook */ true);
    }
```

`from_class_file_load_hook = true` 不是装饰。它让 `ClassFileParser` 把 `_need_verify` 置为真——**只要是 hook 改过的字节，即使原本来自受信任的 boot 模块，也必须重新验证**。这是安全边界，不是性能优化。

中间的派发由 poster 承担，`post_to_env` 负责真正的调用与缓冲管理：

```cpp
  void post_to_env(JvmtiEnv* env, bool caching_needed) {
    ...
    jvmtiEventClassFileLoadHook callback = env->callbacks()->ClassFileLoadHook;
    if (callback != nullptr) {
      (*callback)(env->jvmti_external(), jem.jni_env(),
                  jem.class_being_redefined(),
                  jem.jloader(), jem.class_name(),
                  jem.protection_domain(),
                  _curr_len, _curr_data,
                  &new_len, &new_data);
    }
    if (new_data != nullptr) {
      // this agent has modified class data.
      _has_been_modified = true;
      if (caching_needed && *_cached_class_file_ptr == nullptr) {
```

回调外面包着 `JvmtiClassFileLoadEventMark` 与 `JvmtiJavaThreadEventTransition`，负责线程状态切换与句柄生命周期。改出来的新缓冲由**产生它的那个环境**负责释放（注释写明「用 `_curr_env->Deallocate`」），避免跨环境释放这种最难查的崩溃。

本地层的回调只有三句，真正的活在 `transformClassFile`：

<div style="text-align: center;">

![ClassFileLoadHook 的投递与回流](./img/instrumentation-cflh-sketch.svg)

<p style="text-align: center;">图 2. ClassFileLoadHook 的投递与回流：左边是加载期每个类必经的投递链，右边是重转换如何把控制流送回同一个 hook</p>

</div>

```c
    /* only do this if we aren't already in the middle of processing a class on this thread */
    shouldRun = tryToAcquireReentrancyToken(
                                jvmti(agent),
                                NULL);  /* this thread */

    if ( shouldRun ) {
        /* first marshall all the parameters */
        classNameStringObject = (*jnienv)->NewStringUTF(jnienv,
                                                        name);
```

重入令牌是第一道保险。转换器内部若触发另一个类的加载（很常见：解析注解、查表、打日志都可能导致类加载），那条链路会再次走到 `ClassFileLoadHook`，此时拿不到令牌就直接放弃转换——否则会无限递归。第二道保险是 `Allocate`：

```c
                if ( !errorOutstanding ) {
                    /* allocate the response buffer with the JVMTI allocate call.
                     *  This is what the JVMTI spec says to do for Class File Load hook responses
                     */
                    jvmtiError  allocError = (*(jvmti(agent)))->Allocate(jvmti(agent),
                                                                             transformedBufferSize,
```

返回缓冲必须由 JVMTI 的分配器给出，因为释放方是 VM 侧；用 `malloc` 或 JNI 的 `NewByteArray` 都会在后面的 `Deallocate` 处踩雷。疏忽这一点，Agent 会以「随机时刻的堆损坏」形式暴露，而不是立刻报错。

## Redefine And Retransform

两个 Java 方法在本地层的入口几乎一样，差别只在用哪个环境、走哪个 JVMTI 函数。

`retransformClasses` 先取第二环境，取不到就返回 `JVMTI_ERROR_MUST_POSSESS_CAPABILITY`：

```c
retransformClasses(JNIEnv * jnienv, JPLISAgent * agent, jobjectArray classes) {
    jvmtiEnv *  retransformerEnv     = retransformableEnvironment(agent);
    ...
    /* This is supposed to be checked by caller, but just to be sure */
    if (retransformerEnv == NULL) {
        jplis_assert(retransformerEnv != NULL);
        errorOccurred = JNI_TRUE;
        errorCode = JVMTI_ERROR_MUST_POSSESS_CAPABILITY;
    }
```

`redefineClasses` 则用普通环境，把 `ClassDefinition` 数组拆成 `jvmtiClassDefinition`。到 HotSpot 侧，`RetransformClasses` 承担的是「准备工作」而不是「转换」：

```cpp
JvmtiEnv::RetransformClasses(jint class_count, const jclass* classes) {
...
    if (!VM_RedefineClasses::is_modifiable_class(k_mirror)) {
      return JVMTI_ERROR_UNMODIFIABLE_CLASS;
    }
...
    InstanceKlass* ik = InstanceKlass::cast(klass);
    if (ik->get_cached_class_file_bytes() == nullptr) {
      // Link the class to avoid races with the rewriter. This will call the verifier also
      // on the class. Linking is also done in VM_RedefineClasses below, but we need
      // to keep that for other VM_RedefineClasses callers.
      JavaThread* THREAD = current_thread;
      ik->link_class(THREAD);
...
      // Not cached, we need to reconstitute the class file from the
      // VM representation. We don't attach the reconstituted class
      // bytes to the InstanceKlass here because they have not been
      // validated and we're not at a safepoint.
      JvmtiClassFileReconstituter reconstituter(ik);
```

三个要点。没有缓存字节时，用 `JvmtiClassFileReconstituter` 从 VM 内部表示**反向拼出** class 文件——这是「class 定义本身当输入」的场景，也是 `retransformClasses` 对从未被 hook 改过的类仍然可用的原因。要拼就得先 `link_class`，顺带让验证器跑一遍。拼出来的字节不挂到 `InstanceKlass` 上，因为此刻不在 safepoint、也还没验证。

真正的替换在 VMThread 上执行：

```cpp
    ClassFileStream st((u1*)_class_defs[i].class_bytes,
                       _class_defs[i].class_byte_count,
                       "__VM_RedefineClasses__");

    // Set redefined class handle in JvmtiThreadState class.
    // This redefined class is sent to agent event handler for class file
    // load hook event.
    state->set_class_being_redefined(the_class, _class_load_kind);
    ...
    InstanceKlass* scratch_class = KlassFactory::create_from_stream(&st,
                                                      the_class->name(),
                                                      the_class->class_loader_data(),
                                                      cl_info,
                                                      THREAD);
```

`set_class_being_redefined` 这一行是「回流」的开关：它设置之后，`KlassFactory` 里那段取 `cached_class_file` 的逻辑才会生效，转换器看到的输入才是原始字节。`_class_load_kind` 也被写进线程状态，poster 据此决定要不要投递给普通环境——retransform 时不投递，所以普通转换器在整个重转换过程中**一次都不会被调用**。

解析阶段的异常在这里被翻译成错误码，而不是抛给调用方线程：

```cpp
      if (ex_name == vmSymbols::java_lang_UnsupportedClassVersionError()) {
        return JVMTI_ERROR_UNSUPPORTED_VERSION;
      } else if (ex_name == vmSymbols::java_lang_ClassFormatError()) {
        return JVMTI_ERROR_INVALID_CLASS_FORMAT;
      } else if (ex_name == vmSymbols::java_lang_ClassCircularityError()) {
        return JVMTI_ERROR_CIRCULAR_CLASS_DEFINITION;
      } else if (ex_name == vmSymbols::java_lang_NoClassDefFoundError()) {
        // The message will be "XXX (wrong name: YYY)"
        return JVMTI_ERROR_NAMES_DONT_MATCH;
      } else if (ex_name == vmSymbols::java_lang_OutOfMemoryError()) {
        return JVMTI_ERROR_OUT_OF_MEMORY;
      } else {  // Just in case more exceptions can be thrown..
        return JVMTI_ERROR_FAILS_VERIFICATION;
      }
```

这也解释了为什么字节码写错时看到的是 `NoClassDefFoundError` 或 `VerifyError` 被「吞掉」的现象：JVMTI 规范要求把这些转成返回码，`UnsupportedOperationException`/`UnmodifiableClassException` 由上层按码再抛。

### What Cannot Change

能改什么、不能改什么，边界由两个函数共同定义。第一道是「这个类本身能不能碰」：

```cpp
bool VM_RedefineClasses::is_modifiable_class(oop klass_mirror) {
  // classes for primitives cannot be redefined
  if (java_lang_Class::is_primitive(klass_mirror)) {
    return false;
  }
  Klass* k = java_lang_Class::as_Klass(klass_mirror);
  // classes for arrays cannot be redefined
  if (k == nullptr || !k->is_instance_klass()) {
    return false;
  }

  // Cannot redefine or retransform a hidden class.
  if (InstanceKlass::cast(k)->is_hidden()) {
    return false;
  }
  if (InstanceKlass::cast(k) == vmClasses::Continuation_klass()) {
    // Don't redefine Continuation class. See 8302779.
    return false;
  }
  return true;
}
```

四类被挡住：基本类型的 `Class`、数组类（不是 `InstanceKlass`）、隐藏类、以及 `Continuation` 这个 Loom 的核心类（注释给了 issue 编号，因为它被改坏会导致虚拟线程整体崩掉）。旧文档里说的「Lambda / 匿名类属于 frozen 类」并不准确——lambda 生成的是隐藏类，靠的是 `is_hidden()` 这一条；匿名类其实是普通类，可以改。

第二道是「内容和旧定义能不能对上」，`check_class` 与 `check_methods` 逐项比对，失败就返回对应的错误码：

| 变化 | 错误码 |
| :-- | :-- |
| 父类或实现的接口变了 | `UNSUPPORTED_REDEFINITION_HIERARCHY_CHANGED` |
| 类修饰符变了（如加了 `final`） | `UNSUPPORTED_REDEFINITION_CLASS_MODIFIERS_CHANGED` |
| 类属性变了（如注解、签名） | `UNSUPPORTED_REDEFINITION_CLASS_ATTRIBUTE_CHANGED` |
| 常量池结构变了 | `UNSUPPORTED_REDEFINITION_SCHEMA_CHANGED` |
| 增删方法 | `UNSUPPORTED_REDEFINITION_METHOD_ADDED` / `_METHOD_DELETED` |
| 方法修饰符变了 | `UNSUPPORTED_REDEFINITION_METHOD_MODIFIERS_CHANGED` |

一句话概括：**方法体的字节码可以换，方法集合与类型结构不能换**。静态字段不会被重新初始化，值与旧类保持一致——所以「用 redefine 重置单例」是行不通的。

### The Deoptimization Bill

最后一块成本常被低估。改完类定义后，所有依赖它的已编译代码都失效，必须去优化：

```cpp
void VM_RedefineClasses::flush_dependent_code() {
  assert(SafepointSynchronize::is_at_safepoint(), "sanity check");
  assert(JvmtiExport::all_dependencies_are_recorded() || !AlwaysRecordEvolDependencies, "sanity check");

  DeoptimizationScope deopt_scope;

  // This is the first redefinition, mark all the nmethods for deoptimization
  if (!JvmtiExport::all_dependencies_are_recorded()) {
    CodeCache::mark_all_nmethods_for_evol_deoptimization(&deopt_scope);
    log_debug(redefine, class, nmethod)("Marked all nmethods for deopt");
  } else {
    CodeCache::mark_dependents_for_evol_deoptimization(&deopt_scope);
    log_debug(redefine, class, nmethod)("Marked dependent nmethods for deopt");
  }

  deopt_scope.deoptimize_marked();
```

`all_dependencies_are_recorded` 为假时，走的是 `mark_all_nmethods_for_evol_deoptimization`——**整个 CodeCache 的 nmethod 全部标记去优化**。这个标记什么时候为假？当 agent 是在 onload 之后才拿到 `can_redefine_classes` 的时候（例如 attach 上来的 agent）：编译器从此才开始记录依赖，之前编译的方法没有依赖信息，只能全部作废。

这条规则的实践含义很直接：**热路径上的服务被 attach 上来的 agent 做第一次 redefine，会出现一次全量去优化导致的明显抖动**。想避免，要么把 agent 放到启动期（`-javaagent` + manifest 声明能力），要么用 `-XX:+AlwaysRecordEvolDependencies` 让编译器始终记录依赖（代价是编译产物的依赖信息变多）。第一次之后，`set_all_dependencies_are_recorded(true)` 把状态翻转，后续只需处理依赖该类的部分。

## Native Method Prefix

`native` 方法没法被 redefine 掉方法体——新字节码里若仍是 `native`，JVM 找不到对应的实现就会失败。绕开这个限制的办法是「改名 + 接管」：agent 把自己的实现注册成带前缀的名字，JVM 在解析 native 方法时先按前缀找。

Java 侧只记前缀，不做别的事：前缀存在对应转换器的 `TransformerInfo` 上，由 manager 统一向后传递。

```java
            TransformerManager mgr = findTransformerManager(transformer);
            if (mgr == null) {
                throw new IllegalArgumentException(
                        "transformer not registered in setNativeMethodPrefix");
            }
            mgr.setNativeMethodPrefix(transformer, prefix);
```

前缀按转换器逐个独立；随后 `getNativeMethodPrefixes()` 取出全部前缀，交给 `set_native_method_prefixes` 存进环境。真正生效的一刻在 `Method::register_native`：

```cpp
static Method* find_prefixed_native(Klass* k, Symbol* name, Symbol* signature, TRAPS) {
#if INCLUDE_JVMTI
  ResourceMark rm(THREAD);
  Method* method;
  int name_len = name->utf8_length();
  char* name_str = name->as_utf8();
  int prefix_count;
  char** prefixes = JvmtiExport::get_all_native_method_prefixes(&prefix_count);
  for (int i = 0; i < prefix_count; i++) {
    char* prefix = prefixes[i];
    int prefix_len = (int)strlen(prefix);

    // try adding this prefix to the method name and see if it matches another method name
    int trial_len = name_len + prefix_len;
    char* trial_name_str = NEW_RESOURCE_ARRAY(char, trial_len + 1);
    strcpy(trial_name_str, prefix);
    strcat(trial_name_str, name_str);
    TempNewSymbol trial_name = SymbolTable::probe(trial_name_str, trial_len);
    if (trial_name == nullptr) {
      continue; // no such symbol, so this prefix wasn't used, try the next prefix
    }
    method = k->lookup_method(trial_name, signature);
    ...
    if (method->is_native()) {
      method->set_is_prefixed_native();
      return method; // wahoo, we found a prefixed version of the method, return it
    }
```

几个可观察的后果：前缀是**全局可见**的（`get_all_native_method_prefixes` 汇总所有环境），所以多个 agent 的前缀要避免冲突；被接管的方法会打上 `is_prefixed_native` 标记，这在栈回溯里能看出来；匹配失败时会沿着「前缀套前缀」继续尝试，因为 `name_str` 被更新为 `trial_name_str`。这套机制也是 JFR 早期在无 JVMTI 环境下退化为「eager 插桩」时依赖的底层能力之一。

## Cost Model

把上面的机制摊开，成本可以按位置归到四类：

| 成本 | 触发条件 | 量级 |
| :-- | :-- | :-- |
| 事件短路判断 | 每个类加载 | 一次静态 bool 读，纳秒级 |
| 转换器调用 | 每类一次，按注册顺序串行 | 取决于转换器自身，含 JNI 往返与字节数组拷贝 |
| 重新解析与校验 | 每次 retransform / redefine | 一个 scratch `InstanceKlass` + 强制验证 |
| 去优化 | 每次改类定义 | 依赖类的 nmethod；能力晚到手时第一次是全量 |

配套的实践约束也因此明确：

1. 转换器里**不要加载类**。任何 `Class.forName`、注解解析、日志框架初始化都可能触发重入，被令牌挡住后返回「未转换」，表现为时灵时不灵。
2. 转换器里不要做重活。它运行在类加载的关键路径上，一个类慢 1ms，一万个类就是 10 秒启动延迟。
3. 想改 `java.base` 里的类，用 `Boot-Class-Path` 或 `appendToBootstrapClassLoaderSearch`，并把 agent 的辅助类一起放进 boot 层，否则转换器自己会因找不到类而抛 `NoClassDefFoundError`。
4. `isModifiableClass` 的结果可以缓存，但注意隐藏类永远返回 false；`getObjectSize` 是浅大小，做内存排查时要自己按引用图累加。
5. JDK 21 起动态挂载会打印警告，JDK 25 仍是默认允许但提示将收紧；生产环境若依赖 attach，显式加 `-XX:+EnableDynamicAgentLoading` 既消警告也锁定行为。JEP 472 与 JEP 498 之后，agent 用 JNI 或 `sun.misc.Unsafe` 还会额外收到限制警告，这与 instrument 本身无关，但会污染 agent 的日志。

## LTS Differences

| 版本 | 与本篇相关的差异 |
| :-- | :-- |
| 8 | `ClassFileTransformer.transform` 无 `Module` 参数；无 `redefineModule`；动态挂载无警告 |
| 11 | 引入模块参数与 `redefineModule`（JDK 9 起），JPLIS 结构与 25 基本一致 |
| 17 | 强封装（JEP 403）落地，改平台私有成员必须配 `--add-opens`，与 instrument 能力无关但常一起出现 |
| 21 | 动态挂载开始打印「未来将默认禁止」警告（JEP 451），`-XX:+EnableDynamicAgentLoading` 成为常见启动参数 |
| 25 | 上述行为不变；`EnableDynamicAgentLoading` 默认仍为 true；隐藏类与 `Continuation` 的不可修改限制继续生效 |

值得注意的是，**接口层从 9 之后就没再改过**。所有「新特性」都发生在语义与限制上：哪些类不能改、动态挂载要不要警告、能力什么时候过期。这也是读这一页时应该带着的问题——API 一眼看完，真正的深度全在限制条件里。

## Links

- [Java Agent](/docs/CS/Java/JDK/Agent.md) — 打包、生命周期与生态，本篇的上一层
- [JVMTI](/docs/CS/Java/JDK/JVM/JVMTI.md) — 本篇依赖的底层接口，环境、能力、事件三件事的完整版
- [ASM](/docs/CS/Java/JDK/ASM.md) — 转换器内部改字节码的常用工具
- [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md) — JVMTI、JFR、attach 三者的边界
- [JFR](/docs/CS/Java/Tools/JFR.md) — 用 retransform 给事件类插桩的真实案例
- [Module](/docs/CS/Java/JDK/Basic/module.md) — 改写平台类时绕不开的模块图约束

## References

1. [Java SE 25 API: java.lang.instrument](https://docs.oracle.com/en/java/javase/25/docs/api/java.instrument/java/lang/instrument/Instrumentation.html)
2. [JVM Tool Interface 25: ClassFileLoadHook](https://docs.oracle.com/en/java/javase/25/docs/specs/jvmti.html#ClassFileLoadHook)
3. [JVM Tool Interface 25: RedefineClasses / RetransformClasses](https://docs.oracle.com/en/java/javase/25/docs/specs/jvmti.html#RedefineClasses)
4. [JEP 451: Prepare to Disallow the Dynamic Loading of Agents](https://openjdk.org/jeps/451)
5. [JEP 159: Enhanced Class Redefinition](https://openjdk.org/jeps/159)
6. [The Attach API (com.sun.tools.attach)](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.attach/com/sun/tools/attach/package-summary.html)
