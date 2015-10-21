# Posts

A post is composed of some content properties, publish date, url, and author.

* published - ISO8601 timestamp
* author - author object
* url - the URL of the individual post
* type - optional. If not present, and if the consuming application needs to know a type, use [Post Type Discovery](http://indiewebcamp.com/post-type-discovery) to infer the post type from the properties.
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

# Post Properties

* name
* content
* photo
* like-of
* repost-of
* in-reply-to
* rsvp

## Issues
* how/whether to embed the reposted object?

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

