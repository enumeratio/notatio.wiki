# Boxes

Status: **current**: `@enumeratio/boxes` and the renderers over it. What is not built is under "Next" and in [[Speculative-Box-Primitives]].

Boxes are the presentation tree between an expression and its rendering, and the one contract every environment draws. They are general layout, not only math layout: formulas are one client beside tables, diagrams, figures, controls and rich or interactive text, so boxes, the graphics primitives and the vdom ([[Vdom]]) work as a semantic markup for anyone ([[Names]]).

## Three things, not two

Wolfram keeps three kinds of thing apart, and so do we:

| layer      | what it is                                | analogue | ours                  |
| ---------- | ----------------------------------------- | -------- | --------------------- |
| string     | text in some language, one-dimensional    | source   | Epsil, LaTeX, MathML… |
| boxes      | the presentation tree: layout, no meaning | CST      | `Box`                 |
| expression | the meaning: heads applied to arguments   | AST      | MathJSON              |

An expression is the abstract tree: `Add(x, 1)` has no parentheses, no operator glyph, no notion of where it sits on a line. Boxes are the concrete one: Wolfram's front end parses `a+b` into `RowBox[{"a", "+", "b"}]`, tokens and all, and `MakeExpression` interprets that into `Plus[a, b]`. Output runs the other way: `MakeBoxes` decides the notation, and the renderer draws the boxes. Everything about _how it looks_ (precedence and parentheses, which glyph, what goes above what) is decided once, on the way into boxes, and never again.

The arrows between the layers are typed, and every function that crosses one says which it is:

| arrow               | Wolfram                   | here                                          |
| ------------------- | ------------------------- | --------------------------------------------- |
| expression → boxes  | `MakeBoxes`, `ToBoxes`    | `makeBoxes(json)`                             |
| boxes → string      | the front end, `ToString` | `toMathML`, `toLatex`, `toText`, `toMarkdown` |
| string → boxes      | the front-end parser      | `parseMathML`, `readMarkdown`                 |
| boxes → expression  | `MakeExpression`          | `makeExpression(boxes)`                       |
| expression → string | `ToString[e, InputForm]`  | InputForm / `serializeExpression`             |

`makeExpression` is the inverse of `makeBoxes`: an `InterpretationBox` reads as exactly its expression, everything else by structure, a row's tokens by operator precedence. What it cannot read (a figure, a control, a layout, boxes the grammar does not cover) throws `MakeExpressionError`; it never guesses.

The `*Form` heads (`TraditionalForm`, `StandardForm`) pick _which_ `MakeBoxes` rules apply; they never change the expression. `DisplayForm(boxes)` says "these are boxes, draw them" instead of showing them as an expression.

## What a box is

A medium-independent layout tree, closer to TeX's box model than to HTML or MathML, though it realizes into both. The math boxes map one-to-one onto MathML Core, which every current engine renders natively; the layout and text boxes map onto a small HTML/CSS subset. The same tree realizes as LaTeX (for MathLive, KaTeX, print), as Markdown (below) and as text (a terminal, a pipe).

