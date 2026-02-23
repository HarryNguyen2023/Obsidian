## I. Overview
![[Pasted image 20251004104642.png]]
- [[Graph]] data structure is a collection of **nodes** (also called **vertices**) that have data and are connected to each other via **edges**.
- For example, all of **Facebook** is a collection of nodes such as User, Photo, Group, Page, ... 
## II. Terminology
- **Adjacency**: a vertex is said to be adjacent to another vertex if there is an edge connecting between them.
- **Path**: A sequence of edge that allows us to go from vertex `X` to vertex `Y` is called a path, and absolutely, in large graph, there can be more than 1 path to traverse from `X` to `Y`.
- **Directed graph**: is a [[Graph]] in which an edge `(u,v)` does not mean that there is also an edge `(v,u)`as well, and there graphs use arrows to represents the direction of the edges.
## III. Representation
- [[Graph]] can be represented in 2 ways
	- [[Adjacency Matrix]]
	- [[Adjacency List]]
### 1. [[Adjacency Matrix]]
- This is simply an 2D array of `VxV` vertices, in which each row and column represent a vertex.
- If the value of any element `a[i][j]` is 1, then there is an edge connecting from `i->j`, not vice versa.
![[Pasted image 20251004105827.png]]
- **The drawback of this representation is that the memory size for storing the graph is quadratic increase to the number of vertices in the graph**.
```c
#include <stdio.h>
#include <stdlib.h>

void graph_init (int **graph, int size)
{
	int i = 0;

	if (! size)
		return;
		
	graph = calloc (size, sizeof (int *));
	if (! graph)
		return;

	for (i = 0; i < size; ++i)
	{
		*(graph + i) = calloc (size, sizeof(int));
		if (! *(graph + i))
			goto ERR;
	}
	return;

ERR:
	for (i; i >= 0; i--)
	{
		free (*(graph + i));
	}
	free (graph);
}
```
### 2. [[Adjacency List]]
- To solve the memory problem for storing large [[Graph]], we have invented the [[Adjacency List]], which is an array of [[Linked List]].
- The index of the array represent a vertex and each element in the [[Linked List]] represents the other vertex that form an edge with the original vertex.
![[Pasted image 20251004110329.png]]
- The code for initialization of the [[Adjacency List]]
```c
typedef struct Vertex {
    int id;
    struct Vertex* next;
    struct Vertex* prev;
} Vertex;

typedef struct Graph {
    int numVertices;
    Vertex** vertices;
} Graph;

Graph* graph_init(int numVertices)
{
  int i;
  if (numVertices <= 0 || numVertices > MAX_VERTICES) {
      printf("Error: Number of vertices must be between 1 and %d\n", 
      MAX_VERTICES);
      return NULL;
  }

  Graph* graph = (Graph*)malloc(sizeof(Graph));
  if (! graph)
  {
	  printf ("Fail to allocate memory for graph!\n");
	  return NULL;
  }

  graph->numVertices = numVertices;
  graph->vertices = malloc(numVertices * sizeof(Vertex *));
  if (! graph->vertices)
  {
	  printf ("Fail to allocate memory for vertices!\n");
	  return NULL;
  }

  for (i = 0; i < numVertices; i++) {
      graph->vertices[i] = NULL;
  }

  return graph;
}
```
### 3. Comparison

| **Aspect**                          | **Adjacency Matrix**                                                               | **Adjacency List**                                                                                 |
| ----------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Structure**                       | A 2D array of size `V × V`, where `V` is the number of vertices.                   | An array (or list) of lists, where each vertex has a list of its adjacent vertices.                |
| **Space Complexity**                | `O(V²)` regardless of the number of edges.                                         | `O(V + E)` for undirected graphs, `O(V + 2E)` for directed graphs, where E is the number of edges. |
| **Time Complexity: Add Edge**       | `O(1)` – Simply update the cell `(i, j)` to 1 or the edge weight.                  | `O(1)` – Append the neighbor to the list (assuming dynamic array or linked list).                  |
| **Time Complexity: Remove Edge**    | `O(1)` – Set the cell `(i, j)` to 0.                                               | `O(d)` where d is the degree of the vertex (need to search the list).                              |
| **Time Complexity: Check Edge**     | `O(1)` – Check the value at cell `(i, j)`.                                         | `O(d)` – Search the adjacency list of vertex `i` for vertex `j`.                                   |
| **Time Complexity: Find Neighbors** | `O(V)` – Scan the entire row `i` to find all neighbors of vertex `i`.              | `O(1)` to access the list, then `O(d)` to iterate through neighbors.                               |
| **Memory Efficiency**               | Less efficient for sparse graphs due to `O(V²) `space, even with few edges.        | More efficient for sparse graphs as it only stores actual edges (`O(V + E)`).                      |
| **Suitability**                     | Best for dense graphs (`E` close to `V²`) or when frequent edge checks are needed. | Best for sparse graphs (`E` much smaller than `V²`) or when iterating over neighbors is common.    |
| **Weighted Graphs**                 | Easily supports weights by storing weight values in the matrix cells.              | Supports weights by storing pairs (vertex, weight) in the adjacency list.                          |
| **Dynamic Graphs**                  | Less flexible for adding/removing vertices (requires resizing the matrix).         | More flexible for adding/removing vertices (just update the list).                                 |
| **Advance Processing**              | Allow the implementation of [[GPU]] for matrix operation.                          | Not extensible easily for implementation of parallel computing.                                    |