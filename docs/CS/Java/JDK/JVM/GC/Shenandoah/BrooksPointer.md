## Introduction

Shenandoah 的并发重定位依赖一个简单约定：**对象被搬到新地址后，在原对象的 mark word 里写上新地址**。之后任何线程通过引用拿到原对象时，读屏障都能根据 mark word 判断「这个对象已经搬过」，并解析到新副本。

早期 Shenandoah 把这块转发信息放在对象头前的一个独立 word 里，称为 **Brooks pointer**。但 JDK 25 的源码里已经没有这个额外 word：转发指针直接复用对象头的 `markWord`，由 `ShenandoahForwarding` 一组函数封装。文件名和「Brooks pointer」这个叫法保留了下来，读源码时要以 `shenandoahForwarding.*` 为准。

## Object Layout

JDK 25 的普通对象布局和普通 HotSpot 对象一致，没有为 Shenandoah 额外增加对象头字：

```
Mark Word（8 bytes，含或编码 forwarding pointer）
Klass Word（开启 Compact Object Headers 时与 mark 合并）
实例字段 ...
```

`ShenandoahForwarding` 的核心操作都在 `markWord` 上完成：

```cpp
inline bool ShenandoahForwarding::is_forwarded(oop obj) {
  return obj->mark().is_marked();
}

inline oop ShenandoahForwarding::get_forwardee_raw_unchecked(oop obj) {
  // JVMTI and JFR code use mark words for marking objects for their needs.
  // On this path, we can encounter the "marked" object, but with null
  // fwdptr. That object is still not forwarded, and we need to return
  // the object itself.
  markWord mark = obj->mark();
  if (mark.is_marked()) {
    HeapWord* fwdptr = (HeapWord*) mark.clear_lock_bits().to_pointer();
    if (fwdptr != nullptr) {
      return cast_to_oop(fwdptr);
    }
  }
  return obj;
}
```

这里用 `mark.is_marked()` 表示「mark word 被当作转发指针使用」：低位的锁标志位被清掉后，剩余位就是 forwardee 的地址。这与普通 Java 锁的 mark word 形态通过标志位区分，不会冲突。

`get_forwardee_mutator` 对 mutator 更严格：它断言当前是 Java 线程，并要求 `fwdptr` 永不为空，因为 mutator 只会在对象已经发布转发后看到它。对 JVMTI/JFR 这类可能给对象打临时 mark 的路径，则用 `get_forwardee_raw_unchecked` 做容错。

## Installing a Forwardee

安装转发是并发疏散里唯一的竞争点。GC 线程先把对象拷贝到 to-region，然后用一次 CAS 把原对象 mark word 改成指向副本的编码值：

```cpp
inline oop ShenandoahForwarding::try_update_forwardee(oop obj, oop update) {
  markWord old_mark = obj->mark();
  if (old_mark.is_marked()) {
    return cast_to_oop(old_mark.clear_lock_bits().to_pointer());
  }

  markWord new_mark = markWord::encode_pointer_as_mark(update);
  markWord prev_mark = obj->cas_set_mark(new_mark, old_mark, memory_order_conservative);
  if (prev_mark == old_mark) {
    return update;
  } else {
    return cast_to_oop(prev_mark.clear_lock_bits().to_pointer());
  }
}
```

语义是典型的 **「先拷贝、后 CAS 宣布胜利」**：

1. 读 `old_mark` 时如果对象已经被转发，说明别的线程先赢，直接返回已有 forwardee
2. 用 `markWord::encode_pointer_as_mark(update)` 构造包含副本地址的新 mark word，用 `cas_set_mark` 尝试安装
3. CAS 成功返回 `update`（调用方赢了）；CAS 失败返回 `prev_mark` 中编码的 forwardee（调用方输了）

`memory_order_conservative` 保证写转发指针的内存序足够强，能让其他线程安全地读到已经拷贝完成的新对象；副本的发布必须发生在转发 CAS 之前。

![Shenandoah 转发在 mark word 中的编码与 LRB 解析](./img/shenandoah-forwarding-sketch.svg)

<p style="text-align: center;">图 1. Shenandoah 转发在 mark word 中的编码与 LRB 解析：原对象 mark word 写入 forwardee 后，LRB 读取到 marked 标志即转到 to-region 副本，并回头原子更新持有旧引用的字段</p>

## Mark Word Encoding Details

