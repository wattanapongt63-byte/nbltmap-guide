# Style Guide

**The single source of truth for colors, typography, and tokens.** Every diagram draws from this — not from hex values inlined in other reference files. If you want to change the visual skin of Diagram Design, change this file.

**Current skin: nbltmap-guide (T-Map) brand**, onboarded from `index.html`'s `:root` CSS custom properties (§ Folder method — see [`onboarding.md`](onboarding.md)) — warm-cream paper, deep-navy ink, royal-blue accent. Swap these values again any time to change the skin.

To generate your own from a website URL, see [`onboarding.md`](onboarding.md).

---

## Tokens

### Semantic roles

Every token is referred to by **semantic role**, not by its hex value. Type references (`type-*.md`) and SKILL.md say `accent`, not `#f7591f`.

| Role | Purpose | Current (light) | Current (dark) |
|---|---|---|---|
| `paper` | Page background, default node fill | `#faf7f0` (warm cream) | `#0f1524` (deep navy) |
| `paper-2` | Diagram container bg, secondary fill | `#ffffff` | `#161e30` |
| `ink` | Primary text, primary stroke | `#182338` (ink) | `#eef1fb` |
| `muted` | Secondary text, default arrow stroke | `#4a5573` (ink-soft) | `#aab2cc` |
| `soft` | Sublabels, boundary labels | `#6d7796` (derived, lighter ink-soft) | `#c3c9de` |
| `rule` | Hairline borders | `rgba(24,35,56,0.12)` | `rgba(238,241,251,0.12)` |
| `rule-solid` | Stronger borders, baselines | `rgba(24,35,56,0.22)` | `rgba(238,241,251,0.22)` |
| `accent` | Focal / 1–2 max per diagram | `#1e3a8a` (site blue) | `#7fa0f0` |
| `accent-tint` | Fill for accent-bordered boxes | `#eaf0fc` (blue-tint) | `#1a2440` |
| `link` | HTTP/API calls, external arrows | `#1e3a8a` (site blue — same as accent) | `#7fa0f0` |

> **Brand palette source:** onboarded from `index.html`'s `:root` custom properties. `--paper` → `paper`, `--surface` → `paper-2`, `--ink` → `ink`, `--ink-soft` → `muted`, `--blue` → `accent` (the site uses the same blue for `accent` and `link`, since `a{color:var(--blue)}`), `--line`/`--line-strong` → `rule`/`rule-solid`. The site's `--amber` `#b45309`, `--rose` `#be123c`, and `--emerald` `#047857` are its per-role category colors (จังหวัด/อำเภอ/ประชาชน tags) — available as `type-*.md` per-node `color` overrides, not as the diagram `accent` (one accent, per the focal rule). `soft` has no direct site token; derived by lightening `--ink-soft` ~15%.

> **Note:** The pre-baked example HTML files in `assets/` were built under an earlier skin. Regenerating them against the current `style-guide.md` is a v5.1 task. New diagrams the skill produces will use the tokens above.

### Inversion rule (light → dark)

Any `rgba(28,25,23, X)` in light becomes `rgba(250,247,242, X)` in dark. Same opacities, RGB flipped. The accent gets a slight hue-shift brighter to read on dark paper.

### Series palette (multi-series chart types only)

A small set of desaturated, editorial-tone colors for chart types that genuinely need to distinguish multiple overlapping entities (currently: **radar**). The "1-focal" rule still holds — `accent` is reserved for the focal series; the palette below covers the rest.

| Token | Light | Dark | Notes |
|---|---|---|---|
| `series-1` | `#7c8f6f` (sage) | `#9caf8f` | Non-focal series |
| `series-2` | `#5e7a9b` (dusty-blue) | `#82a0c0` | Non-focal series |
| `series-3` | `#b8915a` (mustard) | `#d3ad7a` | Non-focal series |
| `series-4` | `#9c6b50` (rust-brown) | `#b88670` | Non-focal series |
| `series-5` | `#6e6479` (slate) | `#8d8298` | Non-focal series |

Fills sit at `0.18` opacity light, `0.22` dark; strokes use the full color. **Don't backfill these tokens to non-chart types** — architecture, swimlane, etc. continue to use muted-ink variants. The series palette is opt-in for diagrams where overlapping shapes demand distinguishable color, not a license to add color elsewhere.

### Terminal skin (opt-in alternate)

A self-contained palette for the terminal-window primitive (see [primitive-terminal.md](primitive-terminal.md)) — a CLI-chrome register for dev-tool posts and technical social cards. It does not replace the default skin above and isn't affected by onboarding; it's a second, fixed skin you opt into per-diagram.

| Token | Hex | Purpose |
|---|---|---|
| `terminal-page` | `#0a0a0a` | Page background behind the window |
| `terminal-paper` | `#141414` | Window body, node fill |
| `terminal-bar` | `#1b1b1b` | Titlebar strip |
| `terminal-border` | `#2b2b2b` | Window border, hairlines |
| `terminal-ink` | `#f5f5f5` | Primary text, primary stroke (same white-smoke as default `ink`) |
| `terminal-muted` | `#9a9a9a` | Secondary text, sublabels, ring stroke |
| `terminal-soft` | `#5c5c5c` | Tertiary — inactive dots, spokes |
| `terminal-accent` | `#ff5a36` | The one accent — focal station, prompt sign, active dot |
| `terminal-accent-tint` | `rgba(255,90,54,0.12)` | Fill for accent-bordered boxes |

