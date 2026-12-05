# 007 — Give the "open to work" badge the same physicality as its sibling stickers

- **Status**: DONE (applied and verified 2026-11-20, Chromium via Playwright)
- **Commit**: 87dafd7
- **Severity**: MEDIUM
- **Category**: Physicality & origin / Cohesion
- **Estimated scope**: 1 file (`index-restructured.html`), one selector (two if plan 005 has already landed)

## Problem

Every other element in the hero's entrance sequence arrives with physical
motion — the two cards toss in with position and rotation, the photo well
scales up from `0.96`, the two corner stickers pop in with a scale+rotate
("`heroStickerPop`"). The "open to work" circular badge is the one exception:
it only fades.

```css
/* index-restructured.html:254-259 — current */
.hero-sticker-badge{
  position:absolute;top:-40px;right:6%;z-index:3;
  width:clamp(84px,9vw,100px);height:clamp(84px,9vw,100px);
  animation:
    heroFadeIn var(--duration-fade) var(--ease-out) var(--delay-badge) both,
    heroFloat var(--float-duration) ease-in-out calc(var(--delay-badge) + var(--duration-fade)) infinite alternate;
}
```

```css
/* index-restructured.html:297-300 — current, the keyframe in use */
@keyframes heroFadeIn{
  0%{opacity:0}
  100%{opacity:1}
}
```

Compare to the corner stickers it sits alongside in the same composition:

```css
/* index-restructured.html:268-272 — for reference, NOT part of this plan's scope */
.hero-sticker-corner--br{
  right:6%;bottom:6%;--rest-rotate:4deg;
  animation:
    heroStickerPop var(--duration-sticker) var(--ease-out) var(--delay-sticker-br) both,
    heroStickerFloat var(--float-duration) ease-in-out calc(var(--delay-sticker-br) + var(--duration-sticker)) infinite alternate;
}
```

```css
/* index-restructured.html:313-315 — for reference, this is the keyframe the badge should switch to */
@keyframes heroStickerPop{
  0%{opacity:0;transform:scale(.7) rotate(var(--rest-rotate,0deg))}
  100%{opacity:1;transform:scale(1) rotate(var(--rest-rotate,0deg))}
}
```

AUDIT.md, "Physicality & origin": *"pure-fade entrances with no initial
transform"* is explicitly called out as something to hunt for. The badge is
the weakest-feeling element in an otherwise tactile, "postcards tossed on a
table" sequence — and it's arguably the one most deserving of personality,
since it's a real status signal (availability), not filler decoration.

## Target

