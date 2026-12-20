# Building Requests

Everything about composing an HTTP request: method, URL, query params, headers,
and the five body types. Authentication has its [[Authentication|own page]].

## Method

A dropdown next to the URL selects the HTTP method. Supported methods:

> **GET · POST · PUT · DELETE · PATCH**

(The method dropdown is only shown for HTTP requests — WebSocket/SSE requests use a different control; see [[Realtime WebSocket and SSE]].) New tabs default to **GET**.

## URL bar

Enter a URL with or without a scheme. For example, `api.example.com/users` uses HTTPS and `localhost:3000/users` uses HTTP. Getman chooses after resolving variables and preserves the original text. HTTP is the default for loopback, private and link-local IPs, local names ending in .localhost or .local, and port 80. Port 443 uses HTTPS. An explicit scheme always wins. Getman never retries using another scheme.

Press **`Cmd/Ctrl + L`** to focus the URL field. The field highlights
**`{{variables}}`** as you type and keeps the cursor in place during updates.
Resolved variables and unknown variables use different colours. See
[[Environments and Variables]].

**SEND** stays at the right edge of the toolbar. It changes to **CANCEL**
while the request is in flight, or **STOP** on narrow screens. Look for
**Sending request…** in the response area.

On narrow screens, open the **overflow menu** to find **Generate code**.
See [[Code Generation]].

### URL autocomplete

Type **3 or more characters** and a dropdown offers whole-URL suggestions pulled from your [[History|history]] and saved [[Collections|collection]] requests — prefix matches (URL starts with what you typed) are listed above plain substring matches, duplicates are collapsed, and a suggestion identical to what you've already typed is never shown. **↑ / ↓** to move the highlight, **Enter** or **Tab** to accept (replaces the whole field), **Esc** to dismiss. This is separate from — and never interferes with — the `{{variable}}` autocomplete: while your cursor sits inside an in-progress `{{` token, variable suggestions take over instead.

### Smart Paste

Paste into the HTTP URL field or use **Smart Paste** from the [[Command Palette]]. Review the suggested change and choose **Apply**. Nothing is sent automatically.

- JSON objects and arrays replace the raw **BODY** and keep the HTTP method.
- A JWT or `Bearer …` configures **AUTH** and removes a conflicting Authorization header.
- Header lines merge into **HEADERS**. A query like `?tag=a&tag=b` updates **PARAMS** and preserves repeated keys. Matching fields are replaced.
- A block of `.env` assignments prompts for a new environment name. Review which keys are marked secret before sharing.
- OpenAPI and Swagger documents open the import preview.

Ordinary text pastes at the current URL selection. Pasting cURL directly into the URL field continues to replace the entire request immediately.

### Paste a cURL command

Paste any command starting with `curl ` directly into the URL field. Getman runs it through its cURL parser and fills the whole request in one step:

- **Method** from `-X` / `--request` (defaults to GET).
- **URL** from the positional argument or `--url`.
- **Headers** from each `-H` / `--header` (`Key: value`).
- **Body** from `-d` / `--data*` (multiple `-d` flags are joined with `&`). `-d @file` / `--data-binary @file` become a binary file body; `--data-raw` always keeps its text literally (curl semantics). Browser **"Copy as cURL"** commands paste correctly, including the `$'…'` quoting Chrome/Firefox emit when the body contains an apostrophe.
- `-G` / `--get` converts data into query params and forces GET.
- `-u` / `--user` becomes a `Authorization: Basic …` header.
- `-b` / `--cookie` becomes a `Cookie` header.
- Flags it doesn't model (`-A`, `-e`, `-o`, `-x`, `--compressed`, `-s`, `-L`, …) are skipped gracefully.

After parsing, a JSON body is auto-beautified for you. An invalid pasted cURL command shows an error.

## PARAMS tab

The query string and the PARAMS tab are **two views of the same data**:

- Editing a row rewrites the URL's query string (base URL and `#fragment` preserved).
- Editing the URL's query updates the rows.
- Rows are an ordered key/value list; duplicates are allowed and order is kept.
- The last (empty) row auto-spawns a new empty row as you type — no "add" button needed.
- Delete a row with its trash icon. Rows with an empty key are not sent.
- Values support `{{variables}}`.

