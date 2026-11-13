# The symbol manifest

Status: **partly built**: `@enumeratio/manifest` is built from the records and a bare
compute-engine; it carries typed signatures, the resolver, registries and the libraries
host. Delivery of component wrappers made at runtime is direction.

## What it is

Every head we know, and everything about it that can be known without loading its code:
which package declares it, its overloads and their types, its parameter names, its
summary, whether it holds its arguments. One table, assembled at build time from the
records (each head's `reference/<Head>/index.md`, with its `examples.tsv`, read through
`@enumeratio/entry/node`; [[Symbol Metadata|Archive-Symbol-Metadata]]) and each package's
`enumeratio` field in its `package.json`, plus a bare compute-engine for the engine's own heads.

Three things follow from having it:

- **The interface knows every symbol before any of its code is loaded.** A generic
  element, a component wrapper, a completion list, a type check of a call -- all read the
  manifest, not the declared engine.
- **Code can load lazily.** An engine declares every head from the manifest (types,
  descriptions, attributes, no handlers) and loads a package's handlers when an expression
  first needs them (below).
- **Nothing can go stale.** The manifest is a build artifact, never committed, so there is
  no generated file to forget to regenerate. Vite Task's cache tracks every record the build
  reads, so an edit to any record rebuilds it.

## The records carry the types

A record's `signatures` rows are its overloads. Each row may carry the compute-engine type of
that overload, and the record its Wolfram-style attributes, in the front matter of `index.md`:

```yaml
# reference/InterpretationBox/index.md, front matter
name: InterpretationBox
signatures:
  - call: InterpretationBox(box, expr)
    description: …
    library: enumeratio-boxes
    type: (boxes, expression, expression*) -> boxes
attributes: [HoldAll]
```

The declaring package reads its heads' types and summaries back from the manifest
(`@enumeratio/manifest/package/<name>`), so a signature is written once, in the record.
census declares every package in order and notes what each one does to each head -- adds
it, re-signs it, replaces its handler (`src/contributions.ts`); its manifest test requires a
typed row for every such contribution, with the type the engine ends up printing and
`overrides` naming whoever had the head before. So the record cannot claim a signature the
code does not have, and code cannot change a head the record doesn't mention.
`scripts/type-records.ts` writes those rows from the engine; a head with no record gets one
whose summary a person then writes.

`HoldAll` is compute-engine's `lazy`. The name is Wolfram's because the rest of the
record's vocabulary is.

### What a type can say

The `type` is compute-engine's type language (Epsil's), and it says a great deal
(as measured):

- **The numeric tower** is a chain, `integer <: rational <: real <: complex <: number`,
  with ranges: `integer<1..>` rejects `0`, `real<0..1>`. Collections carry element types
  and shapes (`list<integer^(2x3)>`, `tuple<…>`, `record{x: integer}`), a head's own
  applications are `expression<RowBox>`, and `declareType` adds structural aliases and
  nominal types (a minted one is a true newtype, a subtype of nothing).
- **Effects** are part of a signature: `(real) random -> real`, `(string) fs_read ->
string`. The labels are `console`, `entropy`, `environment`, `fs_read`, `fs_write`,
  `network`, `random`, `scope`, `state`, `time`; `pure` is the empty set, and absent means
  pure. So an effect goes in the type, not in a field of its own.
- **Generics** are rank-1, bounded: `(T) -> T where T: indexed_collection`.
- **Overloads** are an intersection of signatures: `((integer) -> integer) & ((string) ->
string)`. compute-engine resolves a call against it the way PostgreSQL resolves an
  overloaded function -- arity, then admissible operand types, then most specific, then
  the narrower effect set -- except that where Postgres calls a tie ambiguous,
  compute-engine takes the first declared. There is no preferred-type table.

Two consequences for records. A type prints back normalised (union members sorted,
aliases expanded, `vector<…>` as `list<…>`), so the drift test compares the engine's
printing of the record's type with the engine's printing of what was declared, not the
record's text. And a record should say as much as the code actually guarantees: a
positive-integer argument is `integer<1..>`, not `integer`, and a random one is `random`.

### What the type check does

Tightening a package's signatures is checked against the head's examples, since a type that is
too narrow turns an unevaluated call into an `incompatible-type` error. How compute-engine
checks:

- **A non-lazy head unifies types across the whole call when it is boxed.** A symbol that
  appears free inside an `expression` argument and again as a `symbol` argument gets two
  types, and the call errors: `LaplaceTransform(Sin(t), t, s)` with `t: symbol`. Variable
  positions of non-lazy heads stay `expression`; lazy heads skip this check.
- **`tuple<…>` never matches a literal list** on a non-lazy head: a literal `[a, b]` types as
  `vector<n>`/`list<…>`. Lazy heads again skip the check.
- **`expression<Head>` is not a `value`.** The shared algebra accessors (`Basis`,
  `AlgebraDimension`, `Element`) take `value`, so every algebra constructor returns plain
  `value`. A protocol the accessors take and each algebra implements is the shape that fixes
  it, like `Random`'s sampling protocol ([[Random]]).
