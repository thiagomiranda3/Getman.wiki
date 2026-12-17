# Command Palette

Press **`Cmd/Ctrl + K`** or click **Command palette** at the bottom of the side menu. The button is available in both **COLLECTIONS** and **HISTORY**.

## Run an action

Type **`>`** to see just the actions. For example, type `>pin` and press
Enter to run **Pin tab**. The list adapts to the active tab and panel.

- **New tab**, **New panel**, **NEW FOLDER** and **Import cURL** create items.
  Importing opens an editable tab without sending the request.
- **[[Developer Toolbox]]** opens local utilities. Try `>uuid`, `>jwt`, `>sha256` or `>base64` to jump directly to one.
- [[Request Tools]] lists the available actions for groups, snippets, variables,
  preflight validation, GraphQL schemas, HTTP files, HAR, response analysis,
  pagination and Zen mode.
- **Request Playground** opens a temporary copy of the active request.
- **Request Time Machine** opens local checkpoints for the active request.
  See [[The Interface]] for both workflows.
- **Smart Paste** reads the clipboard and offers to apply recognized content to the active tab. See [[Building Requests#Smart Paste]].
- **Reopen closed tab**, **DUPLICATE**, **Pin tab**, **Unpin tab**,
  **Split view** and **Exit split view** manage editors.
- **Send request** sends the active request. **Save all** saves changed
  requests linked to collections.
- **SETTINGS** and **Keyboard shortcuts** open their respective dialogs.

## What it searches

The search box hint reads **"Search or type > for actions…"**. Type to fuzzy-match across:

- **Open tabs** — select a result to activate its tab and panel.
- **Saved requests** (from [[Collections]]) — the subtitle shows the folder path; selecting one opens it in a tab. These now also match on the request's **HTTP method and URL**, not just its name and folder path — so typing `POST users` or part of the URL finds it.
- **History entries** (from your request [[History]]) — each shows under a **History** tag; selecting one opens it as a **new, unlinked tab** (so re-sending it never overwrites a saved request, and `{{variables}}` stay unresolved for re-sending under a different environment).
- **Environments** (plus a synthetic **No Environment**) — selecting one switches the active [[Environments and Variables|environment]].
- **Themes** (Brutalist / Editorial / Arcane Quest) — selecting one switches the [[Themes and Appearance|theme]].

Each result shows an icon, a title, and a subtitle (e.g. "Request", a folder path, "History", "Environment", or "Theme").

## Navigating

- **Type** to filter (results refine as you pause typing).
- **↑ / ↓** to move the highlight.
- **Enter** to run the highlighted item.
- **Click** any result to run it immediately.

The arrow keys and Enter are captured by the palette, so they move the selection rather than the text caret. Selection resets to the top match as results change.

## Local AI agents

Search for `> Universal search`, `> Smart collections` or `> Trash` to open
the corresponding [[Collections]] view.

On desktop, search for `> MCP server` to start or manage an [[MCP Server]] session.

## Why use it

It's the quickest path to: open a specific saved request, re-open something from your history, flip environments before sending, or try a different theme — all without reaching for the mouse or the side menu.

To switch environments specifically, there's also a dedicated overlay on **`Cmd/Ctrl + E`** — see [[Environments and Variables]].
