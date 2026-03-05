# 🗺️ Graph Algorithms — Java vs C++

[← Back to Main](../README.md)

---

## 🧠 Overview

| Algorithm | Purpose | Time | Space |
|-----------|---------|------|-------|
| BFS | Shortest path (unweighted) | O(V+E) | O(V) |
| DFS | Traversal, cycle detection | O(V+E) | O(V) |
| Dijkstra | Shortest path (weighted, no negative) | O((V+E) log V) | O(V) |
| Bellman-Ford | Shortest path (handles negative weights) | O(V·E) | O(V) |
| Floyd-Warshall | All-pairs shortest path | O(V³) | O(V²) |
| Topological Sort | Ordering of DAG | O(V+E) | O(V) |
| Union-Find | Connected components, cycle detection | O(α(n)) ≈ O(1) | O(V) |
| Kruskal's | Minimum Spanning Tree | O(E log E) | O(V) |
| Prim's | Minimum Spanning Tree | O((V+E) log V) | O(V) |

---

## 📝 BFS (Breadth-First Search)
> Finds **shortest path in unweighted graphs**. Uses a **queue**.

```java
// Java
int bfsShortestPath(List<List<Integer>> graph, int src, int dest) {
    boolean[] visited = new boolean[graph.size()];
    Queue<int[]> queue = new LinkedList<>(); // {node, distance}
    queue.offer(new int[]{src, 0});
    visited[src] = true;
    
    while (!queue.isEmpty()) {
        int[] curr = queue.poll();
        int node = curr[0], dist = curr[1];
        if (node == dest) return dist;
        
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                queue.offer(new int[]{neighbor, dist + 1});
            }
        }
    }
    return -1; // not reachable
}
```
```cpp
// C++
int bfsShortestPath(vector<vector<int>>& graph, int src, int dest) {
    vector<bool> visited(graph.size(), false);
    queue<pair<int,int>> q; // {node, distance}
    q.push({src, 0});
    visited[src] = true;
    
    while (!q.empty()) {
        auto [node, dist] = q.front(); q.pop();
        if (node == dest) return dist;
        
        for (int neighbor : graph[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                q.push({neighbor, dist + 1});
            }
        }
    }
    return -1;
}
```

---

## 📝 DFS (Depth-First Search)
> Used for traversal, cycle detection, topological sort, connected components

```java
// Java — Recursive
void dfs(List<List<Integer>> graph, int node, boolean[] visited) {
    visited[node] = true;
    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor])
            dfs(graph, neighbor, visited);
    }
}

// Count connected components
int countComponents(int n, List<List<Integer>> graph) {
    boolean[] visited = new boolean[n];
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            count++;
            dfs(graph, i, visited);
        }
    }
    return count;
}
```
```cpp
// C++
void dfs(vector<vector<int>>& graph, int node, vector<bool>& visited) {
    visited[node] = true;
    for (int neighbor : graph[node]) {
        if (!visited[neighbor])
            dfs(graph, neighbor, visited);
    }
}

int countComponents(int n, vector<vector<int>>& graph) {
    vector<bool> visited(n, false);
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            count++;
            dfs(graph, i, visited);
        }
    }
    return count;
}
```

---

## 📝 Dijkstra's Algorithm
> **Shortest path in weighted graph** (no negative edges). Uses **min-heap (priority queue)**.

```java
// Java
int[] dijkstra(List<List<int[]>> graph, int src) { // graph: {neighbor, weight}
    int n = graph.size();
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    
    // {distance, node}
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
    pq.offer(new int[]{0, src});
    
    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int d = curr[0], u = curr[1];
        if (d > dist[u]) continue; // skip outdated entries
        
        for (int[] edge : graph.get(u)) {
            int v = edge[0], w = edge[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.offer(new int[]{dist[v], v});
            }
        }
    }
    return dist;
}
```
```cpp
// C++
vector<int> dijkstra(vector<vector<pair<int,int>>>& graph, int src) {
    int n = graph.size();
    vector<int> dist(n, INT_MAX);
    dist[src] = 0;
    
    // {distance, node} — min-heap
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    pq.push({0, src});
    
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;
        
        for (auto [v, w] : graph[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}
```

