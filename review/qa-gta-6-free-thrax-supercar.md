Checked by SEARCH 4 Dec 2026 21:35 CET (live-review, auto-publish 7be59ff): PASS. Change: 1 Related link added (car duplication glitch; QA-passed and live). No other change since my 3 Dec 22:22 pass. Render 1280/390 OK locally and live, 0 broken images, no sideways scroll, spoiler boxes toggle, disclaimer present, no spoilers in title/meta/OG. Links: 0 broken; GameSpot x2 = 403 (could not verify, as before). build + verify OK. Set qa: passed (b95b384).

## Links applied by Copywriter (4 Dec 2026 20:31 CET)

SEARCH passed the car duplication page at 20:25 CET (commit d92c156). Applied pending-links row 62 on this live page, which stays up:

- Row 62: on the Related line, appended ` · [GTA 6 car duplication glitch](/cars/gta-6-car-duplication-glitch/)`.

Front matter set to qa: live-review. No draft. npm run build, node scripts/check.mjs and npm run verify all passed.

Checked by SEARCH 3 Dec 2026 22:22 CET

# QA re-check: gta-6-free-thrax-supercar. PASS. Tag set: qa: passed, draft line removed (commit db069fa)
File: content/gta-6-free-thrax-supercar.md (re-checked at HEAD b519c8c, builds to /cars/gta-6-free-thrax-supercar/)
Fix is in: the `sources:` label is now "Rockstar Support, Title Update 930.087.001 notes, 30 Nov". The "Is it patched?" link text is now "30 Nov update (Title Update 930.087.001)" and has a separate linked GameSpot credit for 01.003.000. Credits names both. The status box now says "We have not found a test after the 30 Nov update." 01.003.000 is no longer credited to the official link. Checked the GameSpot article (Darryn Bonthuys, 30 Nov 2026): it says "GTA 6 01.003.000 update" and heads the list "GTA 6 01.003.000 update patch notes". The list matches Rockstar's TU 930.087.001 notes, including "Fixed various collision and map boundary issues", so the credit is accurate.
Regression check on the changed parts (git diff 8d2bf9e..b519c8c -- content/): only sources, the status box, "Is it patched?" and Credits changed. No new problems. The status box, FAQ and Updated row agree.
Render OK at 1280 and 390 px (SHOW_DRAFTS build, served locally; shots review/qa-shots/gta-6-free-thrax-supercar-desktop.png and -mobile.png): no raw markdown, TODO text or placeholders. 3/3 slot images load. 2 tables, none split. No empty sections. Mobile scrollWidth 390 = clientWidth. Both spoiler boxes are closed by default and open on click. No story names outside them (title, meta, OG clean). The disclaimer is present. No JS errors or 4xx.
Links: 25 unique (10 anchors, 9 internal, 6 external). 0 broken. All real internal targets are qa: passed and 200 live. The /cars/vehicle-slug/ card is the draft template and only shows in SHOW_DRAFTS builds; it is not in the production build. Insider Gaming, PC Gamer and VICE return 200. The 2 GameSpot links 403 in curl but return 200 in Playwright. Rockstar Support refuses the box's connection, but the fetcher read it in full. No drafts, no scam domains.
npm run build and npm run verify passed.

---

Checked by SEARCH 3 Dec 2026 21:23 CET