`markWord::encode_pointer_as_mark` 是 HotSpot 通用接口，把堆地址编码成带标记位的 mark word；`clear_lock_bits().to_pointer()` 做反向解码。`ShenandoahForwarding` 还封装了两个和布局相关的辅助函数：

```cpp
inline Klass* ShenandoahForwarding::klass(oop obj) {
  if (UseCompactObjectHeaders) {
    markWord mark = obj->mark();
    if (mark.is_marked()) {
      oop fwd = cast_to_oop(mark.clear_lock_bits().to_pointer());
      mark = fwd->mark();
    }
    return mark.klass();
  } else {
    return obj->klass();
  }
}

inline size_t ShenandoahForwarding::size(oop obj) {
  return obj->size_given_klass(klass(obj));
}
```

开启 `UseCompactObjectHeaders` 时，klass 元数据也存放在 mark word 高位里；对象被转发后原对象的 mark word 变成 forwardee，无法再读出原对象的 Klass，所以 `klass()` 要先跳到 forwardee 再取。这也是为什么转发协议里读对象大小、遍历对象字段都必须经过 `ShenandoahForwarding::klass/size`，而不能直接读原对象头。

## Load Reference Barrier

LRB 在每次从堆上读到引用时调用 `load_reference_barrier`。C++ 路径的逻辑很紧凑：

```cpp
inline oop ShenandoahBarrierSet::load_reference_barrier(oop obj) {
  if (!ShenandoahLoadRefBarrier) {
    return obj;
  }
  if (_heap->has_forwarded_objects() && _heap->in_collection_set(obj)) {
    // Subsumes null-check
    assert(obj != nullptr, "cset check must have subsumed null-check");
    oop fwd = resolve_forwarded_not_null(obj);
    if (obj == fwd && _heap->is_evacuation_in_progress()) {
      Thread* t = Thread::current();
      ShenandoahEvacOOMScope oom_evac_scope(t);
      return _heap->evacuate_object(obj, t);
    }
    return fwd;
  }
  return obj;
}
```

分三种情况：

- `has_forwarded_objects()` 为 false，或对象不在 CSet → 原样返回
- 对象在 CSet 且已经被转发 → `resolve_forwarded_not_null` 返回 forwardee，直接使用新地址
- 对象在 CSet 但还没被转发，且当前处于 evacuation 阶段 → 当前线程 **按需触发一次 `evacuate_object`**（mutator 也会参与搬运）

`load_reference_barrier` 还有个带 `load_addr` 的重载：如果发现 `fwd != obj`，会调用 `ShenandoahHeap::atomic_update_oop(fwd, load_addr, obj)` 把字段里的旧引用 CAS 成新地址，下次读同一字段就不需要再解析。

## Comparison with ZGC

| 维度 | Shenandoah（JDK 25） | ZGC（JDK 25） |
| --- | --- | --- |
| 转发信息存放 | 对象 mark word（`is_marked` + forwardee 地址） | 指针低 16 位元数据 / forwarding 表 |
| 转发安装 | `cas_set_mark(new_mark, old_mark)` | forwarding 表查找 + load barrier CAS self-heal |
| 读屏障快路径 | 读线程 `gc_state` 标志 + 是否在 CSet / forwarded | 投机移位检查 load-good 掩码 |
| 是否支持压缩指针 | 支持 CompressedOops | 不支持 |
| 对象额外开销 | 无额外 word（历史上 Brooks pointer 方案有） | 无 |

## Links

- [Shenandoah 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)
- [Shenandoah Barriers](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md)
- [Shenandoah Evacuation](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Evacuation.md)
- [ZGC Colored Pointers](/docs/CS/Java/JDK/JVM/GC/ZGC/ColoredPointers.md)

## References

1. [Shenandoah source: shenandoahForwarding.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahForwarding.inline.hpp)
2. [Shenandoah source: shenandoahBarrierSet.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahBarrierSet.inline.hpp)
3. [Shenandoah Proposal (OpenJDK)](https://mail.openjdk.org/pipermail/hotspot-gc-dev/attachments/20160513/cde124dd/ShenandoahProposal.pdf)
4. [PPPJ 2016: Shenandoah](https://tech-notes.accel.dk/programming/java/java12/docs/PPPJ2016.pdf)
5. [JEP 521: Generational Shenandoah](https://openjdk.org/jeps/521)