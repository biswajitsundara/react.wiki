Props are arguments passed into React components. 
* props stands for properties.
* React allows us to pass information to components using props 
* props helps in building reusable components
* Data, Objects, functions anything can be passed as props
* It's an object that stores the values of attributes of a tag and work similar as HTML attributes
* Props are passed to the component in the same way how arguments are passed to functions
* Props are read-only (immutable)

## Single Property
Let's say we have a component to display employee name. 
* Now we can pass the employee name dynamically using props 
* So the same component can be reused and only data will change.
```js
const EmployeeCard = (props) => {

    return (
        <h1>
          Employee Name: {props.name}
        </h1>
      );
}
 
export default EmployeeCard;
```
```js
import EmployeeCard from "./EmployeeCard"

const Employee = () => {
  return (
    <div>
      <EmployeeCard name="Aishwarya" />
      <EmployeeCard name="Kajol" />
    </div>
  );
};

export default Employee;
```

## Multiple Properties 
We can pass multiple properties separated by space. 
* In the below example we are passing `name` & `husband` properties
<pre>
//EmployeeCard.js

export const EmployeeCard = (props) =&gt; {
  return (
    &lt;h1&gt;
      Employee Name: {props.name} husband: {props.husband}
    &lt;/h1&gt;
  );
};

//App.js

function App() {
  return (
    &lt;div&gt;
      &lt;EmployeeCard name ="Aishwarya" husband = "Abhishek"/&gt;
      &lt;EmployeeCard name ="Kajol" husband = "Ajay" /&gt;
    &lt;/div&gt;
 );

</pre>

## Children Properties
Children props are used to render the content included between the opening and closing tags when invoking a component.
* Properties that we are sure of them, that we can pass with a named argument/parameter.
* Properties for which we don't have any clue / dynamic HTML content then children props should be used.
* The children properties are passed between the opening & closing tags of the invoking component
* Then `props.children` renders the passed content in the component.
* If anything is passed then `props.children` renders that else renders nothing
<pre>
//EmployeeCard.js

export const EmployeeCard = (props) =&gt; {
    return (
      &lt;div&gt;
        &lt;h1&gt;
          Employee Name: {props.name} husband: {props.husband}
        &lt;/h1&gt;
        {props.children}
      &lt;/div&gt;
    );  
};

//App.js

function App() {
  return (
    &lt;div&gt;
      &lt;EmployeeCard name="Aishwarya" husband="Abhishek" /&gt;
      &lt;EmployeeCard name="Kajol" husband="Ajay"&gt;
        &lt;button&gt;More Details&lt;/button&gt;
      &lt;/EmployeeCard&gt;
      &lt;EmployeeCard name="Katrina" husband="Vicky"&gt;
        &lt;p&gt;Katrina is recently married&lt;/p&gt;
      &lt;/EmployeeCard&gt;
    &lt;/div&gt;
  );
}
</pre>

## Special Rule
Props are immutable means the values can't be changed
<pre>
export const EmployeeCard = (props) =&gt; {
  props.name = 'Anushka' 
  return &lt;h1&gt;Employee {props.name}&lt;/h1&gt;
}
</pre>
This is not possible. The component will render the value that's passed from the component invocation, we can't change the value.

## Reusable
Let's say we have a component `Link` that has details on how to render link items. Then we have the component `LinkList` where we will call the Link component multiple times with different data.
<pre>
//Link.js

export const Link = (props) =&gt;{
    return (
        &lt;div&gt;
          &lt;a href=""&gt;&lt;h3&gt;{props.title}&lt;/h3&gt;&lt;/a&gt;
          &lt;p&gt;{props.content}&lt;/p&gt;
        &lt;/div&gt;
    )
}
</pre>
<pre>
//LinkSet.js

import { Link } from "./Link";
export const LinkList = () =&gt; {
  return (
    &lt;&gt;
      &lt;Link
        title="React  A JavaScript library for building user interfaces"
        content="React makes it painless to create interactive UIs."
      /&gt;
      &lt;Link
        title="React Tutorial - W3Schools"
        content="React is a JavaScript library for building user interfaces."
      /&gt;
      &lt;Link
        title="React (JavaScript library) - Wikipedia"
        content="React is a JavaScript library for building user interfaces based on UI components."
      /&gt;
    &lt;/&gt;
  );
};
</pre>
<pre>
//App.js

function App() {
  return &lt;LinkList/&gt;;
}

export default App;

</pre>
<pre>
// Refactoring

We can use destructuring concept of ES6 and extract the values.
const {title, content} = props;
And then use {title} instead of {props.title}

We can also write directly in the function argument 
export const Link = ({title, content}) instead of export const Link = (props)
</pre>