# The vdom: the component form of an expression

Status: **current**.

A vdom node is `{ tag, props, children }` and a MathJSON node is `[head, ...args]`. They are the same tree under a
renaming: the tag is the head, the children are the arguments, the props are the options. That tree is the
**component form** of an expression. Its written form is FullForm as JSX: framework-free, readable into MathJSON
without knowing the symbols it names. There are no Vue or React wrappers; the elements are the component form.

The interesting part is not the renaming but the **lowering**: where a component has an API of its own (a plot's
domain), some arguments become attributes; where a control declares a variable, the rest of the tree reads it as a
wildcard.

notatio's markup is general layout, so it is as useful for marking up a document with no mathematics in it as for
an expression ([[Names]], [[Roadmap]]).

## Two trees

- **Structural**: the expression verbatim. Every head is a tag, every argument a child, a run of atoms one text
  child holding their tokens, an option a prop. Nothing is lost and nothing is interpreted. `structuralOf` and
  `toVNode` in `packages/frontend/src/vdom.ts` write it for any framework's `h`.
- **Realized**: what draws, from `renderingOf` in `packages/frontend/src/symbols.ts`. A head with a component of
  its own has its arguments lowered into that component's attributes (a plot becomes a `graphics-box`, a slider a
  `slider-box`); a head without one is typeset by the outermost element through `<notatio-out>`; an expression
  that declares controls gets a scope.

```jsx
<Plot PlotRange="All">
  <Sin><Multiply>k x</Multiply></Sin>
  <Tuple>x 0 10</Tuple>
</Plot>
```

is `Plot(Sin(k x), (x, 0, 10), PlotRange -> All)`.

## Tags

- Every box primitive is its own tag, the box head in kebab case: `RowBox` is `row-box`, `Graphics3DBox` is
  `graphics-3d-box` (a digit and the letters attached to it are one token). `packages/frontend/src/box-tags.ts` is
  the one map; the markup is the box tree itself.
- The `notatio-` prefix stays for the notebook and the app shell (`notatio-notebook`, `notatio-cell`,
  `notatio-manipulate`, and the rest of the list in [[Notebooks]]).
- Any other head has a generic element, `notatio-<head>` kebab-cased (`Binomial` is `notatio-binomial`), defined
  when a page first uses it, unless a hand-written element owns the tag.
- A tag someone else defined is theirs: it is logged and left, and the stylesheet, keyed on the tag, keeps
  drawing. A host that wants other names registers the boxes in a scoped registry.

## Arguments, options, scopes

- **Children are the actual arguments; attributes are options.** An option is Wolfram's rule (`PlotRange -> All`,
  `Over -> R`), a prop in kebab case on an element (`plot-range`), a PascalCase slot in markup. The expression is
  never rewritten to hold options; `optionsOf` reads them off and `withOptions` writes them back, leftmost setting
  winning.
- **`value` holds the arguments as Epsil**, in place of children: `<notatio-binomial value="n, 2">` is
  `<notatio-binomial>n 2</notatio-binomial>`. For an atom (`Integer`, `Real`, `String`, `Symbol`) it is the
  literal. A head of fixed signature may also take its arguments by name, from the reference record's parameters.
- **Only the outermost generic element typesets.** The ones inside it are structure, `display: contents`; they
  exist so the tree is addressable, not so each draws.
- **A scope is realization, not structure.** `Row([Slider(k, (0, 5)), Dynamic(k^2)])` evaluates in a cell and draws
  as a live interface because `renderingOf` collects the variables the controls declare, rewrites every other read
  of `k` to the wildcard `_k` (Epsil's slot notation, as in compute-engine's patterns), and wraps the result in a
  `dynamic-module-box`. `Manipulate` is the same scope with a control strip. A dynamic module is for isolation: the
  page is already a scope, so a control and a readout find each other without one, but two examples on a page that
  each name their knob `n` need one apiece. Hand-written markup writes the realized form; an author writing an
  expression never sees it.
