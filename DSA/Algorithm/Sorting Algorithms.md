## I. Overview
- In modern computer system, sorting techniques play a very important role, since sorting is a prerequisite in many computer algorithms, especially [[Greedy Algorithm]] such as [[Dijkstra]] or [[Prim]], which utilize the [[Heap Sort]] using the [[Priority Queue]].
- Moreover, sorting before storing an element inside a database also helps to reduce searching time, which is a critical performance requirement in large data system, nowadays.
- Currently, we can divide [[Sorting Algorithms]] into 3 main types, each of which has its own advantages and disadvantages
	- Linear sort.
	- [[Divide-and-Conquer]] sort.
	- Pattern sort.
- We must understanding the core property of each [[Sorting Algorithms]] in order to select the most suitable one for our usage.
## II. Classification
### 1. Linear sort
- **Linear sort** is the most simple and naive type of [[Sorting Algorithms]], as its name implies, we simply traversing linearly along the array and swap the element in our desired order.
- The advantages of **Linear sort** is the direct and simple approach, which makes the code size small and easy to be implemented.
- However, when compare about the time complexity, most of the **Linear** [[Sorting Algorithms]] performs the worst as their worst-case complexity is normally `O(n^2)`
- Thus, **Linear** [[Sorting Algorithms]] is suitable for application that does not requires low time complexity, as well as having a small array size.
#### a. Bubble sort
- [[Bubble Sort]] works simply by **continuously compare 2 adjacency elements inside an array and swap them if they are not in order, and at the end of each loop the largest or smallest element will be put at the end of the array**, so that in the next loop we can reduce the number of element to be checked to (n - 1).
```c
int bubble_sort (int *arr, int size)
{
  int i, j, swapped = 0;

  if (! arr || ! size)
    return -1;

  for (i = 0; i < size - 1; ++i)
  {
    for (j = 0; j < size - i - 1; ++j)
    {
      if (arr[j] > arr[j + 1])
      {
        swap (&arr[j], &arr[j + 1]);
        swapped = 1;
      }
    }
    if (! swapped)
      break;
  }

  return 0;
}
```
- Time complexity
	- Best case : `O(n)`
	- Worst case: `O(n^2)` 
	- Average case: `O(n^2)`
- Space complexity: `O(1) or O(2) in case of optimization version`.
#### b. Selection sort
- [[Selection Sort]] is another **Linear** [[Sorting Algorithms]], but it works a little bit different from the [[Bubble Sort]] above, as it try to **find the current smallest or largest during each loop and will swap that element to the current first position of the array**, and at the end of each loop, the smallest or largest element will be swapped to the current first position of the array and the first position in the next loop will then be moved to the right.
```c
int selection_sort (int *arr, int size)
{
  int i, j, min_indx;

  if (! arr || ! size)
    return -1;

  for (i = 0; i < size; ++i)
  {
    min_indx = i;
    for (j =  i + 1; j < size; ++j)
    {
      if (arr[j] < arr[min_indx])
        min_indx = j;
    }
    if (min_indx != i)
      swap (&arr[min_indx], &arr[i]);
  }

  return 0;
}
```
- Time complexity
	- Best case : `O(n^2)`
	- Worst case: `O(n^2)` 
	- Average case: `O(n^2)`
- Space complexity: `O(1)`.
#### c. Insertion sort
- [[Insertion Sort]] utilizes the principle similar to arranging the cards in our hand during card games, that it assumes all element to the left of the current checking element has been sorted, and if the current checking element is not in the intended order, we will find a proper space in the left to insert the element.
```c
int insertion_sort (int *arr, int size)
{
  int i, j, key;

  if (! arr || ! size)
    return -1;

  for (i = 1; i < size; ++i)
  {
    key = arr[i];
    j   = i - 1;
    while (j >= 0 && key < arr[j])
    {
      arr[j + 1] = arr[j];
      j--;
    }
    arr[j + 1] = key;
  }

  return 0;
}
```
- Time complexity
	- Best case : `O(n)`
	- Worst case: `O(n^2)` 
	- Average case: `O(n^2)`
