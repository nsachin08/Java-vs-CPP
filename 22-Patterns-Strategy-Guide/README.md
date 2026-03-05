# 22. Interview Patterns & Problem-Solving Strategy Guide 🎯

[⬅ Back to Main](../README.md)

---

## How to Approach ANY Coding Interview Problem

### Step 1: Understand (2-3 min)
- Read the problem **twice**
- Clarify edge cases: empty input, single element, negatives, duplicates, overflow
- Ask: "What is the input size?" → determines acceptable time complexity

### Step 2: Examples (1-2 min)
- Work through 1-2 examples by hand
- Include an edge case example

### Step 3: Pattern Match (1-2 min)
- **Which pattern does this problem fit?** (see table below)
- State your approach before coding

### Step 4: Code (10-15 min)
- Write clean, readable code
- Use meaningful variable names
- Talk through your thought process

### Step 5: Test (2-3 min)
- Trace through your code with an example
- Check edge cases mentally
- Discuss time & space complexity

---

## 🔥 The 14 Most Common Coding Patterns

### Pattern 1: Two Pointers
**When:** Sorted array, pair/triplet sums, palindrome, remove duplicates  
**Template:**
```
left = 0, right = n-1
while left < right:
    if condition → move left++
    else → move right--
```
**Key problems:** Two Sum II, 3Sum, Container With Most Water, Trapping Rain Water

---

### Pattern 2: Sliding Window
**When:** Subarray/substring problems with constraint (max sum, min length, at most K distinct)  
**Template:**
```
left = 0
for right in range(n):
    expand window (add arr[right])
    while window invalid:
        shrink window (remove arr[left], left++)
    update answer
```
**Key problems:** Max Subarray Sum of Size K, Longest Substring Without Repeating, Minimum Window Substring

---

### Pattern 3: Fast & Slow Pointers
**When:** Cycle detection, finding middle, happy number  
**Template:**
```
slow = head, fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
```
**Key problems:** Linked List Cycle, Find Middle, Find Cycle Start

---

### Pattern 4: Merge Intervals
**When:** Overlapping intervals, scheduling  
**Template:**
```
sort by start time
for each interval:
    if overlaps with previous → merge
    else → add new interval
```
**Key problems:** Merge Intervals, Insert Interval, Meeting Rooms I/II

---

### Pattern 5: Binary Search
**When:** Sorted data, monotonic function, search space reduction  
**Template:**
```
lo, hi = min, max
while lo <= hi:          (or lo < hi)
    mid = lo + (hi-lo)/2
    if condition → hi = mid - 1 (or hi = mid)
    else → lo = mid + 1
```
**Key problems:** Search in Rotated Array, Find Peak, Koko Eating Bananas, Capacity to Ship

---

### Pattern 6: BFS
**When:** Shortest path (unweighted), level-order, minimum steps  
**Template:**
```
queue = [start]
visited = {start}
level = 0
while queue:
    for each node in current level:
        if target → return level
        add unvisited neighbors
    level++
```
**Key problems:** Number of Islands, Word Ladder, Rotten Oranges, Shortest Path in Binary Matrix

---

### Pattern 7: DFS
**When:** Path finding, connected components, permutations, all paths  
**Template:**
```
def dfs(node):
    if base case → return
    mark visited
    for each neighbor:
        if not visited: dfs(neighbor)
```
**Key problems:** Number of Islands, Clone Graph, Path Sum, Course Schedule

---

### Pattern 8: Backtracking
**When:** "Generate all", "find all combinations", constraint satisfaction  
**Template:**
```
def backtrack(choices, current, result):
    if goal reached → add to result
    for each choice:
        if valid:
            make choice
            backtrack(remaining, current + choice, result)
            undo choice  ← KEY STEP
```
**Key problems:** Subsets, Permutations, Combination Sum, N-Queens, Sudoku Solver

---

### Pattern 9: Dynamic Programming
**When:** Optimal value (min/max), count ways, overlapping subproblems  
**Identify DP if:** "minimum cost", "maximum profit", "number of ways", "is it possible"

**Steps:**
1. Define state: `dp[i]` = what does it represent?
2. Transition: `dp[i] = f(dp[i-1], dp[i-2], ...)`
3. Base case: `dp[0] = ?`
4. Order: fill left→right, top→bottom
5. Optimize space if possible

**Key problems:** Climbing Stairs, House Robber, Coin Change, LCS, Knapsack, Edit Distance

---

### Pattern 10: Monotonic Stack
**When:** Next/Previous Greater/Smaller Element  
**Template:**
```
stack = []
for i in range(n):
    while stack and arr[stack[-1]] < arr[i]:
        popped = stack.pop()
        result[popped] = arr[i]
    stack.push(i)
```
**Key problems:** Next Greater Element, Daily Temperatures, Largest Rectangle in Histogram

---

