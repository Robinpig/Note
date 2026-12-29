## Introduction

[KVM.md](/docs/CS/OS/Linux/KVM.md) 已经按 7.2.7 源码讲清了 CPU 与内存虚拟化：`/dev/kvm`、VM fd、vCPU fd、`KVM_RUN`、VMCS、EPT/NPT。本页补上设备虚拟化的三件套——**virtio**（半虚拟化设备标准）、**vhost**（把 virtqueue 数据面搬进内核或独立进程）、**VFIO**（IOMMU 隔离下的设备直通），并把它们与 KVM 的边界对齐。

一句话区分：**KVM 决定 guest 怎么在 CPU 上跑、内存怎么映射；virtio/vhost 决定虚拟设备怎么高效搬数据；VFIO 决定物理设备怎么安全地交给 guest。**

<div style="text-align: center;">

![虚拟化设备与内核基础设施](./img/linux-virt-stack.svg)

</div>

<p style="text-align: center;">图 1. 虚拟化设备栈：左侧 KVM 管 CPU/内存（VMCS、EPT/NPT），中间 virtio 队列是 guest 与后端共享的数据通道，后端可以是内核 vhost、用户态 vhost-user 或 vDPA，右侧 VFIO 通过 IOMMU 把物理设备直通给 guest。</p>

## KVM Boundary

KVM 对用户态暴露一套极简 fd 接口（`include/uapi/linux/kvm.h`）：

| 对象 | 典型 ioctl | 作用 |
| :-- | :-- | :-- |
| `/dev/kvm` | `KVM_GET_API_VERSION`、`KVM_CREATE_VM` | 创建 VM，返回 VM fd |
| VM fd | `KVM_CREATE_VCPU`、`KVM_SET_USER_MEMORY_REGION` | 创建 vCPU、注册 guest 物理内存槽 |
| vCPU fd | `KVM_RUN`、`KVM_SET_REGS`、`KVM_GET_SREGS` | 进入 guest、读写通用/特殊寄存器 |
| VM fd | `KVM_IRQ_LINE`、`KVM_CREATE_IRQCHIP`、`KVM_CREATE_DEVICE` | 中断控制器与设备模型 |
| VM fd | `KVM_GET_DIRTY_LOG` | 脏页跟踪，支撑在线迁移 |

`KVM_RUN` 在 host 与 guest 之间切换：guest 执行到敏感指令/外部中断/IO 时触发 VM-Exit，KVM 把退出原因写进 `struct kvm_run`（mmap 到用户态）并返回；QEMU 根据 `exit_reason` 处理 MMIO、PIO、`HLT`、`SHUTDOWN` 等。Intel 平台的 VMCS 与 AMD 的 VMCB 保存 guest/host 状态，`vmx_vcpu_run()` / `svm_vcpu_run()` 负责切换；内存虚拟化默认用 EPT（Intel）/ NPT（AMD）两维页表：guest 虚拟地址 → guest 物理地址 → host 物理地址，缺页产生 EPT violation / NPT fault，由 KVM 的 `kvm_mmu` 填充，详见 [KVM.md](/docs/CS/OS/Linux/KVM.md)。

KVM 只提供 CPU 与内存；设备（磁盘、网卡、显卡）由 QEMU 或 crosvm 等 VMM 提供。为了不让设备 I/O 每做一次都 VM-Exit，内核提供下面三层加速。

## virtio

virtio 是"guest 与 host 共享的虚拟设备契约"：设备类型由 PCI/MMIO 上的 `virtio_device_id` 标识（`1` 网卡、`2` 块设备、`4` RNG、`5` balloon、`16` GPU 等），双方通过 **virtqueue** 传递请求。`struct virtqueue` 是内核侧抽象：

```c
struct virtqueue {
	struct list_head list;
	void (*callback)(struct virtqueue *vq);
	const char *name;
	struct virtio_device *vdev;
	unsigned int index;
	unsigned int num_free;
	unsigned int num_max;
	bool reset;
	void *priv;
};
```

