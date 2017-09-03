# Welcome to the LearnRiotJS wiki!

> This is a guide aimed to help begginers to become intermediates javascripters.

I think that the best way to learn Javascript is by reading and understanding how to write a library, so, here we are, starting with the version 1.0.0 of RiotJS, because it's more easily to understand and we delete all the functions, then we reinsert them each time we studied a specific core function.

- Prerequisites for this guide:
     - [Functions](#functions)
     - [IIFE and Pattern of Using Libraries](#iife-and-pattern-of-using-libraries)
     - [Modules and Exports](#modules-and-exports)
- [Version 0.1](version-0.1)
- [Version 0.2](version-0.2)
- [Version 0.3](version-0.3)

## Functions

As all other objects, Function objects can be created using the new operator:

`var myFunction = new Function("a", "b", "return a * b");`

The example above is the same as writing:

`var myFunction = function (a, b) {return a * b};`

## IIFE and Pattern of Using Libraries

### What's an IIFE?

IIFE (Immediately Invoked Function Expression) is a JavaScript function that runs as soon as it is defined.
```sh
(function () {
   console.log("Hello!!");      // I will invoke myself
})();
```

Function expressions will execute automatically if the expression is followed by ().

You have to add parentheses around the function to indicate that it is a function expression

> The function above is actually an anonymous self-invoking function (function without name).

### Example

```sh
function myFunction(a, b) {
    return a * b;
}
myFunction(10, 2);  
```
is the same as

```sh
(function(a, b) {
    return a * b;
})(10, 2) 
```

### Window Object and variables

In HTML the default global object is the HTML page itself, so any function or variable declarations "belongs" to the HTML page.

In a browser, the HTML page object is the browser **window**. The function above automatically becomes a window function.

`myFunction()` and `window.myFunction()` is the same function.
`var foo = 3` and `window.foo = 3` is the same.

### Pattern of Using Libraries

Using the 2 references from above lets create our first library togheter. First, we need a  index.html file like so:

```sh
<!DOCTYPE html>
<html lang="en">
  <head>
    ...    
  </head>
  <body>
     ...   
    <script src="someLibrary.js"></script>
    <script src="app.js"></script>
  </body>
</html> 
```
and a somelibrary.js script like so:

```
(function(objectParameter) { 
  "use strict"; //With strict mode, you can not, for example, use undeclared variables.

    execute code that will modify and extend objectParameter

})(window.anyObjectName= {});
```

The script someLibrary.js contains an IIFE that makes 2 things:
* Creates a anyObjectName object
* Passes that object as a parameter to the first function

JavaScript is always synchronous and single-threaded. If you're executing a JavaScript block of code on a page then no other JavaScript on that page will currently be executed, so each statement in your code is executed one after the other. 

For our example,
```
...
  <script src="someLibrary.js"></script>
  <script src="app.js"></script>
...
```
this means that our browser will first execute all the code inside the first script, then will go and execute the code in the second, and since in our first script we are creating an object named `anyObjectName` , this object becomes available to be used inside our second script.

The second script usualy looks like this:
```
...
  anyObjectName.render(template, item);
...
```
> notice that we are calling `anyObjectName` directly but we could say `window.anyObjectName` as well
 
## Modules and Exports


### What's an Module?

In Node.js, each file is treated as a separate module.
As an example, consider a file named foo.js:
```javascript
//foo.js
const circle = require('./circle.js');
console.log(`The area of a circle of radius 4 is ${circle.area(4)}`);
```
On the first line, foo.js loads the module circle.js that is in the same directory as foo.js.

Here are the contents of circle.js:
```javascript
//circle.js
const { PI } = Math;

exports.area = (r) => PI * r ** 2;

exports.circumference = (r) => 2 * PI * r;
```
The module(file) circle.js has exported the functions area() and circumference(). Functions and objects are added to the root of a module by specifying additional properties on the special exports object.

Variables local to the module will be private, because the module is wrapped in a function by Node.js (see module wrapper). In this example, the variable PI is private to circle.js.

### The module wrapper
Before a module's code is executed, Node.js will wrap it with a function wrapper that looks like the following:

```javascript
(function(exports, require, module, __filename, __dirname) {
// Module code actually lives in here
});
```

By doing this, Node.js achieves a few things:

1. It keeps top-level variables (defined with var, const or let) scoped to the module rather than the global object.
2. It helps to provide some global-looking variables that are actually specific to the module, such as:
    1. The **module** and **exports** objects that the implementor can use to export values from the module.
    2. The convenience variables __filename and __dirname, containing the module's absolute filename and directory path.

### Exports.foo VS Module.exports

If you look above in the module wrapper you will see that we have an IIFE that takes 4 parameters, and 2 of those parameters can create confusion. We are talking about `exports` and `module`.

Lets explore a bit more on this concept:
> reference from this [Stack Overflow Question](https://stackoverflow.com/questions/16383795/difference-between-module-exports-and-exports-in-the-commonjs-module-system)
***


**module** is a plain JavaScript object with an **exports** property.

 **exports** is a plain JavaScript variable that happens to be set to **module.exports**. 

At the end of your file, node.js will basically 'return' module.exports to the require function. A simplified way to view a JS file in Node could be this:

```javascript
var module = { exports: {} };
var exports = module.exports;

// your code

return module.exports;
```
If you set a property on exports, like `exports.a = 9;`, that will set `module.exports.a` as well because **objects** are passed around as **references** in JavaScript, 

which means that if you set multiple variables to the same object, they are all the same object; so then exports and module.exports are the same object.

But if you set exports to something new, it will no longer be set to module.exports, so exports and module.exports are no longer the same object.

In the same way you can set module.exports property to a new value (such as a function or object) and never touch **exports** variable.

Below, bar.js makes use of the square module, which exports a constructor:

```javascript
//bar.js
const square = require('./square.js');
const mySquare = square(2);
console.log(`The area of my square is ${mySquare.area()}`);
```
The square module is defined in square.js:

```javascript
// assigning to exports will not modify module, must use module.exports
module.exports = (width) => {
  return {
    area: () => width ** 2
  };
};
```

Contributors: LordKenzo and Spartano. Join us ;)