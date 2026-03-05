# 📬 Queues — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Queue?

A **queue** is a **FIFO (First In, First Out)** data structure. Like a line at a store — first person in line is served first.

### Types
- **Simple Queue** — FIFO
- **Deque (Double-Ended Queue)** — Insert/remove from both ends
- **Priority Queue** — Elements served by priority (covered in Heaps section)
- **Circular Queue** — Wraps around using modular arithmetic

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Queue | `Queue<E>` interface → `LinkedList<>` or `ArrayDeque<>` | `std::queue<T>` |
| Deque | `Deque<E>` → `ArrayDeque<>` | `std::deque<T>` |
| Enqueue | `.offer(val)` or `.add(val)` | `.push(val)` |
| Dequeue | `.poll()` (returns null if empty) | `.pop()` (void!) |
| Front | `.peek()` | `.front()` |
| Back | — | `.back()` |
| Empty | `.isEmpty()` | `.empty()` |

---

## 📝 Usage

### Java Queue
```java
// Queue interface — use LinkedList or ArrayDeque
Queue<Integer> queue = new LinkedList<>();
// ✅ Preferred:
Queue<Integer> queue = new ArrayDeque<>();

queue.offer(10);               // enqueue (returns false if full)
queue.offer(20);
queue.offer(30);               // queue: [10, 20, 30]  front→10

int front = queue.peek();      // 10 (doesn't remove)
int removed = queue.poll();    // 10 (removes and returns, null if empty)

queue.isEmpty();               // false
queue.size();                  // 2

// add() vs offer(): add() throws exception if full, offer() returns false
// remove() vs poll(): remove() throws exception if empty, poll() returns null
// element() vs peek(): element() throws exception if empty, peek() returns null
```

### C++ Queue
```cpp
#include <queue>

std::queue<int> q;

q.push(10);                   // enqueue
q.push(20);
q.push(30);                   // queue: front→10, 20, 30←back

int front = q.front();        // 10
int back = q.back();          // 30
q.pop();                      // removes front (returns VOID!)
// ⚠️ Must call front() BEFORE pop()!

q.empty();                    // false
q.size();                     // 2
```

### Java Deque (Double-Ended Queue)
```java
Deque<Integer> deque = new ArrayDeque<>();

// Add
deque.offerFirst(10);         // add to front
deque.offerLast(20);          // add to back

// Remove
deque.pollFirst();            // remove from front
deque.pollLast();             // remove from back

// Peek
deque.peekFirst();            // view front
deque.peekLast();             // view back
```

### C++ Deque
```cpp
#include <deque>

std::deque<int> dq;

// Add
dq.push_front(10);            // add to front
dq.push_back(20);             // add to back

// Remove
dq.pop_front();               // remove from front
dq.pop_back();                // remove from back

// Access
dq.front();                   // view front
dq.back();                    // view back
dq[1];                        // random access! O(1) — unlike std::list
```

---

## 🛠️ Implementing Circular Queue

```java
// Java
class MyCircularQueue {
    int[] arr;
    int front, rear, size, capacity;
    
    MyCircularQueue(int k) {
        arr = new int[k];
        capacity = k;
        front = 0; rear = -1; size = 0;
    }
    
    boolean enQueue(int val) {
        if (isFull()) return false;
        rear = (rear + 1) % capacity;
        arr[rear] = val;
        size++;
        return true;
    }
    
    boolean deQueue() {
        if (isEmpty()) return false;
        front = (front + 1) % capacity;
        size--;
        return true;
    }
    
    int Front() { return isEmpty() ? -1 : arr[front]; }
    int Rear() { return isEmpty() ? -1 : arr[rear]; }
    boolean isEmpty() { return size == 0; }
    boolean isFull() { return size == capacity; }
}
```
```cpp
// C++
class MyCircularQueue {
    vector<int> arr;
    int front, rear, sz, capacity;
public:
    MyCircularQueue(int k) : arr(k), front(0), rear(-1), sz(0), capacity(k) {}
    
    bool enQueue(int val) {
        if (isFull()) return false;
        rear = (rear + 1) % capacity;
        arr[rear] = val;
        sz++;
        return true;
    }
    
    bool deQueue() {
        if (isEmpty()) return false;
        front = (front + 1) % capacity;
        sz--;
        return true;
    }
    
    int Front() { return isEmpty() ? -1 : arr[front]; }
    int Rear() { return isEmpty() ? -1 : arr[rear]; }
    bool isEmpty() { return sz == 0; }
    bool isFull() { return sz == capacity; }
};
```

