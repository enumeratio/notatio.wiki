# Design: statistics and maps as fields of a collection's elements

> **Speculative design.** Open, not settled. Extends [[Speculative Statistics and Maps]] (signed off: no head per statistic or map, reached through `CombinatorialStat` / `CombinatorialMap`) and builds on the carrier and order rulings in [[Speculative Combinatorics Layering and Plausible]]. Nothing here is built.

## Why again

That design is built for the ~84 statistics and ~25 maps we implement. It left phase 4 (the unimplemented tail) as "free once dispatch exists". It isn't free, and the symbol reference shows why: **~360 catalogue stubs** (`stub: carrier`, `statOn:`/`mapOn:`) are pages for heads that don't exist. `CombinatorialStat(x, 'Parity')` comes back unevaluated; nothing computes behind the page. A reader can't tell a statistic we compute from one we merely catalogue, a stub can't carry an example (examples are tests, and there is nothing to test), and a statistic's page, its collection's page and its library's page are three unrelated places.

The proposal: a statistic or map is **a field of the elements of the collection it applies to**, listed and documented *on that collection*, generated lazily when asked, and owned by the library that owns the collection (or by a library that extends it). The stub pages go away; their catalogue rows become field rows.

## What FindStat's data says (crawled 2026-10-03, all of it)

1997 statistics, 336 maps, 24 collections, ~1.7M (object, value) rows, 129 MB of JSON. Each statistic ships a title, description, references, Sage source (1716 of 1997 have one, ~260 chars median), generating functions and a `StatisticData` table (median ~1200 rows; objects as text, e.g. `[2,1]`, `{{1}}`, `[1,0,1,0]`). Each map ships domain, codomain, properties (`Bijection`, `Graded map`, `Involution`…), Sage source and a `MapData` table.

Concentration matters for what to build first:

| collection | statistics | maps from it |
| --- | ---: | ---: |
| Permutations | 405 | 57 |
| Graphs | 313 | 21 |
| Dyck paths | 293 | 47 |
| Integer partitions | 239 | 15 |
| Set partitions | 110 | 19 |
| Posets, Cartan types, binary words, compositions, … | 20–85 each | |

Four carriers we already have (permutations, Dyck paths, partitions, set partitions) hold ~1050 of the 1997 statistics, over half. We match 58 of them by value today. So the first ~1000 statistics need **no new carrier**, only definitions, and every definition arrives with an oracle: any definition we write is checked against ~1200 rows of FindStat's own values. That inverts the stub problem: instead of "catalogued, nothing to test", a field is *born with its tests*.

Not covered by our carriers at all: graphs (313), posets/lattices (119), Cartan types (75), perfect matchings, binary trees, ASMs, tableaux…. Those wait on carriers, and on the library split below.

## Proposal

### 1. The field

`x.Inversions`, `x.St000018`, `x.MajorIndex` read as `CombinatorialStat(x, "Inversions")`: sugar, the same dispatch, same table. A collection's field set is its carrier's registry plus anything equivalence transports ([[Speculative Statistics and Maps]]'s `registerEquivalence`). Over a collection, `C.Inversions` is the lazy collection of values, as today. Maps are fields that return a carrier value: `x.RskRecording`, `x.Evacuation`. A map's own page stays only when it's a bijection with its own identity (an Mp id), per the existing ruling.

"Lazy" has two meanings and we want both: a field **evaluates on request** (no head declared per name at boot, so boot cost is the table, not 400 declarations), and a field's *definition* is **loaded on request** (the library that declares it is resolved by the kernel's resolver when `x.Name` is first seen; see §3).

### 2. Where a field's record lives

Beside the collection, not in a global catalogue: the carrier's package (or an extending library) holds `fields/<Name>/` with `index.md` (summary, FindStat id and `names`, Sage reference), the Epsil definition, and `examples.tsv`. The record is **not** a symbol page; it renders as a row on its collection's page and a section on its own anchored page `/reference/symbol/<Collection>/<Field>` (never a global head page). Examples are `x.Name` rows with `known: <FindStat value>, source: FindStat St000018`, so `known.test.ts` makes FindStat the independent check.

