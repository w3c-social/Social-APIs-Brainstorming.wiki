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

## Deriving the Syntax

This syntax is derived from HTML with Microformats2, converted to JSON, converted to a simplified JSON. The examples below illustrate the process.

## Note

### HTML + Microformats
```html
<article class="h-entry">
  <h1 class="p-name">Hello World</h1>
  <p>Published by <a class="p-author h-card" href="http://example.com/">A. Developer</a>
     on <a href="http://example.com/2015/10/21" class="u-url"><time class="dt-published" datetime="2015-10-21T12:00:00-0700">October 21<sup>st</sup>, 2015</time></a>
 
  <p class="p-summary">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus imperdiet ultrices pulvinar.</p>
 
  <div class="e-content"><p>Donec dapibus enim lacus, <i>a vehicula magna bibendum non</i>. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in.</p></div>
</article>
```

### Parsed Microformats JSON

```json
{
  "items": [
    {
      "type": [
        "h-entry"
      ],
      "properties": {
        "author": [
          {
            "type": [
              "h-card"
            ],
            "properties": {
              "name": [
                "A. Developer"
              ],
              "url": [
                "http:\/\/example.com\/"
              ]
            },
            "value": "A. Developer"
          }
        ],
        "name": [
          "Hello World"
        ],
        "summary": [
          "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus imperdiet ultrices pulvinar."
        ],
        "url": [
          "http:\/\/example.com\/2015\/10\/21"
        ],
        "published": [
          "2015-10-21T12:00:00-0700"
        ],
        "content": [
          {
            "html": "<p>Donec dapibus enim lacus, <i>a vehicula magna bibendum non<\/i>. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in.<\/p>",
            "value": "Donec dapibus enim lacus, a vehicula magna bibendum non. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in."
          }
        ]
      }
    }
  ]
}
```

### Simplified JSON

```json
{
  "published": "2015-10-21T12:00:00-0700",
  "url": "http://example.com/2015/10/21",
  "author": {
    "name": "A. Developer",
    "url": "http://example.com"
  },
  "properties": {
    "name": "Hello World",
    "summary": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus imperdiet ultrices pulvinar.",
    "content": "Donec dapibus enim lacus, a vehicula magna bibendum non. Phasellus id lacinia felis, vitae pellentesque enim. Sed at quam dui. Suspendisse accumsan, est id pulvinar consequat, urna ex tincidunt enim, nec sodales lectus nulla et augue. Cras venenatis vehicula molestie. Donec sagittis elit orci, sit amet egestas ex pharetra in."
  }
}
```