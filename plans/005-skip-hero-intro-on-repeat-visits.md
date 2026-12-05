# 005 — Skip the full hero entrance choreography on repeat visits

- **Status**: DONE (applied and verified 2026-11-20, Chromium via Playwright)
- **Commit**: 87dafd7
- **Severity**: HIGH
- **Category**: Purpose & frequency
- **Estimated scope**: 1 file (`index-restructured.html`) — one CSS block, one inline `<script>`

## Problem

The hero's primary content — the headline, the bio paragraph, and the closing
line — does not finish appearing until deep into the entrance choreography,
and that choreography replays **in full on every page load of `/`**, including
every time a visitor clicks the "Swetha Ramachandran" logo or any "Home" link
from another page back to the homepage. This is not a one-time first
impression; it is a repeat-every-navigation tax on the actual copy.

Current timing, from `index-restructured.html:51-69`:

```css
/* index-restructured.html:51-69 — current */
--duration-toss:900ms;
--delay-toss-back:0ms;       /* pink "Welcome to Swetha's Portfolio" card */
--delay-toss-front:1000ms;   /* cream photo+bio card — pauses until the pink card has fully landed (900ms), then a beat later */
--toss-drop:460px;

--duration-fade:400ms;
--duration-reveal:600ms;
--duration-scale:650ms;
--duration-sticker:500ms;
--delay-badge:1900ms;
--delay-headline:2000ms;
--delay-body:2120ms;
--delay-closing:2220ms;
--delay-visual:2240ms;
--delay-sticker-br:2320ms;
--delay-sticker-bl:2380ms;
```

`--delay-headline` (2000ms) + `--duration-reveal` (600ms) = the headline does
not finish revealing until **2.6s** into every load. The closing line
(`--delay-closing` 2220ms + 600ms reveal) finishes at **2.82s**. A visitor who
has already seen this once in the current browser tab session and clicks back
to the homepage sits through the entire ~2.9s sequence again before they can
read the headline.

AUDIT.md, "Purpose & frequency": *"Every animation must answer 'why does this
animate?'... Rare / first-time (onboarding, feedback, celebrations): can add
delight"* — this sequence is correctly scoped as a first-time delight moment,
but nothing currently distinguishes a first-time visit from a same-session
repeat visit, so the "rare" justification stops holding after the first view.

## Target

Add a tiny, synchronous, head-level script that stamps `<html>` with a
`hero-skip-intro` class when a `sessionStorage` flag shows the intro has
already played once in this browser tab session. A matching CSS block
collapses every hero entrance animation to effectively instant (1ms,
0ms delay) while leaving the ambient loops (sticker float, photo crossfade)
running exactly as they do today — so repeat visitors land on the fully
resolved hero immediately, with no flash and no multi-second wait, while
first-time visitors still get the full choreography untouched.

```html
<!-- target — index-restructured.html, inserted immediately before </head> (after the closing </style> at line 461) -->
<script>
(function(){
  'use strict';
  try {
    if (sessionStorage.getItem('heroIntroPlayed')) {
      document.documentElement.classList.add('hero-skip-intro');
    } else {
      sessionStorage.setItem('heroIntroPlayed', '1');
    }
  } catch (e) {
    /* sessionStorage unavailable (private mode, disabled storage) — fail open, intro plays every time */
  }
})();
</script>
```

```css
/* target — index-restructured.html, inserted immediately after the existing
   @media (prefers-reduced-motion:reduce){ ... } block that ends at line 332 */
html.hero-skip-intro .hero-back{
  animation:heroTossBack 1ms var(--ease-out) 0ms both;
}
html.hero-skip-intro .hero-card{
  animation:heroTossFront 1ms var(--ease-out) 0ms both;
}
html.hero-skip-intro .hero-photo-wrap{
  animation:heroScaleIn 1ms var(--ease-out) 0ms both;
}
html.hero-skip-intro .hero-text-title{
  animation:heroRevealUp 1ms var(--ease-out) 0ms both;
}
html.hero-skip-intro .hero-text-body{
  animation:heroRevealUp 1ms var(--ease-out) 0ms both;
}
html.hero-skip-intro .hero-text-close{
  animation:heroRevealUp 1ms var(--ease-out) 0ms both;
}
html.hero-skip-intro .hero-sticker-badge{
  animation:
    heroFadeIn 1ms var(--ease-out) 0ms both,
    heroFloat var(--float-duration) ease-in-out 0ms infinite alternate;
}
html.hero-skip-intro .hero-sticker-corner--br{
  animation:
    heroStickerPop 1ms var(--ease-out) 0ms both,
    heroStickerFloat var(--float-duration) ease-in-out 0ms infinite alternate;
}
html.hero-skip-intro .hero-sticker-corner--bl{
  animation:
    heroStickerPop 1ms var(--ease-out) 0ms both,
    heroStickerFloat var(--float-duration) ease-in-out 0ms infinite alternate;
}
```

Each rule re-states the element's *existing* `animation` shorthand (same
keyframe names, same `--ease-out` token, same `both`/`infinite alternate`
fill behaviour) with only the duration and delay numbers changed to `1ms`/
`0ms`. Nothing about *what* each element animates to changes — only *how
long it takes to get there* on a repeat visit. The float/crossfade halves of
the combined badge/corner-sticker animations keep their real
`var(--float-duration)` and start immediately (`0ms` delay) instead of
waiting for the entrance to finish first.

