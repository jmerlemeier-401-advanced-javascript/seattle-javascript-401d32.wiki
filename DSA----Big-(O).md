Code efficiency (space and time)

- Memory use and amount of time
- Think of amount of operations
- Count how many in code and see how many change. Keep track of operations and the size of the input. 
- Keep track of things on 2 sides: inputs and amount of operations.  
`+, -, *, /, for, function calls`

y-axis : amount of operations
x-axis : size of INPUT

O(n) aka linear time, O(n2) Quadratic Time/Parabola, O(log(n)), O(n * log(n)), O(1) aka constant time/any constant value (does not matter the size of the input, fastest).

Take all cases and make your bigO the worst case.
Want code with lowest big O we can make it. 

#### Rules:
1. Always consider the biggest factor. O(n^2 + n + 50) <--- consider O(n^2)
2. Ignore constants. They will _never_ change based on the size of the input.

#### Common Cases:
1. Linear Time - For loop `O(n)` assumes the size of the input.
2. Quadratic Time - Nested For Loop `O(n) * O(n) = O(n^2)`

### Interviews:
- O(n) --> most efficient solution
- Guess the time complexity of basic functions like arr.map(). 
- They do not want you to increase the time complexity without a good reasons. Explain why and explain the penalty you will pay for having that in your code. 
- How does your code change based on the input.

##### Challenge: Yes, finding the answer, but can you find a more optimal answer??

