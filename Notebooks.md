# The notebook and the worksheet

Status: **partly built**: both surfaces exist (`/notebook/`, `/worksheet/`) and the notebook keeps its cells in the browser; saving worksheets, files and links, and offline use are proposed.

## 1. Two surfaces

Both are columns of cells defined by name and scheduled by dependency, not by position (`TrackedSymbols -> All`).
A cell binds a name with `:=` (`a := 5`, `f(x) := x^2`); later cells use it, in either direction, and editing a
definition recomputes everything that reads it. Cells are reordered by dragging; references are by name only, and a
cell-number reference (`Out[n]`) draws a diagnostic. There is no sequential mode and no transcript element.
Everything evaluates client-side, in a scope of its own, so two notebooks on a page never see each other's bindings.

|                   | **notebook**                                | **worksheet**                                        |
| ----------------- | ------------------------------------------- | ---------------------------------------------------- |
| element           | `<notatio-notebook>` (`notatio-notebook.ts`) | `<notatio-worksheet>` (`notatio-worksheet.ts`)       |
| a cell is         | one expression and its answer               | one expression and its view                          |
| a number you bind | stays a number, edited in the cell          | gets a slider (a knob is a binding you can move)     |
| a free `x` or `z` | stays symbolic; ask `Plot` to draw it       | drawn on one shared screen                           |
| kept              | in the browser, as the reader left it       | not yet                                              |

The worksheet is the notebook with a screen. Controls and plots fall out of the cells, so there is no control or
plot syntax: `s := 2` is a slider because it is a number, and `PolyLog(s, z)` is a portrait because `z` is the only
thing left free. A complex binding gets a slider per part, and layers stack by dimension (points over curves over
planes) with an opaque field hiding what is beneath it. View settings are cells too, in a namespace of their own
(`$\mathsf{extent}$ := 1.2`); if a new field can be a cell, it is a cell.

Both elements are built on the unified cell (`notatio-cell`, an In/Out pair) inside a `dynamic-module-box`. A
`dynamic-module-box` without `TrackedSymbols` is a Wolfram-style transcript (`Out(n)`, `In(n)`), which is what the
CLI's REPL and `notatio-terminal` keep; neither the notebook nor the worksheet is one. User docs for both ship with
`packages/components` (`docs/notebook.md`, `docs/worksheet.md`).

## 2. What the notebook keeps

A notebook's record (`packages/components/src/notebook-record.ts`) holds its cells (stable id, source), each cell's
last answer, and the seed the reader started from. It is kept in IndexedDB, one record per notebook, keyed by the
page path and the notebook's `id` (else its place on the page). On open the notebook draws the reader's cells with
their last answers, which stand in until it works them out again. A `BroadcastChannel` tells the page's other tabs
when the record changes. **Reset** returns the notebook to its seed; when the author changes the seed, the reader's
edits are kept and Reset brings the new one. `Transient -> True` keeps nothing. **Export** saves the notebook as a
Jupyter notebook (`ipynb.ts` in `frontend`), which GitHub, Jupyter and VS Code show with its answers typeset.

How records relate to kernels and sessions is in [[Sessions as Data|Speculative-Sessions-as-Data]].

## 3. Proposed: saving worksheets

No accounts and no server: a document lives in the browser that made it and works with the network off.

- **A saved worksheet is its seed.** `seed` is already a JSON array whose entries are a source string or an object
  `{value, locked, bind, domain, integer}`; making it the file format gives one shape to test and parse, and a saved
  worksheet pastes into a page as a `seed`. Sources stay Epsil. What the seed cannot say yet: a cell's visibility,
  a projection override, the screen's height and fold.
- **Storage is IndexedDB behind a small interface** (`list`, `get`, `put`, `delete`), the page's concern and not the
  element's: the element takes a document and reports changes, so the same element sits in a guide (never saved), on
  `/worksheet/` (saved) and later somewhere synced. Not `localStorage` (synchronous, small, first cleared). Ask for
  `navigator.storage.persist()` on first save and say which promise the page got.
- **Autosave** after a short quiet period and on `pagehide`; no save button.
- **More than one tab.** Each write carries the revision it was based on; a stale write is refused and a
  `BroadcastChannel` tells the other tabs to reload. The tab being typed in wins; a true conflict keeps both, the
  second as a copy.
- **Out of the browser, serverless.** Export and import a file (`<title>.worksheet.json`), bound to a real file where
  the File System Access API exists; and a link that carries the document, compressed and base64url-encoded into the
  hash (`#s=`), which opening makes a local copy of. Routes keep the document id in the hash too (`#w=<id>`), so
  nothing about a document reaches a server and a static host needs no rewrite rules.
- **Offline** needs a small service worker scoped to the two routes, precaching the page and the chunks it loads.
- **Sync** is not planned, but cells have stable ids, which is what a CRDT keys on; a synced store would be a second
  implementation of the same interface.

## 4. Open

- **Titles.** Typed, or named for the first cell's binding.
- **One store per origin.** The site and each preview are different origins, so a preview never sees saved
  documents; import from a file or a `#s=` link is how to try one against a preview.
- **Whether the list of saved worksheets is a page or a drawer** on the worksheet itself.
