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

# 2. Retrieve Post Info

Returns information for a specific post.

`GET http://sma-a4.herokuapp.com/<platform>/post/<post_id>`

**Example**: http://sma-a4.herokuapp.com/linkedin/post/6660191712540938241

**Return**: JSON like:
```
{
    "comments_count": 0,
    "created_at": 1587913444.0,
    "id": "6660191712540938241",
    "likes": 0,
    "shares": 0,
    "text": "Test Share2!"
}
```

# 3. Platform Statistics

Returns statistics (likes/comments/shares average and sum) for a platform.

**Linkedin**: only for the posts posted since last Monday

**Tumblr** & **Twitter**: for all posts

`GET http://sma-a4.herokuapp.com/<platform>/profile/posts/stats`

**Example**: http://sma-a4.herokuapp.com/linkedin/profile/posts/stats

**Return**: JSON like:
```
{
    "comments_avg": 0.25,
    "comments_sum": 5,
    "likes_avg": 0.15,
    "likes_sum": 3,
    "shares_avg": 0.25,
    "shares_sum": 5
}
```
