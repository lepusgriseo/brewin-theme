# Brewin

A command-line theme for Obsidian. Everything is set in a monospace font, dark mode is **black** and
light mode is **parchment**, corners are square, the cursor is a block, headings show their `#` level
and bullets are `>` prompts. Its palette, **Ember**, gives every markdown element a look of its own: a
colour per heading level, honey bold, olive italics, mint code, coral links, rose tags, and task boxes
that hold 20 symbols besides the tick.

It changes what is **inside notes**, plus the accent colour, the font and the corners everywhere.
Sidebars, dialogs and settings keep Obsidian's own layout, which already works on a phone.

## The terminal

- **One monospace font for everything**: notes, headings, sidebars, tabs, settings. It is the
  device's own (SF Mono on a Mac or iPhone, Cascadia Code or Consolas on Windows, JetBrains Mono or
  Source Code Pro where installed, else the system monospace); nothing is downloaded or bundled. A
  font chosen under Settings → Appearance still wins.
- **Eighty columns.** With *Readable line length* on, a line holds 80 characters.
- **Dark is black** (`#000`, kind to OLED screens), with sidebars a shade off it and parchment text.
  **Light is parchment** (`#e8dcc4`) with brown-black ink; every text colour is at least 4.5:1 on it.
- **Square corners** on buttons, inputs, checkboxes, tags, callouts, code, dialogs and tabs.
- **A block cursor** in amber where the device can draw one (desktop Obsidian does; others keep the line).
- **Headings show their level**, dimmed: `# `, `## `, `### ` … In Live Preview the marks are drawn on
  every heading except the one being edited, where the real ones are showing.
- **Bullets are `>` prompts**, and quotes have a thin rule, like `│`.

## Installing

