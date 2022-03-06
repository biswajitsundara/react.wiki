A component in react is just a java script function
* It returns the JSX code
* The file name, the function name etc should be in `Pascal Case = ExpenseItem`
* The starting letter of any word should be in capital
* During run time the small case tags are considered as built in tags
* The pascal case tags are considered as custom component tags E.g `<ExpenseItem>`

## ExpenseItem.js
<pre>
function ExpenseItem(){
    return &lt;h2&gt;Expense Item&lt;/h2&gt;
}

export default ExpenseItem;
</pre>

## App.js
import ExpenseItem from './components/ExpenseItem'; 
<pre>
&lt;div>
      &lt;h2>Hello World&lt;/h2&gt;
      &lt;ExpenseItem>&lt;/ExpenseItem&gt;
&lt;/div&gt;
</pre>

## Returning multiple elements from components
Real time the components will return a block of codes containing multiple HTML elements.
* In react there's a rule, components must return only one root element.
* This is correct  `return <h1>Hello World>`
* This is incorrect `return <h2>Hello</h2><p>Greet</p>`
* The solution is to wrap the code within brackets and within a div `return (<div>.....</div>)`
<pre>
return (
    &lt;div&gt;
      &lt;div&gt;March 28th 2021&lt;/div&gt;
      &lt;div&gt;
        &lt;h2&gt;Car Insurance&lt;/h2&gt;
        &lt;div&gt;43.5&lt;/div&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  );
</pre>