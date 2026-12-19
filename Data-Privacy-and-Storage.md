# Data, Privacy and Storage

Getman is **local-first**. There are no accounts, no cloud sync, and no
telemetry.

## The privacy model

- **No account / login.** You just open the app.
- **Local storage.** Getman keeps your workspace on your device by default.
- **No telemetry / analytics.** Getman doesn't phone home.
- **Sharing is explicit.** You can export data, mirror a Git workspace or grant a local agent access. See [[Import Export and Git Workspace]] and [[MCP Server]].

If you enable **Pair this agent**, Getman reopens the listener on launch
with the same scope. A client can forward information to its model provider.
**STOP** revokes access. The local pairing file holds a token hash, port
and scope and stays out of portable backups.

## Portable backups

[[Settings#workspace-backup|Workspace backup]] creates a password-encrypted
file that includes cookies, secret values, tags, smart collections and
deleted folders and requests still in **Trash**. Emptying **Trash** leaves
earlier backup files unchanged. During a confirmed restore,
Getman stages the verified data in local Hive storage until next launch or
cancellation. The password is never saved. The local database uses its
usual device storage protection.

## What's stored locally

Getman stores the following workspace data in its local Hive database.

| Data | Notes |
|------|-------|
| **Settings** | All your [[Settings]] preferences |
| **Tabs** | Open request tabs (including the last response), restored on launch |
| **History** | Sent requests — [[History]] |
| **Collections** | Saved folders/requests + [[Collections|examples]] |
| **Environments** | Variable sets — [[Environments and Variables]] |
| **Cookies** | The persistent [[Cookies|cookie jar]] |
| **Request scripts** | [[JavaScript Scripts|Source and enabled flags]] travel with requests; execution results and console are transient |
| **Script trust** | Local approvals for exact request source; never shared or exported |
| **JSON field dictionary** | Property names and usage counts learned while editing request bodies; shared across editors and restored on launch |

### When things save
- **Settings, collections, environments:** immediately on change.
- **Cookies / script trust:** on change.
- **Scripts:** saved with the containing tab/request; follow its save timing.
- **Tabs:** a few seconds after you stop editing, and on close (so a crash loses at most the last few seconds).
- **History:** on each send.
- **JSON field dictionary:** new occurrences after a 200 ms typing pause, with pending additions saved when the body editor closes.

### JSON field dictionary

Body autocomplete learns **property names and counts only**. It does not store
field values, complete request bodies, or response data in its dictionary.
Variable suggestions use your existing environment and collection definitions,
with secret previews masked; their values are not learned as fields.

The dictionary is local to this installation and shared by request editors.
Opening or restoring a body does not count its existing fields as new usage.
During each editor session, only an increase above a name's highest observed
occurrence count adds usage, so undo or temporarily invalid JSON does not count
the same occurrences again. It retains the **2,000 most-used names**, with
lexical ordering for equal counts; names exceeding **255 UTF-8 bytes** are
excluded. Counts stop increasing at one billion. Completion and learning skip
bodies above **1,048,576 UTF-16 units**. See [[Building Requests]].

## Where the data lives

Getman stores its database in the per-application data directory your OS manages — you don't configure it. Broadly:

- **macOS:** under the app's Application Support / container directory.
- **Windows:** under your user `AppData`.
- **Linux:** under your XDG data home (e.g. `~/.local/share/…`).
- **Web:** in the browser's storage (IndexedDB), scoped to the site origin.

## Secrets

[[Environments and Variables|Secret variables]] are masked in the UI and on Postman export, but note they're stored in the local database like other values (the masking is about not shoehorning them into shared exports / shoulder-surfing, not at-rest encryption). The mTLS key passphrase in [[Settings]] is likewise stored as plain text locally. Treat your machine's user account as the security boundary.

## Moving / backing up

Because it's all local, you can:
- Use the **git workspace** to version-control collections.
- Use **Postman export** to move collections/environments between installs.

(There's no single "export everything" button — history, cookies, and rules are intentionally machine-local.)

## Web build caveats

The hosted [web demo](https://thiagomiranda3.github.io/Getman/) stores data per-browser (IndexedDB) and is subject to browser limits (CORS, no custom WebSocket headers). See [[FAQ and Troubleshooting]].

## Secret destinations and storage inspection

[[Environments and Variables#Secret destinations|Secret destinations]] store
a restricted value and its exact HTTPS origins with the local environment.
Portable backups include the binding. Changing a destination rule leaves
existing history and earlier backups untouched. In **Settings → WORKSPACE**,
open **Inspect local storage** to see record counts and vault coverage
without displaying stored values.

## Local vault

In **Settings → WORKSPACE**, create a portable backup first. Under **Local
vault**, select **Enable on next launch**, enter a password of at least eight
characters and confirm it. Quit and reopen Getman. In a browser, close
other Getman tabs and reload the page. Select **Unlock** with your password
to finish migration. Until that restart, storage still uses the original files.

The vault encrypts environment and collection storage, editor metadata
(including Trash) and staged restores. Unlocking happens before Getman
loads collections or enables sending. Choose **Change vault password** in
an unlocked session to change the password used at the next launch.
There is no password recovery. Keep a separate backup and its password.

The vault does not encrypt every local file. Settings, open tabs, history,
cookies, checkpoints and Git workspace files are separate. Use variable
references for credentials and mark values secret before sharing. Old
backups and files copied elsewhere retain their original protection.
