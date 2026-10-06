# Figures

> **Design, agreed 2026-10-06; not yet built.** The first concrete step of
> [[Speculative-Graphics-and-Space]] §3 for the plane: layers as graphics values projected into a
> shared coordinate frame, a screen showing them, and the controls bound to the expression rather
> than to a renderer.

A `Figure` is an overlay of layers in shared coordinate frames, with what a reader needs to work
with it: a caption whose words are controls, a legend whose swatches are controls, a selection
with a table of what is selected, and a source view. It replaces the bespoke toolbars of
`<notatio-lattice-plot>`, and in many places a `Story` around a plot.

```
<Figure Selection="Multiple" AspectRatio="Uniform">
  <LatticeTiles Ring="QuadraticIntegers(_d)">
    <Rule>IsPrime <Fill><Gradient Band="10">"dusk" Sqrt(Abs(Norm))</Gradient></Fill></Rule>
    <Rule>IsIrreducible && !IsPrime <Fill>Teal</Fill></Rule>
    <Rule>Inert <Outline>Gold</Outline></Rule>
    <Rule>Selected <Outline Width="2">White</Outline></Rule>
    <Rule>Associates(Selected) <Fill Opacity="0.3">White</Fill></Rule>
  </LatticeTiles>
  <LatticeLines Ring="QuadraticIntegers(_d)" Step="10"/>
  <Axes Unit="ω"/>
  <Caption>Primes of $\mathbb{Q}(\sqrt{d})$ {d | squarefree stepper random}, highlighting {highlight} of the selection.</Caption>
</Figure>
```

Written as notatio markup ([[Speculative-Vdom-Markup]]): elements are applications, children
positional arguments, PascalCase attributes options. A page needs no `ClientOnly`: the tags say
what runs where. The `Story` around a figure shows its source as markup, Epsil or StandardForm,
with copy; showing the source _as currently configured_ (the live parameter values written back
as the defaults) is a stretch goal.

## Frames and views

- Every layer is projected into a **coordinate frame**; layers in one frame share one live view
  — pan, zoom, and the y-scale "true scale" binds — so an overlay never drifts.
- A figure may hold several frames, independent of each other when they need to be (side by
  side, or an inset), each with its own view.
- The worksheet's screen was always meant to work this way. Today each of its panes pans and
  zooms on its own and only the first receives the pointer; that is a misreading to correct, by
  moving the screen onto the same frames.

## Layers

- A layer is a graphics value in a frame: `LatticeTiles` (faces of a lattice), `LatticeLines`
  (the edges of a coarser lattice: the grid), `Axes`, later any plot.
- Each layer draws to its own canvas; layers in a frame combine with `screen` (CSS
  `mix-blend-mode`).
- A layer publishes **per-vertex properties** (a lattice of quadratic integers: `IsPrime`,
  `IsIrreducible`, `IsUnit`, `IsZero`, `Inert`, `Splits`, `Ramified`, `Unknown`; the figure adds
  `Selected`, `Associates(Selected)`, `Divides(Selected)`, `Multiple(Selected)`). Its classifier
  answers them all at once, so a query costs a lookup.

## Queries and color

- A query is `predicate -> style`: the predicate a property, or `&&`, `||`, `!` of properties;
  arbitrary Epsil predicates (compiled) come later.
- Styles are two channels. **Fill** (a color, or a gradient of a value, with opacity): every
  matching fill **screen**-blends, which is commutative, so the order of queries never matters,
  and a vertex no query matches contributes nothing: unknown is the identity, transparent over
  the ground. **Outline** (color, width) is separate, so a second dimension (how p splits, the
  selection) needs no "color by" switch.
- Defaults are hand-picked per layer. Generated (Glasbey) colors are for unordered categories
  with no meaning of their own, such as the digits of a complex base.
- A gradient states its band: the value between its two ends, and what happens past it
  (`reflect`, `wrap`, `clamp`). The legend prints where the ends fall.

## Legend, caption, selection

- **Legend**, generated from the queries: a swatch opens color and opacity; a gradient bar
  opens the gradients; `↺` cycles reflect / wrap / clamp; a separate glyph reverses.
- **Caption**: prose with holes bound to the figure's parameters (`{d | …}`), replacing the
  toolbar: field stepper and random, what to highlight, grid, axes, scale. This is where the
  tangle controls grow: an inline cycler, choice menu, stepper and action.
- **Selection**: shift/⌘-click selects several; a table below the figure lists them (the
  collection table, its columns the layer's descriptions, a form cycler instead of a raw form),
  clears them, and lights a factor, ideal or associate's tiles on hover. Selecting an unknown
  vertex computes it in full.
- **Reset**: the figure resets its view; the story resets the configuration.

## Interaction, every plot

- Wheel zooms when the figure has focus; ⌘/Ctrl+wheel (and a trackpad pinch) zoom anywhere;
  otherwise the page scrolls. Plain-wheel zoom on an unfocused plot is gone, 2-D and 3-D alike.
- Zooming out never blocks: each frame computes within a budget, vertices not yet known draw
  as unknown, and the budget of points in view is explicit, with an offer of more.

## Sequence

1. `notatio-figure` (the glyph element) becomes `notatio-glyph` / `Glyph`, freeing the name.
2. `Figure` core: frames and a shared view, layers, `screen` blending, queries with fill and
   outline, legend as controls, caption holes, multi-select and the table, the wheel policy. The
   quadratic integers explorer moves onto it.
3. Complex bases moves onto it; story source forms and copy; the worksheet screen onto frames.
4. Separately, measured: compile a page's figures at first render rather than at build, with a
   skeleton while they compile, the result cached in the shared kernel; a release build
   precompiles.

## Open

- What to call notatio markup.
- Whether `Figure` subsumes `Story` for plots, or a story always wraps one.
- Where `Figure`, the layers and the query model live once [[Speculative-Graphics-and-Space]]
  §5's `graphics` package exists.
