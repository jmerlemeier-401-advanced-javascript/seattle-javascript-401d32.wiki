### Singly Linked List

- Similar to an array
- Nodes
   * Value can be bananas
   * Next
- List
   * Head (type node)
   * you have to traverse the list


![linked list](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/images/LinkedList1.PNG)

Class LINKED LIST:
- head node

Class NODE:
- value (type: any)
- next (type: node)

Use a constructor to make new nodes.
The challenge is traversing:
   ```js
ALGORTIHM Includes (value)
		// INPUT <-- integer value
		// OUTPUT <-- boolean
			
			Current <-- Head

			WHILE Current is not NULL
				IF Current.Value is equal to value
					return TRUE

				Current <-- Current.Next

			return FALSE
```