A statistic that FindStat has and we don't is a **declared but unimplemented field**: shown on the collection page greyed, with FindStat's own title and description and a link, no example, no page of its own, and counted in a visible "N of M FindStat statistics implemented" figure. That keeps the catalogue honest without pretending a head exists.

### 3. The library split

Collections will split across libraries ([[Speculative Per Package Repos]]); fields follow with three rules:

1. **A field lives in the library that owns its carrier**, unless it needs something that library doesn't depend on.
2. **A field that needs another library's carrier or heads lives in a library that extends both** (as `hecke` extends `structures`). A statistic of a permutation that is defined through a poset belongs to neither alone.
3. **Fields are resolved by carrier type, never by name.** The kernel's resolver already maps a type or head to the library that declares it; add `fields` rows ("carrier `permutation` has field `Inversions` in library X, FindStat St000018") so `x.Inversions` loads X on first use and a docs page lists the fields of a collection across every library that contributes, with the contributing library named on each row.

A shared, *data-only* **findstat** library (ids, titles, descriptions, `known` tables, Sage source as `mapped` bindings) is the crosswalk target: it holds no definitions, so it never has to depend on, or ship with, the libraries that implement them. The 129 MB crawl does not ship; only the slice used as examples (a handful of small objects per statistic) is committed, as ordinary example rows in the owning library.

### 4. Docs shape

- **Collection page** gets a *Statistics* and a *Maps* section: one row per field (name, FindStat id, summary, library, status), expandable to its examples, and the existing distribution/`Tally` figures where cheap (the Mahonian numbers).
- **Symbol index** drops the stub heads; the *Statistics* and *Maps* catalogue pages are generated from the same registry (as they are now) and group by collection.
- **Search** indexes fields as `Collection.Field` so "Inversions" finds the permutation field.
- **Information / About** on any value lists its fields, by carrier type.

### 5. What it does to what exists

- The 84 implemented statistics and 25 maps keep working; their records move from `reference/entries` to beside their collection (phase 3 of the existing design), and become fields.
- The ~360 stub records retire; 18 have a FindStat id today, so most of the rest are arithmetic statistics (`Abundance`, `BigOmega`) that FindStat doesn't cover. Those are arithmetic *functions of integers* and belong as ordinary heads in `number-theory`/`arithmetic` where they are one-argument heads, not combinatorial fields.
- Bare heads (`Inversions`) stay on the existing deprecation path.

## Plan, in order of cost

1. **Data, not code.** Import FindStat as a read-only dataset: id → collection, title, description, sage source, and a small sample of `StatisticData`. No behaviour change. (Crawl is done.)
2. **Examples and checks for the 58 matched** from step 1's data: `known` rows with `source: FindStat St…`.
3. **Field syntax** and the `fields` rows in the resolver; stubs retire; collection pages gain the sections. This is the design-sign-off step: it changes spelling and the docs shape.
4. **The ~1000 on existing carriers**, by hand or by translating Sage source into Epsil where mechanical (reading `x.number_of_inversions()` is not mechanical; a handful of idioms are). Each lands with its FindStat table as the oracle, so wrong definitions fail at once. This is the long tail and can be farmed out as lanes by collection.
5. **Maps**, with `MapData` as the oracle, same way.
6. New carriers (graphs, posets) as their own libraries, each with its stats.

## Open questions

1. **`x.Name` or `Name(x)`?** Field access sugar reads well and carries discoverability (completion, Information), but it adds syntax; `CombinatorialStat(x, "Name")` stays valid underneath either way. Does it fit Epsil, or is it just the notation layer (`Name`, then `x.Name` printing)?
2. **Do fields get their own addressable page** (`/reference/symbol/Permutations/Inversions`), or only sections on the collection page?
3. **Arithmetic statistics** (`Abundance`, `BigOmega`, `AliquotSum`…): confirm they are plain number-theory heads and leave the combinatorial-field mechanism.
4. **Statistics defined on more than one collection** (a field both permutations and signed permutations have, same name, perhaps different statistics): the existing answer is "dispatch by type, merge only on value agreement". Does a field page then list per-carrier definitions side by side?
5. **License and etiquette for FindStat's data**: the site publishes the JSON per statistic and asks crawlers for 20 s delay; we crawled within that. Before committing any sample or Sage source, ask the maintainers (info@findstat.org) what attribution and reuse they want.
