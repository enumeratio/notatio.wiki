# Packages installed, enabled per scope

> **Speculative design.** Open, not settled — thinking and proposals, not shipped behavior. See [[Roadmap]] for what's in flight.

Status: **speculative** (2026-10-01). A kernel should know about every package it can reach,
its heads, notations and metadata, without all of them being in force everywhere. A scope
(a notebook, a cell, a page) _enables_ the packages it wants; their names resolve by short
name and their notations parse and print there, and nowhere else. Number systems become
packages that are switched on and off, and notational conflicts surface when two are switched
on together, not when both are installed.

## 1. Installed and enabled

[[Kernels and Front Ends|Speculative-Kernels-and-Front-Ends]] §2 already gives the host a
catalogue of what's _available_, _installed_ and _enabled by default_. This page is about the
last of those, made per scope:

- **Installed**: the kernel holds the package's manifest slice, its notation entry point
  (rules, dictionary entries, macros: Kernels §6) and its metadata. It can say what the package
  offers, and what enabling it would change. Its definitions load lazily, as now
  ([[Lazy Engine|Speculative-Lazy-Engine]] §2).
- **Enabled in a scope**: its heads resolve by short name, its input notation parses, its
  output notation prints. This is a context on the search path ([[Namespaces]] §4), with
  notation riding along with the names.
- **Installed, not enabled**: its heads are reachable qualified, and its notation is inert:
  `i_1` is just a subscripted symbol. A short name only it declares is an error that says which
  package would enable it, as an unbound registry name already is (Lazy Engine §3).

## 2. Why: notation is local

The conflicts are real and scoped:
- the hypercomplex unit families (`i_k`, `j_k`, `ε_k`, `e_k`) against compute-engine's `i` and `e`;
- a Gaussian `i` against a quaternion `i` ([[Algebras, Units and Places|Speculative-Algebras-Units-and-Places]] §5: names bound per context);
- shorthands like `F_n` or `μ(n)` that mean different things in different packages (Kernels §6, dressed shorthands).

Each is fine inside one scope and wrong across all of them. Enabling per scope lets a document
say which reading it means, and lets the ambiguity checks (Kernels §6: static triggers, round
trip, interference) run over the _enabled_ set, at enable time, rather than over everything
installed, at startup.

## 3. What compute-engine allows

compute-engine's scopes are evaluation scopes, and its LaTeX dictionary is fixed when an engine
is built ([[Upstreaming]] §3.7). Scoped enabling therefore needs one of:

1. **A kernel per enabled set**: a custom kernel (Kernels §3) for each distinct set. Correct,
   but costs an engine per combination.
2. **Parse with everything, then filter by scope.** Every installed package's entries are in
   the dictionary (as Kernels §6 already requires), each tagged with its package. A parse result
   from a package the scope hasn't enabled is lowered back to plain symbols (`Unit(Clifford, 1)`
   back to `e_1`). Output is easier: `makeBoxes` rules consult the scope.
3. **Upstream**: dictionaries per scope. The cleanest, and the ask to pair with notation per
   library (Upstreaming §3.7).

(2) is buildable on our side today, with (3) as the ask.

**Definitions.** A package that only adds rows, heads or read-only data (Kernels §3) can be
enabled per scope in a shared engine: enabling changes resolution and notation, not
definitions. One that overrides or specialises needs a custom kernel when enabled, as now.

## 4. First case: hypercomplex units

Today the units are subscripted symbols the hypercomplex package declares
(`hypercomplex/src/units.ts`: `i_k`, `j_k`, `ε_k`, `e_k`). They're global once declared, which is
the conflict. The path:

1. **Units as values**: `Unit(family, k)`, an explicit head
   ([[Algebras, Units and Places|Speculative-Algebras-Units-and-Places]] §1–5). Examples spell
   units this way, and nothing global is claimed.
2. **The shorthand as the package's notation**: with hypercomplex enabled in a scope, `i_1`
   parses to `Unit(Multicomplex, 1)` and prints back. Disabled, it's a plain symbol.
