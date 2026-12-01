# Vinegar Manor · 醋坛鬼屋 — Devpost Submission Copy (English)

> Category: **Costume Contest** | Kiroween 2026
> Demo video: https://www.youtube.com/watch?v=Ip4d5Lr4Hro
> Playable link: https://124-creator.github.io/vinegar-manor/

## What it is

**Vinegar Manor** is a Halloween single-file HTML5 game. You guide Xiao Cu — a jealous vinegar-jar spirit — and her boyfriend A Yu through six haunted-house scenarios on Halloween night: a masquerade ball, a haunted house, a pumpkin-liking contest, trick-or-treat, a midnight message, and a vinegar-confession finale.

Each scene gives you three choices (one that soothes her, one mediocre, one disaster) plus a free-text box: type your own coaxing and a local rule engine scores it. A "True Translation" card reveals what each line really means, and a "Coaxing Lesson" explains why the right answer works. A vinegar meter (0–100) tracks the jealousy; hit 100 and it's the cold war. Finish with a low meter for rank SSS and a shareable challenge code to duel your friends.

Includes a Hell Mode (meter starts at 80, 10 seconds per round, timeout = instant cold war), 7 achievements, and ranks SSS / S / A / B / C.

## How I built it with Kiro

Spec-driven development, the Kiro way: the project is organized around `/.kiro/` — `spec.md` (the full design: 6 scenes, scoring rules, ranks, hell mode, 7 acceptance gates), `steering/` (character notes for Xiao Cu and A Yu, 3D witch-gothic art style), and `tasks.md` (the remaining work list). The game was implemented against that spec and verified gate by gate (64 automated checks in headless Chromium for v7.0: full playthroughs, exact scoring, free-text scoring, hell-mode timer, cold-war path, challenge-code round-trip, zero network requests, zero console errors).

## Tech

- One `index.html`, 735 KB, zero external requests — no font CDN, no third-party JS. Opens offline, on mobile and desktop. The 9 scene images are AI-generated 3D-rendered Witch-Gothic stills (800×450 WebP, the two leads rendered inside each scene's candlelight) inlined as data URIs; live vinegar feedback is a 34px dynamic mini jar in the HUD plus stage atmosphere overlays; all styling is inline CSS and all logic is inline JS.
- Free-text scoring runs on a local lexicon — no server, no API calls, no data leaves the browser.
- Xiao Cu and A Yu are my own original characters from my Douyin series "小醋 × 阿屿".

## Originality

This game was built from scratch for Kiroween 2026. All code, art, and copy are new. The 9 scene images were AI-generated for this game (3D-rendered Witch-Gothic stills with the two lead characters inside the scene); the live vinegar feedback (mini jar, atmosphere overlays) is hand-built original SVG/CSS. The design approach is informed by my earlier relationship-sim game, but no code or copy was reused from it.
