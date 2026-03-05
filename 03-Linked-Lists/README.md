# 🔗 Linked Lists — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Linked List?

A **linked list** is a linear data structure where each element (node) contains a **value** and a **pointer/reference** to the next node. Unlike arrays, elements are **not stored contiguously** in memory.

### Types
- **Singly Linked List** — Each node points to the next node
- **Doubly Linked List** — Each node points to both next and previous
- **Circular Linked List** — Last node points back to the first

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Built-in | `LinkedList<E>` (doubly linked) | `std::list<T>` (doubly linked) |
| Singly linked | No built-in (manual) | `std::forward_list<T>` (C++11) |
| Memory | Garbage collected | Manual or smart pointers |
| Node definition | Class with references | Struct/class with pointers |
| Null check | `node == null` | `node == nullptr` |

---

## 📝 Node Definition (Custom Implementation)

### Singly Linked List Node
```java
// Java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) {
        this.val = val;
        this.next = null;
    }
}
```
```cpp
// C++
struct ListNode {
    int val;
    ListNode* next;
    ListNode(int val) : val(val), next(nullptr) {}
};
```

### Doubly Linked List Node
```java
// Java
class DListNode {
    int val;
    DListNode prev, next;
    DListNode(int val) {
        this.val = val;
        this.prev = null;
        this.next = null;
    }
}
```
```cpp
// C++
struct DListNode {
    int val;
    DListNode* prev;
    DListNode* next;
    DListNode(int val) : val(val), prev(nullptr), next(nullptr) {}
};
```

---

## 🔧 Using Built-in Linked List

### Java `LinkedList`
```java
import java.util.LinkedList;

LinkedList<Integer> list = new LinkedList<>();

// Add
list.add(10);                  // add to end        O(1)
list.addFirst(5);              // add to front       O(1)
list.addLast(15);              // add to end         O(1)
list.add(1, 20);               // add at index       O(n)

// Access
int first = list.getFirst();   // O(1)
int last = list.getLast();     // O(1)
int val = list.get(2);        // O(n)

// Remove
list.removeFirst();            // O(1)
list.removeLast();             // O(1)
list.remove(Integer.valueOf(20)); // by value O(n)

// Size & Check
list.size();
list.isEmpty();
list.contains(10);             // O(n)
```

### C++ `std::list`
```cpp
#include <list>

std::list<int> lst;

// Add
lst.push_back(10);             // add to end         O(1)
lst.push_front(5);             // add to front       O(1)
auto it = lst.begin();
std::advance(it, 1);
lst.insert(it, 20);            // add at position    O(1) insert + O(n) traversal

// Access
int first = lst.front();       // O(1)
int last = lst.back();         // O(1)
// No random access! Must iterate    O(n)

// Remove
lst.pop_front();               // O(1)
lst.pop_back();                // O(1)
lst.remove(20);                // remove all occurrences by value O(n)

// Size & Check
lst.size();
lst.empty();
```

---

## 🛠️ Common Operations (Manual Implementation)

### Insert at Head
```java
// Java
public ListNode insertAtHead(ListNode head, int val) {
    ListNode newNode = new ListNode(val);
    newNode.next = head;
    return newNode;  // new head
}
```
```cpp
// C++
ListNode* insertAtHead(ListNode* head, int val) {
    ListNode* newNode = new ListNode(val);
    newNode->next = head;
    return newNode;  // new head
}
```

### Insert at Tail
```java
// Java
public ListNode insertAtTail(ListNode head, int val) {
    ListNode newNode = new ListNode(val);
    if (head == null) return newNode;
    ListNode curr = head;
    while (curr.next != null) curr = curr.next;
    curr.next = newNode;
    return head;
}
```
```cpp
// C++
ListNode* insertAtTail(ListNode* head, int val) {
    ListNode* newNode = new ListNode(val);
    if (!head) return newNode;
    ListNode* curr = head;
    while (curr->next) curr = curr->next;
    curr->next = newNode;
    return head;
}
```

