# The vdom as markup: what is still open

> **Speculative.** Partly adopted: [[Vdom]] states the adopted design (the markup reader and printer, the registry and lazy resolution, pins and version ranges, package hosts, the elements reading as the markup does). What remains here is open or under review. Supersedes [[Speculative Vdom Canonical Form|Archive-Vdom-Canonical-Form]].

The markup is FullForm written as JSX, read into MathJSON without knowing the symbols it names, and evaluated by
declaring only what an expression names, through a registry. [[Vdom]] says how that works today. This page keeps the
parts that are not settled.

## 1. Pins and ranges

- **A contract looser than a pin**: any version with this signature whose examples pass, the examples being the
  install check.
- **Which system version a remote definition was written against**, beyond the `system` range a package states.
- **Where the system range lives**: in `package.json`'s own `engines` (`"engines": { "enumeratio": "0.x" }`), which
  the registry's metadata carries per version, so choosing a version needn't read each candidate's `package.json`.
- **Aliasing** in a search path (`ada.Sq` as `AdaSq`) is not built.

## 2. What a version number promises

Pins make a dependency exact, so semver is not what keeps a definition correct; it is what a range (`^1.2.0`) trusts
when it pulls in a newer version. So the bump is computed, not declared: `pack-library --since <previous>` diffs the
package against its last published version and refuses a number smaller than the change needs. The surface it
diffs, per symbol:

| surface | minor (compatible) | major (breaking) |
| --- | --- | --- |
| names | a symbol added | a symbol removed or renamed |
| signature | a parameter widened, a return narrowed, an optional parameter or overload added (by compute-engine's subtype check) | a parameter narrowed, a return widened, arity reduced, an overload removed |
| named slots (options, named parameters) | one added | one removed, or its type narrowed |
| attributes (hold, listable, …) | | any change: it changes what evaluates |
| notation (LaTeX triggers, serialization) | a trigger added | a trigger removed or rebound |
| behaviour: the previous version's examples | new examples | one of them now fails |
| system range | widened | narrowed |

Everything else, a body whose pin changed with all of the above intact, is a patch. Examples are the behavioural
contract, unless one was `aspirational` (or disagreed with its `known`), in which case its failing is a fix. The tool
is built; the rules that are open: a notation change that only changes printing is a patch, and narrowing the system
range is major. The same tool could version the system: diff the manifest (every head's signatures, attributes and
notation) and the reference examples against the last release.

## 3. Mappings: what a library tracks beyond its symbols

A record carries every system's forms and answers for a head (`examples.values.<system>.tsv`), the ids other sources
give it (`references`) and how other systems write a call (`bindings`), mostly empty for any one package. A library
says what it tracks and publishes it in one shape; all of it is a **mapping**, a symbol mapped to something outside it.

- **The library names its targets** in its `enumeratio` field (`"mappings": ["wolfram", "mpmath", "dlmf",
  "wikidata"]`). That is what the scans and the forms collector run for it, so a package no one checks against Sage
  has no Sage column, and a catalog knows which oracles a library's claims rest on.
- **What a target can do is the target's, and grows.** Every target is in `@enumeratio/entry`'s `SOURCES`; one that
  can check examples has a scan lane in `@enumeratio/oracle`. A source that only documents a symbol today (an id in
  OEIS, FindStat, Wikidata) may later check values once it has a lane, without any library changing; a pointer to
  another library that implements the same function is a `reference` with a URL before anyone writes the binding
  and the scan.
- **The published contract is JSON under a JSON Schema**, generated from `@enumeratio/entry`'s types: per symbol,
  `mappings.json`, holding the declared targets' references, bindings and per-example implementations.
- **How an author keeps the source is theirs**, but our format is the easy one: the record folder as ours are, with
  tooling that reads, writes and tidies it, and a codemod when the format changes.

`oracle-scan.ts --root <library>` reads one library's records and asks only the systems its `mappings` names; that
one command is a library's nightly lane. The emitter maps the library's heads from its records' `origin: mapped`
bindings, and a head with no binding is unmapped, not sent as written.

**The template library** is [enumeratio/library-template](https://github.com/enumeratio/library-template): figurate
numbers in Epsil, with an option and its default, a pin into itself, a system head, notation as data, and mappings.
Read over jsDelivr by exact version, it resolves, passes its install check and evaluates. What writing it showed:

- Writing `definition.json` by hand was the worst part, so it is generated: a definition is Epsil in its record's
  front matter (`definition: { signature, body, defaults }`), and packing parses the body as a lambda over the
  signature's parameter names and pins every qualified name it uses.
- The tooling is not published, so the system ships it as a GitHub Action: a library's CI runs
  `uses: enumeratio/notatio/.github/actions/pack-library@<ref>`, which packs it with the system at that ref and
  fails when the committed packed files are stale. The ref is the system version the library is written against.
- jsDelivr will not list a new repository's versions; the GitHub host falls back to GitHub's tags API.
- Packed files are committed, since a tag serves the repository as it is. Packed output is JSON for now; a columnar
  format (Parquet) pays off for bulk tables (a library's examples, the printed forms) before per-symbol files.

**Not committed to yet:** where each kind of data lives (sidecars, columns in `examples.tsv`, front matter), claimed
versus re-checked verdicts, and per-symbol opt-outs. Most of our packages should become libraries in their own
repositories; the thinner the core, the better.

## 4. Upstream asks (compute-engine)

Smallest first:

- print `Apply(Field(N, "m"), args)` as `N.m(args)`, in Epsil and LaTeX;
- an `epsil` entry that parses and serialises without the engine, so the reader's `parseText` need not be injected;
- a `Field` callee that names a declared operator gets its parameter names and `lazy`
  ([cortex-js/compute-engine#390](https://github.com/cortex-js/compute-engine/issues/390)), so a call through a
  namespace record need not return calls by head;
- the LaTeX dictionary open to additions after the engine is built
  ([cortex-js/compute-engine#393](https://github.com/cortex-js/compute-engine/issues/393)), for notation as data;
- the compiled runtime (`_SYS`: special functions, list broadcasting) exported from `compute-engine/compile`, so every
  compiled symbol can ship as a standalone function;
- later, a lazy record whose missing field asks a hook, for load-and-resume.

## 5. Open

- **A catalog viewer**, in its own repo: browse a catalog's libraries, their docs and examples, run a library's
  examples in the reader's browser (the install check, on the page), and optionally contribute the results (browser,
  system, pass or fail) to shared statistics. Needs its own plan: where results go, what is collected, and consent.
- **`@enumeratio/catalog`** predates this: the combinatorial catalogue's records plus a first resource registry and
  search path, which `@enumeratio/manifest`'s registry and search path now cover. Fold or retire it, and settle the
  name, since "catalog" now means a registry of libraries.
- **Our packages' notation as data.** Libraries write it as data; some of our packages still write JavaScript
  rules. Porting them makes all of it diffable and portable, leaving JavaScript for parses that rewrite, like
  `residues`' `\pmod` into `Congruent`, run-length forms and rules that read a literal's contents.
- **Named slots against options** on one head: the signature decides, so a parameter and an option cannot share a
  name. A lint over the records would hold that.
- **`{…}` values** (JSX expression containers): not needed with tokens and `value`; revisit if data props want them.

The design as first written, with the section numbers that source comments cite, is [[Vdom Markup Design|Archive-Vdom-Markup-Design]].