---

## 📝 Bellman-Ford Algorithm
> Handles **negative edge weights**. Detects **negative cycles**.

```java
// Java
int[] bellmanFord(int[][] edges, int n, int src) { // edges: {u, v, weight}
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    
    // Relax all edges (n-1) times
    for (int i = 0; i < n - 1; i++) {
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            if (dist[u] != Integer.MAX_VALUE && dist[u] + w < dist[v])
                dist[v] = dist[u] + w;
        }
    }
    
    // Check for negative cycle
    for (int[] edge : edges) {
        if (dist[edge[0]] != Integer.MAX_VALUE && dist[edge[0]] + edge[2] < dist[edge[1]])
            throw new RuntimeException("Negative cycle detected!");
    }
    return dist;
}
```
```cpp
// C++
vector<int> bellmanFord(vector<array<int,3>>& edges, int n, int src) {
    vector<int> dist(n, INT_MAX);
    dist[src] = 0;
    
    for (int i = 0; i < n - 1; i++) {
        for (auto& [u, v, w] : edges) {
            if (dist[u] != INT_MAX && dist[u] + w < dist[v])
                dist[v] = dist[u] + w;
        }
    }
    
    for (auto& [u, v, w] : edges) {
        if (dist[u] != INT_MAX && dist[u] + w < dist[v])
            throw runtime_error("Negative cycle!");
    }
    return dist;
}
```

---

## 📝 Topological Sort (DAG only)
> Linear ordering where for every edge u→v, u comes before v.

### Kahn's Algorithm (BFS with indegree)
```java
// Java
List<Integer> topologicalSort(int n, List<List<Integer>> graph) {
    int[] indegree = new int[n];
    for (int u = 0; u < n; u++)
        for (int v : graph.get(u)) indegree[v]++;
    
    Queue<Integer> queue = new LinkedList<>();
    for (int i = 0; i < n; i++)
        if (indegree[i] == 0) queue.offer(i);
    
    List<Integer> order = new ArrayList<>();
    while (!queue.isEmpty()) {
        int node = queue.poll();
        order.add(node);
        for (int neighbor : graph.get(node)) {
            if (--indegree[neighbor] == 0) queue.offer(neighbor);
        }
    }
    
    if (order.size() != n) throw new RuntimeException("Cycle detected! Not a DAG.");
    return order;
}
```
```cpp
// C++
vector<int> topologicalSort(int n, vector<vector<int>>& graph) {
    vector<int> indegree(n, 0);
    for (int u = 0; u < n; u++)
        for (int v : graph[u]) indegree[v]++;
    
    queue<int> q;
    for (int i = 0; i < n; i++)
        if (indegree[i] == 0) q.push(i);
    
    vector<int> order;
    while (!q.empty()) {
        int node = q.front(); q.pop();
        order.push_back(node);
        for (int neighbor : graph[node])
            if (--indegree[neighbor] == 0) q.push(neighbor);
    }
    
    if (order.size() != n) throw runtime_error("Cycle detected!");
    return order;
}
```

---

## 📝 Union-Find (Disjoint Set Union)
> Efficiently tracks connected components. Used in Kruskal's, cycle detection.

```java
// Java
class UnionFind {
    int[] parent, rank;
    int components;
    
    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        components = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]); // path compression
        return parent[x];
    }
    
    boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false; // already connected
        if (rank[px] < rank[py]) { parent[px] = py; }
        else if (rank[px] > rank[py]) { parent[py] = px; }
        else { parent[py] = px; rank[px]++; }
        components--;
        return true;
    }
    
    boolean connected(int x, int y) { return find(x) == find(y); }
}
```
```cpp
// C++
class UnionFind {
    vector<int> parent, rank_;
    int components;
public:
    UnionFind(int n) : parent(n), rank_(n, 0), components(n) {
        iota(parent.begin(), parent.end(), 0); // parent[i] = i
    }
    
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    
    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;
        if (rank_[px] < rank_[py]) swap(px, py);
        parent[py] = px;
        if (rank_[px] == rank_[py]) rank_[px]++;
        components--;
        return true;
    }
    
    bool connected(int x, int y) { return find(x) == find(y); }
    int getComponents() { return components; }
};
```

