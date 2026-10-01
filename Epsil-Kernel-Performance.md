# Epsil kernel performance

Why compiled Epsil kernels run about 10× slower than the hand-written TS kernels, and what closes
the gap. Measured on compute-engine 0.142, Node 24.21, Apple Silicon (10 cores), load average
6–8 throughout (other lanes running), each figure the median of 9 timed runs after 3 warmups;
runs repeat to within about 10%. The TS kernels stay as the baseline.

## Method

The generated code (`compiled-families.generated.js`, `statistics.compiled.generated.js`) is
copied and rewritten in a scratch harness, one cost at a time, by source transforms. Each
variant is checked to give the same answer for every rank before it is timed:

| transform | removes |
| --- | --- |
| range | `Array.from({length: _SYS.rangeCount(…)}, fn)`: a `Range` built by a counted loop instead |
| fuse | the array itself, for a `Range` consumed at once by `.map` / `.reduce` |
| at | `_SYS.atNumeric(a, i, type)`: a plain `a[i - 1]` |
| bcast | the `Array.isArray(x) ? _SYS.bcastFn(f, x) : f(x)` wrapper around every lambda, and the fold adaptor |
| nan | `x === x` self-tests and `typeof x === "number"` guards |
| fact | `_SYS.factorial` from a table, `_SYS.pow(-1, i)` by parity |

Beside them: the Epsil rewritten (compiled the same way), the same Epsil algorithm transcribed
by hand to plain JS, and the TS kernel.

## Measurements

**Derangements**, unrank then rank back. At n = 8 that is every 7th rank (2,119 round trips),
and at n = 16 it is 2,030 ranks spread evenly.

| variant | n = 8 (ms) | speedup | n = 16 (ms) | speedup |
| --- | ---: | ---: | ---: | ---: |
| generated, as is | 89.0 | 1× | 317 | 1× |
| only −range | 39.8 | 2.2× | 155 | 2.0× |
| only −at | 81.5 | 1.09× | 272 | 1.17× |
| only −bcast | 88.2 | 1.01× | 299 | 1.06× |
| only −nan, only −fact | ≈ 89–97 | ≈ 1× | ≈ 305–310 | ≈ 1.03× |
| −range −fuse | 39.6 | 2.2× | 137 | 2.3× |
| … −at | 30.2 | 2.9× | 102 | 3.1× |
| … −bcast | 25.2 | 3.5× | 82 | 3.9× |
| … −nan −fact (all codegen) | 22.5 | 4.0× | 80 | 4.0× |
| Epsil with a subfactorial table | 81.8 | 1.09× | 247 | 1.29× |
| … and all codegen | 20.1 | 4.4× | 67 | 4.7× |
| plain JS transcription, state rebuilt each step | 8.4 | 10.6× | 24–28 | 12× |
| plain JS transcription, state updated in place | 1.2 | 73× | 5.1 | 63× |
| **TS kernel** | **9.0** | 9.9× | **25.4** | 12.5× |

**Involutions**, n = 8, every rank (764 round trips): generated 14.3 ms, −range 7.1, all
codegen 4.3, telephone table 11.7, table and all codegen 3.6. The TS kernel takes 1.3 ms (11×).

**LongestIncreasingSubsequence**, n = 1000, per random permutation (n = 100 in brackets):

| variant | ms |
| --- | ---: |
| generated, as is | 10.7 (0.134) |
| generated, all codegen | 10.2 |
| Epsil: the target pile bound once per step | 2.61 |
| Epsil: bound once, and `Map` over the piles instead of a `Fold` of `Join`s | 0.65 (0.045) |
| plain JS, patience with a linear scan (the test helper) | 0.23 (0.016) |
| plain JS, patience with a binary search | 0.018 (0.003) |

`kernelOn` adds 11–14% to Derangements and 35% to Involutions over calling the generated code
directly, because `rank` runs `valid` first and each call spreads a fresh variables object.

## Where the gap is

