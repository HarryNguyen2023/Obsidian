## I. Overview
![[Pasted image 20251025090912.png]]
- A [[Spanning Tree]] is a sub-component of an **undirected connected** [[Graph]], which must includes all vertices of the graph with a minimum possible number of edges.
	- If any vertex of a [[Graph]] is missed, then it is not the [[Spanning Tree]] of the graph.
- The total number of [[Spanning Tree]]s with `n` vertices that can be created from a complete graph is equal to $n^{n-2}$.
- Since each edges in the graph may have different weights, we use the term **Minimum [[Spanning Tree]]** to represent the [[Spanning Tree]] with the smallest sum of edges' weight.
## II. Algorithms
- To find the [[Minimum Spanning Tree]] from a static graph, we may have 2 algorithms
	- [[Prim]]'s Algorithm
	- [[Kruskal]]'s Algorithm
## III. Application
- [[Spanning Tree]] and [[Minimum Spanning Tree]] has multiple practical applications
	- Find the shortest paths to reach from `X` to a collection of different positions `{Y,Z,...}` for **Grab** share.
	- [[Spanning Tree Protocol]] in computer network, that use to prevent loop in layer 2 switching.
	- To design networks such as telecommunication networks, water supply networks and electrical grids.