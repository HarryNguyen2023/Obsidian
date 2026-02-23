## I. Overview
![[Pasted image 20251008214339.png]]
- [[Priority Queue]] is a special type of [[Queue]], in which each element is associated with a **priority value**, and elements are **served on the basic of their priority**, so that higher priority element is served first (the higher priority can associate to both higher or lower priority value), instead of the **FIFO** order in conventional [[Queue]].
- In case elements with the same priority occur, they are served according to their order in the [[Queue]].
## II. Implementation
- [[Priority Queue]] can be implemented using an array, a [[Linked List]], a [[Heap]], or a **Binary Search Tree** ([[BST]]).
	- Among these data structure, [[Heap]] provides an efficient implementation of the [[Priority Queue]].
- The [[Asymptotic Analysis]] of different implementations of [[Priority Queue]]
![[Pasted image 20251008214716.png]]
## III. Operations
### 1. Insertion of element
![[Pasted image 20251008214929.png]]
```
1. Insert the new element at the end of the heap
2. Heapify the heap
```
### 2. Delete an element
![[Pasted image 20251008214952.png]]
```
1. Select the element to be delete
2. Swap it with the last element
3. Remove the last element
4. Heapify the heap
```
## IV. Applications
- [[Dijkstra]]'s Algorithm
- Implementing [[Stack]]
- [[Load Balancing]] and interrupt handling in the [[OS]]
- Data compression in [[Huffman coding]].