---

## 📝 Kruskal's Algorithm (MST)
> Minimum Spanning Tree using Union-Find. Sort edges, add smallest non-cyclic edge.

```java
// Java
int kruskal(int n, int[][] edges) { // edges: {u, v, weight}
    Arrays.sort(edges, (a, b) -> a[2] - b[2]); // sort by weight
    UnionFind uf = new UnionFind(n);
    int mstWeight = 0, edgesUsed = 0;
    
    for (int[] edge : edges) {
        if (uf.union(edge[0], edge[1])) {
            mstWeight += edge[2];
            if (++edgesUsed == n - 1) break;
        }
    }
    return edgesUsed == n - 1 ? mstWeight : -1; // -1 if not connected
}
```
```cpp
// C++
int kruskal(int n, vector<array<int,3>>& edges) { // {weight, u, v}
    sort(edges.begin(), edges.end());
    UnionFind uf(n);
    int mstWeight = 0, edgesUsed = 0;
    
    for (auto& [w, u, v] : edges) {
        if (uf.unite(u, v)) {
            mstWeight += w;
            if (++edgesUsed == n - 1) break;
        }
    }
    return edgesUsed == n - 1 ? mstWeight : -1;
}
```

---

## 📝 Cycle Detection

### Undirected Graph (Union-Find)
```java
// Java
boolean hasCycle(int n, int[][] edges) {
    UnionFind uf = new UnionFind(n);
    for (int[] edge : edges)
        if (!uf.union(edge[0], edge[1])) return true;
    return false;
}
```

### Directed Graph (DFS with coloring)
```java
// Java — 0=white(unvisited), 1=gray(in-progress), 2=black(done)
boolean hasCycleDirected(List<List<Integer>> graph, int n) {
    int[] color = new int[n];
    for (int i = 0; i < n; i++)
        if (color[i] == 0 && dfs(graph, i, color)) return true;
    return false;
}

boolean dfs(List<List<Integer>> graph, int node, int[] color) {
    color[node] = 1; // gray
    for (int neighbor : graph.get(node)) {
        if (color[neighbor] == 1) return true;  // back edge = cycle!
        if (color[neighbor] == 0 && dfs(graph, neighbor, color)) return true;
    }
    color[node] = 2; // black
    return false;
}
```

---

## 🧭 When to Use Which?

| Situation | Algorithm |
|-----------|-----------|
| Shortest path, unweighted | BFS |
| Shortest path, weighted (no neg) | Dijkstra |
| Shortest path, negative weights | Bellman-Ford |
| All-pairs shortest path | Floyd-Warshall |
| Task ordering | Topological Sort |
| Connected components | DFS/BFS or Union-Find |
| Cycle detection (undirected) | Union-Find |
| Cycle detection (directed) | DFS with colors |
| Minimum Spanning Tree | Kruskal's or Prim's |

---

## 💡 Tips & Gotchas

| # | Gotcha |
|---|--------|
| 1 | **Dijkstra** doesn't work with negative edges! Use Bellman-Ford. |
| 2 | **Topological sort** only works on DAGs (Directed Acyclic Graphs). |
| 3 | **Union-Find** with path compression + rank is nearly O(1) per operation. |
| 4 | **BFS** guarantees shortest path only in unweighted graphs. |
| 5 | **Both**: Skip outdated entries in Dijkstra: `if (d > dist[u]) continue;` |

---

## 🎯 Must-Practice Interview Questions

1. Course Schedule / Course Schedule II (Topological Sort)
2. Network Delay Time (Dijkstra)
3. Number of Connected Components (Union-Find)
4. Redundant Connection (Union-Find)
5. Cheapest Flights Within K Stops (Bellman-Ford)
6. Word Ladder (BFS)
7. Alien Dictionary (Topological Sort)
8. Min Cost to Connect All Points (Kruskal/Prim)
9. Critical Connections (Tarjan's)
10. Swim in Rising Water (Dijkstra/Binary Search)

---

[← Prev: Dynamic Programming](../14-Dynamic-Programming/README.md) | [Back to Main](../README.md) | [Next: Two Pointers →](../16-Two-Pointers-Sliding-Window/README.md)
