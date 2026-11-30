# Vinegar Manor · 醋坛鬼屋 — Spec (Kiroween 2026, Costume Contest)

> Unified spec — single source of truth at repo-root `/.kiro/` (merged 2026-11-30
> from Muse line + Gemini line; supersedes both prior `spec.md` versions).
> Baseline: `index-merged.html` v5.2 (160,553 bytes, 39/39 acceptance checks passed
> in Chinese AND in English, plus scenario-pack 32/32 and XSS probes passed).
> Round 5 review: `ROUND5-VERIFY-V52.md` (5/5 player-perspective fixes measured,
> 39/39 ZH + 39/39 EN, sticky-HUD overlap fixed).

## Product
Single-file HTML5 mini-game (`index.html`, zero external requests, playable offline).
Theme: Halloween haunted house. Player coaxes Xiao Cu (a jealous vinegar-jar spirit)
through 6 scenes with A Yu. One run takes 2–3 minutes. Bilingual EN/ZH UI
(default by browser language, non-Chinese browsers default to English first
screen; top-bar `#langBtn` toggles mid-run without losing state or reshuffling
options). Home explains the culture hook: In Chinese, "drinking vinegar"
(吃醋) means getting jealous. No voiceover.

## Core loop (v3 rules — authoritative)
- Vinegar meter 0–100, starts at 50 (normal) / 80 (hell). Good choice −15 normal /
  −10 hell; mediocre +20 normal / +30 hell; disaster +30. Vinegar reaching 100 =
  cold war: run fails, restart offered (hell mode has one 「坛盖险险挂住」 save,
  see below).
- Free-text input scored by a local lexicon (no network), once per scene:
  coax word hit −10 normal / −5 hell; no hit 0; landmine word +15 (mine-first).
  Hell mode: max 2 free-text uses per run (`HELL_FREE_LIMIT = 2`), input disables
  at 0/2 with HUD counter `余 X/2 次`.
- Lexicon (v3): de-genericized coax phrases (no bare 一起/给你/永远/乖/吃醋/看手机/
  拍照/开场舞/小醋); negation-prefix guard (`LEXICON.negPrefix`: 不/别/没/才不/不再/
  不是/哪有/并未/并没 within 3 chars before a coax hit → `negated`, +0);
  double-negation guard (不是不… → +0); soft landmines (`LEXICON.softMine`:
  随便/别闹了/你别管 — +15 only when no coax word is present and the input is
  short/dismissive); landmine words checked first, including 不爱你 / 不喜欢你.
- Lexicon EN (v5, `LEXICON_EN`): separate English lists (44 coax / 30 hard mine /
  6 softMine) with word-boundary matching + English negation-prefix and
  double-negation guards; `scoreFree()` routes by whether the input contains
  Chinese. Vinegar, ranks and challenge codes behave identically in both languages.
- Scenario Pack (v5, `#packBtn`, collapsed by default): export the current 6
  scenes as JSON (`vinegar-manor-pack-v1`), import from file or pasted JSON,
  one-click restore defaults; strict validation of 6-scene structure and
  good/mid/bad triplets, bilingual error messages; every imported field is
  rendered through `esc()` (XSS probes with `<script>`/`<img onerror>`/
  `<svg onload>`/`<iframe javascript:>` verified: zero execution, zero injection).
- Ambient layer + accessibility (v5, pure CSS, no JS loop): `data-mood`
  calm/tense/danger drives a golden-stardust / dark-red pulse atmosphere;
  SSS finish drops 12 one-shot CSS candy/heart particles; desktop keys 1/2/3
  pick a choice, Enter advances (suppressed while the free-text input is
  focused); `prefers-reduced-motion` weakens motion and hides the particle drop.
- Final rank by ending vinegar: SSS ≤20, S ≤35, A ≤50, B ≤70, C >70.
  Hell completion awards exclusive title 「地狱哄王」 (display rank `地狱哄王 (RANK)`).
  English title is `Hell Coax King` everywhere (rank stamp, title line,
  achievement name, share text, home best record) — no `HELL KING` anywhere.
- Free-text box placement (v5.1): on mobile portrait (390×844) the whole
  `.free-box` sits inside the first viewport — EN `#freeInput` 689–729px,
  ZH 616–656px (mobile stage capped at 116px, compact top bar/HUD/bubbles);
  `#freeSend` and `#freeInput` are ≥40px in both languages. Desktop layout
  unaffected (stage 250px at 1280×900).
- Resolution screen (v5.2, player-first): shows the reaction line + true
  translation + next-scene button by default; the coaxing lesson is collapsed
  behind a "💡 为什么这招管用 ▸" / "💡 Why this works ▸" toggle (full text kept
  in DOM, expands on tap, auto-collapses on scene change). Desktop keyboard
  hint (1/2/3 + Enter) is hidden on mobile (≤560px / touch), kept on desktop.
  The HUD rules line shows in full only on scene 1; scenes 2–6 collapse it
  behind a "? 规则" / "? Rules" button (hell mode keeps live free-text X/2
  and 🛡️免死 status). The sticky HUD card is 100% opaque solid #120b2a,
  z-index 40, flat top edge — scrolled content never shows through it.
  Home start button sits at 500–546px on 390×844 (ZH), visible at first glance.