- **One lowering table, read from both sides.** `renderingOf` applies it to an expression; a hand-written element
  applies it to its own children (`structure.ts` in `packages/components/src`), so a `<notatio-plot>` that reaches
  the DOM with a `<notatio-sin>` inside it is lowered by the element. Adding a component's API is a change to
  one table in `frontend`.
- **Data lowers to one prop**: a histogram's list is one JSON attribute, since the chart takes it that way.

In the reference data, the key `epsil` holds an example's retypeable text form and `notatio` its component
serialisation, the vdom as markup (`markupOf`, pinned by a round-trip test).

## A symbol is a component

A symbol and its component are the same thing seen from two ends. `Histogram(data)` in a cell is the expression;
the element that draws it is the same symbol as a tag; the engine's evaluation of one returns the other. So the
naming rule runs both ways (head to tag, tag to head) and a head that draws is its component: `Plot(Sin(x), (x, 0, 10))`
evaluates to a picture, and a `Manipulate` written as an expression is a value a REPL can hold, a CLI print and a
page render.

Most heads are mathematics to typeset and need no component of their own. The ones that draw (plots, tables,
controls, notebook structures) are where the symbol is the interface: an author composes a UI out of the names the
engine knows. Pressure runs toward reuse: a component with no symbol is a question (which existing head is it?),
the same discipline [[Symbols]] applies to heads. A family head (`Chart`) chooses its member from its inputs (`chooseChartType` in `packages/frontend/src/chart.ts`), and the
specific heads (`Histogram`, `BarChart`) stay as the explicit spelling.

## The markup

The reader, `readMarkup` and `parseMarkup` in `packages/formats/src/markup.ts`, is engine-free and needs no symbol
knowledge; every rule is about the shape of the text.

| markup | MathJSON |
| --- | --- |
| `<Binomial>n 2</Binomial>` | an application; the tag is the head, verbatim |
| children and text tokens, in order | positional arguments; a text run is whitespace-separated atoms |
| `<NaN/>`, any childless element | a symbol; a call with no arguments is `<Apply>Random</Apply>` |
| `PlotRange="All"` | a named slot: a trailing `KeyValuePair`, or a named parameter's place when the caller supplies `paramsOf` (`<PolyLog s="2">z</PolyLog>` is `PolyLog(2, z)`) |
| `value="…"` (lowercase, reserved) | the element's arguments as Epsil |
| `<Stats.Mean>` | a namespaced head |

The parse is htm's (`parseMarkup`); the reader's only extra pass splits a text run into tokens, and it returns
non-canonical MathJSON plus errors, so resolution runs before canonicalisation. Rules that keep it symbol-free:

- A text run is one string per element child, split on whitespace: a number (`2`, `-1.5`, a spelling kept where JSON
  would lose it, `1e3`), a symbol (`n`), or a string (`"hello"`). `<`, `>`, `{`, `}`, `&`, `'` and backticks in a
  string are written `\uXXXX`.
- A childless element cannot be told from an empty one, so it is a symbol; the rare nullary call is `Apply`.
- An attribute other than `value` is a named slot, a trailing option pair; given `paramsOf` (a head's parameter
  names, from the manifest), the reader places a named parameter instead, and a gap before it or more children than
  parameters is an error. A slot's value is a token, or Epsil when it cannot be one (`PlotRange="(-1, 1)"`); a
  tree-valued option is written as the pair itself, as a child. Case is the author's; kebab case is the web
  components' concern, since HTML folds case.
- Epsil sits only in an attribute (`value`), never in a text run, where `<`, `>`, `{` and `}` would need escaping.

`markupOf` is its inverse and writes one canonical spelling; the round trip is exact over every reference example.
`<ToExpression value="…" />` reads Epsil as a whole expression. On the docs site, markup in a page is read at
build and shown as its value (`web/.vitepress/notatio-markup.ts`). Anything a page loads eagerly stays engine-free;
Epsil, evaluation and reduction load on first render.

