# Contributing

How to work on this repository: the toolchain, the names, where things go, and what a change has
to pass before it lands. For parallel work across several sessions, see [[Lanes]]; for what
to work on, see [[Roadmap]].

## Getting started

The repo is a pnpm monorepo on [Vite+](https://viteplus.dev/guide/), whose CLI is `vp`.
`vp <name>` runs a built-in command; `vp run <name>` runs a `package.json` script or a
`vite.config.ts` task.

```bash
vp install
node tools/ci/dist-cache.ts build
vp check
vp test
```

- Build the library packages before `vp check` or the tests: type-aware lint and the tests
  resolve sibling packages through their `dist/`. `tools/ci/dist-cache.ts build [pkgs]`
  builds them in dependency order and restores any package whose inputs haven't changed from
  a cache shared by every worktree, so a fresh worktree is ready in seconds. Within a
  package, the generated-definition steps skip themselves when their inputs are unchanged.
  `BUILD_JOBS` caps how many run at once.
- Data derived from our own code (provenance, defined names, the crosswalk, ce-patches'
  patch list) is built, not committed, so a merge never leaves a file to regenerate. Only an
  external snapshot (a kernel's answers, a scrape, an expensive sweep) is committed, by its own
  `collect-*`/`fetch-*` script. A new `src/patches/<slug>.ts` in `ce-patches` registers itself.
- Don't run a bare `pnpm -r run build`: it also builds the site, which takes more than 2 GB.
- The site is VitePress in `web/`: `pnpm --filter @notatio/web run build`, or
  `vitepress dev` for the dev server; `web dev` builds what is missing.
- If setup or package-manager behaviour looks wrong, `vp env doctor` says why.

## Names

Four names, each governing something different ([[Names]] is the rule):

- **compute-engine** computes: the engine and the mathematics, written in its language, **Epsil**.
- **enumeratio** is the catalogue: a record and a permanent address for every mathematical
  object, and the checking that keeps the records true.
- **notatio** is how an expression is written and shown: the presentation heads, the vdom
  markup, the notebook, worksheet, CLI and format registry. notatio is not a syntax: the text is Epsil.

In code:

- In the reference data, an example's retypeable text form is keyed `epsil`, and `notatio`
  keys its component serialisation, the vdom as markup: FullForm written as JSX,
  framework-free ([[Examples as Data|Examples-as-Data]]).
- Every box primitive is its own tag, the box head in kebab case (`RowBox` is `row-box`);
  `packages/frontend/src/box-tags.ts` is the one map. The `notatio-` prefix stays for the
  notebook and app shell.
- Options are `Rule` (`Over -> R`); `parseExpression` normalizes a `->` in a call's
  arguments to `Rule`, and `KeyValuePair` stays the dictionary entry.
- Symbol names are spelled out, not abbreviated. Package names haven't all caught up;
  don't rename one in passing ([[Names]]).

## Where a change goes

- **Design writing goes on this wiki**, not in the repo: settled design under Design, open
  design under Speculative design.
- **User docs ship with their package**: its `README.md` is the landing page, and
  `docs/**/*.md` are its further pages (`order` in front matter; a guide is one of these).
  The site serves them under `/docs/<package>/`; nothing is copied into `web/`. Link another
  package's docs by relative file path and the site absolutely (`https://notatio.app/…`),
  so a page reads the same on GitHub and on the site.
- **Upstream candidates.** A head or fix compute-engine would plausibly take (Wolfram or
  mpmath has it, or it fixes or widens a native head) is written as a patch in
  `packages/ce-patches/`, not in a symbol package, even before anything is proposed.
  Its code is laid out as in compute-engine; its reference entries stay in
  `packages/reference/entries/` and never go upstream. See
  [its README](https://github.com/enumeratio/notatio/blob/main/packages/ce-patches/README.md).
  `~/Playground/@enumeratio/compute-engine` is the local compute-engine branch: it holds only
  commits for pull requests we have sent that are not merged yet.
- **Reference entries.** Each head's record is a folder, `reference/<Head>/`, in the package
  that declares it (`packages/reference/entries/` for compute-engine's own heads): `index.md`,
  `examples.tsv` and generated `examples.values.<system>.tsv`. The format is
  [[Examples as Data|Examples-as-Data]]. An example with `known` (and its `source`) is held to
  it: never "fix" a failing known check by rewriting `expected`.

  Read and write records through `@notatio/entry/node`, never by hand-parsing their files.
  After editing, run `node packages/reference/scripts/format-records.ts`. After adding or
  changing an example (or a printer or transpiler), run
  `UPDATE_FORMS=1 node packages/frontend/scripts/collect-forms.ts`; the forms test says when
  that's needed. After a merge conflict in `examples.tsv`, take one side, run
  `node packages/frontend/scripts/pin-forms.ts`, then `collect-forms.ts`. Don't name a
  variable `e` or `i` in an example: compute-engine lifts them to constants. Add a head by adding its folder.

  **A head's options are its record's `options:` list**, the whole list and not a sample. A
  reader tells an option from an arrow by it: LaTeX's `Name \to v` in a head's arguments is the
  option `Name -> v` only where the head declares `Name`, and a limit's or a function type's
  arrow stays an arrow (`rulesInCalls`). formats builds its table of graphics options from the
  records it owns (`generated/graphics-options.json`), so there is no second list to keep. Add
  an option to the record when the lowering starts to read it;
  `packages/frontend/tests/graphics.test.ts` and
  `packages/formats/tests/declared-options.test.ts` hold the two together. `optionValues` is
  separate: the values an option may take, where the set is finite.

## Tests

- **Examples are the snapshots.** A head's expected values are its reference examples
  (`expected`, `known`, and the generated `examples.values.<system>.tsv`), and a test of what
  a head evaluates to asserts against them, not a golden file of its own. A case too many to
  show on the page is a `role: test` example.
- **Golden JSON only for output that isn't a head's value** (CLI demos, rendered forms,
  visuals): `expect(actual).toEqual(golden[id])`, regenerated behind an `UPDATE_*` flag. No
  `toMatchSnapshot` in `packages/`: a guard test forbids it, and the snapshot client isn't set up
  under `vp run`.
- **Cross-check the routes.** Where a fix can differ by route, the same inputs go through
  `evaluate()`, `.N()`, the parse route and the compiled code, and agree.
- **Patches in `packages/ce-patches/` test the way their upstream does**, snapshots included, so a test
  can go upstream with its code.
- **Long sweeps run nightly.** A test that samples or enumerates takes a small budget by
  default and its full one under `DEEP_TESTS=1`; a package whose tests read it gets a filter in
  one of `nightly.yml`'s `deep-tests-*` jobs ([[CI and Deployment|CI-and-Deployment]]). Keep the important cases in the standard
  run as fixed examples, not left to the sample. Don't just raise a test timeout.
- **An override agrees with the native head.** Where we re-declare a compute-engine head, the
  declared engine gives what the bare engine gives wherever the bare one answers, lazy
  collections included (`Ordering(Range(4, 1, -1))`); a deliberate difference is listed in the
  override's test with its reason. A handler that needs a collection's elements reads them
  through `collectionElements`, never the call's operands, and defers to the native handler
  when they cannot be listed. The helper declines unless the collection is known to be finite,
  within its walk cap and as long as it says it is, and a decline is never read as an empty
  list (`?? []`; a guard test forbids it). The verdict snapshot interprets on the bare engine, since a
  definition's meaning is its Epsil on compute-engine, so this rule is what makes a verdict
  hold on the engine a page builds (decided 2026-11-20, after #1414).
- **An override keeps the native signature.** Re-declaring a compute-engine head with a wider
  signature replaces the native overloads: a call the bare engine types becomes an error, and
  every call pays for the wrapper (`Map`, `Fold` and `Filter` widened to `(any) -> any` made the
  interpreter 5 to 10 times slower on graph statistics). So a widening adds its form as one more
  overload and keeps the native signature whole; an extra argument, a wider operand domain and a
  wider collection shape are all added overloads. Replacing the signature is deliberate only
  when a native-typed call must mean something else here, which is an answer difference and is
  listed per head with its own reason. Census's `native-signatures` test holds this; the heads
  it lists as not yet converted only shrink.
- **Parts are read only from an operand that cannot become a collection.** `At`, `First` and
  `Last` read the operands of an expression that is not a collection, as Wolfram does, but only
  when that is sound: the operand is inert (its head is an undeclared symbol, `f(a, b)`, or a
  carrier's own constructor, `DyckPath(…)`, where a law test holds that reading a part commutes
  with evaluating; a call merely typed as a carrier, such as a map's, is not inert), or
  every free symbol in it has a declared non-collection type or value and the operand and each
  call inside it has a known type that is not a collection (`First(Divisors(n))` is not `n`).
  Otherwise the call stays unevaluated. An untyped lambda parameter may yet be a list: `Apply(Function(At(u + v, 1), u,
  v), [1, 2], [3, 4])` answered `[1, 2]` where 4 was meant, the body having been rewritten to `u`
  before anything was bound. Decide from the free symbols, not the operand's type: `u + v` types
  as a number while it adds lists elementwise (decided 2026-11-20). One helper, `partsOf`, is
  the only way a handler reads a non-collection's operands; `Length`, `Level`, `Thread` and the
  others that read parts go through it. The matchers (`FreeQ`, `MatchQ`, `ReplaceAll`, `SameQ`)
  stay outside it, since their answer is about the expression itself, on condition that they
  answer only at evaluate time, never while canonicalizing a lambda's body. A test applies each
  head inside a lambda to lists and holds the result to evaluating first.
- **A kernel may reach past its definition, not past its checks.** A definition's size guard is a
  cost limit of the Epsil, not the head's domain (that is its `where`), so a hand-written kernel
  may answer where the definition declines: routes may differ in reach, never in value. Its limit
  is the largest size something independent vouches for: the definition with the guard lifted
  under `DEEP_TESTS=1`, and past what that can run, the properties that pin the answer (for a
  canonical form: isomorphic to the input, unchanged by relabeling, idempotent) and an
  independent reading on a sample. A note saying the kernel is good is not a check.
- **A sweep's driver is committed.** A sweep whose script is not in the tree cannot be rerun or
  read: commit the driver and, where a row list is derived from timings, the list as a snapshot
  its `collect-*` script writes. A worker logs the row it is about to run before running it, so a
  worker that dies names its row.
- **The verdict snapshot's columns.** Each row of `verdicts.tsv` holds the step, the item's
  signature, a key, a source hash, the verdict, and the seconds its check took when it was
  collected. The key covers everything the check read, the compiled code included, and the build
  keys on it. The source hash covers only what needs no compiler (the definition, the subjects or
  what they are built from, and the checker's identity), so the standard test (`collect-verdicts
  --source`) compiles nothing and finishes in seconds. It fails on a row whose source is stale or
  whose item is gone. It cannot tell a missing row from an item the compiler declines, so a compiler
  change that alters code, or a new compilable definition, shows in the build's summary line
  (`collect-verdicts --check` fails on it). After a change to a definition, a map, a family or the
  checker, run `pnpm --filter @notatio/combinatorics run collect-verdicts` and commit the file.
  `--all` re-checks every row on the current engine and refreshes the seconds; `--only <step>`
  narrows a run; `--shards n` sets the processes per step. An edit to a checker file
  (`scripts/compile-maps.ts`, `scripts/family-checks.ts`, `src/statistics/generate-compiled.ts`, the
  families' `epsil.ts`, `types.ts`, `work.ts`) changes every key, so every row is re-checked
  (hours); batch such edits. The nightly's `deep-crosschecks` re-checks the whole snapshot on the
  current engine in sixteen parts (`VERDICT_PART=i/16`), balanced by the recorded seconds; raise the
  count when the snapshot grows.

## Code

Much of this is what compute-engine's maintainer adds to the patches we send (see
[below](#writing-a-compute-engine-pr)); we hold our own code to it too.

- **Import down the hierarchy.** A package imports only what it extends (its
  `enumeratio.extends`), plus infra; presentation imports any library. manifest's
  `tests/hierarchy.test.ts` holds that.
- **Data derived from our own code is built, never committed.** A package's `build` writes it
  (gitignored, listed in its `package.json` `"generated"`) and its test checks the built file
  against the records. A library's `build` calls manifest's bins
  (`enumeratio-collect-notation`, `enumeratio-collect-declares`) and declares
  `@notatio/manifest` as a dependency.
- **Every route in the same change.** A fix to what a head evaluates to also fixes `.N()`,
  simplification and each compile target (JavaScript, GLSL). A fact that must hold on
  several routes lives in one helper they all call, not a copy per route.
- **Numerics: decline rather than answer wrong.** A kernel that can't vouch for its digits
  leaves the expression unevaluated: not `NaN` (a floating-point result with no value) and
  not a sentinel like `0`. Before sending one, check:
  - convergence needs several consecutive small, decreasing terms and a tail bound, not one
    small term;
  - every loop has a cap (shifts, recurrences, retries), and past it the kernel declines;
  - error targets are relative to the result, and a result is returned only with the digits
    asked for;
  - guard radii and accuracy claims are measured on a grid against an oracle (mpmath), and
    stated as measured;
  - a float operand gives a float result;
  - the type handler never claims `real` on a branch cut or at a pole;
  - past the double range a value is carried scaled, or stays symbolic;
  - an exact count computed in doubles is right only while every intermediate stays below 2^53, not
    just the result: `SmirnovWordCount` on [3,3,3,3,3,3,3,2] is about 6.2e15 and compiled 8 too
    high, since a term of its sum is 4.6e16. Such a statistic compiles in the exact (bigint) mode
    or stays interpreted (`interpreted: "<reason>"` on its definition keeps it out of the compiled
    table); a float a hair off an integer (49.99999999999999) is refused, never rounded;
  - a compiled infinity is an answer only when it can only be the definition's own: the head's type
    admits it, the definition writes `PositiveInfinity`, nothing in it makes an infinity from finite
    numbers (a division, a negative power, a logarithm: `1/0` is Infinity in JavaScript), and
    nothing in it can overflow a double by compounding: no product or power of a fold's
    accumulator or of a recursive result (`n * self(n - 1)` reaches Infinity at 171), and no sum
    with the accumulator in two operands (`acc + acc` doubles each step), unless the sum sits in a
    `Min` beside a direct read of the accumulator, which caps it from above (the shortest-path
    step `Min(d[i][j], d[i][k] + d[k][j])`); that protects the positive infinity only. An accumulator
    that is a tuple is followed component by component, so a count carried beside an infinite
    distance (`[count, nearest leaf]`) is not held to the distance's seed, but only when the
    tuple has a fixed length and is read by `At` with a literal index and written as a literal
    list; a computed index or the whole tuple passed to a head puts every component back under
    the rule. A definition bounded by a
    `where` may instead state its largest intermediate, which a test checks. Otherwise it
    declines, and NaN always declines. This is separate from the 2^53 rule, which governs the
    finite answers. The diameter of a disconnected graph is the case that needs it;
  - a known defect of the compiler at the pinned compute-engine version (one a later release
    fixes, while we stay behind it) gets two things, and both go at the bump that fixes it: a
    probe on a bare engine asserting the defect is present
    (`engine/tests/ce-0187-defects.test.ts`), so the scan is known to see it and the bump is
    told it is gone; and a decline at every compile entry point for the shape that triggers it,
    carrying the defect's name (`ce-0187:<defect>`), matched on the expression the compiler
    receives, after canonical forms and `bind`, on each target (JavaScript, GLSL, Python). A
    defect that does not reproduce on our compile routes gets its probe and no decline.
    `2/Csch(x)` compiling to `2 / Math.sinh(x)` is the case;
  - an argument is read exactly wherever a case is decided (an integer test, a reflection, a
    term count), never as a double: `Zeta(-2 - 1e-16)` is not `Zeta(-2)`;
  - a budget that declines a call which would have answered is set where the call takes about
    2.5 s on a build box, estimated before the work starts, and the constant's comment states
    the measurement;
  - a call asking for more digits than a double holds never returns a machine float. `evaluate()` with a float operand is such a call when the engine's precision is above a double's: it declines where `.N()` does;
  - a double kernel's zero stands only when every operand is exactly the double it was read as, or an exact branch confirms it: `LaguerreL(1, 1 + 1e-20)` at 50 digits is not 0;
  - a double kernel's result is a float even when it is whole (`1.0`, not `1`): an exact integer comes only from an exact branch, such as a closed form taken before the kernel (dn(u | 0) is 1), and that branch still gives a float for a float operand.

  The checklist governs the heads we declare or re-declare. A head that is compute-engine's,
  with nothing of ours in the route, answers as compute-engine does: we do not wrap it to
  decline, and its gaps go upstream (decided 2026-11-19).
- **LaTeX we write uses Unicode where every consumer reads it** (`ω`, `≤`), from one list,
  `UNICODE_TEX` in `packages/boxes/src/render/unicode-tex.ts`; our syntax (`DisplayLatexSyntax`)
  writes and reads it. Add a symbol only when KaTeX (strict), compute-engine and MathLive read it
  as the command; `packages/components/tests/unicode-tex.test.ts` checks that.
- **Comments** state the current rule in the present tense, short and next to the code:
  - cite the formula (DLMF 25.11.1);
  - give the case that breaks without the code;
  - a guard threshold is a named constant, commented with the case that needs it.

  No history ("this used to…") and no bare references to a design section.

## Upstreaming to compute-engine

What we ask compute-engine for is its issues
([ours](https://github.com/cortex-js/compute-engine/issues?q=author%3Aenumeratio)); what we carry
until it ships is `packages/ce-patches/` (its README has the patch lifecycle).

- **The issue and its PR together**, the issue with a repro on compute-engine's `main`: the
  maintainer asks for a ready PR to come with the issue. Post the issue alone first only when the
  work may be rejected or needs his design call. Posted as `enumeratio`, and every draft is signed
  off in-house before it goes up.
  Batch related asks: compute-engine's maintainer prefers fewer issues.
- **The mathematics stays out of compute-engine's types.** A pure-TS kernel that doesn't import
  compute-engine, with `declare.ts` the only file that does, is a port of one adapter file.
- **Use the Wolfram spelling when one exists.** `PowerModList` rather than a bespoke
  `SplitUnits` head: more flexible and more portable.
- **Never invent a head where widening an argument slot would do.** Tier 2 is the model.
- **Every candidate ships with an independent oracle.** Not a regression test — a second
  computation of the same number by different means: Dedekind sums against reciprocity,
  Burau against the closed-form torus polynomial, Ostrowski against Zeckendorf. That is
  what makes a contribution reviewable by someone who did not write it.

### Writing a compute-engine PR

Before merging a PR we send, compute-engine's maintainer takes it as the base and pushes a
review commit onto it. What those commits add is the checklist below; a PR that already does
it lands as sent. Our own code follows the same rules ("Code", above).

- **Where code goes.** Keep the files the fix touches; don't reorganise. A fact that must
  hold under `evaluate()`, `.N()` and `simplify()` lives in `boxed-expression/`, and all
  three import it.
- **Every lane in the same PR.** The compiled JavaScript target, and the GPU targets where
  they apply, get the matching fix. Test that the compiled lane agrees with the interpreter.
- **Tests.**
  - Jest `describe`/`test`, table-driven with a plain `for` over a typed cases array, and
    test names that carry the expected value.
  - Each case goes through `evaluate()`, `.N()`, `.simplify()`, the parse route and a
    compound argument that reduces to it.
  - A single-issue fix gets its own file, `test/compute-engine/item-<issue>-<topic>.test.ts`.
  - Explicit assertions, not snapshots, for anything with a semantic answer.
- **Numerics.** Apply the checklist in "Code", above. Beyond it, the review
  passes also ask for:
  - a result that can't be represented stays symbolic;
  - the engine's caches (the Bernoulli table, say) are reused rather than recomputed;
  - the residual limits are recorded in compute-engine's `ROADMAP.md`.
- **Comments** follow compute-engine's `docs/COMMENTING-GUIDELINES.md`: the current rule in
  the present tense, a formula reference (DLMF), the case that motivates the code, named
  guard constants. No history, no bare references to design sections.
- **CHANGELOG**, in the same commit as the fix, under `## [Unreleased]` → `### Issues
  Resolved`:
  - a bold one-line claim about the resulting behaviour;
  - then concrete before-and-after values;
  - credit as `(#N, contributed by [enumeratio](https://github.com/enumeratio))`.

  After a rebase, check the entry is still under Unreleased: git slides it under a
  just-released version heading.
- **Commit messages.** One long subject in clauses joined by `;`, ending `Fix #N` (closes
  the issue) or `Part of #N`. The rationale goes in comments and the CHANGELOG, not the body.
- **CI.** compute-engine's `main` is often red on its own: prettier drift in `lint`,
  `corpus-pipeline`, and single failing tests. Before fixing a red check on our PR, compare
  it with the same job on `main`; say nothing about checks that fail there too.
- **Allow edits by maintainers**, so the review commit can land on our branch.

## Git

- Work on a branch or worktree, never directly on `main`. Land through a pull request: `main`
  requires its status checks, so a direct push skips them. Never force-push `main`.
- **Never commit conflict markers.** After resolving any merge, and before committing:
  `git grep -nE '^(<{7}|>{7})' $(git rev-parse --show-toplevel)` must be empty. A marked file
  landing on `main` breaks the dev server and every checkout.
- Commits and PRs are authored as the project (`enumeratio`), not as a person.
- **No attribution markers** in commits, PR descriptions or comments: no `Co-Authored-By`
  or other trailers, no "generated with" line, no session links, no footers. This holds for
  any tool or agent that writes on the project's behalf. When merging a squash, give the
  message explicitly, since the default adds co-author trailers.

## Codemods

Status: **current**. The one codemod so far is `notatio-scope`, the change of package scope
([[Names]]).

A large mechanical change lands as a codemod: a script that makes the change, committed with
its own output. A branch that predates it is ported by running the script, never by resolving
its conflicts by hand.

- **The script.** `tools/codemods/<name>.ts`, run from the repository root as
  `node tools/codemods/<name>.ts`. It is deterministic and idempotent, so running it again is
  always safe: on `main`, on a branch, on a half-rebased tree. It imports only Node's own
  modules and reads the files git tracks, so a copy of it runs from anywhere in the tree. Its
  header comment says what it converts, what it leaves for a hand port, and its after-steps:
  what to run once it has rewritten the tree (an install, the formatter, a build). The
  formatter is always one of them, since it sorts imports and a rewritten import moves. A
  codemod's output is its rewrite plus its after-steps; two runs agree only when both ran them.
  `--check` reports what the rewrite would change and exits non-zero.
- **What it does not know.** A script that works from a list (package names, say) has the list
  as it stood at landing. Something a branch adds in the old form is outside it: the header
  says so, and the port changes it by hand.
- **The pull request** that adds a codemod holds the script, the script's output unedited, and
  any hand-written changes, named in its description. It can be regenerated at any time by
  resetting to `main` and running the script again, so it does not wait for a quiet tree.
- **What a branch is missing.** `node tools/codemods/pending.ts` (`--base`, `--head`; by
  default `origin/main` and `HEAD`) lists each codemod whose landing commit is on the base and
  not in the branch, oldest first, with the commands below filled in. Git history is the
  registry: the landing commit is the first commit on `main` that added the script, and a
  script removed since is still found there.
- **Porting a branch**, for each pending codemod, oldest first:

  ```bash
  git rebase <landing>^                                  # clean: nothing from the codemod yet
  git show <landing>:tools/codemods/<name>.ts > .scratch/<name>.ts
  node .scratch/<name>.ts                                # the rewrite
  # then its after-steps, as its header lists them (an install, the formatter)
  git add -u && git commit -m "chore: apply the <name> codemod"
  git rebase origin/main                                 # only real conflicts remain
  ```

  The script is taken from its landing commit because it does not exist at the parent, and
  `.scratch/` is ignored, so the copy is never committed. A conflict mid-rebase in lines the
  codemod writes is settled by running it and its after-steps on the working tree and adding
  the result.
- **The lockfile** is never rewritten by a codemod and never merged by hand. Where a rebase
  conflicts in `pnpm-lock.yaml`, take `main`'s copy, run `vp install` and add the result.
- **Guard.** While branches that predate a codemod are open, its `--check` may run in the
  gate, so a stale branch fails with the name of the script to run.
- **Removal.** A script goes when no open pull request or lane branch predates its landing.
  Removing it deletes only the file.

## CI and deployment

`ci.yml` gates every push and PR (`vp check`, the affected packages' tests, the site build).
Production ships from Cloudflare Pages on merge to `main`, with a preview per build; advisory
sweeps never block a merge. Details: [[CI and Deployment|CI-and-Deployment]].
