# Naming knots

Status: **partly built**: a knot is a value (`TorusKnot`, `TwistKnot`, `PretzelKnot`, `FigureEightKnot`) the invariant heads and `KnotCurve` take; `KnotData` is deliberately not built (see Open).

## The rule

The head names the invariant; the argument names the knot. An invariant head never names its argument's presentation (a `TorusKnotJones` head would want a twin for every family), and a head ending in `Curve` evaluates to a list of points (`ParametricCurve`, `LorenzCurve`, `KnotCurve`).

## The value

A knot is a value in its own right, separate from any braid presenting it
(`packages/symbols/groups/braid/src/knot.ts`):

```ts
type ClosedForm =
  | { kind: "torus"; torus: { p: number; q: number } }
  | { kind: "twist"; twist: { n: number } }
  | { kind: "pretzel"; pretzel: { p: number; q: number; r: number } };

interface Knot {
  braid?: Braid; // the closure it is, when a word exists
  closed?: ClosedForm; // the closed form it was named by, when it was named by one
}
```

Both fields are optional and at least one is present, because the two carry different
reach. `torusBraid` stops at 32 strands and needs $p \ge 2$; the closed forms have their
own bounds ($p, q \le 20$ for Jones) and none at all for the genus. So `SeifertGenus`
answers for $T(41, 2)$ where no braid word exists, and `JonesPolynomial` declines there
rather than answering something else. `closed` is a tagged union rather than a field per
family, so `TwistKnot(n)` and `PretzelKnot(p, q, r)` need no optional field apiece.

`knotOf` resolves whatever names the knot — `TorusKnot(p, q)`, `TwistKnot(n)`,
`PretzelKnot(p, q, r)`, `FigureEightKnot()`, a `Braid`, or a modular $LR$ word — and each
invariant picks its route from what the knot turned out to carry. A twist or pretzel knot
carries a braid only in the couple of cases this package already had one for (the
figure-eight and the trefoil, both twist knots); the general families are closed form only,
same as $T(p, q)$ past its own braid bound.

The closed forms are the independent check on the braid
machinery — no braid, no bracket, no diagrams in them — and the tests assert that both
routes through one head agree.

## Open

**`KnotData`, deliberately not built.** Wolfram has no `JonesPolynomial`; it has `KnotData["Trefoil", "JonesPolynomial"]`, a lookup keyed by knot name over the Rolfsen and Hoste–Thistlethwaite tables. That is a different facility from computing an invariant of a knot you constructed: `KnotData` answers "what is known about the knot called $6_2$" from a table, `JonesPolynomial(knot)` answers "what is $V$ of the knot I just built" by computing. A table would want named knots (`Trefoil`, `FigureEight`, $8_{19}$), the standard properties (crossing number, genus, braid word, signature, unknotting number, symmetry type), and a way from a name to a `Knot` this package can compute with, which is what lets the table cross-check the computation as `TorusKnot` does for torus knots. It is not built because it is data, not design: its value is in the table being right, and the table is large.

**Links are not knots.** `KauffmanBracket` is defined for links and `JonesPolynomial` is not, which `Knot` does not express: the bracket takes a knot and works anyway when the closure has several components. A `Link` alongside `Knot` is the eventual answer; until then the distinction lives in which head declines.

`LorenzCurve` keeps its name because its argument is a step count, not a knot: it is a trajectory of an ODE that happens to draw knots.
