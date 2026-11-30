# Plotting: the gap to Wolfram, and the next slice

> **Speculative design.** Open, not settled — thinking and proposals, not shipped behavior. See [[Roadmap]] for what's in flight.

Status: the first slice, **field plots drawn per pixel** (§3), is built (BL-396, #1331 and #1335;
approved 2026-11-12 with every lean in §5). The second, **graphics as values** (§6), the **one plot
sampler** (§7) and **a complex function by its parts** (§8) are built too. **3-D is approved** (2026-11-28) and
its first slices are building: §9 is the mesh and the depth-buffered drawer for surfaces that are
not height fields, §10 the 3-D heads, their options, `Graphics3D` as a value and the hosts without
a GPU. §10.8, how an option whose value is a function is written, is accepted and not
built; §11, how a vector field's arrows are scaled, is built (BL-664); §12, contrast for marks
colored from a gradient, is built for the plot and chart drawers (BL-673).

A survey of what notatio draws, the gap to Wolfram's visualization functions (and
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

## 9. Surfaces that are not height fields

Status: **approved 2026-11-28**, with every lean in §9.6; not built. Row 3 of §2: `ParametricPlot3D`, `RevolutionPlot3D`, `SphericalPlot3D`, and the
drawer they need. `ContourPlot3D` and `RegionPlot3D` follow it and get their own section.

### 9.1 What exists

- One box, `Graphics3DBox`, holding a `GraphicsComplex3DBox` (the vertices once) and primitives
  that index into it: `Polygon3DBox`, `Line3DBox`, `Point3DBox`, `CuboidBox`. A surface is one
  `Polygon3DBox` of quads with a color per face. There are no normals and no color per vertex.
- `Plot3D`, `ListPlot3D`, `BarChart3D` and `Graphics3D` share one element, `<graphics-3d-box>`,
  and one drawer, `graphics3dSvg`: a pure function from the box and a camera to an SVG string,
  by the painter's algorithm (faces sorted by mean depth). Every orbit step regenerates the
  string. The camera is orthographic: azimuth, elevation, zoom.
- `ComplexPlot3D` has its own element and an older painter (SVG, or a 2-D canvas when dense).
- WebGL is used to **sample** (a grid evaluated in a fragment shader and read back), never to
  draw in 3-D. The shared context has no depth buffer. `FieldRenderer` already draws on the
  shared context and copies the result to a 2-D canvas, so many plots share one context.
- A sampler compiles one scalar function of two variables per item. A list of three expressions
  compiles to three such functions; nothing assembles them into one mesh.

The painter is right for a height field seen from outside. It is wrong wherever two parts of a
surface cross or one wraps behind another at a similar mean depth: a torus seen edge-on, a
Klein bottle, two crossing planes. That is why this row needs a drawer first.

### 9.2 One mesh, three heads

`ParametricPlot3D((x, y, z), (u, a, b), (v, c, d))` samples the three components on a
`PlotPoints` grid, as a surface plan in the one plot sampler (§7, §10.5), not a sampler of its
own; it evaluates the three scalar functions that already compile (on the CPU or through
`Gpu -> n`) and hands the grid of points to one mesh builder. The builder is a function of
its own, from a grid of points (and, optionally, which sides wrap) to vertices, quads, welded
seams and normals; it needs no compiled expression, so a round `Graphics3D` primitive (`Sphere`,
`Cylinder`, `Cone`, `Tube`, §10) is a small grid through the same function, not a second mesh.
It makes:

- **Vertices and faces** as today: a `GraphicsComplex3DBox`, one `Polygon3DBox` of quads. A
  vertex that is not finite is dropped with the faces that use it. A quad with two coincident
  corners (a pole) becomes a triangle; one with zero area is dropped.
- **Seams are welded.** Where the first and last row (or column) of the grid land on the same
  points, within a tolerance relative to the bounding box, they share vertices. So a sphere and a
  torus are closed meshes, with no crack and no lighting seam. A test holds the topology: the
  Euler characteristic of the sampled sphere is 2 and of the torus 0.
