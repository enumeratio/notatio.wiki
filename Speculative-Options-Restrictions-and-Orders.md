# Carriers, collections, orders, restrictions and options

> **Speculative design.** Open, not settled — thinking and proposals, not shipped behavior. See [[Roadmap]] for what's in flight.

Status: **exploration.** The vocabulary and the questions to settle before more carriers land,
worked through on the permutation family. Builds on [[Statistics and Maps|Statistics-and-Maps]]
(carriers, conversions, transport) and [[Speculative Combinatorics Layering and Plausible]]
(one package, areas, the carrier rule).

## 1. Terms

Three things have all been called "carrier". From here on:

| term                                  | example                                         | what it is                                                                                                                                                   |
| ------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **carrier set**                       | `Permutations`                                  | the domain of objects, as a type space. No order.                                                                                                            |
| **carrier**                           | `Permutation` (constructor), `permutation` (type) | the constructor/type pair a value is built with and a statistic dispatches on.                                                                          |
| **collection**                        | `SymmetricGroup(n)`, `PermutationsAsCycles(n)`  | a carrier set (or a subset of one) **plus a total order**: something that enumerates.                                                                        |
| **representation**                    | cycle notation of one value, frequency form     | another way to print and parse the same value. No collection or order of its own.                                                                            |
| **restriction**                       | `Derangements(n)`                               | a subset of a collection with the order it induces.                                                                                                          |
| **grade**, **filtration**             | size n; permutations of size ≤ n               | how a collection's elements are grouped (§3).                                                                                                                 |

