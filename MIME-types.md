Below is a list of MIME types and a general description of how they're used throughout JSTempl

* `text/plain` - Represents plain text. Does not get altered
* `text/html` - Is emitted as escaped HTML text
* `text/md`, `text/markdown`, `text/html+md` (recommended) - Is treated as markdown text, is compiled to HTML before emitting.
* `text/js` - Some contexts treat the text as `text/plain`, others evaluate it in an isolated sandbox
* `text/js+node` - Content is rendered through the [Node Hypertext Preprocessor](https://github.com/J-Cake/jstempl/wiki/nhp#the-nodejs-hypertext-preprocessor)
* `text/json` - Text is treated as JSON and is parsed before being used
* `application/x-www-form-urlencoded` - Standard form parsing is performed to convert the data to an object for further processing
* `multipart-form-data` - Text is collected into multiple parts and parsed as a form