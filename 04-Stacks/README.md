# 📚 Stacks — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Stack?

A **stack** is a **LIFO (Last In, First Out)** data structure. Think of a stack of plates — you add and remove from the **top** only.

### Key Operations
- **push** — add to top
- **pop** — remove from top
- **peek/top** — view top without removing

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Class | `Stack<E>` or `Deque<E>` | `std::stack<T>` |
| Preferred | `ArrayDeque<E>` (faster) | `std::stack<T>` |
| Push | `.push(val)` | `.push(val)` |
| Pop | `.pop()` (returns element) | `.pop()` (void! doesn't return) |
| Peek/Top | `.peek()` | `.top()` |
| Empty check | `.isEmpty()` | `.empty()` |
| Size | `.size()` | `.size()` |

---

## 📝 Usage

### Java
```java
// Using Stack class (legacy, synchronized — slower)
Stack<Integer> stack = new Stack<>();

// ✅ Preferred: ArrayDeque as Stack
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);                // push onto top
stack.push(20);
stack.push(30);

int top = stack.peek();        // 30 (doesn't remove)
int popped = stack.pop();      // 30 (removes and RETURNS)

stack.isEmpty();               // false
stack.size();                  // 2
```

### C++
```cpp
#include <stack>

std::stack<int> stk;

stk.push(10);                 // push onto top
stk.push(20);
stk.push(30);

int top = stk.top();          // 30 (doesn't remove)
stk.pop();                    // removes top (returns VOID!)
// ⚠️ Must call top() BEFORE pop() to get the value!

stk.empty();                  // false
stk.size();                   // 2
```

> ⚠️ **Critical Difference**: Java's `pop()` returns the removed element. C++ `pop()` returns **void** — you must call `top()` first!

---

## 🛠️ Implementing Stack from Scratch

### Using Array
```java
// Java
class MyStack {
    int[] arr;
    int top;
    
    MyStack(int capacity) {
        arr = new int[capacity];
        top = -1;
    }
    
    void push(int val) {
        if (top == arr.length - 1) throw new RuntimeException("Overflow");
        arr[++top] = val;
    }
    
    int pop() {
        if (top == -1) throw new RuntimeException("Underflow");
        return arr[top--];
    }
    
    int peek() { return arr[top]; }
    boolean isEmpty() { return top == -1; }
    int size() { return top + 1; }
}
```
```cpp
// C++
class MyStack {
    int* arr;
    int topIdx;
    int capacity;
public:
    MyStack(int cap) : capacity(cap), topIdx(-1) {
        arr = new int[capacity];
    }
    ~MyStack() { delete[] arr; }
    
    void push(int val) {
        if (topIdx == capacity - 1) throw std::overflow_error("Stack Overflow");
        arr[++topIdx] = val;
    }
    
    int pop() {
        if (topIdx == -1) throw std::underflow_error("Stack Underflow");
        return arr[topIdx--];
    }
    
    int top() { return arr[topIdx]; }
    bool empty() { return topIdx == -1; }
    int size() { return topIdx + 1; }
};
```

### Using Linked List
```java
// Java
class MyStack {
    private class Node {
        int val; Node next;
        Node(int val) { this.val = val; }
    }
    private Node head = null;
    private int size = 0;
    
    void push(int val) {
        Node node = new Node(val);
        node.next = head;
        head = node;
        size++;
    }
    
    int pop() {
        if (head == null) throw new RuntimeException("Empty");
        int val = head.val;
        head = head.next;
        size--;
        return val;
    }
    
    int peek() { return head.val; }
    boolean isEmpty() { return head == null; }
}
```

---

## 📊 Time Complexity

| Operation | Time | Space |
|-----------|------|-------|
| push | O(1) | O(1) |
| pop | O(1) | O(1) |
| peek/top | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| search | O(n) | O(1) |

**Space for stack**: O(n) where n = number of elements

---

## 🔥 Common Interview Patterns

### 1. Valid Parentheses
```java
// Java
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '{') stack.push('}');
        else if (c == '[') stack.push(']');
        else if (stack.isEmpty() || stack.pop() != c) return false;
    }
    return stack.isEmpty();
}
```
```cpp
// C++
bool isValid(string s) {
    stack<char> stk;
    for (char c : s) {
        if (c == '(') stk.push(')');
        else if (c == '{') stk.push('}');
        else if (c == '[') stk.push(']');
        else if (stk.empty() || stk.top() != c) return false;
        else stk.pop();
    }
    return stk.empty();
}
```

### 2. Min Stack (O(1) getMin)
```java
// Java
class MinStack {
    Deque<int[]> stack = new ArrayDeque<>(); // [val, currentMin]
    
    void push(int val) {
        int min = stack.isEmpty() ? val : Math.min(val, stack.peek()[1]);
        stack.push(new int[]{val, min});
    }
    void pop() { stack.pop(); }
    int top() { return stack.peek()[0]; }
    int getMin() { return stack.peek()[1]; }
}
```
```cpp
// C++
class MinStack {
    stack<pair<int,int>> stk; // {val, currentMin}
public:
    void push(int val) {
        int mn = stk.empty() ? val : min(val, stk.top().second);
        stk.push({val, mn});
    }
    void pop() { stk.pop(); }
    int top() { return stk.top().first; }
    int getMin() { return stk.top().second; }
};
```

### 3. Next Greater Element (Monotonic Stack)
```java
// Java
public int[] nextGreaterElement(int[] arr) {
    int n = arr.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // stores indices
    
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
vector<int> nextGreaterElement(vector<int>& arr) {
    int n = arr.size();
    vector<int> result(n, -1);
    stack<int> stk; // stores indices
    
    for (int i = 0; i < n; i++) {
        while (!stk.empty() && arr[stk.top()] < arr[i]) {
            result[stk.top()] = arr[i];
            stk.pop();
        }
        stk.push(i);
    }
    return result;
}
```

### 4. Evaluate Reverse Polish Notation
```java
// Java
public int evalRPN(String[] tokens) {
    Deque<Integer> stack = new ArrayDeque<>();
    for (String t : tokens) {
        if ("+-*/".contains(t)) {
            int b = stack.pop(), a = stack.pop();
            switch (t) {
                case "+": stack.push(a + b); break;
                case "-": stack.push(a - b); break;
                case "*": stack.push(a * b); break;
                case "/": stack.push(a / b); break;
            }
        } else {
            stack.push(Integer.parseInt(t));
        }
    }
    return stack.pop();
}
```
```cpp
// C++
int evalRPN(vector<string>& tokens) {
    stack<int> stk;
    for (const string& t : tokens) {
        if (t == "+" || t == "-" || t == "*" || t == "/") {
            int b = stk.top(); stk.pop();
            int a = stk.top(); stk.pop();
            if (t == "+") stk.push(a + b);
            else if (t == "-") stk.push(a - b);
            else if (t == "*") stk.push(a * b);
            else stk.push(a / b);
        } else {
            stk.push(stoi(t));
        }
    }
    return stk.top();
}
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **C++**: `pop()` is void! Always `top()` before `pop()`. |
| 2 | **Java**: Prefer `ArrayDeque` over `Stack` class (not synchronized, faster). |
| 3 | **Both**: Monotonic stack pattern is very common — learn it well! |
| 4 | **Both**: Stack is used internally for **recursion** (call stack). |
| 5 | **Both**: If you need min/max in O(1), maintain a parallel stack. |

---

## 🎯 Must-Practice Interview Questions

1. Valid Parentheses
2. Min Stack
3. Evaluate Reverse Polish Notation
4. Daily Temperatures (Monotonic Stack)
5. Next Greater Element
6. Largest Rectangle in Histogram
7. Trapping Rain Water (stack approach)
8. Implement Queue using Stacks
9. Decode String
10. Asteroid Collision

---

[← Prev: Linked Lists](../03-Linked-Lists/README.md) | [Back to Main](../README.md) | [Next: Queues →](../05-Queues/README.md)
