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

## Reactive effects

Themes don't just sit there — they **react to your requests**. When you send a request and a response comes back, the active theme plays an effect scaled to its personality. Sending, success (2xx/3xx), client errors (4xx), server/network errors (5xx), and cancellations each look different.

| Theme | Sending | Success | Error |
|-------|---------|---------|-------|
| **LIQUID GLASS** | a liquid ripple from the SEND button; the wallpaper carries a soft highlight that follows your cursor | a clean concentric ripple + accent bloom | the glass cracks, then heals |
| **ARCANE QUEST** | a spinning rune ring around SEND; shooting stars and constellations drift through the starfield | a golden sparkle shower + shimmer sweep ("spell lands") | a crimson runic crack + a brief screen shake |
| **BRUTALIST** | the SEND button slams down with a hard offset | a giant status-code ink-stamp (e.g. **200**) thuds onto the screen | a glitch-shake + bold code stamp |
| **CLASSIC / EDITORIAL / DRACULA** | a gentle press | a slim green status-pulse along the top edge | a slim red pulse + a tiny shake |

The calm themes (Classic/Editorial/Dracula) stay deliberately quiet — no background motion — which is part of what makes the loud themes stand out. Changing themes also plays a brief **sweep transition**.

## Themed sound

Turn on **THEME SOUNDS** in Settings (off by default) to add short, themed audio cues on send and response. It's independent of the visual toggle below, so you can have silent visuals or quiet sound as you prefer. See [[Settings]].

> **Tip:** On lower-powered machines or the web build, enable **REDUCE VISUAL EFFECTS** in Settings. It turns off all the heavy motion — the backdrop blur and animated wallpaper LIQUID GLASS uses, the ARCANE QUEST starfield, and every reaction effect, screen shake, and theme-switch sweep across all themes — leaving a clean, static UI. (Sound is controlled separately by **THEME SOUNDS**.)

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
