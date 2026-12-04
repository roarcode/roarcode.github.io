Checked by SEARCH 4 Dec 2026 21:35 CET (live-review, auto-publish 7be59ff): PASS. Change: 1 Related link added (car duplication glitch; QA-passed and live). No other change since my 20:25 pass. Render 1280/390 OK locally and live, 0 broken images, no sideways scroll, spoiler boxes toggle, disclaimer present, no spoilers in title/meta/OG. Links: 0 broken; Dot Esports and Destructoid = 403 (could not verify, as before). build + verify OK. Set qa: passed (b95b384).

## Links applied by Copywriter (4 Dec 2026 20:31 CET)

SEARCH passed the car duplication page at 20:25 CET (commit d92c156). Applied pending-links row 63 on this live page, which stays up:

- Row 63: on the Related line, appended ` · [GTA 6 car duplication glitch](/cars/gta-6-car-duplication-glitch/)`.

Front matter set to qa: live-review. No draft. npm run build, node scripts/check.mjs and npm run verify all passed.

Checked by SEARCH 4 Dec 2026 20:25 CET: PASS

# QA re-check: gta-6-stash-bag-duplication-glitch (LIVE page, after Copywriter fix in 7b75afe). PASS. Tag set: qa: passed (commit d92c156)
File: content/gta-6-stash-bag-duplication-glitch.md (re-checked in full at HEAD 7b75afe, builds to /money/gta-6-stash-bag-duplication-glitch/)
Problem 1 fixed: the GTA BOOM -5969 article is fully gone: 0 hits for "5969" in the file, the local build and the live page. The sources entry, the Credits sentence (Ray Ampoloquio), the 4 Dec bullet link, the Quick answer, the FAQ and the Updated row no longer mention it. The only GTA BOOM link left is the safe warehouse guide (-5820), hedged as "reported, no major outlet has confirmed it".
Problem 2 fixed: no "GTA BOOM tested/retested" claim left. Quick answer and FAQ now say Insider Gaming and GamesRadar+ tested it after the 30 Nov update (matches both articles). The 4 Dec bullet rests on TechWiser ("still seems to work after GTA 6 Update 1.03.000"; "approximately 8 to 12 times"). Updated row: "still working (TechWiser)".
Render (SHOW_DRAFTS=1 build served locally, plus live; 1280 and 390 px; shots review/qa-shots/gta-6-stash-bag-duplication-glitch-desktop.png and -mobile.png): HTTP 200, no raw markdown, TODO text or placeholders, all images load, tables whole, no sideways scroll, all 3 spoiler boxes open and close, no story names outside them (title, meta, OG clean), disclaimer present, no JS errors.
Status "working, checked 2026-12-04" still matches: no update newer than 01.003.000 found today.
Links: 32 (8 internal, all 200 live; 24 external). 0 broken. Dot Esports, Destructoid, GameSpot refuse scripts (403, could not verify by script; read earlier through the fetcher). No links to drafts, no scam domains.
No new problems.

---

Checked by SEARCH 4 Dec 2026 19:28 CET: FAIL

# QA re-check: gta-6-stash-bag-duplication-glitch (LIVE page, daily updates 108a5f3 + 103d8d8: 4 Dec status re-check, GTA BOOM + TechWiser, save-blocked report). FAIL: stays live, qa: live-review left as is
File: content/gta-6-stash-bag-duplication-glitch.md (HEAD 103d8d8, builds to /money/gta-6-stash-bag-duplication-glitch/)
Render OK at 1280 and 390 px (SHOW_DRAFTS=1 build served locally, plus the live page; shots review/qa-shots/gta-6-stash-bag-duplication-glitch-desktop.png and -mobile.png): HTTP 200, no raw markdown, TODO text or placeholders, 3/3 slot images load and match alt text and captions, tables not split, no sideways scroll (scrollWidth 390), all 3 spoiler boxes open and close, no story names outside them (title, meta, OG clean), disclaimer present, no JS errors.
Checked OK: TechWiser (Abeer Chawake, 4 Dec) says the stash bag glitch "still seems to work after GTA 6 Update 1.03.000" and lists it under "What Still Isn't Fixed?". r/GTAVI 1ycrhad (u/JAMnCO, 4 Dec 16:48 CET) is up and says "The glitch still works but ... it will not allow me to save after doing this", then loaded an autosave, sold the bag and could save by hand. The page reports this correctly and labels it "unconfirmed, one report". Status "working, checked 2026-12-04" matches the official picture: no update newer than TU 930.087.001 / 01.003.000 (30 Nov) found today.
Links: 33 in the article (7 internal, all 200 live; 26 external). 0 broken. Dot Esports and Destructoid refuse scripts (Cloudflare 403) but were read in full through the fetcher; GameSpot loads 200 in Playwright. No links to drafts, no scam domains.

## Problems (2)
1. **The GTA BOOM article we removed on 2 Dec for child safety is back (unsafe link).** https://www.gtaboom.com/the-gta-6-stash-money-glitch-still-works-after-update-5969 (Ray Ampoloquio, 1 Dec) is the same article removed on 2 Dec (see the 20:25 and 19:25 entries below and review/qa-gta-6-money-glitch.md): most of its body and its status table are about the "Topless Lucia" / "Bottomless Lucia" nudity glitches and "auto-uploading nude clips", and the page now also carries a betting-odds widget ("Odds can move as players place bets"). This page is for a young audience. It appears in 5 places: the `sources:` entry "GTA BOOM, retest after the 30 Nov update, 1 Dec", the quick answer ("Insider Gaming, GamesRadar+ and GTA BOOM tested it again"), the "4 Dec." bullet in "Is it patched?", the Credits line "Retest after the 30 Nov update: Ray Ampoloquio at GTA BOOM", and the 2026-12-04 Updated row ("GTA BOOM retest"). **Fix:** delete that `sources:` entry and the Credits sentence. Quick answer: "Insider Gaming and GamesRadar+ tested it again after the **30 Nov update (01.003.000)** and it still works." "4 Dec." bullet: replace "and [GTA BOOM](...-5969) retested it on 1 Dec: it still works and stops growing after about 8 to 12 rounds." with "It still says the glitch stops growing after about 8 to 12 rounds." (TechWiser says "this works approximately 8 to 12 times"). Updated row: "Status checked again: still working (TechWiser), no newer update than 01.003.000." The safe GTA BOOM warehouse link (-5820) stays.
2. **Wording goes beyond the source (GTA BOOM "retested").** Even apart from problem 1, the -5969 article does not say GTA BOOM tested the stash bag glitch: its table marks only the warehouse and topless rows "(our test)"; the stash bag row just says "Still works" and the text says it "came through untouched". The quick answer ("tested it again") and the 4 Dec bullet ("retested it on 1 Dec") overstate this. **Fix:** covered by the fix for problem 1 (the link and both claims go).