### Delete a Node by Value
```java
// Java
public ListNode deleteNode(ListNode head, int val) {
    if (head == null) return null;
    if (head.val == val) return head.next;
    ListNode curr = head;
    while (curr.next != null && curr.next.val != val)
        curr = curr.next;
    if (curr.next != null) curr.next = curr.next.next;
    return head;
}
```
```cpp
// C++
ListNode* deleteNode(ListNode* head, int val) {
    if (!head) return nullptr;
    if (head->val == val) {
        ListNode* temp = head->next;
        delete head;  // free memory!
        return temp;
    }
    ListNode* curr = head;
    while (curr->next && curr->next->val != val)
        curr = curr->next;
    if (curr->next) {
        ListNode* temp = curr->next;
        curr->next = curr->next->next;
        delete temp;  // free memory!
    }
    return head;
}
```

### Traverse / Print
```java
// Java
public void printList(ListNode head) {
    ListNode curr = head;
    while (curr != null) {
        System.out.print(curr.val + " -> ");
        curr = curr.next;
    }
    System.out.println("null");
}
```
```cpp
// C++
void printList(ListNode* head) {
    ListNode* curr = head;
    while (curr) {
        std::cout << curr->val << " -> ";
        curr = curr->next;
    }
    std::cout << "nullptr" << std::endl;
}
```

---

## 📊 Time Complexity

| Operation | Singly Linked | Doubly Linked |
|-----------|--------------|---------------|
| Access by index | O(n) | O(n) |
| Insert at head | O(1) | O(1) |
| Insert at tail | O(n)* | O(1)** |
| Insert at middle | O(n) | O(n) |
| Delete head | O(1) | O(1) |
| Delete tail | O(n) | O(1)** |
| Search | O(n) | O(n) |

> *O(1) if you maintain a tail pointer  
> **Doubly linked has O(1) tail operations because of prev pointer

---

## 🔥 Common Interview Patterns

### 1. Reverse a Linked List
```java
// Java
public ListNode reverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```
```cpp
// C++
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;
    ListNode* curr = head;
    while (curr) {
        ListNode* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

### 2. Detect Cycle (Floyd's Tortoise & Hare)
```java
// Java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```
```cpp
// C++
bool hasCycle(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return true;
    }
    return false;
}
```

### 3. Find Middle Node
```java
// Java
public ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```
```cpp
// C++
ListNode* middleNode(ListNode* head) {
    ListNode* slow = head;
    ListNode* fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;
}
```

### 4. Merge Two Sorted Lists
```java
// Java
public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode curr = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) { curr.next = l1; l1 = l1.next; }
        else { curr.next = l2; l2 = l2.next; }
        curr = curr.next;
    }
    curr.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```
```cpp
// C++
ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
    ListNode dummy(0);
    ListNode* curr = &dummy;
    while (l1 && l2) {
        if (l1->val <= l2->val) { curr->next = l1; l1 = l1->next; }
        else { curr->next = l2; l2 = l2->next; }
        curr = curr->next;
    }
    curr->next = l1 ? l1 : l2;
    return dummy.next;
}
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **C++**: Always `delete` removed nodes to prevent memory leaks! |
| 2 | **Both**: Use a **dummy head node** to simplify edge cases (empty list, single node). |
| 3 | **Both**: The **slow/fast pointer** technique solves many problems (cycle, middle, nth from end). |
| 4 | **Java**: No need to worry about memory; GC handles it. |
| 5 | **Both**: Always handle `null`/`nullptr` cases first. |
| 6 | **Both**: Draw the pointers on paper before coding pointer manipulation! |

---

## 🎯 Must-Practice Interview Questions

1. Reverse Linked List
2. Detect Cycle in Linked List
3. Merge Two Sorted Lists
4. Remove Nth Node From End
5. Find Middle of Linked List
6. Palindrome Linked List
7. Intersection of Two Linked Lists
8. Reverse Nodes in k-Group
9. LRU Cache (uses Doubly Linked List + HashMap)
10. Copy List with Random Pointer

---

[← Prev: Strings](../02-Strings/README.md) | [Back to Main](../README.md) | [Next: Stacks →](../04-Stacks/README.md)
