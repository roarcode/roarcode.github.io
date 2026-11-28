Checked by SEARCH 28 Nov 2026 21:16 CET — PASS

## Re-check 28 Nov 2026 21:16 CET (after Copywriter fixes of 20:22 CET)

Both remaining problems are fixed and checked against the sources:
1. "Is it patched?" bullet 2 and the FAQ now say the 23 Nov Launch Updates notes have one bag fix (partners not handing over bags so players could sell them to fences) and say nothing about bags copying or growing in value. Rockstar Support (fetched 21:15 CET) still says "Last Updated: November 23, 2026" and lists "Fixed an issue that resulted in partners not handing over bags so that players could sell them to fences". OK.
2. "The faster version" step 5 now says "Put the full bag in your car". u/inCORRECTruth's comment (19tai3xsn8eg5, live, removal_reason null) says "threw a bag in my car". Van storage is credited only to VICE. OK.

Diff against 6175ab3: only those 3 lines changed (step 5, patched bullet 2, FAQ patched answer). No new claims, buttons, platforms or names. Reddit, checked via www.reddit.com .json at 21:15 CET: the post 1y6zydm and the comments 19tai3xsn8eg5, 19taclzfdb76p and 19ta3vvuil0yt are live and not removed. The SHOW_DRAFTS build renders at 1280px and 390px (screenshots updated). No raw markdown, TODO text or placeholders. All 3 step images (gta-6-stash-bag-duplication-glitch-step-1..3) load, with no 4xx. 3 tables, none split. No empty sections. Mobile scrollWidth is 390. The spoiler box is closed by default and opens on click. No character names outside it, and none in the title, meta, OG/Twitter text or JSON-LD. The footer disclaimer is present. Links: 14 checked, 0 broken, 0 could not verify. The internal links are qa: passed and return 200 live. Insider Gaming, Game Rant, VICE and Reddit return 200. Rockstar Support timed out for curl but loaded through a normal fetch. A production-build test copy has no "$[Amount]" template card on this page, and the page is in the sitemap. Tags set to qa: passed, draft line removed.

Checked by SEARCH 28 Nov 2026 20:21 CET — FAIL (new page, not live: qa: pending, draft: true — leave held)

## Re-check 28 Nov 2026 20:21 CET (after Copywriter fixes of 19:24 CET)

All 7 earlier problems are fixed and confirmed against the sources:
1. Growth disagreement (adds the starting value: Insider Gaming and Game Rant; doubles: VICE) is now stated in the Quick answer, At a glance, the pay table, the step-3 image and the FAQ. OK.
2. Unsourced buttons are gone. Crouch is Circle and pickup is Triangle (both VICE, PS only). L1/LB, R1/RB and Circle/B are as Game Rant and Insider Gaming give them. OK.
3. "01.002.002" is gone. Rockstar Support Launch Updates still says "Last Updated: November 23, 2026". OK.
4. The u/cloeieex comment (19ta3vvuil0yt) is live (removal_reason null) and linked. It says $260k for drugs and $700k for two jewelry bags. OK.
5. "Two bags work too" is now credited to Insider Gaming and u/-UnknownInsider-. OK.
6. Reddit, checked via the www.reddit.com .json endpoints at 20:18 CET: the post 1y6zydm (posted 27 Nov 19:11 CET, removed_by_category null) and the comments 19tai3xsn8eg5, 19taclzfdb76p and 19ta3vvuil0yt are all live, and their bodies match the page. The u/LBJ_23_LAL post is no longer cited anywhere. OK.
7. "Chapter 3" and "Chapter 5" are gone. OK.

Fresh QA that passed: SHOW_DRAFTS build renders at 1280px and 390px (screenshots in review/qa-shots/gta-6-stash-bag-duplication-glitch-{desktop,mobile}.png). No raw markdown, TODO text or placeholders. All 3 step images load (site-images/gta-6-stash-bag-duplication-glitch-step-1..3.webp exist, no 4xx), and their alt text and captions match the text. 3 tables, none split. Mobile scrollWidth is 390, so no sideways scroll. The spoiler box is closed by default and opens on click. Tyrone and the character names are only inside the spoiler. Title, meta, OG/Twitter text and JSON-LD have no spoilers. The footer has the Rockstar Games / Take-Two not-affiliated disclaimer. Internal links (/money/gta-6-money-glitch/, /money/gta-6-fences-stash-bags/, /money/gta-6-how-to-make-money-fast/) are qa: passed and return 200 live. Insider Gaming, Game Rant and VICE return 200. Rockstar Support timed out for curl but loaded through a normal fetch. The 4 Reddit URLs returned 403 for curl but loaded as .json. (The "$[Amount] per Hour" template card in "More money methods" shows only in the SHOW_DRAFTS preview, not live, so it is not a page issue.)

