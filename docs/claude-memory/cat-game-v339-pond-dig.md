---
name: cat-game-v339-pond-dig
description: v3.39–v3.40 cat game: pond drums/whirlpool/frog painting (pic2), dump dig spot for keepsake m6
metadata:
  type: project
  modified: 2026-11-30T03:11:51.458Z
---
- v3.39 (2026-11-30): pond rafts are single fat rusty chemical drums (RAFTS canvas 32x22). Whirlpool redrawn in drawWhirl2; sucked drums animate in drawSuck2 (WH_SUCK=1.5s). User's frog/tadpole painting = pic2, shown in LV2 outro phase 'paint2' after 'clear'; album order Tranh 1 pic1, 2 pic6, 3 pic3, 4 pic4, 5 pic2, 6 pic5.
- v3.40: "màn 2" for the user = the dump (code LV6, played second). Keepsake m6 now buried at MEMS dig:148 (flat valley by flag col 146); E near it digs (updDig6/drawDig6, hint "ĐÀO"). Hilltops in LV6 collapse when the cat walks on them, so don't put fixed things there.
- Related: [[cat-game-v318-stump]], [[cat-game-level-features]].
- REMINDER (user 2026-11-30): keepsakes currently respawn every replay for testing (const MEM_REPEAT=true in index.html). When the game is finished, remind the user and set it false so each keepsake is taken only once.
- v3.41: LV3 (sunset fields, user's "màn 3") extended EXT3=40 cols at EXT3_C=213 (X3 maps old cols). Giant banyan drawn by drawBanyan3; tiers BANYAN3 are 's' one-way tiles; m3 keepsake in a nest (v3.43: tree ~3/4 screen wide, small 3-col tiers packed round trunk col 232, nest col 232 row 1; user disliked a huge canopy and long limbs) (E "NHẶT"). Dig spot is two-step: E digs, glint, E again picks up.
- v3.52–v3.62 (2026-11-30): crows PERCH3 on banyan fly off when cat climbs (flyB3); nest hint kept on screen; small rats/crows at 80% via shapeSprite SHP_S; regular enemies vanish while a boss is active (updEnemies); album zoom (memBigArt) + thumbnails (memThumb) use the user's own paintings MEM1/2/3/4/5/6_IMG (webp, bg removed). v3.64 (user-dictated captions): m4 "Cuộn len có mùi của chó và mèo.", m2 "Chiếc cần câu tre bị gãy." Keep these exact.
