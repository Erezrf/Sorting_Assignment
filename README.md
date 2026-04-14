# Sorting Algorithms Benchmark
**Submitted by:**  Erez Rafaeli

## Project Overview
This project compares the performance of three sorting algorithms: **Selection Sort, Insertion Sort, and Merge Sort**. We measured their execution time across different array sizes and data orderings.

## 1. Random Arrays (Average Case)
In this experiment, we tested the algorithms on completely unsorted data.

![Random Case Graph](result1.png)

### Findings:
* **Merge Sort** is the most efficient due to its $O(n \log n)$ complexity.
* **Selection and Insertion Sort** follow a quadratic $O(n^2)$ curve, making them significantly slower as the array size increases.

---

## 2. Nearly Sorted Arrays (Adaptive Case)
Here, we tested the algorithms on arrays that were already 95% sorted (5% noise).

![Nearly Sorted Graph](result2.png)

### The "Flipped" Results:
* **Insertion Sort** dramatically improved, performing nearly as fast as Merge Sort. This is because Insertion Sort is **Adaptive**; it performs minimal operations when elements are already in place ($O(n)$ in the best case).
* **Selection Sort** remained slow. It is "blind" to the existing order and always performs $O(n^2)$ comparisons regardless of the input.