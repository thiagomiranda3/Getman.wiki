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
  the collections. Disabled as **PULL — NO REMOTE** when the branch has no
  remote.
- **PUSH** — push your commits. The first push of a new branch sets its upstream
  automatically. Disabled as **PUSH — NO REMOTE** when there's no remote.
- **STASHES (n)** — open the stash manager.

Any git failure is surfaced in a **GIT ERROR** dialog rather than being swallowed.

### Stashes

The **STASHES** dialog lists your stashes, newest first. Each row has:

- **POP** — restore the stash's changes into the working tree and remove it.
- **DROP** — discard the stash. Because this is irreversible, it asks to confirm
  with **DROP STASH** ("This discards the stashed changes for good.").

When there are no stashes it shows **No stashes.**

## Credentials

Getman uses your **existing git credentials** — your SSH agent or credential
helper. **Nothing is stored in the app**, and Getman never edits your git config.
If a push or pull would normally prompt for authentication on the command line,
set that up once with your own git tooling and Getman rides on it.

## Conflicts

A pull that would conflict is **aborted and left for your own git tool** — Getman
runs `git rebase --abort` so you're never left with a half-rebased tree.
In-app conflict resolution is not shipped yet; resolve conflicts with your git
client, then **RELOAD FROM DISK**.

## Requirements at a glance

- **Desktop only** (hidden on web).
- `git` must be on your `PATH`.
- A workspace folder connected under **Settings → WORKSPACE**.

See also [[Import Export and Git Workspace]] for the on-disk file layout and
[[Data Privacy and Storage]] for what stays local.
