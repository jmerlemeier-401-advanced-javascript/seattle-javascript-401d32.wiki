## Recursion and Project Prep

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





