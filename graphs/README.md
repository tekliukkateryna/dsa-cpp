### Graphs: Representations & Classic Graph Algorithms

This folder contains C++ implementations of dual graph representations (Adjacency Matrix and Adjacency List) alongside core graph algorithm blocks built from scratch—including traversals, connected components, shortest paths, topological sorting, and spanning trees.

1. Overview & Implementations


Graph Representations (Graph.hpp)

• AdjacencyMatrix: Stores weighted, directed or undirected graphs in a V × V matrix (std::vector<std::vector<int>>).  
• AdjacencyList: Stores weighted, directed or undirected graphs as a vector of neighbor-weight pairs (std::vector<std::vector<std::pair<int, int>>>).  
• Utilities & Converters:  
• genRandMatrix / genRandList — Generates random weighted graphs without self-loops.  
• toList / toMatrix — Lossless two-way conversion between matrix and list representations.

Graph Algorithms (Algorithms.hpp)

Every algorithm is implemented in parallel for both AdjacencyList and AdjacencyMatrix:  
1. Connected Components (CountComponentsList): Recursive Depth-First Search (DFS) to count connected components in undirected graphs.  
2. Graph Traversals (Iterative DFS & BFS):  
   • Iterative stack-based DFS and queue-based BFS.  
   • Supports deterministic neighbor ordering both by vertex index (ByNum) and by edge weight (ByWt / ByWeight).  
3. Shortest Paths — Dijkstra's Algorithm:  
   • DijkstraList / DijkstraMatrix — Single-source shortest paths using a min-heap (std::priority_queue).  
   • DijkstraListBetween / DijkstraMatrixBetween — Point-to-point shortest path with early exit and parent path reconstruction (u -> v -> ...).  
   • DijkstraListAll / DijkstraMatrixAll — All-pairs shortest path distance and parent matrices.  
4. Topological Sorting — Kahn's Algorithm (KahnList / KahnMatrix):  
   • Queue-based in-degree reduction for Directed Acyclic Graphs (DAGs), including cycle detection when res.size() != V.  
5. DFS Spanning Tree (SpanningTreeList / SpanningTreeMatrix):  
   • Constructs an arbitrary spanning tree via DFS traversal and computes its total edge weight.  
6. Minimum Spanning Tree — Prim's Algorithm (PrimList / PrimMatrix):  
   • Greedy min-heap implementation that builds a Minimum Spanning Tree (MST) and returns its minimum total weight.  

2. Complexity Comparison: Adjacency List vs. Adjacency Matrix

(where V is the number of vertices, E is the number of edges, and d is vertex degree)

Operation / Algorithm | AdjacencyList | AdjacencyMatrix	| Notes  
|:---:|:---:|:---:|:---:|
Space Complexity | O(V + E) | O(V²) | Lists excel on sparse graphs; matrices suit dense graphs.
Add Edge (addEdge) | O(1) | O(1) | Direct insertion into neighbor list or matrix cell.
Representation Conversion  | O(V + E) (toMatrix) | O(V²) (toList) | Scans all edges or all V × V matrix cells.
Connected Components (DFS) | O(V + E) | O(V²) | Visits every vertex and checks all incident edges/row entries.
Iterative DFS / BFS (ordered) | O(V + E log d) | O(V²) | Includes sorting adjacent edges by vertex index or weight.
Dijkstra (Single-Source) | O((V + E) log V) | O(V² + E log V) | Uses a binary min-heap (std::priority_queue).
Dijkstra (All-Pairs) | O(V(V + E) log V) | O(V³ + VE log V) | Runs single-source Dijkstra from all V vertices.
Topological Sort (Kahn's) | O(V + E) | O(V²) | Computes initial in-degrees and processes zero-degree queue.
Spanning Tree (DFS) | O(V + E) | O(V²) | Builds a valid spanning tree in a single traversal.
Minimum Spanning Tree (Prim's) | O((V + E) log V) | O(V² + E log V)	| Priority-queue Prim's algorithm starting from vertex 0.


3. Demonstration

main.cpp runs demonstration_mode(), which executes step-by-step verification across all 7 blocks (BLOCK 0 through BLOCK 6) for both AdjacencyList and AdjacencyMatrix.