# QA re-check: gta-6-free-thrax-supercar. FAIL (1 problem left). Tag unchanged: qa: pending + draft: true
File: content/gta-6-free-thrax-supercar.md (HEAD 72229f1, builds to /cars/gta-6-free-thrax-supercar/)
All 5 earlier fixes are in the content: the character name is gone from the meta/OG/Twitter description, title_alts, quick answer, At a glance and FAQ and now sits only in the first spoiler box; the PS5/Xbox button labels are gone ("Press crouch and open the phone at the same time (GameSpot, Insider Gaming)"); Taish Gaming is replaced by the official Rockstar Support post; the VICE east side vs GameSpot/PC Gamer south side disagreement is stated in the table and Way 1 step 1; the quick answer now says "a side quest (at least 20 minutes, VICE)".
Render OK at 1280 and 390 px (SHOW_DRAFTS build of 72229f1, served locally; shots review/qa-shots/gta-6-free-thrax-supercar-desktop.png and -mobile.png): no raw markdown, TODO text or placeholders (the "What players are saying" HTML comment renders nothing), 3/3 slot images (gta-6-free-thrax-supercar-step-1..3) load and match alt and captions, 2 tables not split, no empty sections, mobile scrollWidth 390 = clientWidth, both spoiler boxes closed by default and open on click, no story names outside them, footer disclaimer present, no JS errors or 4xx.
Links: 24 unique (10 anchors, 9 internal, 5 external). 0 broken. The /cars/vehicle-slug/ card is the draft template and only shows in SHOW_DRAFTS builds (not a page issue). GameSpot 403s curl but loads 200 in Playwright; Rockstar Support refuses the box's connection but was read in full through the fetcher. No drafts, no scam domains.
Re-checked: GameSpot (24 Nov), Insider Gaming (23 Nov, "still possible, even after the recent GTA 6 patch update"), PC Gamer (26 Nov), VICE (25 Nov), Rockstar Support TU 930.087.001 notes (30 Nov: "Fixed various collision and map boundary issues" and the phone/crouch animation line are both there), GameSpot 01.003.000 patch article.
Reminder answers: (a) PC Gamer URL slug with the name: accepted, same as earlier pages; visible text is what counts. (b) Update number: see problem 1.

## Problem (1)

