# Design

Every design page, by which of the four names it falls under ([[Names]]). How pages are named
(plain, `Speculative-`, `Archive-`) is on [[Home]]. Each page's first line gives its status.

## compute-engine and evaluation

How an expression is computed, what we add to the engine, and what goes back to it.

- [[Computation]]: how an expression is interpreted, evaluated and compiled, and what bounds it.
- [[Compute-Engine-Overrides]]: every place we override compute-engine, why, and which to send upstream.
- [[Structures]]: generic heads over compute-engine's protocols, after Mathlib's hierarchy; carriers.
- [[Namespaces]]: how names are scoped and resolved.
- [[Symbols]]: which names are ours, which are Wolfram's, and how a head is named.
- [[Random]]: one source of randomness over collections, intervals and distributions.
- [[Benchmarking]]: how fast we are, whether that is changing, and against what.

Proposals:

- [[Flat Encodings|Speculative-Flat-Encodings]]: nested values that compile.
- [[Foreign Names|Speculative-Foreign-Names]]: renaming around each system's globals at a format boundary.
- [[Lazy Engine|Speculative-Lazy-Engine]]: a small engine resolved per expression, and a registry.
- [[Lazy Notation|Speculative-Lazy-Notation]]: notation that arrives with its library.
- [[Nucleus Facade|Speculative-Nucleus-Facade]]: what a library may take from compute-engine.
- [[Kernels and Front Ends|Speculative-Kernels-and-Front-Ends]]: who owns an expression's code, where it runs, who draws the answer.
- [[Equality and sameness|Speculative-Equality]]: the three kinds of "the same", `SameTest` on the pairing heads, and where our defaults disagree with compute-engine's.
- [[Function properties|Speculative-Function-Properties]]: the `Function*` heads that exist as a classifier, and a condition kernel to put under them upstream.
- [[Compute Host|Speculative-Compute-Host]]: a served kernel, and a reference syntax for objects.
- [[Arbitrary-Precision Speed|Speculative-Arbitrary-Precision-Speed]]: where the time goes in big-number special functions and `GCD`.

## enumeratio

The catalogue, its records and checks, and the libraries that feed it.

- [[Examples as Data|Examples-as-Data]]: the record format, and the examples as the tests.
- [[Manifest]]: every head's metadata, built from the records.
- [[Packages]]: what each package is and how they depend.
- [[Plausible]]: the property sampler over the spaces a library declares.
- [[Statistics and Maps|Statistics-and-Maps]]: statistics and maps live on their collection.
- [[Restrictions]]: a restriction as a subset in the induced order.
- [[Restriction Counts|Restriction-Counts]]: reference algorithms for counting restricted classes.
- [[Knots]]: knot invariants and `KnotCurve`.
- [[Combinatorica-Audit]]: Combinatorica's names against ours.

Proposals:

- [[Statistics as Fields|Speculative-Statistics-as-Fields]]: statistics and maps as fields of a collection's elements.
- [[Combinatorics Layering and Plausible|Speculative-Combinatorics-Layering-and-Plausible]]: each area owns its carriers; Plausible as heads.
- [[Options, Restrictions and Orders|Speculative-Options-Restrictions-and-Orders]]: the vocabulary of carriers, orders and options.
- [[Names in the modular package|Speculative-Modular-Names]]: every head of `@notatio/modular`, what it is, and a rename table.
- [[Polytopes|Speculative-Polytopes]]: a polytope as a value whose vertices are a collection that exists, and the five records filed as collections.
- [[Collections without kernels|Speculative-Collections-Without-Kernels]]: the catalogued collections that nothing declares, sorted by what each needs.
- [[Named restrictions|Speculative-Named-Restrictions]]: a restriction by a predicate that resolves to the collection the catalogue names for it.
- [[Posets|Speculative-Posets]]: finite posets as a carrier.
- [[Collections of an object|Speculative-Collections-of-an-Object]]: the antichains, ideals, chains and linear extensions of a given poset, as restrictions of numeric collections.
- [[Lattices|Speculative-Lattices]]: `IsLattice` and the lattice statistics on the poset carrier.
- [[Unlabeled graphs|Speculative-Graphs]]: a canonical form for graphs and the collection of graphs up to isomorphism.
- [[Data tables|Speculative-Data-Tables]]: tables a package builds and loads on demand, for collections too large to generate on every use.
- [[Algebras, Units and Places|Speculative-Algebras-Units-and-Places]]: a unit as a value of its algebra.
- [[Units and Dimensions|Speculative-Units-and-Dimensions]]: units installed by libraries, one notion of dimension.
- [[Package Scopes|Speculative-Package-Scopes]]: libraries installed once, enabled per scope.
- [[Per-Package Repositories|Speculative-Per-Package-Repos]]: libraries in their own repositories.
- [[Combinatorics in compute-engine|Speculative-Combinatorics-in-CE]]: the collections, statistics and maps as an optional library in compute-engine's repository.

## notatio

Writing and showing.

