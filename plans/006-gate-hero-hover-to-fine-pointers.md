# 006 — Gate the hero's hover rules behind a fine-pointer media query

- **Status**: DONE (applied and verified 2026-11-20, Chromium via Playwright, incl. touch emulation)
- **Commit**: 87dafd7
- **Severity**: MEDIUM
- **Category**: Accessibility
- **Estimated scope**: 1 file (`index-restructured.html`), two selectors

## Problem

Neither of the hero's two `:hover` rules is gated to devices with a real
pointer. On a touch device, a tap can trigger `:hover` (and, because neither
rule is tied to a press-and-release gesture, it can stick until the user taps
elsewhere):

```css
/* index-restructured.html:221 — current */
.photo-stack:hover .photo-frame{animation-play-state:paused}
```

```css
/* index-restructured.html:250-252 — current */
/* hero card — subtle depth-only hover, no lift (card isn't a link; avoid implying false affordance) */
.hero-card{transition:box-shadow .2s var(--ease-out)}
.hero-card:hover{box-shadow:var(--shadow-hover)}
```

A tap on the hero photo well can pause the ambient photo crossfade
indefinitely on a touch device, with no visible affordance explaining why it
stopped. A tap on the hero card can leave the box-shadow "bumped" after the
finger lifts. Neither is destructive, but both are unintended, unexplained
state left behind by a gesture that was never a hover.

This exact class of bug was already found and fixed once in this repo, on
the live `index.html`/`work.html` card grid — see
`plans/003-gate-hover-to-fine-pointers.md`. AUDIT.md, "Accessibility":
*"Touch devices trigger hover on tap, causing false positives. Gate hover
animations behind this media query."*

```css
@media (hover: hover) and (pointer: fine) {
  .element:hover { transform: scale(1.05); }
}
```

## Target

Move both bare `:hover` rules into one shared
`@media (hover: hover) and (pointer: fine)` block. Neither rule has a
`:focus-visible` counterpart today (`.photo-stack` and `.hero-card` are plain
`<div>`s, not focusable), so there is nothing to split off and keep
ungated — unlike plan 003's card grid, this is a pure move, not a split.

```css
/* target — index-restructured.html:221, replaced */
@media (hover: hover) and (pointer: fine){
  .photo-stack:hover .photo-frame{animation-play-state:paused}
}
```

```css
/* target — index-restructured.html:250-252, replaced */
/* hero card — subtle depth-only hover, no lift (card isn't a link; avoid implying false affordance) */
.hero-card{transition:box-shadow .2s var(--ease-out)}
@media (hover: hover) and (pointer: fine){
  .hero-card:hover{box-shadow:var(--shadow-hover)}
}
```

The `transition:box-shadow .2s var(--ease-out)` declaration on `.hero-card`
itself stays exactly where it is and ungated — a `transition` property with
nothing triggering it is inert on its own; only the `:hover` rule that
*changes* `box-shadow` needs gating.

## Repo conventions to follow

- Exemplar: `plans/003-gate-hover-to-fine-pointers.md`, already executed
  (status DONE) against `index.html`/`work.html` in this same repo. Follow
  its exact query spacing — `@media (hover: hover) and (pointer: fine)`
  with spaces after `@media` and after each colon — copied verbatim from
  AUDIT.md.
- `index-restructured.html` already places feature queries adjacent to the
  rules they modify rather than in a separate section (see the
  `@media (prefers-reduced-motion:reduce)` blocks at lines 81-82, 231-234,
  and 322-332, and the `@media (max-width:640px)` block at line 334) — put
  each new `@media (hover: hover)` block immediately where the bare
  `:hover` rule used to be, not collected elsewhere.

## Steps

1. Open `index-restructured.html`. Confirm line 221 still reads
   `.photo-stack:hover .photo-frame{animation-play-state:paused}` and lines
   250-252 still match the excerpt above. If either differs, STOP and
   report.
2. Replace line 221 with the three-line `@media (hover: hover) and (pointer: fine){ … }`
   block from the Target section (first code block).
3. Replace the `.hero-card:hover{box-shadow:var(--shadow-hover)}` line
   (currently line 252) with the gated version from the Target section
   (second code block), leaving the `/* hero card — subtle depth-only... */`
   comment and the `.hero-card{transition:...}` rule immediately above it
   untouched.

## Boundaries

- Do NOT touch the `transition:box-shadow .2s var(--ease-out)` declaration —
  it is not a `:hover` rule and does not need gating.
- Do NOT change the shadow value, the transition duration, or the easing
  token on either rule — this plan moves selectors into a media query, it
  does not retune the hover feedback.
- Do NOT touch `.sticker-animate`, `.hard:hover`, `.hard:active`, `.card:hover`,
  `.skills-more:hover`, `.career-more:hover`, `.bio-more:hover`, or any other
  `:hover` rule elsewhere in `index-restructured.html` — this plan is scoped
  to the hero section only (`.photo-stack` and `.hero-card`). A broader
  hover-gating pass across the whole file is a separate piece of work.
- Do NOT touch `index.html`, `work.html`, or any file under `Projects/` —
  `index-restructured.html` is a draft, not the live site.
- If either cited selector does not match the excerpt above (drift since
  this plan's commit stamp), STOP and report instead of improvising.

## Verification

- **Mechanical**:
  `grep -c "hover: hover" index-restructured.html` — expect `2`.
  `grep -n "photo-stack:hover\|hero-card:hover" index-restructured.html` —
  both matches should now be indented inside a media-query block (check by
  eye: the line above each should be `@media (hover: hover) and (pointer: fine){`).
- **Feel check — desktop** (mouse): hover the hero photo well — the crossfade
  should still pause exactly as before. Move the mouse onto the hero card —
  the box-shadow should still deepen from `var(--shadow-rest)` to
  `var(--shadow-hover)` exactly as before. Neither behaviour should feel any
  different to a mouse user.
- **Feel check — touch** (the point of this plan): DevTools → Device
  Toolbar → any phone preset → reload → tap the hero photo well, then tap
  elsewhere. The photo crossfade must **not** pause from the tap. Tap the
  hero card, then tap elsewhere — the box-shadow must **not** visibly bump.
  Better: repeat on a real phone if available.
- **Done when**: `@media (hover: hover) and (pointer: fine)` appears exactly
  twice in `index-restructured.html`, both hero `:hover` rules live inside
  one, mouse-hover behaviour is unchanged, and tapping either element on a
  touch-emulated or real touch device produces no hover-triggered state
  change.