- **Normals** per vertex, as `VertexNormals` on the complex (Wolfram's name): the cross product of
  the two parametric partials by central differences on the grid, wrapped across a welded seam,
  averaged from the faces at a pole.
- **Color** per vertex, as `VertexColors` on the complex: `PlotStyle`'s color when given,
  `ColorFunction` when given, else the height gradient (see lean 8). `ColorFunction` takes the
  arguments Wolfram gives each head, scaled to 0..1 unless `ColorFunctionScaling -> False`:
  `(x, y, z, u, v)` for `ParametricPlot3D`, `(x, y, z, θ, φ, r)` for `SphericalPlot3D`,
  `(x, y, z, t, θ, r)` for `RevolutionPlot3D`; a named gradient is applied to scaled `z`. The
  drawer still reads `FaceColors`, so existing boxes draw as before.
- **Mesh lines** are `Line3DBox` primitives in the same complex (curves of constant `u` and `v`),
  with the role `Mesh`. `Mesh -> n` is `n` lines each way strictly inside the domain, evenly
  spaced in the parameter; `Automatic` is 15; `All` is every grid line of the sample; `None`
  draws none. A line that falls between grid rows is interpolated along the faces, not snapped
  to the nearest row.

The other two heads are rewrites onto that sampler, not samplers of their own:

- `RevolutionPlot3D(f, (t, a, b))` is `((t cos θ, t sin θ, f))` over `θ` from 0 to 2π; the pair
  form `((fx, fz), (t, a, b))` is `((fx cos θ, fx sin θ, fz))`; an optional third argument gives
  the `θ` range.
- `SphericalPlot3D(r, (θ, a, b), (φ, c, d))` is `r (sin θ cos φ, sin θ sin φ, cos θ)`, with `θ`
  from the pole and `φ` the azimuth (Wolfram's convention); `SphericalPlot3D(r, θ, φ)` takes the
  full sphere.

A test holds each rewrite to the direct parametric form on a grid.

`ParametricPlot3D((x, y, z), (t, a, b))` with one parameter is a space curve: a `Line3DBox`,
sampled by the 2-D curve sampler's bisection on bend. `Tube` is not in this slice.

`BoxRatios` is new and matters here: `Automatic` means true scale, the default for these three
heads, so a sphere is round; a triple `(a, b, c)` is read too. `Plot3D` keeps its present
framing, which is ours (Wolfram's default there is `(1, 1, 0.4)`).

`ListPointPlot3D` joins as a thin head over the existing point drawing, and `ListPlot3D`'s own
option `Type -> "points"` goes.

### 9.3 The drawer

`<graphics-3d-box>` gains a second backend. The box is unchanged apart from the two optional
fields above, and `graphics3dSvg` stays as it is: it is what Node, a page without WebGL and
print use.

- **One context for every 3-D plot on a page.** The backend draws on the shared context into a
  framebuffer of its own with a depth attachment and multisampling, resolves it, and copies the
  result to the element's 2-D canvas, as `FieldRenderer` does. No element holds a context, so a
  page of twenty surfaces (the gallery) stays inside the browser's limit.
- **One program.** Indexed triangles (the backend triangulates the quads), a depth test, and
  two-sided diffuse shading from `VertexNormals` with a fixed head light and an ambient term.
  The lighting constants sit in one table shared with nothing else yet; a Node test holds the
  shader's copy equal to it, as the portrait's does.
- **Lines and points** in the same pass: lines as screen-space quads so they have a width, pushed
  slightly toward the camera so mesh lines do not fight their surface.
- **Transparency**: opaque primitives first; then the transparent ones back to front by
  centroid, without writing depth. Right for the common case (two overlaid surfaces), not exact
  for interpenetrating transparent ones.
- **Chrome stays SVG.** Axes, ticks, labels and the legend are projected with the same camera:
  the back edges of the box in an SVG layer under the canvas, the labels in one over it.
- **Orbit** sets three uniforms and redraws; nothing is resampled or rebuilt.
- **Which backend:** WebGL when it is available and the box has a `Polygon3DBox`. A box that uses
  the painter's own primitive options (`Casing`, `Behind`, `OnTop`, `DepthCue`) stays on the
  painter until the backend reads them. Without WebGL the painter draws the same box, and is
  wrong only where a surface crosses itself.

After it, `ComplexPlot3D` draws through `<graphics-3d-box>` (it already builds the box) and the
older painter in `plot3d.ts` is deleted.

### 9.4 Examples and tests

- New records for the four heads, about a dozen rows each to start: sphere, torus, Möbius strip,
  helicoid, catenoid, Enneper's surface, Dini's surface, a seashell, the cross-cap, the Roman
  surface, a figure-eight Klein bottle; a vase, a paraboloid, the pseudosphere and Gabriel's horn
  by revolution; a bumpy sphere and real spherical harmonics; a helix, a trefoil, a torus knot
  and Viviani's curve as space curves.
- Each row states `boxes` (`{head: Graphics3DBox, marks: {Polygon3DBox: 1, Line3DBox: n}, roles:
  {Surface: 1, Mesh: n}}`), held in Node. No pixel goldens.
- Sampler tests: the welds and the Euler characteristic above; sphere normals are unit and point
  outward; a non-finite patch leaves a hole and nothing else.
- Browser stories on the software renderer, read from pixels: a sphere's silhouette is a circle
  of the right radius; a torus from above shows the background through its hole; two crossing
  planes each show on their own side (the case the painter fails); a drag changes the picture
  with no resample; twenty surfaces on a page use one context.
- The CI contact sheets cover the rows.

### 9.5 Slices

1. **The mesh and the heads**, drawn by the painter: §9.2 whole, the records, the Node tests. The
   pages and the gallery gain spheres and tori at once; rows whose surface crosses itself wait
   for slice 2.
2. **The WebGL backend** (§9.3) for every 3-D head, with the stories; the self-crossing rows come
   in; `ComplexPlot3D` moves onto it.
3. **Surface options** (row 4) are §10.6's slices 1 and 4: `ViewPoint`, `Mesh` in full with
   `MeshFunctions` and `MeshShading`, `RegionFunction`, `PlotRange` cutting, `Lighting`. Whichever of
   §9.5 slice 1 and §10.6 slice 1 is built first writes the mesh-line code; the other reuses it.
4. `ContourPlot3D`, `RegionPlot3D`: a design of their own (marching a field in 3-D).

### 9.6 Decisions (2026-11-28: every lean accepted)

1. **Shared context, copied to a 2-D canvas**, not a context per plot. It costs a copy per frame
   and buys a page with any number of surfaces.
2. **Existing 3-D plots become lit.** Once slice 2 lands, `Plot3D` and `ListPlot3D` are shaded
   from normals over their present colors. They look different, and more like Wolfram's.
3. **Mesh lines on by default** for the new heads and for `Plot3D`, as in Wolfram.
4. **`ViewPoint` replaces `Azimuth` and `Elevation` on the heads**, a hard rename, when §10.6
   slice 1 reads it; the box keeps its own fields. What `ViewPoint` means is §10.7's lean 4.
5. **The painter stays as the fallback and says nothing** when it draws a self-crossing surface
   without WebGL.
6. **`Tube` is not in these slices**; it comes with the round primitives of §10, on the same
   mesh builder. Knots are drawn as curves until then.
7. **`ListPointPlot3D` replaces `Type -> "points"`** on `ListPlot3D`.
8. **After slice 2, the three parametric heads default to one lit `PlotStyle` color**, as
   Wolfram's do, not the height gradient. A gradient by `z` is arbitrary on a torus or a Klein
   bottle. In slice 1 the gradient stays the default, because the painter has no lighting and a
   single flat color cannot be read.

## 10. 3-D heads, options and primitives

Status: **accepted** (2026-11-28, every lean in §10.7). Rows 3 and 4 of §2, the part that sits on §9's mesh and drawer: which heads,
what each option means, `Graphics3D` as a value, and what a 3-D figure is without a GPU. §9 owns
the mesh, the sampler and the WebGL backend; where this section names an option §9 already reads,
it states the full meaning and §9's first slice reads the part it lists.

### 10.1 What Wolfram's examples ask for

Counted over the documentation examples of the symbols we map (the frontier collection of
2026-11-24, about 54 thousand examples; a count is the number of examples that use the name).

| head | examples | have |
|---|---|---|
| `Plot3D` | 639 | yes |
| `Graphics3D` | 452 | `Line(points)` only |
| `ComplexPlot3D` | 303 | yes, own element |
| `ListPlot3D` | 207 | yes |
| `BarChart3D` | 178 | yes |
| `ParametricPlot3D` | 94 | §9 |
| `DiscretePlot3D` | 68 | no |
| `ContourPlot3D`, `RegionPlot3D` | 22, 19 | no (§9.5 slice 4) |
| `Histogram3D` | 20 | no |
| `ListPointPlot3D` | 11 | §9 |
| `RevolutionPlot3D`, `SphericalPlot3D` | 7, 4 | §9 |
| `ListLinePlot3D`, `ArrayPlot3D`, `SmoothHistogram3D` | 6 to 7 each | no |
| the 3-D vector heads, `PieChart3D`, `GraphPlot3D` | 4 or fewer each | no |

Two things follow. The heads we already have carry most of the use, so their **options** are worth
more than any new head but `ParametricPlot3D`. And `Graphics3D` is the second most used 3-D head
while we read one primitive of it.

Options, by the examples of a 3-D head that set them:

| option | where | examples |
|---|---|---|
| `Mesh` | every surface head | about 330 on `Plot3D`, 95 on `ListPlot3D`, 31 on `ParametricPlot3D` |
| `PlotRange` | all | about 210 on `Plot3D`; `All` is the commonest value |
| `PlotLegends`, `ColorFunction`, `PlotStyle` | all | 130 to 160 each on `Plot3D` |
| `MeshFunctions`, `MeshShading`, `MeshStyle` | surfaces | about 100, 60, 40 on `Plot3D` |
| `Exclusions` | `Plot3D` | about 90, mostly `None` |
| `PlotPoints` | surfaces | about 80 |
| `RegionFunction` | surfaces | about 60 |
| `BoxRatios` | all | about 60; a triple more often than `Automatic` |
| `Boxed` | `Graphics3D` | about 90, nearly always `False` |
| `ViewPoint` | all | about 40; a triple, or `Top`, `Front` |
| `Lighting` | all | about 40, mostly `"Neutral"` |
| `Filling` | `Plot3D`, `ListPlot3D` | about 45, mostly `Bottom` |
| `ExtentSize` | `DiscretePlot3D` | nearly every example |

`Graphics3D` primitives and directives, by its examples that use them: `Sphere` 95, `Cylinder` 73,
`Polygon` 71, `GraphicsComplex` 68, `Point` 67, `Arrow` 64, `Opacity` 62, `Line` 49, `Cuboid` 45,
`PointSize` 43, `Arrowheads` 35, `EdgeForm` 30, `Tube` 28, `BSplineCurve` 27, `Specularity` 13,
`Cone` 7, the transforms 7 each.

### 10.2 The options, read once

One table, `GRAPHICS_3D_OPTIONS`, as today, read through the one options reader, each option
declared in its head's record and held by the declared-option guard (a declared option changes the
box or is reported). Surface heads are `Plot3D`, `ListPlot3D`, `ComplexPlot3D` and §9's three.

| option | values read | meaning, and what is ours |
|---|---|---|
| `PlotPoints` | `n`, `(nu, nv)` | the sample grid. No `MaxRecursion` yet: the grid is uniform, and the record says so. |
| `Mesh` | `Automatic`, `None`, `n`, `(nu, nv)`, `All`, `Full` | lines of constant parameter, as `Line3DBox` with role `Mesh`. `n` is n lines each way strictly inside the domain, evenly spaced; `All` every grid line of the sample; `Automatic` 15; `Full` the grid of the data on a list head. A line between grid rows is interpolated along the faces. |
| `MeshFunctions` | a list of functions of the head's `ColorFunction` arguments | level curves of each function on the mesh, by marching the faces, in place of the parameter lines. `Mesh -> n` then counts levels. |
| `MeshStyle` | a directive, or one per mesh function | through `lookOf`. |
| `MeshShading` | a list, or a matrix, of directives or `None` | the bands between mesh lines, cycled; `None` leaves a band out (a hole). Faces are split at the lines, so a band's edge is the line. |
| `ColorFunction` | a named gradient, a function | arguments scaled to 0..1 unless `ColorFunctionScaling -> False`: `Plot3D` and the list heads (x, y, z); `ParametricPlot3D` (x, y, z, u, v); `SphericalPlot3D` (x, y, z, θ, φ, r); `RevolutionPlot3D` (x, y, z, t, θ, r). A name is applied to scaled z. Written to `VertexColors`. |
| `PlotStyle` | a directive, or one per surface | the surface's color and opacity when no `ColorFunction` is given; `Opacity` sends it through §9.3's transparent pass. |
| `PlotRange` | `All`, `Automatic`, `(zmin, zmax)`, the triple of pairs | the box. A face outside it is cut at the box, not dropped whole. `Automatic` trims outliers as the 2-D reader does. |
| `ClippingStyle` | `None`, `Automatic`, a directive | what stands where the surface was cut: nothing, or a flat cap. |
| `RegionFunction` | a function of the `ColorFunction` arguments | faces are cut along its zero set; the part where it is false is not drawn. |
| `Exclusions` | `None`, `Automatic`, a list of equations | faces that cross an excluded curve are left out, so a branch cut is a gap and not a wall. `Automatic` asks the interval compile, as §4 does for curves. |
| `BoxRatios` | `Automatic`, `(a, b, c)` | the shape of the box. `Automatic` is true scale and the default of §9's heads; `Plot3D` and the list heads keep our present framing, where Wolfram's is `(1, 1, 0.4)`. |
| `Boxed`, `Axes`, `AxesLabel`, `Ticks`, `PlotLabel` | as the 2-D frame's | the chrome. `Boxed -> False` draws no box edges. |
| `ViewPoint` | `(x, y, z)`, `Top`, `Bottom`, `Front`, `Back`, `Left`, `Right`, `Above`, `Below` | the direction the camera looks from. While the camera is orthographic the distance is ignored, and the record says so. Replaces `Azimuth` and `Elevation` on the heads (§9.6 lean 4); the box keeps its fields. |
| `ViewVertical` | `(0, 0, 1)` | any other value is reported. |
| `ViewProjection` | `"Orthographic"` | `"Perspective"` is reported until the camera has it. |
| `Lighting` | `Automatic`, `"Neutral"`, `None` | §9.3's table of constants gains named rows; `None` is flat color. A list of light sources is reported. |
| `Filling` | `Bottom`, `Top`, `Axis`, a number | walls from the surface's boundary to that height, with `FillingStyle`. |
| `PlotLegends` | `Automatic`, `True`, a list, `"Expressions"` | the color bar for a `ColorFunction`, swatches for several surfaces. |
| `ScalingFunctions`, `Gpu` | as today | unchanged. |

Not read, and reported by the guard when given: `PlotTheme`, `NormalsFunction`,
`TextureCoordinateFunction`, `Texture` in a style, `BoundaryStyle` (until `Mesh` in full lands),
`InterpolationOrder`, `ImageSize`.

### 10.3 `Graphics3D` as a value

`Graphics3D(primitives, options)` becomes what `Graphics` is in §6: a held list read by the same
two readers. `directive` already carries everything a 3-D look needs but `Specularity` and `Glow`,
which are read and kept on the look for §9.3's shader and ignored by the painter. `primitivesOf`
gains a 3-D table beside its plane one, chosen by the head (`Graphics3D`) and not by counting
coordinates.

- **Flat primitives** lower to the box primitives that exist: `Point`, `Line`, `Polygon`,
  `Triangle`, `Arrow` (a line with a cone head sized by `Arrowheads`), `Cuboid`, `Text`,
  `GraphicsComplex` (already the box's own shape, with `VertexColors` and `VertexNormals` passed
  through), `Parallelepiped`, `Tetrahedron`, `Hexahedron`, `Prism`, `Pyramid`.
- **Round primitives** lower to meshes built by §9.2's mesh assembly, called with a grid of points
  and which sides wrap: `Sphere` and `Ball`, `Ellipsoid`, `Cylinder`, `Cone`, `Tube` (a circle swept
  along a polyline or a `BSplineCurve`, by parallel transport so it does not twist), `Torus`. So a
  primitive has welded seams and normals for free, and there is one mesh in the code.
- **Curves**: `BezierCurve` and `BSplineCurve` flatten as in the plane.
- **Transforms**: `Translate`, `Rotate` (angle and axis), `Scale`, `GeometricTransformation` with a
  matrix, applied to vertices and to normals.
- `EdgeForm` and `FaceForm` scope as in the plane; `EdgeForm` on a mesh draws its feature edges
  (a cuboid's twelve, none on a sphere).
- The present `Graphics3D(Line(points), Torus -> …, Closed -> …, Clock -> …)` keeps drawing: `Line`
  is in the table, and the three options, which are ours, stay declared.

Not read: `Inset`, `Texture`, `BSplineSurface`, `InfinitePlane`, `HalfSpace`, the named polyhedra
beyond the five above (they come with `PolyhedronData`, which is not this lane's). An unread
primitive is reported under the figure, as in the plane.

`Show` over 3-D layers (`Show(Plot3D(…), Graphics3D(…))`) merges boxes that share a camera. It is
the 3-D twin of §6.5 and waits for it to be asked for; the frontier shows few such calls.

### 10.4 Thin heads

Each is a rewrite onto a head that exists, with a test holding it to the direct form:

- `ListPointPlot3D`, `ListLinePlot3D`: `Point3DBox` and `Line3DBox` over the data (§9.2 has the
  first).
- `DiscretePlot3D(f, (i, a, b), (j, c, d))`: `f` on the integer grid, drawn as `BarChart3D` draws
  (`ExtentSize -> Full`, the commonest setting) or as stems with points (the default).
- `Histogram3D(pairs)`: bin, then `BarChart3D`.

Not thin, and not in this section: `ContourPlot3D` and `RegionPlot3D` (§9.5), `ArrayPlot3D`, the
3-D vector heads, `SmoothHistogram3D`.

### 10.5 Without a GPU

A 3-D figure is its box. Everything in §10.2 and §10.3 is decided in the lowering and written
into the box (vertices, colors, mesh lines, cut faces), so a host needs only a camera and a way to
draw triangles and lines.

- **Sampling moves to the one sampler** (§7). `plot-sample.ts` gains the surface plan: a 3-D head's
  compiled items, grid and domains, as `figurePlanOf` gives for curves. The element, the Node
  lowering and the prerender call it; the grid code in the 3-D lowering goes.
- **Node** (`example-boxes`) lowers every 3-D example as today, now through that plan, and holds the
  `boxes` shape.
- **Prerender**: the page's first paint of a 3-D example is `graphics3dSvg` of the sampled box at
  the default camera, in the markup, as `plotPreview` does for curves. The element takes over on
  upgrade. A surface that crosses itself is drawn wrongly by the painter for that moment only.
- **Print, and a page without WebGL**: the painter, as §9.3 says.
- **Terminal**: `graphics3dSvg` through the path that already rasterizes a plane figure where the
  terminal shows images; elsewhere a surface is a shaded character grid from a depth buffer the
  size of the cell grid (cheap: it is the box's triangles at 80 by 40), and a `Graphics3D` of
  lines is drawn as lines. `--figure` chooses as it does for plane plots.

### 10.6 Slices

They interleave with §9.5's; each names what it needs.

1. **Options that need no new drawer**, on the present heads: `PlotPoints`, `Mesh` (`None`, `n`,
   `All`), `MeshStyle`, `PlotStyle`, `PlotRange` in full with face cutting, `BoxRatios`, `Boxed`,
   `AxesLabel`, `ViewPoint`, and the surface plan in the one sampler with the prerender's first
   paint. Needs nothing from §9; lands before or beside §9.5 slice 1 and shares its `Mesh` lines.
2. **`Graphics3D` as a value**: the flat primitives, transforms and directives on the painter.
   Needs nothing from §9.
3. **Round primitives and `Tube`**: needs §9.5 slice 1's mesh assembly; reads well only after
   slice 2's lighting.
4. **Surface options in full** (§9.5 slice 3 is this): `MeshFunctions`, `MeshShading`,
   `RegionFunction`, `Exclusions`, `ClippingStyle`, `Filling`, `Lighting`.
5. **Thin heads** (§10.4) and the terminal's character surface.

### 10.7 Leans (2026-11-28: every lean accepted)

1. **`Graphics3D` reads its primitives by the head, in the same readers as `Graphics`**, not in a
   3-D copy of them.
2. **Round primitives are meshes from §9's assembly**, not analytic shapes in a shader. One mesh,
   one drawer; a sphere costs a few hundred triangles.
3. **The height gradient stays the default of `Plot3D` and the list heads**, where z is the value,
   after lighting lands. (The default of §9's three heads is §9.6's lean.)
4. **`ViewPoint` is a direction only** while the camera is orthographic, and `ViewProjection ->
   "Perspective"` is reported, not approximated.
5. **`Plot3D` keeps our framing** where Wolfram's `BoxRatios` default is `(1, 1, 0.4)`; an explicit
   `BoxRatios` is honored.
6. **Faces are cut at `PlotRange`, `RegionFunction` and mesh bands**, not dropped whole. It is more
   code in the lowering and the only way an edge looks like Wolfram's.
7. **The prerender paints 3-D with the painter**, accepting a wrong first frame on a self-crossing
   surface over a blank one.
8. **The terminal draws a surface as shaded characters** where it cannot show an image.

### 10.8 Options whose value is a function

Status: **accepted** (2026-11-28, every lean below); not built. `ColorFunction`, `MeshFunctions` and `RegionFunction` take a function of a
point of the figure (§10.2). This says how one is written, on every head that reads one, the 2-D
field plots included. §9.5 slice 1 reads `ColorFunction` as one string only (a gradient's name, or
the name of one of the head's arguments), and that holds until this lands.

**The trouble.** A plot's own variables are the ones the call names (`u`, `v`). The point's
coordinates (`x`, `y`, `z`, and `r` on a spherical or revolution plot) have no name the user gave,
and the user may have named a parameter `x`. And `parseExpression` refuses a `Function` anywhere,
so Wolfram's own spelling cannot be typed.

**One spelling, with a way out.** §5's decision 4 stands and becomes the rule for all three options
on every head:

1. **An expression over names** is the primary form: `RegionFunction -> (x^2 + y^2 < 9)`,
   `MeshFunctions -> [z, x + y]`, `ColorFunction -> Hue(z)`. The names it may use are the plot's own
   variables, as the call wrote them, and the head's coordinate names where the call left them free:

   | head | the call's names | coordinate names | a `Function`'s arguments, in order |
   |---|---|---|---|
   | `Plot3D`, `ListPlot3D`, `ComplexPlot3D` | its two variables | `z` | x, y, z |
   | `ParametricPlot3D` | its one or two parameters | `x`, `y`, `z` | x, y, z, u, v |
   | `SphericalPlot3D` | its two angles | `x`, `y`, `z`, `r` | x, y, z, θ, φ, r |
   | `RevolutionPlot3D` | its variable, and its angle if named | `x`, `y`, `z`, `r` | x, y, z, t, θ, r |
   | `ContourPlot`, `DensityPlot`, `RegionPlot` | its two variables | `z`, the field's value | x, y, z |

   A name the call uses for a variable means that variable. On `ParametricPlot3D((…), (x, 0, 1), (v, 0, 1))`
   an option's `x` is the parameter, and the coordinate is out of reach by name. That is not an
   error and is not reported: it is what the expression says.
2. **A `Function` is accepted**, and binds by position, in Wolfram's order (the last column):
   `ColorFunction -> Function(Hue(c), a, b, c)` colors by the third argument whatever the call's
   names are. It is the way out of a clash, and what a Wolfram input transpiles to. A `Function`
   with fewer parameters takes the first ones.
3. **`parseExpression` lets a `Function` through in one place**: as the value of an option its
   enclosing head declares, or an entry of that value when it is a list (`MeshFunctions`). It
   already knows the declared options (`optionsOf`). Anywhere else a lambda stays refused.
4. **Bound names are bound.** Inside such an option's value, the head's coordinate names and a
   `Function`'s parameters are not free: they are not wildcards, and a `Manipulate` infers no
   control from them. One helper says which names an option's value binds on a head, and the
   reader, the control inference and the compile all ask it.

**What a `ColorFunction` returns.** By what its value is:

- a **string** is a gradient's name, applied to the head's default argument (z on a surface), and
  nothing else;
- an expression or `Function` whose value is a **color** (`Hue(…)`, `RGBColor(…)`, `GrayLevel(…)`,
  `Blend([c1, c2], t)`, a named color) is that color;
- one whose value is a **number** is placed on the head's default gradient, clamped to 0..1;
- `ColorData("Magma", t)` places the number `t` on the named gradient. Wolfram writes
  `ColorData["Magma"][t]`, which Epsil has no call syntax for; the two-argument form is ours, and
  the Wolfram transpiler writes and reads the curried one.

**The argument-name string goes.** §9.5 slice 1 reads `ColorFunction -> "u"` as "color by the
argument the table calls u", whatever the call named it, and `Plot` reads `ColorFunction -> "x"`
the same way. Beside the expression form that is a second way to say one thing, resolving names
by another rule: on a call written with `(s, t)` the string `"u"` would work where the expression
`u` does not. So when this lands the string form is removed, by hard rename in the same slice, on
the 3-D heads and on `Plot` alike: `ColorFunction -> "x"` becomes `ColorFunction -> x`, and the
rows that use it are rewritten.

Arguments are scaled to 0..1 over the figure unless `ColorFunctionScaling -> False`, as §10.2
says; `MeshFunctions` and `RegionFunction` always get them unscaled, as in Wolfram.

**One reader.** `regionFunctionOf` (the field plots') becomes the shared reader of a
function-valued option: given the option's value and the head's name table, the body and the
names it is over, in order. The field plots, the 3-D heads and the per-pixel shader's margin all
call it, and the compile of the body is the one a plot's own expression gets.

**Where it lands.** With §10.6 slice 4 (surface options in full), as its first part: the parse
rule, the name table, the shared reader, and the field plots moved onto it. `ColorFunction` on
§9's heads gains the expression and `Function` forms in the same slice.

**Leans (2026-11-28: every lean accepted)**

1. Expression over names first, `Function` accepted and positional; one rule for the three options
   on the field plots and the 3-D heads alike.
2. On a clash the call's name wins, silently; a `Function` reaches the coordinate.
3. `parseExpression` admits a `Function` only as a declared option's value.
4. A `ColorFunction` may return a color or a number; `ColorData(name, t)` names the gradient for a
   number.
5. The coordinate names are `x`, `y`, `z` and `r`, in English letters; an angle the call did not
   name is reached only by position.
6. A string is a gradient's name only. The argument-name string (`"u"` on §9's heads, `"x"` and
   `"y"` on `Plot`) is removed in the slice that lands this, a hard rename to the expression form.

**`Reverse` goes with it (ruled 2026-11-30).** The option `Reverse`, which flips the color scale on
`ArrayPlot`, `DensityPlot`, `Plot` and `ComplexPlot`, shares its name with a head, and a name is a head
or an option, never both. It is retired by codemod, with no alias, when this section is built: a
reversed gradient is written in `ColorFunction`'s own value, in whatever form Wolfram spells it
(checked on a kernel first; `ColorData(("Viridis", "Reverse"))` is one candidate). Retiring the
argument-name string frees the pair form for it.

## 11. How a vector field's arrows are scaled

Status: **built** (BL-664, #1513; accepted 2026-11-28). Row 5 of §2, the part that decides what a
`VectorPlot` looks like by default.

**The trouble.** An arrow's length and its color were both |F| over the largest |F| on the sample
grid, and an arrow under 0.4 px was dropped. One sample near a pole sets the largest, so the rest
of the field is dots, and the color ramp is spent on that one sample. A dipole, the van der Pol
field and a predator-prey field all drew as almost nothing.

**The default: one length, magnitude in color.**

- `VectorScaling -> None` is the default: every arrow is the same length, about nine tenths of its
  cell, and shows direction; magnitude is read from color. It is how Wolfram's `VectorPlot` draws.
- `VectorColorFunction -> Automatic` is the default: |F| on the gradient, whose top is the 95th
  percentile of |F| over the samples and not the largest, so a pole takes the top color and the
  rest of the field still spans the ramp. `VectorColorFunction -> None` draws one color. A
  gradient's name picks the ramp, as `ColorFunction -> name` still does.
- `VectorScaling -> Automatic`: length proportional to |F| up to that same cap, full length past
  it, and never under a fifth of full, so a slow region still shows its direction.
  `VectorScaling -> "Linear"` is strictly proportional to the largest, the old drawing.
- `VectorPoints -> n | (nx, ny)` is the arrow grid, and `StreamPoints -> n` the seeds of a
  `StreamPlot`; `N` stays read on both.
- A zero vector draws nothing in every mode: it has no direction.
- `StreamPlot` and the two list heads take the color rule and nothing else.

Every existing `VectorPlot` drawing changes with the default, and their records' arrow counts with
it, since no arrow is dropped for being short. The rows held out for this (dipole, van der Pol,
predator-prey) come back with it.

## 12. A mark colored from a gradient keeps contrast with the page

Status: **built** for the plot and chart drawers (BL-673, #1516; accepted 2026-11-28). The color bar beside marks is
BL-673d (#1525). Not reached yet: the 3-D painter's gradient-colored points. The per-pixel
shader needs nothing: it draws only implicit curves and region edges, in series colors, which the rule
leaves alone; level lines on the gradient are always drawn by the box.

**The trouble.** A gradient runs from a dark end to a pale one. A thin mark drawn in the dark end is
lost on a dark page, and one drawn in the pale end is lost on a light page. With a vector field's
magnitude carried by color alone (§11), the weak part of a field with a pole is nearly all at the
low end, and in the dark theme it is faint. Low bars colored from "Magma" vanish the same way, and
so do the lowest lines of an unfilled contour plot.

**Why the box cannot fix it.** One box serves both themes, and its colors are resolved when it is
built. The terminal reads them as channels, and the records' shapes hold them. So the box keeps
the gradient's own color.

**The rule.**

- The box says which of a mark's colors are values on the plot's gradient.
- The SVG drawer writes such a color mixed a fixed share toward the page's foreground
  (`color-mix` with the foreground variable the plot's chrome already uses). On a dark page that
  lifts the dark end, on a light page it deepens the pale end, and the middle moves little. The
  share is one named constant, judged on the contact sheets.
- The terminal, and any host without a page, draws the gradient's own color.
- **Marks, not areas.** It applies to arrows, streamlines, unfilled contour lines, points, curve
  segments colored by `ColorFunction`, and bars colored from a gradient. A density raster, a filled
  contour band and a region's fill are areas: their color is the data, and they stay plain.
- **A legend follows what it explains.** A color bar beside marks is drawn with the same mix,
  through the same helper, so it cannot drift from them; beside an area it stays the plain gradient.
  `PlotLegends -> Automatic` (or `True`) asks for the bar on `ContourPlot`, `ListContourPlot`,
  `VectorPlot`, `StreamPlot`, `ListVectorPlot` and `ListStreamPlot`, as it does on `DensityPlot`:
  - beside contour lines it is the whole gradient from the least sampled value to the greatest, the
    scale each line's color is read on;
  - beside filled bands it shows each band at its own height, so unevenly spaced `Contours` read true;
  - beside arrows or streamlines it runs from 0 to the color cap (§11), above which every mark is the
    top color; a field drawn in one color (`VectorColorFunction -> None`) has no bar.

  The box says whether its bar keys marks, and only the bar's two ends are numbered, as on `DensityPlot`.

- **A bar is bounded.** A bar colored from a gradient also gets a hairline outline in the page's
  foreground. A gradient that ends in black (Magma) leaves its lowest bar the color of a dark page
  even after the mix, and a filled bar, unlike a hairline, can carry an outline.

Set aside: a gradient per theme (the box would have to know the theme); using only the middle of
the gradient (its low end is still dark, and the range shrinks everywhere); an outline in the
foreground for every mark (no help to a hairline arrow; bars take one, above); a mix toward gray (washes the whole gradient).

The 3-D painter's points colored by a `ColorFunction` take the same rule when the 3-D files are
free.
