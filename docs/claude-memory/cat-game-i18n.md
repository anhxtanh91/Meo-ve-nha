---
name: cat-game-i18n
description: v8.28 English language option: how translation works (TR, EN dict, observer) and how to add new text
metadata:
  type: project
---
- v8.28 (user 2026-12-03, PR #375): English option. Row "Ngôn ngữ: Tiếng Việt" on the Settings/sound page (data-a="lang"), stored in localStorage 'meo-ve-nha-lang', page reloads on switch.
- A script before the game IIFE defines LANG, EN {vi:en} and EN_RX (regex rules for strings with numbers), and TR(). The name T is taken inside the IIFE (tile size 16), so the function is TR.
- vnText() calls TR(str), so signs, E prompts, boss name cards and WARNING translate via whole-string keys (capitals only). Neon roof words SIGNS5 are TR'd before being split into letters.
- A MutationObserver translates all HTML text nodes and aria-label/placeholder/alt/title.
- HOW TO APPLY: every NEW player-visible Vietnamese string (menu, sign, prompt, boss name) needs an EN entry, or it shows in Vietnamese in English mode. Signs must fit the same width (e.g. GIẢI TỎA RỪNG → CLEARING).
- v8.58 (user 2026-12-05, PR #392): switching language mid-level no longer reloads; game continues in place (menus, prompts, in-game signs re-translate live). Supersedes the reload/checkpoint-resume behaviour of v8.51.
