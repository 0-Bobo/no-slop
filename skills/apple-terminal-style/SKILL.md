---
name: apple-terminal-style
description: "Apply the dark, macOS-Terminal-inspired design system (near-black panels, Geist Sans/Mono type, traffic-light window chrome, flat 6px radius, cyan/green/red/yellow status accents) to any UI surface - web app, desktop app, or plain notes/docs. Use whenever the user asks for a 'terminal style', 'Apple terminal look', 'macOS terminal theme', or wants a new screen/note to match that look."
---

# Apple Terminal style

A dark, flat, monospace-leaning design language modeled on macOS Terminal.app, generalized from the Triage security-tool UI so it works for a web app, a native/desktop app, or a plain text note, not just a website.

## Core tokens

Colors (near-black base, no pure grays-only palette):

| Token | Value | Use |
|---|---|---|
| `--bg` | `#0e0e0e` | Primary panel/page background |
| `--bg2` | `#000000` | Recessed surfaces (input fields, code blocks, nested panels) |
| `--accent` | `#f4f4f4` | Primary text, primary buttons, active state |
| `--accent-dim` | `#b5b5b5` | Secondary text, disabled-but-visible state |
| `--accent-soft` | `rgba(244,244,244,.10)` | Hover/selection fill, never a solid color |
| `--cyan` / `--cyan-dim` | `#6aa0c8` / `#4d7d9f` | Info, links, neutral highlights |
| `--green` | `#57b76a` | Success / ok |
| `--red` | `#e2635f` | Error / danger |
| `--yellow` | `#d4bb55` | Warning |
| `--radius` | `6px` | The ONLY corner radius anywhere. Flat, not rounded-card-heavy. |

Copy-paste starter with the exact values. Reuse these; never invent a new color or radius:

```css
:root {
  --bg: #0e0e0e;         /* primary panel/page background */
  --bg2: #000000;        /* recessed surfaces: inputs, code blocks, nested panels */
  --accent: #f4f4f4;     /* primary text, primary buttons, active state */
  --accent-dim: #b5b5b5; /* secondary text, disabled-but-visible */
  --accent-soft: rgba(244, 244, 244, 0.10); /* hover/selection fill, never a solid */
  --cyan: #6aa0c8;       /* info, links, neutral highlights */
  --cyan-dim: #4d7d9f;
  --green: #57b76a;      /* success / ok */
  --red: #e2635f;        /* error / danger */
  --yellow: #d4bb55;     /* warning */
  --radius: 6px;         /* the only corner radius anywhere */
}
```

Tertiary/muted text (timestamps, line numbers, placeholder hints) uses `#8f8f8f`, measured at ≈6.0:1 on `--bg` and ≈6.5:1 on `--bg2`, both clearing WCAG AA (4.5:1). Never go lighter-muted than this for anything that must be read, only for genuinely decorative chrome.

Typography is two families, used by role, never mixed within one text run:
- **Sans (Geist Sans or system equivalent: SF Pro, Inter)**: all prose, labels, buttons, headings, notes body text.
- **Mono (Geist Mono or system equivalent: SF Mono, JetBrains Mono)**: anything that is data, i.e. code, file paths, hashes, IDs, addresses, log/terminal output, raw numbers in a table.

A separate `--font-display` may be used for large headings only; it should still be a geometric sans, not a serif or script face, since this style never uses serifs.

## Terminal chrome (the signature element)

A "terminal window" panel, used for any block of raw/log/output content (console output, code results, a note's "scratch" section):
- Title bar: a thin bar above the content, same `--bg2` as recessed surfaces, with three small circles top-left (red `--red`, yellow `--yellow`, green `--green`, ~12px diameter, 8px gaps), the macOS traffic-light signature. No functional buttons needed; they're decorative chrome signaling "this is terminal/log output."
- Body: `--bg2` background, mono font, `--radius` corners on the outer container only (not re-applied per line).
- Optional centered title text in the bar, small, `--accent-dim`.

## Applying it beyond websites

- **Web app**: CSS custom properties exactly as above; `--accent-soft` for hover states instead of a second solid color.
- **Desktop/native app**: map tokens to the platform's dark-mode semantic colors (e.g. a window background layer, label/secondaryLabel text colors) but keep the terminal-chrome panel as a literal custom-drawn component wherever the app shows raw/log output, and don't let the OS's default list/table style override it.
- **Notes / plain documents**: no real traffic-light chrome possible, so simulate the *feel* instead: mono font for the whole note (or at minimum for any code/log excerpt), a `---` or thin rule standing in for the title bar, and restraint: short paragraphs, no color beyond the four status accents used sparingly for genuine status words (not decoration).

## Rules

- Flat only: no gradients, no drop shadows beyond a 1px border, no decorative illustrations.
- Status (success/error/warning/info) is color **plus** a text label or icon, never color alone.
- Motion, if any, is for state changes only (a panel opening, a status flipping), never ambient/looping animation.
- Reuse the token list above before introducing any new color or radius value.
