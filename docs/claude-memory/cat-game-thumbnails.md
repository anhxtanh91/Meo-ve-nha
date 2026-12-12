---
name: cat-game-thumbnails
description: User rule (2026-12-01): after any visual change, re-check and recapture the menu thumbnails (CUT_TH cutscenes 160x88, LV_TH levels 320x176)
metadata:
  type: feedback
---
User (2026-12-01, after the frog/willow redraws): "check kỹ những thay đổi, để ý cả thumbnail".
**Why:** the album/cutscene menu and level select show baked webp thumbnails; they kept showing the old frog and old trees.
**How to apply:** whenever a level's look, a boss or a cutscene changes, recapture the affected thumbs in the same release. Capture with mainCtx.canvas.toDataURL (no DOM UI) via replayArena(id,false|true) for CUT_TH.bossN/outN, or gameplay for LV_TH[id]; resize to 160x88 (cuts) or keep 320x176 (levels), webp q80, replace in index.html. v8.9 redid CUT_TH.boss2, CUT_TH.out2, LV_TH['2']. See [[cat-game-v80-frog]].
