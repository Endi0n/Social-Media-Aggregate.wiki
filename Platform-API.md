# 1. Retrieve Posts

Returns posts from the Linkedin, Twitter, or Tumblr account.

`GET http://sma-a4.herokuapp.com/<platform>/profile/posts`

**Example**: http://sma-a4.herokuapp.com/linkedin/profile/posts

**Return**: JSON like:
```
{
    "posts": [
                { <post1> }, { <post2> }, ...
             ]
}
```