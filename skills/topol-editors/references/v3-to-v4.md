# Lookup: Email Editor v3 → v4 renames, defaults, backend, behaviour

Shared by `upgrade-npm.md` and `upgrade-script-tag.md`. "v3" is the API of the
v3 loader: `TopolPlugin.init({ id, ...options, callbacks })`, a global
singleton, positional callback arguments. "v4" is `{ config, ...callbacks }` →
an instance, where every callback takes zero arguments or one object.

**How much of the v3 column an app can contain.** A script-tag page can use all
of it. `@topol.io/editor` 0.3.0 is a thin proxy over `window.TopolPlugin`: it
hands the options and the `callbacks` object to the loader untouched, so a core
app can also use every v3 callback and option, typed or not. Its typed surface
is narrower, and two things follow:

- The 0.3.0 React, Vue and Svelte wrappers forward a fixed set of callbacks
  only: `onSave`, `onSaveAndClose`, `onTestSend`, `onOpenFileManager`,
  `onLoaded`, `onBlockSave`, `onBlockRemove`, `onBlockEdit`, `onInit`,
  `onClose`, `onUndoChange`, `onRedoChange`, `onPreview`, `onAlert`,
  `onBannerClick` (Vue and Svelte), `onEdittedWithoutSaveChanged`,
  `onOpenCustomBlockDialog`, `onTemplateRename`, `updateTestingEmailAddresses`,
  `onError`. `onSave` / `onSaveAndClose` hand over `json` and `html` only, and
  `onError` has no third argument.
- Methods the 0.3.0 package does not proxy (`getMutations`, `setMergeTags`,
  `updateOptions`, `toggleControlPanel`, `toggleDarkMode`, `updateTemplate`,
  `save(lang)`) can only appear as `window.TopolPlugin.x()` calls. Grep for
  those too.

Rows marked *(0.3.0 types)* use a name that only the 0.3.0 npm typings carried;
script-tag pages do not have it.

## Methods (`TopolPlugin.x` → `editor.x`)

Every v4 method lives on the instance and returns a promise (`Promise<void>`
unless noted). A method called under its v3 name throws "not a function".

| v3 | v4 |
| --- | --- |
| `save()` / `save(lang)` | `save()` / `save({ langCode })`. A bare string is ignored. Resolves after render, persist and the host's `onSave` settle; rejects with `err.code === "SAVE_IN_PROGRESS"` while another save runs; other failures resolve and report `onEditorError({ source: "save" })` |
| `load(json)` | `load(json)`; resolves once applied, resets the unsaved flag |
| `setSavedBlocks(blocks)` | `setSavedSections(sections)` |
| `refreshSyncedRows()` *(0.3.0 types)* | `refreshSyncedSections()` |
| `toggleBlocksAndStructuresVisibility()` | `toggleHiddenElementsVisibility()` |
| `toggleControlPanel()` | `toggleSelectionPanel()` |
| `getMutations()` → result via `onGetMutations` | `getMutations()` → `Promise<{ code, primary }[]>`; still fires `onGetMutations` |
| `createLanguage / deleteLanguage / selectLanguage / setPrimaryLanguage(lang)` | Same names; the argument is the language code |
| `updateOptions(partial)` | `updateOptions(partial)`; `authorize` is excluded |
| `updateApiAuthorizationHeader(header)` | Same; an object is merged, a `null` value removes that header |
| `destroy()` | `destroy()`; `close()` is an alias |
| — | `translateLanguage(code, sourceCode?)`, `translateAllLanguages()` |

Unchanged names: `togglePreview`, `togglePreviewSize`, `toggleDarkMode`,
`chooseFile`, `undo`, `redo`, `setPreviewHTML`, `createNotification`,
`setActiveMembers`, `changeEmailToMobile`, `changeEmailToDesktop`,
`updateCustomBlockContent`, `refreshComments`, `openPremadeTemplatesSelection`,
`setTemplateName`, `setMergeTags`, `toggleChatAI`, `toggleAutosaves`,
`toggleComments`, `updateTemplate(json, { skipSnapshot })`.

## Callbacks