| box                  | MathML                   | LaTeX                   | text          |
| -------------------- | ------------------------ | ----------------------- | ------------- |
| a string             | `mi` / `mn` / `mo`       | the token               | the token     |
| `TextBox`            | `mtext` (`ms` if quoted) | `\text{…}`              | the text      |
| `RowBox`             | `mrow`                   | juxtaposed              | juxtaposed    |
| `SuperscriptBox`     | `msup`                   | `^{…}`                  | `^`           |
| `SubscriptBox`       | `msub`                   | `_{…}`                  | `_`           |
| `SubsuperscriptBox`  | `msubsup`                | `_{…}^{…}`              | `_ ^`         |
| `OverscriptBox`      | `mover`                  | `\overset`, `\overline` | `^`, overline |
| `UnderscriptBox`     | `munder`                 | `\underset`, limits     | `_`           |
| `UnderoverscriptBox` | `munderover`             | limits                  | `_ ^`         |
| `FractionBox`        | `mfrac`                  | `\frac`, `\genfrac`     | `a/b`         |
| `SqrtBox`            | `msqrt`                  | `\sqrt`                 | `√`           |
| `RadicalBox`         | `mroot`                  | `\sqrt[n]`              | `^(1/n)`      |
| `GridBox`            | `mtable`                 | `matrix`, `cases`       | nested lists  |
| `StyleBox`           | `mstyle`                 | `\textcolor`, `\bm`     | the text      |
| `FrameBox`           | `mrow` with a CSS border | `\boxed`                | the text      |
| `InterpretationBox`  | `semantics` + annotation | the display             | the display   |
| `TagBox`             | `semantics` + annotation | the display             | the display   |
| `ErrorBox`           | `merror`                 | red                     | the text      |

The names are Wolfram's. Where the shape is Wolfram's too it is kept (`RowBox` takes a list, `GridBox` a list of rows, options are trailing rules such as `FractionLine -> False`), so `ToBoxes[e, TraditionalForm]` from a Wolfram kernel can be compared with ours directly. Wolfram's own output wraps TraditionalForm in `FormBox` and leans on `TemplateBox`; we produce the expanded boxes.

### The box set

Beyond the math boxes above, each group below is a head family with a record in `packages/boxes/reference/<Head>/`:

| group    | boxes                                                                                         | what they are                                                        |
| -------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| layout   | `PanelBox`, `PaneBox`, `TooltipBox`, `PaneSelectorBox`, `TableViewBox`                        | a box on a background; at a size; with a hover; one of several; a scrolling table over a row source |
| graphics | `GraphicsBox`, `GraphicsComplexBox`, `DiskBox`, `LineBox`, `PointBox`, `ArrowBox`, `RectangleBox`, `PolygonBox`, `PolyhedronBox`, `InsetBox`, `RasterBox` | a display list in a frame's coordinates |
| space    | `Graphics3DBox`, `GraphicsComplex3DBox`, `Polygon3DBox`, `Line3DBox`, `Point3DBox`, `CuboidBox` | the same contract in three dimensions                                |
| dynamic  | `DynamicBox`, `DynamicModuleBox`                                                              | an expression re-evaluated when what it reads moves; a scope that owns the variables its controls bind |
| controls | `SliderBox`, `Slider2DBox`, `CheckboxBox`, `PopupMenuBox`, `InputFieldBox`, `SetterBox`, `TogglerBox`, `AnimatorBox`, `LocatorBox`, `IntervalSliderBox`, `ListPickerBox`, `ColorSetterBox`, `RadioButtonBox`, `KnobBox`, `StepperBox` | one binding, `Dynamic(x)`, a domain and options |
| prose    | `TextCell`, `TextData`, `ButtonBox`                                                           | a block, its inline runs, a link or action                           |
| holes    | `TemplateSlot`, `TemplateExpression`, `FormBox`                                               | a place the environment fills; TeX held as written                   |

Every box is plain data; the environment draws it. A control box holds its binding as an expression, not a box, so it reads back as a value. The bars (`SetterBar`, `TogglerBar`, `RadioButtonBar`) are a row of single-entry control boxes sharing one binding, as Wolfram writes them. Each control kind carries an intent (continuous, choice, toggle), so a host without widgets draws its own.

### Leaves

A leaf is a string: a token. Its class (identifier, number, operator) is read off the string by one lexer (`tokenClass`), the way Wolfram's front end and MathML's operator dictionary do it: digits are a number, a letter (or `∞`, `∅`, `°`) starts an identifier, anything else is an operator. Serializers and the MathML reader use the same lexer, so a leaf survives the round trip.