split virtqueue 由三部分组成：

- **Descriptor Table**：每个槽位描述一个 buffer 的地址、长度、flags（NEXT/WRITE/INDIRECT）；
- **Avail Ring**：驱动（guest）写、设备（host）读，放入"可用的 descriptor 链头"；
- **Used Ring**：设备写、驱动读，放回已完成请求的 id 与长度。

驱动把请求填进 descriptor，通过 `virtqueue_add_split()` 挂到 avail ring，再写 queue notify（PCI 上是写 notify BAR 的 doorbell）通知后端：

```c
static inline int virtqueue_add_split(struct vring_virtqueue *vq,
				      struct scatterlist *sgs[],
				      unsigned int total_sg,
				      unsigned int out_sgs,
				      unsigned int in_sgs,
				      void *data,
				      void *ctx,
				      bool premapped,
				      gfp_t gfp,
				      unsigned long attr)
{
	struct vring_desc_extra *extra;
	struct scatterlist *sg;
	struct vring_desc *desc;
	unsigned int i, n, avail, descs_used, err_idx, sg_count = 0;
	/* Total length for in-order */
	unsigned int total_in_len = 0;
	int head;
	bool indirect;
```

完成方向相反：后端写 used ring，再发中断（MSI-X）或触发 eventfd；驱动在 `vring_interrupt()` 里取回 used 项并调用 `vq->callback`。7.2.7 同时支持 packed virtqueue（`virtqueue_add_packed()`，用单一 ring 减少 cache miss）、间接描述符（把长链放进一个 descriptor）与 DMA premapped（IOMMU 预映射）。

## vhost

如果 virtio 后端完全跑在 QEMU 用户态，每次收发包都要 QEMU 醒来 `read()`/`write()`，上下文切换成本高。vhost 把数据面放进内核（`vhost-net`/`vhost-vsock`）或独立用户态进程（`vhost-user`），VMM 只负责控制面。

内核侧 `struct vhost_dev` 表示一个 vhost 设备：

```c
struct vhost_dev {
	struct mm_struct *mm;
	struct mutex mutex;
	struct vhost_virtqueue **vqs;
	int nvqs;
	struct eventfd_ctx *log_ctx;
	struct vhost_iotlb *umem;
	struct vhost_iotlb *iotlb;
	spinlock_t iotlb_lock;
	struct list_head read_list;
	struct list_head pending_list;
	wait_queue_head_t wait;
	int iov_limit;
	int weight;
	int byte_weight;
	struct xarray worker_xa;
	bool use_worker;
```

三种后端形态：

| 形态 | 数据面在哪 | 通信方式 | 典型场景 |
| :-- | :-- | :-- | :-- |
| vhost-net（内核） | host 内核线程 / task | guest virtqueue ↔ host tap/物理网卡 | QEMU 默认加速 |
| vhost-user | 独立用户态进程（DPDK、SPDK、vhost-user-net） | 共享内存 + UNIX socket 传配置 + eventfd | 用户态网络/存储高性能 |
| vhost-vdpa | vDPA 硬件设备 | virtqueue 由硬件直接处理 | 智能网卡 offload |

`vhost_dev` 的 `mm` 指向 QEMU 的地址空间，用来把 guest 物理地址翻译成 host 虚拟地址；`iotlb` 是 IOMMU 的软件缓存（vhost-user 时由 QEMU 通过 `VHOST_USER_IOTLB_MSG` 更新）；`use_worker` 决定是否把每个 virtqueue 的 kick 处理交给 worker，7.2.7 的 `fork_owner` 默认用 `vhost_tasks` 继承 owner 的 cgroup/调度属性，避免 vhost 线程跑出容器配额。`vhost_work_queue()` 把 kick 事件排进 `worker_xa`，`handle_tx()`/`handle_rx()` 完成真正的收发包。

## VFIO