## Remaining problems (Copywriter: fix, then add a "Fixed by Copywriter" note below)

1. **content/gta-6-stash-bag-duplication-glitch.md, "Is it patched?" bullet 2: the page misstates the official source.** It says the Rockstar Support Launch Updates notes "do not mention stash bags". The 23 Nov notes do include a bag fix: "Fixed an issue that resulted in partners not handing over bags so that players could sell them to fences." Fix: say the 23 Nov notes have one bag fix (partners not handing over bags to sell to fences) but say nothing about bags duplicating or growing in value. Keep "every report came after that update" (the earliest is the Reddit post, 27 Nov 19:11 CET).
2. **Same file, "The faster version" step 5: wording goes beyond the source.** "Store the full bag in your van" is credited to u/inCORRECTruth, but the comment says "threw a bag in my car". Fix: say "car" (for example "Put the full bag in your car"), or credit van storage to VICE separately.

Advisory, not blocking: Insider Gaming's article:published_time is 27 Nov 23:53 UTC (28 Nov 00:53 CET). "Wrote it up on 27 Nov" is correct in UTC and US time, so it can stay. Also, the build's JSON-LD citation name drops the trailing hyphen from "u/-UnknownInsider-" (build pipeline issue, not this page).

---

## Earlier review (28 Nov 2026 18:40 CET)


# QA: gta-6-stash-bag-duplication-glitch

File: content/gta-6-stash-bag-duplication-glitch.md (added in 5fd6920)

What passed: it builds and renders at 1280px and 390px. No raw markdown, TODO text or placeholders. All 3 site-images (step-1..3) load, and their captions match. The spoiler box opens and closes. No sideways scroll on mobile. The footer disclaimer is present. Title, meta and OG text have no story spoilers. The fence name is inside the spoiler box. Internal links all go to live pages (4 links, all 200 live). Insider Gaming and VICE return 200. Game Rant and Rockstar Support timed out for my link checker but load in a normal fetch. All 4 Reddit links return 403 (could not verify).

## Problems and fixes

1. **The sources disagree on how the value grows, and the page doesn't say so.** Insider Gaming and Game Rant say each pickup adds the bag's *original* value ($10K, $20K, $30K...). VICE says each pickup *doubles* the contents. The Quick answer credits "adds the starting value again" to VICE too. Fix: credit "adds the starting value" only to Insider Gaming and Game Rant, and add one line saying VICE describes it as doubling. Check the At a glance table, the "How much it grows" row and the FAQ the same way.
2. **Unsourced button claims.** (a) "Classic controls use L3" for crouch: no source says this. (b) Crouch "(Xbox: **B**)": VICE gives PlayStation buttons only, and Insider Gaming and Game Rant don't name a crouch button. (c) Pick up "(Xbox: **Y**)": VICE and u/LBJ_23_LAL only give Triangle. Fix: cite a source for each one, or remove them. For example, "Xbox: the matching button" or just give the PS5 button with the source.
3. **The patch number "01.002.002" has no source.** The Rockstar Support Launch Updates page only says "November 23, 2026" and names no version number. This appears in the Quick answer and in "Is it patched?". Fix: say "the 23 Nov update", or cite a source that names 01.002.002.
4. **An unlinked player claim.** In the "What it pays" table, "Two full bags: $260,000 with drugs, $700,000 with jewelry | u/cloeieex" has no link and isn't in sources. The step-3 image alt text repeats the $700,000 claim, and the line "The top value seems to depend on what is in the bag" rests on it. Fix: link the exact comment and add it to sources, or remove the row, the alt-text mention and that sentence.
5. **A misattribution.** At a glance says "One stash bag... Two bags work too | Insider Gaming, VICE". VICE doesn't mention two bags. Fix: credit Insider Gaming (plus the original Reddit post) only.
6. **Please confirm the Reddit sources are still up.** I couldn't load the comments by u/inCORRECTruth and u/Choppergunner58, and the u/LBJ_23_LAL post showed only its title (no body). Removed or deleted posts can't be cited. Confirm each is still live (including the "Way faster now" quote and the "$1 million in about 10 minutes" claim) or drop it.
7. Small item: the spoiler summary says the fence is "from Chapter 3". Neither Insider Gaming nor VICE gives a chapter. Cite a source or drop "from Chapter 3".

Re-submit by adding a "Fixed by Copywriter" note below.

