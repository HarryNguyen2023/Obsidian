## I. Overview
![[Pasted image 20251012215630.png]]
- Instead of using the [[Greedy Algorithm]] as [[Dijkstra]], [[Bellman-Ford]] uses [[Dynamic Programming]] approach to solve the shortest-path-first algorithm.
- Another advantage of [[Bellman-Ford]] compares to [[Dijkstra]]'s algorithm is that it can deal with [[Graph]] containing negative weights, since it can create **negative weight cycle** that will reduce the total path distance by coming back to the same point.
	- In practice, **Negative weight** can be used to represent a lot of phenomena like cashflow, the heat released/absorbed in a chemical reaction.
- [[Bellman-Ford]] algorithm is used as the core [[Distance-Vector]] algorithm for the calculation of **inter-AS** paths in [[BGP]] protocol in networking system.
## II. Pseudocode
- Here the component of the algorithm include
	- **Input**: [[Graph]], source vertex.
	- **Output**:  Distances to other Vertices, Previous vertex to each this vertex.
```sh
function bellman_ford (G, S)
	for each vertex V in G
		dist[V] <- Infinity
		prev[V] <- NULL
	dist[S] = 0
	
	for each vertex V in G
		for each edge (U,V) in G
			tempDistance <- dist[U] + edge_weight(U, V)
		      if tempDistance < dist[V]
		        dist[V] <- tempDistance
		        prev[V] <- U
	
	for each vertex V in G	        
		if dist[U] + edge_weight(U, V) < dist[V]
			Error: Negative Cycle exists
	
	return dist[], prev[]
```
## III. Complexity
- Time complexity: `O(VE)`
- Space complexity: `O(V)`
## IV. Code
```c
int bellman_ford (Graph *graph, int src, int *distance, int 
*prev_node)
{
  int i, temp_dist;
  Vertex *temp = NULL;
  if (!graph || !graph->vertices || !graph->numVertices
      || !distance || !prev_node)
    return -1;

  if (src >= graph->numVertices)
  {
    printf ("Error: src % larger then number of vertices %d\n",
            src, graph->numVertices);
    return -1;
  }

  for (i = 0; i < graph->numVertices; ++i)
  {
    if (i != src)
    {
      distance[i]     = INFINITY;
      prev_node[i]    = UNKNOW_VETEX;
    }
  }
  distance[src]   = 0;
  prev_node[src]  = UNKNOW_VETEX;

  /* Update distance for src's neighbors */
  temp = graph->vertices[src];
  while (temp)
  {
    distance[temp->edge.dest]   = temp->edge.weight;
    prev_node[temp->edge.dest]  = src;
  
    temp = temp->next;
  }

  for (i = 0; i < graph->numVertices; ++i)
  {
    temp = graph->vertices[i];
    while (temp)
    {
      temp_dist = distance[temp->id] + temp->edge.weight;
      if (temp_dist < distance[temp->edge.dest])
      {
        distance[temp->edge.dest]  = temp_dist;
        prev_node[temp->edge.dest] = temp->id;
      }
      temp = temp->next;
    }
  }

  /* Detect negative weight cycle */
  for (i = 0; i < graph->numVertices; ++i)
  {
    temp = graph->vertices[i];
    while (temp)
    {
      temp_dist = distance[temp->id] + temp->edge.weight;
      if (temp_dist < distance[temp->edge.dest])
      {
        printf ("[%s,%d] Error: Detected negative weight cycles!\n",
		        __func__, __LINE__);
        return -1;
      }
      temp = temp->next;
    }
  }

  return 0;
}
```
