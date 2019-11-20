### Component State
- `this.state`
  - In previous labs, we used state to track a counter variable.
  - The state is contained to one single component: 
    - Pros: free from other components 
    - Cons: cannot communicate data with other components - trapped. 
  - So how do we communicate this data to other components? **`this.props`**
    - One way hierarchy of a glimpse into a parent components state values.
    - Only a parent can pass elements down to children.

Building a Tree, trickle down. 

How do we change values inside of State?
setState()