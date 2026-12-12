---
name: cat-game-levels-v290
description: Cat game ("Home") level rules and code landmarks from v290 on (city cables/chimneys, LV4 lake)
metadata:
  type: project
---
Continues [[cat-game-level-features]].
- v290 LV5: EXT5=56; cable (EXT5_C+19 → +45) carries BIRDS5 pigeons (hop over, they fly off; hit = 1 heart). drainSpots5 only for the 5 old roofs.
- v292 LV5 (user): EXT5=161 = 4 units (UNIT5=37: low roof+chimney at right edge, high roof row4, cable CABLES5[k] with pigeons) + final roof. Chimneys random on/off (chimOn5), also on old roofs 50/86/124/168/205 (user wants them mixed into old map). Slow-mo SLOW5 (frame dt scaled, DT5) + "NHẢY!" hint only at the FIRST pigeon of each wire (user). HANG12 cat hang pose, flip on hop. Secret ledges: user OK with old or new positions.
- v293 (user "sửa hết lại map cũ"): user then OK'd reworking the old city: tall rooftops [53-57],[89-93],[127-131],[171-175] row 4 beside old chimneys 50/86/124/168 (chimney at 205 dropped). So the "keep old maps" rule is relaxed when the user explicitly asks.
- v295 LV5: chimney rule = the tall roof opposite must be >=64px above the chimney roof (normal jump max ~52px, JV=-318 G=980), only the plume reaches it. Pigeons 2-3 per cable ~110px apart; slow-mo .15 from 110px.
- v301 LV4 (user): map EXTENDED EXT4=40 at EXT4_C=209 (X4 shifts old cols>=209). LAKE4 16-tile lake; TREES4[2] big burning tree (wait 3.4s burn → falls as bridge); drown = heart + respawn at flag 210; chase wall holds at shore (lakeWait4). Lake drawn after drawFore.
- v294 LV5: cat SLIDES ON TOP of the cable (SLIDE12f/HOP12f). A roof with a chimney never has a drain spout. v297: hop on the wire is always full height (tap no longer cuts it), 3 pigeons/cable ~100px apart, CSP5=130. v298: catFrameKey 'walk' case (ending walk legs were frozen).
- v303/v304 LV2 pond (user): koi stretch REMOVED (EXT2=24, WHGAP2=[EXT2_C+6,+19]); whirl = 4 wh rafts 50px apart that never sink under the cat, only at the vortex, respawn +200. Ground lightning BOLT2 (1.25s charge glow/sparks/ring → strike, 1 heart). Rain clouds = stormCloud metaball domes + DECK2 lobes + SCUD2 (user flagged flat-cut cloud tops as a bug).
- v308 LV4 (user): lake now 8 tiles → EXT4=32, LAKE4=[EXT4_C+8,EXT4_C+15]; water drawn from GROUND_Y+1 and reflects the burning forest (REFL4 row-copy). "hồ" in this project = the fire-forest lake with the bridge tree; v306 mistakenly shrank the pond whirl and was reverted.
- v308 LV2 (user): EXT2=46, second whirlpool WH2GAP2=[EXT2_C+28,+41], vortex in the MIDDLE; 3 wh:2 rafts per side drift in at 12px/s (d.dir), respawn ∓84.
- v3.4 (sw v313) LV4 lake (user): fire speed NEVER changes at the lake; big tree TREES4[2] {wait:1,far:340}, crack .35s, fall 1.3s, timed so the fall is on screen for a full-speed cat and lands ~60px before the shore. User wants to SEE the tree fall.
- v3.5 LV4 (user): no small monsters (beetles/flyers) at or around the campsite: camp4() excludes cols 92–132 in resetLevel.
- v3.6 (sw v315) LV2 (user): extension split into stretch A (EXTA=22 at old col 187, whirl 1 BEFORE the log over the rubbish pond; old cols>=187 shift via XA2, TRASH_GAP=[222,235]) and stretch B (EXTB=24 at EXTB_C=236, mid-vortex whirl 2). EXT2 total 46. Lightning every 3–7s.
- v3.7 (sw v316) LV2 (user: both whirls BEFORE the rubbish-pond log): stretch A at old col 150 (EXTA=22, left-flow whirl WHGAP2=[154,167]), stretch B at old col 187 (EXTB_C=209, mid whirl [215,228]); XA2 maps old→new cols; TRASH_GAP=[246,259].
