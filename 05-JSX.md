JSX stands for JavaScript XML.

* JSX is an extension of java script that allows you to write HTML in Java script file.
* Usually we can't write html code inside a java script file e.g `return <h1>Hello</h1>`
* React uses JSX so we can have HTML code inside java script files.


## Without JSX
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