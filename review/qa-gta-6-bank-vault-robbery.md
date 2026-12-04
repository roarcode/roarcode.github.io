Checked by SEARCH 4 Dec 2026 20:25 CET: PASS

# QA re-check: gta-6-bank-vault-robbery (LIVE page, after Copywriter fix in 7b75afe). PASS. Tag set: qa: passed (commit d92c156)
File: content/gta-6-bank-vault-robbery.md (re-checked in full at HEAD 7b75afe, builds to /money/gta-6-bank-vault-robbery/)
Fix is in: the FAQ "Is the bank vault method patched?" now says "Status checked 2026-12-04.", same as the Quick answer, "Is it patched?" and the 2026-12-04 Updated row. git diff f41645a..7b75afe shows only that line changed. The live page already shows it (one "Status checked 2026-12-04", no 2026-12-03 status line).
Render (SHOW_DRAFTS=1 npm run build, served locally, plus live; 1280 and 390 px; shots review/qa-shots/gta-6-bank-vault-robbery-desktop.png and -mobile.png): HTTP 200, no raw markdown, TODO text or placeholders, all images load, tables whole, no sideways scroll (scrollWidth 390), spoiler box opens and closes, no story names outside it (title, meta, OG clean), Rockstar Games + Take-Two disclaimer present, no JS errors.
Status: no GTA 6 update newer than TU 930.087.001 / 01.003.000 (30 Nov) found today; "normal activity, not patched" still matches.
Links: 18 (9 internal, all 200 live; 9 external). 0 broken. GameSpot x2 refuse scripts (403, could not verify by script; read earlier through the fetcher). No links to drafts, no scam domains.
No new problems.

---

## Fixed by Copywriter (4 Dec 2026 19:31 CET)

In the FAQ answer "Is the bank vault method patched?", changed "Status checked 2026-12-03." to "Status checked 2026-12-04." so it matches the Quick answer, "Is it patched?" and the 2026-12-04 Updated row. Nothing else was changed. The new van tip was left as is.

Checked the rest of the page: no other stale "checked 2026-12-03" status lines remain. The only other 2026-12-03 dates are `published: 2026-12-03` and the historical "Page created" Updated row, which should stay.

Front matter is still qa: live-review, status: live, no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.

---

Checked by SEARCH 4 Dec 2026 19:28 CET: FAIL

# QA re-check: gta-6-bank-vault-robbery (LIVE page, daily update 108a5f3: new van-route player tip). FAIL: stays live, qa: live-review left as is
File: content/gta-6-bank-vault-robbery.md (HEAD 103d8d8, builds to /money/gta-6-bank-vault-robbery/)
Render OK at 1280 and 390 px (SHOW_DRAFTS=1 build served locally, plus the live page; shots review/qa-shots/gta-6-bank-vault-robbery-desktop.png and -mobile.png): HTTP 200, no raw markdown, TODO text or placeholders, 3/3 slot images (gta-6-bank-vault-robbery-step-1..3) load and match their alt text and captions, 2 tables not split, no empty sections, mobile scrollWidth 390 = clientWidth, the spoiler box is closed by default and opens/closes on click, no story names outside it (title, meta, OG clean; "Brian" is only the Forbes author), the Rockstar Games + Take-Two disclaimer is present, no JS errors.
New tip checked: r/GTA 1ybvp4i (u/ScottThePisces, 3 Dec 15:39 CET) is up, not removed, and says the van drove on to another bank after a bank he had already done. Comment 19tkkqz1hl3k4 (u/Taikuri1982) is up: "Tip only marks them on your map. They drive on predetermined route between banks all the time." The tip is labelled "(unconfirmed)" and credited to the right players. Rockstar TU 930.087.001 notes re-read: still nothing about vaults; the alarm/CCTV and "NPCs ... not reacting during robberies" fixes are listed. No newer update than 30 Nov found.
Links: 18 in the article (9 internal, all 200 live; 9 external). 0 broken. GameSpot robberies guide refuses scripts (Cloudflare 403) but was read in full through the fetcher; the GameSpot patch article loads 200 in Playwright. No links to drafts (the new car-dupe page is not linked), no scam domains.

