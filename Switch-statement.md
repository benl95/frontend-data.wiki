## Research on the switch statement

The following information about the switch statement can be found on MDN Docs:

Source: [switch - Javascript | MDN ](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch)

`The switch statement evaluates an expression, matching the expression's value to a case clause, and executes statements associated with that case, as well as statements in cases that follow the matching case.`

```js

const expr = 'Papayas';
switch (expr) {
  case 'Oranges':
    console.log('Oranges are $0.59 a pound.');
    break;

```

In my case the expressions that will be used are the days. The favorite days answers are given in: 1,2,3,4,5,6 and 7. These are the expressions in my case. For each expression I will have to make a case and convert that to the actual day.

For my column the code would have to look something like this: 

```js

switch (day) {
  case '1':
  day = 'Monday'
  break
}

```

To get a better grasp on the switch statement I watched this video: [#10 Javascript Tutorial | Switch case](https://www.youtube.com/watch?v=OWQUBfWaxBw&t=422s&ab_channel=Telusko). This video was particularly helpful because he used days as an example in the video. This helps translating the information better to my situation.