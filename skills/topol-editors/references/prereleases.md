# Playbook: apps on a `1.0.0-alpha.*` or `2.0.0-alpha.*` build

Few apps are here; most upgrades start from `0.3.0` (`upgrade-npm.md`). The
prereleases differ from the release in three ways, so the installed version
selects the work. Read the installed version from the lockfile or `npm ls`.

| Installed | API today | Work |
| --- | --- | --- |
| `1.0.0-alpha.1`–`.9` (editor-react up to `.10`) | Email Editor v3: `TopolPlugin.init({ id, callbacks })`, plus an `EmailEditor` alias and `LandingPageEditor` | Every step of `upgrade-npm.md`, with the additions under *v3-API alphas* below |
| `1.0.0-alpha.10` (editor-react `.11`), `2.0.0-alpha.1`–`.3` | Email Editor v4, old names aliased | Step 2 of `upgrade-npm.md`, then *Coming from `1.0.0-alpha.10`*, then verify |
| `1.0.0-alpha.11` (editor-react `.12`) | Email Editor v4, current shape, pre-1.0 names still accepted | Step 2 of `upgrade-npm.md`, then *Coming from `1.0.0-alpha.11`*, then verify |
| `1.0.0-alpha.12` and later (editor-react `.13`) | The release API | Step 2 of `upgrade-npm.md` only |

In step 2, an app pinned to an exact prerelease (`1.0.0-alpha.N`) needs the
version in `package.json` changed to `^1`. Verify with step 9 of
`upgrade-npm.md` plus the grep at the end of this file.

Once the app is on stable 1.x, continue with what the user asked for beyond the
move itself: `landing-page-editor.md` for the Landing Page Editor, and the
nonce authentication stage of `SKILL.md` section 4.

## v3-API alphas (`1.0.0-alpha.1`–`.9`)

Same migration as from `0.3.0`, with these differences in the starting code:

- Imports may already use `EmailEditor` (core, an alias of `TopolPlugin`) or
  `{ EmailEditor }` (wrappers) with the v3 API behind it.
- The wrappers rendered `#topol-email-editor-id` (Email) and
  `#topol-landing-page-editor-id` (Landing Page).
- The packages already typed the multilanguage methods and callbacks.
- Type names differ from 0.3.0; see the type table below.
- Landing Page Editor code may exist; it needs *Landing Page Editor written
  against a prerelease* below.

## Coming from `1.0.0-alpha.10` (editor-react `.11`) or `2.0.0-alpha.x`

These apps already use `{ config, ...callbacks }`, the instance API and object
payloads. Only this list applies.

Breaking:

- **Removed names.** `TopolPlugin`, the core default export, the wrappers'
  `TopolEditor` component and `TopolPlugin` re-export. Import `EmailEditor` (or
  `CoreEmailEditor` from a wrapper).
- **Renamed types**, no aliases: see the type table below.
- **Svelte wrapper.** Requires Svelte 5. `on:` events, `event.detail`, the
  `callbacks` prop, `on:ready` and `ISvelteEmailEvents` are removed; every
  callback is a prop, `onReady` replaces `on:ready`, `ISvelteOptions` is
  `ISvelteEmailOptions`.

  ```svelte
  <!-- 1.0.0-alpha.10 / 2.0.0-alpha.x -->
  <EmailEditor
    bind:this={component}
    {options}
    callbacks={{ getNonce, onSave }}
    on:onEditorError={(e) => report(e.detail.source, e.detail.message)}
    on:ready={(e) => { editor = e.detail; }}
  />
  ```

  The current shape is in `svelte.md`.
- **`onEditorError` `source`.** `templateLoad` is now `load`. The React and Vue
  `LandingPageEditor` report a failed `init()` / `render()` as `integration`
  instead of `init`.
- **Removed Email Editor options**: `googleApiKey`, `imageEditorV2`,
  `api.IMAGE_EDITOR_UPLOAD`, `api.TEST_EMAIL`, `enableCountdown`, the `"v4"`
  `lambdaStage`, and the `raw`, `custom-raw` and `apiBlock` keys of
  `contentBlocks` (the editor rejects the whole `contentBlocks` object when one
  is present; use `customBlocks[].disabled` for custom blocks).
- **`onSavedSectionSave`** hands over `{ section: { definition, translation? } }`
  without `id` or `name`; the host assigns them. `onSavedSectionRemove` /
  `onSavedSectionEdit` type `id` as `number`.
- **API blocks** (`apiBlocks`) need a `name`.
- **Landing Page Editor** wrappers, instance and option types changed; see
  *Landing Page Editor written against a prerelease* below.

Everything in *Coming from `1.0.0-alpha.11`* applies too.

