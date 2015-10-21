# Syntax

## Posts

A post is composed of a publish date, url, author, and content properties.

* published - ISO8601 timestamp
* author - author object
* url - the URL of the individual post
* type - optional. If not present, and if the consuming application needs to know a type, use [Post Type Discovery](http://indiewebcamp.com/post-type-discovery) to infer the post type from the properties.
* properties - the contents of the post, see post types below for a list of valid properties

### Author

An author object consists of a display name, photo URL, and URL to the author profile.

```json
{
  "name": "Aaron Parecki",
  "photo": "http://aaronparecki.com/photo.jpg",
  "url": "http://aaronparecki.com/"
}
```

### Post Properties

The list of valid post properties is out of scope of this syntax document, and are defined in the vocabulary document instead. This allows new vocabularies to be developed outside the development of the syntax.

Most values will be strings. If a property (such as `in-reply-to`) references another object, the value of the property is a JSON object with a property "url" referencing the object, and may contain other properties that are copied from the original object.

This means when a property is expected to have a URL value, the URL will be in the "url" property of the object.

```json
  "properties": {
    "content": "Hello world",
    "in-reply-to": {
      "url": "http://example.com/note/abc123"
    }
  }
```

### Example Post

```json
{
  "published": "2015-10-20T15:49:00-0700",
  "url": "http://example.com/post/fsjeuu8372",
  "author": {
    "name": "Alice",
    "url": "http://alice.example.com",
    "photo": "http://alice.example.com/photo.jpg"
  },
  "properties": {
    "name": "Hello World",
    "content": "This is a blog post"
  }
}
```

```json
{
  "published": "2015-10-20T15:49:00-0700",
  "url": "http://example.com/like/r23eugi02c",
  "author": {
    "name": "Alice",
    "url": "http://alice.example.com",
    "photo": "http://alice.example.com/photo.jpg"
  },
  "properties": {
    "like-of": {
      "url": "http://bob.example.com/post/100"
    }
  }
}
```


## Collections

Posts can live inside of collections. A collection may be a home page feed, or a feed of other posts such as a list of contacts, a list of things someone has liked, etc. There is no requirement that all posts in a collection need to be of the same type.

The collection may also have its own properties such as "name" or "author". 

```json
{
  "url": "http://alice.example.com/collectionurl",
  "properties": {
    "name": "Alice's Home Page",
    "author": {
      "name": "Alice",
      "url": "http://alice.example.com",
      "photo": "http://alice.example.com/photo"
    }
  },
  "items": [
    {
      ...
    }
  ]
}
```

