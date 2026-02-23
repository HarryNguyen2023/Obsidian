## I. Overview
- The efficiency of an algorithm depends on the amount of **time, storage** and other resources required to execute the algorithm.
- An algorithm may not have the same performance for different types of input, with the increase in the input size, the performance will absolutely change.
- **[[Asymptotic Analysis]] is the study about the change in the performance of the algorithm with the change in the order of the input size**.
## II. Asymptotic Notation
- Asymptotic notation is the mathematical notation used to describe the running time of an algorithm when the input tend towards `->` a particular value or a limiting value.
- For example, the [[Bubble Sort]] algorithm will perform best when the input data has already been sorted, with the time taken by the algorithm is linear, but when the input data is in the reverse order, the algorithm will takes the maximum time (quadratic) to sort the elements.
- There are mainly 3 asymptotic notations to cover these different cases
	- Big-O
	- Omega
	- Theta
### 1. Big-O notation
- Represent the **upper bound** of the running time of the algorithm, or the **worst-case** complexity.
```
O(g(n)) = { f(n): there exist positive constants c and n0
            such that 0 ≤ f(n) ≤ cg(n) for all n ≥ n0 }
```
![[Pasted image 20251003215951.png]]
- The above expression can be described as a function `f(n)` belongs to the set `O(g(n))` if there exists a positive constant `c` such that `0<f(n)<cg(n)`, as `n` is sufficiently large.
- Thus, for any value of `n`, the running time of an algorithm does not cross the time provided by `O(g(n))`
- The Big-O notation is the mot widely used, since we are always interested in the **worst-case** scenario.
### 2. Omega notation
- In opposite to the Big-O, Omega notation represents the **lower bound** of the running time of an algorithm, and provides the **best-case** complexity of the algorithm.
```
Ω(g(n)) = { f(n): there exist positive constants c and n0 
            such that 0 ≤ cg(n) ≤ f(n) for all n ≥ n0 }
```
![[Pasted image 20251003220602.png]]
### 3. Theta notation
- This notation encloses the function from above and below, and since it represents **both the upper and lower bound** of the running time of an algorithm, it is used for analyzing the **average-case** of the algorithm.
```
Θ(g(n)) = { f(n): there exist positive constants c1, c2 and n0
            such that 0 ≤ c1g(n) ≤ f(n) ≤ c2g(n) for all n ≥ n0 }
```
![[Pasted image 20251003220848.png]]
## III. Example

| **Notation**    | **Name**     | **Examples**                |
| --------------- | ------------ | --------------------------- |
| `O(1)`          | Constant     | Hash Table lookup           |
| `O(log(n))`     | Logarithmic  | Binary Search               |
| `O(n)`          | Linear       | Linear search               |
| `O(n * log(n))` | Linearithmic | Merge sort, Quick sort      |
| `O(n^2)`        | Quadratic    | Bubble sort, nested loops   |
| `O(2^n)`        | Exponential  | Recursive Fibonacci         |
| `O(n!)`         | Factorial    | Travelling salesman (brute) |
