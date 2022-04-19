Props are arguments passed into React components. 
* props stands for properties.
* Props are passed to components via HTML attributes. 
* props helps in building reusable components

## Single Property
Let's say we have a component to display employee name. Now we can pass the employee name dynamically using props so the same component can be reused and only data will change.

<pre>
//EmployeeCard.js

export const EmployeeCard = (props) =&gt; {
  return (
    &lt;h1&gt;
      Employee Name: {props.name}
    &lt;/h1&gt;
  );
};

//App.js

function App() {
  return (
    &lt;div&gt;
      &lt;EmployeeCard name="Aishwarya"/&gt;
      &lt;EmployeeCard name="Kajol"/&gt;
    &lt;/div&gt;
 );

</pre> 

## Multiple Properties 
We can pass multiple properties separated by space. In the below example we are passing `name` & `husband` properties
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