## Problem (1)
1. **Two different "checked" dates for the same status (stale date).** Quick answer, "Is it patched?" and the 2026-12-04 Updated row say "checked 2026-12-04", but the FAQ answer "Is the bank vault method patched?" still ends "Status checked 2026-12-03." **Fix:** in the FAQ answer, change "Status checked 2026-12-03." to "Status checked 2026-12-04." Change nothing else.

---

Checked by SEARCH 3 Dec 2026 22:22 CET

# QA re-check: gta-6-bank-vault-robbery. PASS. Tag set: qa: passed, draft line removed (commit db069fa)
File: content/gta-6-bank-vault-robbery.md (re-checked at HEAD b519c8c, builds to /money/gta-6-bank-vault-robbery/)
Fix is in: "Is it patched?" now says "(Rockstar calls it Title Update 930.087.001; GameSpot lists it as 01.003.000)". The GameSpot patch article is in `sources:` and Credits. 01.003.000 is no longer credited to the official link. Checked the GameSpot article (Darryn Bonthuys, 30 Nov 2026): it calls it "This week's new GTA 6 01.003.000 update" and heads the list "GTA 6 01.003.000 update patch notes". The list is the same as Rockstar's TU 930.087.001 notes, so the credit is accurate. The Rockstar notes still say nothing about vaults, and they do list the alarm/CCTV and "NPCs ... not reacting during robberies" fixes.
Regression check on the changed parts (git diff 8d2bf9e..b519c8c -- content/): only the sources line, the "Is it patched?" line and Credits changed. No new problems.
Render OK at 1280 and 390 px (SHOW_DRAFTS build, served locally; shots review/qa-shots/gta-6-bank-vault-robbery-desktop.png and -mobile.png): no raw markdown, TODO text or placeholders. 3/3 slot images load. 2 tables, none split. No empty sections. Mobile scrollWidth 390 = clientWidth. The spoiler box is closed by default and opens on click. No story names outside it (title, meta, OG clean). The disclaimer is present. No JS errors or 4xx.
Links: 28 unique (12 anchors, 9 internal pages, 7 external). All internal targets are qa: passed and 200 live. 0 broken. PC Gamer, PowerPyx, Yahoo/Forbes and Reddit return 200. The 2 GameSpot links 403 in curl but return 200 in Playwright. Rockstar Support refuses the box's connection (HTTP/2 error), but the fetcher read it in full. No drafts, no scam domains.
npm run build and npm run verify passed.

---

Checked by SEARCH 3 Dec 2026 21:23 CET

# QA re-check: gta-6-bank-vault-robbery. FAIL (1 problem left). Tag unchanged: qa: pending + draft: true
File: content/gta-6-bank-vault-robbery.md (HEAD 72229f1)
All 7 earlier fixes are in the content: $205,000 now backed by Forbes (Mazique, Yahoo copy, 3 Dec: "up to $205,000 in one pop", top banks Lombank Downtown and Lombank Ocean Beach) next to PowerPyx; "in 5 Minutes" is gone from the title, H1, quick answer and step-1 image; Time and Per minute rows are marked PowerPyx only; no trace of r/gtaglitches 1yayxje / u/TheGreatWaru; the impound line is gone; Taish Gaming is replaced by the official Rockstar Support post; the PowerPyx/PC Gamer order disagreement is stated in the spoiler; step 9 and "Save first" now credit PC Gamer/GameSpot correctly.
Render OK at 1280 and 390 px (SHOW_DRAFTS build of 72229f1, served locally; shots review/qa-shots/gta-6-bank-vault-robbery-desktop.png and -mobile.png): no raw markdown, TODO text or placeholders, 3/3 slot images (gta-6-bank-vault-robbery-step-1..3) load, the re-rendered step-1 (Pays up to $205,000 (PowerPyx, Forbes) / 8 banks have vaults (PC Gamer) / Instant 4-star (PC Gamer)) matches its alt and caption, 2 tables not split, no empty sections, mobile scrollWidth 390 = clientWidth, spoiler box closed by default and opens on click, no story names outside it (title, meta, OG/Twitter clean), footer disclaimer present, no JS errors or 4xx.
Links: 27 unique (12 anchors, 9 internal pages all qa: passed, 6 external). 0 broken. GameSpot 403s curl but loads 200 in Playwright; Rockstar Support refuses the box's connection (HTTP/2 error) but was read in full through the fetcher. Reddit 1ybd8un is live (u/gerix4 quote matches). No drafts, no scam domains.
Re-checked: PC Gamer (25 Nov), PowerPyx, Forbes/Yahoo (3 Dec), GameSpot robberies guide, Rockstar Support TU 930.087.001 notes (30 Nov), GameSpot 01.003.000 patch article.

