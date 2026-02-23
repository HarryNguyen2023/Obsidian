## I. Overview
![[Pasted image 20251130095508.png]]
- [[B Tree]] is a specialized balanced `m-way` tree designed to optimize data access, compliment for [[Binary Search Tree]] such as [[AVL Tree]] and [[Red-Black Tree]], especially on disk-based storage devices (for database and file systems), since
	- Hard-disk I/O is extremely expensive, as one disk read/write costs roughly the same as `10000-100000` CPU instructions, as they must use mechanical reader device to rotate the disk for accessing pages.
		- A [[Binary Search Tree]] typically has height `log2(n)`, so for 10 million nodes, height is about 25, or it means we must make 25 disk accesses in the worst case just to find or insert one record, which is unacceptable for database.
	- Each node in [[Binary Search Tree]] is tiny, as it normally store 1 key and 2 pointers (left, right)
		- When stored on disk, each node is read in a separate blocks, and disk read can occur only in block/pages scale (`4KB, 8KB, 16KB, ...`), so that the most of the block memory is wasted during each read.
- [[B Tree]] has been invented to solve the above problems by allow the storing of many key and data in only 1 node

| **Feature**                | **Binary Tree** |      **B Tree**       |
| :------------------------- | :-------------: | :-------------------: |
| Keys per node              |        1        |       100-1000        |
| Children per node          |        2        |       101-1001        |
| Height of 10 million keys  |     ~ 23-30     |         ~ 2-3         |
| Disk accesses (worst case) |     ~ 25-30     |          ~ 3          |
| Block utilization          |    Very low     | Very height (67-100%) |
- [[B Tree]] has become very populated in large indexing database such as `Oracle, SQL, MySQL, ...`, and file system such as `NTFS, ext4, HFS+, ...`
- Each node in [[B Tree]] must maintain the below properties
	- The tree is associated with an order `t`, which decides the width of each node in the [[B Tree]]
	- Each node must have `t <= keys <= 2t` and `t + 1 <= children <= 2t + 1`, only root node can be allowed to have `1 <= keys` and `0 <= childrens`.
	- Keys in one node must be maintained in the ascending order from left to right.
	- All leaf nodes are in the same level.
## II. Operation
### 1. Search
- Searching in an [[B Tree]] is also quite similar to [[Binary Search Tree]]
	- Start from root node
	- Loop until we find a key match or a key larger then our searching key in the current node
	- If match, return node
	- If node is leaf, return null (not found)
	- Else
		- If key larger than the largest key in the node, continue to search on the right most child
		- Else, continue to search on the left child of the first larger key.
```c
BTreeNode* b_tree_search_util (BTreeNode *root, int key, int *index)
{
  int i = 0;

  if (! root)
    return NULL;

  while (i < root->count && key > root->key[i])
    i++;

  if (key == root->key[i])
  {
    *index = i;
    return root;
  }

  if (root->is_leaf)
  {
    *index = -1;
    return NULL;
  }

  return b_tree_search_util (root->childs[i], key, index);
}
```
### 2. Insert
- The **insertion** operation of the [[B Tree]] is quite different from the [[Binary Search Tree]], since it will try to insert key into leaf node, and only when the node is full, we will split the node into children and parent node.
- The insertion operation includes following steps
	- Find the leaf node to insert the key into the tree
	- Insert the key into the node in ascending order.
	- After insertion, if the node is full `no. of keys > 2t`, perform splitting the node into 2 children node and move the median key up to the parent node.
		- The key point here is that, even though the principle of the [[B Tree]] allows only maximum of `2*t` keys, we should allocate memory for `2*t + 1` keys and `2*t +2` children, in order to make the `split_child` operation become easier.
