## I. Overview
- The [[Master Theorem]] is a formula for solving recurrence relations ([[Divide-and-Conquer]] algorithm) in a simple and quick way.
- These recurrence relations must have the form
```sh
T(n) = aT(n/b) + f(n)
where,
n = size of the input
a = number of subproblems
n/b = size of each sub-problem, all are assumed to be the same size
f(n) = cost of the work done outside of the recursive call, which includes the cost of dividing the problem and cost of merging the solutions.

Here, a >= 1 and b > 1 are constants, and f(n) is an asymtoptically positive function.
```
## II. Operation
- If `a >= 1` and `b > 1` are constants and `f(n)`, is an asymptotically positive function, then the time complexity of a recursive function is given by
```sh
T(n) = aT(n/b) + f(n)

where, T(n) has the following asymptotic bounds
	1. If f(n) = O(n^(logb(a-e))), then T(n) = Theta(n^(logb(a)))
	2. If f(n) = Theta(n^(logb(a))), then T(n) = Theta(n^(logb(a) * log(n)))
	3. If f(n) = Omega(n^(logb(a+e))), then T(n) = Theta(f(n))
	   
e > 0 is a constant
```
- Or in the other word, we can express the above condition by
1. If the cost of solving the sub-problems at each level increases by a certain factor, the value of `f(n)` will become polynomial smaller than than `n^(logb(a))`. Thus, the time complexity is oppressed by the cost of the last  level, e.g. `n^(logb(a))`
2. If the cost of solving the sub-problem at each level is nearly equal, then the value of `f(n)` will be `n^(logb(a))`. Thus, the time complexity will be `f(n)` times the total number of levels `n^logb(a) * log(n)`
3. If the cost of solving the sub-problems at each level decreases by a certain factor, the value of `f(n)` will become polynomial larger then `n^(logb(a))`. Thus, the time complexity is oppressed by the cost of `f(n)`.
- Example
```sh
T(n) = 3T(n/2) + n^2
Here:
	a = 3
	b = 2
	f(n) = n^2
	
	Here, logb(a) = log2(3) < 2
	Then, f(n) > n^(logb(a+e)), which is case 3
	Thus, T(n) = Theta(n^2)
```
