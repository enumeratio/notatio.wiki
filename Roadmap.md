# Roadmap

_As of 2026-10-02._ This page is a map of open projects and open questions, organized by
area, each with a one-line status. It is **not** the list of missing heads, statistics or
examples — those are generated and committed in the repo, and they are the source of
truth for "what's missing" (see [Where to look for work](#where-to-look-for-work) below).
If an item here is done, it should come off this page; a roadmap with finished items on it
is how a roadmap stops being read.

Status values: **idea** (a shape, no plan), **designing** (a doc or proposal exists,
undecided or unbuilt), **in flight** (a lane, PR or phased build under way), **done**
(landed — kept here only when the area has more to do).

## Engine & upstreaming

- **`FullSimplify`** — idea. The most-used head in the Wolfram frontier with no answer here.
- **The `Function*` property family** (`FunctionDomain`, `FunctionRange`, `FunctionInjective`,
  `FunctionMonotonicity`, `FunctionSingularities`, ...) — idea. Individually small,
  collectively the largest coherent block on the Wolfram frontier; none of it exists yet.
- **`HarmonicNumber`-shape audit** — in flight. A recurring check
  (`census/src/head-map-audit-data.ts` `HEAD_MAP_AUDIT`, `vp node packages/census/scripts/audit-head-map.ts`)
  for heads the head map claims and the transpiler emits but the engine doesn't actually
  evaluate; a guard test refuses new undeclared rows.
- **Upstream candidates** — ongoing. What we've asked for is compute-engine's
  [issues by enumeratio](https://github.com/cortex-js/compute-engine/issues?q=author%3Aenumeratio);
  what we carry until it ships is `packages/ce-patches/`. Each draft is signed off before
  posting (see [[Lanes]]).
- **Equality and `SameTest`** — idea. compute-engine has `IsSame` (structural, doesn't
  evaluate its arguments), `Same` (evaluates, variadic) and `Equal` (compares lists whole,
  threads a scalar against a list). Wolfram has `SameQ`, `Equal`, and a `SameTest` option
  (`VerificationTest`, `Union`, `DeleteDuplicates`, `Gather`) taking a binary predicate, used
  for "within tolerance" and, with a canonical form, "equal up to". Align ours with that, and
  decide whether a named equivalence or tolerance head (`Almost`?) earns its place. See
  [[Speculative Options Restrictions and Orders]] §6.
- **Epsil reads a bare `e` or `i` as a constant** — designing, raised with compute-engine.
  A hand-written example can't use either as a variable; until it's settled upstream, rows
  rename them (`k`), and farmed rows are renamed at the Wolfram boundary (#518, #541). See
  [[Foreign Names|Speculative-Foreign-Names]] §4.
- **Declaration order is load-bearing** (BL-13) — designing. Which head-overload wins
  currently depends on package declaration order (`declareMaps` vs. `declareDomainPlurals`);
  the fix makes winners explicit via a golden test now, and specificity-based overload
  insertion later. Owner: coordinator A with the Protocols session (engine and structures);
  proposed, scheduled before the combinatorics migration's step 6.

## Naming & namespaces

- **Numerals as polynomial-like domains** — idea. Represent a numeral as a structured
  object rather than a digit list, so factoradic (the Lehmer code) and the combinatorial
  system (subset unranking) become mappable onto the structures they secretly are. See
  [[Speculative Symbols]].
- **`modular` package normalization** — idea. 34 heads, heavily prefixed (`Form*`,
  `Modular*`), several named for their implementation rather than the mathematics, and no
  Wolfram counterpart to align against. See [[Speculative Symbols]].
- **Numeral system renames** — in flight. Decided (option A, 2026-09-25); renames are being
  executed. See [[Speculative Numeral Naming]].
- **Packages installed, enabled per scope** — idea (the maintainer, 2026-10-01). A kernel
  knows every installed package's heads, notation and metadata; a scope enables the ones it
  wants, and only there do their short names resolve and their notations parse and print.
  Number systems become packages switched on and off, and notation conflicts surface when two
  are enabled together. The per-scope half of the host catalogue in
  [[Kernels and Front Ends|Speculative-Kernels-and-Front-Ends]] §2, and the context path of
  [[Namespaces]] §4 with notation riding along. compute-engine fixes its LaTeX dictionary at
  construction, so the first build parses with everything and filters by scope; dictionaries
  per scope go on the upstream pile. First case: hypercomplex units (needs `Unit`, below).
  Units generally go the same way: packages introduce or depend on dimensions, units and unit
  notation, rather than compute-engine's physical unit table being global. One notion of
  dimension (a grading group) covers both physical units (untwisted, a scale per dimension;
  affine and log units as charts) and algebraic ones (the hypercomplex twisted grading). A scope
  enables a set of unit systems over disjoint dimensions, SI or Gaussian or Planck for the
  physical ones. See [[Units and Dimensions|Speculative-Units-and-Dimensions]].
- **The enumeratio/notatio name split** — in flight. `enumeratio` is the symbol definitions
  and their evaluation; `notatio` is the notebook, explorer and tools around them. Package
  and folder names don't all say so yet; renaming waits for a quiet moment, one at a time
  (see [[Component Naming]] for how the last one went).

## Syntax, vdom & docs

- **A canonical form for the `<Head>` syntax** — designing. Which arguments lift to named
  attributes, how attributes are ordered, and when atoms take the short spelling, so markup
  and MathJSON map one to one. See [[Speculative Vdom Canonical Form]].
- **Writing more of the docs in enumeratio's own terms** — idea. Builds on the canonical
  `<Head>` form above. See [[Speculative Docs in Enumeratio]].
- **Prose through the engine** (BL-8, folds in "notatio prose islands") — in flight. Record
  prose reads into prose boxes and renders with KaTeX at build (#409); every typeset formula,
  example cells included, is KaTeX, with MathLive only to edit (#416). Next: guides onto the
  same renderer, holes filled by the page's environment, `<Head>` tags evaluated in prose.
  See [[Speculative Prose Pipeline]].
- **A small engine, resolved per expression; a site that pays for what it uses** — designing.
  An expression's heads, closed over the manifest and their Epsil definitions, name the
  packages to load, at build and in the browser alike; the site stops preloading the engine on
  every page and stops re-bundling package sources. Measured: 419 s of the 439 s site build is
  bundling, and every page preloads 7.2 MB. See [[Lazy Engine|Speculative-Lazy-Engine]].
- **Overloads as data** — designing, for review. A package's extension of another's head (278
  `wrapOperator`, 59 `widenSignature` sites) becomes a row in a per-head dispatch table:
  triggered by a carrier operand (`on: ["Adele"]`) or by type, ordered by specificity and the
  record's `overrides`, never by declare order. Fixes the resolver's two clobbers and lets
  arithmetic stop pulling in most of the math. See [[Overloads as Data|Speculative-Overloads-as-Data]].
- **Foreign names: shadowing at every format boundary** — designing. Each system we read
  from or write to has globals (Wolfram's `N`, `D`, `C`, `E`, `I`; Python's builtins and
  keywords; whatever a lane imports; most of Sage), and a variable crossing into a system where
  its name is a global is silently captured. Today only Wolfram's `e`/`i` are handled, inbound
  (#518); Wolfram emit passes free names through, and the code lanes are unaudited. The fix
  lives in each format package, not in symbols: a generated reserved set per language, a rename
  pass both ways, and the inverse map applied to the answer, so every symbol's spelling
  (registry ones included) goes through it without knowing. See
  [[Foreign Names|Speculative-Foreign-Names]].
- **MakeExpression: boxes read back as expressions** — idea. MathML and AsciiMath input reach
  an expression through the boxes' LaTeX and compute-engine's parser (`boxesToExpression` in
  `@enumeratio/formats`), which loses what LaTeX can't say and trips on notation CE reads
  differently. A reader from boxes straight to MathJSON (Wolfram's `MakeExpression`, the
  inverse of `makeBoxes`) replaces that seam, and is exact for our own output wherever the
  boxes carry their expression. See [[Boxes]].
- **AsciiMath through boxes** — idea, after MakeExpression. AsciiMath is read by asciimath2tex
  into TeX today; a reader onto boxes (the symbol table is linear.ts's) would put it on the
  same path as MathML and give us the dialect to control.

- **StandardForm in the terminal, and forms per environment** — idea. The CLI maps
  `standardform` to InputForm because a terminal can't typeset boxes, but it can do a lot:
  Unicode, script characters, colour, weight, sometimes a second line. StandardForm there
  should be an enriched text rendering of the same boxes (OutputForm, plus styling and 2D
  layout where the terminal allows), and the alias lifted. More generally each form should
  say what it becomes in each [[Rendering Environments|Rendering-Environments]] environment
  (web, print, tty, pipe, compact); the forms table on [[Syntax and Formats|Syntax-and-Formats]]
  is the start of that.
- **Render-environment symbols: `ClientOnly` and its kin** — idea. VitePress's `<ClientOnly>`
  renders nothing at build, only once scripts run; as our own symbol it's a condition on the
  render environment, for an expression or part of one, delegating to VitePress there. Its
  kin: containers (tip/warning: `Framed`/`Panel` styles), `details` (`OpenerView`), code
  groups (`TabView`), `Badge`. See [[Rendering Environments|Rendering-Environments]].
- **Survey related ecosystems for common components** — idea. VitePress, MDX, Observable,
  Jupyter and Quarto, Wolfram notebooks, Typst and Pluto: which components and semantics they
  share (callouts, tabs, disclosure, client-only, transclusion), and the threads common to them.
- **Notebooks export as `.ipynb`** — idea. An opt-in export of a notebook or transcript, with a
  render target (a `github` preset), on the multipart output writer every file format shares.
  See [[Kernels and Front Ends|Speculative-Kernels-and-Front-Ends]] §9.

## Evaluation & testing infrastructure

- **Epsil definitions everywhere, compiled** — in flight (#415, #422). Every definition
  (maps and statistics; collection families under way) is Epsil; hand-written TypeScript is never
  an input. Fast paths are the compiler's output:
  - **At run time:** compute-engine's JavaScript compiler, typed from the carrier's shape,
    cached, memoized by value, interpreter as fallback (#422; 10 of 35 map definitions compile
    so far).
  - **Ahead of time:** statistics compile at build time into plain JS with each definition's
    hash (#430; 66 of 84). Maps next. Upstream ask: export the compiled-code runtime helpers.
  - **Findings so far** (nightly timing table against the hand kernels): linear statistics are
    within 2–5× (allocation per `Range`/`Filter`; loop fusion would close it), `Inversions` ~40×,
    and `CycleCount` is super-linear as defined, which is the definition to fix.
  - **Collection families** (#491): a family is its count, unrank, rank and membership in Epsil,
    its kernel built per engine (`kernelOn(ce, family)`): compiled while the fiber's count is a
    safe integer, the interpreter's exact integers past it; ahead-of-time code hash-checked like
    the maps. Pilot: the permutation families (SymmetricGroup, KPermutations, Signed, Cyclic,
    Colored), a few times slower than their TS kernels on 0.141. Involutions and Derangements
    wait for 0.142 (list-accumulator folds); the other areas follow, one PR each, via lanes.
    CE bugs found: `Floor` of a big rational rounds through a double; `Length`/`At` on
    `At(x, i)` of a `list<list<…>>` won't compile.
  - **Local mutation, walled off** — (a) shipped: compute-engine 0.143 (#386) compiles
    `ReplaceAt` and updates a fold's list accumulator in place when the step only rewrites it.
    The completion tables now build in place (#593), 1.1–3× faster; the unrank state still copies
    because its completion folds read the prefix inside lambdas (follow-up on #386), and a
    hand-patched in-place version gained nothing at n ≤ 18. What's left of the gap to the TS
    kernels is codegen (closures per element, per-call guards). (b), a scoped transient block,
    waits until something needs it: Burau, Bareiss, the diagram algebras.
  - **Verification:** the old hand kernels become the reference: exact agreement, and timings
    over sizes spanning orders of magnitude (small in the standard run, large nightly).
  - **Unblocking the compiler:** `["Typed", …]` annotations in definitions, list membership,
    self-recursion, and our own heads inside a body. Upstream (drafted with the CE upstream session): a `Range` codegen
    capture bug, `IndexOf` answering "not found" for operands it can't see into, and inferring a
    fold accumulator's type from its init and body (a `Typed` annotation isn't trusted today),
    which blocks most of what doesn't compile.

- **Controlled evaluation for our own test suites** — idea. An isolated evaluation process
  with per-test `TimeConstraint`/`MemoryConstraint`, the way the oracle scans are already
  capped today. See [[Speculative Evaluation]] (note: this doc's own provenance line points
  at a `design/evaluation.md` that no longer exists at the top level — possibly folded into
  [[Computation]]).

## Graphics, rendering & scenes

- **Native rendering: boxes on mobile, without web components** — idea (the maintainer,
  2026-10-06), research only for now. This is general layout, not math layout: boxes, generic
  graphics and the vdom as a semantic markup useful well beyond mathematics (structures,
  tables, rich and interactive text, agent-facing documents), what HTML set out to be. Realize our standard boxes natively, e.g. on
  NativeScript (perhaps nativescript-vue) or React Native, with no lit elements involved. The
  target environments and their dependencies differ too much for one renderer, so each gets
  its own boxes-based primitive library (web components, TUI, native), and our generic
  components target boxes so that every environment renders something decent. Downstream
  libraries get a mechanism for per-environment hooks and hints to tweak the rendering. The
  best-effort TUI rendering keeps improving in the meantime, and new controls and options are
  defined with every environment in mind. A spike is planned; see
  [[Speculative Native Rendering|Speculative-Native-Rendering]],
  [[Rendering Environments|Rendering-Environments]] and [[Boxes]].

- **Scenes** — idea. Wolfram's `GeometricScene` (a scene solved from its constraints) as the
  right generalization for more than synthetic geometry: every display we draw into (plot,
  worksheet, 3-D view) as a scene with its own coordinate system and camera, and the
  projective geometry over Cl(p,q,1) as `ProjectiveScene`. The unified-rendering
  speculation ([[Speculative Graphics and Space]], [[Speculative Rendering Environments]])
  should be rewritten in those terms.
- **Site build: heavy packages can't be split into lazy chunks** (BL-12) — idea, open.
  `frontend`, `compute-engine`, `boxes` and `formats` are imported both dynamically and
  statically across `components/src`, so Rollup keeps them eager; real gains need narrowing
  the eager surfaces (type-only/lightweight entry points), which would cut shipped page JS
  more than build time. Owner: B (web), with the package owners.

## Collections & data model

- **Each area owns its carriers; Plausible as symbols** (#401 / #402) — designing, in
  flight (lane A-80). Re-layers the combinatorial packages so a carrier sits beside its
  families, statistics and maps, then re-expresses Plausible as a composition of heads over
  those typed values. Nothing built yet; sequenced after #401 and after A-78 finishes typing
  the remaining families. This is the design behind the #402 migration (collections and
  domains merging into `@enumeratio/combinatorics`, retiring the standalone `domains`
  package). See [[Speculative Combinatorics Layering and Plausible]].
- **`CombinatorialStat`/`CombinatorialMap`: statistics and maps live on their collection**
  — in flight. Signed off; phases 1 and 2 built. See [[Speculative Statistics and Maps]].
- **Statistics and maps as fields of a collection's elements** — designing. FindStat's whole database (1997 statistics,
  336 maps) as data and oracle; fields listed on their collection, resolved by carrier type across libraries; the
  catalogue-only stubs retire. See [[Speculative Statistics as Fields]].
- **Carriers, collections, orders, restrictions and options** — designing. The vocabulary
  (carrier set, carrier, collection, representation, restriction), orders as first-class
  (implied or chosen; siblings for distinct orders), grading and filtration, species, and
  when an option is an option vs a separate carrier. See
  [[Speculative Options Restrictions and Orders]].
- **Restrictions: what's left** ([[Speculative Restrictions]]) — designing.
  - **Named restriction heads as aliases of `Restricted`**: `Derangements(n)` as
    `Restricted(SymmetricGroup(n), …)` that resolves to the fast collection. Open: how a
    restriction's predicate is matched to its named collection, and where the alias table lives.
  - **The other permutation classes**: Separable, NonCrossing and Vexillary are completion counts
    in Epsil (Vexillary over a 2^(n+1) state table cached per n). Baxter and Smooth have exact
    counts worked out (measured ~n⁵ and 2.09ⁿ states) but still filter all n! in TS; porting them
    means building reachable states by folds a layer at a time. Simple has none known. See [[Speculative Restrictions]] §5.
  - **Completion-count speed**: landed. Tables cached per params (#600), a `taken` list and an
    opt-in prefix state (#634); numbers on [[Epsil-Kernel-Performance]]. What is left per call is
    list copies and O(n) free-value counts in compiled code.
  - **Fast paths, not retirement.** A hand-written TS kernel stays as a cross-verified fast
    path the host prefers while the fiber has at most 2^31 members (`EpsilFamily.fast`, #622;
    `tests/fast-kernels.test.ts` holds it to the Epsil definition), until compiled Epsil is at or
    near parity with it. Today a fast family runs 2–300× faster than its Epsil alone. Open: a
    record field saying which heads have one (BL-82), and making the TS kernels exact to 2^53 so
    the limit can rise.
  - **Wasm kernels** — idea, not measured. Compile a family's hand-written kernel (or its Epsil
    definition, if compute-engine's compiler or ours gains a wasm target) to WebAssembly, under
    the same agreement contract as `fast`: same order, held to the Epsil definition by the same
    test, preferred while it answers, falling through to compiled Epsil past its range. Wasm has
    native 64-bit integers, which would lift the 2^31 limit toward 2^63 without BigInt; the open
    questions are the compiler path (a compute-engine target, or a separate toolchain such as
    Rust or AssemblyScript with a build step per library), how a wasm kernel ships and loads
    lazily, and whether per-call crossing cost eats the gain for the small fibers most calls see.
    A spike on one family (say DyckPaths) against the `fast` TS kernel would answer that first.
- **A function repository** — idea. Symbol definitions should keep growing without the core
  packages growing with them — the model is Wolfram's Function Repository
  (`ResourceFunction["Name"]` resolving through a registry to a lazily-loaded definition
  carrying its own examples and tests). [[Namespaces]] §3 has the `ResourceFunction`
  analysis; [[Speculative Namespaces]] has the lazy-context idea it leads to. Nearly every
  catalog addition, including the combinatorics areas above, is a candidate for the
  repository rather than core. The registry side (static index, Epsil definitions as data,
  pinning, examples as the install check) is designed in [[Lazy Engine|Speculative-Lazy-Engine]] §3.
- **enumeratio as a registry of libraries; census as its crawler** — idea (the maintainer,
  2026-10-02). End state: a thin core plus glue, with the mathematics in libraries that
  the registry indexes. A head is defined by data, so every head has a record: its
  signature, definition and examples are the record. Census grows from today's in-repo
  checks (every declared head has a record, notation collisions, provenance against a
  bare compute-engine, the hierarchy guard) into the mechanism that crawls published
  packages and validates them: records present and well-formed, examples pass as the
  install check, no head or LaTeX trigger collides with another library's, nothing
  redeclares a compute-engine head. Builds on the function repository (above), the
  library index (#563, #567) and the notation entries (#529, #562).
- **Everything as tabular data, living together** — idea (the maintainer, 2026-10-01). If a
  head's provenance, crosswalk, signatures, examples and notation are all tables kept beside
  its record, a library is its tables, and publishing may not need the npm-registry step at
  all: the registry indexes tables directly. Data derived from our own code is already built,
  not committed (#679); this is the next step after that.
- **Collections as pure data** — idea (the maintainer, 2026-09-29). As much of a collection as
  possible — carrier, family, statistics, glyphs, rendering — becomes data in its symbol
  metadata rather than bespoke code per collection. Glyphs and renderers become expressions
  that return boxes (e.g. a vector-graphics box), with a minimal, nailed-down set of
  rendering primitives and fewer bespoke pieces living in the core packages. A function
  repository (above), whose entries go into a registry, is what makes each piece
  independently and efficiently testable rather than a monolith. Related: the #402
  combinatorics-layering migration above (carriers, families, statistics and maps moving
  into `@enumeratio/combinatorics`); BL-8 / #398, prose through the engine
  ([[Speculative Prose Pipeline]], on `main`), since a glyph/renderer-as-expression needs
  the same "expression projects into a form" machinery prose does; and the boxes design
  ([[Boxes]]) for what a returned box actually is.

## Algebra & number theory

- **A unit belongs to its algebra** — idea. A unit is a value of an open family,
  `Unit(family, k)`, not a symbol; what it squares to and commutes with are relations of the
  family. Today the units are still subscripted symbols (`i_k`, `j_k`, `ε_k`, `e_k`) the
  hypercomplex package declares globally; explicit `Unit` heads are what let the shorthand
  move into a scoped notation ([[Package Scopes|Speculative-Package-Scopes]] §4). See
  [[Speculative Algebras Units and Places]].
- **Quadratic and algebraic integers** — idea. number-theory has the Gaussian integers ℤ[i];
  the same treatment (norm, units, class number, factorisation where unique) belongs to
  every quadratic integer ring ℤ[(1+√d)/2], and past that to rings of integers of number
  fields generally. The number-field layer the adeles' next phase and the quaternion places
  above both wait on. Precedents: Sage's `QuadraticField`/`NumberField`, Mathlib's
  `NumberField.RingOfIntegers`.
- **`SqrtSpace`** — idea. The Function Repository's `SqrtSpace` maps Cartesian points to
  algebraic numbers in a quadratic field and back, tracking signs — a candidate head and a
  Wolfram counterpart for number-theory's quadratic-field work.
- **Fixed-precision decimals and money** — idea. An exact decimal type with a fixed scale,
  rounding to its last place by a stated rule. Not a ring (money × money isn't money), but
  an ordered additive group rationals can scale; its ticks (whole units or cents) floor and
  round through structures' `FloorOrder` extension without needing one of its own.

## Legacy port (old repo backlog)

The Postgres-era predecessor (`~/Playground/@enumeratio/archive/`) did things this repo
doesn't yet; the catalogue itself came across whole, the gap is behaviour. Full detail in
[[Legacy Port]].

- **Representations and table control** — idea. Several glyph kinds per carrier, glyph
  families not yet drawn, alternate text notations that round-trip, printer policy
  (GRANT/REVOKE-style), typed columns, column controls, a statement bar, element/identity
  panes. [[Legacy Port]] §1.
- **Polytopes** — idea. Cyclohedron W_n (issue #330 open: an explicit unrank), vertex-only
  families (hypersimplex, Birkhoff, type-B permutahedron), multi-polytope overlay, guide
  content. [[Legacy Port]] §2.
- **Combinatorial species** — idea; open decision on whether species become the backbone
  here or stay an annotation. Every collection's record should name its species, and ideally
  species are values in Epsil (+, ·, ∘, derivative, evaluation at a label set, generating
  functions, cycle indices), with L-species as where a collection's order comes from. See
  [[Speculative Options Restrictions and Orders]] §5. About thirty readings on `main`-equivalent branches, another
  thirty on an unmerged branch, plus the cycle-index/plethysm machinery and a slow
  definitional-enumerator oracle. [[Legacy Port]] §3.
- **Collections without kernels** — idea. 184 of 282 catalogued collections have no
  declared head; 89 are numeric sets. [[Legacy Port]] §4.
- **Docs & design ports** — idea. Counting guides, explorations, and wiki design pages with
  no `design/` counterpart (Grading, Triangular Grading, Number Gradings, Sequence
  Transforms, Maps and Bijections, Function Properties, Family Parameters and Numerals,
  Dimensions and Measures, Adaptive Enumeration Windows, Self-Certification, Element
  Relations, Parameterized Collections) and the four system surveys — see
  see the sidebar's "Archive & surveys" group ([[Home]]) for which of those the wiki
  now carries directly. [[Legacy Port]] §5.

## Decisions taken but not executed

- **`knots.md`'s table** — idea, parked. The value landed; the table did not. See [[Knots]].

## Where to look for work

Eight lists, all committed, all regenerable, each saying what we do not do and, where the
answer is interesting, why not. **These lists — not this page — are the source of truth for
what's missing.**

| list | what it holds |
| --- | --- |
| `census/src/wolfram-frontier-data.ts` `FRONTIER` | heads Wolfram's own documentation examples reach for that we cannot answer, ranked by how often |
| `census/src/wolfram-frontier-data.ts` `CALL_FORMS` | argument shapes a symbol we DO map is shown taking, next to ours |
| `statistics/src/frontier.ts` `FRONTIER` | statistics with no definition, each with a stated reason |
| `domains/src/frontier-maps.ts` `UNDEFINED_MAPS` | catalog maps not defined yet, same discipline |
| `reference/src/fungrim-verified-data.ts` `fungrimFrontier` | heads whose Fungrim identities our engine cannot evaluate, ranked by how many identities each holds up |
| `census/src/head-map-audit-data.ts` `HEAD_MAP_AUDIT` | the `HarmonicNumber` shape, generalized: every mapped head the engine doesn't declare or doesn't actually evaluate |
| `census/src/rename-queue.ts` `RENAME_QUEUE` | heads still declared under a spelling we have decided against, with what blocks each |
| `<package>/reference/*.yaml` `aspirational: true` | examples we document but don't yet produce ("not yet implemented"), triaged in issue #92 |

The Wolfram frontier is the one to open first when the question is "what should this system
be able to do that it can't" — derived from ~10,000 documentation examples, ranked by what
the people who built those functions thought worth demonstrating. See [[Symbols]] §4 for how
it's collected; regenerate with a Wolfram kernel on PATH:

```bash
vp node packages/census/scripts/collect-wolfram-frontier.ts
```

The Fungrim frontier is the newest and most mechanical to work through (1444 identities as
rewrite rules, `vp run crosswalk:verify` to regenerate, ~45s). Every disagreement is
classified in `KNOWN_CAUSES` (`packages/reference/src/crosswalk/fungrim.ts`).

The two statistics/maps frontiers are small, well-specified, and each already carries the
argument for why it was left. The statistics one is empty as of September 2026 — every entry
it ever held was pessimistic and moved off once checked; treat anything landing there next as
unproven, not impossible.
