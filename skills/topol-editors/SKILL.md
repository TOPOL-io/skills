---
name: topol-editors
description: 'Integrate, extend or upgrade the Topol Email Editor and Landing Page Editor in a host app. Surveys the repo first (no integration, `@topol.io/editor*` 0.x such as 0.3.0, a `1.0.0` prerelease, stable 1.x, or the plain script-tag loader), then follows the matching playbook: first-time integration on the 1.x npm packages; adding the Landing Page Editor, including to an app on 0.3.0 that must move to 1.x first; upgrading npm 0.x to 1.x (Email Editor v3 to v4); upgrading a script-tag `TopolPlugin.init` page to the v4 loader; adding nonce authentication (`getNonce`) or Topol Cloud. Use when the user wants to add, embed or set up a Topol editor or email / landing page builder, to upgrade or migrate Topol packages, to port `TopolPlugin` / `TopolEditor` code, or hits "Editor v4 requires { config: ... }", `TopolPlugin` undefined, "has no exported member" for `TopolPlugin` / `TopolEditor` / `ITopolOptions`, callbacks that stopped firing, or Svelte `on:` events that stopped working after a Topol bump.'
---

# Topol editors: integrate, add the Landing Page Editor, upgrade

One skill covers every Topol editor task. What the repo already contains decides
the work, so survey it first, pick the route from the table, tell the user what
you found, then follow that one playbook. Do not write Topol code from memory:
older docs, blog posts and prereleases show APIs that no longer exist.

## Versions

| Integration | Email Editor | Landing Page Editor |
| --- | --- | --- |
| npm `@topol.io/editor*` **1.x** (`^1`, the `latest` dist-tag) | v4 | v1 |
| npm `@topol.io/editor*` **0.x** (almost always `0.3.0`) | v3 | not available |
| npm `1.0.0-alpha.*` / `2.0.0-alpha.*` prereleases | v3 or v4, depending on the build | early shapes |
| Script tag `v3.email-assets.topol.io/loader/build.js` (`TopolPlugin.init`) | v3 | — |
| Script tag `v4.email-assets.topol.io/loader/build.js` (`TopolEmailEditor`) | v4 | — |
| Script tag `v1.page-assets.topol.io/loader/build.js` (`LandingPageEditor`) | — | v1 |

The target is always npm `^1` or the v4 / v1 loaders. The Landing Page Editor
exists only there: an app on 0.x has to move to 1.x before it can use it, and
1.x changes the Email Editor API in the same package.

## 1. Survey the repo

Run this before anything else, whatever the request says:

```sh
grep -rnE "@topol\.io/editor|TopolPlugin|TopolEditor|TopolEmailEditor|EmailEditor|LandingPageEditor|email-assets\.topol\.io|page-assets\.topol\.io|topol-lpe\.js|TOPOL_OPTIONS" . \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git --exclude-dir=vendor \
  --exclude=package-lock.json --exclude=yarn.lock --exclude=pnpm-lock.yaml --exclude=bun.lock
npm ls @topol.io/editor @topol.io/editor-react @topol.io/editor-vue @topol.io/editor-svelte 2>/dev/null
```

Search server-rendered templates too (Blade, Twig, ERB, Razor, …); script-tag
integrations are often configured there. Record:

- **npm packages**: each `@topol.io/editor*` dependency and its *installed*
  version (lockfile or `npm ls`, not only the range in `package.json`).
- **Script tags**: which loader URLs the app's own HTML or templates insert.
- **Editors in use**: Email Editor, Landing Page Editor, or none.
- **App**: framework and its major version, package manager (from the
  lockfile), SSR, React StrictMode, and whether the repo contains a server
  you can add a route to.

A monorepo can hold several integrations in different states. Treat each one
separately.

Hits in documentation, blog posts and code samples that the app displays as
text (a marketing page showing `TopolPlugin.init(TOPOL_OPTIONS)`) are content,
not an integration. Leave them out of the survey and do not edit them; if they
show an outdated API, mention it in the report.

## 2. Pick the route

