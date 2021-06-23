### What is a closure?
> A closure is the combination of a function bundled together (enclosed) with references to it's surrounding state (the lexical scope). -  Eric Elliot, medium.com

This all sounds very confusing, so in other words; a closure gives you access to an outer function's scope from an inner function. In JavaScript, closures are created every time a function is created. Down below I will give an example:


```js 
const myName = 'Kiara'` // outside a function, you declare a variable

function printName() { // you create a function and you want to print the variable myName
console.log(myName)
}

printName() // you call the function to execute. This will say 'Kiara'
```

So even though, the variable `myName` is declared outside of the function, you can still use it inside the function because of closures.

```js
function outerFunction(outerVar) { // 
  return function innerFunction(innerVar) {
    console.log(outerVar);
    console.log(innerVar);
  };
}

const newFunction = outerFunction("outside");
newFunction("inside");

// This will be in the console:
// Outer Variable: outside
// Inner Variable: inside

// But if you change it to:
const newFunction = outerFunction("outside");
newFunction();

// This will be in the console:
// Outer Variable: outside
// Inner Variable: undefined

```

Actually all you need to know about closures is that when you have a function defined inside another function, that inner function has access to the variables and scope of the outer function. Even if the outer function finishes executing and those variables are no longer accessible outside that function. 

### Sources
Elliott, E. (2020, 26 augustus). Master the JavaScript Interview: What is a Closure? Geraadpleegd op 23 juni 2021, van https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36

Web Dev Simplified. (2019, 3 december). Learn Closures In 7 Minutes [Video]. YouTube. Geraadpleegd op 23 juni 2021, van https://www.youtube.com/watch?v=3a0I8ICR1Vg&ab_channel=WebDevSimplified