- [[Boxes]]: the presentation tree between an expression and its rendering.
- [[Vdom]]: the component form of an expression, and its markup.
- [[Syntax and Formats|Syntax-and-Formats]]: the forms, from FullForm to DisplayForm, and the format registry.
- [[Figures]]: layers in shared frames.
- [[Notebooks]]: the notebook and the worksheet.
- [[Rendering Environments|Rendering-Environments]]: an environment as a capability record.

Proposals:

- [[Box Primitives|Speculative-Box-Primitives]], [[Lazy Grid|Speculative-Lazy-Grid]], [[Prose Pipeline|Speculative-Prose-Pipeline]]: what is still open after their designs were adopted into [[Boxes]].
- [[Vdom Markup|Speculative-Vdom-Markup]]: what is still open after its design was adopted into [[Vdom]].
- [[Plotting|Speculative-Plotting]]: plots drawn from sampled fields.
- [[Graphics and Space|Speculative-Graphics-and-Space]]: where graphics and space sit.
- [[Rendering Environments|Speculative-Rendering-Environments]]: the axes along which environments differ.
- [[Document components|Speculative-Document-Components]]: callouts, disclosure and tabs as heads, and a condition on what the environment can do.
- [[AsciiMath onto boxes|Speculative-AsciiMath-Boxes]]: an AsciiMath reader that emits boxes, sharing one symbol table with the writer.
- [[StandardForm in the terminal|Speculative-Terminal-StandardForm]]: what the CLI already lays out on character cells, and the gaps left.
- [[Native Rendering|Speculative-Native-Rendering]]: boxes on mobile without web components.
- [[Sessions as Data|Speculative-Sessions-as-Data]]: how a web kernel carries calls and a session's record.
- [[Docs as Notebooks|Speculative-Docs-as-Notebooks]]: the documentation written as notebook documents.
- [[Notebooks as .ipynb|Speculative-Notebook-Export]]: the export that exists, and what it needs to lose nothing.
- [[Site Build|Speculative-Site-Build]]: building the site from the packages' output, and where its time goes.
- [[Bounded tests|Speculative-Bounded-Tests]]: a time and memory limit on what a test evaluates, with a failure that names the test.

## Archive

Retired pages, kept for their reasoning and not maintained.

Replaced designs and finished audits:

- [[Branding|Archive-Branding]]: candidate names for parts of the project; replaced by [[Names]].
- [[Component Naming|Archive-Component-Naming]]: the audit that set the tag-naming rule.
- [[Components and Symbols|Archive-Components-and-Symbols]]: a symbol is a component; now on [[Vdom]].
- [[Domains|Archive-Domains]]: carrier domains as a separate package; now [[Structures]].
- [[Epsil Kernel Performance|Archive-Epsil-Kernel-Performance]]: compiled Epsil against the hand kernels, measured.
- [[Kernel as a Job Store|Archive-Kernel-as-Job-Store]]: a spike that was not adopted.
- [[Legacy Port|Archive-Legacy-Port]]: what the Postgres-era project did that this one does not.
- [[Numeral Naming|Archive-Numeral-Naming]]: the audit behind the numeral names.
- [[Overloads as Data|Archive-Overloads-as-Data]]: the design now on [[Manifest]].
- [[Plausible Design|Archive-Plausible-Design]]: the proposal behind [[Plausible]].
- [[Symbol Metadata|Archive-Symbol-Metadata]]: metadata as data, in its first form.
- [[Vdom Canonical Form|Archive-Vdom-Canonical-Form]]: replaced by the vdom markup.
- [[Box Primitives Design|Archive-Box-Primitives-Design]], [[Lazy Grid Design|Archive-Lazy-Grid-Design]], [[Prose Pipeline Design|Archive-Prose-Pipeline-Design]]: the designs adopted into [[Boxes]], as first written.
- [[Restrictions Design|Archive-Restrictions-Design]], [[Statistics and Maps Design|Archive-Statistics-and-Maps-Design]]: the designs behind [[Restrictions]] and [[Statistics and Maps|Statistics-and-Maps]], as first written.
- [[Vdom Markup Design|Archive-Vdom-Markup-Design]]: the design adopted into [[Vdom]], as first written.

From the Postgres-era project:

- [[Element Relations|Archive-Element-Relations]]
- [[Expression Notebook and Compute-Engine Adoption|Archive-Expression-Notebook-and-Compute-Engine-Adoption]]
- [[Related Systems Candidates|Archive-Related-Systems-Candidates]]
- [[Render Assets|Archive-Render-Assets]]
- [[Rendering / Printer Config|Archive-Rendering-Printer-Config]]
- [[Survey: Browser Math Libraries|Archive-Survey-Browser-Math-Libraries]]
- [[Survey: Haskell|Archive-Survey-Haskell]]
- [[Survey: Lean mathlib4|Archive-Survey-Lean-Mathlib4]]
- [[Survey: Rust Traits and Number Libraries|Archive-Survey-Rust-Traits-and-Number-Libraries]]
- [[Survey: Sage Category System|Archive-Survey-Sage-Category-System]]
