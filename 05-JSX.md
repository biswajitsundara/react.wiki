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

## JS Expression For Data Types
To write a JavaScript expression within JSX you will have to surround the JavaScript code in { } brackets.
* String, number, array values can be represented as it is.
<pre>
export function Jsxdemo() {
  const bankname = "BisBank";
  const balance = 5000;
  const fruits = ["Apple", "Mango", "Strawberry"];

  return (
    &lt;div&gt;
      &lt;h1&gt;{bankname}&lt;/h1&gt;
      &lt;p&gt;{balance}&lt;/p&gt;
      &lt;p&gt;{fruits}&lt;/p&gt;

      &lt;p&gt;{"Biswajit"}&lt;/p&gt;
      &lt;p&gt;{30}&lt;/p&gt;
      &lt;p&gt;{["savings", "current"]}&lt;/p&gt;
    &lt;/div&gt;
  );
}
</pre>

## JS Expression For Boolean/Object
* We can't write the boolean values within {} instead we need to add template literal {`${variable_name}`}
* We can't write object value as it is within {} instead we can do this way {JSON.stringify(objectvariablename)} or access specific field
<pre>
export function Jsxdemo() {
  const married = false;
  const address = {
    street: "12 Park Street",
    pin: 75012,
  };
  return (
    &lt;div&gt;
      &lt;p&gt;{`${married}`}&lt;/p&gt;
      &lt;p&gt;{JSON.stringify(address)}&lt;/p&gt;
      &lt;p&gt;{address.street}&lt;/p&gt;
    &lt;/div&gt;
  );
}
</pre>

## JS Expression Evaluation
We can have JSX expression for performing calculation/evaluation directly.
* Here the numbers are added, or a random number is generated directly in JSX
* Basically we can evaluate valid java script expressions within {}
* We can have conditional check also, based on validProfile value it will display the message.
<pre>
export function Jsxdemo() {
  const validProfile = true;
  return (
    &lt;div&gt;
      &lt;p&gt;{5000 + 5000}&lt;/p&gt;
      &lt;p&gt;{Math.random() * 10}&lt;/p&gt;
      &lt;p className="messages"&gt;
        {validProfile ? "valid profile" : "invalid profile"}
      &lt;/p&gt;
    &lt;/div&gt;
  );
}
</pre>

## JS Expression in JSX
* One thing to remember here, we need to write `className` attribute instead of `class` in JSX. However in the DOM it will show as `class` because we know the JSX gets converted to Java script under the hood.
* For events we can attach using the {functionName} e.g onClick={clickHandler}
* Make sure you don't include the round brackets, because the round brackets will execute the function right away and it will error out.

<pre>
function App() {

  const appName = "my bank";
  const customer = {
    name: 'biswajit'
  };
  const validProfile=true;

  return (
    &lt;div&gt;
      &lt;h1 id="header"&gt;{appName}&lt;/h1&gt;
      &lt;p&gt;Customer name {customer.name}&lt;/p&gt;
      &lt;p&gt;valid profile {`${validProfile}`}&lt;/p&gt;
      &lt;p&gt;Account balance {5000+5000}&lt;/p&gt;
      &lt;p className="messages"&gt;{validProfile ? 'valid profile':'invalid profile'}&lt;/p&gt;
      &lt;button onClick={clickHandler}&gt;click me&lt;/button&gt;
    &lt;/div&gt;
  );
}
</pre>

## JSX differences
* In HTML it's `class` and in JSX = `className`
* Equivalent of `for` is `htmlFor` in JSX
* The property naming convention is camelCase.
* Instead of `onclick` JSX has `onClick`
* `tabindex` is mapped to `tabIndex`