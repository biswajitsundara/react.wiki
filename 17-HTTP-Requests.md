## Http GET Request
Using the `fetch` api we can pull the data and then render on the UI 
* We need to use the `useEffect` hook here to handle the api call.
* We have passed an empty array to the useEffect hook so it will run only once.
<pre>
import { useState, useEffect } from "react";

export const PostList = () =&gt; {
  const [posts, setPosts] = useState([]);

  useEffect(() =&gt; {
    fetch("https://jsonplaceholder.typicode.com/posts")
      .then((response) =&gt; response.json())
      .then((data) =&gt; setPosts(data))
      .catch((err) =&gt; {
        console.log(err);
      });
  },[]);

  return (
    &lt;div&gt;
      &lt;ul&gt;
        {posts.map((post) =&gt; {
          return &lt;li key={post.id}&gt;{post.title}&lt;/li&gt;;
        })}
      &lt;/ul&gt;
    &lt;/div&gt;
  );
};
</pre>

## Http POST Request
<pre>
import { useState } from "react";

export const BlogPost = () =&gt; {
  const [userId, setUserId] = useState("");
  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");

  const submitHandler = (event) =&gt; {
    event.preventDefault();
    fetch("https://jsonplaceholder.typicode.com/posts", {
      method: "POST",
      body: JSON.stringify({
        title: title,
        body: body,
        userId: userId,
      }),
      headers: {
        "Content-type": "application/json; charset=UTF-8",
      },
    })
      .then((response) =&gt; response.json())
      .then((json) =&gt; console.log(json));
  };

  return (
    &lt;form onSubmit={submitHandler}&gt;
      &lt;input
        type="text"
        placeholder="UserId"
        value={userId}
        onChange={(event) =&gt; setUserId(event.target.value)}
      /&gt;
      &lt;input
        type="text"
        placeholder="Title"
        value={title}
        onChange={(event) =&gt; setTitle(event.target.value)}
      /&gt;
      &lt;input
        type="text"
        placeholder="Body"
        value={body}
        onChange={(event) =&gt; setBody(event.target.value)}
      /&gt;
      &lt;button type="submit"&gt;Submit&lt;/button&gt;
    &lt;/form&gt;
  );
};
</pre>