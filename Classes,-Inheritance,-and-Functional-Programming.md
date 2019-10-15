### 3 Different Kinds of Prototypal Inheritance: ES6+ Edition, Eric Elliot - 2016

[link](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)

Javascript is a class-less language. There are no classes in Javascript. 
According to MDN: JavaScript, an object is a standalone entity, with properties and type. Compare it with a cup, for example. A cup is an object, with properties. A cup has a color, a design, weight, a material it is made of, etc. The same way, JavaScript objects can have properties, which define their characteristics.

NO classes, No inheritance

Think about class-free objects and inheritance using prototypes, object composition via concatenation, and stamps.

##### Factory function vs constructor function
[source](https://stackoverflow.com/questions/8698726/constructor-function-vs-factory-functions)
```
function ConstructorFunction() {
   this.someProp1 = "1";
   this.someProp2 = "2";
}
ConstructorFunction.prototype.someMethod = function() { /* whatever */ };

function factoryFunction() {
   var obj = {
      someProp1 : "1",
      someProp2 : "2",
      someMethod: function() { /* whatever */ }
   };
   // other code to manipulate obj in some way here
   return obj;
}
```

#### 1. Delegation / Differential Inheritance
#### 2. Concatenative Inheritance / Cloning / Mixins
#### 3. Functional Inheritance

***

### Functional Programming

[link](https://eloquentjavascript.net/1st_edition/chapter6.html)

This reading was confusing and not helpful to me.

***

### Functional Programming in Javascript— With Practical Examples (Part 1) - 2016

[link](https://www.freecodecamp.org/news/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276/)

* FP means writing programs as a set of small, reusable functions.
* ![fantasyland specs in js](https://cdn-media-1.freecodecamp.org/images/1*fwhU3xa-92GSWXCfUg2PKg.png)
* A JS class is a “Functor?? I thought there were not classes in JS
* FUNCTOR: Any class(or construction function) or a datatype that stores a value and implements “map” method is called a “Functor”.





