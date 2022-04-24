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