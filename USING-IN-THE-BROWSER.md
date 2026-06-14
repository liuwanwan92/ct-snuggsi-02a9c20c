# Using snuggsi ツ in a plain browser

A practical guide for **front‑end developers dropping snuggsi into an HTML page** — no
Node, no bundler, no build step.

This repo ships several plausible entry points and dozens of examples that **contradict each
other** on how to load the library. Following the README, the landing page, and the examples
each gives a different answer, and when something breaks it's hard to tell whether the problem
is your *environment / how the file is served* or your *code / syntax*. This document is the
single, behavior‑checked source of truth. Every claim here was verified against the build in
this repository (see the footer).

---

## TL;DR — the one reliable way

```html
<!-- 1. Declare the custom element in plain HTML -->
<hello-world>
  Hello {planet}
  <button onclick=greet>Greet</button>
</hello-world>

<!-- 2. Load snuggsi as a CLASSIC script (NOT type=module) -->
<script src=https://unpkg.com/snuggsi></script>

<!-- 3. Define it: Element `tag` ( class extends HTMLElement { … } ) -->
<script>

Element `hello-world`

(class extends HTMLElement {

  get planet ()                 // fills the {planet} token
    { return 'world 🌎' }

  greet (event)                 // referenced by onclick=greet above
    { alert (this.textContent) }
})

</script>
```

Two interchangeable ways to get the library — **both are classic `<script src>`**:

- **CDN:** `<script src=https://unpkg.com/snuggsi></script>` (resolves to `dist/snuggsi.min.es.js`).
- **Local file:** copy `dist/snuggsi.min.es.js` (or `dist/snuggsi.js`) into your project and
  `<script src=snuggsi.min.es.js></script>`.

Once the library script has run, the globals **`Element`** and **`Template`** are available to
every *later* classic `<script>` on the page. That is the entire contract.

> 👍 Rule of thumb: **load it classic, define with `` Element `tag` ``, never use `type=module`.**

---

## Why the repo looks inconsistent (read this once)

There are actually **two different things named `snuggsi`** in this repository, and most of the
confusion comes from mixing them up:

|              | Browser library                       | Node tooling / dev server                       |
|--------------|---------------------------------------|-------------------------------------------------|
| Files        | root `index.js`, `dist/snuggsi.*`     | root `index.es`                                 |
| Gives you    | globals `Element`, `Template`         | `{ test, read, fetch, Resource, Server }`       |
| For          | dropping into an HTML page            | building / serving the project from Node        |

And `package.json` deliberately points different consumers at different files:

| `package.json` field                         | Resolves to               | That is…             |
|----------------------------------------------|---------------------------|----------------------|
| `unpkg`                                       | `dist/snuggsi.min.es.js`  | **browser library** ✅ |
| `browser`                                     | `index.js`                | **browser library** ✅ |
| `main`, `exports["."].import` / `.require`    | `index.es`                | **Node tooling** ⚠️   |

**Consequence:** `import 'snuggsi'` / `require('snuggsi')` in a tool that honors `exports`/`main`
gives you the **Node tooling**, *not* `Element`/`Template`. For a browser page, don't rely on the
package name at all — load a concrete browser file (unpkg, or a `dist/*.js` file) as shown above.

---

## Entry‑point reference — what to load

| You load                                              | What it actually is                         | Verdict |
|-------------------------------------------------------|---------------------------------------------|---------|
| `https://unpkg.com/snuggsi` (bare)                    | classic bundle = `dist/snuggsi.min.es.js`   | ✅ **Recommended** |
| local `dist/snuggsi.js`                               | ES5 classic bundle                          | ✅ Works — most portable file extension |
| local `dist/snuggsi.min.es.js`                        | minified modern classic bundle              | ✅ Works |
| local `dist/snuggsi.es` / `dist/snuggsi.min.es`       | modern bundle, `.es` extension              | ⚠️ Works **only** if the host serves it with a JS‑executable MIME (see *.js vs .es* below) |
| root `index.js`                                       | the browser library, unbundled              | ✅ Works (same code as `dist/snuggsi.js`) |
| root `index.es` / `import 'snuggsi'`                  | **Node tooling**                            | ❌ Not a browser file |
| `<script src=/>` or `<script src=.>`                  | a request for `/`                           | ❌ Works **only** under snuggsi's own dev server |
| `<script type=module src=…>` (any build)              | module load                                 | ❌ Won't expose `Element` (see *Classic vs module*) |

