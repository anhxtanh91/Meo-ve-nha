---
name: cat-game-level-features
description: Per-level gameplay features added 2026-11-29 (secret keepsakes, machines, koi, squirrels, city cable…) and the user's "keep the old maps" rule
metadata:
  type: project
---
Related: [[cat-game-deploy]], [[cat-game-rat-king]].
- RULE (user, 2026-11-29): keep existing maps exactly; new mechanics are ADDED on top (no terrain rework). Hooks: collides chained after moveY in updPlayer (…koiCollide2();city5Collide()), updates after updMoment (updSecret, updMachines6, updTrees4, updPond2, updSq1), draws after drawTiles (drawSecret…drawCity5Extra). Globals used by resetLevel must be `var` (TDZ bit us with SC3).
- v272 secret ledges + keepsakes: MEMS, 's' one-way tiles, localStorage 'meo-ve-nha-mem', Album shelf "Kỷ vật". LV1 item = photo of girl covering her face with a black cat; frog pond item = broken old fishing rod (user-specified).
- v275 LV6: LINE6 raised conveyor (cols 170–194, y=56) over the sliding ridge, 6 rams in a rolling wave, trash pressed into bales (replaced v273's separate belts/presses per user "kết hợp").
- v274/v276 LV4: darker night, guide fireflies FF4 (user wanted wider/brighter light), TREES4 burning trees fall across pits at cols 168/201 as walkable logs.
- v276 LV2: KOI2 big koi platforms (gaps 79–88, 103–116), WHIRL2 whirlpool drags rafts in gap 176–186.
- v277→v279 LV1: squirrels (SQB) sit in the parallax BIGTREE crowns (drawBgSq1 in the bg pass), throw chestnuts, and are unbeatable (user). 12-frame idle/throw.
- Testing gotcha: update/render errors are caught by reportErr (console.error "[Meo]"), not pageerror; sane.js now counts those too.
- v278 LV5: CHIM5 chimney updrafts, CABLE5 lantern zipline roof 124→157.
- v280–v281 (2026-11-29): LV1 squirrels hide behind leaves (hide/out/look/throw/in); appear randomly (SQB[k].has 50%, re-rolled off-screen). Photo keepsake m1 = girl's face faded IN the photo (not her covering it); LV1 ledge drawn as a tall tree crown (makePlatTree).
- RULE refined (user 2026-11-29): "thêm vào" = EXTEND the map: keep old layout and insert NEW columns holding the feature (applies to all levels). v283 LV6: EXT6=32 cols inserted at col 218 (COLS 250+EXT6, GOAL/yard shifted), LINE6 there over a pit; presses packed 36px (v287), rusty textures rustCan6 (v285).
- v284 LV4 fireflies = 9-fly swarm following the cat, scatter on ffGone4. v286 thicker burning logs.
- Keepsakes now: m1 photo, m6 broken plate (dump), m3 black feather (fields), m4 red yarn, m2 broken rod (pond), m5 toy mouse (city). v287 Album: tap keepsake → memBigArt(id) detailed 960x540 painting via #memBig in #pic1w.
- v288 LV2: EXT2=38 at col 214 (KOIGAP2/WHGAP2 in GAPS2; decayAt LV2 keeps old curve). v289 LV5: EXT5=44 at col 206 (X5 shifts CITY_BLD/plats/lamps/neon; 3 new roofs appended to CITY_ROOFS; CHIM5 + CABLE5 only in new stretch). MEMS have desc captions shown in Album view.
- v290+ notes continue in [[cat-game-levels-v290]].
