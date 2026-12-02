# Playbook: npm `@topol.io/editor*` 0.x → 1.x (Email Editor v3 → v4)

For apps whose installed `@topol.io/editor*` version is 0.x, in practice
`0.3.0`. Apps on a `1.0.0-alpha.*` or `2.0.0-alpha.*` build start in
`prereleases.md`, which says which of these steps apply. The target is the
stable line: `^1`, the `latest` dist-tag.

Public guide: <https://docs.topol.io/email-editor/guide/npm-v1-migration.html>.
The rename tables are in `v3-to-v4.md`; the current API is in `options.md` and
the per-framework files.

## What a 0.3.0 integration looks like

Use this to recognise the code and to size the work.

| Package | Imports | Init and mount | Callbacks | Container it renders |
| --- | --- | --- | --- | --- |
| `@topol.io/editor` | default export `TopolPlugin`; types `ITopolOptions`, `ISavedBlock`, … | `TopolPlugin.init({ id, authorize: { apiKey, userId }, …, callbacks }, { stage })` | `callbacks: { onSave(json, html), … }`, positional arguments | The app's own element, named by `id` |
| `@topol.io/editor-react` | default export `TopolEditor`, named `TopolPlugin`; type `IReactTopolOptions` | `<TopolEditor options={…} stage={…} />` | Props with positional arguments: `onSave={(json, html) => …}` | `#editor`, `position: absolute; width: 100%; height: 100vh` |
| `@topol.io/editor-vue` | named `TopolEditor`, `TopolPlugin`; types `ITopolOptions`, `ISaveData`, `ISendTestData` | `<TopolEditor :options="…" :stage="…" />` | Events: `@onSave="({ json, html }) => …"`, `@onError="({ type, message }) => …"`, bare values for the rest | `#topol-editor-id`, same style |
| `@topol.io/editor-svelte` (Svelte 4) | named `TopolEditor`, `TopolPlugin`; type `ITopolOptions` | `<TopolEditor {options} {stage} />` | Events: `on:onSave={(e) => f(e.detail.json, e.detail.html)}` | `#topol-editor-id`, same style |

In all four, `TopolPlugin` is one global singleton that proxies
`window.TopolPlugin` from the v3 loader: one editor per page, every method
returns `void`, and method calls are `TopolPlugin.save()`,
`TopolPlugin.load(json)`, … from anywhere in the app. 0.3.0 has no Landing Page
Editor.

What changes in 1.x: `EmailEditor.init` takes `{ config, ...callbacks }` and
returns an independent instance; nothing lives on `window`. Every callback
receives zero arguments or one object. Reusable blocks are sections. Language
mutations use `code`. `authorize.userId` is `authorize.entityId`. The old names
are removed, not aliased. The Svelte wrapper needs Svelte 5 and takes callbacks
as props.

## Steps

### 1. Inventory the integration

The survey in `SKILL.md` found the files. Now list every touchpoint before
editing anything:

```sh
grep -rnE "@topol\.io/editor|TopolPlugin|TopolEditor|VITE_TOPOL|topol-editor-id|#editor|loader/build\.js" . \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git \
  --exclude=package-lock.json --exclude=yarn.lock --exclude=pnpm-lock.yaml --exclude=bun.lock
```

Record for each hit its kind: dependency, init/mount, method call (including
`window.TopolPlugin.x()`), callback handler, config option, type import,
CSS/DOM selector, loader script or env var. Note which wrapper (or plain core)
is used, the framework's major version, and whether the app uses React
StrictMode or SSR.

Then run the two leftover greps of `v3-to-v4.md` over the files found so far
(put their paths in place of `.`): before the migration their hits are the
list of names to rename.

Done when every file that imports a Topol package is listed, and every hit of
the two greps inside those files has a line in the inventory.

### 2. Install 1.x

**Svelte gate.** `@topol.io/editor-svelte` 1.x requires Svelte 5; the 0.3
component cannot load under Svelte 5 and the 1.x component cannot load under
Svelte 4. If the app is on Svelte 4, stop and ask: upgrade Svelte first (a
separate task), replace the wrapper with the core `@topol.io/editor` driven from
`onMount` (`vanilla.md`), or stay on `0.3`.

Install `^1` of every Topol package the app depends on, with the app's own
package manager:

```sh
npm view @topol.io/editor-react dist-tags    # latest must be 1.0.0 or later
npm install @topol.io/editor-react@^1        # wrappers pull in the matching core
npm ls @topol.io/editor
```

