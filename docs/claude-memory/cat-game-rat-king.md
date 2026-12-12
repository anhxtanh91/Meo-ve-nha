---
name: cat-game-rat-king
description: Rat King (LV6 junkyard boss) v215–v217 animation/cutscene design and code landmarks
metadata:
  type: project
  modified: 2026-11-28T17:37:28.972Z
---
Follows [[cat-game-cutscenes]] and [[cat-game-boss-anim]].
- The user wants the Rat King fight with NO hints, and its cutscenes slow and clear.
- v217 (2026-11-29), following the user's request for more frames and detail:
  - Rig: RH=60/RGND=57, which adds headroom for rearing.
  - New sprite sets: RAT6.climb (_dy=10), RAT6.flail, and RAT6.heave (41 frames blended from ratKey6 keys by ratHeaveP(u); paw at s._px/_py; ratPt6 converts to world).
  - States drive the sprite through b.spr and the held item through b.hold.
  - Climb sub-phases (b.cph): turn, hop, up, slip, up2, walk, turnT, then yelp.
  - Kick: a heave cycle digs out a tyre and hurls it.
  - Toss: buck, lift, wind, hurl; the cat spins in the air (p.spin), bounces and skids.
  - Collapse runs 4.9s: cracks CR6, then columns slump by mtnColK6, and the rat flails then lies dazed.
  - Intro burst uses heap tiles (heapTiles6), junk6 and dust6 (dithered dustSpr6).
  - e_crash runs about 9s: babies come out, the right wall (wallArt6) leans and topples (b.slab), a mound appears at MOUND6=270, tails appear.
  - drawRat6Over runs after drawFore so babies and dust stay visible; the boss aura is off in e_* states.
- Still pending: the user's Rat King painting, to go after the king leads the babies away and before the cat sleeps.
- v218: the boss update resets p.idleT in intro/toss/collapse/e_*/gone, after the user reported the cat dozing off mid-cutscene. Crow arena (LV3) gained 2 extra straw springboards, HAY3=[62,258] with hayWob3; they bounce in phase 2 only.
- v239 (2026-11-29, PR #151): user asked to redo the dig-tyre-throw. kick cycle D=3.1s: u<.36 dig (RAT6.dig now 12 frames, spray, b.dig buried tyre emerging, clipped at surface), .36–.48 wrench/pop, .48–.66 heave, .66–.8 wind-up, release at .8 (vy -95). drawTyre6(X,Y,rot,clipY,sq) draws tyre everywhere. b.dig reset in go().
- v240 (PR #152): user: hind legs floated while digging. Rig ground-aligns to lowest point (front paws dug in), so hip y must be lowered (dig hip 27, heave keys 0/1 hip 29/30, key5 hip 27) with near-upright hind legs.
- v249 (PR #161): user asked to remove the pre-fight heap at the clearing's left edge. The left wall (WALL6L) and sewer pipe (PIPE6) are now hidden while boss is null, and heave up over 1.4s (b.wT0) once the rat appears. 
- v250 (PR #162): user wanted that left heap prettier/natural. Now heapArt6L() + drawPipe6() culvert.
- v252 added detailed junk to ALL LV6 heaps; user said it looked ugly and v253 (PR #165) reverted it. Only the v250 left heap is detailed.
- v256 (PR #168): left heap visible from the start again; right wall = heapArt6L(1) (mirrored variant); the cat is frozen during climb and first yelp (b.frz); reaching the heap top (onTop6) triggers the toss as a hit; the toss uses p.safe, no damage or blink.
- v257–v258: the left heap has a left flank (OX=24). The intro heap RAT_HEAP and mountain mtnArt6 are painted by junkHeap6(). Landing on the king from above always triggers the toss. Only the bus ride (LV1 cut/arrive) and the LV5 city opening are skippable at level start (user).
- v259–v260: RAT_HEAP has a rounded dome top (user: not spiky). onTop6 fires at the slope shoulder (arena x>232, on the slope surface).
- v261: removed the col-224 baby rat (butterfly yard). v262: the kick cycle D is now 2.1s (was 3.1s), and the dig frames play at 22fps (user: faster).
- v263: the user asked for faster still. D=1.5s, dig at 28fps, the top pause is max(.5,1.1-p1*.2).
- v8.23 (2026-12-02, PR #371): ROOT CAUSE of 'dig/throw look unchanged': drawRatBoss0's final `else spr=fr(A.run,...)` overwrote b.spr for every state since v7.13, so only the run cycle ever showed. Fixed to `else if(!spr)`. Always render in-game frames (scratchpad rk/shot.js steps update() manually; set ROAR=null) before claiming a pose change.
