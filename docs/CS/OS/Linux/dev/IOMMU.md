## Introduction

版本基线 **v7.2.7**。

**IOMMU（Input-Output Memory Management Unit）是 device 侧的 MMU**：CPU 访问内存要经过页表把虚拟地址翻译成物理地址，设备发 DMA 时若也不直接使用物理地址，而是先发一个 **IOVA（I/O Virtual Address）**、由 IOMMU 查表翻译并检查权限，就能同时得到三样东西：

- **隔离**：设备只能访问它为当前 domain 映射的页，驱动/虚拟机越权 DMA 被硬件挡住并报 fault；
- **地址扩展**：32 位设备可以通过 IOVA 访问 4 GiB 以上的物理内存；
- **虚拟化与直通**：VFIO 把一个 `iommu_group` 交给用户态（QEMU 直通设备），由 IOMMU 保证客户机只能碰自己的内存；SMMU/VT-d 也支持 nested 翻译。

代价是每一次 `dma_map_*` 都要建立 IOVA→物理页的映射，设备每次 DMA 都要多一次查表（靠 IOTLB 缓存缓解）。理解 Linux IOMMU 子系统要抓住三个层级：**device → iommu_group → iommu_domain**。

<div style="text-align: center;">

![IOMMU 结构](../img/linux-iommu.svg)

</div>

<p style="text-align: center;">图 1. IOMMU 结构：左侧 device 归入 iommu_group，组绑定 iommu_domain，domain 内的 IOVA 页表把 DMA 地址翻译成物理页；下方是 DMA-API 与 IOMMU 子系统的分工。</p>

## Core Objects: device, group, domain

三个对象的包含关系（`include/linux/iommu.h`）：

- **`struct device`** 的 `iommu_group` 字段指向它所属的组，`iommu_domain` 在 attach 后指向当前 domain；
- **`struct iommu_group`** 是隔离与共享的最小单位。同一组内的设备共享一个 DMA 视图——因为它们之间可能无法被硬件隔离（例如同一个 PCIe 桥下的多功能设备、旧平台上多个 master 共用一个 IOMMU 页表）。所以**要 attach 一个 domain，通常必须 attach 整个 group**；
- **`struct iommu_domain`** 是一份页表 + 配置。类型包括 `IOMMU_DOMAIN_BLOCKED`（拒绝所有 DMA）、`IOMMU_DOMAIN_IDENTITY`（1:1 透传）、`IOMMU_DOMAIN_DMA`、`IOMMU_DOMAIN_DMA_FQ`（DMA-API 用，后者带 flush queue 减少 IOTLB 失效时的同步等待），以及虚拟化场景里的 `IOMMU_DOMAIN_UNMANAGED`/`IOMMU_DOMAIN_NESTED`。

`/sys/kernel/iommu_groups/<n>/devices/*` 能直接看到分组结果：每个符号链接是一个 PCI BDF 或 platform 设备。**如果两台本应隔离的设备出现在同一组，DMA 隔离就不存在**，这是排查 VFIO 直通失败与 DMA 串扰的第一步。

## Attach: Binding a Domain to a Group

`iommu_attach_group()` 是通用入口，持 `group->mutex` 调 `__iommu_attach_group()`：

```c
static int __iommu_group_set_domain_internal(struct iommu_group *group,
					     struct iommu_domain *new_domain,
					     unsigned int flags)
{
	...
	if (group->domain == new_domain)
		return 0;
	...
	/*
	 * Changing the domain is done by calling attach_dev() on the new
	 * domain. This switch does not have to be atomic and DMA can be
	 * discarded during the transition. DMA must only be able to access
	 * either new_domain or group->domain, never something else.
	 */
	result = 0;
	for_each_group_device(group, gdev) {
		...
		ret = __iommu_device_set_domain(group, gdev->dev, new_domain,
						group->domain, flags);
```

源码注释明确说明：**切换 domain 不是原子操作，切换期间 DMA 可能被丢弃**，硬件保证的是设备只能访问旧 domain 或新 domain，绝不会访问到别的东西。这对热切换（如从 identity 切到 DMA domain、VFIO 接管设备）很重要：驱动/管理程序必须接受"切换窗口"内的 DMA 失败或重试。

`iommu_attach_device()` 只适用于 **group 里只有一个设备** 的场景（源码用 `list_count_nodes(&group->devices) != 1` 直接返回 `-EINVAL`）。它很适合做"给单个设备预热/探测"，但驱动真正要独占设备时必须先通过 `iommu_group_claim_dma_owner()` 之类的接口声明 DMA 所有权，否则会和 DMA-API 的默认 domain 打架。

