# Map, filter, reduce

## Research on the map object

Just like filter the map method is another higher-order function. Just like filter it goes through an array, but unlike filter it doesn't throw the objects away instead it transforms them. An example below

```js

var animals = [
   { name: 'Fluffykins', species: 'rabbit' }
   { name: 'Sylvester', species: 'cat' }
]

var names = animals.map(function(animal) {
  return animal.name
})

```

Example of using the map method on the survey data:

```js

const surveyAnswers = data()

const getAnswers = surveyAnswers.map(function (column) {
   return column.lievelingsWeekdag
})

```

Source: [Map - Part 2 of Functional Programming in Javascript](https://www.youtube.com/watch?v=bCqtb-Z5YGQ&list=PL0zVEGEvSaeEd9hlmCXrk5yUyqUag-n84&index=2&ab_channel=FunFunFunction)

## Research on the filter method

The filter method is a higher-order function that takes another function as its argument. It creates a new array that with all elements that pass the test implemented by the provided function. An example of using filter below:

```js

var animals = [
   { name: 'Fluffykins', species: 'rabbit' }
   { name: 'Sylvester', species: 'cat' }
]

var isDog = function(animal) {
   return animal.species === 'dogs'
}

var dogs = animals.filter(isDog)

```

Source: 
* [Higher-order function - Part 1 of Functional Programming in Javascript](https://www.youtube.com/watch?v=BMUiFMZr7vk&t=4s&ab_channel=FunFunFunction)
* [MDN DOCS - Array.prototype.filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

## Research on the reduce method 

The reduce method executes a reducer function (that we provide) on each element of the array, resulting in a single output value. The method takes four arguments:

* Accumulator (acc)
* Current value (curr/val)
* Current index (idx)
* Source array (src)

The returned value of the our reducers function is assigned to the accumulator which results in the single output value. 

Example code of a simple reduce function I wrote to count the occurrences of elements in an array:

the function countOccurrences is created which take the array as its argument where the reduce function is executed on. The reducer function takes the accumulator and currentValue as its arguments. The accumulator keeps track of the occurrences of the output value of an element and the currentValue keeps track of the current element that is being processed in the array. If there is more than one occurrence of an element the accumulator is increased by one, else the value 1 is assigned to the accumulator. Eventually the output value of the accumulator is returned and stored in an empty array. 

```js

function countOccurences (arr) {
    return arr.reduce((acc, val) => {
        if (acc[val]) {
            acc[val] += 1 
        } else {
            acc[val] = 1 
        }
        return acc
        
    }, [])
}

```

* [MDN Docs - array.reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)
* [FunFunFunction - Reduce basics](https://www.youtube.com/watch?v=Wl98eZpkp-c&ab_channel=FunFunFunction)
* [FunFunFunction - Reduce Advanced](https://www.youtube.com/watch?v=1DMolJ2FrNY&ab_channel=FunFunFunction)