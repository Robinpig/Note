## Introduction

树（tree）是一类非线性数据结构：每个节点指向若干子节点，除根节点外每个节点恰有一个父节点，且不存在环。它用图形方式表达层次关系，是文件系统、DOM、语法分析、数据库索引与网络路由等场景的抽象基础。

![A Tree](../img/Tree.png)

- **根（root）**：没有父节点的唯一节点（图中 A）。
- **边（edge）**：父节点指向子节点的链接。
- **叶子（leaf）**：没有子节点的节点（图中 E、J、K、H、I）。
- **兄弟（sibling）**：同一父节点下的子节点（B、C、D 互为兄弟）。
- **祖先 / 后代（ancestor / descendant）**：从根到某节点的路径上出现的节点是其祖先，该节点是其后代。
- **深度（depth）**：从根到节点的边数，根深度为 0（G 的深度为 2）。
- **高度（height）**：从节点到最深叶子的边数，叶子高度为 0；树的高度是根节点的高度。
- **层（level）**：相同深度的所有节点组成一层，根为第 0 层。
- **子树大小（size）**：以某节点为根的子树节点数（含自身），C 的子树大小为 3。

![Skew Tree](../img/Skew-Tree.png)

> [!NOTE]
>
> 树中从根到每个节点的路径唯一。深度与高度对单个节点可能不同，但对整棵树而言，树深等于树高。

**斜树（skew tree）**：除叶子外每个节点都只有一个子节点。全是左孩子称为左斜树，全是右孩子称为右斜树。斜树是搜索树退化的最坏形态，操作退化为 $O(n)$，这也是平衡树要解决的问题。

## Tree Representations

树有多种存储方式，选择取决于是否需要按顺序访问孩子、是否需要快速查找父节点、以及节点度数是否固定：

- **父指针表示**：每个节点存父节点下标，适合并查集、自底向上遍历；不用存孩子列表。
- **孩子链表**：每个节点存首个孩子，并让孩子们以单链表相连（first-child / next-sibling），空间 $O(n)$，适合任意度数的通用树。
- **孩子数组 / 邻接表**：每个节点维护孩子列表，适合需要随机访问孩子的场景。
- **一维数组（堆式）**：对完全二叉树，下标 $i$ 的左右孩子为 $2i+1, 2i+2$，父节点为 $\lfloor(i-1)/2\rfloor$，无需指针，缓存友好。

典型的孩子兄弟表示法声明：

```c
typedef struct tree_node *tree_ptr;

struct tree_node {
    element_type element;
    tree_ptr first_child;
    tree_ptr next_sibling;
};
```

孩子兄弟表示法可以把任意树转成二叉树：左指针指向第一个孩子，右指针指向下一个兄弟。这一转换在树与二叉树算法之间架起桥梁。

## Tree Traversals

树的遍历分为**深度优先（DFS）**与**广度优先（BFS）**两大类，两者时间均为 $O(n)$，但访问顺序和适用场景不同：DFS 用栈（递归调用栈）保存路径，适合求高度、路径、子树聚合与回溯；BFS 用队列按层扩展，适合最短步数、层序输出与分层统计。

- **前序遍历（preorder）**：先访问当前节点，再访问子树。
- **后序遍历（postorder）**：先访问所有子树，再访问当前节点；常用于释放内存、计算子树大小 / 高度。
- **中序遍历（inorder）**：对二叉树先左、再根、再右；对二叉搜索树得到有序序列。
- **层序遍历（level order）**：从根开始自上而下、每层从左到右，用队列实现。

### Level Order Traversal

层序遍历使用队列：根节点入队；每次出队一个节点并访问，再把其非空孩子依次入队。由于队列的 FIFO 性质，同一层节点会在下一层节点之前全部被访问。

```java
List<Integer> levelOrder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.add(root);
    while (!queue.isEmpty()) {
        TreeNode node = queue.poll();
        res.add(node.val);
        if (node.left != null) queue.add(node.left);
        if (node.right != null) queue.add(node.right);
    }
    return res;
}
```

若需要**分层存储**（每层一个列表），在每轮开始时记录当前队列长度 `len`，只处理 `len` 个节点，这一轮新入队的节点属于下一层。若需要**之字形遍历**，用层号奇偶决定本轮结果是从左到右还是从右到左：