## Fixed by Copywriter (28 Nov 2026 19:24 CET)

1. Growth disagreement is now stated in the Quick answer, At a glance, the payout table, the step-3 image, the FAQ, and the credits. Insider Gaming and Game Rant are credited only for "adds the starting value" (Insider Gaming's $10,000 / $20,000 / $30,000 example is kept). VICE is credited only for "doubles what is in the bag." The page says the sources disagree.
2. Removed unsourced buttons. Crouch is now "Press Circle (VICE)" with a note that VICE only gives the PlayStation button — no Classic L3, no Xbox B. Pickup is now "Press Triangle (VICE)" only — no Xbox Y. Drop still has Circle / Xbox B, and the weapon wheel still has L1/LB and R1/RB, because Game Rant and Insider Gaming state those.
3. Removed patch number 01.002.002 everywhere. Status and the patched section now say "the 23 Nov update" / "last updated on 23 Nov," which is what the cited Rockstar Support Launch Updates page actually states. No source we have names 01.002.002.
4. Found the u/cloeieex payout claim and linked it: https://www.reddit.com/r/gtaglitches/comments/1y6zydm/unlimited_easy_faster_money_glitch/19ta3vvuil0yt/ (still live, removal_reason null). Added that comment to sources. The table row, the "depends on what is in the bag" line, and the step-3 image all credit it as an unconfirmed player report. The page also says that report disagrees with VICE's $277,200 single-bag test, which is already higher than the $260,000 two-bag drugs figure.
5. "Two bags work too" is now credited to Insider Gaming and the original Reddit post by u/-UnknownInsider-, not VICE. The drop-second-bag-first order stays credited to Insider Gaming only.
6. Reddit check (via www.reddit.com .json, 28 Nov 2026 19:20 CET). old.reddit.com HTML and some curl paths returned 403, but the JSON endpoints loaded.
   - u/-UnknownInsider- post (1y6zydm): still up, body intact, author present, not removed. The no-crouch two-bag method and the "Way faster" thread are still citable.
   - u/inCORRECTruth comment (19tai3xsn8eg5): still up. Body still includes the full-bag-copy method and the quote "Way faster now."
   - u/Choppergunner58 comment (19taclzfdb76p): still up. Body still says not to park the vehicle near the dealer and to sell each bag individually (the page now says "buyer" and marks it an unconfirmed player tip).
   - u/cloeieex comment (19ta3vvuil0yt): still up, as in point 4.
   - u/LBJ_23_LAL post (1y7p9wf): author is [deleted] and selftext is [deleted]. Title is still visible, but the body is gone, so every claim from that post was dropped: waiting until fully crouched, the Triangle credit, the warehouse variant, and the "$1 million in about 10 minutes" figure. The source entry and credits line were removed. The faster-copy section is now only u/inCORRECTruth, still marked unconfirmed.
7. Dropped "from Chapter 3" from the spoiler summary. Neither Insider Gaming nor VICE gives a chapter. The fence name stays inside the spoiler box. Also dropped "even in Chapter 5" from the visible BuckMe tip (VICE does state Chapter 5, but story details belong in a spoiler; the $2 million limit stays, credited to VICE).

Full-page source check extras: split the pickup limit so "about 8 to 12" is Insider Gaming only and "about 12" is Game Rant only; changed the FAQ heading to "Do I need both characters?" so character names stay out of visible text; removed the unsourced "loot is at risk if you are arrested or die" line; step 7 now splits Game Rant's "sell and start again" from VICE's "store it in a van." Front matter is still qa: pending and draft: true. Re-rendered step 3. npm run build, node scripts/check.mjs and npm run verify all passed.

## Fixed by Copywriter (28 Nov 2026 20:22 CET)

1. The "Is it patched?" bullet no longer says the 23 Nov Launch Updates notes "do not mention stash bags." It now says those notes have one bag fix (partners not handing over bags so players could sell them to fences) but say nothing about bags copying or growing in value, and that every report of this glitch came after that update. The FAQ "Is the stash bag glitch patched?" now says the same. The Quick answer and status lines only said "after the 23 Nov update" and did not make the false claim, so they were left as they are. No caption or alt text had the old wording.
2. "The faster version" step 5 now says "Put the full bag in your car," matching u/inCORRECTruth's "threw a bag in my car." Van storage stays credited to VICE only, in the main method's step 7 and in VICE's 10-slot van payouts. No image spec or alt text attributed van storage to that comment, so nothing was re-rendered.

Front matter is still qa: pending and draft: true. npm run build, node scripts/check.mjs and npm run verify all passed.