If `latest` is below `1.0.0` (a private mirror or a stale cache can still serve
`0.3.0`), stop and tell the user instead of installing a prerelease. If the app
also depends on the core directly, install `@topol.io/editor@^1` too. If the app
pins 0.x deliberately (a comment, a renovate rule), ask before bumping.

Done when `npm ls @topol.io/editor` shows a single stable 1.x entry (`1.0.0` or
later, no `-alpha`).

### 3. Rewrite initialization and lifecycle

The `id` option and the nested `callbacks` object are gone. `init` resolves to
an instance before authentication; `render(container)` mounts the iframe;
`onInit` reports successful authentication; `destroy()` runs on teardown, never
right after `render`. The container must exist and have a height.

Branch by framework, following the matching before / after below:

- **Core**: `const editor = await EmailEditor.init({ config, ...callbacks }, { stage?, loaderUrl? }); await editor.render("#editor");` Import the named `EmailEditor`.
- **React**: `<EmailEditor options={config} onSave={...} ref={ref} onReady={...} />`. The default import becomes the named `EmailEditor`.
- **Vue**: `<EmailEditor :options="config" :callbacks="callbacks" @on-save="..." @ready="..." />`. Handlers whose return value the editor must await (`onSave`, `onSaveAndClose`, `onEditorClose`, `getNonce`) go in the `callbacks` prop; events are notifications only.
- **Svelte** (Svelte 5): `<EmailEditor {options} onSave={(payload) => ...} onReady={(editor) => ...} />`. Every callback is a prop receiving the payload object; `on:` events and `event.detail` are gone.

Done when no `id:` option, nested `callbacks:` key, `TopolPlugin` / `TopolEditor`
import, or Svelte `on:on…` listener remains, and each mounted component owns
exactly one instance.

### 4. Move method calls onto the instance

Replace every `TopolPlugin.x()` / `window.TopolPlugin.x()` with a call on the
instance from step 3. Reach it through React `ref.current?.getEditor()` or
`onReady`; Vue template ref `getEditor()` or `@ready`; Svelte `onReady` or
`bind:this` + `getEditor()`. Code far from the component (a toolbar, a store,
a route guard) that used the global now needs the instance handed to it: use
the app's existing state mechanism (context, store, provide/inject), not a new
global.

All methods return promises; await `save()` where the host must observe
completion. Apply the method table in `v3-to-v4.md`
(`setSavedBlocks` → `setSavedSections`, `refreshSyncedRows` →
`refreshSyncedSections`, `toggleBlocksAndStructuresVisibility` →
`toggleHiddenElementsVisibility`, …).

Done when `TopolPlugin` and `window.TopolPlugin` no longer appear, and every
renamed method is replaced.

### 5. Convert callbacks to object payloads

Rewrite each handler to take `()` or `({ ... })`, applying the callback table in
`v3-to-v4.md` (`onClose` → `onEditorClose`, `onError` → `onEditorError`,
`onBlock*` → `onSavedSection*`, `onEdittedWithoutSaveChanged` →
`onUnsavedChangesChange`, `updateTestingEmailAddresses` →
`onTestingEmailsChange`). Wrapper specifics:

- **React**: same prop names as the table; positional arguments become one object.
- **Vue**: `onSave`, `onSaveAndClose`, `onTestSend` and `onBannerClick` events
  already carried an object and keep their shape. `onUndoChange`,
  `onRedoChange`, `onPreview`, `onAlert`, `onEdittedWithoutSaveChanged`,
  `onOpenCustomBlockDialog`, `onTemplateRename`, `updateTestingEmailAddresses`
  and `onBlock*` passed a bare value and now pass the object of the table. The
  `onError` event `{ type, message }` becomes `onEditorError`
  `{ source, message, detail }`. Event names are kebab-case in templates
  (`@on-save`).
- **Svelte**: every `on:onX={(e) => f(e.detail)}` becomes the prop
  `onX={(payload) => f(payload)}` with the payloads of the table.

`onSave` that persists to a backend must return its promise. Code that switches
on the old `onError` `type` must be rewritten against the `source` values.

Done when every handler in the inventory matches a current signature and none is
named `onClose`, `onError`, `onBlock*`, or another v3 name.

### 6. Rename configuration options and types

Apply the options table and the `textOverride` table in `v3-to-v4.md`. Then put
the changed defaults in front of the user (smart merge tags, mobile-first,
premade templates, selection-panel expand button) and record their decision.

`entityId` must be a non-negative integer or match `[A-Za-z0-9_-]+`; `init()`
rejects a config that only sets `userId`. If the app passes emails or other
values with `@` or `.`, the mapping is the user's decision (see "Cannot be
automated").