| v3 | v4 |
| --- | --- |
| `onSave(json, html, mutations?, syncedSections?)` | `onSave({ json, html, mutations, syncedSections })` → `void \| Promise<void>` |
| `onSaveAndClose(json, html, mutations?, syncedSections?)` | `onSaveAndClose({ json, html, mutations, syncedSections })` → `void \| Promise<void>` |
| `onTestSend(email, json, html)` | `onTestSend({ email, json, html })`; `email` is `string \| string[]` |
| `onBannerClick(json, html)` | `onBannerClick({ json, html })` |
| `onBlockSave(block)` | `onSavedSectionSave({ section })`; `section` is `{ definition, translation? }` without `id` or `name`, the host assigns them |
| `onBlockRemove(id)` | `onSavedSectionRemove({ id })` |
| `onBlockEdit(id)` | `onSavedSectionEdit({ id })` |
| `onUndoChange(count)` / `onRedoChange(count)` | `onUndoChange({ count })` / `onRedoChange({ count })` |
| `onPreview(html)` | `onPreview({ html })` |
| `onAlert(notification)` | `onAlert({ notification })`; still fires only with `disableAlerts: true` |
| `onClose()` | `onEditorClose()` → `void \| Promise<void>` |
| `onError(type, message, responseBody?)` | `onEditorError({ source, message, detail? })` |
| `onEdittedWithoutSaveChanged(bool)` | `onUnsavedChangesChange({ hasUnsavedChanges })` |
| `onBlocksAndStructuresVisibilityChange(bool)` | `onHiddenElementsVisibilityChange({ visible })` |
| `onOpenCustomBlockDialog(content)` | `onOpenCustomBlockDialog({ block })` |
| `onTemplateRename(title)` | `onTemplateRename({ name })` |
| `updateTestingEmailAddresses(emails)` | `onTestingEmailsChange({ emails })` |
| `onImageDelete(items)` | `onImageDelete({ items })`; items are `{ name, type, path, url?, key }` |
| `onLanguageCreated / onLanguageDeleted / onPrimaryLanguageChanged(lang, mutations)` | `({ code, mutations })` |
| `onLanguageSelected(lang)` | `onLanguageSelected({ code })` |
| `onGetMutations(mutations)` | `onGetMutations({ mutations })` |
| `onInit()`, `onLoaded()`, `onOpenFileManager()`, `onTemplateUpdated()`, `onPreviewClose()` | Unchanged |

`mutations` items change from `{ lang, primary }` to `{ code, primary }`. The
npm packages type the saved-section `id` as `number`; the loader can hand over a
string id.

New in v4: the nonce authentication callback `getNonce`, and the Cloud callbacks
`onCloudSave`, `onCloudTemplateChange` (`nonce-and-cloud.md`).

`onEditorError` `source` is one of `integration` (npm packages only: the
wrapper or loader could not start the editor), `init`, `authorize`, `nonceAuth`,
`network`, `load`, `updateTemplate`, `save`, `testSend`, `cloudTemplates`,
`cloudSync`. The npm packages export the union as `EditorErrorSource`.

**A callback left under a v3 name is never called, and nothing warns.**
`onClose` and `onError` must not remain at all: the npm packages strip them
before they reach the editor, and on a script-tag page they bind to the iframe
library's own lifecycle events, so a leftover handler runs at the wrong time.
`onSave` that persists to a backend must return its promise; a rejection
surfaces as a save error in the editor.

## Options

| v3 | v4 (`config`) |
| --- | --- |
| `id` | Removed. Pass the container to `render()`; the npm wrappers own theirs |
| `callbacks: { ... }` | Removed. Callbacks sit beside `config`; ones left inside `config` are stripped |
| `authorize.userId: string \| number` | `authorize.entityId`: non-negative integer, or string matching `[A-Za-z0-9_-]+`. `userId` is no longer read, and init fails without `entityId` |
| `savedBlocks` | `savedSections`; same item shape `{ id, name, img?, definition, translation?, children? }` |
| `premadeBlocks` | `premadeSections: false \| sections \| { blocks, override }` |
| `premadeBlocksNoOverwrite` | Removed (it was unused in v3) |
| `syncedRowsEnable` *(0.3.0 types)* | `syncedSectionsEnabled` |
| `topBarOptions: string[]` (controls to show) | `hideTopbarControls: string[]` (controls to hide). Invert against `undoRedo`, `save`, `saveAndClose`, `changePreview`, `previewSize`, `previewTestMail`, `changeLanguage`, `translate` |
| `defaultTemplateSettings.langs[].key` | `defaultTemplateSettings.langs[].code` (template JSON itself keeps `langs[].key`) |
| `hideControlPanel` | `hideSelectionPanel` |
| `showControlPanelExpand` | `hideSelectionPanelExpand` (inverted) |
| `productMergetagTags` | `productMergeTags` |
| `apiBlocks.*.dynamicMergetags` | `dynamicMergeTags`. API blocks also need a `name` |
| `defaultTemplateSettings.blockBackgroundColor` | `sectionBackgroundColor` |
| `defaultTemplateSettings["structure-margin"]` | `sectionPadding` |
| `defaultTemplateSettings["line-height"]` / `["stack-columns"]` | `lineHeight` / `stackColumns` |
| `api.AUTOSAVE`, `api.GET_AUTOSAVE` | Removed. `api.AUTOSAVES` handles list, create and read |
| `api.SAVE`, `api.LOAD`, `api.PREVIEW` | Removed. Persist in `onSave`, load with `editor.load()` |
| `api.TEST_EMAIL`, `api.IMAGE_EDITOR_UPLOAD` | Removed. Test sends arrive in `onTestSend`; images saved from the Image Editor upload through `api.IMAGE_UPLOAD` |
| `api.SAVED_BLOCKS`, `api.SYNCED_ROWS` *(0.3.0 types)* | `api.SAVED_SECTIONS`; `SYNCED_ROWS` is removed |
| `api.PREMADE_TEMPLATES_KEYWORDS` | `api.PREMADE_TEMPLATE_KEYWORDS` |
| `googleApiKey`, `imageEditorV2`, `enableCountdown`, `lambdaStage: "v4"` | Removed. The Image Editor takes its fonts from `customFonts` |
| `contentBlocks.raw`, `contentBlocks["custom-raw"]`, `contentBlocks.apiBlock` | Removed. The whole `contentBlocks` object is rejected when one is present; use `customBlocks[].disabled` for custom blocks |

