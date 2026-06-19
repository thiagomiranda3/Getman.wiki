# Themes and Appearance

Getman ships six full visual themes, each with light/dark and a density toggle.
Change them in **[[Settings]]** or via the **[[Command Palette]]** (`Cmd/Ctrl+K`).
Theme changes apply instantly (no restart).

## Themes

| Theme (picker label) | Vibe |
|----------------------|------|
| **CLASSIC** (default) | Calm, native desktop-tool look — neutral gray surfaces, hairline borders, soft small radii, tight padding, and a single muted-indigo accent. In the spirit of Postman/Bruno. |
| **BRUTALIST** | Thick borders, hard shadows, uppercase display type |
| **EDITORIAL** | Quieter, long-form reading aesthetic |
| **ARCANE QUEST** | Tongue-in-cheek fantasy RPG skin |
| **DRACULA** | The popular dark palette — clean, flat, purple-and-pink accents |
| **LIQUID GLASS** | Apple-inspired theme — translucent frosted-glass panels with real backdrop blur, generous rounded corners, hairline highlight edges, and Apple system-blue accent. Ships a light **Clear** variant and a dark **Smoked** variant. |

All six share the same engine and features — only the look changes. The chosen theme is remembered across restarts. (Existing installs keep whatever theme you last selected; only fresh installs default to **CLASSIC**.)

> **Tip:** On lower-powered machines or the web build, enable **REDUCE VISUAL EFFECTS** in Settings to disable the backdrop blur and animated wallpaper that LIQUID GLASS uses by default.

## Dark mode

The **DARK MODE** toggle in Settings switches the active theme between its light and dark variants. Default is light.

**DRACULA** is a dark-first palette: its dark variant is the classic VS Code Dracula, and its light variant uses the Dracula project's official light companion, **Alucard** (a warm cream background).

## Compact mode

The **COMPACT MODE** toggle tightens the UI — smaller fonts, padding, icons, tab-bar height, and grab handles — to fit more on smaller displays. Default is off. Approximate effects:

| Element | Normal | Compact |
|---------|--------|---------|
| Tab bar height | 60 px | 40 px |
| Body font | 12 pt | 11 pt |
| Small font | 10 pt | 9 pt |
| Icons | 24 pt | 18 pt |
| Default side-menu width | 300 px | 240 px |

## Why several themes?

They demonstrate that the whole UI reads sizing, colour, shape, and typography from a theme layer — so the app can look dramatically different without changing behavior. If you build from source, adding another theme is a self-contained change (see the project README/CLAUDE notes).

Related: [[The Interface]] (how the layout itself adapts to width).
