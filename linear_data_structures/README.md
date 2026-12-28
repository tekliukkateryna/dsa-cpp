### Linear Data Structures: Deque & Unrolled Linked List

This repository contains C++ template-based implementations of core linear data structures built from scratch, comparing static arrays, dynamic arrays, singly linked lists, and an unrolled doubly linked list.

1. Overview & Implementations


Part A: Double-Ended Queue (Deque)

Implemented a generic Deque interface (append, append_left, pop, pop_left, is_empty, print/show) backed by three underlying structures:  
• Array<T> — Fixed-size static array.  
• ArrayList<T> — Dynamic array wrapper (std::vector).  
• LinkedList<T> — Singly linked list maintaining both head and tail pointers.  
Additional Features:  
• Generic C++ Templates: Works seamlessly with primitive types (int) as well as custom structures (Circle with coordinates x, y and radius r, including overloaded << stream output).  
• Execution Modes: Supports both an automated Demonstration mode and a CLI Interactive mode where users can choose the underlying structure and execute operations dynamically.

Part B: Unrolled Linked List (UnrolledLinkedList<T, N>)

Implemented a cache-friendly Unrolled Linked List where each node stores a fixed-size array of up to N elements.  
• Built as a doubly linked list (next and prev pointers) to support efficient forward and backward traversals.  
• Handles automatic node splitting when capacity N is reached during append, append_left, or insert, and merges underutilized adjacent nodes during erase.

2. Architectural Trade-offs


Static Array (Array)

• Pros: Pre-allocated, predictable memory footprint; O(1) random access via indexing.  
• Cons: Inflexible capacity—memory may be wasted if underutilized, or overflow if the fixed limit is exceeded.

Dynamic Array (ArrayList)

• Pros: Dynamically resizes as needed; retains O(1) random access by index.  
• Cons: Reallocation overhead when capacity is exceeded (allocating a ~1.5x–2x larger block, copying existing elements, and freeing old memory).

Singly Linked List (LinkedList)

• Pros: Dynamic memory allocation without requiring a single contiguous memory block; no costly array resizing or element shifting at the ends.  
• Cons: Extra memory overhead per element for storing pointers; O(n) sequential traversal required for index-based access.

3. Time Complexity Analysis


Part A: Deque Operations


Operation | Array (Static) | ArrayList (Dynamic) | LinkedList (Singly)  
|:---:|:---:|:---:|:---:|
Insert at front (append_left) | O(n) | O(n) | O(1)  
Insert at back (append) | O(1) | O(1) amortized | O(1)  
Remove from front (pop_left) | O(n)	| O(n) | O(1)
Remove from back (pop) | O(1) | O(1) | O(n)*

*Note: LinkedList maintains both head and tail pointers, making front insertions/deletions and back insertions O(1). Because it is singly linked, updating tail on pop() requires traversing to the second-to-last node (O(n)).

Part B: Unrolled Linked List Operations

(where n is the total number of elements and N is the node array capacity)

Operation | Time Complexity	| Notes  
|:---:|:---:|:---:|
append | O(1) amortized / O(N) | O(1) if tail has free space; O(N) when splitting a full node.   
append_left | O(N) | Shifts elements within the head node array (and splits if full).  
insert | O(n/N + N)	| Fast block-jumping across n/N nodes, followed by local array shift/split.  
erase | O(n/N + N) | Block-jumping to target node, local shift, and optional neighbor merge.  
find_by_index | O(n/N) | Skips entire blocks of size N instead of traversing element-by-element.  
find_by_value | O(n) | Linear scan across elements (with better CPU cache locality than a standard list).
