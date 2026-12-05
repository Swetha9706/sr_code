# Changelog

A running log of meaningful updates to the portfolio. Newest entries on top.

---

## 2026-12-05 — Krētha v2 draft polish pass; floating-image rotation/shadow retired site-wide

**File (draft):** `Projects/kretha_v2.html` · **Files (live):** `DESIGN.md`, `Projects/kretha.html`, `Projects/futurescope_Remix.html`, `Projects/sip-scones.html`

- **`kretha_v2.html` (still a draft, not committed/pushed):**
  - Removed every within-section hairline (20 CSS rules' `border-top`/`border-bottom`, plus one vertical triptych divider), keeping only the `.divider` lines that separate the page's major sections.
  - Bolded the "What is Krētha?" process strip (Discover → Map → Decide → Design → Build with developers): dots grew from 24px plain-numeral circles to 2.6rem circles carrying the page's oversized italic Cormorant numeral motif, labels moved to the top of the system's documented size range, arrows switched to Ultraviolet. Fixed an off-center-numeral bug this introduced (Cormorant's oldstyle figures; added `lining-nums tabular-nums`).
  - The discovery-effort line ("Over 20 workflows and more than 4 roles mapped during discovery") went through three iterations on request — highlighted with the page's existing pen-stroke device, given a count-up-on-reveal animation, then promoted to a full two-up stat block (`.ev-facts`/`.ev-fact`, matching the page's `$200B`/`3-actors` stats) once the highlighted sentence read too small — then had its Highlighter pen-stroke removed again to match the plain stat above it.
- **`DESIGN.md`:** removed the documented floating-image rotation/shadow treatment (the ±2–3° tilt, the `box-shadow: 0 12px 36px rgba(30,18,10,.14)` "Floating image lift" token, the Flat-Paper Rule) at Swetha's request — nothing else in the system touched.
- **Site-wide follow-through:** that treatment turned out to be a real, live convention, not just this draft — the identical shadow (and mostly the rotation) was still in `kretha.html`, `futurescope_Remix.html`, and `sip-scones.html`. Per Swetha's call, stripped it from all four files rather than leaving the docs and the live site out of sync.
- **`sip-scones.html`:** fixed the two pre-existing cramped-padding findings the audit above surfaced — added padding to the `<video>`'s no-video-support fallback text (normal playback unaffected), and confirmed the `.ledger-col` finding as a detector false positive (its 52px `padding-left` was already well above the floor; the detector doesn't resolve the adjacent-sibling-combinator selector carrying it).

---

## 2026-11-23 — FutureScope case study: promoted v2 to live

**File:** `Projects/futurescope_Remix.html` · **Draft retired:** `Projects/futurescope_Remix_v2.html`

