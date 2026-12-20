# Response diff

Compare the **current tab's response** against an earlier one and see exactly
what changed: a line-by-line diff of the pretty-printed bodies plus a summary of
the status-code and header differences. It answers "did this endpoint's response
change since I last saved it?" and "why does this run differ from the last one?"

## Opening it

In the [[Responses|response]] **BODY** pane, open **More actions** (•••) and
choose **Compare response**.

- It's **hidden** when there's no response on the tab yet.
- It's **disabled** (with the tooltip *No saved examples or matching history to
  compare*) when there's nothing to compare against.

## Choosing what to compare against

Clicking **Compare response** opens a picker with up to three sections of targets:

- **PREVIOUS RESPONSES (this tab)** — earlier responses from this tab's
  [[Responses#response-history-time-travel|time-travel history]] (shown only
  when the tab has more than one recent response). Lets you diff "now vs. my
  last call" without re-sending.
- **SAVED EXAMPLES** — the [[Collections|saved examples]] of this request's
  collection node (each captured response).
- **RECENT (this request)** — recent [[History|history]] entries whose **HTTP
  method and URL match** the current request.

A section with no targets shows *None*. Click a target, or move to it with
**Tab** and press **Enter** to open the diff.

Previous responses use the same numbering as **HISTORY**. For example,
**HISTORY: #2** is the second most recent response. The response you're
viewing is omitted. Two sends with identical results are still
separate choices, so you can confirm that nothing changed. If you open an
older response, you can compare it with **Latest**.

## Reading the diff

The diff view shows:

- **A summary header** — each response has its own status badge next to
  its label. The current response comes first, followed by the selected
  target. A line below summarizes the headers (*Headers match* or
  *N header(s) changed*). When headers differ, each changed/added/removed header
  is listed with `+` for additions, `-` for removals or `~` for changes.
  For example, `~ ETag: v2 → v1` shows the current value followed by the
  selected target’s value. Scroll past long header lists to reach the body.
- **A unified body diff** — the two **pretty-printed** bodies, line by line.
  Added lines and removed lines are tinted in the theme's diff colours (green /
  red by convention), each with a `+` / `-` gutter glyph; unchanged lines are
  shown plain.

If the bodies match, you'll see **Bodies are identical.** (the status/header
summary still shows above). If everything matches — same status, same headers,
same body — it reads **These responses are identical.**

## Limits

- The body diff is **line-level on the pretty-printed body** — it isn't semantic
  or key-aware, so re-ordered JSON keys show as changed lines even when the data
  is equivalent. (Char/word-level highlighting is a possible future addition.)
- Responses **over ~512 KB**, formatting that would exceed that size, or
  comparisons with too many differing lines show the **status and header summary
  only**. The message is *Responses exceed the inline diff size or complexity
  limit. The status and header summary above still apply.* This also protects
  against small files containing thousands of short lines.
- Identical bodies within the size limit are recognized directly, even when they
  contain many lines. Comparison runs in the background to keep the interface
  responsive.
- The diff is read-only and computed on demand — nothing is persisted.

See also: [[Responses]], [[Collections]] (saved examples), and [[History]].
