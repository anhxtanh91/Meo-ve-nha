---
name: cat-game-24frames
description: User rule (2026-11-29): every character animation cycle has 24 frames (const AF=24); how the hand-drawn sets were extended
metadata:
  type: feedback
  modified: 2026-11-29T17:07:47.152Z
---
User (2026-11-29): all character animations (cat, bosses, small enemies) must have 24 frames per cycle. `const AF=24` in index.html. Shipped v3.8–v3.12.
- Procedural sets (small enemies, frog/crow/queen bosses) are generated with AF frames, and lookups use `Math.floor(t*AF/oldN)%AF` so the speed stays the same.
- Cat run: run/runa/runb/runn ×6 keys. Cat walk: walk/walkm/walkn ×8 keys. Since v3.13, walkm moves whole connected legs. walkn is walk k+1's legs under walk k's body; the user rejected the 1px-lifted walk frames. The stray-cat boss uses the same frames.
- Dog run: DOG.rn0-23 = each WOLF_RUN frame, then that frame lifted a pixel, then the next frame lifted (inbRows 'a','a^','b^').
- v3.14–v3.17 (user: 'sinh động, thực tế' redesigns): small crow crowF (22x26 canvas, h=17), snake snakeS = green pit viper, small rat ratF(ph,idle) drawn procedurally (RAT_RUN 5, RAT_RUN24, RAT_IDLE 4). Dump bg heaps (mound in initBack6) are lumpy multi-pile ridges. User flagged a flat blob at the snake's neck joint; check joints when composing shapes.
- Lesson: splicing legs from two frames at a column cut a dog leg off, and the user flagged "mất chân" twice. For big sprites with diagonal legs, never splice; lift whole frames instead. New characters should be built with 24-frame cycles. Related: [[cat-game-boss-anim]], [[cat-game-versioning]].
