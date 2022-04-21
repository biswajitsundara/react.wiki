The state is a built-in React object that is used to contain data or information about the component. 
* A component's state can change over time
* Whenever it changes, the component re-renders to reflect the changed values

## Props vs State
| Props                                                            |      State                                      | 
|------------------------------------------------------------------|:-----------------------------------------------:|
| Props get passed to the component                                | State is managed within the component           | 
| Function parameters                                              | Variables declared in the function body         |   
| Props are immutable <br>(_owned by parent and can't be changed_) | State can be changed <br>(_owned by component_) |
| Accessed by `props` object                                       | Accessed by `useState` hook/function            |

## UseCase
Lets say there's a message `you have an outstanding bill amount` & when the user pays the bill, the message changes to `Your bill is paid`

<pre>
//PaymentCard.js

import { useState } from "react";

export const PaymentCard = () =&gt; {

    const [message, setPayment]=useState('You have an outstanding bill amount of $100');
    return (
      &lt;div&gt;
        &lt;h1&gt;{message}&lt;/h1&gt;
        &lt;button onClick={()=&gt;setPayment('Your bill is paid')}&gt;Pay&lt;/button&gt;
      &lt;/div&gt;
    );  
};
</pre>

<pre>
//App.js

function App() {
  return <PaymentCard/>
}

</pre>