**The families: mostly compute-engine's codegen.** All the codegen transforms together take
Derangements and Involutions from 10–12× the TS kernel to 2.5–3.4×. About half of the original
time is `Array.from` with a map function, which costs about 40× a counted loop on V8 (720 ns
against 19 ns for 17 elements). The scalar guards (`at`, `bcast`, `nan`) are 1.6–1.8× of what
is left once ranges are loops. `fact` hardly registers.

**The state rebuild is not the gap.** The TS kernels rebuild state too (`filter`, `slice`, a
copied `Map` per step), and a plain JS transcription of the Epsil algorithm, which also rebuilds
its state every step, runs at TS speed. In-place update would make it about 7× *faster* than
TS. That is worth having (compute-engine#386), but it is a further gain, not the cause of the 10×.

**The statistic: ours.** LongestIncreasingSubsequence as defined does O(L²) work per element:
the inner fold re-counts the target pile for every pile it copies, and copies with a `Join` per
pile. Codegen is only 5% of its time. Rewriting the Epsil is 16× faster. What remains against the
linear patience loop (2.8×) is the per-step copy of the piles, which is the #386 case.

**Residual, unattributed.** After every transform, compiled Derangements is still about 2.5× its
plain-JS transcription. The cost is closures made per element: three-valued `And`/`Or` and `If`
conditions lowered as nested IIFEs, the lazy-hoisting closure around each inner fold, and one
closure per `Apply∘Function` binding. In a microbenchmark a let as `Apply∘Function` costs 3.4× the
same let as `Block(Declare, Assign)` (8.6 µs against 2.5 µs, a fold over 1..1000). Rewriting
the Derangements lets as `Block`s gains nothing, though. The generated code changes shape in
other ways too (the shared `Range` goes), so that rewrite doesn't isolate the cost of a let.

## Ours: fixable in definitions

- **LongestIncreasingSubsequence** (and LongestDecreasingSubsequence, the same `piles`): bind
  the target once per step, and replace the inner `Fold`/`Join` with
  `Map(e ↦ If(e = a[k], b, e), a)`. This is 16× at n = 1000. A `Map` over `Range(1, Length(a))`
  in that place makes the compiler decline (`Count`: operand is not an indexed collection), so map
  over `a` itself.
- **Subfactorial and telephone counts as a table:** build `[X(−1), X(0), …, X(n)]` once by the
  recurrence (`Fold` of `Append`) and read it with `At`, instead of the factorial sum per step.
  This is 1.1–1.3× on Derangements and 1.2× on Involutions. It is small, because n ≤ 18 keeps
  the O(n³) cheap, and it compiles as is.
- **`kernelOn`'s `rank`** validates on every call. Skipping that where the caller already knows
  the element is valid (a round trip, an enumeration) saves 11–35%.

## compute-engine's: upstream candidates

1. **A `Range` is built with `Array.from({length}, fn)`.** A counted loop is 18× faster for a
   short range, and fusing a `Range` into the `.map`/`.reduce` that consumes it is another 2–3×.
   This is half the family gap, and the predicate cases already lower to loops since the fix for
   #373.
2. **Per-call guards on statically typed scalars.** The broadcast dispatch around every lambda,
   `atNumeric` on a `list<integer>`, and NaN self-tests on integers cost 1.6–1.8× of what is
   left once ranges are loops, and 2× on a one-slot `Map` rewrite.
3. **A let compiles to closures.** `Apply(Function(body, Typed(x, T)), v)` allocates a
   broadcast-wrapped closure per evaluation. A `const` would do: 3.4× on the microbenchmark under Residual.

The drafts with repros and numbers wait for sign-off before anything is posted.

## Structural

- **No in-place update** (#386): a fold over list state costs O(n) per step. It isn't the 10×,
  but in-place would go well past TS (7× at n = 8, 5× at n = 16 in plain JS).
- **Doubles only:** compiled code answers while the count is a safe integer. Past that, the
  interpreter answers. No BigInt path appears in the generated code.
