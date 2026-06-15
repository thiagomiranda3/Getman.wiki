# Themes and Appearance

Getman ships three full visual themes, each with light/dark and a density toggle.
Change them in **[[Settings]]** or via the **[[Command Palette]]** (`Cmd/Ctrl+K`).
Theme changes apply instantly (no restart).

## Themes

| Theme (picker label) | Vibe |
|----------------------|------|
| **BRUTALIST** (default) | Thick borders, hard shadows, uppercase display type |
| **EDITORIAL** | Quieter, long-form reading aesthetic |
| **ARCANE QUEST** | Tongue-in-cheek fantasy RPG skin |

All three share the same engine and features — only the look changes. The chosen theme is remembered across restarts.

## Dark mode

The **DARK MODE** toggle in Settings switches the active theme between its light and dark variants. Default is light.

## Compact mode

The **COMPACT MODE** toggle tightens the UI — smaller fonts, padding, icons, tab-bar height, and grab handles — to fit more on smaller displays. Default is off. Approximate effects:

| Element | Normal | Compact |
|---------|--------|---------|
| Tab bar height | 60 px | 40 px |
| Body font | 12 pt | 11 pt |
| Small font | 10 pt | 9 pt |
| Icons | 24 pt | 18 pt |
| Default side-menu width | 300 px | 240 px |

## Why three themes?

They demonstrate that the whole UI reads sizing, colour, shape, and typography from a theme layer — so the app can look dramatically different without changing behavior. If you build from source, adding a fourth theme is a self-contained change (see the project README/CLAUDE notes).

Related: [[The Interface]] (how the layout itself adapts to width).
