###### Amanda Iversen

### Efficiency:
- Running Time (Big O Time) "How fast is it?"
- Memory Space (Money) "How much space does it take up?"

How do you analyze an algorithm>
### Analysis Framework
  1. Measure input size
  2. Units for measuring Running time
  3. Orders of Growth
  4. Best (happy path)/worst/ave case efficiency

1. Larger input(n), greater time. 
  * n = total number of parameters brought into that equation
  * n can be elements in a list or elements in a matrix.

2. Units for measuring Running time
  * Not related to time, related to RAM.
  * Count the number of times the "Basic Operation" is executed. 
    * Usually the most time consuming operation in the algorithms' innermost loop.
    * Types of operations (in order of least to most time consuming (division is worst)) DMASC (division, mulit, add, subtract, comparison)
  * Pinpoint one thing in the algorithm.

3. Orders of Growth
  * Make _n_ large and see what happens when we overload our algorithm. 
  * Exponential algorithms (bubble, insertion, selection sort, nested for loops) are very useful for small _n_, but not great for larger. 

4. Best(happy path)/worst/ave case efficiency
  * Worst Case (worst case input of _n_)
    * Backwards sorted array.
    * Search value doesn't exist or last index.
  * Best Case/Happy Path/Utopian
    * No one cares, too perfect.
    * Array is already sorted.
    * Value is the first index in a search.
  * Average Case
    * typical or random _n_.
    * Make assumptions of possible inputs of _n_.
    * Probabilities have to be the same.
    * _NOT_ an average of best and worst.
  * Amortized efficiency (when you have a spike)
    * the act of creating a new hashmap because the first one is 75% full. 
    * Weird outlier that only happens so often, but worth it overall for improved efficiency. 

#### Summary:
- Time and space are measured from an algo's input size. 
- Primary focus: **Order of growth** and the **running time**. 
- How does Order of growth go from 0 --> infinity.
 
***

### Three types of Notations 
- Big O - O(g(n)) - grows no faster than g(n) - high ceiling
- Big omega - floor - minimum time.
- Big Theta - set of functions that grow at the same rate as g(n).
- E .  'in the set'

Sigma notation is just a for loop
double sigma notation is nested for loops

###### Summation formulas for more research