Swap the badge's entrance keyframe from `heroFadeIn` to `heroStickerPop`,
keeping its existing `--duration-fade` timing token (the badge keeps its own
faster 400ms pop rather than adopting the corner stickers' 500ms — this is a
deliberate per-element timing difference already supported by the token
architecture, not an oversight to fix). The badge has no tilt of its own
(it's a circle, not a tilted rectangle), so it needs no `--rest-rotate`
declaration — `heroStickerPop`'s `rotate(var(--rest-rotate,0deg))` already
falls back to `0deg` when the property is unset, which is exactly the badge's
correct resting rotation.

```css
/* target — index-restructured.html:254-260 */
.hero-sticker-badge{
  position:absolute;top:-40px;right:6%;z-index:3;
  width:clamp(84px,9vw,100px);height:clamp(84px,9vw,100px);
  animation:
    heroStickerPop var(--duration-fade) var(--ease-out) var(--delay-badge) both,
    heroFloat var(--float-duration) ease-in-out calc(var(--delay-badge) + var(--duration-fade)) infinite alternate;
}
```

Only the first animation's name changes (`heroFadeIn` → `heroStickerPop`).
The float half (`heroFloat`, plain vertical float, no rotation) stays exactly
as it is — the badge floats straight up and down on a line, unlike the two
corner stickers which float while holding their tilt via `heroStickerFloat`.
That distinction is correct and should not change: the badge is round and
sits upright; giving it a tilt would look like an error, not personality.

## Repo conventions to follow

- `--rest-rotate` is already the repo's established pattern for "bake a
  resting tilt into a keyframe endpoint so an `animation` shorthand doesn't
  clobber a static `transform`" — see `.hero-sticker-corner--br`/`--bl`
  (`index-restructured.html:269,275`). This plan deliberately does *not* add
  `--rest-rotate` to the badge, since an untilted element correctly needs
  none — don't add one preemptively.
- `heroStickerPop` is already shared by both corner stickers
  (`index-restructured.html:313-315`) — this plan reuses it a third time
  rather than writing a new keyframe, matching the repo's existing "shared
  keyframe, per-element duration/delay/rest-rotate" convention.

## Steps

1. Open `index-restructured.html`. Confirm lines 254-259 still match the
   "Problem" excerpt above. If they differ, STOP and report.
2. In the `.hero-sticker-badge` rule's `animation` declaration, change the
   first animation's name from `heroFadeIn` to `heroStickerPop`. Leave both
   animations' duration, easing, delay, and fill-mode/iteration values
   exactly as they are. The rule should read exactly as shown in the Target
   section.
3. **Conditional** — if `plans/005-skip-hero-intro-on-repeat-visits.md` has
   already been executed against this file, it will have added a
   `html.hero-skip-intro .hero-sticker-badge{...}` rule later in the
   stylesheet whose first animation is also named `heroFadeIn`. Find that
   rule and change its first animation's name to `heroStickerPop` too, so
   the repeat-visit fast path still resolves to the same keyframe as the
   normal path (only the duration/delay differ between the two rules, by
   design). If plan 005 has not been executed yet, skip this step — there
   is nothing to update.
4. Leave `@keyframes heroFadeIn` (`index-restructured.html:297-300`) in
   place even though the badge no longer uses it — do not delete it or hunt
   for other callers as part of this plan; that is a separate dead-code
   check out of this plan's scope (see Boundaries).

## Boundaries

- Do NOT change `--duration-fade`'s value (keep `400ms`) — the badge keeps
  its own faster timing relative to the corner stickers' `--duration-sticker`
  (500ms). This plan changes *what* the badge animates through, not *how
  long* it takes.
- Do NOT add a `--rest-rotate` custom property to `.hero-sticker-badge` —
  the badge's correct resting rotation is `0deg`, which the keyframe already
  provides via its fallback.
- Do NOT touch `.hero-sticker-corner--br`, `.hero-sticker-corner--bl`, or
  either `heroStickerFloat`/`heroFloat` keyframe definition.
- Do NOT delete `@keyframes heroFadeIn` even if it becomes unused by this
  change — leave dead-keyframe cleanup, if any, to a separate pass.
- Do NOT touch the `@media (prefers-reduced-motion:reduce)` block
  (`index-restructured.html:322-332`) — `.hero-sticker-badge` is already
  listed there and its `transform:none!important` resting override is
  already correct for a `scale(1) rotate(0deg)` identity transform; nothing
  about this plan requires changing it.
- If step 3's conditional file state doesn't match what's described (e.g.
  plan 005 landed but the badge rule inside `html.hero-skip-intro` looks
  different from what's predicted here), STOP and report rather than
  guessing.

## Verification

- **Mechanical**: `grep -n "hero-sticker-badge" index-restructured.html` —
  confirm the main rule's animation now reads `heroStickerPop` (not
  `heroFadeIn`) as its first animation-name.
- **Feel check**: reload the page (fresh session — see plan 005's
  verification for how to guarantee one if that plan has landed) and watch
  the badge's entrance around the `--delay-badge` mark. Confirm:
  - The badge now visibly scales up from smaller-than-resting and settles,
    the same pop motion as the two corner flower stickers, instead of just
    fading in place.
  - The badge does **not** rotate during its pop-in (it should scale only,
    staying upright at all times) — if you see any tilt, `--rest-rotate` was
    added in error; remove it.
  - After landing, the badge still floats gently up and down exactly as
    before (the float half of its animation is unchanged).
  - In DevTools Animations panel, set playback to 10% and scrub through the
    badge's entrance — confirm it reads as a confident "pop," not a jump cut
    or a double-animation glitch.
- **Done when**: the badge's entrance visibly matches the corner stickers'
  pop-in physicality (scale 0.7→1, no rotation), its post-landing float is
  unchanged, and (if plan 005 has landed) the repeat-visit fast path shows
  the same corrected keyframe.
