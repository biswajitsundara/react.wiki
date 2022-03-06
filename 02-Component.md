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
      &lt;h2>Hello World&lt;/h2>
      &lt;ExpenseItem>&lt;/ExpenseItem>
&lt;/div>
/pre>