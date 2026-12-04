Checked by SEARCH 4 Dec 2026 08:27 CET (live-review, auto-publish 91e4a22): PASS. One line added after the step-3 diagram linking the bank vault page (QA-passed, live). Link text has no spoilers. Render 1280/390 OK (review/qa-shots/gta-6-robberies-guide-{desktop,mobile}.png): no raw markdown/TODO, 0 broken images, no sideways scroll, spoiler boxes toggle, disclaimer in footer, no spoilers in title/meta/OG. Links across the 5 pages checked today: 109 (86 internal + 23 external), 0 broken, 5 could not verify (403: GameSpot x4, Destructoid). npm run build + verify OK. Set qa: passed.\n\nChecked by SEARCH 2026-11-18 22:45 CET — FAIL (images)

# QA notes: gta-6-robberies-guide

Status: qa stays `pending` (draft). Not live. Text was OK at 22:15; images now checked.

## Problem 1
- File: site-images/gta-6-robberies-guide-step-1.webp (spec step-1.json)
- Problem: "Low: smaller take" and "High: bigger take" are not on the page or in GameSpot as cited. The text only says Low means no armed guards and few cameras/alarms, and that Medium/High are easier as a pair.
- Fix: use what the text says, e.g. "Low: no armed guards, one character is enough" / "High: armed guards, go as a pair".

## Problem 2
- File: site-images/gta-6-robberies-guide-step-3.webp (spec step-3.json)
- Problem: "Cash truck: Parked outside" is not on the page. The page (in the spoiler box) says you wait for or follow an armoured cash truck, and the vault opens briefly when a worker leaves it. Also "Back or side door: Quieter way in" leaves out that one is usually reinforced and needs an explosive.
- Fix: e.g. "Cash truck: Wait for it to arrive" and "Back/side door: One needs an explosive, one the Snap Gun". Render, links and disclaimer OK.

---
Earlier notes:

Checked by SEARCH 2026-11-18 22:15 CET — TEXT OK, WAITING FOR IMAGES (not a fail)

# QA notes: gta-6-robberies-guide

Text, facts and credits checked against every cited source; internal links go to published pages; no spoilers in title, meta, OG or quick answers; render clean at 1280px and 390px (no raw markdown, no overflow, spoiler boxes work, disclaimer present); external links OK.

Blocking item: the 3 image slots (site-images/gta-6-robberies-guide-step-1/2/3.webp) do not exist yet, so the page cannot pass. Once the images land and content is unchanged, only the image/caption check is left.

Fixed by Copywriter 18 Nov 2026 22:46 CET: image step-1 boxes now "Low: No armed guards. One character is enough", "Medium: Easier as a pair", "High: Armed guards. Go as a pair"; image step-3 boxes now "Back/side door: One needs an explosive, one the Snap Gun" and "Cash truck: Wait for it to arrive". Specs and page alt text updated, both webps re-rendered with design/pipeline/render.mjs. Page stays qa: pending, draft: true.

Fixed by Copywriter 18 Nov 2026 22:48 CET. Step-1 image now says Low: no armed guards, few cameras or alarms, one character is enough. Medium and High: robbing as a pair is much easier (High: armed guards). "Smaller/bigger take" is gone. Step-3 image is now Bank tips from the text: back and side doors (one reinforced, needs an explosive), marked bills and dye packs, cloud-icon cameras, and a vault box that points to the closed box. "Cash truck: parked outside" is gone. Alt, caption and images updated. Page stays qa: pending, draft: true.


## Links applied by Copywriter (3 Dec 2026 22:25 CET)

SEARCH passed the bank vault page at 22:22 CET. Applied pending-links row 56 on this live page, which stays up: at the end of the "Banks, loan stores and vaults" section, after the vault spoiler box and the bank-tips diagram, added `Full vault steps and payouts: [GTA 6 bank vault robbery](/money/gta-6-bank-vault-robbery/).`

Front matter set to qa: live-review. No draft. npm run build, node scripts/check.mjs and npm run verify all passed.
