# Agent changelog

One entry per session that changes the repository, **newest on top, directly below this
paragraph**. Sessions cannot see each other: this file is how the next one learns what this one
changed, broke, or could not verify. Start an entry with
`python3 .agents/tools/bundle.py new entry "<title>" --write`. The format reference is at the end
of the file.

---

## 2026-12-09 · s-115f49-ac52cb — agent-guides 0.0.44 to 0.0.45

**What.** The bundle in `.agents/` moved from 0.0.44 to 0.0.45, spliced from the home's tag on the branch `chore/agent-guides-0.0.45`; the splice removed no file. What a session here does differently: hooks never stop a session; the guard explains its questions in the owner's language; activation attempts every change and the repository may refuse one; `log_store` is optional; the gate comes in two tiers. `install-skills` brought the skills up to date; `proposals --prune` removed 0 proposals. The activation (the triage of the changes) is offered at the next session.

**Areas.** `.agents/`, `.claude/skills/`, `tools/audit.mjs`, this changelog.

**Why.** The home carried 0.0.45 to this machine's repositories; the owner runs the gate and the integration at the next session here.

**Architecture.** ✅ Complies: no code of this repository changed.

**Cards relied on, and the checks that ran.** none; `bundle.py verify`: 0.0.45 verified.

**Review.** none: release files and their generated copies.

**What went wrong.** The pre-commit gate failed `audit:doc-paths`: the new close skill names `meta/tracking/machines.md`, which this repository does not keep. Added it to `PATH_EXEMPT` in `tools/audit.mjs`, with its reason, as the other bundle-named paths are.

**What was left undone.** The activation of 0.0.45. `verify` still warns about the `AGENTS.md` rule on merging and pushing `main` (an older release's wording); it is the owner's rule to rewrite or keep.

## 2026-12-09 · s-115f49-029573 — agent-guides 0.0.43 to 0.0.44

**What.** The bundle in `.agents/` moved from 0.0.43 to 0.0.44, spliced from the home's tag onto the 0.0.43 branch (itself stacked on the 0.0.42 one), in a separate worktree; the splice removed no file. `install-skills` brought the skills up to date and added two, `activate` and `design`; the reviewer was copied to `.claude/agents/` again; `proposals --prune` had nothing to remove. `.claude/settings.json` gains `"sessionUrl": false` in `attribution`, so no session link is added to a commit or pull request. The 0.0.44 activation (hooks, triage) was not run: the next session offers it.

**Areas.** `.agents/`, `.claude/skills/`, `.claude/agents/`, `.claude/settings.json`.

**Why.** The home carried 0.0.44 to this machine's repositories.

**Architecture.** ✅ Complies: no code of this repository changed.

**Cards relied on, and the checks that ran.** none; `bundle.py verify`: 0.0.44 verified; `npm run gate` before the commit.

**Review.** none: release files and their generated copies.

**What was left undone.** *Committing* (AGENTS.md) still says the merge into `main` and the push wait for the user's word, narrower than the release (the agent merges after the gate and a review, and pushes); `verify` warns of it. It is left for the owner to rewrite or keep with `stale-allow: <reason>`; until then the 0.0.42, 0.0.43 and 0.0.44 branches are pushed and not merged.

## 2026-12-07 · s-115f49-a4f185 — agent-guides 0.0.42 to 0.0.43

**What.** The bundle in `.agents/` moved from 0.0.42 to 0.0.43, spliced from the home onto the 0.0.42 branch (not yet merged). What a session here does differently: the agent may push `main` itself, after the gate, the trailers and the privacy check, unless this repository's own rule keeps that push for the owner (the repository's own rule wins here); the guard, where it is wired, passes a plain push to `main`, asks before a forced one, a `--mirror`, a deletion of the remote `main` or a remote's `mirror`/`push` setting, and refuses it on a machine whose preferences hold `push_main = "owner"` (`bundle.py prefs`). The guard also reads comments, escapes, ANSI-C quotes and continued lines as bash does.

**Areas.** `.agents/`, `.claude/skills/`.

**Architecture.** No code of this repository changed; the guard and the skills are the bundle's.

**Why.** The owner asked for the agent to push `main`, as a per-machine preference with an opt-out, and for the release to be cut and carried to this machine's repositories; branch `chore/agent-guides-0.0.43`, pushed, not merged.

**Measured.** `bundle.py verify`: 0.0.43 verified; `install-skills --check`: current; the gate, `npm run gate`: exit 0.

