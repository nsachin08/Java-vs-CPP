# 🗂️ HashMaps & Hash Tables — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Hash Map?

A **hash map** (hash table) stores **key-value pairs** and provides O(1) average-time lookups by using a **hash function** to map keys to array indices (buckets).

### Key Concepts
- **Hash Function** — Converts a key to an index
- **Collision** — Two keys map to the same index
- **Collision Resolution** — Chaining (linked list) or Open Addressing (probing)
- **Load Factor** — `size / capacity` — determines when to resize

---

## ⚡ Quick Comparison

| Feature | Java | C++ |
|---------|------|-----|
| Unordered Map | `HashMap<K, V>` | `std::unordered_map<K, V>` |
| Ordered Map | `TreeMap<K, V>` (sorted by key) | `std::map<K, V>` (sorted by key) |
| Linked Order | `LinkedHashMap<K, V>` (insertion order) | — (no built-in) |
| Unordered Set | `HashSet<E>` | `std::unordered_set<T>` |
| Ordered Set | `TreeSet<E>` | `std::set<T>` |
| Null keys | `HashMap` allows 1 null key | Not allowed |
| Thread-safe | `ConcurrentHashMap` | — (manual locking) |

---

## 📝 HashMap / unordered_map Usage

### Java HashMap
```java
import java.util.HashMap;

HashMap<String, Integer> map = new HashMap<>();

// Put (insert/update)
map.put("apple", 3);
map.put("banana", 5);
map.put("apple", 7);          // updates value for "apple"

// Get
int val = map.get("apple");                 // 7
int val2 = map.getOrDefault("grape", 0);    // 0 (key not found)

// Check
map.containsKey("apple");     // true
map.containsValue(5);         // true

// Remove
map.remove("banana");         // removes key-value pair
map.remove("apple", 7);      // removes only if value matches

// Size
map.size();                   // 1
map.isEmpty();                // false

// Iterate
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
for (String key : map.keySet()) { /* keys only */ }
for (int value : map.values()) { /* values only */ }

// Useful methods
map.putIfAbsent("grape", 10);  // only puts if key doesn't exist
map.merge("apple", 1, Integer::sum); // increment value
map.compute("apple", (k, v) -> v == null ? 1 : v + 1);
map.forEach((k, v) -> System.out.println(k + "=" + v));
```

### C++ unordered_map
```cpp
#include <unordered_map>

std::unordered_map<std::string, int> mp;

// Insert
mp["apple"] = 3;
mp["banana"] = 5;
mp["apple"] = 7;              // updates value
mp.insert({"grape", 10});     // insert (doesn't overwrite existing!)
mp.emplace("melon", 2);       // construct in-place

// Access
int val = mp["apple"];         // 7
// ⚠️ mp["unknown"] creates key with default value 0!
// Safe access:
if (mp.count("apple")) { int v = mp["apple"]; }
if (mp.find("apple") != mp.end()) { int v = mp["apple"]; }
// C++17: if (auto it = mp.find("apple"); it != mp.end()) { int v = it->second; }

// Check
mp.count("apple");            // 1 (exists) or 0
mp.find("apple") != mp.end(); // true if exists

// Remove
mp.erase("banana");

// Size
mp.size();
mp.empty();

// Iterate
for (auto& [key, value] : mp) {  // C++17 structured bindings
    std::cout << key << " = " << value << std::endl;
}
for (auto it = mp.begin(); it != mp.end(); ++it) {
    std::cout << it->first << " = " << it->second << std::endl;
}
```

> ⚠️ **C++ Gotcha**: `mp[key]` creates the key with default value if it doesn't exist! Use `count()` or `find()` to check first.

---

## 📝 HashSet / unordered_set Usage

### Java HashSet
```java
Set<Integer> set = new HashSet<>();

set.add(10);                   // true (added)
set.add(10);                   // false (already exists)
set.contains(10);              // true
set.remove(10);                // true
set.size();                    // 0
set.isEmpty();                 // true

// Iterate
for (int val : set) { /* ... */ }

// Set operations
Set<Integer> a = new HashSet<>(Arrays.asList(1, 2, 3));
Set<Integer> b = new HashSet<>(Arrays.asList(2, 3, 4));
// Union
Set<Integer> union = new HashSet<>(a);
union.addAll(b);               // {1, 2, 3, 4}
// Intersection
Set<Integer> inter = new HashSet<>(a);
inter.retainAll(b);            // {2, 3}
// Difference
Set<Integer> diff = new HashSet<>(a);
diff.removeAll(b);             // {1}
```

### C++ unordered_set
```cpp
#include <unordered_set>

std::unordered_set<int> st;

st.insert(10);                 // insert
st.insert(10);                 // no effect (already exists)
st.count(10);                  // 1 (exists)
st.erase(10);                  // remove
st.size();
st.empty();

// Iterate
for (int val : st) { /* ... */ }

// Set operations (manual)
// Union:  std::set_union (for sorted sets) or manual loop
// Intersection: std::set_intersection
```

---

## 📝 Ordered Maps: TreeMap / std::map

