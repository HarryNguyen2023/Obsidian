## I. Overview
### 1. Introduction
- Absolutely, the goal of the [[Routing Algorithm]]s is to determine the good paths, from the sender to receivers, through the network of routers.
	- The paths can considered to be good **if it has the least cost**, in which **cost may reflects the physical lengths, the link speed (bandwidth), or the monetary cost of the link**.
	- However, in practice, the good paths will also be constrained by the [[Routing Policy]], such as `Router X, belongs to organization Y, should not forward any packets originating from the network owned by organization Z`.
	![[Pasted image 20250927124536.png]]
- There are, currently, 2 types of approaches for solving this routing problem
	- **Centralized**:
		- Computes the least-cost paths between a source and a destination **using a complete, global knowledge about the network**, meaning that the routers or any centralized controllers need to have the overview of the network topology, include the nodes, costs of edges, [[Routing Policy]], ...., in order to perform this type of [[Routing Algorithm]], or also called the [[Link-State]] algorithm. 
		- **Thus, it requires the nodes to exchanges all of their routing information to other nodes in the same network**.
	- **Decentralized**: 
		- The calculation of the least cost-path is carried out in an iterative, distributed manner by the routers, in which ==no node has the complete information about the costs and edges of the networks==. 
		- Instead, **each node will begins with only the knowledge of the costs of its own directly connected links**. 
		- Then, through the iterative process of calculation and exchange of information with its neighbors nodes, a node gradually, calculates the least cost-path to a destination or set of destination.
		- The decentralized algorithm is also called as the [[Distance-Vector]] algorithm.
### 2. Classification
- Besides the core implementation concept of the [[Routing Algorithm]], they can also be classified based on
	- **Static** or **Dynamic**: meaning whether the routing information database is updated dynamically, when the network changes, or it has to rely on the human intervention. (Note the most of the modern routing algorithm are dynamic)
	- **Load-sensitive** or **Load-insensitive**: which may use the link cost to imply the current level of congestion in the underlying link. However, most of modern [[Routing Algorithm]]s, nowadays, are **Load-insensitive**, as link cost does not explicitly reflect its current level of congestion.
## II. [[Link-State]] algorithm
- Recall that in a [[Link-State]] algorithm, the network topology and all the link costs are known, which, in practice, is accomplished by having each node broadcast [[Link-State]] information to all other nodes in the network, with each link-state packet contains the ID and cost of its attached links via protocol such as the [[OSPF]]
- The main [[Link-State]] algorithm using nowadays, is the [[Dijkstra]]'s algorithm, named after its inventor, which can compute the least-cost path from one node to all other nodes in the network graph, using a mechanism call [[Greedy Algorithm]].
	- After the *k*-th iteration of the algorithm, the least-cost path are known to *k* destination nodes, and among the least-cost path to all destination nodes, these *k* paths will have the *k* smallest costs, and we can also store the specific nodes on each of that *k* paths.
	- Since given *k* nodes, we must perform the search through over all the iterations is $n*(n+1)/2$ and thus the worst-case complexity of [[Dijkstra]] algorithm is $O(n^2)$.
![[Pasted image 20250927145537.png]]
- Consider, a special pathology, which includes a simple network topology where link costs reflect the delay that would be experienced, so that link costs are not symmetric $c(u,v) = c(v,u)$ only when load carried on both directions is the same.
	![[Pasted image 20250927150956.png]]
	- Thus, the result of the [[Link-State]] algorithm will be **the least-cost path lean to the counter-clockwise direction, and all the traffic in the topology will be forwarded on this direction**, which is not a desired result.
	- To prevent this problem, we may expect that all router run the [[Link-State]] at different time, so that the delay since by these router are different, but researches has shown that the router in the Internet can self-synchronization among themselves if executing the algorithm at the same period even at different instant of time.
		- **The best way to avoid such self-synchronization is for each router to randomize the time it send out a [[Link-State]] advertisement packet**.
## III. [[Distance-Vector]] algorithm
- In opposite to the [[Link-State]] algorithm, which utilizes the global information, [[Distance-Vector]] algorithm is iterative, asynchronous and distributed.
	- Each node will receive information from one or more of its attached neighbors, perform route calculation, and then distribute the result of its calculation back to its neighbors.
	- The process will be iterated until there is no more information to be exchanged between neighbors, and the algorithm is **self-terminating**.
	- The main idea of this algorithm is implemented using [[Bellman-Ford]] algorithm, which apply the [[Dynamic Programming]] approach.
	- The worst-case complexity of this algorithm is $O(|E|*|N|)$, so that the [[Distance-Vector]] algorithm will converge more slowly than the [[Link-State]] algorithm.
	- [[Distance-Vector]] algorithm is implemented in many routing protocols such as [[BGP]] and [[RIP]].
	![[Pasted image 20250928134220.png]]
- This algorithm will only be performed when it either sees a cost change in one of its directly attached links or receives a [[Distance-Vector]] update from some neighbor.
	- To be capable of updating its own forwarding table for a given destination $y$, node $x$ **only needs to known the neighboring node $v*(y)$ that is the next-hop router along the shortest path** to $y$ instead of the total shortest path.
### 1. Link cost change and link failure
- When a node running the [[Distance-Vector]] algorithm detects a change in the link cost from itself to a neighbor, it will update its distance vector and if there is a change of the least-cost path, it will inform its neighbors.
- However, this algorithm is easily vulnerable to **routing loop** problem, which leads to the huge propagation of **UPDATE** message between neighbors, before the algorithm can reach to a stable state.
![[Pasted image 20250928152814.png]]
### 2. Poison Reverse
- The above **routing loop** problem can be solved via using a technique called **Poison Reversed**, such that if $z$ routes through $y$ to reach $x$, then $z$ will advertise to $y$ that its distance to $x$ is infinity, even though that is not the truth, and $z$ will continue to advertise this wrong information as long as it route to $x$ via $y$.
## IV. Comparison

|                          | **Link-State**                                                                 | **Distance-Vector**                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Message Complexity**   | Requires O(\|N\|\|E\|) messages to be sent to all nodes in the network         | Messages needs to be only exchanged between directly connected neighbors at each iteration.          |
| **Speed of convergence** | Time complexity O($\|N\|^2$) (best O(E log N) if use [[Heap]] data structure). | Time complexity O(\|N\|\|E\|), but may experience routing loop and count-to-infinity problem.        |
| **Robustness**           | Route calculation is performed separately on each router, so better robustness | Route calculation is depended on neighbors' calculation, thus an error may affect the whole network. |
