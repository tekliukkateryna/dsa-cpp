### Trees: General, Binary, Threaded & Arithmetic Expression Trees

This folder contains C++ implementations of four distinct tree data structures built from scratch, progressing from general multi-way trees to double-threaded binary trees and a symbolic algebraic expression evaluator/simplifier.

1. Overview & Implementations


    1. General Tree (Tree.hpp)

An arbitrary-degree (N-ary) tree where each node stores a parent pointer and a dynamic list of child pointers (std::vector<Node*>).  
• add_by_path / find_by_path: Navigates and inserts nodes using child-index coordinate paths (e.g., {0, 1}).  
• find_path: Depth-first search (DFS) with backtracking to locate a target value and reconstruct its index path from the root.  
• delete_by_path: Detaches a subtree at a given path and returns it as a standalone Tree.  
• print_tree: Indented recursive hierarchical console visualization.

    2. Binary Search Tree (Binary_tree.hpp)

A classic binary tree structure storing integer keys in sorted order (left < root <= right).  
• add_to_binary: Recursive insertion maintaining the binary search property.  
• print_binary_tree: Recursive pre-order indented console output.

    3. Double-Threaded Binary Tree (Threaded_binary_tree.hpp)

Converts a standard Binary_tree into an in-order double-threaded binary tree (left_thread and right_thread flags) to eliminate recursion and stack overhead during traversal.  
• build_threaded_tree / to_threaded_tree: Single-pass in-order conversion that repurposes null child pointers to point directly to the node's in-order predecessor (left) and successor (right).  
• print_threaded_tree: Iterative O(1) auxiliary space in-order traversal following thread pointers without recursion or an explicit stack.

    4. Arithmetic Expression Tree (Arithmetic_tree.hpp)

A symbolic expression tree (AST) supporting constants (CONST), named variables (VAR), and binary operators (+, -, *, /, ^).  
• print_tree: Reconstructs infix notation with minimal parentheses based on operator precedence (+/- < *// < ^).  
• simplify: Bottom-up algebraic simplification engine that performs constant folding and applies symbolic identities:  
• Additive & multiplicative identities: x + 0 -> x, x - 0 -> x, x * 1 -> x, x / 1 -> x  
• Zero properties: x * 0 -> 0, 0 / x -> 0 (with division-by-zero protection)  
• Self-reductions & power rules: x - x -> 0, x / x -> 1, x + x -> 2 * x, x * x -> x ^ 2, x ^ 1 -> x, x ^ 0 -> 1  
• evaluate: Evaluates the expression tree for a given array of variable bindings (Variable{name, value}).  

2. Complexity Summary


Structure / Operation | Time Complexity | Space Complexity | Notes  
|:---:|:---:|:---:|:---:|
General Tree (find_path) | O(V)	| O(h) | DFS across V vertices; recursion depth bounded by tree height h.
General Tree (find_by_path) | O(k) | O(1) | Direct index jumps along a path of length k.   
Binary Search Tree (add_to_binary) | O(h) | O(h) | O(log n) on balanced inputs; O(n) on skewed inputs.
Threaded Tree (build_threaded_tree) | O(n) | O(h) | Single in-order pass to wire predecessor/successor threads.
Threaded Tree (print_threaded_tree) | O(n) | O(1) | Iterative in-order traversal with zero stack/recursion overhead.
Arithmetic Tree (simplify / evaluate) | O(n) | O(h)	| Post-order traversal over n AST nodes.  

3. Sample Output Highlights

• General Tree: Inserts nodes along paths ({}, {0}), resolves path {0, 0} for value 42, and detaches subtrees.  
• Threaded Tree: Converts a skewed BST (1 -> 2 -> 3 -> 4 -> 5) into a threaded tree and prints its sorted sequence (->1->1->2->3->4->5) iteratively.   
• Arithmetic Tree: Simplifies (x+0)*(2+3) into x*5 and x*1+0*y into x, then evaluates both for x = 1, y = 2.