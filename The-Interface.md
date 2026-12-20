# The Interface

Getman has one window that adapts to your screen width. This page explains the
panels and how the layout changes.

If your version still has **SETTINGS** and **NEW FOLDER** in the header,
use the individual buttons on the **BODY** toolbar for **Compare response**,
**Save as example** and **Copy as bug report**. In the updated layout,
they share the **More actions** menu.

## The main areas

- **Tab bar** (top) — one tab per open request, grouped into [[Panels]] you switch between via the **panel selector** at its left. Click `+` — or **double-click an empty area of the tab bar** — for a new tab, drag to reorder, click the `×` (or `Cmd/Ctrl+W`) to close. A dirty marker shows unsaved changes.
- **Environment selector** (top-right) — pick the active [[Environments and Variables|environment]] (or "No Environment").
- **Side menu** (left, on wide screens) — two tabs: **COLLECTIONS** and **HISTORY**. Find [[Request Tools]] and [[Developer Toolbox]] at the top. The [[Command palette|Command Palette]] and **SETTINGS** stay at the bottom of both tabs. Open **COLLECTIONS** to find **NEW FOLDER** below the search field.
- **Request panel** — the URL bar plus the **PARAMS / HEADERS / BODY / AUTH / SCRIPTS** tabs.
- **Response panel** — status/time/size, plus the **BODY / HEADERS / COOKIES / TESTS** tabs.

## Responsive layouts

The window reflows based on width:

| Width | Navigation | Request & response | Tabs |
|-------|-----------|--------------------|------|
| **> 900px** (desktop) | Persistent side menu, resizable | Side-by-side, draggable split | Scrolling tab bar (drag to reorder) |
| **701–900px** (tablet) | Hamburger drawer | Side-by-side | Scrolling tab bar |
| **501–700px** (phone) | Hamburger drawer | Unified panel: request & response collapse into one set of tabs | Scrolling tab bar |
| **≤ 500px** (compact) | Hamburger drawer | Unified panel | Tab **chip** that opens a bottom-sheet switcher |

On narrow widths, dialogs (Settings, Environments, etc.) open full-screen instead of as centered modals.

## Resizing panes (desktop)

- **Side menu width** — drag the splitter between the side menu and the content. It's clamped to **200–600px** and remembered across restarts.
- **Split view** — drag the divider between two open requests. Double-click it to give each editor half the space. Getman remembers this proportion independently of the other dividers.
- **Request / response split** — drag the splitter between the two panels. The ratio is clamped so neither pane collapses, and it's saved.

After you let go, the new size is persisted to [[Settings]].

## Tabs in depth

- Each tab keeps its own request **and** its last response.
- The request panel's **PARAMS / AUTH / HEADERS / BODY / SCRIPTS** strip keeps **one selection for the whole workspace**: pick BODY in one tab and every tab shows BODY until you pick another section. (Resets to PARAMS on restart.)
- Tabs persist across restarts (saved a few seconds after you stop editing, and on close). After a restart no tab is left in a "sending" state.
- Up to 5 tab views stay "live" in memory at once for instant switching; older ones are rebuilt on demand without losing saved state.
- A tab can be **linked** to a saved collection request (saving updates that request) or **unlinked** (a scratch tab — e.g. one opened from [[History]] or a saved [[Collections|example]]).
- **Hover a tab** (desktop) for a moment and a tooltip appears showing the tab's name on top and, beneath it in a lighter color, its full URL — handy when several tabs share a similar title or the title is truncated.

### Pinning and split view

Right-click a tab and choose **Pin tab**. Pinned tabs stay at the start of
their panel, survive restarts and are skipped by bulk tab closes. Click the
pin to **Unpin tab**. A single explicit close or closing the whole panel
still closes a pinned tab. The compact tab switcher also has a pin button.

With two or more tabs in the same panel, right-click a second tab and choose
**Split view**. Selecting this on the active tab pairs it with the next tab.
Click inside either editor to direct shortcuts to it. Each side can show a
different section. Drag the divider to resize the editors. On a narrower
window Getman limits the divider so both panes stay usable. Widen the window
to restore your preferred proportions. Selecting another tab replaces the
focused side.
**Exit split view** returns to one editor and keeps both tabs open. Closing
or moving a member of the pair or switching panels ends the split. Phone
widths show one editor.

### Tab actions