## 2026-12-07 · s-115f49-e0e14a — agent-guides 0.0.40 to 0.0.42

**What.** The bundle in `.agents/` moved from 0.0.40 to 0.0.42 (0.0.41 included), spliced from the home with `release.py splice`; `install-skills` copied the bundle's skills, the new `prefs` among them. What a session here does differently: the guard (`bundle.py hook guard`, active only where the `ag-core` plugin is installed or the settings wire it) refuses a push to `main`, the flags that skip git hooks, discarding uncommitted work, a recursive removal outside the repository and reading or uploading secrets, and asks before a Bash write to a guard or to the settings; the owner's languages are stored with `bundle.py prefs` and stated at the session start, and this repository's documentation language is now `[language] documentation = "en"` in `carrier.toml`, as its instructions already said; the `close` skill lets the agent merge into `main` after the gate and a review unless the repository's own rule keeps merging for the owner (the repository's own rule wins here); the push of `main` stays the owner's. `proposals --prune` removed 0 proposals the home had received.

**Areas.** `.agents/`, `.claude/skills/`, `.agents/carrier.toml` (`[language]`).

**Why.** The owner asked for the release to be carried to this machine's repositories in a meta-session; branch `chore/agent-guides-0.0.42` from `origin/main`, pushed, not merged.

**Review.** A read-only review of this repository's own rules against the release, before the splice. `AGENTS.md` points twice to `.claude/skills/close/LOCAL.md`, which does not exist; and its rule to talk to the user in Spanish now meets the stored conversation preference, which the `prefs` skill says wins (the repository's rule still wins for documentation).

**What was left undone.** Installing the `ag-core` plugin here, which is what turns on the guard and the automatic hooks, is the owner's choice.

**Measured.** `bundle.py verify`: 0.0.42 verified; `install-skills --check`: current; the gate, `npm run gate`: exit 0 (98 record ids in 3 files: 35 defined, 63 cited, 0 of the first scheme; 0 errors, 0 warnings).

## 2026-12-01 · s-115f49-3f0e79 — Update agent-guides from 0.0.35 to 0.0.40

**What.** `.agents/` from 0.0.35 to 0.0.40 (`release.py splice`, 140 files, nothing removed; `proposals --prune` removed 0). `install-skills` installed `brief`, `edit-docs`, `lanes` and `plan` and refreshed `close`, `decision-review`, `next` and `user-walk`; `knowledge-reviewer.md` was copied from `.agents/agents/` to `.claude/agents/`. For this repository: the reviewer finds its cards with `bundle.py lookup` instead of reading the index; `plan` takes a turn that asks for a plan and runs the `decision-review` round as its step 0; the harvest commits only what it wrote; a decision taken because it was reversible ends its Why with `reverse:`.

**Areas.** `.agents/`, `.claude/skills/`, `.claude/agents/`, `tools/audit.mjs` (`doc-paths` exempts `method/templates/plan.md` and `method/topics/documentation.md`, which the installed close and edit-docs skills name and which live in the bundle, not at the root), this log.

**Why.** Keep the repository on the bundle's current release; worked on branch `chore/agent-guides-0.0.40`, cut from `chore/agent-guides-0.0.35` (which already contains `origin/main`), merged by the owner.

**Architecture.** ✅ Complies. The new skills carry no LOCAL.md; where their words differ from `AGENTS.md`, `AGENTS.md` wins. The knowledge row of the documents table was not touched: the gate passes and it already names the reviewer.

**Cards relied on, and the checks that ran.** none.

**Review.** none.

**What went wrong on the way.** The first `npm run gate` failed `audit:doc-paths`: the installed close and edit-docs skills name two files that live under `.agents/method/`. The same two exemptions as for the 0.0.35 update were added to `tools/audit.mjs`.

**What was left undone.** No merge. `brief`, `edit-docs`, `lanes` and `plan` are installed as shipped, with no LOCAL.md.

**Measured.** `bundle.py verify`: 0.0.40 verified; `npm run gate` in the worktree: 0 failures, 1 advisory that predates this change (`projects.json[9]` has `color`), exit 0. `npm run check` not run (no install, and no source under `src/` changed).

**Learned.** Nothing new. Captured: 0 learnings, 0 frictions. Nothing needs you.

## 2026-11-25 · s-115f49-b992a2 — Update agent-guides from 0.0.34 to 0.0.35