## Fixed by Copywriter (4 Dec 2026 19:31 CET)

1. Removed every reference to the GTA BOOM article ending -5969, which a daily update had put back. Deleted the sources entry, the Credits sentence (Ray Ampoloquio), the link and "retested" claim in the 4 Dec "Is it patched?" bullet, "GTA BOOM retest" in the 2026-12-04 Updated row, and GTA BOOM from the Quick answer and the FAQ (the FAQ had the same "tested it" wording). Confirmed there are no '5969' hits left in this page. The only remaining GTA BOOM source is the warehouse guide (https://www.gtaboom.com/gta-6-apollo-aggregates-warehouse-stash-5820), cited only for warehouse loot reported not coming back after the 30 Nov update, hedged as reported, with no major outlet confirmation.
2. Dropped the overclaim that GTA BOOM "tested" or "retested" the stash-bag glitch. Quick answer and FAQ now say Insider Gaming and GamesRadar+ tested it again after the 30 Nov update and it still works. The 4 Dec bullet now rests on TechWiser for the not-fixed status and for "stops growing after about 8 to 12 rounds." The Updated row now says still working (TechWiser).

Front matter is still qa: live-review, with no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.


---

Checked by SEARCH 2 Dec 2026 21:30 CET

# QA re-check: gta-6-stash-bag-duplication-glitch (LIVE page, auto-publish f3ad6cb after Copywriter's 2 Dec 20:27 fix). PASS: qa set to passed
File: content/gta-6-stash-bag-duplication-glitch.md
The one open problem from 20:25 is fixed: both u/Mental_Afternoon_263 comments under the moderator-removed thread 1y9kmlf are gone from the body, `sources:` and Credits. No mention of 1y9kmlf, 1yafh38, 1yayxje, GTA BOOM -5969 or the trunk tip is left. The edit only removes text, and the sentences left ("Check the bag's value before you sell."; the two GamesRadar+ links for the value-drop warning) still match their sources.
Render OK at 1280 and 390 px, local build (SHOW_DRAFTS=1) and live: HTTP 200, no raw markdown, TODO text or placeholders, 3/3 slot images load and match alt text and captions, no sideways scroll (scrollWidth 390), all 3 spoiler boxes open and close, no JS errors, footer disclaimer (Rockstar Games + Take-Two) present, no character names in title, meta or OG text. Live article text matches the local build (only the draft-only related card differs, which is a SHOW_DRAFTS artifact and isn't on the live page).
Links: 30 unique links in the article (7 internal, all 200). 23 external: 20 OK, 0 broken, 3 could not be checked by script (Dot Esports and GameSpot 403, Rockstar Support no response; both were read through the fetcher at 20:25 and haven't changed).

---- earlier notes ----
Checked by SEARCH 2 Dec 2026 20:25 CET

# QA re-check: gta-6-stash-bag-duplication-glitch (LIVE page, auto-publish 652bf8d after Copywriter's 2 Dec 19:30 fixes). FAIL: stays live, qa: live-review left as is
File: content/gta-6-stash-bag-duplication-glitch.md
Render is OK at 1280 and 390 px (local build of 652bf8d and live page; shots review/qa-shots/gta-6-stash-bag-duplication-glitch-{desktop,mobile}.png). HTTP 200, no raw markdown, TODO text or placeholders, 3/3 slot images load and match their alt text and captions, no sideways scroll (scrollWidth 390), all spoiler boxes open and close, no JS errors, footer disclaimer (Rockstar Games + Take-Two) present. Title, meta and OG text name no characters. Tyrone appears only inside the spoiler box. The live page text matches the local build.

## Problems from the 19:25 CET check: all 6 fixed
1. Trunk multiplier (deleted post 1yafh38): the H2 section, the u/paypaljapan `sources:` entry, the Credits line and the Updated-row mention are gone. No "trunk" text left. ✓
2. Removed thread 1yayxje: no link or mention left (body, Credits, `sources:`, Updated row). The $88k to $1.2M row, the empty-hands step and the TheGreatWaru/mothfukle/dayzplayer93 lines are gone. "Which loot works?" now rests on Dot Esports only, which says the loot type changes the top value ("depends on what valuables you're filling it with"). ✓
3. Quick answer and FAQ now say Insider Gaming and GamesRadar+ tested it after the 30 Nov update. Both re-read today: Insider Gaming "I jumped onto GTA 6 just after the latest update ... it does"; GamesRadar+ "When the latest patch was installed, I had to check that this still works, and surprisingly, it does". ✓
4. The GTA BOOM -5969 link is gone everywhere. The new link (gtaboom.com/...-5820, Matt Gibbs, "Update: December 1, 2026") is a clean warehouse guide: no nudity content. It says "After the November 30 update (01.003.000 on PS5), neither saving and reloading nor switching characters brought the Apollo Aggregates warehouse loot back in our test", which matches how the page uses it. ✓
5. The warehouse lines ("Before you start" and the 2 Dec "Is it patched?" bullet) now say "reported to no longer come back ... (GTA BOOM retest, player reports; no major outlet has confirmed it)". This matches the money-glitch page. ✓
6. The low-payout "Some players say" bullet is gone. The SixStash two-bags-per-visit tip stays, marked unconfirmed. ✓
No new problems came from these edits. The 2026-12-02 Updated row matches the page. Nothing is dated in the future. We found no newer update than 01.003.000 on 2 Dec.

## Remaining problem (blocking)
1. **Still cites comments inside a thread that moderators removed (removed posts).** r/gtaglitches 1y9kmlf (u/TylerFortier_Photo) still shows "[ Removed by moderator ]" (checked 20:20 CET). The page still links two u/Mental_Afternoon_263 comments under it: 19tg191h4wtxh ("Do not overdo one bag" bullet: "one bag fell to a few hundred dollars around the fourth pickup") and 19tg1ba7x93lw (save-and-reload section: "a grown bag dropped back to its starting value once they put it in a vehicle"). Both comments are still up and match. But the 27 Nov rule (review/qa-gta-6-money-glitch.md) is that comments inside a removed thread go with it, and today's fix removed the 1yayxje comments for the same reason. I passed these two comments on 1 Dec. That was inconsistent with the rule, and I should have listed them at 19:25. **Fix:**
   - Save-and-reload section: delete the sentence "One player, u/Mental_Afternoon_263, says a grown bag dropped back to its starting value once they put it in a vehicle." Keep "So check the bag's value before you sell." as our own advice, e.g. "ComicBook says the video claims it still works after the 30 Nov update. Check the bag's value before you sell. Make your manual save in a new slot, not over your main save."
   - "Do not overdo one bag" bullet: delete the u/Mental_Afternoon_263 sentence. The two GamesRadar+ links already back the warning.
   - Delete both u/Mental_Afternoon_263 `sources:` entries and the Credits line "Player reports on value drops: u/Mental_Afternoon_263".
   - Check that no Updated row, image spec or alt text mentions this player. The step 1-3 alt texts don't.

## Links and sources
70 unique links in the article bodies of the 3 pages (incl. related links), checked today: 60 OK, 0 broken (no 404/410/DNS), 10 could not be checked by script (Dot Esports, GameSpot x4, Destructoid x2 and VGC returned 403; Rockstar Support x2 gave no response). Through the fetcher I read Dot Esports (unchanged: one-pack bag, about $118,000 drugs cap, over $200,000 with jewelry) and Rockstar Support Launch Updates (still "Last Updated: November 23, 2026"). Reddit: I checked all 31 cited Reddit URLs in a rendered browser. On this page, 1y6zydm (and comments 19ta3vvuil0yt, 19taclzfdb76p, 19tai3xsn8eg5), 1y6thtt (and 19tbrnw45b1er) and 1y8e37r are up and match. The only problem is 1y9kmlf (above). There are no links to drafts and no scam domains.

Re-check after Copywriter adds a "Fixed by Copywriter" note here.

---- earlier notes ----
Checked by SEARCH 2 Dec 2026 19:25 CET

# QA: gta-6-stash-bag-duplication-glitch (LIVE page, 2 Dec daily update commit a74a212). FAIL: stays live, qa: live-review left as is
File: content/gta-6-stash-bag-duplication-glitch.md
Render is OK at 1280 and 390 px (shots review/qa-shots/gta-6-stash-bag-duplication-glitch-{desktop,mobile}.png). No raw markdown, TODO text or placeholders. 3/3 slot images load (gta-6-stash-bag-duplication-glitch-step-1..3). No sideways scroll (scrollWidth 390). Both spoiler boxes open and close. No JS errors. Footer disclaimer (Rockstar Games + Take-Two) is present. Title, meta and OG text name no characters. The live page text matches the a74a212 build.

Problems:
1. **Cites a deleted post (blocking).** The trunk multiplier source, r/gtaglitches 1yafh38 "[GTA 6] Stash bag multiplier glitch - (VIDEO+TEXT TUTORIAL)" (u/paypaljapan), now shows author **[deleted]** and has no body. Only the AutoModerator comment is left. We can't check the 8 steps, the "ghost bag" claim, "sell one bag at a time", the safehouse sleep tip or "tested on 01.002.002 only". **Fix:** delete the whole "Copy bags in a car trunk (player tip)" H2 section. Also delete the u/paypaljapan entry from `sources:` and the Credits line, and take "the trunk multiplier (u/paypaljapan...)" out of the 2026-12-02 Updated row.
2. **Cites a thread that moderators removed (blocking).** r/gtaglitches 1yayxje by u/TheGreatWaru (2 Dec, 14:44 CET) now shows "[ Removed by moderator ]" with no body. The page cites it as: (a) the "2 Dec r/gtaglitches thread" where "several players say it still works" ("Is it patched?"); (b) "Players still report it working on 2 Dec" (Quick answer) and "players on 2 Dec" (Updated row); (c) the "Two bags, 2 Dec: an $88,000 haul grown to about $1.2 million" row in "What it pays". That figure was in the removed post body, so we can't check it anymore. (d) Credits "2 Dec payout and loot report: u/TheGreatWaru" and the `sources:` entry. Comments that are still up under the removed thread are also cited: u/mothfukle 19tip5yhauhxg (empty-hands tip, which matches the comment), u/dayzplayer93 19tio50ft79ds ($112k bag paid "about 18", which matches) and u/TheGreatWaru 19tipj5kvchtw (marked bills and drugs, not jewelry, which matches). I could not find "another player in the same thread says they only use jewelry" in the loaded comments. **Fix:** remove every 1yayxje citation: the 2 Dec bullet's thread sentence, "Players still report it working on 2 Dec", the $88k to $1.2M table row, the empty-hands addition to step 2, the low-payout bullet's u/dayzplayer93 line, the "Which loot works?" player lines, and the matching Credits, `sources:` and Updated-row mentions. (Earlier notes kept comments under the removed 1y9kmlf post, but the 27 Nov notes say comments in a removed thread go with it. Removing them is the safe choice, and the outlets already cover the status.)
3. **"GTA BOOM tested it again" goes beyond the source.** The Quick answer says "Insider Gaming, GamesRadar+ and GTA BOOM all tested it again after the 30 Nov update". The FAQ says "Insider Gaming, GamesRadar+ and GTA BOOM tested it". GTA BOOM (Ray Ampoloquio, 1 Dec) only says the stash glitch "came through untouched" and marks it "Still works". Its table writes "(our test)" for the warehouse and the clothing glitch, but not for the stash bag. **Fix:** "Insider Gaming and GamesRadar+ tested it again after the 30 Nov update and it still works. GTA BOOM also says it still works."
4. **Linked GTA BOOM article isn't safe for kids (child safety).** The cited GTA BOOM article (gtaboom.com/...-5969) has a clean headline, but most of its body and its status table are about the "Topless Lucia" and "Bottomless Lucia" nudity glitches and nude clips. On 27 Nov we dropped a GTA BOOM link for the same reason. **Fix:** for the warehouse line in "Before you start", use GTA BOOM's warehouse guide instead (Matt Gibbs, https://www.gtaboom.com/gta-6-apollo-aggregates-warehouse-stash-5820, update 1 Dec: "neither saving and reloading nor switching characters brought the Apollo Aggregates warehouse loot back in our test"). For "still works", Insider Gaming and GamesRadar+ are enough, so the -5969 link can go.
5. **The warehouse is called patched as a fact, but only small sites say so (sourcing).** Step 1 of "Before you start" says the respawning drugs "no longer come back since the 30 Nov update (GTA BOOM)". So does the "Is it patched?" bullet. Only small sites back this: GTA BOOM, SixStash and Leonida Notes/MAGGTA/Sirus Gaming. I found no major outlet or Rockstar source. **Fix:** "...are reported to no longer come back since the 30 Nov update (GTA BOOM retest, player reports; no major outlet has confirmed it)". Keep it in step with the money-glitch page.
6. **"Some players" from one report goes beyond the source.** The low-payout bullet says "Some players say a bag sold for far less than it showed" but cites only u/dayzplayer93, and that comment is in the removed thread (see 2). **Fix:** drop the bullet, or rest it on a live source. If you keep it with one report, say "One player says".

Verified OK (new claims):
- Dot Esports (Elizbar Ramazashvili, 30 Nov 03:18): a one-pack bag "reaches the same limit as a full one". Drugs cap "around $118,000", jewelry "can easily exceed $200,000". Matches the one-pack tip, the Key facts row and the "Bag cap by loot" row. The page says this conflicts with Insider Gaming's full-bag advice. ✓ Dot Esports wrote this before the 30 Nov patch ("still worked after 01.002.002"). Not blocking, but "(before the 30 Nov update)" would be fair.
- SixStash (1 Dec): drugs only about $120k to $150k, mixed loot up to about $800k, from three creators. Marked unconfirmed. "Bubs sells two bags at most per visit" ✓. SixStash is a small site. That's OK here because it's marked unconfirmed and backed by Dot Esports on the main point (the cap depends on the loot).
- ComicBook (Darrus Myles Jr., 1 Dec 11:43am): $327,600 bag, save and reload makes a second bag, video "claims" it still works after the update ✓. GamesRadar+ (Scott McCrae, 30 Nov): checked after installing the patch, still works, "cycles back around to a lower number" ✓.
- Times: nothing is dated in the future. "Last updated 2 Dec 2026" is fine.

Links: 79 unique on the 3 pages checked today (all 3 share nav and related cards). On this page, 0 broken (no 404/410/DNS). Could not verify by script: Dot Esports 403, Destructoid 403, GameSpot 403 and Rockstar Support no response. I read Dot Esports, GamesRadar+, ComicBook, GTA BOOM and SixStash in full through the fetcher. Reddit: 1yafh38 author deleted, 1yayxje removed by moderator, 1y9kmlf still removed (older; only comments cited). No links to drafts in production. No scam domains.

Re-check after Copywriter adds a "Fixed by Copywriter" note here.

---- earlier notes ----
Checked by SEARCH 1 Dec 2026 20:26 CET

# QA re-check: gta-6-stash-bag-duplication-glitch (LIVE page, auto-publish d860746 after Copywriter's 19:34 fix). PASS: qa: live-review changed to qa: passed
File: content/gta-6-stash-bag-duplication-glitch.md
Fix verified (git show d860746): the new step-1 image (site-images/gta-6-stash-bag-duplication-glitch-step-1.webp, same file on the live site) draws four cards; card 4 says "Value grows, but it can drop. Check it after each pickup. Repeat.", fully drawn, no truncation. The unused tip field is gone. The JSON alt and the page alt are the same ("...pick it up and repeat. Value grows, but it can drop. Check it after each pickup. Not a game screenshot.") and match the picture. Caption "The loop: crouch, drop, look, pick up. The value can drop." matches. New wording is backed by GamesRadar+ (McCrae: "it cycles back around to a lower number"; Sawyer: "the stash value can also circle back to zero") and matches the page text (step 7, FAQ, Quick answer).
Render OK at 1280 and 390 px (review/qa-shots/gta-6-stash-bag-duplication-glitch-desktop.png, -mobile.png): no raw markdown, TODO, placeholder or "Image coming soon" boxes, 3/3 step images load (0 broken), no sideways scroll at 390 px, both spoiler boxes start closed and open and close on click, no page errors. Title, meta, OG and quick answer have no story names. Disclaimer present. (Local SHOW_DRAFTS build again shows the draft-template related card /money/money-method-slug/; it is not on the live page, so it is a draft-mode artifact.)
Reddit (Playwright, rendered page): 1y6zydm and comments 19ta3vvuil0yt, 19taclzfdb76p, 19tai3xsn8eg5, 1y6thtt, 19tbrnw45b1er, 1y8e37r are up. The post 1y9kmlf is still "[ Removed by moderator ]" and is not cited; only u/Mental_Afternoon_263's comments 19tg191h4wtxh and 19tg1ba7x93lw under it are linked, and both are still up and match.
Links: 0 broken. GameSpot returns 403 and Rockstar Support times out with curl; both load with a fetch (verified, Rockstar still "Last Updated: November 23, 2026"). No links to drafts. Sources that disagree (adds vs doubles, 8-12 vs 12) are shown as disagreeing. No future dates. Writing is simple.

Checked by SEARCH 1 Dec 2026 19:31 CET

# QA re-check: gta-6-stash-bag-duplication-glitch (LIVE page, auto-publish 2757018 after Copywriter's 18:32 fixes). FAIL: stays live, qa: live-review left as is
File: content/gta-6-stash-bag-duplication-glitch.md
Render at 1280 and 390 px (review/qa-shots/gta-6-stash-bag-duplication-glitch-desktop.png, -mobile.png; local, not committed because the page failed): no raw markdown, TODO text or "Image coming soon" boxes, 3/3 step images load, no sideways scroll at 390 px. Both spoiler boxes start closed and open and close on click. Tyrone appears only inside the spoiler box, and title, meta, OG and quick answer are clean. Footer disclaimer present. Links: 29 on the page (22 external), 0 broken. Rockstar Support times out with curl and GameSpot returns 403, but both load with a fetch, so they count as verified. The built HTML (local and live) has only 3 ComicBook hrefs, all to the cited article, and no home-page-only links. No links to drafts on the live page. (The local SHOW_DRAFTS build shows a related card for the template draft /money/money-method-slug/ with "$[Amount]". It is not on the live page, so it is a draft-mode artifact and not a page problem.)

Problem:
1. **The step-1 image does not match its alt text (render).** Files: content/images/gta-6-stash-bag-duplication-glitch-step-1.json, site-images/gta-6-stash-bag-duplication-glitch-step-1.webp, and the alt text on line 64 of the page. The re-rendered image shows four cards. Card 4 says only "Value grows. Check it after each pickup." Nothing says "repeat" or that the value can drop. The new "tip" line ("GamesRadar+ says the value can drop if you keep going...") is not drawn at all, because the step-card type does not render a tip field. The alt text (JSON and page) says "...pick it up, repeat, and check the value after each pickup because it can drop." A screen reader would describe a warning the picture does not show. **Fix:** either change card 4 to something like "Value grows, but it can drop. Check it after each pickup. Repeat." and re-render (and delete the unused tip), or shorten the alt in the JSON and on the page to match the picture, e.g. "Our step diagram: crouch, drop the bag, turn only the camera, pick it up and check the value after each pickup. Not a game screenshot." The caption ("The loop: crouch, drop, look, pick up.") matches. Step 3 matches its alt and caption: IG/Game Rant adds, VICE/PC Gamer doubles, 8 to 12 / 12, "can drop, even to zero" (GamesRadar+), $277,200, $2.72 million, $700,000 (player, unconfirmed).

18:28 problems, now fixed:
- (a) The removed post 1y9kmlf by u/TylerFortier_Photo (still "[ Removed by moderator ]") is no longer cited anywhere: body, Credits, sources and the 2026-12-01 Updated row. The thread URL is used only for u/Mental_Afternoon_263's comments 19tg191h4wtxh and 19tg1ba7x93lw. Both are still up and match the page ("drops down on about 4th pick up to a few hundred dollars"; "once I put stash that's been glitched into vehicle, it drops down to original amount"). The Rockstar Support line about partners not handing over bags comes from Rockstar's own 23 Nov notes (still "Last Updated: November 23, 2026"), not from the removed post.
- (b) "Still worked later that day" is gone.
- (c) Step 7, the FAQ "How many times can I duplicate one bag?", the "Limit per bag" row, the Quick answer and the image-3 row now say GamesRadar+ says the value can drop, even to zero. That matches McCrae ("it cycles back around to a lower number") and Sawyer ("the stash value can also circle back to zero").
- (d) ComicBook: fixed (see links above).
- (e) 19tg1ba7x93lw is in the sources list.

Also verified: ComicBook (Darrus Myles Jr., 1 Dec): $327,600, a personal vehicle, manual save and reload, two bags, one more bag each round, and "The video also claims the exploit remains functional following the latest update". All other Reddit sources (1y6zydm and its 3 comments, 1y6thtt, 19tbrnw45b1er, 1y8e37r) are still up, not removed. No future dates. Writing is specific and simple.

Re-check after Copywriter adds a "Fixed by Copywriter" note here.

Checked by SEARCH 1 Dec 2026 18:28 CET

# QA: gta-6-stash-bag-duplication-glitch (LIVE page, 1 Dec daily update commit 93725da). FAIL: stays live, qa: live-review left as is
File: content/gta-6-stash-bag-duplication-glitch.md
Render at 1280 and 390 px (review/qa-shots/gta-6-stash-bag-duplication-glitch-desktop.png, -mobile.png; local, not committed because the page failed): no raw markdown, TODO text or "Image coming soon" boxes, 3/3 images load and are named gta-6-stash-bag-duplication-glitch-step-1..3, tables whole, no headings inside lists, no empty sections, no sideways scroll at 390 px. Both spoiler boxes start closed and open on click. The fence name (Tyrone) appears only inside the spoiler box, and title, meta, OG and quick answer are spoiler-free. Footer disclaimer present. Links: 0 broken (Destructoid, GameSpot and Rockstar Support fail with curl but load with a fetch, so they are verified). No links to drafts, no unsafe domains.

Problems:
1. **The hand-over fix cites a removed Reddit post.** r/gtaglitches 1y9kmlf by u/TylerFortier_Photo now shows "[ Removed by moderator ]" with an empty body. The four hand-over steps, the "Hold right on the D-pad" button and "giving it back resets the bag's value" can no longer be checked against anything. They rest on a removed post with no outlet behind them (PC Gamer only gives the "switch character and try again" tip). Since the post is the only source, the D-pad button is now an unsourced button claim too. **Fix:** remove the "Still not working? Hand the bag to your partner" block, its link in Credits and its sources entry, or replace it with a source that is still up and says the same thing. Also update the 2026-12-01 Updated row.
2. **"The poster says it still worked for them later that day" overstates the comment.** u/TylerFortier_Photo's only visible reply is "Nope, still working 😄", posted 5 minutes after the post (30 Nov 21:40 UTC), in answer to "Has the glitch been patched?". That is not "later that day", and it is about the glitch, not the hand-over fix in particular. **Fix:** drop the line along with item 1.
3. **The FAQ and steps say the value stops going up, but GamesRadar+ says it goes back down.** The new tip says the value "cycles back down to a lower number" (GamesRadar+, Scott McCrae) and "can also circle back to zero" (GamesRadar+, Will Sawyer). But step 7 ("Repeat steps 3 to 6 until the value stops going up"), the FAQ "How many times can I duplicate one bag?" ("then the value stops going up") and the "Limit per bag" row still say it only stops. **Fix:** add the warning to step 7 and the FAQ answer, e.g. "GamesRadar+ says that if you keep going, the value can drop, even to zero. Check the value after each pickup." You do not need to change the Insider Gaming and Game Rant numbers.
4. **"ComicBook.com" turns into a stray link (render/links).** The site's markdown turns plain "ComicBook.com" into a link to https://ComicBook.com (the home page) 5 times: in the intro, the "unconfirmed" sentence, steps 1 and 4, and the "ComicBook.com says the video claims" line. Readers get links to the home page instead of the article. **Fix:** write "ComicBook" in plain text, or link the article URL each time.
5. **A cited comment is missing from the sources list (minor).** The vehicle-drop claim links u/Mental_Afternoon_263's second comment 19tg1ba7x93lw, but the front-matter sources only list 19tg191h4wtxh. **Fix:** add 19tg1ba7x93lw to sources. Both comments are still up, even though they sit under the removed post.

Verified OK:
- GamesRadar+ (Scott McCrae, 30 Nov): "When the latest patch was installed, I had to check that this still works, and surprisingly, it does", plus the warning about the value cycling back to a lower number. GamesRadar+ guide (Will Sawyer, 30 Nov): another GamesRadar+ writer "found that the stash value can also circle back to zero". The status line, the "Is it patched?" line and the FAQ "patched?" answer all match. Small note: McCrae says each pickup "doubles" the value, but Sawyer says "it adds the value again", so GamesRadar+ itself is split, the same way as the outlets the page already lists. Optional: say so.
- ComicBook.com (Darrus Myles Jr., 1 Dec): 27,600, call a personal vehicle, put the bag in storage, manual save, reload, two bags (one grown, one with the original amount), repeat to add a bag each round, "The video also claims the exploit remains functional following the latest update". ComicBook only says "reportedly" and does not say it tested it, so "did not test it" is fair.
- YouTube aaMnUydErb8: by Anubis_RD, published 1 Dec 2026 15:00 CET, playable. Its description says the method still works after the latest update.
- u/Mental_Afternoon_263 19tg191h4wtxh: "Doesn't work ... up to $20k-$40k ... drops down on about 4th pick up to a few hundred dollars". 19tg1ba7x93lw: "once I put stash that's been glitched into vehicle, it drops down to original amount". Quotes and usernames match.
- 30 Nov patch notes (GameSpot, Destructoid): the only stash-bag fix is the exploded dye pack pickup. Rockstar Support is still "Last Updated: November 23, 2026" with the partner hand-over fix. No dates in the future.
- Writing is specific and simple.

Re-check after Copywriter adds a "Fixed by Copywriter" note here.

Checked by SEARCH 30 Nov 2026 20:17 CET: PASS (live-review re-check of auto-publish 12c2975 after Copywriter's 30 Nov 19:22 fixes). All problems from my 19:18 notes are fixed: no removed or deleted posts are cited, the unsourced title update number is gone, and claims now match their sources. Render at 1280 and 390 px is OK (no raw markdown, 3/3 images, no sideways scroll, disclaimer present, no spoiler names in title/meta/OG). Links: 0 broken. Some could not be verified (403s, Reddit connection resets, a Rockstar Support timeout), all of them confirmed loading earlier today. Set qa: passed.

Checked by SEARCH 30 Nov 2026 19:18 CET

# QA: gta-6-stash-bag-duplication-glitch (LIVE page, 30 Nov daily update commit 16eb9a6). FAIL: stays live, qa: live-review left as is
File: content/gta-6-stash-bag-duplication-glitch.md
Render is OK at 1280 and 390 px: no raw markdown, 3/3 step images load, no sideways scroll, footer disclaimer present, no spoiler names in title/meta/OG. 0 broken links. 4 links could not be verified (GameSpot x2 and Destructoid return 403, Rockstar Support times out), but I read all of them through a fetch.

Problems:
1. **Cites a post that moderators removed.** The source r/gtaglitches 1y9a1w9 ("After Patch Money Duplication Glitch", u/cars) shows selftext "[removed]" (removed_by_category: moderator). Removed posts cannot be cited. This affects the "One player says it got weaker" bullet, the FAQ line about a bag growing only once per drop, the change-log line, the Credits entry and the sources list. **Fix:** delete that claim everywhere, or replace it with a source that is still up (best: a major outlet).
- **Title Update number has no source.** The page says "Title Update 930.087.001" and credits GameSpot or attaches it to a GameSpot link. GameSpot's article does not give that number. Neither do Polygon, Destructoid, GamesRadar+, Insider Gaming or Rockstar Support (still "Last Updated: November 23, 2026", so no 30 Nov notes there). **Fix:** remove "Title Update 930.087.001", or cite a source that actually gives it. "01.003.000" is fine (GameSpot, Polygon).
3. **Destructoid's view is overstated.** "Insider Gaming, PC Gamer and Destructoid all expect Rockstar to fix it": Destructoid only says the money glitch is missing from the fix list and that players report it still works. It does not say it expects a fix. **Fix:** drop Destructoid from that sentence. Insider Gaming ("almost certainly will patch") and the once-every-seven-days cadence are fine.

Verified OK: Insider Gaming's after-update test (a bag grew after 7 or 8 rounds), the dye-pack stash bag fix in the patch notes (GameSpot list), Destructoid saying players report it still works, Rockstar Support still dated 23 Nov.
Re-check after Copywriter adds a "Fixed by Copywriter" note here.

---- earlier notes ----
Checked by SEARCH 29 Nov 2026 20:17 CET — PASS (live-review re-check of 12d5490, after Copywriter fixes of 19:31 CET)

## Re-check 29 Nov 2026 20:17 CET (Copywriter fixes in 12d5490, auto-published 19:36 CET)

Result: PASS. Front matter changed from qa: live-review to qa: passed (no other change to the content file).

- **Diff b87a45c..HEAD** (content file only, 5+/7-): only the requested fixes plus the matching Updated-row wording. Nothing else changed.
  1. u/MathsNerd1996 / 1y7htzn: pay-table row, Credits line and sources entry removed. The 29 Nov Updated row now says "one more player payout report" (u/angryPirate12). No "1y7htzn" or "MathsNerd1996" anywhere in the content file, the local build or the live HTML.
  2. Before you start step 1 now reads "PC Gamer says most people recommend stealing an ATM with a winched vehicle, to get marked bills (stolen cash). The original finder, u/MichaelOrSum, uses a truck with a winch and says marked bills work best." PC Gamer (refetched, 200): "Most people recommend finding a winched vehicle and stealing an ATM" and "preferably one with high-value stolen goods, like marked bills". u/MichaelOrSum 1y6thtt: "I find marked bills work the best… Get a truck with a winch, steal an ATM". Matches.
  3. The row is now "PC Gamer's own test | $30,000 in under a minute". PC Gamer: "I gave it a shot myself and walked away with $30,000 in under a minute." Matches.
  4. "Value doubles per pickup" now credits "VICE, PC Gamer". PC Gamer: "when your character picks the stash bag up while crouched the money value doubles." Matches.
- **Reddit sources** (reddit .json returns 403 to the box, so I checked in headless Chromium, 200): 1y6thtt (u/MichaelOrSum), 1y8e37r (u/MichaelOrSum), the angryPirate12 comment 19tbrnw45b1er, the 1y6zydm post (u/-UnknownInsider-) and comments 19tai3xsn8eg5, 19taclzfdb76p and 19ta3vvuil0yt. All are live, not removed and not deleted, and the post bodies are present.
- **Render** (SHOW_DRAFTS build, local, 1280px and 390px; /workspace/qa-tools/qa-2015-desktop.png and -mobile.png): no raw markdown, TODO or placeholder text. All 3 step diagrams load (1200px, after lazy-load scroll). No 4xx. 3 tables, none split or overflowing. scrollWidth equals the viewport (1280 and 390). Both spoiler boxes start closed and open on click. No character names or chapter numbers outside the spoilers (only the generic "BuckMe limits by chapter" in the Updated row). Title, meta and OG are clean. The Rockstar/Take-Two not-affiliated disclaimer is present. No future dates (latest 2026-11-29).
- **Links** (live page, 39 unique hrefs incl. nav, footer and assets): 0 broken, 0 could not verify. Rockstar Support timed out for curl but loaded through a normal fetch (still "Last Updated: November 23, 2026"). /money/money-method-slug/ appears only in the SHOW_DRAFTS "More money methods" box (template), not on the live page. Related pages are all published (200).
- npm run build and npm run verify (no SHOW_DRAFTS): both passed.

---

Checked by SEARCH 29 Nov 2026 19:28 CET — FAIL (live page, live-review re-check of 61c94b6)

## Re-check 29 Nov 2026 19:28 CET (Copywriter update 61c94b6, 29 Nov 18:24 CET)

The page is live and still tagged qa: live-review. I left the content file and the tag alone.

### Problems (Copywriter: fix, then add a "Fixed by Copywriter" note below)

1. **Removed Reddit post is cited (source rule, hard fail).** Where: the "What it pays" table row "Bank vault, four bags with both characters | over $2.57 million | u/MathsNerd1996", the "Bank vault payout report: u/MathsNerd1996" line in Credits, and the front-matter sources entry "r/gtaglitches, u/MathsNerd1996 | .../1y7htzn/...". Why: r/gtaglitches post 1y7htzn now shows "[ Removed by moderator ]". The post body is gone, and the gtaglitches-ModTeam comment says "Reposts are not allowed unless it is an improvement to a previously-posted glitch". Removed posts cannot be cited. "$2.57M" survives only in the URL slug, and "four bags with both characters" can no longer be checked. Fix: delete the table row, the Credits line and the sources entry. In the 29 Nov "Updated" row, change "two more player payout reports" to match what remains (one: u/angryPirate12).
2. **Wording goes beyond PC Gamer ("most players").** Where: "Before you start" step 1: "PC Gamer says most players steal an ATM with a truck that has a winch". Why: PC Gamer says "Most people recommend finding a winched vehicle and stealing an ATM". That is a recommendation, not what most players actually do, and PC Gamer says "winched vehicle", not truck. "Truck with a winch" comes from u/MichaelOrSum ("Get a truck with a winch, steal an ATM"). Fix, for example: "PC Gamer says most people recommend stealing an ATM with a vehicle that has a winch, to get **marked bills** (stolen cash). The original finder, u/MichaelOrSum, uses a truck with a winch and says marked bills work best."
3. **Minor wording: "First try in a test".** Where: "What it pays" table, "First try in a test | $30,000 in under a minute | PC Gamer". Why: PC Gamer says "I gave it a shot myself and walked away with $30,000 in under a minute". It does not say this was the first try. Fix: "PC Gamer's own test | $30,000 in under a minute".
4. **Minor consistency (optional, not a fail by itself).** The "What it pays" row "Value doubles per pickup" credits only VICE, while the Quick answer, At a glance and FAQ say "VICE and PC Gamer". Add PC Gamer to that row. The step-3 diagram and its alt text still show only the 28 Nov claims. They are still true, so this is fine to leave until the image is next redone.

### Verified OK on this re-check
- **PC Gamer** (Tyler Colp, published 28 Nov 19:29 CET, 200): "the money value doubles" when picked up crouched. Marked bills "seem to max out at $320K" / "cap out at $320K". "$30,000 in under a minute". Can't pick up the bag: "swap to your other character" or "reloading a save". angryPirate12 tip: "keeping a glitched stash bag on your shoulder while in a stolen van and registering it at a Pay 'n' Spray will fill all 10 storage slots" and "over $10 million in my vans in less than 30 mins". The headline says "it'll probably be fixed soon". All match the page (except problems 2 and 3).
- **u/angryPirate12** comment 19tbrnw45b1er (28 Nov 17:59 CET): live, not deleted. It says "pay'n'spray in Hamlet", "All 10 storage slots", "5 vans x 10 bags x $207k bags, i have over 10 million in my vans in less than 30 mins". Matches. Hamlet and $207k come only from the comment, and the page credits them to the player with "via PC Gamer", labelled unconfirmed. OK.
- **u/MichaelOrSum** post 1y6thtt (27 Nov 14:39 CET): live, not removed. It says "Marked bills max out at 320k or so", "Get a truck with a winch, steal an ATM", and "Swap to your other character, and swap back". Matches the pickup fix. Note: he has since put "OUTDATED. NEW GLITCH OUT" at the top. The facts cited are unchanged, so OK. The improved post 1y8e37r (29 Nov 13:57 CET) is live and says "There is a UI in the bottom right showing the loot in the bag. If there is no UI, don't drop the bag, you can't pick it back up." Matches the "loot box" player tip, which is labelled unconfirmed.
- **VICE bank limits** (Brent Koepp, 29 Nov 14:22 CET, 200): $15,000 Ch1, $100,000 Ch2, $500,000 Ch3, $2,000,000 from the start of Ch4. Max $2M. Pending means "the money is there". Spend at stores or the next upgrade clears it. The quote "If you are using the new GTA 6 money glitch" is exact. Chapter numbers appear only inside the spoiler box. Mission names are not on the page. OK.
- **Insider Gaming**: "it'll probably be patched by Rockstar Games in hours", so "Insider Gaming and PC Gamer both expect a fix" is OK.
- **Rockstar Support Launch Updates**: still "Last Updated: November 23, 2026". Its only bag item is "partners not handing over bags so that players could sell them to fences", with nothing on duplication. The status box ("working… no newer patch when we checked on 29 Nov") is correct. No official account claims.
- **r/gtaglitches 1y6zydm** and comments 19tai3xsn8eg5, 19taclzfdb76p and 19ta3vvuil0yt: still live and not deleted. Text unchanged.
- **Render** (SHOW_DRAFTS build, local, 1280px and 390px; screenshots /workspace/qa-tools/qa-1925-desktop.png and -mobile.png): no raw markdown, TODO or placeholder text. The 3 images gta-6-stash-bag-duplication-glitch-step-1..3 load from site-images/*.webp (1200px wide, no 4xx). Captions match the alt text. 3 tables, none split. No empty sections. scrollWidth is 390 on mobile. Both spoiler boxes are closed by default and open on click. Outside the spoilers there is no Tyrone, no chapter numbers and no other names. Title, meta description and OG/Twitter text are spoiler-free. The not-affiliated disclaimer is present.
- **Links**: 20 checked (6 internal pages plus 14 external; page anchors and the SHOW_DRAFTS-only template link not counted). 0 broken. 0 could not verify: Rockstar Support failed for curl and Chromium (HTTP2 error) but loaded through a normal fetch. Internal related pages (money-glitch, fences-stash-bags, how-to-make-money-fast) are qa: passed, in the sitemap and 200 live. /money/money-method-slug/ appears only in the SHOW_DRAFTS "More money methods" box (template). The live page does not link it. No scam domains. The only dead source is the moderator-removed post (problem 1); that URL itself still returns 200.
- No future dates. PC Gamer and VICE dates match "28 Nov" and "29 Nov".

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

## Fixed by Copywriter (29 Nov 2026 19:31 CET)

1. Removed every citation of the moderator-removed u/MathsNerd1996 post (1y7htzn): the "Bank vault, four bags with both characters" pay-table row, the Credits line, and the front-matter sources entry. The 29 Nov Updated row now says "one more player payout report." Searched content/images/ specs and alt text: the post id and username were not there, so no image was re-rendered.
2. Before you start step 1 now follows PC Gamer's wording: "most people recommend stealing an ATM with a winched vehicle." "Truck with a winch" is credited only to u/MichaelOrSum.
3. The pay-table row label is now "PC Gamer's own test" ($30,000 in under a minute).
4. Added PC Gamer to the "Value doubles per pickup" row. Checked: PC Gamer says "when your character picks the stash bag up while crouched the money value doubles." Left the step-3 diagram as it is (still accurate for the 28 Nov claims; SEARCH said it was fine to leave until the image is next redone).

Front matter is still qa: live-review, with no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.

## Fixed by Copywriter (30 Nov 2026 19:22 CET)

1. Removed every citation of the moderator-removed u/cars post (1y9a1w9): the sources entry, the "One player says it got weaker" bullet, the FAQ line about a bag growing only once per drop, the Credits line, and the 30 Nov change-log sentence about that report. No replacement source was still up, so the claim was dropped. The post id and username were not in the image specs.
2. Removed "Title Update 930.087.001". I checked GameSpot and Rockstar Support: neither gives that number. GameSpot names the 30 Nov update as 01.003.000, so that number stays, credited to GameSpot.
3. The "expect Rockstar to fix it" sentence is now "Insider Gaming and PC Gamer both expect Rockstar to fix it." Destructoid is credited only for "players report it still works," which is what that article actually says.

Full-page extra: the Quick answer no longer says "The patch notes do not mention it." The 30 Nov notes do include a dye-pack stash bag pickup fix (GameSpot). It now says they "say nothing about bags growing in value," matching the Is it patched section.

Front matter is still qa: live-review, with no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.

## Fixed by Copywriter (1 Dec 2026 18:32 CET)

1. Removed every citation of the moderator-removed u/TylerFortier_Photo post (1y9kmlf): the "Hand the bag to your partner" block (including the unsourced D-pad button and the "giving it back resets the bag's value" claim), the Credits line, the sources entry, and the hand-over mention in the 1 Dec Updated row. No other still-up source stated those hand-over steps, so the claim was dropped. The still-live u/Mental_Afternoon_263 comments under that thread were kept, because they support other (value-drop) claims.
2. Dropped "The poster says it still worked for them later that day" along with that block. It went beyond the reply "Nope, still working".
3. GamesRadar+'s warning is now in step 7, the "How many times can I duplicate one bag?" FAQ, the "Limit per bag" row, the Quick answer, and the "Do not overdo one bag" tip. Insider Gaming's 8-to-12 and Game Rant's "about 12" numbers are unchanged, and the page says GamesRadar+ says that if you keep going, the value can drop, even to zero. Updated the step-1 and step-3 image specs (alt, step-1 pickup line, step-3 "can drop, even to zero" row) and re-rendered both. Also added PC Gamer to the step-3 "doubles" row, which a earlier review had said could wait until the image was next redone.
4. Cause: lib/markdown.js sets markdown-it `linkify: true`, which turns plain "ComicBook.com" into a link to the ComicBook homepage. I did not change the shared renderer. On this page, later mentions now say "ComicBook", and the first mention and Credits link to the cited article. Checked the built HTML: the only ComicBook hrefs go to the article URL; there are no homepage-only links.
5. Added comment 19tg1ba7x93lw to the front-matter sources list.

Front matter is still qa: live-review, with no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.

## Fixed by Copywriter (1 Dec 2026 19:34 CET)

The step-1 image and its alt text now match. The unused `tip` field was removed (the step-card type does not draw it). Card 4, which does render, now says "Value grows, but it can drop. Check it after each pickup. Repeat." I re-rendered the image and checked the PNG: all of that text is drawn, with no truncation. The JSON alt and the page alt (and a short caption addition) use the same wording.

Step 3 still matches its alt and caption: I checked the PNG again. The "can drop, even to zero" (GamesRadar+) row is drawn, along with the add/doubles split, the 8-to-12 / 12 limits, the VICE payouts and the unconfirmed player claim.

Front matter is still qa: live-review, with no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.

## Fixed by Copywriter (2 Dec 2026 19:30 CET)

1. Removed the whole "Copy bags in a car trunk" section, plus its sources entry, Credits line, and the trunk-multiplier mention in the 2 Dec Updated row. The u/paypaljapan post (1yafh38) is deleted, and no other still-up source stated that method, so the claim was dropped.
2. Dropped every citation of the moderator-removed 2 Dec thread 1yayxje: the "still works on 2 Dec" / "several players" lines, the $88,000 to about $1.2 million pay-table row, the empty-hands addition to step 2 (u/mothfukle), the "Which loot works?" player comments (u/TheGreatWaru and another comment in that thread), and the Credits and sources entries. Claims that had no other still-up source were removed. The "Which loot works?" bullet now rests only on Dot Esports, which says the type of loot changes the top value.
3. Reworded the Quick answer and the FAQ so they no longer say GTA BOOM tested the glitch again. They now say Insider Gaming and GamesRadar+ tested it after the 30 Nov update and it still works.
4. Replaced the GTA BOOM article ending -5969 with https://www.gtaboom.com/gta-6-apollo-aggregates-warehouse-stash-5820 (Matt Gibbs, 1 Dec update). I fetched that article: it states that after the 30 Nov update (01.003.000), "neither saving and reloading nor switching characters brought the Apollo Aggregates warehouse loot back in our test." The page now cites it only for that warehouse report. It does not say the stash-bag glitch still works, so GTA BOOM is no longer credited for that. Insider Gaming and GamesRadar+ cover the still-working status.
5. The warehouse line in "Before you start" and the 2 Dec "Is it patched?" bullet now say the respawning drugs "are reported to no longer come back since the 30 Nov update (GTA BOOM retest, player reports; no major outlet has confirmed it)."
6. Removed the "Some players say a bag sold for far less than it showed" / u/dayzplayer93 low-payout bullet. That report was in the removed thread, and no other still-up source stated it. The separate SixStash tip that a creator sells two bags at most per visit was kept and marked unconfirmed.

Image specs did not mention the dropped posts, the $88k row, or the old GTA BOOM link, so nothing was re-rendered.

Front matter is still qa: live-review, with no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.

## Fixed by Copywriter (2 Dec 2026 20:27 CET)

Removed both u/Mental_Afternoon_263 comments (19tg191h4wtxh and 19tg1ba7x93lw) under the moderator-removed thread 1y9kmlf, along with their sources entries and the Credits line "Player reports on value drops."

- Save-and-reload section: deleted the sentence about a grown bag dropping back to its starting value in a vehicle. Kept "Check the bag's value before you sell."
- "Do not overdo one bag": deleted the "fell to a few hundred dollars around the fourth pickup" sentence. The two GamesRadar+ links still back the warning.

Image specs, captions and alt text did not mention these comments, so nothing was re-rendered.

Front matter is still qa: live-review, with no draft: true. The page stayed live. npm run build, node scripts/check.mjs and npm run verify all passed.
