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

## Parameterized Event
Lets say when we click on a button, we pass some value and then execute the event.
* We can't do this way `<button onClick={hello('Alia')}>` as this will invoke the function at the rendering time
* We need to wrap within another function `<button onClick= { () => {function(parameter)} }`
* If we are writing in one line we can get rid of one set of curly braces `<button onClick= { () => function(parameter) }`
<pre>
export const Home = () =&gt; {

  const clickHandler =(userName)=&gt;{
     console.log(`Hello ${userName}`);
  }

  return (
    &lt;div&gt;
      &lt;h1&gt;Home&lt;/h1&gt;
      &lt;button onClick={()=&gt;{clickHandler('Alia')}}&gt;Hello&lt;/button&gt;
      &lt;button onClick={()=&gt; clickHandler('Katrina')}&gt;Another Hello&lt;/button&gt;
    &lt;/div&gt;
  );
};
</pre>

## Accessing Event Object
When we work with events, we would need to work with the event object also
* The event object is passed to the event handler that has triggered the event.
* The name can be anything e, event etc and the sequence also doesn't matter.
<pre>
export const Home = () =&gt; {

  const clickHandler =(userName, event)=&gt;{
     console.log(`Hello ${userName}`);
     console.log(event.target);
     console.log(event);
  }

  return (
    &lt;div&gt;
      &lt;h1&gt;Home&lt;/h1&gt;
      &lt;button onClick={(event)=&gt; clickHandler('Katrina', event)}&gt;Hello&lt;/button&gt;
    &lt;/div&gt;
  );
};
</pre>