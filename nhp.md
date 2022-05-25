# The NodeJS Hypertext Preprocessor

JSTempl allows you to dynamically render templates through a (text block)[https://github.com/J-Cake/jstempl/wiki/Syntax#text-blocks] with its [MIME type](https://github.com/J-Cake/jstempl/wiki/MIME-types) set to `text/js+node`

Any content placed in such a block is passed to an [`AsyncGeneratorFunction`](https://thecodebarbarian.com/async-generator-functions-in-javascript.html), which allows you to emit text to the rendered template. Do note however, that the text is not escaped. Use the global `escape` function from within the NHP block to produce valid escaped HTML.

Text placed inside here is run with the same version of [NodeJS](https://nodejs.org) that is installed on your system / that the application was run with. This means, any features NodeJS supports are valid in NHP blocks. An example may be ES8 Module imports, or `static` blocks on `class`es, top-level `await` etc. Importantly, however, there is no TypeScript support. This can be achieved by writing your TypeScript files, bundling them and doing what ever else you need to do, and importing them in an NHP block ahead-of-time. Alternatively, you can wait for an upcoming `$nhp` templating function which runs a compiled file instead.

# Variables

Variables are inherited from a _global_ store. It can be read from / written to by any expression block, nhp block, attribute expression etc. and is shared across all templates. Note however, that each user request is run in a separate NodeJS context for isolation purposes. 

Accessing the result of a form response or JSON request is done through the `body` global. If NHP was started with the `--no-parse-body` flag set, this will always be a string containing the exact contents of the request body. If not, the body will be parsed in accordance to the [MIME type](https://github.com/J-Cake/jstempl/wiki/MIME-types). 

As standard, the following values are defined:
* `method`: The Request Method
* `path`: The Request Path
* `query`: A map of query strings and their respective value
* `headers`: A map of headers and their respective value
* `cookies`: A map of the cookies and their respective values
* `body`: The parsed body for supported MIME types **and `--no-parse-body` is not set**, otherwise plain text, or `null` if no body is provided

# Emitting Text

Text is emitted through `yield` statements. If it is not a string, the value is converted to a string through [NodeJS's `util.inspect` method](https://nodejs.org/api/util.html#utilinspectobject-options)

Note that `yield*` expressions are also valid. 