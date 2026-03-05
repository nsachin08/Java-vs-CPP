# 🔍 Binary Search — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is Binary Search?

**Binary Search** is a divide-and-conquer algorithm that finds a target in a **sorted** array by repeatedly halving the search space. Time: **O(log n)**.

### Key Requirement
- The array/range must be **sorted** (or follow a monotonic property)

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Built-in | `Arrays.binarySearch()` | `std::lower_bound()`, `std::upper_bound()`, `std::binary_search()` |
| Return (not found) | negative insertion point | iterator to end / bool false |
| Collections | `Collections.binarySearch()` | Same STL functions |

---

## 📝 Standard Binary Search

### Find Exact Target
```java
// Java
int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;  // avoid overflow!
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;  // not found
}
```
```cpp
// C++
int binarySearch(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

---

## 🛠️ Binary Search Variations (CRITICAL for Interviews!)

### 1. Find First Occurrence (Lower Bound)
> First position where `arr[mid] >= target`

```java
// Java
int lowerBound(int[] arr, int target) {
    int left = 0, right = arr.length; // NOTE: right = length (not length-1)
    while (left < right) {            // NOTE: < not <=
        int mid = left + (right - left) / 2;
        if (arr[mid] < target) left = mid + 1;
        else right = mid;             // don't skip mid, it could be the answer
    }
    return left;  // first index where arr[i] >= target
}
```
```cpp
// C++
int lowerBound(vector<int>& arr, int target) {
    int left = 0, right = arr.size();
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] < target) left = mid + 1;
        else right = mid;
    }
    return left;
}
// OR: use STL
auto it = std::lower_bound(arr.begin(), arr.end(), target);
int idx = it - arr.begin();
```

### 2. Find Last Occurrence (Upper Bound - 1)
> Last position where `arr[mid] <= target`

```java
// Java
int upperBound(int[] arr, int target) {
    int left = 0, right = arr.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] <= target) left = mid + 1;
        else right = mid;
    }
    return left;  // first index where arr[i] > target
    // Last occurrence of target = left - 1
}
```
```cpp
// C++
// STL:
auto it = std::upper_bound(arr.begin(), arr.end(), target);
// Last occurrence of target: (it - 1) if it != arr.begin() && *(it-1) == target
```

### 3. Find First & Last Position of Element
```java
// Java
public int[] searchRange(int[] nums, int target) {
    int first = lowerBound(nums, target);
    if (first == nums.length || nums[first] != target) return new int[]{-1, -1};
    int last = lowerBound(nums, target + 1) - 1;
    return new int[]{first, last};
}
```
```cpp
// C++
vector<int> searchRange(vector<int>& nums, int target) {
    auto lo = lower_bound(nums.begin(), nums.end(), target);
    if (lo == nums.end() || *lo != target) return {-1, -1};
    auto hi = upper_bound(nums.begin(), nums.end(), target);
    return {(int)(lo - nums.begin()), (int)(hi - nums.begin() - 1)};
}
```

---

## 📋 Built-in Binary Search

### Java
```java
int[] arr = {1, 3, 5, 7, 9};

// Returns index if found, or -(insertion point) - 1 if not found
int idx = Arrays.binarySearch(arr, 5);       // 2
int idx2 = Arrays.binarySearch(arr, 4);      // -3 (would be inserted at index 2)

// For List
List<Integer> list = Arrays.asList(1, 3, 5, 7, 9);
int idx3 = Collections.binarySearch(list, 5); // 2
```

### C++
```cpp
vector<int> arr = {1, 3, 5, 7, 9};

// Check existence
bool found = std::binary_search(arr.begin(), arr.end(), 5); // true

// Lower bound: first element >= target
auto it = std::lower_bound(arr.begin(), arr.end(), 4);  // points to 5
int idx = it - arr.begin();  // 2

// Upper bound: first element > target
auto it2 = std::upper_bound(arr.begin(), arr.end(), 5); // points to 7