Types: apply the type table below. The config is `IEmailConfig` (or the wrapper
alias); `ITopolOptions` does not exist any more.

Done when the project typecheck (`tsc`, `vue-tsc`, or `svelte-check`) reports
zero errors in the inventory files.

### 7. Fix loader, environment and layout

- Remove any `<script src=".../loader/build.js">` the host page inserts itself;
  the package loads it and rejects host-inserted scripts.
- Build-time overrides are `VITE_TOPOL_V4_URL`, `VITE_TOPOL_V4_DEV_URL`,
  `VITE_TOPOL_V4_STAGING_URL`; old `VITE_TOPOL_URL` values are ignored. Prefer
  the runtime `loaderUrl` option for previews.
- The wrappers no longer render `#editor` or `#topol-editor-id`, and their
  container is no longer `position: absolute`. It is a plain `div` of
  `width: 100%; height: 100vh`. Update CSS, tests and DOM code that targeted
  those ids, and size the container (React `style`/`className`, Vue
  `class`/`style`, Svelte `class`/`style`). A parent that relied on the
  absolutely positioned child now gets a 100vh block in normal flow.

Done when no v3 loader URL, `VITE_TOPOL_URL`, host-inserted loader script, or
old container id remains in code, styles, env files, or HTML.

### 8. Additions

- **Landing Page Editor**: new functionality for a 0.x app. Add it only when
  asked; `landing-page-editor.md`.
- **Nonce authentication**: the default last stage of the upgrade when the repo
  has a server (`SKILL.md` section 4). The migration itself does not depend on
  it, because `authorize.apiKey` keeps authorizing the editor on its own, so
  finish and verify steps 1–7 first, then add it from `nonce-and-cloud.md`.
  For a statically hosted app, or when the user declined, skip it.
- **Topol Cloud**: only when asked.

### 9. Verify

1. Typecheck and build pass.
2. Both leftover greps of `v3-to-v4.md` and the npm grep below return nothing
   (or only the dismissed false positives).
3. Run the app if you can: `onInit` fires, a template loads, a save reaches the
   handler with the object payload, unmount logs no errors. Under StrictMode or
   a double mount exactly one iframe exists. If you cannot run it, say so; the
   user does this check.
4. Report every changed file, the decisions taken, and *Behaviour changes* from
   `v3-to-v4.md`. State whether nonce authentication is in place; if it is
   not, say why and what is needed to add it.

## Cannot be automated — always flag these

- **Backend endpoints** (apps that host `api.*` endpoints): the CORS origin and
  the autosave routes change; `v3-to-v4.md` → *Backend and security policy*.
  Name the endpoints the app configures and ask who owns the backend change.
  The autosave route change must be live before the upgraded frontend ships.
- **Content Security Policy.** Allow `v4.email-assets.topol.io` instead of the
  v3 domain in `script-src` and `frame-src`.
- **Changed defaults.** Product decision; ask (step 6).
- **`entityId` format.** IDs with `@`, `.` or other characters now fail init.
  Mapping them changes where users' images are stored and how they are billed;
  the user decides the mapping.
- **`onTestSend` handlers.** `email` is `string | string[]`. A handler that
  feeds it to an API expecting one address needs a decision (send to all, or
  take the first). Ask, don't guess.
- **Layout.** Removing the old container ids and absolute positioning can
  silently move the editor. Show the CSS diff and ask the user to check the
  screen.
- **Templates and account.** Existing templates now open in Email Editor v4,
  and the API key must be enabled for v4. Tell the user to open and save one
  real template.
- **Svelte 4 apps.** The Svelte major upgrade is the user's decision (step 2).

## Core before / after

```ts
// Before (0.3.0)
import TopolPlugin from "@topol.io/editor";
await TopolPlugin.init(
  {
    id: "#editor",
    authorize: { apiKey: "key", userId: "user-123" },
    savedBlocks: blocks,
    callbacks: {
      onSave(json, html) {
        persist(json, html);
      },
      onError(type, message) {
        report(type, message);
      },
      onClose() {
        leave();
      },
    },
  },
  { stage: "production" }
);
TopolPlugin.save();
TopolPlugin.setSavedBlocks(blocks);
TopolPlugin.destroy();
```

