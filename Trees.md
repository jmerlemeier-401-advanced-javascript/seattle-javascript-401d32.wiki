# 🍃 Binary Tree Quiz
[link](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html)
## Questions
1. What is a binary search tree?
2. What is the name for a node that does not contain either a left child or a right child node?
3. What are the 2 types of traversals?
4. 
5. 
6. 
7. 
8. 
9. 
10. 

***

## Answers
1. 
2. Leaf
3. Depth first, Breath First
4. 
5. 
6. 
7. 
8. 
9. 
10.

***

## Pseudo Code for traversals

1. Preorder --- DLR

```js
ALGORITHM PreOrder(node)
{
	OUTPUT <-- node.Value

    if node.LeftChild is not NULL
        PreOrder(node.LeftChild)

    if node.RightChild is not NULL
        PreOrder(node.RightChild)
}
```

2. Inorder --- LDR

```js
ALGORITHM InOrder(node)
// INPUT <-- root node
// OUTPUT <-- inorder output of tree nodes

    if node.LeftChild is not NULL
        InOrder(node.LeftChild)

    OUTPUT <-- node.Value

    if node.RightChild is not null
        InOrder(node.RightChild)
```

3. Postorder -- LRD

```js
ALGORITHM PostOrder(node)
// INPUT <-- root node
// OUTPUT <-- postorder output of tree nodes

    if node.LeftChild is not NULL
        PostOrder(node.LeftChild)

    if node.RightChild is not null
        PostOrder(node.RightChild)

    OUTPUT <-- node.Value
```