```c
BTreeNode* b_tree_insert_util (BTreeNode **root, BTreeNode *node, int t, int key, void *data)
{
  BTreeNode* new_node = NULL;
  int i = 0, j = 0;

  if (! node)
    return b_tree_insert_first_node (t, key, data, NULL, NULL);

  while (i < node->count && key > node->key[i])
    i++;

  if (key == node->key[i])
    return node;

  if (node->is_leaf)
  {
    node = b_tree_insert_node (node, key, data, NULL);
    if (node->count > 2 * t)
      return b_tree_split_childs (root, node, t);

    return node;
  }

  return b_tree_insert_util (root, node->childs[i], t, key, data);;
}
```
### 3. Deletion
- Deletion is perhaps the hardest operation of the [[B Tree]], as in opposite to the insertion algorithm, the **deletion** must deal of the violation of the minimum number of keys in a node.
- The deletion steps
	- Find the node which contain the key to be deleted.
	- If node is leaf, after removing the key from the node, if `no of keys < t`, do the following operation
		- If left sibling has more then `t` keys, borrow from it through parent.
		- Else if right sibling has more then `t` keys, borrow from it through parent.
		- Else, merge it with one of it sibling and move down a key from the parent node.
	- Else if internal node
		- If the in-order predecessor has more than `t` keys, swap it with the key to be deleted, and perform deletion on the left sub-tree.
		- Else if the in-order successor has more than `t` keys, swap it with the key to be deleted and perform deletion on the right sub-tree.
		- Else, merge the left and the right children together
		- If internal node, then has `no of keys < t`, shrink the height of the tree, by merging it with its parent node.
```c
BTreeNode* b_tree_remove_until (BTreeNode **root, BTreeNode *node, int t, int key)
{
  BTreeNode* del_node = NULL;
  int del_key_index = -1;

  if (! node)
    return NULL;

  del_node = b_tree_search_util (node, key, &del_key_index);
  if (! del_node || del_key_index < 0)
  {
    printf ("Key %d does not exists in B Tree\n", key);
    return NULL;
  }

  if (del_node->is_leaf)
    b_tree_remove_from_leaf (root, del_node, t, del_key_index);
  else
    b_tree_remove_from_non_leaf (root, del_node, t, del_key_index);

  return node;
}

void b_tree_remove_from_leaf (BTreeNode **root, BTreeNode *node, int t, int index)
{
  int ret = 0;

  if (! node || ! node->is_leaf
      || index < 0 || index >= node->count)
    return;

  b_tree_remove_node (node, index);
  if (node->count < t)
  {
    ret = b_tree_borrow_from_left_sib (node, t);
    if (ret != 0)
    {
      ret = b_tree_borrow_from_right_sib (node, t);
      if (ret != 0)
      {
        b_tree_merge_from_parent (root, t, node);
      }
    }
  }

  return;
}

void b_tree_remove_from_non_leaf (BTreeNode **root, BTreeNode *node, int t, int index)
{
  int i;
  BTreeNode *temp = NULL, *sib = NULL, *parent = NULL;

  if (! node || node->is_leaf
      || index < 0 || index >= node->count)
    return;

  if (node->childs[index] && node->childs[index]->count > t)
  {
    temp = b_tree_get_inorder_pred (node, index);
    if (temp)
    {
      b_tree_remove_node (node, index);
      b_tree_insert_node (node, temp->key[temp->count - 1], temp->data[temp->count - 1], NULL);
      b_tree_remove_until (root, node->childs[index], t, temp->key[temp->count - 1]);
    }
  }
  else if (node->childs[index + 1] && node->childs[index + 1]->count > t)
  {
    temp = b_tree_get_inorder_succ (node, index);
    if (temp)
    {
      b_tree_remove_node (node, index);
      b_tree_insert_node (node, temp->key[0], temp->data[0], NULL);
      b_tree_remove_until (root, node->childs[index + 1], t, temp->key[0]);
    }
  }
  else
  {
    temp = b_tree_merge_node (node->childs[index], node->childs[index + 1]);
    if (temp)
    {
      for (i = index + 1; i <= node->count - 1; ++i)
        node->childs[i] = node->childs[i + 1];
    }
    b_tree_remove_node (node, index);
    if (node->count < t)
    {
      b_tree_node_fill (root, node);
    }
  }

  return;
}
```