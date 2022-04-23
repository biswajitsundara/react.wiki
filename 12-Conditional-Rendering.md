React allows us to create distinct components that encapsulate behavior we need and then render based on conditions.
* Conditional rendering in React works the same way conditions work in JavaScript.
* We can place conditions on components or in JSX

## Using If Else
Lets say we want to render `SingleCard` component if the user is single and `MarriedCard` component if married.
<pre>
// SingleCard.js
export const  SingleCard = () =&gt; {
    return &lt;h1&gt;Hi I am single!&lt;/h1&gt;;
}
</pre>
<pre>
// MarriedCard.js
export const  MarriedCard = () =&gt;{
    return &lt;h1&gt;Hello,I am married&lt;/h1&gt;;
}
</pre>
<pre>
// MaritalStatus.js
import {SingleCard} from '../conditional rendering/SingleCard';
import {MarriedCard} from '../conditional rendering/MarriedCard';

export const MaritalStatus = () =&gt;{
    let isMarried = true;
    if(isMarried){
        return &lt;MarriedCard /&gt;;
    }
    else{
        return &lt;SingleCard /&gt;;
    }
}
</pre>
<pre>
//App.js
import { MaritalStatus } from "./components/conditional rendering/MaritalStatus";

function App() {
  return &lt;MaritalStatus/&gt;;
}

export default App;
</pre>

## Using Ternary Operator
We can setup the condition using ternary operator also. We can rewrite the `MaritalStatus` component.
<pre>
import { SingleCard } from "../conditional rendering/SingleCard";
import { MarriedCard } from "../conditional rendering/MarriedCard";

export const MaritalStatus = () =&gt; {
  let isMarried = true;
  return (
    &lt;&gt;
      { isMarried ? &lt;MarriedCard /&gt; : &lt;SingleCard /&gt; }
    &lt;/&gt;
  );
};
</pre>