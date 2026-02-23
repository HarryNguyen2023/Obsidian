## I. Overview
- Similar to [[AVL Tree]], [[Red-Black Tree]] is another type of self-balancing [[Binary Search Tree]], but instead of relying 100% of self-balancing operation on the **rotation**, [[Red-Black Tree]] use the `color` property to tackle the weakness of complex **rotation** operation of the [[AVL Tree]].
- The [[Red-Black Tree]] has the following property
	- Each node MUST be colored `red` or `black`
	- The root node MUST always be `black`
	- The leaf node MUST always be `black`
	- There MUST NOT be any 2 consecutive `red` nodes
	- The black-depth (**number of black nodes to the from current node to the leaf node**) of the left and right sub-trees of a node MUST be the same.
![[Pasted image 20251124215352.png]]
- If the **Red-Black** property can be maintained, it can assure that the longest sub-tree must not be twice as long as the shortest one.
- Besides the **rotation** operation of the [[rb Tree]], the [[Red-Black Tree]] employs **coloring** node, which takes less complexity than **rotation** to achieve the self-balancing characteristic, so that it suits database that normally requires **insertion** and **deletion** operations.
## II. Operation
### 1. Searching
- The pseudocode for searching in [[Red-Black Tree]] is similar to any other type of [[Binary Search Tree]]
```sh
rb_search (node, key)
	if node->key == key
		return node
	else if key < node->key
		return rb_search (node->left, key)
	else
		return rb_search (node->right, key)
```
### 2. Insertion
- The **insertion** operation of the [[Red-Black Tree]] is more complicated than that of [[AVL Tree]], since it will try as much as possible to perform `coloring` rather than `rotating`
- The new node to be inserted will always be `red` node, to avoid violating the `black-depth` property, since the `red` property can be solved easier using `coloring` technique
- We will divide the insertion algorithm of a [[Red-Black Tree]] into 2 main steps
	- Insertion
	- Insertion Fix (called when parent of the new node is `red` , since that violate the `red` property)
```sh
rb_insert (node, key)
	temp = node
	while (temp)
	{
		if (key < node->key)
		{
			if (temp->left)
				temp = temp->left
			else
				break
		}
		else if (key > node->key)
		{
			if (temp->right)
				temp = temp->right
			else
				break
		}
		else
			return temp   # Already exist
	}
	
	new_node = rb_new_node ()
	node->parent = temp
	
	if (new_node->parent->color == RED)
		rb_insert_fix ()
		
	return new_node
```
- The pseudocode of **insertion fix** algorithm can  be divided into 2 main case
	![[Pasted image 20251126061259.png]]
	- **Case 1**: Parent and uncle node are both `red`, then we need only to recolor them as `black`, since the new node is always `red`, color grandparent node as `black` and move up to treat it as the new node.
	![[Pasted image 20251126061337.png]]
	- **Case 2**: Uncle node is not `red`, then we need to perform `rotation` to separate new node and its parent
		![[Pasted image 20251126061511.png]]
		- First, we need to left rotate the parent node of the new node
		![[Pasted image 20251126061657.png]]
		- Then, we will recolor new node as `black` and its new parent as `red` after rotation
		![[Pasted image 20251126061740.png]]
		- Finally, we perform one more reverse rotation to balance the height of the tree
```sh
rb_insert_fix (node)
	while (node->color == RED && node->parent->color == RED)
	{
		# Case 1: Parent and uncle node are both RED
		if uncle->color == RED
			parent->color = BLACK
			uncle->parent = BLACK
			grand_parent->color = RED
			node = grand_parent
		# Case 2: Uncle is not RED, then perform rotation
		else if node == parent->right_child
			node = parent
			left_rotate (node)   # And vice versa if node is left child
		else
			parent->color = BLACK
			grand_parent->color = RED
			right_rotate (grand_parent) # And vice versa
	}
```
### 3. Deletion
- **Deletion** is absolutely the most complicated operation for not only [[Red-Black Tree]], but also many other type of tree in our future journey, since it must deal with many different scenario
- The **deletion** algorithm of the [[Red-Black Tree]] can also be divided into 2 smaller parts
	- Deletion of the node (similar to most of the [[Binary Search Tree]])
	- Fix the balance property after deletion
```sh
rb_delete (node, key)
	temp = node
	while (temp)
	{
		if (key < node->key)
			temp = temp->left
		else if (key > node->key)
			temp = temp->right
		else
			break
	}
	
	origin_color = temp->color
	if (rb_tree_is_leaf_node (temp))
		rb_tree_node_delete (temp)
	else if (rb_tree_has_one_child (temp))
		rb_tree_node_swap (temp, child)
		rb_tree_node_delete (child)
	else
		min_suc = rb_tree_get_min_suc (temp->right)
		rb_tree_node_swap (temp, min_suc)
		rb_delete (temp->right, key)
		
	if (origin_color == BLACK)
		rb_tree_delete_fix_balance ()
		
	return
```
- The **deletion fix** algorithm will be called when the color of the both the node to be deleted and the replace node are `black`, since that will violate the `black-depth` property, and the principle of this algorithm is based on the assumption that node `x` (which occupies deleted node `y`'s original position) has an extra black, which makes node `x` neither `red` or `black`, but either `doubly black` or `black-and-red`
- In case of `black-and-red` deletion or the node to be deleted and the node replaces it position have different color, 
	- **Case 1**: If the sibling of deleted node `x` is `red`
		![[Pasted image 20251126064632.png]]
		- Set the color of sibling `w` as `black` and of parent as `red`
		![[Pasted image 20251126064757.png]]
		- Perform rotation to rebalance the tree
	- **Case 2**: if both the right and the left child of sibling `w` are `black`
		![[Pasted image 20251126210227.png]]
		- Set the color of `w` as `red`
		- Assign parent of `x` as new `x`
	- **Case 3**: If the color of one of the child of `w` is `black`
		- Set the color of the other child as `black`
		- Set the color of sibling `w` as `red`
		![[Pasted image 20251126210332.png]]
		- Perform rotation on the sibling node `w`
		- Assign the new sibling node after rotation to `w`
	- **Case 4**: if no any above case match
		- Set the color of sibling `w` as the color of the parent of `x`
		- Set the color of the grand parent of `x` as `black`
		![[Pasted image 20251126210557.png]]
		- Set the color of one of the child of `w` as `black`
		![[Pasted image 20251126210625.png]]
		- Perform rotation on the parent of `w`
		- Set `x` as the new root node of the tree
	```sh
	rb_delete_fix (node)
		while node != root && node->color == BLACK
			# Case 1: Sibling of x if RED
			parent->color = RED
			sib->color = BLACK
			if (node == parent->left)
				left_rotate (node)
			else
				right_rotate (node)
			# Case 2: Color of both childs of new sibling after rotation are BLACK
			sib->color = RED
			node = node->parent
			# Case 3: Only one of sibling's childs has BLACK color
			sib->other_child->color = BLACK
			sib->color = RED
			rotate (sib)
			# Case 4: No above case is match
			sib->color = parent->color
			grand_parent->color = BLACK
			sib->one_child->color = BLACK
			rotate (parent)
			node = *root
			
	```