3. **A second number system** with clashing letters (Gaussian integers' `i`), to prove the
   switch both ways.

## 5. Units, and the dimensions under them

Units are the clearest case of something packages should install rather than the engine
holding globally. compute-engine ships a physical unit table today: `5\,\mathrm{m}` parses to
`Quantity(5, m)`, `3\,\mathrm{km} + 2\,\mathrm{m}` evaluates to `3.002 km`, and `2\,\mathrm{N}` is
newtons, everywhere. (A bare `m` or `N` stays a free symbol; it's the notation and the table
inside `Quantity` that are global.) Which units exist, which notation reads as one, and what
they convert to all depend on context.

**Dimensions first.** Under every kind of unit is a _dimension_: what a quantity is graded by.
- **Physical dimensions** form a free abelian group: exponent vectors over the base dimensions
  (length, mass, time, …), with rational exponents where a field needs them (noise in V/√Hz).
  Dimensional analysis is arithmetic in that group.
- **Algebraic dimensions** are the grading of an algebra's basis. For the hypercomplex
  families it's the group (ℤ/2)ⁿ of [[Algebras, Units and Places|Speculative-Algebras-Units-and-Places]] §4,
  where a basis element `u_S` has degree S.

Both are an algebra graded by an abelian group. The physical case is untwisted (units commute
and multiply freely), and the hypercomplex case is twisted by a cocycle (squares, anticommuting
pairs). So one notion of dimension ties the two together, and the unit infrastructure is the
same layer for both, with the algebraic one sitting slightly above the physical.

**A unit is a choice of scale, not a metric.** Each graded piece of a physical quantity is
one-dimensional, and a unit picks a basis vector for it: the metre is a choice of basis for
length. Derived units follow by multiplication (N = kg·m·s⁻²), and conversion is rescaling
between two bases. For the hypercomplex families the basis is canonical up to sign, so there's
no scale to choose; a "unit" there is just the basis element.

**Affine and logarithmic units are charts, not scales.**
- **Affine** (Celsius, Fahrenheit): absolute temperature is a point in a one-dimensional
  affine space, and a unit is a chart, a scale plus an origin. Differences are linear and
  carry the kelvin's dimension; `20 °C + 30 °C` is ill-typed, while `20 °C + 30 K` is a point.
- **Logarithmic** (decibel, neper, pH): a chart through a log, relative to a reference value.

So "unit" in general is a chart on a graded piece. A linear unit is the common special case
whose chart is only a scale.

**What a package does with units.** A package can:
- introduce dimensions (base or derived);
- introduce units, each defined from others (an exact factor, or an affine or log chart);
- depend on units another package introduced;
- introduce notation for them (`m`, `\mathrm{N}`, `°C`), and say whether it's enabled by default.

All of these join the kernel's overall set of units as installed. Notation is enabled per
scope, like any other package notation (§1, §3).

**Contradictory notation** is ordinary and only matters when enabled together:
- `N` is the newton, Wolfram's `N` and the natural numbers;
- `G` is the gauss and the gravitational constant;
- `a` is the year (annum) and the are;
- `C` is the coulomb, while `°C` is a different unit again.

The ambiguity checks (Kernels §6) run over the enabled set, as for every notation.

**Unit systems: a default per dimension family, and a set of them.** Wolfram's `$UnitSystem`
(Metric or Imperial) is close to this, but it's one global default. Ours could be a _set_ of
enabled systems, allowed together when they govern disjoint base dimensions. For example: SI
for physical dimensions, bits and bytes for information, a currency for money, pixels for a
rendering environment.

A system for the physical dimensions should be any system, not just Metric or Imperial:
- SI;
- CGS-Gaussian, which has a different dimension group (charge is derived, so Maxwell's
  equations are written differently);
- natural or Planck units, which set c = ħ = 1, a _quotient_ of the dimension group that
  collapses length, time and mass to one dimension.

So a system is a choice of basis per base dimension, possibly composed with a quotient of the
dimensions. That's why it's context in the strong sense: it changes what an expression means,
not only its numbers. A simple default (SI for the physical family) keeps the common case
simple.

**First slice.**
1. Wrap compute-engine's unit table as an installed package, enabled by default where
   physical quantities are wanted. A scope that hasn't enabled it lowers a `Quantity` parse
   back to a product (`2\,\mathrm{N}` to `2 · N`), as §3's filter does.
2. Put dimensions under it as data, so the hypercomplex `Unit` families (§4) can declare their
   grading in the same terms.

## Open

- **Currency and other dated conversions.** An exchange rate isn't a constant; a conversion
  can depend on a date or a source, so a unit definition may need a parameter.
- **Angle.** Whether the radian is a dimension is a long-running argument; the design should
  allow either choice per system.
- **Granularity.** A whole package, or named notation sets within one (a package with a terse
  and a verbose notation)?
- **How a document says it.** `Needs("hypercomplex")`, Wolfram-style, beside the registry's
  `Needs("registry/Name@1.2")`; and a cell-level form.
- **Defaults.** Which packages a host enables everywhere (most of arithmetic, surely), and how a
  scope disables one of those.
- **Printing across scopes.** An expression made in one scope and shown in another prints with
  the viewer's notation, or carries its own?
- **Interaction with [[Foreign Names|Speculative-Foreign-Names]].** Enabling a package widens the
  set of our globals a foreign variable could be captured by; the inbound rename pass reads the
  scope's enabled set, not just compute-engine's definitions.
