## I. Overview
![[Pasted image 20251025091706.png]]
- [[Prim]]'s Algorithm is used to build the [[Minimum Spanning Tree]] of a pre-defined graph, using the [[Greedy Algorithm]] approach, in which it will consider the best result at each step will lead to the overall optimized result of the final problem.
## II. Pseudocode
```sh
function prim (G)
	1. Start from an arbitrary vertex V in graph G
	2. Add each connected edge of V to priority queue Q
	3. Get the shortest edge which has the other end not have been visisted yet
	4. Add that edge to the minimum spanning tree and consider new V
	5. Repeat from step 2 - 4
```
- Thus, the [[Prim]]'s algorithm will perform best in a dense graph, where vertices are connected closely to each other.
## III. Complexity
- The time complexity of the [[Prim]]'s algorithm is $O(V^2)$.
## IV. Code
```c
int prim (Graph *graph, Graph* minimum_span_tree, int start)
{
  int *visited = NULL;
  int graph_max_edges = 0, i, rv = 0, i_src, i_dest, i_start;
  PriorityQueue *pq = NULL;
  Vertex *temp = NULL, *top = NULL;

  if ((! graph) || (! minimum_span_tree)
      || (! graph->numVertices) || (! graph->vertices)
      || (! minimum_span_tree->numVertices) || (! minimum_span_tree->vertices))
    return -1;

  i_start = graph_get_vertex_by_id (graph, start);
  if (i_start == UNKNOW_VETEX)
  {
    printf ("[%s,%d] Start vertex %d is not in the graph\n",
		    __func__, __LINE__, start);
    return -1;
  }

  visited = (int *)malloc(graph->numVertices * sizeof (int));
  if (! visited)
  {
    printf ("[%s,%d] Fail to allocate memory for visited array\n",
		    __func__, __LINE__);
    return -1;
  }
  memset (visited, 0, graph->numVertices * sizeof (int));

  graph_max_edges = graph->numVertices - 1;
  pq = pq_create (graph_max_edges, graph_edge_cmp, NULL);
  if (! pq)
  {
    printf ("[%s,%d] Fail to create priority queue!\n", __func__, __LINE__);
    goto ERR_EXIT;
  }

  while (i_start != UNKNOW_VETEX && visited[i_start] == 0
		 && graph->vertices[i_start])
  {
    visited[i_start] = 1;
    temp = graph->vertices[i_start];
    while (temp)
    {
      pq_add (pq, (void *)temp);

      temp = temp->next;
    }

    do
    {
      top = (Vertex *) pq_extract_top (pq);
      if (top)
      {
        i_start = graph_get_vertex_by_id (graph, top->edge.dest);
        if (i_start != UNKNOW_VETEX
            && visited[i_start] == 0)
        {
          graph_add_edge (minimum_span_tree, top->id, top->edge.dest, top->edge.weight);
          break;
        }
      }
    } while (! pq_is_empty (pq));

    pq_flush (pq);
  }

  pq_deinit (pq);
  if (visited)
    free (visited);
  visited = NULL;
  return 0;

ERR_EXIT:
  if (visited)
    free (visited);
  visited = NULL;
  return -1;
}
```