- Rival verdict is mode-aware (`rankScoreOf`: hell +10 weight): a hell SSS beats
  a normal-mode code; a normal SSS cannot beat a hell code. `rivalTargetText`
  explains the mode requirement upfront.
- Best rank is stored by numeric weight (`bestScore`): only a higher weight
  overwrites; hell records display as `地狱哄王 (RANK)`. Old string-only saves
  stay readable (backward compatible).
- Expressions (v3, pure SVG): A Yu has 4 tiers (≤35 smile, 36–69 worried frown,
  70–99 wide-eyed panic + blue sweat drop + raised surrender hand, 100 cold-war
  bowed head + × × eyes + clasped hands); Xiao Cu mouth 4 tiers, tears 2 tiers.
- Backgrounds (v3, pure SVG/CSS): each of the 6 scenes has its own gradient +
  one large signature background element.
- Hell mode (optional): vinegar starts at 80, 10-second limit per round,
  any non-good choice +30, timeout = instant cold war — except the run has one
  「坛盖险险挂住」 save: the first overflow caps at 99/100 with a warning bar
  (HUD shows 🛡️免死 1/1 → 已用); a second overflow or a timeout ends the run.
- Each scene ends with a "true translation" (what she really meant) and a
  "coaxing lesson" (why the good answer works / what went wrong).
- Finale intro branches in 5 tiers (`FINALE_INTROS` SSS/S/A/B/C) by vinegar on
  entering scene 6; ending screen has 5 matching captions + 5 ending stories
  (`ENDINGS`).
- Challenge code on completion: `manor.{RANK}.{coldWars}` (hell:
  `manor.HELL.{RANK}.{coldWars}`). Rival challenge: paste a code on Home to see
  the upfront victory target (`rivalTargetText`); target persists across mode
  switches and shows in the sticky HUD; ending shows the versus verdict.
- 7 achievements: finish, SSS, zero-cold-war finish, 3 free-text hits in one
  run, hell-mode finish, all 6 scenes answered well, finish with vinegar ≤10.

## Scenes (all copy written fresh for this game)
1. `ball` — Masquerade Ball: A Yu will dance the opening dance with someone else.
2. `house` — Haunted House: A Yu holds a "ghost's" hand (a staff member in costume).
3. `pumpkin` — Pumpkin Likes: A Yu likes the little witch's pumpkin and calls it cute.
4. `candy` — Trick or Treat: A Yu gives away all the candy; Xiao Cu gets one wrinkled piece.
5. `midnight` — Midnight Message: at midnight a mystery text arrives: "今晚月色真美。"
6. `finale` — Finale: Vinegar Confession: A Yu reveals his own costume — he is a vinegar jar too.

Each scene: 2–3 sentence setup + 3 options (1 good, 1 mediocre, 1 disaster,
shuffled every run) + free-text box + true translation + lesson.

## Tech constraints
- `index.html` only: inline SVG/CSS/JS. No font CDN, no images, no third-party JS.
- Works on mobile portrait and desktop; no console errors; zero external requests.
- Optional WebAudio blips, default OFF.
- Achievements + best rank + cold-war count persist in localStorage under
  `STORAGE_KEY = 'vinegar_manor_v1'`.
- Read-only debug hook `window.__VINEGAR_MANOR__` (`getState`, `getScenes`,
  `getAchievements`, `scoreFree`) exists for automated acceptance testing;
  decide before final packaging whether to remove it.
- Canonical IDs (do not rename): scenes `ball/house/pumpkin/candy/midnight/finale`;
  achievements `finish/sss/nocool/free3/hell/allgood/low10`; DOM `#app`,
  `#rivalInput`, `#rivalBtn`, `#rivalMsg`, `#freeInput`, `#freeSend`;
  functions `scoreFree`, `rankOf`, `vinegarBar`, `renderHome`, `renderScene`,
  `submitFree`, `resolveChoice`, `finishRun`.

## Kiro usage
- Spec-driven: this spec + `steering/` + `tasks.md` live in `/.kiro/` at the repo root.
  This is the ONLY `.kiro/` directory; the Gemini line's parallel copy was merged
  into it on 2026-11-30 and must not be kept as a second live copy.
- Steering files pin character design and art style so every iteration keeps the
  same look and voice.
- `tasks.md` tracks remaining work (Gemini optimization rounds, demo video,
  submission, Kiro iteration after credits).
- Kiro evidence chain (pending 4,000-credit approval, applied 2026-11-30 10:18;
  NOT faked in v5): real Agent Hooks (≥3), property-based tests (1,000+ cases,
  `tests/pbt.mjs`), and genuine Kiro-iterated commit history to be added once
  credits land; if credits arrive late, fall back to free-tier Kiro sessions
  for traceability and submit on time with an honest write-up.