None of the old names is accepted: an option left under one is ignored without
an error. In TypeScript the typecheck against `IEmailConfig` finds it; in plain
JavaScript and on script-tag pages only the grep below does.

New and optional in v4, add only when asked: `cloud`, `permissions`,
`enableSubjectLine`, `chatAIOnSegment`, `aiLabeledElements`, `languageMergeTag`,
`enableFileManagerInGif`, `googlePromotionalAnnotation`, `disableShortcuts`,
`saveAndCloseButton: "dropdown" | "separate"`, `clickTrackingOptOut`,
`startWithOpenElementsPanel`, `linkTracking: { provider: "sparkpost" }`,
`countdown` (+ `api.COUNTDOWN_PRESETS`), the `"jinja"` `emailServiceProvider`,
loop and rating content blocks, and the `api` endpoints `GENERATE_TEXT`,
`GENERATE_PREHEADER`, `GENERATE_TRANSLATION`, `PRODUCT_CATEGORIES`,
`PREMADE_TEMPLATES`, `PREMADE_TEMPLATE_CATEGORIES`, `PREMADE_TEMPLATE_KEYWORDS`.

### `textOverride` keys

| v3 | v4 |
| --- | --- |
| `saved_blocks*` | `saved_sections*` |
| `premade_blocks` | `premade_sections` |
| `save_as_block` | `save_as_section` |
| `synced_rows` | `synced_sections` |
| `*_synced_row*` | `*_synced_section*` |
| `layout.chatAI.grammer` | `layout.chatAI.grammar` |
| `layout.chatAI.questions.personalizate` | `layout.chatAI.questions.personalize` |
| `forms.GPA.not_quaranted` | `forms.GPA.not_guaranteed` |
| `forms.settings_line_heigh_precise` / `_predefined` | `forms.settings_line_height_precise` / `_predefined` |
| `forms.settings_bgc` | `forms.settings_background_color` |
| `forms.stuck` / `forms.do_not_stuck` | `forms.stack_columns` / `forms.do_not_stack_columns` |
| `errors.invalid_HTML_row` | `errors.invalid_html_section` |
| `errors.fix_HTML` | `errors.fix_html` |
| `product.recommeneded` | `product.recommended` |

The keys are plain strings, so no typecheck finds a stale one; grep for them.

### Changed defaults

| Option | v3 | v4 |
| --- | --- | --- |
| `smartMergeTags.enabled` | `false` | `true` |
| `mobileFirstEnabled` | `false` | `true` |
| `premadeTemplates` | `false` | `true` |
| Selection-panel expand button | hidden (`showControlPanelExpand: false`) | shown; hide it with `hideSelectionPanelExpand: true` |

The selection panel also starts hidden when the iframe is narrower than 1024 px.
Keeping the new defaults or pinning the v3 values is a product decision; ask the
user, do not decide for them.

## Backend and security policy

Only for apps that host their own `api.*` endpoints or set a Content Security
Policy. These changes live outside the frontend code: name the endpoints the app
configures and ask who owns the backend change when it is not in this repo.

| | v3 | v4 |
| --- | --- | --- |
| CORS origin on `api.*` endpoints | `https://v3.email-assets.topol.io` | `https://v4.email-assets.topol.io` |
| List autosaves | `GET AUTOSAVES` | `GET AUTOSAVES` |
| Create autosave | `POST AUTOSAVE` | `POST AUTOSAVES` |
| Read autosave | `GET GET_AUTOSAVE/{key}` | `GET AUTOSAVES/{key}` |
| Saved sections | `SAVED_SECTIONS` | Same URLs and envelopes; the list may send `type=folder` (return folders only) |
| Comments | `CONVERSATIONS`, `COMMENTS` | Unchanged |
| After each save | Optional `POST api.SAVE` with `{ …params, html, json }` | Removed; persist in `onSave` |

