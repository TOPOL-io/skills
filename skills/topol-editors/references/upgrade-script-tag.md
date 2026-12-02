# Playbook: script-tag Email Editor v3 → v4

For pages that load the editor with
`<script src="https://v3.email-assets.topol.io/loader/build.js">` and call
`TopolPlugin.init(...)`, with no `@topol.io/editor*` package. Template JSON is
compatible: v4 opens v3 templates as they are.

Upgrade guide: <https://docs.topol.io/email-editor/guide/v3-to-v4-migration.html>.
The rename tables, changed defaults, backend contract and behaviour changes are
in `v3-to-v4.md`.

The v4 API: the loader defines a global factory
`TopolEmailEditor({ config, ...callbacks })` that returns an editor instance;
`instance.render(container)` mounts the iframe. Options live under `config`,
callbacks are top-level props next to it. Every method returns a Promise. Every
callback receives zero arguments or one object.

## Before / after

```html
<!-- v3 -->
<script src="https://v3.email-assets.topol.io/loader/build.js"></script>
<div id="app" style="height: 100vh"></div>
<script>
  const TOPOL_OPTIONS = {
    id: "#app",
    authorize: { apiKey: "YOUR_API_KEY", userId: "user-123" },
    savedBlocks: sections,
    topBarOptions: ["undoRedo", "save", "previewSize"],
    callbacks: {
      onSave(json, html) {
        saveTemplate(json, html);
      },
      onBlockSave(block) {
        createBlock(block);
      },
      onError(type, message, responseBody) {
        report(type, message);
      },
      onClose() {
        leave();
      },
    },
  };
  TopolPlugin.init(TOPOL_OPTIONS);
  TopolPlugin.load(template);
  // later
  TopolPlugin.setSavedBlocks(sections);
  TopolPlugin.save("en");
  TopolPlugin.destroy();
</script>
```

```html
<!-- v4 -->
<script src="https://v4.email-assets.topol.io/loader/build.js"></script>
<div id="app" style="height: 100vh"></div>
<script>
  const editor = TopolEmailEditor({
    config: {
      authorize: { apiKey: "YOUR_API_KEY", entityId: "user-123" },
      savedSections: sections,
      // was an allowlist of buttons to show; now the buttons to hide
      hideTopbarControls: ["saveAndClose", "changePreview", "previewTestMail", "changeLanguage", "translate"],
    },
    onSave({ json, html }) {
      return saveTemplate(json, html); // returned promise keeps the save spinner until it settles
    },
    onSavedSectionSave({ section }) {
      createBlock(section);
    },
    onEditorError({ source, message, detail }) {
      report(source, message);
    },
    onEditorClose() {
      leave();
    },
  });
  editor.render("#app");
  editor.load(template); // queued until the editor is ready
  // later
  editor.setSavedSections(sections);
  editor.save({ langCode: "en" });
  editor.destroy();
</script>
```

## Steps

### 1. Inventory the integration

Find every touchpoint before editing anything. The editor is often configured in
server-rendered templates as well as JS, so search every source type:

```sh
grep -rnE "email-assets\.topol\.io|TopolPlugin|TOPOL_OPTIONS|TopolEmailEditor|textOverride" . \
  --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=build --exclude-dir=.git --exclude-dir=vendor
```

Then run the two leftover greps of `v3-to-v4.md` over the files found so far
(put their paths in place of `.`): before the migration their hits are the
list of names to rename.

Record for each hit its kind: loader script, options object, init call, method
call, callback handler, `api.*` endpoint, `textOverride` key, CSP/CORS config,
or backend route. Note whether several editors share a page and whether a
backend in this repo serves `api.*` endpoints (autosaves, saved sections,
comments).

Done when every file that touches the editor, its options, its callbacks or its
`api.*` endpoints is listed.

### 2. Switch the loader

Replace the v3 loader URL with
`https://v4.email-assets.topol.io/loader/build.js`. Load it once per page: a
second copy throws `Can not register multiple components with the same tag`
(v3 tolerated a second include). One loader can create several editors.

Done when no `v3.email-assets.topol.io` URL remains in HTML, templates, or JS.

### 3. Rewrite initialization

- Move every option into `config` (required; a missing `config` throws
  `Expected prop "config" to be defined`). Remove `id`.
- Move every callback out of `callbacks` to the top level, next to `config`.
  Ones left inside `config` are stripped.
