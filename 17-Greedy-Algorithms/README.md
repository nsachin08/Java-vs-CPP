# 💰 Greedy Algorithms — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Greedy Algorithm?

A **Greedy** algorithm makes the **locally optimal choice** at each step, hoping to reach a **globally optimal** solution.

### Key Properties
1. **Greedy Choice Property** — A global optimum can be reached by choosing the local optimum
2. **Optimal Substructure** — An optimal solution contains optimal solutions to subproblems

### Greedy vs DP
| | Greedy | Dynamic Programming |
|--|--------|-------------------|
| Approach | Make the best choice NOW | Consider ALL possibilities |
| Complexity | Usually O(n log n) or O(n) | Usually O(n²) or O(n·k) |
| Correctness | Must PROVE it works | Always correct (if formulated right) |
| When to use | When greedy choice leads to optimal | When you need to explore all options |

> **Interview tip**: If you can prove greedy works — use it! It's simpler and faster than DP.

---

## 🔥 Classic Greedy Problems

### 1. Activity Selection / Interval Scheduling
> Select maximum number of non-overlapping intervals

**Key insight**: Sort by **end time**, always pick the interval that finishes earliest.

```java
// Java
public int maxNonOverlapping(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]); // sort by end time
    int count = 1, lastEnd = intervals[0][1];
    
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] >= lastEnd) { // no overlap
            count++;
            lastEnd = intervals[i][1];
        }
    }
    return count;
}
```
```cpp
// C++
int maxNonOverlapping(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end(), [](auto& a, auto& b) {
        return a[1] < b[1];
    });
    int count = 1, lastEnd = intervals[0][1];
    
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] >= lastEnd) {
            count++;
            lastEnd = intervals[i][1];
        }
    }
    return count;
}
```

### 2. Merge Intervals
```java
// Java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> a[0] - b[0]); // sort by start
    List<int[]> merged = new ArrayList<>();
    merged.add(intervals[0]);
    
    for (int i = 1; i < intervals.length; i++) {
        int[] last = merged.get(merged.size() - 1);
        if (intervals[i][0] <= last[1]) // overlap
            last[1] = Math.max(last[1], intervals[i][1]);
        else
            merged.add(intervals[i]);
    }
    return merged.toArray(new int[0][]);
}
```
```cpp
// C++
vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> merged = {intervals[0]};
    
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] <= merged.back()[1])
            merged.back()[1] = max(merged.back()[1], intervals[i][1]);
        else
            merged.push_back(intervals[i]);
    }
    return merged;
}
```

### 3. Jump Game
```java
// Java — Can you reach the last index?
public boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.max(maxReach, i + nums[i]);
    }
    return true;
}
```
```cpp
// C++
bool canJump(vector<int>& nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (i > maxReach) return false;
        maxReach = max(maxReach, i + nums[i]);
    }
    return true;
}
```

### 4. Jump Game II (Minimum jumps)
```java
// Java
public int jump(int[] nums) {
    int jumps = 0, currEnd = 0, farthest = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        if (i == currEnd) {
            jumps++;
            currEnd = farthest;
        }
    }
    return jumps;
}
```
```cpp
// C++
int jump(vector<int>& nums) {
    int jumps = 0, currEnd = 0, farthest = 0;
    for (int i = 0; i < nums.size() - 1; i++) {
        farthest = max(farthest, i + nums[i]);
        if (i == currEnd) {
            jumps++;
            currEnd = farthest;
        }
    }
    return jumps;
}
```

### 5. Gas Station
```java
// Java
public int canCompleteCircuit(int[] gas, int[] cost) {
    int totalGas = 0, currGas = 0, start = 0;
    for (int i = 0; i < gas.length; i++) {
        totalGas += gas[i] - cost[i];
        currGas += gas[i] - cost[i];
        if (currGas < 0) {
            start = i + 1;
            currGas = 0;
        }
    }
    return totalGas >= 0 ? start : -1;
}
```
```cpp
// C++
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int totalGas = 0, currGas = 0, start = 0;
    for (int i = 0; i < gas.size(); i++) {
        totalGas += gas[i] - cost[i];
        currGas += gas[i] - cost[i];
        if (currGas < 0) {
            start = i + 1;
            currGas = 0;
        }
    }
    return totalGas >= 0 ? start : -1;
}
```

