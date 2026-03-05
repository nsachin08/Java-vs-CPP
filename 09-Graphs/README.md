# 🕸️ Graphs — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 What is a Graph?

A **graph** is a collection of **vertices** (nodes) and **edges** (connections). Unlike trees, graphs can have **cycles** and multiple paths between nodes.

### Key Terms
- **Directed Graph**: Edges have direction (A → B)
- **Undirected Graph**: Edges are bidirectional (A — B)
- **Weighted Graph**: Edges have weights/costs
- **Degree**: Number of edges connected to a vertex
  - **In-degree**: Edges coming in (directed)
  - **Out-degree**: Edges going out (directed)
- **Connected**: Path exists between every pair of vertices
- **DAG**: Directed Acyclic Graph (no cycles)

---

## 📝 Graph Representations

### 1. Adjacency List (Most Common)

```java
// Java — Using HashMap
Map<Integer, List<Integer>> graph = new HashMap<>();
// Add edge: u → v
graph.computeIfAbsent(u, k -> new ArrayList<>()).add(v);
graph.computeIfAbsent(v, k -> new ArrayList<>()).add(u); // undirected

// Using ArrayList of ArrayLists (if nodes are 0 to n-1)
List<List<Integer>> graph = new ArrayList<>();
for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
graph.get(u).add(v);
graph.get(v).add(u); // undirected

// Weighted graph
List<List<int[]>> graph = new ArrayList<>(); // {neighbor, weight}
graph.get(u).add(new int[]{v, weight});
```

```cpp
// C++ — Using vector of vectors
vector<vector<int>> graph(n); // n nodes
graph[u].push_back(v);
graph[v].push_back(u); // undirected

// Using unordered_map
unordered_map<int, vector<int>> graph;
graph[u].push_back(v);
graph[v].push_back(u);

// Weighted graph
vector<vector<pair<int,int>>> graph(n); // {neighbor, weight}
graph[u].push_back({v, weight});
```

### 2. Adjacency Matrix
```java
// Java
int[][] matrix = new int[n][n]; // n×n, all 0s
matrix[u][v] = 1;               // edge u → v
matrix[v][u] = 1;               // undirected
// For weighted: matrix[u][v] = weight;
```
```cpp
// C++
vector<vector<int>> matrix(n, vector<int>(n, 0));
matrix[u][v] = 1;
matrix[v][u] = 1; // undirected
```

### 3. Edge List
```java
// Java
List<int[]> edges = new ArrayList<>();
edges.add(new int[]{u, v, weight});
```
```cpp
// C++
vector<tuple<int,int,int>> edges; // {u, v, weight}
edges.push_back({u, v, weight});
// Or: vector<array<int,3>> edges;
```

### When to use which?

| Representation | Space | Check Edge | All Neighbors | Best For |
|----------------|-------|-----------|---------------|----------|
| Adjacency List | O(V+E) | O(degree) | O(degree) | Sparse graphs (most problems) |
| Adjacency Matrix | O(V²) | O(1) | O(V) | Dense graphs, quick edge lookup |
| Edge List | O(E) | O(E) | O(E) | Kruskal's algorithm |

---

## 🔧 Building Graph from Input

### From edges array
```java
// Java — edges = [[0,1], [1,2], [2,0]]
List<List<Integer>> graph = new ArrayList<>();
for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
for (int[] edge : edges) {
    graph.get(edge[0]).add(edge[1]);
    graph.get(edge[1]).add(edge[0]); // undirected
}
```
```cpp
// C++ — edges = {{0,1}, {1,2}, {2,0}}
vector<vector<int>> graph(n);
for (auto& edge : edges) {
    graph[edge[0]].push_back(edge[1]);
    graph[edge[1]].push_back(edge[0]); // undirected
}
```

---

## 📊 Complexity Comparison

| | Adjacency List | Adjacency Matrix |
|--|----------------|-----------------|
| Space | O(V + E) | O(V²) |
| Add Edge | O(1) | O(1) |
| Remove Edge | O(E) | O(1) |
| Check Edge | O(V) worst | O(1) |
| BFS/DFS | O(V + E) | O(V²) |
| All Neighbors | O(degree) | O(V) |

---

## 🔥 Core Graph Algorithms (Preview)

> Detailed implementations are in [15-Graph-Algorithms](../15-Graph-Algorithms/README.md)

### BFS (Breadth-First Search)
```java
// Java
public void bfs(List<List<Integer>> graph, int start) {
    boolean[] visited = new boolean[graph.size()];
    Queue<Integer> queue = new LinkedList<>();
    visited[start] = true;
    queue.offer(start);
    
    while (!queue.isEmpty()) {
        int node = queue.poll();
        System.out.print(node + " ");
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                queue.offer(neighbor);
            }
        }
    }
}
```
```cpp
// C++
void bfs(vector<vector<int>>& graph, int start) {
    vector<bool> visited(graph.size(), false);
    queue<int> q;
    visited[start] = true;
    q.push(start);
    
    while (!q.empty()) {
        int node = q.front(); q.pop();
        cout << node << " ";
        for (int neighbor : graph[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}
```