```ts
// After (1.x, Email Editor v4)
import { EmailEditor, type IEmailConfig } from "@topol.io/editor";
const config: IEmailConfig = {
  authorize: { apiKey: "key", entityId: "user-123" },
  savedSections: blocks,
};
const editor = await EmailEditor.init(
  {
    config,
    async onSave({ json, html, mutations, syncedSections }) {
      await persist(json, html);
    },
    onEditorError({ source, message, detail }) {
      report(source, message);
    },
    onEditorClose() {
      leave();
    },
  },
  { stage: "production" } // or { loaderUrl: "https://.../loader/build.js" }
);
await editor.render("#editor"); // element must exist and have a height
await editor.save();
await editor.setSavedSections(blocks);
await editor.destroy(); // on unmount, not immediately after render
```

`init` rejects for: missing `config.authorize`, an invalid `entityId`,
`cloud.enabled` without `getNonce`, an empty `loaderUrl`, or a non-browser
environment (call it after mount).

## React before / after

```tsx
// Before (0.3.0)
import TopolEditor, { TopolPlugin } from "@topol.io/editor-react";
<TopolEditor options={options} stage="production"
  onSave={(json, html) => persist(json, html)}
  onError={(type, message) => report(type, message)} />
<button onClick={() => TopolPlugin.save()} />
```

```tsx
// After (1.x, Email Editor v4)
import { useRef } from "react";
import { EmailEditor, type IEmailEditorRef, type IReactEmailOptions } from "@topol.io/editor-react";
const ref = useRef<IEmailEditorRef>(null);
const options: IReactEmailOptions = { authorize: { apiKey: "key", entityId: "user-123" } };
<EmailEditor ref={ref} options={options} stage="production"
  onSave={async ({ json, html }) => { await persist(json, html); }}
  onEditorError={({ source, message }) => report(source, message)}
  onReady={(editor) => { /* instance available */ }}
  className="editor" style={{ height: "80vh" }} />
<button onClick={() => ref.current?.getEditor()?.save()} />
```

`IReactEmailOptions` is `IEmailConfig`. Props (`IEmailEditorProps`) accept every
`IEmailCallbacks` member plus `stage`, `loaderUrl`, `onReady`, `className`,
`style`. StrictMode is supported. There is no default export.

## Vue before / after

```vue
<!-- Before (0.3.0) -->
<script setup lang="ts">
import { TopolEditor, TopolPlugin, type ITopolOptions } from "@topol.io/editor-vue";
const options: ITopolOptions = { authorize: { apiKey: "key", userId: "user-123" } };
</script>
<template>
  <TopolEditor
    :options="options"
    @onSave="({ json, html }) => persist(json, html)"
    @onError="({ type, message }) => report(type, message)"
  />
  <button @click="TopolPlugin.save()" />
</template>
```

```vue
<!-- After (1.x, Email Editor v4) -->
<script setup lang="ts">
import { ref } from "vue";
import { EmailEditor, type IEmailCallbacks, type IVueEmailOptions } from "@topol.io/editor-vue";
const options: IVueEmailOptions = { authorize: { apiKey: "key", entityId: "user-123" } };
const callbacks: IEmailCallbacks = {
  async onSave({ json, html }) {
    await persist(json, html);
  }, // awaited by the editor
};
const editorRef = ref<InstanceType<typeof EmailEditor>>();
</script>
<template>
  <EmailEditor
    ref="editorRef"
    :options="options"
    :callbacks="callbacks"
    @on-editor-error="({ source, message }) => report(source, message)"
    @ready="(editor) => {}"
  />
  <button @click="editorRef?.getEditor()?.save()" />
</template>
```

Events (`@on-save`, `@on-editor-error`, ...) carry the exact core payload as the
single argument; their return values are not awaited. Use the `callbacks` prop
for `onSave` / `onSaveAndClose` / `onEditorClose` that work asynchronously and
for `getNonce` (function callback only, never an event). When both a callback
and an event listener exist, the callback runs first and its result is returned.
`@on-save-and-close` is registered only when supplied; without it the runtime's
default save-and-close works. The template ref exposes `getEditor()`.

## Svelte before / after

Requires Svelte 5.

```svelte
<!-- Before (0.3.0, Svelte 4) -->
<script lang="ts">
  import { TopolEditor, TopolPlugin, type ITopolOptions } from "@topol.io/editor-svelte";
  const options: ITopolOptions = { authorize: { apiKey: "key", userId: "user-123" } };
</script>

<TopolEditor
  {options}
  on:onSave={(e) => persist(e.detail.json, e.detail.html)}
  on:onError={(e) => report(e.detail)}
/>
<button on:click={() => TopolPlugin.save()} />
```