Literal text is not a quoted string. Wolfram writes it as a string whose content starts with a quote, the ambiguity every reader of boxes trips on. Here it is `TextBox("otherwise")`, and a string _value_ shown with its quotes is `TextBox("hello", ShowStringCharacters -> True)`.

### The link back to meaning

`InterpretationBox(boxes, expr)` shows `boxes` and means `expr`: whatever the notation, reading it back gives exactly `expr`. `TagBox(boxes, tag)` is the lighter hint ("read these boxes as a `Piecewise`"), and it is how a layout formatter stays readable back: `Column`, `Grid` and `Labeled` lower to a tagged `GridBox`. Both are `<semantics>` in MathML, the annotation carrying the MathJSON or the tag.

This is also where the box tree meets the vdom ([[Vdom]]). The vdom is the _expression's_ tree: one element per head. Boxes are what an element draws inside itself, and the two meet at `InterpretationBox`, so a hover on a rendered piece can find the expression it stands for.

A box tree is also what a structural editor edits: MathLive's atoms are one, and Mathematica's input cells are boxes. A contentEditable math editor over boxes, parsing to an expression on the way out, is where the `string → boxes → expression` arrows lead.

## Lowering: heads to boxes

A head that renders lowers, by a `makeBoxes` rule, to boxes. The layout formatters are not boxes but rules to them, as in Wolfram: `Row` to `RowBox`; `Column`, `Grid` and `Labeled` to a tagged `GridBox`; `Panel` to `PanelBox`; `Framed` to `FrameBox`; `Pane` to `PaneBox`; `Tooltip` to `TooltipBox`; `Style` to `StyleBox`. `Slider`, `Checkbox`, `Dynamic` and the other controls lower to their boxes; `Manipulate` is an element that composes them (see "Next").

A head's notation is data in its package: a template is boxes, in JSON or written in Epsil, with a `TemplateSlot` for each parameter, plus the LaTeX triggers that read it. The machinery that applies it, and the printing and reading it drives, is here.

Rules are pure functions of the expression, so a parameter bound by a control is evaluated before lowering, and a host that renders nothing but boxes draws every head that has a rule. A value's default picture is a rendering rule too: a permutation lowers to `Show(StrandDiagram(…))`, then to a `GraphicsBox`.

## Environments

Each environment draws boxes and nothing else. Resolution for a box is its own renderer; failing that, a reduction to simpler boxes (`RadicalBox` to a prefixed `SqrtBox`, `GridBox` to rows, `PaneSelectorBox` to the selected pane); failing that, `toText` as a label. Boxes always draw. Where a host lacks a capability a box needs (no GPU, no BigInt) it reduces or declines that box, never answers wrong. See [[Rendering Environments|Rendering-Environments]].

### The web

Every box primitive is its own tag, the box head in kebab case: `RowBox` is `row-box`, `TableViewBox` is `table-view-box`, `Graphics3DBox` is `graphics-3d-box` (a break before each capital and each run of digits). `packages/frontend/src/box-tags.ts` is the one map. The suffix meets the custom-element hyphen rule without a brand, so web markup is the box tree itself. Every box tag is registered: an interactive box, or one that owns a lifecycle (a `DynamicBox`, a canvas, a size observer) or a role a parent cannot give it, with its behavior; the rest with an empty class, so `:defined` holds and a collision with another library is logged at definition. `notatio-` stays for the notebook and app shell, which are not boxes (`notatio-notebook`, `notatio-cell`, `notatio-in`, `notatio-out`, `notatio-worksheet`, `notatio-manipulate`, `notatio-terminal`, `notatio-code`).

Plain layout boxes (`RowBox`, a layout `GridBox`, `PanelBox`, `FrameBox`, `StyleBox`) are drawn by their parent as DOM with flex and grid, with no behavior of their own, so the page keeps selection, find-in-page and right-to-left for free. `TagBox` and `InterpretationBox` are data on the node they wrap.