| The repo has | The user wants | Follow |
| --- | --- | --- |
| No Topol integration | An editor (Email, Landing Page, or both) | `references/integrate.md` |
| npm stable 1.x | Another editor or screen | `references/integrate.md` from step 3; install only what is missing (a Svelte app needs the core package for the Landing Page Editor) |
| npm stable 1.x | An upgrade | Nothing to migrate. Say so; offer nonce authentication (section 4) if `getNonce` is missing |
| npm 0.x | An upgrade | `references/upgrade-npm.md` |
| npm 0.x | The Landing Page Editor | `references/landing-page-editor.md`. It needs the 1.x packages, so the Email Editor code is migrated first |
| npm `1.0.0-alpha.*` / `2.0.0-alpha.*` | Anything | `references/prereleases.md` first: it moves the app to stable 1.x. Then the row for stable 1.x |
| Script tag v3 (`TopolPlugin.init`) | An upgrade | `references/upgrade-script-tag.md` |
| Script tag v3 | The Landing Page Editor | `references/landing-page-editor.md`. The Email Editor page can stay as it is |
| Script tag v4 | The Landing Page Editor | `references/landing-page-editor.md` → *Next to a script-tag Email Editor* |
| Stable 1.x or script tag v4 | Nonce authentication | Section 4, then `references/nonce-and-cloud.md` |
| Stable 1.x or script tag v4 | Topol Cloud | `references/nonce-and-cloud.md` → *Topol Cloud* (Email Editor only; needs nonce authentication) |
| npm 0.x, a prerelease, or script tag v3 | Nonce authentication or Topol Cloud | Both exist only in Email Editor v4. The upgrade row for that state comes first; say so and wait for a go-ahead |
| npm and script tag together | Either | Each integration on its own row |

