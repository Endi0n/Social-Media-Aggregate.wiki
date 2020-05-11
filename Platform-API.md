# 1. Retrieve Profile

Returns profile informations (picture/name/followers) for a platform.

`GET http://sma-a4.herokuapp.com/<platform>/profile`

**Example**: http://sma-a4.herokuapp.com/twitter/profile

**Return**: JSON like:
```
{
    "followers": 0,
    "id": "AntonBarbu2",
    "name": "Anton Barbu"
}
```

# 2. Retrieve Posts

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

# 3. Retrieve Post Info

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

# 4. Platform Statistics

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
# 5. Post Ranking

Returns posts in descending order according to the number of likes.

`GET http://sma-a4.herokuapp.com/<platform>/profile/posts/ranked`

**Example**: http://sma-a4.herokuapp.com/twitter/profile/posts/ranked

**Return**: JSON like:
```
{
    "posts": [
        {
            "comments_count": 0,
            "created_at": 1588585518.0,
            "id": "1257244906105507840",
            "likes": 0,
            "shares": 0,
            "text": "Video1"
        }
    ]
}
```
# 6. Delete Post

Deletes a certain post.

`DELETE http://sma-a4.herokuapp.com/<platform>/post/<post_id>`

**Example**: http://sma-a4.herokuapp.com/linkedin/post/6660191712540938241

**Return**: JSON like:
```
{
    "message": "Post deleted."
}
```
# 7. Token

Returns a JWT token, signed with the key: v[ex+Tw74scKC8VS.

**Example**: http://sma-a4.herokuapp.com/token

# 8. Making a post

Creates a post, with an image, gif, video, or text. On Twitter, you can post only one gif(<15MB), one video, OR an image(<5MB) and a text.

`POST https://sma-a4.herokuapp.com/<platform>/post`

Form parameters(In Postman -> In body -> form-data): text, files[], files_url[]. The type of text and files_url[] is text. The type of files[] is File. https://assets.postman.com/postman-docs/form-file.jpg

**Example**: https://sma-a4.herokuapp.com/twitter/post

**Return**: JSON like:
```
{
    "message": "Posted successfully."
}
```

# 9. Retrieve Daily Follower Count

Returns the follower count history between [date_begin, date_end]. A new entry is added automatically every day at 2:00 AM. The timestamp is a Unix Timestamp.

`GET http://sma-a4.herokuapp.com/<platform>/profile/stats`

**Parameters** (In Postman -> **Params**) :

`date_begin` - [default: 1 January 1970],

`date_end`   - [default: current timestamp]

Both take a **Unix Timestamp** value.

**Example**: http://sma-a4.herokuapp.com/linkedin/profile/stats

**Return**: JSON like:
```
{
    "followers_count": [
        {
            "automatic": true,
            "followers": 1,
            "timestamp": 1589153450.618462
        },
        {
            "automatic": true,
            "followers": 1,
            "timestamp": 1589067062.466155
        },
        ...
}
```

# 10. Retrieve Daily Stats 

Returns the follower average and sum history (the number of comments, likes and shares + a timestamp) between [date_begin, date_end]. A new entry is added automatically every day at 23:30 (UTC-0), and every time a user makes a new post.

`GET http://sma-a4.herokuapp.com/<platform>/profile/posts/stats/`

**Parameters** (In Postman -> **Params**) :

`date_begin` - [default: 1 January 1970],

`date_end`   - [default: current timestamp]

Both take a **Unix Timestamp** value.

**Example**: http://sma-a4.herokuapp.com/linkedin/profile/posts/stats/timeline?date_begin=1588980671.537361&date_end=1589153450.618462

**Return**: JSON like:
The timestamp is a Unix Timestamp.
```
{
        "entries": [
        {
            "comments_avg": 0.0,
            "comments_sum": 0,
            "likes_avg": 0.0,
            "likes_sum": 0,
            "shares_avg": 0.0,
            "shares_sum": 0,
            "timestamp": 1589153450.618462
        },
        {
            "comments_avg": 0.25,
            "comments_sum": 5,
            "likes_avg": 0.15,
            "likes_sum": 3,
            "shares_avg": 0.25,
            "shares_sum": 5,
            "timestamp": 1589067062.466155
        },
        {
            "comments_avg": 0.25,
            "comments_sum": 5,
            "likes_avg": 0.15,
            "likes_sum": 3,
            "shares_avg": 0.25,
            "shares_sum": 5,
            "timestamp": 1588980671.537361
        }
    ]
}
```

# 10. Retrieve Pots Timelined Statistics

Returns statistics (likes/comments/shares average and sum) for a platform's posts. Like #4, but timelined.
A new entry is added automatically every day at 23.30 (UTC-0) for the current's week posts statistics.

**Parameters** (In Postman -> **Params**) :

`date_begin` - [default: 1 January 1970]

`date_end`   - [default: current timestamp]

**Example**: http://sma-a4.herokuapp.com/twitter/profile/stats/timeline

**Return**: JSON like

```
{
    "entries": [
        {
            "comments_avg": 0,
            "comments_sum": 0,
            "likes_avg": 0,
            "likes_sum": 0,
            "shares_avg": 0,
            "shares_sum": 0,
            "timestamp": 1589153450.618462
        },
        {
            "comments_avg": 0,
            "comments_sum": 0,
            "likes_avg": 0,
            "likes_sum": 0,
            "shares_avg": 0,
            "shares_sum": 0,
            "timestamp": 1589067062.466155
        },
       ...
    ]
}
```