### Pattern 11: Top K Elements (Heap)
**When:** Kth largest/smallest, K most frequent, K closest  
**Template:**
- For **K largest** → use **min heap** of size K
- For **K smallest** → use **max heap** of size K

**Key problems:** Kth Largest Element, Top K Frequent Elements, K Closest Points, Merge K Sorted Lists

---

### Pattern 12: Union-Find
**When:** Group/cluster items, connected components, cycle detection in undirected graph  
**Key problems:** Number of Connected Components, Redundant Connection, Accounts Merge

---

### Pattern 13: Trie (Prefix Tree)
**When:** Prefix matching, autocomplete, word search in matrix  
**Key problems:** Implement Trie, Word Search II, Add and Search Word

---

### Pattern 14: Graph Algorithms
**When:** Shortest path, topological ordering, MST  

| Need | Algorithm | Time |
|------|-----------|------|
| Shortest (unweighted) | BFS | O(V+E) |
| Shortest (weighted, no neg) | Dijkstra | O(E log V) |
| Shortest (negative edges) | Bellman-Ford | O(VE) |
| Build order / dependencies | Topological Sort | O(V+E) |
| Minimum Spanning Tree | Kruskal's / Prim's | O(E log E) |

---

## 🎯 Pattern Identification Cheat Sheet

| If the problem says... | Think... |
|------------------------|----------|
| "Sorted array" | Binary Search / Two Pointers |
| "Subarray" or "Substring" | Sliding Window / Prefix Sum |
| "Pairs" or "Triplets" | Two Pointers / HashMap |
| "Tree traversal" | DFS / BFS |
| "Graph shortest path" | BFS (unweighted) / Dijkstra |
| "Connected components" | DFS / BFS / Union-Find |
| "Generate all" / "Combinations" | Backtracking |
| "Maximum/Minimum with choices" | DP |
| "Number of ways" | DP |
| "Top K" / "Kth element" | Heap |
| "Overlapping intervals" | Sort + Merge |
| "Prefix matching" | Trie |
| "Next greater/smaller" | Monotonic Stack |
| "Build order" / "Dependencies" | Topological Sort |
| "Cycle in graph" | DFS / Union-Find |
| "Matrix" with 4-dir movement | BFS / DFS (treat as graph) |
| "In-place" operation | Two Pointers |
| "Stream" of data | Heap / Balanced BST |

---

## ⏱️ Time Complexity → Acceptable Algorithm

| Input Size (n) | Max Complexity | Common Algorithms |
|:---:|:---:|---|
| n ≤ 10 | O(n!) | Brute force, permutations |
| n ≤ 20 | O(2ⁿ) | Bitmask DP, backtracking |
| n ≤ 500 | O(n³) | Floyd-Warshall, 3 nested loops |
| n ≤ 5,000 | O(n²) | DP (2D), brute force pairs |
| n ≤ 10⁶ | O(n log n) | Sorting, divide & conquer |
| n ≤ 10⁸ | O(n) | Linear scan, two pointers |
| n > 10⁸ | O(log n) / O(1) | Binary search, math formula |

---

## 📝 Top 50 Must-Do LeetCode Problems (By Pattern)

### Arrays & Hashing
| # | Problem | Difficulty |
|---|---------|-----------|
| 1 | Two Sum (1) | Easy |
| 2 | Best Time to Buy and Sell Stock (121) | Easy |
| 3 | Contains Duplicate (217) | Easy |
| 4 | Product of Array Except Self (238) | Medium |
| 5 | Maximum Subarray (53) | Medium |
| 6 | Group Anagrams (49) | Medium |

### Two Pointers
| # | Problem | Difficulty |
|---|---------|-----------|
| 7 | Valid Palindrome (125) | Easy |
| 8 | 3Sum (15) | Medium |
| 9 | Container With Most Water (11) | Medium |
| 10 | Trapping Rain Water (42) | Hard |

### Sliding Window
| # | Problem | Difficulty |
|---|---------|-----------|
| 11 | Longest Substring Without Repeating (3) | Medium |
| 12 | Minimum Window Substring (76) | Hard |
| 13 | Longest Repeating Character Replacement (424) | Medium |

### Stack
| # | Problem | Difficulty |
|---|---------|-----------|
| 14 | Valid Parentheses (20) | Easy |
| 15 | Daily Temperatures (739) | Medium |
| 16 | Largest Rectangle in Histogram (84) | Hard |

### Binary Search
| # | Problem | Difficulty |
|---|---------|-----------|
| 17 | Binary Search (704) | Easy |
| 18 | Search in Rotated Sorted Array (33) | Medium |
| 19 | Find Minimum in Rotated Sorted Array (153) | Medium |
| 20 | Koko Eating Bananas (875) | Medium |

