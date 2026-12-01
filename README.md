# Vinegar Manor · 醋坛鬼屋

A single-file HTML5 Halloween mini-game for **Kiroween 2026 (Costume Contest)**.
Play as A Yu: coax Xiao Cu, a jealous vinegar-jar spirit, through 6 haunted-house
scenes on Halloween night. One run takes 2–3 minutes.

Current version: **v7.0** — bilingual EN/ZH UI, JSON scenario packs, 3D Witch-Gothic art (9 integrated 3D-rendered scenes, characters rendered inside the scene's own candlelight, visual-novel stage, wax-seal rank stamp); independently verified 64/64 checks (both languages, mobile + desktop).

## How to play
- Each scene gives you 3 replies — pick one — or type your own line in the
  free-text box.
- **Vinegar meter (0–100, starts at 50):** good reply −15, mediocre +20,
  disaster +30. Free text is scored by a local word list (offline): a coaxing
  word −10, no hit 0, a landmine word +15.
- **Vinegar hits 100 = cold war.** The run fails; restart and try again.
- Finish all 6 scenes to get a rank: **SSS ≤20, S ≤35, A ≤50, B ≤70, C >70**,
  plus a shareable challenge code (`manor.SSS.0`) and 7 achievements.
- **Hell mode (optional):** vinegar starts at 80, 10 seconds per round,
  any wrong reply +30, timeout = instant cold war. Finish it to earn the
  exclusive rank title "地狱哄王" (Hell Coax King).
- Every scene ends with a "true translation" (what she really meant) and a
  "coaxing lesson" (why the good answer works).

## How to run
Double-click `index.html`. That's it — no server, no install, no internet.
Works in any modern browser on mobile and desktop. Sound effects are
optional WebAudio blips, off by default.

## Tech notes
- One file, zero external requests: no font CDN, no third-party JS. The 9 scene images are AI-generated 3D-rendered Witch-Gothic stills (800×450 WebP, the two leads rendered inside each scene's own candlelight) inlined as data URIs; live vinegar feedback is a 34px dynamic mini jar in the sticky HUD (liquid level, bubbles, lid tilt) plus stage atmosphere overlays. All styling is inline CSS; all logic is inline JS.
- No backend, no accounts, no tracking. Achievements and best rank persist
  in `localStorage` only.
- Kiro project layout: design spec in `.kiro/spec.md`, character and art-style
  steering in `.kiro/steering/`, remaining work in `.kiro/tasks.md`.

## How this differs from 《哄对象模拟器》
- **New code, new copy.** Every line of code and every line of scene text was
  written fresh for this game. Nothing was copied from the earlier game file.
- **New story:** 6 Halloween haunted-house scenes (masquerade ball, haunted
  house, pumpkin likes, trick-or-treat, midnight message, vinegar confession)
  that do not exist in the earlier game.
- **Same design ideas only, as reference:** the loop (three choices + free-text
  input + a meter + true translation + ranks + challenge code) is the creator's
  own proven game loop, reused as a design pattern — the implementation and
  the words are all new.
- **New mechanics:** hell mode with a per-round timer, 7 achievements, and 3D Witch-Gothic stage stills (AI-generated 3D renders with the characters inside the scene) + visual-novel layout (dialogue overlaid on the stage, hero + 6-scene thumbnail gallery on home).