- Autosave params and bodies (`key`, `hostname`, `templateId`, `uuid`,
  `definition`, `current_user_id`) are unchanged, and any 2xx is accepted.
  Before the first autosave of a session, v4 lists autosaves, reads the newest,
  and may create one extra "initial state" autosave. Autosave is skipped while
  an explicit save is running.
- **Deploy order:** the autosave route change must be live before the upgraded
  frontend ships.
- CSP / Permissions-Policy: replace `v3.email-assets.topol.io` with
  `v4.email-assets.topol.io` in `script-src`, `frame-src` and feature
  allowlists. `api.topol.io` is unchanged. The iframe requests `fullscreen`,
  `clipboard-read`, `clipboard-write` and `local-network-access`, scoped to the
  v4 origin.

Details: <https://docs.topol.io/email-editor/guide/v4-migration.html#backend-and-security-policy>.

## Behaviour changes

Runtime differences that no rename reveals. Report them to the user.

- **Awaited saves.** A Promise returned from `onSave` / `onSaveAndClose` keeps
  the saving indicator up until it settles. A rejection shows a saving error and
  reports `onEditorError({ source: "save" })`. After 30 s the editor stops
  waiting and shows an "unconfirmed" notice without `onEditorError`.
- **Unsaved flag.** It clears only after `onSave` settles and only if the
  template did not change meanwhile; v3 cleared it after rendering.
- **Save & Close without `onSaveAndClose`.** v4 calls `onSave` and then closes
  the editor (removes the iframe); v3 did nothing.
- **Window-bar close without `onEditorClose`.** v4 closes the editor itself; v3
  needed the callback. If `onEditorClose` rejects, the editor also closes itself.
- **`onInit` means authenticated.** Method calls made before the editor is
  ready are queued and resolve after initialization. If authentication or init
  fails, the host gets `onEditorError({ source: "authorize" })` and then
  `onEditorError({ source: "init" })`, and the queued calls never settle.
  Recover with `destroy()` and a new editor.
- **Hostname for authorization.** Taken from the parent page through the iframe
  bridge, so a strict `Referrer-Policy` no longer breaks authorization.
- **Templates and account.** Existing templates open in v4 as they are. The API
  key must be enabled for Email Editor v4.

## Leftover greps (must return nothing after either upgrade)

Run them over the files of the playbook's inventory plus the app's env, HTML
and server-template files; put those paths in place of `.`. Over a whole repo,
`userId`, `line-height`, `onError` and `onClose` match hundreds of lines that
have nothing to do with Topol.

Renamed and removed API names:

```sh
grep -rnE "\bTopolPlugin\b|\bid: *['\"]#|callbacks: *\{|savedBlocks|setSavedBlocks|premadeBlocks|syncedRowsEnable|refreshSyncedRows|topBarOptions|onBlockSave|onBlockRemove|onBlockEdit|\bonError\b|\bonClose\b|SAVED_BLOCKS|SYNCED_ROWS|GET_AUTOSAVE|\bAUTOSAVE\b|onEdittedWithoutSaveChanged|updateTestingEmailAddresses|onBlocksAndStructuresVisibilityChange|toggleBlocksAndStructuresVisibility|toggleControlPanel|hideControlPanel|showControlPanelExpand|productMergetagTags|dynamicMergetags|PREMADE_TEMPLATES_KEYWORDS|blockBackgroundColor|structure-margin|line-height|stack-columns|userId" . \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git --exclude-dir=vendor \
  --exclude=package-lock.json --exclude=yarn.lock --exclude=pnpm-lock.yaml --exclude=bun.lock
```

Stale `textOverride` keys:

```sh
grep -rnE "saved_blocks|premade_blocks|save_as_block|synced_row|grammer|personalizate|not_quaranted|line_heigh_|settings_bgc|forms\.stuck|do_not_stuck|invalid_HTML_row|fix_HTML|recommeneded" . \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git --exclude-dir=vendor
```

Only hits inside a Topol config, handler or call count. Read and dismiss:

- `onError` / `onClose` that belong to other libraries or to the app's own
  functions.
- `callbacks: {` on a line that builds the Vue wrapper's `callbacks` prop.
- `userId` outside an `authorize` object (it also matters in the backend's
  nonce payload, which uses `entityId`).
- `line-height` and friends anywhere but the top level of
  `defaultTemplateSettings`: `"line-height"` inside its block-level defaults
  such as `text` or `button` is an MJML attribute and stays.
- Names inside stored template JSON, which is not migrated.
- The app's own variables, functions, routes and database columns that happen
  to contain an old name (`const savedBlocks = …`, `/api/saved-blocks`). They
  keep working; do not rename them as part of the upgrade.
