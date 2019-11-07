# 🍃 Binary Tree Quiz

[link](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html)

[Helpful Visualization at Visualgo](https://visualgo.net/en/bst)

## Questions
1. What is a binary search tree?
2. What is the name for a node that does not contain either a left child or a right child node?
3. What are the 2 types of traversals?
4. Describe Breadth First.
5. Preorder traversal in depth first goes data, left, right. What about post order?
6. What is a solid approach to solving a BST search?
7. What is the Big(O) of a BST?
8. What method of traversal is usually used for adding nodes to a tree?
9. What is the Big(O) time for searching a binary tree? 


***

## Answers
1. A tree where each node has no more than 2 children. All nodes in the left subtree of a node must hold a value smaller than its own and all nodes in the right subtree of a node must hold a value larger than its own.
2. Leaf
3. Depth first, Breath First
4. Breadth first traversal: iterates through the tree by going through each level, node by node. It leverages a queue to traverse the width (aka breadth).
5. Left, Right, Data
6. while loop.
7. O(h)
8. Breadth first traversal
9. O(n)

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

* Breadth first traversal

```js
ALGORITHM BreadthFirst(root)
//INPUT <-- root node
// OUTPUT <-- front node of queue to console

    Queue breadth <-- new Queue()
        breadth.Enqueue(root)

    while breadth.Peek
        Node front = breadth.Dequeue()
        OUTPUT <-- front.Value

        if front.LeftChild is not null
            breadth.Enqueue(front.LeftChild)

        if front.RightChild is not NULL
            breadth.Enqueue(front.RightChild)
```