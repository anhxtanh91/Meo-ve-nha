---
name: cat-game-v733-carp
description: v7.31-7.33 lotus pond (LV2): redrawn leaping carp, and the CÁ CHÉP RÁC mini-boss block (layout, mechanics, hooks)
metadata:
  type: project
---
- v7.31/7.32 (user 2026-12-01): small leaping carp = carpFrame(f,cb) procedural (24 frames x 5 curls), user asked it smaller (v7.32, CARP_W 30).
- v7.33 (user approved coordinator's design): mini-boss "CÁ CHÉP RÁC" mid-level. EXTC=36 cols inserted at old col 150 (EXTC_C) BEFORE stretch A; EXTA_C=150+EXTC, EXTB_C=187+EXTC+EXTA, EXT2=EXTC+EXTA+EXTB; XA2 maps old>=150 by +EXTC+EXTA. Pool CPGAP2=[EXTC_C+10,+27], arena cpA0()=(EXTC_C+8)*T width W; 5 big pads (cp:1,big:1 sink slowly; hold:1 keeps one under). Flags EXTC_C+3 / EXTA_C+1 (v7.38 dropped +31, too close).
- Intro (user script): cat on pad 2 → whirlpool sucks rubbish + middle pad, "!" , cat hops back, "?", carp bursts out of the vortex. Retry uses short 'introR'.
- Fight: leap(shadow) → strand ('st', cat stands on back via carpCollide2, E claws knot CP_KN), wave (tail rises), bite (bubbles, clamped over water), suck + spit rubbish. 3 knots → fr0..fr3 (loop round cat, joy leap, dive) → 'gone'; lock (cp2Cam + walls) until gone. CPD2 persists on respawn after the win.
- Art: carpBig(f,cb,open,cuts) ImageData, 136x72. Hooks: updCP2 in the LV2 update block, drawCP2Back before drawJumpers, drawCP2 after pads; BT_SUB[2]; roarMouth LV2.
- v7.34 (user: too hard): retry resumes fight without scene, cut knots kept (CPI2/CPC2, reset only before flag EXTC_C+3); pads float after intro, big pads 2.6s wobble; cpToss2 hops the cat to a safe pad/bank when the carp dives.
- v7.35 (user: dead corners): CPGAP2 end EXTC_C+25 so both sides have a bank inside the arena; pads at x0+pw*k/6; suck can't pull the cat off a bank.
- v7.36 (user): NO banks in the arena, water wall to wall (CPGAP2=[EXTC_C+8,+27]), 6 pads at pw*k/7, big pads under 1.1s; mid-fight fall respawns on the first pad (cpRsp2, also skips the respawn pit search).
- v7.37: fall after the 3rd knot = beaten (CPC2>=3 sets CPD2); 'wait' with cuts>=3 jumps to fr0.
- v8.1: pads hold (no wobble/sink, under→rise) during fr0..fr3.
- v8.2 (user): mini-boss is now a KOI (koiBig, kohaku white/red/sumi, veil fins), title CÁ KOI RÁC; 'st' flops/slaps.
