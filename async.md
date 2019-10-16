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

Callbacks
Promises
async/await

















