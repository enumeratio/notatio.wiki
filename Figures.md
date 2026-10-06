# Figures

> **Design, agreed 2026-10-06; partly built.** The first concrete step of
> [[Speculative-Graphics-and-Space]] §3 for the plane: layers as graphics values projected into a
> shared coordinate frame, shown together, with controls bound to the expression rather than to a
> renderer. The vocabulary is Wolfram's wherever Wolfram has the idea; the extensions are marked.

An overlay is Wolfram's `Show`: graphics combined in one coordinate system. What a reader works
with around it is Wolfram's too: a caption is `Labeled`, a legend `Legended`, the parameters the
caption's controls move are a `DynamicModule`'s. There is no `Figure` head of its own.

```
DynamicModule({d = -5, highlight = Associates},
  Labeled(
    Show(
      LatticeTiles(QuadraticIntegers(d),
        ColorRules -> {
          IsPrime -> ColorData("dusk", Sqrt(Abs(Norm)), Band -> 10),
          IsIrreducible && !IsPrime -> Teal,
          IsUnit -> White,
          highlight(Selected) -> Opacity(0.35, White)
        },
        ColorMixing -> "Screen",
        BoundaryStyle -> {IsZero -> White, Unknown -> Gray, Selected -> Directive(White, Thickness(2.5))}),
      GridLines -> 10, Axes -> True, AspectRatio -> Automatic, Selection -> s),
    "Primes of $\mathbb{Q}(\sqrt{d})$, d = {d | stepper}, lighting the {highlight} of the selection",
    Bottom))
CollectionTable(s)
```

Written as notatio markup ([[Speculative-Vdom-Markup]]) the same expression is elements, children
as positional arguments and PascalCase attributes as options. A page needs no `ClientOnly`: the
tags say what runs where.

## Options and heads

- An argument `Name -> v` is an option exactly when `Name` is a declared option of the head it
  sits in; anything else is positional. `IsPrime -> Teal` inside `ColorRules` is a rule, never an
  option, because `IsPrime` is not one.
- The markup reader decides the same way, so a child element naming a declared option is that
  option: `<PlotLabel>…</PlotLabel>` inside `<Show>`. Anything Epsil can say, markup can.
- So every graphics head declares its options in its record.

## Frames and views

- Every layer is projected into a **coordinate frame**; layers in one frame share one live view —
  pan, zoom, and `AspectRatio -> Automatic` (true scale) — so an overlay never drifts.
- A frame has its own coordinates, as `GeoGraphics` has `GeoProjection`: a lattice frame's are the
  lattice's, so `GridLines` and `Ticks` given in them come out rhombic for a hexagonal ring with no
  skew option. `GeometricTransformation` moves one layer.
- A figure may hold several frames, independent when they need to be (`GraphicsRow`, `Inset`).
- Coordinates need not be geometric. Polytope k-faces, lattice indices and the strands of a
  permutation or partition diagram (a slot and an in/out sign) are all addresses in a frame.
- The worksheet's screen was always meant to work this way; today each pane pans and zooms on its
  own. That is a misreading to correct by moving the screen onto frames.

## Color

- A layer colors its elements by **`ColorRules`**, as `ArrayPlot` does: `test -> color`. A test is
  a pattern on the element's value, as in Wolfram (`_?PrimeQ`), or (extension) a property the
  layer publishes, or `&&`, `||`, `!` of them. Elements no rule matches fall to `ColorFunction`,
  then to the background: unknown is the identity.
- **`ColorMixing`** (extension) says how matching rules combine. `Automatic` is Wolfram's: the
  first match wins. `"Over"` paints every match in order with its opacity; `"Screen"`, `"Add"` and
  `"Multiply"` combine every match, and order no longer matters.
- A test is a function to [0, 1] (extension), crisp when boolean; the weight scales its color's
  opacity. Its inputs are the element's properties and values, later the view (`PlotRange`,
  `ViewPoint`).
- A color is a color, `Opacity(a, color)`, or (extension) a color function of the element's
  values: `ColorData(scheme, value, Band -> w)`, with what happens past the band named as
  `LinearGradientFilling` names its padding: `"Reflected"`, `"Periodic"`, `"Fixed"`.
- Edges are a separate channel, `BoundaryStyle`, which takes rules too (extension): `test ->
  directive`, the directive built from `EdgeForm`, `Thickness`, `Dashing`, `JoinForm`, `CapForm`
  and a color by `Directive`. Edges nest inward in rule order; their order always matters.
- `Blend` keeps Wolfram's meaning, mixing two colors; it never names how layers combine.
- Defaults are hand-picked per layer. Generated (Glasbey) colors are for unordered categories with
  no meaning of their own, such as the digits of a complex base.

## Axes and grids

Wolfram's options, lifted: `Axes`, `AxesStyle`, `AxesOrigin`, `Ticks`, `TicksStyle`, `GridLines`,
`GridLinesStyle`, `Frame`, `PlotLabel`, given in the frame's coordinates. Axis labels read in the
ring's unit (`ω`, or `i` for d = −1), typeset.

## Caption, legend, selection

- **Caption**: `Labeled(g, prose, Bottom)`, the prose's holes bound to the `DynamicModule`'s
  variables (`{d | stepper}`): field stepper and random, what to highlight, grid, axes, scale. This
  is where the tangle controls grow.
- **Legend**: `Legended`, generated from the rules (`BarLegend` for a color function,
  `SwatchLegend` for colors), and itself controls: a swatch opens color and opacity, a bar opens
  the schemes, `↺` cycles the padding, a glyph reverses.
- **Selection** (extension; `Graph`'s `GraphHighlight` is the nearest prior art) is a set of
  addresses in a frame, published as a binding: `Selection -> s`. Shift/⌘-click selects several.
  Showing it is the author's choice, such as a collection table of `s` (a form cycler, a way to
  clear it, hover lighting a factor's tiles). Selecting an unknown element computes it.
- **Reset**: the frame resets its view; the module resets its variables.

## Interaction, every plot

- **Gesture handling**, after the map embeds' (Google Maps' `gestureHandling`, Mapbox's
  `cooperativeGestures`): `cooperative` (the default) zooms when the plot is engaged — focused,
  or full-window — or with ⌘/Ctrl, and otherwise scrolls the page; `greedy` always zooms; `none`
  never does. 2-D and 3-D alike.
- How the plot then moves is its camera's, a separate choice (three.js's controls are the prior
  art).
- Zooming out never blocks: each frame computes within a budget, elements not yet known draw as
  unknown, and the budget of points in view is explicit.

## Sequence

1. Built (PR #718, as `notatio-figure`): gesture handling, the tile layer with rules, screen
   mixing, legend controls, caption holes, multi-select.
2. Move it onto this vocabulary: `Show` with `ColorRules`/`ColorMixing`/`BoundaryStyle`,
   `GridLines`/`Axes`/`Ticks`, `Labeled`, options decided by declaration (and markup children as
   options). `Figure` then stays the glyph element's name until frames take that over too.
3. Complex bases onto it; story source forms and copy; the worksheet screen onto frames; polytope
   and strand frames.
4. Separately, measured: compile a page's figures at first render rather than at build, with a
   skeleton while they compile, cached in the shared kernel; a release build precompiles.

## Open

- The banded color function's form: `ColorData(scheme, value, Band -> w)` is ours; Wolfram bands
  with `MeshFunctions` and `MeshShading`, which may fit better once meshes exist.
- What to call notatio markup.
- Where `Show`, the layers and the rules live once [[Speculative-Graphics-and-Space]] §5's
  `graphics` package exists.
