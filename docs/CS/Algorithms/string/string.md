## Introduction

字符串，就是由字符连接而成的序列
常见的字符串问题包括字符串匹配问题、子串相关问题、前缀/后缀相关问题、回文串相关问题、子序列相关问题等



## Basic Concepts
一个 **字符串** S 是将 n 个字符顺次排列形成的序列，n 称为 S 的长度，表示为 |S|

- 如果字符串下标从 1 开始计算，S 的第 i 个字符表示为 S[i]
- 如果字符串下标从 0 开始计算，S 的第 i 个字符表示为 S[i - 1]

字符串 S 的 **子串** 𝑆[𝑖..𝑗]，𝑖 ≤𝑗![S[i..j]，i≤j]，表示 S 串中从 i 到 𝑗![j] 这一段，也就是顺次排列 $S[i],S[i+1],\ldots,S[j]$ 形成的字符串。
有时也会用 𝑆[𝑖..𝑗]![S[i..j]]，𝑖 >𝑗![i>j] 来表示空串



字符串 S 的 **子序列** 是从 S 中将若干元素提取出来并不改变相对位置形成的序列，即 $S[p_1],S[p_2],\ldots,S[p_k]$，1 ≤𝑝1 <𝑝2 <⋯ <𝑝𝑘 ≤|𝑆|



### Storage
- 使用 `char` 数组存储，用空字符 `\0` 表示字符串的结尾（C 风格字符串）。
- 使用 C++ 标准库提供的 [`string` 类](https://oi-wiki.org/lang/csl/string/)。
- 字符串常量可以用字符串字面量（用双引号括起来的字符串）表示

字符串在底层实现基本都是使用数组进行存储的 在很多场景下都需要使用数组的特性 将其看作一个字符数组
利用数组的索引进行快速读取元素

## String Matching
字符串匹配问题又称模式匹配（pattern matching）
该问题可以概括为「给定字符串 S 和 T，在主串 S 中寻找子串 T」。字符 T 称为模式串 (pattern)



类型

- 单串匹配：给定一个模式串和一个待匹配串，找出前者在后者中的所有位置。
- 多串匹配：给定多个模式串和一个待匹配串，找出这些模式串在后者中的所有位置。
  - 出现多个待匹配串时，将它们直接连起来便可作为一个待匹配串处理。
  - 可以直接当做单串匹配，但是效率不够高。
- 其他类型：例如匹配一个串的任意后缀，匹配多个串的任意后缀……



## Hash
我们定义一个把字符串映射到整数的函数 f，这个 f 称为是 Hash 函数。
我们希望这个函数 f 可以方便地帮我们判断两个字符串是否相等

哈希函数需要实现下面两条：

1. 在 Hash 函数值不一样的时候，两个字符串一定不一样；
2. 在 Hash 函数值一样的时候，两个字符串不一定一样（但有大概率一样，且我们当然希望它们总是一样的）。

我们将 Hash 函数值一样但原字符串不一样的现象称为哈希碰撞



**汉明距离** 是两个等长字符串之间的距离，它表示两个长度相同的字符串对应位字符不同的数量。

我们可以简单的认为对两个串进行异或运算，结果为 1 的数量就是两个串的汉明距离





## Trie
字典树，英文名 trie。顾名思义，就是一个像字典一样的树

字典树最基础的应用——查找一个字符串是否在「字典」中出现过





## Palindrome

**回文串** 是正着写和倒着写相同的字符串，即满足 $\forall 1\le i\le|s|,\ s[i]=s[|s|+1-i]$ 的字符串。回文问题通常利用对称性：从中心向两侧扩展、或利用已匹配回文的前后缀信息加速。常见统计对象包括最长回文子串、回文子串总数、不同回文串个数、最少回文划分数等。

## Palindromic Tree

**回文树**（Eertree，Palindromic Tree，又称回文自动机）存储一个字符串中的全部**不同回文子串**：每个节点对应一个回文串，节点维护长度、最长回文真后缀链接（`link`）与两端加字符的转移；每次在字符串末尾添加一个字符，至多新增一个回文节点，因此总节点数不超过 $n+2$。借助出现次数累加与 `link` 链，可求不同回文串个数、每个回文串出现次数、最长回文子串，以及配合 DP 做回文划分。构造、代码与复杂度分析见 [Eertree](/docs/CS/Algorithms/string/Eertree.md)。

## Manacher Algorithm

**Manacher 算法**在 $O(n)$ 时间内求出每个中心的最长回文半径，从而得到最长回文子串与所有回文子串统计。核心是维护当前最右回文边界 `[l, r]` 与中心 `c`：

- 对位置 $i$，若 $i \le r$，利用回文的对称性，令 $p[i] = \min(p[2c-i], r-i)$ 作为初始半径，避免重复比较；
- 再从 $p[i]$ 处向两侧扩展，更新 `[l, r]` 与中心 `c`；
- 为避免奇偶长度分类，可在字符间插入不在字母表中的分隔符（如 `#`），把偶回文统一成奇回文处理。

```java
// 变换后字符串 t（首尾及字符间插入 '#'），p[i] 为以 i 为中心的回文半径
int[] manacher(String s) {
    StringBuilder sb = new StringBuilder("#");
    for (char ch : s.toCharArray()) sb.append(ch).append('#');
    String t = sb.toString();
    int n = t.length(), c = 0, r = 0;
    int[] p = new int[n];
    for (int i = 0; i < n; i++) {
        if (i <= r) p[i] = Math.min(p[2 * c - i], r - i);
        while (i - p[i] - 1 >= 0 && i + p[i] + 1 < n
                && t.charAt(i - p[i] - 1) == t.charAt(i + p[i] + 1)) {
            p[i]++;
        }
        if (i + p[i] > r) { c = i; r = i + p[i]; }
    }
    return p;
}
```

- 时间 $O(n)$，空间 $O(n)$；每个字符最多被扩展成功一次，均摊线性。
- 答案：`max(p[i])` 为变换后最长回文半径，原串最长回文长度为 `max(p[i]) - 1`（或按分隔符换算）；若要输出起点，中心 `i` 对应原串位置 `(i - p[i]) / 2`。
- Manacher 擅长「以中心统计回文」，不擅长按回文**种类**去重与聚合出现次数（那正是 [Eertree](/docs/CS/Algorithms/string/Eertree.md) 的强项）。

## Full-Text Indexing

当需要对一个固定文本反复查询大量模式时，可建立全文索引：后缀数组、后缀树、后缀自动机与 FM-index 等。FM-index 基于 BWT 与 LF 映射，在压缩空间内支持后向搜索与出现位置定位，适合基因组比对等场景，见 [FM-Index](/docs/CS/Algorithms/string/FM-Index.md)。






## Links

- [复杂度分析](/docs/CS/Algorithms/Algorithms.md?id=algorithm-analysis)
- [String Search](/docs/CS/Algorithms/string/string-search.md)
- [Trie](/docs/CS/Algorithms/tree/Trie.md)
- [Suffix Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)
- [Hash](/docs/CS/Algorithms/struct/hash.md)

## References

1. [字符串基础 - OI Wiki](https://oi-wiki.org/string/basic/)
2. [回文树 - OI Wiki](https://oi-wiki.org/string/pam/)
3. [Manacher Algorithm - CP-Algorithms](https://cp-algorithms.com/string/manacher.html)
