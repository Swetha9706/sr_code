# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

This is a static HTML/CSS website with no build steps or dependencies.

- **Local development**: Open any HTML file in a browser (e.g., `open index.html` on macOS, or double-click the file).
- **Live reload**: Not required; simply reload the browser after saving changes.
- **Testing**: No automated tests exist. Verify changes manually in the browser.
- **Linting/formatting**: No linter or formatter configured; maintain consistent HTML/CSS formatting manually.
- **Activity logging**: After making changes, append a brief description to `activity.log` (timestamped) to keep a record of work done.
- **Session logging**: Before ending a session (e.g., before running '/clear'), update `session_log.md` with the session end time and a brief summary, then follow the session close procedure outlined in `session_close.md`.
- **Deployment**:
  - GitHub Pages: Push to the `main` branch; the site deploys automatically to https://swetha9706.github.io/sr_code/
  - **Mandatory after every push**: verify the Pages build succeeded and the live site returns 200, following step 4 of `session_close.md` (Pages builds can fail silently and leave the site at a 404; retrigger the build via the API until it reports `built`).
  - cPanel hosting: After pushing to GitHub, log in to cPanel → File Manager → `public_html`, and re-upload the changed file(s), preserving the folder structure.
  - **Important**: Always push changes to the `main` branch only; do not create or push to other branches unless explicitly instructed.
  - **Commit message**: Use clear, concise messages describing the change.

## Codebase Structure

The site is a simple multi-page static site built with plain HTML and CSS. No JavaScript framework or build tool is used.

**Core pages** (all in the repository root):
- `index.html` – Home page (Moodboard v3 design system — see "Which design system applies" below)
- `aboutme.html` – About Me page (3a pastel design system)
- `work.html` – Project grid overview (3a pastel design system)
- `swethafullportfolio.html` – Full portfolio view (3a pastel design system)

**Project case studies** (located in `/Projects/`):
- `kretha.html` – Krētha case study
- `futurescope_Remix.html` – FutureScope case study
- `sip-scones.html` – Sip & Scones case study
- Images for each case study are stored alongside their HTML files.

**Assets**:
- Root-level images (backgrounds, icons, etc.)
- SVG icons (e.g., `Swipe.svg`)
- Large raster assets (e.g., `Vector.png`)

**Styling**:
- CSS is embedded directly in each HTML file (in `<style>` tags) or linked via external stylesheets if present—inspect individual files to confirm.
- No external CSS framework is used; styling is custom.

**Typical workflow**:
1. Edit the relevant HTML file directly.
2. Preview changes locally by reloading the file in a browser.
3. Append a timestamped note to `activity.log` describing the change.
4. Commit and push changes to GitHub (main branch only).
5. If deploying via cPanel, re-upload the modified file to the corresponding path in `public_html/`.

At the end of each session, follow the session close procedure in `session_close.md` before clearing context (e.g., running '/clear').

There are no build scripts, package managers, or preprocessing steps. All edits are made directly to the source files.

## Frontend Aesthetics

Avoid generic, "AI slop" design. Make creative, distinctive frontends that surprise and delight. Specifically:

**Typography**: Choose fonts that are beautiful, unique, and interesting. Avoid generic families (Arial, Inter, Roboto, system fonts); opt for distinctive choices that elevate the aesthetic.

**Color & Theme**: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Draw from IDE themes and cultural aesthetics for inspiration.

**Motion**: Use animations for effects and micro-interactions. Prioritize CSS-only solutions. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (`animation-delay`) creates more delight than scattered micro-interactions.

**Backgrounds**: Create atmosphere and depth rather than defaulting to solid colors. Layer CSS gradients, use geometric patterns, or add contextual effects that match the overall aesthetic. Keep backgrounds light — avoid solid dark backgrounds entirely, even as a variation. Depth and atmosphere should come from subtle gradients, texture, or layered light tones, not from darkness.

