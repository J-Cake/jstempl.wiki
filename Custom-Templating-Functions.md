A custom templating function can be defined through the `$def` directive. It expects a `name` attribute to be provided. This will be used to look it up later. It also expects a text body with a MIME type of `text/js` or `text/javascript`, to indicate a JavaScript body. By default, two variables will exist, called `tag` and `env`. `tag` holds information about how the directive was called, and what its children are etc. `env` holds a list of variables which the function can use. Note that these may be anything, such as the request method, url, body, or any additional arguments passed to the newly defined directive. 

All templating functions emit their rendered content through `yield` statements, as templating functions are simply `AsyncGenerator` functions. 

```jsml
$def name = 'sayHello' [text/js
  yield `Hello ${tag.attributes.name}`;
]

p {
  $sayHello name = 'Jacob';
}
```

```html
<p>Hello Jacob</p>
```