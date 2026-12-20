# Collections

An empty sidebar shows **No collections yet**. Use **NEW FOLDER** below the search field to start organizing requests.

Collections are your saved requests, organized in a tree of folders and
requests. They live in the **COLLECTIONS** tab of the side menu.

## Saving a request

Edit a request, then press **`Cmd/Ctrl + S`** (or the save action):

- If the tab is **linked** to a saved request, it updates that request ("REQUEST UPDATED!").
- If it's **unlinked**, a **SAVE TO COLLECTION** prompt appears (default name `NEW REQUEST`). Name it and confirm — it's saved as a new request and the tab becomes linked to it.

## The tree

- **Folders** show a folder icon (a ★ if favorited) and a chevron to expand/collapse.
- **Requests** show a colour-coded method badge and the name; a chevron appears if the request has saved [[#Saved examples|examples]]; an example count badge shows on the right.
- **Tap a request** to open it in a tab. **Tap a folder** to expand/collapse.
- Expansion state is remembered across edits (it's keyed by node identity, so renaming a sibling won't collapse your tree).

### Universal search and smart collections

Click the search icon in the collections field, open **Request tools → Universal search**
or use **Cmd/Ctrl + K** and type `> Universal search`. Results include saved
requests, examples, tabs across panels and history. Search request paths,
URLs, headers, bodies, scripts and stored responses. Select a result to open it.

Combine terms to narrow your results. Searches ignore case. Use quotes for
a phrase or a tag with spaces.

| Query | Matches |
| --- | --- |
| `tag:billing method:POST` | POST requests tagged billing, including inherited tags |
| `in:history status:4xx "invalid address"` | Recorded client errors containing the phrase |
| `favorite:true tag:"team a"` | Items in favorite folders that carry the team tag |
| `in:tab status:201` | Open tabs with status 201 |

Other source filters include `in:collection` and `in:example`. Choose **Save smart collection**
beside the query and give it a name. **Smart collections** evaluates saved
queries against saved requests only. A search restricted to history, tabs
or examples will have no saved matches. Select a saved query to run it.
Edit the query and save under the same name to update it. Removing a filter
keeps the original requests.

### Tags

Choose **Tags** on a folder or request for private labels, or **Shared tags
(Git)** for labels to include in the Git workspace. The two lists are
independent. Separate tags with commas. Clear a list and choose **SAVE** to
remove its direct tags. Folder tags apply to every descendant. Removing a
tag from a folder leaves the same tag on a request that also defines it.

Hover over a label icon to see direct tags, or type `#billing` in tree search.
Universal search shows the source path and visibility of each matching
request's tags, including inherited ones. Private tags, saved queries and
trash stay local and are included in encrypted backups.

### Searching

The search field above the tree matches a node's **name, URL, or HTTP method** — so typing `post` surfaces every POST request, not just anything literally named "post". A folder stays visible if it (or anything inside it) matches.

### Collapse all

When nothing matches, the sidebar shows **NO RESULTS FOUND**. Press **Esc** in the search field or click its **×** to clear the query immediately. Folders return to their previous expanded or collapsed state.

The **collapse-all** button (next to the search field) folds every expanded folder in one click. It's disabled — with a **"Collapse all (clear search first)"** tooltip — while a search query is active, since collapsing during a filtered view would fight with the search's own auto-expansion.

When you focus a tab that was opened from a saved request, Getman highlights
that request in the collections tree — auto-expanding its folders and scrolling
it into view — so you can always see which saved request your active tab came
from. Tabs opened from a saved *example* are unlinked and are not highlighted.

### Sort order
Within each level: **favorites first, then folders, then requests**, each group alphabetical (case-insensitive).

## Node actions

Open a node's menu — **right-click / three-dot menu** on desktop, **long-press** on phone (a bottom sheet):

| Action | Applies to | What it does |
|--------|-----------|--------------|
| **FAVORITE / UNFAVORITE** | folders | Pin to the top of its group |
| **RENAME** | all | Rename (prompt, "SAVE") |
| **EDIT DESCRIPTION** | all | Free-text notes; multi-line; empty clears it |
| **ADD SUBFOLDER** | folders | Create a child folder ("ADD") |
| **FOLDER DEFAULTS** | folders | Share HTTP auth settings, headers and scripts for both stages |
| **VARIABLES** | folders | Collection-scoped `{{variables}}` for this folder and the requests inside it (see [[Environments and Variables#Collection variables]]) |
| **MOVE TO…** | all (phone) | Pick a destination folder or **ROOT (TOP LEVEL)** |
| **EXPORT TO POSTMAN** | all | Save as a Postman v2.1 `.json` (see [[Import Export and Git Workspace]]) |
| **Tags** | all | Edit private tags |
| **Shared tags (Git)** | all | Edit tags included in the Git workspace |
| **DELETE** | all | See [Deleting](#deleting) below |

### Deleting

Deleting a single **request** happens **instantly** — no confirmation — followed by a 5-second **UNDO** snackbar ("Deleted \"&lt;name&gt;\""); click **UNDO** to put it right back where it was. **Folders** (which can destroy a lot at once) still confirm first ("Delete folder? Deletes \"&lt;name&gt;\" and everything inside it.") but you still get the same UNDO snackbar afterward. The latest deletion gets the **UNDO** button.

### Trash

Open **Universal search → Trash** or search for `> Trash` in the command
palette. Deleted collection requests and folders remain available after a
restart. **Restore** brings back the entire subtree with examples and
variables, using the closest surviving parent or the root. If an ID already
exists, Getman leaves the item in Trash to avoid overwriting a live request.

Use **Delete permanently** for one item or **CLEAR ALL** for all current
entries and confirm. Deleting an individual example still uses the brief
**UNDO** action. Changing Git branches does not send items to Trash.

## Folders

Create a top-level folder with the **NEW FOLDER** button below the search field in **COLLECTIONS**, or **ADD SUBFOLDER** from a folder's menu. Deleting a folder deletes everything inside it (after a confirm).

## Folder defaults

Open the folder menu, choose **FOLDER DEFAULTS**, edit one or more tabs
and choose **SAVE**. These settings apply to linked HTTP requests in this
folder and its subfolders.

- **AUTH** supplies credentials to requests set to **INHERIT FROM PARENT**.
  Use a variable such as `{{token}}` for the credential. See [[Authentication]].
- **HEADERS** adds common values such as `X-Tenant` with `{{tenant}}`.
  The closest folder wins, regardless of header name casing. A request row
  overrides the folder value. In the request's **HEADERS** tab, open
  **Inherited headers** to see each source folder. Select a header to add
  a disabled local row that suppresses it. Delete the row to inherit again.
  Configure `Authorization` in **AUTH**.
- **PRE-REQUEST** and **POST-RESPONSE** run before the request's own script
  at the corresponding stage. Review the chain in **SCRIPTS** before sending. See [[JavaScript Scripts]].

Moving a request changes which defaults it sees. The Git workspace stores
defaults with the folder. Postman exports use standard authentication plus
a Getman-specific extension for the headers and scripts.

## Descriptions

Both folders and requests can carry free-text notes via **EDIT DESCRIPTION** (multi-line; saving an empty value clears it). Handy for documenting what a request does or noting required variables.

## Variables

Any folder can define **collection-scoped variables** (`{{base_url}}`, `{{api_version}}`, …) via its menu's **VARIABLES** action. Requests inside the folder — and its sub-folders — resolve those `{{tokens}}` at send time, with a **deeper folder overriding a shallower one** and the **active environment overriding** all of them. Variables support **secret** flags and travel with the collection on Postman export/import and the git workspace mirror. Full details, precedence, and secrets are in **[[Environments and Variables#Collection variables]]**.

## Drag-and-drop (desktop)

- Drag a request or folder onto a **folder** to move it inside.
- Drop it onto **another request** to place it in that request's folder (beside it) — dropping onto an item inside an open folder keeps it in that folder rather than sending it to the root.
- Drag onto empty space / the list background to move it to the **root**.
- You can't drop a folder into its own descendant. After a move, the level re-sorts.
- On phone, use **MOVE TO…** instead.

## Saved examples

A saved example is a frozen request **+ its response**, attached to a request node — great for documenting "here's what a 200 looks like" or keeping a known-good payload.

- To **capture an example**, send a request that's linked to a collection node, then choose **More actions → Save as example** in the [[Responses|response]] **BODY** pane. Name it (default like `200 · 14:32`).
- **View:** examples appear as indented rows under their request (expand via the request's chevron). The request shows an example-count badge.
- **Open:** tap an example to open it in a **new unlinked tab** with its saved response already shown — so editing or re-sending never overwrites the original request.
- **Manage:** each example's menu has **RENAME EXAMPLE** and **DELETE** — like single requests, delete is instant with a 5-second **UNDO** snackbar (no confirmation prompt).

> Examples are **local-only**: they're excluded from Postman export and from the git workspace mirror (they carry captured response data). See [[Import Export and Git Workspace]].

## Sharing collections

- **Postman:** export/import via Postman v2.1 JSON.
- **Git:** mirror a collection to a folder of readable JSON files you can commit.

Both are covered in **[[Import Export and Git Workspace]]**.