A form is a carrier when it is a family counted and ordered in its own right (growth strings,
surjections, a binary tree's parent array); a representation when it only prints and parses the
same value.

## 2. Orders

- **An enumeration is an order of type ω.** Listing a finite set deterministically is exactly
  a bijection with 1..N, i.e. a total order. For an infinite set a total order isn't enough:
  every element needs finitely many predecessors. The rationals under `<` are totally ordered
  and can't be listed that way.
- **Implied or chosen.** Some orders come with the object: Lehmer codes are factoradic digits,
  so their order is numeric, and they are order-isomorphic to a (future) `FactoradicIntegers`
  by definition. Others are our choice: `Permutations` in lex order is a convention; other
  systems order differently. Each collection's record should say which kind its order is, and
  where two collections line up only because of our choices (Lehmer codes and permutations),
  nothing may rely on it.
- **Siblings are about orders.** A main reason for sibling collections is a second *useful*
  order over the same carrier, or over a sibling carrier: `BinaryTrees` (root split) and
  `DyckPaths` (lex), `SymmetricGroup` and `PermutationsAsCycles` (by cycle type). An order
  isomorphism between two collections is a claim, stated where it holds and tested
  (`orderIsomorphism` on a map), not a goal.

## 3. Grading and filtration

- A **grading** (by size, by number of blocks…) is compatible with the order when each grade
  is an interval of it. The order is then the grades in sequence, then within each grade.
- A **filtration** F₀ ⊆ F₁ ⊆ … (everything of size ≤ n) is compatible when each Fₙ is an
  initial segment. That is what makes a multi-size collection (`Permutations(1..3)`) enumerate
  with one global rank; the earlier enumeratio's "composite element order = global rank across
  fibers" was this.
- Families by filtration: a family of collections indexed by parameters is organized by which
  parameter is the axis (grows) and which select (`SetPartitionsIntoKBlocks(n, k)`: n an axis,
  k a param). Open: what a two-parameter grading's order should be, and when k refines n.

## 4. Restrictions

Two different things restrict a collection:

1. **Restricting the structures:** a predicate within each grade. `Derangements(n)` is the
   permutations of n with no fixed point, in the order they have in `SymmetricGroup(n)`. The
   elements are still `Permutation`s; the collection is typed by the same carrier. Ranks
   change (it's a subset), relative order doesn't. This is [[Domains|Archive-Domains]] §4's
   "restrictions are not carriers".
2. **Restricting the labels:** the objects are built on a smaller or different label set (§5).
   Set partitions of {1,2,3} and set partitions of {a,b,c}.

The proposal for type 1, with an audit of which families keep the induced order today, is
[[Restrictions|Restrictions]].

Questions for the permutation family:

- `Derangements`, `Involutions`, `AlternatingPermutations`, the pattern classes
  (`Avoiding(Permutations, [1,3,2])`), `EvenPermutations`: all restrictions of type 1. Does
  each want a head, or is `Restrict(SymmetricGroup(n), predicate)` (with named predicates) the
  form, and the heads aliases?
- `Arrangements(n, k)` (k-permutations): not a restriction. A different carrier set
  (injections k → n), or a permutation of a k-subset?
- `LehmerCodes`, `SubexcedantSeqs`: a sibling carrier with an implied order (§2).
- `PermutationsAsCycles`: a sibling carrier, `CycleDecomposition`, with a chosen order.
- Cycle types: a quotient, not a restriction (§6).

## 5. Species

A combinatorial species F sends a finite label set U to the structures on U, F[U], with a
relabelling of U transported to the structures. Our collections are species evaluated at
U = {1..n}:

| collection            | species                                    |
| --------------------- | ------------------------------------------ |
| `Permutations`        | S = E ∘ C, sets of cycles (the same count as L, linear orders, but not the same species) |
| `SetPartitions`       | E ∘ E₊                                     |
| `SetCompositions`     | L ∘ E₊                                     |
| `BinaryTrees` (unlabelled) | B = 1 + X · B²                         |
| `IntegerPartitions`   | the unlabelled (isomorphism types) of E ∘ E₊ |

- **Generic over the labels.** Species are what "a collection generic over its carrier set"
  means: `SetPartitions` over {a, b, c}, or with elements drawn from an alphabet of glyphs or
  a colour palette. Unlabelled collections are orbits under relabelling (integer partitions
  are the unlabelled set partitions).
- **Where order comes in.** Species carry no order. **L-species** (Bergeron–Labelle–Leroux:
  species over finite *linearly ordered* label sets) do: the order on the labels, plus a
  canonical construction, induces the order on the structures. That is how increasing trees
  and our canonical forms work, and is the formal link between species and §2.
- **Epsil.** Ideally species are values in Epsil: `Species` operations (+, ·, ∘, derivative,
  pointing), evaluation at a label set, generating functions and cycle indices, and each
  collection's record naming its species. The earlier enumeratio had about sixty readings and
  the cycle-index/plethysm machinery ([[Legacy Port|Archive-Legacy-Port]] §3). On the [[Roadmap]].

## 6. Quotients, sections and "equal up to"

`SetPartitions` is not a restriction of `SetCompositions`. As species, set compositions are
L ∘ E₊ and set partitions are E ∘ E₊; forgetting the block order is a surjection, so a set
partition is an equivalence class of k! set compositions. Only a **canonical form** (blocks in
order of their least elements, say) picks one representative per class: a section of the
quotient. With that choice, set partitions are the restriction "set compositions whose blocks
are in canonical order".

The same canonical-form idea gives "equal up to": `Equal(canon(a), canon(b))`. Wolfram tests
up-to and within-tolerance with a `SameTest` option (`VerificationTest`, `Union`,
`DeleteDuplicates`, `Gather`) taking a binary predicate, and leans on canonical forms
(`CanonicalGraph`, `GroupOrbits`) for isomorphism. (Wolfram's `Equivalent` is logical ⇔.)
Normalizing compute-engine's `IsSame`/`Same`/`Equal` against that is on the [[Roadmap]].

## 7. Options

The test case is cycle notation. Wolfram's `Cycles` drops fixed points, so a value doesn't know
its size and can't convert back to a permutation; our `CycleDecomposition` keeps them. Is
"drop fixed points" an option on one head, or two carriers?

- An option that **changes what a value is** (its size, what it converts to, which statistics
  answer) is a different carrier: two constructors, conversions between them where they exist.
  `Cycles` and `CycleDecomposition` are that case; `CycleDecomposition → Cycles` forgets, and
  the way back needs n (as Wolfram's `PermutationList(c, n)` takes it).
- An option that **changes only how a value is shown or built** is an option: an attribute
  (options as attributes, structural lowering in the components).
- An option that **changes the result type** has to be visible to overload resolution, which
  compute-engine does by argument types, not option values. Either the option becomes an
  argument type (a marker value), or the head with the option is a different head.
- **Option keys are never domain names** (the maintainer's ruling). A ring or domain is an
  option's value, not its key: `FactorInteger(n, Over -> GaussianIntegers)`, not Wolfram's
  `GaussianIntegers -> True`. A domain name as a key collides with the typed plural of the same
  name. The Wolfram transpiler still writes Wolfram's spelling, so the oracle rows line up.
  `Over` is also the live case of the previous point: the factors come back as Gaussian
  integers.
  **Built ([#420](https://github.com/enumeratio/enumeratio/pull/420)):** `Over -> R`, with `R` either `Integers` or `GaussianIntegers`,
  chooses the ring for `IsPrime`, `FactorInteger`, `Divisors`, `DivisorSigma`, `PrimeNu`,
  `PrimeOmega`, `MoebiusMu` and `IsSquareFree`. The result types needed no new overload,
  since those signatures were already loosely typed. Dispatch is a table of rings for now.
  The plan is to replace it with protocols (`UniqueFactorizationMonoid`, `EuclideanDomain`,
  `NormalizationMonoid`; see [[Structures]]), leaving the call sites alone. Our heads don't
  accept `GaussianIntegers -> True` as input.
- Sizes in types (`permutation<N>`, a length variable in the type) would let a carrier carry
  its size in the type rather than the value; it is proposed upstream (cortex-js #364) and
  undecided.

## Open questions

1. Restriction heads or a `Restrict` form with named predicates (§4)?
2. How each collection's record states its order, and whether the order is implied or chosen (§2).
3. The order of a two-parameter family, and when a parameter is a grading vs a selector (§3).
4. Species as Epsil values: how far, and whether they become the backbone of enumeration (§5).
5. The canonical-form / `SameTest` vocabulary for "equal up to" (§6).
6. The rule for options vs carriers vs heads, and how options reach overload resolution (§7).
