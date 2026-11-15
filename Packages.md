# The workspace packages

Status: **current**. What each workspace package is for, where it sits in the hierarchy, and how
the packages depend on each other. Each `package.json` is the source of truth (its name,
description and `enumeratio` field: `layer`, `extends`, `group`, `area`); this page is the map,
not the census.

## 1. Where packages live

- `packages/symbols/<group>/<package>/`: the symbol packages, enumeratio libraries ([[Names]])
  declaring heads on compute-engine, grouped by subject (`arithmetic`, `analysis`,
  `combinatorics`, `algebras`, `groups`, `evaluation`). The group is a directory, not a package.
- `packages/<name>/`: the engine plumbing, the record and oracle tooling, and the presentation
  packages.
- `tools/`: repository scripts, not packages in the dependency graph: `ci` (affected set, dist
  cache), `ce-bump` (move the compute-engine pin), `ce-downstream` (a fast slice of our tests
  against a compute-engine build), `codemods` (wide mechanical changes, and `pending.ts` to port a branch), `split-check` and `tarball-check` (build and test from
  packed tarballs alone), `publish` (prepare the core for GitHub Packages), `perf`
  (`@notatio/perf-tools`, advisory CI perf drift), and `static-imports.ts`.
- `web/`: `@notatio/web`, the docs site.

Package names are independent of paths, and not all of them have caught up with what the
packages do; renames wait ([[Names]]).

## 2. Layers

A package's `enumeratio.layer` (defined in `packages/manifest/src/package-field.ts`) says where it
sits, and so which name from [[Names]] it belongs to:

| Layer | Meaning | Reads as |
| --- | --- | --- |
| `infra` | plumbing under everything: the engine accessors, compute-engine patches, the record format, the manifest, the Plausible generators | the catalogue's machinery |
| `base` | what every extension builds on: `structures`, `evaluation`, and `boxes` (the box heads) | shared plumbing; `boxes` is notatio, because `structures` builds on it |
| `extension` | a symbol package, extending base or other extensions | an enumeratio library |
| `presentation` | writing and showing; may import any library, and is never one's parent | notatio |
| `tooling` | tests, oracles and data; imports anything, and nothing ships importing it | the catalogue's machinery |

`ce-patches` is infra and compute-engine-bound: heads and fixes compute-engine would take,
carried until it ships them.

## 3. The packages

### Infra and base

