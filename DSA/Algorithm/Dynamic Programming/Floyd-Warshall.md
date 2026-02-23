## I. Overview
- [[Floyd-Warshall]] is a [[Dynamic Programming]] algorithm used to find the shortest path between all pair of vertices in a weighted network graph, instead of the shortest path from 1 source vertex to other vertices like [[Bellman-Ford]] algorithm.
- [[Floyd-Warshall]] can works on both directed and undirected graph, but it CAN NOT deal with graph consisting **negative weight cycle**.
## II. Pseudocode
- The [[Floyd-Warshall]] works on the idea quite similar to [[Bellman-Ford]] that, if the weight of the path from source to destination is larger than the weight of the path from source to destination via an intermediate node, we will update the weight of the path, and we will sequentially loop around all the graph.
- By using [[Dynamic Programming]], the calculation of sub-paths is save so that we can easily get the necessary weight later, and save the CPU calculation.
```sh
function floyd_warshall (G)
	for each intermidate node k
		for each source vertex i
			for each destination vertex j
				if w (i,j) > w (i,k) + w(k,j)
					w(i,j) = w (i,k) + w(k,j)
end
```
## III. Complexity
- The time complexity of the algorithm is `O(V^3)`, as there is 3 loop with constant time.
- The space complexity of the algorithm is `O(V^2)` since we have to maintain a matrix `V x V`
## IV. Code
```c
int floyd_warshall (Graph *graph, GraphMat **g_mat)
{
  int i, j, k;

  if (! graph || ! graph->numVertices || ! graph->vertices)
    return -1;

  graph_convert_list_to_matrix (graph, g_mat);

  if (! (*g_mat))
  {
    printf ("[%s,%d] Fail to create graph matrix\n", __func__, __LINE__);
    return -1;
  }

  for (k = 0; k < (*g_mat)->numVertices; ++k)
  {
    for (i = 0; i < (*g_mat)->numVertices; ++i)
    {
      for (j = 0; j < (*g_mat)->numVertices; ++j)
      {
        if ((*g_mat)->vertices[i][k] + (*g_mat)->vertices[k][j] < (*g_mat)->vertices[i][j])
          (*g_mat)->vertices[i][j] = (*g_mat)->vertices[i][k] + (*g_mat)->vertices[k][j];
      }
    }
  }

  return 0;
}
```