**What.** `.agents/` from 0.0.34 to 0.0.35 (`release.py splice`, 130 files, nothing removed; `proposals --prune` removed 0). `install-skills` refreshed `close` and installed `decision-review`, `next` and `user-walk`. For this repository: the close pushes in a command of its own; harvest notes have fixed sections and list frontiers first; `privacy` no longer fails on a unit after a number, technical debt, a working-copy checkout, a release number after release/requires/cuts with no package name before it, a digits-only hash in a code span, a repeat count in braces or an allowance in a table cell.

**Areas.** `.agents/`, `.claude/skills/`, `tools/audit.mjs` (`doc-paths` exempts `skills/README.md` and `knowledge/INDEX.md`, which the installed next skill names and which live in the bundle, not at the root), this log.

**Why.** Keep the repository on the bundle's current release; worked on branch `chore/agent-guides-0.0.35`, merged by the owner.

**Architecture.** ✅ Complies.

**Cards relied on, and the checks that ran.** none.

**Review.** none.

**What went wrong on the way.** Nothing.

**What was left undone.** No push, no merge.

**Measured.** `bundle.py verify`: 0.0.35 verified; `npm run gate`: see the commit.

**Learned.** Nothing new. Captured: 0 learnings, 0 frictions. Nothing needs you.

## 2026-11-25 · s-115f49-9ec9f2 — Update agent-guides from 0.0.26 to 0.0.34

**What.** `.agents/` from 0.0.26 to 0.0.34 (`release.py splice`, 130 files; `knowledge/areas/behaviour.md`
and `evidence.md` removed, linked from no file of this repository). The installed close skill
refreshed (`bundle.py install-skills close`), with the two kinds of pause: one asked with time
finishes the step and writes the hand-off, an immediate one writes only what would be lost and stops.
`.claude/agents/knowledge-reviewer.md` copied from the release. `harvested_gaps` now names what was
not read (`2026-10-05..2026-11-24: transcripts`): `verify` refuses an unlabelled span that reaches
`harvested_through`, and the harvest that wrote it read the records but not the transcripts.
`.claude/settings.json` sets `attribution` to empty `commit` and `pr`, which `check-local` asks for
since 0.0.31. `tools/audit.mjs` exempts `docs-map.toml` in `doc-paths`: the close skill names it only
where a repository keeps one. The five proposals 0.0.34 lists as received are pruned in the commit
after the harvest commit (`bundle.py proposals --prune`).

**Areas.** `.agents/`, `.claude/skills/close/`, `.claude/agents/`, `.claude/settings.json`, `tools/audit.mjs`.

**Why.** Keep the repository on the bundle's current release; the harvest of 2026-11-24 was taken in by 0.0.34.

**Architecture.** ✅ Complies.

**Cards relied on, and the checks that ran.** none.

**Review.** none.

**What went wrong on the way.** The harvest proposals could not be committed first: the pre-commit hook
runs the gate on the staged copy, whose `.agents/` was still 0.0.26 and refused `harvested_gaps`, a key
the previous commit had already written. The update is committed first and the harvest after it. One
attempt chained the commit on the gate through `| tail`; the hook refused the commit, so nothing landed.

**What was left undone.** 0.0.29 asks a carrier to migrate its decisions log to the Status column and to run
`bundle.py decisions` in its gate; `npm run gate` does not run it. The skills `decision-review`, `user-walk`
and `next` (since 0.0.27 and 0.0.31) are not installed here: only `close` is. Both wait for the owner.

**Not verified.** `npm run check` (build, tests) was not run: the gate selection is `npm run gate`.

## 2026-10-05 · s-115f49-e52a39 — Hide the blog, SEO with the address, lighter images and stylesheet