### 6. Task Scheduler
```java
// Java
public int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    for (char t : tasks) freq[t - 'A']++;
    Arrays.sort(freq);
    
    int maxFreq = freq[25];
    int idleSlots = (maxFreq - 1) * n;
    
    for (int i = 24; i >= 0 && freq[i] > 0; i--) {
        idleSlots -= Math.min(freq[i], maxFreq - 1);
    }
    
    return tasks.length + Math.max(0, idleSlots);
}
```
```cpp
// C++
int leastInterval(vector<char>& tasks, int n) {
    int freq[26] = {};
    for (char t : tasks) freq[t - 'A']++;
    sort(freq, freq + 26);
    
    int maxFreq = freq[25];
    int idleSlots = (maxFreq - 1) * n;
    
    for (int i = 24; i >= 0 && freq[i] > 0; i--) {
        idleSlots -= min(freq[i], maxFreq - 1);
    }
    
    return tasks.size() + max(0, idleSlots);
}
```

### 7. Fractional Knapsack (Greedy, not 0/1)
```java
// Java — Can take fractions of items
double fractionalKnapsack(int[][] items, int capacity) { // {value, weight}
    // Sort by value/weight ratio descending
    Arrays.sort(items, (a, b) -> Double.compare((double)b[0]/b[1], (double)a[0]/a[1]));
    
    double totalValue = 0;
    for (int[] item : items) {
        if (capacity >= item[1]) {
            totalValue += item[0];
            capacity -= item[1];
        } else {
            totalValue += (double)item[0] * capacity / item[1];
            break;
        }
    }
    return totalValue;
}
```
```cpp
// C++
double fractionalKnapsack(vector<pair<int,int>>& items, int capacity) {
    sort(items.begin(), items.end(), [](auto& a, auto& b) {
        return (double)a.first / a.second > (double)b.first / b.second;
    });
    
    double totalValue = 0;
    for (auto& [value, weight] : items) {
        if (capacity >= weight) {
            totalValue += value;
            capacity -= weight;
        } else {
            totalValue += (double)value * capacity / weight;
            break;
        }
    }
    return totalValue;
}
```

### 8. Huffman Coding (Greedy + Heap)
```java
// Java
int huffmanCost(int[] freq) {
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int f : freq) pq.offer(f);
    
    int totalCost = 0;
    while (pq.size() > 1) {
        int first = pq.poll();
        int second = pq.poll();
        totalCost += first + second;
        pq.offer(first + second);
    }
    return totalCost;
}
```
```cpp
// C++
int huffmanCost(vector<int>& freq) {
    priority_queue<int, vector<int>, greater<int>> pq(freq.begin(), freq.end());
    
    int totalCost = 0;
    while (pq.size() > 1) {
        int first = pq.top(); pq.pop();
        int second = pq.top(); pq.pop();
        totalCost += first + second;
        pq.push(first + second);
    }
    return totalCost;
}
```

---

## 📊 Common Greedy Strategies

| Strategy | When to Use | Example |
|----------|------------|---------|
| Sort by end time | Interval scheduling | Activity Selection |
| Sort by start time | Merging intervals | Merge Intervals |
| Sort by ratio | Optimization | Fractional Knapsack |
| Track current reach | Jump/range problems | Jump Game |
| Use heap for min/max | Sequential selection | Task Scheduler, Huffman |
| Track running sum | Circular / prefix | Gas Station |

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Greedy doesn't always work! You must prove the greedy choice leads to optimal. |
| 2 | **Both**: If greedy fails → try DP instead. |
| 3 | **Both**: Most interval problems are greedy (sort + sweep). |
| 4 | **Both**: **Fractional** Knapsack = Greedy. **0/1** Knapsack = DP. Don't mix them up! |
| 5 | **Java**: Use `Comparator.comparingInt()` to avoid integer overflow in comparators. |
| 6 | **Both**: When stuck, ask: "Is the locally best choice always globally best?" |

---

## 🎯 Must-Practice Interview Questions

1. Jump Game / Jump Game II
2. Merge Intervals
3. Non-Overlapping Intervals (= Activity Selection)
4. Gas Station
5. Task Scheduler
6. Meeting Rooms II
7. Partition Labels
8. Assign Cookies
9. Minimum Number of Arrows to Burst Balloons
10. Hand of Straights / Reorganize String
11. Candy Distribution
12. Queue Reconstruction by Height

---

[← Prev: Two Pointers](../16-Two-Pointers-Sliding-Window/README.md) | [Back to Main](../README.md)
