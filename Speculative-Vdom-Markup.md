# The vdom as markup: one syntax, read back, evaluated lazily

> **Speculative design.** Open, not settled — thinking and proposals, not shipped behavior. See [[Roadmap]] for what's in flight.

Status: **speculative** (2026-09-29), awaiting sign-off. Supersedes
[[Speculative Vdom Canonical Form|Speculative-Vdom-Canonical-Form]], which it folds in (§3).

[[Vdom]] says an expression and its component form are one tree under a renaming. Today
that tree reaches authors through generated Vue and React wrappers (`@enumeratio/frontend/vue`,
`/react`, from `generate.ts`), which tie the syntax to two frameworks, drift from the
elements they wrap, and cost a codegen step in every build. This page replaces them with:

1. one markup syntax for the vdom, parsable as JSX and usable in MDX, owned by no framework;
2. a reader from that markup to MathJSON;
3. evaluation that declares only what the expression names, resolved by name through a
   registry, so no host has to install, or even know, the whole catalogue;
4. `.` as the namespace separator, in the markup and in Epsil alike.

## 1. The syntax

The rules [[Vdom]] already has, restated for JSX:

| markup | MathJSON |
| --- | --- |
| `<Binomial>…</Binomial>` | `["Binomial", …]`: the tag is the head |
| an element child | a positional argument |
| a text run | Epsil, read as an argument list: `<Binomial>n, 2</Binomial>` |
| `<Symbol>NaN</Symbol>`, `<Integer>2</Integer>`, `<Real>`, `<String>` | atoms: the text is the literal, not Epsil |
| `name="…"` | an option (`plot-range="(-1, 1)"` is `PlotRange -> (-1, 1)`), or a named argument of a fixed signature (`<Binomial n="5" k="2" />`); the value is Epsil |
| `name` alone | `True` |
| `name={…}` | a literal: number, boolean, string (Epsil), or an array (MathJSON) |
| `slot="name"` on a child | an option whose value is that child |
| `<Stats.Mean>` | a namespaced head (§4) |

So these are the same expression:

```jsx
<Plot plot-range="(-1, 1)">
  <Sin><Multiply>k, x</Multiply></Sin>
  <Tuple>x, 0, 10</Tuple>
</Plot>
```

```
Plot(Sin(k x), (x, 0, 10), PlotRange -> (-1, 1))
```

What JSX forces, and what it rules out:

- **Case.** Tags are PascalCase heads, which JSX reads as components, not HTML. The DOM
  spelling (`<notatio-plot>`) stays the web-component rendering of the same tree, and the
  reader accepts both; HTML folds case, so `<Plot>` in raw HTML is not the syntax.
- **`<`, `>`, `{`, `}` in text.** JSX text can't hold them, so Epsil that uses them
  (comparisons, `->`, dictionaries) goes in an attribute or a string container:
  `<If>{"x < 0"}, -x, x</If>`. Options are attributes anyway, so this bites rarely.
- **Attribute names.** JSX allows `plot-range`; kebab stays the canonical spelling, since
  it is also the DOM's. The reader maps it back to `PlotRange` through the symbol's options.
- **No `a:b` tags.** JSX's namespaced names (`<svg:rect>`) are refused by React and MDX
  alike; `.` (a JSX member expression) is the one separator every JSX parser takes.
- **`{…}` holds literals only.** MDX would evaluate a JS expression there; the reader takes
  a literal and refuses anything else, so a document means the same with or without a JS
  runtime.

In MDX the same markup is a JSX block (`mdxJsxFlowElement`) or inline (`mdxJsxTextElement`);
the [[Speculative Prose Pipeline|Speculative-Prose-Pipeline]]'s `<Head>` tags are exactly
these. In markdown-it (the site today), a tag stays raw HTML until the prose pipeline reads
it; the site uses the `notatio-*` spelling there until then.

## 2. The reader

`readMarkup(node) -> MathJSON`, in `@enumeratio/formats` next to `parseExpression` (writing
belongs to notatio; this is a format). It reads one neutral node shape:

```ts
interface MarkupNode {
  name: string;                       // "Plot", "Stats.Mean", "notatio-plot"
  attributes: readonly { name: string; value: string | number | boolean | unknown[] | null }[];
  children: readonly (MarkupNode | string)[];
}
```

with thin adapters from what produces one:

- **estree JSX** (`JSXElement`), from `acorn-jsx`: the parser MDX itself uses, small, and
  browser-safe. `parseMarkup(text)` is acorn-jsx plus this adapter.
- **MDX's mdast** (`mdxJsxFlowElement` / `mdxJsxTextElement`): already this shape, nearly.
- **a DOM element**, for `components`' generic elements and `structure.ts`, which read their
  children today by their own route; they call the reader instead.

