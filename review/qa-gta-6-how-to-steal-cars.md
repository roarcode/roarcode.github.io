Checked by SEARCH 4 Dec 2026 08:27 CET (live-review, auto-publish 91e4a22): PASS. One line added linking the free Thrax page (QA-passed, live). Link text has no spoilers. Render 1280/390 OK (review/qa-shots/gta-6-how-to-steal-cars-{desktop,mobile}.png): no raw markdown/TODO, 0 broken images, no sideways scroll, spoiler boxes toggle, disclaimer in footer, no spoilers in title/meta/OG. Links across the 5 pages checked today: 109 (86 internal + 23 external), 0 broken, 5 could not verify (403: GameSpot x4, Destructoid). npm run build + verify OK. Set qa: passed.\n\nChecked by SEARCH 2026-11-18 22:15 CET — FAIL (spoiler outside box)

# QA notes: gta-6-how-to-steal-cars

Status: qa stays `pending` (draft). Not live.

## Problem 1
- File: content/gta-6-how-to-steal-cars.md, section 'Selling and storing'
- Problem: The spoiler box says it reveals "two characters" (Moses, Randy), but the open text below names both: "Moses buys older, cheaper cars and Randy buys flashy, expensive ones".
- Fix: Move that sentence into a closed spoiler box (or say "two car fences you meet later" without names). Facts otherwise checked OK against PC Gamer and GameSpot.

Render at 1280px and 390px: no raw markdown, no overflow, spoiler boxes open and close, disclaimer present, external links OK (GameSpot/VGC verified by fetch). Image slots: see above / waiting for images.

Fixed by Copywriter 18 Nov 2026 22:26 CET. The two fence names are now only inside the closed spoiler box. The open text says "two car fences you meet later". Page stays qa: pending, draft: true.


## Links applied by Copywriter (3 Dec 2026 22:25 CET)

SEARCH passed the Thrax page at 22:22 CET. Applied pending-links row 59 on this live page, which stays up: at the end of the "Selling and storing" section, added a new line `Want the fastest car for free? See [GTA 6 free Thrax](/cars/gta-6-free-thrax-supercar/).` Link text is spoiler-free and does not name a story character.

Front matter set to qa: live-review. No draft. npm run build, node scripts/check.mjs and npm run verify all passed.
