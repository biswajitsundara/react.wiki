The react parent child communication is one of the most common use case.
* The data can be passed from parent component to child component using props
* Lets see below how it works from child component to parent component.

## UseCase
* So we have two components - `Manager Card (Parent)` & `Employee Card (Child)`
* The employee details renders on the screen and when we click on the button `manager details`
* Then on the employee component it executes the parent function `managerDetails`
* So we have passed the parent function as props to the child component

<pre>
// ManagerCard.js

import { EmployeeCard } from "./EmployeeCard";

export const ManagerCard = () =&gt;{
  const managerDetails = () =&gt;{
      alert ('Manager Name is Elon Musk');
  }

  return &lt;EmployeeCard managerHandler = {managerDetails}/&gt;
}
</pre>

<pre>
// EmployeeCard.js

export const EmployeeCard = (props) =&gt; {
  return (
    &lt;div&gt;
      &lt;h1&gt;Employee Name: Biswajit Sundara&lt;/h1&gt;
      &lt;button onClick={props.managerHandler}&gt;Manager Details&lt;/button&gt;
    &lt;/div&gt;
  );
};
</pre>

<pre>
//App.js

import { ManagerCard } from "./components/ManagerCard";

function App() {
  return &lt;ManagerCard/&gt;;
}

export default App;

</pre>