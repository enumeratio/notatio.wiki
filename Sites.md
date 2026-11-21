# Sites

Status: **built**. This repository builds one site, served at notatio.app. The catalogue's
pages for individual objects are a second site, enumeratio.dev, built from its own repository,
[enumeratio/enumeratio](https://github.com/enumeratio/enumeratio). How this repository's site
deploys is on [[CI and Deployment|CI-and-Deployment]].

## 1. Two sites, two repositories

| | notatio.app | enumeratio.dev |
| --- | --- | --- |
| Repository | this one, `web/` | `enumeratio/enumeratio` |
| What it is | The notebook over compute-engine and Epsil, and everything that documents the packages | The home of individual mathematical objects, one address each |
| Pages | `/reference/…` (every head, statistic and map, the components and formats), `/docs/<package>/…`, `/guide/`, `/explore/…`, `/bench/`, `/notebook/`, `/worksheet/`, `/playground/…`, `/schema/*.schema.json` | `/collection/<Collection>/<element>/<Property>…`, `/stat/<Name>`, `/map/<Name>`, `/sequence/<A-number>`, `/input/<expression>`, `/atlas` |
| Whose design | this wiki | `docs/site-map.md` in that repository |

- **A head's page is at notatio.app** (`/reference/symbol/<Head>`), whichever package declares
  it. An object's page (a collection, one element of it, the value of a statistic on it) is at
  enumeratio.dev.
- **The dependency runs one way.** enumeratio.dev is built with notatio: it installs the
  packages from a pinned commit of this repository, packed as tarballs (nothing is published to
  a registry), runs the kernel in the page, and draws with notatio's elements. Nothing here
  depends on it.
- **enumeratio.dev is about the mathematics** and does not say what computes it, beyond a link
  here. notatio.app is where compute-engine and Epsil are credited and explained.
- **Each site links the other absolutely.** A package's docs link this site as
  `https://notatio.app/…`, so a page reads the same on GitHub and on the site.
- A change in this repository reaches enumeratio.dev when that repository moves its pin.

## 2. What a URL promises

- **notatio.app.** `web/ledger.tsv` lists every URL pattern and every head name the site has
  published, and a test over the built site and its redirect rules fails when an entry neither
  resolves nor redirects. So renaming or retiring a head ships its redirect in the same change.
  Example ids are stable by rule ([[Examples as Data|Examples-as-Data]]). This is kept as
  hygiene; no public promise of permanence is made for notatio.app.
- **enumeratio.dev.** Permanence is that site's purpose: a route file lists every address, and
  from the day the site is announced a served address answers for good, with its page or a
  redirect. The rule and its test live in that repository.
- **The paths this site served at enumeratio.dev** until it moved carry no obligation and are
  not redirected. The site had not been announced.

## 3. Redirects

Redirects are 301 rules in a Cloudflare Pages `_redirects` file, generated at build
(`web/.vitepress/redirects.ts`) from the tables of moves, renames and retired stubs. Cloudflare
limits how many rules a project may have, so a family that moves takes one rule with a splat
and only a single head's move takes a rule of its own. A browser carries the `#fragment`
across a redirect, so example anchors survive.

## 4. Deployment

Two Cloudflare Pages projects, both classic Pages with production branch `main`:

| Project | Domain | Deployed by |
| --- | --- | --- |
| `notatio` | notatio.app | this repository's `ci.yml`, on merge to `main`; a preview per build |
| `enumeratio` | enumeratio.dev | `enumeratio/enumeratio`'s own workflow; production only when that repository's `DEPLOY_PRODUCTION` variable is `true` |

Creating a project and attaching a domain are done once, by hand, with the maintainer's
Cloudflare login; CI only deploys to a project that exists, with the token and account id the
repository holds. `wrangler pages project create` makes a Workers static-assets project unless
given `--force`, which makes a classic Pages project. wrangler has no command for a Pages
custom domain: that is set in the dashboard, under the project's custom domains.

## Open

- **Saved notebooks by link.** A notebook reached by a link is a published URL on notatio.app;
  what it promises is decided with that design.
- **Where the catalogue's reference pages belong in the long run.** Statistics and maps have
  reference pages here and concept pages (`/stat/<Name>`, `/map/<Name>`) on enumeratio.dev.
  Today each links the other; whether one becomes the only page is not decided.
- **`/playground/inspirations/`** holds pages about interfaces. Some of them are about
  mathematics and may sit better as guides.

An earlier plan split `web/` into two apps over a shared theme, one per domain, with the moved
families redirected. It was dropped on 2026-11-20 in favour of the separate repository; its
first two steps, the ledger and the `_redirects` file, are what §2 and §3 describe.
