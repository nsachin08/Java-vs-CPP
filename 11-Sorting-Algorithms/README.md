# 🔃 Sorting Algorithms — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 Overview

| Algorithm | Best | Average | Worst | Space | Stable? | Notes |
|-----------|------|---------|-------|-------|---------|-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ | Simple, rarely used |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | ❌ | Simple, rarely used |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ | Good for small/nearly sorted |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | Divide & conquer, guaranteed |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | Fastest in practice |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | In-place, not cache friendly |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ | Only for integers in range k |
| Radix Sort | O(d·(n+k)) | O(d·(n+k)) | O(d·(n+k)) | O(n+k) | ✅ | d = digits, k = base |

> **Stable** = Equal elements maintain their relative order

---

## ⚡ Built-in Sorting

### Java
```java
// Primitive array — uses Dual-Pivot Quicksort (not stable for primitives)
int[] arr = {5, 3, 8, 1, 2};
Arrays.sort(arr);                            // ascending
Arrays.sort(arr, 0, 3);                     // sort range [0, 3)

// Object array — uses TimSort (stable, merge sort variant)
Integer[] arr2 = {5, 3, 8, 1, 2};
Arrays.sort(arr2, Collections.reverseOrder());  // descending
Arrays.sort(arr2, (a, b) -> a - b);            // custom comparator

// ArrayList — uses TimSort (stable)
List<Integer> list = new ArrayList<>(Arrays.asList(5, 3, 8, 1, 2));
Collections.sort(list);                      // ascending
list.sort(Comparator.reverseOrder());        // descending

// Sort by custom field
List<int[]> intervals = ...;
intervals.sort((a, b) -> a[0] - b[0]);      // sort by first element
// Safer: intervals.sort(Comparator.comparingInt(a -> a[0]));

// Sort by multiple fields
students.sort(Comparator.comparing(Student::getGrade)
                         .thenComparing(Student::getName));
```

### C++
```cpp
#include <algorithm>

// Array
int arr[] = {5, 3, 8, 1, 2};
std::sort(arr, arr + 5);                     // ascending (IntroSort)
std::sort(arr, arr + 5, std::greater<int>()); // descending

// Vector
std::vector<int> vec = {5, 3, 8, 1, 2};
std::sort(vec.begin(), vec.end());           // ascending
std::sort(vec.begin(), vec.end(), greater<>()); // descending

// Custom comparator (lambda)
std::sort(vec.begin(), vec.end(), [](int a, int b) { return a > b; });

// Sort pairs by second element
vector<pair<int,int>> v;
sort(v.begin(), v.end(), [](auto& a, auto& b) { return a.second < b.second; });

// Stable sort (preserves relative order of equal elements)
std::stable_sort(vec.begin(), vec.end());

// Partial sort (only sort first k elements)
std::partial_sort(vec.begin(), vec.begin() + k, vec.end());

// Nth element (partition around nth element — O(n) average)
std::nth_element(vec.begin(), vec.begin() + k, vec.end());
```

> **Java**: `Arrays.sort()` for primitives = QuickSort (unstable), for objects = TimSort (stable)  
> **C++**: `std::sort()` = IntroSort (QuickSort + HeapSort + InsertionSort), unstable. Use `stable_sort()` for stability.

---

## 📝 Algorithm Implementations

### 1. Bubble Sort — O(n²)
```java
// Java
void bubbleSort(int[] arr) {
    int n = arr.length;
    for (int i = 0; i < n - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < n - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j]; arr[j] = arr[j+1]; arr[j+1] = temp;
                swapped = true;
            }
        }
        if (!swapped) break;  // optimization: already sorted
    }
}
```
```cpp
// C++
void bubbleSort(vector<int>& arr) {
    int n = arr.size();
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;
        for (int j = 0; j < n - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                swap(arr[j], arr[j + 1]);
                swapped = true;
            }
        }
        if (!swapped) break;
    }
}
```

### 2. Selection Sort — O(n²)
```java
// Java
void selectionSort(int[] arr) {
    int n = arr.length;
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++)
            if (arr[j] < arr[minIdx]) minIdx = j;
        int temp = arr[i]; arr[i] = arr[minIdx]; arr[minIdx] = temp;
    }
}
```
```cpp
// C++
void selectionSort(vector<int>& arr) {
    int n = arr.size();
    for (int i = 0; i < n - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < n; j++)
            if (arr[j] < arr[minIdx]) minIdx = j;
        swap(arr[i], arr[minIdx]);
    }
}
```

### 3. Insertion Sort — O(n²) worst, O(n) best
```java
// Java
void insertionSort(int[] arr) {
    for (int i = 1; i < arr.length; i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
```
```cpp
// C++
void insertionSort(vector<int>& arr) {
    for (int i = 1; i < arr.size(); i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
```

### 4. Merge Sort — O(n log n) guaranteed ⭐
```java
// Java
void mergeSort(int[] arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}

void merge(int[] arr, int left, int mid, int right) {
    int[] temp = new int[right - left + 1];
    int i = left, j = mid + 1, k = 0;
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) temp[k++] = arr[i++];
        else temp[k++] = arr[j++];
    }
    while (i <= mid) temp[k++] = arr[i++];
    while (j <= right) temp[k++] = arr[j++];
    System.arraycopy(temp, 0, arr, left, temp.length);
}
```
```cpp
// C++
void mergeSort(vector<int>& arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}

void merge(vector<int>& arr, int left, int mid, int right) {
    vector<int> temp;
    int i = left, j = mid + 1;
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) temp.push_back(arr[i++]);
        else temp.push_back(arr[j++]);
    }
    while (i <= mid) temp.push_back(arr[i++]);
    while (j <= right) temp.push_back(arr[j++]);
    for (int k = 0; k < temp.size(); k++)
        arr[left + k] = temp[k];
}
```

