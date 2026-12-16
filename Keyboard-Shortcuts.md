# Keyboard Shortcuts

Getman is built to be driven from the keyboard. On macOS the modifier is **Cmd**;
on Windows/Linux it's **Ctrl**.

| Action | macOS | Windows / Linux |
|--------|-------|-----------------|
| **New tab** | `Cmd + N` | `Ctrl + N` |
| **Close current tab** | `Cmd + W` | `Ctrl + W` |
| **Reopen closed tab** | `Cmd + Shift + T` | `Ctrl + Shift + T` |
| **Send request** | `Cmd + Enter` | `Ctrl + Enter` |
| **Save to collection** | `Cmd + S` | `Ctrl + S` |
| **Save all** | `Cmd + Alt + S` | `Ctrl + Alt + S` |
| **Beautify JSON body** | `Cmd + B` | `Ctrl + B` |
| **Complete body** | `Option + Space` | `Ctrl + Space` |
| **Command palette** | `Cmd + K` | `Ctrl + K` |
| **Switch environment** | `Cmd + E` | `Ctrl + E` |
| **Focus URL bar** | `Cmd + L` | `Ctrl + L` |
| **Next tab** | `Ctrl + Tab` | `Ctrl + Tab` |
| **Previous tab** | `Ctrl + Shift + Tab` | `Ctrl + Shift + Tab` |
| **Jump to tab 1–9** | `Cmd + 1` … `Cmd + 9` | `Ctrl + 1` … `Ctrl + 9` |
| **New panel** | `Cmd + Shift + N` | `Ctrl + Shift + N` |
| **Next / previous panel** | `Cmd + Shift + ]` / `Cmd + Shift + [` | `Ctrl + Shift + ]` / `Ctrl + Shift + [` |
| **Jump to panel 1–9** | `Cmd + Shift + 1` … `Cmd + Shift + 9` | `Ctrl + Shift + 1` … `Ctrl + Shift + 9` |
| **Keyboard shortcuts cheat-sheet** | `Cmd + /` | `Ctrl + /` |

## Notes

- **Send** resolves the active [[Environments and Variables|environment]] before dispatching, just like the SEND button.
- **Save** updates the linked request if there is one, otherwise prompts you to save into a [[Collections|collection]].
- **Save all** saves every dirty, collection-linked tab across every panel in one shot, reporting a summary snackbar (dirty-but-unlinked tabs are skipped and called out by count, since saving one needs a name prompt a bulk action can't stop for). See [[The Interface#save-all|The Interface]].
- **Reopen closed tab** restores the most recently closed tab (Getman remembers the last 10, in-memory only); it's a no-op once the stack is empty. Also on a tab's right-click menu — see [[The Interface#tab-actions|The Interface]].
- **Beautify** pretty-prints the request body when it's JSON.
- **Switch environment** opens the **SWITCH ENVIRONMENT** overlay — an arrow-key navigable list of **No Environment** plus your environments; Enter (or click) switches the active one, Esc cancels. See [[Environments and Variables]].
- **Next/Previous tab** open the [[Request Tools|Quick switcher]] across panels, in order of recent use. Keep Ctrl down and press Tab again to cycle, use Shift to reverse direction, release Ctrl to switch or press Esc to cancel.
- **Jump to tab N** activates the Nth tab (no-op if there aren't that many).
- **Panels** group your tabs into virtual-desktop workspaces — the panel shortcuts mirror the tab ones with **Shift** added (next/previous wrap around; jump-to-panel-N is a no-op past the last panel). See [[Panels]].
- **Focus URL** jumps the cursor into the active tab's URL field.
- **Send request** also works with plain **Enter** while the URL field is focused, and with the **numeric-keypad Enter** (`Cmd/Ctrl + NumpadEnter`).
- **Save request** (`Cmd/Ctrl + S`) now also works while focus is outside the request editor (e.g. in the HISTORY or collections search fields): a modified request that is saved to a collection is saved in place; an unsaved request shows a hint to focus it first (the save-to-collection prompt needs the editor).
- **Keyboard shortcuts cheat-sheet** opens a **KEYBOARD SHORTCUTS** dialog listing every shortcut on this page, grouped and platform-correct. Pressing the same shortcut again (or **Esc**, or **CLOSE**) closes it.

## Shortcut hints in the UI

Buttons for the shortcuts above now show their combo right in the tooltip — hover **SEND**, **Save**, **Beautify JSON**, the environment selector, **new tab**, or **new panel** to see the exact keys for your platform, so you don't need to memorize this page.

## In-editor shortcuts

The request-body and response code editors also support **`Cmd/Ctrl + F`** to open a find panel. If text is selected when you press it, the selection is pre-filled **and pre-selected** in the find box, so typing or pasting replaces it.

**Complete body** applies while the request-body code editor has focus. It
opens property-name suggestions in a JSON key position or `{{variable}}`
suggestions in a variable/value position. **↑ / ↓** moves the selection,
**Enter** or **Tab** accepts, and **Esc** closes the menu. Typing a property name
or `{{` also opens suggestions automatically. JSON field suggestions are
available in JSON **RAW** bodies and GraphQL **VARIABLES (JSON)**; GraphQL **QUERY**
text offers variables only. See [[Building Requests]].

**Since v1.11.1:** macOS uses **`Option + Space`** for
body completion and variable completion in URL and other fields. Windows and
Linux use **`Ctrl + Space`**. This replaces the macOS `Cmd + Space` binding,
which conflicts with Spotlight; no system shortcut remapping is needed.

See also: [[Command Palette]] for fuzzy navigation, and [[The Interface]] for mouse/drag tab actions.
