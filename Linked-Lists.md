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

***

```js

class Node {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}

class LinkedList {
  constructor(value) {
    this.head = null;
  }

  //traversing a linked list
  traverse() {
    let current = this.head;

    while(current !== null) {
      console.log(current.value);
      current = current.next;
    }
  }
}

const Node1 = new Node(1);

const ll = new LinkedList();

ll.head = new Node(1);
ll.head.next = new Node(2);
ll.traverse();

```


DSA #1 
Defining the linked list: What properties?? A: HEAD (Reference to the node).
Define the node: What properties?? A: value {Any} and next {Node}.
Traverse the linked list.

Where do we use this?
Arrays take up a lot of space. These are used to save space and they are faster. 

Resources:
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html  
https://en.wikipedia.org/wiki/Linked_list#Singly_linked_lists


***


# Code Challenge-06 LinkedList Insert
