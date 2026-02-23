## I. Overview
- [[Divide-and-Conquer]] is a strategy of solving a large problem by
	- Divide the problem into smaller sub-problems
	- Solving the sub-problems
	- Combine the result of the sub-problems into the desired output.
- To use the [[Divide-and-Conquer]] algorithm, [[Recursion]] technique is used, as it a great tool to breaking the down large set into smaller sub-set, before sequentially combine them in the opposite direction using the [[Stack]].
## II. Operation
- The operation steps involves
	- **Divide**: divide the given problem into sub-problems using [[Recursion]].
	- **Conquer**: solve the smaller sub-problems recursively, and if the sub-problems is small enough, solve it directly.
	- **Combine**: combine the solutions of the sub-problems that are the part of the recursive process to solve the actual problem.
- A great example of [[Divide-and-Conquer]] algorithm is [[Merge Sort]]
	- Suppose the input array is
	![[Pasted image 20251030211813.png]]
	- **Divide** the input array into 2 halves
	![[Pasted image 20251030211840.png]]
	- And recursively continue to divide the halves into smaller sub-halves, until we get individual elements
	![[Pasted image 20251030211934.png]]
	- Then, combine the individual elements in a sorted manner, in which the **conquer** and **combine** steps go side by side
	![[Pasted image 20251030212022.png]]
- The example code for [[Merge Sort]]
```c
void merge_array (int *arr, int start, int mid, int end)
{
  int *merge_arr = NULL, i, j, k;

  if (! arr || start > end || start > mid || mid > end)
    return;

  merge_arr = (int *)malloc((end - start + 1) * sizeof (int));
  if (! merge_arr)
  {
    printf ("[%s,%d] Fail to allocate memory for the merge array", 
		    __func__, __LINE__);
    return;
  }
  memset (merge_arr, 0, (end - start + 1) * sizeof (int));

  i = start;
  j = mid + 1;
  k = 0;
  while (i <= mid && j <= end)
  {
    if (arr[i] < arr[j])
      merge_arr[k++] = arr[i++];
    else if (arr[j] < arr[i])
      merge_arr[k++] = arr[j++];
    else
    {
      merge_arr[k++] = arr[i++];
      merge_arr[k++] = arr[j++];
    }
  }

  while (i <= mid)
  {
    merge_arr[k++] = arr[i++];
  }

  while (j <= end)
  {
    merge_arr[k++] = arr[j++];
  }
  memcpy (arr + start, merge_arr, (end - start + 1) * sizeof (int));

  if (merge_arr)  free (merge_arr);
  merge_arr = NULL;
  return;
}

void merge_sort_util (int *arr, int start, int end)
{
  int mid;

  if (! arr || start >= end)
    return;

  mid = (start + end - 1) / 2;
  merge_sort_util (arr, start, mid);
  merge_sort_util (arr, mid + 1, end);
  merge_array (arr, start, mid, end);
}
```
## III. Asymptotic analysis
- The time complexity of the [[Divide-and-Conquer]] algorithm is computed using the [[Master Theorem]]
## IV. Divide and conquer vs Dynamic programming
- The [[Divide-and-Conquer]] and [[Dynamic Programming]] algorithms share the same common as they all break the big problems into sub-problems. However, while the sub-problems in [[Dynamic Programming]] have overlapping feature whose results are stored for further calculation usage, the sub-problems in [[Divide-and-Conquer]] is not mandated to overlap with each other, and they will be solved recursively.
- For example, the difference in these 2 algorithms when implementing **Fibonacci** problem
```sh
------------------ Divide and Conquer ---------------------
fib(n)
    If n < 2, return 1
    Else , return f(n - 1) + f(n -2)
    
------------------ Dynamic Programming --------------------
mem = []
fib(n)
    If n in mem: return mem[n] 
    else,     
        If n < 2, f = 1
        else , f = f(n - 1) + f(n -2)
        mem[n] = f
        return f
```
## V. Advantage of Divide and Conquer
- The complexity for the multiplication of 2 matrices using the naive method is `O(n^3)`, whereas using the [[Divide-and-Conquer]] approach is `O(n^2.8074)`
- Suitable for multi-processing system.
- Make efficient use of memory cache.