Right-click a tab (desktop) for: **CLOSE**, **CLOSE OTHERS**, **CLOSE TO THE LEFT**, **CLOSE TO THE RIGHT**, **CLOSE SAVED TABS**, **REOPEN CLOSED TAB**, **DUPLICATE**, **COPY URL**, **REVERT CHANGES** (dirty linked tabs only), and **MOVE TO PANEL** (see [[Panels]]). Bulk closes (others / to the left / to the right) warn first when any affected tab has unsaved changes, just like closing a single dirty tab. Keyboard: see [[Keyboard Shortcuts]].

- **CLOSE SAVED TABS** bulk-closes every unpinned tab in the current panel that has no unsaved changes, onto the reopen stack below — never a confirmation, since nothing dirty is at risk.
- **REOPEN CLOSED TAB** (`Cmd/Ctrl + Shift + T`) restores the most recently closed tab, exactly as it was. Getman remembers the **last 10** closed tabs (in memory only — the stack doesn't survive an app restart); the empty panel and the [[Command Palette]] also offer **Reopen closed tab** while there is a tab to restore.
- **REVERT CHANGES** only appears on a **dirty, collection-linked** tab. It confirms ("REVERT CHANGES? Discard unsaved changes to this request?") then discards your edits back to the saved version.

### Save all

`Cmd/Ctrl + Alt + S` saves every **dirty, collection-linked** tab across **every panel** in one shot — the same save path as `Cmd/Ctrl + S` on a single tab, just batched. A snackbar reports the result (`Saved 3 requests`); dirty tabs that aren't linked to a saved request are skipped and called out in the same message (`Saved 3 requests · 1 unlinked tab skipped`), since saving an unlinked tab needs a name prompt that a bulk action can't stop to ask for. Nothing dirty and linked to save reads `Nothing to save`.

### Open tabs list (desktop/tablet)

A list-icon button in the tab strip (tooltip **OPEN TABS**) opens a searchable dropdown of **every open tab across every panel**, grouped under a panel-name header with a count. Search by title, HTTP method or URL. Click a row to open that tab, or press **Enter** to open the first match. Getman switches panels if needed. If nothing matches, the field stays focused so you can edit the query. You can resize the window and keep your search while the tab strip remains visible. Each row shows a method badge and a dirty-star, same as the tab strip itself. `Esc` or clicking outside closes it. On compact/phone widths, the [[Panels|tab switcher bottom-sheet]] lists the active panel’s tabs and lets you switch panels.

## Themes

Getman includes 19 themes, each with light, dark and compact modes. Switch them in [[Settings]] or the [[Command Palette]]. See [[Themes and Appearance]].

## Tab groups, Quick switcher and Zen mode

See [[Request Tools]] for colored groups, recent-tab previews and a focused editor.

## Request Playground

Right-click a request tab and choose **Request Playground**, or find it with
**Cmd/Ctrl + K**. The new tab starts with a copy of your edits. It keeps the
source collection's variable scope. Sends are real and can affect the server,
cookies and environment variables. Temporary tabs stay out of request history,
backups and the list of closed tabs.

- **Apply to original** replaces the original tab’s edits after confirmation and
  closes the temporary copy. Keep the original tab open. Save it separately
  to update its collection.
- **Playground merge** lets you select just the changed sections. Choose
  **Compare request versions** to preview the result, then **Apply to original**.
  Unselected edits in the temporary copy are discarded when it closes.
- **Save as new** asks for a name and turns the copy into a separate saved request.
- **DISCARD** closes the copy and drops its edits.

## Request Time Machine

Right-click a request tab and choose **Request Time Machine**, or use
**Cmd/Ctrl + K**. Getman saves the previous request before an editing session,
a send, a revert or a restore. A three-second typing pause separates sessions.
Choose **Create checkpoint** to name the current version.

The timeline combines automatic versions, named checkpoints and recent sends.
Select a send to view its response. **Select changes** lets you restore only
the method and URL, parameters, headers, authentication, body or either script.
Preview the selection with **Compare request versions** before applying it.

Select a version to compare it with your current edits, including the URL,
parameters, headers, authentication, body and scripts. **Restore version**
replaces the edits after confirmation. Save to update a collection. The
response stays visible until the next send.

Each request keeps up to 20 local versions. Automatic versions are evicted
first. Checkpoints include literal credentials and file paths. They are part
of encrypted backups and stay out of the Git workspace.
