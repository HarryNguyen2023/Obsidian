## I. Overview
- [[Huffman Coding]] is a technique of compressing data to reduce its size without losing any of the details., which was invented by **David Huffman**.
- [[Huffman Coding]] is generally used in compress the data which there are frequently occurring character, and it is the core of many compression format, nowadays, such as GZIP, BZIP2, PKZIP, ...
- [[Huffman Coding]] is considered a [[Greedy Algorithm]] as it uses the number of occurrence of each symbol for deciding the position of that symbol in the final encoding scheme.
## II. Operation
- The [[Huffman Coding]] works by building a [[Binary Tree]], in which leaf nodes are the symbols in the original string, while each root node is the sum of the frequency of its 2 child nodes.
- Each edge in the [[Binary Tree]] is encoded with a **prefix code** to prevent ambiguity when decoding the original string from the [[Binary Tree]].
- The **pseudocode** of the algorithm
```sh
function huffman_coding (S)
	Count the frquency of each symbol in the string
	Put those symbol in a priority queue to sort by ascending order of their frequency
	Make each unique character as the leaf node of the tree
	Create an empty node Z, whose frequency is the sum of its child frequencies
	Remove the 2 first minimum frequencies from the Q
	Insert node Z into the tree
	Repeat until the Q is empty
	For each non-leaf node, assign 0 to the left edge and 1 to the right edge
```
![[Pasted image 20251026105556.png]]
- Suppose we have the original string with the following frequency
![[Pasted image 20251026105541.png]]
- The final tree will look like
![[Pasted image 20251026105616.png]]
- And the total memory usage for storing the original string has reduced to be
![[Pasted image 20251026105646.png]]
## III. Complexity
- The time complexity of the [[Huffman Coding]] for each unique character based on its frequency is `O (n log n)`
## IV. Code
```c
BinTreeNode *huffman_coding_util (char *symbol, int *freq, int symbol_num, HuffmanData **huffman_data)
{
  PriorityQueue *pq = NULL;
  HuffmanData *temp = NULL;
  BinTreeNode *left = NULL, *right = NULL, *top = NULL, *node = NULL;
  int i;

  if (! symbol || ! freq || ! symbol_num || ! huffman_data)
    return NULL;

  pq = pq_create (symbol_num, huffman_data_cmp, NULL);
  if (! pq)
  {
    printf ("[%s,%d] Fail to create priority queue\n", __func__, __LINE__);
    return NULL;
  }

  *huffman_data = (HuffmanData *)malloc((symbol_num) * sizeof (HuffmanData));
  if (! *huffman_data)
  {
    printf ("[%s,%d] Fail to create list of hufman data\n", __func__, __LINE__);
    pq_deinit (pq);
    return NULL;
  }

  for (i = 0; i < symbol_num; ++i)
  {
    (*huffman_data)[i].freq  = freq[i];
    (*huffman_data)[i].item  = symbol[i];
    node = bin_tree_node_create ((void *)&(*huffman_data)[i], huffman_data_dump, huffman_data_delete);
    if (! node)
    {
      printf ("[%s,%d] Fail to create Binary Tree node\n", __func__, __LINE__);
      break;
    }
    pq_add (pq, (void *)node);
  }

  while (pq->size > 1)
  {
    left  = (BinTreeNode *)pq_extract_top (pq);
    right = (BinTreeNode *)pq_extract_top (pq);

    if (left && right)
      top = bin_tree_node_create (huffman_data_create ('$', ((HuffmanData *)(left->data))->freq + ((HuffmanData *)(right->data))->freq),
                                 huffman_data_dump, huffman_data_delete);
    else
    {
      printf ("[%s,%d] Fail to get 2 min node from priority queue\n",
		      __func__, __LINE__);
      break;
    }

    top->left   = left;
    top->right  = right;

    pq_add(pq, (void *)top);
  }

  top = (BinTreeNode *)pq_extract_top (pq);

  pq_deinit (pq);
  return top;
}
```