### Default Domain and PASID

- 每个 group 在设备 probe 时会被分到一个 **默认 domain**：依据内核参数 `iommu.passthrough`（全局 identity）、`iommu.strict`、驱动 `IOMMU_DEV_FEAT_*` 与固件 `iommu=pt` 决定，常见是 `IOMMU_DOMAIN_DMA`。DMA-API 的 `dma_map_*` 就在这个 domain 上建映射。
- **iommufd** 是 6.2 之后引入的用户态 IOMMU 管理接口（`/dev/iommu`），把 domain 分配、映射、attach、PASID 挂接做成 ioctl，替代 VFIO 里部分传统路径。VMM（QEMU）用它创建 nested domain 给客户机，性能与隔离都更好。
- **PASID（Process Address Space ID）** 让一个设备上的不同进程/上下文使用不同的地址空间：`iommu_attach_device_pasid()` 可以按 PASID 挂 domain，SVA（Shared Virtual Addressing）据此让设备直接使用进程的 CPU 页表。这是 GPU/CXL 智能设备共享地址空间的基础。

## Mapping: IOVA to Physical

映射入口是 `iommu_map(domain, iova, paddr, size, prot, gfp)`：

```c
int iommu_map(struct iommu_domain *domain, unsigned long iova,
	      phys_addr_t paddr, size_t size, int prot, gfp_t gfp)
{
	int ret;

	ret = iommu_map_nosync(domain, iova, paddr, size, prot, gfp);
	if (ret)
		return ret;

	ret = iommu_sync_map(domain, iova, size);
	if (ret)
		iommu_unmap(domain, iova, size);

	return ret;
}
```

两步分开是有原因的：

1. **`iommu_map_nosync()`** 只写页表，不做 IOTLB 失效；批量映射时可以先连续写很多项，最后统一 sync，减少昂贵的 TLB 失效操作；
2. **`iommu_sync_map()`** 让硬件看到新映射（刷新相关 IOTLB/IOTLB batch），如果失败就把前面映射回滚掉，保证"要么能用、要么没有泄漏"。

DMA-API 在 IOMMU 上并不是直接调 `iommu_map()`，而是经过 `iommu_dma_*` 层做 IOVA 分配（红黑树/interval tree 管理）、大页合并、map/unmap 缓存、以及 `dma_sync_*` 的 cache 维护。`iommu_dma_map_phys()` 返回的地址是 IOVA，它由 `iommu_dma_alloc_iova()` 从 domain 的 IOVA 区间分配；unmap 时归还 IOVA 并视情况批量失效 IOTLB（`IOMMU_DOMAIN_DMA_FQ` 用 flush queue 把失效推迟到队列满/超时，减少每次 unmap 的停顿）。

### Page Table and Faults

- IOMMU 页表粒度因平台而异：x86 VT-d 通常 4 KiB 页 + 2 MiB/1 GiB 大页；ARM SMMUv3 支持 4K/16K/64K 粒度与 2 MiB/1 GiB 块。DMA-API 的 iommu 层会尽量用大页减少页表项与 TLB 压力；
- 设备访问未映射 IOVA 时，IOMMU 产生 fault 并上报（x86 为 DMAR fault，ARM 为 SMMU event），dmesg 里能看到 IOVA、设备 ID、读写方向、权限错误原因。典型日志形如 `DMAR: [DMA Read] Request device [00:02.0] fault addr ...`；
- 内核默认对 fault 的处理是"记录并继续"或"阻止设备"，取决于 `CONFIG_IOMMU_DEFAULT_DMA_STRICT` 与 `iommu.strict`：strict 模式下每次 unmap 都同步失效 IOTLB（安全，但慢）；lazy 模式下延迟失效，fault 报告的是真正越权而不是已 unmap 的旧映射。

## Where IOMMU Shows Up

| 子系统 | 使用方式 | 关键文件/接口 |
| :-- | :-- | :-- |
| DMA-API | 所有 `dma_map_*` 在 IOMMU 平台上都走 IOVA 映射 | `kernel/dma/iommu.c`、`iommu_dma_map_phys()` |
| VFIO | 把 group 暴露给用户态，用户态驱动只能访问自己 map 的页 | `drivers/vfio/`、`iommu_group_claim_dma_owner()` |
| vhost / vDPA | 用户态或内核 vhost 通过 IOMMU 映射客户机内存 | `vhost_iotlb`、`vhost-vdpa` |
| VMM 直通 | QEMU 通过 VFIO/iommufd 把 PCI 设备直通给客户机 | `/dev/vfio/*`、`/dev/iommu` |
| 内核 DMA 隔离 | 驱动出错时 IOMMU 挡住越界 DMA，防止内存被踩 | 默认 domain + fault 日志 |
| SVA / PASID | 设备使用进程页表、按 PASID 隔离 | `iommu_attach_device_pasid()` |