**From Obsidian** (once it's listed in the community directory): Settings → Appearance → Themes →
**Manage** → search for *Brewin* → **Install and use**.

**By hand:** download `manifest.json` and `theme.css` from the
[latest release](../../releases/latest) into `<your vault>/.obsidian/themes/Brewin/`. Then choose
**Brewin** under Settings → Appearance → Themes.

Choose dark or light under *Base color scheme*. Both are designed; neither is an afterthought.

## How each element looks

| Element | Looks like |
|---|---|
| Headings | H1 amber → H2 coral → H3 gold → H4 sage → H5 mauve → H6 stone. Each level is a step smaller and lighter; H6 is in small capitals. |
| Heading marks | `#` to `######` before each heading, in the faint text colour |
| Note title | Text colour, at H1 size, so the amber H1 under it still stands out |
| **Bold** | Honey |
| *Italics* | Olive |
| ~~Strikethrough~~ | Faded, with a coral line |
| `Inline code` | Mint on a square chip |
| Code blocks | A darker panel of their own, with syntax colours from the heading palette |
| Links | Coral, underlined a little below the letters; the underline darkens on hover. Unresolved links are dashed and dimmer. |
| #tags | Rose pills |
| ==Highlights== | An amber wash, square like a terminal selection |
| > Quotes | A thin gold rule and a gold tint, in the editor too |
| Lists | Amber `>` bullets, gold numbers |
| Rules (`---`) | Amber, fading out at both ends |
| Tables | An amber-tinted header row |
| Callouts | A coloured rule down the left, on top of the usual tint |
| Tasks | A sage tick, plus the symbols below |

## Task symbols

Type a symbol between the brackets instead of `x`. Each fills the box with its own colour and draws its
own mark. Only `[x]` and `[-]` strike the line through; every other symbol leaves the text as it is. A
letter that isn't in this list gets the ordinary sage tick.

| Type | Means | Box |
|---|---|---|
| `- [ ]` | open | empty |
| `- [x]` | done | sage tick, line struck through and faded |
| `- [/]` | in progress | half filled in sage |
| `- [-]` | cancelled | grey ×, line struck through in coral and faded |
| `- [>]` | forwarded, moved on | grey arrow |
| `- [<]` | scheduled | grey calendar |
| `- [?]` | question | yellow ? |
| `- [!]` | important | orange ! |
| `- [*]` | star | yellow star |
| `- ["]` | quote | cyan quote marks |
| `- [i]` | information | blue i |
| `- [I]` | idea | yellow lightbulb |
| `- [S]` | money, savings | green £ |
| `- [l]` | location | red pin |
| `- [k]` | key | yellow key |
| `- [b]` | bookmark | orange bookmark |
| `- [f]` | fire, urgent | red flame |
| `- [w]` | win | purple trophy |
| `- [u]` | up, improving | green rising arrow |
| `- [d]` | down, slipping | red falling arrow |
| `- [p]` | pro | green thumbs-up |
| `- [c]` | con | orange thumbs-down |

The set follows the alternate checkboxes of the Minimal theme, so notes written for Minimal look right
here too. The one difference is `[S]`, which shows £ rather than $.

**Symbols only change how a line looks.** Obsidian counts any symbol as a ticked box, and so do task
plugins that read checkboxes (in Brewin Planner, for example, only `[ ]` is an open task). Marking a
line `[!]` takes it off those lists, exactly as ticking it would.

## The palette

Every colour is set once, in section 1 (dark) or section 2 (light) of `theme.css`. Change one there and
it changes everywhere it is used.

| Role | Dark | Light |
|---|---|---|
| Page | `#1f1b18` warm black | `#fbf7f0` paper |
| Sidebars | `#2a2420` | `#f1ebe1` |
| Text | `#e6dccf` parchment | `#2b241e` ink |
| Muted / faint text | `#bfb3a5` / `#7a6e62` | `#5f5449` / `#a89a89` |
| Accent | amber, dark text on it | burnt amber, white text on it |
| H1 amber | `#f0a35e` | `#b25a0c` |
| H2 coral | `#e57a68` | `#b23f2c` |
| H3 gold | `#d9b35f` | `#8a6510` |
| H4 sage (and ticks) | `#9fbf7a` | `#4b7a2a` |
| H5 mauve | `#c99ad6` | `#8a4aa6` |
| H6 stone | `#a89f94` | `#6f655a` |
| Bold honey | `#f2c38b` | `#8f4a0e` |
| Italic olive | `#b5c58a` | `#5c6b1f` |
| Code mint | `#8fd3c1` | `#1d6e5f` |
| Links coral | `#ef8a6f` | `#b8452c` |
| Tags rose | `#e59aa6` | `#a83f5c` |

The meaning colours (red, orange, yellow, green, cyan, blue, purple, pink) are warmed to sit with the
palette but stay plainly themselves. Callouts, the task symbols and plugins that use Obsidian's colour
variables pick them up.

## On a phone

- **Warm pages kept:** Obsidian normally swaps in pure black pages (and pure black text in light mode)
  on mobile. The theme keeps its warm palette on every device.
- **Closer heading steps:** headings step down more gently on a phone (H1 1.55em rather than 1.85em),
  still one step per level.
- **Snippets:** a CSS snippet that sets heading sizes overrides these steps, so leave sizes to the theme.

## Inside `theme.css`

| Section | What it holds |
|---|---|
| 1 · Dark | The dark palette: base greys, accent, meaning colours, the `--ember-*` element colours |
| 2 · Light | The same for light |
| 3 · Mapping | The palette onto Obsidian's own variables (headings, bold, code, links, tags, quotes, lists, checkboxes, tables, callouts), plus the phone adjustments |
| 4 · Elements | What variables can't reach: code blocks, strikethrough, link underlines, highlight corners, rules, list numbers, quotes in the editor |
| 5 · Task symbols | One rule pair per symbol, plus `[/]` and the cancelled line |

**Where the mapping sits:** section 3 is set on `.theme-dark, .theme-light`, not on `body`, so it still
applies wherever Obsidian puts a theme class (PDF export uses `.theme-light` for printing).

**How the task symbols are drawn:** each one sets `--checkbox-color` on its box and swaps the box's
`::after` mask for a new icon. That is the same mechanism Obsidian uses to draw its tick, so the
symbols sit exactly where the tick does. Reading view marks the list item (`li[data-task]`), Live
Preview marks the box itself (`input[data-task]`), and each rule covers both.

The theme declares nothing as `!important`, so any of it can be overridden with a snippet.

## Network use

None. Everything is in `theme.css`, including the icons, which are embedded as SVG. The theme never
loads anything from the internet.

## Needs

- **Obsidian 1.9 or later** (`minAppVersion` in `manifest.json`).
- **A recent rendering engine:** the colour blends use CSS `color-mix()`. Current Obsidian on desktop,
  Android and iOS 16.2+ all have it.

## Versions

- **1.1.0** (2 Dec 2026): task symbols, 20 of them, each in an Ember colour with its own mark. `[-]`
  is struck through in coral.
- **1.0.0** (29 Nov 2026): the Ember palette in dark and light, a look for every markdown element, and
  the warm palette kept on phones.

## Credits and licence

- **Icons:** the task-symbol icons are [Lucide](https://lucide.dev)'s, the same set Obsidian uses.
  The bare `?`, `!` and `i` marks are drawn after Lucide's. Lucide is under the ISC licence, and some of
  its icons come from Feather under MIT. Both notices are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- **Symbol set:** follows the alternate checkboxes of the [Minimal](https://github.com/kepano/obsidian-minimal)
  theme by Steph Ango. No code is taken from it.
- **Inspiration:** the idea of a colour per heading level and a look for each element came from the
  Cybertron theme.

Brewin itself is under the MIT licence: see [LICENSE](LICENSE).

## Brewin plugins

With this theme on, the Brewin plugins share one look: typewriter headings, plain text for reading, small corners, a signature colour for each (Planner amber, Habits sage, Fitness coral, Bikes gold, LAN mint, Atlas blue, Inventory honey, Library mauve, Ledger green, Ikigai rose), a `~/name $` prompt for a title and a chart palette checked for colour blindness. With another theme the plugins keep their own style.
