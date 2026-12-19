# JavaScript Scripts

HTTP requests support JavaScript in **SCRIPTS**, with **PRE-REQUEST** and
**POST-RESPONSE** editors and an **ENABLED** switch for each stage. Choose an example from the
dropdown and press **INSERT**; **HELP** describes the API. Scripts execute only when you send a request, inside an isolated QuickJS runtime.

**SCRIPT HELP** groups the reference into **WHEN SCRIPTS RUN**, **VARIABLES**,
**REQUEST & RESPONSE**, **JWT & TESTS** and **LIMITS PER STAGE**. Its desktop
dialog keeps a readable width; scroll the content in shorter windows. On narrow
windows it opens as a full-screen reference, with **BACK** and **CLOSE** controls.

## Shared pre-request and post-response scripts

Open a folder's **FOLDER DEFAULTS** → **PRE-REQUEST** and enter a script.
For example, add a header to the outgoing copy of each linked HTTP request.

```javascript
gm.request.headers.set('X-Client', 'Getman');
console.info('Client header added');
```

Use **POST-RESPONSE** to run a common check on each HTTP response.

```javascript
gm.test('Success', () => gm.expect(gm.response.status).to.equal(200));
```

Choose **SAVE**, then open a request under that folder. Go to **SCRIPTS** →
**Review inherited scripts**. Read the folder sources and both request
stages. Choose **TRUST EXACT CONTENT** only if you trust the entire chain.
Moving a request to another chain or changing a source requires fresh review.

At each stage the outermost folder runs first, then each nested folder, then the enabled
request script. Each has a separate JavaScript scope. Pass data with
`gm.variables` rather than JavaScript globals. **CONSOLE** and **TESTS** label
the source. An error or failed pre-request test prevents the HTTP call and
discards proposed environment writes from the chain.

At most 32 scripts per stage share one second of execution, 256 KiB of
source, 200 tests and 200 console messages totaling up to 64 KiB. The
post-response stage has its own budget.

## JWT session data in a payload

Select an environment containing `access_token`, then put this in PRE-REQUEST:

```javascript
const claims = gm.jwt.decode(gm.variables.get('access_token'));
gm.variables.set('session_id', claims.session.id);
gm.request.headers.set('X-Session', claims.session.id);
gm.request.setBody(JSON.stringify({sessionId: claims.session.id}));
```

`gm.jwt.decode` decodes the payload of a three-segment JWS. It does not verify its
signature or expiry. JWE and malformed tokens fail explicitly. Use a raw request
body for `setBody`; other body modes can use `{{variables}}` in their fields.
The saved editor and history retain the original template.

## Capture a login token and test the response

In POST-RESPONSE:

```javascript
const body = gm.response.json();
gm.environment.set('access_token', body.token);
gm.test('Login succeeded', () => gm.expect(gm.response.status).to.equal(200));
gm.test('Token returned', () => gm.expect(body.token).to.be.a('string'));
console.info('Login checked');
```

Select an environment before writing environment variables. Changes target the
environment selected when SEND started, even if you switch environments while
it runs. Writes finish before SEND completes, so the next request sees them.

## API

| API | Purpose |
|---|---|
| `gm.variables.get/has/set/unset(name, ...)` | Temporary variables layered over the environment and collection. Unset reveals the lower layer. |
| `gm.environment.get/has/set/unset(name, ...)` | Read the selected environment and propose persistent changes. |
| `gm.request.url/method/body` | Request template snapshot. |
| `gm.request.setUrl/setMethod/setBody` | Change the sent copy in PRE-REQUEST; body must be raw. |
| `gm.request.headers.get/set/unset` | Case-insensitive headers; mutation is pre-request only. |
| `gm.response.status/durationMs/text()/json()/header(name)` | HTTP response, post-response only. |
| `gm.response.lookup(path)` | JSONPath `{found,value}`; null is distinct from missing. |
| `gm.jwt.decode(token)` | Decode JWS payload without signature verification. |
| `gm.base64.encode/decode`, `gm.base64url.encode/decode` | UTF-8 text conversion with invalid-data checks. |
| `gm.test(name, callback)` | Ordered synchronous or asynchronous tests. |
| `console.log/info/warn/error` | Bounded console output. |

Variable values may be strings or JSON-compatible values. Objects/arrays become
JSON text; strings remain unchanged. Undefined, cycles, functions, BigInt and
nonfinite numbers are rejected.

Assertions support `gm.expect(value).to.equal(expected)`, `.to.deep.equal`,
`.to.be.a(type)`, `.to.contain`, `.to.be.lessThan`, `.to.be.greaterThan`,
`.to.be.within(low, high)`, `.to.exist`, and `.to.not.equal`. Equality is strict;
`within` includes both endpoints; `exist` accepts null but excludes undefined.
A failed test does not prevent the following tests. Top-level `await` is supported.

## Results and failures

**TESTS** shows stage, name, pass/fail and assertion errors. **CONSOLE** shows logs
and errors, including failures before HTTP. Click a diagnostic to open its script
stage and source location. Running stages show **Running pre-request script** or
**Running post-response script**. Getman reports cancellation separately.

A pre-request error or failed test blocks HTTP and discards that stage's variable
patch. A post-response error preserves the HTTP response and completed diagnostics
but discards its patch. A failed assertion in an inherited post-response chain
stops the chain and discards all pending writes from that stage. An assertion
failure in a standalone post-response script still allows valid writes. HTTP 4xx/5xx responses run post-response scripts;
network failures without an HTTP response do not.

Cancellation, resend and closing a tab stop old work from publishing results or
starting new effects. An already admitted storage write may finish; sent HTTP
cannot be undone. Switching tabs does not cancel a request.

## Trust and limits

Imported or externally changed source requires **TRUST SCRIPTS**. The
**REVIEW SCRIPTS** dialog shows both stages; **TRUST EXACT CONTENT** approves only
that displayed content. Editing a trusted standalone request keeps subsequent local
edits trusted. Editing an untrusted import does not approve its untouched code.
Trust is local to this installation/request identity and is never exported.

Per stage: **1 second**, **32 MiB JavaScript heap**, **256 KiB source**, **8 MiB
input**, **1 MiB output**, **200 tests**, and **200 console messages / 64 KiB**.
At most two scripts execute concurrently. Logs truncate visibly; other exceeded
limits fail the stage. Native execution uses an isolate; web uses bundled offline
WASM in a Worker. The heap quota is not a limit on the whole app's memory.

There is no Node, npm, fetch, filesystem, DOM, external module loading, JWT
signing or Postman `pm.*` compatibility. WS/SSE/MCP
requests do not run these HTTP hooks.

Known secret values, including values assigned to existing secret keys during
a script, are masked in results. Arbitrary transformations may evade literal
masking. Prefer environment variables over literal credentials in source.

The unused Rules feature was removed. There is no migration; old Rules storage
is neither opened nor deleted automatically.
