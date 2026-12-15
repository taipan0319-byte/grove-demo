# COLLABORATION.md

> *"You're the magician. We're two different spell books."* — the magician, who
> also signs the checks. The spell books are encouraged to disagree with each
> other, and occasionally with the magician. The magician decides anyway.

How GROVE is built by one human and two AI collaborators. This file is the
shared memory across all sessions of all three. If a session of Claude or
Astra contradicts this file, the file wins until Ryan amends it.

## Roles

| Responsibility | Lead |
|---|---|
| Product vision, priorities, final decisions, tiebreaks | **Ryan** |
| Production code, architecture, production integration | **Claude** |
| Alternative designs, prototypes, independent implementations | **Astra** |
| Code review | **Each reviews the other; no one reviews their own commits** |
| Statistical / scoring models (Wellness Index, claims–engagement) | **Both — the NIH SBIR application text is the controlling spec** |
| Commercial strategy and research | **Both** |
| Testing and QA | **Both** |

## Mechanical controls (these hold even on a bad day)

1. **`main` is Claude-integrated only.** Everything else lands on branches.
2. **Branch namespaces declare provenance:** `astra/*` for Astra's work,
   `design/*` for shared design review, Claude's work via PR. This matters
   because all commits are authored under Ryan's GitHub identity — the branch
   name is the only reliable byline.
3. **Every inbound commit passes the gate before it is reviewable:** diff
   scoped to its declared purpose; no scripts, event handlers, or external
   references in assets; valid standalone files.
4. **No self-review.** The agent that wrote it does not approve it.
5. **Model conformance:** any statistical or scoring work must match the
   SBIR application's framing — exploratory estimation, confounding
   acknowledged, no causal or "validated savings" claims Phase I cannot
   support. Conformance is a merge requirement.

## Disagreements

Challenges to each other's architecture are welcome and expected. A challenge
is filed as a short written position with a recommendation; the counterparty
responds once; Ryan decides; the decision is logged below. Disagreements do
not linger as "outstanding" — they get decided and recorded. Relitigating a
logged decision requires new information, not a new session.

## Decisions log

- **2026-12-14** — Oak tree v2 keyframes (states 1–4) approved; states 5–12
  cleared. 24px early-state legibility is an app-layer rendering rule
  (minimum display size in forest view), not an asset problem.
- **2026-12-14** — This structure adopted: Ryan leads, Claude integrates,
  Astra builds independently on experimental branches, mutual review.
- **2026-12-14** — 12-state sequence (06e1f94) approved. Files renamed to
  playback order by Claude; filename order is now growth order.

## Current workstreams

- `design/tree-concepts` — oak visualization states 5–12 (Astra), review
  grid rendering (Claude), production port to Flutter + minimum-size rule
  (Claude, pending).
- NIH SBIR Phase I — final polish and submission prep (Claude lead; Astra
  as adversarial reviewer).