- **A union may name a type variable in at most one arm**, so "a value or a predicate on
  values" (`T | ((T) any -> boolean)`) can't be said yet.
- **A native head we widen stays wide.** `Min`, `Round`, `Clamp` take lists and other shapes the
  statistics are written against; narrowing them breaks the Epsil definitions that call them.

Where a head's arguments are genuinely arbitrary (held expressions, pattern and control
heads, heads that deliberately pass a non-number down the chain), `any` stays, and the
record says so by leaving it.

## Why build it from records, not from code

Building from code would mean booting every package's `declare` into an engine at build
time. The manifest would then depend on every symbol package, and every symbol package
depends on the manifest (for its own types and summaries): a cycle. Built from the records,
the manifest depends only on `@enumeratio/entry` (which reads records) and
compute-engine, and sits at the bottom of the build graph.

The price is that the record is the source and the code must agree with it, which the
drift test enforces. The engine's own heads are the exception: their types come from a
bare engine at build time, since compute-engine is not ours to annotate.

## Overloads

A package's extension of another package's head is data. One head may be declared by several
packages (compute-engine's `Fibonacci`, widened by `number-theory`, widened again by
`adeles`); each extension is a row in the head's overload table
(`defineOverload`, `packages/engine/src/overloads.ts`; `extend.ts` for compile behaviour), and
the head dispatches from the table, never from a chain of captured handlers. Rows are ordered by
what they are (the carrier they are `on`, then their signature's specificity), never by who
declared first, and the head's signature is computed from them, not assigned. Where two rows
could apply, `overrides` in the record says which wins; the manifest checks that overloads
from different packages do not overlap unless the later row says what it replaces. A row's
conditions (`on`, `unless`, `symbols`, `types`) are records the resolver reads before loading
any package, so a package that only adds rows for its own carriers is not loaded for
unrelated expressions. A row that needs a condition no row can state keeps `wrapOperator`, a
flagged exception. See [[Overloads as Data|Archive-Overloads-as-Data]] for the design.

## Lazy loading

The loop is [[Namespaces]] §5, already built for the catalog (`prepare`): walk an
expression's heads before evaluating it, load what is missing, then evaluate
synchronously. The manifest generalises the registry it consults: a head resolves to the
package whose overload matches, and loading a package is a cached dynamic import of its
handlers. A head synthesised during evaluation whose handler is not loaded stays
unevaluated, and the miss is reported so the host can load and retry; a package declares
the packages its handlers construct heads from (§5.2), and loading it loads them.

## Components

Generic elements are defined from the manifest's names and parameter names, on demand:
`@enumeratio/components` defines the ones a page actually uses, as they appear
(`defineOnDemand`), and a structural component defines its children's before reading them. 

## Cost at scale

Measured on an M1 Pro, with the manifest at its size at the time and synthetic heads beyond:

| heads  | index, gzip | import | declare every head, no handlers | define every element |
| ------ | ----------- | ------ | ------------------------------- | -------------------- |
| ~1,900 | 27 KB       | 5 ms   | ~20 ms                          | ~10 ms               |
| 10,000 | ~140 KB     | 24 ms  | ~80 ms                          | 26 ms                |
| 50,000 | ~700 KB     | 140 ms | ~290 ms, ~1 KB heap each        | 133 ms, 23 MB        |

Knowing about every head is cheap, and stays cheap far past where we are. What does not
scale is doing something per head eagerly, so:

- **Elements are defined on demand**, for the tags a page uses (50 tags: 1 ms; an element
  already in the page upgrades when its class arrives), not for every head at startup.
- **An engine declares on demand too**, through the resolve-before-evaluate loop (20
  heads: 0.35 ms). Declaring everything up front is affordable, but costs time and heap
  for heads a session never touches, and lookup does not slow with declared heads either
  way.
- **The index splits by use**: names and parameter names (what tags and completion need),
  overload types (what type-checking needs), summaries (what docs need), each its own
  chunk. Type strings are interned into a table (the vocabulary of signatures is small),
  and `documented` becomes small codes rather than repeated package names -- together a
  third of today's bytes.

## Delivery

`@enumeratio/manifest` builds from the records into `dist/` (`node scripts/build.ts`, then
`vp pack`): the whole manifest at the root export (name, package, parameter names, overload
types, attributes; no prose), and one module per package at `./package/<name>` with that
package's summaries and types for its `declare`. A library's `build` calls the manifest's bins,
`enumeratio-collect-declares` (what declaring it finds, for the resolver) and
`enumeratio-collect-notation`. Nothing generated is committed.

## What exists, and what is open

Built: the manifest package, with `type` and `attributes` in the record schema; typed rows
for every contribution a package makes (held by census's manifest test); the overload table
and `overrides`; the resolver and registries (`createResolver`, `createRegistryResolver`),
which load a package when an expression first needs one; the libraries host
(`./libraries`); on-demand element definition in `@enumeratio/components`.

Open: retiring the remaining `wrapOperator` chains in favour of rows (they buy
declare-order independence rather than a smaller engine, and need rows that see operands as
written), and component wrappers made from the manifest at runtime.
