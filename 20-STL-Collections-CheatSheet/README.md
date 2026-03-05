# 20. STL / Collections — Complete Cheat Sheet 📋

[⬅ Back to Main](../README.md) | [Next: Advanced Data Structures ➡](../21-Advanced-Data-Structures/README.md)

---

## Why This Cheat Sheet?

During interviews, **half the battle is knowing which container to use and its syntax**. This is a quick-reference you can scan in 5 minutes before your interview.

---

## 📌 Java Collections Framework

### Import Everything
```java
import java.util.*;
```

### Quick Pick Guide

| Need | Use | Time Complexity |
|------|-----|----------------|
| Dynamic array | `ArrayList<E>` | O(1) add/get, O(n) insert/remove |
| Linked list | `LinkedList<E>` | O(1) add first/last, O(n) get |
| Stack | `Deque<E> stack = new ArrayDeque<>()` | O(1) push/pop |
| Queue | `Queue<E> q = new LinkedList<>()` | O(1) add/poll |
| Deque | `Deque<E> dq = new ArrayDeque<>()` | O(1) both ends |
| Min Heap | `PriorityQueue<E>` | O(log n) add/poll |
| Max Heap | `new PriorityQueue<>(Collections.reverseOrder())` | O(log n) |
| HashSet | `HashSet<E>` | O(1) avg add/remove/contains |
| Sorted Set | `TreeSet<E>` | O(log n) all ops |
| LinkedHashSet | `LinkedHashSet<E>` | O(1) + insertion order |
| HashMap | `HashMap<K,V>` | O(1) avg put/get |
| Sorted Map | `TreeMap<K,V>` | O(log n) all ops |
| LinkedHashMap | `LinkedHashMap<K,V>` | O(1) + insertion order |

### ArrayList
```java
ArrayList<Integer> list = new ArrayList<>();
list.add(10);                    // append
list.add(0, 5);                  // insert at index 0
list.get(0);                     // access by index — O(1)
list.set(0, 20);                 // update
list.remove(0);                  // remove at index — O(n)
list.remove(Integer.valueOf(10)); // remove by value
list.size();
list.isEmpty();
list.contains(10);               // O(n)
list.indexOf(10);                // first index, -1 if not found
Collections.sort(list);          // sort ascending
Collections.sort(list, (a, b) -> b - a); // sort descending
list.sort(Comparator.reverseOrder());
list.subList(1, 3);              // [index 1, index 3) — view!
```

### Stack (Use ArrayDeque, NOT Stack class!)
```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);       // push
stack.pop();          // pop + return
stack.peek();         // top without removing
stack.isEmpty();
stack.size();
```

### Queue
```java
Queue<Integer> q = new LinkedList<>();
q.offer(10);          // enqueue (returns true/false, safer than add)
q.poll();             // dequeue + return (returns null if empty)
q.peek();             // front element
q.isEmpty();
q.size();
```

### PriorityQueue (Heap)
```java
// Min Heap (DEFAULT)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// Max Heap
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

// Custom comparator
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);

pq.offer(val);       // add — O(log n)
pq.poll();           // remove min/max — O(log n)
pq.peek();           // view min/max — O(1)
pq.size();
pq.isEmpty();
```

### HashMap
```java
HashMap<String, Integer> map = new HashMap<>();
map.put("key", 1);
map.get("key");                          // returns null if absent
map.getOrDefault("key", 0);             // ⭐ INTERVIEW GOLD
map.containsKey("key");
map.containsValue(1);
map.remove("key");
map.size();

// Iteration
for (Map.Entry<String, Integer> e : map.entrySet()) {
    e.getKey(); e.getValue();
}
for (String key : map.keySet()) {}
for (int val : map.values()) {}

// Frequency counting pattern ⭐
map.put(ch, map.getOrDefault(ch, 0) + 1);
// OR
map.merge(ch, 1, Integer::sum);
```

### TreeMap (Sorted Map — Red-Black Tree)
```java
TreeMap<Integer, String> tm = new TreeMap<>();
tm.firstKey();                // smallest key
tm.lastKey();                 // largest key
tm.floorKey(5);               // largest key ≤ 5
tm.ceilingKey(5);             // smallest key ≥ 5
tm.lowerKey(5);               // largest key < 5
tm.higherKey(5);              // smallest key > 5
tm.subMap(1, 5);              // keys in [1, 5)
```

### HashSet
```java
HashSet<Integer> set = new HashSet<>();
set.add(10);
set.remove(10);
set.contains(10);
set.size();

// Set operations
set1.retainAll(set2);   // intersection (modifies set1!)
set1.addAll(set2);      // union
set1.removeAll(set2);   // difference
```

