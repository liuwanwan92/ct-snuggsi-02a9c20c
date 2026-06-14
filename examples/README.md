# snuggsi ツ - Easy Web Components

## Running these examples in a plain browser

Many examples here load snuggsi with `<script src=/></script>` (and a
`<script src=/browser-sync.es></script>` live‑reload helper). Those resolve **only under
snuggsi's own dev server**, which serves the library at `/`. Opened in a plain browser — over
`file://` or a generic static server — `/` does not return the library, so the page fails with
`Uncaught ReferenceError: Element is not defined`.

To run an example in a plain browser, either:

- open one that already loads from a CDN or a real `dist/` path — e.g.
  [`add-subtract/`](./add-subtract/index.html) uses `<script src=../../dist/snuggsi.js>`; or
- replace `<script src=/></script>` with `<script src=https://unpkg.com/snuggsi></script>`.

See [**../USING-IN-THE-BROWSER.md**](../USING-IN-THE-BROWSER.md) for the full guide: which file to
load, classic vs. module, the `.es` MIME caveat, and how to tell an environment problem from a
code problem.

**Create RealWorld App**

https://github.com/koajs/koa/issues/979
https://github.com/gothinkster/realworld


## [Component Registry](http://snuggsi.herokuapp.com/examples)


## The Template

See [MDN &lt;template&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template)
for more details

  - `<template>`


## Custom Elements

  - `<to-do>`
  - `<nav-view>`
  - `<hello-world>`
  - `<add-subtract>`
  - `<data-list>`
  - `<list-filter>`
  - `<valid-form>`
  - `<x-flashy>`
  - `<drag-drop>`
  - `<ping-pong>`
  - `<whack-a-mole>`
  - `<audio-player>`
  - `<video-player>`
  - `<infinity-calendar>`


## Web Components
  - `<skype-clone>`
  - `<party-line>`
  - `<options-scanner>`

