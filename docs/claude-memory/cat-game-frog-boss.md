---
name: cat-game-frog-boss
description: Frog boss (LV id2 pond) v220 redesign: phases, mechanics, ending and code landmarks
metadata:
  type: project
  modified: 2026-11-28T18:28:46.082Z
---
Related: [[cat-game-rat-king]], [[cat-game-cutscenes]].
- v220 (2026-11-28, PR #132): the user approved this design. Keep the intro where a normal frog mutates into the boss; no hints; slow cutscenes.
- Phase 1: the frog sits on a lotus leaf (LEAF_C=160) and the cat uses trash rafts (RAFT_C=[104,222]).
  - Tongue lick (tell, then lick). On a miss the tongue sticks (state 'stuck', 3.4s) and the cat can walk up it (p.onTongue) to stomp the head.
  - Belly flop sends waves (flopC/J/L).
  - 3 hits tear the leaf, then oil spreads.
- Phase 2: the frog hides underwater (p2hide). Bubbles (bub) warn where it will snap; every third surfacing it spits slime instead.
  - If it bites a floating item (FB_ITEMS) it chokes, and the cat can stomp. hits>=6 ends the fight.
- Ending states: e_cough, e_eggs, e_go, e_claw, e_hatch, e_see, e_leave, gone.
  - The eggs sit at EGG_X=76 by the left bank, under netting plus a six-pack ring.
  - The cat claws the net 3 times, then 7 tadpoles follow the frog.
- Test scripts live in /tmp/claude-0/s: ff.js runs the full fight, fe.js jumps straight to the ending.
- v221 (2026-11-29, PR #133): user asked for more frames/detail on frog moves and attacks. Rig bigFrogP(o) (56x46, art shifted +4,+7, drawn at b.x-28,b.y-44) → BF strips idle/blink/tell/crouch/launch/air/land/open/tug/hurt/daze/choke/cough/swim; fbFrame(b) maps state+timer to frame; b.lt landing timer. BIGFROG kept as aliases for the intro.
- v222 (PR #134): user rule "tối thiểu 12 frame mỗi hành động" — every BF strip has ≥12 frames (likely applies to all boss animations going forward).
- v223 (2026-11-29, PR #135): LV5 alley downpipes DRAIN5 = 9 straight vertical pipes (pairs per roof, half-cycle offset); dog phase-2 kick now 3 burning clods in arcs (b.waves = ballistic clods); LV2 ending sprout drawn in front (after drawFrogFront) at cat.x-15.
- User feedback 2026-11-29: too many bosses use "charge/lunge then get stunned" ("lao rồi choáng") — avoid that pattern in new boss designs. Dog boss redesign proposed (smoke hide-and-pounce, swinging log run-up, guiding dog away from falling tree); awaiting user's pick.
- v225 (PR #137): per user's sketch, LV5 downpipes run straight down the side walls of CITY_BLD buildings beside each roof (drainSpots5(), 10 pipes, d.oy outlet, stream falls to screen bottom past roof edge). No fake back walls.
- v226 (PR #138): user rule: pipes must be attached to a building, never hanging from the sky; no need for both edges. drainSpots5: per roof, old roof drain comes down right building's wall (d.wx) + short arm over roof; plus a pipe on left building ending 40px above its balcony nearest the roof, pouring onto it (gy=balcony top).
- v227 (PR #139): user wants pipes STRAIGHT, never bent. Roof drains = vertical pipe at roof edge x=(r1+1)*T-5 with clamps reaching the right building wall (d.wx).
- v228 (PR #140): bldExt5 widens buildings right of a roof so their wall reaches the roof-edge pipe (no clamps). drawCityLights5 (bg layer k=.14): towers w/ flickering lit windows, rooftop billboard PHỞ/CÀ PHÊ/SỮA, KARAOKE vertical neon, lit flats. vnText font has no F/J/Q/W/Z.
- v229 (PR #141): user found rooftop billboard + neon letter signs ugly — removed; keep only towers/flats with lit windows in LV5 bg. Don't add rooftop LED/neon text signs again.
- v230 (PR #142): LV5 upgrade per user: rooftop neon word signs on steel lattice frames on each CITY_ROOF (SIGNS5, neonLetter5 2x vnText tubes, signLit5 flicker, light pools) — user WANTS these on the playable roofs (but not as far-bg billboards). Also drawWet5 (near rain, splashes, roof puddles, balcony drips after light pass), TV flicker windows, bolt5 distant lightning.
- v231 (PR #143): user tired of constant rain in LV5 → rain/splash/drips/lightning removed; fog banks, smog, dust motes, rooftop steam instead. Neon letters 4x scale (2x previous).
- v232 (PR #144): LV5 litter5 (buildLitter5 in reset5, updLitter5 rolls cans/bottles when cat runs through, drawLitter5 after light pass in drawWet5) + 7 blowing paper/bags. User liked v231 fog/neon ("Ngon luôn").
- v233 (PR #145): user asked for litter "chi tiết hơn, sinh động": drawLitter5 rewritten with contact shadows, can labels/glints that turn as cans roll, wind-breathing bags with flies, flapping foam-box lids, lifting paper/newspaper corners.
- v234 (PR #146): drawLitter5 now in world pass after drawDeco5 (behind cat/walkers/foreground; user saw litter in front) + light pools per litter item. User: wind too strong → windNow() ×0.45 in LV5, blowing litter speed 7+7s+12w px/s, slower bob/flap.
- v235 (PR #147): user liked interacting with cans, wants similar interactions on all levels, but rolling must be realistic/slow. Shared prop physics PROPK/stepProp/kickProp (mass, rolling friction, spin=dist/r, falls off ledges, bounce; pond: splash). props per level via buildProps() (wrapper resetLevel→resetLevel0+buildProps; `var props` because resetLevel runs on load): LV1 apples/pebbles, LV6 cans/bottles, LV3 corn/pebbles, LV4 pine cones/pebbles, LV2 pebbles/bottles. Dandelions (dands, seeds) on LV1/LV3. LV5 litter5 cans/bottles use stepProp.
- v236 (PR #148): user wanted more interactions → buildLife/updLife/drawLife (resetLevel also calls buildLife): tufts (grass/wheat/cattails bend + spring back), birds peck & flush when cat near (not LV4; pigeons on LV5 roofs), leaf piles burst into fluttering leaves (LV4 mostly, LV1/LV3 few), LV5 roof puddles splash under paws.
- v237 (PR #149): LV1 dandelion meadow (user's screenshot = third flag, col 158): ~124 field dandelions cols 143–170 (pit at 140–142); touching one triggers a wave (fz delay by distance) so the whole field blows; seeds rise (s.up) then drift; regrow 40s. blowDand(). Don't use top-level const/let referenced by buildProps/buildLife (resetLevel runs on load → TDZ).
- v238 (PR #150): user: meadow should blow "đi tới đâu bay tới đó" — no whole-field wave; each field dandelion bursts only when the cat reaches it (trail).
- v241 (PR #153): frog intro darkness rect oversized (shake showed lit edges). Asked user which "area before doesn't match the arena" they meant (bank hard cut vs props appearing only at fight start) — awaiting screenshot.
- v242 (PR #154): user: arena rafts + torn lily halves sink like normal pads but hold longer & rise faster. b.sk states per plat (r0,r1,h0,h1) in fbPlats/updFbSink: wobble 1.7s, sink .55, under 1.3s, rise .5s; q.gone skips collision; calm (intro/e_*) floats all back. Whole frog leaf doesn't sink.
- v243 (PR #155): the "mismatch" was arena props appearing only at fight start; drawFrogPreview(cx) draws rafts/leaf/netted eggs via FROG_STUB (resting newFrogBoss) while boss is null.
- v244 (PR #156): LV2 tipped drum slick never hangs off a ledge (faces flat side or pours down the edge).
- v245 (PR #157): user: when one arena platform sinks, the sunk one rises (see-saw); under-water fallback 3.5s.
- v246 (PR #158): LV2 bank rain puddles pud2 (buildLife/drawLife, splash). User: city wind one direction & slow → windNow() LV5 constant .24 (v247: .15 was too slow), laundry flutters one way slowly, blowing litter slower.
- v248 (PR #160): five "beautiful moments" (user-approved) via buildMoment/updMoment/drawMoment/drawMomentLate/momLights, zone = momZone (longest flat run; LV6 min 5 cols; LV5 = CITY_ROOFS[2]): LV6 butterflies on bottles + light rays, LV3 rice + silhouette sparrows, LV4 firefly clearing (light pools in drawNight), LV2 lotus blooms + dragonflies, LV5 rooftop pigeons + feathers. All react only near the cat.
- v254 (PR #166): LV4 soft fire chase starts right after the campsite ignition (wall from the screen's left edge, chase4.soft until CH4_START). Fireflies scatter and vanish at ignition (ffGone4).
- v255 (PR #167): the boss warning WARN_T is now 3s (user).
