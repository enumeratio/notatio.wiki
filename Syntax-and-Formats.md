# Design: syntax & formats

Status: **partly built**: the input syntax, expressions, forms and the registry are built; the pragma affordances in the REPL are direction.

How an expression is written and read, across the notebook, the REPL, the command line and the
host. The text syntax is **Epsil**, compute-engine's own ([[Names]]); what an expression
means and evaluates to is compute-engine's and the libraries'. notatio is how one is written
and shown. Component attributes and cells take an **expression**, MathJSON written in Epsil,
never statements or effects; a cell may add one `:=` binding on top (below). In the reference
data the retypeable text form is keyed `epsil`, and `notatio` keys the component (vdom)
serialisation ([[Examples as Data|Examples-as-Data]]). Options are `Rule` (`Over -> R`);
`parseExpression` normalizes a `->` in a call's arguments to `Rule`, and `KeyValuePair` stays
the dictionary entry.

## Input syntax: Epsil is the default

The default input syntax is **Epsil** — compute-engine's own surface syntax:
`(` for calls, `^` / `/` for powers and fractions, capitalized heads (`Binomial`,
`Sqrt`, `Sin`), list literals `[…]`. It is also rendered back as **Epsil** (via
InputForm, see below), so what you type is what you get back.

- **LaTeX** goes in `$…$` islands inside an Epsil line (`Binomial(10,3) + $\frac{1}{2}$`),
  or behind the `:latex` pragma for a whole line. **Bare LaTeX is not accepted** — a
  line starting with `\` is an Epsil error. This is deliberate: Epsil is the default,
  and LaTeX is the escape hatch, not the other way round.
- **AsciiMath** and **MathML** read whole lines behind `:asciimath` / `:mathml` (`-i asciimath`,
  `-i mathml` on the command line) and import through the registry. They are notation, not
  a program. MathML is read into boxes (`parseMathML`) and from boxes to an expression
  (`makeExpression`), with TeX only for a box `makeExpression` declines. AsciiMath still reaches
  an expression through TeX (asciimath2tex) and compute-engine's LaTeX parser
  ([[AsciiMath onto boxes|Speculative-AsciiMath-Boxes]]).
- We lean on **Epsil**, not a fork — the goal is compute-engine's syntax as-is.
  Restricting an attribute or cell to one expression is a gate over it, not a new
  grammar.

Syntax is never auto-detected from the input shape. Everything is Epsil unless a pragma says otherwise —
one rule, no surprises when an Epsil list literal starts with `[`.

### Pragmas, and making selection coherent everywhere

A leading `:` is a **pragma namespace**. `:latex` / `:wolfram` / `:mathjson` / `:epsil`
select the syntax for one line; `:in <syntax>` sets the session default. That framing
should hold across environments:

- **REPL / TUI**: `:` is the pragma. Because it's a TUI we can do better than typing
  it — a **mode dropdown** (like the docs terminal's example picker) that sets the
  input syntax, with the active mode shown in the prompt.
- **LaTeX affordance**: a leading `\` could mean "this line is LaTeX" (Lean-style),
  since `\` unambiguously starts a LaTeX command — a shorthand for `:latex`,
  complementing `$…$` islands.
- **Command line**: flags (`-i wolfram`); unambiguous prefixes resolve (`-i w`).
- **Host**: a `syntax` field on `/eval`; the same resolver.

Names are **spelled out** (`:wolfram`, not `:wl`). Short aliases and unique prefixes
still resolve for convenience but are not the documented form. One shared resolver
(`resolveForm` / `resolveSyntax`) backs the CLI flags, the REPL pragmas, and the host,
so behaviour is identical everywhere. 

## Expressions: one per attribute or cell

A component attribute or a cell takes **an expression** — Epsil restricted to
**a single expression with no statements or effects**: no assignment (`:=` / `=`),
no declarations (`type` / `protocol`), no control flow (`if` / `match` / `while`),
no pragmas (`#…`), no `;` sequences. It is the language of the web-component
attributes (a `<graphics-box>` plot, `<notatio-manipulate>` slots) and the default
display form. `parseExpression` / `serializeExpression` (in `@notatio/formats`,
also on the `/expression` subpath for the browser elements) wrap `parseEpsil` /
`serializeEpsil` and add the single-expression gate — a parse error or a forbidden
head is a diagnostic, never a throw. Output always round-trips as itself (a result
prints as Epsil and re-reads as the same value).

`$…$` LaTeX islands are allowed — Epsil's own feature (parsed through the engine's
LaTeX parser, threaded in as a `parseLatex` hook); without an engine the islands are
inert. A product of two symbols needs an explicit `*` in the Epsil text
(`A * Sin(x)`) — juxtaposition (`A Sin(x)`) is only legal inside an island.

A notebook or worksheet **cell** is that same expression plus one binding. Its `seed`
is read by `parseExpression` with `allow: ["Assign"]`, so `s := 2` is accepted there
and nowhere else — a cell is where a reader names something, and that is the only
statement it needs. Everything a cell binds is evaluated by compute-engine.

