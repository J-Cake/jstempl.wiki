Below is an exhaustive list of command line flags and their function.

* `--port <number>`/`-p <number>` - Sets the port the server should listen on. Defaults to 80 (will likely require elevated privileges to run)
* `--tls <key> <cert>` - Allows setting `key`/`cert` pairs to run the server in HTTPS mode
* `--error <code> <file>` - Sets the default error handling behaviour. 
  - Optional - If specified, will use these instead of simple text strings. 
  - Can be Markdown files, in which case the template set according to the `--markdown` option will be used.
  - Can be used multiple times
* `--root <dir> [as <alias>]`/`-I <dir> [as <alias>]` - Add directory to serve files from. 
  - Can be called multiple times for multiple roots.
  - When using aliases, causes contents in the directory to be served from a path of `alias` in the URL. See [Include Aliases](https://github.com/J-Cake/jstempl/wiki/CLI#include-aliases)
* `--no-parse-body` - On incoming bodies, such as form responses or `POST` requests, the body will always be left as plain text, for custom parsing to be done
* `--markdown <template>` - Specifies templates to use to render markdown files. If omitted, markdown files are served without compilation. 

## Include Aliases

When specifying roots (including with aliases), it is assumed that all direct and subchildren are to be served. If this is not the behaviour you need, you may need to reorganise the filesystem. 

For clarity, assume _path_ to refer to the value in the URL and _dir_ to refer to files **and** directories on the filesystem.

By default all roots are served from the `/` path. **Aliases change where roots are served from**. 

So for example 
```bash
$ pnpm exec nhp --root public as /assets
```
will expose contents in the `public` dir as existing under the `assets` path. 
In the above example, `file://.../public/master.css` exists, where its respective path would be `http://.../assets/master.css`

for added clarity:
```bash
$ pnpm exec nhp --root public as /static/assets
$ curl localhost/static/assets/master.css
```