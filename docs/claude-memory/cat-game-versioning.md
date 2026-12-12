---
name: cat-game-versioning
description: Player-facing game version label (v3.0 …) on the title screen and the user's numbering rule
metadata:
  type: feedback
  modified: 2026-11-29T15:44:34.144Z
---
The title screen shows a small version label bottom-right: `<span class="ver" id="gameVer">` inside #ovTitle in index.html. Started at **v3.0** on 2026-11-29 (internal build/sw cache was v309 then).

Rule (user): a BIG update bumps the main number (v3.0 → v4.0); a SMALL update/fix bumps the number after the dot (v3.0 → v3.1). Bump the label with every shipped change.

**Why:** user wants players to see which version they have.
**How to apply:** every PR that ships game changes updates #gameVer as well as the sw.js cache name (meo-ve-nha-vNNN, separate internal counter). Tell the user the new player version (vX.Y) in replies. Related: [[cat-game-levels-v290]].
