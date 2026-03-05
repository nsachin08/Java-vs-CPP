# 👆 Two Pointers & Sliding Window — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What are These Patterns?

### Two Pointers
Use **two indices** (usually `left` and `right`) to traverse a collection. Reduces O(n²) brute force to O(n).

**Types:**
1. **Opposite direction** — `left` at start, `right` at end (sorted arrays, palindromes)
2. **Same direction** — Both move forward (fast/slow, linked lists)

### Sliding Window
A special case of two pointers where you maintain a **window** [left, right] that expands/shrinks to find optimal subarray/substring.

**Types:**
1. **Fixed-size window** — Window size `k` is given
2. **Variable-size window** — Find min/max window satisfying a condition

---

## 📝 Two Pointer Patterns

### Pattern 1: Opposite Direction (Sorted Array)

#### Two Sum II (Sorted Array)
```java
// Java
public int[] twoSum(int[] numbers, int target) {
    int left = 0, right = numbers.length - 1;
    while (left < right) {
        int sum = numbers[left] + numbers[right];
        if (sum == target) return new int[]{left + 1, right + 1};
        else if (sum < target) left++;
        else right--;
    }
    return new int[]{};
}
```
```cpp
// C++
vector<int> twoSum(vector<int>& numbers, int target) {
    int left = 0, right = numbers.size() - 1;
    while (left < right) {
        int sum = numbers[left] + numbers[right];
        if (sum == target) return {left + 1, right + 1};
        else if (sum < target) left++;
        else right--;
    }
    return {};
}
```

#### 3Sum
```java
// Java
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();
    
    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue; // skip duplicates
        int left = i + 1, right = nums.length - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left+1]) left++;
                while (left < right && nums[right] == nums[right-1]) right--;
                left++; right--;
            } else if (sum < 0) left++;
            else right--;
        }
    }
    return result;
}
```
```cpp
// C++
vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    
    for (int i = 0; i < (int)nums.size() - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue;
        int left = i + 1, right = nums.size() - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                result.push_back({nums[i], nums[left], nums[right]});
                while (left < right && nums[left] == nums[left+1]) left++;
                while (left < right && nums[right] == nums[right-1]) right--;
                left++; right--;
            } else if (sum < 0) left++;
            else right--;
        }
    }
    return result;
}
```

#### Container With Most Water
```java
// Java
public int maxArea(int[] height) {
    int left = 0, right = height.length - 1;
    int maxWater = 0;
    while (left < right) {
        int water = Math.min(height[left], height[right]) * (right - left);
        maxWater = Math.max(maxWater, water);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxWater;
}
```
```cpp
// C++
int maxArea(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int maxWater = 0;
    while (left < right) {
        int water = min(height[left], height[right]) * (right - left);
        maxWater = max(maxWater, water);
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxWater;
}
```

### Pattern 2: Same Direction (Fast/Slow)

#### Remove Duplicates from Sorted Array
```java
// Java
public int removeDuplicates(int[] nums) {
    int slow = 0;
    for (int fast = 1; fast < nums.length; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    return slow + 1;
}
```
```cpp
// C++
int removeDuplicates(vector<int>& nums) {
    int slow = 0;
    for (int fast = 1; fast < nums.size(); fast++) {
        if (nums[fast] != nums[slow]) {
            nums[++slow] = nums[fast];
        }
    }
    return slow + 1;
}
```

#### Move Zeroes
```java
// Java
public void moveZeroes(int[] nums) {
    int slow = 0;
    for (int fast = 0; fast < nums.length; fast++) {
        if (nums[fast] != 0) {
            int temp = nums[slow]; nums[slow] = nums[fast]; nums[fast] = temp;
            slow++;
        }
    }
}
```
```cpp
// C++
void moveZeroes(vector<int>& nums) {
    int slow = 0;
    for (int fast = 0; fast < nums.size(); fast++) {
        if (nums[fast] != 0)
            swap(nums[slow++], nums[fast]);
    }
}
```

---

## 📝 Sliding Window Patterns

### Template: Variable-Size Window
```java
// Java
int slidingWindow(String s) {
    int left = 0, result = 0;
    // data structure to track window state (map, set, count, etc.)
    
    for (int right = 0; right < s.length(); right++) {
        // 1. Expand: add s[right] to window
        
        // 2. Shrink: while window is invalid
        while (/* window is invalid */) {
            // remove s[left] from window
            left++;
        }
        
        // 3. Update result
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```

