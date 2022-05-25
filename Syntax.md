JSTempl uses a language format called JSML. Short for _JavaScript Markup Language_, or alternatively _Jacob Schneider's Markup Language_, named after its author. When you see JSML, note that it is referring to the language syntax rather than the templating engine, or server.

# HTML tags

Some things to note are:
* The very first _word_ represents the requested tag. 
* HTML must always be placed on a new line. 
* Body-less tags must be explicitly closed with a semicolon (`;`)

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

# Blocks

## Text Blocks
Anything placed inside square brackets (`[ ... ]`) is a text block. It does not get treated as JSML, in most situations is emitted as-is.

### Hypertext Processing with NodeJS
Text Blocks can evaluate their content as JavaScript on the server-side if their MIME type is set to `text/js+node`. In this case, templating can be achieved through custom scripts. [Read more on NodeJS Hypertext Preprocessing](./nhp)

## JSML Blocks 
A JSML block is anything in curly braces (`{ ... }`), and does not need to be enclosed by a tag.

## Expression Blocks
Expression blocks evaluate their content in an isolated context. If you happen to need some sort of unit conversion or something an expression can do in-place, this is ideal. 

> **Note however**: The bracket matching in the parser is incomplete, and not reliable. For more complex expressions, it's recommended to use [globals](./globals)

# Attributes

Sometimes, attributes need to take the value of a variable around them. This can be achieved through a `${ ... expression }` in the attribute value. 

```jsml
script src = '${src}' []
```