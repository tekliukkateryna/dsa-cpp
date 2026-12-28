# Data Structures & Algorithms in C++

A collection of core data structures and algorithms implemented from scratch in C++17/C++20 without relying on built-in STL containers. Each module pairs generic, template-based implementations with custom data types, algorithmic complexity analysis, console visualizations, and empirical performance benchmarks.

• **Built from scratch** - manual dynamic memory management (new/delete), pointer wiring, array reallocation, tree balancing rotations, and graph converters implemented without std::list, std::set, or std::map.  
• **Generic programming** and Operator overloading - templated containers tested against custom domain types (DateTime with relational/stream operators, 3D Point with lexicographical ordering, and geometric Circle structs).  
• **Focus on trade-off design** - every module compares competing approaches under a unified interface—contrasting linear vs. tree-backed sorted lists, adjacency matrices vs. lists, and recursive vs. iterative/hybrid sorting.


Modules Overview

Module | Key Data Structures & Algorithms | Core Concepts & Features
|:---:|:---:|:---:|
Linear Data Structures | Array<T>, ArrayList<T>, LinkedList<T>, UnrolledLinkedList<T, N> | Double-Ended Queue (Deque) interface, cache-friendly block unrolling with node splitting/merging, interactive CLI mode.
Trees & Expression AST | Tree, Binary_tree, Threaded_binary_tree, Arithmetic_tree | Path-based N-ary DFS, O(1)-space iterative in-order traversal via double threading, algebraic expression simplification & evaluation.
Graphs | AdjacencyMatrix, AdjacencyList, DFS/BFS, Dijkstra, Kahn, Prim | Two-way graph conversion, weight- and index-ordered iterative traversals, all-pairs shortest paths, cycle detection, MST.
Sorting Algorithms | Selection Sort, Quick Sort, Bottom-Up Merge Sort, Hybrid Sort | 3D Euclidean Point sorting, randomized Lomuto partitioning, iterative merge runs, nanosecond benchmarks across input distributions.
Sorting Data Structures | ArrayList<T>, LinkedList<T>, BinaryTree<T>, AVLTree<T> | Unified add/pop/find/range/apply contract, custom DateTime type, LL/RR/LR/RL rotations, ASCII tree visualizer.

Quick Start

Each folder is self-contained and includes its own README.md with detailed complexity tables and architectural notes.

Prerequisites

• A C++ compiler supporting C++17 (or C++20 for std::format in data-structures/trees/)

Each Module includes

• Complexity analysis and comparison in the tables.  
• Demonstration / benchmark modes - pre-configured verification of different cases
