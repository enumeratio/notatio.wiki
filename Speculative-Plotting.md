# Plotting: the gap to Wolfram, and the next slice

> **Speculative design.** Open, not settled — thinking and proposals, not shipped behavior. See [[Roadmap]] for what's in flight.

Status: the first slice, **field plots drawn per pixel** (§3), is built (BL-396, #1331 and #1335;
approved 2026-11-12 with every lean in §5). The **second slice is proposed** in §6: graphics as
values. A survey of what notatio draws, the gap to Wolfram's visualization functions (and
Sage's where it adds something), and the slices in order. Nothing here adds a math head; plots
are held heads in `@notatio/formats`, lowered in `frontend`, drawn in `components`.

## 1. What we draw today

| family | heads | sampled by | drawn as |
|---|---|---|---|
| curves | `Plot`, `ParametricPlot`, `PolarPlot`, `ListPlot`, `ListLinePlot`, `ListPolarPlot`, `DiscretePlot` | compiled JavaScript; adaptive bisection on bend and on a finite/non-finite change (`adaptiveSample`, 41 points, depth 6, cap 4000); resampled over the window on zoom | SVG `LineBox` in a `GraphicsBox` |
| fields | `ContourPlot`, `DensityPlot`, `ListContourPlot`, `ListDensityPlot` | compiled JavaScript on a fixed grid (40 or 48 a side, capped 120 and 160) | marching-squares `LineBox` per level, or one `RasterBox`; no pan or zoom |
| vector fields | `VectorPlot`, `StreamPlot` | compiled JavaScript on cell centers; fixed-step RK4 streamlines | `ArrowBox`, `LineBox` |
| surfaces | `Plot3D`, `ListPlot3D`, `BarChart3D`, `Graphics3D(Line)` | grid 26 a side (to 60); `Gpu -> n` evaluates the grid in a fragment shader (to 400) and reads it back | `Graphics3DBox`, painter's algorithm to SVG or a 2-D canvas |
| complex | `ComplexPlot`, `ComplexPlot3D` | `emitComplexGLSL`, one fragment per pixel; literals in uniform slots, so a slider never relinks; a CPU twin as fallback | WebGL2 canvas, pan and zoom by uniform |
| charts | `BarChart`, `Histogram`, `PieChart`, `BoxWhiskerChart`, `ArrayPlot` | data | `GraphicsBox` |
| layers | `Show`, the diagram layers, `LatticeTiles` with `ColorRules`, `ColorMixing`, `BoundaryStyle` | per view | `GraphicsBox`, canvas blending |

Options that reach a sampler or a drawer today: `PlotLabel`, `GridLines`, `PlotLegends` (a
boolean), `Filling` (a boolean), `ColorFunction` (a gradient name, or `"x"`/`"y"`), `PlotPoints`,
`AxesLabel`, `PlotRange` (the y pair on `Plot`, the z pair on `DensityPlot`), `ScalingFunctions`,
`Epilog`/`Prolog`, and on `Show` the frame options (`AspectRatio`, `Axes`, `Ticks`, the camera).
Field plots also read three names that are not Wolfram's: `Levels`, `Filled`, `N`.

Every plot example states a `boxes` shape (about 45 rows), held by
`packages/frontend/tests/example-boxes.test.ts`, which lowers in Node with the page's own
samplers. Shaders run only in the Playwright GPU stories (`web/tests/stories/gpu.spec.ts`).

Two routes compile an expression for the GPU. The complex one (`emitComplexGLSL`, ours) hoists
literals into uniforms and has a CPU mirror. The real one (`toGlslFn`, compute-engine's
`GLSLTarget`) returns `float plotFn(float x, float y)`; it is used only to fill a grid and read it
back, it bakes a `Manipulate` value into the source (each slider move relinks), and it declines
loops.

## 2. The gap, ranked

Value is to a reader of the docs and a notebook user; cost is relative (S about a day of builder
time, L a design of its own).

