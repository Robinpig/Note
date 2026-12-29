## Introduction

版本基线 **v7.2.7**。

**HugeTLB 是 Linux 的显式大页机制**：管理员在启动时或运行时划出一批特定大小（2 MiB、1 GiB 或架构支持的其他尺寸）的物理连续页，存进专用池；用户态通过 `mmap(MAP_HUGETLB)` 或挂载 `hugetlbfs` 显式申请，缺页时从池里取整张大页装进 PTE。它与 **THP（Transparent Huge Pages）** 是两条不同路线：

- **THP**：普通匿名/文件映射在缺页或后台 `khugepaged` 时"自动"折叠成大页，失败退 4 KiB；对应用透明，但大页能否拿到依赖碎片与 `defrag` 策略，抖动较大；
- **HugeTLB**：必须提前配池、显式映射、按预留记账；池不够就是 `SIGBUS`/`ENOMEM`，**可预测但刚性**。数据库（Oracle/PostgreSQL 大共享内存）、DPDK、虚拟机（QEMU 内存后端）、低延迟交易系统常选它，因为 TLB miss 与页表遍历成本可以精确控制。

HugeTLB 的难点不在"分配一张大页"，而在**记账**：一张大页在池里、被映射预留、被实际填进页表、被 COW 拆成两张，是四种不同状态；内核用 `hstate` 的一组件数与每个映射的预留区间（`resv_map`）来保证"预留过的缺页一定能拿到页"。

<div style="text-align: center;">

![HugeTLB 预留与缺页兑现](../img/linux-hugetlb.svg)

</div>

<p style="text-align: center;">图 1. HugeTLB 预留与缺页兑现：左列是池的计数关系，中列是映射阶段的预留记账，右列是缺页时从池取页、装页缓存与建 PTE 的路径；底部是调池与 THP 的对比。</p>

## Pool Accounting: hstate and the Four Counters

每个支持的大页尺寸对应一个 `struct hstate`（`include/linux/hugetlb.h`）：

```c
struct hstate {
	struct mutex resize_lock;
	...
	unsigned int order;
	unsigned int demote_order;
	unsigned long mask;
	unsigned long max_huge_pages;
	unsigned long nr_huge_pages;
	unsigned long free_huge_pages;
	unsigned long resv_huge_pages;
	unsigned long surplus_huge_pages;
	unsigned long nr_overcommit_huge_pages;
	struct list_head hugepage_activelist;
	struct list_head hugepage_freelists[MAX_NUMNODES];
	...
};
```

四个核心计数（按 NUMA 节点还有对应的 `*_node[]` 版本）：

| 计数 | 含义 | 变化时机 |
| :-- | :-- | :-- |
| `nr_huge_pages` | 池里实际存在的大页总数 | 从 buddy 分配新大页 / 释放回 buddy |
| `free_huge_pages` | 当前可用的空闲大页 | 缺页兑现减一；页释放回池加一 |
| `resv_huge_pages` | 已被映射预留、但还没兑现的页数 | `hugetlb_reserve_pages()` 成功；缺页兑现或解除映射时释放 |
| `surplus_huge_pages` | 超过预留量的临时大页 | 空闲页耗尽但 `nr_overcommit_huge_pages > 0` 时按需分配；预留释放时优先回收 |
| `max_huge_pages` | 期望的持久池大小（sysctl 写入值） | `nr_hugepages` 写入后由 `set_max_huge_pages()` 调整 |

一个便于心算的关系是：**`free_huge_pages ≈ nr_huge_pages - surplus_huge_pages - resv_huge_pages`**（忽略正在分配/迁移的瞬态）。当应用 mmap 一大段但没有触碰时，`resv_huge_pages` 已经增加而 `free_huge_pages` 减少——**预留阶段就扣减了"可用"**，只是物理页还没装进页表。`nr_overcommit_huge_pages` 是安全阀：池里空闲页不够时允许临时从 buddy 分配 surplus 页满足缺页，等预留释放时再回收 surplus，避免永久膨胀。

`struct hugepage_subpool` 是另一个层级：挂载 `hugetlbfs` 时可以给该挂载点设下限 `min_hpages` 和上限 `max_hpages`，它从全局池里"圈出"一部分配额；`hugepage_subpool_get_pages()`/`put_pages()` 在映射预留和释放时检查上下限。`resv_map` 则记录一个 inode 或一个私有 VMA 里哪些大页索引区间被预留/实例化，`struct file_region { from, to }` 用区间表示（`to` 是开区间），避免为每个页存一个节点。

## Reservation: hugetlb_reserve_pages

