# Playbook: adding the Landing Page Editor

The Landing Page Editor (v1) ships in the `@topol.io/editor*` **1.x** packages
(core, React and Vue components) and as its own loader script,
`https://v1.page-assets.topol.io/loader/build.js`. It follows the same model as
the 1.x Email Editor: `init({ config, ...callbacks })` resolves to an instance
that you render and control. One API token from the Topol account authorizes
both editors on its allowed domains.

Docs: <https://docs.topol.io/landing-page-editor/guide/getting-started.html>,
<https://docs.topol.io/landing-page-editor/guide/npm-integration.html>,
<https://docs.topol.io/landing-page-editor/guide/email-editor-vs-landing-page-editor.html>.

## The starting state decides the work

| The repo has | Work |
| --- | --- |
| No Topol integration | `integrate.md`, all steps. A new project of an existing Topol customer is this row |
| npm stable 1.x (Email Editor already in place) | `integrate.md` from step 3: install only what is missing (a Svelte app needs the core package), add the Landing Page Editor screen next to the existing one and follow its conventions |
| npm 0.x (`0.3.0`) | The 1.x packages are required, and they change the Email Editor API. See *On 0.x* below |
| npm `1.0.0-alpha.*` / `2.0.0-alpha.*` | `prereleases.md` first (it also covers Landing Page Editor code written against a prerelease), then this file |
| Script-tag Email Editor (v3 or v4), no Topol package | The Email Editor page can stay as it is. See *Next to a script-tag Email Editor* below |

Then write the Landing Page Editor code from the framework file (`react.md`,
`vue.md`, `svelte.md`, `vanilla.md`) and *What differs from the Email Editor*
at the end of this file.

## On 0.x: the Email Editor migration comes first

The user asked for a new editor, not for an upgrade, so say this before
installing anything:

- The Landing Page Editor exists only in `@topol.io/editor*` 1.x.
- 1.x is the same package that holds the Email Editor, and its Email Editor API
  is different (v4). Installing it breaks the existing 0.x code until that code
  is migrated. There is no way to take only the Landing Page Editor from the
  packages.
- What the migration touches in this repo: the number of files from the
  survey, and whichever of these apply: backend autosave routes and CORS for
  apps that host `api.*` endpoints, the Content Security Policy, four changed
  editor defaults, the `entityId` format, the container layout
  (`upgrade-npm.md` → *Cannot be automated*).

Wait for a go-ahead. If the user declines the migration, stop without changing
dependencies and report that the Landing Page Editor cannot be added through
the packages until the app is on 1.x.

With the go-ahead, work in two stages and keep them apart:

1. **Migrate the Email Editor**: `upgrade-npm.md` steps 1–7 and 9. Skip the
   additions of step 8 for now; nonce authentication comes with stage 2. Keep the scope to what 1.x requires: no
   redesign, no new features. For the changed defaults, offer "keep the editor
   behaving as it does today" (pin the v3 values) as the recommended answer,
   since this user did not ask for editor changes. Finish with a clean
   typecheck and build before stage 2, so a failure there is not confused with
   the migration. If the user works with commits, the migration is its own
   commit.
2. **Add the Landing Page Editor**: `integrate.md` from step 3. Reuse the app's
   API key variable and `entityId` source. Nonce authentication is the default
   for the new editor (`SKILL.md` section 4); when you add the endpoint, offer
   to put the migrated Email Editor on it too.

**Svelte 4 apps.** `@topol.io/editor-svelte` 1.x needs Svelte 5, and the Svelte
package has no Landing Page Editor component in any case. Ask which way to go:
upgrade Svelte first (a separate task), or drive both editors from the core
`@topol.io/editor` in `onMount` (`vanilla.md`, `svelte.md`). Staying on the 0.3
wrapper is not an option once the core is 1.x.

Report the two stages separately: what the migration changed and which
decisions it needed, then what was added.

## Next to a script-tag Email Editor

The Landing Page Editor has its own loader and does not depend on which Email
Editor version the page runs, so no Email Editor upgrade is needed.

- **The app has a bundler and a `package.json`:** add the Landing Page Editor
  through the npm package (`integrate.md`, all steps). Leave the Email Editor
  script tag alone; the rule against mixing a script tag and the package
  applies per editor.
- **No build step:** use the Landing Page Editor script tag, `vanilla.md` →
  *No build step (CDN)*.

If the Email Editor is on the v3 loader, mention in the report that
`upgrade-script-tag.md` covers moving it to v4, as a separate task.

## What differs from the Email Editor

```ts
import { LandingPageEditor } from "@topol.io/editor";

const editor = await LandingPageEditor.init({
  config: {
    authorize: { apiKey, entityId },
    // …the rest of the editor config
  },
  async onSave({ json, html }) {
    await persist(json, html); // awaited; a rejection shows a save error
  },
  onEditorError({ source, message, detail }) {
    report(source, message);
  },
});

await editor.render("#landing-page-editor"); // mount into an existing container
await editor.load(templateJson); // optional: load a template
await editor.save(); // trigger onSave; resolves once it settled
await editor.destroy(); // clean up
```

- **Packages.** React and Vue ship a `LandingPageEditor` component with the
  same shape as `EmailEditor`: the config object goes in `options`, callbacks
  carry the same object payloads, the container is a plain `div` of
  `width: 100%; height: 100vh` without an id. Svelte has no component: use the
  core API from `onMount` and call `destroy()` when the component is destroyed.
- **Types.** Config `ILandingPageConfig` (wrapper aliases
  `IReactLandingPageOptions`, `IVueLandingPageOptions`), callbacks
  `ILandingPageCallbacks`, instance `ILandingPageEditorInstance`, React ref
  `ILandingPageEditorRef`. The second argument of `init()` is `{ loaderUrl? }`.
- **Config is validated at runtime**, at init and on `updateOptions()`: a
  wrongly-typed option stops the editor from starting and is reported through
  `onEditorError` with `source: "init"`. Unknown keys are ignored. Do not copy
  the Email Editor's config object over; build the Landing Page Editor's from
  <https://docs.topol.io/landing-page-editor/reference/topol-options.html>.
- **Fewer callbacks and methods.** No test send, no saved-section callbacks, no
  language callbacks. The full lists are in `options.md` → *Callbacks* and
  *Instance methods (Landing Page Editor)*.
- **Closing.** Wrappers only forward the callbacks you provide: without
  `onSaveAndClose` / `onEditorClose` the runtime falls back to `onSave` and
  closes itself. `onEditorClose` is not called when the host tears the editor
  down with `destroy()`.
- **`onLoaded` fires after every `load()`.** Load the first template from
  `onInit` or after `render()`, never from `onLoaded`.
- **Environments.** `stage` is accepted but ignored: the Landing Page Editor
  always loads the production bundle unless `loaderUrl` is given. One loader
  URL per page. Do not promise dev/staging environments.
- **Templates are compatible between the editors.** An email template loads
  in the Landing Page Editor and a landing page template loads in the Email
  Editor: pass the saved JSON to the other editor's `load()`. No conversion
  step is needed, so "turn this campaign into a landing page" is a `load()`
  call, not a migration. The saved HTML is still different (an email versus a
  web page), so in an app that already stores email templates, keep a way to
  tell which editor a record was last saved from. Where pages are stored and
  how they are published is the user's decision: wire `onSave` (returning its
  promise) and leave a marked TODO rather than inventing an endpoint.
- **Content Security Policy.** Allow `v1.page-assets.topol.io` in `script-src`
  and `frame-src`.
- **Account.** The app's domains must be on the API token's Allowed domains
  list, as for the Email Editor.