## HEADERS tab

A key/value editor for request headers (a map — last value wins for a repeated key). Same editing model as PARAMS (auto-adding rows, trash to delete). Header **values** support `{{variables}}`.

### The `Content-Type` row follows the body type

Every new request starts with `Content-Type: application/json` and `Accept: */*`. When you switch the body type on the BODY tab, the `Content-Type` row is rewritten to match — `application/json` (RAW, GRAPHQL), `application/x-www-form-urlencoded` (FORM), `multipart/form-data` (MULTIPART), `application/octet-stream` (BINARY); NONE removes it. A value you typed yourself (say `text/xml`) is never touched, and a row you unchecked stays unchecked. Requests imported from Postman, cURL or OpenAPI get the row too, so the generated code always carries the right type.

### Auto-generated headers

Below the editor, **AUTO-GENERATED HEADERS (N)** lists what the HTTP client adds on its own when the request is sent (like Postman's auto-generated headers): `Host` and `Content-Length` (calculated when the request is sent), `User-Agent` and `Accept-Encoding: gzip` (the client defaults), the header generated by the AUTH tab, and the implied `Content-Type` if no row sets one. Click the label to collapse or expand the list. Rows you can sensibly change have an **+** button — it copies the row into the editable headers above (unchecking or editing it there then applies). Cookies from the cookie jar are managed in [[Cookies]], not here.

## Recent values

In **PARAMS** or **HEADERS**, click the history icon in a supported value
field to see **Recent values**. Select a value to insert it without sending.
Getman offers up to eight distinct values from the same URL before the query
string, newest first. Supported keys include `page`, `limit`, `sort`, `status`,
`Accept` and `Content-Type`. Authorization, cookie and arbitrary custom fields
are excluded. The list comes from [[History]] and clears with it.

## Enable/disable a row (params & headers)

The last row keeps its drag handle, checkbox, duplicate button and trash icon visible but disabled while empty. Enter a key to activate the controls. If you type a value first, the trash icon becomes available so you can discard the draft.

Uncheck a row's **checkbox** to disable it without deleting it.

- **Disabled rows are greyed out** and excluded from the URL / outgoing headers — and from every code-gen target — at send time.
- **PARAMS:** a disabled row is "parked" outside the query string but keeps its display position — re-checking the box puts it right back where it was, live in the URL again. A parked row is read-only until you re-enable it.
- **HEADERS:** a disabled row stays inline in the headers map (its key just doesn't get sent); it's still editable while disabled.
- Disabled state round-trips through Postman export/import (as Postman's native disabled flag) and the git workspace mirror.

## Drag-to-reorder & duplicate (params & headers)

Each row has a **drag handle** on the left and a **duplicate button** next to the trash icon. Both stay visible but inactive on unchecked rows. You can still re-enable or delete those rows.

- **Drag** a row by its handle to reorder it among the other enabled rows.
- **Duplicate** inserts a copy directly below the source row. On PARAMS the copy is an exact duplicate (query strings allow repeated keys); on HEADERS — where keys must be unique in the map — the copy's key gets a `-copy` suffix, incremented (`-copy-copy`, …) until it's unique.

## Bulk edit (params & headers)

On both the PARAMS and HEADERS tabs there's a toggle to edit many entries at once as plain text — handy for pasting a block from somewhere else.

- The toggle is labelled **Bulk edit** (switches to text mode) and **Edit as rows** (switches back).
- In bulk mode you get a single multiline text field where each line is `key: value`:
  - The line is split on the **first** colon; the key and value are each **trimmed**.
  - **Blank lines are ignored.**
  - A line with **no colon** becomes a key with an empty value.
  - A line starting with **`//`** (Postman's convention) is a **disabled row** — the `//` is stripped and the row appears unchecked back in row view.
- Switching back to rows turns the text into the usual key/value rows (and vice-versa) — bulk and row modes are two views of the same data, including which rows are disabled.

Notes:

- Bulk edit is available on **Params and Headers only**. The environment-variable editor doesn't have it (it has secret toggles instead — see [[Environments and Variables]]).
- The mode is a **transient view preference**: it resets to rows when the tab reloads.
- `{{token}}` highlighting isn't shown in bulk mode (it's plain text); it returns in row mode.
- A value that contains a **newline** is shown escaped as `\n` in bulk mode (and `\` as `\\`) so one row stays one line; switching back to rows restores the real characters.

## BODY tab

Pick a body type with the chips: **NONE · RAW · FORM · MULTIPART · BINARY · GRAPHQL**. Switching also rewrites the `Content-Type` row on the HEADERS tab (see above).

### NONE
No request body. Shows "THIS REQUEST HAS NO BODY". The automatic `Content-Type` row is removed (a value you typed yourself stays).

### RAW
A full code editor for free-form text — typically JSON.

- **Syntax highlighting** for JSON (line-by-line).
- **Collapse / expand** JSON objects and arrays — click the ▾/▸ chevron in the gutter (next to the line numbers) to fold a region, like VS Code or Postman. Click again to unfold.
- **Find panel** with `Cmd/Ctrl + F` (selected text is pre-filled and pre-selected in the find box).
- **Beautify** with `Cmd/Ctrl + B` (or the wand button) — pretty-prints JSON off the UI thread.
- `{{variables}}` are resolved at send time.
- `Content-Type` is `application/json` unless you change the row on the HEADERS tab (a header-less raw body is sent as JSON either way, and the generated code says so).

### Large code-editor bodies (v1.12.1 and later)

Large request bodies and GraphQL variables load with a progress indicator
while the desktop app prepares the editor. **Beautify** also prepares large
formatted documents in the background; a newer edit wins if you keep typing
while formatting is in progress.

To keep very long minified lines manageable, code editors skip syntax and
variable colors on lines longer than **8,192 characters**, and normally display
only the first **16,384 characters** of a line followed by an ellipsis. The
complete text is retained for copying, saving and sending; this is not a
request-size limit. **Beautify** can split JSON into shorter lines, although
an individual very long JSON string remains a long line.

For documents containing a line longer than the preview limit, **Find** opens
a search preview. It searches the complete text and shows a small region
around each match, including matches beyond the visible prefix. Close search
(or press **Esc**) to resume editing. Selected text prefills this search field
only when the selection is at most 1,024 characters.

These limits also apply to other views using the shared code editor. Browser
builds do not gain desktop isolate parallelism automatically. These changes
reduce heavy editor work; they do not guarantee that every operation is
instantaneous.

### JSON field completion and syntax feedback

In **RAW** bodies with a JSON `Content-Type` (`application/json` or a type ending
in `+json`), Getman suggests property names you have previously added while
editing request bodies. The same assistance is available in the GraphQL
**VARIABLES (JSON)** editor. GraphQL **QUERY** text and non-JSON raw bodies offer
variable completion without learning JSON fields.

- Start typing a JSON property name **with or without quotes** to see
  suggestions beside the caret. For example, accepting `sessionId` after typing
  `sess` inserts `"sessionId": `. If you already typed the opening quote,
  Getman completes the name without duplicating quotes. Existing colons and
  values are preserved. Names that start with your text appear first, then
  matches are ranked by usage. This applies to property names, not JSON values.
- Use **Complete body** — **`Option + Space`** on macOS (since v1.11.1) or **`Ctrl + Space`** on Windows/Linux — to open suggestions
  explicitly.
- **↑ / ↓** selects a suggestion, **Enter** or **Tab** accepts it, and **Esc**
  closes the menu. Completion replaces the current token while keeping existing
  quotes, colons, and paired braces intact.
- Type `{{` to suggest environment, collection, and dynamic variables instead.
  Secret value previews are masked. See [[Environments and Variables]].

The field dictionary is shared across request editors and survives restarts.
It learns names from nested objects and arrays, including a complete property
name whose value is still being typed. Opening or restoring a body and moving
the caret do not increase its counts. During one editor session, a name gains
usage only when its occurrence count exceeds the highest count already seen;
undoing or temporarily breaking JSON and fixing it does not count those same
occurrences again. Additions save after a short pause in typing, with pending
additions saved when the editor closes. Response bodies are never learned.

Only names and usage counts are stored, never field values. The dictionary
retains up to **2,000 names**, each at most **255 UTF-8 bytes**. Completion and
learning are available for bodies up to **1,048,576 UTF-16 units** (roughly one
million ordinary characters). See [[Data Privacy and Storage]].

If JSON syntax is invalid, an advisory appears below the editor:
**JSON syntax: … (line …, column …)**. Click it to move the caret to the first
error. It updates after a short typing pause and **does not block SEND**.
Complete `{{variables}}` are accepted inside strings or as unquoted values;
this checks the template's syntax, not whether the resolved values will produce
valid JSON. Unknown variables are handled by the existing unresolved-variable
warning beside SEND.

### GRAPHQL

Choose **GRAPHQL** in **BODY**. Enter the operation in **QUERY** and provide
its variables as a JSON object in **VARIABLES (JSON)**. You can edit offline.

To get field suggestions, open **GraphQL explorer** beside **QUERY** and choose
**Load schema**. This sends an introspection request using the current headers
and authentication. It skips scripts. Close the explorer to keep writing, or
choose **Use query** to replace the query after reviewing it.

Start typing inside a selection, such as `{ user { na`, to see fields on that
type. **Option + Space** on macOS or **Ctrl + Space** on Windows and Linux
opens the list manually. Use **Tab** or **Enter** to insert the selected
field. Type `(` after a field for unused arguments. After an argument's
colon, type `$` for compatible variables declared in this operation.
For example, a declaration of `$key: ID!` makes `$key` available for
`lookup(id: $key)` when the field expects `ID!`.

**Missing required argument** flags an omitted non-null argument with
no default. **Unknown field** marks the first unrecognized name.
Both warnings are advisory. Typing stays offline. The editor skips
unresolved fragments and does not fully validate argument values.

Changing the URL, credentials, headers or variables can require another
**Load schema**. Getman keeps up to four loaded tab schemas in memory and
skips field checks for queries over 65,536 characters.

### FORM (`application/x-www-form-urlencoded`)
A key/value editor (text only). All non-empty-key rows are URL-encoded into the body, and `Content-Type: application/x-www-form-urlencoded` is set automatically. Names and values support `{{variables}}`.

### MULTIPART (`multipart/form-data`)
A key/value editor where each row is either **text** or a **file**:

- Toggle a row to file mode and click **CHOOSE FILE** / **CHANGE FILE** to pick from disk.
- Text field names and values support `{{variables}}`; **file paths do not** (use a literal path).
- An optional per-file content type is honoured when set.
- The HEADERS row shows `multipart/form-data`; the boundary is appended automatically when the request is sent.
- If a chosen file is missing at send time, Getman surfaces a clear error response instead of failing silently.
- File picking needs the **desktop/mobile** app (not the web build).

### BINARY (`application/octet-stream`)
Send the raw bytes of a single file. Click **CHOOSE FILE** / **CHANGE FILE** to pick it. `Content-Type` defaults to `application/octet-stream` unless you set one explicitly. Desktop/mobile only.

## Sending & cancelling

- **Send:** click **SEND**, press **`Cmd/Ctrl + Enter`**, or press plain **`Enter`** while the URL field is focused (only there — in multi-line editors Enter inserts a newline). Active environment variables are resolved into the URL, query values, header values, and body before dispatch.
- **Cancel:** while sending, the button shows **CANCEL/STOP** with a spinner — click it to abort. The connection is torn down cleanly and no stale response arrives later. The tab returns to idle (the previous response, if any, is kept).

## What gets resolved at send time

Variables are substituted into: the URL, query-param **values**, header **values**, the body, and auth credentials. Keys (header/param names) and the method are **not** substituted. History stores the **un-resolved** request so you can re-send it under a different environment. Details: [[Environments and Variables]].

## JavaScript preparation and checks

Open **SCRIPTS** for **PRE-REQUEST** and **POST-RESPONSE** JavaScript, including JWT session payloads. See [[JavaScript Scripts]] for runnable examples, trust and limits.

## Request tools

See [[Request Tools]] for **Request preflight**, **GraphQL explorer**, **Snippet library**, **Variable explorer** and HTTP files.
