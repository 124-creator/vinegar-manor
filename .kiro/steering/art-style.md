# Art Style & UI Steering — Midnight Haunted-House Neon

> Merged 2026-11-30 from Muse line `steering/art-style.md` + Gemini line
> `steering/art-style.md`. Single source of truth.

## Color Palette
- **Midnight Base**: deep indigo-violet gradient (`#090616` → `#140e2c` → `#24144a`).
- **Neon Accents**:
  - Warm Gold (`#ffd166`) — titles, ranks, highlights, jar rim
  - Pumpkin Orange (`#ff8c42`) — Halloween warmth, mediocre warnings
  - Candy Pink (`#ff5fa2`) — Xiao Cu's bow/dialogue, romance accents
  - Spectral Cyan (`#5ce1e6`) — A Yu accents, lessons, free-text UI
  - Danger Crimson (`#ff3b5c`) — Hell mode, critical vinegar (>80), cold war alerts
- **Vinegar meter**: green → yellow → orange → red as it rises; smooth width
  transition on every change.

## Visual Hierarchy
- Night setting: deep blue / purple dark background, warm yellow / orange /
  pink neon glow. Halloween haunted-house mood, never gory.
- Big bold title type, colour-coded keywords (`.kw-gold`, `.kw-pink`,
  `.kw-cyan`, `.kw-orange`), coloured speech bubbles (blue left for 阿屿,
  pink right for 小醋）, key lines in white text with a dark outline,
  black summary card at the end.
- Top hero title: bold gradient display heading with subtle neon glow.
- Stage punchline caption: bottom-anchored bold white subtitle with dark
  stroke outline (4-way `text-shadow`) over the inline SVG stage.
- Ending summary card: solid obsidian-black card (`#070510`) with gold/neon
  border for crisp screenshots & shareability.
- One accent colour per feedback type: green = coaxed well, yellow = mediocre,
  red/pink = disaster. Keep it consistent on every screen.
- Sticky HUD: the vinegar bar + hell timer stay visible while scrolling
  (`position: sticky`, top 0).

## Technical Constraints
- All art is inline SVG (moon, bats, pumpkin, ghost, candy, vinegar jar) and
  CSS gradients/`@keyframes`. No raster images, no webfonts, no external assets.
- Mobile-first single-column flow below `560px`, centered `780px` max-width
  container on desktop.
- Copy rules: short sentences, plain words, one joke per scene at most.
  No AI-cliché phrasing. Scene copy is written fresh for this game.

## Known gap (Round 2 review, 2026-11-30)
- The 6 scenes currently share one background gradient + the same two bats;
  only small side props differ, so scenes are told apart by text, not visuals.
  Next iteration: per-scene background tint + one large scene-specific backdrop
  element (chandelier, corridor perspective, pumpkin field, candy porch,
  midnight moon, star arch). Do NOT use AI-generated raster images for this —
  see `ROUND2-PROBLEMS.md` §AI 生图评估 (judged not worth it this round).
