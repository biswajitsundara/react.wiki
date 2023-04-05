React uses forms to allow users to interact with the web page.

* Form handling is about tracking the changes in value or when data gets submitted.
* In react data is handled by components & it's stored in the component state.
* Data changes are tracked by adding event handlers in the `onChange` attribute.
* We can use the `useState` Hook to keep track of each inputs value

## Simple Form 
<pre>
import {useState} from 'react';

export const RegisterForm = () =&gt; {
    const [username, setUsername] = useState('');

    const submitHandler = (event) =&gt;{
        event.preventDefault();
        alert(`form data is ${username}`);
    }

    return &lt;form onSubmit={submitHandler}&gt;
        &lt;label&gt;Enter Your Name &lt;/label&gt;
        &lt;input type='text' value={username} onChange = {(event)=&gt; setUsername(event.target.value)}/&gt;
        &lt;button type='submit'&gt;Submit&lt;/button&gt;
      &lt;/form&gt;
 }
</pre>
<pre>
function App() {
  return &lt;RegisterForm/&gt;;
}

export default App;
</pre>