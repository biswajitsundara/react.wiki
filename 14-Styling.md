We can apply the CSS styling to elements in react components.

## External Style Sheets
<pre>
//CustomerStyle.css

.primary{
    color: orangered;
}
</pre>
<pre>
//CustomerCard.js

import './CustomerStyle.css'
export const CustomerCard = () =&gt;{

     return &lt;h1 class='primary'&gt; Hello Customer &lt;/h1&gt;;
 }
</pre>
<pre>
//App.js

function App() {
  return &lt;CustomerCard/&gt;;
}

export default App;
</pre>

## InLine Styling
For inline styling we need to create an object and then set the style attribute of the element.
<pre>
//CustomerCard.js

export const CustomerCard = () =&gt;{

    const heading = {
        fontSize: '72px',
        color:'blue'
    }

     return &lt;h1 style={heading}&gt; Hello Customer &lt;/h1&gt;;
}
</pre>
<pre>
//App.js

function App() {
  return &lt;CustomerCard/&gt;;
}

export default App;
</pre>

## CSS Modules
We can do the same use case using CSS modules.
* This is similar to CSS however has little difference.
* We need to have a style file with naming convention 
* In the component - import the file and then use it.

<pre>
//AppStyles.module.css
.success{
    color: green;
}
</pre>
<pre>
//CustomerCard

import styles from './AppStyles.module.css';

export const CustomerCard = () =&gt;{
     return &lt;h1 className={styles.success}&gt;Success&lt;/h1&gt;
 }
</pre>
* The external css files (.css) have global scope
* However the style definitions in css modules file are scoped to specific components instead of globally.
* In CSS modules, it will not change the stylings of child components.