### Java TreeMap
```java
TreeMap<String, Integer> treeMap = new TreeMap<>();
treeMap.put("banana", 5);
treeMap.put("apple", 3);
treeMap.put("cherry", 8);

treeMap.firstKey();             // "apple" (smallest key)
treeMap.lastKey();              // "cherry" (largest key)
treeMap.lowerKey("banana");     // "apple" (strictly less)
treeMap.higherKey("banana");    // "cherry" (strictly greater)
treeMap.floorKey("banana");     // "banana" (<=)
treeMap.ceilingKey("banana");   // "banana" (>=)
treeMap.subMap("apple", "cherry"); // keys in range [apple, cherry)
```

### C++ std::map
```cpp
#include <map>

std::map<std::string, int> mp;  // sorted by key (Red-Black Tree)
mp["banana"] = 5;
mp["apple"] = 3;
mp["cherry"] = 8;

mp.begin()->first;              // "apple" (smallest key)
mp.rbegin()->first;             // "cherry" (largest key)

// lower_bound: first element >= key
auto it = mp.lower_bound("banana");    // points to "banana"
// upper_bound: first element > key
auto it2 = mp.upper_bound("banana");   // points to "cherry"
// Strictly less than:
if (it != mp.begin()) { --it; /* "apple" */ }
```

---

## 📊 Time Complexity

| Operation | HashMap / unordered_map | TreeMap / map |
|-----------|------------------------|---------------|
| Insert | O(1) avg, O(n) worst | O(log n) |
| Delete | O(1) avg, O(n) worst | O(log n) |
| Search | O(1) avg, O(n) worst | O(log n) |
| Min/Max key | O(n) | O(log n) |
| Ordered traversal | O(n log n) (sort first) | O(n) |

| Operation | HashSet / unordered_set | TreeSet / set |
|-----------|------------------------|---------------|
| Insert | O(1) avg | O(log n) |
| Delete | O(1) avg | O(log n) |
| Contains | O(1) avg | O(log n) |

---

## 🔥 Common Interview Patterns

### 1. Frequency Counter
```java
// Java
Map<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) {
    freq.merge(c, 1, Integer::sum);
    // OR: freq.put(c, freq.getOrDefault(c, 0) + 1);
}
```
```cpp
// C++
unordered_map<char, int> freq;
for (char c : s) {
    freq[c]++;  // auto-initializes to 0 then increments
}
```

### 2. Two Sum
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

### 3. Group Anagrams
```java
// Java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        char[] arr = s.toCharArray();
        Arrays.sort(arr);
        String key = new String(arr);
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```
```cpp
// C++
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> mp;
    for (string& s : strs) {
        string key = s;
        sort(key.begin(), key.end());
        mp[key].push_back(s);
    }
    vector<vector<string>> result;
    for (auto& [k, v] : mp) result.push_back(v);
    return result;
}
```

### 4. LRU Cache (HashMap + Doubly Linked List)
```java
// Java — Using LinkedHashMap
class LRUCache extends LinkedHashMap<Integer, Integer> {
    private int capacity;
    
    public LRUCache(int capacity) {
        super(capacity, 0.75f, true); // accessOrder = true
        this.capacity = capacity;
    }
    
    public int get(int key) {
        return super.getOrDefault(key, -1);
    }
    
    public void put(int key, int value) {
        super.put(key, value);
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}
```
```cpp
// C++
class LRUCache {
    int cap;
    list<pair<int,int>> lst;  // {key, value}
    unordered_map<int, list<pair<int,int>>::iterator> mp;
    
public:
    LRUCache(int capacity) : cap(capacity) {}
    
    int get(int key) {
        if (!mp.count(key)) return -1;
        lst.splice(lst.begin(), lst, mp[key]); // move to front
        return mp[key]->second;
    }
    
    void put(int key, int value) {
        if (mp.count(key)) {
            mp[key]->second = value;
            lst.splice(lst.begin(), lst, mp[key]);
        } else {
            if (lst.size() == cap) {
                mp.erase(lst.back().first);
                lst.pop_back();
            }
            lst.push_front({key, value});
            mp[key] = lst.begin();
        }
    }
};
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **C++**: `mp[key]` auto-creates entries! Use `count()` or `find()` to check existence. |
| 2 | **Java**: Use `getOrDefault()` to avoid `NullPointerException`. |
| 3 | **Both**: Hash maps don't maintain order. Use TreeMap/map for sorted keys. |
| 4 | **Java**: `HashMap` allows 1 null key; `Hashtable` does not. |
| 5 | **C++**: Custom types need a hash function for `unordered_map`. |
| 6 | **Java**: `merge()` and `compute()` are very powerful — learn them! |
| 7 | **Both**: When you need ordered keys, use TreeMap/map (O(log n) operations). |

---

## 🎯 Must-Practice Interview Questions

1. Two Sum
2. Group Anagrams
3. Valid Anagram
4. Top K Frequent Elements
5. Longest Consecutive Sequence
6. Subarray Sum Equals K
7. LRU Cache
8. Design HashMap
9. First Unique Character in String
10. Isomorphic Strings

---

[← Prev: Queues](../05-Queues/README.md) | [Back to Main](../README.md) | [Next: Trees & BST →](../07-Trees-BST/README.md)
