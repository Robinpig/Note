## Introduction

版本基线 **v7.2.7**。

设备要搬数据，最省事的办法是 **DMA（Direct Memory Access）**：设备自己发起读写，CPU 只负责告诉它"数据在哪、多长、往哪个方向搬"。问题是设备看到的是**总线地址**，CPU 看到的是**虚拟地址**，中间还隔着 IOMMU、swiotlb、非一致性缓存、内存回收等一堆现实约束。**DMA API 的职责，就是把这层差异封装成驱动可用的一组稳定接口**。

理解 DMA 先要分清两类完全不同的用法：

- **一致性 DMA（coherent / consistent）**：分配一块生命周期较长的缓冲区，CPU 与设备**同时可见**，通常用于描述符环、状态区、共享控制块。接口是 `dma_alloc_coherent()` / `dma_free_coherent()`。
- **流式 DMA（streaming）**：针对一次性传输的缓冲区，做一次 `map` 把所有权交给设备，传完 `unmap` 交还 CPU；如网卡收发一个 skb、块设备传一个 bio。接口是 `dma_map_single()`、`dma_map_page()`、`dma_map_sg()` 及对应的 unmap/sync。

这两类路径在 7.2.7 的 `kernel/dma/` 下由 `mapping.c`、`direct.c`、`iommu.c`、`swiotlb.c` 等实现，跨驱动共享缓冲区的 `dma-buf.c` 位于 `drivers/dma-buf/`；驱动只面向 `include/linux/dma-mapping.h` 的统一 API。

<div style="text-align: center;">

![DMA API 全景](../img/linux-dma.svg)

</div>

<p style="text-align: center;">图 1. DMA API 全景：上方先区分一致性与流式两条路径及地址来源，下方是一次流式 DMA 从准备缓冲区、map、设备访问、同步到 unmap 的完整生命周期。</p>

## Address Spaces: CPU VA, Physical, Bus Address

一个缓冲区在 DMA 场景里有三种地址：

| 地址 | 谁使用 | 说明 |
| :-- | :-- | :-- |
| CPU 虚拟地址 `cpu_addr` | CPU / 驱动 | `kmalloc`、`alloc_pages` 或 `dma_alloc_coherent` 的返回值 |
| 物理地址 `phys_addr` | 页表 / IOMMU | `virt_to_phys` 或 `page_to_phys` 可换算（高位内存不能直接 `virt_to_phys`） |
| DMA 总线地址 `dma_addr_t` | 设备 | 写进设备寄存器/描述符，设备用这个地址发 DMA |

驱动**绝不能**把 CPU 虚拟地址或未经转换的物理地址直接喂给设备，除非平台文档明确允许且 `dma_map_*` 返回的就是该地址。`dma_addr_t` 的宽度可能小于 `phys_addr_t`：32 位设备只能寻址低 4 GiB，超过 `dma_mask`/`coherent_dma_mask` 就会映射失败或被 swiotlb 弹跳。

## Coherent Allocation

`dma_alloc_attrs()` 是一致性分配的真正入口（`kernel/dma/mapping.c`），`dma_alloc_coherent()` 是它的简化包装：

```c
void *dma_alloc_attrs(struct device *dev, size_t size, dma_addr_t *dma_handle,
		gfp_t flag, unsigned long attrs)
{
	const struct dma_map_ops *ops = get_dma_ops(dev);
	void *cpu_addr;

	WARN_ON_ONCE(!dev->coherent_dma_mask);

	/*
	 * DMA allocations can never be turned back into a page pointer, so
	 * requesting compound pages doesn't make sense (and can't even be
	 * supported at all by various backends).
	 */
	if (WARN_ON_ONCE(flag & __GFP_COMP))
		return NULL;

	if (dma_alloc_from_dev_coherent(dev, size, dma_handle, &cpu_addr)) {
		trace_dma_alloc(dev, cpu_addr, *dma_handle, size,
				DMA_BIDIRECTIONAL, flag, attrs);
		return cpu_addr;
	}

	/* let the implementation decide on the zone to allocate from: */
	flag &= ~(__GFP_DMA | __GFP_DMA32 | __GFP_HIGHMEM);

	if (dma_alloc_direct(dev, ops) || arch_dma_alloc_direct(dev)) {
		cpu_addr = dma_direct_alloc(dev, size, dma_handle, flag, attrs);
	} else if (use_dma_iommu(dev)) {
		cpu_addr = iommu_dma_alloc(dev, size, dma_handle, flag, attrs);
	} else if (ops->alloc) {
		cpu_addr = ops->alloc(dev, size, dma_handle, flag, attrs);
	} else {
		trace_dma_alloc(dev, NULL, 0, size, DMA_BIDIRECTIONAL, flag,
				attrs);
		return NULL;
	}

	trace_dma_alloc(dev, cpu_addr, *dma_handle, size, DMA_BIDIRECTIONAL,
			flag, attrs);
	debug_dma_alloc_coherent(dev, size, *dma_handle, cpu_addr, attrs);
	return cpu_addr;
}
```