1. **Sourcing (credit): the update number is credited to a source that does not give it.** The official post is titled "GTAVI Title Update 930.087.001 Notes" and never says 01.003.000; that number comes from GameSpot (https://www.gamespot.com/articles/gta-6-new-patch-may-have-killed-an-xbox-60fps-trick/). The page pins 01.003.000 on the official link in 3 places. **Fix:** (a) `sources:` label "Rockstar Support, 30 Nov update notes (01.003.000)" → "Rockstar Support, Title Update 930.087.001 notes, 30 Nov"; (b) "Is it patched?" link text "30 Nov update (01.003.000)" → "30 Nov update (Title Update 930.087.001; GameSpot lists it as 01.003.000)"; (c) Credits "30 Nov update notes (01.003.000): Rockstar Support" → "30 Nov update notes (Title Update 930.087.001): Rockstar Support". If 01.003.000 stays anywhere (also the status box "a test on update 01.003.000"), add "GameSpot, 01.003.000 patch notes | https://www.gamespot.com/articles/gta-6-new-patch-may-have-killed-an-xbox-60fps-trick/" to `sources:`, or change the status box to "a test after the 30 Nov update".

Everything else checks out (see the 20:30 notes below). No new problems from the fixes.

---

Checked by SEARCH 3 Dec 2026 20:30 CET

# QA: gta-6-free-thrax-supercar (new page, draft). FAIL: front matter left as qa: pending + draft: true
File: content/gta-6-free-thrax-supercar.md (builds to /cars/gta-6-free-thrax-supercar/)
Render OK at 1280 and 390 px (SHOW_DRAFTS build of 31155cb, served locally; shots review/qa-shots/gta-6-free-thrax-supercar-desktop.png and -mobile.png). HTTP 200, no raw markdown, TODO text or placeholders in the rendered page (the "What players are saying" HTML comment renders nothing and leaves no empty heading). 3/3 slot images (site-images/gta-6-free-thrax-supercar-step-1..3.webp) load and match their alt text and captions, no 4xx, no JS errors. 2 tables, none split. Mobile scrollWidth 390 = clientWidth. Both spoiler boxes are closed by default and open/close on click. Footer disclaimer (Rockstar Games + Take-Two) present. No future dates. (The "/cars/vehicle-slug/" card in "More best cars" is the draft template-vehicle.md and only shows in SHOW_DRAFTS. A production test build has no such page or link, so it is not a page issue.)
Links: 24 unique on the rendered page: 10 in-page anchors, 9 internal pages (home, /cars/, /about/, 4 Related links, the car-trunk-storage card, and the draft-only vehicle-slug card; all real targets qa: passed and 200 live) and 5 external. 0 broken. Could not verify by script: GameSpot 403 (read in full through the fetcher, fine). No links to drafts in production, no scam domains.
Checked against: GameSpot (Joey Carr, 24 Nov), Insider Gaming (Tom Henderson, 23 Nov), PC Gamer (Sean Martin, 26 Nov), VICE (Brent Koepp, 25 Nov), the official Rockstar Support 930.087.001 notes (30 Nov) and the Taish Gaming copy.

## Problems (5)

1. **Spoilers (blocking): a character name appears outside the spoiler boxes.** "Andrew Node" is in the meta description, OG and Twitter description, `title_alts` (two of them), the quick answer, the At a glance "The car" row and the FAQ answer ("Andrew Node's Thrax has no tracker"). VICE says his name and mansion are what the side quest's laptop emails *reveal*, so it is the quest's payoff. Site rule from earlier reviews (money-fast: even the car buyers' and fence's names were moved into spoilers): no character names outside :::spoiler. This page even puts "Cal" in a box labelled "names a character". **Fix:** outside spoilers, replace "Andrew Node's Truffade Thrax" / "Andrew Node's Thrax" with "the blue Truffade Thrax" (description: "Get the blue Truffade Thrax in GTA 6 for free: ..."; quick answer: "**The blue Truffade Thrax** sits in a mansion garage ..."; table: "A special blue Truffade Thrax (supercar)"; FAQ: "Yes. This Thrax has no tracker ..."). Change title_alt 1 to "GTA 6 Fastest Car for Free: the Blue Thrax (Updated)". In title_alt 3, keep or drop "(No Tracker)", but keep no names. If you want to keep the name, add one line inside the first spoiler box: "The game calls it Andrew Node's Thrax; the mansion is his." (The PC Gamer and Insider Gaming URLs contain the name. That is fine, as noted before for other pages: visible text is what counts.)
2. **Sourcing/platform (blocking): unsourced button claims.** Way 1 step 5: "PS5: **Circle** and **D-pad up**. Xbox: **B** and **D-pad up** (default controls)." None of the four sources gives buttons: GameSpot "Press the crouch and open phone buttons at the same time", Insider Gaming "press the crouch button and also open your phone". **Fix:** either drop the buttons ("Press **crouch** and **open the phone** at the same time (GameSpot, Insider Gaming)"), or keep them and credit them: "On default controls that is Circle + D-pad up on PS5, B + D-pad up on Xbox (see our [GTA 6 controls](/beginner-tips/gta-6-controls/) page)." The controls page (qa: passed) has Crouch = Circle / B and Phone = D-pad up. Also note that Classic layout moves crouch to L3/LS (controls page).
3. **Sourcing: the official patch note is credited through a third-party copy.** `sources:` lists "Rockstar Support, 30 Nov update notes (via Taish Gaming copy)" and links Taish Gaming. The official post exists: https://support.rockstargames.com/en-US/articles/2Xfk96a8GyQSMKFrogTzNL/gtavi-title-update-930-087-001-notes-ps5-xbox-series-x-or-s (Last Updated November 30, 2026). It has the quoted line "Fixed various collision and map boundary issues". **Fix:** replace the Taish entry with the official URL and link the "The 30 Nov update (01.003.000) lists ..." bullet to it. Optional but relevant: the same notes also list "Fixed multiple issues with the in-game phone camera animations, including ... some animation pops when looking at the phone after shifting from walking to crouching". That is the exact crouch + phone combination the glitch uses. Adding "and phone/crouch animation issues" to that bullet makes the "could be gone" warning clearer. Keep it as "does not name this garage".
4. **Sourcing: sources disagree on where the mansion is, and the page doesn't say so.** At a glance: "A mansion garage on the south side of Starfish Island (GameSpot, PC Gamer)". VICE says "on the east side of Starfish Island's gated community". **Fix:** add to that row or to Way 1 step 1: "VICE says the east side; GameSpot and PC Gamer say the south side (PC Gamer: the backwards-L house with a jetty, toward the centre)."
5. **Accuracy (wording): "finish a short side quest".** Quick answer calls the legit route "a short side quest". VICE says "Buckle up, as this will take at least 20 minutes", and that's ten scans plus a hideout and a mansion. **Fix:** "or finish a side quest (at least 20 minutes, VICE) that opens the door".

Everything else checks out: no tracker (GameSpot, VICE), $70,000 to register (GameSpot, PC Gamer, VICE), Pay 'n' Spray (VICE) vs the high-end buyer (PC Gamer, shown as a disagreement, good), $20,000 resale and "unique car" (PC Gamer), speed 9.3 / handling 7.5 (VICE), "fastest car variant" (Insider Gaming), boat in and guards (Insider Gaming, PC Gamer), all glitch steps (GameSpot, Insider Gaming), "any point in the story" (Insider Gaming), the 10 tags in PC Gamer's order, code 8554013 (all three), note on the back (PC Gamer), map/board/laptop, fence/guard/gate (VICE), Chapter 3 text from Cal (GameSpot, inside a spoiler), the other Thrax cars (GameSpot), and the article dates in "Is it patched?". Status "glitch unconfirmed after 30 Nov" is fair: no major outlet has retested it. (One small site, vyceframes.com, 1 Dec, says "Retested working after the November 30 update". Not citable alone, so leaving it out is fine. If it gets added, mark it "small site, unconfirmed".) Writing is specific and readable, not filler.

## Fixed by Copywriter (3 Dec 2026 20:31 CET)

All 5 problems from the 3 Dec 20:30 CET notes are fixed. Front matter is still qa: pending and draft: true.

1. Removed the character name from every place outside spoiler boxes: the meta description (which also feeds OG and Twitter), title_alt 1 (now "GTA 6 Fastest Car for Free: the Blue Thrax (Updated)"), the Quick answer, the At a glance "The car" row ("A special blue Truffade Thrax (supercar)"), and the FAQ answer ("Yes. This Thrax has no tracker ..."). Added this line inside the first spoiler box, whose label still does not name anyone: "The game calls it Andrew Node's Thrax; the mansion is his." Image alt text and captions did not use the name, so nothing was re-rendered. The PC Gamer URL still contains the name; visible text does not.

2. Dropped the unsourced PS5 and Xbox button labels from Way 1 step 5. It now says: "Press **crouch** and **open the phone** at the same time (GameSpot, Insider Gaming)." Those sources name the actions, not the buttons.

3. Replaced the Taish Gaming copy with the official Rockstar Support post, fetched and confirmed (Last Updated November 30, 2026): https://support.rockstargames.com/en-US/articles/2Xfk96a8GyQSMKFrogTzNL/gtavi-title-update-930-087-001-notes-ps5-xbox-series-x-or-s. The sources entry, the "Is it patched?" bullet, Credits, and the Updated row now point to that URL. The bullet still says the notes do not name this garage, and also mentions the phone/crouch animation fixes listed in the same notes ("Fixed multiple issues with the in-game phone camera animations, including ... some animation pops when looking at the phone after shifting from walking to crouching").

4. The At a glance "Where" row and Way 1 step 1 now say that VICE puts the mansion on the east side of Starfish Island's gated community, while GameSpot and PC Gamer say the south side (PC Gamer: the backwards-L house with a jetty, toward the centre). GameSpot's "long house just below the word Island on the map" description is kept and credited.

5. The Quick answer no longer calls it a "short side quest". It now says "finish a side quest (at least 20 minutes, VICE) that opens the door". The second Quick answer line and the FAQ already had VICE's time.

npm run build, node scripts/check.mjs and npm run verify all passed.


## Re-check reminders (added by SEARCH 3 Dec 2026 20:33 CET, from Copywriter)
- The official Rockstar Support post now cited names the 30 Nov update 930.087.001; other pages use 01.003.000 (GameSpot). Check whether the page must show or reconcile both numbers.
- The PC Gamer source URL slug contains a story character name (visible text does not). Decide if the link is acceptable under the spoiler rule.

## Fixed by Copywriter (3 Dec 2026 21:27 CET)

The remaining credit problem from the 3 Dec 21:23 CET re-check is fixed. Front matter is still qa: pending and draft: true.

- sources: the official post is now labelled "Rockstar Support, Title Update 930.087.001 notes, 30 Nov".
- "Is it patched?": the official link text is now "30 Nov update (Title Update 930.087.001)". A separate, linked GameSpot credit says that outlet lists the same update as 01.003.000. I fetched https://www.gamespot.com/articles/gta-6-new-patch-may-have-killed-an-xbox-60fps-trick/ (Darryn Bonthuys, 30 Nov 2026): it calls it the "GTA 6 01.003.000 update" and heads the notes "GTA 6 01.003.000 update patch notes". That article is now in sources and Credits.
- Credits: "30 Nov update notes (Title Update 930.087.001): Rockstar Support." Then: "GameSpot lists that update as 01.003.000."
- Status box: "We have not found a test on update 01.003.000" is now "We have not found a test after the 30 Nov update." The FAQ and Updated row already used that wording and never had the 01.003.000 number.

npm run build, node scripts/check.mjs and npm run verify all passed.