### Linked List
| # | Problem | Difficulty |
|---|---------|-----------|
| 21 | Reverse Linked List (206) | Easy |
| 22 | Merge Two Sorted Lists (21) | Easy |
| 23 | Linked List Cycle (141) | Easy |
| 24 | LRU Cache (146) | Medium |

### Trees
| # | Problem | Difficulty |
|---|---------|-----------|
| 25 | Invert Binary Tree (226) | Easy |
| 26 | Maximum Depth of Binary Tree (104) | Easy |
| 27 | Lowest Common Ancestor (236) | Medium |
| 28 | Binary Tree Level Order Traversal (102) | Medium |
| 29 | Validate Binary Search Tree (98) | Medium |
| 30 | Serialize and Deserialize Binary Tree (297) | Hard |

### Heap
| # | Problem | Difficulty |
|---|---------|-----------|
| 31 | Kth Largest Element in Array (215) | Medium |
| 32 | Top K Frequent Elements (347) | Medium |
| 33 | Find Median from Data Stream (295) | Hard |
| 34 | Merge K Sorted Lists (23) | Hard |

### Graphs
| # | Problem | Difficulty |
|---|---------|-----------|
| 35 | Number of Islands (200) | Medium |
| 36 | Clone Graph (133) | Medium |
| 37 | Course Schedule (207) | Medium |
| 38 | Pacific Atlantic Water Flow (417) | Medium |
| 39 | Word Ladder (127) | Hard |

### Dynamic Programming
| # | Problem | Difficulty |
|---|---------|-----------|
| 40 | Climbing Stairs (70) | Easy |
| 41 | House Robber (198) | Medium |
| 42 | Coin Change (322) | Medium |
| 43 | Longest Increasing Subsequence (300) | Medium |
| 44 | Word Break (139) | Medium |
| 45 | Longest Common Subsequence (1143) | Medium |
| 46 | Edit Distance (72) | Medium |

### Backtracking
| # | Problem | Difficulty |
|---|---------|-----------|
| 47 | Subsets (78) | Medium |
| 48 | Combination Sum (39) | Medium |
| 49 | Permutations (46) | Medium |
| 50 | Word Search (79) | Medium |

---

## 🏆 Interview Day Tips

### Before the Interview
1. **Warm up** with 1-2 easy problems
2. **Review** this pattern guide
3. Keep the STL/Collections cheat sheet handy (for OA)

### During the Interview
1. **Don't code immediately** — discuss approach first
2. **Start with brute force**, then optimize
3. **Talk out loud** — interviewers evaluate your thought process
4. **Test your code** with examples before submitting
5. If stuck, ask: *"Can I use extra space?"* or *"Is the input sorted?"*

### Common Mistakes to Avoid
| Mistake | Fix |
|---------|-----|
| Off-by-one errors | Use `<=` vs `<` carefully, trace boundaries |
| Integer overflow | Use `long` for multiplication, `(a + b) / 2` → `a + (b - a) / 2` |
| Null/empty input | Check at the start |
| Modifying collection while iterating | Use iterator's remove, or iterate backwards |
| Forgetting to mark visited in graphs | Can cause infinite loops |
| Wrong heap direction | Java = min, C++ = max (remember!) |

### Complexity Analysis Shortcuts
- **1 loop** = O(n)
- **2 nested loops** = O(n²)
- **Divide in half each time** = O(log n)
- **Recursion with 2 branches, depth n** = O(2ⁿ)
- **Sorting** = O(n log n)
- **HashMap/HashSet lookup** = O(1)

---

## 📅 Suggested Study Timeline

### 2-Week Plan
| Day | Topics |
|-----|--------|
| 1 | Arrays, Strings, Hashing |
| 2 | Two Pointers, Sliding Window |
| 3 | Linked Lists, Stacks, Queues |
| 4 | Binary Search (all 3 templates) |
| 5 | Trees (traversals, BST) |
| 6 | Heaps, Priority Queue |
| 7 | Graphs (BFS, DFS) |
| 8 | Graph Algorithms (Dijkstra, Topo Sort) |
| 9 | Recursion, Backtracking |
| 10 | DP — 1D problems |
| 11 | DP — 2D problems |
| 12 | Tries, Union-Find |
| 13 | Bit Manipulation, Greedy |
| 14 | Mock interview, review weak areas |

### 1-Week Crash Plan (if short on time)
| Day | Topics |
|-----|--------|
| 1 | Arrays, Two Pointers, Sliding Window |
| 2 | Linked Lists, Stacks, Queues, Binary Search |
| 3 | Trees, Heaps |
| 4 | Graphs (BFS/DFS), Topo Sort |
| 5 | DP (top 10 problems) |
| 6 | Backtracking, Greedy, Bit Manipulation |
| 7 | Mock interview, review patterns |

---

Good luck with your interviews! 🚀 You've got this! 💪

[⬅ Back to Main](../README.md)
