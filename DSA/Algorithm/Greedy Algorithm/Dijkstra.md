## I. Overview
![[Pasted image 20251011111306.png]]
- [[Dijkstra]]'s algorithm work on the basis that any sub-path `B->D` of the shortest path `A->D` is also the shortest path between `B` and `D`.
- [[Dijkstra]]' s algorithm uses this property in the opposite direction, as it over-estimate the distance of each vertex from the starting vertex, then visiting each node and its neighbor to find the shortest sub-path to those neighbors.
- This algorithm uses a [[Greedy Algorithm]] approach **as it senses that we find the next best solution hoping that the end result will be the best solution of the whole problem**.
- [[Dijkstra]]'s algorithm is used widely in networking [[Routing Algorithm]] such as [[OSPF]] or [[IS-IS]] to find shortest path between 2 destinations for routing purpose.
## II. Pseudocode
- Notice that the component of the algorithm include
	- **Input**: [[Graph]], source vertex
	- **Output**: Distances to other Vertices, Previous vertex to each this vertex.
```sh
function Dijkstra (Graph, Src)
	for each Vertex in Graph
		distance[Vertex] <- Infinity
		privious[Vertex] <- NULL
		Add Vertex to the Priority Queue Q
	distance[Src] <- 0 

	while Q is not empty
		U <- extract MIN from Q (MIN is closest to Src)
		for each unvisited neighbor V or U
			if distance[U] < distance[U] + edge_weight (U, V)
				distance[V] <- distance[U] + edge_weight (U, V)
				previous[V] <- U
	return distance[], previous[]				
```
## III. Complexity
- Time complexity according to [[Asymptotic Analysis]] is: `O(E log V)`
	- `E`: number of edges in the [[Graph]].
	- `V`: number of vertices in the [[Graph]].
- Space complexity: `O(V)`
## IV. Code
```c
int dijkstra (Graph *graph, int src, int *distance, int *prev_node,
              int (*pq_cmp)(void *, void *), int (*pq_node_dump)
              (void *))
{
  int i, temp_dist;
  PriorityQueue *pq = NULL;
  Vertex *min = NULL, *temp;
  PathNode *path = NULL;

  if (!graph || !graph->vertices || !graph->numVertices
      || !distance || !prev_node)
    return -1;

  if (src >= graph->numVertices)
  {
    printf ("Error: src % larger then number of vertices %d\n",
            src, graph->numVertices);
    return -1;
  }

  pq = pq_create (graph->numVertices, pq_cmp, pq_node_dump);
  if (! pq)
  {
    printf ("[%s,%d] Fail to create priority queue!\n",
            __func__, __LINE__);
    return -1;
  }

  path = (PathNode *)calloc(graph->numVertices, sizeof(PathNode));
  if (! path)
  {
    printf ("[%s,%d] Error: Can not allocate memory for path!\n", 
		    __func__, __LINE__);
    return -1;
  }

  for (i = 0; i < graph->numVertices; ++i)
  {
    if (i != src)
    {
      distance[i]     = INFINITY;
      prev_node[i]    = UNKNOW_VETEX;
    }
    else
    {
      distance[i]     = 0;
      prev_node[i]    = src;
    }
    path[i].dist = &distance[i];
    path[i].V    = graph->vertices[i];
    pq_add (pq, &path[i]);

  }

  while (! pq_is_empty (pq))
  {
    min = ((PathNode *)pq_extract_top(pq))->V;
    while (min)
    {
      temp_dist = distance[min->id] + min->edge.weight;
      if (temp_dist < distance[min->edge.dest])
      {
        distance[min->edge.dest]  = temp_dist;
        prev_node[min->edge.dest] = min->id;
      }
      min = min->next;
    }
  }

  pq_deinit (pq);
  return 0;
}
```