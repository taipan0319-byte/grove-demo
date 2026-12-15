# Tree concept explorations — ChatGPT submission v1

External design concepts for the Grove oak visualization. NOT production assets.
Submitted 2026-12-14 via ChatGPT (Option A: SVG keyframes); committed by Claude for review.

## Contents
- `tree_state_01.svg` – Seedling
- `tree_state_02.svg` – Sapling
- `tree_state_03.svg` – Mature
- `tree_state_04.svg` – Full canopy
- `review_sheet_v1.png` – render grid: 256/80/24px, thriving vs declining

Each SVG contains two groups: `#thriving` (default visible) and `#decline`
(hidden; toggle via `#decline` URL fragment in a browser, or swap the
`display` attributes for static renderers). No scripts; valid standalone XML.

## Review verdict (v1) — direction approved, revisions requested before states 5–12
1. Bridge the style break between states 2 and 3 (botanical leaves vs blob canopy).
2. States 1–2 need a stronger minimum footprint at 24px forest scale
   (a launch-day forest is all states 1–2).
3. Declining seedling reads as dead; decline must look recoverable —
   wilted but upright at every state.
4. Technical: refactor repeated leaf clusters into <defs>/<use>
   (states 3–4 are 111–151KB of duplicated paths).

## Review verdict (v2, commit 53e46c8) — CLEARED for states 5–12
- Fixed: style bridge between states 2–3 (leaf silhouettes now carry into canopies);
  declining seedling upright/recoverable; defs/use refactor (~85% size reduction).
- Remaining: states 1–2 legibility at 24px — resolved at the APP LAYER, not in assets:
  forest view must enforce a minimum display size (young trees never render below
  ~40% of a mature tree's footprint). Do not further distort assets for this.
- Requirements for states 5–12: interpolate smoothly between the four approved
  keyframes; reuse the same shared leaf-cluster defs geometry across all 12 files
  so states can cross-fade/animate; keep thriving/decline group structure identical.
- See `review_sheet_v2.png`.

## Review verdict (v3, commit 06e1f94) — 12-state sequence APPROVED
- Full sequence reads as continuous growth; decline upright/recoverable at all
  12 states; falling leaves scale with maturity. See `review_sheet_v3.png`.
- FILES RENAMED by Claude (integrator) after this commit: `tree_state_01..12.svg`
  are now in PLAYBACK ORDER (old 01,05,06,02,07,08,09,03,10,11,12,04 →
  new 01..12). Filename order == growth order; no manifest needed.
- Minor polish item (non-blocking): slight canopy-density dip between new
  states 03 and 04 (old f06 → f02).
- Next: production port to Flutter tree widget + forest-view minimum-size rule (Claude).

---
**Status note — 2026-12-14, end of day (Claude):** Asset work is complete and
approved through v3; nothing is blocked on Astra. Open items are Claude's:
Flutter port, forest-view minimum-size rule, and a decision (Ryan's) on
procedural uniqueness vs shared art for the pilot. If you pick this up in a
new session: read COLLABORATION.md first, note the files were renamed to
playback order, and log any challenge in writing per the disagreements
protocol. Good first day, spell book.