**What.** Reviewed the roadmap with the owner and acted on the answers to the plan's phase 7 and
the work that did not need them, one commit each: the blog is hidden while no post is published
(its routes, prerendered post pages and menu item exist only while one is; the test post is
unpublished); canonical URLs, `og:url`, `sitemap.xml`, `robots.txt` and a schema.org `ProfilePage`
on `/about`, from the address `www.fadiaz.cl`; project images as WebP at 600 pixels with their
dimensions; only the parts of Bootstrap the templates use. A fix to `audit:routes`, which could not
read a route object holding `data: { ... }`. Then, after the merge and the zip the owner deployed by
hand: a plan for the rest of the roadmap (`docs/plans/2026-10-05-roadmap-continuation.md`),
`tools/check-live.mjs` (the deployed site against the build's promises; `tools/serve.mjs` now
redirects a trailing slash as the host does), `tools/screenshots.mjs --compare` (pixel by pixel
against a baseline, with three interactive states), and the dependencies: two unused Angular
packages out, Bootstrap 5.3.8, marked 18.1. Last, the deferred `noindex` fix: `blog/:slug` matches only
a published post's slug, so an unknown slug is the `noindex` not-found page with no canonical.
After the close, at the owner's word: the site is `www.fadiaz.cl` only (no bare-domain check), and
`tools/export.mjs`, the build as a folder to upload in the dashboard with pages as `<route>.html`
(0 failures on the local preview; on Cloudflare not yet checked). Then the owner deployed `main`
with `wrangler`, and `check-live` on `https://www.fadiaz.cl` reported 0 failures.

**Areas.** `src/app/`, `src/content/`, `src/assets/img/`, `src/bootstrap.scss`, `angular.json`,
`blog/`, `tools/` (audit, check-site, postbuild, serve, screenshots, and the new check-live and export),
`package.json`, `AGENTS.md`, `README.md`, `docs/` (a new plan, `docs/plans/2026-10-05-roadmap-continuation.md`),
`.claude/skills/troubleshoot-site/`, `.claude/skills/verify/`.

**Why.** The owner asked to review the roadmap and evaluate how to continue, then answered: own
domain, `www.fadiaz.cl`; hide the blog until a real post exists, deferring the `noindex` fix until
then; no contact link beyond the social ones; and, meanwhile, the images (a one-time conversion, no
dependency), the `noindex` fix (deferred by the blog answer) and trimming Bootstrap. Then: a zip to
upload by hand and a merge; "continue with the roadmap and make a plan" (merge and push it, no
Dependabot, Bootstrap 5.3; the owner had deployed the zip); "continue with the next phase"; and the
close, with everything pushed to `main`.

**Rulings taken on the owner's behalf** (from the plans' ledgers). WebP only, not AVIF. The blog
hidden by making its routes depend on a published post, so it returns by itself. Bootstrap's
dark-mode variables off (`$enable-dark-mode: false`). devicon held at 2.15.1. Phase 6's `noindex`
fix done before a real post exists, on "continue with the next phase". `tools/serve.mjs` made to
redirect a trailing slash, so the preview behaves as the host.

**Architecture.** ✅ Complies. New decisions d-115f49-fb5f23 (the blog is routed only while a post
is published) and d-115f49-a0fe6e (the site's address). The address is content, in
`src/content/site.json` with its model and `DATA` row, read by the title strategy and by the tools.

**Cards relied on, and the checks that ran.** `a-check-must-be-seen-to-fail`: the blog-hiding tests
(red against a stub and against routes forced on), the SEO tests (three red before the code),
`check-site`'s new checks (five planted canonical and sitemap faults, then five images without
dimensions), `audit:routes` after its fix (a planted broken link), and the screenshot comparer (a
planted different image) were each seen red. `derived-copy-goes-stale-silently`: `sitemap.xml` and
`robots.txt` are written by the build into `dist`, never tracked. `npm run check` passed after every
step; `npm run gate` before every commit.