> Every ✅ row must be loaded with a **classic** `<script src>` — no `type=module`.

---

## Decision rules (old vs new — and what still works)

### Classic vs. module — always classic
The browser builds are **classic scripts with no `export`s**. They declare `Element`/`Template`
at the top level so that *later classic scripts* can see them. Loaded as an ES module, each
script gets its own scope, so `<script type=module>` would **not** expose `Element`, and the
files export nothing to `import` either. The landing page links out to a wiki for "module
imports" (`index.html:379‑381`), but **there is no working module entry in this repo**. Don't use
`type=module` / `import` for the browser library.

### `.js` vs `.es` — prefer `.js` on hosts you don't control
The `dist/*.es` files are ECMAScript with a non‑standard `.es` extension. snuggsi's own dev
server sends them as `application/ecmascript` (`middleware/snuggsi.es:73‑77`), which a classic
`<script>` runs fine. A *generic* static host often sends `.es` as `text/plain` or
`application/octet-stream`; with `X-Content-Type-Options: nosniff` the browser then **refuses to
execute** it. So on any host you don't control, use the **`.js`** build (or unpkg, which already
serves the right file). (`.es` = `application/ecmascript`, `.js` = `application/javascript` —
`dist/README.md`.)

### `<script src=/>` is a dev‑server‑only trick
Many examples use `<script src=/></script>` (or `src=.`). snuggsi's dev server returns the
**library** for a request to `/` (when the `Accept` header isn't HTML) and for `/snuggsi`,
`/snuggsi.es`, `/snuggsi.js` (`middleware/snuggsi.es:41‑45`). A normal static server returns the
page or a directory listing for `/`, so the library never loads and you get
`Element is not defined`.

Note also that the bundled dev server (`bin/serve`, `bin/snuggsi`) is hardcoded to the original
author's macOS paths, so it won't start as‑is on other machines. **Don't depend on it** — use a
generic static server plus unpkg or a `dist/*.js` file. (`<script src=/browser-sync.es>` you'll
see in examples is just a live‑reload helper for that server; it's safe to drop.)

### `` Element `tag` `` vs. `customElements.define` — both real, different jobs
- **`` Element `hello-world` (class extends HTMLElement { … }) ``** is the snuggsi idiom. It
  calls `customElements.define` for you **and** wires snuggsi's features: `{token}` binding,
  `<template>` iteration, automatic `on*` event delegation, and the
  `initialize()` / `onconnect` / `onidle` lifecycle. Requires the library to be loaded.
- **`customElements.define('hello-world', class extends HTMLElement { … })`** is the raw platform
  API. It works **without** snuggsi, but you get *none* of those features. In this repo it
  appears **only** inside spec / conformance / test pages (`custom-element-registry/index.html`,
  `index.test.html`, and the side‑by‑side listings in `element/index.html` and
  `token-list/index.html`). Those are tests, not usage guides — if you copied one and your
  tokens/events didn't work, that's why.

Also valid: **`` Element('hello-world') ``** with parentheses is identical to the backtick form —
it is *not* deprecated. The backtick form is simply the documented style.

### unpkg protocol
Prefer `https://unpkg.com/snuggsi`. Protocol‑relative `//unpkg.com/snuggsi` works on an `https`
page. `http://unpkg.com/...` (as in `custom-element-registry/index.html:17`) is blocked as
**mixed content** on `https` pages — avoid it.

---

## Which existing examples to trust as references

- ✅ **Trust / copy:** `examples/add-subtract/` — classic `<script src=../../dist/snuggsi.js>`
  plus element logic in `index.es`. This is the clean "local file" pattern. (It even keeps a
  commented‑out unpkg alternative.)
- ⚠️ **Works only with a server (or a one‑line swap):** the many pages that use
  `<script src=/></script>`, e.g. `examples/hello-world/`, `examples/to-do/`,
  `examples/weather-viewer/`. To run them in a plain browser, replace `<script src=/></script>`
  with `<script src=https://unpkg.com/snuggsi></script>`.
- ❌ **Don't use as a reference:** `examples/options-scanner.html` historically loaded snuggsi via
  `type=module` against unpkg paths that don't exist (e.g. `…/snuggsi/snuggsi.es` — the real
  bundles live under `dist/`), so it could never work in a plain browser. (It was corrected to
  the canonical classic load alongside this guide.)
- 🧪 **Not usage guides at all:** anything matching `*/index.test.*`, plus
  `custom-element-registry/`, `element/`, `token-list/`, `event-target/index.test.html` — these
  are conformance tests.

---

## Reproduce success — and failure

The point of this section is to give you **a known‑good baseline** and the **two most common
failures**, so you can always tell *environment* from *code*.

### ✅ Success A — unpkg, zero tooling
1. Create `index.html`:
   ```html
   <hello-world>Hello {planet}</hello-world>
   <script src=https://unpkg.com/snuggsi></script>
   <script>
   Element `hello-world`
   (class extends HTMLElement { get planet () { return 'world 🌎' } })
   </script>
   ```
2. Double‑click it (it opens as `file://`). The unpkg `<script>` is an absolute URL, so it loads
   even from `file://`.
3. **Pass:** the page shows **“Hello world 🌎”** (the `{planet}` token was replaced) and the
   console is clean.

### ✅ Success B — local file + static server
1. Copy `dist/snuggsi.min.es.js` next to your page and load it classic:
   `<script src=snuggsi.min.es.js></script>`.
2. Serve the folder: `npx serve` (or `python -m http.server`).
3. **Pass:** same result. Use the `.js`‑suffixed file so MIME is never an issue.

### ❌ Failure A — environment / path (not your code)
Use `<script src=/></script>` and serve with a *generic* static server (or open via `file://`).
- **Symptom:** `Uncaught ReferenceError: Element is not defined`.
- **Meaning:** the library never loaded — `/` didn't return it. This is an **environment /
  serving** problem, *not* your class.
- **Fix:** load unpkg or a real `dist/*.js` path with a classic tag.

### ❌ Failure B — MIME / module (not your code)
Load the library with `<script type=module src=…/snuggsi.es>`, or load a `.es` file from a strict
static host.
- **Symptom:** a console message like *“Refused to execute script … because its MIME type
  (`application/ecmascript` / `text/plain`) is not executable”*, or no error at all but
  `Element is not defined`.
- **Meaning:** module scripts require a JavaScript MIME and don't expose snuggsi's globals; a
  `.es` file may be blocked by `nosniff`. This is **environment / MIME**.
- **Fix:** classic `<script>` + the `.js` build (or unpkg).

### Symptom → cause → fix
| Symptom | Likely cause | Fix |
|---|---|---|
| `Element is not defined` | Library not loaded — `<script src=/>` off the dev server, wrong path, or 404 | Classic `<script src=https://unpkg.com/snuggsi>` (or a real `dist/*.js` path) |
| `Refused to execute … MIME type … not executable` | `.es` or `type=module` on a strict host | Classic `<script>` + `.js` build / unpkg |
| Element shows the literal `{planet}`, no console error | Library loaded, but there's no matching `get planet ()`, the defining `<script>` didn't run, or you used `customElements.define` without snuggsi | Use `` Element `tag` (class…) `` and add a same‑named getter |
| Click handler never fires | Handler isn't a native `on*` name and isn't referenced in HTML | Name it like a native handler (`onclick`) **or** reference it (`onclick=greet`); accept `(event)` |

### Optional — prove the load contract in Node (no browser)
You can confirm a build defines the globals without opening a browser, using Node's `vm` with a
tiny DOM stub: evaluate `dist/snuggsi.min.es.js` as a classic script, then check that
`typeof Element === 'function'` and that `` Element('x-y')(class {}) `` triggers
`customElements.define('x-y', …)`. (That is exactly how the claims in this guide were verified,
for `dist/snuggsi.min.es.js`, `dist/snuggsi.js`, and `dist/snuggsi.es`.)

---

## Appendix: the `Template` global

The same classic load also gives you **`Template`** for `<template name=…>` binding (with an
object, an array of objects, or a scalar array as context):

```html
<template name=developer>
  <h1>{nickname}</h1>
</template>

<script src=https://unpkg.com/snuggsi></script>
<script>
const
  template = Template `developer`
, context  = { nickname: 'That Beast' }

template.bind (context)
</script>
```

See the **Template** section of the root [`README.md`](./README.md#template) for the object /
array / scalar variants — all of those snippets assume the same classic
`<script src=…/snuggsi>` load described here.

---

<sub>Verified against the build in this repository on 2026‑06‑14 (initial commit `58c8841`).
Browser builds checked: `dist/snuggsi.min.es.js`, `dist/snuggsi.js`, `dist/snuggsi.es` — each
loads as a classic script and exposes the `Element` and `Template` globals.</sub>