`mmap` 一个 hugetlbfs 文件或 `MAP_HUGETLB` 区域时，文件系统的 `mmap`/`open` 路径会调 `hugetlb_reserve_pages(inode, from, to, vma, vma_flags)`。关键逻辑：

- 若 VMA 带 `VM_NORESERVE`，直接返回 0——**不预留**，缺页时再尝试抢空闲页，池空就 `SIGBUS`；
- **共享映射**（`MAP_SHARED` 或 shm）：用 inode 的 `resv_map`，`region_chg(resv_map, from, to, &regions_needed)` 计算区间内**尚未预留**的页数 `chg`；
- **私有映射**（`MAP_PRIVATE`）：新建一个 `resv_map`，`chg = to - from`，把整段都预留（因为写时复制可能让每一页都从共享页变成私有页）；记录 `HPAGE_RESV_OWNER`；
- 预留量先经过 hugetlb cgroup 记账 `hugetlb_cgroup_charge_cgroup_rsvd()`，再从 subpool 扣配额（`hugepage_subpool_get_pages()`），最后从全局 `resv_huge_pages` 增加 `chg`（`hugetlb_acct_memory()` 会检查 `free_huge_pages - resv_huge_pages` 是否够，不够时尝试分配新页或返回 `-ENOSPC`）。

预留成功后，`mmap` 返回的只是一段建好 VMA 的虚拟地址，**没有任何物理大页被装进 PTE**。`/proc/meminfo` 里 `HugePages_Rsvd` 增加、`HugePages_Free` 减少，正是这个阶段的体现。

## Fault: hugetlb_fault -> hugetlb_no_page

第一次访问这段地址触发缺页异常，`hugetlb_fault(mm, vma, address, flags)` 进入：

```c
	vm_fault_t hugetlb_fault(struct mm_struct *mm, struct vm_area_struct *vma,
				unsigned long address, unsigned int flags)
	{
		...
		hash = hugetlb_fault_mutex_hash(mapping, vmf.pgoff);
		mutex_lock(&hugetlb_fault_mutex_table[hash]);
		...
		vmf.pte = huge_pte_alloc(mm, vma, vmf.address, huge_page_size(h));
		...
		vmf.orig_pte = huge_ptep_get(mm, vmf.address, vmf.pte);
		if (huge_pte_none(vmf.orig_pte))
			return hugetlb_no_page(mapping, &vmf);
```

（上面为便于阅读省略了 vma 锁与错误分支。）要点：

1. **按 `(mapping, pgoff)` 哈希拿 `hugetlb_fault_mutex_table[hash]`**，把同一页的并发缺页串行化，避免两个线程各自从池里分配一张大页、浪费一张；
2. **`huge_pte_alloc()`** 分配大页级别的页表项（PMD/PUD 级），拿 vma 的读锁保护共享页表的拆分；
3. PTE 为空 → `hugetlb_no_page()` 处理"页不在页缓存"的情况；PTE 非空但不是 present（migration/hwpoison 标记）→ 重新查页缓存或迁移处理；PTE 已 present 但写保护 → `hugetlb_wp()` 做写时复制。

`hugetlb_no_page()` 的路径：

- 先 `filemap_lock_hugetlb_folio(h, mapping, vmf->pgoff)` 查 hugetlbfs 页缓存（文件页）或匿名映射对应的页；
- 若页已在页缓存但 PTE 不在（例如被 `madvise(DONTNEED)`、迁移、或刚被别的映射装入）：直接建 PTE 指向它；若 VMA 注册了 userfaultfd MINOR，则走 `hugetlb_handle_userfault()` 交给用户态决定；
- 若页不在：`alloc_hugetlb_folio(vma, address, false)` 从池里取 folio。它会先看这个 VMA 是否有预留（`vma_needs_reservation()`），有预留就消费 `resv_huge_pages`；没有则看 subpool 配额并尝试用 surplus/空闲页；**失败就返回错误，缺页转化为 `SIGBUS`**；
- 拿到 folio 后清零、加进 hugetlbfs 页缓存（共享映射）或直接作为匿名页，再填 PTE；`hugetlb_add_to_page_cache()` 对共享页加锁并检查是否有人抢先加入，防止重复。

### Copy-on-Write and Shared Page Tables

