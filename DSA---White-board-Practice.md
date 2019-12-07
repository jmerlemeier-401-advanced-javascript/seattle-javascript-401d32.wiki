1. Problem Domain
2. I/O
3. Visualization
4. Algorithm: no code
5. Pseudo Code: should be able to write code almost perfectly given this step.
6. Code
7. Testing: run real values and try to break it.
8. Efficiency (Space and Time. O(n) or O(1) or O(n^2) or ...

* Whiteboard for 1 hour, code out solution, submit PR and photo of whiteboard prior to midnight the same day. 
* repo: data-structures-and-algorithms with challenges subdirectory
* new branch of repo : [name]

Challenge 2:
InsertShiftArray with no built in methods
simple unit test - when I get this input, do I get this output.
***

Challenge 1:
write a function to reverse an array in place (without utilizing any built-in methods).
branch: array-reverse
mkdir arrayReverse
file: array-reverse.js

```
let testArray = ['l', 'a', 'p', 't', 'o', 'p'];

function reversedArray(array){
  for(let i = array.length-1; i >= (array.length-1)/2; i--){
    let a = array[i];
    // console.log(a);
    let b = array[array.length-1-i];
    // console.log(b);
    array[array.length-1-i] = a;
    array[0 + i] = b;
  }
  return array;
}
reversedArray(testArray);
```









