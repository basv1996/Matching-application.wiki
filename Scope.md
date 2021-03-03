## Scoping
There are different types of scopes. For each variable(var, let & const) has a scope. The scope defines to which variables you have to access. There are two kinds of scope:
1. Global scope
2. Local scope

### Global Scope
If a variable is declared outside all functions or curly braces then it is defined as a global scope. So you are able to access the variable anywhere in your code, even in functions.
An example:
```javascript
const hello = "Hello World

function sayHello () {
  console.log(hello)
}

console.log(hello) // 'Hello World!'
sayHello() // 'Hello World!'
```
Although it's possible to declare variables in the global scope it is advised not to do this. This is because of naming collisions when two variables get the same name.
If you declare those variables with `const` or `let` you will get an error. But if you declared the variables with `var` you overwrite the first variable. 
Because of this you should always declare local variables and not global ones.

## Local scope
When you can only use variables in a specific part of your code then this will be considered as local scope. These variables are usually names as `local variables`.
There are 2 different types of local scopes in javasscript:
1. Function scope
2. Block scope

### Function Scope
So when you declare a variable inside of a function you can only use this variable within this function. 
example:
```javascript
function sayHello () {
  const hello = 'Hello World!'
  console.log(hello)
}

sayHello() // 'Hello World!'
console.log(hello) // Error, hello is not defined
```

### Block Scope
The block scope defines the scope of a variable that is declared within a block. So when you declare a variable with `const` or `let` between curly braces then that variable is only accessible within these curly braces. This is when you are writing ES6. However when you use ES5 and you use `var` within the curly braces then it is still accessible outside the block.
Example:
```javascript
{
  const hello = 'Hello World!'
  console.log(hello) // 'Hello World!'
}

console.log(hello) // Error, hello is not defined
```




## Sources
* Liew, Z. (2019, 17 januari). JavaScript Scope and Closures. Geraadpleegd op 3 maart 2021, van https://css-tricks.com/javascript-scope-closures/
* Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Geraadpleegd op 3 maart 2021, van https://dmitripavlutin.com/javascript-scope/