Evaluation by name declares only what an expression names:

- **A registry resolves a name** (`createRegistryResolver` in `@enumeratio/manifest`) to a package or to an Epsil
  definition as data. `manifestRegistry` serves our packages, `definitionRegistry` a curator's definitions,
  `combineRegistries` composes them. A name nobody resolves stays symbolic and is reported.
- **`.` is the namespace separator**, which Epsil already parses as field access: a namespace is a constant symbol
  whose value is a record of functions, so `Stats.Mean(x)` is a lookup, never `Mean(Stats, x)`. A namespace is per
  curator (`ada.WeakCompositions`) or per package (`Statistics.Mean`); compute-engine's heads are the root. A
  search path brings chosen namespaces into the global one, and a conflict is an error when the path is set up,
  resolved per name.
- **Namespaces keep readings apart.** A namespace is a capitalised name that is neither a head nor a protocol; a
  bound variable shadows one; and protocols are ours, which a registry's symbols may implement but never declare,
  so `xs.Mean()` cannot collide across sources. Fields come before protocol functions, always.
- **Pins name content.** System names (ours, compute-engine's) are never pinned; everything else is qualified and
  pinned in the definition's `requires` by the SHA-256 of its signature, body and requires. A body is declared
  against its pins, so a dependency cannot change under it and two versions of a name live in one engine. A remote
  name used without a pin is refused.
- **Libraries are published packages of symbols**, found through a package host (npm, or GitHub tags, both over
  jsDelivr); a catalog is a registry of libraries. A library's `enumeratio` field in `package.json` names its
  namespace, the system range it was written against, and its mappings. Version ranges lock to one version per
  package, closed over the libraries it depends on, and a package whose system range does not admit the running
  system is refused.
- **Examples are the install check**: a definition whose examples do not evaluate to their `expected` is refused or
  flagged. `pack-library --since <previous>` computes the version bump the change needs; a library's CI runs it as
  `.github/actions/pack-library`.
- **Notation is data**: `reference/<Name>/notation.json`, compiled by `@enumeratio/boxes`, so a host loads a
  library's LaTeX and box templates before it builds an engine. It is not part of the pin.
- **Hosts read them through the kernel** (`createKernel` in `packages/symbols/evaluation/evaluation/src/kernel.ts`): each definition
  is fetched, checked and declared the first time a call names it, so a page's worker kernel and the build's
  prerender resolve alike.
- The generic elements read their children as the markup does, so the markup written in a page and the tree a
  program builds are the same thing.

## Where it lives

- `packages/formats/src/markup.ts`: the reader and printer; `optionsOf` and `withOptions` come from `@enumeratio/engine`, re-exported by `formats`.
- `packages/frontend/src/vdom.ts`, `symbols.ts`, `box-tags.ts`: the renaming, the lowering table, the tag map. No
  UI framework, no DOM at import; the CLI draws through it in Node.
- `packages/components/src/generic.ts`, `box-elements.ts`, `structure.ts`, `scope.ts`: the elements, the box tags,
  adoption of structural children, the page scope. Lit, MathLive and xterm are heavy and DOM-only, which is why
  `components` is separate from `frontend`.
- `packages/manifest/src/registry.ts` and `libraries/`: registries, pins, search path, catalog, locks, versioning.

## Open

- **Symbol-less components.** `notatio-worksheet` and the figure glyphs have no Wolfram name; `Notebook` is taken by
  our notebook. Either an existing head or a justified new one.
- **Hints for the family heads.** `Chart(data, "pie")` names the member; anything richer (an axis mapping, a bin
  count) has no spelling beyond attributes.
- **Other renderers.** The same tree could draw in a terminal or natively, with other components behind the same
  symbols ([[Rendering Environments|Rendering-Environments]]).
- The rest, a catalog viewer, notation as data for our own packages, aliasing in a search path, what a version
  number promises, and upstream asks, is in [[Vdom Markup|Speculative-Vdom-Markup]].