### 1. Longest Substring Without Repeating Characters
```java
// Java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> map = new HashMap<>(); // char → last index
    int left = 0, maxLen = 0;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (map.containsKey(c) && map.get(c) >= left)
            left = map.get(c) + 1;
        map.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}
```
```cpp
// C++
int lengthOfLongestSubstring(string s) {
    unordered_map<char, int> mp;
    int left = 0, maxLen = 0;
    
    for (int right = 0; right < s.size(); right++) {
        if (mp.count(s[right]) && mp[s[right]] >= left)
            left = mp[s[right]] + 1;
        mp[s[right]] = right;
        maxLen = max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

### 2. Minimum Window Substring
```java
// Java — Find smallest window in s containing all chars of t
public String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    
    int left = 0, minLen = Integer.MAX_VALUE, minStart = 0;
    int required = t.length();
    
    for (int right = 0; right < s.length(); right++) {
        if (need[s.charAt(right)] > 0) required--;
        need[s.charAt(right)]--;
        
        while (required == 0) { // window is valid
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minStart = left;
            }
            need[s.charAt(left)]++;
            if (need[s.charAt(left)] > 0) required++;
            left++;
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(minStart, minStart + minLen);
}
```
```cpp
// C++
string minWindow(string s, string t) {
    int need[128] = {};
    for (char c : t) need[c]++;
    
    int left = 0, minLen = INT_MAX, minStart = 0;
    int required = t.size();
    
    for (int right = 0; right < s.size(); right++) {
        if (need[s[right]] > 0) required--;
        need[s[right]]--;
        
        while (required == 0) {
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minStart = left;
            }
            need[s[left]]++;
            if (need[s[left]] > 0) required++;
            left++;
        }
    }
    return minLen == INT_MAX ? "" : s.substr(minStart, minLen);
}
```

### 3. Fixed-Size: Maximum Sum Subarray of Size K
```java
// Java
int maxSumSubarray(int[] nums, int k) {
    int windowSum = 0, maxSum = 0;
    for (int i = 0; i < nums.length; i++) {
        windowSum += nums[i];
        if (i >= k) windowSum -= nums[i - k]; // slide window
        if (i >= k - 1) maxSum = Math.max(maxSum, windowSum);
    }
    return maxSum;
}
```
```cpp
// C++
int maxSumSubarray(vector<int>& nums, int k) {
    int windowSum = 0, maxSum = 0;
    for (int i = 0; i < nums.size(); i++) {
        windowSum += nums[i];
        if (i >= k) windowSum -= nums[i - k];
        if (i >= k - 1) maxSum = max(maxSum, windowSum);
    }
    return maxSum;
}
```

### 4. Longest Repeating Character Replacement
```java
// Java
public int characterReplacement(String s, int k) {
    int[] count = new int[26];
    int left = 0, maxCount = 0, result = 0;
    
    for (int right = 0; right < s.length(); right++) {
        count[s.charAt(right) - 'A']++;
        maxCount = Math.max(maxCount, count[s.charAt(right) - 'A']);
        
        // Window size - most frequent char count > k → shrink
        if (right - left + 1 - maxCount > k) {
            count[s.charAt(left) - 'A']--;
            left++;
        }
        result = Math.max(result, right - left + 1);
    }
    return result;
}
```
```cpp
// C++
int characterReplacement(string s, int k) {
    int count[26] = {};
    int left = 0, maxCount = 0, result = 0;
    
    for (int right = 0; right < s.size(); right++) {
        count[s[right] - 'A']++;
        maxCount = max(maxCount, count[s[right] - 'A']);
        
        if (right - left + 1 - maxCount > k) {
            count[s[left] - 'A']--;
            left++;
        }
        result = max(result, right - left + 1);
    }
    return result;
}
```

---

## 📊 Pattern Decision Guide

| Signal | Pattern |
|--------|---------|
| Sorted array + find pair | Two Pointers (opposite) |
| In-place array manipulation | Two Pointers (same direction) |
| Linked list cycle/middle | Two Pointers (fast/slow) |
| Subarray/substring + condition | Sliding Window |
| Maximum/minimum + contiguous | Sliding Window |
| Fixed window size k | Fixed Sliding Window |
| "At most K distinct" | Variable Sliding Window |

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Two pointers on sorted arrays → O(n). Much better than O(n²) brute force! |
| 2 | **Both**: Sliding window = expand right, shrink left. Never move left past right! |
| 3 | **Both**: For "at most K" problems, use window with `right - left + 1 - maxFreq > k`. |
| 4 | **Both**: Track window state with `int[26]` (letters) or `int[128]` (ASCII). |
| 5 | **C++**: Watch `nums.size() - 1` underflow when `nums` is empty (unsigned!). |
| 6 | **Both**: The sliding window only works for problems with **monotonic** property. |

---

## 🎯 Must-Practice Interview Questions

### Two Pointers
1. Two Sum II (Sorted)
2. 3Sum
3. Container With Most Water
4. Trapping Rain Water
5. Remove Duplicates from Sorted Array
6. Move Zeroes
7. Sort Colors (Dutch National Flag)
8. Valid Palindrome

### Sliding Window
9. Longest Substring Without Repeating Characters
10. Minimum Window Substring
11. Longest Repeating Character Replacement
12. Permutation in String
13. Fruit Into Baskets
14. Minimum Size Subarray Sum
15. Sliding Window Maximum (with deque)

---

[← Prev: Graph Algorithms](../15-Graph-Algorithms/README.md) | [Back to Main](../README.md) | [Next: Greedy Algorithms →](../17-Greedy-Algorithms/README.md)
