# 21. Advanced Data Structures 🏗️

[⬅ Back to Main](../README.md) | [Next: Patterns & Strategy Guide ➡](../22-Patterns-Strategy-Guide/README.md)

---

## Topics Covered
1. [Segment Tree](#1-segment-tree)
2. [Binary Indexed Tree (Fenwick Tree)](#2-binary-indexed-tree-fenwick-tree)
3. [Union-Find (Disjoint Set Union)](#3-union-find-disjoint-set-union)
4. [Monotonic Stack / Queue](#4-monotonic-stack--queue)
5. [LRU Cache](#5-lru-cache)
6. [LFU Cache](#6-lfu-cache)
7. [Ordered Set / Multiset](#7-ordered-set--multiset)

---

## 1. Segment Tree

**When to use:** Range queries + point/range updates in O(log n)  
**Common problems:** Range sum, range min/max, count of elements in range

### Implementation — Range Sum + Point Update

```java
// Java
class SegmentTree {
    int[] tree;
    int n;

    SegmentTree(int[] arr) {
        n = arr.length;
        tree = new int[4 * n];
        build(arr, 1, 0, n - 1);
    }

    void build(int[] arr, int node, int start, int end) {
        if (start == end) {
            tree[node] = arr[start];
        } else {
            int mid = (start + end) / 2;
            build(arr, 2 * node, start, mid);
            build(arr, 2 * node + 1, mid + 1, end);
            tree[node] = tree[2 * node] + tree[2 * node + 1];
        }
    }

    void update(int node, int start, int end, int idx, int val) {
        if (start == end) {
            tree[node] = val;
        } else {
            int mid = (start + end) / 2;
            if (idx <= mid) update(2 * node, start, mid, idx, val);
            else update(2 * node + 1, mid + 1, end, idx, val);
            tree[node] = tree[2 * node] + tree[2 * node + 1];
        }
    }

    int query(int node, int start, int end, int l, int r) {
        if (r < start || end < l) return 0; // out of range
        if (l <= start && end <= r) return tree[node]; // fully in range
        int mid = (start + end) / 2;
        return query(2 * node, start, mid, l, r)
             + query(2 * node + 1, mid + 1, end, l, r);
    }

    // Public API
    void update(int idx, int val) { update(1, 0, n - 1, idx, val); }
    int query(int l, int r) { return query(1, 0, n - 1, l, r); }
}
```

```cpp
// C++
class SegmentTree {
    vector<int> tree;
    int n;

    void build(vector<int>& arr, int node, int start, int end) {
        if (start == end) {
            tree[node] = arr[start];
        } else {
            int mid = (start + end) / 2;
            build(arr, 2*node, start, mid);
            build(arr, 2*node+1, mid+1, end);
            tree[node] = tree[2*node] + tree[2*node+1];
        }
    }

    void update(int node, int start, int end, int idx, int val) {
        if (start == end) {
            tree[node] = val;
        } else {
            int mid = (start + end) / 2;
            if (idx <= mid) update(2*node, start, mid, idx, val);
            else update(2*node+1, mid+1, end, idx, val);
            tree[node] = tree[2*node] + tree[2*node+1];
        }
    }

    int query(int node, int start, int end, int l, int r) {
        if (r < start || end < l) return 0;
        if (l <= start && end <= r) return tree[node];
        int mid = (start + end) / 2;
        return query(2*node, start, mid, l, r)
             + query(2*node+1, mid+1, end, l, r);
    }

public:
    SegmentTree(vector<int>& arr) {
        n = arr.size();
        tree.resize(4 * n);
        build(arr, 1, 0, n - 1);
    }

    void update(int idx, int val) { update(1, 0, n-1, idx, val); }
    int query(int l, int r) { return query(1, 0, n-1, l, r); }
};
```

| Operation | Time | Space |
|-----------|------|-------|
| Build | O(n) | O(4n) |
| Point Update | O(log n) | - |
| Range Query | O(log n) | - |

---

## 2. Binary Indexed Tree (Fenwick Tree)

**When to use:** Prefix sums with updates — simpler than Segment Tree  
**Advantage:** Less code, less memory, faster constant factor

### Implementation

```java
// Java
class BIT {
    int[] tree;
    int n;

    BIT(int n) {
        this.n = n;
        tree = new int[n + 1]; // 1-indexed
    }

    void update(int i, int delta) { // add delta to index i
        for (i++; i <= n; i += i & (-i))  // i++ because 0-indexed input
            tree[i] += delta;
    }

    int query(int i) { // prefix sum [0, i]
        int sum = 0;
        for (i++; i > 0; i -= i & (-i))
            sum += tree[i];
        return sum;
    }

    int query(int l, int r) { // range sum [l, r]
        return query(r) - (l > 0 ? query(l - 1) : 0);
    }
}
```

```cpp
// C++
class BIT {
    vector<int> tree;
    int n;
public:
    BIT(int n) : n(n), tree(n + 1, 0) {}

    void update(int i, int delta) {
        for (i++; i <= n; i += i & (-i))
            tree[i] += delta;
    }

    int query(int i) {
        int sum = 0;
        for (i++; i > 0; i -= i & (-i))
            sum += tree[i];
        return sum;
    }

    int query(int l, int r) {
        return query(r) - (l > 0 ? query(l - 1) : 0);
    }
};
```

### When Segment Tree vs BIT?
| Feature | BIT | Segment Tree |
|---------|-----|-------------|
| Code complexity | Simple | Complex |
| Memory | O(n) | O(4n) |
| Range min/max | ❌ Hard | ✅ Easy |
| Range update + query | ⚠️ Tricky | ✅ With lazy prop |
| Prefix sum + update | ✅ Perfect | ✅ Overkill |

---

## 3. Union-Find (Disjoint Set Union)

**When to use:** Grouping elements, connected components, cycle detection  
**Interview frequency:** Very high — used in Kruskal's, accounts merge, redundant connections

### Implementation with Path Compression + Union by Rank

```java
// Java
class UnionFind {
    int[] parent, rank;
    int components;

    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        components = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // path compression
        }
        return parent[x];
    }

    boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false; // already connected

        // union by rank
        if (rank[px] < rank[py]) { int temp = px; px = py; py = temp; }
        parent[py] = px;
        if (rank[px] == rank[py]) rank[px]++;
        components--;
        return true;
    }

    boolean connected(int x, int y) { return find(x) == find(y); }
    int getComponents() { return components; }
}
```

```cpp
// C++
class UnionFind {
    vector<int> parent, rank_;
    int components;
public:
    UnionFind(int n) : parent(n), rank_(n, 0), components(n) {
        iota(parent.begin(), parent.end(), 0); // parent[i] = i
    }

    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }

    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
        components--;
        return true;
    }

    bool connected(int x, int y) { return find(x) == find(y); }
    int getComponents() { return components; }
};
```

| Operation | Time (amortized) |
|-----------|-----------------|
| Find | O(α(n)) ≈ O(1) |
| Union | O(α(n)) ≈ O(1) |

### Common Problems
- **Number of Connected Components (LC 323)**
- **Redundant Connection (LC 684)**
- **Accounts Merge (LC 721)**
- **Number of Islands II (LC 305)**
- **Graph Valid Tree (LC 261)**

---

## 4. Monotonic Stack / Queue

### Monotonic Stack
**When to use:** Next Greater Element, Previous Smaller Element, histogram problems

```java
// Java — Next Greater Element pattern
int[] nextGreater(int[] arr) {
    int n = arr.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // stores INDICES

    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && arr[stack.peek()] < arr[i]) {
            result[stack.pop()] = arr[i];
        }
        stack.push(i);
    }
    return result;
}
```

```cpp
// C++
vector<int> nextGreater(vector<int>& arr) {
    int n = arr.size();
    vector<int> result(n, -1);
    stack<int> st; // stores indices

    for (int i = 0; i < n; i++) {
        while (!st.empty() && arr[st.top()] < arr[i]) {
            result[st.top()] = arr[i];
            st.pop();
        }
        st.push(i);
    }
    return result;
}
```

### Monotonic Stack Variations

| Pattern | Stack Type | Condition to Pop |
|---------|-----------|-----------------|
| Next Greater | Decreasing | `arr[stack.top()] < arr[i]` |
| Next Smaller | Increasing | `arr[stack.top()] > arr[i]` |
| Previous Greater | Decreasing | `arr[stack.top()] <= arr[i]` |
| Previous Smaller | Increasing | `arr[stack.top()] >= arr[i]` |

### Monotonic Deque — Sliding Window Maximum (LC 239)
```java
// Java
public int[] maxSlidingWindow(int[] nums, int k) {
    Deque<Integer> dq = new ArrayDeque<>(); // stores indices, decreasing values
    int[] result = new int[nums.length - k + 1];
    int ri = 0;

    for (int i = 0; i < nums.length; i++) {
        // Remove elements outside window
        while (!dq.isEmpty() && dq.peekFirst() < i - k + 1) dq.pollFirst();
        // Remove smaller elements
        while (!dq.isEmpty() && nums[dq.peekLast()] < nums[i]) dq.pollLast();
        dq.offerLast(i);
        if (i >= k - 1) result[ri++] = nums[dq.peekFirst()];
    }
    return result;
}
```

### Common Problems
- **Next Greater Element I & II (LC 496, 503)**
- **Daily Temperatures (LC 739)**
- **Largest Rectangle in Histogram (LC 84)**
- **Trapping Rain Water (LC 42)**
- **Sliding Window Maximum (LC 239)**

---

## 5. LRU Cache (LC 146) — Very Common Interview Question!

```java
// Java — LinkedHashMap trick
class LRUCache extends LinkedHashMap<Integer, Integer> {
    private int capacity;

    public LRUCache(int capacity) {
        super(capacity, 0.75f, true); // true = access order
        this.capacity = capacity;
    }

    public int get(int key) {
        return super.getOrDefault(key, -1);
    }

    public void put(int key, int value) {
        super.put(key, value);
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}

// Java — Manual with HashMap + Doubly Linked List
class LRUCache {
    class Node {
        int key, val;
        Node prev, next;
        Node(int k, int v) { key = k; val = v; }
    }

    Map<Integer, Node> map = new HashMap<>();
    Node head = new Node(0, 0), tail = new Node(0, 0);
    int cap;

    public LRUCache(int capacity) {
        cap = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        if (!map.containsKey(key)) return -1;
        Node node = map.get(key);
        remove(node);
        insertAtHead(node);
        return node.val;
    }

    public void put(int key, int value) {
        if (map.containsKey(key)) remove(map.get(key));
        if (map.size() == cap) {
            remove(tail.prev); // remove LRU
        }
        insertAtHead(new Node(key, value));
    }

    private void remove(Node node) {
        map.remove(node.key);
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void insertAtHead(Node node) {
        map.put(node.key, node);
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

```cpp
// C++ — Using list + unordered_map
class LRUCache {
    int cap;
    list<pair<int,int>> dll; // {key, val}, front = most recent
    unordered_map<int, list<pair<int,int>>::iterator> map;

public:
    LRUCache(int capacity) : cap(capacity) {}

    int get(int key) {
        if (map.find(key) == map.end()) return -1;
        dll.splice(dll.begin(), dll, map[key]); // move to front
        return map[key]->second;
    }

    void put(int key, int value) {
        if (map.count(key)) {
            dll.splice(dll.begin(), dll, map[key]);
            map[key]->second = value;
            return;
        }
        if ((int)dll.size() == cap) {
            map.erase(dll.back().first);
            dll.pop_back();
        }
        dll.push_front({key, value});
        map[key] = dll.begin();
    }
};
```

---

## 6. LFU Cache (LC 460)

```java
// Java
class LFUCache {
    int cap, minFreq;
    Map<Integer, int[]> keyMap; // key -> {val, freq}
    Map<Integer, LinkedHashSet<Integer>> freqMap; // freq -> keys in order

    public LFUCache(int capacity) {
        cap = capacity;
        minFreq = 0;
        keyMap = new HashMap<>();
        freqMap = new HashMap<>();
    }

    public int get(int key) {
        if (!keyMap.containsKey(key)) return -1;
        int[] info = keyMap.get(key);
        updateFreq(key, info[1]);
        info[1]++;
        return info[0];
    }

    public void put(int key, int value) {
        if (cap == 0) return;
        if (keyMap.containsKey(key)) {
            int[] info = keyMap.get(key);
            info[0] = value;
            updateFreq(key, info[1]);
            info[1]++;
            return;
        }
        if (keyMap.size() >= cap) {
            LinkedHashSet<Integer> minSet = freqMap.get(minFreq);
            int evict = minSet.iterator().next();
            minSet.remove(evict);
            keyMap.remove(evict);
        }
        keyMap.put(key, new int[]{value, 1});
        freqMap.computeIfAbsent(1, k -> new LinkedHashSet<>()).add(key);
        minFreq = 1;
    }

    private void updateFreq(int key, int freq) {
        freqMap.get(freq).remove(key);
        if (freqMap.get(freq).isEmpty() && freq == minFreq) minFreq++;
        freqMap.computeIfAbsent(freq + 1, k -> new LinkedHashSet<>()).add(key);
    }
}
```

---

## 7. Ordered Set / Multiset

### When to use
- Need sorted elements with O(log n) insert/delete/search
- Sliding window problems needing min/max/rank
- Example: Find median in sliding window

```java
// Java — TreeMap as frequency-aware multiset
TreeMap<Integer, Integer> map = new TreeMap<>(); // value -> count

void add(int val) { map.merge(val, 1, Integer::sum); }
void remove(int val) {
    int cnt = map.get(val);
    if (cnt == 1) map.remove(val);
    else map.put(val, cnt - 1);
}
int getMin() { return map.firstKey(); }
int getMax() { return map.lastKey(); }
```

```cpp
// C++ — multiset (allows duplicates, always sorted)
multiset<int> ms;
ms.insert(5);
ms.insert(5);             // allows!
ms.erase(ms.find(5));     // removes ONE instance
ms.erase(5);              // ⚠️ removes ALL instances of 5!
*ms.begin();               // min element
*ms.rbegin();              // max element
ms.lower_bound(5);         // first ≥ 5
ms.upper_bound(5);         // first > 5
```

---

## Must-Practice Problems ✅

| # | Problem | Difficulty | Data Structure |
|---|---------|-----------|---------------|
| 1 | LRU Cache (146) | Medium | HashMap + DLL |
| 2 | LFU Cache (460) | Hard | HashMap + Freq map |
| 3 | Next Greater Element I (496) | Easy | Monotonic Stack |
| 4 | Daily Temperatures (739) | Medium | Monotonic Stack |
| 5 | Largest Rectangle in Histogram (84) | Hard | Monotonic Stack |
| 6 | Sliding Window Maximum (239) | Hard | Monotonic Deque |
| 7 | Range Sum Query - Mutable (307) | Medium | BIT / Segment Tree |
| 8 | Count of Smaller Numbers (315) | Hard | BIT / Merge Sort |
| 9 | Number of Connected Components (323) | Medium | Union-Find |
| 10 | Redundant Connection (684) | Medium | Union-Find |
| 11 | Accounts Merge (721) | Medium | Union-Find |
| 12 | Trapping Rain Water (42) | Hard | Monotonic Stack / TP |

---

[⬅ Back to Main](../README.md) | [Next: Patterns & Strategy Guide ➡](../22-Patterns-Strategy-Guide/README.md)
