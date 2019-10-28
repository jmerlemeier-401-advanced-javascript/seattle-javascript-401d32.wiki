## Abstract Data Structures
- Only defined by their behavior, not what they are composed of.

#### Stack:
- FILO
- Top
- Bottom
- push (adds item to the stack)
- pop (removes)
- peek (look at what is in the stack)
- arrays behave like stacks

#### Queue
- Follow to inverse behavior
- FIFO
- Think of a tunnel
- properties:
  - rear
  - front
  - enqueued in the rear (adds)
  - dequeue from the front (removes)
- EXPRESS uses a queue.

REQ --> middleware --> RES
```js
app.get('/users', requestTime, handleUsers)
```