`.photo-frame` (the photo-stack crossfade carousel) needs no change — its
`animation-delay` is already `calc(var(--i) * -1 * var(--stagger-step))`, a
negative per-frame offset that starts the loop already in progress on every
load regardless of the hero intro; it is not gated by any of the
`--delay-*`/`--duration-*` tokens above.

## Repo conventions to follow

- Motion tokens for the hero live at `index-restructured.html:46-70`, inside
  the single `:root{}` block. This plan does not add new tokens — it adds a
  class-scoped override block, matching how the existing
  `@media (prefers-reduced-motion:reduce)` override at `index-restructured.html:322-332`
  already overrides the same nine selectors. Place the new block immediately
  after that one so the two "collapse the intro" mechanisms sit together.
- The existing inline `<script>` at `index-restructured.html:726` uses an
  IIFE with `'use strict'` and 2-space indentation
  (`(function(){ 'use strict'; ... })();`). Match that exact style for the
  new head script, including the try/catch — `sessionStorage` throws in some
  locked-down embeds/private-browsing configurations, and the catch must
  fail open (intro still plays) rather than break the page.
- Exemplar for "override a named set of animated selectors with a shared
  block": `index-restructured.html:322-332` (the reduced-motion block) — this
  plan's class-scoped block is structurally the same pattern, just triggered
  by a class instead of a media feature.

## Steps

1. Open `index-restructured.html`. Confirm the nine `--delay-*`/`--duration-*`
   driven selectors still match the "Problem" excerpt above
   (`.hero-back`, `.hero-card`, `.hero-photo-wrap`, `.hero-text-title`,
   `.hero-text-body`, `.hero-text-close`, `.hero-sticker-badge`,
   `.hero-sticker-corner--br`, `.hero-sticker-corner--bl`). If any differ, STOP
   and report — do not improvise new selectors.
2. Immediately after the `@media (prefers-reduced-motion:reduce){ ... }`
   block that closes at line 332, insert the nine `html.hero-skip-intro …`
   rules from the Target CSS section above, verbatim.
3. Find the `</style>` tag (currently line 461) and the `</head>` tag
   immediately after it (currently line 462). Insert the `<script>` block
   from the Target HTML section above between them, so the script is the
   last thing in `<head>`, after the stylesheet and before `<body>`.
4. Do not touch the existing script at the bottom of `<body>` (currently
   starting at line 726) — it is unrelated (mobile nav + scroll-reveal) and
   out of scope.

## Boundaries

- Do NOT change any `--delay-*`, `--duration-*`, or `--toss-drop` token value
  in `:root`. This plan adds an override layer; it does not retune the
  first-time experience.
- Do NOT add a build step, a bundler, or any external script/library —
  one inline `<script>`, vanilla JS, no dependencies.
- Do NOT use `localStorage` — this must reset on a new tab/browser session,
  not persist forever. `sessionStorage` is the deliberate choice.
- Do NOT gate the photo-stack crossfade (`.photo-frame`) — it already starts
  pre-advanced on every load and is out of scope.
- Do NOT touch the `@media (prefers-reduced-motion:reduce)` block itself —
  add the new block adjacent to it, don't merge the two.
- If the file does not have `sessionStorage` support reasoning already
  documented elsewhere (e.g. a CSP that blocks it), stop and report rather
  than guessing at a workaround.

## Verification

- **Mechanical**:
  `grep -c "hero-skip-intro" index-restructured.html` — expect `10` (1 in the
  `<script>` plus 9 CSS selector rules).
  `grep -c "heroIntroPlayed" index-restructured.html` — expect `2` (the `getItem`
  and the `setItem` calls).
- **Feel check — first visit**: open the page in a fresh incognito/private
  window (guarantees empty `sessionStorage`). Confirm the full ~2.9s
  choreography plays exactly as before this change: pink card tosses in,
  pauses, cream card tosses in on top, then badge → headline → body →
  closing → photo → corner stickers reveal in sequence.
- **Feel check — repeat visit, same tab**: without closing the tab, reload
  the page (or navigate to `work.html` and click back to the logo/Home link).
  Confirm the hero appears **fully resolved immediately** — no multi-second
  wait, no visible flash of the intro playing and snapping, headline
  readable on first paint.
- **Feel check — ambient motion survives the skip**: on that same repeat
  load, confirm the "open to work" badge and both corner stickers are still
  gently floating (not frozen), and the photo well is still crossfading
  between candid photos.
- **Feel check — new session**: open a brand-new browser tab (not
  incognito) to the same page — if this is a genuinely new tab in a browser
  that scopes `sessionStorage` per-tab, the intro should play again. Closing
  and reopening the *same* tab (or the whole browser) and revisiting should
  also replay it, since `sessionStorage` clears when the session ends.
- **DevTools check**: Application panel → Session Storage → confirm a
  `heroIntroPlayed` key appears after the first load, and `<html>` gains
  `class="hero-skip-intro"` (Elements panel) on the second load in the same
  tab.
- **Reduced motion still works**: with `prefers-reduced-motion: reduce`
  forced (Rendering panel), load the page fresh (new incognito window) —
  confirm the hero still resolves instantly with no movement, same as
  before this plan (this plan must not change reduced-motion behaviour).
- **Done when**: a fresh session sees the full entrance exactly as it
  behaved before this plan; any same-session repeat view of `/` shows the
  hero fully resolved on first paint with ambient float/crossfade still
  running; no console errors from the new script.
