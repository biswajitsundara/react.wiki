Class component is a java script class that holds a functionality.

* Functional component is just a java script function that accepts props as an argument and returns JSX (react element)
* Class component extends the React.Component class and has a render function that returns the JSX (react element)
* Before React 16.8, only class component had the state, life cycle feature and the function components were considered state less.
* However with the addition of hooks now functional components as powerful as class components.
* All the new projects are using only functional components and there's no need to research further on class components.
* However all the old projects still have class components and react still supports it. 

## Basic Example
<pre>
import React from "react";

export class AppUser extends React.Component{

    render(){
        return &lt;h1&gt;Hello User&lt;/h1&gt;;
    }
}
</pre>
In App.js it's similar like how we call the functional components.
<pre>
function App() {
  return &lt;AppUser /&gt; ;
}
</pre>

## Using Props
Let's say we want to pass the username to the class component

<pre>
import React from "react";

export class AppUser extends React.Component{

    render(){
        const {username} = this.props;
        return &lt;h1&gt;Hello {username}&lt;/h1&gt;;
    }
}
</pre>
<pre>
//App.js

function App() {
  return &lt;AppUser username="Biswajit"/&gt; ;
}
</pre>

## Using Constructor
We can't use `this.props` in constructor directly. We will have to make a `super()` call.
<pre>
import React from "react";

export class AppUser extends React.Component{

    constructor(props){
        super(props);
        console.log(this.props);
    }

    render(){
        const {username} = this.props;
        return &lt;h1&gt;Hello {username}&lt;/h1&gt;;
    }
}
</pre>
<pre>
//App.js

function App() {
  return &lt;AppUser username="Biswajit"/&gt; ;
}
</pre>
If we want to work with states, then in the constructor we can maintain `this.state`