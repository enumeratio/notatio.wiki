# Restrictions: subsets in the order they came with

> **Speculative design.** Open, not settled — thinking and proposals, not shipped behavior. See [[Roadmap]] for what's in flight.

Status: **proposal.** Follows [[Speculative Options Restrictions and Orders]] §4, which defined a
restriction as "a subset of a collection with the order it induces", and asks what that commits
us to now that the permutation families are Epsil definitions.

## 1. What we have

A **restriction** keeps its carrier: a derangement is still a `Permutation`, so every
permutation statistic and map applies, and nothing is re-declared. `@enumeratio/structures`
has the mechanism: `Restricted(base, predicate)` over a lazy `Filter`, and a table of named
restrictions (`RESTRICTIONS`: `Derangements`, `CyclicPermutations`, `DistinctPartitions`, the
composition restrictions…), each with its predicate as data. A named restriction whose
collection has a fast kernel says so (`implementedBy`), and a test checks the two agree **as
sets**.

As sets, not as sequences. Auditing every family over `Permutation` against
`SymmetricGroup`'s lex order (n = 4, 5, 6):

| order        | families |
| ------------ | -------- |
| induced (lex) | `EvenPermutations`, `KInversionPermutations`, `BaxterPermutations`, `BooleanPermutations`, `NonCrossingPermutations`, `SeparablePermutations`, `SimplePermutations`, `SmoothPermutations`, `VexillaryPermutations` |
| its own      | `Derangements`, `Involutions`, `CyclicPermutations`, `AlternatingPermutations`, `ConnectedPermutations`, `KCyclePermutations`, `KDescentPermutations`, the six `PermutationsAvoiding…`, `GrassmannianPermutations`, `CograssmannianPermutations` |

The split is mechanical: a family that filters `SymmetricGroup` inherits lex order; a family
with a constructive unrank enumerates in its construction's order. `Derangements(4)` lists
4321, 2341, 3421, 3412, … because its unrank peels off the largest label; `Involutions(4)`
lists 1234, 2134, 3214, 1324, … for the same reason. Those orders were never chosen. They fall
out of the algorithm, and nothing records them.

So today "restriction" means two different things depending on which kernel answers, and
`At(Derangements(4), 2)` is not the second derangement of `SymmetricGroup(4)`.

## 2. Proposal

**A restriction head means the induced order.** `Derangements(n)` is
`Restricted(SymmetricGroup(n), FixedPoints(_x) = 0)` in fact, not just in membership: the k-th
derangement is the k-th permutation of n in lex order that has no fixed point. Rank in the
restriction is then monotone in rank in the base, and "restriction" is one concept.

**One mechanism for a fast restriction: count completions.** Lex unrank and rank of any
restriction of `SymmetricGroup` work the same way. Choose the entries left to right; at each
position, try the values still free in increasing order, and count how many members of the
restriction start with the prefix so far. The restriction supplies one thing: that
**completion count**, as an Epsil expression of the prefix. The generic part (choose, count,
subtract) is shared. Completion counts for the three families above:

- **Derangements.** With j entries placed, n − j positions and values left, and m of the free
  positions whose own label is still free: Σₖ (−1)ᵏ C(m, k) (n − j − k)!.
- **Involutions.** A position is forced when an earlier entry pointed at it. Otherwise it is
  fixed (T(f − 1) completions) or paired with a free label above it (T(f − 2) each), where f is
  the number of free labels.
- **Cyclic permutations.** The entries so far form disjoint paths. With c of them (counting each
  unassigned label as a path of one), the completions to a single n-cycle number (c − 1)!, and
  0 once a prefix closes a cycle early.

Each is a fold over the prefix with a scalar or small-list state, which compiles on 0.142. A
restriction without a completion count falls back to filtering the base, with
`cost: enumerative` declared, which is what the lex-ordered families above already do.

**Construction orders become siblings only when they earn it.** If a construction order is
useful in its own right (a Gray code, a generation order an algorithm needs), it becomes a
sibling collection with its own name and its order documented, the way `PermutationsAsCycles`
is. Otherwise it goes. None of the current "own" orders looks like a keeper, but each gets a
look before it's dropped.

**Parameterised restrictions are restrictions too.** `KCyclePermutations(n, k)` is
`SymmetricGroup(n)` restricted by `CycleCount = k`; `KDescentPermutations` and
`KInversionPermutations` likewise. They take the same mechanism, with the parameter free in the
predicate and the completion count. A named head stays where a catalogue (FindStat, OEIS,
Wolfram, Sage) has the name; it is an alias of the `Restricted` form, not a separate family.

## 3. What it costs

- **Positions change.** Anything that pinned `At(Derangements(n), k)` and the like: reference
  examples, Plausible goldens, any page that lists elements. Counts, membership and statistics
  don't change.
- **New unrank/rank definitions** for the "own"-ordered families: three are sketched above; the
  pattern classes and `Alternating`/`Connected` need completion counts worked out, or fall back
  to filtering.
- **Speed.** A completion-count unrank is O(n²)–O(n³) per element, against the O(n) to O(n²)
  of today's constructive ones. That's fine at the sizes anything enumerates, and it's
  measurable with BL-47's method before switching.
- **The same question outside permutations.** The partition and composition restrictions
  (`DistinctPartitions`, `OddCompositions`, …) need the same audit; the rule is the same.

## 4. Open questions

1. Agree that a restriction head means the induced order, and that construction orders are
   either named siblings or dropped?
2. The completion-count interface: a field on the `Restriction` record (an Epsil expression over
   the prefix and the free set), or a protocol in [[Structures]] that any base collection with
   a lex order can offer?
3. Restrictions of bases other than `SymmetricGroup`: what "the prefix" means for partitions
   (parts in order) and set partitions (restricted growth strings), and whether a base must say
   how it is built left to right to support fast restrictions.
4. Pattern classes: completion counts for `PermutationsAvoiding…` are a research question for
   most patterns. Filter with an enumerative cost until one is known?
5. Do the induced-order heads move from the permutation families into the `Restricted` table
   (one declaration, two implementations: filter as specification, completion count as the
   fast path), mirroring how maps and statistics have their definition and compiled form?