---

## 📊 Time Complexity

| Operation | Queue | Deque |
|-----------|-------|-------|
| Enqueue / push_back | O(1) | O(1) |
| Dequeue / pop_front | O(1) | O(1) |
| Peek front/back | O(1) | O(1) |
| push_front | — | O(1) |
| pop_back | — | O(1) |
| Random access | O(n) | O(1) for `std::deque` |
| Search | O(n) | O(n) |

---

## 🔥 Common Interview Patterns

### 1. Implement Stack using Queues
```java
// Java
class MyStack {
    Queue<Integer> queue = new LinkedList<>();
    
    public void push(int x) {
        queue.offer(x);
        // Rotate so the newest element is at front
        for (int i = 0; i < queue.size() - 1; i++)
            queue.offer(queue.poll());
    }
    
    public int pop() { return queue.poll(); }
    public int top() { return queue.peek(); }
    public boolean empty() { return queue.isEmpty(); }
}
```
```cpp
// C++
class MyStack {
    queue<int> q;
public:
    void push(int x) {
        q.push(x);
        for (int i = 0; i < q.size() - 1; i++) {
            q.push(q.front());
            q.pop();
        }
    }
    
    int pop() { int val = q.front(); q.pop(); return val; }
    int top() { return q.front(); }
    bool empty() { return q.empty(); }
};
```

### 2. BFS using Queue (Level Order Traversal)
```java
// Java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```
```cpp
// C++
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int size = q.size();
        vector<int> level;
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front(); q.pop();
            level.push_back(node->val);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        result.push_back(level);
    }
    return result;
}
```

### 3. Sliding Window Maximum (Monotonic Deque)
```java
// Java
public int[] maxSlidingWindow(int[] nums, int k) {
    Deque<Integer> deque = new ArrayDeque<>(); // stores indices
    int[] result = new int[nums.length - k + 1];
    
    for (int i = 0; i < nums.length; i++) {
        // Remove elements outside window
        while (!deque.isEmpty() && deque.peekFirst() < i - k + 1)
            deque.pollFirst();
        // Remove smaller elements from back
        while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i])
            deque.pollLast();
        deque.offerLast(i);
        if (i >= k - 1)
            result[i - k + 1] = nums[deque.peekFirst()];
    }
    return result;
}
```
```cpp
// C++
vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    deque<int> dq; // stores indices
    vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        while (!dq.empty() && dq.front() < i - k + 1)
            dq.pop_front();
        while (!dq.empty() && nums[dq.back()] < nums[i])
            dq.pop_back();
        dq.push_back(i);
        if (i >= k - 1)
            result.push_back(nums[dq.front()]);
    }
    return result;
}
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **C++**: `queue::pop()` is void! Call `front()` before `pop()`. |
| 2 | **Java**: Use `offer/poll/peek` (return null/false) over `add/remove/element` (throw exceptions). |
| 3 | **C++**: `std::deque` supports random access `dq[i]` — `std::queue` does not. |
| 4 | **Both**: BFS always uses a queue. DFS uses a stack (or recursion). |
| 5 | **Both**: Monotonic deque is the key pattern for sliding window problems. |

---

## 🎯 Must-Practice Interview Questions

1. Implement Stack using Queues
2. Implement Queue using Stacks
3. Design Circular Queue
4. Sliding Window Maximum
5. Binary Tree Level Order Traversal
6. Rotting Oranges (BFS)
7. Walls and Gates
8. Number of Islands (BFS approach)
9. Design Hit Counter
10. First Non-Repeating Character in Stream

---

[← Prev: Stacks](../04-Stacks/README.md) | [Back to Main](../README.md) | [Next: HashMaps →](../06-HashMaps/README.md)
