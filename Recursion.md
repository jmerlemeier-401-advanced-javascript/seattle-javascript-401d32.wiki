## Recursion and Project Prep
LEVERAGE THE JS CALL STACK in order to navigate binary trees.

- What is recursion?
  - a function that calls itself.

```js
//not recursion, but recursion like
while(current.next){
  current = current.next
}
```


- Let's say we want to add numbers

```js
function add(a, b) {

//Two parts to a recursive function: 
//   1. The answer that is known and we can stop the function.
  if (b == 1) { // 'b==1' is our base case.
    return a + b;
  }
 return add(a + 1, b - 1); //return a function, that returns a function, that returns a function...until base case is satisfied. Here we are assuming b > 1.
}
```

- Write a function that traverses a linkedlist.

```js
//assume you are bringing in Node class and LinkedList class

function traverse(node) {
  console.log(node);
   
  //base case: our answer we are accounting for.
  if (!node.next) { 
    return node.value;
  }
 traverse(node.next);
}

//Time: O(n)
//Space: O(n)

//They add SOOOOO many calls to the call stack. Great to test problem solving, but not always used in code.
```



