# Art Style & UI Steering — Witch's Gothic Storybook (v6.0)

> Updated 2026-12-01 for v6.0. Replaces the v5.x "Midnight Neon" direction.
> Single source of truth. The game must look like one hand-drawn Halloween
> picture book: every scene illustration and both lead characters share the
> same ink linework and the same candlelit palette.

## Style definition
- **Witch's Gothic Storybook** — dark gothic storybook illustration in the
  spirit of Tim Burton / Don't Starve: bold dark ink linework, warm
  candlelight amber against deep midnight plum. Cozy haunted apothecary /
  manor vibe, never gory.
- **Storybook identity**: Xiao Cu is a vinegar-jar spirit — a witch's potion
  bottle with a hanging "醋" paper tag. A Yu is her little wizard / familiar
  (round head, blue stick figure, tiny witch hat with a gold band outside
  the finale; in the finale he reveals the same brown vinegar-jar costume).
  "Coaxing" is "brewing a potion"; the emotion translation is a spell
  translation. The Costume theme is the characters' outfits, not a skin.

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
- Stage: one full 16:9 storybook illustration per scene (desktop max-height
  360px, double gold storybook frame + vignette), characters composited IN the
  illustration standing on its floor, with hand-drawn ground shadows and a
  warm candlelight drop-shadow. Mobile locks the stage to 136px with a
  bottom-anchored crop so the floor and characters stay visible.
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
- 7 scene backgrounds are AI-generated hand-drawn storybook WebP
  illustrations (800x450, empty sets, no people, no text, clear lower-third
  floor for the characters), inlined as data URIs. The two leads Xiao Cu ×
  A Yu and all dynamic interaction are original inline SVG. All styling is
  inline CSS; all logic is inline JS. Zero external requests, no webfonts.
- Single file must stay ≤ 800 KB (v6.0: 725 KB).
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
