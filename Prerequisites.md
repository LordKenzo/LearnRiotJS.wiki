
## What's an IIFE?

IIFE (Immediately Invoked Function Expression) is a JavaScript function that runs as soon as it is defined.
```sh
(function () {
   console.log("Hello!!");      // I will invoke myself
})();
```

Function expressions will execute automatically if the expression is followed by ().

You have to add parentheses around the function to indicate that it is a function expression

> The function above is actually an anonymous self-invoking function (function without name).

## Example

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

## Window Object and variables

In HTML the default global object is the HTML page itself, so any function or variable declarations "belongs" to the HTML page.

In a browser, the HTML page object is the browser **window**. The function above automatically becomes a window function.

`myFunction()` and `window.myFunction()` is the same function.
`var foo = 3` and `window.foo = 3` is the same.

## Pattern of Using Libraries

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
 
