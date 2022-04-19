Often we will come across reusable/repeated components 
* Like we want to display our data in form of a list, table row, card deck etc. 
* So we need to iterate over the data and create component dynamically.


## The data
We will use the below data for all examples. Place it in `App.js` file
<pre>
const citiesData = [
    {
      id: "london",
      name: "London",
      country: "United Kingdom",
      population: 125000,
    },
    {
      id: "san-fransisco",
      name: "San Fransisco",
      country: "United States Of America",
      population: 225000,
    },
    {
      id: "delhi",
      name: "New Delhi",
      country: "India",
      population: 725000,
    },
  ];
</pre>

## Display List Data (Loop)
Let's take a simple example, we want to display a list of data using a loop.

<pre>
  //App.js
  const citiesList = [];
  for (let i = 0; i &lt; citiesData.length; i++) {
    const city = &lt;li&gt;{citiesData[i].name}&lt;/li&gt;;
    citiesList.push(city);
  }

  return &lt;ul&gt;{citiesList}&lt;/ul&gt;;
</pre>

## Display List Data (Map)
We can do the same thing using the array map method.
<pre>
//App.js
const citiesList = citiesData.map((city) =&gt; &lt;li&gt;{city.name}&lt;/li&gt;);
return &lt;ul&gt;{citiesList}&lt;/ul&gt;;

We can also place the map method directly between the `ul` tags
However if you check the console, you will see errors. 
React will complain all child elements should have unique keys.

//Adding the keys
const citiesList = citiesData.map((city) =&gt; &lt;li key={city.id}&gt;{city.name}&lt;/li&gt;);
return &lt;ul&gt;{citiesList}&lt;/ul&gt;;
</pre>


## Splitting Components
Here we have good reasons to split the components. Let's have the list item in a separate component.

<pre>
//CityItem.js
export const CityItem = ({city}) =&gt;{
    return (
        &lt;ul&gt;
         &lt;li&gt;Name: {city.name}&lt;/li&gt;
         &lt;li&gt;Country: {city.country}&lt;/li&gt;
         &lt;li&gt;Population: {city.population}&lt;/li&gt;
        &lt;/ul&gt; 
    );
}
</pre>

<pre>
//App.js
import { CityItem } from "./components/CityItem";
const citiesList = citiesData.map((city) =&gt; 
    &lt;CityItem city={city} key={city.id} /&gt; 
);

return &lt;div&gt;{citiesList}&lt;/div&gt;;
</pre>