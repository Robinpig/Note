## Introduction

双指针算法是一种常用的算法技巧：用两个指针（数组下标、链表节点或迭代器变量）在序列上按特定方式移动，把原本需要枚举两个位置（$O(n^2)$）的问题压到 $O(n)$。它通常依赖序列的**单调性**、区间的**可增量维护**或链表上的**相对速度**。

按移动方式可分为三类：

- **同向双指针 / 滑动窗口**：两个指针同向移动、不相交，之间是当前窗口，常用于「满足条件的子串 / 子数组」。
- **相向双指针**：一个在头、一个在尾，向中间收缩，常用于有序数组的两数之和、去重、反转、回文判断。
- **快慢指针**：两个指针速度不同，常用于链表判环、找中间节点、找入环点、删除倒数第 $k$ 个节点。

## Opposite-Direction Pointers

在**有序数组**中找两个数之和为 target：`left=0, right=n-1`，若 `a[left]+a[right] == target` 命中；若和小于 target，说明 `left` 太小，`left++`；若和大于 target，说明 `right` 太大，`right--`。每步排除一行或一列，总时间 $O(n)$。

相向双指针的常见应用：

- **有序数组去重 / 移动零**：一个指针写、一个指针读，保持非目标元素顺序。
- **反转字符串 / 判断回文**：头尾交换，比较至相遇。
- **三数之和**：排序后枚举第一个数，剩下两数用相向双指针，时间 $O(n^2)$；注意跳过重复值。
- **合并两个有序数组**：若原地合并，从尾部开始放较大值，避免覆盖未处理元素。
- **盛最多水的容器**：左右边界围成面积，移动较矮的一侧才可能增大面积（因为宽度必然减小，高度受限于矮侧）。

## Sliding Window

滑动窗口是同向双指针的标准形态：两个指针 `left`、`right` 圈定区间 `[left, right)`，`right` 右移负责「扩张」，`left` 在满足条件时右移负责「收缩」。每一步两个指针各走一次，整体把 $O(n^2)$ 的区间枚举压到 $O(n)$——前提是**窗口内状态可增量更新**（进一个元素、出一个元素都是 $O(1)$），且**窗口伸缩具有单调性**。

### Window Types

- **定长窗口**：窗口大小固定为 $k$，每右移一格更新答案。如「每 $k$ 个元素的最大和」「找所有长度为 $k$ 的异位词」。
- **变长窗口**：窗口大小随条件变化。如「和大于等于 target 的最短子数组」——`right` 扩张到满足条件，再收缩 `left` 直到不满足，记录过程中每个合法窗口；再如「无重复字符的最长子串」。

### Template

```text
right = 0
for left in 0 .. n-1:
    while right < n and can_extend(window):
        window.add(a[right]); right += 1
    update_answer(window)          # 此时窗口为 [left, right)
    window.remove(a[left])         # left 即将右移，先退出左边界元素
```

**循环不变量**：每个 `left` 只对应一个 `right`，`right` 全程只增不减，因此总步数 $O(n)$。另一种常见写法是外层移动 `right`、内层 `while` 收缩 `left`，本质上相同：

```java
int left = 0, ans = 0;
for (int right = 0; right < n; right++) {
    add(a[right]);
    while (!valid()) { remove(a[left++]); }
    ans = Math.max(ans, right - left + 1);
}
```

### Typical Problems

- **长度最小的子数组（和 ≥ target）**：变长窗口，收缩到不满足前更新答案。
- **无重复字符的最长子串**：窗口内维护字符计数 / 最近位置，出现重复就收缩。
- **至多包含 $k$ 个不同字符的最长子串**：维护窗口内不同字符数。
- **字符串的排列 / 异位词判定**：定长窗口 + 字符频次差。
- **滑动窗口最大值**：窗口内最值需要**单调队列**维护，见 [MonotonicStack](/docs/CS/Algorithms/struct/MonotonicStack.md)。

### When Not to Use It

窗口法依赖两个性质：**单调性**（`right` 扩张后最优 `left` 只会右移）与**可增量维护**。若窗口内判定本身需要重新计算（如乘积子数组、含通配的复杂匹配），滑动窗口并不适用，此时应回到二分答案 + 可行性判定，见 [search](/docs/CS/Algorithms/search.md) 与 [DP](/docs/CS/Algorithms/DP/DP.md)。

## Floyd's Cycle Detection

对于链表找环路的问题，经典解法是**快慢指针（Floyd 判圈法）**。给定两个指针 `slow` 与 `fast`，起始都在链表头；每次 `fast` 走两步、`slow` 走一步：

- 若 `fast` 走到 `null`，说明没有环路；
- 若存在环路，则 `slow` 与 `fast` 必在环内相遇（快指针每轮比慢指针多走 1 步，相对距离在模环长意义下最终减到 0）。

**找入环点**：第一次相遇后，把 `fast` 重置到链表头，`slow` 留在相遇点，两者每次都只走一步；第二次相遇的节点即入环点。证明如下：设头到入环点距离为 $a$，入环点到相遇点距离为 $b$，环长为 $c$。相遇时 $2(a+b) = a + b + kc$，即 $a = kc - b = (k-1)c + (c-b)$；从头走 $a$ 步与从相遇点走 $c-b$ 步同到入环点，因此第二次相遇为入环点。

**其他快慢指针应用**：找链表中点（快慢各走 1/2 步）、判断回文链表（找中点 + 反转后半）、删除倒数第 $k$ 个节点（快指针先走 $k$ 步）、寻找重复数（数组下标当链表指针，Floyd 判圈）。

## Links

- [Array](/docs/CS/Algorithms/struct/array.md)
- [Linked List](/docs/CS/Algorithms/struct/linked-list.md)
- [Monotonic Stack](/docs/CS/Algorithms/struct/MonotonicStack.md)
- [Search](/docs/CS/Algorithms/search.md)
- [Binary Tree](/docs/CS/Algorithms/paradigm/Recursion.md)

## References

1. [双指针 - OI Wiki](https://oi-wiki.org/misc/two-pointer/)
2. [Slow and Fast Pointers (Floyd's Cycle Detection) - CP-Algorithms](https://cp-algorithms.com/others/tortoise_and_hare.html)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 10 (linked list).