## Task 1: Theoretical Graph Design  

I designed with **8 vertices** and **10 edges**. Vertices are labeled `0` through `7`. The graph is intentionally non-trivial: it contains several vertices with degree greater than two so that BFS and DFS produce visibly different traversal orders.  

### Vertex set  

V = { 0, 1, 2, 3, 4, 5, 6, 7 }  

### Edge set  

E = { (0,1), (0,2), (1,3), (1,4), (2,4), (2,5), (3,6), (4,6), (5,7), (6,7) }  

### ASCII diagram

```
            (0)
           /   \
         (1)   (2)
        /  \   /  \
      (3)  (4)   (5)
        \  / \    \
        (6)---+----(7)
```


### Adjacency list representation

| Vertex | Neighbors        |
|--------|------------------|
| 0      | 1, 2             |
| 1      | 0, 3, 4          |
| 2      | 0, 4, 5          |
| 3      | 1, 6             |
| 4      | 1, 2, 6          |
| 5      | 2, 7             |
| 6      | 3, 4, 7          |
| 7      | 5, 6             |

This representation is used directly in the C++ implementation below because adjacency lists are space-efficient (`O(V + E)`) and well-suited to both BFS and DFS.

---

## Task 2: C++ Implementation of BFS and DFS

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <stack>

using namespace std;

class Graph {
private:
    int numVertices;
    vector<vector<int>> adjList;

public:
    Graph(int n) : numVertices(n), adjList(n) {}

    // Add an undirected edge between u and v
    void addEdge(int u, int v) {
        adjList[u].push_back(v);
        adjList[v].push_back(u);
    }

    // ---------------- Breadth-First Search ----------------
    // BFS explores the graph level by level using a FIFO queue.
    void BFS(int start) {
        vector<bool> visited(numVertices, false);
        queue<int> q;

        visited[start] = true;
        q.push(start);

        cout << "BFS traversal starting from vertex " << start << ": ";
        while (!q.empty()) {
            int current = q.front();
            q.pop();
            cout << current << " ";

            // Push every unvisited neighbor onto the queue
            for (int neighbor : adjList[current]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push(neighbor);
                }
            }
        }
        cout << endl;
    }

    // ---------------- Depth-First Search (recursive) ----------------
    // DFS dives as deep as possible along each branch before backtracking.
    void DFSRecursiveHelper(int v, vector<bool>& visited) {
        visited[v] = true;
        cout << v << " ";

        for (int neighbor : adjList[v]) {
            if (!visited[neighbor]) {
                DFSRecursiveHelper(neighbor, visited);
            }
        }
    }

    void DFSRecursive(int start) {
        vector<bool> visited(numVertices, false);
        cout << "DFS (recursive) traversal starting from vertex " << start << ": ";
        DFSRecursiveHelper(start, visited);
        cout << endl;
    }

    // ---------------- Depth-First Search ----------------
    // Same logic as recursive DFS but uses an explicit LIFO stack.
    void DFSIterative(int start) {
        vector<bool> visited(numVertices, false);
        stack<int> s;

        s.push(start);
        cout << "DFS (iterative) traversal starting from vertex " << start << ": ";

        while (!s.empty()) {
            int current = s.top();
            s.pop();

            if (!visited[current]) {
                visited[current] = true;
                cout << current << " ";

                // Push neighbors in reverse so the smallest index is processed first
                for (auto it = adjList[current].rbegin(); it != adjList[current].rend(); ++it) {
                    if (!visited[*it]) {
                        s.push(*it);
                    }
                }
            }
        }
        cout << endl;
    }
};

int main() {
    // Build the graph of Task 1
    Graph g(8);
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(1, 4);
    g.addEdge(2, 4);
    g.addEdge(2, 5);
    g.addEdge(3, 6);
    g.addEdge(4, 6);
    g.addEdge(5, 7);
    g.addEdge(6, 7);

    g.BFS(0);
    g.DFSRecursive(0);
    g.DFSIterative(0);

    return 0;
}
```

## Task 3: Big-O Comparison of BFS and DFS

Let `V` be the number of vertices and `E` the number of edges in the graph.

### Time complexity

Both BFS and DFS visit every vertex once and examine every edge once (twice for an undirected graph, but the constant is absorbed by Big-O), so:

|-----------|----------------------------------|-------------------------------------|
| BFS       | **O(V + E)**                     | O(V²)                               |
| DFS       | **O(V + E)**                     | O(V²)                               |

### Conclusion

 Pick BFS when we need the shortest path in an unweighted graph or when we want to explore in widening layers. Pick DFS when we need to follow paths to cycle detection, topological ordering, connected-component analysis, or backtracking-style search.... 