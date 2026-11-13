# Design: box primitives

> **Speculative.** Partly adopted: the box set, the web tags, graphics and 3-D boxes, controls, layout, and the terminal and static drawers are built and stated in [[Boxes]]. What remains here is a proposal.

[[Boxes]] is the page that states the adopted design. Open:

## Manipulate on `DynamicModuleBox`

`Manipulate` is still an element (`notatio-manipulate`). It decomposes cleanly into a `DynamicModuleBox` of a `GridBox`: control boxes over a `PaneBox` body. The playback menu is the part that does not yet: it needs to be an `AnimatorBox` first. Once it is, the element retires into the box.

## Glyphs as boxes

The carrier glyphs (`glyphs.ts`) still build SVG strings for their synchronous callers: table cells, pickers, prerendered pages, the CLI and terminal. `Show` frames already lower several glyph kinds to `GraphicsBox`. Retiring the string builders waits until those callers can take a box.

## Boxes not yet built

- `TemplateBox`: arguments and a named display function (notation as data is built another way, a template per head).
- `ItemBox` and `AdjustmentBox`: per-cell span, alignment and background; fine spacing nudges.

## Hooks and hints

Resolution for one box, as settled in [[Speculative-Native-Rendering]] §4 and §6, cheapest first:

1. **An option hint on the box.** Namespaced, ignorable keys in the option bag: `{"tui.Width": 40, "native.Hint": "list", "web.Element": "complex-plot"}`. Unknown keys are ignored, as Wolfram ignores unknown options.
2. **A registry row** keyed by (head, capability predicate), in the library's data beside its notation: `{head: "CollectionTable", when: "touch && layout == 'compact'", lower: <boxes markup>}`. The predicate is over the `Environment` record, whose `name` is one field, so a row can say `name == 'tui'` where a dependency forces it and `touch` where capability is enough. A row's body is boxes or vdom markup, no environment code.
3. **A code hook** where data cannot say it: the library's `package.json` lists `enumeratio.environments`, each an entry (`./web`, `./tui`, `./native`) whose default export is `(ctx) => HeadRenderer`, imported at mount. This is how a GPU producer, MathLive's editor and xterm would stay. A hook imports the primitive library's types only.
4. The environment's own renderer, then a reduction, then `toText(box)`: built ([[Boxes]]).

## Rendering rules as data

A value's default picture is data: the rows of `VALUE_FRAMES` and `VISUAL_SYMBOLS` become `makeBoxes` rules, so the terminal and a native host inherit them, and `renderingOf` shrinks to the web renderer's output.

## Native layout

A native environment gets `layout` with CoreText or `Paint` metrics, absolutely placed views, Skia or native paths for graphics, and SwiftMath or AndroidMath as the math leaf. See [[Speculative-Native-Rendering]]. Static output as `layout` to SVG, with KaTeX's or MathJax's SVG for math runs, is the same idea for print.

## Math runs inside KaTeX

A math run's `InterpretationBox` reaches the DOM through KaTeX's `\htmlData`, to verify for MathLive's static renderer. MathML Core keeps the box tree in the DOM and renders in every current engine; it is a measured swap, not a decision.

## Per-environment libraries

`layout` and the interface boxes live in `boxes` (base, pure) until a second environment library forces a split into separate packages (web, terminal, native).

The design as first written, with the section numbers that source comments cite, is [[Box Primitives Design|Archive-Box-Primitives-Design]].