**Review.** At the close, a delegated reviewer in a fresh context, read-only, over `d5970ab..main`
(16 commits): it ran the gate, the tests, the build, `check-site`, the budget, axe and `check-live`
on a local preview, and compared every class the templates use with the trimmed stylesheet. No
blocker. Should-fix, both fixed: `audit:routes` accepted a link to an unpublished post (now it reads
the front matter; a link to `/blog` while it is hidden stays unseen, written in `AGENTS.md`); the
committed roadmap's *Where we are* contradicted its own items. Nits, fixed: the preview server
redirected `//about/` to another host and redirected files; the post page's unreachable
not-found branch; stale counts and a garbled line in this entry; two counts in the roadmap. It did
not check the live site or the visual effect of Bootstrap 5.3 (the comparison did). A second
delegated review, fresh and read-only, of the three commits after the close (www-only, the export):
no blocker. Should-fix, both fixed: the README and the script stated as fact that the host serves
`<route>.html` at `/route` (it is Cloudflare's documentation, and the preview serves both layouts
alike, so the local check cannot show it); the export could drop the 404 page silently if `404.html`
were missing. Nits fixed: refusals for an output inside the build and for a page that is both
`<route>.html` and `<route>/index.html`; the changelog's *Areas*. Each refusal was run. A third,
of the commit recording the `wrangler` deploy: its claims held (the live hashes, `check-live` 0
failures); should-fix, fixed: four statements elsewhere still said the site was undeployed or
failing (this entry's *What was left undone*, `README.md`'s *Deploy*, the plan's ledger), and the
roadmap's owner list missed the devicon choice.

**What went wrong on the way.**
- Twice the gate was chained through a pipe (`| tail`, `| grep`), which hides its exit status; the
  pre-commit hook ran it on the staged copy each time, and it passed.
- `audit:routes` stopped seeing `/about` once its route held `data: { profilePage: true }`: the
  parser matched only brace-free objects (the not-found routes had gone unseen the same way). Fixed
  in its own commit.
- Splitting that fix from the SEO commit: the gate reads the working tree, where the new
  `site.json` was untracked, so `audit:doc-paths` refused; `git stash --keep-index
  --include-untracked` let the gate see exactly the staged commit.
- `check-live`'s first run went to production instead of the local preview: its argument parsing
  skipped index 0 when `--apex` was absent. It only read the public site; fixed before the next run.
- The screenshot comparison's menu shot first differed by 1600 pixels between two identical runs:
  a .15 s button transition. A wait fixed it, and two runs then gave 0.
- devicon 2.17 failed the build (no `mysql-plain`); held at 2.15.1.
- Small ones: two `open()` calls in one test reconfigured a used TestBed; a spec's import `site`
  collided with a local `site`; the shell did not split `$r` into `cwebp` arguments.

**What was left undone.** Nothing on the live site: after the owner's `wrangler` deploy, `check-live`
reports 0 failures (the trailing-slash redirects came from the earlier dashboard upload; the bare
domain is not part of the site). devicon held at 2.15.1 (its 2.17 drops the
MySQL icon). Dependabot dropped by the owner. The projects' text (the owner's). Sass 3 will remove
the `@import` Bootstrap 5 is written with; its deprecation is silenced in `angular.json` (i-115f49-636a4f).

**Deviation from the plan.** WebP only, not AVIF: one file per image and a plain `<img>`, no
`<picture>`; every current browser decodes WebP. Reversible in minutes.

**Not verified.** Google's Rich Results Test on the `ProfilePage` (it needs the site
online). The blog with a published post was checked once, on a build not committed (all 30 tests,
`check-site`, axe, budget); in the committed state 3 content tests skip while no post is published.
Screenshot states not covered by the comparison: keyboard focus, a selected project filter.

**Measured.** Local build, `tools/measure.mjs` and the Angular build's table, 2026-10-05:
`/project` first visit 1705 → 252 KiB; `/` 190 → 174 KiB; stylesheet 196.5 → 68 kB raw (20.8 →
8.1 kB estimated transfer); initial bundle 524 → 397 kB. At the close: 27 tests passed, 3 skipped; `check-site`
5 pages, 60 links, 0 broken; axe 0 violations. With Bootstrap 5.3: `/` 176 KiB, `/project` 254 KiB,
stylesheet 75.8 kB raw. `check-live` against `https://www.fadiaz.cl`: 3 failures, listed above.

