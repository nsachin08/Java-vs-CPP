# 🚀 Data Structures & Algorithms — Java vs C++ Interview Revision Guide

> A complete side-by-side reference for **Java** and **C++** covering every major data structure and algorithm topic you need for coding interviews.

---

## 📂 Table of Contents

### Data Structures
| # | Topic | Link |
|---|-------|------|
| 01 | **Arrays** | [Go →](./01-Arrays/README.md) |
| 02 | **Strings** | [Go →](./02-Strings/README.md) |
| 03 | **Linked Lists** | [Go →](./03-Linked-Lists/README.md) |
| 04 | **Stacks** | [Go →](./04-Stacks/README.md) |
| 05 | **Queues** | [Go →](./05-Queues/README.md) |
| 06 | **HashMaps / Hash Tables** | [Go →](./06-HashMaps/README.md) |
| 07 | **Trees & Binary Search Trees** | [Go →](./07-Trees-BST/README.md) |
| 08 | **Heaps & Priority Queues** | [Go →](./08-Heaps-PriorityQueue/README.md) |
| 09 | **Graphs** | [Go →](./09-Graphs/README.md) |
| 10 | **Tries** | [Go →](./10-Tries/README.md) |

### Algorithms
| # | Topic | Link |
|---|-------|------|
| 11 | **Sorting Algorithms** | [Go →](./11-Sorting-Algorithms/README.md) |
| 12 | **Binary Search** | [Go →](./12-Binary-Search/README.md) |
| 13 | **Recursion & Backtracking** | [Go →](./13-Recursion-Backtracking/README.md) |
| 14 | **Dynamic Programming** | [Go →](./14-Dynamic-Programming/README.md) |
| 15 | **Graph Algorithms (BFS, DFS, Dijkstra…)** | [Go →](./15-Graph-Algorithms/README.md) |
| 16 | **Two Pointers & Sliding Window** | [Go →](./16-Two-Pointers-Sliding-Window/README.md) |
| 17 | **Greedy Algorithms** | [Go →](./17-Greedy-Algorithms/README.md) |

### Bonus — Interview Essentials
| # | Topic | Link |
|---|-------|------|
| 18 | **Bit Manipulation** | [Go →](./18-Bit-Manipulation/README.md) |
| 19 | **Math & Number Theory** | [Go →](./19-Math-Number-Theory/README.md) |
| 20 | **STL / Collections Cheat Sheet** | [Go →](./20-STL-Collections-CheatSheet/README.md) |
| 21 | **Advanced Data Structures** (Segment Tree, BIT, Union-Find, Monotonic Stack, LRU/LFU Cache) | [Go →](./21-Advanced-Data-Structures/README.md) |
| 22 | **Interview Patterns & Strategy Guide** (14 patterns, Top 50 LeetCode, Study Plan) | [Go →](./22-Patterns-Strategy-Guide/README.md) |

---

## 🎯 How to Use This Guide

1. **Quick Revision** — Each README has a comparison table at the top for a 2-minute skim.
2. **Code Side-by-Side** — Every operation shows Java and C++ code next to each other.
3. **Complexity Cheat Sheet** — Time & space complexity listed for every operation.
4. **Interview Tips** — Common interview questions and gotchas at the end of each file.
5. **Practice** — Try implementing each data structure from scratch in both languages.

---

## ⏱️ Complexity Cheat Sheet (Overview)

| Data Structure | Access | Search | Insert | Delete |
|----------------|--------|--------|--------|--------|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Stack | O(n) | O(n) | O(1) | O(1) |
| Queue | O(n) | O(n) | O(1) | O(1) |
| Hash Table | — | O(1) avg | O(1) avg | O(1) avg |
| BST (balanced) | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap | — | O(n) | O(log n) | O(log n) |
| Trie | — | O(m) | O(m) | O(m) |
| Graph (adj list)| — | O(V+E) | O(1) | O(E) |

> *m = length of key/word, V = vertices, E = edges*

---

## 🔑 Key Differences: Java vs C++

| Feature | Java | C++ |
|---------|------|-----|
| Memory Mgmt | Garbage Collected | Manual (`new`/`delete`) or Smart Pointers |
| Generics/Templates | Type-erased Generics | Full Templates (compile-time) |
| STL / Collections | `java.util.*` | `<vector>`, `<map>`, `<set>`, etc. |
| Pass by | Value (primitives), Reference (objects) | Value, Reference (`&`), Pointer (`*`) |
| Null | `null` | `nullptr` |
| Array bounds | Runtime check (`ArrayIndexOutOfBoundsException`) | No bounds check (undefined behavior) |

---

**Happy Coding & Good Luck with Interviews!** 🎉
