## I. Overview
![[Pasted image 20251124214836.png]]
- [[AVL Tree]] (named after its inventors **Georgy Adelson -Velsky & Landis**) is a kind of self-balancing [[Binary Search Tree]] (tree which has at most 2 children, the left one has smaller key than the parent, while the right child has a larger key than the parent, for achieving `Olog(n)` searching time complexity)
- [[AVL Tree]] maintains one more extra factor called `balance` ( the difference between the height of the left sub-tree and the right sub-tree), which must be remained in the range of `-1,0,1` to achieve the self-balancing property, which is implemented using operation called **rotation**.
- There are 2 main types of rotation
	- Left rotation
	- Right rotation
- Since [[AVL Tree]] has a very good balancing property, it is suit for database which require must searching operation.
	- On the other hand, the **rotation** operation to maintain the balance property of the [[AVL Tree]] take a considerable amount of resource during **insertion** and **deletion** operations, other kinds of self-balancing tree such as [[Red-Black Tree]] is more suitable for database that **insertion** and **deletion** usually takes place.
## II. Operation
### 1. Search
- Pseudocode of the [[AVL Tree]] is similar to any other type of tree in the family of [[Binary Search Tree]]
```sh
avl_search (node, key)
	if node->key == key
		return node
	else if key < node->key
		return avl_search (node->left, key)
	else
		return avl_search (node->right, key)
```
### 2. Insertion
- The pseudocode of the [[AVL Tree]] insertion algorithm is very direct and easy to understand
```sh
avl_insert (node, key)
	if key < node->key
		node->left = avl_insert (node->left, key)
	else if key > node->key
		node->right = avl_insert (node->right, key)
	else
		if node
			return node /* Already exist */
		new_node = avl_new_node ()
		
		/*
	     *       p
	     *      /
	     *    x
	     *   /
	     *  y
	     */
		if balance > 1
			&& key < node->left->key
		  return avl_rotate_right ()
			
		/*
	     * p
	     *  \
	     *   x
	     *    \
	     *     y
	     */
	  if (balance < -1
	      && key > node->right->key)
	    return avl_tree_rotate_left
	    
	  /*
	   *       p
	   *      /
	   *    x
	   *     \
	   *      y
	   */
	  if (balance > 1
	      && key > node->left->key)
	    node->left = avl_tree_rotate_left (root, node->left)
	    return avl_tree_rotate_right;
  
	  /*
	   *   p
	   *    \
	   *     x
	   *    /
	   *   y
	   */
	  if (balance < -1
	      && key < node->right->key)
	    node->right = avl_tree_rotate_right (root, node->right);
	    return avl_tree_rotate_left 

	  return node;
```
### 3. Deletion
- The **deletion** algorithm is the most difficult operation in the [[AVL Tree]]
```sh
avl_delete (node ,key)
	if node == NULL
		return
	if key < node->key
		avl_delete (node->left, key)
	else if key > node->key
		avl_delete (node->right, key)
	else
		if (avl_node_is_leaf (node))
			avl_remove_node (node)
		else if (avl_node_has_one_child (node))
			avl_node_swap (node, child)
			avl_remove_node (child)
		else
			avl_get_min_successor (node->right)
			avl_node_swap (node, min_succ)
			avl_delete (node->right, key)
		
		/*
	     *       p
	     *      /
	     *    x
	     *   /
	     *  y
	     */
		if balance > 1
			&& key < node->left->key
		  return avl_rotate_right ()
			
		/*
	     * p
	     *  \
	     *   x
	     *    \
	     *     y
	     */
	  if (balance < -1
	      && key > node->right->key)
	    return avl_tree_rotate_left
	    
	  /*
	   *       p
	   *      /
	   *    x
	   *     \
	   *      y
	   */
	  if (balance > 1
	      && key > node->left->key)
	    node->left = avl_tree_rotate_left (root, node->left)
	    return avl_tree_rotate_right;
  
	  /*
	   *   p
	   *    \
	   *     x
	   *    /
	   *   y
	   */
	  if (balance < -1
	      && key < node->right->key)
	    node->right = avl_tree_rotate_right (root, node->right);
	    return avl_tree_rotate_left 

	  return node;
```
## III. Summary
- The [[AVL Tree]] has a great self-balancing property, with very clear and direct operation (left and right rotation), thus it is used widely for indexing large database, whose the most frequent operation is **searching** rather than **insertion** and **deletion**.
- [[AVL Tree]] is suitable for database that use wide-distribution integer key.