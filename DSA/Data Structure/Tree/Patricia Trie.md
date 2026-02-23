## I. Overview![[Pasted image 20251201212959.png]]
- [[Patricia Trie]] stands for (**Practical Algorithm to Retrieve Information Coded in Alphanumeric**)  is a space-optimized variant of a [[Trie]] (prefix tree), specifically designed for storing and retrieving strings (or sequence of keys) very efficiently.
- The idea behinds of [[Patricia Trie]] is to eliminate nodes that have only one child by compressing chains of single-child node into a single node that stores the entire substring (the `edge label`), so that the space complexity as well as the time complexity for searching or inserting/deleting is much better than the normal [[Trie]].
	- Each node in the [[Patricia Trie]] contains an index of the bit to be tested to decide which path to take out of that node (`key length)
	- Data is stored in internal nodes and we use links to point back upwards to the correct internal node in the [[Trie]].
- The main difference between [[Patricia Trie]] and normal [[Trie]]

| **Feature**          | **Standard Trie**                                   | **Patricia Trie**                                                          |
| -------------------- | --------------------------------------------------- | -------------------------------------------------------------------------- |
| Edge labels          | Single character                                    | Substring of any length                                                    |
| Internal nodes       | One per character                                   | Only at branching points or key ends                                       |
| Nodes with one child | Common (waste space)                                | Eliminated (compressed)                                                    |
| Space complexity     | `O (n x m)` where m is max key length               | Much closer to `O (n)`                                                     |
| Lookup/Insert/Delete | `O (m)` time                                        | `O (k)` where `k` is number of nodes traversed (`<< m`)                    |
| Typical use case     | Where we need prefix information at every character | Fast exact-match lookups, IP routing tables, autocomplete with low memory. |
## II. Operation
### 1. Search
```sh
ptree_lookup (tree, key, key_length)
	node = tree->top;
	while (node && node->key_length <= key_length
			&& KEY_MATCH (node->key, key))
	{
		if (node->key_length == key_length)
			return node;
			
		match = node;
		node = node->link[CHECK_BIT (key)];
	}
```
### 2. Insertion
- The insertion of the [[Patricia Trie]] is very direct and mostly handle 2 main case.
	- New node is directly insert as leaf node.
	- A temp node must be inserted as the new node need to make a new branch.
```c
struct ptree_node *
ptree_node_get (struct ptree *tree, unsigned char *key, unsigned int key_length)
{
  struct ptree_node *node = NULL, *match = NULL, *new_node = NULL;

  if (! tree || ! key || key_length > tree->max_key_length)
    return NULL;

  node = tree->top;
  while (node && node->key_length <= key_length
        && ptree_key_match (node->key, node->key_length, key, key_length))
  {
    if (node->key_length == key_length)
      return ptree_lock_node (node);

    match = node;
    node = node->link[ptree_check_bit(key, node->key_length + 1)];
  }

  if (node == NULL)
  {
    new_node = ptree_node_set (tree, key, key_length);
    if (! new_node)
      return NULL;

    if (match)
      ptree_node_set_link (match, new_node);
    else
      tree->top = new_node;
  }
  else
  {
    new_node = ptree_node_common (key, key_length, node);
    if (! new_node)
      return NULL;

    if (match)
      ptree_node_set_link (match, new_node);
    else
      tree->top = new_node;

    new_node->tree = tree;
    if (new_node->key_length != key_length)
    {
      match = new_node;
      new_node = ptree_node_set (tree, key, key_length);
      ptree_node_set_link (match, new_node);
    }
  }

  return new_node;
}
```
### 3. Deletion
- The deletion of the [[Patricia Trie]] is similar to that of a binary tree, without consider of self-balancing
```c
void
ptree_node_remove (struct ptree_node *node)
{
  if (! node || (node->p_left && node->p_right))
    return;

  if (node->p_left)
  {
    if (node->parent == NULL)
      node->tree->top = node->p_left;
    else if (node == node->parent->p_left)
      node->parent->p_left = node->p_left;
    else
      node->parent->p_right = node->p_left;

    node->p_left->parent = node->parent;
  }
  else if (node->p_right)
  {
    if (node->parent == NULL)
      node->tree->top = node->p_right;
    else if (node == node->parent->p_left)
      node->parent->p_left = node->p_right;
    else
      node->parent->p_right = node->p_right;

    node->p_right->parent = node->parent;
  }
  else
  {
    if (node->parent == NULL)
      node->tree->top = NULL;
    else if (node == node->parent->p_left)
      node->parent->p_left = NULL;
    else
      node->parent->p_right = NULL;
  }

  ptree_node_free (node);
  return;
}
```