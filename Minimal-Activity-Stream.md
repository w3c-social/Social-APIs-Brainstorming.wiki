# Posts

A post is composed of some content properties, publish date, url, and author.

* published - ISO8601 timestamp
* author - author object
* url - the URL of the individual post
* properties - the contents of the post, see post types below for a list of valid properties

# Author

An author object consists of a display name, photo URL, and URL to the author profile.

```json
{
  "name": "Aaron Parecki",
  "photo": "http://aaronparecki.com/photo.jpg",
  "url": "http://aaronparecki.com/"
}
```

# Post Types

### Note
* content

### Article
* name
* content

### Photo
* photo
* content

### Like
* like-of (URL)

### Repost
* repost-of (URL)
* TODO: how/whether to embed the reposted object?

### Reply
* in-reply-to (URL)

### RSVP
* in-reply-to (URL)
* rsvp (yes,no,maybe)

## Example Post

```json
{
  "published": "2015-10-20T15:49:00-0700",
  "url": "http://example.com/post/fsjeuu8372",
  "author": {
    "name": "Alice",
    "url": "http://alice.example.com",
    "photo": "http://alice.example.com/photo"
  },
  "properties": {
    "name": "Hello World",
    "content": "This is a blog post"
  }
}
```

# Collections

Posts can live inside of collections. A collection may be a home page feed, or a feed of other posts such as a list of contacts, a list of things someone has liked, etc. There is no requirement that all posts in a collection need to be of the same type. 

```json
{
  "url": "http://alice.example.com/collectionurl",
  "items": [

  ]
}
```