- Space complexity: `O(1)`.
#### d. Shell sort
- [[Shell Sort]] is the generalized version of the [[Insertion Sort]], as instead of compare the unordered elements to all the elements on its left side, the [[Shell Sort]] only compare the elements with other elements inside of its same **interval** (or the pre-determined distance between elements), and as the interval become smaller after each loop, the array will be rearranged correctly.
- [[Insertion Sort]] does not perform well when the close elements are far apart. [[Shell Sort]] helps in reducing the distance between the close elements. Thus, there will be less number of swapping to be performed.
	- There are many different ways to implement this sequence **interval**
	![[Pasted image 20251102073629.png]]
```c
int shell_sort (int *arr, int size)
{
  int i, j, interval, key, swapped = 0;

  if (! arr || ! size)
    return -1;

  for (interval = size / 2; interval >= 1; interval /= 2)
  {
    for (i = interval; i < size; i++)
    {
      key = arr[i];
      j = i;
      while (j >= interval && arr[j - interval] > key)
      {
        arr[j] = arr[j - interval];
        j -= interval;
      }
      arr[j] = key;
    }
  }

  return 0;
}
```
- Time complexity
	- Best case : `O(n log n)`
	- Worst case: `O(n^2)` 
	- Average case: `O(n log n)`
- Space complexity: `O(1)`.
### 2. [[Divide-and-Conquer]] sort
- These [[Sorting Algorithms]] implies the [[Divide-and-Conquer]] approach to divide the original array into individual elements using [[Recursion]], before trying to rearrange these elements into an intended order.
- Sine these algorithms using [[Recursion]] to sequentially separate the original arrays into 2 smaller halves, similar to a [[Binary Tree]], the time complexity is reduced to worst-case `O (n log n)`, must better then **Linear sort** for large array.
- On the other hand, we have to trade the space complexity to achieve the above faster computation, as the [[Recursion]] technique requires large [[Stack]] overhead to `O(n)`
- Thus, in general, [[Divide-and-Conquer]] sort is more suitable for applications that highly concentrate on time complexity and have large data size, as well as the programmer must have a deep understanding of [[Divide-and-Conquer]], as well as [[Recursion]].
#### a. Merge sort
- [[Merge Sort]] is a great example of how [[Divide-and-Conquer]] is implemented, as first it uses [[Recursion]] to continuously divide the array into 2 smaller sub-halves, until it reach the individual elements. Then, there is a **Merge** function to compare between these halves and arrange the elements into the new array with desired order.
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
- Time complexity
	- Best case : `O(n log n)`
	- Worst case: `O(n log n)` 
	- Average case: `O(n log n)`
- Space complexity: `O(n)`.
#### b. Quick sort
- While [[Merge Sort]] utilizes the **bottom-up** manner, the [[Quick Sort]] depends on **top-down** approach, by trying to use a pivot (normally the last element of these array), and swapping to achieve an array that all element smaller than the pivot must be on the left side of that and vice versa. Then, it will use [[Recursion]] to divide the original arrays into smaller halves until it reaches individual elements, and on the way to these individual elements, the array has been rearranged so that when the [[Recursion]] is returned back, it has been in the intended order.
```c
int quick_sort_partition (int *arr, int start, int end)
{
  int pivot, i, j;

  if (! arr || start >= end)
    return -1;

  pivot = arr[end];
  i     = (start - 1);

  for (j = start; j < end; ++j)
  {
    if (arr[j] < pivot)
    {
      i++;
      swap (&arr[i], &arr[j]);
    }
  }
  swap (&arr[i + 1], &arr[end]);
  return (i + 1);
}

int quick_sort_util (int *arr, int start, int end)
{
  int pivot;

  if (start < end)
  {
    pivot = quick_sort_partition (arr, start, end);
    quick_sort_util (arr, start, pivot - 1);
    quick_sort_util (arr, pivot + 1, end);
  }
  return 0;
}
```
- Time complexity
	- Best case : `O(n log n)`
	- Worst case: `O(n^2)` 
	- Average case: `O(n log n)`