| # | gap | value | cost | GPU |
|---|---|---|---|---|
| 1 | **Fields per pixel**: `DensityPlot`/`ContourPlot` are a 40-cell grid with no zoom; no `RegionPlot`; no implicit curve (`ContourPlot(f == g)`, Sage's `implicit_plot`); no `RegionFunction`; `Contours`/`ContourShading`/`PlotPoints` spelled `Levels`/`Filled`/`N` | high: inequalities and implicit curves are the most-missed plots, and every field page gains pan, zoom and sharp edges | M | is the point: one fragment per pixel, as the portrait already does |
| 2 | **Curve options**: `Exclusions` (none; a pole is found only by a finite/non-finite change or a jump wider than the window), `MaxRecursion` (fixed at 6), `PlotStyle`, `ClippingStyle`, `PlotRange` in full (`All`, `Automatic`, both axes), `Filling -> Bottom \| Axis \| value \| {1 -> {2}}`, `PlotLegends` with labels, `Legended` | high for correctness (a `Tan` or `Floor` plot still draws a join where the samples straddle it), medium for looks | M | no. compute-engine's `interval-js` target can prove a segment continuous or locate the break |
| 3 | **3-D beyond a height field**: `ParametricPlot3D`, `RevolutionPlot3D`, `SphericalPlot3D`, `ContourPlot3D`, `RegionPlot3D`, `ListPointPlot3D` | high (tori, spheres, knots as tubes) | L: a self-intersecting surface breaks the painter's algorithm, so it needs a depth-buffered WebGL drawer for `Graphics3DBox` first | yes: the drawer, and marching the implicit ones |
| 4 | **Surface options**: `Mesh`, `MeshFunctions`, `MeshShading`, `RegionFunction`, `BoxRatios`, `PlotRange` clipping, `ColorFunction` as an expression, lighting | medium | M once 3's drawer exists; S for `RegionFunction` alone | follows 3 |
| 5 | **Vector fields, deeper**: `VectorScaling`/`VectorPoints`/`StreamPoints`/`StreamScale`, `VectorColorFunction`, `ListVectorPlot`, `ListStreamPlot`, `StreamDensityPlot`, `LineIntegralConvolutionPlot`; Sage's `plot_slope_field` | medium | S for options and the list forms; M for the dense ones | LIC and stream density are per-pixel shaders over two `plotFn`s |
| 6 | **Graphics as values**: a 2-D `Graphics(primitives)` head, `Legended`, `Labeled` around a plot, `GraphicsRow`/`GraphicsGrid`, `Inset` | medium; it is the [[Figures]] and [[Speculative-Box-Primitives]] agenda | M | no |
| 7 | **Named scale forms** (`LogPlot`, `LogLogPlot`, `LogLinearPlot`, `ListLogPlot`): `ScalingFunctions` already does the work | low | S | no |
| 8 | **Plot themes and frames**: `PlotTheme`, `Frame`/`FrameLabel`/`FrameTicks` on `Plot`, `PlotRangePadding`, `AxesOrigin` | low to medium | S each | no |
| 9 | **Data plots**: `ListPlot` with `Joined`, `PlotMarkers`, `ErrorBar`; `DateListPlot`, `SmoothHistogram`, `BubbleChart` | low for a math site | S to M | no |

Two candidates named when this lane opened are already built: `VectorPlot` and `StreamPlot`
exist (on the CPU, which is right for arrows and polylines), and `Plot` already samples
adaptively. What is missing next to them is `RegionPlot`, and `Exclusions`.

Not in this lane: BL-329 (the notebook's shared range for `Plot` and `Plot3D`, an open design
call). BL-322's plot fixes (explicit ranges, square field plots) merged as #1213, so no lane
holds the plot files. A change to field output may need the cli vector-plot golden regenerated
(`UPDATE_*`), coordinated with B's cli test lane.

## 3. Recommended slice: fields per pixel

One fragment shader host for a real `f(x, y)`, the way `portraitShader` is for a complex `f(z)`,
and a CPU twin that draws the same picture where there is no shader. Four heads share it.

```
RegionPlot(x^2 + y^2 < 4 && y > Sin(x), (x, -3, 3), (y, -3, 3))
ContourPlot(x^3 + y^3 == 3 x y, (x, -3, 3), (y, -3, 3))            // an implicit curve
ContourPlot(Sin(x) Cos(y), (x, 0, 6), (y, 0, 6), Contours -> 12, ContourShading -> True)
DensityPlot(Sin(x y), (x, -3, 3), (y, -3, 3), RegionFunction -> (x^2 + y^2 < 9), ColorFunction -> "Dusk")
Show(RegionPlot(y > x^2, (x, -2, 2), (y, -1, 4)), Plot(x^2, (x, -2, 2)))
```

### 3.1 A region is a margin

A predicate becomes one real function, positive inside:

| predicate | margin |
|---|---|
| `a < b`, `a <= b` | `b - a` |
| `a > b`, `a >= b` | `a - b` |
| `p && q` | `min(p, q)` |
| `p \|\| q` | `max(p, q)` |
| `!p` | `-p` |
| `a == b` | the curve `a - b = 0` (a contour, not a region) |
| a chain `a < b < c` | `min(b - a, c - b)` |

`marginOf(expr)` is one pure function in `frontend` (`field-margin.ts`). Both routes compile its
result with the ordinary real compile (`compilePlot`), so the region the shader fills and the
boundary the CPU marches are the same function, and nothing depends on how a compile target
treats booleans. A predicate it cannot rewrite (`Element(x, Integers)`, a quantifier) declines:
the plot says so and draws nothing.

- `RegionPlot` fills `margin > 0` and strokes `margin = 0` (`BoundaryStyle`; `PlotStyle` the fill).
  A list of predicates is one region each, colored in order, mixed where they overlap by
  `ColorMixing` (ours, as on the layers; default `"Normal"` with Wolfram's translucent fill).
- `ContourPlot(f == g, …)` is the zero contour of `f - g`: Wolfram's form, and what Sage calls
  `implicit_plot`. A list of equations is a curve each.
- `RegionFunction -> pred` on any field plot is a margin too: outside it nothing is drawn. Its
  body is written over the plot's own variables, as the examples show (Wolfram's pure function
  `Function({x, y, z}, …)` is accepted and applied).

Strict and non-strict inequalities draw alike (Wolfram dashes nothing either).

### 3.2 The shader host

`fieldShader(kind, plotFns)` (`frontend/src/field-shader.ts`) is built like `portraitShader`: the
same `Prm` uniform block (center, resolution, extent, literal slots, gradient stops), the same
`gradient(t)`, the same pan and zoom by uniform, the same `ComplexPlotRenderer` lifecycle
(generalized into a shared renderer rather than copied). Per pixel it evaluates `plotFn` and
colors by kind:

- **density**: `gradient((f - z0) / (z1 - z0))`, `z0..z1` from `PlotRange` or, when automatic,
  from a coarse CPU grid over the view (the 2nd to 98th percentile, as curves do).
- **contours**: band index `floor` over the levels into the gradient when `ContourShading`, and a
  line where `|f - level| < w · |∇f|`, with `∇f` from `dFdx`/`dFdy`, so a line is `w` pixels wide
  at every zoom and slope. Levels ride in a uniform array (`MAX_LEVELS` 32; more declines to the
  CPU). `Contours -> n` picks `n` round levels over the view's range, `Contours -> [v…]` exact ones.
- **region**: `smoothstep` of `margin / |∇margin|` for an antialiased fill, and the same line rule
  at 0 for the boundary.
- **masks**: a non-finite `f` is transparent; outside `RegionFunction` is transparent.

Numerics, by the house rule (decline rather than answer wrong):

- f32 only. The view's extent is clamped where a pixel step falls under `ulp(center)`, as the
  portrait clamps its zoom; past it the plot stops zooming rather than drawing blocks.
- Where `|∇f|` underflows (a flat region at exactly a level) no line is drawn; the band color
  still is.
- `toGlslFn` declining (a loop, `Random`, a head with no GLSL name) sends the plot to the CPU twin.

**Literal slots for the real route.** Today a `Manipulate` value is baked into `plotFn`, so a
slider relinks the program on every move. The host binds each wildcard to a uniform slot instead
(`prm.p[i].x`), compiled as a free symbol whose GLSL name is the slot. If compute-engine's
`GLSLTarget` cannot name a symbol that way without a change, the slice keeps baking (programs are
already cached per source) and the ask goes to the CE upstream session; nothing in `ce-patches`
is touched here.

### 3.3 The CPU twin and the box

The value of a field plot stays a `GraphicsBox`, and Node, print, the terminal and a page with no
WebGL2 all get it from the CPU:

```
RegionPlot(…)   → GraphicsBox(RasterBox(mask), LineBox(boundary)…, PlotRange -> …, Frame -> True)
ContourPlot(…)  → GraphicsBox(LineBox per level…)            // or RasterBox when ContourShading
ContourPlot(f == g, …) → GraphicsBox(LineBox…)               // roles: Series
DensityPlot(…)  → GraphicsBox(RasterBox(cells), …)
```

That is today's lowering (`fieldBoxOfGrid`, `marchingSquares`), plus the region mask and
`RegionFunction`. On the web, `<graphics-box>` draws the same box's field layer with the shader
when it can: a canvas under the SVG frame, in the frame's shared view, so `Show(RegionPlot, Plot)`
overlays and pans as one ([[Figures]], "Frames and views"). This is decision 9 of
[[Speculative-Box-Primitives]] (a producer keyed by view inside `GraphicsBox`) for fields: the
box holds the expression (`Producer -> head`, as an unsampled plot does now), the shader is one
producer, the grid another, and `reduce` pins the view for static environments.

The CPU grid also gets better on its own: on zoom it resamples over the window (fields are
`#unzoomable` today), and marching squares refines a cell where the margin changes sign more than
once, so a boundary is not lost between samples.

### 3.4 Options, declared on the heads

Each head's record declares its options ([[Figures]], "Options and heads"); all are Rules.

| option | heads | notes |
|---|---|---|
| `Contours -> n \| [v…]` | `ContourPlot`, `ListContourPlot` | replaces `Levels` (hard rename, no alias) |
| `ContourShading -> True \| False` | same | replaces `Filled`; default `False` stays (ours; Wolfram's is `Automatic`, shaded) — a booleans-default-`False` call, see §5 |
| `PlotPoints -> n` | all fields | replaces `N`; the CPU grid only, the shader ignores it |
| `RegionFunction -> pred` | all fields, then `Plot3D` in a later slice | §3.1 |
| `PlotRange -> [z0, z1] \| All \| Automatic` | `DensityPlot`, `ContourPlot` | already on `DensityPlot` |
| `ColorFunction -> name`, `PlotLegends`, `PlotLabel`, `FrameLabel` | all fields | as today (`XLabel`/`YLabel` become `FrameLabel -> [x, y]`) |
| `PlotStyle`, `BoundaryStyle` | `RegionPlot` | a color, `Opacity(a, color)`, `None`; `ColorRules` is for addressed elements, a region has none |
| `ContourStyle` | `ContourPlot` | line color and `AbsoluteThickness` |
| `ColorMixing` | `RegionPlot` of a list | ours |

### 3.5 Examples and tests

- `formats/reference/RegionPlot/` is new (`index.md`, `examples.tsv`): a disk, a conjunction, a
  list of two regions, a `RegionFunction`, a declined predicate. `ContourPlot` gains the implicit
  curve and `Contours`/`ContourShading` rows; `DensityPlot` a `RegionFunction` row. Each states
  `boxes` (`{head: GraphicsBox, marks: {RasterBox: 1, LineBox: 1}, roles: {Region: 1, Boundary: 1}}`),
  held in Node by `example-boxes.test.ts` through the CPU twin. No pixel goldens.
- `marginOf` has unit tests over the table in §3.1, and a cross-check that the sign of the
  compiled margin agrees with `evaluate()` of the predicate on a grid (the routes agree).
- The shader's constants and coloring are shared with the CPU painter from one table, and a Node
  test holds them equal, as `portrait-cpu.test.ts` does for the portrait.
- `web/tests/stories/gpu.spec.ts` gains behavior checks read from pixels: a disk's filled share
  is π r² of the frame, a region and its complement tile it, an implicit circle's line has the
  radius it should after a zoom, a slider moves a boundary without a relink.

### 3.6 Files

- new: `frontend/src/field-margin.ts`, `field-shader.ts`, `field-cpu.ts`; `formats/reference/RegionPlot/`
- changed: `frontend/src/{contour,densityplot,plot-lowering,plot-notation,symbols,plot-compile,complex-plot,gpu-eval}.ts`,
  `frontend/scripts/example-boxes.ts`, `components/src/{plot-view,graphics-box}.ts`,
  `formats/src/{graphics,graphics-options}.ts`, `formats/reference/{ContourPlot,DensityPlot,ListContourPlot,ListDensityPlot}/`,
  docs that use `Levels`/`Filled`/`N`, `web/tests/stories/gpu.spec.ts`
- untouched: `packages/boxes` (no new box head: `RasterBox` and `LineBox` carry it),
  `packages/ce-patches`, `packages/engine`, the complex emitter.

Two PRs: (a) margins, `RegionPlot`, implicit curves, `RegionFunction` and the option renames on
the CPU route, with the records; (b) the shader host, the shared view, slots and the GPU stories.

## 4. After it

1. **Curve options** (row 2): `Exclusions -> Automatic | None | [x == a, …]`, where `Automatic`
   asks the `interval-js` compile of the expression whether a segment's image is bounded, bisects
   to the break, and never joins across it; `MaxRecursion`, `ClippingStyle`, `PlotStyle`,
   `Filling` in full, labeled `PlotLegends`.
2. **A depth-buffered drawer for `Graphics3DBox`** (rows 3 and 4): then `ParametricPlot3D`,
   `RevolutionPlot3D`, `SphericalPlot3D`, `Mesh`/`MeshFunctions`, and `ContourPlot3D` by marching
   the field host's `plotFn` in 3-D.
3. **Dense vector fields** (row 5) on the field host: `StreamDensityPlot`, line integral convolution.

## 5. Decisions on the first slice (2026-11-12: every lean accepted)

1. Fields per pixel (§3) first, in two PRs, before curve options and 3-D.
2. Hard renames, no aliases: `Levels` → `Contours`, `Filled` → `ContourShading`, `N` → `PlotPoints`
   on the field plots; `FrameLabel -> [x, y]` captions their frame.
3. `ContourShading` defaults to `False` (lines), by the booleans-default-`False` rule.
4. `RegionFunction -> (x^2 + y^2 < 9)`, a predicate over the plot's variables, is the primary
   spelling; a `Function` is accepted.
5. Overlapping regions of `RegionPlot([p, q], …)` are translucent and painted each over the last
   (`ColorMixing -> "Normal"`) unless `ColorMixing` says otherwise.

## 6. The second slice: graphics as values

Proposed 2026-11-20; the leans in §6.6 are open.

### 6.1 The gap now

Surveyed again on `main` after the first slice. "Uses" is how many of Wolfram's documentation
examples call a head we cannot answer (`FRONTIER` in `packages/census/src/wolfram-frontier-data.ts`);
it counts heads, so a missing option has none.

| # | gap | what is there today | uses | cost |
|---|---|---|---|---|
| 1 | **Graphics as values**: no `Graphics` head; primitives are read only inside `Epilog`/`Prolog`, in one fixed accent color; no directive is read there (`RGBColor`, `Opacity`, `Thickness`, `Dashing`, `PointSize`, `EdgeForm`, `Arrowheads`); `Show` composes tiles and diagrams but skips a `Plot` or a primitive | `primitivesOf` (8 primitives, geometry only); `colorOf`/`paintOf`/`edgeOf` read directives, but only for `ColorRules` and `BoundaryStyle` | `Graphics` 782, `Directive` 479, `RGBColor` 445, `PointSize` 432, `Opacity` 338, `Hue` 232, `EdgeForm` 221, `Arrowheads` 207, `GrayLevel` 141, `Dashing` 123, `AbsoluteThickness` 94: ranks 1 to 5 and eleven of the first twenty | M, in two PRs |
| 2 | **The frame's options on a plot**: `Axes -> False` has no effect on a 2-D plot; `Frame`, `FrameTicks`, `Ticks`, `AxesOrigin`, `PlotRangePadding` are not read; `PlotRange` drops its x pair; `GridLines` is a boolean on `Plot` and a list on `Show` | two readers: `plotOptionsOf` for plots, `specOf` for `Show` | options | S, and row 1 needs it |
| 3 | **Curve options**: `PlotStyle` (only `RegionPlot` reads it), `Exclusions`, `MaxRecursion`, `ClippingStyle`, `Filling` beyond a boolean, `PlotLegends` beyond a boolean, `PlotLabels`, `Callout` | adaptive sampling at fixed depth 6; breaks at a non-finite sample or a jump wider than the window | `Callout` 131 | M; `PlotStyle` falls out of row 1 |
| 4 | **Functions of a complex variable as plane plots**: `ComplexContourPlot`, `ReImPlot`, `AbsArgPlot`, `ComplexRegionPlot`, `ComplexListPlot` | `ComplexPlot` (the portrait) only | 242, 27, 8, 10, 13 | S each: a rewrite to a field or curve plot of `Re`, `Im`, `Abs`, `Arg` |
| 5 | **3-D beyond a height field**: `ParametricPlot3D`, `DiscretePlot3D`, `ContourPlot3D`, `RegionPlot3D`, `ListPointPlot3D`, `Graphics3D` primitives (`Cylinder`, `Tube`, `Ball`, `Cuboid`, `Cone`), `Mesh`, `BoxRatios`, `ViewPoint` | painter's algorithm to SVG; `Graphics3D` draws only `Line` | 85, 78, 18, 18, 9; primitives 22, 15, 12, 11, 8 | L: needs a depth-buffered drawer first |
| 6 | **Lists**: more than one series, `Joined`, `DataRange`, `PlotMarkers`, missing data; `ListLogPlot`, `ListStepPlot`, `MatrixPlot`, `DateListPlot` | one series of numbers or pairs | 13, 30, 57, 33 | S to M |
| 7 | **Legends and layout**: `Legended`, `BarLegend`, `LineLegend`, `SwatchLegend`, `PointLegend`, `GraphicsRow`, `GraphicsGrid`, `Inset` | a boolean legend on `Plot` and `DensityPlot`; `Row`, `Grid`, `Labeled` as layout heads | 31, 13, 12, 10, 25, 5, 28 | M |
| 8 | **Finish the field host**: a `RegionFunction` still takes the CPU route; `DensityPlot` and `ContourPlot` values are resampled on the CPU when zoomed; the two browser tests of #1335 have not been run | the shader has the mask, and the host does not compile it | none | S to M |
| 9 | **Vector fields, deeper**: `VectorPoints`, `VectorScaling`, `StreamPoints`, `StreamScale`, the color functions, `ListVectorPlot`, `StreamDensityPlot` | arrows and streamlines on a fixed grid | 9 and under | S to M |

Row 1 is first by a wide margin. It is the most-used thing we cannot draw, almost all of it is
reading (the boxes and the drawers exist), and rows 2, 3 and 7 are built on what it adds: one
reader for directives and one for the frame.

### 6.2 Directives: one reader, Wolfram's scoping

A directive changes how what follows it is drawn. Wolfram's rule, kept exactly:

```
Graphics([Red, Disk((0, 0)), [Opacity(0.4), Blue, Disk((1, 0))], Circle((2, 0))])
```

- In a list, a directive applies to every primitive after it in that list, and in lists nested
  inside it. It ends where its list ends: the circle above is red, not blue.
- `Style(primitive, directive…)` and `Directive(d1, d2, …)` are the same thing said in one place.
- A primitive's look is what is in force where it stands. A primitive carries it:
  `Primitive` gains `look` (stroke color, width, dashes and opacity; fill color and opacity;
  point size; arrowhead size; font size), filled in by `primitivesOf` as it walks.

Read in this slice, by one function shared with `ColorRules`, `BoundaryStyle` and `PlotStyle`:

| kind | directives |
|---|---|
| color | the named colors, `"#rrggbb"`, `RGBColor`, `GrayLevel`, `Hue` (new), `Opacity(a)` and `Opacity(a, color)` |
| stroke | `Thickness(r)`, `AbsoluteThickness(px)`, `Thin`, `Thick`; `Dashing`, `AbsoluteDashing`, `Dashed`, `Dotted`, `DotDashed` |
| points and arrows | `PointSize(r)`, `AbsolutePointSize(px)`, `Arrowheads(r)` |
| faces and edges | `EdgeForm(d)`, `FaceForm(d)` |
| grouping | `Directive`, `Style` |

A size given as a fraction (`Thickness(0.01)`, `PointSize(0.02)`) is of the plot's width, as in
Wolfram; the `Absolute` forms are px.

With no directive in force a primitive is drawn in the page's foreground color, opaque, as
Wolfram draws it in black. That changes `Epilog` and `Prolog`, which today draw everything in
the accent color with translucent fills (§6.6, lean 3).

### 6.3 `Graphics`, and more primitives

```
Graphics([EdgeForm(Black), LightBlue, Disk((0, 0), 1), Red, Arrow([(0, 0), (1, 1)]), Text("r", (0.6, 0.4))],
  Axes -> True, PlotRange -> [[-2, 2], [-2, 2]])
```

- `Graphics(primitives, options…)` is a held head in `@notatio/formats`, lowered in `frontend`
  to a `GraphicsBox` through the plot's own frame code, with no curve. Its window is
  `PlotRange`, or the primitives' bounding box padded as a plot's is. Its defaults are
  Wolfram's: `AspectRatio -> Automatic`, `Axes -> False`, no frame.
- It is drawn by `<graphics-box>` as a plot is, so it pans and zooms like one.
- Primitives added to the eight there are: `Circle` and `Disk` with two radii and with an
  angle range (arcs and sectors), `Triangle`, `Annulus`, `Line` and `Arrow` of several paths,
  `BezierCurve` and `BSplineCurve` (sampled), `GraphicsComplex`, and `Rotate`, `Translate`,
  `Scale`, applied to the geometry as it is read.
- `Text(expr, position, offset)` takes a string in this slice. An expression typeset as math,
  and `Inset`, wait for the boxes lane (§6.5).
- Every primitive still lowers to the boxes it does today (`PointBox`, `LineBox`, `ArrowBox`,
  `PolygonBox`, `InsetBox`), each in a `StyleBox` holding its look. No box is added.

### 6.4 The frame, read once, and `PlotStyle`

- One reader for the frame's options, used by `Graphics`, by every 2-D plot and by `Show`:
  `Axes` (and `[x, y]`), `AxesOrigin`, `AxesLabel`, `Frame`, `FrameLabel`, `FrameTicks`,
  `Ticks` (`None`, `Automatic`, a list), `GridLines` (`Automatic`, `None`, `[xs, ys]`),
  `GridLinesStyle`, `AxesStyle`, `PlotRange` in full (`All`, `Automatic`, a y pair, both pairs),
  `PlotRangePadding`, `PlotLabel`, `AspectRatio`, `ImageSize`. `Axes -> False` then does what
  it says.
- `PlotStyle` on `Plot`, `ParametricPlot`, `PolarPlot`, `ListPlot` and `ListLinePlot`: a
  directive, or a list of them, one per curve, cycled as Wolfram cycles them. It is §6.2's
  reader, so a curve can be `Directive(Red, Dashed, Thick)`.

### 6.5 `Show` over plots and graphics (the second PR)

```
Show(Plot(Sin(x), (x, 0, 2 Pi)), Graphics([Red, PointSize(0.02), Point((Pi/2, 1))]), ListPlot(data))
```

- A `Show` whose layers are plots and graphics draws them in one frame: the first layer's
  window and frame options unless `Show` gives its own, as in Wolfram. Each sampled layer is
  sampled again over the shared window when the reader zooms.
- `Epilog` and `Prolog` become the same thing: a `Graphics` layer over or under the plot.
- In this slice `Show` takes either plane layers (plots, graphics) or the layers it has today
  (tiles, diagrams, polytope faces), not both in one frame (lean 4).

Not in this slice: `Inset` and typeset `Text` (they need a box that holds a box, and
`packages/boxes` has a lane running in it); `Raster`; `Legended` and the legend heads (row 7);
`Graphics3D` primitives (row 5).

### 6.6 Leans, open

1. **This slice next**: graphics as values, in two PRs (directives, `Graphics`, the frame
   reader and `PlotStyle`; then `Show` over plots), before curve options and 3-D.
2. **Wolfram's scoping for directives**, exactly, lists included. No scoping of our own.
3. **Unstyled primitives are foreground and opaque**, in `Graphics` and in `Epilog`/`Prolog`
   alike. Existing pages whose `Epilog` relies on the accent color say so with a directive.
   The alternative keeps `Epilog`'s present look and makes the two differ.
4. **`Show` dispatches by kind of layer** for now. Bringing a sampled plot under the frame
   contract of [[Figures]] (an address, a place, a mark) is the unification
   [[Speculative-Graphics-and-Space]] describes, and is not attempted here.
5. **New held heads are Wolfram's names only**: `Graphics`, `Directive`, `Style`, `Hue`,
   `PointSize`, `AbsolutePointSize`, `Thickness`, `Dashing`, `Arrowheads`, `FaceForm`,
   `Triangle`, `Annulus`, `BezierCurve`, `BSplineCurve`, `GraphicsComplex`, `Rotate`,
   `Translate`, `Scale`. Each gets a record; none is invented. Each is checked against the
   census for a collision with a compute-engine or library head before it is declared.
6. **After it**: the complex-plane plots (row 4, small), then curve options (row 3), then the
   field host's remainder (row 8). 3-D (row 5) is a design of its own.

## 7. One plot sampler

Proposed 2026-11-21 (BL-613). §6.5 left a `Show` of plots drawn only on the live page, because
four places each turn a curve plot into its series, and three of them do not know a `Show`.

### 7.1 The four today

| where | compiles with | samples | reads | defaults |
|---|---|---|---|---|
| the page (`components/src/plot-view.ts`) | the page's kernel, by message; code back | compiled code, an engine `subs`+`N` for an item with none | every curve head, `Graphics`, a `Show` of them, `Epilog`/`Prolog` | 160 samples, ±2π |
| the Node lowering of record examples (`frontend/scripts/example-boxes.ts`) | an engine in process | compiled code | the same, but throws on `Epilog`/`Prolog` | 160, ±2π |
| the build's prerender (`web/.vitepress/data/prerender-markup.ts`) | the build's kernel | compiled code; gives up on an item with none | `Plot`, `ParametricPlot`; gives up on `Epilog`/`Prolog`; no `Show` | 200, ±2π |
| the CLI (`cli/src/textual.ts`, `engine.ts`) | nothing | `subs`+`N` at 120 points | `Plot` only, `Epilog` points only | 120, ±5 |

They agree on `plotSeries` and `plotBoxOfSamples` and on little else. A prerendered plot is not
the picture the page then draws (200 samples against 160), and a terminal `Plot(f)` with no range
is not the page's (±5 against ±2π).

### 7.2 What differs for a reason

Only two things: **who compiles** (an engine in the same process, or a kernel reached by
message), and so whether compiling is **synchronous**. Everything after the compiled code
arrives is the same work.

### 7.3 The split

Compiling is the host's; sampling and composing are shared, pure and synchronous, in `frontend`.

1. **`plotSourcesOf(expr)`**: what a figure needs compiled, in order. A `Plot` or
   `ParametricPlot` has one source, its body; a `Show` of the plane has one for each plot layer;
   a plot of data and a `Graphics` have none.
2. **The host compiles each source** to a `CompiledPlot` with the one `compilePlot`, in process or
   through its kernel, and supplies a **runtime**: the helpers compiled code calls
   (compute-engine's, the analytic kernels), and a fallback that evaluates an item compiling
   gave no code for.
3. **`sampledFigure(expr, compiled, runtime, view)`** does the rest: turns code into samplers,
   chooses the variable, reports a name with no value, samples with `plotSeries` (or
   `plotSeriesIn` for a zoomed `view`), reads `Epilog` and `Prolog`, and composes with
   `plotBoxOfSamples`, `planeShowPlan` or `graphicsBoxOfSettings`. One set of defaults.

A synchronous host (Node, the CLI) calls 1, 2, 3 in a row. An asynchronous one (the page, the
prerender) awaits step 2 and calls 3 as often as it likes: the page calls it again on every zoom
and every control move, with nothing compiled again.

### 7.4 What each host becomes

- **The page** keeps its view state (the window, the hover, the shader) and its kernel call, and
  takes its series from step 3.
- **The Node lowering** drops its own sampler.
- **The prerender** draws what the page draws, a `Show` of plots and `Epilog` marks included,
  at the page's own density, so the live picture replaces an identical one.
- **The CLI** compiles, as the others do, and reads every curve head, a `Graphics` and a `Show` of
  them. Substitution stays as the fallback for an expression with no compiled code.

Not covered: the field, vector, polar and 3-D samplers. They can take the same split later;
none is duplicated four times.

### 7.5 Leans, open

1. **One set of defaults, the page's**: 160 samples, ±2π when a plot gives no range. The
   prerender changes from 200, the CLI from 120 and ±5.
2. **The CLI samples compiled code.** Its values can differ from substitution's in the last
   digits, and its plots of a range-less `Plot` change shape; its goldens are regenerated.
3. **The prerender draws `Epilog` and `Prolog`**, which it skipped.

## 8. A complex function by its parts

Built 2026-11-23 (BL-604), row 4 of §6.1. Three of Wolfram's heads for a complex-valued
function, each a different picture of the same samples:

| head | draws |
|---|---|
| `ReImPlot(f, (x, a, b))` | the real and the imaginary part over a real variable, as two labeled curves |
| `AbsArgPlot(f, (x, a, b))` | the modulus as one curve, each segment in the hue of the argument (red at 0, cyan at π) |
| `ComplexContourPlot(f, (z, zmin, zmax))` | the level curves of the real part and of the imaginary part over a rectangle, in two colors |

- **One evaluator.** All three sample `f` with the engine-free complex evaluator `ComplexPlot`
  has (`complexFunction`), from the function's canonical form. Nothing is compiled, so the page
  and the Node lowering of record examples draw the same figure by the same code
  (`complex-parts.ts`).
- **What it reads.** The elementary functions, powers, `Gamma` and the zeta family. A function
  outside those draws nothing, and the page says so.
- **Zoom.** The two curve heads resample their window as `Plot` does. `ComplexContourPlot`
  resamples its window and keeps the whole plot's levels, as a `ContourPlot` does (§3).
- **Options.** The curve heads take `Plot`'s frame options and `PlotStyle`;
  `ComplexContourPlot` takes `Contours`, `PlotPoints`, `PlotLabel`, `FrameLabel`.

Not yet: a `Manipulate`'s wildcards in these three; a legend for `AbsArgPlot`'s colors;
`ComplexRegionPlot` and `ComplexListPlot`; the terminal and the build's prerender, which draw
neither (they would call the same module); these plots as layers of a `Show`.

