# Vinegar Manor · 醋坛鬼屋 — Devpost Submission Copy (English)

> Category: **Costume Contest** | Kiroween 2026
> Demo video: (YouTube link — to add after upload)
> Playable link: (GitHub Pages link — to add after deploy)

## What it is

**Vinegar Manor** is a Halloween single-file HTML5 game. You guide Xiao Cu — a jealous vinegar-jar spirit — and her boyfriend A Yu through six haunted-house scenarios on Halloween night: a masquerade ball, a haunted house, a pumpkin-liking contest, trick-or-treat, a midnight message, and a vinegar-confession finale.

Each scene gives you three choices (one that soothes her, one mediocre, one disaster) plus a free-text box: type your own coaxing and a local rule engine scores it. A "True Translation" card reveals what each line really means, and a "Coaxing Lesson" explains why the right answer works. A vinegar meter (0–100) tracks the jealousy; hit 100 and it's the cold war. Finish with a low meter for rank SSS and a shareable challenge code to duel your friends.

Includes a Hell Mode (meter starts at 80, 10 seconds per round, timeout = instant cold war), 7 achievements, and ranks SSS / S / A / B / C.

## How I built it with Kiro

Spec-driven development, the Kiro way: the project is organized around `/.kiro/` — `spec.md` (the full design: 6 scenes, scoring rules, ranks, hell mode, 7 acceptance gates), `steering/` (character notes for Xiao Cu and A Yu, witch's gothic storybook art style), and `tasks.md` (the remaining work list). The game was implemented against that spec and verified gate by gate (56 automated checks in headless Chromium for v6.0: full playthroughs, exact scoring, free-text scoring, hell-mode timer, cold-war path, challenge-code round-trip, zero network requests, zero console errors).

## Tech

- One `index.html`, 725 KB, zero external requests — no font CDN, no third-party JS. Opens offline, on mobile and desktop. The 7 scene backgrounds are AI-generated hand-drawn gothic storybook WebP illustrations (empty sets, no people) inlined as data URIs; Xiao Cu, A Yu and all interactive art are original inline SVG; all styling is inline CSS and all logic is inline JS.
- Free-text scoring runs on a local lexicon — no server, no API calls, no data leaves the browser.
- Xiao Cu and A Yu are my own original characters from my Douyin series "小醋 × 阿屿".

## Originality

This game was built from scratch for Kiroween 2026. All code, art, and copy are new. The 7 scene background images were AI-generated for this game (hand-drawn gothic storybook illustrations of empty Halloween sets with no people in frame); the two lead characters and all interactive art are hand-built original SVG. The design approach is informed by my earlier relationship-sim game, but no code or copy was reused from it.
