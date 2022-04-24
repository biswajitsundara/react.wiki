## Http GET Request
Using the `fetch` api we can pull the data and then render on the UI 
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
  });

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