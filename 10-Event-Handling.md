The user interacts with the react app through the events 
* Event handlers determine what action is to be taken whenever an event is fired. 
* This could be a button click or a change in a text input. 
* React supports all events like click, change, mouseover etc that we have in HTML.
* Similar to HTML DOM events, React can perform actions based on user events.

## Rules
* React events are written in camelCase -  `onClick` instead of `onclick`
* React event handlers are written inside curly braces - `onClick={shoot}`  instead of `onClick="shoot()"`
* Make sure not to include the round brackets `()` as that will invoke the function at the begining itself.

## UseCase
<pre>
//GreetingCard.js

export const GreetingCard = () =&gt; {
  const greetHandler = () =&gt; {
    alert("Hello User");
  };

  const meetHandler = (event, name) =&gt; {
      console.log(event);
      alert (`Good to meet you ${name}`);
  };

  return (
    &lt;div&gt;
      &lt;button onClick={greetHandler}&gt;Greet&lt;/button&gt;
      &lt;button onClick={ (event) =&gt; meetHandler(event,'Biswajit')}&gt;Meet&lt;/button&gt;
    &lt;/div&gt;
  );
};
//We can pass the event objects also.
</pre>

<pre>
//App.js

import { GreetingCard } from "./components/GreetingCard";

function App() {
  return &lt;GreetingCard/&gt;;
}

export default App;
</pre>