New and optional: `save()` rejects with `err.code === "SAVE_IN_PROGRESS"` while
another save runs; `close()` is typed as an alias of `destroy()`;
`onEditorClose` may return a promise; `disableShortcuts`, `saveAndCloseButton`,
`clickTrackingOptOut`, `startWithOpenElementsPanel`, the `"jinja"`
`emailServiceProvider`; `updateApiAuthorizationHeader` removes a header given
`null`.

## Coming from `1.0.0-alpha.11` (editor-react `.12`)

These apps are on the current shape. `1.0.0` removes the names that `alpha.11`
still accepted as deprecated aliases, so each one left in the app now breaks
without a warning: options and callbacks are ignored, methods throw "not a
function", and `init()` rejects a config that only sets `authorize.userId`.

| Removed | Use |
| --- | --- |
| `authorize.userId` | `authorize.entityId` |
| `onEdittedWithoutSaveChanged({ value })` | `onUnsavedChangesChange({ hasUnsavedChanges })` |
| `updateTestingEmailAddresses({ emails })` | `onTestingEmailsChange({ emails })` |
| `onBlocksAndStructuresVisibilityChange({ value })` | `onHiddenElementsVisibilityChange({ visible })` |
| `toggleBlocksAndStructuresVisibility()` | `toggleHiddenElementsVisibility()` |
| `toggleControlPanel()` | `toggleSelectionPanel()` |
| `hideControlPanel` | `hideSelectionPanel` |
| `showControlPanelExpand` | `hideSelectionPanelExpand` (inverted) |
| `productMergetagTags` | `productMergeTags` |
| `apiBlocks.*.dynamicMergetags` | `dynamicMergeTags` |
| `api.PREMADE_TEMPLATES_KEYWORDS` | `api.PREMADE_TEMPLATE_KEYWORDS` |
| `defaultTemplateSettings`: `blockBackgroundColor`, `"structure-margin"`, `"line-height"`, `"stack-columns"` | `sectionBackgroundColor`, `sectionPadding`, `lineHeight`, `stackColumns` |
| Misspelled `textOverride` keys | corrected keys; `v3-to-v4.md` → *`textOverride` keys* |

Rename the callbacks and read the new payload key (`value` →
`hasUnsavedChanges` / `visible`). The Vue wrapper no longer emits the removed
callbacks as events, and the React and Svelte wrappers no longer forward them.
The Landing Page Editor lost `authorize.userId`, `onEdittedWithoutSaveChanged`,
`api.PREMADE_TEMPLATES_KEYWORDS` and `defaultTemplateSettings["template-color"]`
(now `templateColor`) the same way.

## Type table (prerelease names)

| Prerelease name | 1.x |
| --- | --- |
| `ITopolOptions` as the config object (early alphas) | `IEmailConfig` |
| `ITopolOptions` as `{ config, ...callbacks }` (alpha.10) | `IEmailOptions` |
| `ISaveData` | `IEmailSavePayload` |
| `IErrorData` | `IEmailErrorPayload` (`{ source, message, detail? }`) |
| `ISendTestData` | `IEmailTestSendPayload` |
| `ISavedBlock` | `ISavedSection` |
| `ITopolPlugin` | `IEmailEditorInstance` |
| React `EmailEditorProps`, `TopolEditorProps` | `IEmailEditorProps` |
| React `IReactTopolOptions` | `IReactEmailOptions` |
| React `LandingPageEditorProps` / `LandingPageEditorRef` | `ILandingPageEditorProps` / `ILandingPageEditorRef` |
| Vue `IVueOptions` | `IVueEmailOptions` |
| Svelte `ISvelteOptions` | `ISvelteEmailOptions` |
| Svelte `ISvelteEmailEvents` | removed; `IEmailEditorProps` types the callback props |
| `ICloudCallbacks["getNonce"]` | `INonceAuthCallbacks["getNonce"]` |
| `TopolSection` | removed; template JSON is `unknown`, type the part you read |

## Landing Page Editor written against a prerelease

- **Code from `1.0.0-alpha.1`–`.8`** (editor-react up to `.9`): callbacks took
  positional arguments and now take one object; table below. The next bullet
  applies too.
- **Code from any alpha up to `1.0.0-alpha.10`** (editor-react `.11`): the
  wrappers, the instance and the option types changed; *Changes since
  `1.0.0-alpha.10`* below.
- **Code from `1.0.0-alpha.11`** (editor-react `.12`): only the removed names
  at the end of that list.