**Learned.** General: a gate piped into `tail` or `grep` reports the pipe's status, not its own;
chain it bare. General: comparing screenshots pixel by pixel, after showing the capture is
deterministic and the comparer sees a planted difference, turns "looks the same" into a measurement.
Local: the stash procedure for a commit whose gate must not see later untracked files, here.
General: a dashboard upload of a static build skips the deploy tool's configuration; check routing
on the live site, not only the files. Captured: 3 learnings, 6 frictions (gate behind a pipe, 2;
gate reads the working tree, 1; shell word splitting, 1; transition caught mid-way in a screenshot,
1; a check's default target was production, 1). Counted at the close with `bundle.py count`: the
gate behind a pipe, 3 times this session and in no earlier entry, is i-115f49-3ae189 (fixed in
`AGENTS.md`); serving the build by hand to run `check-live` on it, 3 times, is i-115f49-c2d67a
(planned). Waiting on the owner: a `wrangler deploy`, the bare domain, the projects' text, the devicon icon.

## 2026-10-05 · s-115f49-187eff — Optimise the static build and update Angular to 22

**What.** Executed `docs/plans/2026-10-05-site-update.md`, phases 1 to 6: a measured baseline; the
request diet (inline SVG icons generated from the icon packages, content compiled into the bundle,
a native menu instead of ng-bootstrap, the font served from the site, posts converted at build time
instead of Scully); Angular 15 to 22 by `ng update`, the application builder, standalone, zoneless,
static prerendering with `@angular/ssr`; a Vitest suite; `npm run check` in CI (tests, build, link
and fragment check of the built HTML, request budget, console and CSP errors, axe); Cloudflare
static-assets configuration with a CSP, and Docker and nginx removed; accessibility and SEO fixes.

**Areas.** `src/`, `tools/`, `public/`, `wrangler.jsonc`, `angular.json`, `package.json`,
`tsconfig*.json`, `.nvmrc`, `.github/workflows/ci.yml`, `.vscode/launch.json`, `AGENTS.md`,
`README.md`, `docs/`, `.claude/skills/`.

**Why.** The owner asked to optimise the static build for the fewest requests per page, because of
Cloudflare's free plan, and for a plan to improve and complete the site; then: the goal is speed and
a static site, follow every step in the order chosen, use the npm already on the machine. The free
plan turned out not to charge static requests (read first-hand), so the diet is for speed.

**Architecture.** ✅ Complies. d-115f49-908ed6 held (Angular); new decisions d-115f49-7d644b (the
built-site check) and d-115f49-314943 (hosting).

**Cards relied on, and the checks that ran.** `a-check-must-be-seen-to-fail`: the content typing
(a removed field failed the build), the `isHome` regression test (failed against the old code),
`tools/check-site.mjs` (three planted breaks), the CSP check (a planted inline script) and
`tools/a11y.mjs` (two planted violations) were each seen red. `derived-copy-goes-stale-silently`:
the generated icons and posts are untracked and regenerated before every build, serve and test.
`unrunnable-system-moves-the-gate`: no longer applies; the site builds and runs here, and the gate
gained the built-site level.

**Review.** At the close, in a fresh context (a delegated reviewer, read-only; a clean `npm ci`
and build in a worktree, the CSP hashes recomputed, planted CSP and link faults, the 404 flow). No
blocker. Should-fix, all fixed before the merge: the `verify` skill and `AGENTS.md` still said the
built output was unchecked; the CI file's header said it installed nothing; `wrangler` was used
unpinned. Nits fixed: the `npm test` command line, `*ngIf` in a standard, the generated-files
decision's wording, the home page's `/blog#` link. Deferred to the roadmap: `_headers` merge
semantics and 404-response headers on Cloudflare, `noindex` lost on a client-side unknown slug,
`srcset` and entities unread by `check-site`, the bundle-size warning.

**What went wrong on the way.**
- The new menu exposed a latent bug: `HeaderService.isHome()` gave late subscribers the home
  page's value. Fixed with its own regression test.
- The first icon pass broke one icon, whose content name carried an extra `colored` word, and made
  the icon circles 75 px tall. Both were caught by measuring the boxes in a browser.
- `<a>` links in a flex row wrapped their arrow on phones, where the old `<button>`s had not; the
  screenshot caught it.
- Probes read the DOM right after a click, and zoneless renders a tick later. Two false failures
  ("Escape does not close") were cleared by waiting.
- Three tool hiccups:
  - `npm run build`'s grep missed Angular 17's new casing.
  - A JSON loader choked on a commented `tsconfig`.
  - The `_headers` placeholder was first replaced inside its own comment.
- Two doc paths went stale twice (`404.html`, a renamed script); `audit:doc-paths` refused the
  commit both times.

**What was left undone.** Phase 7 (content) and the domain-dependent SEO wait on the owner. The
deploy is configured, not done. Project images are still PNG. Bootstrap is untrimmed. Dependabot is
not set up. A committed screenshot script (i-115f49-03e2ea).

**Not verified.** Anything on Cloudflare: whether its build image provides Node 26, whether Workers
Builds waits for GitHub checks, how a repeat visit caches. The new CI job ran on the merge to `main` and passed, both jobs.

**Measured.** First visit, own requests besides images: 22 → 4 on `/`, 4 on every page; third-party
requests 1 → 0; `/` 190 KiB compressed. Script 106 kB and stylesheet 28 kB compressed. 20 tests;
`check-site` 88 internal links, 0 broken; axe 0 violations at two widths.

**Learned.** General: before optimising for a provider's limits, read the provider's billing page;
the premise here (free-plan request counts) did not hold for static assets, and the work changed
from cost to speed. General: an end-to-end probe of a zoneless app must wait for the DOM, not read
it right after the event. Local: the screenshot procedure, repeated more than ten times, is
i-115f49-03e2ea. Captured: 2 learnings, 5 frictions (scratch screenshot scripts, >10; output
format greps, 1; JSONC parsing, 1; placeholder in a comment, 1; zoneless timing in probes, 2).
Waiting on the owner: the domain, the content questions, the deploy.

## 2026-10-05 · s-115f49-818e9f — Finish the bootstrap checklist and delete ANGULAR.md

**What.** Walked the method's bootstrap checklist and added what was missing: the
`troubleshoot-site` skill, built from the git history and the code; the *What changed → what must
move* table and the engineering standards in `AGENTS.md`; and, in the roadmap, that the deploy does
not ship before the built-site check. Deleted `ANGULAR.md`, the Angular CLI's boilerplate, which
repeated `README.md` and described an e2e command that does not exist.

**Areas.** `AGENTS.md`, `.claude/skills/troubleshoot-site/`, `docs/roadmap.md`, `ANGULAR.md`.

**Why.** The owner approved deleting `ANGULAR.md` and asked to finish the bootstrap if anything was
missing.

**Architecture.** ✅ Complies.

**Cards relied on, and the checks that ran.** `unrunnable-system-moves-the-gate`: the ship-blocking
check for the invisible bug class cannot run until the site builds, so it is a precondition of the
deploy item rather than a check written now. `npm run gate` passed.

**Review.** none.

**What was left undone.** From the checklist: the ship-blocking check on the built output
(i-115f49-e325d4, needs a build); `.editorconfig` alignment waits for a linter, which arrives with
i-115f49-8c7fbe; the standards on navigation as `<a>` and `alt` text are unenforced
(i-115f49-636a4f).

**Not verified.** The troubleshooting entries marked ASSUMPTION were reasoned, not reproduced.

**Learned.** Captured: 0 learnings, 0 frictions. Nothing needs you.

## 2026-10-05 · s-115f49-aa8e47 — Keep Angular and set Astro aside

**What.** Recorded the owner's decision to keep Angular without Astro for now: i-115f49-a26e87 is
blocked outside until the owner asks again, and d-115f49-908ed6 says so.

**Areas.** `docs/roadmap.md`, `docs/decisions.md`.

**Why.** The owner answered the open question from s-115f49-bc5070 after asking what Astro is.

**Architecture.** ✅ Complies.

**Cards relied on, and the checks that ran.** none.

**Review.** none.

**Learned.** Captured: 0 learnings, 0 frictions. Nothing needs you.

## 2026-10-05 · s-115f49-bc5070 — Bootstrap the agent-guides method and the CI gate

**What.** Installed the agent-guides bundle 0.0.26 (carrier `r-115f49`) and wrote the instruction
system: `AGENTS.md` as the single source with `CLAUDE.md` importing it, `docs/` (decisions,
references, roadmap, architecture), four dated research files, the `verify` and `state-review`
skills plus the bundle's `close`, the `knowledge-reviewer` subagent, permissions, and
`tools/audit.mjs` behind `npm run gate`, with git hooks for the gate and the single-author rule.
Roadmap item i-115f49-679bb3: CI runs the gate on every push, and the files Scully generates are no
longer tracked. The `Project` model now marks `sourceUrl` and `previewUrl` optional, as the data and
the template already treated them.

**Areas.** `.agents/`, `.claude/`, `.githooks/`, `.github/workflows/`, `docs/`, `tools/`,
`AGENTS.md`, `CLAUDE.md`, `README.md`, `.nvmrc`, `.gitignore`, `package.json`,
`src/app/core/models/project.ts`, `.scully/` and `src/assets/scully-routes.json` (untracked).

**Why.** The owner asked to initialise `.agents` from agents-knowledge, then to include the
bootstrap and roadmap item 1 in this session, and to update the site in a later one: Angular is
updated (d-115f49-908ed6), Analog and Astro become roadmap items.

**Architecture.** ✅ Complies. The model change aligns the type with the data and the template's
`*ngIf` guards; no behaviour changes.

**Cards relied on, and the checks that ran.** `a-check-must-be-seen-to-fail`: each of the 7 audit
checks was planted with one violation in a scratch copy and each failed with exactly one finding of
its own; the commit-msg hook refused a commit with a trailer, and the pre-commit hook refused one with
a red gate. `derived-copy-goes-stale-silently`: the tracked routes list was a derived copy served in
place of the router, and it had regressed a route rename; it is untracked (d-115f49-9700ab).
`unrunnable-system-moves-the-gate`: the code cannot be built here, so the gate names what it does not
see (`AGENTS.md` §Verification).

**Review.** At the close, in a fresh context (a delegated reviewer, read-only, faults planted in a
scratch clone), over everything but `.agents/` and `docs/research/`. No blocker. Should-fix, all
fixed in this session and each re-planted to fail: `audit:routes` read commented routes, children
at the wrong level and redirects without their target, accepted any blog slug, and missed
single-quoted, bound-literal, double-quoted `*Path:`, internal `href` and post links;
`audit:doc-paths` skipped anchors, markdown links and some extensions; the interface parser took one
field per line; the pre-commit hook gated the disk, not the index (it now gates a copy of the index: seen to refuse a fault present only in the index, and to pass one present only on disk); the single-author rule had no
check outside the hook; the roadmap's Node ranges were wrong. Deferred, in the roadmap: fragments
are checked against every template, not the linked page; nested fields are not checked; the
settings deny paths' anchoring is unverified and shell writes are not covered. Nits fixed: CRLF
front matter, the Node floor of the audit, two `git` allows that could write a file.

**What went wrong on the way.** The first gate run failed on a path `AGENTS.md` named that does not
exist (a skill's `LOCAL.md`), caught by `audit:doc-paths`. Running a command stored in a shell
variable failed in zsh, which does not split words, three times in this session; a function worked. The
first commit swept in deletions already staged for another commit; it was split before any push.
A commit with a pathspec ran the pre-commit hook against a temporary index, and the gate failed on
it. The audit as first written passed 13 planted faults the review found: the plant-and-watch at
the time had seeded one fault per check, which proves a check can fail, not that it sees every form.
The roadmap stated Angular's Node ranges from the relayed research; npm's `engines` disagreed.

**What was left undone.** The build and the unit tests are not in the gate: they need Node 18 and an
install, and the specs fail by reading (i-115f49-8c7fbe). Whether to delete `ANGULAR.md`, the CLI's
boilerplate, is open with the owner. The stray top-level `color` in one project entry stays: it is
the owner's content (i-115f49-d63585). Which Astro option the owner means is open (i-115f49-a26e87).

**Not verified.** The `Project` change was not compiled: nothing was installed or built. That Scully
regenerates `.scully/` and its routes list on every build, so untracking them breaks no build, is an
ASSUMPTION until the next build. The CI workflow ran once, on the push of this session's work, and passed. That the `./` path
form in `.claude/settings.json` deny rules resolves from the repository root is an ASSUMPTION. That
`setup-node` reads a bare `18` from `.nvmrc` is an ASSUMPTION.

**Measured.** Review plants: 13 of 13 false greens fail after the fixes; an unchanged tree and a
CRLF post give 0 failures. First audit run, before any document existed: 16 failures in 3 checks. 12 were real
data-contract violations (all 12 project entries lacked a field the `Project` interface declared
required), 2 were tracked generated files, and 2 were the missing instruction documents. Routes and
fragments: 0 violations in the sources. Planted violations: 7 of 7 checks fired.

**Learned.** General: a field the template guards with a presence check but the type declares
required is a type that lies, and a fetch typed by cast hides it until something compares the data
with the declared type. General, second: one planted fault per check proves the check can go red, not that it covers the
forms the rule names; plant one per form the documentation promises. Local: routed into `audit:data`
and the `Project` model, and into the review plants above. Captured: 2 learnings, 4 frictions (shell
word splitting, 3 in this session; a commit sweeping staged files, 1; a pathspec commit gating a
temporary index, 1; a skill installed mid-session not loadable until the next, 1). Two questions wait
on the owner: the Astro option (i-115f49-a26e87) and `ANGULAR.md`.

## Format reference

Each entry: `## YYYY-MM-DD · s-<repo6>-<content6> — <title>`, then **What**, **Areas**, **Why**,
**Architecture** (✅ complies · ⚠️ deviation · REVIEW), **Cards relied on, and the checks that
ran**, **Review**, **What went wrong on the way**, **What was left undone**, **Deviation from the
plan**, **Not verified**, **Measured**, **Learned** (ending with `Captured: N learnings, M
frictions (…). Nothing needs you.`). The full format is `.agents/method/prompt-context.md`,
artifact 5.