It returns non-canonical MathJSON plus errors (`parseExpression`'s contract), so resolution
(§3) runs before canonicalisation. A name's parameters and options come from the manifest
when there is one, else a named attribute is read as an option.

**The reader is engine-free, and so is anything a page loads eagerly.** The theme may
statically import only the markup structure (tags, attributes, the tag→head map); Epsil text,
`$…$` islands, evaluation and reduction load on first render. That keeps compute-engine out
of the chunk every page preloads (a static import of the Vue wrappers put it there: 5.6 MB;
without it, 93 KB), checked after a build by `grep -c ComputeEngine` on the theme chunk
being 0. It matters for the reader because compute-engine's `epsil` subpath is not
engine-free today: measured on 0.139, `epsil.js` is 191 KB but imports the 2.5 MB chunk
that holds the engine and its integration rules. So `readMarkup` takes its text parser
injected (`readMarkup(node, { parseText })`, as `parseExpression` already takes
`parseLatex`), and the module that supplies `parseExpression` is the lazy import. Upstream
ask: an `epsil` entry that parses and serialises without the engine.

The printer is its inverse: `markupOf(expr)` emits one spelling (below), and
`readMarkup(parseMarkup(markupOf(e)))` equals `e` over every reference example, as a test.

**Canonical form** (from the old Canonical Form page):

- children for arguments; a run of atom arguments comma-joined as text;
- named attributes only where the signature names its parameters *and* the entry writes
  them by name; otherwise positional;
- options as kebab attributes, in `optionsOf` order;
- atoms at the root as their leaf tag (`<Integer>2</Integer>`);
- tags as heads (`BarChart3D`), namespaced where the head is not global (§4).

## 3. Evaluation by name

The resolver ([[Speculative Lazy Engine|Speculative-Lazy-Engine]] §2, `createResolver` in
`@enumeratio/manifest`) already declares only the packages an expression's names need. What
it lacks for markup from anywhere is that it resolves through one table generated from our
own packages (`DECLARERS`, `SYMBOLS`): it has to know every name up front. The change is to
put a registry interface between the resolver and that table:

```ts
interface Registry {
  /** What declares `name` ("Mean", or qualified "Stats.Mean"), or undefined. */
  resolve(name: string): Promise<Resolution | undefined>;
}
type Resolution =
  | { kind: "library"; library: Library }             // a package: today's case
  | { kind: "definition"; head: string; json: unknown; signature: string }; // Epsil, as data
```

- Our manifest is one registry (a synchronous one, wrapped). A remote registry
  ([[Speculative Lazy Engine|Speculative-Lazy-Engine]] §3: `index.json` per namespace, a
  record and a definition per name) is another. A host composes them in search-path order.
- Nothing lists all names. A registry is asked about exactly the names an expression uses,
  and a remote one fetches its index per namespace, not per catalogue.
- A definition that is Epsil is declared head by head, not package by package, and its body's
  names are resolved the same way, to a fixpoint. That's the granularity the "only the
  subset" goal wants; a code package stays whole.
- A name nobody resolves stays symbolic and is reported ([[Namespaces]] §5.3: hold, don't
  throw).

The loop, end to end:

```
markup --parseMarkup/adapter--> MarkupNode --readMarkup--> MathJSON (non-canonical)
  -> names (heads, symbols, qualified names) -> registry.resolve each -> declare
  -> box (canonicalise) -> evaluate
```

`evaluateMarkup(source, { engine, registry })` is that loop, and the same function serves a
build (Node, SSR) and a page.

## 4. `.` as the namespace separator

Epsil already parses `.`, and what it does with it is the answer:

```
Stats.Mean(x)            -> ["MemberCall", "Stats", "'Mean'", "x"]
canonical                -> ["Apply", ["Field", "Stats", "'Mean'"], "x"]
enumeratio.Stats.Mean(x) -> MemberCall(Field(enumeratio, "Stats"), "Mean", x)
```

`MemberCall` decides at canonicalisation between a field of the receiver (a record holding a
function), a protocol method on the receiver's type (`c.area(2)` is `area(c, 2)`), and a
qualified protocol call (`Comparable.compare(x, y)`). **A namespace is the first case**: a
constant symbol whose value is a record of functions. Measured on compute-engine 0.139,
with no change to it:

```ts
ce.declare("Stats_Mean", { signature: "(list) -> number", evaluate: … });
ce.declare("Stats", { type: "dictionary<function>", isConstant: true,
                      value: ["Dictionary", ["Tuple", "'Mean'", "Stats_Mean"]] });
ce.box(["MemberCall", "Stats", "'Mean'", ["List", 1, 2, 3]]).evaluate();  // 42
```

So `.` for namespaces does not collide with field access; it *is* field access, and the
three readings stay three. The JSX side matches by construction: `<Stats.Mean>` is a JSX
member expression, and the reader turns it into the `MemberCall` Epsil would have parsed.
What the resolver does:

- It sees `MemberCall(N, m, …)` / `Field(N, m)` whose base `N` is a free symbol, and asks the
  registry for `N.m`.
- It declares the member's head under an internal name (`Stats_Mean`, never written by
  anyone: `.` is not legal in a compute-engine symbol name), and declares or extends `N` as a
  constant record holding only the members this engine has resolved.
