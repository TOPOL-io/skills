<p align="center">
  <a href="https://topol.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://docs.topol.io/topol-logo-white.svg">
      <img src="https://docs.topol.io/topol-logo-dark.svg" alt="Topol" width="180">
    </picture>
  </a>
</p>

<h1 align="center">Topol editors — skills for AI coding agents</h1>

<p align="center">
  Integrate and upgrade the <a href="https://docs.topol.io/email-editor/guide/introduction.html">Email Editor</a>
  and <a href="https://docs.topol.io/landing-page-editor/guide/introduction.html">Landing Page Editor</a>
  from Claude Code, Codex, Cursor, Copilot and any agent that reads skills.
</p>

<p align="center">
  <a href="https://docs.topol.io">Docs</a> ·
  <a href="https://www.npmjs.com/package/@topol.io/editor">npm</a> ·
  <a href="https://docs.topol.io/changelog/about-changelog.html">Changelog</a> ·
  <a href="https://topol.io/contact">Contact</a>
</p>

---

## Skill

One skill, [`topol-editors`](skills/topol-editors/SKILL.md), covers every Topol editor task. It
surveys the host repo first (no integration, `@topol.io/editor*` 0.x, a prerelease, stable 1.x, or
the plain `<script>` loader), tells you what it found, and follows the matching playbook:

| You ask for | The repo has | What the skill does |
| --- | --- | --- |
| An editor (Email, Landing Page, or both) | No Topol integration | First-time integration on `@topol.io/editor*` 1.x: picks the package for the framework, wires options, callbacks, the API key and nonce authentication |
| The Landing Page Editor | npm 1.x | Adds it next to the Email Editor |
| The Landing Page Editor | npm 0.x (`0.3.0`) | Explains that it needs 1.x, migrates the Email Editor code after your go-ahead, then adds it |
| The Landing Page Editor | Script-tag Email Editor | Adds it on its own; the Email Editor page stays as it is |
| An upgrade | npm 0.x or a `1.0.0` prerelease | 0.x → 1.x (Email Editor v3 → v4): instance API, object callback payloads, section and `entityId` renames, renamed types, Svelte 5 callback props, v4 loader |
| An upgrade | Script tag v3 (`TopolPlugin.init`) | v3 → v4 loader and `TopolEmailEditor` instance, renamed options and callbacks, autosave endpoints and CORS |

The Topol editors (Email Editor, Landing Page Editor, more to come) ship together in the
`@topol.io/editor*` npm packages (`editor`, `editor-react`, `editor-vue`, `editor-svelte`); both can
also be embedded with a plain `<script>` tag. Every route runs the project's own checks and reports
the decisions only a human can make.

**Nonce authentication is the default.** On every route, when the repo has a server that can host
the endpoint, the skill plans [nonce authentication](https://docs.topol.io/email-editor/guide/nonce-authentication.html)
as the last stage: it finishes the work you asked for, then asks before adding the endpoint. For a statically hosted app
it keeps the API key and reports what the backend needs.

| Integration | Email Editor | Landing Page Editor |
| --- | --- | --- |
| npm `@topol.io/editor*` 1.x (`^1`, `latest`) | v4 | v1 |
| npm `@topol.io/editor*` 0.x (`0.3.0`) | v3 | not available |
| Script tag | v3 or v4 loader | v1 loader |

> **Versions.** 1.x is the stable line and the `latest` dist-tag; the skill installs `^1`. `0.3.0`
> (Email Editor v3 API) is the previous major. The `1.0.0` prereleases differ from the release and
> have their own playbook. `@topol.io/editor-svelte` 1.x needs Svelte 5.

> **Coming from the 3.x skills?** `topol-editors-integration`, `topol-editors-upgrade-v1` and
> `topol-editors-upgrade-email-v4` are merged into `topol-editors`. Remove the old ones and install
> this one.

## Install

Pick one path. The plugin is a managed, read-only bundle; skills.sh copies editable
markdown into your project.

**Claude Code plugin**

```
/plugin marketplace add TOPOL-io/skills
/plugin install topol-editors@topol
```

**skills.sh** (Claude Code, Codex, Cursor, Copilot, …)

```bash
npx skills@latest add TOPOL-io/skills            # install
npx skills@latest use TOPOL-io/skills@topol-editors   # one-off, no install
```

**Manual.** Point your agent at `skills/topol-editors/SKILL.md` and its `references/`
directory. Cursor rules, Copilot instructions and `AGENTS.md` accept the same content.

## Usage

Run inside the app that embeds the editor. The quickest start is to call the skill with no request:
it looks at the repo and offers the options that fit it (integrate, upgrade, add the Landing Page
Editor, add nonce authentication).

```
> /topol-editors
```

Or say what you want:

```
> add the Topol email editor to this app
> add a Topol landing page editor screen
> what would it take to get the Topol landing page editor into this app?
> upgrade this app to @topol.io/editor 1.x (Email Editor v4)
> upgrade our script-tag Topol email editor from v3 to v4
```

## Documentation

| | Email Editor | Landing Page Editor |
| --- | --- | --- |
| Getting started | [Guide](https://docs.topol.io/email-editor/guide/getting-started.html) | [Guide](https://docs.topol.io/landing-page-editor/guide/getting-started.html) |
| npm & frameworks | [NPM & Frameworks](https://docs.topol.io/email-editor/guide/js-frameworks.html) · [Next.js](https://docs.topol.io/email-editor/guide/integration-nextjs.html) | [NPM integration](https://docs.topol.io/landing-page-editor/guide/npm-integration.html) |
| Options reference | [Options](https://docs.topol.io/email-editor/reference/topol-options.html) · [Plugin API](https://docs.topol.io/email-editor/reference/topol-plugin.html) | [Options](https://docs.topol.io/landing-page-editor/reference/topol-options.html) · [Plugin API](https://docs.topol.io/landing-page-editor/reference/topol-plugin.html) |
| Callbacks | [Callbacks](https://docs.topol.io/email-editor/guide/callbacks.html) | [API](https://docs.topol.io/landing-page-editor/guide/api.html) |
| Nonce authentication | [Guide](https://docs.topol.io/email-editor/guide/nonce-authentication.html) | [Guide](https://docs.topol.io/landing-page-editor/guide/nonce-authentication.html) |
| Migrations | [NPM packages v1](https://docs.topol.io/email-editor/guide/npm-v1-migration.html) · [Email Editor v4](https://docs.topol.io/email-editor/guide/v4-migration.html) · [Script tag v3 → v4](https://docs.topol.io/email-editor/guide/v3-to-v4-migration.html) | [Email vs. Landing Page Editor](https://docs.topol.io/landing-page-editor/guide/email-editor-vs-landing-page-editor.html) |

Packages on npm: [`@topol.io/editor`](https://www.npmjs.com/package/@topol.io/editor) ·
[`@topol.io/editor-react`](https://www.npmjs.com/package/@topol.io/editor-react) ·
[`@topol.io/editor-vue`](https://www.npmjs.com/package/@topol.io/editor-vue) ·
[`@topol.io/editor-svelte`](https://www.npmjs.com/package/@topol.io/editor-svelte)

## License

Apache-2.0 · © [Topol.io](https://topol.io)
