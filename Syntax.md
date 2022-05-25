JSTempl uses a language format called JSML. Short for _JavaScript Markup Language_, or alternatively _Jacob Schneider's Markup Language_, named after its author. When you see JSML, note that it is referring to the language syntax rather than the templating engine, or server.

# HTML tags

Some things to note are:
* The very first _word_ represents the requested tag. 
* HTML must always be placed on a new line. 
* Body-less tags must be explicitly closed with a semicolon (`;`)
* Text placed inside square brackets (`[ ... ]`) is a text block. It does not get treated as JSML, in most situations is emitted as-is.
* A block is anything in curly braces (`{ ... }`), and does not need to be enclosed by a tag.

```jsml
[<!DOCTYPE html>]
html {
    head {
        title [Example]
        meta charset = 'utf8';
    }
    body {
        h1 [Text]
    }
}
```

will be translated into

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Example</title>
    <meta charset="utf8"/>
  </head>
  <body>
    <h1>Text</h1>
  </body>
</html>
```