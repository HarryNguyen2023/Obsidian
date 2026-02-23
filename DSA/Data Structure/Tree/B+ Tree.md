## I. Overview
![[Pasted image 20251130114814.png]]
- [[B+ Tree]] is a more advanced data structure then [[B Tree]], used in database system and filesystems to maintain stored data in fast retrieval, especially from disk, in which the main difference between these 2 types of tree is that the actual data pointer of a key, is only stored at leaf node in [[B+ Tree]], and the internal nodes only play the role of **multi-level indexing** navigation, while it still inherit the main properties for fast disk accessing from [[B Tree]]
- Moreover, leaf node in [[B+ Tree]] are linked together using `linked-list`, which makes sequential and range queries more efficient.
## II. B Tree vs B+ Tree

| **Feature**                      | **B-Tree**                                  | **B+Tree**                                                                                    |
| -------------------------------- | ------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Storage of keys                  | Keys in internal nodes and leaf nodes       | Keys in internal nodes and leaf nodes (duplicated)                                            |
| Storage of actual data/records   | In both internal nodes and leaf nodes       | Only in leaf nodes                                                                            |
| Internal nodes contain data?     | Yes                                         | No (only keys + child pointers)                                                               |
| Leaf nodes linked together?      | Usually no                                  | Yes – linked with next/prev pointers                                                          |
| Range queries & sequential scans | Slow (data scattered across all levels)     | Very fast (follow leaf linked list)                                                           |
| Point query performance          | O(log n) – same as B+Tree                   | O(log n) – same as B-Tree                                                                     |
| Space efficiency                 | Slightly better (no key duplication)        | Slightly worse (keys repeated on the path to leaves)                                          |
| Tree height                      | Slightly shorter                            | Slightly taller                                                                               |
| Insertion/deletion complexity    | Slightly simpler                            | Slightly more complex (must update leaves only)                                               |
| Real-world usage                 | Rare today (some older or embedded systems) | Dominant – MySQL InnoDB, PostgreSQL, SQLite, SQL Server, Oracle, ext4, NTFS, XFS, Btrfs, etc. |
## III. Operation
### 1. Searching
- The search operation in [[B+ Tree]] is quite similar to that of [[B Tree]], but it must only stop when it reach the leaf node, since all data are stored there.
	- Use internal node as navigation to reach the leaf node.
	- Traverse the leaf node in the ascending order to find the matched key.
```c
BPlusTreeNode* bp_tree_search_util (BPlusTreeNode *root, int key, int *index)
{
  int i = 0;

  if (! root)
    return NULL;

  while (i < root->count && key > root->key[i])
    i++;

  if (root->is_leaf)
  {
    if (key == root->key[i])
    {
      *index = i;
      return root;
    }
    else
    {
      *index = -1;
      return NULL;
    }
  }
  else
  {
    if (key == root->key[i])
      i++;
  }

  return bp_tree_search_util (root->childs[i], key, index);
}
```
### 2. Insertion
- The insertion of the [[B+ Tree]] is almost similar to that of [[B Tree]], except that when we split the node to move up the median node
	- For leaf node split, we **copy** the key of the median key to the parent node.
	- For internal node split, we **move** the key of the median key to the parent node.
	- Actual data pointer is kept only at leaf node.
```c
BPlusTreeNode* bp_tree_insert_util (BPlusTreeNode **root, BPlusTreeNode *node, int t, int key, void *data)
{
  BPlusTreeNode* new_node = NULL;
  int i = 0, j = 0;

  if (! *root)
    return bp_tree_insert_first_node (t, key, data, NULL, NULL);

  while (i < node->count && key >= node->key[i])
    i++;

  if (node->is_leaf)
  {
    node = bp_tree_insert_node (node, key, data, NULL);
    if (node->count > 2 * t)
      return bp_tree_split_childs (root, node, t);

    return node;
  }

  return bp_tree_insert_util (root, node->childs[i], t, key, data);;
}
```
### 3. Deletion
- The deletion operation of [[B+ Tree]] is even more complicated than that of its adjacent neighbor [[B Tree]], as it also divide the deletion case into delete at leaf and at non-leaf node, however, at [[B+ Tree]], any key present in non-leaf node will also have a record at leaf node, and we have to remove both of them.
- The deletion steps for [[B+ Tree]]
	- Locate the leaf node which contain the node to be deleted
	- Delete the key in that leaf node
	- If `no of keys < t`, do the following step
		- Borrow a key from left or right sibling node, if they contain enough keys.
		- Else, merge the current leaf node with one of it siblings and modify the parent node as necessary
	- Remove all reference of the deleted key in internal node as well.
	- If the key is in the root node, updated the root node.
- 