# Design

Every design page, by how settled it is. A settled page's own `Status:` line is the authority
on how far it's built; open questions split off from one live on its **Speculative** page.

## Settled

- [[Boxes]]: the presentation tree between an expression and its rendering, and its serialisers.
- [[Benchmarking]]: how fast enumeratio is, whether it's getting slower, and against what.
- [[Branding|Archive-Branding]]: the names, and when one earns a brand of its own.
- [[Component Naming|Archive-Component-Naming]]: the naming audit, its rule, and the renames it called for.
- [[Components and Symbols|Archive-Components-and-Symbols]]: a symbol is a component; the tags and the controls.
- [[Computation]]: how an expression is computed, and what bounds it.
- [[Compute-Engine-Overrides]]: every place we override compute-engine, why, and which to take upstream.
- [[Domains|Archive-Domains]]: carriers, collections and their held constructors.
- [[Epsil Kernel Performance|Archive-Epsil-Kernel-Performance]]: why compiled Epsil kernels trail the TS kernels, cost by cost.
- [[Examples as Data|Examples-as-Data]]: the reference examples as the home of the math tests.
- [[Figures]]: layers in shared frames, queries with screen-blended fills, caption and legend as controls (agreed, not built).
- [[Knots]]: knot invariants and `KnotCurve`.
- [[Legacy Port|Archive-Legacy-Port]]: features from the Postgres-era predecessor not yet brought across.
- [[Manifest]]: symbol metadata built from the records.
- [[Namespaces]]: how names are scoped.
- [[Notebooks]]: the notebook and the worksheet.
- [[Packages]]: what each package is, which side of enumeratio/notatio it sits on, how they depend.
- [[Plausible]]: the property-based sampler over our value spaces.
- [[Random]]: random sampling over collections, intervals and distributions.
- [[Rendering Environments|Rendering-Environments]]: an environment as a capability record, and what it changes.
- [[Structures]]: generic heads over compute-engine's protocols, after Mathlib's hierarchy.
- [[Symbols]]: the symbol catalogue.
- [[Syntax and Formats|Syntax-and-Formats]]: Epsil, the forms (FullForm to DisplayForm) and the format registry.
- [[Vdom]]: the component form of an expression.

## Speculative (open, not settled)

- [[Algebras, Units and Places|Speculative-Algebras-Units-and-Places]]
- [[Combinatorics Layering and Plausible|Speculative-Combinatorics-Layering-and-Plausible]]
- [[Components and Symbols|Speculative-Components-and-Symbols]]
- [[Compute Host|Speculative-Compute-Host]]
- [[Docs in Enumeratio|Speculative-Docs-as-Notebooks]]
- [[Domains|Speculative-Domains]]
- [[Evaluation|Speculative-Evaluation]]
- [[Flat Encodings for Nested Values|Speculative-Flat-Encodings]]
- [[Foreign Names|Speculative-Foreign-Names]]
- [[Graphics and Space|Speculative-Graphics-and-Space]]
- [[Plotting|Speculative-Plotting]]: the gap to Wolfram, ranked; next slice, fields per pixel (`RegionPlot`, implicit curves, GPU `ContourPlot`/`DensityPlot`). Slice approved 2026-11-12; building.
- [[Knots|Speculative-Knots]]
- [[Kernel as a Job Store|Archive-Kernel-as-Job-Store]]
- [[Kernels and Front Ends|Speculative-Kernels-and-Front-Ends]]
- [[Lazy Engine|Speculative-Lazy-Engine]]
- [[Lazy Notation|Speculative-Lazy-Notation]]
- [[Namespaces|Speculative-Namespaces]]
- [[Numeral Naming|Archive-Numeral-Naming]]
- [[Options, Restrictions and Orders|Speculative-Options-Restrictions-and-Orders]]
- [[Restrictions|Restrictions]]
- [[Restriction counts: reference algorithms|Restriction-Counts]]
- [[Overloads as Data|Archive-Overloads-as-Data]]
- [[Posets|Speculative-Posets]]
- [[Nucleus Facade|Speculative-Nucleus-Facade]]
- [[Per-Package Repositories|Speculative-Per-Package-Repos]]
- [[Package Scopes|Speculative-Package-Scopes]]
- [[Plausible|Archive-Plausible-Design]]
- [[Prose Pipeline|Speculative-Prose-Pipeline]]
- [[Rendering Environments|Speculative-Rendering-Environments]]
- [[Native Rendering|Speculative-Native-Rendering]]
- [[Box Primitives|Speculative-Box-Primitives]]
- [[Sessions as Data|Speculative-Sessions-as-Data]]
- [[Statistics and Maps|Statistics-and-Maps]]
- [[Symbol Metadata|Archive-Symbol-Metadata]]
- [[Symbols|Speculative-Symbols]]
- [[Syntax and Formats|Speculative-Syntax-and-Formats]]
- [[Units and Dimensions|Speculative-Units-and-Dimensions]]
- [[Vdom Canonical Form|Archive-Vdom-Canonical-Form]] (superseded by Vdom Markup)
- [[Vdom Markup|Speculative-Vdom-Markup]]

## Archive (from the earlier, Postgres-era enumeratio)

Carried over because the idea is still open here; each page says what's changed since.

- [[Survey: Browser Math Libraries|Archive-Survey-Browser-Math-Libraries]]
- [[Survey: Haskell|Archive-Survey-Haskell]]
- [[Survey: Lean mathlib4|Archive-Survey-Lean-Mathlib4]]
- [[Survey: Rust Traits and Number Libraries|Archive-Survey-Rust-Traits-and-Number-Libraries]]
- [[Survey: Sage Category System|Archive-Survey-Sage-Category-System]]
- [[Related Systems Candidates|Archive-Related-Systems-Candidates]]
- [[Element Relations|Archive-Element-Relations]]
- [[Expression Notebook and Compute-Engine Adoption|Archive-Expression-Notebook-and-Compute-Engine-Adoption]]
- [[Render Assets|Archive-Render-Assets]]
- [[Rendering / Printer Config|Archive-Rendering-Printer-Config]]
