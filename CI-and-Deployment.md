# CI and deployment

What runs on every push, what ships where, and which sweeps report without blocking. The
required checks are the gate's; everything else is advisory.

## The gate

`ci.yml` runs on every push and pull request:

1. the library packages' dists, restored from cache or built (`tools/ci/dist-cache.ts`);
2. `vp check`;
3. the per-package tests, in shards;
4. the site build.

The dists come first because type-aware lint and the tests resolve sibling packages through
`dist/`. `main` requires these checks (`tests`, `check + site build`), so a change lands
through a pull request, never a direct push.

- **Only what a change affects.** `tools/ci/affected.ts` selects the packages that own a
  changed file plus their dependents, through declared dependencies and the `../<pkg>/` paths
  build scripts read. Shards with nothing selected skip and still report success. A pull
  request diffs against its base; a push to `main` diffs against the last green `main` run
  (everything when there is none). A change to the lockfile, root config, `.github`, `tools`,
  `engine` or `ce-patches` selects everything, as does a dispatch or the scheduled run.
  `node tools/ci/affected.ts --base <ref>` shows the selection locally.
- **Cached dists.** Each package (or dependency cycle, built as one unit) is keyed by its
  files, its dependencies' keys and the shared inputs (lockfile, root config, node version).
  `node tools/ci/dist-cache.ts build` is the build everywhere, CI and local: a unit whose key
  is cached restores its gitignored outputs instead of building. Only pushes to `main` save the
  cache (`dist-<os>-<hash of all unit keys>`, the newest few kept); a PR starts from `main`'s
  newest entry, and the one `dist` job hands its build to the other jobs as an artifact. It is
  skipped when the cache holds this exact set. A cold build has 210 minutes. A PR's caches go
  when it closes (`cache-cleanup.yml`).
- **Smoke subset.** On PRs and `main`, combinatorics runs a smoke subset of its tests
  (`SMOKE_TESTS=1`, the files in its `smoke-skip.json` left out), on one runner.

## Production and previews

- **Production** (`notatio.app`) ships from the Cloudflare Pages project `notatio` on merge to
  `main`: CI deploys the site artifact with `--branch=main`, the project's production branch.
  `web/public/_headers` gives `/vendor/*` and the content-hashed `/assets/*` a year-long
  immutable cache. The project `enumeratio` belongs to the enumeratio.dev site's own
  repository; this one never deploys there.
- **Every build** of every commit, PR pushes and `main` alike, also goes up as a Cloudflare
  Pages preview at `<sha7>.notatio.pages.dev`, direct-uploaded from the artifact the gate
  already built. The deploy job runs on `site`'s result whether or not `dist` was skipped for a
  warm cache.
- The PR's sticky `<!-- cf-preview -->` comment carries the URL. Review links go below its
  first two lines, which each push rewrites; the rest is left alone.
- `preview-cleanup.yml` runs nightly over the `notatio` project. It deletes a PR's previews a
  day after the PR closes, and untagged previews older than 30 days; a tagged commit's preview
  stays.
- Needs the repo secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

## Advisory sweeps

None of these is a required check.

- **Plausible** (`plausible.yml`, after Lean 4's; see [[Plausible]]) samples the collection
  kernels on every push that touches them, and deeply each night. A failure files or reopens
  one rolling issue, `plausible sampling regression`, labelled `nightly-fixup`.
- **Nightly oracle rescans** (`nightly.yml`) check the light oracle lanes against the
  committed values, one job per ecosystem: Python (mpmath, SymPy), Julia (Nemo,
  Combinatorics.jl) and Rust (num, primal, statrs, adic).
- **Oracle Plausible** runs in each of those jobs (`reference/scripts/oracle-plausible.ts`).
  It resamples the documented examples toward the edges of each domain, seeded by the date
  so every job draws the same samples, and checks them against that ecosystem's lanes. What
  no classified example explains goes to a rolling `oracle Plausible findings: <ecosystem>`
  issue for triage.
- **Weekly rescans** do the same for Oscar, Mathlib, Sage (in Docker, with the adeles and adic
  goldens) and Wolfram, and follow every crosswalk link. Wolfram runs on an on-demand
  license, the `WOLFRAMSCRIPT_ENTITLEMENTID` secret, and skips without it.
- **compute-engine main** (`ce-main.yml`, daily at 07:20 UTC and on dispatch with a `ce_ref`)
  runs the whole suite against compute-engine built from source, so its maintainer hears what
  breaks before a release ([compute-engine#515](https://github.com/cortex-js/compute-engine/issues/515)).
  The packed tarball replaces the pinned version through a pnpm override written in each job;
  the override changes every dist-cache key, so nothing is restored or saved.
  `COMPUTE_ENGINE_MAIN=1` skips the engine's version-pin test. Failures go to one rolling issue
  labelled `ce-main`, not `nightly-fixup`: what breaks there is news for compute-engine first.

How a lane reports:

- It **fails** when a row it had answered changes verdict, classification or input, not on a
  float's printed digits.
- A row answered for the **first time** (a new example the weekly kernels hadn't seen) is a
  warning.
- Every lane uploads what it accepted as an `oracle-records-<system>` artifact, so the answers
  can be applied and classified without the kernel.

Examples too many to render (grid points, edge cases) are still data: `role: test` examples
in the head's `examples.tsv`, tested and scanned like the rest.

## Long sweeps and the nightly

The scheduled `ci.yml` run (03:05 UTC) tests every package and all of combinatorics, split
across runners, and its `nightly-report` job files a rolling `nightly-fixup` issue on failure.
`nightly.yml` (04:05 UTC) builds once, and every job restores that build. Its `deep-tests-*`
jobs run the long sweeps under `DEEP_TESTS=1`: a package whose tests read it gets a filter in
one of those jobs. `deep-crosschecks` re-checks the whole combinatorics verdict snapshot on the
current engine in parts (`VERDICT_PART=i/16`). The standard run keeps fast fixed examples.

## Workflow files

- `ci.yml`: the gate, the preview and production deploy, and the scheduled full run.
- `nightly.yml`: deep sweeps, the oracle lanes, split checks, crosswalk links.
- `plausible.yml`: collection-kernel sampling, after a green `main` run of `ci.yml`, and deeply each night.
- `ce-main.yml`: the suite against compute-engine's `main`.
- `ce-release.yml`: opens the pinned-version bump pull request on each compute-engine release,
  never merged automatically.
- `tarball.yml`: nightly; packs every package, installs only the tarballs into a scratch app,
  and runs census's tests and the site build from it (`node tools/tarball-check/run.ts`).
  A failure files a rolling `nightly-fixup` issue; a green run closes it.
- `split-check.yml`: whether each pilot package builds and tests from its dependencies'
  tarballs alone (`tools/split-check`); on dispatch or a `split-check` label.
- `publish-core.yml`: publishes the core to GitHub Packages on a `core-v*` tag.
- `bench.yml` and `perf.yml`: nightly benchmarks and test-duration drift ([[Benchmarking]]).
- `preview-cleanup.yml`, `cache-cleanup.yml`: Cloudflare previews and PR caches.

## The nightly-fixup routine

At 06:15 UTC a routine reads these runs, files `CI failure: <workflow> › <job>` issues, and
opens fix PRs. It never merges.
