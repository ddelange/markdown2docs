# markdown2docs

Convert markdown to .docx, .html or .pdf, or copy it formatted into Word, Google Docs, Gmail or Teams: https://delange.dev/markdown2docs
A single newline inside a paragraph becomes a line break, like in GitHub comments, unless you turn off "Preserve newlines".

A single static `index.html` that runs fully in the browser, using [marked](https://github.com/markedjs/marked), [docx](https://github.com/dolanmiu/docx), [DOMPurify](https://github.com/cure53/DOMPurify) and [highlight.js](https://github.com/highlightjs/highlight.js) (browser build from `@highlightjs/cdn-assets`).
A Content Security Policy blocks every request to another host.
Share links carry the markdown `deflate-raw` compressed in the URL fragment, which browsers never send to a server.
`vendor/` holds the unmodified browser builds from the npm packages: upgrade a library by replacing its file.
docx ships no minified build, so its `dist/index.iife.js` goes through `npx esbuild@0.24.2 --minify` and gets a license header.
Rebuilt from the [markdown2word.com](https://web.archive.org/web/20260410025511/https://www.markdown2word.com/) UX.

Run locally with `python3 -m http.server` and open http://localhost:8000.
