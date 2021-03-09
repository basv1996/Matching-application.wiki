A `closure` is the combination of a function with references to its surroundings. So a closure gives you acces to an outer function's scope from an inner function. In JavaScript every time when a function is created a closure is created as well. JavaScript variables can be local or global scoped ([read more about scope](https://github.com/basv1996/Matching-application/wiki/Scope)). It is possible to turn global variables into local ones with __closures__.

In the example below the `outerFunction()` will create a variable myVar that it local. It also makes a new function `innerFunction()`. This function is an inner function that is defined inside the outer function. This function is available within the body of the outer function. 
**Example 1**
```javascript
function outerFunction() {
  var myVar = "Hello World!"; // myVar is a local variable created by outerFunction
    function innerFunction() { // this is the inner function (a closure)
      alert(myVar); // use variable in the outer function
  }
  innerFunction()
}
outerFunction()
```
> output: Hello World! // the value of the myVar variable

So because the inner function has access to the variable created in the outer function `innerFunction()` can access the myVar variable that is declared in the outer function.

## Why use closure?
The advantage of using closures in your code is to preserve local variables within the scope. The use of closures can help preserve the namespace in that scope as a private variable. Another reason why you should use closures is because it is useful in an asynchronous environment.

## Sources
* JavaScript Function Closures. (z.d.). Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_function_closures.asp
* Elliott, E. (2020, 26 augustus). Master the JavaScript Interview: What is a Closure? Geraadpleegd op 9 maart 2021, van https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36
* Closures - JavaScript | MDN. (z.d.). Geraadpleegd op 9 maart 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* Huang, E. (2020, 3 juni). What is really so special about JavaScript Closures? Geraadpleegd op 3 september 2021, van https://levelup.gitconnected.com/what-is-really-so-special-about-javascript-closures-5701f8e4229f