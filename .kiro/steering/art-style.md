# Art Style & UI Steering — 3D Witch-Gothic (v7.0)

> Updated 2026-12-01 for v7.0. Replaces the v6.0 storybook direction (flat
> SVG characters on illustrations still read as stickers).
> Single source of truth. The game must look like one 3D-rendered Halloween
> movie: every scene is a single 3D still with the characters rendered
> inside the same candlelight, the same fog, the same reflective floor.

## Style definition
- **3D Witch-Gothic** — Pixar / Tim Burton style 3D-stylized Witch-Gothic:
  soft 3D forms, warm candlelight amber against deep midnight plum,
  volumetric fog, reflective stone floors. Cozy haunted apothecary /
  manor vibe, never gory.
- **3D identity**: Xiao Cu is a vinegar-jar spirit — a 3D ceramic vinegar
  jar with a pink bow and pink ruffled dress. A Yu is her little wizard /
  familiar (dark blue robes, round head, tiny witch hat with a gold band
  outside the finale; in the finale he reveals the same brown vinegar-jar
  costume). "Coaxing" is "brewing a potion"; the emotion translation is a
  spell translation. The Costume theme is the characters' outfits, not a skin.

## Color Palette
- **Storybook Base**: deep plum (`#1e1133` → `#2a1848` → `#0d0718`),
  storybook-parchment card (`rgba(30, 17, 51, 0.88)`), candle-gold frame.
- **Accents** (unchanged from v5):
  - Warm Gold (`#ffd166`) — titles, ranks, highlights, jar rim
  - Pumpkin Orange (`#ff8c42`) — Halloween warmth, mediocre warnings
  - Candy Pink (`#ff5fa2`) — Xiao Cu's bow/dialogue, romance accents
  - Spectral Cyan (`#5ce1e6`) — A Yu accents, lessons, free-text UI
  - Danger Crimson (`#ff3b5c`) — Hell mode, critical vinegar (>80), cold war alerts
  - Ink (`#140a1e`) — character outlines, potion tag, witch hat
- **Vinegar meter**: green → yellow → orange → red as it rises; smooth width
  transition on every change.

## Visual Hierarchy
- Night setting: deep plum dark background, warm candlelight amber glow.
- Big bold serif title type (Georgia / Songti SC / Noto Serif SC), colour-coded
  keywords (`.kw-gold`, `.kw-pink`, `.kw-cyan`, `.kw-orange`), coloured speech
  bubbles (blue left for 阿屿, pink right for 小醋）, key lines in white text
  with a dark outline, black summary card at the end.
- Stage: one full 16:9 3D still per scene — the characters are rendered
  INSIDE the image (same light, same floor, zero sticker effect). Desktop
  visual-novel layout: the stage breaks out to ~1000px wide with the
  caption + dialogue bubbles overlaid on its bottom third over a dark
  gradient; story text sits above the stage. Mobile locks the stage to
  ~200px with the dialogue stacked below it. Home: 3D hero + a 6-scene
  thumbnail gallery. Live feedback: a 34px dynamic mini jar in the sticky
  HUD (liquid level, bubbles, lid tilt) + stage atmosphere overlays
  (golden dust ≤25, red vignette + rising bubbles + shake ≥70); cold war
  and SSS ending swap in their own dedicated 3D stills.
- Stage punchline caption: bottom-anchored bold white subtitle with dark
  stroke outline (4-way `text-shadow`) over the stage.
- Ending rank: a wax-seal stamp (deep red wax, organic oval, gold serif
  letters, gold double border) — SSS and Hell Coax King both.
- Ending summary card: solid obsidian-black card (`#070510`) with gold border
  for crisp screenshots & shareability.
- One accent colour per feedback type: green = coaxed well, yellow = mediocre,
  red/pink = disaster. Keep it consistent on every screen.
- Sticky HUD: the vinegar bar + hell timer stay visible while scrolling
  (`position: sticky`, top 0).

## Technical Constraints
- 9 scene images are AI-generated 3D-rendered Witch-Gothic WebP stills
  (800x450, characters in-scene, no text, faces in the top 60% so the
  dialogue overlay never covers them), inlined as data URIs. The live
  vinegar feedback (mini jar, atmosphere overlays) is original inline
  SVG/CSS. All styling is inline CSS; all logic is inline JS. Zero
  external requests, no webfonts.
- Single file must stay ≤ 800 KB (v7.0: 735 KB).
- Mobile-first single-column flow below `560px`, centered `780px` max-width
  container on desktop.
- Copy rules: short sentences, plain words, one joke per scene at most.
  No AI-cliché phrasing. Scene copy is written fresh for this game.

## History
- Round 2 gap (2026-11-30): scenes shared one gradient background, told
  apart by text only. Closed in v5.3 (per-scene AI photo backdrops) and
  re-closed in v6.0 (per-scene hand-drawn storybook illustrations, 16:9
  stage, characters composited in-scene) after the player judged the photo
  strip + flat SVG characters "sticker-like" and asked for a distinct style
  of the game's own, e.g. witch — not a cyberpunk reskin.
- Round 7 gap (2026-12-01): v6.0's hand-drawn storybook backdrops still
  left the flat SVG characters reading as stickers pasted on a picture, and
  the page stayed text-led. Closed in v7.0 (9 integrated 3D stills with the
  characters rendered inside the light + visual-novel stage + HUD mini jar)
  after the player compared it with the approved cyberpunk game and asked
  for the same integrated 3D scene feel.
