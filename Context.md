The context is often explained with the javascript keyword `this`. Because this keyword holds the value of the context it is in. The value however changes depending on the location. You can have a global context or a function context.

## Global context
In the global context `this` refers to the global object(outside of any functions).

```javascript
// In web browsers, the window object is also the global object:
console.log(this === window); // true

a = 37;
console.log(window.a); // 37

this.b = "Hello World!";
console.log(window.b)  // "Hello World!"
console.log(b)         // "Hello World!"
```

## Function context
The value if `this` is different when inside a function. Inside a function it depends on how the function is called.
The following code in __not__ in strict mode.
```javascript
function f1() {
  return this;
}

// In a browser:
f1() === window; // true

// In Node:
f1() === globalThis; // true
```
When you are in struct mode the value of `this` is not set when entering an execution context, it will output `undifined`.
```javascript
function f2() {
  'use strict'; // see strict mode
  return this;
}

f2() === undefined; // true

```

## Sources
* This - JavaScript | MDN. (2021, 19 februari). Geraadpleegd op 3 maart 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this