```java
List<List<Integer>> levelOrderByLayer(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.add(root);
    for (int level = 0; !queue.isEmpty(); level++) {
        int len = queue.size();
        List<Integer> layer = new ArrayList<>(len);
        for (int i = 0; i < len; i++) {
            TreeNode node = queue.poll();
            if ((level & 1) == 0) layer.add(node.val);
            else layer.add(0, node.val);        // 奇数层头插，实现从右到左
            if (node.left != null) queue.add(node.left);
            if (node.right != null) queue.add(node.right);
        }
        res.add(layer);
    }
    return res;
}
```

## Binary Trees

**二叉树（binary tree）** 的每个节点至多有左、右两个孩子（0、1 或 2 个），空树也合法。它由根和两棵互不相交的左右子树递归定义。

- **严格二叉树（strict / proper binary tree）**：每个节点要么有 2 个孩子，要么没有孩子；不存在只有 1 个孩子的节点。
- **满二叉树（full / perfect binary tree）**：每个非叶节点都有 2 个孩子，且所有叶子在同一层；节点数为 $2^{h+1}-1$。
- **完全二叉树（complete binary tree）**：除最后一层外每层都填满，最后一层的节点从左到右连续排列；适合用一维数组紧凑存储（堆即完全二叉树）。

**应用**：表达式树（编译器）、Huffman 编码树（压缩）、二叉搜索树（查找）、堆 / 优先队列（调度与 Top-K）、决策树与线段树等。

**基本操作**：插入、删除、查找、遍历；**辅助操作**：求大小、高度、逐层求和、最近公共祖先（LCA）、判断平衡等，详见 [Binary-Tree](/docs/CS/Algorithms/tree/Binary-Tree.md)。

二叉树节点只需 `element` 与 `left`、`right` 两个指针：

```c
typedef struct tree_node *tree_ptr;
struct tree_node {
    element_type element;
    tree_ptr left;
    tree_ptr right;
};
typedef tree_ptr TREE;
```

### Binary Tree Traversals

对二叉树，访问根记为 D，遍历左子树记为 L，遍历右子树记为 R。按 D 出现的位置分为三种基本遍历：

1. **前序（DLR）**：先根，再左，再右。
2. **中序（LDR）**：先左，再根，再右。
3. **后序（LRD）**：先左，再右，再根。

此外还有**层序遍历**（BFS）。递归实现前中后序只需调整三行语句的顺序；非递归实现用显式栈模拟递归，前序可借助「根-右-左」入栈再逆序输出，中序沿左链压栈，后序可用双栈或记录上次访问节点。层序遍历使用队列，见上文。

## Binary Search Trees (BSTs)

**二叉搜索树（BST）** 对每个节点 $X$，要求左子树所有键小于 $X$ 的键，右子树所有键大于 $X$ 的键（可扩展到「不大于 / 不小于」以支持重复键）。由此中序遍历得到递增序列。

![Binary Search Tree](../img/Binary-Search-Tree.png)

- 查找、插入、删除的平均时间为 $O(\log n)$（假设输入随机、树形均衡）。
- BST 的所有节点深度之和称为**内部路径长（internal path length）**。
- 若输入已有序，连续插入会形成右 / 左斜树，单次操作退化为 $O(n)$，连续 $n$ 次插入为 $O(n^2)$。解决办法是增加**平衡条件**：限制任意节点左右子树高度差或引入旋转调整。
- 删除分三种情况：叶子直接删；只有一个孩子用孩子替代；有两个孩子用中序后继（右子树最小节点）或前驱替代，再删除替代节点。

## Balanced Search Trees

### AVL Trees

AVL 树是最早的自平衡二叉搜索树：任意节点左右子树高度差（平衡因子）至多为 1，空树高度定义为 -1。高度限制保证树高为 $O(\log n)$，从而查找、插入、删除最坏都为 $O(\log n)$。

![AVL Tree](../img/AVL-Tree.png)

插入 / 删除破坏平衡时，从失衡节点到根依次调整，每次通过**单旋转**（LL、RR）或**双旋转**（LR、RL）恢复平衡，旋转次数至多为 $O(1)$ 次（删除可能需要沿路径多次旋转，但总时间仍为 $O(\log n)$）。AVL 树平衡严格、查找快，但插入删除的旋转维护成本高于红黑树；详见 [Red-Black-Tree](/docs/CS/Algorithms/tree/Red-Black-Tree.md) 的对比。

### Splay Trees

伸展树（splay tree）不维护高度或平衡信息，而是在每次访问节点后，通过一系列旋转把该节点**伸展到根**。它不保证单次操作 $O(\log n)$（最坏可达 $O(n)$），但保证任意连续 $m$ 次操作的总最坏时间为 $O(m\log n)$，即**均摊**每次 $O(\log n)$。