**Avoid**:
- Solid dark backgrounds, in any section or component
- Overused font families (Inter, Roboto, Arial, Space Grotesk, system fonts)
- Clichéd color schemes (particularly purple gradients on white backgrounds)
- Predictable layouts and component patterns
- Cookie-cutter design that lacks context-specific character
- New card components (bordered/tinted containers, rounded surfaces wrapping grouped content) outside the established work-card grid — see "Cards" under Portfolio Design Direction

Interpret creatively and make unexpected choices that feel genuinely designed for this specific portfolio context. Vary fonts, textures, and aesthetics within a light overall palette — think outside the box.

## Which design system applies

This portfolio is mid-migration between two design systems. Check which page you're touching before following either section below:

| Pages | System |
|---|---|
| `index.html` | **Moodboard v3** (see below) — migrated 2026-12-05 |
| `aboutme.html`, `work.html`, `swethafullportfolio.html`, `Projects/*.html` | **3a Warm Editorial-Minimalist, pastel** (see below) — not yet migrated |

Both systems share the same hard rules: never use pure white (#ffffff) or pure black (#000000); no dark mode; no neon, brutalism, dense data-heavy layouts, or stock corporate imagery. Do not mix fonts or colors across systems within one page, and do not carry a component (e.g. the work-card grid) from one system into a page that hasn't migrated without being asked.

## Portfolio — Design Direction (Moodboard v3)

Applies to `index.html` only, for now. Full written spec, including every component, elevation rule, and the collage dial: `repo-docs/DESIGN_new.md` — read it before making non-trivial changes to `index.html`. This section is a working summary, not the source of truth.

**North star:** "Serious work, playful wrapper." Ivory paper, cocoa ink, candy-pink pops, hand-cut collage details (stickers, tape, torn edges, tilted pills). Product screens themselves stay straight and uncovered — the playfulness lives around them, never on them.

### Typography
- **Londrina Solid** (display): nav wordmark, stats, stickers. Never below 28px (except sticker text); never paragraphs.
- **Londrina Sketch** (outline display): the giant footer name only.
- **Fraunces** italic 400/500: the homepage hero card only. Not for pull quotes, captions, or headings elsewhere.
- **Bricolage Grotesque** 400/500/700: headings and body text.
- **JetBrains Mono** 400/500: labels, metadata, captions. Never headlines.
- Banned: Playfair Display, Self Modern, Cormorant Garamond, Lora, DM Mono (those four belong to the retired 3a direction).

### Color palette

| Role | Token | Hex |
|---|---|---|
| Page ground | Ivory | `#FDFCEF` |
| Surfaces (nav, cards, inputs) | Blush | `#FCF0F4` |
| Hairlines | Linen | `#E7DECF` |
| Ink / outlines / shadows / footer / nav | Cocoa | `#30272A` |
| Secondary text | Cocoa Soft | `#5E5254` |
| Primary CTA | Bubblegum | `#FF90D5` |
| Display-only accent (big numbers, hero word) | Raspberry | `#ED4175` |
| Small accent text / link hover | Raspberry Ink | `#B8245A` |
| Focus ring / feature blocks | Periwinkle | `#7586FA` |
| Tape / highlight / stickers | Butter | `#FCEA87` |
| Hero card sheet only | Cream | `#FEFBEA` |

Ratio: ~60% Ivory/Blush, 25% Cocoa, 15% pops. Text on any pop color is Cocoa, never Ivory (the one exception: the Cocoa sticker uses Ivory text). Raspberry only at display size — below ~28px use Raspberry Ink instead.

### Depth & shapes
Depth comes from a 1px Cocoa outline + hard offset shadow (`2px 2px 0 cocoa`, `3px 3px 0` on hover) — never blur, never a soft/inner shadow, never a gradient. Radii: 10/14/20/28/pill. Collage pieces rotate ±2–10°; product screens are never tilted, taped, or covered by a sticker.

### Cards
Same **No-New-Cards Rule** as the 3a system below: the card pattern is scoped to the work-card grid. Approved exceptions for this system specifically: the homepage hero card, stat-callout panels, the Insight panel, and journey-map cells. Anything else needs explicit sign-off — see the Card Audit Workflow under the 3a section (same workflow, applies to both systems).

### Motion
Small and tactile: hover lift 160ms `cubic-bezier(0.2, 0.8, 0.2, 1)`; stickers pop in once with a slight overshoot (420ms). `prefers-reduced-motion` turns all of it off.

## Portfolio — Design Direction (3a: Warm Editorial-Minimalist, pastel)

Applies to `aboutme.html`, `work.html`, `swethafullportfolio.html`, and the case studies in `/Projects/` — not `index.html`, which has migrated to Moodboard v3 above. When building or extending any of these pages, follow this direction. It is warm, restrained, calm, and human — avoid dark-mode, neon, brutalism, dense data-heavy layouts, and stock corporate imagery. **Never use pure white (#ffffff) or pure black (#000000).**

### Layout & structure
- Generous whitespace throughout; nothing cramped.
- Centered, oversized hero with short, confident headline copy ("Hi, I'm ___").
- Asymmetric bento/collage grid for work: mix photography, video stills, and UI screenshots at varied sizes (e.g. one large 2×2 image, a wide accent card, two small icon tiles, a wide motion card) — never uniform equal cards.
- Each work card carries its own accent color/mood; the page shell stays neutral so the work provides the visual "loud" moments.
- Soft rounded corners (~20px) on all cards and buttons; no sharp edges.
- A warm "off the clock" personal section near the footer (casual portrait + a few human lines of story).
- Thin accent-colored marquee strip, then a soft footer with a "Say hello →" CTA.
- Small hand-drawn accents used sparingly for personality: a squiggle underline beneath the hero, a little rainbow, a flower. Keep SVGs to simple primitives (arcs, circles).

### Typography
- **Display — Self Modern**: hero signature name ONLY (fallback: Cormorant Garamond).
- **Editorial serif — Cormorant Garamond**: section headings, nav brand, tagline, card names.
- **Body — Lora**: body text and hero tagline.
- **Utility/data — DM Mono**: nav links, eyebrows, tags, CTAs, card labels.
- Do **NOT** load or reference Playfair Display.
- Headlines oversized and confident, but weight stays light-to-regular — never heavy/bold.

### Color palette (pastel)

| Role | Token | Hex |
|---|---|---|
| Page background | Paper | `#FCFBFA` |
| Surfaces / footer | Cotton Candy | `#F8D9FF` |
| Borders / dividers | — | `#ddd6ec` |
| Primary accent (nav CTA, squiggle, eyebrows, marquee, hover) | Ultraviolet | `#5642EA` |
| Card accent | Highlighter | `#EBF985` |
| Card accent | Nectar | `#FFCAA6` |
| Card accent | Ice Blue | `#D4F5F9` |
| Card accent | Lavender | `#CACAFF` |
| Dark accent / labels on tinted cards | Plum | `#630F49` |
| Primary text | Ink | `#141018` |
| Secondary text | Muted | `#575165` |

Accents are used sparingly against the neutral base — page chrome (nav, shell, footer) stays quiet; only the work cards introduce color to show range.

### Motion & tone
- Smooth scroll-triggered fades and gentle reveals; no snappy or glitchy transitions. Micro-interactions feel unhurried — motion supports calmness.
- Copy is conversational and warm ("Chat with me", "Think we vibe?", "Hi, I'm ___") — approachable over corporate polish.

### Cards
**The No-New-Cards Rule.** The card pattern (bordered/tinted container, rounded surface, internal padding wrapping grouped content) is scoped to the existing work-card grid only. Do not introduce card components anywhere else — new sections, page restructures, or your own layout suggestions — unless explicitly requested for that specific instance. Default to whitespace, hairline borders, or typographic hierarchy to group or separate content instead.

**Card Audit Workflow.** When asked to "scan" a page for cards, do not remove or modify anything unprompted. Instead:
1. Walk the page section by section and flag every card instance (anything matching the card pattern, including borderline cases that only partially match).
2. For each, note its location (section/heading it sits under), what it currently contains, and whether it's part of the established work-card grid (protected under The No-New-Cards Rule) or a case that crept in elsewhere.
3. Present the full list for review. Removal or reworking of any specific card only happens after explicit sign-off on that item — one blanket "yes" does not authorize touching all of them.