# Figures

> **Design, agreed 2026-10-06; partly built.** The first concrete step of
> [[Speculative-Graphics-and-Space]] §3 for the plane: layers as graphics values projected into a
> shared coordinate frame, shown together, with controls bound to the expression rather than to a
> renderer. The vocabulary is Wolfram's wherever Wolfram has the idea; the extensions are marked.

An overlay is Wolfram's `Show`: graphics combined in one coordinate system. What a reader works
with around it is Wolfram's too: a caption is `Labeled`, a legend `Legended`. Its variables are
declared where they are scoped (see Variables). There is no `Figure` head of its own.

```
Labeled(
  Show(
    LatticeTiles(QuadraticIntegers(_d),
      ColorRules -> [
        IsPrime -> ColorData("Dusk", Sqrt(Abs(Norm)), Band -> 10),
        IsIrreducible && !IsPrime -> Teal,
        IsUnit -> White,
        _h(Selected) -> Opacity(0.35, White)],
      ColorMixing -> "Screen",
      BoundaryStyle -> [IsZero -> White, Unknown -> Gray, Selected -> Directive(White, AbsoluteThickness(2.5))]),
    GridLines -> [10, 10], Axes -> True, AspectRatio -> Automatic, Selection -> _s),
  StringTemplate("Primes of $\mathbb{Q}(\sqrt{_d})$, d = {_d}, lighting the {_h} of the selection."),
  Bottom,
  Variables -> [
    _d -> Variable(Integers, -5, Where -> IsSquareFree && !IsSquare, Range -> [-400, 400]),
    _h -> [Labeled(Associates, "associates"), Labeled(Multiples, "multiples")],
    _s -> []])
```

Written as notatio markup ([[Speculative-Vdom-Markup]]) the same expression is elements, children
as positional arguments and PascalCase attributes as options. A page needs no `ClientOnly`: the
tags say what runs where.

## Variables

- `Variables -> [_d -> …]` on any element declares the variables of its subtree and makes it their
  scope; the nearest declaration wins, and the page is the outermost scope. `DynamicModule` is the
  explicit form. (`Variables` is ours as an option; Wolfram's `Variables[poly]` function would be
  `PolynomialVariables` here, and a `Polynomial`'s own `Variables` option means the same thing.)
- A declaration is a starting value (domain inferred), a domain (`Integers`, `Reals`,
  `Booleans`), a list of choices (`Labeled(value, "word")` for what a sentence shows), or
  `Variable(domain, start, Where -> test, Range -> [a, b])`. The domain picks the control a hole
  shows, as Wolfram's `Control[{u, dom}]` picks one; a hole may override it.
- One spelling everywhere: a variable is the wildcard `_d`, Epsil's own pattern hole. Undeclared,
  it stays a hole.
- `StringTemplate` is Wolfram's, with Epsil holes: `{_d}` is the variable's control, any other hole
  (`{N(_d^2)}`) a readout, and in a `$…$` island `_d` or `_{name}` standing alone is the value
  (`\sqrt{_d}`: the variable falls into the hole, subscript and all). In markup its text is read
  as written.
- An element whose wildcards must not be canonicalized (`Show`, a compiled plot) takes their
  values as `bindings` from its scope rather than a rewritten expression.

## Handles, setters, settings

- `Locator(_b)` (Wolfram's) is a handle on a variable's point, snapped to the frame's lattice when
  the layer is one; `LocatorAutoCreate -> True` adds and removes points with ⌥-click.
- `{Setter(_e, value, "label")}` in prose is a link that sets a variable.
- `{InputField(Variables)}` holds every declared variable as one sentence of Epsil, to copy and
  keep, or to paste back and load: the live configuration as source.
- `{_v | random}` draws from the variable's declared domain: integers (a `Where` kept), choices,
  booleans, reals, a ring's points within their `Range`.
- A layer may write the variables its expression names (a selection, a locator, a
  `RadixExpansions`' example and the settings it implies).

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
  first match wins. `"Normal"` paints every match in order with its opacity; `"Screen"`, `"Add"` and
  `"Multiply"` combine every match, and order no longer matters.
- A test is a function to [0, 1] (extension), crisp when boolean; the weight scales its color's
  opacity. Its inputs are the element's properties and values, later the view (`PlotRange`,
  `ViewPoint`).
- A color is a color, `Opacity(a, color)`, or (extension) a color function of the element's
  values: `ColorData(scheme, value, Band -> w)`, with what happens past the band named as
  `LinearGradientFilling` names its padding: `"Reflected"`, `"Periodic"`, `"Fixed"`.
- Edges are a separate channel, `BoundaryStyle`, which takes rules too (extension): `test ->
  directive`, the directive built from `EdgeForm`, `AbsoluteThickness` (pixels; Wolfram's
  `Thickness` is a fraction of the plot's width), `Dashing`, `JoinForm`, `CapForm` and a color by
  `Directive`. Edges nest inward in rule order; their order always matters.
- `Blend` keeps Wolfram's meaning, mixing two colors; it never names how layers combine.
- Defaults are hand-picked per layer. Generated (Glasbey) colors are for unordered categories with
  no meaning of their own, such as the digits of a complex base.

## Axes and grids

Wolfram's options, lifted: `Axes`, `AxesStyle`, `AxesOrigin`, `Ticks`, `TicksStyle`, `GridLines`,
`GridLinesStyle`, `Frame`, `PlotLabel`, given in the frame's coordinates: `GridLines -> [10, 10]`
is one spec per axis of the frame (a lattice frame's second axis is ω's), the extent is
`PlotRange`'s. 3-D has no `GridLines`; Wolfram's `FaceGrids` draws grids on the bounding box. Axis labels read in the
ring's unit (`ω`, or `i` for d = −1), typeset.

## Caption, legend, selection

- **Caption**: `Labeled(g, StringTemplate(…), Bottom)`, the template's holes the scope's variables:
  field stepper and random, what to highlight, grid, axes, scale. This is where the tangle controls
  grow.
- **Legend**: `Legended`, generated from the rules (`BarLegend` for a color function,
  `SwatchLegend` for colors), and itself controls: a swatch opens color and opacity, a bar opens
  the schemes, `↺` cycles the padding, a glyph reverses.
- **Selection** (extension; `Graph`'s `GraphHighlight` is the nearest prior art) is a set of
  addresses in a frame, written to a variable: `Selection -> _s` (read and written). Shift/⌘-click selects several.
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

- `ColorData` as a real head whose value is a color function, in Wolfram's forms:
  `ColorData({"Dusk", {0, 10}})` (a range is our band; Wolfram clamps past it, our `"Fixed"`),
  `{"Dusk", "Reverse"}`, an indexed `ColorData(97)`-like scheme for Glasbey; padding beyond
  Wolfram's clamp is ours. Scheme names PascalCase.
- Tests as Epsil patterns over an element's value, beyond published properties.
- Tables: more than ℤ/n's multiplication (addition, ℤ/pᵏ lifts, Cayley tables of groups).
- The glyph element (`Figure`) onto Show frames: strands (slot and in/out sign), polytope faces.
- What to call notatio markup.
- Where `Show`, the layers and the rules live once [[Speculative-Graphics-and-Space]] §5's
  `graphics` package exists.
