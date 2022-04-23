React allows us to display components or elements of a component if the condition is true or false.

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

## Using Logical && operator
If we combine two things using `&&` operator -
* If the first condition satisfies then only the second part will be evaluated.
* If the first condition fails then it will not go to the second part
* So we can construct our logic this way `condition && component`
* Lets say here, we want to display the married component only when the person is married.

<pre>
import { MarriedCard } from "../conditional rendering/MarriedCard";

export const MaritalStatus = () =&gt; {
  let isMarried = true;
  return (
      &lt;&gt;
          {
              isMarried &&
              &lt;MarriedCard /&gt;
          }
    &lt;/&gt;      
    )
};
</pre>