核心操作：`zig`（父节点为根时单旋转）、`zig-zig`（同向双旋转）、`zig-zag`（异向双旋转）。伸展树具有动态局部性（访问过的节点更靠近根），适合访问模式有热点的场景；缺点是单次延迟不可控，且不维护平衡信息但需要父指针。

## B-Trees

当数据存放在磁盘上，二叉搜索树的低扇出（每个节点最多 2 个孩子）会导致树高为 $O(\log_2 N)$，每次查找需要 $O(\log_2 N)$ 次磁盘寻道（一次寻道远慢于一次内存比较）。B 树面向磁盘设计，核心性质是**高扇出、低高度**：

- 每个节点可存储多个有序键与多个孩子（扇出为 $M$），树高降为 $O(\log_M N)$；
- 节点大小通常与磁盘页 / 文件系统块对齐，一次 I/O 读入整个节点，充分利用局部性；
- 节点分裂与合并维持平衡：插入溢出时分裂，删除下溢时向兄弟借键或合并。

2-3 树、2-3-4 树是 B 树与 B+ 树的特例；B+ 树把数据全部放在叶子并用链表相连，是数据库索引与文件系统目录的标准结构。B 树的详细规则、分裂合并与 B+ 树差异见 [B-tree](/docs/CS/Algorithms/tree/B-tree.md)，变体见 [B_Link_Tree](/docs/CS/Algorithms/tree/B_Link_Tree.md)。

![Binary tree, 2-3-Tree, and B-Tree nodes side by side](../img/B-Tree.png)

## LSM-Trees

LSM 树（Log-Structured Merge Tree）把随机写先写入内存的有序表（MemTable）与顺序日志（WAL），再批量刷成不可变的磁盘有序文件（SSTable），后台按 LSM 策略合并，把随机磁盘写转化为顺序写，适合写密集型存储引擎（LevelDB、RocksDB、Cassandra 等）。详见 [LSM-Tree](/docs/CS/Algorithms/tree/LSM.md)。

## Reading Map

- **二叉树基础与遍历**：[Binary-Tree](/docs/CS/Algorithms/tree/Binary-Tree.md)
- **平衡二叉搜索树**：[Red-Black-Tree](/docs/CS/Algorithms/tree/Red-Black-Tree.md)
- **磁盘索引树**：[B-tree](/docs/CS/Algorithms/tree/B-tree.md)、[B_Link_Tree](/docs/CS/Algorithms/tree/B_Link_Tree.md)
- **前缀树与压缩**：[Trie](/docs/CS/Algorithms/tree/Trie.md)、[Radix](/docs/CS/Algorithms/tree/Radix.md)
- **字符串与编码专用树**：[Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)、[Huffman-Tree](/docs/CS/Algorithms/tree/Huffman-Tree.md)
- **区间查询**：[Segment-Tree](/docs/CS/Algorithms/tree/Segment-Tree.md)
- **集合合并**：[Disjoint_Set](/docs/CS/Algorithms/tree/Disjoint_Set.md)
- **写优化存储**：[LSM](/docs/CS/Algorithms/tree/LSM.md)

## Summary

树贯穿操作系统（目录树、进程树）、编译器（语法树、表达式树）、数据库（B+ 树、LSM 树）与网络（路由前缀树）。普通二叉搜索树的性能依赖输入分布，平衡树通过 AVL / 红黑 / 伸展等机制把最坏或均摊代价控制在 $O(\log n)$；磁盘场景用 B 树提高扇出、降低 I/O 次数；按顺序插入搜索树再中序遍历，也是一个最坏 $O(n\log n)$ 的排序方法。

## Links

- [数据结构](/docs/CS/Algorithms/Algorithms.md?id=data-structures)
- [Binary Tree](/docs/CS/Algorithms/tree/Binary-Tree.md)
- [Red-Black Tree](/docs/CS/Algorithms/tree/Red-Black-Tree.md)
- [B-tree](/docs/CS/Algorithms/tree/B-tree.md)
- [Trie](/docs/CS/Algorithms/tree/Trie.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

1. [树的基本概念 - OI Wiki](https://oi-wiki.org/graph/tree-basic/)
2. [AVL 树 - OI Wiki](https://oi-wiki.org/ds/avl/)
3. [Splay 树 - OI Wiki](https://oi-wiki.org/ds/splay/)
4. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 10, 12, 13, 18.