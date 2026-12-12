---
name: cat-game-v60-spider
description: v6.0 LV4 night forest: old-forest section + giant spider sub-boss before the campsite (layout, mechanics, hooks)
metadata:
  type: project
---
- v6.0 (2026-11-30, user spec): LV4 gets EXTS4=56 new cols at SP4_C=101 (right after the ravine branch, before the campsite). X4 maps old cols >=101 by +EXTS4 (>=209 also +EXT4); FIRE_C=117+EXTS4; foreground fireX=(116+EXTS4)*T; LV4 momZone hardcoded (old+EXTS4*T).
- v6.6 (user: spider too close to the start): EXTP4=40 new cols at old col 101 (sp4Pre) BEFORE the spider block; SP4_C=101+EXTP4; all later shifts use SH4=EXTS4+EXTP4 (X4 maps old cols >=101 by +SH4). v6.4 spiderlings redesigned (sp4Kid), roaming ones stand on groundY. v6.5 fix: web re-drop paused during 'rise'.
- v6.7-6.9 (user): spider redrawn (sp4ShadeEll body, 3-seg hairy legs, palps, breathing). Six anchors = the web's six corners (SP4_ANC). Phase-2 'drag' scene (~12 s, cat waits): spider reels a leaf branch + plastic bag over the moon (SP4_MX/MY, S.cov). Beaten: cover falls, fireflies back at once, 'out' then 'wake2' then flee. Lights: fixed beam dir (dh hanging, dd fallen), sp4InBeam hit test, cooldown SP4_LCD=4.5. Claw bars clawBar() on anchors and greenhouse latches. Spiderlings leap.
- v7.0 (user): the old-forest backdrop covers ALL of LV4 (sp4Fade=1, moon x via sp4MoonX); drawSP4Fire burns it in the fire stretch (fireAt). Web full-screen, SP4_ANC includes two floor corners (50,132),(270,132). LV3/LV6 rats: walkStep stores e.wv; idle frames when wv=0 (user: rats ran in place).
- v7.1 SP4_ANC = symmetric hexagon [[100,36],[220,36],[284,84],[220,132],[100,132],[36,84]]. v7.2 moon drawn right after the sky (behind trunks; user: moon peeks from behind trees); drawSP4Fire uses sp4Tongue pixel flames, bark cracks, embers, smoke plumes.
- Section: entrance s0-11, arena s12-31 (cam lock, silk walls), exit walk to the campsite. Ledges ('s', drawn as branches) SP4_LED rows 7/5/3 (kept below the boss bar). Root mounds SP4_MND. Webs + spiderlings thicken toward the arena (sp4WebK) and thin out after it; the old-forest backdrop fades in from spX(-24).
- Spider "NHỆN RỪNG KHỔNG LỒ": phase 1 on the bg web: pendulum drop, razor web (white = stuck, mash jump; neon = cut). Claw 3 anchor knots (2 swipes each) → the web falls → 2.5 s on its back → stomp. Phase 2: darkness (sp4Dark mixes the LV4 night lighting; fireflies/eyes hidden, 2 fireflies stay), ambush lunge across the screen, cocoons hatch spiderlings after 3 s; claw a lantern/torch near the hanging spider (fallen ones can be flicked again) → blind; 3 blinds → it flees. Health bar via subBar (spiderIcon), 4 steps.
- Hooks: updSP4/updSP4Decor in the play update; drawSP4Back in drawBack; drawSP4 after drawGH3; drawSP4Over after drawGH3Over; sp4Lights/sp4Glow inside drawNight. SPD4 = done (lastCheck past spX(33)).
- Related: [[cat-game-v50-greenhouse]].
- v7.3: drawBossTitle (BT_MAIN/BT_SUB, after drawBossWarn) = shared name card for every boss + mini-boss, first time its bar shows per level (user: all bosses need the intro card). LV4 keepsake m4 now stump:105 (hollow stump + den like LV1, user). v7.4 its own art stumpArt4 (user: should differ from LV1).
- v7.5 (user): boss roar when the name card shows (ROAR var, roarStart/updRoar); v7.6 no sound-wave rings.
- v7.7-7.9 (user bug reports): sp4Reach(a,dx) claw reach; claw bars always shown; SP4_LED row-5 branches shortened to 14-16 / 27-29; phase-2 darkness mix .6; ready lanterns framed + E prompt + recharge bar; spiderlings leap up on silk to the branches.
- v7.10: lamps drawn rotated to sp4Dir (sp4LampArt/sp4DrawLamp, also above the dark); S.stuck auto-releases (2.4 s ground / 1.6 s air); spiderlings drawn in drawSP4Over (in front of the foreground).
- v7.13-7.15 (user): unlit lamps blink (sp4Blink), no corner frame; 7 lamps with distinct directions (2 floor camp lamps start 'down'). EXTW4=56 walk after the spider (WK4_C, sp4Walk) is part of SH4. A checkpoint flag must never sit over a pit (v7.14 bug).
- v7.23-7.24 (user): beaten spider: cat stays locked in the arena until the spider is gone (v7.23 release was reverted on request); spider set z=0 on landing so the flee is drawn on the front layer (it flickered behind trunks on the dark back layer).
- v7.25 (user): EVERY boss/mini-boss keeps the cat locked until it is gone (worm MB6 right wall holds during 'ram' until 'done').
