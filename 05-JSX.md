JSX stands for JavaScript XML.

* JSX is an extension of java script that allows you to write HTML in Java script file.
* Usually we can't write html code inside a java script file e.g `return <h1>Hello</h1>`
* React uses JSX so we can have HTML code inside java script files.
* In the browser -> Go to developer tools -> Source tab -> check static/js folder
* main.js (you will see the transformed code)

## Without JSX
The below code will throw error because by default we can't write HTML inside java script.
<pre>
function hello(){
    return &lt;h1&gt;Hello&lt;/h1&gt;;
}

console.log(hello());
</pre>