- A promoted name ([[Namespaces]] §4's top rung) is also on the search path, so `Mean(x)`
  resolves to the same head: promotion is a path change, and a qualified reference keeps
  working.

Rules that keep the readings apart:

- A namespace is a capitalised name that is neither a head nor a protocol; the registry
  refuses one that is, and a lint holds our own to it.
- A bound variable shadows a namespace (as in JS): inside `Function(Stats.Mean, Stats)` it is
  the parameter's field. The resolver only resolves free symbols.
- `x.Mean()` stays a protocol method call on `x`, never a namespace lookup.

This also settles [[Namespaces]] §3.3's open separator: not `~`, `_` or a backtick, but `.`,
which needs no new syntax, is legal in Markdown code spans, and is what JSX already uses.

**Upstream** (compute-engine), smallest first:

1. Print `Apply(Field(N, "m"), args)` as `N.m(args)` (it prints `Apply(Stats.Mean, x)`
   today), in Epsil and LaTeX.
2. A `module` (or lazy-record) value: a record whose missing field asks a hook before
   failing, so a namespace needn't be declared in full. Not needed while resolution runs
   before evaluation; needed for load-and-resume.
3. Nothing about `.` itself: the grammar stays as it is.

## 5. What replaces the `notatio` example column

[[Examples-as-Data]] §2 keys `notatio` as "the vdom as Vue/React markup". It becomes **the
canonical markup** (§2), framework-free, emitted by `markupOf` and pinned by the round-trip
test; `collect-forms.ts` writes it with the other forms. The key name stays `notatio`
([[Examples-as-Data]] §2, AGENTS.md Names). Component stories' separate `vue` and `react`
snippets (`collect-stories.ts`) collapse into the same one column.

## 6. What gets deleted

- `packages/frontend/src/generate.ts`, `vue.ts`, `react.ts`, the gitignored
  `vue-generated.ts` / `react-generated.ts`; the `./vue`, `./react`, `./generate` exports;
  `vue` and `react` as peers and dev dependencies; `reflect.ts`'s `wrapperName`.
- `web/.vitepress/config.mts`'s `generate("vue")`; the theme's `registerNotatio`.
- The handful of pages that use the wrappers (`<Plot>`, `<Cell>`, `<Row>`, …) switch to the
  `notatio-*` elements. `<Notatio expr>` (not generated: `structuralOf` through Vue's `h`)
  moves into the site's theme, where it is used, until the prose pipeline replaces it.
- `collect-stories.ts`' `vue` / `react` markup, for the one `notatio` markup.
- Docs: [[Vdom]] (The packages, Where it is), [[Components-and-Symbols]] (the generated
  wrappers), [[Examples-as-Data]] §2, the playground pages that describe the wrappers, and
  AGENTS.md's Names line.

## 7. Order

1. **Delete** (§6), site still building; the elements are the only component form.
2. **Reader and printer** in `formats`: `readMarkup`, adapters (estree JSX, mdast MDX, DOM),
   `parseMarkup` over acorn-jsx, `markupOf`; round-trip test over the reference examples;
   the `notatio` column. Generic elements and `structure.ts` read through it.
3. **Registry**: the `Registry` interface in `manifest`, the manifest as the first one,
   `evaluateMarkup`; namespaces as records (§4), with our packages' heads under their
   package namespace and the current global names promoted.

## Open

- **Which namespaces.** One per package (`Statistics.Mean`), per domain, or per curator
  ([[Namespaces]] §4)? The mechanism doesn't care; the names are forever.
- **Named arguments vs options** on one element: a signature parameter named like an option
  wins, or the entry must avoid the clash? Today `PARAMS` and `VisualSymbol.options` never
  overlap by luck.
- **`{…}` arrays as MathJSON.** Convenient for data (`data={[1, 2, 3]}`), and a second way
  to write what text children already do. Keep it for data only?
- **Realized markup.** Hand-written markup today is often the realized tree
  (`<Slider name="k" …>`, [[Vdom]] §4), not the structural one. The reader reads structure;
  whether it also reads a realized tree back into the expression, or the two stay separate
  vocabularies, is undecided.
