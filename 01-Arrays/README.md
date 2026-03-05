# 📦 Arrays — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is an Array?

An **array** is a contiguous block of memory that stores elements of the **same type**. Elements are accessed by **index** in O(1) time.

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Static Array | `int[] arr = new int[5];` | `int arr[5];` |
| Dynamic Array | `ArrayList<Integer>` | `std::vector<int>` |
| Size | `arr.length` / `list.size()` | `sizeof(arr)/sizeof(arr[0])` / `vec.size()` |
| Bounds Check | Yes (throws exception) | No (undefined behavior) |
| Default Values | `0` for int, `null` for objects | Uninitialized (garbage) |
| 2D Array | `int[][] arr = new int[3][4];` | `int arr[3][4];` or `vector<vector<int>>` |

---

## 📝 Declaration & Initialization

### Java
```java
// Static array
int[] arr = new int[5];                    // [0, 0, 0, 0, 0]
int[] arr2 = {1, 2, 3, 4, 5};             // initialized
String[] names = new String[3];           // [null, null, null]

// Dynamic array (ArrayList)
ArrayList<Integer> list = new ArrayList<>();
List<Integer> list2 = new ArrayList<>(Arrays.asList(1, 2, 3));

// 2D Array
int[][] matrix = new int[3][4];
int[][] matrix2 = {{1,2}, {3,4}, {5,6}};
```

### C++
```cpp
// Static array
int arr[5];                                // uninitialized (garbage values)
int arr2[5] = {1, 2, 3, 4, 5};           // initialized
int arr3[5] = {0};                        // all zeros
int arr4[] = {1, 2, 3};                   // size = 3 (auto)

// STL array (fixed size, safer)
#include <array>
std::array<int, 5> arr5 = {1, 2, 3, 4, 5};

// Dynamic array (vector)
#include <vector>
std::vector<int> vec;                      // empty
std::vector<int> vec2(5, 0);              // [0, 0, 0, 0, 0]
std::vector<int> vec3 = {1, 2, 3, 4, 5}; // initialized

// 2D Array
int matrix[3][4];
std::vector<std::vector<int>> mat(3, std::vector<int>(4, 0));
```

---

## 🔧 Common Operations

### Accessing Elements
| Operation | Java | C++ |
|-----------|------|-----|
| Get element | `arr[i]` | `arr[i]` or `vec.at(i)` (bounds-checked) |
| Set element | `arr[i] = val;` | `arr[i] = val;` |
| First element | `arr[0]` | `vec.front()` or `arr[0]` |
| Last element | `arr[arr.length-1]` | `vec.back()` |

### Size / Length
```java
// Java
arr.length          // static array
list.size()         // ArrayList
```
```cpp
// C++
sizeof(arr)/sizeof(arr[0])  // C-style array
vec.size()                   // vector
arr5.size()                  // std::array
```

### Adding Elements (Dynamic Array)
```java
// Java ArrayList
list.add(10);           // add to end        → O(1) amortized
list.add(0, 10);        // add at index 0    → O(n)
```
```cpp
// C++ vector
vec.push_back(10);      // add to end        → O(1) amortized
vec.insert(vec.begin(), 10);  // add at front → O(n)
vec.insert(vec.begin() + i, 10); // at index i → O(n)
```

### Removing Elements (Dynamic Array)
```java
// Java ArrayList
list.remove(list.size() - 1);  // remove last   → O(1)
list.remove(0);                 // remove first  → O(n)
list.remove(Integer.valueOf(5)); // remove by value → O(n)
```
```cpp
// C++ vector
vec.pop_back();                 // remove last   → O(1)
vec.erase(vec.begin());         // remove first  → O(n)
vec.erase(vec.begin() + i);    // remove at index → O(n)
// Remove by value
vec.erase(std::remove(vec.begin(), vec.end(), 5), vec.end()); // O(n)
```

### Sorting
```java
// Java
Arrays.sort(arr);                           // primitive array
Collections.sort(list);                     // ArrayList
list.sort(Comparator.reverseOrder());       // descending
Arrays.sort(arr, 0, 5);                    // sort range [0, 5)
```
```cpp
// C++
#include <algorithm>
std::sort(arr, arr + n);                    // C-style array
std::sort(vec.begin(), vec.end());          // vector ascending
std::sort(vec.begin(), vec.end(), std::greater<int>()); // descending
std::sort(vec.begin(), vec.begin() + 5);   // sort range
```

