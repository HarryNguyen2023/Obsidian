## I. Overview
- [[Dynamic Programming]] is a programming technique in computer science used to solve problems that have overlapping subproblems and optimal substructure property.
- **If any problem can be divided into subproblems, which in turn are divided into even smaller problems, and if there are overlapping among these subproblems, then the solutions of these subproblems can be save for future reference**, and help reduce the actual CPU usage.
- A very good example of the [[Dynamic Programming]] is **Fibonacii** sequence, in which the problem can be divided into smaller subproblems in the following way
	```sh
	F(0) = 0
	F(1) = 1
	F(2) = F(1) + F(0)
	F(3) = F(2) + F(1)
	F(4) = F(3) + F(2)
	```
	- As we can see that the result of the previous **Fibonacci** number is used to compute the next one, which show the overlapping property of the problem.
## II. Operation
- [[Dynamic Programming]] works by storing the result of subproblems so that when their solutions are required, they are at hand and we do not need to recalculate them, which is also called **memoization**.
```sh
var m = map(0 → 0, 1 → 1)
function fib(n)
    if key n is not in map m 
        m[n] = fib(n − 1) + fib(n − 2)
    return m[n]
```
- [[Dynamic Programming]] by **memoization** is a **top-down** approach to a [[Dynamic Programming]], and by reversing the direction in which the algorithms works, by starting from the base case and working towards the solution, we can also implement [[Dynamic Programming]] in a **bottom-up** manner.
```sh
function fib(n)
    if n = 0
        return 0
    else
        var prevFib = 0, currFib = 1
        repeat n − 1 times
            var newFib = prevFib + currFib
            prevFib = currFib
            currFib  = newFib
    return currentFib
```
## III. Recursion vs Dynamic Programming
- [[Dynamic Programming]] is mostly applied to recursive algorithms, which is not a coincidence as most optimization problems require recursion and [[Dynamic Programming]] is used for optimization.
- But not all problems that use recursion can be solved by [[Dynamic Programming]]. Unless there is a presence of overlapping subproblems like in the **Fibonacci** sequence problem above, a recursion can only reach the solution using the [[Divide-and-Conquer]] approach.
## IV. Greedy algorithm vs Dynamic Programming
- [[Greedy Algorithm]] is another tool for optimization in computer science, however, [[Greedy Algorithm]] look for locally optimum solutions or in other words, a greedy choice, in the hopes of finding the global optimum.
- [[Dynamic Programming]], on the other hand, finds the optimal solution to subproblems and then makes an informed choice to combine the results of those subproblems to find the most optimum solution.