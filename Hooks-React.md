### Hooks
- let you use REACT without writing classes
- State Hook 
```js
import React, { useState } from 'react'; //use state is the hook

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```
* `useState` is a function, it can be called from an event handler or elsewhere.
* It returns the current state value and a function that lets you update it. 
* It takes in one argument: the initial state.

#### Two Types of Hooks
1. Built-in
  * State Hook: setState
  * Effect Hook: useEffect
2. Create your own Hooks to reuse stateful behavior between different components.

