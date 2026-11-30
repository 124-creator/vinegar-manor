# Character Steering — 小醋 × 阿屿

> Merged 2026-11-30 from Muse line `steering/character.md` + Gemini line
> `steering/characters.md`. Single source of truth; the old `character.md`
> (singular) was folded into this file.

## Xiao Cu （小醋）
- A small brown vinegar-jar head: jar body with liquid bubbles, a lid on top,
  a pink bow (`#ff5fa2`), a pink dress (`#ff6fa8`), thin stick-figure limbs.
- Often tearful, blushing. Her lid tilts when she is jealous; bubbles rise
  faster as the vinegar meter climbs.
- **Reactive state (drives the SVG stage, `renderStageSVG`)**:
  - Liquid level rises with vinegar (y=124 at 0 → y=90 at 100); liquid turns
    red (`#ff3b5c`) at ≥75, amber (`#d97706`) below.
  - Lid tilt: −2° (calm) → −10° (≥45) → −20° (≥75) → −38° + lifted + steam
    at 100 (lid flies off on cold war).
  - Tears (cyan streaks) appear at vinegar ≥45; steam/anger marks （💢♨） at ≥70;
    sparkles （✦） at ≤25 or on a happy finale.
  - Mouth: 3 states (smile ≤25, flat 26–60, distressed >60); arms raise at ≥70.
  - Voice: jealous, blunt, soft-hearted underneath. She never says what she
    really wants directly — that is what the "true translation" reveals.

## A Yu （阿屿）
- A blue thin stick figure (`#58a6ff`) with a round black head.
- Good-natured, a little slow on the uptake. He means well and usually
  makes things worse before he makes them better.
- Scene props: vampire cape & fangs in Scene 1 （化装舞会）; the ghost +
  spotlight cone are scene props in Scene 2; the phone card is a scene prop
  in Scene 5 （午夜消息）.
- **Finale Reveal (Scene 6 & Ending)**: removes his disguise to reveal a
  matching brown vinegar-jar costume, echoing Xiao Cu's silhouette; the two
  jars touch lids under the stars.
- **Known gap (Round 2 review, 2026-11-30)**: A Yu currently has ONE facial
  expression (smile) at every vinegar level, including cold war. Next
  iteration should give him 3 states by vinegar (relaxed ≤35, worried 36–69,
  panicked ≥70 / head-down on cold war). See `ROUND2-PROBLEMS.md` P3-7.

## Relationship
- A long-running couple from the creator's original short-video series
  (same two characters, new story, new copy). Teasing is affectionate;
  nothing cruel, nothing humiliating. Every scene ends warmly when the
  player chooses well.