A **math run** is a leaf: a maximal subtree of math boxes inside a `FormBox(…, TraditionalForm)` is one typeset leaf, drawn whole by the environment's typesetter (KaTeX for static output, MathLive where it is edited). Our renderer lays out everything around it, so a `GridBox` of formulas is a CSS grid of leaves, not one LaTeX `array`, and a table of results scrolls, wraps and selects like a table.

### The terminal and the rest

`layout(box, style, metrics)` is pure and has no DOM: it turns boxes into a display list of positioned text runs, rules and rectangles, plus slots reserved for a leaf the environment draws itself. `Metrics` says how big things are, so the same walk lays out pixels or, with `cell` metrics, a terminal's character cells, where it also writes a small math (stacked fractions, raised scripts). It covers rows, grids (spans, alignment, rules), panels, frames and panes. `toText` stays the one-line serializer for pipes. A static page is `toHtml` and SVG from the same boxes.

## Graphics

A layer is not a box; it lowers to one. A layer (`StrandDiagram`, `CellDiagram`, `TreeDiagram`, `PathDiagram`, `PolytopeFaces`, `LatticeTiles`) is an expression `Show` holds. Lowering asks the layer's frame contract (`place`, `mark`, `links`, `linkMark`, `addresses`, `label`, `view`; see [[Figures]]) for a display list and wraps it in a `GraphicsBox`, as Wolfram's `Show` returns a `Graphics`:

- **Bounded layers** (every figure frame) lower to a finite list: each mark a primitive tagged with its address, each link a primitive tagged with its members. The list is plain data, so SVG, a terminal and the canvas all draw it with no layer code.
- **Unbounded layers** (a lattice, classified outward within a budget) lower to a `GraphicsBox` that holds a producer, the way an adaptive `Plot` resamples on zoom. A static environment pins the view first, which makes a finite list, so a print or a pipe gets the same picture.
- **Rules stay data.** `ColorRules`, `ColorMixing` and `BoundaryStyle` ride as options and resolve per mark in every drawer; a selection change restyles without lowering again.
- **Hit-testing is the drawer's**, against tagged marks; a hit sets the `Selection` binding, as any control's change does.

The 2-D plots, charts, vector fields and graph plots lower the same way. `RasterBox` holds a pixel grid in the frame's coordinates, or names a `Producer` that fills one: contour and density plots draw a raster under their lines, and `ComplexPlot` is a raster whose producer is a GPU shader on the web and a CPU evaluation elsewhere. `Graphics3DBox` and its marks are the contract in space: `Plot3D`, `ListPlot3D` and `BarChart3D` lower to it, and a camera frame is the same box with `ViewPoint` and its kin. `InsetBox` places a box (a formula, a table, a caption) inside graphics. The SVG drawer over the display list serves print, SSR and export, and `@enumeratio/raster` rasterizes that SVG.

## Controls and dynamic boxes

`Row([Slider(k, (0, 5)), Dynamic(k^2)])` is boxes end to end: a `SliderBox` binding `k`, and a `DynamicBox` holding `k^2`, which the environment re-evaluates when `k` moves. A `DynamicModuleBox` owns the scope its controls bind in. The control family shares one contract (`controls.ts`): a binding, a domain, options, and an intent a host without widgets reads. In a pipe a control is pinned to its value; on a page it is driven; in a terminal a strip of keys drives it.

## Tables over a row source

`CollectionTable` (and any `TableView`) lowers to a `TableViewBox` whose rows come from a **row source** held as an expression, `RowSource(…)`. The box is read-only, Wolfram's `TableViewBox` without its spreadsheet editing. It is not a `GridBox` in a `PaneBox`: it takes arrow keys, owns its lifecycle and size, and its rows are not operands.

```ts
interface RowSource {
  count(): RowCount; // exact, a lower bound (a scan in progress), or infinite; never walks the collection
  rows(range, columns, signal): Promise<RowBatch>; // rows by range, one Box per visible column
  readonly random: boolean; // At exists, so any index costs what At costs
  readonly columns: readonly ColumnSpec[];
}
```