这段入口代码把几个容易忽略的约束写得很直白：

1. **设备必须有 `coherent_dma_mask`**，否则说明驱动没有声明自己能寻址的范围；
2. **不能带 `__GFP_COMP`**：源码注释明确说"DMA 分配不能反推回 page 指针"，复合页语义不适用；
3. **特殊 CMA/预留区优先**：`dma_alloc_from_dev_coherent()` 先看设备私有的 coherent 内存池（设备树 `memory-region`、ACPI `_DSD` 等），命中就直接返回；
4. **按平台分派**：无 IOMMU 直接映射走 `dma_direct_alloc()`，有 IOMMU 走 `iommu_dma_alloc()`，其他架构走 `ops->alloc`。

`dma_direct_alloc()` 开头就把大小页对齐并处理缓存一致性：**若设备不是缓存一致的（`!dev_is_dma_coherent(dev)`）**，它要么调用架构的 `arch_dma_alloc()`，要么从全局 coherent 池分配，要么把页重映射为 uncached；只有在设备一致或平台支持的前提下，才会把普通页作为缓冲区返回。这解释了为什么 ARM 上 `dma_alloc_coherent()` 往往比 x86 贵：它要额外做非缓存映射。

释放侧 `dma_free_attrs()` 有反向分派，并有一个重要的警告：

```c
	/*
	 * On non-coherent platforms which implement DMA-coherent buffers via
	 * non-cacheable remaps, ops->free() may call vunmap(). Thus getting
	 * this far in IRQ context is a) at risk of a BUG_ON() or trying to
	 * sleep on some machines, and b) an indication that the driver is
	 * probably misusing the coherent API anyway.
	 */
	WARN_ON(irqs_disabled());
```

**不要在中断上下文释放 coherent 缓冲区**：释放路径可能要 `vunmap`，会睡眠；`WARN_ON(irqs_disabled())` 就是替驱动提前喊一声。

## Streaming DMA and Ownership

流式 DMA 的核心是**所有权（ownership）**在 CPU 与设备之间交接：

1. **CPU 写数据 → map 给设备**：调用 `dma_map_single(dev, cpu_addr, size, DMA_TO_DEVICE)`，内核刷写/失效必要的 cache 行，返回 `dma_addr_t`；
2. **设备读/写**：驱动把 `dma_addr_t` 写进设备寄存器或描述符，启动传输；
3. **传输中途 CPU 想碰缓冲区**：必须先用 `dma_sync_single_for_cpu()` 把所有权拿回来，用完再 `dma_sync_single_for_device()` 交回去；
4. **传输完成**：`dma_unmap_single()`（或 `dma_unmap_sg()`）把映射拆掉，之后 CPU 才能安全读写。

映射入口 `dma_map_page_attrs()` 最终调用 `dma_map_phys()`（`kernel/dma/mapping.c`）：

```c
	if (dma_map_direct(dev, ops) ||
	    (!is_mmio && !is_cc_shared &&
	     arch_dma_map_phys_direct(dev, phys + size)))
		addr = dma_direct_map_phys(dev, phys, size, dir, attrs, true);
	else if (is_cc_shared)
		return DMA_MAPPING_ERROR;
	else if (use_dma_iommu(dev))
		addr = iommu_dma_map_phys(dev, phys, size, dir, attrs);
	else if (ops->map_phys)
		addr = ops->map_phys(dev, phys, size, dir, attrs);
```

三种情况对应三类地址生成方式：

- **direct**：设备能直接访问该物理地址，返回经过 `phys_to_dma` 换算的总线地址；若地址超过设备可寻址范围，x86/ARM64 上可能落到 swiotlb 做 bounce；
- **IOMMU**：`iommu_dma_map_phys()` 分配 IOVA 并写 IOMMU 页表，设备看到的是 IOVA；
- **架构 ops**：其他平台私有实现。

`dma_map_single()` 对 CPU 虚拟地址先 `virt_to_phys()` 再进 `dma_map_phys()`。因此**不能映射 `vmalloc`/高端内存的虚拟地址**（它们不保证物理连续），应先转成 `page` 用 `dma_map_page()`；散列缓冲区用 `dma_map_sg()`，它会把多个物理段合并成 `scatterlist`，一次映射多个段。

### Direction and Sync

`enum dma_data_direction` 只有四个值，但方向错了会直接导致数据不可见或 cache 被破坏：

