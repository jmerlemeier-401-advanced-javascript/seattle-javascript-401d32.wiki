# Sorting principles
- Used to pre-process the data to access it more efficiency. 
- Use the sort so every other operation after is more efficient.

***

# Like the way humans sort:
## Insertion Sort
|-----8---------|----1, 7, 2, 3-----| .  
|---sorted -----|------unsorted-----|

## Selection Sort
## Bubble Sort

***

# Use Recursion - like the way computers think:
* Divide and conquer. Make the problem smaller and then let recursion solve the problem. 
 * You have a base case of 1 or 2 values.
 * You keep dividing the problem into parts until you get to a base case. 
 * Then you recursively go back up and combine the values for final answer. 

## Quick Sort
## Merge Sort
* Most classical implementation of divide and conquer. 
```
//Go Down, Divide
7, 1, 2, 5, 9, 4, 8 
7, 1, 2,| 5, 9, 4, 8 
7, 1 | 2, 5| 9 | 4, 8 
7 | 1 | 2 | 5 | 9 | 4 | 8 
//Go Up, Combine
```