### DFS (Depth-First Search)
```java
// Java — Recursive
public void dfs(List<List<Integer>> graph, int node, boolean[] visited) {
    visited[node] = true;
    System.out.print(node + " ");
    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor]) dfs(graph, neighbor, visited);
    }
}

// Java — Iterative (using stack)
public void dfsIterative(List<List<Integer>> graph, int start) {
    boolean[] visited = new boolean[graph.size()];
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int node = stack.pop();
        if (visited[node]) continue;
        visited[node] = true;
        System.out.print(node + " ");
        for (int neighbor : graph.get(node))
            if (!visited[neighbor]) stack.push(neighbor);
    }
}
```
```cpp
// C++ — Recursive
void dfs(vector<vector<int>>& graph, int node, vector<bool>& visited) {
    visited[node] = true;
    cout << node << " ";
    for (int neighbor : graph[node]) {
        if (!visited[neighbor]) dfs(graph, neighbor, visited);
    }
}

// C++ — Iterative
void dfsIterative(vector<vector<int>>& graph, int start) {
    vector<bool> visited(graph.size(), false);
    stack<int> stk;
    stk.push(start);
    while (!stk.empty()) {
        int node = stk.top(); stk.pop();
        if (visited[node]) continue;
        visited[node] = true;
        cout << node << " ";
        for (int neighbor : graph[node])
            if (!visited[neighbor]) stk.push(neighbor);
    }
}
```

---

## 🔥 Common Interview Problems

### 1. Number of Islands (Grid as Graph)
```java
// Java
public int numIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.length; i++) {
        for (int j = 0; j < grid[0].length; j++) {
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j);
            }
        }
    }
    return count;
}
private void dfs(char[][] grid, int i, int j) {
    if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length || grid[i][j] != '1') return;
    grid[i][j] = '0'; // mark visited
    dfs(grid, i+1, j); dfs(grid, i-1, j);
    dfs(grid, i, j+1); dfs(grid, i, j-1);
}
```
```cpp
// C++
int numIslands(vector<vector<char>>& grid) {
    int count = 0;
    for (int i = 0; i < grid.size(); i++) {
        for (int j = 0; j < grid[0].size(); j++) {
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j);
            }
        }
    }
    return count;
}
void dfs(vector<vector<char>>& grid, int i, int j) {
    if (i < 0 || i >= grid.size() || j < 0 || j >= grid[0].size() || grid[i][j] != '1') return;
    grid[i][j] = '0';
    dfs(grid, i+1, j); dfs(grid, i-1, j);
    dfs(grid, i, j+1); dfs(grid, i, j-1);
}
```

### 2. Clone Graph
```java
// Java
Map<Node, Node> visited = new HashMap<>();
public Node cloneGraph(Node node) {
    if (node == null) return null;
    if (visited.containsKey(node)) return visited.get(node);
    Node clone = new Node(node.val);
    visited.put(node, clone);
    for (Node neighbor : node.neighbors)
        clone.neighbors.add(cloneGraph(neighbor));
    return clone;
}
```
```cpp
// C++
unordered_map<Node*, Node*> visited;
Node* cloneGraph(Node* node) {
    if (!node) return nullptr;
    if (visited.count(node)) return visited[node];
    Node* clone = new Node(node->val);
    visited[node] = clone;
    for (Node* neighbor : node->neighbors)
        clone->neighbors.push_back(cloneGraph(neighbor));
    return clone;
}
```

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Both**: Use adjacency list for most interview problems (sparse graphs). |
| 2 | **Both**: Always track **visited** nodes to avoid infinite loops in cycles! |
| 3 | **Both**: BFS finds **shortest path** in unweighted graphs. |
| 4 | **Both**: Grid problems are graph problems — each cell is a node with 4 neighbors. |
| 5 | **Both**: Direction array trick: `int[] dx = {0,0,1,-1}; int[] dy = {1,-1,0,0};` |
| 6 | **C++**: Use `vector<bool>` for visited (bit-packed, memory efficient). |

---

## 🎯 Must-Practice Interview Questions

1. Number of Islands
2. Clone Graph
3. Course Schedule (Cycle Detection)
4. Pacific Atlantic Water Flow
5. Number of Connected Components
6. Graph Valid Tree
7. Word Ladder
8. Surrounded Regions
9. Rotting Oranges
10. Accounts Merge

---

[← Prev: Heaps](../08-Heaps-PriorityQueue/README.md) | [Back to Main](../README.md) | [Next: Tries →](../10-Tries/README.md)