// Count occurrences
auto range = std::equal_range(arr.begin(), arr.end(), 5);
int count = range.second - range.first;
```

---

## 🔥 Common Interview Patterns

### 1. Search in Rotated Sorted Array
```java
// Java
public int search(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        
        if (nums[left] <= nums[mid]) { // left half is sorted
            if (nums[left] <= target && target < nums[mid])
                right = mid - 1;
            else
                left = mid + 1;
        } else { // right half is sorted
            if (nums[mid] < target && target <= nums[right])
                left = mid + 1;
            else
                right = mid - 1;
        }
    }
    return -1;
}
```
```cpp
// C++
int search(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        
        if (nums[left] <= nums[mid]) {
            if (nums[left] <= target && target < nums[mid])
                right = mid - 1;
            else
                left = mid + 1;
        } else {
            if (nums[mid] < target && target <= nums[right])
                left = mid + 1;
            else
                right = mid - 1;
        }
    }
    return -1;
}
```

### 2. Find Minimum in Rotated Sorted Array
```java
// Java
public int findMin(int[] nums) {
    int left = 0, right = nums.length - 1;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right])
            left = mid + 1;
        else
            right = mid;
    }
    return nums[left];
}
```
```cpp
// C++
int findMin(vector<int>& nums) {
    int left = 0, right = nums.size() - 1;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right])
            left = mid + 1;
        else
            right = mid;
    }
    return nums[left];
}
```

### 3. Binary Search on Answer (Koko Eating Bananas)
```java
// Java — "What is the minimum speed to eat all bananas in h hours?"
public int minEatingSpeed(int[] piles, int h) {
    int left = 1, right = Arrays.stream(piles).max().getAsInt();
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (canFinish(piles, mid, h))
            right = mid;
        else
            left = mid + 1;
    }
    return left;
}
boolean canFinish(int[] piles, int speed, int h) {
    int hours = 0;
    for (int pile : piles) hours += (pile + speed - 1) / speed; // ceil division
    return hours <= h;
}
```
```cpp
// C++
int minEatingSpeed(vector<int>& piles, int h) {
    int left = 1, right = *max_element(piles.begin(), piles.end());
    while (left < right) {
        int mid = left + (right - left) / 2;
        long hours = 0;
        for (int p : piles) hours += (p + mid - 1) / mid;
        if (hours <= h) right = mid;
        else left = mid + 1;
    }
    return left;
}
```

### 4. Search a 2D Matrix
```java
// Java
public boolean searchMatrix(int[][] matrix, int target) {
    int m = matrix.length, n = matrix[0].length;
    int left = 0, right = m * n - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        int val = matrix[mid / n][mid % n]; // convert 1D index to 2D
        if (val == target) return true;
        else if (val < target) left = mid + 1;
        else right = mid - 1;
    }
    return false;
}
```
```cpp
// C++
bool searchMatrix(vector<vector<int>>& matrix, int target) {
    int m = matrix.size(), n = matrix[0].size();
    int left = 0, right = m * n - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        int val = matrix[mid / n][mid % n];
        if (val == target) return true;
        else if (val < target) left = mid + 1;
        else right = mid - 1;
    }
    return false;
}
```

---

## 📊 Binary Search Templates

### Template 1: `left <= right` (find exact match)
```
- Initialize: left = 0, right = n-1
- Loop: while (left <= right)
- Return: mid when found, -1 when not
```

### Template 2: `left < right` (find boundary / minimum valid)
```
- Initialize: left = 0, right = n (or max possible)
- Loop: while (left < right)
- Shrink: right = mid (keep mid as candidate) or left = mid + 1
- Return: left (converges to answer)
```

### Template 3: Binary Search on Answer
```
- Define search space: [min_possible, max_possible]
- Check feasibility at mid
- Shrink space based on feasibility
- Great for: "Find minimum X such that condition is satisfied"
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Use `mid = left + (right - left) / 2` to avoid integer overflow! |
| 2 | **Both**: Know the difference between `left <= right` and `left < right` templates. |
| 3 | **Both**: "Binary Search on Answer" is a HUGE pattern — many problems use it. |
| 4 | **C++**: `lower_bound` returns iterator, not index. Convert: `it - vec.begin()`. |
| 5 | **Java**: `Arrays.binarySearch()` returns `-(insertion point) - 1` if not found. |
| 6 | **Both**: Binary search works on any **monotonic** function, not just sorted arrays! |
| 7 | **Both**: Off-by-one errors are the #1 bug. Be very careful with boundaries! |

---

## 🎯 Must-Practice Interview Questions

1. Binary Search (basic)
2. Search in Rotated Sorted Array
3. Find First and Last Position
4. Find Minimum in Rotated Array
5. Search a 2D Matrix
6. Koko Eating Bananas
7. Median of Two Sorted Arrays
8. Find Peak Element
9. Capacity to Ship Packages in D Days
10. Split Array Largest Sum

---

[← Prev: Sorting](../11-Sorting-Algorithms/README.md) | [Back to Main](../README.md) | [Next: Recursion & Backtracking →](../13-Recursion-Backtracking/README.md)
