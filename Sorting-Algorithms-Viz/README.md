# Sorting Algorithms Performance Visualizer

A C++ benchmarking tool that implements and compares five standard sorting algorithms. It measures execution time across varying dataset sizes to empirically demonstrate time complexity.

## Implemented Algorithms
1.  **Bubble Sort**: Repeatedly swaps adjacent elements. Simple but inefficient (O(n^2)).
2.  **Selection Sort**: Finds the minimum element and places it in sorted order. (O(n^2)).
3.  **Insertion Sort**: Builds the sorted array one item at a time. Efficient for small sets.
4.  **Merge Sort**: A recursive Divide & Conquer algorithm. Stable O(n log n).
5.  **Quick Sort**: Uses a partitioning logic around a pivot. Average O(n log n).

## Benchmarking Methodology
- **Data**: Random integers.
- **Scale**: Tests datasets increasing in size (M) from 200,000 to 10,000,000 elements.
- **Timing**: Uses `std::chrono::high_resolution_clock` to capture execution time in milliseconds.
- This setup allows observing how O(n^2) algorithms degrade exponentially faster than O(n log n) as `M` increases.