- Promoted `futurescope_Remix_v2.html` wholesale into the live `futurescope_Remix.html`. Pre-checked all 8 `<img>` refs against `Futurescope_Assets/` (all resolving) and scanned for banned fonts (Cormorant Garamond / Lora / DM Mono found, but confirmed as the live sitewide DESIGN.md fonts rather than drift — proceeded).
- v2 is a pure superset of v1: every existing line, image, and piece of copy is untouched; the diff is two net-new sections inserted before the footer.
- **New: "The Gap FutureScope Fills"** — before/after comparison. Before: scattered illustrated mockups (NEST pension letter, GOV.UK state-pension page, a messy retirement spreadsheet) showing the fragmented tools people currently juggle. After: a clean 3-step hairline flow for the product itself (Lifestyle Quiz → Expert Consultation → Weekly Oracle) plus 4 checkmark summary bullets.
- **New: "Impact"** — three stat blocks (4/4 participants said they'd use FutureScope; £950k, the retirement figure that surprised 3 of 4 participants; a P2 participant pull-quote), followed by an "If this were real" two-column next-steps section (Validate before building: Fake Door test, Wizard of Oz prototype, usability testing — vs. Build when validated: open banking integration, employer pension portal).

**Rollback:** previous live content is recoverable at commit `6a817e1~1`.

---

## 2026-11-22 — Moodboard v3 homepage draft: Selected Work + Expertise panel from Figma, scroll-reveal, footer rebuild, page loader

**File:** `index-restructured.html` (draft; not committed/pushed) · **New:** `figma-work-assets/`, `footer-figma-assets/`

_Nothing in this entry is live. `index-restructured.html` and everything it depends on remain uncommitted/untracked, per this repo's draft-protection convention, pending Swetha's sign-off._

**Selected Work, exactly from Figma**
- Rebuilt from node 791:1107: new real cover images downloaded into `figma-work-assets/` (replacing the old stock covers and the numbered sticker discs, which weren't in the design), matched type scale/pills/arrow treatment exactly.
- Corrected a row-width ratio mistake caught by re-deriving the real card widths from the Figma node data (545px:498px, not the 2:1 split first assumed).
- Re-pulled the lead Krētha card (node 791:1113) on request and found the Figma file had since gained a periwinkle arrow CTA it didn't have on the first pass — synced it.

**Scroll-linked text reveal on the About statement**
- Built per `Projects/prompts/prompt-scroll-text-reveal.md`: word/character-span split preserving line wraps, `IntersectionObserver`-gated `requestAnimationFrame` easing, a reusable `data-scroll-reveal` hook, `prefers-reduced-motion` and no-JS fallbacks, a visually-hidden original-text node for screen readers.
- Retuned twice against feedback: first because the fill was finishing ~480px of scroll after the next section was already visible (widened the section's bottom gap, relaxed the progress-end threshold, slowed the easing ~30%); then to visually center the statement within its now-taller section.

**About copy, rewritten twice**
- Rewrote the one-line statement into a short multi-sentence bio, inspired by a reference bio's curiosity-driven voice and passed through `/plainer-voice` (cut a redundant closing restatement of the same idea).
- Trimmed it further on direct feedback that it was too long for the section's display-sized type.

**Contact section replaced with an Expertise panel**
- Pulled Figma node 843:153 — a "What I'm good at" tabbed expertise panel (Product / Systems / The Last Mile). The static capture only exposed the currently-selected tab's copy, so a read-only Figma inspection found the underlying 3-variant component and pulled all three descriptions.
- Built as a real working tab switcher (click swaps the underline + description, not a static recreation), reusing the existing Blush/Londrina/Bricolage tokens exactly.
- Left the nav/footer "Contact" label as-is and flagged the mismatch (the section no longer carries email/location info — that still lives in the footer).

**Footer: torn edge removed, then rebuilt pixel-exact, then made responsive**
- Removed the jagged torn-paper SVG edge on request.
- Rebuilt the whole footer exactly from Figma node 791:1229, including its literal 1864×819 frame size. The "Thanks for scrolling!" text turned out to be a `TEXT_PATH` node the design-to-code tool doesn't support — read its font/color directly and rebuilt it as a genuine curved SVG `<textPath>` (previously static centered text).
- Made the exact-size canvas responsive via a uniform `transform:scale()` driven by the wrap's measured width, after the literal fixed size clipped the email sticker, the round sticker, and the wordmark's tail at common laptop widths.

**Page loader**
- Built per `Projects/prompts/prompt-page-loader.md`, after first stopping per that prompt's own instructions: root `DESIGN.md` still documents the old 3a system, not the Moodboard v3 this prompt assumes. Proceeded treating `repo-docs/DESIGN_new.md` as authoritative, per Swetha's call.
- Rebuilt the Jitter-exported loader as inline SVG (flower, 24-tooth sunburst, two 4-point stars) with a real SMIL `<animate attributeName="d">` path-morph for the Bubblegum star's inner-radius slim, Safari-safe per the build note.
- Unified the loader's once-per-session flag with the *existing* `heroIntroPlayed` session flag and `hero-skip-intro` mechanism already in the file, instead of adding a second one. The post-loader hero entrance reuses the hero's *existing* postcard-toss animation (paused at frame 0 behind the loader, released on cue) rather than a new one.
- Exit sequence waits for load + fonts-ready, then the next loop boundary (`animationiteration`), guaranteeing one full 3.52s loop and an exit on the empty-panel frame; 400ms lift, 200ms beat, 8s failsafe, bfcache safety net.
- Ran an `/emil-design-eng` motion audit afterward; applied its fix by strengthening the loop's weak built-in `ease-out`/`ease-in-out` keywords to real `cubic-bezier` curves — in the process, caught that a CSS custom property silently fails to resolve inside a per-keyframe `animation-timing-function` in Chrome (falls back to the base easing with no error), by inspecting `getAnimations()` directly rather than trusting the visual result.
- Added a "Page loader" section to `repo-docs/DESIGN_new.md` documenting its 3 intentional system exceptions.

**Verification**
- Headless Chrome (routed through the installed Google Chrome via `channel:'chrome'`, since the Playwright-downloaded Chromium fails to launch in this environment) at 390–2000px throughout: zero horizontal overflow, loader freeze-frames checked against the reference sheet, full exit→hero-entrance run verified, repeat-session skip and reduced-motion both confirmed, no real console errors.
- **Known, disclosed deviations:** the loader's flood/"hole" geometry is a uniform-scale approximation rather than the exact described shape; not tested in real Safari (none available in this environment); bfcache handling is code-reviewed, not verified via an actual cache-restore navigation.

---

## 2026-11-20 — Moodboard v3 homepage draft: hero rebuilt from Figma, full motion pass, 3 animation fixes shipped

**File:** `index-restructured.html` (draft; not committed/pushed) · **New:** `hero-figma-assets/`, `fonts/LondrinaSolid-Regular.otf`, `plans/005-007*.md`

_Nothing in this entry is live. `index-restructured.html` and everything it depends on remain uncommitted/untracked, per this repo's draft-protection convention, pending Swetha's sign-off._

**Homepage rebuild to spec**
- Rebuilt the draft homepage per `Projects/prompts/homepage-build-prompt.md` and `repo-docs/DESIGN_new.md`/`PRODUCT_new.md` — 7 sections only (nav, hero card, about statement, marquee, 3-card work grid, contact, footer), dropping extra sections a prior session had folded in.
- Self-hosted Londrina Solid; reused existing project-card imagery and the resume PDF; bracketed placeholders for any unconfirmed figures.

**Hero rebuilt from the real Figma source**
- Pulled Figma nodes 818:5381 (hero card) and 818:5416 (photo well) via the Figma MCP and matched them exactly: downloaded the real portrait photo plus 9 candid crossfade photos and the flower/ring sticker SVGs into `hero-figma-assets/`; corrected the hero card structure to a cream-mat-over-raspberry-panel (not a flat rectangle) and fixed a rotation-sign error found by deriving the angle from the source's CSS transform matrix.
- Recreated the "Welcome to Swetha's Portfolio" pink postcard exactly, including its soft double drop-shadow (a deliberate, disclosed exception to the site's hard-shadow convention for this one recreated element).

**Hero motion — "postcards tossed onto a table"**
- Built a full pure-CSS entrance choreography: the pink card and the photo card drop in from directly above with a rotational overshoot-and-settle (pink lands first, photo card follows on top), then a staggered content reveal (badge → headline → body → closing line → photo well → two corner stickers), each sticker handing off into a gentle ambient float once landed, plus a 10-frame photo-crossfade carousel inside the hero card.
- Iterated the choreography twice against explicit feedback — corrected from a diagonal slide to a true top-drop toss, then widened the pause between the two cards landing.

**`/improve-animations` audit + 3 fixes shipped**
- Audited the hero against the 8-category motion rulebook; wrote and executed 3 plans (`plans/005-007`):
  - **005** — the hero no longer replays its full ~2.9s entrance on every repeat visit to `/` within the same browser session (a `sessionStorage` flag skips straight to the resolved state; ambient motion keeps running).
  - **006** — the hero's two hover effects (photo-crossfade pause, card shadow) are now gated behind `@media (hover: hover) and (pointer: fine)`, so a tap on a touch device no longer triggers either.
  - **007** — the "open to work" badge now pops in with scale/rotation like its sibling stickers, instead of a flat opacity fade.
- All three verified in headless Chromium (Playwright), including touch-device emulation, and approved against the `review-animations` craft bar.

---

## 2026-08-20 — Sip & Scones §01–§02 rewrite: "The Concept", User Needs video split, mp4 video

**File:** `Projects/sip-scones.html` · **New asset:** `Projects/Sip-Scones Assets/lauren-hemmert-jensen-dupe.mp4`

**Sections 01–02 (completing `prompts/sip-scones-sections-1-2-rewrite-prompt.md` against the live file)**
- The prompt originally targeted the since-deleted `sip-scones-v2.html` draft and had only partly landed in the Session-10 merge (only the 93% stat-callout). Applied the missing pieces to the **live** file.
- **§02 → "The Concept"**: replaced the three Design Principles (`.coda`) with the verbatim concept copy, a new `.feature-list` (tiers / drink pairings / own-pace review / stacked-teacup loyalty) and the Bankar & Suresh (2015) closing paragraph; removed the now-dead `.coda` CSS.
- **Band → "biggest concern" pull-quote**: repurposed the guiding-principle `.band` to the verbatim quote, attributed "Team reflection."

**Section 01 — "User Needs" two-column layout**
- Rebuilt Background into a two-column split: portrait **video left**, copy right, matching a supplied reference screenshot.
- Applied the prompt's verbatim §01 copy: headline "What the *atmosphere* taught us about the design" + the Lin & Chen (2022) research paragraphs.
- Removed the nectar 93% `.stat-callout` box (and its CSS); re-integrated the design challenge as an **editorial closer** — hairline top rule + DM Mono "The design challenge" eyebrow + the question in Cormorant italic with "the ritual, aesthetic, or mood" emphasized in Ultraviolet.

**Video**
- Transcoded `lauren-hemmert-jensen-dupe.mov` → **`.mp4`** with macOS `avconvert` (H.264, 1080×1920 portrait, 7.4s, 9.3 MB). `.mov` (QuickTime) doesn't decode in Chrome; mp4 does.
- Rewired `<video>` to `<source>` mp4-primary + `.mov` fallback. Verified in Chrome (localhost): mp4 autoplays, loops, muted, `readyState` 4.

**Housekeeping:** snapped two impeccable-hook-flagged font sizes back onto the DESIGN.md ramp.

_Note: all of the above remains **uncommitted** in the working tree. The latest commit is still `430a2c9` "docs: log Session 10 push + close session 11" (2026-08-18); `main` is level with `origin/main`. Not pushed / not deployed — pending review. The new `.mp4` also needs a cPanel upload to `public_html/Projects/Sip-Scones Assets/` when published._

---

## 2026-08-06 — Design system captured; About page promoted & reworked; Krētha case study restructured (draft)

**Files:** `PRODUCT.md`, `DESIGN.md`, `.impeccable/`, `aboutme.html`, `Projects/kretha-restructured.html`, `Swetha-Ramachandran-Resume.pdf`

**Design system captured (impeccable plugin)**
- Added `PRODUCT.md` (product truth: recruiter-first audience, positioning, real bio, brand commitments).
- Added `DESIGN.md` documenting the Warm Editorial-Minimalist pastel system — "The Soft Playground" north star, Cormorant Garamond / Lora / DM Mono / Self Modern, Paper #FCFBFA + Ultraviolet #5642EA + pastel palette, named rules, and an enumerated `typography.scale`.
- Added `.impeccable/design.json` sidecar (tonal ramps, shadows, motion, component snippets).

**About page (`aboutme.html`)**
- Promoted the on-brand v2 draft into the live file (real bio: iMedhas/Krētha, Goldsmiths, Rage, Remidio, Stirred, Srishti); retired the old Hanken Grotesk/Fraunces design; removed `aboutme-v2.html`.
- Merged the duplicate Contact section and Footer into one Cotton Candy footer (contact CTA + button row, then sign-off + copyright, with a subtle "SR" watermark).
- Converted the auto-scrolling skills marquee into a static wrapping disciplines strip (all labels visible); kept the footer marquee but added pause-on-hover/focus.
- Removed the Dribbble button and the email · instagram · read.cv line.
- Wired the "Resume ↓" button to the new `Swetha-Ramachandran-Resume.pdf` (download) and LinkedIn to `linkedin.com/in/swetharux`.
- Split the single Experience section into **Work Experience** and **Education**.

**Krētha case study (`Projects/kretha-restructured.html` — new draft)**
- Standalone restructure of the case study onto the portfolio design system (replaced the original Playfair/DM Sans/dark/orange with Cormorant/Lora/DM Mono, Paper+Ultraviolet+pastel).
- Skimmable, question-headed format with quick-facts bar, named research methods, a research→decision mapping table, hypothesis band, three solution flows, and reflection.
- Real content only; missing assets/figures flagged inline with `[NEEDS REAL NUMBER]` / `[NEEDS REAL SCREENSHOT]`. Live `Projects/kretha.html` left untouched.

**Tooling**
- Added a shared detector ignore for the documented Elevation shadow `rgba(30,18,10,.14)` in `.impeccable/config.json`; refreshed the `.impeccable/design.json` sidecar.

_Note: all of the above remains uncommitted in the working tree (not pushed / not deployed) pending review._

---

## 2026-08-02 — Full homepage redesign: nav, hero, projects, footer, off-the-clock section

**File:** `index.html`

**Design direction locked in:** Warm Editorial-Minimalist, pastel palette — Paper #FCFBFA, Ultraviolet #5642EA, Cotton Candy #F8D9FF, Ink #141018, Muted #6a6273. Added full spec to `CLAUDE.md`. No pure white or black anywhere.

**Nav**
- Rebuilt top nav: solid Paper background, 26px 44px padding, 1px border.
- Brand wordmark in Cormorant Garamond 24px weight-500; links in DM Mono 13px muted (work, about, journal); ultraviolet pill CTA reading "Chat with me".

**Hero**
- Replaced two-column photo layout with a centered, single-column editorial hero.
- Eyebrow in DM Mono 13px uppercase ultraviolet; name in Self Modern Text 104px weight-400 (switched CDN from Self Modern to Self Modern Text for an upright, non-calligraphic cut); ultraviolet wavy SVG squiggle; tagline in Lora 21px 1.65 line-height muted.

**Projects**
- Project cards (Krētha, FutureScope, Sip & Scones) placed in a single centred column.
- Flanked by two decorative cotton-candy tiles: hand-drawn SVG rainbow (three concentric arcs: #ddd6ec, Nectar, Ultraviolet) top-left; four-petal Nectar flower with Ultraviolet centre bottom-right. Tiles hidden on mobile.

**Off the clock**
- Added a personal section between projects and the footer: 280px portrait placeholder + story block (eyebrow, Cormorant heading, Lora body), centred at max-width 860px.

**Footer**
- Two-part footer: full-width Ultraviolet marquee strip ("THINK WE VIBE? ✦ LET'S MAKE SOMETHING WARM") above a Cotton Candy footer.
- Footer: "Say hello →" in Cormorant Garamond 34px left-aligned; email · instagram · read.cv contact line; "© 2026 — made with paper & ink" bottom-right.

---

## 2026-07-02 — Dark mode, animated burst, hero responsive fixes + Sip & Scones v2

**Files:** `index.html`, `Projects/sip-scones.html`, `Projects/sip-scones-v2.html`

**Dark mode (`index.html`)**
- Added full `[data-theme="dark"]` CSS variable set covering background, borders, text, and pill colours.
- Added sun/moon theme toggle button to the nav (left side).
- Inline script at top of `<body>` reads `localStorage` and applies the theme before first paint, preventing flash. Falls back to `prefers-color-scheme` on first visit.

**Animated sunburst (`index.html`)**
- Replaced the static 8-ray starburst with a 24-ray `burst-sun` that simultaneously spins (7s) and folds flat and back open (3.6s scaleY cycle), from the Claude Design handoff.
- Anchored the burst to the top of the final N in RAMACHANDRAN using an `.n-anchor` inline-block span — burst tracks the letter at all font sizes via `bottom:100%`.
- Hero background image moved to a `::before` pseudo-element at `opacity:.45` so it fades independently of the hero content.

**Responsive fixes (`index.html`)**
- Shifted primary breakpoint from 1024px → 1100px; reduced hero gap from 5rem → 3rem to stop the right column being squeezed on mid-range viewports.
- Fixed burst media queries: the old `right`/`top` overrides were no longer effective after the n-anchor change; now correctly scopes `width`/`height` only, and hides the burst entirely at ≤860px.
- Added 600px breakpoint: shrinks photo, blob, flower; hides squig on large phones.

**Sip & Scones — code quality (`Projects/sip-scones.html`)**
- Renamed `--orange` CSS variable to `--teal` (value was `#387470`, a teal-green).
- Reframed "What comes next" section to "If I built this again" with a first-person reflective intro paragraph.
- Replaced inline `onmouseover`/`onmouseout` JS on CTA buttons with `.cta-btn-primary` / `.cta-btn-secondary` CSS classes.

**Sip & Scones v2 (`Projects/sip-scones-v2.html`)**
- New alternative layout inspired by editorial reference: numbered two-column section rows, comparison table (full-tier vs single-tier), CSS diamond flow diagram, dark full-bleed screens strip, minimal colour palette.

---

## 2026-06-03 — FutureScope Research Methods revamp + landing hero sizing

**Files:** `Projects/futurescope_Remix.html`, `index.html`

**FutureScope — Research Methods (`futurescope_Remix.html`)**
- Replaced the long accordion-driven Method 01 content with tightened narrative copy (objective → approach → quote → key findings) and a single consolidated insight.
- Replaced the competitor `<table>` with a 3-up card grid (HSBC / Mint / YNAB) using name + type chip + pink "Gap" label + one-liner.
- Added a process strip at the top of the section (Survey → Quiz boundary object → Interviews → Synthesis) so the section's shape reads at a glance.
- Method 01 now uses a 2-column narrative layout with a sticky vertical rail on the left (Objective / Approach / Quote / Key findings) and prose on the right.
- Promoted the participant pull-quote to a full-width Playfair italic statement between hairlines.
- Promoted the "core insight" callout to a full-width dark band attached to Method 01 — pink eyebrow, large serif statement, "imagination" emphasized in pink. Acts as the chapter break between Method 01 and Method 02.
- Added a centered synthesis line — *"Most tools count. None help you imagine."* — bridging Method 02 into the Research Question callout.
- Tightened method header so the numeral, "Method" eyebrow, and method name sit on a single horizontal row.
- Section reorder (earlier in the day): Solution moved to after Research Takeaways; Research Question callout reassigned to between Research Methods and Takeaways; alternating `s-white` / `s-alt` background classes adjusted to preserve the stripe pattern.

**Landing page (`index.html`)**
- Reduced hero name and role font sizes (~80% of prior); widened hero column gap from 2rem → 5rem so the headline sits closer to the visual.

**Rollback tag:** `pre-research-methods-revamp-2026-06-03` points at the commit before this work.

---

## 2026-06-01 — Landing page hero graphics motion & layout

**File:** `index.html`  
**Assets added:** `Background.svg`, `Flower.svg`, `Purple sun.svg`, `Swipe.svg`

- Replaced all four inline SVG decorations with external SVG files.
- Added CSS animations: Background blob fades/zooms in on load; Purple sun fades/zooms in; Flower spins slowly (12s loop); Swipe squiggle sways side to side (2.5s loop).
- Repositioned all decorative elements to match reference layout — flower upper-right, purple sun upper-left behind head, swipe lower-right.
- Added `prefers-reduced-motion` override to disable all animations for accessibility.

**Rollback tag:** `pre-hero-motion-2026-06-01` points at the commit before this work.

---

## 2026-05-31 — FutureScope case study restructure

**File:** `Projects/futurescope_Remix.html`

- **Project Brief** — replaced copy with a perception-problem framing: retirement planning treated as a behavior-change problem, not a rational-calculation one.
- **Initial Problem Discovery** — rewrote as "The scale of the problem":
  - 4-stat grid (67% / 52% / 47% / 43%) sourced from agediversity.org, OECD, and the UK Adult Financial Wellbeing Survey 2021.
  - "Why this problem matters" — 3-card layout mapping illustrations to contributing factors (early-planning absence, behavioral biases, advice avoidance).
  - "Six key barriers in the UK" — prose enumeration (psychological, cultural, awareness, digital exclusion, trust, socio-economic).
  - Removed the orphaned commented-out 6-card SVG barriers grid + duplicate `<img>` / `</section>` tags.
- **Research / Takeaways** — restructured from a 2-column grid into a single-column narrative:
  - Framing paragraph → Problem Statement quote → 3 insight paragraphs (imagination gap, anxiety, personalized support) → 3 numbered "central ideas" → Hypothesis callout.
  - Hypothesis moved here from the Project Brief (was duplicated, now lives only with the takeaways).

**Rollback tag:** `pre-futurescope-restructure-2026-05-31` points at the commit before this work.

---

## How to use this file

Every time you finish a meaningful set of changes, add a new dated section at the top with:
- The date in `YYYY-MM-DD` format
- A short title
- Bullets describing what changed and why (not how — the diff already shows that)
- A rollback tag if you created one

Keep entries short. If a change is too small to be worth a bullet, it's too small to log.