### Searching
```java
// Java
// Linear search — manual loop O(n)
Arrays.binarySearch(arr, target);           // must be sorted! O(log n)
list.contains(5);                           // O(n)
list.indexOf(5);                            // O(n), returns -1 if not found
```
```cpp
// C++
// Linear search
std::find(vec.begin(), vec.end(), target);  // O(n), returns iterator
// Binary search (must be sorted)
std::binary_search(vec.begin(), vec.end(), target); // returns bool
std::lower_bound(vec.begin(), vec.end(), target);   // returns iterator
```

### Reversing
```java
// Java
Collections.reverse(list);                 // ArrayList
// For arrays: manual swap or use Collections with Arrays.asList
```
```cpp
// C++
std::reverse(vec.begin(), vec.end());
std::reverse(arr, arr + n);
```

### Filling
```java
// Java
Arrays.fill(arr, 0);                       // fill entire array with 0
Arrays.fill(arr, 1, 4, -1);               // fill index [1,4) with -1
```
```cpp
// C++
std::fill(vec.begin(), vec.end(), 0);
memset(arr, 0, sizeof(arr));               // only works for 0 and -1
```

### Copying
```java
// Java
int[] copy = Arrays.copyOf(arr, arr.length);
int[] copy2 = Arrays.copyOfRange(arr, 1, 4); // [1, 4)
int[] copy3 = arr.clone();
```
```cpp
// C++
std::vector<int> copy(vec);                 // copy constructor
std::vector<int> copy2(vec.begin(), vec.begin() + 3);
std::copy(arr, arr + n, arr2);             // C-style
```

---

## 📊 Time Complexity

| Operation | Array | ArrayList / Vector |
|-----------|-------|--------------------|
| Access by index | O(1) | O(1) |
| Search (unsorted) | O(n) | O(n) |
| Search (sorted) | O(log n) | O(log n) |
| Insert at end | — | O(1) amortized |
| Insert at beginning | — | O(n) |
| Delete at end | — | O(1) |
| Delete at beginning | — | O(n) |
| Sort | O(n log n) | O(n log n) |

---

## 🔥 Common Interview Patterns

### 1. Two Sum (HashMap approach)
```java
// Java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement))
            return new int[]{map.get(complement), i};
        map.put(nums[i], i);
    }
    return new int[]{};
}
```
```cpp
// C++
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> mp;
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (mp.count(complement))
            return {mp[complement], i};
        mp[nums[i]] = i;
    }
    return {};
}
```

### 2. Kadane's Algorithm (Max Subarray Sum)
```java
// Java
public int maxSubArray(int[] nums) {
    int maxSum = nums[0], currSum = nums[0];
    for (int i = 1; i < nums.length; i++) {
        currSum = Math.max(nums[i], currSum + nums[i]);
        maxSum = Math.max(maxSum, currSum);
    }
    return maxSum;
}
```
```cpp
// C++
int maxSubArray(vector<int>& nums) {
    int maxSum = nums[0], currSum = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        currSum = max(nums[i], currSum + nums[i]);
        maxSum = max(maxSum, currSum);
    }
    return maxSum;
}
```

### 3. Rotate Array by K positions
```java
// Java
public void rotate(int[] nums, int k) {
    k %= nums.length;
    reverse(nums, 0, nums.length - 1);
    reverse(nums, 0, k - 1);
    reverse(nums, k, nums.length - 1);
}
private void reverse(int[] arr, int l, int r) {
    while (l < r) { int tmp = arr[l]; arr[l++] = arr[r]; arr[r--] = tmp; }
}
```
```cpp
// C++
void rotate(vector<int>& nums, int k) {
    k %= nums.size();
    reverse(nums.begin(), nums.end());
    reverse(nums.begin(), nums.begin() + k);
    reverse(nums.begin() + k, nums.end());
}
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Java**: `int[]` is a primitive array; `Integer[]` is an object array. You can't use `int` in generics. |
| 2 | **C++**: Uninitialized arrays have garbage values. Always initialize! |
| 3 | **Java**: `ArrayList` autoboxes `int` → `Integer` (performance overhead). |
| 4 | **C++**: `vector.size()` returns `size_t` (unsigned). Subtracting can underflow! |
| 5 | **Both**: Sorting then binary search is O(n log n). If you search many times, sort once. |
| 6 | **C++**: Prefer `vector` over raw arrays for safety and flexibility. |
| 7 | **Java**: `Arrays.asList()` returns a fixed-size list (can't add/remove). |

---

## 🎯 Must-Practice Interview Questions

1. Two Sum
2. Best Time to Buy and Sell Stock
3. Maximum Subarray (Kadane's)
4. Merge Sorted Arrays
5. Move Zeroes
6. Rotate Array
7. Contains Duplicate
8. Product of Array Except Self
9. Find Missing Number
10. Next Permutation

---

[← Back to Main](../README.md) | [Next: Strings →](../02-Strings/README.md)
