# Vinegar Manor — Remaining Tasks

> Unified 2026-11-30. Single source of truth at repo-root `/.kiro/`.
> Baseline: `index-merged.html` v3 (107,332 bytes, 39/39 acceptance checks passed).

## Done
- [x] Design spec (DESIGN.md, 6 scenes, scoring, ranks, hell mode)
- [x] `index.html` single-file game (zero external requests, mobile + desktop)
- [x] `.kiro/spec.md`, `.kiro/steering/` (character + art style)
- [x] Self-test vs all 7 acceptance gates (39/39, see test log in `v2-full.log`)
- [x] Two-line merge (Muse v1 + Gemini v1 → `index-merged.html`, 89,742 bytes)
- [x] Optimization round 1 (Gemini v2, 6 items: hell rebalance, lexicon
      de-genericization + negation guard, 5-tier finale, rival target upfront,
      `.kiro/` unification plan, redundant-file handling) → 94,315 bytes
- [x] Optimization round 2 (Gemini v3, 8 items: finale role fix, hell 1× save,
      softMine + double-negation guard, mode-aware rival verdict, C-ending fix,
      bestScore weight, A Yu 4-tier expressions, per-scene backgrounds)
      → 107,332 bytes, Muse re-verified 39/39 + spot checks (免死 99 cap,
      5 gentle sentences not +15)
- [x] `.kiro/` unification (2026-11-30): local `/.kiro/` is the only live copy;
      Gemini's `spec.md` / `tasks.md` / `steering/characters.md` / `art-style.md`
      merged in; `spec.md` updated to v3 rules; old `steering/character.md`
      folded into `steering/characters.md`
- [x] Round 2 review (Muse, 2026-11-30): `ROUND2-PROBLEMS.md`, 8 issues
      (44/44 playtest checks) + expression / environment / AI-image assessment
      (AI images deferred: pure-SVG first)
- [x] Screenshots: home, a scene mid-play, ending/rank screen (mobile + desktop)
      — in `screenshots/` and `screenshots-v2/`, pushed to Drive 2026-11-30
- [x] Submission copy (English): `SUBMISSION.md` — what it does, how Kiro was used
      (specs, steering, tasks), category: Costume Contest. Pushed to Drive 2026-11-30
- [x] YouTube account confirmed: 田淼 @田淼-t4k, can upload
- [x] LinkedIn confirmed: 田中斐, https://www.linkedin.com/in/中斐-田-193324453
      (Best Student Project; registered by user on his own device 2026-11-30)

## In progress — next step: freeze decision (user instruction 2026-11-30 11:41:
## Gemini optimizes several versions; Muse picks problems, Gemini fixes them)
- [ ] Round 3 review (Muse): fresh playthrough of v3 for new problems, or
      freeze v3 as the submission build if no material issues remain.
- [ ] If round 3 happens: Gemini v4 from the new problem list, Muse re-verifies.

## TODO before submission (deadline: 2026-12-05 06:00 Beijing)
- [ ] Demo video (< 3 min, public YouTube): script ready in `DEMO-VIDEO-SCRIPT.md`
      (one SSS run + one hell-mode clip, English subtitles). Recording + upload
      still to do — record only after the merged build is frozen.
- [ ] English UI toggle (optional polish): the game UI is Chinese per the design;
      add an EN toggle if time allows before 12-04.
- [ ] Deploy the playable link (GitHub Pages) and verify it loads with no
      console errors from a clean browser.
- [ ] GitHub repo: public, with LICENSE, `/.kiro/` at root (NOT in .gitignore),
      `index.html` at root or in `docs/`.
- [ ] Bonus (zero cost): publish a blog post about the build (Bonus Blog),
      post with #KiroweenHackathon26 (Social Blitz).
- [ ] Decide before final packaging whether to remove `window.__VINEGAR_MANOR__`
      (test hook; harmless but not player-facing).

## Kiro iteration (after 4,000 credits approved)
- [ ] Edge-case fuzz audit: rapid clicks, timer boundary at 0.0s, empty/punctuation
      free-text inputs, rival-code edge cases (e.g. `manor.C.99`).
- [ ] SVG/CSS bundle size + animation smoothness on low-end mobile browsers.
- [ ] Freeze v5.1 (12/02 22:00 hard freeze): GitHub Pages deploy, English README, demo video script + recording, Devpost submission.