一个容易混淆的点：**"IOMMU 开着"不等于"每个设备都被 IOMMU 保护"**。启动参数 `iommu=pt`（passthrough）只对内核驱动的设备做 1:1 映射（基本不拦截），VFIO 用户态设备仍可使用页表；`iommu=off` 则完全关闭。要确认具体设备状态，看 `/sys/kernel/iommu_groups/` 与 `dmesg | grep -i iommu`（或 `DMAR`/`SMMU`）。

## VFIO, vDPA and the User-Space Boundary

**VFIO** 的核心假设：用户态驱动不可信，硬件 IOMMU 是唯一可靠的隔离边界。

- 绑定 `vfio-pci` 后，设备从原驱动解绑，所属 `iommu_group` 被 VFIO 接管；
- 用户态打开 `/dev/vfio/<group>` 并把接口传递给 QEMU；
- 客户机物理地址→宿主物理地址的映射通过 `VFIO_IOMMU_MAP_DMA` ioctl 建立，IOMMU 页表保证客户机只能 DMA 到自己拥有的页；
- 设备中断通过 `VFIO_IRQ_SET_*` 注入客户机。

**vDPA（vhost Data Path Acceleration）** 与 **vhost** 是另一种边界：vhost 在内核（或用户态 vhost-user）模拟 virtio 设备的控制面，数据面尽量走硬件。vDPA 设备支持标准 virtio 接口，`vdpa` 工具创建 `vhost-vdpa` 管理设备；`vhost_iotlb` 负责把客户机虚拟地址翻译成宿主 IOVA 后写入设备，设备再经 IOMMU 翻译到物理页。

**iommufd** 把这些能力统一成一套 fd + ioctl：分配 `IOAS`（I/O address space）、绑定设备、映射页表、创建 nested domain。对用户态 VMM 来说它比直接操作 VFIO container 更细粒度、更容易支持设备热插拔与 PASID。

## Debugging and Tuning

**排查 DMA fault 的顺序**：

1. `dmesg | grep -iE 'DMAR|SMMU|IOMMU|iommu'` 看 fault 的设备与地址；
2. 对照 `/sys/kernel/iommu_groups/*/devices/` 确认设备属于哪个 group，是否被 VFIO/vDPA 接管；
3. 看 `dmesg` 里 `iommu: Default domain type` 确认默认 domain 是 DMA 还是 identity；
4. 若使用了 `iommu=pt`，驱动设备的越界 DMA 不会被拦截，需去掉该参数复现；
5. 对照 `lspci -vv` 的 `ATS`/`PASID` 能力与驱动是否启用 SVA。

**性能调优**：

- **`iommu.strict=0` / `CONFIG_IOMMU_DEFAULT_DMA_LAZY`**：延迟 IOTLB 失效，减少每次 unmap 的同步开销；代价是安全边界变宽（已 unmap 的映射短时间内可能仍被设备访问）；
- **`iommu.passthrough=1`**：给内核驱动的设备做 identity 映射，省掉翻译开销；不影响 VFIO 场景的隔离；
- **使用 huge page 映射**：DMA-API 会合并连续物理页，应用侧大块连续分配（CMA、HugeTLB）能减少 IOVA 页表碎片与 TLB miss；
- **观察 IOTLB**：`/sys/kernel/debug/iommu/`（平台支持时）可看 fault 与映射统计；`perf` 里没有直接 IOTLB 事件时，关注 `dTLB`/`iommu` 相关 tracepoint。

## Links

- [设备驱动总览](/docs/CS/OS/Linux/dev/README.md)
- [DMA API](/docs/CS/OS/Linux/dev/DMA.md)
- [VFIO 与设备直通](/docs/CS/OS/Linux/Virt/README.md)
- [KVM](/docs/CS/OS/Linux/KVM.md)
- [内存管理总览](/docs/CS/OS/Linux/mm/README.md)

## References

1. [Linux 7.2.7 include/linux/iommu.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/iommu.h?h=v7.2.7)
2. [Linux 7.2.7 drivers/iommu/iommu.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/iommu/iommu.c?h=v7.2.7)
3. [Linux 7.2.7 kernel/dma/iommu.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/dma/iommu.c?h=v7.2.7)
4. [IOMMU Documentation](https://docs.kernel.org/driver-api/iommu.html)
5. [VFIO Documentation](https://docs.kernel.org/driver-api/vfio.html)
