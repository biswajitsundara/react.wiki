JSX stands for JavaScript XML.

* JSX is an extension of java script that allows you to write HTML in Java script file.
* Usually we can't write html code inside a java script file e.g `return <h1>Hello</h1>`
* React uses JSX so we can have HTML code inside java script files.


## Default Behaviour 
The below code will throw error because by default we can't write HTML inside java script.
<pre>
function hello(){
    return &lt;h1&gt;Hello&lt;/h1&gt;;
}

console.log(hello());
</pre>

## Transpiler
* JSX is not understood by the browsers so the code needs to be converted.
* Babel is the transpiler that converts JSX to Java script code.
* The `create-react-app` configures all the settings so we don't need handle anything manually.
* In the browser -> Go to developer tools -> Source tab -> check static/js folder
* main.js (you will see the transformed code)

## Why JSX
* Someone can argue why JSX, and why not Java Script
* JSX is faster and generates optimized code during transpilation.
* Creating template becomes easy 
* Instead of creating separate files for HTML & the java script like angular
* It maintains both the HTML & Java script functions in one file and it's called `Component` 


## Create Element
Lets see how react elements are created.

<b>Check in browser console</b>
* If we check the console, we will see an object is logged `react.element`
* type=h1, children = hello world
<pre>
const element = &lt;h1&gt;Hello World&lt;/h1&gt;;
console.log(element);
</pre>

<b>The same thing is done by Babel.</b>
* go to https://babeljs.io/repl 
* Type `<h1>Hello World</h1>`
* We will see the compiled code as below.
* React.createElement("h1", null, "Hello");


## Create Element without JSX
<pre>
//Edit App.js
import React from 'react';

function App() {
  return  React.createElement("h1",null,"Hello World");
}
</pre>
* The first parameter is the element 
* The second parameter is the attribute e.g: we can set the id, css class name etc.
* We can also write this `return  React.createElement("h1",{id:'header'},"Hello World");`
* Third attribute is the children.  

## Create Element with JSX
* JSX is not mandatory to create elements however its better to use.
* The Babel transpiler converts this JSX to createElement and then its rendered in browser.
<pre>
function App() {
  return &lt;h1 id="header"&gt;Hello World&lt;/h1&gt;
}
</pre>

## Create Multiple Elements
JSX can return only one element. So the below code is not going to work
<pre>
function App() {
  return (
  &lt;h1 id="header"&gt;Hello World&lt;/h1&gt;
  &lt;p&gt;Hello&lt;/p&gt;
  )
}
</pre>
So the solution is we can wrap the elements within a `div` element
<pre>
function App() {
  return (
    &lt;div&gt;
      &lt;h1 id="header"&gt;Hello World&lt;/h1&gt;
      &lt;p&gt;Hello&lt;/p&gt;
    &lt;/div&gt;
  );
}
</pre>

## JSX Fragments
There's a problem with the above approach
* If we keep wrapping up multiple elements within div tag, then in the dom there will be too many divs and the situation is called div soup
* For tables, lists we can't use div as that will break the structure
* So the solution is `JSX Fragments`
* We need to wrap the elements within empty `<> </>`. This will not be added to the DOM
<pre>
function App() {
  return (
    &lt;&gt;
      &lt;h1 id="header"&gt;Hello World&lt;/h1&gt;
      &lt;p&gt;Hello&lt;/p&gt;
    &lt;/&gt;
  );
}
</pre>

## JSX differences
* In HTML it's `class` and in JSX = `className`
* Equivalent of `for` is `htmlFor` in JSX
* The property naming convention is camelCase.
* Instead of `onclick` JSX has `onClick`
* `tabindex` is mapped to `tabIndex`