### Where the word stops

What an expression _means_ (the heads, their definitions, evaluation) is compute-engine's and
the libraries', and its language is _full_ Epsil, statements included, because a definition
needs `:=`, `type`, control flow. How a person _writes and sees_ one is notatio's: InputForm
printing it back, the `*Form` heads, the components. Rule of thumb for prose: "a head",
"defined as" is compute-engine or a library; "written as", "typed", "prints as" is notatio.

### Slots — named wildcards

Parameterized attributes use compute-engine's **own** pattern notation: a named
wildcard `_name` is a slot, filled from the control/parameter `name` (via CE's
`.subs`), then re-serialized. A `${…}` template would collide with Epsil's `$` islands and `{}` set literals. The `_` prefix _is_ the "this attribute is
a template" marker, so it is uniform across a plot's `value` (`Sin(_a * x)`) and any
other attribute (`n="_n * 20"`); `<notatio-manipulate>` treats a descendant
attribute as a template iff it parses as an expression and carries a matching
wildcard. In a plot, the wildcards are the bound parameters and the remaining bare
symbol is the plot axis.

## Forms: what each one promises

A *form* is a way of writing an expression; each one makes a different promise about reading
it back. Wolfram's names, with our meaning pinned down:

| Form | What it is | Reads back? | Where |
| --- | --- | --- | --- |
| **FullForm** | Every head in prefix: MathJSON, or Epsil with no operators (`Add(Power(x, 2), 1)`) | exactly | `:fullform`, the `mathjson` form, oracle traffic |
| **InputForm** | **Epsil**, one expression, in printable ASCII (a string's contents aside): infix operators where Epsil has them (`x^2 + 1`, `a <= b`, `n!`), calls as `Name(args)`, lists as `[…]`, one canonical spelling | exactly: printer and reader round-trip, tested | the default text everywhere; text/plain on copy; the `epsil` column of the reference data |
| **StandardForm** | The default display: `makeBoxes` notation, typeset (KaTeX on the web, character cells in the CLI). Unambiguous: a head without notation stays `Head(args)` | yes: copy carries InputForm and a LaTeX compute-engine (and MathLive) reads back | reference cells, notebooks, `<Head>` tags in prose |
| **TraditionalForm** | Textbook notation (`₂F₁(a, b; c; z)`, implied products, conventional names). May be ambiguous | best effort, through its TeX | asked for explicitly; **TeXForm** is its TeX |
| **OutputForm** | StandardForm as one line of Unicode text (`x² ≤ π`), boxes' `toText` | no | terminals, outlines, titles, logs, search |
| **DisplayForm** | Boxes shown as themselves | n/a | a result that is already boxes |

**Epsil is our InputForm.** It already has what Wolfram's InputForm has over FullForm: infix,
prefix and postfix operators and one linear, retypeable spelling. It is not AsciiMath: every
head must be spellable exactly, and AsciiMath has no spelling for most of them. A `$…$`
island is LaTeX inside Epsil, written by hand; the printer never emits one.

**AsciiMath is a format, not a form**: the ASCII text of StandardForm's *notation*
(`x^2 <= pi`, `sqrt(x)`, `x in RR`, `sum_(n = 1)^oo n^(-2)`), boxes' `toAscii`. It exports what
it can spell and imports through asciimath2tex; which expressions survive the trip is pinned
in `packages/formats/tests/asciimath.golden.json` (a binomial doesn't: AsciiMath has none).

**MathML** is the same notation as markup: out through `makeBoxes` → `toMathML`, in through
`parseMathML` → boxes → an expression.

## Output forms & the registry

Every output form is a registered **format** (`:formats` lists them, with MIME type
and import/export capability). Forms: `inputform`, `tex`, `mathjson`, `wolfram`,
`outputform`, `fullform`, `epsil`, `asciimath`, `mathml`, `numpy`, `glsl`, `js`, `svg`. The code forms are real
compute-engine compilation targets. `:mime <type>` is Wolfram's `MIMETypeToFormatList`.

The `InputForm` and `Epsil` registry formats share the `serializeEpsil` serializer;
they differ on import — `InputForm` enforces the single-expression restriction,
`Epsil` accepts full Epsil. `TeX`, `MathML` and `AsciiMath` read and write; the code forms
only write.

## Shell escaping (command line)

The default being Epsil means most command-line input needs **no backslashes**:
`notatio "Binomial(10, 3)"`, `notatio -f numpy "Sqrt(x^2 + 1)"`. For LaTeX, use
`-i latex` or a `$…$` island, and either single-quote the expression or pipe a
**quoted heredoc** (`<<'EOF'`), which is literal so the backslashes reach `notatio`
intact. Documented in `/docs/cli/command-line`.

## Open

- Moving off `$…$` LaTeX islands over time.
