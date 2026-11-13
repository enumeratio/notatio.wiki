# Computation

How an expression is interpreted, evaluated and compiled, and what bounds it. compute-engine computes; we extend it head by head and bound it. A computation goes through up to
three stages:

- **Interpretation**: reading what the input means. Text (Epsil, or LaTeX) is parsed into
  MathJSON, then boxed and canonicalised by compute-engine. The result is an expression, not
  yet an answer.
- **Evaluation**: pushing that expression down to compute-engine's handlers and ours, and the kernels under them, for a result. Either _symbolic_, which is exact (`Binomial(5, 2)` is `10`, `Zeta(2)` is
  `Pi^2/6`, and a head with no closed form stays as written), or _numeric_, an approximation
  at a stated precision (`N(Zeta(3), 30)`).
- **Compilation**: instead of evaluating, lowering the expression once to code (JavaScript,
  GLSL) and running that, typically many times.

```
text ──interpretation──▶ boxed expression ──evaluation──▶ result   (.evaluate(), .N())
                                          └─compilation─▶ function (ce.compile)
```

Symbolic results only come from evaluation. Numeric ones come from either: `N` is the general
path, and compilation is the fast one for what it covers. This matches the code's own words:
`.evaluate()` and `N` are both evaluation, and "evaluates to" is the symbolic result.

## 1. Where the code is

compute-engine parses, evaluates and compiles. We extend it, head by head:

- **Handlers.** A head we declare carries an `evaluate` handler (symbolic, and `N` where the
  head is numeric), and optionally a `compile` handler. A head compute-engine already has is
  extended in place (`@enumeratio/engine`'s `wrapOperator`, `widenSignature`), never
  re-declared, so its other handlers survive. `packages/ce-patches` holds what should move
  into compute-engine itself.
- **Kernels.** The arithmetic under the handlers: bigint number theory in `residues`,
  big-decimal kernels in `analytic` (`bigzeta.ts`, the Euler–Maclaurin sums, correctly rounded
  `N(x, d)`), exact combinatorics in `combinatorics`.
- **Bounds.** `@enumeratio/evaluation` (§5): cancellation, deadlines, isolated evaluators,
  sessions and `VerificationTest`.

## 2. Interpretation

Parsing and canonicalisation. Epsil is read by `parseExpression` (a cell also allows one `:=`
binding), LaTeX by compute-engine's parser, and either way the result is MathJSON. `ce.box`
then canonicalises it: flattening, ordering operands, folding what is structurally trivial,
and leaving held heads alone. Nothing is computed yet.

- Canonical form is compute-engine's, and not extensible for `Multiply`; `InvisibleOperator`
  is where we can step in.
- InputForm is interpretation run backwards: a printer from the boxed form to Epsil you can
  retype, with the round trip enforced.
- Interpretation happens once per input, evaluation perhaps many times, so the benchmarks box
  each case once and keep interpretation out of the timing.

## 3. Evaluation

Pushing the boxed expression down to compute-engine's handlers and ours.

### 3.1 Symbolic

`.evaluate()` calls each head's handler bottom-up. A handler
returns a result or declines (`undefined`), and a declined head stays symbolic. That's the
right answer for a special function without a closed form at that argument, and it's how
a wrapped native head falls through to compute-engine's own handler.

Things that decide the cost here:

- A declarative body (MathJSON over `_1`, `_2`) always unfolds on `evaluate()`, so special
  functions use function handlers.
- A shared sub-term written into a definition twice is evaluated twice. `bind` (`Apply` over a
  `Function`) evaluates it once and substitutes, which is the only common-subexpression
  elimination available.
- A lazy head (`Add`, `Multiply`) sees its operands unevaluated; a wrapper that needs values
  pays for evaluating them.

### 3.2 Numeric

`.N()` evaluates to a number at the engine's precision: `"machine"` (doubles) or a
digit count (`ce.precision = 30`), which applies to every engine in the process.

- Not every native head honours a digit precision: some compute in doubles whatever the
  setting. Our kernels fill the gaps and carry their own guard digits (`analytic`'s
  correctly rounded `N(x, d)`).
- compute-engine's complex numbers keep only the real part in big-decimal precision, so our
  arbitrary-precision complex kernels carry the real and imaginary parts as a pair of real
  values, and never let them become a lossy `Complex` until the end.
- A result is only as good as its inputs. The benchmarks' correctness gate compares a
  digit-precision answer digit by digit for exactly this reason: a double passes a
  double-precision check.

## 4. Compilation

`ce.compile(expr, { target })` lowers an expression to source for a target: JavaScript, GLSL,
Python/NumPy. It's for numeric functions evaluated many times: the plotters sample
through it, and the GPU portraits run it per pixel.

- **Our heads compile through `compile` handlers.** `analytic`'s `realCompile` emits a call to
  our kernel for JavaScript (injected on the scope object) and for GLSL (the kernel is
  prepended to the shader). A target it doesn't name falls through to compute-engine's
  native lowering, where one exists.
- **A handler replaces the native lowering for every input.** Compare against the native
  lowering across the whole domain before overriding it: the first `Zeta` handler was wrong
  far left of the strip where the native one was right.
- **WebGL2 GLSL has no f64.** A compiled kernel is single precision; emulated double buys mantissa,
  not exponent. The portraits use their own complex emitter (`emitComplexGLSL`), since the
  GLSL target is real-scalar, and it hoists literals into uniforms so a slider move doesn't
  rebuild the shader.
- **Translation is not compilation.** `@enumeratio/wolfram` (MathJSON to Wolfram Language) and
  the oracle's per-system emitters turn an expression into another system's source to compare
  answers and timings. They produce text to run elsewhere, never a function to call here.

What compilation doesn't cover (symbolic results, exact big integers, most special functions
without a kernel) goes through §3.

