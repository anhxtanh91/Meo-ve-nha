---
name: cat-game-v825-polluters
description: v8.25 background polluter silhouettes — spray drones in the crow fields, litterers on the lotus pond bank (PR #373)
metadata:
  type: project
  modified: 2026-12-03T00:21:48.346Z
---
User ask 2026-12-03: crow fields (LV id 3) get far-background drones spraying pesticide, more the closer to the crow boss; lotus pond (LV id 2) gets silhouettes of people on the bank throwing trash into the pond.
- Code: polluteK(cxAt) (0 at 30% of level → 1 at ARENA_X), drawDrones3 (called after HILLS_SUN in drawBack3), drawLitter2/drawLitter2b (after POND_RAIN in drawBack2, fades with clearK). Per-slot parallax so nothing pops.
- CUT_TH boss2/boss3 recaptured. PR #373 merged 2026-12-03 (v8.25+v8.26 live).
- v8.26 (user): drawFishers2 = people sitting fishing on the pond bank in slots the litterers leave empty, all along the level, staying after the sky clears. LV_TH '2' recaptured.
Related: [[cat-game-thumbnails]], [[cat-game-v80-frog]].
- v8.27 (user "thiết kế lại icon các boss", PR #374 merged 2026-12-03): boss/sub-boss bar icons are now 32px round badges (×3 PNGs in const BADGE) cut from each boss's in-game sprite; generator script lived in the session scratchpad (ic/badge.py, crop boxes per boss). #bossIcon CSS enlarged to 7.6cqw overlapping the bar.
