State means data being used in the component at that particular time
* Data means arrays, objects, strings, booleans etc
* Data change is the most frequent use case in web applications (e.g by clicking a button)
* We can say, the state is a built-in `React object` that contains data or information about the component. 
* A component's state can change over time
* And Whenever it changes, the component `re-renders` to reflect the changed values

## The problem
Let's say we are displaying a text and on clicking a button we want to change the text.
* After clicking on the button the `name` value changes but the change doesn't reflect on UI.
* Because react renders the data once and then its not watching the variable for changes
* So when the data changes it doesn't trigger the re render of the component
<pre>
export const Student = () =&gt; {
  let name = "John Doe";

  const clickHandler = () =&gt; {
    name = "Tiffany Taylor";
    console.log(name);
  };

  return (
    &lt;div&gt;
      &lt;p&gt;{name}&lt;/p&gt;
      &lt;button onClick={clickHandler}&gt;Change Name&lt;/button&gt;
    &lt;/div&gt;
  );
};
</pre>

## The solution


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