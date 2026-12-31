## Introduction

Aho–Corasick（AC）自动机是 **多模式字符串匹配** 的标准算法：给定一组模式串 $P_1, \dots, P_k$ 和一个文本 $T$，在 $O(\sum |P_i| + |T| + \text{匹配数})$ 时间内找出所有模式串在 $T$ 中的出现位置。它把 [KMP](/docs/CS/Algorithms/string/KMP.md) 的「失配回退」思想推广到 Trie 上：Trie 负责共享模式前缀，失配指针（failure link，也称 suffix link）负责在当前节点无法继续时跳到「最长的、同时是当前串后缀的模式前缀」。

AC 自动机广泛用于敏感词过滤、入侵检测（如 Snort 规则匹配）、词典分词、病毒特征扫描与日志关键词统计。总览见 [string-search](/docs/CS/Algorithms/string/string-search.md)。

## Trie Construction

先把所有模式串插入一棵 [Trie](/docs/CS/Algorithms/tree/Trie.md)：

- 每个节点代表一个前缀；
- 节点维护 `next[c]` 转移（字符集大时用哈希表，小写字母可用定长数组 / 双数组）；
- 模式串结束的节点标记 `out`（可记录模式串编号；若多个模式相同或存在后缀关系，需维护输出链）。

## Failure Links

对每个节点 $u$，定义 `fail[u]` 为：从根到 $u$ 所代表的字符串中，最长真后缀且该后缀也是某个模式前缀（即 Trie 中存在的节点）对应的节点。根节点的 `fail` 指向根（或虚拟根）。

构造按 **BFS** 从根向下逐层进行：

- 根的直接孩子：`fail = root`；
- 对节点 $u$ 的每个字符转移 $c$ 到孩子 $v$：
  - 若 `u == root`，`fail[v] = root`；
  - 否则令 $f = \text{fail}[u]$，沿 fail 链找第一个存在字符 $c$ 转移的节点 $p$，`fail[v] = next[p][c]`；若一直找不到，则指向根。
- 为加速匹配，可把不存在的转移补成「沿 fail 链跳转后的转移」（完整自动机），使每个字符匹配都是 $O(1)$ 转移。

```java
void build() {
    Queue<Integer> q = new ArrayDeque<>();
    for (int c = 0; c < SIGMA; c++) {
        int v = next[0][c];
        if (v != 0) { fail[v] = 0; q.add(v); }
    }
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int c = 0; c < SIGMA; c++) {
            int v = next[u][c];
            if (v != 0) {
                fail[v] = next[fail[u]][c];
                q.add(v);
            } else {
                next[u][c] = next[fail[u]][c];   // 补全自动机转移
            }
        }
    }
}
```

**输出链**：若某节点的 `fail` 指向另一个模式结尾，匹配到该节点时也要报告那个后缀模式。可在 BFS 中维护 `outLink[u]` 指向最近的「输出节点」，或直接把 `fail` 的输出合并到 `u`（注意多个模式共享时保留全部编号）。构建复杂度 $O(\sum |P_i| \cdot |\Sigma|)$（定长数组补全时），稀疏字符集可用哈希 / 邻接表做到 $O(\sum |P_i| \log |\Sigma|)$。

## Matching

从根开始顺序读入文本字符 $c$：沿当前节点的转移走（完整自动机直接 `u = next[u][c]`）；每到一个节点，若它是模式结尾或沿 `outLink` 有输出，就报告所有匹配模式及结束位置。

```java
void match(String text) {
    int u = 0;
    for (int i = 0; i < text.length(); i++) {
        u = next[u][text.charAt(i) - 'a'];
        for (int v = u; v != 0; v = fail[v]) {
            if (isEnd[v]) report(v, i);       // 可沿 outLink 优化，避免遍历 fail 链
        }
    }
}
```

- 每个文本字符的转移 $O(1)$（完整自动机）；
- 报告输出采用 `outLink` 可做到 $O(\text{匹配数})$，不因遍历 fail 链而退化；
- 总时间 $O(\sum |P_i| \cdot |\Sigma| + |T| + \text{匹配数})$，空间 $O(\sum |P_i| \cdot |\Sigma|)$（稀疏实现更省）。

## Applications

- **敏感词 / 多关键词过滤**：一次扫描文本即可同时检测全部词库，避免对每个词单独跑 KMP（$O(k|T|)$）。工程中常用 DFA 化 / 双数组 Trie + AC 降低内存。
- **入侵检测与安全扫描**：Snort、Suricata 用多模式匹配引擎匹配海量攻击特征；ClamAV 等病毒扫描器也使用 AC 变体。
- **生物信息学**：多序列模式匹配、引物 / 限制性酶切位点查找。
- **词典与分词**：与词典配合找所有词前缀，再结合最长匹配 / 动态规划分词。
- **日志与流式过滤**：多关键字告警、审计规则匹配；可与 [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md) 组合先做快速排除。

## Related Structures

- [KMP](/docs/CS/Algorithms/string/KMP.md)：单模式匹配，AC 在只有一个模式时退化为 KMP 的自动机形式。
- [Trie](/docs/CS/Algorithms/tree/Trie.md)：AC 的骨架，增加 fail 指针后获得线性扫描能力。
- [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md) / [Suffix_Tree](/docs/CS/Algorithms/tree/Suffix_Tree.md)：面向单文本的后缀索引，适合「固定文本、多次查询不同模式」；AC 适合「固定多模式、扫描大量文本」。
- **后缀自动机**：另一种多模式 / 子串枚举结构，状态数与文本长度线性，适合统计子串出现次数与最长公共子串。

## Links

- [string-search](/docs/CS/Algorithms/string/string-search.md)
- [KMP](/docs/CS/Algorithms/string/KMP.md)
- [Trie](/docs/CS/Algorithms/tree/Trie.md)
- [Suffix-Array](/docs/CS/Algorithms/string/Suffix-Array.md)
- [string](/docs/CS/Algorithms/string/string.md)

## References

1. Aho, A. V. & Corasick, M. J. *Efficient String Matching: An Aid to Bibliographic Search*, CACM 1975.
2. [Aho–Corasick - OI Wiki](https://oi-wiki.org/string/ac-automaton/)
3. Cormen, T. H. et al. *Introduction to Algorithms* (3rd ed.), Ch. 32 的有限自动机匹配.