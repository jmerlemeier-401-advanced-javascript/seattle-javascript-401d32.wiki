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
* Error first callbacks: same idea as a normal callback but first param is error
```js
const errorFirst = (err, data) => {
  if (err) throw err;
  return data;
}
```

***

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

=> you can turn functions into promises
WHY? We want to turn async functions into promises when they are not (they may be callbacks). 

//util.promisify(function) => returns that function as a promise.
```
const util = require('util');
```
=> we can make our own promisify
```js
const someFunction = (word, cb) => {
  cb(null, word);//error first callback
}

const promisify = (fn) => (...args) => {
  return new Promise((resolve, reject) => {
    fn(...args, (err, data) => {
      if (err) {
        reject(err);
      } else {
        resolve(data);
      };
    })
  });
};

let promiseSomeFuntion = promisify(someFunction);

promiseFunction('My awesome promise function')
  .then(data => console.log(data)) //same as .then(console.log);
  .catch(console.warn);
```

***

#### 3. Async/Await

=> Uses a special syntax for forcing async considerations
=> We want to allow no blocking

```js
let request = (url) => {
  if (url) {
   return JSON.stringify({data: "Julie"});
  }
  return {error: 'something went wrong'}; //error is captured and properly displayed
}

async function getData(url) {   //promisifies function 
  try {
    let result = await request(url);
    console.log(result);
  } catch(e) {
    console.warn('whooops');
  }
}
//console.log(getData('www.google.com'));
getData('www.google.com');
```

***

### Let's apply this all to NODE
* node looks for index.js so make sure you have this file
* Create 3 functions: handler, one that uses callback and one that uses promise.


```js
'use strict'

const handler = (err, data) => {
  if (err) {
    console.error(err);
    return;
  }
  console.log(data);
}

const doCallback = (args, cb) => {
  setTimeout( () => {
    cb(null, arg);
  }, 1000);
}

const doPromise = (arg) => {
  return new Promise((resolve, reject) => {
    args ? resolve(args) : reject('Oh Noooo');
  });
};

module.exports = {
  handler, 
  doCallback,
  doPromise
}
```
=> **TESTING**: make _(__tests__)_ directory and file called async.test.js
=> Make sure you run commands: 
`npm init -y`
`npm install --save-dev jest`
others??
=> When run tests, run `npm run test`

```js
'use strict'

const asyncModule = require('../lib/async');

//test handler
let warn;
let log;
let err;

describe('tests our generic logs from handler', () => {

  beforeEach(() => {
    warn = jest.mock(global.console, 'warn').mockImplementation(() => {}); //returns a function from the specified parameters
    log = jest.mock(global.console, 'log').mockImplementation(() => {});
    err = jest.mock(global.console, 'err').mockImplementation(() => {});
  });

  afterEach(() => {
    jest.restoreAllMocks();
  });

  if ('should use the appropriate log', () => {
    const errorMessage = 'oh no';
    const data = null;
    asyncModule.handler(errorMessage, data);
    expect(warn).toHaveBeenCalled();
    expect(error).not.toHaveBeenCalled();
    expect(log).not.toHaveBeenCalled();
  });

//describe
});
```











