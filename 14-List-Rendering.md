Lists are used to display data in an ordered format and in react we can implement this.
* We traverse the list and render each list item
* The java script `map()` array method is used to iterate through the array

## UseCase
Lets say we have a list of names to be displayed.
<pre>
// NameCard
export const NameCard = () =&gt; {
  const names = ["Kareena", "Anushka", "Alia"];

  return &lt;div&gt;
      {
         names.map((name) =&gt; {
            return &lt;h1 key={name}&gt;{name}&lt;/h1&gt;;
        })
      }
    &lt;/div&gt;
}
</pre>
<pre>
//App.js

function App() {
  return (
   &lt;NameCard/&gt;
  );
}
</pre>

## List Keys
React looks for a `key` attribute when we render list of items.
* The `key` attribute should be unique.
* It doesn't impact any thing on the UI, react needs this to manage the content internally.
* During filtering, sorting the key attribute is used by react.
* Usually the id, or any unique value is used in keys
* E.g in the above example name is unique so we have used that - return &lt;h1 key={name}&gt;{name}&lt;/h1&gt;;
* If we don't declare the key attribute then there will be console errors.
