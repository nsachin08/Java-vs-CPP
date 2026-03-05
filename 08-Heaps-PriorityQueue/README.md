# ⛰️ Heaps & Priority Queues — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Heap?

A **heap** is a complete binary tree that satisfies the **heap property**:
- **Min-Heap**: Parent ≤ Children (root is minimum)
- **Max-Heap**: Parent ≥ Children (root is maximum)

A **Priority Queue** is an abstract data type implemented using a heap, where elements are served by **priority** instead of insertion order.

### How it's stored
Heaps are typically stored as **arrays** where for index `i`:
- Parent: `(i - 1) / 2`
- Left child: `2 * i + 1`
- Right child: `2 * i + 2`

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Priority Queue | `PriorityQueue<E>` | `std::priority_queue<T>` |
| Default | **Min-Heap** | **Max-Heap** |
| Max-Heap | `new PriorityQueue<>(Collections.reverseOrder())` | `priority_queue<int>` (default) |
| Min-Heap | `new PriorityQueue<>()` (default) | `priority_queue<int, vector<int>, greater<int>>` |
| Peek | `.peek()` (returns null if empty) | `.top()` |
| Poll/Pop | `.poll()` (returns element) | `.pop()` (void!) |
| Add | `.offer(val)` or `.add(val)` | `.push(val)` |

> ⚠️ **Default direction is OPPOSITE!** Java = Min-Heap, C++ = Max-Heap

---

## 📝 Usage

### Java PriorityQueue (Min-Heap by default)
```java
// Min-Heap (default)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// Max-Heap
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
// OR: new PriorityQueue<>((a, b) -> b - a);

minHeap.offer(30);
minHeap.offer(10);
minHeap.offer(20);

int min = minHeap.peek();    // 10 (smallest, doesn't remove)
int removed = minHeap.poll(); // 10 (removes and returns smallest)

minHeap.size();               // 2
minHeap.isEmpty();            // false
minHeap.contains(20);        // true   — O(n)!
minHeap.remove(20);          // true   — O(n)!

// Custom comparator
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]); // sort by second element
```

### C++ priority_queue (Max-Heap by default)
```cpp
#include <queue>

// Max-Heap (default)
std::priority_queue<int> maxHeap;

// Min-Heap
std::priority_queue<int, std::vector<int>, std::greater<int>> minHeap;

maxHeap.push(30);
maxHeap.push(10);
maxHeap.push(20);

int top = maxHeap.top();     // 30 (largest, doesn't remove)
maxHeap.pop();                // removes top (void! doesn't return)
// ⚠️ Must call top() BEFORE pop()!

maxHeap.size();               // 2
maxHeap.empty();              // false
// ⚠️ No contains() or remove() by value! (must rebuild)

// Custom comparator
auto cmp = [](pair<int,int>& a, pair<int,int>& b) { return a.second > b.second; };
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);
```

---

## 🛠️ Building a Heap from Array

```java
// Java — O(n) heapify
PriorityQueue<Integer> pq = new PriorityQueue<>(Arrays.asList(5, 3, 8, 1, 2));
// Or: new PriorityQueue<>(list);
```
```cpp
// C++ — O(n) heapify
std::vector<int> arr = {5, 3, 8, 1, 2};

// Using make_heap (converts vector to heap in-place)
std::make_heap(arr.begin(), arr.end());          // max-heap
std::make_heap(arr.begin(), arr.end(), greater<>()); // min-heap

// Push to heap
arr.push_back(0);
std::push_heap(arr.begin(), arr.end());

// Pop from heap
std::pop_heap(arr.begin(), arr.end()); // moves max to end
arr.pop_back();                         // remove it

// Or just use priority_queue constructor
std::priority_queue<int> pq(arr.begin(), arr.end()); // O(n)
```

---

## 📊 Time Complexity

| Operation | Time |
|-----------|------|
| Insert (push/offer) | O(log n) |
| Extract min/max (poll/pop) | O(log n) |
| Peek (top/peek) | O(1) |
| Build heap from array | O(n) |
| Search | O(n) |
| Remove arbitrary element | O(n) — Java only |

**Space**: O(n)

---

## 🔥 Common Interview Patterns

### 1. Kth Largest Element
```java
// Java — Min-heap of size k
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    for (int num : nums) {
        minHeap.offer(num);
        if (minHeap.size() > k) minHeap.poll();
    }
    return minHeap.peek();
}
```
```cpp
// C++
int findKthLargest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> minHeap;
    for (int num : nums) {
        minHeap.push(num);
        if (minHeap.size() > k) minHeap.pop();
    }
    return minHeap.top();
}
```

