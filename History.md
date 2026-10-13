# History

Getman records every request you send, automatically. History lives in the
**HISTORY** tab of the side menu.

## How it works

- **Automatic:** every send (success or failure) is recorded — there's no "save to history" button.
- **Newest first:** the most recent request is at the top.
- **De-duplicated:** entries are deduped by request signature — **method + URL + body**, including the body's shape (body type, GraphQL variables, binary file path, form fields). Sending the same request again moves it to the top rather than creating a duplicate; the same GraphQL query with *different variables* (or a different uploaded file) is a distinct entry. (Headers are not part of the deduplication signature.)
- Simultaneous sends of the same request still produce one history entry. Sends, deletions, **CLEAR ALL**, and **UNDO** are applied in order.
- **Templated:** history stores the **un-resolved** request (`{{variables}}` intact), so you can re-send a past request under a different [[Environments and Variables|environment]].
- **Bounded:** the list is capped by the **history limit** [[Settings|setting]] (default 100). Lowering the limit trims older entries.

## Using history

- **Open an entry:** tap a row to open it in a new **unlinked** tab (a scratch copy — editing it won't change anything saved).
- Each row shows the URL, a colour-coded method badge, and (if captured) the status code.
- **Grouped by day:** entries are sectioned under **TODAY**, **YESTERDAY**, a **weekday + date** header (e.g. `MON, JUL 20`) for anything older this week or before, and a trailing **EARLIER** group — all newest-first within each group.
- **First run:** before you've sent anything, the list shows a dedicated empty state ("NO REQUESTS SENT YET · Sent requests appear here automatically."), distinct from the "NO RESULTS FOUND" you get from a search with no matches.

## Deleting entries

- **Hover a row** (desktop) to reveal a small **✕** — click it to delete that entry **instantly**, followed by a 5-second **UNDO** snackbar to put it back.
- **CLEAR ALL** (in the toolbar next to the search field, disabled when history is already empty) confirms first ("CLEAR ALL HISTORY — Clear all history?"), then clears everything and offers the same 5-second **UNDO** snackbar to restore the whole list.

## Saving responses in history

A [[Settings|setting]], **SAVE RESPONSE**, controls whether response bodies are stored alongside history entries (off by default — only request metadata is kept). Very large bodies are capped on disk regardless.

## Related

- Keep requests permanently in **[[Collections]]**.
- Re-running under different setups: **[[Environments and Variables]]**.
