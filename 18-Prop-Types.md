## Prop Types
PropTypes are a mechanism to ensure that components use the correct data type and pass the right data
* We need to install a dependency `prop-types`
* In the component we import the prop-types object
* And specify the type of properties `Link.propTypes` 
* From the parent component we are passing the correct values 
* However if we change `content={123}` or `users={true}` in LinkList then the types won't match and result an error
* The component will still be rendered however the error will be logged in console.

<pre>
//Link.js

import propTypes from 'prop-types';

export const Link = (props) =&gt;{

    return (
        &lt;div&gt;
          &lt;a href=""&gt;&lt;h3&gt;{props.title}&lt;/h3&gt;&lt;/a&gt;
          &lt;p&gt;{props.content}&lt;/p&gt;
          &lt;p&gt;{JSON.stringify(props.users)}&lt;/p&gt;
        &lt;/div&gt;
    )
}

Link.propTypes = {
  title: propTypes.string,
  content: propTypes.string,
  users: propTypes.array
}
</pre>
<pre>
//LinkList.js

import { Link } from "./Link";
export const LinkList = () =&gt; {

  const users = ['Alia','Parineeti','Katrina'];

  return (
    &lt;&gt;
      &lt;Link
        title="Title 1"
        content="Content 1"
        users={users}
      /&gt;
      &lt;Link
        title="Title 2"
        content="Content 2"
        users={users}
      /&gt;
      &lt;Link
        title="Title 3"
        content="Content 3"
      /&gt;
    &lt;/&gt;
  );
};
</pre>

## Default Props
The `defaultProps` is the react component property that allows us to set default values for the props argument.
* The prop-type checking is applicable to default props also
* If the property is not passed to the component then the default props will display
* For the first component it will display the actual users array as that's passed to the component
* For the second link component it will display `['Kiran']` because the users property is not passed.
<pre>
//Link.js
Link.defaultProps = {
  users: ['kiran']
}

//LinkList.js
&lt;Link
   title="Title 2"
   content="Content 2"
   users={users}
/&gt;
&lt;Link
   title="Title 3"
   content="Content 3"
/&gt;
</pre>

## Required Props
* We can mention `isRequired` on the propTypes
* If we don't pass the required properties, then component will still render
* But there will be error on console.
<pre>
//Link.js
Link.propTypes = {
  title: propTypes.string.isRequired,
  content: propTypes.string,
  users: propTypes.array
}

//LinkList.js
&lt;Link
   // title="Title 2"
   content="Content 2"
   users={users}
/&gt;
</pre>
<pre>
//Console error

Warning: Failed prop type: The prop `title` is marked as required in `Link`, but its value is `undefined`.
    at Link (http://localhost:3000/static/js/bundle.js:203:25)
    at LinkList
    at App
</pre>