### String ↔ Char Array
```java
char[] arr = str.toCharArray();
String s = new String(arr);
String s = String.valueOf(arr);
```

### Sorting Arrays
```java
int[] arr = {3, 1, 2};
Arrays.sort(arr);                        // ascending
Arrays.sort(arr, 0, 3);                  // sort range [0, 3)

Integer[] arr2 = {3, 1, 2};             // must be Integer, not int
Arrays.sort(arr2, Collections.reverseOrder()); // descending

// 2D array sort by first element
int[][] intervals = {{1,3},{2,4}};
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
```

---

## 📌 C++ STL (Standard Template Library)

### Include Everything
```cpp
#include <bits/stdc++.h>  // competitive programming (includes everything)
// OR specific headers:
#include <vector>
#include <string>
#include <stack>
#include <queue>
#include <unordered_map>
#include <unordered_set>
#include <map>
#include <set>
#include <algorithm>
```

### Quick Pick Guide

| Need | Use | Time Complexity |
|------|-----|----------------|
| Dynamic array | `vector<T>` | O(1) amortized push_back |
| Linked list | `list<T>` | O(1) insert/remove (with iterator) |
| Stack | `stack<T>` | O(1) push/pop |
| Queue | `queue<T>` | O(1) push/pop |
| Deque | `deque<T>` | O(1) both ends |
| Max Heap | `priority_queue<T>` | O(log n) |
| Min Heap | `priority_queue<T, vector<T>, greater<T>>` | O(log n) |
| HashSet | `unordered_set<T>` | O(1) avg |
| Sorted Set | `set<T>` | O(log n) — Red-Black Tree |
| Multiset | `multiset<T>` | O(log n) — allows duplicates |
| HashMap | `unordered_map<K,V>` | O(1) avg |
| Sorted Map | `map<K,V>` | O(log n) |

### vector
```cpp
vector<int> v;
vector<int> v(n, 0);                     // n elements initialized to 0
vector<int> v = {1, 2, 3};
vector<vector<int>> grid(m, vector<int>(n, 0)); // 2D

v.push_back(10);
v.pop_back();                             // ⚠️ returns void!
v[0];                                     // access — O(1)
v.front();  v.back();
v.size();
v.empty();
v.clear();
v.begin();  v.end();
v.erase(v.begin() + i);                  // remove at index i — O(n)
v.insert(v.begin() + i, val);            // insert at index i — O(n)

// Initialize from another
vector<int> v2(v.begin(), v.end());
```

### stack
```cpp
stack<int> st;
st.push(10);
st.top();           // ⚠️ just peeks, does NOT remove
st.pop();           // ⚠️ removes but returns VOID (unlike Java!)
st.empty();
st.size();

// ❌ WRONG: int x = st.pop();   // C++ pop() returns void!
// ✅ RIGHT: int x = st.top(); st.pop();
```

### queue
```cpp
queue<int> q;
q.push(10);
q.front();          // peek front
q.back();           // peek back
q.pop();            // ⚠️ returns void!
q.empty();
q.size();
```

### priority_queue (Heap)
```cpp
// MAX Heap (DEFAULT) — opposite of Java!
priority_queue<int> maxHeap;

// Min Heap
priority_queue<int, vector<int>, greater<int>> minHeap;

// Custom comparator
auto cmp = [](pair<int,int>& a, pair<int,int>& b) {
    return a.second > b.second;  // min heap by second
};
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);

pq.push(val);
pq.top();           // peek
pq.pop();           // ⚠️ returns void!
pq.size();
pq.empty();
```

### unordered_map (HashMap)
```cpp
unordered_map<string, int> map;
map["key"] = 1;
map.count("key");                   // 0 or 1
map.find("key") != map.end();      // check existence
map["key"];                          // ⚠️ creates entry with default 0 if absent!
map.erase("key");
map.size();

// Iteration
for (auto& [key, val] : map) { }  // C++17 structured bindings

// Frequency counting ⭐
map[ch]++;  // auto-initializes to 0, then increments
```

### map (TreeMap — Sorted)
```cpp
map<int, string> m;
m.begin()->first;                   // smallest key
m.rbegin()->first;                  // largest key
m.lower_bound(5);                   // iterator to first key ≥ 5
m.upper_bound(5);                   // iterator to first key > 5

auto it = m.lower_bound(5);
if (it != m.begin()) {
    --it;  // largest key < 5
}
```