| 方向 | 谁写 | CPU 何时需要 sync | 典型场景 |
| :-- | :-- | :-- | :-- |
| `DMA_TO_DEVICE` | CPU 写、设备读 | map 前写；unmap 后 CPU 可再写 | 网卡发送、磁盘写 |
| `DMA_FROM_DEVICE` | 设备写、CPU 读 | unmap 后 CPU 读；中途读前 sync_for_cpu | 网卡接收、磁盘读 |
| `DMA_BIDIRECTIONAL` | 双方读写 | 每阶段前后都 sync | 双向控制块、部分固件命令 |
| `DMA_NONE` | 不传输 | 调试用 | 仅用于标记 |

一个实践规则：**`dma_map_*` 之后到 `dma_unmap_*` 之前，CPU 原则上不应读写缓冲区**。非要在中间读（比如收包过程中检查 header），用 `dma_sync_single_for_cpu()`，读完再 `dma_sync_single_for_device()`。在强一致的 x86 上忽略它可能"看起来正常"，但代码搬到 ARM64 就会出错。

## Swiotlb, Bounce Buffers and CMA

当设备寻址能力不够，或者 IOMMU 尚未接管时，内核用 **swiotlb（software I/O TLB）** 做软弹跳（bounce）：

- 缓冲区物理地址超出 `dma_mask` → 从 swiotlb 预留池里分配一块设备能访问的低地址页；
- map 时把原数据拷贝到 bounce 页（`DMA_TO_DEVICE`）；
- 设备读写 bounce 页；
- unmap 时把 bounce 页数据拷回原页（`DMA_FROM_DEVICE`）。

这保证正确性但牺牲性能。`/sys/kernel/debug/swiotlb/stats` 或 dmesg 里的 `software IO TLB` 信息可看池大小与使用量；若 bounce 频繁，优先检查：

1. `dma_mask` 是否设对（很多驱动从 32 位设备改成支持 64 位后忘了更新 mask）；
2. 平台是否启用了 IOMMU，IOMMU 下不再需要 swiotlb 弹跳（除非 IOMMU 翻译后的 IOVA 仍超范围）；
3. 是否用了 `GFP_DMA32` 分配却仍不够低。

**CMA（Contiguous Memory Allocator）** 是另一条相关路径：大块连续内存需求（如相机、显示控制器、大页）可以在启动时划出 CMA 区，`dma_alloc_contiguous()` 从中分配，空闲时允许普通可移动页借用。详见 [CMA](/docs/CS/OS/Linux/mm/CMA.md)。

## Device Coherent Pools and Run-Time Guard Checks

- **`dma_alloc_from_dev_coherent()`**：设备私有 coherent 内存，来自设备树 `memory-region` 或平台 data，通常由 `drivers/base/dma-coherent.c` 管理；
- **`dma_alloc_contiguous()`**：先试 CMA，再退到普通 buddy 分配（`dma_direct_alloc()` 内会调用）；
- **`dma_alloc_pages()` / `dma_map_resource()`**：前者分配非一致性的页并映射给设备，后者把设备 MMIO/物理资源映射进 DMA 地址空间（`DMA_ATTR_MMIO`）；
- **`CONFIG_DMA_API_DEBUG`**：打开后 `debug_dma_map_*` 会检查映射泄漏、重复映射、方向不匹配、非 coherent 内存误用；生产调试时在 cmdline 加 `dma_debug=on`（或 `dma_debug=on,force`），通过 debugfs `/sys/kernel/debug/dma-api/` 查看未释放的映射。注意它显著拖慢 DMA 路径，只在排查时开。

## DMA-BUF: Sharing a Buffer Across Drivers

上面所有 API 都默认"一个驱动拥有缓冲区"。当缓冲区要在两个驱动间共享——GPU 渲染一帧交给显示控制器扫描输出、摄像头一帧交给 ISP 或编码器、VFIO 把客户机显存直通给设备——就需要 **dma-buf**：把一块内存导出成一个文件描述符（fd），另一个驱动通过 fd 导入并在自己的设备上映射。

`dma-buf.c` 的核心对象是 `struct dma_buf` 与 `struct dma_buf_attachment`（`include/linux/dma-buf.h`）：

```c
struct dma_buf_attachment {
	struct dma_buf *dmabuf;
	struct device *dev;
	struct list_head node;
	bool peer2peer;
	const struct dma_buf_attach_ops *importer_ops;
	void *importer_priv;
	void *priv;
};
```

生命周期分四步：

