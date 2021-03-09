Hoisting in JavaScript means that the variables and functions in the JavaScript file will be read first. So you'll be able to use a variable before it has been declared.  
The variables and functions will be put at the top of the scope before the code runs. Regardless of if the scope is global or local. Hoisting will only move the declarations to the top, the assignments will stay in place.

**Example**
```javascript
a = "Hello World!"; // Assign the string Hello World to a

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = a;                     // Display a in the element

var a; // Declare a
```
The code above will output 5

## Hoisting with Let & Const
If you define a variable with a `let`or a `const` then these variables will be hoisted at the top of the block but will **_not_** be initialized. So you won't be able to use the variable before it has been declared, but the code block is aware of the variable.

### Let

**Example with Let variable**
```javascript
firstLet = "Hello World!";
let firstLet;
```
This code will output a `ReferenceError`

### Const

**Example with Const variable**
```javascript
firstConst = "Hello World!";
const firstConst;
```
This code will output a `Syntax error`

## Initializations
In JavaScript it is not possible to hoist initializations, it will only hoist declarations.

## Why use hoisting?
The benefits of hoisting it that it give you the opportunity to call functions before they appear in your code. 


## Sources
* Gupta, D. (2019, 26 december). Javascript Execution Context and Hoisting - Towards Data Science. Geraadpleegd op 3 september 2021, van https://towardsdatascience.com/javascript-execution-context-and-hoisting-c2cc4993e37d
* JavaScript Hoisting. (z.d.). Geraadpleegd op 9 maart 2021, van https://www.w3schools.com/js/js_hoisting.asp
* Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 19 februari). Geraadpleegd op 3 september 2021, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting
* Sandhu, S. (2020, 18 oktober). What is Hoisting in JavaScript? - JavaScript in Plain English. Geraadpleegd op 9 maart 2021, van https://javascript.plainenglish.io/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1