- Space complexity: `O(log n)`.
### 3. Pattern sort
- **Pattern sort** are the [[Sorting Algorithms]] that does not directly compare elements with each other to rearrange the array, but utilizes the difference in some patterns of the input parameters to divide the arrays into sub-arrays, and then use some of the above [[Sorting Algorithms]] to sort these sub-arrays and then combine into an intended order.
- As these [[Sorting Algorithms]] first divide the arrays into sub-arrays using some of their patterns, before actually comparing the elements, it make the [[Sorting Algorithms]] become more efficient in the average case.
- The drawbacks is that the code must be longer and harder to be implemented.
- Each of these **Pattern** [[Sorting Algorithms]] is suitable for different type of arrays and we must have a deep understanding of them to implement correctly.
#### a. Counting sort
- [[Counting Sort]] is an non-comparative [[Sorting Algorithms]], as it utilizes the frequencies of each elements in order to select the correct position of them, including the following step.
	- Calculate the frequencies of each element from `0->max`
	- Calculate the cummulative frequencies of these elements.
	- Then calculate the correct position.
- Since there is no comparison, it has better performance then comparison-based [[Sorting Algorithms]], but it will not perform verry well in array with separated elements and having a large maximum elements.
```c
int count_sort (int *arr, int size, int **out_arr)
{
  int *freq_arr, max, old_max, i, rv = 0;

  if (! arr || ! size)
    return -1;

  max = arr[0];
  freq_arr = (int *)malloc((max + 1) * sizeof(int));
  if (! freq_arr)
  {
    printf ("[%s,%d] Fail to allocate memory for character frequency array\n",
            __func__, __LINE__);
    return -1;
  }
  memset (freq_arr, 0, (max + 1) * sizeof(int));
  freq_arr[max]++;

  for (i = 1; i < size; ++i)
  {
    if (arr[i] > max)
    {
      old_max = max;
      max     = arr[i];

      freq_arr = (int *)realloc(freq_arr, (max + 1) * sizeof(int));
      if (! freq_arr)
      {
        printf ("[%s,%d] Fail to allocate memory for character frequency array\n",
              __func__, __LINE__);
        return -1;
      }
      memset (freq_arr + old_max + 1, 0, (max - old_max) * sizeof (int));
    }
    freq_arr[arr[i]]++;
  }

  for (i = 1; i < max + 1; ++i)
    freq_arr[i] += freq_arr[i - 1];

  *out_arr = (int *)malloc(size * sizeof(int));
  if (! *out_arr)
  {
    printf ("[%s,%d] Fail to allocate memory for output array\n",
              __func__, __LINE__);
    rv = -1;
    goto EXIT;
  }
  memset (*out_arr, 0, size * sizeof(int));

  for (i = size - 1; i >= 0; --i)
  {
    (*out_arr)[freq_arr[arr[i]] - 1] = arr[i];
    freq_arr[arr[i]]--;
  }

EXIT:
  if (freq_arr) free (freq_arr);
  freq_arr = NULL;
  return rv;
}
```
 Time complexity
	- Best case : `O(n + max)`
	- Worst case: `O(n + max)` 
	- Average case: `O(n + max)`
