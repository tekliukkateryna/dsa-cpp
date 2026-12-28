### Sorting Algorithms: 3D Points & Performance Benchmarks

This folder contains C++ implementations of classic, hybrid, and standard-library sorting algorithms built from scratch to sort points in 3D space (Point {x, y, z}), complete with demonstration and benchmarking modes.

1. Overview & Implementations

• Custom 3D Point Structure (Point.hpp): Represents points in 3D Euclidean space with overloaded lexicographical comparison operators (<, >, <=, >=) sorting primarily by x, then y, and finally z.  
• Selection Sort (selection_sort.hpp): In-place comparison sort that repeatedly selects the minimum element from the unsorted suffix.  
• Quick Sort (quick_sort.hpp): Recursive divide-and-conquer sort using the Lomuto partition scheme with randomized pivot selection.  
• Merge Sort (merge_sort.hpp): Iterative bottom-up merge sort that merges adjacent subarrays of doubling step sizes (1, 2, 4, ...) without recursion overhead.  
• Combined / Hybrid Sort (combined_sort.hpp): Introspective-style hybrid algorithm that uses Quick Sort for large partitions and switches to Selection Sort when subarray size drops below a threshold (end - st < 7).  
• Standard Library Sort (library_sort.hpp): Wrapper around std::sort used as an industrial baseline in benchmarks.

2. Algorithm Breakdown


1. Selection Sort

• Core Idea: Conceptually divides the array into a sorted prefix and an unsorted suffix. On each pass, it scans the unsorted portion for the smallest element and swaps it into place at the boundary.  
• Key Steps:  
1. Scan the unsorted subarray to find the index of the minimum element.  
2. Swap the found minimum with the first element of the unsorted portion.  
3. Advance the sorted boundary forward by one position.  

2. Quick Sort (Lomuto Partition with Random Pivot)

• Core Idea: Uses a divide-and-conquer strategy by choosing a pivot, partitioning elements so smaller values sit to its left and larger values to its right, and recursively sorting both partitions.  
• Key Steps:  
1. Pick a random index within [st, end] and swap it with the last element to prevent worst-case degradation on already-sorted or reverse-sorted inputs.  
2. Lomuto Partitioning: Maintain a boundary pointer i for elements smaller than the pivot; iterate j through the subarray and swap elements smaller than the pivot to ++i.  
3. Place the pivot at i + 1 and recursively sort the left and right subarrays.

3. Merge Sort (Bottom-Up)

• Core Idea: An iterative alternative to recursive merge sort. Treats the array as n sorted runs of size 1, repeatedly merging adjacent pairs into sorted blocks of size 2, 4, 8, ... until the entire array is merged.  
• Key Steps:  
1. Iterate over subarray step sizes (1, 2, 4, ...).  
2. Merge adjacent blocks [i ... mid] and [mid + 1 ... end] into temporary buffers in sorted order.  
3. Copy the merged elements back into the primary array.  

3. Complexity Comparison


Algorithm | Best Case | Average Case | Worst Case | Space Complexity | Stable
|:---:|:---:|:---:|:---:|:---:|:---:|
Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No  
Quick Sort (Lomuto + Random Pivot) | O(n log n) | O(n log n) | O(n²)* | O(log n) | No  
Merge Sort (Bottom-Up) O(n log n) | O(n log n) | O(n log n)	| O(n) | Yes  
Combined Sort (Quick + Selection) | O(n log n)| O(n log n) | O(n²) | O(log n) | No  
Library Sort (std::sort) | O(n log n) | O(n log n) | O(n log n)	| O(log n) | No

*Note: While Lomuto Quick Sort has a theoretical O(n²) worst case, randomized pivot selection makes worst-case partitioning statistically negligible in practice.

4. Practical Use Cases

• Selection Sort:  
• Sorting very small arrays or small partitions inside hybrid sorting algorithms.  
• Memory-constrained environments (e.g., microcontrollers with limited flash/EEPROM write cycles) where minimizing the number of memory writes/swaps (O(n) swaps) is critical.  
• Quick Sort:  
• General-purpose, in-memory sorting of large datasets where average-case speed and CPU cache locality matter most.  
• Core building block in standard language runtimes (often paired with Insertion/Selection sort and Heap sort as Introsort).  
• Merge Sort:  
• External sorting when datasets exceed available RAM and must be merged from disk chunks.  
• Sorting linked lists, where sequential merging avoids the need for O(1) random index access.  
• Scenarios requiring guaranteed O(n log n) worst-case time and sort stability.

5. Execution Modes


1. Demonstration Mode: Generates a random array of 3D points of user-specified size n and prints the sorted output for all five algorithms.  
2. Benchmark Mode: Measures execution time in nanoseconds (std::chrono::high_resolution_clock) across three input distributions: Random, Almost Sorted, and Almost Reverse-Sorted arrays.