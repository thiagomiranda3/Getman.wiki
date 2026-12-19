# Version Control

Getman can commit, branch, pull, and push your collections straight from the
app — over the same **git-friendly workspace** it mirrors your collections into.
The workspace is a folder of readable JSON files (see
[[Import Export and Git Workspace]]); this page covers the git operations layered
on top of it.

**Desktop only.** These features need `git` on your `PATH` and are hidden on the
web build.

## Connect a workspace folder

Open **[[Settings]] → WORKSPACE** and press **CHOOSE FOLDER**. Getman reads the
folder into the app and, from then on, mirrors every change back out as you work.
Once connected the tab shows **Workspace connected**, plus **RELOAD FROM DISK**
(re-read the files after a hand-edit or a git operation done outside Getman) and
**DISCONNECT**.

If the folder isn't a git repository yet, the Review dialog (below) offers to
**Initialize git here** for you.

## Review changes and commit

A **Review changes** button sits in the collections header. It carries a badge
with the number of changed files; press it to open the **REVIEW CHANGES** dialog.

- Each changed file is listed with a semantic diff. Hover a path to see its full
  location.
- **SELECT ALL** / **DESELECT ALL** stages or unstages everything at once; you
  can also stage files individually.
- Type a message in **Commit message…** and press **COMMIT (n)** (where *n* is
  the number of staged files). While the commit runs the button reads
  **COMMITTING…**.
- **PUSH** — right next to COMMIT, so you can publish without hunting for the
  branch menu. It routes through the same push flow described under **Branch &
  sync** (including the add-remote prompt when there's no remote yet).

**Commit identity.** Getman authors commits with a name + email you set in
**Settings → WORKSPACE → Commit identity** — stored in Getman, **never written
to your git config**. The first time you commit without one set, Getman asks for
it inline and saves it. Commits are authored as *"Your Name via Getman"* (the
suffix is added only at commit time; GitHub still credits you, since it matches
by email).

If the workspace isn't a git repo, the dialog says **This workspace is not a git
repository.** and offers **Initialize git here**.

## Branch & sync

When the workspace is a git repository, a **branch chip** appears in the
collections header showing the current branch and how far it is ahead of / behind
its remote — for example `main ↑2 ↓3` (2 commits to push, 3 to pull). Click the
chip for the branch & sync menu:

- **Switch branch** — pick any local branch from the list (the current one is
  check-marked). Getman writes any pending edits to disk first, switches, and
  reloads the tree so you see that branch's collections. If you have uncommitted
  changes, the switch is refused with an **UNCOMMITTED CHANGES** prompt offering
  **REVIEW CHANGES…**, **STASH CHANGES**, or **CANCEL**.
- **NEW BRANCH…** — create and switch to a new branch (e.g. `feat/my-change`).
- **PULL (REBASE)** — fetch and rebase your branch onto its upstream, then reload
  the collections. Uncommitted edits are stashed automatically and re-applied on
  top after the rebase; if re-applying them conflicts with the pulled changes,
  the pull still completes and your edits are kept safely in the **stash**
  (Getman tells you, and you can re-apply or drop them from **STASHES**). If the
  rebase itself hits conflicts, Getman opens the **conflict resolver** instead
  of failing (see **Resolving conflicts** below).
- **FETCH** — update the ahead/behind counts from the remote without changing
  your collections (see **Fetch** below).
- **PUSH** — push your commits. The first push of a new branch sets its upstream
  automatically.
- **STASHES (n)** — open the stash manager.
- **PULL REQUESTS…** — open the pull-request panel (see below).

**No remote yet?** PULL, FETCH, and PUSH are always available. If your workspace
repo has no remote configured, choosing one of them asks for a repository URL
(**ADD REMOTE**) and adds it as `origin`, then carries on with the action — so
you can go from a fresh local repo to your first push without dropping to a
terminal.

Any git failure is surfaced in a **GIT ERROR** dialog rather than being swallowed.

### Stashes

The **STASHES** dialog lists your stashes, newest first. Each row has:

- **POP** — restore the stash's changes into the working tree and remove it.
- **DROP** — discard the stash. Because this is irreversible, it asks to confirm
  with **DROP STASH** ("This discards the stashed changes for good.").

When there are no stashes it shows **No stashes.**

## Pull requests

Open the **PULL REQUESTS…** item in the branch chip's menu to create GitHub pull
requests and see the repo's open ones — without Getman ever storing a credential.
This rides on the **GitHub CLI (`gh`)** and your existing `gh` login, exactly the
way branch push/pull ride on your git credentials.

The panel shows one of three things:

- **GitHub CLI (gh) not found** — with an **INSTALL GH** button that opens
  <https://cli.github.com>. Install `gh`, then reopen the panel.
- **Sign in with the GitHub CLI** — run `gh auth login` in a terminal, then press
  **REFRESH**.
- **The open-PR list** — once `gh` is installed and signed in. Each row shows the
  PR title, its `#number`, a **DRAFT** tag when applicable, and a checks glyph
  (✓ passing, ✕ failing, ⏳ pending, — none). Tap a row to open it in your
  browser. **REFRESH** re-reads the list.

### Creating a pull request

Press **CREATE PULL REQUEST…** and fill in:

- **BASE BRANCH** — the branch to merge into (prefilled with `main`/`master` when
  present).
- **PR TITLE** — required.
- **PR body (optional)**.
- **Create as draft** — opens the PR as a draft.

Getman **pushes your branch first** (setting its upstream on the first push), then
opens the PR — so a never-pushed branch still works in one step. On success you
get a **PR #n opened.** confirmation and the list refreshes with the new PR on
top; the branch chip's ahead/behind counts update too. Any `gh` failure is shown
in a **GIT ERROR** dialog.

Only **open** pull requests are listed; reviewing, approving, or merging in-app is
not part of this release.

## Credentials

Getman uses your **existing git credentials** — your SSH agent or credential
helper. **Nothing is stored in the app**, and Getman never edits your git config.
If a push or pull would normally prompt for authentication on the command line,
set that up once with your own git tooling and Getman rides on it.

## Fetch

Git only learns about new commits on the remote when you **fetch**, so the branch
chip's `↓` (behind) count can go stale. Getman keeps it fresh two ways:

- **Automatically** — while a git workspace is connected, Getman fetches in the
  background every few minutes. This only updates the ahead/behind counts; it
  **never changes your collections** (that only happens on an explicit **PULL**).
  A fetch that fails because you're offline is ignored silently.
- **Manually** — the **FETCH** item in the branch menu. A manual fetch that fails
  (e.g. an auth problem) is shown in a **GIT ERROR** dialog.

## Resolving conflicts

When a **PULL (REBASE)** hits merge conflicts, Getman no longer bounces you to
the command line — it pauses the rebase and opens the **conflict resolver**.

If the resolver isn't open (you navigated away, or restarted the app while a
rebase was paused), the branch chip turns into a **REBASE PAUSED** chip whose
menu offers **RESOLVE CONFLICTS…** (reopens the resolver) and **ABORT REBASE**
(confirmed first) — a paused rebase is always recoverable in-app.

