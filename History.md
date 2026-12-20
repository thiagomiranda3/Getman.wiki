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
- Each row shows the URL, method and, when available, the status code and local send time.
- **SEARCH HISTORY...** accepts multiple terms in any order. For example, `get orders 200` finds entries containing all three terms across the URL, method and status code. Matching ignores case. Headers, bodies and responses stay out of this search.
- Press **Esc** in the search field or click its **×** to clear the filter immediately. This leaves your history intact.
- **Grouped by day:** entries are sectioned under **TODAY**, **YESTERDAY**, a **weekday + date** header (e.g. `MON, JUL 20`) for anything older this week or before, and a trailing **EARLIER** group — all newest-first within each group.
- Before your first request, the list shows **No requests sent yet**. A search with no matches shows **NO RESULTS FOUND**.

## Deleting entries

- Hover over a row or focus it with the keyboard to reveal its **✕**. On phones and tablets the button is always visible. It deletes just that entry. Use **UNDO** within five seconds to put it back.
- The trash icon beside the search field opens **CLEAR ALL HISTORY**. **CLEAR** removes the entire history, including rows hidden by a filter. **UNDO** restores the list as it stood when you confirmed. The trash icon is disabled when history is empty.

## Saving responses in history

A [[Settings|setting]], **SAVE RESPONSE**, controls whether response bodies are stored alongside history entries (off by default — only request metadata is kept). Very large bodies are capped on disk regardless.

## Related

- Keep requests permanently in **[[Collections]]**.
- Re-running under different setups: **[[Environments and Variables]]**.
