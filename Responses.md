# Responses

After a send, the response panel shows the result. At the top sit three chips:

- **STATUS** — the HTTP status code, colour-coded (e.g. green for 2xx, red for 4xx/5xx).
- **TIME** — round-trip duration in milliseconds.
- **SIZE** — response body size, human-readable (e.g. `1.5 KB`).

Once a tab has more than one recent response, a **HISTORY** dropdown joins the chips — see [Response history (time-travel)](#response-history-time-travel).

Below them are five tabs: **BODY · HEADERS · COOKIES · TESTS · CONSOLE**. When the previous execution has no script error, a new send keeps the previous response and selected response tab visible. The loading skeleton appears when there is no previous response; before any send, an empty "no response yet" state. A script failure opens **CONSOLE** automatically so its diagnostic is visible.

## Timing waterfall

Click the duration next to the chart icon to open **Timing waterfall**.
The bars show each completed redirect, the final request up to the response
headers, and the time to read the body. The headers interval includes
connection setup, upload and server wait. Getman has no separate DNS, TCP
or TLS measurements. Older responses without measurements show only the
total. The waterfall follows the selected response in the timeline.

## Find in response

A magnifier button opens find wherever you're looking — it adapts to whatever mode the BODY tab is in:

- **PRETTY / RAW** (and large responses you've opted into highlighting for) open the code editor's own find panel (`Cmd/Ctrl + F`).
- **TREE** jumps focus straight to the [tree's own filter field](#tree-view).
- **A large body without syntax highlighting** (raw or formatted) opens a dedicated **windowed find bar**: type a query and it scans the whole body off the UI thread, then renders only a window of text around the current match (so stepping between matches renders only a small excerpt) with a **match-count indicator** (`3/57`) and **‹ ›** buttons to step between matches. **Enter** steps to the next match, **Shift+Enter** to the previous. Close it with the **✕**.

**HEADERS** and **COOKIES** have their own magnifier next to their toolbar (see below) since the find button only lives on the BODY tab.

> When a response arrives, the active theme plays a **reaction** scaled to the outcome — a success flourish for 2xx/3xx, an error effect for 4xx/5xx — and the same for network failures and cancellations. See [[Themes and Appearance#reactive-effects]] (and **THEME SOUNDS** in [[Settings]] for optional audio cues).

## BODY tab

### Pretty / Raw / Tree
A **PRETTY / RAW / TREE** toggle sits above the viewer. **PRETTY** formats and syntax-highlights JSON; **RAW** shows the body exactly as received; **TREE** renders a collapsible tree (see below). The body is read-only. **TREE** is only available when the body is a JSON object or array under the large-response size limit — otherwise the segment is greyed out.

### Tree view
**TREE** shows the JSON as a foldable tree: click any object/array row to collapse or expand it (the first level opens automatically). Each row has a **⋮** menu (appears on hover) with:

- **Copy value** — the scalar value, or the whole sub-tree as JSON for an object/array.
- **Copy path** — the node's JSONPath (e.g. `$.user.addresses[0].zip`), ready to use with `gm.response.lookup(path)` in a script.

Above the tree, a toolbar offers:

- **Filter field** — type to keep only matching nodes (by key or value), their ancestors, and their descendants; a suffix shows the count (`3 MATCHES`). Matched ancestors auto-expand so you can see the hits without manually opening every parent — collapsing one back is remembered only for the life of that filter query. If there are more matches than fit comfortably, a **"Refine filter to see more"** note appears below the field.
- **Expand all** / **Collapse all** buttons. Expanding a very large tree caps the auto-expansion at depth 3 and shows a **"Large tree — expanded to depth 3"** notice, so it stays responsive.

### Collapse / expand (Pretty)
In the **PRETTY** viewer, JSON objects and arrays can also be folded — click the ▾/▸ chevron in the gutter (next to the line numbers) to collapse a region down to a single line, like VS Code or Postman. Click again to unfold. (Folding lives in the editor view, so it isn't available in the plain-text large-response viewer.)

### Actions
- **Find** (magnifier icon) — see [Find in response](#find-in-response) above.
- **Word wrap** (wrap-text icon) — toggles soft-wrapping in the PRETTY/RAW editor (text modes only; TREE has no concept of wrapping so the toggle is hidden there). A session-only preference per tab.
- **Copy** (copy icon) — copies the full displayed body text to the clipboard ("Response copied"). While JSON formatting is still running, it copies the current raw response; it never uses an empty editor or the previous response.
- **Save response to file** (save icon) — opens a save dialog (default `response.json`); allowed extensions are **`.json`** and **`.txt`**. Saves the full displayed body text, using the current raw response while formatting is still running.

Once a response arrives, open **More actions** (•••) for the following options.

- **Filter with JSONPath** opens a read-only view of matching JSON values.
- **Compare response** — diffs this response against an earlier response from this tab (**PREVIOUS RESPONSES (this tab)**), a saved example, or a recent matching history entry. Shown only when a response exists; disabled when there's nothing to compare against. See [[Response Diff]].
- **Save as example** (bookmark icon) — only shown when the tab is **linked to a saved request** and a response exists. Captures the request + response as a reusable [[Collections|example]] under that collection node. You're prompted for a name (default like `200 · 14:32`).
- **Copy as bug report** (bug icon) — copies a ready-to-paste markdown bundle: the resolved request as a `curl` command, the response status/duration/size, headers, and the body (truncated at 50 KB with a note if it's bigger). Any variable flagged **secret** is masked as `•••` wherever it's interpolated (URL, headers, auth, body) — never the real value. Only shown once a response exists.

### Filter with JSONPath

In **BODY → More actions → Filter with JSONPath**, enter a path and press
**Enter** or click the magnifier. For example, given a response like this

```json
{"orders":[{"id":4},{},{"id":null}]}
```

`$.orders[*].id` returns `[4, null]`. Missing keys contribute no value.
Use `[0]` for the first element, `["a.b"]` for a key containing a dot, or
`.*` for every value in an object. Results are always a JSON array.

Pause after typing `$.orders[*].` to see keys from a sample of up to 32
matching items. Choose a suggestion to replace the member at the cursor.
For instance, picking `item.id` inserts `$.orders[*]["item.id"]`. Keys with
spaces are quoted too. If a key is absent from the sample, you can still
type it and run the filter.

Choose **COPY** to copy those results or **CLOSE** to return to the original
body. History, comparisons and file exports keep the original response.
Results stop at 1,000 matches, roughly 128 Ki characters or 250,000 visited
nodes. The filter accepts response text up to 8 Mi characters and paths up
to 4,096 characters and 128 segments. The dialog flags limited results.

### Large responses
To stay fast, big bodies are handled specially:

- **Over ~512 KB:** shown in a virtualized plain-text viewer with a banner reading e.g. `LARGE RESPONSE (2.1 MB) — HIGHLIGHTING DISABLED`. **SHOW FULL** expands the initial ~256 KB preview. Only visible chunks are laid out, including when the JSON contains a very long single line. **PRETTIFY ANYWAY** formats JSON in the background; the button reads **FORMATTING…** while it works. Formatted output up to ~3 MB uses syntax highlighting; larger output stays virtualized with a **FORMATTED** banner. Find searches the whole raw or formatted body through the windowed find bar when highlighting is disabled.
- **ALWAYS PRETTIFY LARGE RESPONSES** — a [[Settings|setting]] that automatically formats large bodies, including bodies over ~3 MB. The ~3 MB limit applies to syntax highlighting, measured after formatting.
- **COPY / SAVE TO FILE** use the complete body, even while the shortened preview is visible: raw before prettifying, formatted afterward. Selecting all in the virtualized viewer copies all currently displayed content, including portions outside the viewport; expand **SHOW FULL** first to include content beyond the preview.
- **> ~1 MB:** to avoid bloating local storage, the *persisted* copy is replaced by a placeholder (`[response body over 1 MB was not persisted — re-send the request]`). The full body is still available in the current session for Copy/Save; after a restart, re-send to fetch it again.

### Rich previews (images, media, PDF, CSV, HTML)

When a response isn't text/JSON, Getman renders it instead of dumping raw bytes. The type is detected from the `Content-Type` header (falling back to the URL's file extension), and the BODY tab swaps the PRETTY/RAW/TREE toggle for a **PREVIEW / RAW** switch over a dedicated viewer:

- **Images** (PNG, JPEG, GIF, WebP, BMP) — shown inline; drag to pan, pinch/scroll to zoom.
- **Video & audio** (MP4, WebM, MKV, MOV, MP3, WAV, OGG, FLAC, AAC, and virtually any other format) — an embedded player. Video shows the picture; audio shows a play/pause control and a seek bar.
- **PDF** — rendered inline, scrollable and zoomable.
- **CSV** — parsed into a scrollable table (the first row is treated as the header; very large files show the first 500 rows).
- **HTML** — the source is shown inline, with an **OPEN IN BROWSER** button (desktop) that opens the page in your real browser for a faithful preview.
- **Anything else** (e.g. ZIP and other binary types) — a card showing the content type and size with a **SAVE TO FILE** button.

**RAW** for any media response shows that same type + size card with **SAVE TO FILE** — never garbled text.

Choose **Save response to file** to save the raw bytes of a media response. Open **More actions** to compare responses, save an example or copy a bug report. **Copy** is enabled only for CSV/HTML (the only media kinds with meaningful text); it's disabled with a "Copy is available for CSV/HTML media only" tooltip for everything else.

A few things to know:

- **In-session only.** Media is held in memory for the current session and is **not** saved to disk. After an app restart — or when you flip back to an older response via the [time-travel history](#response-history-time-travel) — a media response shows a *"media not stored this session — re-send to view"* placeholder. Re-send to view it again.
- **Very large media** (over ~50 MB) isn't buffered into memory; you'll get the type + size card instead of an inline preview.
- If in-app playback isn't available on your platform, the player falls back to the **SAVE TO FILE** card so you can still grab the file.

CSV previews show **Loading CSV…** while parsing in the background, then display
the header and up to **500 body rows**, with the total row count when truncated.
Changing themes or rebuilding the same preview does not restart parsing. If
parsing fails, the preview shows **Unable to preview CSV**.

Response buffering is capped at **50 MiB**, including the output of gzip/deflate
decompression. When decompression would exceed this limit, Getman stops expanding the
body and shows the existing **too large to buffer; open externally** placeholder.
A size prefixed with `>` is a lower bound, since the remaining body was not decoded.

## HEADERS tab

Lists every response header as name → value. Shows "NO RESPONSE HEADERS" when empty.

- A magnifier toggles a **filter field** that narrows the list to headers whose name or value contains your query (case-insensitive); no matches shows "NO MATCHES". Press **Esc** in the field to close it and restore all rows. Wider panes show the matching row count and the total. In narrow panes, the copy icon keeps the **COPY ALL** action available.
- **COPY ALL** copies every header (unfiltered — all of them, regardless of what the filter shows) as `Key: value` lines, one per row, in original wire casing.
- Hover a row to reveal a small **copy icon** that puts that row's value on the clipboard ("Value copied"); the text is also selectable for a manual copy/drag.

## COOKIES tab

Parses the response's `Set-Cookie` header(s) and lists each cookie with its name, value, and attributes (e.g. `Max-Age`, `Path`, `Secure`, `HttpOnly`). Shows "NO COOKIES" when none. These cookies are also stored in the [[Cookies|cookie jar]] and re-sent automatically on matching requests.

Same toolbar as HEADERS: a magnifier-toggled **filter field** (name/value match) and a **COPY ALL** button that copies every cookie regardless of the active filter. Press **Esc** in the field to restore all cookies. Hover a row for the same **copy-value** icon.

## TESTS and CONSOLE tabs

**TESTS** displays named [[JavaScript Scripts|JavaScript tests]] with their stage,
pass/fail summary and assertion details. **CONSOLE** displays bounded logs and
script errors. Both remain available when a pre-request script fails before an
HTTP response exists. Click a diagnostic to open its stage and source location.
Known secret values are masked in both views. Results are transient per execution.

## Response history (time-travel)

Getman keeps the most recent responses **per tab**, so you can flip back to an earlier send and compare it — without re-firing the request.

- Once a tab has two or more recent responses, a **HISTORY** dropdown appears in the metadata row. Open it to see the recent responses newest-first (each row shows its status, duration, size, and capture time); pick one to view it. The chip reads **HISTORY: #2** while you're looking at an older response, and the menu's **Latest** entry takes you back.
- Viewing an older response never re-sends and never loses the newest one.
- Pair it with **Compare response** to diff "now vs. my last call" — earlier responses show up under **PREVIOUS RESPONSES (this tab)** in the picker.

How much is kept is up to you (see [[Settings]]):

- **Response history (per tab)** — how many recent responses to retain (default **5**). Set it to **0** to turn the feature off entirely.
- **Save large responses in history** — when off, older entries over ~512 KB are kept as metadata only (status/time/size, no body) to bound storage; the newest entry always keeps its full body so returning to **Latest** in the timeline restores it. On disk, every history body is still capped at ~1 MB like the current response.

## Notes

- Cancelling a request leaves the previous response untouched (no response is recorded for the cancelled send).
- Every send is also recorded in [[History]] (subject to the history settings).

## Request Inspector

After an HTTP send, choose **Request Inspector** beside the response details.
Select a hop to see its method, resolved URL, status, headers, cookies and body.
The last hop is selected initially. The trace comes from the last execution
in this tab and disappears on restart. Transport defaults can vary.

**Mask sensitive values** starts enabled. **Copy cURL** uses the displayed
values for the selected hop. Check the output before sharing. Turning off the
mask can reveal credentials. Getman keeps the OAuth 2.0 authorization token
masked. Binary, multipart and long bodies (over 65,536 characters) only have
a preview and disable **Copy cURL**.

## Response baseline

Choose the flag beside a response and confirm **Set as baseline**. Getman
saves the status, headers, body and elapsed time locally for this request.
When available, the saved reference also retains the timing of redirects,
headers and body transfer across restarts and encrypted backup restores.
Choose a text response up to 1 MiB. Each subsequent response shows a check
for **Matches baseline** or a warning for **Changes detected**.

Open the indicator for status, time and changed JSON paths. Getman ignores
JSON object key order, compares array positions and lists up to 100 changes.
**Slower than baseline** means at least 100 ms and 20% slower. For other text,
the body is compared directly. **Compare response** opens the detailed diff,
including headers. Choose **Replace baseline** or **Remove baseline** to
change the saved reference.

## When the server does not respond

If the request fails before Getman receives an HTTP status, the response
summary shows **No HTTP response**. The **BODY** pane keeps the diagnostic
message available to inspect or copy. An HTTP error such as 404 or 500
still shows the server's status, duration and response size.

## Request tools

Use **Response insights** for latency, status and size charts. **Pagination navigator** opens a page for review. See [[Request Tools]].