Because collections are stored as one clean file per request and per folder, most
"conflicts" are edits to *different fields* of the same request and are merged
**automatically** — you're only asked about fields both sides changed to
different values. For each remaining conflict the resolver shows the field and
two choices:

- **TAKE INCOMING** — the version from the branch you're pulling.
- **KEEP YOURS** — the version from your own commit.

For simple text fields (URL, method, a single header, the body, …) you can also
**edit** the value directly. Authentication, form-data fields, and secret keys
are resolved as a whole (Take Incoming / Keep Yours) without showing their
values. Files where one side deleted a request and the other edited it offer
**Keep your edited request** vs **Accept the deletion**.

Once every conflict has a choice, **RESOLVE & CONTINUE** applies them and
continues the rebase — if a later commit also conflicts, the resolver simply
shows the next batch (the header reads "commit 2 of 3", and so on). **CANCEL**
aborts the whole rebase and puts your workspace back exactly as it was before the
pull. When the rebase finishes, your collections reload from disk automatically.

Nothing is committed until the rebase completes, so cancelling is always safe.
In-app resolution covers pull/rebase conflicts on requests and folders; for
anything unusual you can still cancel and use your own git client, then
**RELOAD FROM DISK**.

## Requirements at a glance

- **Desktop only** (hidden on web).
- `git` must be on your `PATH`.
- The **GitHub CLI (`gh`)**, installed and signed in, for pull requests.
- A workspace folder connected under **Settings → WORKSPACE**.

See also [[Import Export and Git Workspace]] for the on-disk file layout and
[[Data Privacy and Storage]] for what stays local.

## Shared tags and scripts

Use **Shared tags (Git)** in the folder or request menu to include selected
labels in the workspace. **Tags** stays private. A teammate who pulls the
folder can find its requests with `tag:billing` in universal search. Only
direct shared tags are saved. Both stages of folder scripts travel with the
folder and require local review in **SCRIPTS** before the first send.

## Review credentials

A lock in place of **Review changes** means a saved request or folder
contains a literal credential. Getman pauses the entire workspace write
to avoid publishing a partial tree. Select **Review credentials** to see
the affected paths and fields. The same review applies to Postman export.

Choose **Move to folder secrets** to replace the listed values with
`{{variables}}` stored in the nearest folder. Shared files contain references
and empty secret values. Reopen any already open request before saving it
again. For requests at the root, move them to a folder or edit the credentials
manually. Retry export after making changes.

If Git and the unsynced local collection differ at startup and the local
tree still has literal credentials, Getman disconnects the workspace to
preserve both versions. Back up your local collection, review the credentials
and reconnect in **Settings → WORKSPACE**. Connecting a nonempty folder
imports its contents. Choose an empty folder to mirror the local version.

Review covers structured tokens, passwords, API keys, OAuth client secrets
and common credential headers. It also checks names such as `access_token`,
`api_key` and `client_secret` in query parameters, disabled parameters and
text form fields. Row numbers start at one in each list so you can identify
duplicates. Cancelling keeps the collection intact and sharing paused.
Inspect other URL components, scripts, raw bodies, attachments and free text
yourself. Existing commits, backups and request versions are
unchanged. Rotate any credential already shared accidentally.
