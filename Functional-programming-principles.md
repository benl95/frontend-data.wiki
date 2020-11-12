# Functional programming principles

## What is Functional Programming?

`Functional programming (often abbreviated FP) is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects. Functional programming is declarative rather than imperative, and application state flows through pure functions.`

Source: 

* [Master the Javascript interview - what is functional programming?](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0#:~:text=Functional%20programming%20(often%20abbreviated%20FP,state%20flows%20through%20pure%20functions))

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