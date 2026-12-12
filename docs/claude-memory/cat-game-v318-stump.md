---
name: cat-game-v318-stump
description: v3.18 LV3 dusk + fireflies and v3.19 LV1 hollow-stump keepsake (E key interaction) — how they work
metadata:
  type: project
---
- v3.18 (user 2026-11-29): LV3 dusk3() darkens the sky and scene with progress (0 → .85 at the arena), the rays fade and stars come out. After the crow boss (kind 'crow2') is dead, dusk goes to 1 over 5s and fireflies come out one by one, starting next to the cat, to lead into LV4's night forest.
- v3.19 (user): LV1 keepsake m1 (photo) is inside a hollow stump at col 96 (MEMS m1 `stump:96`). The old tree-crown ledge stays, but it has no keepsake now.
  - At the hole, the hint "E CHUI VÀO" shows. E fades into the den1 interior (rotting leaves; the photo glints at DEN_OBJ). "E NHẶT" collects it, and "E RA NGOÀI" at the left opening goes back.
  - New key: KeyE → keys.E / ePressed. There is a touch button E. Hint labels use vnText, which only draws UPPERCASE (lowercase shows as dashes).
  - User wants this E-interaction pattern for keepsakes; other levels may get similar hideouts. Related: [[cat-game-levels-v290]], [[cat-game-24frames]].
- v3.20–v3.22 (user feedback): stump hole made smaller. Interior follows the user's root-cave reference but as a FLAT 2D side view: the user said 'tất nhiên không có điểm tụ' (no vanishing point). The perspective version they rejected used their image directly. Floor DEN_FLOOR=150, keepsake DEN_OBJ=204, exit at left (DEN_EXIT=64). Glints are 4-point stars (starGlint).
- v3.23 (user): hollow narrowed to the middle half of the screen (DEN_L=82..DEN_R=240, black outside, root-framed lumpy walls), darker, more grain/knots/moss/ferns, smaller exit (DEN_EXIT=98, ~22px arch), keepsake DEN_OBJ=198. LV5 wire slide CSP5 95→70 (user: slower).
- v3.24 (user 'vẽ chi tiết hơn', 'phía trên hơi thu lại'): hollow tapers toward the top (tp(y) in Lx/Rx); added bark pores/lichen, beetle galleries, veined leaves, twigs, acorns, snail, bracket fungi, moss beards, animated spider.
- v3.25 (user 'thêm rễ cây chằng chịt', 'cả trên vách hang'): tangle() wandering roots across the hollow + braided roots/clawing roots along both side walls (phase 2, after the black mask).
- v3.26 (user): LV1 old tree-crown ledge removed (buildSecret skips 's' tiles when m.stump); stump ALWAYS visible (user: not pop-in) and moved to col 167 = end of the dandelion meadow (MEMS m1 stump:167, meadow flowers skip ±34px). v3.27: inside, the keepsake is only flashing star glints (no photo, no glow blob; user found the blob silly). v3.28 swipe also while sitting (swipeRows mode sit).
- v3.26 (user) E = paw swipe (24 frames, swipeRows/'@n' cat key, SWIPE_T .36s, swipeHit at 42%): flings props/litter, bursts bags ('bag' prop on LV6 + city litter), blows dandelions. Running into props no longer moves them (kickProp unused). No combat effect.
