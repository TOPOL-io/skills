# Lookup: nonce authentication and Topol Cloud

## Nonce authentication

The setup Topol recommends for every integration, for the Email Editor and the
Landing Page Editor. The API key alone keeps working, so nothing depends on it.
Passing a `getNonce` callback switches the editor from the public API key alone
to short-lived `nc_` nonces that the app's backend creates with the Secret key.
It is standalone: there is no separate option, the presence of the callback
enables it, and templates, autosaves, images, comments and sections keep using
the host's `api.*` endpoints and callbacks.

When to add it: by default on every route, when the repo has a server that can
host the endpoint; `SKILL.md` section 4 has the decision. The Secret key is the
one thing only the user can supply: they copy it from their Topol account into
the server's environment. Never ask for it in chat and never write it into a
committed file.

```ts
async getNonce() {
  // Runs on the host page with first-party session cookies.
  const response = await fetch('/api/topol/nonce', { method: 'POST' });
  if (!response.ok) throw new Error('Could not get a Topol nonce');
  return (await response.json()).nonce;   // a fresh nc_ token
}
```

- **`authorize.apiKey` with nonces.** With `getNonce` the app may leave
  `authorize.apiKey` out (Topol Cloud still needs it); the nonce then names the
  credential. Keep it when the app already passes it. The backend needs the
  public key either way, as `credPk` in the nonce payload.
- **Where it goes.** Core and the script-tag factories: a top-level callback
  next to `config`. React and Svelte: the `getNonce` prop. Vue: a member of the
  `callbacks` prop (never an event). Type: `INonceAuthCallbacks['getNonce']`.
- **The backend endpoint** answers only signed-in users, binds the nonce to the
  same `entityId` as `authorize.entityId` (taken from the session, not from the
  request), expires it within an hour, and keeps the Secret key (`sk_`) on the
  server. It signs the nonce itself, with no call to Topol:

  ```ts
  import { createHash, createHmac } from 'node:crypto';

  // nc_<base64url(payload)>.<base64url(HMAC-SHA256(base64url(payload), key))>
  export function signTopolNonce(entityId: string | number): string {
    const raw = process.env.TOPOL_SECRET_KEY;                  // server-only
    // The public key: read the variable the app already uses for authorize.apiKey
    // (NEXT_PUBLIC_…, NUXT_PUBLIC_…, VITE_…). Do not introduce a second one.
    const apiKey = process.env.TOPOL_API_KEY;
    if (!raw || !apiKey) throw new Error('Topol keys are not configured');
    const secret = raw.startsWith('sk_') ? raw : `sk_${raw}`;  // keys issued before the prefix
    const key = createHash('sha256').update(secret).digest('hex');
    const payload = {
      credPk: apiKey,                            // the same value as authorize.apiKey
      entityId: String(entityId),                // the same value as authorize.entityId
      exp: Math.floor(Date.now() / 1000) + 3600, // whole Unix seconds, one hour at most
    };
    const body = Buffer.from(JSON.stringify(payload)).toString('base64url');
    const signature = createHmac('sha256', key).update(body).digest('base64url');
    return `nc_${body}.${signature}`;
  }
  ```

  Expose it as `POST /api/topol/nonce` (or the app's own convention) returning
  `{ nonce }`, behind the app's existing session check. The public key is
  usually already in a browser-exposed variable; the server reads that same
  variable. A missing key must fail the request: a nonce signed without
  `credPk` looks valid and is rejected by the editor.
  For another backend language, port this function: HMAC-SHA256 keyed with the
  SHA-256 hex digest of the Secret key, URL-safe Base64 without padding. PHP code
  and the full format are in the guides:
  <https://docs.topol.io/email-editor/guide/nonce-authentication.html>,
  <https://docs.topol.io/landing-page-editor/guide/nonce-authentication.html>.
- **Session handling.** Use the app's existing session handling for the
  endpoint; when you cannot find it, ask instead of inventing one. Never ship an
  endpoint that signs a nonce for whoever calls it. Never sign nonces in the
  browser.
- **Errors.** The editor refreshes the nonce before it expires and retries once
  on a rejected nonce. A first nonce that cannot be obtained reports
  `onEditorError` with `source: 'authorize'`; a later refresh failure reports
  `source: 'nonceAuth'` while the editor keeps working on the last valid nonce.
  A `getNonce` without a working endpoint stops the editor from starting.

## Topol Cloud

Add it only when the user asks. Cloud (Email Editor) moves templates, autosaves,
images, comments, sections, multilanguage and test-send into Topol's backend. It
runs on nonce authentication, so set up `getNonce` first.

```ts
const editor = await EmailEditor.init({
  config: {
    authorize: { apiKey: "your-public-key", entityId: "user-123" },
    cloud: { enabled: true, templateId: 123, features: { images: false } },
  },
  getNonce, // required
  onCloudSave({ templateId, name, langCode }) {},
  onCloudTemplateChange({ type, templateId, name, folderId }) {}, // type: rename | delete | duplicate | move
});
```

- `cloud.enabled` needs `getNonce`; `init` rejects without it.
- Each feature can be switched back to external behaviour with
  `features.<name>: false`. Cloud-active features ignore their external `api`
  endpoints and callbacks and warn about them. `onSave` and `onTestSend` do not
  fire for Cloud-owned persistence and test-send; `onSaveAndClose`, lifecycle,
  error and notification callbacks still do. `instance.save()` works in either
  mode.
- `cloud.templateId` opens a stored template; omitting it opens the Cloud
  template browser. `config.templateId` is ignored in Cloud mode. A new
  template's id arrives via `onCloudSave`.
