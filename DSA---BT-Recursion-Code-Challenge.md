### Fizz, Buzz with a tree
- Like the array challenge with a for loop
- Use Binary Tree with classes and a helper function

```js
'use strict';

class Node {
  constructor() {
    this.left = null;
    this.right = null;
    this.value = value;
  }
}

class BinaryTree {
  constructor() {
    this.root = null;
  }
}

function fizzBuzzTree(tree){
  //check if root is null.
  if(tree.root === null){
    return; //will return undefined.
  }

  traversal(tree.root);
  
  return tree;
}

//recursive function
function traversal(node) {
  if(node === null) { //this is our base case.
  return; 
  }
  
  if (node.value % 3 === 0 && node.value % 5 === 0) {
    node.value = 'fizzbuzz'
  }
  if (node.value % 3 === 0){
    node.value = 'fizz'
  }
  if (node.value % 5 === 0){
    node.value = 'buzz'
  }
  traversal(node.left);
  traversal(node.right);
}

//Make a tree
const tree = new BinaryTree();

tree.root = new Node(3);
tree.root.right = new Node(5);
tree.root.left = new Node(15);
tree.root.left.left = new Node(5);

console.log(JSON.stringify(//something here));
```