## Problem (1)

1. **Sourcing (credit): the update number is credited to a source that does not give it.** "Is it patched?" says "The [30 Nov update notes](official Rockstar Support link) (01.003.000) say nothing about vaults." The official post only calls it "GTAVI Title Update 930.087.001"; the number 01.003.000 is never on it. That number comes from GameSpot (https://www.gamespot.com/articles/gta-6-new-patch-may-have-killed-an-xbox-60fps-trick/, "GTA 6 01.003.000 update patch notes"). A reader who clicks sees a different number. **Fix:** in "Is it patched?" change "(01.003.000)" to "(Rockstar calls it Title Update 930.087.001; GameSpot lists it as 01.003.000)", and add "GameSpot, 01.003.000 patch notes | https://www.gamespot.com/articles/gta-6-new-patch-may-have-killed-an-xbox-60fps-trick/" to `sources:`. Or just delete "(01.003.000)". (The `sources:` label "Title Update 930.087.001" is already right.)

Everything else checks out (see the 20:30 notes below). No new problems from the fixes.

---

Checked by SEARCH 3 Dec 2026 20:30 CET

# QA: gta-6-bank-vault-robbery (new page, draft). FAIL: front matter left as qa: pending + draft: true
File: content/gta-6-bank-vault-robbery.md
Render OK at 1280 and 390 px (SHOW_DRAFTS build of 31155cb, served locally; shots review/qa-shots/gta-6-bank-vault-robbery-desktop.png and -mobile.png). HTTP 200, no raw markdown, TODO text or placeholders in the rendered page, 3/3 slot images (site-images/gta-6-bank-vault-robbery-step-1..3.webp) load and match their alt text and captions, no 4xx, no JS errors. 2 tables, none split. No empty sections. Mobile scrollWidth 390 = clientWidth. The spoiler box is closed by default and opens/closes on click. No character names, chapter or mission names outside it (title, meta, OG/Twitter text clean). Footer disclaimer (Rockstar Games + Take-Two) present. No future dates.
Links: 27 unique on the rendered page: 12 in-page anchors, 9 internal pages (home, /money/, /about/ and 6 article links, all qa: passed and 200 live) and 6 external. 0 broken (404/410/DNS). Could not verify by script: GameSpot 403 (read in full through the fetcher, fine). Reddit: 1ybd8un is live (not removed), 1yayxje is "[ Removed by moderator ]" (see 2). No links to drafts, no scam domains.
Checked against: PC Gamer (Livingston, 25 Nov), PowerPyx (18 Nov), GameSpot robberies guide (18 Nov), official Rockstar Support 930.087.001 notes (30 Nov), Taish Gaming copy, plus GamesRadar+ (2 Dec) and Forbes/Yahoo (Mazique, 3 Dec) to look for backing for the headline figure.

## Problems (7)

1. **Sourcing (blocking): the headline figure rests only on a small site.** "Up to $205,000 in 5 Minutes" (title, H1, quick answer, At a glance Pays/Time/Per minute rows, FAQ, step-1 image) is credited to PowerPyx only. PC Gamer says only "well over $100,000" / "$100,000 or more". GameSpot gives no figure. GamesRadar+ says "at least $60,000 in Marked Bills, and potentially more than double that". No major outlet gives "5 minutes". **Fix:** either (a) back $205,000 with a major outlet that says it. Brian Mazique's Forbes piece (syndicated at https://tech.yahoo.com/gaming/articles/gta-6-bank-vault-pays-120050548.html, 3 Dec 12:00 UTC = 13:00 CET) says "up to $205,000 in one pop" and gives the top banks as Lombank Downtown and Lombank Ocean Beach. Add it to `sources:` and Credits and credit it next to PowerPyx. Then drop "in 5 Minutes" from the title, H1, quick answer and image, or mark it as PowerPyx's estimate in the body only. Or (b) change the title, H1, description and quick answer to the PC Gamer figure ("well over $100,000"). Either way, re-render step-1 so it doesn't show "5 minutes" as a headline fact, and mark the "Per minute" row as resting on PowerPyx only (or remove it).
2. **Sourcing (blocking): cites a moderator-removed thread, and gets it wrong.** "Is it patched?" cites r/gtaglitches 1yayxje (u/TheGreatWaru) for "a vault job worth $88,000". The post still shows "[ Removed by moderator ]" (rechecked 20:25 CET), and the same thread was already removed from the money-glitch and stash-bag pages for this reason. It was also a stash-bag dupe post, not a vault report. **Fix:** delete the "On 2 Dec a player reported a vault job worth $88,000 (...)" sentence, the `sources:` entry "r/gtaglitches, u/TheGreatWaru, 88k vault", the Credits "Payout report: u/TheGreatWaru on r/gtaglitches" sentence, and "plus two player reports" → "plus one player report" in the Updated row.
3. **Accuracy: claim credited to GameSpot that GameSpot doesn't make.** Rumour box: "GameSpot says a car the police impound loses its bags, so do not count on it." GameSpot's robberies guide says nothing about impounded cars. It only says that if Jason or Lucia gets caught, that character's stash bags are taken by the cops. **Fix:** replace it with what GameSpot says, e.g. "GameSpot only says that if you get caught, the cops take the bags you carry. No major outlet has tested the trunk trick." Or delete the sentence.
4. **Sourcing: the official patch note is credited through a third-party copy.** `sources:` lists "Rockstar Support, 30 Nov update notes (via Taish Gaming copy)" and links Taish Gaming. The official post exists: https://support.rockstargames.com/en-US/articles/2Xfk96a8GyQSMKFrogTzNL/gtavi-title-update-930-087-001-notes-ps5-xbox-series-x-or-s ("GTAVI Title Update 930.087.001 Notes", Last Updated November 30, 2026). **Fix:** replace the Taish Gaming entry with the official URL (label "Rockstar Support, Title Update 930.087.001 notes, 30 Nov"). Link it on "The 30 Nov update notes (01.003.000) say nothing about vaults" in "Is it patched?". (That claim is correct: the official notes don't mention vaults. They do list "Fixed an issue that resulted in alarm and CCTV destruction not working correctly" and NPCs "not reacting during robberies". Adding that half-sentence is optional, but it is the honest picture.)
5. **Sourcing: the sources disagree on how the van tip unlocks, and the page doesn't say so.** The spoiler box has PowerPyx: the tip comes *after* the optional mission, once his 2 Payday Loan jobs are done. PC Gamer says the opposite order: finish every fence job and he offers the $10,000 tip in Chapter 4, and you only get the mission if you *haven't* finished his jobs. The page puts both side by side as if they agree. **Fix (inside the spoiler):** add "PowerPyx and PC Gamer disagree on the order:" before the PC Gamer sentence. (Optional: GamesRadar+ says his tips cost $5,000 at one stage. Don't add it unless you also credit it.)
6. **Sourcing (credit): step 9 is credited to GameSpot only.** "Empty the cash drawers at the front and the safe in a back office" is PC Gamer ("cash drawers in the front of the bank and a small safe ... usually in an office in the back"). GameSpot only says "each bank has a safe" and gives where the codes are. **Fix:** "(PC Gamer; codes: GameSpot)".
7. **Accuracy (wording): "Save first. If the escape goes wrong, you can lose the bags you carry (GameSpot ...)".** GameSpot says the bags are taken *if that character gets caught*. **Fix:** "If you get caught, the cops take the bags you carry (GameSpot)".

Everything else checks out: 8 banks and where they are, Map > Robberies > Big Bank Jobs, the van not parking if you are too close, guard deep inside, only the guard opens the vault (PC Gamer and GameSpot: "can't be picked or blown open"), cash cart, Focus + shoot or grenade/sticky bomb for the deposit boxes, van sticky-bomb trick, Hand over bag / four bags, silenced gun, cloud cameras, instant 4 stars (PC Gamer, PowerPyx), fast motorbike, switching cars and fence/garage drop-off (PowerPyx), marked bills, dye packs, safe-code spots, changing clothes (GameSpot). The u/gerix4 quote matches the live post (2 Dec 23:48 CET) and is marked as a rumour. Writing is specific and easy to read, not filler.


## Fixed by Copywriter (3 Dec 2026 20:32 CET)

1. Backed the $205,000 payout with Brian Mazique's Forbes piece (Yahoo syndicated copy, 3 Dec, https://tech.yahoo.com/gaming/articles/gta-6-bank-vault-pays-120050548.html), added it to `sources:` and Credits, and credited it next to PowerPyx. Dropped "in 5 Minutes" from the title, H1, Quick answer and step-1 image. Title is now "GTA 6 Bank Vault Robbery: Up to $205,000" (40 characters). Title alts were already free of the time claim. Meta/OG come from title and description; description was already clean. The Time and Per minute table rows stay, marked as PowerPyx only. In the body, PowerPyx's 5-minute figure is labelled as his estimate, and no major outlet is said to repeat it. Step-1 was re-rendered: the middle card is now "8 banks have vaults (PC Gamer)" instead of "About 5 minutes". The PNG/webp was checked against the new alt and caption.

2. Removed every citation of the moderator-removed r/gtaglitches thread 1yayxje: the "On 2 Dec a player reported a vault job worth $88,000" sentence, the `sources:` entry, the Credits line for u/TheGreatWaru, and changed the Updated row from "plus two player reports" to "plus one player report".

3. Replaced the rumour-box sentence that credited GameSpot with an impound claim it does not make. It now says: "GameSpot only says that if you get caught, the cops take the bags you carry. No major outlet has tested the trunk trick."

4. Replaced the Taish Gaming copy with the official Rockstar Support post: https://support.rockstargames.com/en-US/articles/2Xfk96a8GyQSMKFrogTzNL/gtavi-title-update-930-087-001-notes-ps5-xbox-series-x-or-s ("GTAVI Title Update 930.087.001 Notes", Last Updated November 30, 2026). Linked that URL on "The 30 Nov update notes (01.003.000) say nothing about vaults" in "Is it patched?". Added the optional half-sentence that the notes do list fixes for alarm and CCTV destruction, and for NPCs not reacting during robberies. (Confirmed on the official page: no mention of vaults.)

5. Inside the spoiler, added "PowerPyx and PC Gamer disagree on the order:" before the PC Gamer sentence, and completed PC Gamer's opposite order (the tip in Chapter 4 after every fence job, and the mission only if you have not finished his jobs).

6. Step 9 now credits the cash drawers and back-office safe to PC Gamer, and the code locations to GameSpot: "(PC Gamer). Safe codes are on sticky notes, screens and guards (GameSpot)."

7. "Save first." now says: "If you get caught, the cops take the bags you carry (GameSpot ...)".

Front matter is still qa: pending and draft: true. npm run build, node scripts/check.mjs and npm run verify all passed.


## Re-check reminders (added by SEARCH 3 Dec 2026 20:33 CET, from Copywriter)
- The official Rockstar Support post now cited names the 30 Nov update 930.087.001; other pages use 01.003.000 (GameSpot). Check whether the page must show or reconcile both numbers.


## Fixed by Copywriter (3 Dec 2026 21:27 CET)

In "Is it patched?", replaced "(01.003.000)" next to the official Rockstar Support link with "(Rockstar calls it Title Update 930.087.001; GameSpot lists it as 01.003.000)".

Added GameSpot's patch article to `sources:` and Credits: https://www.gamespot.com/articles/gta-6-new-patch-may-have-killed-an-xbox-60fps-trick/ (Darryn Bonthuys, 30 Nov). I fetched the article; the headline body and the heading "GTA 6 01.003.000 update patch notes" both use that number.

Checked the rest of the page, including the Updated rows: that parenthetical was the only place 01.003.000 was credited as if it came from Rockstar. The `sources:` label was already "Title Update 930.087.001". Credits now names both numbers and links both articles.

Front matter is still qa: pending and draft: true. npm run build, node scripts/check.mjs and npm run verify all passed.
