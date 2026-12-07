# Notes viewer

The built viewers for [Notes](https://github.com/versaion) — a system in which an LLM
authors rich, interactive pages, and these programs render them in the browser.

This repository holds **only built artifacts**. They are generated, and pull requests against them
will not be read. Pages are never built into them: a viewer fetches a page's source over HTTP from
wherever that page is served and compiles it in the tab.

    <script type="module" src="https://versaion.github.io/notes-viewer/notes.js"></script>

`notes.js` is the boot. It reads the `engine` a page says it was written with and starts the viewer for
that version's first number: `v1/` draws every 1.x.x page, `v2/` every 2.x.x page, and so on. Each is the
newest release of its major, replaced in place and revalidated rather than cached forever. Once a newer
major exists the older one is frozen: it changes only to be made safe or to keep it drawing, and never
gains a feature. Every major stays here for good.

`viewers.json` says which majors are here and which is the newest, and each `vN/version.json` says exactly
which version that viewer is. A site made before the boot names `v1/notes.js` directly, which still works
and still draws 1.x.x pages.
