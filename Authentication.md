# Authentication

The **AUTH** tab applies credentials to a request at send time. Pick a type from
the dropdown; the relevant fields appear. Every credential field supports
`{{variables}}` (see [[Environments and Variables]]), so you can keep secrets in
an environment and reference them here.

## Auth types

### NO AUTH
Getman adds no automatic credentials and skips folder authentication. Any
explicit request headers or query parameters remain in effect.

### INHERIT FROM PARENT

1. Open the folder menu and choose **FOLDER DEFAULTS** → **AUTH**.
2. Choose a scheme, such as **BEARER TOKEN**. Enter a variable such as
   `{{token}}` for the credential and choose **SAVE**.
3. Open a saved HTTP request in that folder. Under **AUTH**, choose
   **INHERIT FROM PARENT**. The hint identifies the source folder and scheme.

Getman searches upwards from the nearest folder. A folder set to **NO AUTH**
stops the search. With no configured ancestor, no automatic credentials are
added. Existing **NO AUTH** requests stay public unless you change them.
On Postman import, omitted auth inherits while explicit `noauth` stops
inheritance.

### BEARER TOKEN
- **TOKEN** field (obscured by default, with a reveal toggle — see [[#Masked credential fields|below]]).
- Adds `Authorization: Bearer <token>`.
- Skipped if the token resolves to empty, or if you already set an `Authorization` header by hand.

### OAuth 2.0

1. Enter the request URL, open **AUTH**, select **OAuth 2.0** and choose a **Grant type**.
2. Enter the **Token URL**, **Client ID** and any scopes separated by spaces. Use HTTPS for provider endpoints. HTTP is allowed for loopback development.
3. For **Client credentials**, use a secret variable such as `{{client_secret}}` in **Client secret**. Literal credentials are saved with the request. **Client authentication** selects **Basic header** or **Request body**.
4. For **Authorization code (PKCE)** on desktop, also enter the **Authorization URL** and register the exact **Callback URL** with your provider. The default is `http://127.0.0.1:8765/callback`. Use a free local port. Public clients can leave the secret empty. Sign in through the system browser and return to Getman.
5. Choose **Get token** to test the exchange or simply **SEND**. An enabled manual `Authorization` header overrides automatic authentication on send.

Getman keeps issued tokens in memory for the request, destination and credentials. When a token expires, the next send refreshes it or requests a new grant. **Forget token** clears the local session for this request. It does not revoke credentials at the provider. Use it if your provider invalidates a token early.

### BASIC AUTH
- **USERNAME** and **PASSWORD** fields (password is obscured with a reveal toggle).
- Adds `Authorization: Basic <base64(username:password)>` (UTF-8).
- Skipped only if **both** username and password are empty after resolution, or if an `Authorization` header already exists.

### API KEY
- **KEY** (the header or query-param name), **VALUE** (the credential, obscured with a reveal toggle — see [[#Masked credential fields|below]]), and **ADD TO** (`HEADER` or `QUERY PARAM`).
- `HEADER` (default): adds `<key>: <value>` unless a header with that name already exists.
- `QUERY PARAM`: appends `<key>=<value>` to the query string.
- Skipped if the key name is empty (the value may be empty).

## Masked credential fields

The secret-shaped fields — Bearer **TOKEN**, Basic **PASSWORD**, and API Key **VALUE** — are obscured by default, each with its own eye icon to reveal it (mirroring the environment-variable editor's reveal toggle). Reveal state is per-field and **session-only** — it's never remembered or persisted, so re-opening the tab (or the app) starts obscured again. The stored value itself is untouched either way; obscuring only affects the on-screen rendering.

## How conflicts resolve

A header you write yourself in the [[Building Requests|HEADERS tab]] always wins over the auto-generated auth header (matched case-insensitively). This lets you override the exact header when needed.

## Variables in credentials

Because every field accepts `{{...}}`, a common pattern is:

1. Create an environment (e.g. *Production*) with `token = abc123`.
2. Set Bearer **TOKEN** to `{{token}}`.
3. Switch environments to send the same request with different credentials.

Unknown variables are left verbatim (so a missing `{{token}}` is visible rather than silently blank).

## In generated code

[[Code Generation]] includes the effective credentials and headers from
your request and its parent folders. Check the snippet before sharing it.
The dialog can substitute actual values from your variables.

## Client certificates

For mutual TLS, pair a PEM certificate and key with an exact host and port in
[[Settings#client-certificate-mtls|Settings → NETWORK → CLIENT CERTIFICATE (mTLS)]].
Getman selects that identity during the TLS handshake. The **AUTH** tab
controls request credentials separately.