### 2. Top K Frequent Elements
```java
// Java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    
    PriorityQueue<Integer> minHeap = new PriorityQueue<>((a, b) -> freq.get(a) - freq.get(b));
    for (int key : freq.keySet()) {
        minHeap.offer(key);
        if (minHeap.size() > k) minHeap.poll();
    }
    
    int[] result = new int[k];
    for (int i = 0; i < k; i++) result[i] = minHeap.poll();
    return result;
}
```
```cpp
// C++
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int n : nums) freq[n]++;
    
    auto cmp = [&freq](int a, int b) { return freq[a] > freq[b]; };
    priority_queue<int, vector<int>, decltype(cmp)> minHeap(cmp);
    
    for (auto& [key, _] : freq) {
        minHeap.push(key);
        if (minHeap.size() > k) minHeap.pop();
    }
    
    vector<int> result;
    while (!minHeap.empty()) { result.push_back(minHeap.top()); minHeap.pop(); }
    return result;
}
```

### 3. Merge K Sorted Lists
```java
// Java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
    for (ListNode list : lists)
        if (list != null) pq.offer(list);
    
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    while (!pq.isEmpty()) {
        ListNode node = pq.poll();
        curr.next = node;
        curr = curr.next;
        if (node.next != null) pq.offer(node.next);
    }
    return dummy.next;
}
```
```cpp
// C++
ListNode* mergeKLists(vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
    
    for (auto list : lists)
        if (list) pq.push(list);
    
    ListNode dummy(0);
    ListNode* curr = &dummy;
    while (!pq.empty()) {
        ListNode* node = pq.top(); pq.pop();
        curr->next = node;
        curr = curr->next;
        if (node->next) pq.push(node->next);
    }
    return dummy.next;
}
```

### 4. Find Median from Data Stream
```java
// Java — Two heaps: maxHeap for lower half, minHeap for upper half
class MedianFinder {
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder()); // lower half
    PriorityQueue<Integer> minHeap = new PriorityQueue<>(); // upper half
    
    public void addNum(int num) {
        maxHeap.offer(num);
        minHeap.offer(maxHeap.poll());
        if (minHeap.size() > maxHeap.size())
            maxHeap.offer(minHeap.poll());
    }
    
    public double findMedian() {
        return maxHeap.size() > minHeap.size() 
            ? maxHeap.peek() 
            : (maxHeap.peek() + minHeap.peek()) / 2.0;
    }
}
```
```cpp
// C++
class MedianFinder {
    priority_queue<int> maxHeap;                                    // lower half
    priority_queue<int, vector<int>, greater<int>> minHeap;        // upper half
public:
    void addNum(int num) {
        maxHeap.push(num);
        minHeap.push(maxHeap.top()); maxHeap.pop();
        if (minHeap.size() > maxHeap.size()) {
            maxHeap.push(minHeap.top()); minHeap.pop();
        }
    }
    
    double findMedian() {
        return maxHeap.size() > minHeap.size() 
            ? maxHeap.top() 
            : (maxHeap.top() + minHeap.top()) / 2.0;
    }
};
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Default is OPPOSITE**: Java = Min-Heap, C++ = Max-Heap! |
| 2 | **C++**: `pop()` is void! Always `top()` before `pop()`. |
| 3 | **C++**: No `contains()` or `remove(value)` on `priority_queue`. |
| 4 | **Java**: `remove(value)` is O(n) — don't use it in hot loops. |
| 5 | **Both**: For "K largest", use a **min-heap of size K**. For "K smallest", use a **max-heap of size K**. |
| 6 | **Both**: Two-heap pattern is key for median problems. |
| 7 | **Java**: Comparator `(a, b) -> a - b` can overflow! Use `Integer.compare(a, b)`. |

---

## 🎯 Must-Practice Interview Questions

1. Kth Largest Element in an Array
2. Top K Frequent Elements
3. Merge K Sorted Lists
4. Find Median from Data Stream
5. Kth Smallest in Sorted Matrix
6. Task Scheduler
7. Reorganize String
8. K Closest Points to Origin
9. Last Stone Weight
10. Ugly Number II

---

[← Prev: Trees](../07-Trees-BST/README.md) | [Back to Main](../README.md) | [Next: Graphs →](../09-Graphs/README.md)