- Replace `TopolPlugin.init(TOPOL_OPTIONS)` with
  `const editor = TopolEmailEditor({ config, ...callbacks }); editor.render("#app");`.
  `render` takes a selector or an element; a missing element throws
  `Can not find element`. The container needs an explicit width and height; the
  iframe fills 100% × 100%.
- Keep the instance where every later method call can reach it (module
  variable, component state, a `window` property the app already uses).
- Rename `authorize.userId` to `authorize.entityId`; v4 no longer reads
  `userId`, and init fails without `entityId`. The value must be a non-negative
  integer or match `[A-Za-z0-9_-]+`. If the app passes emails or other IDs,
  flag it (see "Cannot be automated").

Done when no `TopolPlugin.init`, `id:` option, nested `callbacks:` key or
`authorize.userId` remains.

### 4. Move method calls onto the instance

Replace every `TopolPlugin.x()` / `window.TopolPlugin.x()` with `editor.x()`,
applying the method table in `v3-to-v4.md`. All methods return promises;
`await editor.save()` where the page must observe completion.

Done when `TopolPlugin` no longer appears anywhere.

### 5. Convert callbacks to object payloads

Rewrite each handler to take `()` or `({ ... })`, applying the callback table in
`v3-to-v4.md`. On a script-tag page a leftover `onClose` or `onError` is worse
than dead code: they are the iframe library's own lifecycle props and fire on
its events, so the handler runs at the wrong time. `onSave` that persists to a
backend should return its promise so the editor's saving indicator waits for it.

Done when every handler matches a v4 signature and none is named `onClose`,
`onError`, `onBlock*`, or another v3 name from the table.

### 6. Rename options

Apply the options table and the `textOverride` table in `v3-to-v4.md`. Unknown
options are stripped silently, and there is no typecheck here, so a missed
rename produces no error; the leftover greps are the only check.

Then put the changed defaults in front of the user and record their decision.

Done when no v3-only option name remains and the defaults decision is recorded.

### 7. Update the backend and security policy (only when present)

Follow `v3-to-v4.md` → *Backend and security policy*: the CORS origin, the
autosave routes, `type=folder` on the `SAVED_SECTIONS` list, the removed
`api.SAVE` POST (move that persistence into `onSave`), and CSP /
Permissions-Policy. Change the backend only when it lives in this repo;
otherwise name the routes and ask who owns them.

Done when no backend route, CORS list or CSP still names the v3 host or the
`AUTOSAVE` / `GET_AUTOSAVE` endpoints.

### 8. Add nonce authentication (default when the repo has a server)

Script-tag pages are usually rendered by a server in the same repo (Laravel,
Rails, Django, …), which is where the nonce endpoint goes. Follow `SKILL.md`
section 4 and `nonce-and-cloud.md`: `getNonce` is a top-level callback next to
`config`, and the endpoint sits behind the app's existing session check. Do it
after steps 2–7 work on the API key. Skip it for a static page with no backend
in the repo, or when the user declined. Add Topol Cloud only when asked.

### 9. Verify

1. Both leftover greps of `v3-to-v4.md` return nothing (or only the dismissed
   false positives), and so does
   `grep -rn "v3\.email-assets\.topol\.io" .` outside `node_modules` and `vendor`.
2. The app builds and its own tests pass.
3. Open the page if you can: `onInit` fires, an existing template loads,
   editing then saving reaches `onSave` with `{ json, html }`, an autosave is
   created and listed, closing the editor works. If you cannot, say so; the
   user does this check.
4. Report every changed file, the decisions taken, and *Behaviour changes* from
   `v3-to-v4.md`. State whether nonce authentication is in place; if it is
   not, say why and what is needed to add it.

## Cannot be automated — always flag these

- **`entityId` format.** IDs with `@`, `.` or other characters now fail init.
  Mapping them changes where users' images are stored and how they are billed;
  the user decides the mapping.
- **Changed defaults.** Smart merge tags, mobile-first, premade templates and
  the selection-panel expand button now default to on. Product decision; ask.
- **Backend deploy order.** The autosave route change must be live before the
  v4 page ships. Tell the user.
- **Account and templates.** The API key must be enabled for Email Editor v4.
  Tell the user to open and save one real template.

## Rules

- Do not touch template JSON: v4 reads v3 templates as they are (`langs[].key`
  inside templates stays `key`).
- Do not add the npm packages to a script-tag app as part of this upgrade.
- Do not rename `onClose` / `onError` handlers of other libraries; only the ones
  passed to the Topol editor.
