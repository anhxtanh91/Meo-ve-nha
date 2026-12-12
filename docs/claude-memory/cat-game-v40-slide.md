---
name: cat-game-v40-slide
description: v4.0/v4.1 dump level (LV6): rubbish slide scene + giant earthworm mini-boss inserted after the turtle lake; user's "double length + mini-bosses" goal
metadata:
  type: project
  modified: 2026-11-30T07:43:26.861Z
---
- User goal (2026-11-30): every level twice as long/wide, each with a mini-boss (boss phụ). Only the dump done so far; user said the other levels wait until they think them through ("các map còn lại đợi tôi nghĩ tiếp").
- v4.0 (PR #285): EXTS6=54 cols inserted at SL6_C=135 (old col 134 = end of ridge after the lake); `X6(c)` maps old cols >=135. EXT6_C is now 218+EXTS6; COLS/GOAL add EXTS6.
- Slide: trigger at SL6_C+5 (hole cols SL6_C+4..+9 become pit). Own scene like den1: `SL6` state, updSlide6/drawSlide6, strips sheared with ctx.transform(1,K,...) (slope K=.36). ~20 s; SL6_OBS junk by slope distance, SL6_ROLL drums/tyres by scroll distance (timed to arrive between obstacles; a bot clears it). v4.2 (user): no cliff/lip any more — phase 'flat' eases K to 0 onto ground, 'roll' tumbles the cat (HOP12f ball) into the bag pile at S.pu, 'bury' dust burst → finishSlide6 puts cat at SL6_PILE in the world, LAND6 pops it out.
- Mini-boss (user chose, v4.1 PR #286): "GIUN ĐẤT KHỔNG LỒ" giant rubbish-eating earthworm (replaced the v4.0 Kỳ Đà lizard). MB6 in arena SL6_C+22..+42 (camera locked, walls mbWall6). Ground heaves under cat (rumble) → leaps out in an arc (wgArc) and dives; every 3rd move surfaces by a wall, eats rubbish (pulls cat), spits 3 trash balls, then lies groggy → stomp head. 3 hp; then eats through the right wall. Body = WG_N discs from wgBody, drawn in drawMB6Over after the foreground strip.
- v4.2 (user): cat on the slope uses the city cable poses (SLIDE12f rotated by atan K, HOP12f roll on hop); junk drawn upright (never sheared), bottom clipped into the slope.
- Flags added at SL6_C+1, +14, +44. Gotcha: a function name clashed (wallArt6 already existed) — check for duplicate function names when adding code.
- v4.4 (PR #289, user): slide run-out cross-fades into the real world (slWorld6 renders drawWorld offscreen by swapping ctx); hole refilled as ground, SL6_FOOT embankment blocks walking back; 12 junk pieces in runs of 2-3; worm pull 84px/s; finale lsink→lrum→ram charges and bursts the right wall (wallBurst6, 'art' chunks in BURST6).
- Related: [[cat-game-levels-v290]], [[cat-game-v339-pond-dig]], [[cat-game-versioning]].