```svelte
<!-- After (1.x, Svelte 5) -->
<script lang="ts">
  import { EmailEditor, type ISvelteEmailOptions, type IEmailEditorInstance, type IEmailSavePayload } from "@topol.io/editor-svelte";
  const options: ISvelteEmailOptions = { authorize: { apiKey: "key", entityId: "user-123" } };
  let editor: IEmailEditorInstance | null = null;
  async function onSave({ json, html }: IEmailSavePayload) {
    await persist(json, html); // awaited by the editor
  }
</script>

<EmailEditor
  {options}
  {onSave}
  onEditorError={({ source, message }) => report(source, message)}
  onReady={(instance) => (editor = instance)}
  style="height: 80vh"
/>
<button onclick={() => editor?.save()}>Save</button>
```

Every callback is a prop receiving the payload object directly (no
`event.detail`); a returned promise (`onSave`, `onSaveAndClose`,
`onEditorClose`, `getNonce`) is awaited. `ISvelteEmailOptions` is
`IEmailConfig`; `IEmailEditorProps` types all props. `bind:this` + `getEditor()`
returns the instance. `class` / `style` props set the container.

## Wrapper semantics (all frameworks)

- Configuration and the **presence** of handlers are captured on mount.
  Adding/removing a handler or changing config needs a remount (React/Vue `key`,
  Svelte `{#key}`). Existing handler functions read their latest closure
  without a remount.
- `ready` / `onReady` fires after `render` mounted the iframe. `onInit` fires
  after successful authentication. Wait for `onInit` before calling methods
  that need an authenticated editor.
- Authentication failures arrive through `onEditorError`; the editor exports no
  methods afterwards. Destroy and recreate after fixing credentials.
- Each component owns one instance and destroys it on unmount, including while
  `init` is still pending. Several editors per page are possible now.
- Wrapper-side failures (loader, init, render) are reported through
  `onEditorError` with `source: "integration"`, or `console.error` when no
  handler exists.

## Type table

The old names are removed, not aliased. Data going into or out of an editor is
`IEmail*`; types of the editor object are `IEmailEditor*`.

| 0.3.0 | 1.x |
| --- | --- |
| `ITopolOptions` (core: the options object with `id` and `callbacks`) | `IEmailConfig` for the settings; `IEmailOptions` is the factory props `{ config, ...callbacks }` |
| React `IReactTopolOptions` | `IReactEmailOptions` |
| Vue `ITopolOptions` | `IVueEmailOptions` |
| Svelte `ITopolOptions` | `ISvelteEmailOptions` |
| Vue `ISaveData` | `IEmailSavePayload` (`mutations` are `{ code, primary }[]`) |
| Vue `ISendTestData` | `IEmailTestSendPayload` |
| `ISavedBlock` | `ISavedSection` |
| `typeof TopolPlugin` / `Window["TopolPlugin"]` | `IEmailEditorInstance` |

Unchanged names: `IStage`, `INotification`, `IMergeTag`, `IMergeTagGroup`,
`IContentBlockOptions`, `ITheme`, `IAuthHeaderConfig`, `IFont`, `IAPI`,
`ICustomBlockData`. Vue payload types are imported from the package root. Other
exported types: `options.md` → *TypeScript*.

## Loader and environments

- Default loader: `https://v4.email-assets.topol.io/loader/build.js`. The v3
  loader is incompatible and rejected.
- `stage`: `"production"` (default), `"dev"`, `"staging"` (both resolve to the
  release loader unless the build-time override is set), or a number selecting
  a PR preview.
- `loaderUrl` (init option / wrapper prop) selects a local or preview loader
  explicitly and never falls back. The upstream local loader uses the host page
  origin for the iframe, so serve or proxy the editor at that origin.
- One loader URL per page. A second `init` with a different URL rejects:
  "Editor v4 supports one loader URL per page." Switching environments needs a
  reload.
- Let `init` insert the script. A host-inserted `<script src=…loader/build.js>`
  or a foreign `window.TopolEmailEditor` rejects with "Cannot initialize from a
  host-provided loader with unknown lifecycle." An already loaded production
  runtime is reused.
- Numeric-stage loader failures fall back to production only before any runtime
  has initialized.

## npm leftover grep (must return nothing after migration)

Run it in addition to the two greps of `v3-to-v4.md`:

```sh
grep -rnE "\bTopolEditor\b|VITE_TOPOL_URL\b|v3\.email-assets\.topol\.io|topol-editor-id|\bon:on[A-Z]|\b(ITopolOptions|ITopolPlugin|ISaveData|ISendTestData|ISavedBlock|IReactTopolOptions|TopolEditorProps)\b" . \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git \
  --exclude=package-lock.json --exclude=yarn.lock --exclude=pnpm-lock.yaml --exclude=bun.lock
```
