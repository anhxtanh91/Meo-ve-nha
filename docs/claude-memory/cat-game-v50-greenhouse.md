---
name: cat-game-v50-greenhouse
description: LV3 fields: rice patch + greenhouse block (moved mid-level v5.5), UV climbs, carnivorous flower mini-boss; mini-boss health bar helper
metadata:
  type: project
  modified: 2026-11-30T09:21:54.756Z
---
- v5.0 (2026-11-30): greenhouse + flower sub-boss. v5.5 (user): the block moved to the MIDDLE of the level, before the banyan: inserted at old col GI3=156 = 24 cols of rice patch (sparrow moment) then the greenhouse at GH3_C=GI3+24. EXTG3=24+141. Banyan block EXT3_C=213+EXTG3. X3 maps old cols (>=213 by +EXT3+EXTG3, >=156 by +EXTG3); XB3 maps the fly list (banyan-block cols 213-252 by +EXTG3). ghg(n)=(GH3_C+n)*T.
- Greenhouse layout (g offsets, v5.6): mist zone g6-115 (4 s spray/3 s rest), covers: pots g12,g33,g112, pipes g22,g42, rack shelves (ghShelfY3). Four UV climbs (GH_TOW3/GH_GATE3), later ones longer/harder (user v5.6). UV lamps stay on GH_UV3=7.5 s, then the vines grow back (v5.4). Back-wall vines (ghVineBk3) twitch and shrink under UV (v5.6). Arena GH_A3=118 to g138 (exit door).
- Flower sub-boss "HOA ĂN THỊT ĐỘT BIẾN": the plant overgrows the whole room (v5.3). Claw 3 roof latches.
- User 2026-11-30: removed all how-to hint lines (no instruction text in fights). Boss names and the E-key prompts stay.
- v6.1 (user): new plant intro: cat hops on the left workbench, knocks bottles onto seedlings, vine coils the central column, back glass cracks as branches spread, roar, poison gas. Two workbenches GH_TB3 (arena-local 64-108, 212-256, one-way top). New attack 'g' poison gas every 4th attack: only safe under a workbench. Middle latch reachable (core contact skips the top scaffold).
- v6.2: level select is a thumbnail grid (LV_TH screenshots).
- Mini-bosses (worm, flower, spider) use the HTML boss bar via subBar(on,iconFn,frac).
- Related: [[cat-game-v40-slide]].
- v7.17 (user): LV3 old cols 92-113 cut (CUT3=22, K3 maps old cols <156; GI3=156-CUT3; X3/XB3/BANYAN3/nest subtract CUT3). Scarecrow shoulder wire = 3 E swipes. Fire engulfs the scarecrow after the rescue (SC3.eng). Beaten plant retracts by playing the growth backwards (ghKeff3).
- v7.20 (user: UV climbs too tight): GH_UV3=12 s; v7.22: a lit UV lamp pauses only the sprayers from its switch rack to its gate (ghPaused3), restart via warning; (v7.21 user: gates grow back behind the cat, no perm on pass); sprayer warn 1.4 s, gas wind-up GH_GW3=2.4 s with glowing glands. User wants a visible warning before every hazard.
- v8.69 (user 2026-12-05, PR #397): vine whips telegraph ~1 s (GH_WH3/GH_WV3) with red danger lane/column; latches GH_LAT3 {dx,sy} at three heights (stand rows 3/5/4) with separate climbs, new GH_SCAF3 (no centre row-3 bar); sunbeams per open pane + steam (b.smk) and strong shafts/glow after collapse to show light burning the plant.
