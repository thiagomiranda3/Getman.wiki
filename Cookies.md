# Cookies

Getman keeps a persistent **cookie jar** so session-based auth just works across
requests — like a browser, but under your control.

## How the jar works

- **Stored automatically:** `Set-Cookie` headers from responses are parsed and saved, keyed by `domain | path | name` (a new value for the same key replaces the old one). Cookies set by **redirect responses** are captured too — a login `302` that sets a session cookie works exactly as it does in a browser, and the cookie is already sent on the redirected request itself.
- **Sent automatically:** before each request, matching cookies are attached to the `Cookie` header. Matching follows the browser rules — domain (a cookie set **without** a `Domain` attribute is *host-only* and matches that exact host; with `Domain=example.com` it also matches subdomains), path prefix (no `Path` attribute defaults to the setting URL's directory), `Secure` (HTTPS only), and expiry (expired cookies are skipped).
- **Persistent:** the jar survives restarts (stored locally; see [[Data Privacy and Storage]]).

You can also see the cookies a single response set in the [[Responses|COOKIES tab]].

## The cookie manager

Open **[[Settings]] → COOKIES → MANAGE** to inspect and prune the jar.

- Cookies are **grouped by domain** (alphabetical), then by name/path. Expired cookies are pruned automatically — the list only ever shows cookies that can still be sent.
- Each cookie shows `name = value` and its flags: `path=…`, `Secure`, `HttpOnly`, and `session` (no expiry).
- **Delete one:** click the trash icon on a cookie ("Delete cookie?" confirm).
- **Clear all:** the **CLEAR ALL** button wipes the whole jar ("Clear cookies?" confirm).

There's also a **CLEAR** button directly in the Settings COOKIES row to empty the jar without opening the manager.

## Tips

- If a server keeps rejecting you after a logout/login change, clear the relevant cookies in the manager.
- Cookies are matched per-URL, so the same jar serves multiple hosts safely.