### unordered_set / set
```cpp
unordered_set<int> us;
set<int> s;                         // sorted!

s.insert(10);
s.erase(10);
s.count(10);                        // 0 or 1
s.find(10) != s.end();
s.size();
s.empty();

// Set operations (sorted sets)
s.lower_bound(5);                   // first element ≥ 5
s.upper_bound(5);                   // first element > 5
```

### String
```cpp
string s = "hello";
s.length();  s.size();              // same thing
s[0];                                // access char
s.substr(1, 3);                      // (start, LENGTH) — NOT end index!
s.find("ll");                        // returns index or string::npos
s.push_back('!');
s.pop_back();
s += " world";                       // concatenation
reverse(s.begin(), s.end());
sort(s.begin(), s.end());
to_string(42);                       // int → string
stoi("42");                          // string → int
stol("42");                          // string → long
```

### Sorting
```cpp
vector<int> v = {3, 1, 2};
sort(v.begin(), v.end());                          // ascending
sort(v.begin(), v.end(), greater<int>());          // descending
sort(v.begin(), v.end(), [](int a, int b) {        // custom
    return a > b;
});

// Sort 2D vector by first element
sort(intervals.begin(), intervals.end());          // default works!
// Sort by second element
sort(intervals.begin(), intervals.end(), [](auto& a, auto& b) {
    return a[1] < b[1];
});
```

### Useful STL Algorithms
```cpp
#include <algorithm>

// Binary search (on sorted container)
binary_search(v.begin(), v.end(), target);         // true/false
lower_bound(v.begin(), v.end(), target);           // first ≥ target
upper_bound(v.begin(), v.end(), target);           // first > target

// Min/Max
*min_element(v.begin(), v.end());
*max_element(v.begin(), v.end());
auto [mn, mx] = minmax_element(v.begin(), v.end()); // C++17

// Reverse
reverse(v.begin(), v.end());

// Unique (removes consecutive duplicates)
v.erase(unique(v.begin(), v.end()), v.end());

// Fill
fill(v.begin(), v.end(), 0);

// Accumulate (sum)
#include <numeric>
int sum = accumulate(v.begin(), v.end(), 0);
long long sum = accumulate(v.begin(), v.end(), 0LL);

// Next permutation
next_permutation(v.begin(), v.end());

// Count
count(v.begin(), v.end(), target);
```

### pair / tuple
```cpp
pair<int, int> p = {1, 2};
p.first;  p.second;
auto [a, b] = p;  // C++17

tuple<int, string, double> t = {1, "hi", 3.14};
auto [x, y, z] = t;  // C++17
get<0>(t);  get<1>(t);
```

---

## ⚡ Critical Differences Summary

| Feature | Java | C++ |
|---------|------|-----|
| **Default Heap** | **MIN** heap | **MAX** heap |
| **Stack pop()** | Returns value | Returns **void** |
| **Queue poll()** | Returns value | `pop()` returns **void** |
| **Map missing key** | Returns `null` | **Creates entry** with default value! |
| **Substring** | `s.substring(start, end)` — end exclusive | `s.substr(start, length)` — uses LENGTH |
| **Sort descending** | `Collections.reverseOrder()` | `greater<int>()` |
| **String mutable?** | **Immutable** | **Mutable** |
| **Array size** | `arr.length` | `sizeof(arr)/sizeof(arr[0])` or `.size()` |
| **2D init** | `new int[m][n]` | `vector<vector<int>>(m, vector<int>(n))` |
| **For-each** | `for (int x : arr)` | `for (int x : v)` or `for (auto& x : v)` |
| **Null handling** | `null`, `Optional` | `nullptr`, no null check in containers |

---

## 🎯 Interview Quick Reference Card

### "I need to..." → Use This:

| Task | Java | C++ |
|------|------|-----|
| Count frequency | `HashMap` + `getOrDefault` | `unordered_map` + `map[key]++` |
| Sorted order | `TreeMap` / `TreeSet` | `map` / `set` |
| Min/Max element | `PriorityQueue` | `priority_queue` |
| FIFO processing | `Queue<> = new LinkedList<>()` | `queue<>` |
| LIFO processing | `Deque<> = new ArrayDeque<>()` | `stack<>` |
| Fast lookup | `HashSet` | `unordered_set` |
| Sliding window min | `TreeMap` or `Deque` | `map` or `deque` |
| Floor/Ceiling | `TreeMap.floorKey()` | `map.lower_bound()` / prev |
| Graph adjacency | `List<List<int[]>>` | `vector<vector<pair<int,int>>>` |

---

[⬅ Back to Main](../README.md) | [Next: Advanced Data Structures ➡](../21-Advanced-Data-Structures/README.md)