- **私有映射写入**：`hugetlb_wp()` 检查唯一性（`page_count(folio) == 1` 且映射计数允许）——如果只有当前进程引用这张页，可直接复用并置可写（COW 优化）；否则 `alloc_hugetlb_folio(vma, address, true)` 再取一张大页，拷贝内容，替换 PTE。**COW 必须再有一张预留页**，否则私有映射的写入者在池耗尽时会收到 `SIGBUS`；这正是 `hugetlb_reserve_pages()` 对私有映射按整段预留的原因；
- **共享映射**：`MAP_SHARED` 的写入不需要 COW，多个进程映射同一个 hugetlbfs 文件时共享同一批大页；大页页表甚至可以在满足对齐/父子关系时由 PMD 共享（`huge_pmd_share()`），fork 后不增加页表内存，代价是修改页表需拆分（`hugetlb_vm_op_split`）；
- **页表项的粒度**：2 MiB 大页在 x86 上对应 PMD 叶子，需要 `pmd_alloc`；1 GiB 对应 PUD 叶子，需要 `pud_alloc`。`huge_pte_alloc()` 根据 `huge_page_size(h)` 选择层级。

## Pool Management: nr_hugepages and demotion

`/proc/sys/vm/nr_hugepages` 与 `/sys/kernel/mm/hugepages/hugepages-<size>kB/nr_hugepages` 写入后进入 `__nr_hugepages_store_common()` → `set_max_huge_pages(h, count, nid, nodes_allowed)`：

- 先处理节点限定：若 `nid != NUMA_NO_NODE`，把该节点目标数换算成全局目标；全局则按 `N_MEMORY` 节点掩码分配；
- **增大池**：先把 `surplus_huge_pages` 转为持久页（`adjust_pool_surplus(..., -1)`），不够再从 buddy 用 `alloc_pool_huge_folio()` 按 `h->order` 分配；2 MiB 用 order-9，1 GiB 用 order-18，需要连续物理块，可能触发 compaction/CMA；分配过程中会 `cond_resched()` 避免软锁死；
- **缩小池**：先尽量释放 surplus 页，再释放空闲的持久页；但 **`resv_huge_pages` 对应的页不能回收**，所以缩容可能卡在"已预留未兑现"的上限；源码会算出最少需要保留的 `min_count` 再下线；
- **gigantic 页（1 GiB）** 运行时分配依赖 `CONFIG_CONTIG_ALLOC` 和大块 CMA/buddy；启动参数 `hugepagesz=1G hugepages=...` 可在 bootmem 阶段预留，避免运行时拿不到连续 1 GiB；
- **demote（降级）**：`demote_order`/`demote_size` 允许把大页拆回更小的页（如 1 GiB 拆成 2 MiB）释放到下级池；`hugetlb_demote` 在缩容或内存紧张时使用，是让大小页池互相转换的弹性机制。

**运行时接口汇总**：

- `/proc/sys/vm/nr_hugepages`、`nr_overcommit_hugepages`（全局）；
- `/sys/kernel/mm/hugepages/hugepages-2048kB/{nr_hugepages,free_hugepages,resv_hugepages,surplus_hugepages,demote_size}`（按尺寸）；
- `/sys/devices/system/node/node*/hugepages/hugepages-*/...`（按 NUMA 节点）；
- `/proc/meminfo`：`HugePages_Total/Free/Rsvd/Surp`、`Hugepagesize`、`DirectMap2M`/`DirectMap1G`（页表映射粒度）；
- 挂载：`mount -t hugetlbfs -o pagesize=2M none /mnt/huge`；`mmap(..., MAP_HUGETLB | MAP_HUGE_2MB, fd, 0)`。

## Integration with userfaultfd and Memory Management

- **userfaultfd**：HugeTLB VMA 可注册 `UFFD_REGISTER_MODE_MISSING | MINOR | WP`。`hugetlb_no_page()` 在无页时检查 `userfaultfd_missing(vma)`，调用 `hugetlb_handle_userfault()` 把缺页交给用户态；`UFFDIO_CONTINUE` 则用于 MINOR——页已在 hugetlbfs 页缓存，只需装 PTE；`UFFDIO_COPY` 要按大页大小分配并填内容。详见 [userfaultfd](/docs/CS/OS/Linux/mm/userfaultfd.md)；
- **hugetlb cgroup**：`CONFIG_CGROUP_HUGETLB` 下 hugetlb 控制器按大页数记账，`memory.hugepages-2MiB.current` 等；容器超额时 `hugetlb_cgroup_charge_cgroup()` 失败，表现为缺页失败/SIGBUS 或 mmap ENOSPC；
- **GUP 与固定页**：`get_user_pages()` 对 hugetlb 页要处理大页的 refcount，`FOLL_PIN` 后页不能被迁移/回收；Direct I/O、io_uring 固定缓冲区若落在 hugetlb 映射上，占用的池页会被钉住，影响缩容；
- **迁移与内存故障**：`Page_Migration` 能把大页迁移到别的 node（需要先在页表里插入 migration entry，再复制内容），hwpoison 时可对 2 MiB 大页拆分隔离坏页（`hugetlb_memory_failure`）。

