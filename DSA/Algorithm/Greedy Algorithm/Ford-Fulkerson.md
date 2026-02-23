## I. Overview
![[Pasted image 20251025103855.png]]
- [[Ford-Fulkerson]] algorithm is a [[Greedy Algorithm]] for calculating the maximum possible flow in a network or graph, so that it can be used for design network system or management of traffic.
- In [[Ford-Fulkerson]], we have some special terminologies
	- **Flow network**: a network of vertices and edges with a source (S) and a sink (T), in which each vertex except S and T can receive and send stuff, meanwhile S can only send and T can only receive stuff.
	- **Augmented path**: available path from S to T in the network graph.
	- **Residual graph**: the flow network that has additional possible flow.
	- **Residual capacity**: the capacity of the edge after subtracting the flow from the maximum capacity.
## II. Pseudocode
```sh
function ford_fulkerson (G, S, T)
	Initialize the flow in all edge as 0
	While there is an augmented path between S and T
		Add this path to the flow
		Update the residual graph until the residual capacity is 0 on that edge
```
## III. Complexity
- Time complexity of the [[Ford-Fulkerson]]'s algorithm is `O(VE^2)`
- Space complexity is `O(V)` as we use [[Queue]] for [[BFS]] searching.
## IV. Code
```c
int graph_ford_fulkerson (Graph *graph, int s, int t)
{
  Graph *rgraph = NULL;
  Vertex *temp;
  int i_s, i_t, i, i_parent, *parent = NULL, max_flow = 0, path_flow, path_capacity = 0;

  if (! graph || ! graph->numVertices || ! graph->vertices)
    return -1;

  i_s = graph_get_vertex_by_id (graph, s);
  if (i_s == UNKNOW_VETEX)
  {
    printf ("[%s,%d] Source vertex %d is not in the graph\n",
		    __func__, __LINE__, s);
    return -1;
  }

  i_t = graph_get_vertex_by_id (graph, t);
  if (i_t == UNKNOW_VETEX)
  {
    printf ("[%s,%d] Sink vertex %d is not in the graph\n",
		    __func__, __LINE__, t);
    return -1;
  }

  rgraph = graph_init (graph->numVertices);
  if (! rgraph)
  {
    printf ("[%s,%d] Fail to create the residual graph\n", __func__, __LINE__);
    return -1;
  }
  graph_copy (rgraph, graph);

  parent = (int *)malloc(graph->numVertices * sizeof (int));

  if (! parent)
  {
    printf ("[%s,%d] Fail to allocate memory for parent arry\n",
		    __func__, __LINE__);
    goto ERR_EXIT;
  }

  for (int i = 0; i < graph->numVertices; ++i)
    parent[i] = UNKNOW_VETEX;

  while (bfs_util (rgraph, s, t, parent))
  {
    path_flow = INFINITY;
    for (i = i_t; i != i_s; i = parent[i])
    {
      i_parent = parent[i];
      if (i_parent == UNKNOW_VETEX)
        break;

      if (rgraph->vertices[i_parent] && rgraph->vertices[i])
      {
        temp = rgraph->vertices[i_parent];
        while (temp)
        {
          if (temp->edge.dest == rgraph->vertices[i]->id)
            break;

          temp = temp->next;
        }
        if (temp)
          path_capacity = temp->edge.weight;
      }
      path_flow = MIN(path_flow, path_capacity);
    }

    for (i = i_t; i != i_s; i = parent[i])
    {
      i_parent = parent[i];
      if (i_parent == UNKNOW_VETEX)
        break;

      if (rgraph->vertices[i_parent] && rgraph->vertices[i])
      {
        graph_add_weight (rgraph, rgraph->vertices[i_parent]->id, rgraph->vertices[i]->id, path_flow);
      }
    }

    max_flow += path_flow;
  }

  printf ("Max Flow of the network is: %d\n", max_flow);

  if (parent)
    free (parent);
  parent = NULL;
  graph_deinit (rgraph);
  return max_flow;

ERR_EXIT:
  graph_deinit (rgraph);
  return -1;
}
```