VFIO 把物理设备直接交给 guest：guest 驱动自己操作寄存器、DMA 到自己的内存，性能接近裸机；安全保障来自 **IOMMU**（Intel VT-d / AMD-Vi）：设备发出的 DMA 地址先经过 IOVA 页表翻译，未映射的地址被 IOMMU 拦下，不能写宿主内存。

内核侧核心对象：

- `struct vfio_group`：一个 IOMMU group（共享同一 IOMMU 翻译域的 device 集合，不能拆散分给不同 guest）；
- `struct vfio_device`：组里的具体设备；
- `struct vfio_container`：用户态打开 `/dev/vfio/vfio` 得到的容器，持有 IOMMU 域与映射。

```c
struct vfio_group {
	struct device 			dev;
	struct cdev			cdev;
	/*
	 * When drivers is non-zero a driver is attached to the struct device
	 * that provided the iommu_group and thus the iommu_group is a valid
	 * pointer. When drivers is 0 the driver is being detached. Once users
	 * reaches 0 then the iommu_group is invalid.
	 */
	refcount_t			drivers;
	unsigned int			container_users;
	struct iommu_group		*iommu_group;
	struct vfio_container		*container;
	struct list_head		device_list;
	struct mutex			device_lock;
	struct list_head		vfio_next;
```

用户态流程：

1. 打开 `/dev/vfio/vfio` 得到 container fd；
2. `ioctl(container, VFIO_SET_IOMMU, VFIO_TYPE1_IOMMU)` 选择 IOMMU 类型；
3. `ioctl(container, VFIO_IOMMU_MAP_DMA, &dma_map)` 把一段宿主内存映射成 guest 可见的 IOVA；
4. 打开 `/dev/vfio/<group>`，用 `VFIO_GROUP_SET_CONTAINER` 把组加入容器，再 `VFIO_DEVICE_GET_REGION_INFO` / `VFIO_DEVICE_SET_IRQS` 映射 BAR 与中断；
5. guest 访问设备 BAR 时，QEMU 直接把 MMIO 映射到 VFIO region；设备 DMA 经 IOMMU 落到第 3 步映射的内存。

没有物理设备可透传时，**mdev**（mediated device）把一块支持 SR-IOV/MIG 的设备切成多个虚拟实例，每个实例仍以 VFIO 设备形式交给 guest（如 NVIDIA vGPU、Intel GVT-g 的后继方案）。VFIO 与 KVM 的关系是：KVM 负责 vCPU/内存，VFIO 负责设备与 IOMMU，二者通过中断注入（`KVM_IRQFD`、MSI-X table）衔接。

## Comparison

| 方案 | 隔离性 | 性能 | 是否需要 guest 驱动 | 典型用途 |
| :-- | :-- | :-- | :-- | :-- |
| 设备模拟（QEMU） | 强（软件设备） | 低（VM-Exit 多） | 否（标准驱动） | 兼容性优先 |
| virtio + vhost | 强（virtqueue 受控） | 高 | 是（virtio 驱动） | 云主机网卡/磁盘 |
| VFIO 直通 | 中（依赖 IOMMU/设备安全） | 接近裸机 | 是（原生或 vfio-pci） | GPU、NVMe、网卡直通 |
| mdev | 中（硬件切分） | 高 | 是 | vGPU、共享加速器 |

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [KVM](/docs/CS/OS/Linux/KVM.md)
- [设备模型](/docs/CS/OS/Linux/dev/device.md)
- [I/O 总览](/docs/CS/OS/Linux/IO/README.md)
- [中断](/docs/CS/OS/Linux/Interrupt.md)
- [VM](/docs/CS/OS/Virtualization/VM.md)

## References

1. [KVM API](https://docs.kernel.org/virt/kvm/api.html)
2. [virtio documentation](https://docs.kernel.org/driver-api/virtio/index.html)
3. [vhost](https://docs.kernel.org/virt/kvm/vhost.html)
4. [VFIO](https://docs.kernel.org/driver-api/vfio.html)
5. [Linux 7.2.7 drivers/vfio/vfio.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/vfio/vfio.h?h=v7.2.7)