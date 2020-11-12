# Functional programming principles

## What is Functional Programming?

`Functional programming (often abbreviated FP) is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects. Functional programming is declarative rather than imperative, and application state flows through pure functions.`

Source: [Master the Javascript interview - what is functional programming?](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0#:~:text=Functional%20programming%20(often%20abbreviated%20FP,state%20flows%20through%20pure%20functions))

## Research on pure functions

A `pure` function is a function that contains the following properties: 

1. It's return value is the same for the same arguments
2. It's evaluation has no side effects

An example of the first property would be:

Pure:
```js
const add = (x, y) => x + y;

add(2, 4); // 6
```

Impure:
```js
let x = 2;

const add = (y) => {
  x += y;
};

add(4); // x === 6 (the first time)
```

Sources:

* [What is a pure function?](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-pure-function-d1c076bec976#:~:text=A%20pure%20function%20is%20a,Produces%20no%20side%20effects)
* [FreeCodeCamp - what is a pure function](https://www.freecodecamp.org/news/what-is-a-pure-function-in-javascript-acb887375dfe/)
* [Pure functions](https://github.com/cmda-tt/course-20-21/blob/master/examples/functional-patterns/impure.md) 

## Research on immutability 

Immutability is not directly modifying the data. If an array is to be modified for example a higher order function like the `array.prototype.map` is used to create a new array. The values or the state of the existing array are not changed. 

Source: [Immutability](https://github.com/cmda-tt/course-20-21/blob/master/examples/functional-patterns/immutability.md) 

## Research on function composition

Function composition is when you combine multiple simple functions in order to create more complex ones. An example of this would be:

```js
const sum = arr => arr.reduce((i, runningSum) => i + runningSum);
const average = (sum, count) => sum / count;
const averageArr = arr => average(sum(arr), arr.length);
```

In the example you see an `averageArr` function that combines an `average` function with a `sum` function. The individual functions are small and could be reused for other purposes.

Source: [What is Functional Programming?](https://www.sitepoint.com/what-is-functional-programming/#:~:text=The%20principles%20of%20functional%20programming,you%2C%20don't%20worry!)

## Research on high order functions 

In Javascript and all functional programming languages functions are values. An example of this would be:

```js

var triple = function (x) {
   return x * 3
}

var waffle = triple

waffle(30)

```

Just like strings or numbers functions can be assigned to variables. Using this principle you can also create functions that operate on other functions, either by taking them as arguments or by return them. This is what is called a Higher-Order function. 

Sources:

* [Higher-order function - Part 1 of Functional Programming in Javascript](https://www.youtube.com/watch?v=BMUiFMZr7vk&t=4s&ab_channel=FunFunFunction)
* [Higher-Order functions :: Eloquent Javascript](https://eloquentjavascript.net/05_higher_order.html)