- **Indices are `bigint`**, 1-based like `At`, so a collection with more rows than 2^53 still jumps to its last row. A row's key is its source index.
- **Order.** A source is built only over an indexed collection or one with a first-class order; an unordered carrier with no order declines. Without `At`, the source walks the iterator and keeps a prefix cache, and says how far it has walked.
- **Rows are boxes.** The kernel lowers each cell by `makeBoxes`, so a cell is its value picture or its InputForm, as anywhere else. Columns are a range too, so a wide table asks only for the columns in view.
- **Sort and filter are expressions over the source** (`SortBy`, `Filter`), so each says honestly what it costs. A filter makes the count a lower bound until the scan covers the source, in budgeted slices that return a marker row rather than hang. A sort of a large source keeps a top-k over a budgeted scan and is labeled until complete; an infinite source declines to sort.
- **Unknown and infinite counts.** The scroll thumb means "where in what has been seen" and the status says `of ≥ 4,096` or `of ∞`; a jump takes an exact index, directly with `random`, otherwise by a walk with a cap.

The web draws it as one element that windows rows over placeholders: a window of the viewport plus an overscan, requests capped per call and aborted when the scroll moves, pages evicted far from the view, the row-height estimate corrected by measuring, scroll height clamped past the browser's cap with `scrollTop` mapped linearly to an index. It is a fixed-height viewport, so the page around it never reflows as rows load. It is a `grid` for assistive tech: `aria-rowcount` is `-1` when the count is not exact, each row carries `aria-rowindex`, there is one tab stop, and the active cell is state, not a node, so a focused row scrolled away stays pinned. The terminal draws it as a pager (`j`/`k`, page, jump, filter). A static environment reduces it: `pinnedPage` pins the first page and one `Skeleton` row (`… 719,980 more`, `… at least 4,096 more`, or `…`), a plain `GridBox` that `toText` and `toMarkdown` draw like any other.

## Prose, and Markdown

Boxes are not only for formulas. Wolfram's documents are boxes all the way up: a paragraph is a cell of `TextData`, the runs in it are strings and `StyleBox`es, a link is a `ButtonBox`, and a formula inside a sentence is another box in the run. Prose has primitives of its own: a block (`TextCell`, with a style: `"Text"`, `"Section"`, `"Item"`, `"Code"`), inline runs (`TextData`), emphasis and code as `StyleBox` options, links and actions as `ButtonBox`. The block is `TextCell` so `Cell` stays the notebook's.

A piece of prose is **markdown, read into a box tree** and rendered from that tree (`readMarkdown`, `packages/boxes/src/render/markdown.ts`). It is one pass with no parser behind it, over the subset records and guides use: paragraphs, ATX headings, lists, block quotes, fenced code, `$$` display blocks, emphasis, strong, code spans, links. Nothing outside the subset is accepted; the subset grows by adding a primitive, never by passing markup through.

- **`$…$` / `$$…$$` is TeX, held.** The island is `FormBox(tex, "TeXForm")`: never parsed, never evaluated, so `$2+2$` stays 2 + 2 and costs only KaTeX. It is not TraditionalForm: what our notation would print for the same expression can differ.
- **`${…}` is a hole**, as in Observable: found by scanning, in running text and inside TeX alike. `${k}` is a `TemplateSlot`, anything else a `TemplateExpression` holding its Epsil. The environment fills holes (a value, a knob, a readout); a page with none renders them as written. `${}` is TeX's empty group, never a hole.
- **`<Head …>` is an expression, evaluated.** A tag reads through the vdom reader ([[Vdom]]) into MathJSON, and `ToBoxes` of the result decides what it becomes: formula boxes typeset inline in the run; other boxes (a table, a plot, `Manipulate`) are inlined as themselves and each renderer draws them; a free variable with a type or range becomes a tangle control, its readouts `DynamicBox`es.