| Package | Purpose |
| --- | --- |
| `engine` | Plumbing over compute-engine: checked accessors for `BoxedExpression`s (operands, integers, strings) instead of casts. |
| `entry` | The shape of a reference entry and its implementations block. A leaf, so head owners can type entries. |
| `plausible` | Seeded, size-aware generators for the Plausible property sampler. A leaf. |
| `ce-patches` | Heads and fixes compute-engine would plausibly take, applied as patches until it ships them (its [README](https://github.com/enumeratio/notatio/blob/main/packages/ce-patches/README.md)). |
| `manifest` | Every head's metadata (packages, overloads and types, parameters, summary), built from the records ([[Manifest]]). |
| `structures` | Structure as compute-engine protocols (orders, lattices, algebras, after Mathlib) and the generic heads over it ([[Structures]]). |
| `boxes` | Wolfram-style `*Box` presentation primitives, `makeBoxes`, and their MathML, LaTeX and text serialisers ([[Boxes]]). |
| `evaluation` | Controlling evaluation: cancellation, `TimeConstrained`, `MemoryConstrained`, isolated evaluators (`packages/symbols/evaluation/`). |

### Symbol packages (extension layer)

| Package | Group | Purpose |
| --- | --- | --- |
| `residues` | arithmetic | ℤ/m: residues, CRT, factoring, roots, discrete logs. |
| `numerals` | arithmetic | Numeral systems: `IntegerDigits`/`FromDigits` over radix, mixed-radix, factoradic, Zeckendorf, and the rest. |
| `complex-numerals` | arithmetic | Numbers written in a complex base over the Gaussian and Eisenstein integers. |
| `number-theory` | arithmetic | Past ℤ/m: Gaussian integers, rational reconstruction, Hermite normal form, valuations. |
| `adeles` | arithmetic | Profinite numbers, adèles and idèles over ℚ. |
| `analytic` | analysis | Special functions: Hurwitz zeta and friends. |
| `combinatorics` | combinatorics | Collections and carriers by area, with subpath exports `./collections`, `./findstat`, `./collections/sampleable`, `./notation`. |
| `statistics` | combinatorics | Probability distributions and random processes, defined in Epsil. |
| `polytope` | combinatorics | Polytopes as face posets. |
| `hypercomplex` | algebras | Multicomplex, split, dual and Clifford units as subscripted symbols. |
| `geometric` | algebras | Geometric algebra over `hypercomplex`: grades, products, contractions, duals. |
| `diagram` | algebras | Partition algebra and its subalgebras (Brauer, Temperley–Lieb, Motzkin, rook). |
| `groupalgebra` | algebras | Cyclic, dihedral and product groups; their group algebras. |
| `hecke` | algebras | Iwahori–Hecke algebra over ℤ[q]. |
| `hopf` | algebras | NSym and QSym with product, coproduct, antipode. |
| `incidence` | algebras | Finite posets, zeta and Möbius functions. |
| `quiver` | algebras | Quivers, paths, the path algebra kQ. |
| `braid` | groups | Braid groups, Burau, Alexander polynomials, torus knots. |
| `modular` | groups | PSL(2,ℤ): S/T and L/R words, continued fractions, Stern–Brocot. |

### Presentation (notatio)

| Package | Purpose |
| --- | --- |
| `formats` | Wolfram-style format registry: `Import`/`Export` over MathJSON, Wolfram, TeX, code, images. Declares the graphics heads. |
| `wolfram` | MathJSON to Wolfram Language transpiler, a compute-engine compile target, used to cross-check. |
| `raster` | SVG to PNG via resvg, no DOM (Wolfram's `Rasterize`) for Node. |
| `frontend` | The base of the interface: the symbol-to-component map and its lowering, the vdom, the control contract, pure SVG renderers. No UI framework of its own. |
| `components` | The custom elements, built with Lit: everything that draws or controls, the notebook, the worksheet, the editors. |
| `cli` | The REPL and one-shot evaluator, with terminal show mode. |

### Tooling

| Package | Purpose |
| --- | --- |
| `reference` | Loads every head's records (`referenceData`) and runs every example against the full engine; home of compute-engine's own heads' entries. |
| `oracle` | Cross-checks the reference against external systems: mappings, emitters, batch runners, accepted values. |
| `bench` | Cross-system benchmarks: cases as data, scripts emitted per system through the oracle. |
| `catalog` | The catalogue as resolvable resources: lazy context namespaces, a search path, the promotion ladder. |
| `census` | Every package in one engine: what we declare, what collides, what Wolfram has that we don't. |
| `config` | The formatter and linter settings every package checks against. |
| `utils` | Repo-wide guard tests (no snapshots, no cycles) and small Node helpers the tooling shares. |

## 4. The `extends` graph

Edges are `enumeratio.extends`: a package imports only what it extends, plus infra.
`statistics` and `polytope` extend nothing (`statistics` `requires` `combinatorics`).

```mermaid
flowchart BT
  boxes
  structures --> boxes
  formats --> boxes
  frontend --> structures
  residues --> structures
  numerals --> residues
  complex-numerals --> numerals
  number-theory --> numerals
  adeles --> number-theory
  analytic --> structures
  hypercomplex --> structures
  geometric --> hypercomplex
  diagram & groupalgebra & hecke & hopf & incidence & quiver --> structures
  braid --> structures & diagram
  modular --> structures & residues
  combinatorics --> structures & residues & groupalgebra
```

## 5. Carriers

A carrier is declared by the package that owns it, through `@notatio/structures`' carrier
machinery ([[Structures]] § Carriers); each package declares its own (`git grep declareCarriers`
lists them).

## 6. Dev-only edges and `vp run -r`

`vp run -r <task>` orders packages by the `package.json` graph **including devDependencies**,
and fails outright on a cycle, even when one side has no such task. A new cycle breaks every
recursive run.

- `reference` and `census` depend on the symbol packages to aggregate them, so a symbol package
  must never depend on either, not even for a type. Entry types come from `entry`; anything that
  needs every entry at once lives in `reference`.
- `statistics` devDepends on `combinatorics`, `entry` and `plausible` for its record and sampling
  tests; `combinatorics` has no devDependency on `catalog` or `statistics`, and the tests that
  need both live on the `catalog` or `statistics` side.
- `frontend` devDepends on `reference`, `oracle`, `entry` and `wolfram` for its form collection
  and tests.

Before adding a devDependency, check whether the target already (transitively) depends on you.
If it does, move the shared piece into a leaf, the way `entry` and `plausible` are leaves.

## 7. Names that are easy to confuse

- **`engine` vs `boxes`.** `engine` is plumbing for compute-engine's `BoxedExpression`, the
  engine's word for a canonicalised expression object; it has nothing to do with presentation.
  `boxes` is Wolfram-style `*Box` presentation primitives (`RowBox`, `FractionBox`).
- **`frontend` vs `components`.** `frontend` is the framework-free base (vdom, lowering, control
  contract); `components` is the Lit elements built on it. There are no Vue or React wrappers.
- **`reference` vs `entry`.** `entry` is only the record shape, a leaf; `reference` is the loaded
  data and the runner, and depends on everything.
- **`catalog` vs `census` vs `reference`.** `catalog` resolves names at runtime (namespaces,
  search path); `census` audits the whole namespace for collisions and gaps; `reference` holds
  documentation and examples.
- **`wolfram` vs `formats`.** `wolfram` transpiles MathJSON to Wolfram Language; `formats` is
  the `Import`/`Export` registry that uses it as one format among several.
- **`residues` / `numerals` / `number-theory`.** ℤ/m kernels live in `residues`, digit systems in
  `numerals`, everything past ℤ/m in `number-theory`, in that dependency order.
- **`evaluation`** is evaluation control (deadlines, cancellation, isolation), not estimation.
- **`plausible`** is our property sampler (after Lean 4's Plausible), not web analytics.
- **`ce-patches`** is ours, not a fork of compute-engine.