## 5. Bounding a computation

`@enumeratio/evaluation` decides **when** a computation runs, **how long** and **how much
memory** it may take, **whether it is cancelled**, and **whether its answer checks out**. It
applies to evaluation (§3). A compiled function (§4) is plain code with no
checkpoints, so only an isolated evaluator's hard kill (§5.3) can stop it. It exists so a page,
a notebook or a test run can put bounds on arbitrary input.

Names follow Wolfram's where Wolfram has the concept (`TimeConstrained`, `MemoryConstrained`,
`VerificationTest`, `$Aborted`, `SameTest`, `TimeConstraint`, `MemoryConstraint`, `TestID`).

### 5.1 Cancellable evaluation

`evaluate(ce, expr, { signal })` returns a promise over compute-engine's
`evaluateAsync({ signal })`. An aborted signal rejects it; callers (a cell, a notebook re-run)
abort the previous run when their input changes, so stale work stops rather than merely being
discarded.

### 5.2 Deadlines, cooperatively

`TimeConstrained(expr, t, failexpr)` — `failexpr` defaults to `$Aborted`. Two routes:

- **sync** `evaluate` handler: `ce.withTimeLimit({ ms, label }, …)`; a `CancellationError`
  with `cause: "timeout"` from that span becomes `failexpr`.
- **async** `evaluateAsync` handler: the caller's signal combined with a timeout signal.

A deadline only interrupts code that looks at it. compute-engine's loops do; our bigint kernels
did not. `@enumeratio/engine` therefore carries a small cooperative checkpoint — a deadline stack
set by `TimeConstrained` (and anyone else), and `checkpoint()` that throws when it has passed —
and the long loops in `@enumeratio/residues` (Pollard–Brent rho, baby-step giant-step, root
enumeration) call it. It lives in `engine` so the kernels need no dependency on this package.

### 5.3 Isolation, for memory

JavaScript cannot cap the memory of a synchronous computation in its own process. So
`MemoryConstrained(expr, bytes, failexpr)` is enforced only when evaluation runs in an isolated
evaluator; in-process it stays unevaluated (said plainly, never silently ignored).

- **Node** (`@enumeratio/evaluation/node`): `evaluateIsolated(json, { memoryBytes, timeMs,
setup })` runs one evaluation in a `worker_threads` Worker with `resourceLimits` sized from
  the constraint — a real heap cap — and `terminate()` as the hard time kill. `setup` names a
  module whose `configure(ce)` declares the libraries the host engine has, so the worker's
  engine means the same things.
