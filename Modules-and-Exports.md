
## What's an Module?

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

## The module wrapper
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

## Exports.foo VS Module.exports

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

