---
name: cat-game-v80-frog
description: v8.0 frog boss (LV2) phase 2 redesign, the toxic-gas balloon frog with slime mounds
metadata:
  type: project
---
Continues [[cat-game-frog-boss]] (phase 1 tongue and the ending are unchanged).
- v8.0 (2026-12-01, user picked): phase 2 replaced (old dive/bubble/bite too close to the carp). Frog gulps gas, floats (FB_FLY=94), spits 3 slime blobs (ring+! warning) that set into floating mounds (b.domes, FB_DOME 7.5s, in fbPlats); then sags (FB_SAG=122, g_sag) and the cat pounces from a mound; g_hit balloon zip, g_drop; hits>=6 → e_cough. States g_up/g_gulp/g_rise/g_fly/g_tell/g_sagT/g_sag/g_up2/g_hit/g_drop.
- v8.2: blobs lobbed at the cat's body from a side offset (hit in flight); balloon frog = frogBalloonP rig 76x76, balF(k,i) strips fly/tell/spit/sag/zip/gulp, drawn at b.y-64 (mouth b.x+dir*21,b.y-29).
- v8.3 (user: redesign realistic): bigFrogP rewritten as side-on bullfrog (own X/Y with pivot ox=26,oy=44, ground y=44; one gold eye with horizontal pupil, eardrum, Z-folded banded hind leg). Same params/strips.
- v8.5 (user sent 2 reference pictures: sitting toad + gas-balloon toad): both traced on the image pixel grid (period ~11.47px) and downscaled (sit 1/2 → FRA 60x43, balloon 2/3 → FRB 63x61), palette FRP. bigFrogP/frogBalloonP now move layers of the traced art (leg, hand, head, jaw masks) + drawn eye/mouth/sac/crown, outline pass, nearest squash. Sit frame 76x50 drawn at b.x-38,b.y-48; frog h 38, hw 16; mouth b.y-33 (balloon b.y-43). Trace scripts in scratchpad /tmp/claude-0/fr.
- v8.4 (2026-12-01, user: dog-boss fire lag): flame()/sp4Tongue draw colour runs, glow() uses cached sprites, disc() r>=5 stamps cached sprite, stamp() helper for static pixel groups, drawPost reads the frame back once. Draw calls halved.
- v8.6: user asked to remove the frog's crown (no crown on sit or balloon frog).
- v8.7: LV2 pond background willows (WILLOW) = user's weeping-willow picture traced (WIL_ART 130x131, WIL_PAL 24 colours) + its mirror.
- v8.8: willow strands sway (wilFrame(i,f), 24 frames, leaf pixels = green>red shifted per row, trunk fixed).
- v8.10: jump leg drawn procedurally (lg>.12 → thigh/shin/foot segments); mounds now form on open water; with the cat on the bank spits 2-3 aim into the water by the bank.
- v8.11: belly wobble param bel (crouch/launch/air/land); refills for hand/leg holes (user flagged belly hole + hip gap).
- v8.13 (user): jump = front legs reach out ahead (procedural arm when arm>.5, ady = hand height), belly tucks in the air; landing tilt param lifts the rear so the front hands touch first, then belly + hind legs slam.
- v8.14: koi net cut in slow motion (CP2.slo feeds slow5Upd target .25), slash/rope/patch/ring fx (CP2.fx), net slides off (koiBig cuts<0 = net only), heart bubble. Spider drag seals the whole sky: SP4.shr + sp4ShroudCv drawn behind the tree layers.
- User 2026-12-01: complained about token waste — keep tool output small, avoid huge greps/prints.
- v8.15: user sent leap + landing pictures → traced FRJ (71x48) / FRL (69x47), frogImgP(art,{sx,sy,rot,dy}) → 96x64 frames with ox/oy (draw uses fr.ox/oy); BF.air = pictures, BF.land first quarter = FRL. Red eye ring recoloured dark to match the sitting frog. Tracer: /tmp/claude-0/fj/tr.py (period 22.94 = 2 cells).
- v8.20 lesson: LV2 'two colours' in the bushes = hard edge of the decay multiply rect at y=100 (now a gradient). Zoom into the pinned spot before guessing.