| Callback | `1.0.0-alpha.1`–`.8` | Now |
| --- | --- | --- |
| `onSave` / `onSaveAndClose` | `(json, html)` | `({ json, html, syncedSections? })`, may return a Promise the editor awaits |
| `onImageDelete` | `(items)` | `({ items })` |
| `onUndoChange` / `onRedoChange` | `(count)` | `({ count })` |
| `onPreview` | `(html)` | `({ html })` |
| `onAlert` | `(notification)` | `({ notification })` |
| `onEdittedWithoutSaveChanged` | `(value)` | `onUnsavedChangesChange({ hasUnsavedChanges })`; the old name is removed and never called |
| `onOpenCustomBlockDialog` | `(block)` | `({ block })` |
| `onTemplateRename` | `(name)` | `({ name })` |
| `onClose` | `()` | `onEditorClose()`, may return a Promise |
| `onError` | `(type, message, responseBody?)` | `onEditorError({ source, message, detail? })` |
| `onBannerClick`, `onBlockSave`, `onBlockRemove`, `onBlockEdit` | typed | removed (the runtime never emitted them) |

Unchanged: `onOpenFileManager()`, `onLoaded()`, `onInit()`. New:
`onPreviewClose()`, `getNonce()`.

### Changes since `1.0.0-alpha.10`

Breaking:

- **Wrapper container.** The React and Vue components no longer render
  `#topol-landing-page-editor-id` with `position: absolute`; the container is a
  plain `div` of `width: 100%; height: 100vh`. CSS or tests that target the id,
  and layouts that relied on the absolute positioning, must set their own
  (`className` / `style` in React, `class` / `style` in Vue).
- **Wrapper ref.** `load()` and `save()` return promises instead of `void`;
  `getEditor()` is new and returns the instance (not a reactive proxy in Vue).
- **Renamed React types.** `LandingPageEditorRef` → `ILandingPageEditorRef`,
  `LandingPageEditorProps` → `ILandingPageEditorProps`.
- **Error sources.** A failed `init()` / `render()` in a wrapper is reported as
  `source: "integration"` (was `"init"`); `"templateLoad"` is now `"load"`. A
  failed `render()` destroys the instance first, so `getEditor()` returns `null`.
- **`TopolSection` is removed** from all packages. Templates are typed
  `unknown`; define a type for the part of the JSON the app reads.
- **Instance methods all return promises**, including `load()` and `save()`.
  `save()` rejects with `err.code === "SAVE_IN_PROGRESS"` while another save runs.
- **Removed options**: `premadeTemplatesOptions.showDelete`,
  `theme.colors["primary-dark"]`, the `raw` and `custom-raw` `contentBlocks` keys,
  `googleApiKey`, `chatAI`, `disableExtendedComparators`, `helpdesk`,
  `imageEditor`, `premadeBlocks` and `savedBlocks` (now `premadeSections` and
  `savedSections`), and the `api` keys `SAVE`, `AUTOSAVE`, `GET_AUTOSAVE`, `LOAD`,
  `PREVIEW`, `PRODUCTS`, `SYNCED_SECTIONS`, `SAVED_BLOCKS` (now `SAVED_SECTIONS`)
  and `TEST_EMAIL`. The notification field `extarnalUse` is gone.
- **Loader URL.** `init()` loads `https://v1.page-assets.topol.io/loader/build.js`
  instead of `…/topol-lpe.js`. A Content Security Policy that lists the script by
  full path needs the new one.

Removed in `1.0.0` (still accepted as deprecated aliases in `1.0.0-alpha.11`,
now ignored without a warning): `authorize.userId` → `entityId`,
`onEdittedWithoutSaveChanged` → `onUnsavedChangesChange({ hasUnsavedChanges })`,
`defaultTemplateSettings["template-color"]` → `templateColor`,
`api.PREMADE_TEMPLATES_KEYWORDS` → `api.PREMADE_TEMPLATE_KEYWORDS`.

New and optional: nonce authentication (`getNonce`), `loaderUrl`, the wrappers'
`onReady` / `@ready`, the Vue `callbacks` prop, and the instance methods listed
in `options.md` → *Instance methods (Landing Page Editor)*.

## Prerelease leftover grep (must return nothing)

Run it in addition to the greps of `v3-to-v4.md` and `upgrade-npm.md`:

```sh
grep -rnE "topol-email-editor-id|topol-landing-page-editor-id|topol-lpe\.js|\bon:ready\b|templateLoad|template-color|\b(IErrorData|ISvelteOptions|ISvelteEmailEvents|IVueOptions|EmailEditorProps|LandingPageEditorProps|LandingPageEditorRef|TopolSection)\b" . \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git \
  --exclude=package-lock.json --exclude=yarn.lock --exclude=pnpm-lock.yaml --exclude=bun.lock
```

`\bEmailEditorProps\b` does not match the current `IEmailEditorProps`, so every
hit is the old type.
