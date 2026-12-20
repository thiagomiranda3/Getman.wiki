# Themes and Appearance

Choose one of 19 themes in **SETTINGS → APPEARANCE → THEME** or use the
**[[Command Palette]]** (`Cmd/Ctrl+K`). The change takes effect immediately
and persists across restarts. **DARK MODE** and **COMPACT MODE** work with
every theme. New installations start with **CLASSIC**. Changing themes on
desktop keeps the selected sidebar tab and its search text in place.

Use **PREVIEW** in **APPEARANCE** to compare the request and response
styles as you change settings. The sample JSON reflects your current
theme, dark mode and compact mode.

## Themes

| Theme (picker label) | Vibe |
|----------------------|------|
| **CLASSIC** (default) | Calm, native desktop-tool look — neutral gray surfaces, hairline borders, soft small radii, tight padding, and a single muted-indigo accent. In the spirit of Postman/Bruno. |
| **BRUTALIST** | Thick borders, hard shadows, uppercase display type |
| **EDITORIAL** | Quieter, long-form reading aesthetic |
| **ARCANE QUEST** | Tongue-in-cheek fantasy RPG skin |
| **DRACULA** | The popular dark palette — clean, flat, purple-and-pink accents |
| **LIQUID GLASS** | Floating navigation with curved reflections, a blue **SEND** button and solid editors. Available in both light and dark modes. |
| **AURIS** | Augmentation-era sci-fi **HUD** — warm amber on a near-black void, chamfered/angled panels, glowing targeting brackets, drifting scanlines, and technical monospace readouts. AURIS goes furthest: built on the open-source [`auris`](https://pub.dev/packages/auris) UI kit, it swaps in a whole different **widget set** (HUD panels, status badges, chamfered switches, and a live terminal-style log). Light + dark. |
| **MATRIX** | Neon green on black in dark mode, deep green on pale mint in light mode. Columns of symbols fall behind the workspace. The code editors have a solid background for readability. |
| **OUTRUN** | A striped sun, neon mountains and a scrolling grid. The horizon follows the pointer and an equalizer moves while you wait. |
| **SAKURA** | Ink branches on textured paper. Falling petals drift around the pointer and blossoms turn while a request is pending. |
| **PIXEL QUEST** | A pixel landscape cycles through day and night. Clouds drift past walking characters. The buttons use original pixel lettering. |
| **INTERSTELLAR** | A bright disk rotates around a black hole. Moving the pointer closer bends the surrounding star field. |
| **PIP-BOY** | A radar sweep and scanlines in green phosphor or amber. A battery fills while a request is pending. |
| **WINDOWS 95** | Raised controls, blue selection bars and a still teal desktop. An hourglass turns while you wait. |
| **VHS** | Analog grain, tracking bands, color separation and a running tape counter. Two reels spin while sending. |
| **OCEAN** | Rounded controls over shafts of underwater light, ripples and rising bubbles. |
| **LOFI** | Rain on the window, coffee and a sleeping cat that occasionally stretches. Local time sets the daylight, sunset or lamplight, independently of the interface mode. |
| **CIRCUIT BOARD** | Copper traces connect chips and solder pads. Pulses travel along the traces and a glow follows the pointer. |
| **AXIOM 3D** | A suspended icosahedron, faceted panels and menus that unfold in perspective. |

## Axiom 3D

Select **AXIOM 3D** in **SETTINGS → APPEARANCE → THEME**. Move the
pointer across the workspace to rotate the 20 triangular plates around
a glowing core. The floating platform, mountains and beveled panels shift
at different depths. Open the panel selector,
the list of open tabs or the HTTP method menu to see the perspective
transition.

The icosahedron appears in **PREVIEW** and in an empty HTTP response pane
with enough space. Sending a request replaces it with a small activity
indicator, then the response. The system's reduced motion preference
keeps the model and panels still and skips the theme's folding animations.

| Light mode | Dark mode |
| --- | --- |
| ![Axiom 3D light mode](https://raw.githubusercontent.com/wiki/thiagomiranda3/Getman/images/axiom-light.png) | ![Axiom 3D dark mode](https://raw.githubusercontent.com/wiki/thiagomiranda3/Getman/images/axiom-dark.png) |

## Liquid Glass

Choose **LIQUID GLASS** under **SETTINGS → APPEARANCE → THEME**. The sidebar,
open tabs and URL bar float over the workspace. Move the pointer across
a toolbar or press a control to see the edge lighting respond. Dialogs blur
what is behind them. Request and response data stay on solid backgrounds.

Getman renders this Apple-inspired effect in Flutter. The curved edges
refract the workspace wallpaper. The system reduced motion preference
turns off interactive highlights. High contrast makes the glass solid.

These screenshots show the same sample request with **DARK MODE** off and on.

| Light mode | Dark mode |
| --- | --- |
| ![Liquid Glass light mode](https://raw.githubusercontent.com/wiki/thiagomiranda3/Getman/images/liquid-glass-light.png) | ![Liquid Glass dark mode](https://raw.githubusercontent.com/wiki/thiagomiranda3/Getman/images/liquid-glass-dark.png) |

## Theme gallery

These samples show the backgrounds, method badges and buttons of the ten
new themes. The workspace tints the backgrounds behind panels and keeps
code editors opaque. The system reduced motion preference freezes the
illustrations and waiting indicators.

| Dark mode | Light mode |
| --- | --- |
| ![Ten dark theme samples](https://raw.githubusercontent.com/wiki/thiagomiranda3/Getman/images/themes-dark.png) | ![Ten light theme samples](https://raw.githubusercontent.com/wiki/thiagomiranda3/Getman/images/themes-light.png) |

## Original components per theme

Themes customize different parts of the workspace. The ten themes in the
gallery have their own action styles, method and status badges and waiting
indicators. Other themes include the following components.

- **BRUTALIST** — hard "ink-stamp" method/status badges and slab panels with a stuck-on header label, a chunky switch that snaps across its track, printed key/value rows, and a fanfold line-printer realtime log.
- **ARCANE QUEST** — runic-framed parchment panels, a faceted **gem** status badge, a grimoire-style log, an enchanted-lever toggle, "runestone" metric chips, and a summoning-ring loading spinner.
- **LIQUID GLASS** uses rounded segmented controls, Cupertino switches and a small activity indicator. Colored dots identify methods and status codes.
- **EDITORIAL** — a print-magazine treatment: hairline "article" panels with serif headings, quiet small-caps tags, footnote-style metrics, reference-list rows, and a restrained dispatch-style log (all static, by design).
- **DRACULA** — a neon **dev-console**: panels with a `// comment` header and a soft purple glow, neon capsule badges, a REPL-style log (`→ ← ✓ ✗`), and a blinking-cursor "awaiting response" line.
- **AURIS** — the sci-fi HUD widget set built on the external `auris` kit (see the table above).
- **MATRIX** uses beveled buttons, monospaced tabs, color-coded HTTP tags and a segmented progress indicator while waiting for a response.
- **CLASSIC** keeps the standard widgets by design — the calm, native default that makes the others stand out.

It's the same app underneath; only the rendering changes.

## Motion across the app

Animated backgrounds respond to the pointer and dim after inactivity.
For a still background, choose **CLASSIC**, **EDITORIAL**, **DRACULA** or
**WINDOWS 95**. The latter still shows its hourglass while waiting.

- **Collections** use themed drag feedback, drop highlights and folder animations in motion-enabled themes.
- **Theme changes** play a short sweep.
- The **SEND** button shows a circular progress indicator in flight. The response panel shows the theme's waiting indicator.

## Matrix

Open **SETTINGS → APPEARANCE → THEME** and select **MATRIX**. Switch **DARK MODE** on for the black terminal or off for the mint version. The rain dims when you leave the workspace idle. If your system requests reduced motion, the rain and the segmented indicator stay still.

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

They demonstrate that the whole UI reads sizing, colour, shape, typography — and now even its component *widgets* (every theme but Classic ships its own set) — from a theme layer, so the app can look dramatically different without changing behavior. A theme can also build on an external widget kit (AURIS uses `auris`). If you build from source, adding another theme is a self-contained change (see the project README/CLAUDE notes).

Related: [[The Interface]] (how the layout itself adapts to width).
