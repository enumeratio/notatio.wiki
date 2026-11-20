# Posets

> **Speculative.** Partly adopted: the first slice, the `Poset` carrier and its first statistics, landed in #1354. The collection landed in #1384 (§11, as built). A second batch of statistics is built in #1386 (§12), and `IsLattice` with the lattice statistics landed in #1387 ([[Lattices|Speculative-Lattices]]). The rest is a proposal.

Adds finite posets as a combinatorial carrier so FindStat's `Posets` and `Lattices` collections (85 and 34 statistics in the crawl, none adopted) have somewhere to land. Graphs are out of scope; the last section says what carries over.

"Measured" below means I computed it from the crawl (`~/Playground/@enumeratio/findstat-crawl`) or from posets I generated in Python; "assumed" means reasoned, not run. "Probed" means run once through compute-engine 0.187.1, on a handful of values. Apart from the probe in §1, nothing here has been compiled through compute-engine.

## Recommendation

Add one carrier, `Poset`, with plural `Posets(n)` listing unlabeled posets by canonical representative, in a new `posets/` area of `@notatio/combinatorics` beside `graphs/`. `Lattices(n)` is a restriction of `Posets(n)`, not a second carrier. A value is a naturally labeled list of lower covers, so statistics read it with no packed `n`. Canonical form is a TypeScript kernel held to an Epsil definition that is plain brute force, and `Posets(n)` through n = 8 comes from that kernel.

The work splits in two, because the statistics do not need the collection. Graph statistics are held to FindStat object by object, with no canonical form and no unlabeled collection, and the same mode serves posets (§5).