1. **导出**：`dma_buf_export(&exp_info)` 校验 `ops->map_dma_buf`/`unmap_dma_buf`/`release` 必须存在、`pin`/`unpin` 成对，然后分配 `struct dma_buf` 并创建一个匿名文件；`dma_buf_fd()` 把 fd 返回给用户态。`exp_name` 会出现在 `/proc/<pid>/fdinfo`，是排查显存/缓冲区泄漏的第一现场。
2. **附加**：导入方调用 `dma_buf_attach(dmabuf, dev)`（内部是 `dma_buf_dynamic_attach()`），生成 `attachment` 并挂到 `dmabuf->attachments`。若导入方需要动态 pin（例如扫描输出），用 `dma_buf_dynamic_attach()` 并传入 `importer_ops`。
3. **映射**：`dma_buf_map_attachment(attach, dir)` 调导出方 `ops->map_dma_buf()` 拿到 `sg_table`；若 attachment 是动态的，先 `pin()`；静态 attachment 会等 `dma_resv` 里的 fence 完成，确保 GPU 写完再给显示控制器读。返回值带 DMA 地址，导入方直接交给自己的设备。
4. **解绑与释放**：`dma_buf_unmap_attachment()` → `dma_buf_detach()` → `dma_buf_put()`。用户态关 fd 只是减少引用，最后一个引用释放时才走 `ops->release()`。

dma-buf 把"物理页在哪"藏在导出方，把"设备怎么访问"交给每个导入方自己的 `map_dma_buf`：在有 IOMMU 的平台上，每个设备会得到各自的 IOVA 映射；**同一块物理 buffer 可以被多个设备以不同的 DMA 地址同时访问**，这就是零拷贝显示/相机/GPU 链路的基础。需要 CPU 访问时用 `dma_buf_vmap()`/`dma_buf_mmap()`；需要同步生产者消费者时用 `dma_resv`（fence）。`DMA_BUF_ATTR_*`、`DMA_ATTR_PRIVATE` 等标志用于控制缓存与迁移。

排障顺序：`ls -l /proc/<pid>/fdinfo/*` 看 `exp_name`、`size`、`attachments`；`dmesg` 里关注 `dmabuf` 相关警告；若 importer 拿到 `-EBUSY` 或 pin 失败，检查导出方是否在迁移/回收该 buffer。

## Common Pitfalls and Validation

| 现象 | 常见原因 | 排查 |
| :-- | :-- | :-- |
| 传输偶发数据错/旧数据 | map 后 CPU 又写了缓冲区（违反所有权） | 开 DMA_API_DEBUG；检查是否缺 `dma_sync_*` |
| 设备读到全 0 / 旧页 | `DMA_FROM_DEVICE` 未 unmap 就 CPU 读 | 看 unmap 与读取顺序 |
| `dma_map_*` 返回错误 | `dma_mask` 太小 / 内存超范围 / IOMMU 映射失败 | dmesg 看 `swiotlb`、`iommu` 报错 |
| 释放时报 `WARN_ON(irqs_disabled())` | 中断上下文调 `dma_free_coherent` | 改为在进程上下文释放 |
| 大页分配失败 | coherent 池耗尽 / CMA 被占满 | `/sys/kernel/debug/dma-api`、`/proc/meminfo` 的 CmaTotal |
| dma-buf 泄漏 | fd 或 `dma_buf_get` 引用未释放 | `fdinfo` 看 `exp_name`，看 importer 是否 detach |

一个可运行的验证示例：写一个最小 platform driver，在 probe 里 `dma_set_mask_and_coherent(&pdev->dev, DMA_BIT_MASK(32))`，分配一页 coherent 内存并打印 `dma_handle`；把 `dma_debug=on` 加进 cmdline 后再卸载模块，若忘记释放会在 debugfs 里看到 `DMA-API: device driver frees DMA memory with different size` 或泄漏记录。CI 里可用 `CONFIG_DMA_API_DEBUG=y` 的 QEMU 内核跑相同模块作为回归。

## Links

- [设备驱动总览](/docs/CS/OS/Linux/dev/README.md)
- [IOMMU](/docs/CS/OS/Linux/dev/IOMMU.md)
- [块设备驱动](/docs/CS/OS/Linux/dev/block.md)
- [DMA 与缓存一致性（mm/CMA）](/docs/CS/OS/Linux/mm/CMA.md)
- [零拷贝](/docs/CS/OS/Linux/ZeroCopy.md)

## References

1. [Linux 7.2.7 include/linux/dma-mapping.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/dma-mapping.h?h=v7.2.7)
2. [Linux 7.2.7 kernel/dma/mapping.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/dma/mapping.c?h=v7.2.7)
3. [Linux 7.2.7 kernel/dma/direct.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/dma/direct.c?h=v7.2.7)
4. [Linux 7.2.7 include/linux/dma-buf.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/dma-buf.h?h=v7.2.7)
5. [Linux 7.2.7 drivers/dma-buf/dma-buf.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/dma-buf/dma-buf.c?h=v7.2.7)
6. [DMA-API Documentation](https://docs.kernel.org/core-api/dma-api.html)
