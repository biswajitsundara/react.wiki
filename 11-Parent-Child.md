The react parent child communication is one of the most common use case.
* The data can be passed from parent component to child component using props
* Lets see below how it works from child component to parent component.

## Simple UseCase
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

## Passing Parameters
If we want to pass parameter from child component to parent component then follow the below.
* Here we will try to pass the employee name from the employee component to manager component
<pre>
// Employee Card
export const EmployeeCard = (props) =&gt; {
  return (
    &lt;div&gt;
      &lt;h1&gt;Employee Name: Biswajit Sundara&lt;/h1&gt;
      &lt;button onClick={() =&gt; props.managerHandler('Biswajit')}&gt;Manager Details&lt;/button&gt;
    &lt;/div&gt;
  );
};
</pre>

<pre>
// Manager Card
import { EmployeeCard } from "./EmployeeCard";

export const ManagerCard = () =&gt;{
  const managerDetails = (empName) =&gt;{
      alert (`Elon Musk is the manager of employee ${empName}`);
  }

  return &lt;EmployeeCard managerHandler = {managerDetails}/&gt;
}
</pre>

<pre>
//App.js

import { ManagerCard } from "./components/ManagerCard";

function App() {
  return &lt;ManagerCard/&gt;;
}

export default App;
</pre>