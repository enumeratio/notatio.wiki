# A small engine, and a site that only pays for what it uses

> **Speculative design.** Open, not settled — thinking and proposals, not shipped behavior. See [[Roadmap]] for what's in flight.

Status: **speculative** (2026-09-29). Two problems with one cause. `<Head>` tags in prose
([[Speculative Prose Pipeline|Speculative-Prose-Pipeline]] step 3) should evaluate at build and in the browser alike, which
today means loading every package. And the site build takes seven minutes, and every page
ships seven megabytes of script, because every page is built against, and preloads,
everything. The fix for both is an engine whose core is small and which loads the rest per
expression, from what the expression actually uses.

## 1. Where the build goes (measured)

From main's CI run on 2026-09-29 and one local experiment:

| | |
| --- | --- |
| Library dists (`pnpm -r run build`) | ~21 s |
| Site: client + server bundles | 419 s |
| Site: rendering 2,154 pages | 17 s |
| Site with 10 symbol pages instead of ~2,000 (local) | bundling still 334 s |
| Output | 393 MB: 330 MB of it reference HTML, 47 MB assets, 31 MB of JS in 4,494 files |
| What every page preloads | 45 modules, 7.2 MB (the theme chunk alone 5.6 MB, 1.6 MB gzipped) |

What that says:

- **The page count is not the cost.** With ten symbol pages instead of two thousand, bundling
  still took five and a half minutes (on a laptop, against seven on CI for all of them).
  Bundling the shared code is the cost: compute-engine (core 3.3 MB, integration rules
  6.7 MB, compile 1.7 MB, minified), every symbol package, MathLive, KaTeX, AsciiMath,
  Mermaid, bundled once for the client, again for SSR, and again for the session worker. All
  of it through VitePress 1's vanilla Vite 5 and Rollup, not the Rolldown the rest of the repo
  builds with.
- **The site bundles package sources, not dists.** `config.mts`'s `srcAliases` point every
  `@enumeratio/*` import at `src/*.ts`, so dev never reads a stale dist; the price is that
  the site build re-transforms and re-bundles all 7 MB of package TypeScript that the 21 s
  dist build already produced.
- **The theme carries the engine.** The theme chunk, preloaded on every page including the
  home page, contains compute-engine and its integration rules, AsciiMath, and the
  preloads for all of Mermaid's diagram types. A page with no live cell pays for all of it.
- **Every reference page loads the whole reference.** `virtual:reference-entries` is one
  6.9 MB chunk of every entry, which each symbol page imports to show one.
- **Every page inlines the page map.** VitePress puts its hash map of all 2,154 pages
  (116 KB) into every HTML file, about 250 MB of the 393 MB output. `metaChunk: true` moves
  it to one shared file.

## 2. The engine: a small core, the rest resolved per expression

The manifest already knows every head without loading code: its signatures, attributes,
and the package that declares it ([[Manifest]]). Definitions are Epsil, so what a
definition refers to can be read off it. That is enough to resolve an expression's code
from the expression:

1. **Parse** to an AST: extended MathJSON, with prose boxes around it where it came from
   markdown (a `<Head>` tag, a `${…}` hole).
2. **Collect** the heads the AST uses.
3. **Close** over them: each head's declaring package (manifest), each package's declared
   dependencies (declare order: residues ← numerals ← number-theory), and the heads each
   definition's body uses, transitively. The closure is a list of packages, in order.
4. **Load and declare** those packages into a core engine (compute-engine plus boxes, the
   manifest and the declaration machinery), then evaluate.

The same resolver runs at build, in Node, and in the browser, where each package is a
dynamic chunk: a page imports what its expressions need and nothing else. The session
worker does the same per notebook. A page with no expressions loads no engine.

What makes this harder than it sounds:

- **Global effects.** Some packages change more than their own heads: they override a
  native head (the manifest's `overrides`), hook canonicalisation (Multiply's
  `InvisibleOperator` seam), extend `Element` or LaTeX parsing, or register samplers. The
  manifest has to mark these, and the resolver loads a marked package whenever an expression
  uses a head it touches; the few that touch everything belong in the core.
- **Heads reached only at run time.** A rewrite rule or a random sampler can produce a head
  the AST never named. Such a package declares what it can produce, in its record, so the
  closure includes it; failing that, evaluation that meets an unloaded head can load it and
  resume, where evaluation is async (the browser, the worker), but not in a synchronous build
  step.
- **Which heads can stand in prose.** A tag's closure has to resolve before evaluation. So at
  first only heads whose closure is static may be outer wrappers, and the manifest can say
  which: the rest are an error at build, not a surprise at run time.

Build-time evaluation then costs only the closures the pages' tags need, loaded once per
build in Node, not bundled at all: SSR can import packages from their dists.

## 3. Splitting the build

The engine is one half. The other is not bundling what a page doesn't use, and not
re-bundling what's already built. In rough order of payoff over effort:

1. **`metaChunk: true`**: a config line; the output drops by about 250 MB. Doesn't touch
   build time.
2. **Engine out of the theme.** Nothing on a static page needs compute-engine; the elements
   that do (cells, outputs, plots) import it on first use. This is the lazy engine's first
   consumer and cuts every page's preload to the framework plus KaTeX.
3. **Per-page reference data.** A symbol page gets its entry through its route's params (or a
   JSON file per head), not the 6.9 MB chunk of all of them.
4. **Mermaid on demand**: its diagram types load when a page has a diagram, not preloaded on
   every page.
5. **The site on Rolldown.** VitePress 2 builds with Rolldown-Vite; the repo already does.
   Likely the largest single cut to bundling time, at the cost of an alpha VitePress.
6. **Packages as built artifacts, not sources.** Build the site against the packages'
   dists, which are already built and cached (the `vp` task cache knows when a package's
   inputs changed), and keep `srcAliases` for dev only. A change to the analytic package then
   rebuilds that package's dist and re-bundles the site against it, but no other package's
   TypeScript is transformed again. A stale dist becomes a cache problem, which the task
   graph already solves, rather than a correctness one.
7. **Heavy pages apart.** The `explore/` rigs, the worksheet and the bench viewer are apps,
   not documents. They can build as separate Vite entries (or a separate site) that the docs
   link to, so the docs build doesn't bundle WebGPU portraits, xterm or the benchmark data.

Items 2 to 4 and 6 are also the runtime win: the same splitting that makes the build
cheaper makes a page load what it shows.

## 4. Order

1. `metaChunk`, Mermaid on demand, per-page reference data: small, measurable, no design.
2. The resolver over the manifest, with global-effect marks, in `@enumeratio/engine`; the
   theme drops its static engine import, elements resolve on first use.
3. `<Head>` tags in record prose evaluated at build through the resolver (prose pipeline
   step 3), then in the browser the same way.
4. The site on VitePress 2 / Rolldown, built against dists; the heavy apps split out.

## Open

- **What's in the core.** compute-engine and boxes certainly; the manifest and the declare
  machinery; which of our overrides of native heads are universal enough to live there.
- **Where closures come from.** Computed at build from the manifest and the Epsil
  definitions (a generated table, checked by a drift test like the manifest's), or at
  resolve time. The table is cheaper at run time and reviewable.
- **Async evaluation.** Load-and-resume on an unloaded head needs evaluation to be
  interruptible; compute-engine's evaluate is synchronous. The build can't rely on it.
- **VitePress 2.** Alpha as of this writing; worth a spike to measure before committing.
