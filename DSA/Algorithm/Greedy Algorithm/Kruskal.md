## I. Overview
![[Pasted image 20251025100406.png]]
- Similar to [[Prim]]'s algorithm, [[Kruskal]]'s algorithm is also used to find the [[Minimum Spanning Tree]] from a pre-defined graph, using the [[Greedy Algorithm]] approach.
- The main difference between those 2 algorithms is that the [[Kruskal]] sorts all the edges in general before performing the selection, while the [[Prim]]'s only deal with connected edges on a given vertex before moving to the next one.
- Thus, the [[Prim]]'s algorithm is more suitable for dense graph, while the [[Kruskal]]'s algorithm is best-fit for sparse graph.
## II. Pseudocode
```sh
function kruskal (G)
	1. Sort all edges in the graph by there weight by ascending order
	2. Visited each edge from the shortest one
	3. Add edges the does not cause the loop in the minimum spanning tree
	4. Keep adding all the edges until we visit all vertices
```
## III. Complexity
- The time complexity of the [[Kruskal]]'s algorithm is `O(E log E)` when using [[Priority Queue]] for sorting of the edges by weight.
## IV. Code
```c
int kruskal (Graph *graph, Graph* minimum_span_tree)
{
  int *visited = NULL;
  int graph_max_edges = 0, i, rv = 0, i_src, i_dest;
  PriorityQueue *pq = NULL;
  Vertex *temp = NULL;

  if ((! graph) || (! minimum_span_tree)
      || (! graph->numVertices) || (! graph->vertices)
      || (! minimum_span_tree->numVertices) || (! minimum_span_tree->vertices))
    return -1;

  visited = (int *)malloc(graph->numVertices * sizeof (int));
  if (! visited)
  {
    printf ("[%s,%d] Fail to allocate memory for visited array\n",
		    __func__, __LINE__);
    return -1;
  }
  memset (visited, 0, graph->numVertices * sizeof (int));

  graph_max_edges = ((graph->numVertices) * (graph->numVertices - 1));
  pq = pq_create (graph_max_edges, graph_edge_cmp, NULL);
  if (! pq)
  {
    printf ("[%s,%d] Fail to create priority queue!\n", __func__, __LINE__);
    return -1;
  }

  /* Add all edges into the priority queue */
  for (i = 0; i < graph->numVertices; ++i)
  {
    if (graph->vertices[i])
    {
      temp = graph->vertices[i];
      while (temp)
      {
        pq_add (pq, (void *)temp);
        temp = temp->next;
      }
    }
  }

  temp = NULL;
  while (! pq_is_empty (pq))
  {
    temp = (Vertex *)pq_extract_top(pq);
    if (temp)
    {
      i_src   = graph_get_vertex_by_id (graph, temp->id);
      i_dest  = graph_get_vertex_by_id (graph, temp->edge.dest);
      if (i_src != UNKNOW_VETEX
          && i_dest != UNKNOW_VETEX
          && ! (visited[i_src] == 1
                && visited[i_dest] == 1))
      {
        graph_add_edge (minimum_span_tree, temp->id, temp->edge.dest, temp->edge.weight);

        visited[i_src]  = 1;
        visited[i_dest] = 1;
      }
    }
  }

  pq_deinit (pq);
  if (visited)
    free (visited);
  visited = NULL;
  return 0;

ERR_EXIT:
  pq_deinit (pq);
  if (visited)
    free (visited);
  visited = NULL;
  return -1;
}
```