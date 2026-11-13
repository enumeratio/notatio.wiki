# Which names are ours, and which are Wolfram's

Status: **current**. The rule in §2 is enforced by `packages/census`; the backlog §4 produces
is indexed from [[Roadmap]].

Companion to [[Namespaces]], which asks which of our names should be heads at all. This page
takes the heads we declare and asks a narrower question: **when a name is already Wolfram's,
what do we do about it.** The answer is usually nothing.

## 1. What we declare

Diff the binding table of a bare `ComputeEngine` against one with every `declare*` installed
and what we add is two kinds of entry: carrier _types_ (`permutation`, `dyck_path`) and heads.

The lowercase entries are minted types, not functions. compute-engine keeps types and symbols
in one table, and the three-name convention (`permutation` / `Permutation` / `Permutations`)
in `packages/symbols/combinatorics/combinatorics/src/statistics/types.ts` keeps them apart. They
are not namespace pressure. The heads divide as the packages do: carriers and their
constructors, the statistics, the collection families, and one package per subject area.

`packages/census` is where the whole-namespace questions live, because they are only answerable
against a complete engine and no package below it can depend on everything. Its
`namespace.test.ts` holds the crudest rule down: declaring a library may add heads and nothing
else. A library must not leak free symbols such as `x` into the session; boxing a probe
expression declares the free symbols in it.

## 2. A shared name is an overload, not a clash

Several of our heads are also Wolfram `System`` symbols. That is not a collision to rename away.

A statistic is scoped to its carrier ([[Namespaces]]), so `Area` on a
Dyck path and `Area[region]` are one name resolved by argument — which is what Wolfram does
too, and what the reference already renders as an overload set. Renaming to `DyckPathArea`
would buy nothing, cost the reader the one entry they look for, and contradict the whole
carrier-scoping design. `Order`, `Depth`, `Perimeter`, `Composition`, `Word` are the same
story.

So the rule is:

> A name Wolfram also uses is not a reason to rename. What is a reason is a name that
> misdescribes its own result.

A count of cycles is `CycleCount`, not `Cycles`: its siblings are spelled `TwoCycleCount`, and
Wolfram's `Cycles` holds the decomposition itself. The rule lives in
`packages/symbols/combinatorics/combinatorics/src/statistics/naming.ts`, so the next rename has
to argue against it.

Two conventions we do **not** take from Wolfram, because compute-engine's come first:

- predicates are `Is…` (`IsPrime`, `IsSelfConjugate`), not `…Q`. The transpiler maps between
  them; the declared name is compute-engine's.
- types are lowercase snake_case, as the engine spells `integer` and `indexed_collection`.

## 3. Where the collision is real: emitted Wolfram

The place a shared name actually hurts is the transpiler. `Area(DyckPath(…))` falling through
as `Area[DyckPath[…]]` does not fail — a kernel answers it, with the area of a region. A
wrong answer is worse than a missing one, and nothing downstream would notice.

So every head of ours that shares a Wolfram name is sorted into one of two lists in
`packages/wolfram/src/to-wolfram.ts`:

- **`HEADS`** — same function. It emits as itself, and `isWolframHead` then lets the oracle
  probe a kernel for it, which is the real prize: a head Wolfram can answer is a head we can
  be cross-checked on.
- **`FOREIGN`** — different function. It emits into ``enumeratio`Area[…]``, which is
  Wolfram's own answer to a name clash and inert in a kernel rather than misleading.

Falling through by name is the third option and it is always wrong.
`packages/census/tests/alignment.test.ts` is what says so — a head that collides and is in
neither list fails the build. That test needs Wolfram's symbol table without a kernel, which
is why `packages/wolfram/src/system-names.ts` commits all of them.

A head on the `HEADS` list makes a second claim: that the engine answers it. The map says
the transpiler may emit the head, and nothing in the map requires the engine to evaluate it;
`HarmonicNumber` was once mapped, emitted and never answered. `packages/census/scripts/audit-head-map.ts`
checks every mapped head two ways: that it is declared at all, and that a small sample
produces an answer of its declared return type. `packages/census/tests/head-map-audit.test.ts`
refuses a new mapped head that fails either.

The test must run against the complete engine, since most collisions are in collections,
domains and statistics. A carrier constructor that shares a name with a compute-engine head
(`ContinuedFraction`) is declared as an overload, disjoint by argument type, never over it.

## 4. Wolfram's examples as a backlog

`packages/census/scripts/collect-wolfram-frontier.ts` reads the documentation examples for
every Wolfram symbol our head map claims, and records two things in
`census/src/wolfram-frontier-data.ts`:

- **`CALL_FORMS`** — what Wolfram's version of a symbol we map is shown doing. This is where
  the call shapes nobody thinks to ask for show up: `Subsets[Range[20], All, {69381}]` is the
  n-th subset without materialising the rest, which is exactly the unranking our collections
  already do internally and do not expose.
- **`FRONTIER`** — every head those examples call that we cannot answer, ranked by how often
  Wolfram reaches for it. Heads we have under another spelling are excluded (`ArcTan` is our
  `Arctan`), so every line is real work rather than a naming difference. What tops it is
  `FullSimplify`, the `Function*` property family (`FunctionDomain`, `FunctionRange`, …) and
  the plotting heads.

The premise is that Wolfram's examples are a better feature backlog than our imagination:
they are what the people who built the function thought worth showing, and there are enough
of them to rank. [[Roadmap]] is where that lands as work to pick up, next to
the statistics and maps frontiers, which are the same discipline at a smaller scale.

The frontier ranks heads; it does not say what they should return. That lives with the
reference. For a head we document, each of its Wolfram page's examples we can state as an
input and a verified output is an example on its record, with `role: aspirational` where we do not
meet it yet, so the page badges it and the test notices the day we do. For a head we do not
have, the same examples wait in `packages/reference/src/backlog.json`, with the heads whose
pages reached for it (`neededBy`); `tests/backlog.test.ts` holds them to the aspirational
standard, and adding the head means moving its rows into the head's record.

## 5. Numeral systems

Numeral systems are named `…Numerals` (`FactorialNumerals`, `ZeckendorfNumerals`,
`BalancedNumerals(3)`, `AdicNumerals(b)`, `PositionalNumerals(b)`), and a system is a value in
the base slot of `IntegerDigits(n, system)`, not a head that does the extraction. The value
built in a system is the singular (`AdicNumeral(b, x)`). "Radix" survives only where it is
the standard name (`MixedRadixNumerals`). The heads are declared in
`packages/symbols/arithmetic/numerals`.
