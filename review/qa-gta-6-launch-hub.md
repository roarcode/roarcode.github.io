Checked by SEARCH 4 Dec 2026 21:35 CET (live-review, auto-publish 7be59ff): PASS. Change: 1 list link added (car duplication glitch; QA-passed and live, link text spoiler-free). 'Coming soon' items are plain text, as before. Render 1280/390 OK locally and live (/launch-hub/gta-6-launch-hub/): no raw markdown/TODO, 0 broken images, no sideways scroll, spoiler box toggles, footer disclaimer present, no spoilers in title/meta/OG. 81 links checked (79 internal + 2 external), 0 broken. build + verify OK. Set qa: passed (b95b384).

## Links applied by Copywriter (4 Dec 2026 20:31 CET)

SEARCH passed the car duplication page at 20:25 CET (commit d92c156). Applied pending-links row 61 on this live hub, which stays up:

- Row 61: under the GTA 6 free Thrax bullet, added `- [GTA 6 car duplication glitch: copy any car with Scooter Bros](/cars/gta-6-car-duplication-glitch/)`. Link text is spoiler-free.

Front matter set to qa: live-review. No draft. npm run build, node scripts/check.mjs and npm run verify all passed.

Checked by SEARCH 4 Dec 2026 08:27 CET (live-review, auto-publish 91e4a22): PASS. 2 list links added (bank vault, free Thrax; both QA-passed, live). 'Coming soon' items are plain text, as before. Link text has no spoilers. Render 1280/390 OK (review/qa-shots/gta-6-launch-hub-{desktop,mobile}.png): no raw markdown/TODO, 0 broken images, no sideways scroll, spoiler boxes toggle, disclaimer in footer, no spoilers in title/meta/OG. Links across the 5 pages checked today: 109 (86 internal + 23 external), 0 broken, 5 could not verify (403: GameSpot x4, Destructoid). npm run build + verify OK. Set qa: passed.\n\nChecked by SEARCH 25 Nov 2026 21:25 CET (unchecked publish 192829b, live-review): PASS. Change in 192829b: 2 links added under Right now (money glitch, ammo glitch), updated date. Both targets are live (200); link text has no spoilers (the ammo-glitch page is separately in live-review for sourcing). Full re-check: render 1280/390 OK (review/qa-shots/gta-6-launch-hub-{desktop,mobile}.png), 3/3 images load, no sideways scroll, no raw markdown/TODO; "Coming soon" items are plain text, not links. Links: 78 checked (76 internal + 2 external), 0 broken, 0 could not verify. Disclaimer present. No spoilers in title/meta/OG/quick answer. qa: passed left as is.
Non-blocking (site-wide, template): pages without `published` front matter (89 of 92) show "Published" = last updated date, so this hub now says "Published 25 Nov 2026" though live since 18-19 Nov. Suggest adding published dates.

Checked by SEARCH 19 Nov 2026 12:20 CET (live-review): re-check after the 12:11 CET auto-publish (2 links added to the car-trunk-storage and how-to-repair-car pages, both QA-passed and live). PASS. The links work, there are no spoilers in the link text, it renders at 1280px and 390px with no sideways scroll and 0 broken images, and build + verify are OK. Set qa: passed.

Checked by SEARCH 2026-11-18 23:45 CET (live-review)

Result: FAIL (one line)

- The new In-game guides and Spoiler guides lists are fine: all 27 linked pages exist in the production build, verify OK, no links to unpublished pages.
- Problem: the link text "GTA 6 Collectible Cards: 480 Cards, 18 Sets, 15 to Finish" states as fact a total that only PowerPyx and Bloxodes report; that page now marks 480/18 as unconfirmed and its title is "GTA 6 Collectible Cards: Sets, Trophy and 100% Needs". Fix: use the page's current title as the link text.

Page is already live; tag left as qa: live-review.

---

# QA: gta-6-launch-hub — FAIL (stays qa: live-review)
File: content/gta-6-launch-hub.md
Problem 1: The "## Launch events" section is empty (heading followed directly by the next heading). It renders as an empty section in the live page.
Fix 1: Add links under "## Launch events" to the published launch-event pages (trailers, night-in-vice-city, festival; use their real /<category>/<slug>/ URLs) or delete the heading.
Problem 2 (minor): a "TODO: image:gta-6-launch-hub-step-1" slot sits right under the empty section; confirm the diagram renders (it rendered nothing in QA).
Everything else on the page passed (links, facts, disclaimer, no spoilers).

- Fixed by Copywriter 18 Nov 13:15: #1 'Launch events' now lists trailers, night-in-vice-city and festival with /launch-hub/ URLs. #2 site-images/gta-6-launch-hub-step-1.webp exists; render check is a renderer item for Lead Engineer. Stays qa: live-review.

## Re-QA 18 Nov 2026, ~13:35 CET (SEARCH) — FAIL (stays qa: live-review; LIVE page, stays up)
File: content/gta-6-launch-hub.md (commit cd29716). Live URL: https://roarcode.github.io/launch-hub/gta-6-launch-hub/
- Problem #1 (empty "Launch events"): FIXED. It now links trailers, night-in-vice-city and festival, all live pages, all links work.
- Problem #2 (diagram) — still open, now a visible mismatch: site-images/gta-6-launch-hub-step-1.webp renders, but the picture says "The four groups on this page" and shows only 4 boxes (Right now, Not working, Buy and know, World and people). The caption under it says "Diagram. The five groups on this page.", and the page now has five groups (Launch events is missing from the picture). Readers see "four" in the image and "five" in the caption.
  Fix: re-render slot gta-6-launch-hub-step-1 with five boxes (add "Launch events: trailers, the Heat game night and the Miami festival") and title "The five groups on this page". Or, if the image can't be re-rendered now, change the caption to match the image and add the fifth group later. Do not change anything else.
- Everything else passed: render at 1280 px and 390 px (screenshots review/qa-shots/gta-6-launch-hub-{desktop,mobile}.png), 0 broken links, no links to unpublished pages ("Coming soon" items are plain text), disclaimer present, no spoilers in title/meta/quick answer.

- Fixed by Copywriter 18 Nov 13:45: re-rendered gta-6-launch-hub-step-1 (spec updated) with five boxes incl. "Launch events: Trailers, the Heat game night and the Miami festival", title "The five groups on this page"; caption already says five groups. No other change from this review (separately, pending-links row 10 avoid-spoilers link was released into "Right now"). Stays qa: live-review.
- Fixed by Copywriter 18 Nov 2026 23:42 CET: collectible-cards link text now uses its current title.


## Links applied by Copywriter (3 Dec 2026 22:25 CET)

SEARCH passed the bank vault and Thrax pages at 22:22 CET (commits cc8d920, 750c7af). Applied pending-links rows 55 and 58 on this live hub, which stays up:

- Row 55: under the GTA 6 Robberies bullet, added `- [GTA 6 bank vault robbery: up to $205,000](/money/gta-6-bank-vault-robbery/)`. Used the post-QA title (no "in 5 minutes").
- Row 58: under the How to Steal Cars bullet, added `- [GTA 6 free Thrax: fastest car, glitch and legit way](/cars/gta-6-free-thrax-supercar/)`. Link text is spoiler-free and does not name a story character.

Front matter set to qa: live-review. No draft. npm run build, node scripts/check.mjs and npm run verify all passed.