- Space complexity: `O(max)`.
#### b. Radix sort
- [[Radix Sort]] works by comparing the each digits of the elements to achieve the desired sorted array, and it utilizes other **comparison-based** [[Sorting Algorithms]] for this mission.
- [[Radix Sort]] performs best, when elements in the input array have small number of digits, while the complexity is depended on the **comparison-based** [[Sorting Algorithms]] that is used.
```c
int bubble_sort_radix (int *arr, int size, int place)
{
  int i, j, swapped = 0;

  if (! arr || ! size)
    return -1;

  for (i = 0; i < size - 1; ++i)
  {
    for (j = 0; j < size - i - 1; ++j)
    {
      if (((arr[j] / place) % 10) > ((arr[j + 1] / place) % 10))
      {
        swap (&arr[j], &arr[j + 1]);
        swapped = 1;
      }
    }
    if (! swapped)
      break;
  }

  return 0;
}

int radix_sort (int *arr, int size)
{
  int max, i;

  if (! arr || ! size)
    return -1;

  max = get_max (arr, size);
  if (max == -1)
    return -1;

  for (i = 1; (max / i) > 0; i *= 10)
    bubble_sort_radix (arr, size, i);

  return 0;
}
```
#### c. Bucket sort
- [[Bucket Sort]] works by divide the elements into **bucket**s based on some characteristics (e.g. the divergence when divide the element for 10, ...), before using some **comparison-based** [[Sorting Algorithms]] to sort each of these **bucket**, before combine them to achieve the desired result.
- Thus, the [[Bucket Sort]] complexity is depending on the type of [[Sorting Algorithms]] it used to sort the **bucket**s, and it will perform best when elements are scattered uniformly over those **bucket**s.
```c
int bucket_sort (int *arr, int size)
{
  Bucket *bucket_list;
  int i, div, rv = 0;

  if (! arr || ! size)
    return -1;

  bucket_list = (Bucket *)malloc(11 * sizeof (Bucket));
  if (! bucket_list)
  {
    printf ("[%s,%d] Fail to allocate memory for bucket list\n", 
		    __func__, __LINE__);
    return -1;
  }

  for (i = 0; i < 11; ++i)
  {
    bucket_list[i].bucket = NULL;
    bucket_list[i].size   = 0;
  }

  for (i = 0; i < size; ++i)
  {
    div = arr[i] / 10;
    if (div > 9)
      div = 10;
    else if (div < 0)
      div = 0;

    bucket_list[div].bucket = (int *)realloc(bucket_list[div].bucket, ++(bucket_list[div].size) * sizeof (int));
    if (! bucket_list[div].bucket)
    {
      printf ("[%s,%d] Fail to allocate memory for bucket %d\n", 
		      __func__, __LINE__, div);
      rv = -1;
      goto EXIT;
    }
    bucket_list[div].bucket[bucket_list[div].size - 1] = arr[i];
  }

  memset (arr, 0, size * sizeof(int));
  size = 0;
  for (i = 0; i < 11; ++i)
  {
    if (bucket_list[i].bucket && bucket_list[i].size)
    {
      selection_sort (bucket_list[i].bucket, bucket_list[i].size);
      memcpy (arr + size, bucket_list[i].bucket, bucket_list[i].size * sizeof (int));
      size += bucket_list[i].size;
    }
  }

EXIT:
  for (i = 0; i < 11; ++i)
  {
    if (bucket_list[i].bucket)
      free (bucket_list[i].bucket);
    bucket_list[i].bucket = NULL;
  }
  if (bucket_list)  free (bucket_list);
  bucket_list = NULL;
  return rv;
}
```
#### d. Heap sort
- [[Heap Sort]] is a very famous [[Sorting Algorithms]] as it utilizes the **[[Binary Tree]] Heap** (the core of the [[Priority Queue]]), to build the **max/min heap** before swapping the root of the heap to the end of the array, and reduce the size of the heap by 1, before continuing until we reach the final result.
- Systems concerned with security and embedded systems such as Linux Kernel use Heap Sort because of the `O(n log n)` upper bound on Heapsort's running time and constant `O(1)` upper bound on its auxiliary storage.
```c
int heap_sort_heapify (int *arr, int size, int i)
{
  int largest = i, left, right;

  if (! arr || ! size)
    return -1;

  left  = 2 * i + 1;
  right = 2 * i + 2;
  if (left < size && arr[left] > arr[largest])
    largest = left;
  if (right < size && arr[right] > arr[largest])
    largest = right;

  if (largest != i)
  {
    swap (&arr[i], &arr[largest]);
    heap_sort_heapify (arr, size, largest);
  }

  return 0;
}

int heap_sort (int *arr, int size)
{
  int i;

  if (! arr || ! size)
    return -1;

  /* Build max heap */
  for (i = size / 2 - 1; i >= 0; i--)
    heap_sort_heapify (arr, size, i);

  /* Do heap sort */
  for (i = size - 1; i >= 0; i--)
  {
    swap (&arr[0], &arr[i]);

    heap_sort_heapify (arr, i, 0);
  }

  return 0;
}
```
Time complexity
	- Best case : `O(n log n)`
	- Worst case: `O(n log n)` 
	- Average case: `O(n log n)`
- Space complexity: `O(1)`.