When the request names a direction but not a target ("update Topol", "fix the
editor"), the state picks it: 0.x, a prerelease or the v3 loader means an
upgrade.

### No goal given: offer the options

When the skill is invoked on its own (`/topol-editors` with no request, or
"what can I do with Topol here?"), do not guess and do not edit. Survey, report
what you found in two or three lines, then offer the options that fit that
state, recommended one first, and wait for the choice. Use the agent's question
tool when it has one; otherwise a short numbered list.

| The repo has | Offer |
| --- | --- |
| No Topol integration | Add the Email Editor · Add the Landing Page Editor · Add both |
| npm 0.x | Upgrade to 1.x with nonce authentication (recommended) · Upgrade to 1.x only · Add the Landing Page Editor, which includes the upgrade |
| npm prerelease | Move to stable 1.x (recommended) · The same, then add the Landing Page Editor |
| npm stable 1.x | Add the editor the app does not have yet · Add nonce authentication, when `getNonce` is missing · Enable Topol Cloud |
| Script tag v3 | Upgrade the Email Editor to v4 with nonce authentication (recommended) · Upgrade to v4 only · Add the Landing Page Editor, leaving the Email Editor as it is |
| Script tag v4 | Add the Landing Page Editor · Add nonce authentication, when `getNonce` is missing |

New editors come with nonce authentication by default (section 4); for a
statically hosted app, drop the nonce variants and say why. Leave out an
option that is already done (an app with both editors is not offered a second
one). Give each option one line on what it involves in this repo: the files it
touches, and whether it needs a backend or a product decision.

## 3. Tell the user before editing

Report in a few lines: what you found (packages and versions, loaders, files),
the route, and what it will touch. Then:

- **The route is exactly what was asked** (integrate into an app with no
  Topol code; upgrade when asked to upgrade): continue with that work. A
  nonce authentication stage the user did not ask for is announced here and
  confirmed later (section 4).
- **The route includes work the user did not ask for**: wait for a go-ahead.
  The usual case is the Landing Page Editor on 0.x, where the Email Editor
  migration comes with it. Give the number of files the migration touches and
  the items from the playbook's "Cannot be automated" list that apply
  (backend routes, CORS, CSP, changed defaults).
- **The survey contradicts the request** (asked to upgrade, already on 1.x;
  asked to integrate, an integration exists): say so and propose the row that
  fits.

## 4. Nonce authentication is the default

Every route ends with the editor on nonce authentication (`getNonce`) unless
the app cannot host it. With the API key alone the editor runs on a key that
sits in the page and never expires; with `getNonce` it runs on short-lived
nonces that the app's backend signs for the signed-in user. This holds for
first-time integrations and for upgrades alike, and for both editors.

Decide from the survey:

- **The repo has a server you can add a route to** (Next.js, Nuxt, SvelteKit
  or Remix server routes, an Express, Laravel, Rails or similar backend in the
  same repo): nonce authentication is part of the plan, as its own last stage.
  Name it in the report of step 3 with what it adds (one server route, the
  `getNonce` callback, a server-only `TOPOL_SECRET_KEY` variable). Do the main
  work first and verify it. Then, unless the user already asked for nonce
  authentication or picked a menu option that includes it, stop and ask
  whether to add it now, recommending yes. On a yes, follow
  `references/nonce-and-cloud.md`; on a no, say in the final report that the
  editor runs on the API key alone.
- **A statically hosted app with no server in the repo** (a static SPA or a
  statically generated site whose backend lives elsewhere): keep the API key,
  do not add `getNonce`, and report nonce authentication as the recommended
  next step with what the backend team needs to build. A `getNonce` without a
  working endpoint stops the editor from starting.
- **There is a server but you cannot tell how it identifies the signed-in
  user**: ask. Never ship an endpoint that signs a nonce for whoever calls it.
- **The editor is shown to visitors who are not signed in** (a public demo):
  ask what `entityId` such a visitor should get before adding anything.
- **The user declined it**: skip it and say so in the final report.

An app that already passes `getNonce` needs nothing here.

## References

Playbooks (follow one):

- `references/integrate.md` — first-time integration on the 1.x packages.
- `references/landing-page-editor.md` — adding the Landing Page Editor from
  any starting state, and what differs from the Email Editor.
- `references/upgrade-npm.md` — npm 0.x → 1.x, with per-framework before / after.
- `references/upgrade-script-tag.md` — script-tag Email Editor v3 → v4.
- `references/prereleases.md` — apps on a `1.0.0-alpha.*` or `2.0.0-alpha.*` build.

Lookups (read when a playbook points to them):

- `references/react.md`, `references/vue.md`, `references/svelte.md`,
  `references/vanilla.md` — current 1.x wiring per package; `vanilla.md` also
  covers Angular, Vue 2, Svelte 4 and the no-build CDN path.
- `references/options.md` — current config, callbacks, instance methods,
  loader behaviour, types and troubleshooting.
- `references/v3-to-v4.md` — every Email Editor v3 → v4 rename (methods,
  callbacks, options, `textOverride` keys), changed defaults, backend contract
  and behaviour changes. Shared by both upgrade playbooks.
- `references/nonce-and-cloud.md` — nonce authentication (`getNonce`, the
  signing code for the backend) and Topol Cloud.

## Rules for every route

- Never edit files under `node_modules/`.
- Use the app's own package manager. Do not upgrade unrelated dependencies.
- Never copy an API key out of another project, an example, or the docs. Read
  it from the app's configuration.
- Never put the Secret key (`sk_…`) in browser code, a public env var or the
  repository, and never sign nonces in the browser.
- Import `EmailEditor` and `LandingPageEditor` by name. `TopolPlugin`,
  `TopolEditor` and the default exports no longer exist.
- Never name a handler passed to a Topol editor `onError` or `onClose`. Use
  `onEditorError` / `onEditorClose`.
- Do not add a CDN `<script>` tag to an app that has a bundler, and do not move
  a script-tag page to npm as part of an upgrade unless the user asks.
- Do not touch stored template JSON. v4 opens v3 templates as they are, and
  templates are compatible between the two editors: either one loads the
  other's JSON with `load()`.
- Do not silence a migration's type errors with `any`; they mark the code that
  must change.
- Run the project's own checks (typecheck, lint, build, tests) and report the
  real output. Report every decision only the user can make.
