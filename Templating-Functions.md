A templating function is any function which allows you to introduce customised templating behaviour. An example might be a `$include` directive, or a custom rendering backend, such as Markdown or the like. 

# Templating Functions

## `$include (file: string, content_type?: MimeType)` 
  Finds and places rendered JSML in the template. Can render markdown if `content_type` is set to markdown.

## `$md (file: string)` 
  Is identical to `$include(file: string, content_type: 'text/html+md')` - renders markdown

## `$use(template: string, as: string)`  
  Fetch a template and place body inside template. 
  
  ```jsml
  // file1.jsml
  h1 [Outside]
  $use template = 'example.jsml' {
    h2 [Inside]
  }
  // example.jsml
  [<!DOCTYPE html>]
  html {
    head {
      // ...
    }
    body {
      [text/js+node yield* content;]
    }
  }
  ```
  Gives the following templated HTML
  ```html
  <h1>Outside</h1>
  <!DOCTYPE html>
  <html>
    <head>
      <!-- ... -->
    </head>
    <body>
      <h2>Inside</h2>
    </body>
  </html>
  ```

## `$def(name: string)` 
  [Defines a custom templating function](https://github.com/J-Cake/jstempl/wiki/Custom-Templating-Functions)