## Kubernetes and Database Practice

**Kubernetes** 把 HugeTLB 暴露为节点资源：

- 节点需配置 `hugepages-2Mi`/`hugepages-1Gi`（通过 `/sys/kernel/mm/hugepages/` 或 kubelet `--feature-gates` 早期的 `HugePages`），kubelet 上报 `Capacity`/`Allocatable`；
- Pod `resources.limits`/`requests` 写 `hugepages-2Mi: 1Gi`（注意不是 `memory`），调度器据此选节点；容器内以空文件挂载 `hugetlbfs`（`emptyDir.medium: HugePages-2Mi`）或直接 `mmap(MAP_HUGETLB)`；
- 未设置 limit 的容器不能使用 hugepages（默认 0）；`memory` cgroup 的 hugetlb 用量会统计大页内存，**大页不会走常规 swap/reclaim**，节点预留过多会导致普通内存紧张。

**数据库经验**：

- PostgreSQL 用 `huge_pages = try|on` 在共享内存段上用 `MAP_HUGETLB`/`shmget(SHM_HUGETLB)`；`on` 时池不够会启动失败，`try` 会回退普通页并在日志里说明；
- Oracle/MySQL 大 buffer pool 使用 hugetlbfs 文件或 System V shm hugepages；启动前要按 `pgcount × 2M` 设好 `nr_hugepages`，并留一些给其他进程；
- 监控重点：`HugePages_Free - HugePages_Rsvd` 是**真正还能给新映射兑现的页**；`HugePages_Surp` 长期不为 0 说明 `nr_overcommit` 在兜底，性能可接受但要做好回收准备；`/proc/<pid>/smaps` 里带 `AnonHugePages`（THP）与 `ShmemPmdMapped` 的区别，不要把它当 HugeTLB。

## Troubleshooting

| 现象 | 原因 | 排查 |
| :-- | :-- | :-- |
| `mmap(MAP_HUGETLB)` 返回 `ENOMEM` | 池为空或对齐/长度不满足大页大小 | `grep Huge /proc/meminfo`；申请长度按 2 MiB 对齐 |
| 进程访问时 `SIGBUS` | 池空（预留失败/无预留 noreserve），或 COW 时拿不到新页 | `dmesg` 里 `PID killed due to inadequate hugepage pool`；`HugePages_Free-Rsvd` 是否为 0 |
| `nr_hugepages` 写不进去 | 请求值超过可用连续内存，或缩容时仍被 `resv_huge_pages` 占用 | 看写入返回值与 dmesg；先让应用 `munmap`/shmdt 释放预留 |
| 1 GiB 页申请失败 | 启动未预留/无 CMA/buddy 碎片 | 加 `hugepagesz=1G hugepages=N`；查 `/proc/cmdline` |
| K8s Pod Pending | 节点没有对应 size 的 hugepages 或已被其他 Pod 占用 | `kubectl describe node` 看 Capacity/Allocatable；`kubectl describe pod` 看 Event |
| 大页见涨不见降 | THP/PageCache 不是 HugeTLB；或 `resv_huge_pages` 被遗留 | `/proc/meminfo` 区分；检查应用是否泄漏 hugetlbfs fd |
| 容器内 OOM 但大页没释放 | HugeTLB 页不可回收，需释放或进程退出 | cgroup `memory.hugepages-*` 与进程 smaps |

## Links

- [内存管理总览](/docs/CS/OS/Linux/mm/README.md)
- [THP](/docs/CS/OS/Linux/mm/THP.md)
- [userfaultfd](/docs/CS/OS/Linux/mm/userfaultfd.md)
- [Compaction](/docs/CS/OS/Linux/mm/Compaction.md)
- [CMA](/docs/CS/OS/Linux/mm/CMA.md)
- [Page Migration](/docs/CS/OS/Linux/mm/Page_Migration.md)

## References

1. [Linux 7.2.7 mm/hugetlb.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/mm/hugetlb.c?h=v7.2.7)
2. [Linux 7.2.7 include/linux/hugetlb.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/hugetlb.h?h=v7.2.7)
3. [Linux 7.2.7 fs/hugetlbfs/inode.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/hugetlbfs/inode.c?h=v7.2.7)
4. [HugeTLB Documentation](https://docs.kernel.org/mm/hugetlbfs_reserv.html)
5. [HugeTLB Pages Documentation](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)
6. [HugeTLB Demotion](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html#hugepage-demotion)