- **First slice: the carrier and the statistics** (built, #1354). The `Poset` carrier, the FindStat reader, the object-wise crosscheck, and 28 of the 85 statistics that need only the order relation. No collection, no canonical form. §10 is the plan a builder works from.
- **Second slice: the collection** (landed, #1384; §11). `Posets(n)`, the canonical-form kernel, `CanonicalPoset` and `IsIsomorphicPoset`, the glyph. Its answers, 2 and 3 in §9, are decided, as are 1, 5 and 6, which the first slice needs.
- **Third slice: more statistics** (built, #1386; §12). Seventeen more, by subsets and by tables over the order ideals. Their caps are built in #1388.

## What exists

- `@notatio/incidence` (`packages/symbols/algebras/incidence`) has `Chain(n)`, `BooleanLattice(n)`, `DivisorLattice(n)`, `IncidenceAlgebra`, `PosetElements`, `PosetInterval`, `PosetSumDown`, `PosetZeta`, `MoebiusFunction`, `MoebiusInvert`. They are held expressions over a TypeScript `Poset` interface in `src/poset.ts`; there is no `Poset` head or type. `PosetElements`, `PosetSumDown` and `PosetZeta` are typed to accept only those three expressions. So the names `Poset` and `Posets` are free, and the `Poset*` heads are incidence-algebra heads that we widen later, not collisions.
- `@notatio/structures` protocols `PartialOrder` (`Compare`, NaN when incomparable) and `Lattice` (`GreatestLowerBound`, `LeastUpperBound`) describe a type whose values are ordered (numbers, partitions by dominance). A poset as an object is the other thing: a structure whose elements are ordered. The protocols are not usable for the carrier. They are usable for building a `Poset` from an ordered collection (`Poset(IntegerPartitions(5))` through `Compare`), a later constructor overload. **`Lattice` is a protocol name, so no singular `Lattice` carrier.**
- `LinearExtensionCount` (`reference/LinearExtensionCount`) is a tree statistic that happens to count linear extensions of the tree poset. No poset carrier was involved; since #1386 the head takes a `Poset` too (§12).
- Graph precedents: `LabeledGraph` is `tuple<integer, list<list<integer>>>` with `carrierParams: 1` (`graphs/src/carrier-data.ts`); `IsIsomorphicGraph` is brute force over n! with a cheap prefilter and declines past 9 vertices; `UnlabeledFreeTrees` and `RootedUnlabeledTrees` are isomorphism-class collections, but they rank through counting tables specific to trees, which posets don't have.
- **Graph statistics are the template.** The `graphs/` area holds well over a hundred FindStat statistics on `LabeledGraph` (`graphs/src/statistics.ts`). Each definition reads `_x = Tuple(n, edges)` through one helper, `withGraph`, which guards the graph with no vertices and binds `n` and `edges` with their types. Each has an independent reading (`graphs/tests/graph-findstat-readings.ts`), a generated record, and a FindStat row.
- **The crosscheck has an object-wise mode.** FindStat lists graphs up to isomorphism and we list them labeled, so a per-size distribution cannot match. `OBJECT_WISE` in `findstat/tests/crosscheck-sweep.ts` is a table with one entry per carrier (`LabeledGraph: { standard: 5, deep: 7 }`): each FindStat object is read, the statistic evaluated on it, and the value held to its row. `findstat/tests/graph-crosscheck.test.ts` requires at least one comparison and an empty `skipped` list. It needs no canonical form and no collection of ours.

## 1. What an object is

FindStat spells a poset `([(0,1),(0,2)],3)`: cover relations `(a,b)` meaning a < b, on 0..n−1, then n. Measured: all 111,738 rows in the two collections parse that way, and the direction is a < b (a model of "minimal elements" matches `St000068`'s 902 rows with n ≤ 7).

The spelling is FindStat's own labeling, not a canonical one we can recompute: 72,104 of the 111,738 rows (64.5%) have a cover (a,b) with a ≥ b, so it is not even a natural labeling. But each isomorphism class has exactly one spelling: I canonicalized every row with n ≤ 7 (1,598 classes across both collections) and found no class with two spellings, and no statistic with two rows in one class. Counts of classes seen are 1, 1, 2, 5, 16, 63, 318 for Posets n = 0..6 and 1, 1, 1, 1, 2, 5, 15, 53 for Lattices n = 0..7, which are the known counts.

**Value.** `Poset` is `list<list<integer>>`: entry i (elements are 1-based, like our other carriers' values) is the ascending list of elements that i covers, and every one is less than i (a natural labeling). n is the length. The 3-chain is `[[],[1],[2]]`, the V is `[[],[1],[1]]`, the antichain is `[[],[],[]]`.

Why this and not `(n, covers)` like `LabeledGraph`:
- No packed params, because none is needed. A graph packs `n` because an edge list cannot show an isolated vertex; a list of lower covers has one entry per element, so `n` is its length. A packed tuple would work (graph statistics read `Tuple(n, edges)` through `withGraph`), and would cost every definition an unpacking it has no use for.
- Natural labeling means the down-set of i is the union of the down-sets of its lower covers, all with smaller index, so the order relation is one pass in index order rather than n rounds of closure. Probed: it compiles (below).
- Canonical form stays inside the carrier (below).

**Probed on compute-engine 0.187.1.** An empty inner list is not a problem.
- `[[],[1],[1]]` types `list<list<integer>>`. A value whose inner lists are all empty types `matrix<never^(n x 0)>` and the empty poset `[]` types `list<never>`; both match `list<list<integer>>`.
- Three definitions compile with `_x` typed `list<list<integer>>` and agree with the interpreter on the V, the 3-chain, the 3-antichain, the point and the diamond: the number of covers, the number of minimal elements, and the number of relations. The last builds the strict order as a flat row-major list of n² entries with the typed `fold` of `collections/src/families/tables.ts`, one row per element in index order.
- On the empty poset the relation count compiles to 0 but stays unevaluated when interpreted: `At` of a literal empty list is an error at canonicalization. So poset statistics take a `withPoset` helper that answers the empty poset first, as graph statistics take `withGraph`.

No sentinel is needed.

`valid` checks: entries ascending, each below its index, and no cover implied by two others (transitively reduced). The constructor does not reduce; reducing an arbitrary relation is a conversion overload.

**Isomorphism.** A statistic is an invariant, so it never needs the canonical form. Four things do: rank in `Posets(n)`, `Unique`-style statistics over derived posets, comparing a map's poset output with FindStat's, and matching the crawl in `find-findstat.ts`. Heads: `CanonicalPoset(P)` (Wolfram has `CanonicalGraph`) and `IsIsomorphicPoset(P, Q)` (follows `IsIsomorphicGraph`). Equality of values stays structural; two isomorphic values are not equal.

**Canonical form.** The strict order read as bits for pairs (1,2), (1,3), …, (n−1,n), first pair most significant, is the code; the canonical labeling is the natural labeling with the least code. The code is an invariant and determines the poset, so it is complete. It fits a double through n = 10 (45 bits).

The Epsil definition is brute force over natural labelings, correct and only usable to about n = 6. The kernel does color refinement first (down-set size, up-set size, then the multiset of neighbors' colors), collapses twins (elements with equal up- and down-sets), and searches the rest. Measured on all classes (generated, counts match 1, 2, 5, 16, 63, 318, 2045, 16999, 183231 for n = 1..9):

| n | classes | labelings per class after refinement: mean / max | after twin collapse: mean / max |
|---|---|---|---|
| 6 | 318 | 7.1 / 720 | 1.57 / 36 |
| 7 | 2045 | 7.7 / 5040 | 1.52 / 36 |
| 8 | 16999 | 7.8 / 40320 | 1.55 / 576 |

Brute force over all natural labelings averages 105 per class at n = 7 and 329 at n = 8 (their linear extension counts) but reaches n! on the antichain. A kernel is justified under the rule: the definition stays the meaning, the kernel is the verified fast path (agreement test through n = 6, then counts against A000112 and the crawl). Whether refinement can be written in Epsil without `Sort` is open; a color can be ranked by counting distinct smaller colors and a multiset of colors summed as Σ B^color with B = n+1, exact for n ≤ 13. That is assumed, not tried.

Cost in Python, single thread, unoptimized: building all classes through n = 9 by adding a maximal element to each class below (every poset has one, over each order ideal) and deduplicating by canonical form took 49 s. Canonical-form calls: 766, 5,439, 48,346, 550,338 for n = 6..9. This is the generation algorithm; the same kernel serves it.

## 2. Carrier and collections

- `Poset`, type `poset`, id `poset`, plural `Posets` (`structures/src/carriers.ts` `Carrier` record). Stub record `reference/Poset/` with `catalogCarrier: true` as `DecoratedPermutation` and `PerfectMatching` have today.
- `Posets(n)`: one canonical representative per isomorphism class, ordered by the code (numeric, as for cut sets and bit vectors). The antichain is first and the chain last. FindStat's and Sage's orders are not stable, so nothing is borrowed. Count is A000112: 1, 1, 2, 5, 16, 63, 318, 2045, 16999, 183231 (measured through n = 9); 2567284 at n = 10 is from memory.
- Rank, unrank, count, membership: the sorted list of canonical codes for n. Unrank is `At`; rank is `IndexOf` after `CanonicalPoset`; membership is `valid` plus "equals its own canonical code".
- **Where the list comes from.** The family's `fast` kernel (`FastKernel` in `collections/src/families/epsil.ts`: `count`, `unrank`, `rank`, `valid` in TypeScript) generates the classes of size n the first time it is asked and keeps them for the process. The Epsil definition is the meaning: the codes c in `0 .. 2^C(n,2) − 1` that are a strict order and equal their own canonical code, in ascending order. `tests/fast-kernels.test.ts` holds the two together on the sizes the definition can reach, and the counts are held to A000112 past that.
- **Why not a table file.** A family's `tables` is an Epsil expression that evaluates to a flat list of integers, built once per parameters; it is hashed into the family and compiled with it. No family holds a large literal, nothing the build writes is a data table, and no record or table is loaded on demand. A generated table would be the first of its kind. Generation is cheap enough not to need one: 5,439 canonical-form calls at n = 7 and 48,346 at n = 8 (§1).
- Feasible n: the Epsil definition through 4 in the standard run and 5 in a deep one (1,024 codes, at most 120 labelings each); the kernel through 9 as built (§11), declining past it with a message. The plan had been 8, with n = 9 (183K classes) waiting for records loaded on demand.
- **Lattices.** `Lattices(n)` restricts `Posets(n)` by `IsLattice` (every pair has a join and a meet) and takes the induced order, per the restriction ruling. Measured: filtering my generated posets gives 1, 1, 1, 2, 5, 15, 53, 222 for n = 1..8, equal to the crawl's complete rows. Past n = 8 the filter over `Posets` is too slow and the table carries its own lattice list. FindStat's `Lattices` maps to the `Poset` carrier with this restriction; there is no `Lattice` constructor.
- **Labeled or naturally labeled as their own carriers.** By the carrier-choice rule they qualify: they are counted (labeled posets 1, 3, 19, 219, 4231, 130023; naturally labeled 1, 2, 7, 40, 357, 4824; both measured n ≤ 6) and ordered. No crawl collection or statistic uses them, so they are `LabeledPosets(n)` and `NaturallyLabeledPosets(n)` as later restrictions of the same carrier, with `Posets(n)` the canonical-section restriction. Since the carrier value is already naturally labeled, only the first needs a wider `valid`.

## 3. Triage of the 85 Posets and 34 Lattices statistics

A regex pass over title, description and Sage code, then 32 hand corrections of misfires and refinements (it first put `St000639`, the relation count, under algebraic because the description mentions the incidence algebra). Buckets are by what the definition needs.

| Bucket | Posets | Lattices | Examples |
|---|---|---|---|
| Order only (closure, local counts) | 21 | 18 meet/join-local | `St000068`/`069` extremal elements, `080` rank, `181` components, `189` size, `327` covers, `527` width, `528` height, `639` relations, `717`/`1268` ordinal summands, `1396`–`1398` incomparable triples, pairs and V's, `1717`/`1718` intervals, `1902` potential covers; lattices `St001621` atoms, `1622` join-irreducibles, `1624` breadth, `550` modular elements, `1833` linear intervals |
| Subset families: chains, antichains, ideals | 20 | 0 | `070` antichains, `071`/`909`/`910` maximal chains, `180` chains, `912` maximal antichains, `307`/`1782` rowmotion, `656` cuts, `680` Hackendot, `1709`/`1815` order-preserving maps |
| Möbius | 2 | 1 | `914` sum of μ, `1890` max magnitude; lattice `St001625` |
| Linear extensions | 10 | 0 | `100` count, `298` order dimension, `632` jump number, `848`–`850` balance, `1105`/`1106` greedy, `1510` evacuation, `1779` promotion |
| Order polytope, order complex | 7 | 0 | `104`, `151` facets, `1300`/`1301` order complex, `1532`–`1534` cone Poincaré |
| Algebraic (Coxeter, modules, quiver) | 11 | 5 | `1472`, `1634`, `1635` Coxeter matrix, `1631`–`1633`, `1636` modules (GAP/QPA), `1942` quiver loops; lattices `1630`, `1875`–`1878` |
| Automorphisms and endomorphisms | 4 | 0 | `633`, `634`, `635`, `1399` |
| Isomorphism or the whole collection | 10 | 2 | `1664`, `1095`, `1343`, `640`/`641` (canonical form of derived posets); `524`–`526` (all posets of size n); `281`/`282` (preimage of a tree map); lattices `1619`, `1666` |
| Lattice sublattice enumeration | 0 | 8 | `1620` sublattices, `1626`, `1677`/`1679`/`1681` subsets with meet 0, `1754` tolerances, `1618` Frattini, `1881` factors |

Totals check: Posets 21+20+2+10+7+11+4+10 = 85; Lattices 18+1+8+5+2 = 34.

Reading it:
- 43 of the 85 posets (basic, subset families, Möbius) and 19 of the 34 lattices (meet/join-local plus Möbius) need only the order relation and, at most, enumerating subsets. Subset enumeration is cheap at these sizes: order ideals per class average 23.6 (max 128) at n = 7 and 32.4 (max 256) at n = 8, measured, and linear extensions count by dynamic programming over ideals, so cost is ideals × n, not n!.
- Some geometric ones are closed forms. `St000104` equals covers + minimal + maximal elements (Stanley); I checked it against all 405 rows. The others in that bucket (chain polytope facets, Betti numbers, cone polynomials) are not reached by a first batch.
- The algebraic bucket (16 across both) stays out. `@notatio/quiver` exists (not examined) and may reach `St001942` later. Lattice `St001630` and `1875`–`1878` carry no Sage code at all.
- The isomorphism bucket is the one that makes canonical form load-bearing, and the last two rows of the table are different: `524`–`526` need `Posets(n)` itself and an order polynomial or polytope per member, and `281`/`282` need the tree-to-poset maps.
- Hazard found while modeling: `St000845` is titled "covered by an element" but its rows and Sage code (`max out_degree`) give the number of elements covering one. `St000846` is the mirror. I modeled 14 statistics against every crawl row with n ≤ 7 (about 12,000 rows, from `St000068` to `St001397`, Möbius sum included): all agree except `845`, which agrees under the code's reading (1,249 of 1,249). Model against rows first, as the batch briefs already say.

## 4. Compile shape

The first bullet is probed (§1); the rest is assumed.

- Input is `_x`, the lower-cover lists. A statistic first builds the relation as a flat row-major `list<integer>` of n² 0/1 entries, one pass in index order. Flat because the typed `fold` takes a `list<integer>` accumulator (`collections/src/families/tables.ts`, 6th argument), and a nested `list<list<integer>>` accumulator has no precedent here; `set-partitions/src/statistics.ts` builds its nested `crossing` matrix with `Map`, not a fold.
- The statistics core (`CORE` in `tests/statistics-core.test.ts`) has `Sort`, `Ordering`, `Contains`, `Join`, `Mod` and `Divide`, and no bit operations. A definition that needs another head needs a deliberate edit to `CORE`. Graph statistics enumerate vertex subsets as bitmask folds through `Mod` and `Divide` (independence, cliques, matchings); poset subset families can do the same.
- Chains and antichains: enumerate subsets of `Range(1, 2^n)` by digit extraction, or DP over ideals. n ≤ 8 is at most 256 ideals. The risk is `And` over partial operands and `If` branches of different shape, both on the 0.177 rules list.
- Walks over linear extensions (`St000848`–`850`, `1105`, `1106`, `1510`, `1779`) and order dimension (`298`) are heavier than the ideal DP: assumed to need per-pair DP or a search, and may decline.
- Recursion over ideals (`St000680`, the Grundy value) needs memoization the compiler does not have; likely interpreted.

## 5. Crosscheck wiring

Statistics are held to FindStat object by object, the mode graph statistics use (`OBJECT_WISE`, "What exists"). It needs a reader and a table entry, and no collection or canonical form. The finder and the map check are different: they compare spellings, and that is where canonical form is needed.

**For the statistics (first slice):**

- `findstat/src/objects.ts`: `READERS.Poset` parses `([(a,b),…],n)` (the `graph()` parser there already reads this spelling), relabels to a natural labeling in TypeScript, and returns lower-cover lists; `size` is n. Add `"Posets": "Poset"` and `"Lattices": "Poset"` to `COLLECTION_CARRIER`.
- `findstat/tests/crosscheck-sweep.ts`: `OBJECT_WISE.Poset = { standard: 5, deep: 7 }`. The crawl is complete through n = 6 for 70 of the 79 Posets statistics with rows there, and partial at n = 7; an object-wise check compares a partial size as far as it goes.
- A test beside `graph-crosscheck.test.ts` for the poset heads, with the same two floors: at least one comparison, and `skipped` empty.
- **The committed snapshot cannot test posets as it is.** The standard run reads `findstat/data/statistics.json`, which keeps the eight shortest spellings per statistic; the whole crawl is read only in a deep run with `FINDSTAT_CRAWL` set, and no workflow sets it, so CI sees the snapshot alone. For `St000068` the eight rows are the antichains of sizes 1 to 8. Answer 6 in §9 changes the sample for these collections.

**For the finder, the tally mode and the maps (second slice and later):**

- A tally by size (`COLLECTIONS` in `crosscheck-sweep.ts`) becomes possible once `Posets(n)` exists. It adds nothing the object-wise check lacks, since each class has one spelling (measured, n ≤ 7).
- `packages/reference/scripts/find-findstat.ts`, `CARRIERS.Poset`: `collection: "Posets"`; `sizes` 1..6 and `small` 1..5 (sizes with complete crawl data; Lattices 1..7); `objects` from the table; `box` to the value. The FindStat domain id (`Cc00xx`) is not verified: the repo uses only Cc0001, 2, 5, 6, 9, 10, 21, and the API's collection listing (ids only, no names) has Cc0007, Cc0012–Cc0014 and Cc0017–Cc0030 besides.
- **`spell` is the trap.** `findInCrawl` looks up `data.has(carrier.spell(object))`. Our canonical labeling is not FindStat's, so every lookup misses, `checkable.length < sweep.length * 0.9` fails, and every candidate is dropped with `—`. Fix: in crawl mode key the crawl by `CanonicalCode(parse(spelling))` and spell ours the same way. The online finder (`find`) posts our spelling; whether FindStat canonicalizes it is unverified, so poset matching is crawl-mode only.
- A silent skip stays open: a statistic whose carrier is in neither `COLLECTIONS` nor `OBJECT_WISE` is never compared and never reported (the first `continue` of the sweep in `crosscheck-sweep.ts`). The poset test's floors cover the poset heads; a floor for every carrier is its own change.
- Maps (31 in `MapsDatabase` touch posets or lattices). The map check compares our image with FindStat's by `JSON.stringify` (`findstat/scripts/check-findstat-maps.ts`, `findstat/tests/map-findstat.test.ts`). A poset-valued map such as `Mp00125` (dual) or `Mp00013` (tree to poset) yields our labeling, so both sides go through `CanonicalPoset` first. It would be the first map compared up to isomorphism.

## 6. Reference and display

Needed first: the stub record, `Posets(n)` with `enumerate:` and `carrier: Poset`, and one `glyph:` kind so the collection table (`notatio-collection-table`'s glyph column) shows a picture. The existing kinds are in `frontend/src/glyphs.ts` and chosen by the record's `glyph:` field through `scripts/build-glyphs.ts`; `treeLayout` is the nearest layout. A Hasse diagram needs a layered layout: rows by height, order within a row by a barycenter pass, which is adequate at n ≤ 8 (not tried). A `hasse` glyph kind is the cheap route; `GraphicsBox` lowering for glyphs is parked (BL-152), so don't wait on it.

Can wait: a `Show` frame, interactive Hasse editing, `Graph` interop (Wolfram's `Graph` head is inert, `Graph` has no drawing today), and a lattice-specific picture.

## 7. External conventions

- **Wolfram.** No poset type in the built-ins. `packages/wolfram/src/system-names.ts` has `TransitiveReductionGraph`, `TransitiveClosureGraph`, `TopologicalSort`, `AcyclicGraphQ`, `RelationGraph`, `CanonicalGraph`, `IsomorphicGraphQ`, `GraphAutomorphismGroup`, and none of `HasseDiagram`, `PartialOrderQ` or `LatticeQ`. The Function Repository has `HasseDiagram` (a binary relation and a set, returning a `Graph`); I checked once and only that. Legacy Combinatorica has `HasseDiagram`, `PartialOrderQ`, `MaximumAntichain`, `MinimumChainPartition` (`Combinatorica-Audit` §1.7). So the oracle maps a `Poset` to a directed `Graph` of its covers, and `CanonicalPoset` has no Wolfram counterpart beyond `CanonicalGraph` of that.
- **Sage.** `Poset`, `Posets(n)`, `LatticePoset`, `cover_relations`, `hasse_diagram`, `canonical_label`, `is_isomorphic`, `chains`, `antichains`, `linear_extensions`, `order_ideals_lattice`. Sage's `Poset` is the origin of FindStat's spelling. `Posets(n)` is a generator, not an ordered collection.
- **Mathlib.** `PartialOrder`, `Lattice`, `Order.CovBy`, `IsChain`, `IsAntichain`, `Order.Ideal` — names from memory, not checked. Mathlib has no unlabeled finite poset object.
- **Names.** Follow `no-abbreviations`: `IsLattice`, `IsIsomorphicPoset`, `CanonicalPoset`. Do not mint `Chains`/`Antichains` for subsets: `Chain(n)` already means the n-element chain poset. Extend the existing `Poset*` pattern (`PosetChains`, `PosetAntichains`, `PosetOrderIdeals`) or name them after what they list; this is an open question below.

## 8. Phases and rough cost

Estimates in builder-lane batches, not measured.

1. **Carrier and first statistics** (one PR; §10). The `posets/` area, the carrier, the reader, the object-wise crosscheck with the larger snapshot, and 28 statistics with their readings and records. Largest risk: a FindStat title that disagrees with its rows, as `St000845` does.
2. **The collection** (one PR). `Posets(n)` through n = 8: the kernel (canonical code, generation by adding a maximal element), the Epsil definition with its agreement test, the counts against A000112, `CanonicalPoset`, `IsIsomorphicPoset`, the collection record, a `hasse` glyph. The first kernel can search every natural labeling: at most n! on the antichain (40,320 at n = 8) and a few hundred on average. Refinement and twin collapse (§1) are the optimization if generation at n = 8 measures too slow.
3. **More statistics**, in batches as the graph statistics went: the subset families, the linear-extension ones by dynamic programming over ideals, then the isomorphism bucket, which needs phase 2. A second batch is triaged: 17 statistics, each modeled in Python against every crawl row through n = 7 with no disagreement (maximal antichains and chains by size, cuts, interval-closed sets, linear extensions, the jump number, the balanced-pair counts, greedy extensions, and two counts of chains of ideals). Nine need only the first slice's techniques (subsets by bitmask, walks along covers); eight need a table over the order ideals, built as a fold over bitmasks in increasing order, which is new and is tried first. The names it proposes are decided (Dean, 2026-11-15): `LinearExtensionCount` joins the existing tree head as an overload, and the cuts are `CutCount`. **Decided (Dean, 2026-11-17): the batch lands uncapped**; its caps come as each statistic's `where` once the domain predicate is in ([[Lattices|Speculative-Lattices]], question 1). Built in #1386 (§12).
4. **Lattices.** `IsLattice`, `Lattices(n)` as the restriction of `Posets(n)`, and the 18 meet- and join-local statistics. Designed and modeled against the crawl on [[Lattices|Speculative-Lattices]]: 23 of the 34 statistics, with no collection needed. A lattice statistic on a poset that is not a lattice has no value and stays unevaluated, so these wait for `IsLattice`.
5. **Incidence bridge and conversions.** `incidence` adds `combinatorics` to `extends`; `Poset(n, relations)` and `Poset(ChainPoset(4))` as constructor overloads; `PosetElements`, `PosetZeta` and `MoebiusFunction` accept `poset`; the subset-family collections; poset-valued maps.
6. n = 9 as a record loaded on demand; the algebraic bucket only if the quiver package helps.

**What carries to `Graphs`.** The crawl spells graphs the same way: `([(0,1),(0,2),(1,2)],3)`, and rows are complete through n = 7 (1, 2, 4, 11, 34, 156, 1044 classes, measured as distinct spellings; n = 8 is partial). What transfers: the `CanonicalCode` kernel (refinement, twin collapse, search; graphs use vertex addition and a symmetric adjacency code), crawl-mode matching by canonical key, the size-sampled snapshot, the silent-skip floors, generation by canonical augmentation, and `IsIsomorphic…`/`Canonical…` heads (`IsIsomorphicGraph` is the existing brute-force one and would be replaced by the kernel). What doesn't: the natural-labeling trick and the lower-cover shape. A graph has no linear extension to label it by, so its canonical code is the least adjacency code over all refinement-respecting labelings. Design the kernel on adjacency from the start with the natural-labeling constraint as a poset-only filter. Whether the unlabeled graph carrier is `Graph` or something else is unsettled and not decided here; `Graph` is already Wolfram's inert head.

## 9. Questions, with recommended answers

Each answer gives the recommendation, the reason, and what it rests on in the repository. All six are decided as recommended: 1, 5 and 6 on 2026-11-14 and 2, 3 and 4 on 2026-11-15 (Dean). Answers 2 and 3 gate the collection, and answer 4 the subset-family collections.

1. **Value shape.** Decided: naturally labeled lower-cover lists, `list<list<integer>>`, with n the length. Not `(n, covers)`.
   - A graph family passes its own n to the carrier constructor (`Tournament(n, edges)`) because an edge list cannot show an isolated vertex. A lower-cover list has an entry for every element, so a packed n has nothing to add.
   - The earlier deciding fact, that no statistic reads a packed carrier, no longer holds: graph statistics do. The pair would work, at the cost of an unpacking in every definition.
   - The risk that argued for the pair is retired: empty inner lists type, interpret and compile (§1, probed).
   - The pair is still wanted as input, since it is FindStat's and Sage's spelling. A conversion is an overload of the target's constructor, so it is `Poset(n, relations)`: any acyclic relation, relabeled and reduced. It comes with the conversions (phase 5). Until then the FindStat reader does the same in TypeScript at the boundary.

2. **Order of `Posets(n)`.** Decided: ascending canonical code, stated in the record as the order the canonical form implies.
   - A collection has one order, set by the shape of what is ordered, and bit vectors order numerically: `Tournaments`, `LabeledGraphs` and `AlternatingSignMatrices` already do. The canonical code is a bit vector.
   - The canonical representative is the labeling of least code, so ordering by code uses one definition for the representative and for its rank. Any other order needs a second.
   - "By number of relations, then code" is another order, and so another collection. The precedent is `LabeledGraphsByEdges(n, m)` beside `LabeledGraphs(n)`. If the graded listing is wanted, it is `PosetsByRelations(n, k)`, later.
   - To settle before the collection ships: which pair each bit stands for. Use the pair numbering of `LabeledGraphs` (`graphs/src/families/epsil.ts`: edge k is present when bit k − 1 of the rank is set). A naturally labeled poset is determined by its comparability graph, so its code is then that graph's rank in `LabeledGraphs(n)`, and the order of posets is the induced order of a collection that exists, which a test can hold. §1 puts the first pair in the most significant bit instead; nothing measured there depends on the choice, and the antichain is first and the chain last under either.

3. **Where the table starts and stops.** Decided: no table file. The kernel answers through n = 8 from classes it generates on first use; n = 9 waits for records loaded on demand. As built, generation reaches n = 9 in about five seconds, so the kernel answers it too and nothing waits (§11).
   - The repository has no mechanism for a data table (§2): `tables` is an expression, the build writes compiled code and small derived records, and nothing loads on demand. A `fast` kernel is the mechanism it does have, with a test that holds it to the Epsil definition.
   - Generation is cheap at these sizes (48,346 canonical-form calls at n = 8), so a table saves little.
   - What would change this: the first `Posets(8)` measured in a browser. If it takes more than about a second, build a table for n = 8 alone, written by the package's `build`, gitignored, and held to the kernel by a test.
   - Stopping at n = 7 is also defensible, since the crosscheck never reads past it. With a kernel, n = 8 costs nothing more to offer.

4. **Names for subset families.** Decided: `Antichains(P)`, `OrderIdeals(P)`, `LinearExtensions(P)` and `Chains(P)`, with incidence's `Chain(n)` renamed `ChainPoset(n)`.
   - A plural head is a collection and its singular builds a member. `Chain(n)` builds a poset, so `Chains` would read as the collection of those. The clash is in `Chain`, not in `Chains`.
   - `Chain(n)` is the odd one of its family: `BooleanLattice(n)` and `DivisorLattice(n)` say what they build. Sage names the same constructors `ChainPoset` and `AntichainPoset`. A rename is made early and without an alias, and it is small: the head is named in about twenty files outside its own record, nearly all in `incidence` (its source, tests and docs, and the examples of seven sibling records), plus a test each in `reference` and `frontend` and the site's ledger; measured at origin/main.
   - A head that takes an object and returns its parts carries no prefix where the name is clear: `ConnectedComponents(g)`, `EdgeList(g)`, `VertexList(g)`.
   - Each is a collection of members of an existing carrier (`Finset` for antichains, ideals and chains, `Permutation` for linear extensions) and declares its order: by size and then lexicographic for the subset families, as `Subsets` is ordered, and lexicographic for linear extensions.
   - If the rename is declined: `PosetChains(P)` for that one, the others as above.
   - The first slice is not affected. Its heads are statistics, named from the catalogue.
   - What such a collection is in this codebase, where every family parameter is a number today, is worked out on [[Collections of an object|Speculative-Collections-of-an-Object]].

5. **Package edge.** Decided: the carrier lives in `combinatorics`, and `incidence` adds `combinatorics` to its `extends` when the bridge lands.
   - Both are `extension` packages. `combinatorics` extends `structures`, `residues` and `groupalgebra`; `incidence` extends `structures`. Neither direction makes a cycle (`manifest/tests/hierarchy.test.ts`).
   - What a carrier with statistics needs is inside `combinatorics` and reached by relative import, not exported: the area registry, the statistics machinery, the FindStat readers and crosscheck, the generated records. A carrier in `incidence` would need those exported, or `combinatorics` would have to extend `incidence` to hold the statistics, which puts an algebra package under the largest library.
   - The dependency then reads the right way round: an incidence algebra is built on a poset.
   - If combinatorics moves into compute-engine's repository, the carrier goes with the other carriers and `incidence` stays a client of it.
   - The first slice does not touch `incidence`.

6. **Snapshot size.** Decided: grow it, by a sampling rule per collection. For a collection compared object by object, the snapshot keeps every row up to a size instead of the eight shortest spellings: Posets through n = 5 (88 rows a statistic: 1, 1, 2, 5, 16 and 63 classes for n = 0 to 5) and Lattices through n = 6 (26 rows).
   - CI sees only the snapshot: the whole crawl is read in a deep run with `FINDSTAT_CRAWL` set, the crawl is a local directory, and no workflow sets the variable. A deep-run-only check is therefore a check on one machine.
   - The eight shortest spellings are antichains, on which most statistics are n or 0. A wrong definition passes.
   - The snapshot is an external one, committed by its own script (`packages/reference/scripts/collect-findstat-data.ts`, where `smallest(raw.StatisticData, 8)` picks the rows), and the important cases belong in the standard run.
   - Size, estimated and not measured: about 8,400 rows for the 119 statistics, a few hundred KB on a file of 949 KB.
   - The file has other readers, which must take a sample of any length: `frontend/scripts/build-carrier-statistics.ts`, `src/statistics/generate-entries.ts`, `web/.vitepress/data/carrier-fields.ts` and `findstat/tests/objects.test.ts`.
   - Graph statistics have the same weakness, since their eight shortest spellings are the graphs without edges. They can take the same rule in a change of their own.

## 10. First slice: the builder's plan

One pull request: the `Poset` carrier and 28 statistics, each held to FindStat object by object. It adds no collection and no canonical form. The template is the `graphs/` area and the change that opened graph statistics ("the first graph statistics, compared with FindStat object by object"); `git show --stat` on that commit lists every file such a change touches.

Paths are under `packages/symbols/combinatorics/combinatorics/` unless they start with `packages/`.

**The value.** `Poset(covers)`: `covers` is a list with one entry per element, entry i the ascending list of the elements i covers, each less than i. The empty poset is `Poset([])`. Examples: the V is `[[],[1],[1]]`, the diamond `[[],[1],[1],[2,3]]`.

**New area `posets/`**, file for file as `graphs/`:

- `src/carrier-data.ts`: `POSETS_CARRIERS`, one record: `{ name: "Poset", type: "poset", shape: "list<list<integer>>", id: "poset", plural: "Posets" }`. No `carrierParams`.
- `src/declare.ts`: `declarePosetsArea`, as `declareGraphsArea` without the families line.
- `src/statistics.ts`: the definitions, `on = "Poset"`, over `_x`. Two helpers that every definition goes through:
  - `withPoset(body, otherwise = 0)`: `If(Length(_x) = 0, otherwise, …)` binding `n` as an integer, as `withGraph` does. The guard is needed: on the empty poset an interpreted `At` of a literal empty list is an error (§1).
  - `withRelation(body)`: binds `below`, the strict order as a flat row-major `list<integer>` of n² entries, where entry `(i − 1)·n + j` is 1 when j < i in the poset. It is built by the typed `fold` of `collections/src/families/tables.ts` over `Range(1, n, 1)`, appending one row per element; the cell for (i, j) is 1 when j is a lower cover of i (`Contains(At(_x, i), j)`) or lies below one (`Sum` over the covers c of `At(acc, (c − 1)·n + j)` is positive). This shape is the one probed in §1.
- `src/statistics.frontier.ts`: `POSETS_FRONTIER`, empty.
- `src/index.ts`, `scripts/entries.ts`, `scripts/collect-entries.ts`, `scripts/compile-definitions.ts`: as in `graphs/`. The sample for the generated records is `[[],[],[1],[1,2]]`, "the poset on 4 elements with 1 < 3, 1 < 4 and 2 < 4", where the statistics differ.
- `tests/poset-findstat-readings.ts`: one independent TypeScript reading per statistic, written from FindStat's definition and not from the Epsil: the poset as a boolean matrix, subsets by brute force.
- `tests/poset-statistics.test.ts`: every definition against its reading on every value through n = 4, and n = 5 in a deep run. The test generates the values itself, as every list that passes a TypeScript `isPoset` (entries ascending, each below its index, transitively reduced), and first asserts their counts: 1, 2, 7, 40, 357 for n = 1 to 5.
- `tests/statistics-generated.test.ts`: as in `graphs/`.

**Wiring outside the area**, each as the `graphs` line beside it:

- `src/carrier-list.ts`, `tests/carriers-area-split.test.ts` (`AREAS`), `src/index.ts`, `src/statistics/all.ts`, `src/statistics/compiled.ts`, `src/statistics/generate-entries.ts`, `scripts/build-generated.ts`, `scripts/stub-generated.ts`, `tests/statistics-compiled.test.ts`, `tests/statistics-bare-heads.test.ts`.
- `reference/Poset/index.md`: a carrier stub with `catalogCarrier: true` and `stub: carrier`, as `reference/PerfectMatching/`, with no `glyph` yet.
- `findstat/src/objects.ts`: `READERS.Poset` and the two `COLLECTION_CARRIER` entries (§5). The reader relabels by repeatedly taking the least-labeled minimal element of what remains, so the same spelling always gives the same value. `findstat/tests/objects.test.ts` asserts the reader's values pass `isPoset`.
- `findstat/tests/crosscheck-sweep.ts`: `OBJECT_WISE.Poset = { standard: 5, deep: 7 }`. `findstat/tests/poset-crosscheck.test.ts` beside the graph one. `graph-crosscheck.test.ts` selects every object-wise carrier today, so narrow it to `LabeledGraph`.
- `findstat/src/findstat-data.ts`: a row per statistic, `{ head, on: "Poset", findstat: [id], values }`, as the graph rows are written.
- `packages/reference/scripts/collect-findstat-data.ts` and `findstat/data/statistics.json`: the sampling rule of answer 6, regenerated from the crawl. Check the file's other readers.

**The statistics.** Model each against its crawl rows before writing the Epsil; where the rows contradict the title, follow the rows and say so in the record's note (`St000845` and `St000846` are titled the wrong way round). A statistic whose rows can't be matched goes to triage, not into the pull request. Names follow `src/statistics/naming.ts`: the catalogue's name, a count spelled `…Count`, and where the bare name is already a statistic on another carrier with another meaning, the subject in front, as `GraphLeafCount` and `GraphComponentCount` have. The names below are suggestions to check against that.

| FindStat | What it is | Suggested head |
|---|---|---|
| `St000068`, `St000069` | minimal, maximal elements | `MinimalElementCount`, `MaximalElementCount` |
| `St000189` | elements | `ElementCount` |
| `St000327` | cover relations | `CoverRelationCount` |
| `St000639` | relations | `RelationCount` |
| `St000181` | components of the Hasse diagram | `PosetComponentCount` |
| `St000080` | rank | `PosetRank` |
| `St000528`, `St000527` | height, width | `PosetHeight`, `PosetWidth` |
| `St001668` | elements minus width | `ElementCountMinusWidth` |
| `St000717`, `St001268` | ordinal summands: how many, the largest | `OrdinalSummandCount`, `LargestOrdinalSummandSize` |
| `St000845`, `St000846` | most elements covered by one, covering one | `MaximumLowerCoverCount`, `MaximumUpperCoverCount` |
| `St001397`, `St001396` | incomparable pairs, triples | `IncomparablePairCount`, `IncomparableTripleCount` |
| `St001398` | three-element subsets that form a V | `VSubsetCount` |
| `St001717`, `St001718` | largest interval, non-empty open intervals | `LargestIntervalSize`, `OpenIntervalCount` |
| `St001902` | potential covers | `PotentialCoverCount` |
| `St001813` | product of the sizes of the principal order filters | `PrincipalFilterSizeProduct` |
| `St000914`, `St001890` | Möbius function: sum of values, largest magnitude | `MoebiusFunctionSum`, `MaximumMoebiusMagnitude` |
| `St000104` | facets of the order polytope: covers + minimal + maximal | `OrderPolytopeFacetCount` |
| `St000180`, `St000070` | chains, antichains | `ChainCount`, `AntichainCount` |
| `St000071`, `St000906` | maximal chains: how many, the shortest | `MaximalChainCount`, `ShortestMaximalChainLength` |

All but three read only `below` and the cover lists. Width and the antichain count enumerate subsets as a bitmask fold, as the graph independence statistics do. The Möbius values come from the recurrence over `below` in index order, written inline.

**What proves it.**

1. Each definition equals its reading on every value through n = 4 (`poset-statistics.test.ts`).
2. Each definition equals FindStat's row on every snapshot object through n = 5, with at least one comparison per head and nothing skipped (`poset-crosscheck.test.ts`); in a deep run with the crawl, through n = 7.
3. Compiled code equals the interpreter: the build's own guard in `compile-definitions.ts`, and `tests/statistics-compiled.test.ts`.
4. The definitions stay inside the statistics core (`tests/statistics-core.test.ts`). The helper above uses `Contains`, `Join`, `Sum`, `At`, `If`, `Or`, `Fold` and `Range`, all in it.
5. The generated records are current (`statistics-generated.test.ts`), and after them `UPDATE_FORMS=1 node packages/frontend/scripts/collect-forms.ts`.
6. The gate: `node tools/ci/dist-cache.ts build`, `vp check`, the combinatorics and frontend tests. These run on a build box, not on the laptop.

**What stays out**, and where it goes:

- `Posets(n)`, canonical form, `CanonicalPoset`, `IsIsomorphicPoset`, the glyph: phase 2. So there is no distribution over a collection and no collection table for posets yet, and `Poset` values are checked only by the tests' `isPoset`, since `valid` belongs to a family.
- The Lattices statistics, `IsLattice`, `Lattices(n)`: phase 4.
- `Poset(n, relations)` and every other conversion; `incidence`; maps: phase 5.
- The other 57 Posets statistics: phase 3, in batches.
- The finder (`find-findstat.ts`): it matches by spelling and needs canonical form (§5).

## 11. The collection's kernel, measured

Added after §1 to §9 were written. It replaces the refinement kernel of §1 with a simpler one, and it takes answer 2's pair numbering as given. [[Unlabeled graphs|Speculative-Graphs]] §2 has the same search without the constraint.

**The code.** The strict order of a naturally labeled poset, read as the rank of its comparability graph in `LabeledGraphs(n)`: pairs (a < b) in lex order, pair k is bit k − 1. The canonical labeling is the natural labeling of least code.

**The search.** The pairs with first element a are a block, and blocks with larger a are more significant. Choose an element for label n, then n − 1, down to 1; a candidate must have everything above it already chosen, which keeps the labeling natural; its block is which chosen elements are above it; only the least blocks go on, and ties branch. Elements with the same up-set and down-set are one branch. No refinement.

**Heredity.** Label 1 is a minimal element and its pairs are the low n − 1 bits, so a canonical poset without its element 1 is canonical. The canonical posets on n elements are then among `q · 2^(n−1) + U`, for q canonical on n − 1 elements and U an up-set of it, and a candidate is tested by the search, stopping at the first level where a smaller block exists.

Measured in Python. The search agrees with brute force over all natural labelings on every class through n = 6, and the counts are A000112 at every size:

| n | candidates | canonical | search nodes per test | time, whole size |
|---|---|---|---|---|
| 6 | 766 | 318 | 22 | 0.2 s |
| 7 | 5,439 | 2,045 | 38 | 0.2 s |
| 8 | 48,346 | 16,999 | 63 | 2.9 s |
| 9 | 550,338 | 183,231 | 103 | 57 s |

The candidates are the canonical-form calls §1 counted for generation by adding a maximal element; this is the dual. The antichain is first (code 0) and the chain last.

What it changes:

- **n = 9 may need no table.** If TypeScript is ten or more times faster than this Python, the first `Posets(9)` is a few seconds. That is too slow for a page and fine for a kernel that keeps the list for the process. Answer 3 stands; the builder measures and decides between 8 and 9.
- **A table would be small.** The 183,231 codes at n = 9 are 201 KB delta-encoded and 34 KB after gzip (measured); the 16,999 at n = 8 are 18 KB and 4.5 KB. [[Data tables|Speculative-Data-Tables]] has the mechanism.
- **Refinement and twin collapse (§1) are not needed** at these sizes: the search visits about a hundred nodes a candidate at n = 9.

**As built** (#1384; the lane's measurements on a build box):

- **n = 9 is answered, with no table.** In a fresh process the first `Posets(7)` takes 63 ms, `Posets(8)` 0.36 s and `Posets(9)` 5.1 s, each size about fourteen times the one before. Past 9 the family declines with a message. A code of 10 elements (45 bits) is the most a double carries.
- **`CanonicalPoset` is never slow at these sizes.** Every class of each size through 9, from its canonical labeling and from two random natural relabelings, canonicalizes in under 0.1 ms.
- **Held to.** Brute force over every natural labeling on every value through 5 elements (6 in a deep run); heredity; A000112 through 9; every FindStat poset and lattice object in the snapshot canonicalizing to a member; and each of the 28 adopted statistics taking the same value on a poset and on its canonical form.
- **Where the definitions reach.** Interpreted, the collection's count, unrank and rank take a second or two through 3 elements and about 25 s at 4; membership stays under a second through 4. Compiled, the count takes 0.2 s at 5 and about 7 s at 6. `CanonicalPoset`'s definition is a few seconds through 5 elements interpreted (out of memory at 7) and through 7 compiled (57 s at 8). It builds a flat table of every permutation in a fold, since a filter over `Permutations(n)` does not materialize.
- **The heads.** `CanonicalPoset` is a combinatorial map, an Epsil body with the kernel as its fast path. `IsIsomorphicPoset` is a declared head whose meaning is equality of canonical forms.
- **The definition's limit is the map's guard.** The body only answers what the kernel declines, and the guard stops it at 6 elements. One change to shared code came with it: a map's guard is now read before a compiled body too, when the guard does not name the image.
- **Open: a value that is not transitively reduced.** The kernel declines it; the definition canonicalizes it through 6 elements, giving the reduced poset, and the call stays unevaluated past 6. The alternative is to refuse a non-reduced `Poset` outright.
- **Open: no message from `CanonicalPoset`.** `Posets(10)` and `IsIsomorphicPoset` past 10 elements decline with a message. `CanonicalPoset` past its limits stays unevaluated silently: a map has nowhere to emit one.
- **Open: provenance.** The three heads are listed as having no counterpart elsewhere. Sage has `canonical_label` and `is_isomorphic` on posets (§7), so for `CanonicalPoset` and `IsIsomorphicPoset` that label is likely wrong.
- **Nothing is shared with the graph kernel**, which had not landed. What overlaps is the pair numbering and the least-block search.
- **The glyph** is a Hasse diagram: rows by height, each row ordered by one barycenter pass over its covers.
- **Verdict rows.** The carrier now has a collection, which changes the compile samples, so the 28 poset statistics' verdict rows were collected again, as the graph statistics' were for `UnlabeledGraphs`.

## 12. The second batch of statistics, as built

**As built** (#1386; the lane's measurements on a build box). All 17 are adopted, uncapped and compiled.

- **The heads.** `LinearExtensionCount` (an overload of the tree head), `JumpNumber`, `CutCount`, `MostBalancedPairExtensionCount`, `OneThirdBalancedPairCount`, `HalfBalancedPairCount`, `ShortestMaximalAntichainCount`, `ShortestMaximalAntichainSize`, `LargestMaximalAntichainCount`, `MaximalAntichainCount`, `LongestMaximalChainCount`, `ShortestMaximalChainCount`, `GreedyLinearExtensionCount`, `ThreeChainHomomorphismCount`, `OrderPreservingSurjectionToChainCount`, `IntervalClosedSetCount`, `ChainPolytopeFacetCount`.
- **Held to.** Every crawl row through 7 elements, object by object; an independent reading by search and brute force (linear extensions by backtracking, subsets by enumeration, monotone maps enumerated, not counted through ideals) on every poset through 4 elements, 5 in a deep run; compiled code against the interpreter. `ChainPolytopeFacetCount` is a closed form held to its rows only, and they stop at 6 elements.
- **Cost, compiled** (the worst of the antichain, the chain and two parallel chains): every head answers in about 0.1 s at 8 elements. At 12 most take 0.1 to 0.8 s; `JumpNumber` takes 1.4 s, `GreedyLinearExtensionCount` 4.7 s, `OrderPreservingSurjectionToChainCount` 8.2 s and `ThreeChainHomomorphismCount` 15.7 s, the slowest, since it runs over pairs of ideals.
- **Cost, interpreted**: 12 s to over two minutes at 8 elements for the fourteen that run over subsets or ideals, and minutes at 10. A table over the ideals folds over every bitmask, so it costs about 2^n whatever the poset: a chain is no cheaper than an antichain. Three do not grow this way and stay under a second through 12: `ChainPolytopeFacetCount`, `LongestMaximalChainCount`, `ShortestMaximalChainCount`.
- **Past 2^53: not tried.** The antichain's linear extensions pass it at 19 elements and its surjections at 17. Whether compiled code declines or loses digits there is unknown, so a cap stays well below.
- **The caps** come as each statistic's `where`, a bound on the number of elements set from the compiled times and no higher than 12. The 28 statistics of the first slice have no cap either. **Decided (Dean, 2026-11-19): they are capped too**, in that lane and by the same rule. One whose cost does not grow with the subsets needs none.
  - **As built** (#1388; the lane's measurements on a build box). The bound is `Length(_x) ≤ N` in the statistic's `where`; the body is unchanged. The antichain is the slowest poset for every head.
  - **12** for most of the fourteen, where the stop decided and not the time: at 12 most answer in under half a second and `JumpNumber` in 1.3 s. **11** for `GreedyLinearExtensionCount` and `OrderPreservingSurjectionToChainCount` (3 s and 5.3 s at 12). **10** for `ThreeChainHomomorphismCount` as built, and 11 since #1402 (2.3 s there, inside the rule).
  - **The first slice.** Four of its statistics run over subsets and are capped at 12: `PosetWidth`, `ElementCountMinusWidth`, `ChainCount`, `AntichainCount`. The rest answer in under 25 ms at 16 and at 24 elements and have no cap.
  - **`PrincipalFilterSizeProduct` is capped for another reason.** It does not enumerate; a chain's product is n!, which passes 2^53 at 19 elements. Through 18 the compiled code answers in milliseconds; past it the interpreter answers, in 1 to 2.5 s through 40 elements. Built with 12, the stop written for the statistics that enumerate; 18 since #1402, the last size the compiled code carries.
  - **Held to.** Each capped head's value at its cap, on the antichain and on the chain, equals a closed form stated in the test (n! and 1 linear extensions, 2^n and n + 1 antichains), at 8 elements in the standard run and at the cap in a deep run; each is a safe integer. One element past the cap the call stays unevaluated on every route, with compiled code present and absent, and returns at once.
  - **Open: what the record says.** The generator prints the condition as written (`Length(_x) <= 12`). On `LinearExtensionCount`'s shared record the line does not say the bound is the poset's alone; the trees have none.
- **`LinearExtensionCount` is one record for trees and posets**, hand-written as `Height`'s is, with each area's generator merging its details and examples into it. Its type is the union of the three carriers. Open, as for `AutomorphismGroupSize` ([[Graphs|Speculative-Graphs]], §4): the one signature row still reads as the tree's.
- **Titles against rows.** FindStat's titles for `St000908` and `St000910` say "length"; their rows count elements, and the heads follow the rows (`St000908` is `ShortestMaximalAntichainSize`). No row was dropped.
- **Balanced pairs are unordered.** FindStat counts `{x, y}` once, so the definitions count the pairs with `x < y` as numbers.
- **The empty poset** has no FindStat row. Each statistic answers it with the value its reading gives, and its record states that as a convention.
- **The names the lane was least sure of.** `CutCount` (decided, §8: the rows count Dedekind–MacNeille cuts, not bipartitions as a graph's cut is, and the record says so); `JumpNumber` (a minimum over linear extensions, named as the field names it); `MostBalancedPairExtensionCount` (the most balanced pair's `min(e(x<y), e(y<x))`, not a ratio); `OrderPreservingSurjectionToChainCount` (onto a chain of every size, summed).

## Measured versus assumed

Measured: crawl coverage per size and class counts; the one-spelling-per-class result; 14 statistics against their rows; `St000104` closed form; class and lattice counts n ≤ 9 and ≤ 8; canonical-form work counts; ideal and linear-extension statistics; labeled and naturally labeled counts to n = 6; the silent-skip paths and the snapshot's coverage (read from the code and data); the bucket counts.

Probed: the value's type with empty inner lists, and three definitions compiled and interpreted on six small posets (§1).

Read from the code, not run: the object-wise crosscheck and its floors; the snapshot's sampling rule and that no workflow reads the crawl; that `tables` is an expression and nothing loads on demand; the statistics core; the hierarchy of `combinatorics` and `incidence`.

Assumed or unverified: compute-engine compilation and typing beyond the probe; the suggested head names; the snapshot's added size; how long the kernel takes at n = 8; how many places name `Chain`; Sort-free refinement in Epsil; FindStat's domain id and whether its finder canonicalizes input; the Mathlib names; Function Repository coverage beyond one search; counts past n = 9 (recalled); effort estimates; the layered layout.
