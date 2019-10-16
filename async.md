### What the heck is the event loop anyway? | Philip Roberts | JSConf EU

[link](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

* Call stack, event loop, V8 runtime, callback queue, WebAPIS ??

```
Javascript runtime:
heap: memory allocation
callstack: stack frame live here. execution contexts
```

* single thread == one call stack == can do only 1 thing at a time
* call stack: push onto top, pop off of top.
* blocking: what happens when things are slow. Like making a network request. We have to wait until it is complete before moving on. The browser cannot run. Bummer.
* solution for blocking is async callbacks: setTimeout, .then()
* HOW does that happen? Concurrency and the Event Loop.
* Event loop: look at stack and task queue. If the stack is emty, it take the first thing on the queue and runs it (pushes callback onto the stack). The callback is run in the stack and boom.
* webAPIs work the same. ajax requests and such. 

***

#### 1. Callbacks: design pattern to handle asynchronicity
* passing a function into another function. 

#### 2. Promises 
* a special type of function created with a constructor

```js
const longTask = (data) => new Promise((resolve, reject) => {
  //specify conditions that satisfy a pass and fail. When should you resolve and when should you reject.
  if (!data) {
    reject('Uh ohhhh');
  } else {
    resolve(data);
  }
});

longTask(true)
    .then(data => {
      console.log(data)
      return data
    })
    .then(newData => console.log(newData))
    .catch(e => console.warn(e));
```

#### 3. Async/await

















