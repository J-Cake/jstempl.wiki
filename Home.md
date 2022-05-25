JSTempl is a templating language inspired by the likes of Pug.js, Handlebars, JSON, PHP etc. It aims to provide a clean, repeatable syntax to HTML documents, allowing developers to quickly write HTML in a way that is easy to understand, succinct and most importantly, easy to parse.

JSTempl achieves this by introducing a custom HTML syntax based on Curly-Bracket languages such as JavaScript/TypeScript. 

Originally, JSTempl was a take on Jekyll, in an attempt to produce a clean static site generator with markdown and templating support, however, its power was realised through the idea that the templates could be served from an HTTP server, after being rendered on-request, to allow features such as embedded, server-side scripts to produce templates based on the backend, analogous to how PHP works. 

JSTempl now features an HTTP server which renders templates on request. While this is a very powerful method, it hasn't fully replaced the static site generation abilities, which always have and always will remain a feature of JSTempl. 