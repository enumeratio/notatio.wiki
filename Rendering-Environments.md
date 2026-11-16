# Rendering in other environments

Status: **current**. An environment is a capability record, and `reduce(expr, env)` rewrites an expression to what that environment can show; the web, the terminal and print are built.

The wider exploration (the axes environments differ along, per-environment cost, open questions) is in
[[Speculative Rendering Environments|Speculative-Rendering-Environments]].

## What an environment is

A record of what the place a rendering lands can do: whether an engine is there when the reader looks, what it can
draw, how it can be touched. Where an expression asks for more than that, the expression is rewritten before
anything renders. The seam holds: `structuralOf`, `renderingOf` and the components are untouched by reduction.

## Where it is

- **`Environment`** (`packages/frontend/src/environment.ts`): the axes as a record; the presets `WEB`, `PRINT`,
  `TTY`, `PIPE` and `COMPACT`; and two detectors that take their signals as arguments,
  `nodeEnvironment({ isTTY, env })` and `browserEnvironment(mediaSignals(matchMedia))`. `pageEnvironment` reads the
  page's own.
- **`reduce(expr, env)`** (`packages/frontend/src/reduce.ts`):
  - `declarations` reads every control and Manipulate parameter;
  - a control with nothing to drive it is **pinned** (its variable takes its start, the declaration becomes a
    caption) or **sampled** (the body at a few values, a `Grid`, or a `Row` for an `Animator`);
  - a `Dynamic` is kept for the renderer to evaluate, or folded with `evaluateReadouts` by a host that evaluates
    itself;
  - a GPU plot is rasterized and a `Row` in a narrow column stacks;
  - a pinned `Locator` becomes an `Epilog -> Point(…)` mark on the first plot in the tree;
  - captions are `Labeled(…, "k = 2 (0 ≤ k ≤ 5)", Bottom)`.

  The web and a terminal have an engine and a way in, so there the expression is left alone. Goldens:
  `packages/frontend/tests/reduce.golden.json`, every corpus line under every preset.
- **`pin(expr, values)`**: the same rewrite for a host that drives the controls itself.
- **The terminal** (`packages/cli/src/drive.ts`): a result with declarations in it, at a TTY, is driven at the
  keyboard (a strip of text sliders; arrows and Shift for the gears, Tab for focus, Space plays; the mouse where the
  terminal reports one), and the body under the strip is `pin` at the current values, evaluated by the session. A
  pipe gets the static reduction (`PIPE`); `--json` keeps the expression whole. Plots draw on braille cells
  (`packages/cli/src/cell-draw.ts`) in a terminal without an image protocol. `--env <name>` on the CLI and `:env
  <name>` in the REPL choose a preset explicitly.
- **The page**: `<notatio-out>` reduces for the page's own environment (printing pins or samples, a narrow window
  stacks rows), and `EnvironmentPreview.vue` in the site theme shows an expression under each preset.

## Controls, scope and held heads

Three rules decide what a tree with controls in it becomes.

- **Driving decides.** `can.drive(env)` is true when the environment has an engine and some way to move a control.
  In a driving environment `reduce` leaves every control as written and changes only layout: a `Row` in a compact
  environment is a `Column`. In any other, each control is pinned or sampled, and no control remains.
- **An expression with controls is a scope.** The controls' variables are read as wildcards everywhere else in it
  (`k` becomes `_k`), and a dynamic module around the whole binds them, so a readout or a plot follows the control it
  names. Without the module a control falls to the page's scope, and the expression beside it still reads a free
  symbol. Both lowerings add the module: `renderingOf` wraps its result in `<dynamic-module-box>`, and
  `scopeOf(expr)` returns `DynamicModule(…)` for a host that builds the structural tree itself.
- **A held head is source.** `Cell` and `Show` (`HELD_HEADS`) hold their arguments: `reduce`, the scope and
  `structuralOf` all stop there. `structuralOf` writes the held arguments as the element's `value`, in Epsil; the
  element evaluates them and reduces its own output for the environment around it. So a printed
  `Cell(Row([Slider(…), Dynamic(…)]))` shows the source in its In and the sample in its Out.

The order is fixed: reduce, then scope, then lower. An element does `renderingOf(reduce(expr, env))`
(`packages/components/src/visual.ts`). A host that mounts the structural tree does
`structuralOf(scopeOf(reduce(expr, env)))`, as `EnvironmentPreview.vue` does. After a static reduction no control
is left, and the scope step returns the expression as it is.

One lowering for a host does the three steps in order, so the scope step cannot be left out:
`treeOf(expr, env)` in `packages/frontend/src/vdom.ts`
([[Speculative Rendering Environments|Speculative-Rendering-Environments]] §8 has the reasoning).
