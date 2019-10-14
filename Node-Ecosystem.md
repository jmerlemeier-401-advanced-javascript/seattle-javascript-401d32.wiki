### Node Module Wrapper

[link](https://nodejs.org/docs/latest/api/modules.html#modules_the_module_wrapper)

```
(function(exports, require, module, __filename, __dirname) {
// Module code actually lives in here
});
```
* _module_ is an object
* _exports_ is an object
* ___filename_ is a convenience variable
* ___dirname_ (file directory path) is a convenience variable

Why do we care? "It keeps top-level variables (defined with var, const or let) scoped to the module rather than the global object."

***

### A GENTLE INTRODUCTION TO JAVASCRIPT TEST DRIVEN DEVELOPMENT: PART 1
James Sinclair
2016

[link](https://jrsinclair.com/articles/2016/gentle-introduction-to-javascript-tdd-intro/)

...write test prior to writing code.

Basic Steps according to Sinclair:
* Red: Write a test and make sure it fails.
* Green: Write the simplest, easiest possible code to make the test pass.
* Refactor: Optimize and/or simplify the application code, making sure that all the tests still pass.

Node: Used to run tests (faster than the browser)

```
Mocha is a JavaScript Test Framework.
Runs on Node.js and Browser
Installation: (Run the below commands in terminal or cmd)
npm install --global mocha
npm install --save-dev mocha
Note: To run Mocha, we need Node.js v4 or newer.
```

```
Chai
Chai is BDD/TDD assertion library.
Can be paired with any javascript testing framework.
Assertion with Chai provides natural language assertions, expressive and readable style.
Installation: (Run the below commands in terminal or cmd)
npm install --save-dev chai
```

* we import modules using the node-style require()

***

### Building a JavaScript and Node.js project, Travis-CI

[link](https://docs.travis-ci.com/user/languages/javascript-with-nodejs)