The default form in prose is StandardForm; TraditionalForm appears only where math notation is asked for, since most prose is not pure math.

One function renders it per environment: for a static build, boxes to HTML (`toHtml`, with the TeX typesetter passed in so `boxes` carries no dependency: KaTeX's `renderToString` for formulas, plain HTML for prose, a placeholder the client hydrates for anything live); at runtime the same function in the browser, a live hole re-rendering from its `DynamicBox`; for text (outlines, slugs, search, `<title>`, copy) boxes to Unicode text (`2⁵³`, `₂F₁(a,b;c;z)`), with InputForm where no glyph exists. A prose-mode `Manipulate` is this at paragraph scale: its prose, formulas and controls are one box tree, drawn by whichever renderer the environment has (a pipe pins the controls, a page drives them).

**Markdown is also a target.** `toMarkdown(boxes)` writes CommonMark with `$…$` islands inline and `$$…$$` on their own lines, which GitHub, VitePress and Observable all read.

## Representation

In TypeScript a box is plain JSON in Wolfram's FullForm shape: `string | [head, ...]`, lists as arrays, options as a trailing object:

```ts
["RowBox", [["SuperscriptBox", "x", "2"], "+", ["FractionBox", ["SqrtBox", "y"], "3"]]];
["FractionBox", "n", "k", { FractionLine: false }];
```

That is not MathJSON (in MathJSON an array is an application and a bare string a symbol), so `toMathJson` / `fromMathJson` convert at the boundary: strings become `{str}`, lists `List`, options `Rule`s. `InterpretationBox`'s second argument is an expression already and crosses unchanged.

## Where it sits

`@enumeratio/boxes` depends on compute-engine's types and nothing else at runtime: no engine, no DOM, so it serves Node and the browser alike. The base entry holds the box tree, `makeBoxes`, the notation registry and `declareBoxes`, which every symbol package's notation builds on; the serializers and readers are at `@enumeratio/boxes/render`. `formats` builds its MathMLForm and AsciiMath on it. The web renderers are in `components` and `frontend`.

## In the engine

`declareBoxes(ce)` declares the box heads and a structural type, `boxes = string | expression<RowBox> | …`, so signatures say what they take and give: `RowBox` is `(list<boxes>) -> boxes`, and `RowBox([x + 1])` is an `incompatible-type` error, not a row. The box heads are inert; `InterpretationBox` holds its expression.

| head          | signature               |                                                 |
| ------------- | ----------------------- | ----------------------------------------------- |
| `ToBoxes`     | `(any) -> boxes`        | evaluates, then `makeBoxes`                     |
| `MakeBoxes`   | `(any) -> boxes`        | holds: the notation of what was written         |
| `DisplayForm` | `(boxes) -> expression` | stays; typesets as its boxes                    |
| `RawBoxes`    | `(boxes) -> expression` | stays; `makeBoxes` uses its boxes for that part |

Our `ToBoxes` gives the traditional notation. Wolfram's defaults to StandardForm, whose boxes are its input syntax laid out; ours would be Epsil's tokens in `RowBox`es.

## Next

1. **Hooks and hints** for an environment's own treatment of a box (namespaced option hints, registry rows keyed by a capability predicate, code hooks): [[Speculative-Box-Primitives]].
2. **`Manipulate` on `DynamicModuleBox`**, and glyphs as boxes instead of SVG strings: [[Speculative-Box-Primitives]].
3. **`TemplateBox`, `ItemBox` and `AdjustmentBox`**: a named notation with its display function, per-cell span and alignment, fine spacing. Wolfram's own output leans on `TemplateBox`, which keeps `ToBoxes` from comparing directly with ours.
4. **Two-dimensional text** as a serializer, so a pipe gets what the terminal's `layout` draws.