### 5. Quick Sort — O(n log n) average ⭐
```java
// Java
void quickSort(int[] arr, int low, int high) {
    if (low >= high) return;
    int pivot = partition(arr, low, high);
    quickSort(arr, low, pivot - 1);
    quickSort(arr, pivot + 1, high);
}

int partition(int[] arr, int low, int high) {
    int pivot = arr[high];  // last element as pivot
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            int temp = arr[i]; arr[i] = arr[j]; arr[j] = temp;
        }
    }
    int temp = arr[i+1]; arr[i+1] = arr[high]; arr[high] = temp;
    return i + 1;
}
```
```cpp
// C++
void quickSort(vector<int>& arr, int low, int high) {
    if (low >= high) return;
    int pivot = partition(arr, low, high);
    quickSort(arr, low, pivot - 1);
    quickSort(arr, pivot + 1, high);
}

int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot)
            swap(arr[++i], arr[j]);
    }
    swap(arr[i + 1], arr[high]);
    return i + 1;
}
```

### 6. Heap Sort — O(n log n)
```java
// Java
void heapSort(int[] arr) {
    int n = arr.length;
    // Build max heap
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i);
    // Extract elements
    for (int i = n - 1; i > 0; i--) {
        int temp = arr[0]; arr[0] = arr[i]; arr[i] = temp;
        heapify(arr, i, 0);
    }
}

void heapify(int[] arr, int n, int i) {
    int largest = i;
    int left = 2 * i + 1, right = 2 * i + 2;
    if (left < n && arr[left] > arr[largest]) largest = left;
    if (right < n && arr[right] > arr[largest]) largest = right;
    if (largest != i) {
        int temp = arr[i]; arr[i] = arr[largest]; arr[largest] = temp;
        heapify(arr, n, largest);
    }
}
```
```cpp
// C++
void heapSort(vector<int>& arr) {
    int n = arr.size();
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i);
    for (int i = n - 1; i > 0; i--) {
        swap(arr[0], arr[i]);
        heapify(arr, i, 0);
    }
}

void heapify(vector<int>& arr, int n, int i) {
    int largest = i;
    int left = 2 * i + 1, right = 2 * i + 2;
    if (left < n && arr[left] > arr[largest]) largest = left;
    if (right < n && arr[right] > arr[largest]) largest = right;
    if (largest != i) {
        swap(arr[i], arr[largest]);
        heapify(arr, n, largest);
    }
}
```

### 7. Counting Sort — O(n + k)
```java
// Java
void countingSort(int[] arr) {
    int max = Arrays.stream(arr).max().orElse(0);
    int[] count = new int[max + 1];
    for (int num : arr) count[num]++;
    int idx = 0;
    for (int i = 0; i <= max; i++)
        while (count[i]-- > 0) arr[idx++] = i;
}
```
```cpp
// C++
void countingSort(vector<int>& arr) {
    int maxVal = *max_element(arr.begin(), arr.end());
    vector<int> count(maxVal + 1, 0);
    for (int num : arr) count[num]++;
    int idx = 0;
    for (int i = 0; i <= maxVal; i++)
        while (count[i]-- > 0) arr[idx++] = i;
}
```

---

## 🧭 When to Use Which?

| Scenario | Best Choice |
|----------|------------|
| Small array (< 50) | Insertion Sort |
| Nearly sorted | Insertion Sort |
| Need guaranteed O(n log n) | Merge Sort |
| General purpose (fastest avg) | Quick Sort |
| Memory constrained | Heap Sort / Quick Sort |
| Need stability | Merge Sort |
| Integers in small range | Counting Sort |
| Interview default | Just use `Arrays.sort()` / `std::sort()` |

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Interview**: Know Merge Sort and Quick Sort well — they're asked most often. |
| 2 | **Quick Sort**: Worst case O(n²) happens with sorted input and bad pivot. Use random pivot! |
| 3 | **Merge Sort**: Stable but needs O(n) extra space. |
| 4 | **Java**: `Arrays.sort()` uses different algorithms for primitives vs objects. |
| 5 | **C++**: `std::sort` is not stable. Use `std::stable_sort` when needed. |
| 6 | **Both**: Know the mid calculation: `mid = left + (right - left) / 2` to avoid overflow. |
| 7 | **Both**: Counting sort only works for non-negative integers in a known range. |

---

## 🎯 Must-Practice Interview Questions

1. Sort an Array (implement merge sort / quick sort)
2. Merge Intervals
3. Sort Colors (Dutch National Flag — 3-way partition)
4. Kth Largest Element (Quick Select)
5. Top K Frequent Elements
6. Largest Number
7. Meeting Rooms / Meeting Rooms II
8. H-Index
9. Wiggle Sort
10. Count of Smaller Numbers After Self

---

[← Prev: Tries](../10-Tries/README.md) | [Back to Main](../README.md) | [Next: Binary Search →](../12-Binary-Search/README.md)
