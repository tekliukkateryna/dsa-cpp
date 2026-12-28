### Sorted List ADT: Linear vs. Self-Balancing Tree Implementations

This project implements a generic Sorted List (Ordered Collection) Abstract Data Type (ADT) in C++ completely from scratch without relying on STL containers (std::vector, std::list, std::set, std::map). It compares four underlying data structures—Dynamic Array, Singly Linked List, Binary Search Tree, and Self-Balancing AVL Tree—under a unified template interface, complete with a custom DateTime type and an ASCII console tree visualizer.

1. Overview & Implementations


Unified Template Interface

Every data structure is built as a C++ class template (template <typename T>) and implements the exact same contract:  
• create_empty() — Initializes an empty container.  
• add(val) — Inserts an element while preserving sorted order.  
• pop(val) — Searches for and removes a target element.  
• find(val) — Locates an element and returns its index (ArrayList) or node pointer (LinkedList, BinaryTree, AVLTree).  
• range(min, max) — Returns the inclusive lower and upper bounds (pair) of elements falling within [min, max].  
• print() — Outputs all elements in ascending sorted order.  
• apply(func) — Applies a custom std::function<void(T&)> transformation (e.g., lambda expressions) across all elements in order.

Underlying Data Structures

1. ArrayList<T> (ArrayList.hpp):  
   • Custom manually resized dynamic array (T* data) with O(log n) binary search for find, range boundary lookups, and insertion index discovery, followed by O(n) element shifting.  
2. LinkedList<T> (LinkedList.hpp):  
   • Sorted singly linked list (Node<T>* head) performing O(n) linear traversal for insertion, deletion, search, and range boundary identification without memory reallocation.  
3. BinaryTree<T> (BinaryTree.hpp):  
   • Unbalanced Binary Search Tree (BinNode<T>) supporting recursive insertion, two-child in-order successor deletion, findMin/findMax range queries, and in-order traversal.  
4. AVLTree<T> (AVLTree.hpp):  
   • Self-balancing Binary Search Tree tracking node heights (h) and maintaining |balance| <= 1 on both add and pop using all four rotations (LL, RR, LR, RL).

Custom DateTime & Console Tree Visualizer

• DateTime (DateTime.hpp): Custom timestamp struct (year, month, day, hour, minute) with overloaded relational operators (<, >, <=, >=, ==, !=) and formatted stream output (YYYY-MM-DD HH:MM) to verify generic template compatibility.  
• Console Tree Visualizer (show()): Both BinaryTree and AVLTree include a rotated ASCII visualizer (/ and \ branches) that renders tree topology directly in the terminal, visually contrasting how a standard BST degenerates on sorted input (100 -> 110 -> ... -> 150) while an AVLTree automatically rebalances (10, 20, 30 -> root 20).

2. Complexity Comparison


Operation | ArrayList (Sorted) | LinkedList (Sorted) | BinaryTree (Unbalanced) | AVLTree (Self-Balancing)  
add(val) | O(n) (binary search + shift)	| O(n) | O(h) (avg O(log n), worst O(n)) | O(log n)
pop(val) | O(n) (binary search + shift)	| O(n) | O(h) (avg O(log n), worst O(n)) | O(log n)
find(val) | O(log n) | O(n)	| O(h) (avg O(log n), worst O(n)) | O(log n)
range(min, max) | O(log n) | O(n) | O(h) (avg O(log n), worst O(n))	| O(log n)
print() / apply(op) | O(n) | O(n) | O(n) | O(n)
Auxiliary Space | O(n) (contiguous)	| O(n) (pointer overhead) | O(n) | O(n) (+ height metadata)


3. Demonstrarion

main.cpp runs demonstrarion_mode(), testing:
• ArrayList: Chronological sorting, May date-range filtering, and +1 hour daylight-saving lambda transformation via apply().
• LinkedList: Sorted insertion, deletion, range queries, and in-place element scaling.
• BinaryTree vs. AVLTree: Side-by-side console tree visualizations (show()) illustrating skewed BST growth versus AVL rotations (LL, RR, LR, RL) and root updates on deletion.