**1-accent rule still holds.** Everything that isn't `terminal-ink` or `terminal-muted`/`terminal-soft` should be `terminal-accent` — never introduce a second hue.

---

## Typography

| Role | Family | Size | Weight | Usage |
|---|---|---|---|---|
| `title` | Prompt | 1.75rem | 600 | Page H1 (site's `--font-display`) |
| `node-name` | Sarabun | 12px | 600 | Human-readable labels (site's `--font-body`; renders Thai) |
| `sublabel` | Sarabun | 9px | 400 | Port, protocol, URL, field type — Thai-bearing, so `--font-body` rather than a mono face |
| `eyebrow` | Prompt | 7–8px | 600, tracked 0.14em, uppercase | Type tags, axis labels (matches site's `.cover .eyebrow` chip) |
| `arrow-label` | Sarabun | 8px | 400, tracked 0.02em | Arrow annotations |
| `callout` | Instrument Serif *italic* | 14px | 400 | Editorial asides only — kept off-brand deliberately (see note below) |

### Font stack

```html
<link href="https://fonts.googleapis.com/css2?family=Prompt:wght@400;600;700;800&family=Sarabun:wght@400;500;600&family=Plus+Jakarta+Sans:wght@400;500;600&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet">
```

**Load-bearing rule:** the brand has no monospace face, and diagram sublabels in this project carry Thai text — Geist Mono/JetBrains Mono don't cover Thai glyphs, so `sublabel`/`eyebrow`/`arrow-label` use the brand sans (Sarabun/Prompt) instead of a mono substitute. `Plus Jakarta Sans` (the site's `--font-num` for tabular/numeric data) is reserved for **pure-numeric or Latin-only** technical labels (ports, counts, coordinates) where Thai coverage isn't needed. Page title is Prompt, matching the site's `h1,h2,h3,h4{font-family:var(--font-display)}`. Italic Instrument Serif stays for annotation callouts (see [primitive-annotation.md](primitive-annotation.md)) per the §"Customizing the skin" constraint below — an all-sans brand still keeps one serif for typographic contrast on English-only editorial asides. **Never JetBrains Mono** as a blanket "dev" font.

---

## Stroke, radius, spacing

| Token | Value | Use |
|---|---|---|
| `stroke-thin` | `0.8` | Tag-box outlines, leaf nodes |
| `stroke-default` | `1` | Most strokes |
| `stroke-strong` | `1.2` | Emphasis strokes |
| `radius-sm` | `4` | Small tags |
| `radius-md` | `6` | Node boxes |
| `radius-lg` | `8` | Containers, rings |
| `grid` | `4` | Every coord, size, and gap is divisible by 4 (hard rule) |

---

## Node type → treatment

Semantic role combinations — reference these by name in type specs.

| Type | Fill | Stroke |
|---|---|---|
| `focal` (1–2 max) | `accent-tint` | `accent` |
| `backend` | `#ffffff` (white) | `ink` |
| `store` | `ink @ 0.05` | `muted` |
| `external` | `ink @ 0.03` | `ink @ 0.30` |
| `input` | `muted @ 0.10` | `soft` |
| `optional` | `ink @ 0.02` | `ink @ 0.20` dashed `4,3` |
| `security` | `accent @ 0.05` | `accent @ 0.50` dashed `4,4` |

---

## Customizing the skin

Four options:

1. **Run onboarding** — see [`onboarding.md`](onboarding.md). Drop a URL; the skill extracts the palette + fonts and rewrites this file.
2. **Edit by hand** — change the hex values in the tables above. Run the pre-output taste gate afterward to verify the accent still reads as "focal" against the new paper color.
3. **Brand handoff** — paste your existing design-token JSON into a new section here and map its tokens to the semantic roles above.
4. **Client profiles** — save and switch named skins, or bind one to a project, using [`profiles.md`](profiles.md).

### Constraints (don't break these)

- **Contrast**: `ink` must hit WCAG AA on `paper`. `muted` must hit AA on `paper` for 11px+ text.
- **One accent**: pick one color for `accent`. Two accents erases the focal signal.
- **No rainbow palette**: if your brand ships 8 colors, pick 3 (paper, ink, accent). The rest become `muted` variants.
- **Serif + sans + mono**: three families, not more. If brand typography is all sans, keep Instrument Serif for `title` and `callout` anyway — the contrast is load-bearing.
- **Paper is warm-neutral, not pure white**: pure white turns the design sterile. Pick a cream, bone, or light grey with a hint of warmth.
- **Dot pattern is optional, not default**: the 22×22 dot pattern is an opt-in "dotted paper" variant (good for long-form editorial hero diagrams). The default background is a clean `paper` fill, no pattern. When the pattern is enabled, it should sit at ~10% opacity of `ink` on `paper` — visible but quiet.
- **Container is clean by default**: the diagram sits directly on the page paper, no secondary container background or border. A framed variant (`paper-2` bg + `rule` border + 8px radius + padding) is available as an opt-in for card-heavy layouts, but don't reach for it by default — the extra chrome fights the figure.