- **Browser** (`@enumeratio/evaluation/browser`): a plain `Worker`, `terminate()` for time,
  best-effort memory only (browsers expose no per-worker cap, so this polls the page's own
  memory instead — see `probeMemoryBytes`).

Both hosts evaluate through a worker pool: a worker that finished cleanly is reused, and one killed for time or memory, or errored, is replaced.

`timeMs` is tried cooperatively inside the worker first (`ce.withTimeLimit` plus the `engine` checkpoint, as `TimeConstrained` does), so a call built from compute-engine's own loops or a checkpointing kernel answers `Aborted` as an ordinary value and the worker is reused. Only a tight, uncooperative loop needs the host's hard kill, fired after a short grace period that starts once the worker reports it is running, so engine start-up never counts against `timeMs`.

A **session** (`openSession`) keeps one worker and one engine across calls, so `:=` bindings survive from one evaluation to the next; a hard kill drops them and that call's result says `reset: true`. In the browser a session prefers a `SharedWorker` shared by tabs; a call that needs the hard kill drops only this tab's handle and continues on a private worker, so other tabs keep the shared session.

The package's README (`packages/symbols/evaluation/evaluation/README.md`) describes the entry points and the worker plumbing.

### 5.4 Verification

`VerificationTest(input, expected, SameTest -> f, TimeConstraint -> t, MemoryConstraint -> b,
TestID -> "…")` holds `input`, evaluates it under the constraints, compares with `expected`
(default: structural sameness) and returns a `TestResultObject` value carrying `Outcome`
(`"Success"`, `"Failure"`, `"Error"` — and `"Aborted"` when a constraint fired), `ActualOutput`,
`ExpectedOutput`, `AbsoluteTimeUsed` and `TestID`. It draws as a cell with an outcome badge.
Reference examples are, in effect, verification tests; they may be expressed this way later.

### 5.5 Running our own test suites under evaluation

`runCases` (`@enumeratio/evaluation/node`) batch-evaluates independent `{ id, input }` cases, each on a pooled worker under its own time and memory cap, and returns results in the cases' order. A result's outcome is `"Evaluated"` (the worker answered, including a cooperative `$Aborted` value, which is a normal answer), `"Aborted"` (the worker never answered: the hard kill or a crash) or `"Error"` (an exception from evaluation). Comparison with an expected value is the caller's.

`packages/reference/tests/entries.test.ts` runs every documented example this way, with a generous cap per example, so a runaway example fails fast as `"Aborted"` instead of hanging the suite. A worker keeps one configured engine for its lifetime and runs each call in its own scope, so no binding leaks from one call to the next; a killed worker is replaced.

## Compiled Epsil and the hand kernels

A family's Epsil definition is its meaning. A hand-written TypeScript kernel is only an optional `fast` path, answering while the fiber has at most `FAST_LIMIT` members; `tests/fast-kernels.test.ts` holds it to the definition, and a kernel that orders differently gets no `fast`. Compiled Epsil still trails the hand kernels by a large factor on the families that fold a state per element. Most of the gap is compute-engine's code generation (ranges built through `Array.from`, per-call scalar guards, a `let` compiled to a closure), not the state each step rebuilds; the rest is definitions of ours that do avoidable work and can be rewritten. Compiled code also answers only while a count is a safe integer. [[Epsil Kernel Performance|Archive-Epsil-Kernel-Performance]] has the measurements.

## 6. Benchmarking

`[[Benchmarking]]` times these paths against the same questions in other systems. Today
the benchmarks time evaluation, symbolic (exact cases) and numeric (machine and digit
precision), with each case boxed once so that interpretation stays out of the timing.
Compiled cases are an addition not yet made: the same expression timed as a compiled
function against `N`, and against the other systems' compiled paths (Julia, Rust), for the
functions the plotters and portraits compile.

## Open

- `CheckAbort` and evaluation history (`In`/`Out`) where a notebook needs it are not built. (`AbsoluteTiming` is built, in `combinatorics`' control heads.)
- A `SharedWorker` session that holds a notebook's engine across tabs is built for sessions; the one-shot browser evaluator is still one worker per call.
