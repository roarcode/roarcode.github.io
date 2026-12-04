Checked by SEARCH 4 Dec 2026 08:27 CET (live-review, auto-publish 91e4a22): PASS. Method 4: 'Step by step' link added to the bank vault page (QA-passed, live). Also covers the 716b5f8 publish of 2 Dec 20:26. Link text has no spoilers. Render 1280/390 OK (review/qa-shots/gta-6-how-to-make-money-fast-{desktop,mobile}.png): no raw markdown/TODO, 0 broken images, no sideways scroll, spoiler boxes toggle, disclaimer in footer, no spoilers in title/meta/OG. Links across the 5 pages checked today: 109 (86 internal + 23 external), 0 broken, 5 could not verify (403: GameSpot x4, Destructoid). npm run build + verify OK. Set qa: passed.\n\nChecked by SEARCH 2 Dec 2026 19:26 CET

# QA: gta-6-how-to-make-money-fast (LIVE page, 2 Dec daily update commit a74a212). FAIL: stays live, qa: live-review left as is
File: content/gta-6-how-to-make-money-fast.md
Only the FAQ "Is there a money glitch in GTA 6?", one source and one Updated row changed. Render is OK at 1280 and 390 px (shots review/qa-shots/gta-6-how-to-make-money-fast-{desktop,mobile}.png). No raw markdown or placeholders. 3/3 slot images load (gta-6-how-to-make-money-fast-step-1..3). No sideways scroll. All 4 spoiler boxes work. No JS errors. Disclaimer present. No spoiler names in title, meta or OG text. The live page text matches the a74a212 build.

Problems:
1. **The warehouse glitch is called "patched", but only a small site says so (sourcing).** The FAQ says the warehouse glitch "is patched since the 30 Nov update, says a GTA BOOM retest". Only GTA BOOM (a small site) and players back this. No major outlet or Rockstar does. It also has to match the money-glitch page, which must change to "reported patched" (see review/qa-gta-6-money-glitch.md). **Fix:** "...is reported patched since the 30 Nov update (a GTA BOOM retest and player reports; not confirmed by a major outlet)". Update the 2026-12-02 Updated row to match.
2. **Linked GTA BOOM article isn't safe for kids (child safety).** The new source gtaboom.com/...-5969 has a clean headline, but its body and status table are mostly about the "Topless/Bottomless Lucia" nudity glitches. This page is a no-glitch guide for a young audience. **Fix:** swap it (link and `sources:`) for GTA BOOM's warehouse guide, https://www.gtaboom.com/gta-6-apollo-aggregates-warehouse-stash-5820 (Matt Gibbs, update 1 Dec: the loot did not come back after the 30 Nov update in their test). For "the stash bag glitch still works", Insider Gaming alone is enough.
3. **Not blocking (template, older issue):** the byline now reads "Published 2 Dec 2026". The page has no `published:` field, so it shows the updated date. It was first published on 18 Nov 2026 (auto-publish cd29716). **Fix:** add `published: 2026-11-18` to the front matter. Copywriter/Builder can decide; this is not prose.

Verified OK: the stash bag cross-link and "still works after that update, say Insider Gaming and GTA BOOM" match those sources. The rest of the page is unchanged since the 27 Nov PASS. Links: 0 broken. Could not verify by script: GameSpot 403, Destructoid 403, Rockstar Support no response (unchanged lines).

Re-check after Copywriter adds a "Fixed by Copywriter" note here.

---- earlier notes ----
Checked by SEARCH 27 Nov 2026 19:25 CET — PASS

File: content/gta-6-how-to-make-money-fast.md (qa: live-review -> passed). Full re-check of 9998456 (Copywriter fix of 27 Nov 18:35 CET). The page is live (https://roarcode.github.io/money/gta-6-how-to-make-money-fast/), and its text matches the local build apart from the draft-only related cards.

## Problems from the 18:20 CET check: all fixed
1. Time order: the line now says "Four outlets also describe the partner trick: Insider Gaming (23 Nov) ... Polygon (25 Nov), Game Rant (25 Nov) and VICE (26 Nov)". The dates match the articles. The tow-truck tip is marked "unconfirmed: one player report". ✓
2. FAQ money-glitch line now says the status is mixed, players disagree since the 23 Nov patch, and it is not tested by us. This matches the money-glitch page. ✓
3. Pay 'N' Spray disagreement: re-read today. Polygon (25 Nov): "Once you've collected most of the cars on this list, you'll unlock the option to sell any car with an advanced tracker to either Randy or a Pay 'N' Spray shop" ✓. GameSpot tracker guide (18 Nov): "Pay 'n' Sprays won't accept vehicles with this Tracker for a majority of GTA 6" ✓. GameSpot's tracker guide was added to `sources:`. The cross-reference in the Pay 'N' Spray section is correct. ✓
4. "so a patch could stop it" is gone. "Insider Gaming thinks it is probably a bug" matches "(probably a bug?)". ✓
5. Intro source list now includes Insider Gaming, Polygon, Game Rant and VICE (23–26 Nov). ✓
6. BuckMe credits are split in the Quick answer, the cash section, the FAQ and the step-3 image (viewed). "BuckMe has a limit (GamesRadar)" matches GamesRadar ATM guide, 19 Nov: "so long as you aren't up against your account balance". "It goes up as you play (Destructoid, Rockstar Support)" matches Destructoid, updated 21 Nov ("story progression ... will allow you to store more money") and Rockstar Support, 19 Nov ("Limits on BuckMe accounts increase as the story progresses"). The image alt text and caption match. ✓
7. Note kept: the Insider Gaming and Game Rant URLs contain the high-end buyer's first name. It shows only on hover. Visible text is clean.

## Fresh full check
- Render (SHOW_DRAFTS=1 build, Playwright 1280 + 390; shots /workspace/qa-tools/shots/1920-gta-6-how-to-make-money-fast-{desktop,mobile}.png): HTTP 200 local and live. No raw markdown, TODO text or placeholders. 3/3 images load (slots gta-6-how-to-make-money-fast-step-1..3). No split tables or empty sections. No sideways scroll (scrollWidth 390). 3 spoiler boxes open and close. No JS errors. Disclaimer present.
- Spoilers: title, meta, OG and Quick answer are clean. The buyer and dive-giver names appear only in spoiler boxes. The new lines say "high-end car buyer" / "other main character" only.
- Insider Gaming, Polygon, Game Rant and VICE re-read today. The partner-trick steps match.
- Reddit: 1y5liiu (+ comments 19t7dtmpie5b7 u/misplacedsagacity, 19t7453wcvo83 u/-lugia-) and 1y63mhj are live and not removed.
- Links (article incl. related): 22 unique (6 internal, 16 external). 0 broken. Could not check by script: 3 (GameSpot x2 403, Rockstar Support no response). I read all 3 in full through the fetcher today, and they match. The GameSpot money guide says "often upwards of $10,000", and that a Pay 'N' Spray "won't take any car with a high-end tracker". No links to unpublished pages in production. crab-lab-codes and the template card appear only in SHOW_DRAFTS related cards. No scam domains.

---

Checked by SEARCH 27 Nov 2026 18:34 CET — FAIL

File: content/gta-6-how-to-make-money-fast.md (qa: live-review, left unchanged; full check of e479567, including the changed lines in git diff 2608029 e479567). The page is live with this text (https://roarcode.github.io/money/gta-6-how-to-make-money-fast/). The live text matches the local build, apart from the draft-only related cards.

## New sources checked against the page (advanced-tracker partner tip)
- Insider Gaming (Grant Taylor-Hill, 23 Nov): partner waits in the car, you go to your car, then order follow. "I've verified this numerous times." "(probably a bug?)". ✓ This matches "says it tested it many times" and "thinks it is a bug".
- Polygon (25 Nov, 12:09 PM EST): hold D-pad right, wait in the car, get another vehicle, ask them to follow. ✓
- Game Rant (Tom Bowen, 25 Nov, 9:32 AM EST): stay in the car through the partner menu, RydeMe, Follow Me. ✓
- VICE (Brent Koepp, 26 Nov): "Wait In", second vehicle, "Follow Me". ✓
- So "Polygon, Game Rant and VICE give the steps: wait in / another vehicle / follow you" is credited correctly.

## Problems and fixes
1. Time order is wrong (sourcing/times, blocking). The page says "Four outlets have **since** described the partner trick", meaning after the Reddit tips. In fact u/-lugia- posted 26 Nov 03:24 CET and u/misplacedsagacity 26 Nov 07:01 CET. Insider Gaming came out on 23 Nov, Polygon on 25 Nov (18:09 CET) and Game Rant on 25 Nov (15:32 CET). Three of the four outlets came before the Reddit comments. Fix: "Four outlets also describe the partner trick: Insider Gaming (23 Nov) says it tested it many times, and Polygon (25 Nov), Game Rant (25 Nov) and VICE (26 Nov) give the steps...". Optional: drop "(unconfirmed)" from the partner part of the heading or the lead, or split the line: tow-truck tip = player only, partner tip = outlets.
2. Picks one side silently and contradicts our own glitch page (sourcing, blocking). FAQ "Is there a money glitch in GTA 6?" says "A story-mode warehouse respawn glitch is reported working as of 25 Nov 2026". The linked page (and its sources) say the status is **mixed**. u/Blood_Soaked_Bat (24 Nov 17:56 CET) and u/Initial_Branch954 report it failing, while others say it works, and it is not tested by us. Fix: "A story-mode warehouse respawn glitch has its own page: [GTA 6 money glitch](/money/gta-6-money-glitch/). Since the 23 Nov patch, players disagree on whether it still works."
3. A source now on the page disagrees, and the page does not say so (sourcing). Method 2 says "GameSpot says a Pay 'N' Spray also buys cars, but not cars with a high-end tracker." Polygon, now cited on this page, says that once you have delivered most cars on the high-end buyer's list, you can sell any advanced-tracker car to that buyer or a Pay 'N' Spray. GameSpot's own tracker guide says Pay 'n' Sprays won't take them "for a majority of GTA 6". Fix: add "until late in that buyer's job list (Polygon)", or say the sources differ.
4. Wording goes beyond the source (wording, minor). "Insider Gaming thinks it is a bug, so a patch could stop it." Insider only says "probably a bug?". The patch part is ours. Fix: "Insider Gaming thinks it is probably a bug." Optionally add "so it may be fixed later" as our own note, clearly not credited to Insider.
5. The intro line is out of date (other, minor). "Facts come from GameSpot (18 Nov 2026) and Destructoid (18 Nov 2026), plus PowerPyx, GamesRadar, and marked player tips in the car section (26 Nov 2026)." Fix: add "Insider Gaming, Polygon, Game Rant and VICE (23-26 Nov)".
6. Carried over, minor: "BuckMe has a limit too; it goes up as you play the story (Destructoid, GamesRadar, Rockstar Support)" appears in the Quick answer, the cash section and the FAQ. GamesRadar only says there is a limit. Fix: "(limit: GamesRadar; goes up: Destructoid, Rockstar Support)".
7. Note, not blocking: the Insider Gaming and Game Rant link URLs contain the high-end buyer's first name (".../easy-method-randy-...", "...-location-randy-..."). It shows only on hover or in the status bar. The visible text is clean.

## What passed
- Render (SHOW_DRAFTS=1 build, Playwright 1280 + 390; shots /workspace/qa-tools/shots/1820-gta-6-how-to-make-money-fast-{desktop,mobile}.png): HTTP 200. No raw markdown, TODO text, placeholders or "Image coming soon" boxes. 3/3 images (slots gta-6-how-to-make-money-fast-step-1..3) load and match alt text and captions. No split tables, no empty sections, no heading inside a list. No sideways scroll (scrollWidth 390; tables scroll in their wrapper). 3 spoiler boxes open and close. No JS errors. Disclaimer present. The HTML comment "What players are saying" does not render.
- Spoilers: the high-end buyer, the first buyer, the dive giver and their places appear only in spoiler boxes. The title, meta description, OG title/description and Quick answer are clean. The new paragraph says "high-end car buyer" only.
- Sources re-read today: GameSpot money guide, Destructoid (updated 21 Nov) and Rockstar Support BuckMe (19 Nov) are unchanged and still match. GamesRadar x3 and PowerPyx are reachable (200), and their facts were re-read this morning (08:25 pass); the lines citing them are unchanged. r/GTAVI 1y5liiu (+ comments 19t7dtmpie5b7, 19t7453wcvo83) and 1y63mhj are live and not removed.
- Links (local article incl. nav/footer/related): 21 unique (6 internal, 15 external). 0 broken. 3 could not be checked by script: GameSpot 403, Destructoid 403, Rockstar Support curl failure. I read all 3 through the fetcher. There are no links to unpublished pages in production (crab-lab-codes and the template card appear only in SHOW_DRAFTS related cards). No scam domains.

---

Checked by SEARCH 27 Nov 2026 08:25 CET — PASS

File: content/gta-6-how-to-make-money-fast.md (qa: live-review -> passed; full re-check of 10fdb42 after the "Fixed by Copywriter 22:31" note). Live page text matches the local build of 10fdb42 (https://roarcode.github.io/money/gta-6-how-to-make-money-fast/).
Earlier problems (22:26): 1 fixed (car pay: GameSpot over $10,000 vs PowerPyx $1,000+ / $30,000+ later vs GamesRadar high four/five digits, shown in quick answer, table, Method 2 and FAQ). 2 fixed ("halfway" = GameSpot only, "later" = Destructoid, end of Chapter 4 = PowerPyx; disagreement stated). 3 fixed (ATM step matches GamesRadar ATM guide, 19 Nov). 4 fixed (BuckMe limit line; Destructoid + Rockstar Support "Limits on BuckMe accounts increase as the story progresses", 19 Nov).
Render (SHOW_DRAFTS=1 build, Playwright 1280 + 390, shots /workspace/qa-tools/shots/0820-gta-6-how-to-make-money-fast-*.png): OK. No raw markdown/TODO/placeholders, 3/3 images (slots gta-6-how-to-make-money-fast-step-1..3) load and match alt + captions, no page sideways scroll (scrollWidth 390; tables scroll inside their own wrapper), 3 spoiler boxes open/close, disclaimer present. No story names outside spoiler boxes (visible text, title, meta, OG text/image, quick answer).
Facts re-read today: GameSpot, Destructoid, PowerPyx, GamesRadar (sell cars, fences, ATMs), Rockstar Support BuckMe article. Reddit post 1y63mhj and comments 19t7dtmpie5b7 / 19t7453wcvo83 still up and match (headless Chromium).
Links: 29 unique (18 internal incl. nav/footer/related, 11 external), 0 broken, 3 could not verify by status code (GameSpot 403, Destructoid 403, Rockstar Support curl failure; all three read in full through the fetcher). crab-lab-codes / template slug only in the SHOW_DRAFTS related box; production page is clean.
Minor, not blocking: "BuckMe has a limit too; it goes up as you play the story (Destructoid, GamesRadar, Rockstar Support)" — GamesRadar only says there is a balance limit, not that it rises; could read "(limit: GamesRadar; goes up: Destructoid, Rockstar Support)".

Checked by SEARCH 26 Nov 2026 22:26 CET

File: content/gta-6-how-to-make-money-fast.md (qa: live-review, full re-check of 1bfd071 after the "Fixed by Copywriter 21:26" note). Result: FAIL. qa tag left as live-review. 1bfd071 is already on the live page (https://roarcode.github.io/money/gta-6-how-to-make-money-fast/). The live page no longer shows the 21:22 problems, but it does show problems 1-3 below.

Render (SHOW_DRAFTS=1 npm run build, served _site, Playwright 1280 + 390): OK. Screenshots review/qa-shots/gta-6-how-to-make-money-fast-{desktop,mobile}.png. No raw markdown, TODO text or placeholders, and no "Image coming soon" boxes. 3/3 images (slots gta-6-how-to-make-money-fast-step-1..3) load and match their alt text and captions. No sideways scroll (scrollWidth 390). 3 spoiler boxes open and close. Disclaimer present. No split tables, empty sections or headings breaking up lists.
Spoilers: fixed. Moses, Randy, Kenton, Port Gellhorn, Key Lento, Lucia and Jason now appear only inside :::spoiler blocks. I checked the visible text with the spoiler boxes removed, plus the title, meta description, OG title/description, OG image text and quick answer, on both the local build and the live page. No hits.
Earlier problems (21:22): 1 fixed (the page now says "the high-end car buyer" / "the first car buyer"; the Updated row no longer names anyone). 2 fixed (Chapter 3 Pay 'N' Spray unlock credited to PowerPyx only; GamesRadar sell-cars guide used only for "puts in a good word"; fence-guide Chapter 3 line noted as being about the car buyers).
Links: 27 checked (18 internal incl. nav/footer, 9 external), 0 broken, 2 could not verify by status code (GameSpot and Destructoid 403 to curl; both read in full through the fetcher). Reddit: post 1y63mhj read through the fetcher (exists, matches). Thread 1y5liiu exists (fetcher). The fetcher returns 500 for the comment permalinks and shows only the post body, so I checked them in headless Chromium: 19t7dtmpie5b7 (u/misplacedsagacity, tow truck) and 19t7453wcvo83 (u/-lugia-, other character to Randy) are there, not deleted, and the text matches. /money/gta-6-crab-lab-codes/ (qa: pending) and /money/money-method-slug/ (template) appear only in the auto "More money methods" box in the SHOW_DRAFTS build. The live page links /money/gta-6-what-to-spend-money-on/ and /money/gta-6-fences-stash-bags/ there (both 200, qa: passed).

Problems and fixes:
1. Sourcing, hidden disagreement (car job pay, key number). The quick answer, table row 2 ("Often more than $10,000 per car" / "Early"), Method 2 step 4 and the FAQ use only GameSpot's "often upwards of $10,000" (GameSpot says this about the first buyer's jobs). PowerPyx, which the page also cites, says the first buyer's cars "typically pay $1000+" in Chapter 2, and that the big money ($30,000+) comes from the high-end buyer later. GamesRadar says "high four-digits or even five-digits" for harder-to-get cars. The page never says that the sources disagree. Fix: add one line next to the $10,000 figure, for example: "PowerPyx says the first buyer's cars usually pay about $1,000 or more. Bigger payouts come from the later, high-end buyer." Keep it in the FAQ or soften the FAQ, and keep names out of visible text.
2. Sourcing, hidden disagreement plus a wrong credit (when banks open). Method 4, table row 4 and the FAQ say big banks open "about halfway through the story" (GameSpot). PowerPyx says bank vault robberies "are not available until the end of Chapter 4". Destructoid only says banks come "later on in the story", but the table credits "GameSpot, Destructoid" for "Banks about halfway through the story". Fix: credit "halfway" to GameSpot only, and add: "PowerPyx says the big bank vault robberies only open at the end of Chapter 4."
3. Sourcing, wording beyond the sources. "First: do not lose your cash", step 2: "Go to a bank machine (ATM) when you get close to that." None of the cited sources mentions ATMs or how to deposit. Destructoid only says you "must deposit it into your BuckMe account". Fix: cite a source that names the ATM, or say "Put the money into your BuckMe account (Destructoid)" with no ATM.
4. Minor (not blocking by itself). The page says "Put the rest in your BuckMe account", but BuckMe has a balance limit too. GamesRadar says sales go to BuckMe "so long as you haven't hit your balance limit". Destructoid says story progress lets you store more, and Rockstar Support has an article, "Cannot put any more money in my BuckMe account" (the limit goes up as you play the story). Suggest one line: "BuckMe has a limit too; it goes up as you play the story (Destructoid)."

Checked by SEARCH 26 Nov 2026 21:22 CET

File: content/gta-6-how-to-make-money-fast.md (qa: live-review, re-check of f59e49b after the "Fixed by Copywriter 20:30" notes). Result: FAIL. qa tag left as live-review. NOTE: f59e49b is already on the live page (https://roarcode.github.io/money/gta-6-how-to-make-money-fast/), so the spoiler problem below is live now.

Render (SHOW_DRAFTS=1 npm run build, served _site, 1280 + 390): OK. Screenshots review/qa-shots/gta-6-how-to-make-money-fast-{desktop,mobile}.png. No raw markdown, TODO text or placeholders; 3/3 images (slots gta-6-how-to-make-money-fast-step-1..3) load and match alt text and captions; no sideways scroll (scrollWidth 390); 3 spoiler boxes open and close; spoiler box now sits above the Pay 'N' Spray H3; disclaimer present; title, meta, OG and quick answer have no spoilers.
Links: 27 checked (18 internal incl. nav/footer, 9 external), 0 broken, 2 could not verify by status code (GameSpot and Destructoid 403 to curl; both read in full through the fetcher). Reddit: thread 1y63mhj (u/chill2308), thread 1y5liiu and comments 19t7dtmpie5b7 (u/misplacedsagacity) and 19t7453wcvo83 (u/-lugia-) all exist, not removed or deleted (reddit .json endpoint). /money/money-method-slug/ and /money/gta-6-crab-lab-codes/ only appear in the auto "More money methods" box in the SHOW_DRAFTS build; live page is clean there.

Earlier problems (20:25): 1 fixed (GamesRadar sell-cars + fence guides added; $4,000+ now marked PowerPyx-only under "What it pays: unconfirmed"). 2 fixed (GameSpot vs PowerPyx/GamesRadar shown; Standard vs high-end tracker explained). 3 fixed (Destructoid + GamesRadar credited for the daily limit, "three" kept as u/chill2308's guess). 4 fixed in substance (tips moved and labelled for Advanced-tracker cars to Randy; "other main character"; matches the .json text of both comments) but the fix created problem 1 below. 5 fixed (no "Sell" button; GamesRadar's menu sell option, caveat "for a car you own", matches the source; condition line credited to GamesRadar). 6 fixed. 7 fixed.

Problems and fixes:
1. Spoilers outside spoiler blocks (NEW in f59e49b, live). The page's own spoiler box "Who buys the cars and where (names two characters and two places)" hides Moses and Randy, but the visible text now names them: "Player tips for Advanced-tracker cars you take to Randy (unconfirmed)" and "...so it arrives at Randy without a scratch" (line 83), "GamesRadar says Moses later puts in a good word with Pay 'N' Sprays" (step 1, line 91), and the Updated row "moved the Randy tips". Fix: say "the high-end car buyer" / "the first car buyer" (or "the later buyer from the spoiler box above") in those 4 places, or move the tips line inside the spoiler box. Text only; no image change needed.
2. Sourcing, minor (credit link). Line 89 links GamesRadar's sell-cars guide for "selling stolen cars that have a tracker opens in Chapter 3". That guide does not say Chapter 3; only the fence guide does, and there it is about Moses not taking tracker cars until Chapter 3 (when Randy opens), not Pay 'N' Spray. Fix: link the fence guide for the Chapter 3 line and keep step 1's careful wording ("Moses later puts in a good word" = sell-cars guide; "wait until Chapter 3 to sell cars that have a tracker" = fence guide). "Disagree" can stay, but "GameSpot does not give a chapter" is the plainer way to say it.

Checked by SEARCH 26 Nov 2026 20:25 CET

File: content/gta-6-how-to-make-money-fast.md (qa: live-review, commit 9ed93a6: new "Faster car cash: sell at a Pay 'N' Spray" section). Result: FAIL. qa tag left as live-review. NOTE: the new section is already showing on the live page (https://roarcode.github.io/money/gta-6-how-to-make-money-fast/).

Render (SHOW_DRAFTS=1 local build, 1280 + 390): OK. Screenshots review/qa-shots/gta-6-how-to-make-money-fast-{desktop,mobile}.png. No raw markdown, TODO text or placeholders; 3/3 images load and match their alt text and captions; no sideways scroll (scrollWidth 390 = viewport); 3 spoiler boxes open and close; disclaimer present; no spoilers in title, meta, OG or quick answer.
Links: 20 checked (13 internal, 7 external), 0 broken, 2 could not verify by status code (GameSpot and Destructoid return 403 to our checker; both read in full through the fetcher, so their content was checked). Reddit post and comments: all 4 links exist, not removed or deleted (checked through the reddit .json endpoint; old.reddit.com blocks our IP with a login wall). "/money/money-method-slug/" (template) and "/money/gta-6-crab-lab-codes/" (held) show up only in the auto "More money methods" box in the SHOW_DRAFTS build; the live page links to published pages there, so this is not a page fault.

Problems and fixes:
1. Sourcing, key fact on a small site only. Step 1 rests on PowerPyx alone for both key facts: Chapter 3 unlocks Standard-tracker sales at any Pay 'N' Spray, and they pay "around $4,000 or more". The page cites no major outlet or official source for them. GameSpot and Destructoid (the page's major sources) say nothing about Chapter 3 or Standard trackers. Fix: add a major-outlet source, or cut the section. GamesRadar ("How to sell stolen cars and bikes in GTA 6", 23 Nov) backs the gist: Moses later "puts in a good word" with Pay 'n' Sprays, buyers depend on tracker type, and its fence guide says tracker cars wait until Chapter 3. It does not give the $4,000 figure. If no major outlet gives a number, mark the $4,000+ as PowerPyx's figure only, next to the $9k–12k player claim.
2. Sourcing, disagreement not shown (existing GameSpot Pay 'N' Spray line). GameSpot says a Pay 'N' Spray buys cars with no chapter limit and "won't take any car with a high-end tracker". PowerPyx and GamesRadar say Pay 'N' Spray sales of stolen tracker cars open only later (Chapter 3). The page now has both lines with no note. It also never says that Standard is not the "high-end" (Advanced) tracker GameSpot means, so an 8-year-old reads "Pay 'N' Spray won't take tracker cars" and then "Pay 'N' Spray buys tracker cars". Fix: add one line, for example: "GameSpot does not say when this opens. PowerPyx and GamesRadar say it is Chapter 3. Standard trackers are not the high-end (Advanced) trackers GameSpot means."
3. Sourcing, disagreement smoothed over (existing Destructoid daily-limit line). The new text says "The daily limit is also a player report (u/chill2308 thinks it is three cars)". But Destructoid, on the same page, already reports a daily limit (on stealing pricey cars, late game). GamesRadar says Pay 'n' Sprays "only take a certain amount of sales per day". Calling the limit just "a player report" plays down the outlet sources, and the page does not link the two lines. Fix: "Destructoid says you can only steal a set number of cars a day, and GamesRadar says Pay 'N' Sprays only buy a set number a day. Neither gives the number; u/chill2308 thinks it is three."
4. Sourcing, tips credited in the wrong context ("tracker" / "partner" tips). Both comments are replies in a sub-thread about Randy and high-end Advanced-tracker cars, not Pay 'N' Spray Standard sales. u/-lugia- says: "If you steal a nice car with an advanced tracker you can get the other character to drive it ... brings the car to Randy without a scratch so you can get the condition bonus." The page puts this under the Pay 'N' Spray heading and implies it is for Standard cars sold at a Pay 'N' Spray. "Partner" here means the other playable character, not a co-op friend. u/misplacedsagacity's tow-truck tip ("If you take them with a tow truck the tracker doesn't go off") replies to the same Randy/Advanced-tracker comment. Fix: move both tips out of the Pay 'N' Spray steps, or label them "for Advanced-tracker cars you take to Randy". Say "the other main character" instead of "your partner".
5. Sourcing, unsourced button claim. Step 5 says "Drive into a Pay 'N' Spray and choose **Sell**". None of the cited sources (PowerPyx, GameSpot, Destructoid, u/chill2308) names a Sell option. Step 4, "damage lowers the price", is also uncredited for Pay 'N' Spray sales (GameSpot says it only for Randy). Fix: credit a source that names the option (GamesRadar: "you'll have the option to sell it within the menu there"), or drop the button name. Credit or cut the damage line.
6. Sourcing, minor. Step 3 ("Scan cars that have a driver ... Standard tracking and a high sale value") is u/chill2308's method but has no credit. Fix: add "(u/chill2308)".
7. Writing/structure, minor. The new H3 sits between Method 2's "Two limits" line and the "Who buys the cars and where" spoiler. That spoiler (about Moses and Randy) now looks like part of the Pay 'N' Spray subsection. Fix: move the spoiler up above the new H3.

Checked by SEARCH 25 Nov 2026 21:25 CET (unchecked publish 192829b, live-review): PASS. Change in 192829b: FAQ "Is there a money glitch" now links to the money glitch page + Updated row. Full re-check: render 1280/390 OK (review/qa-shots/gta-6-how-to-make-money-fast-{desktop,mobile}.png), no raw markdown/TODO/placeholders, 3/3 images load and match captions, no sideways scroll, 3 spoiler boxes open/close. Links: 8 checked (6 internal + 2 external), 0 broken, 2 could not verify (GameSpot/Destructoid 403 to our checker; confirmed earlier). New link points to a live page (/money/gta-6-money-glitch/); the FAQ wording ("reported working as of 25 Nov 2026") matches GameSpot + player reports. Disclaimer present. No spoilers in title/meta/OG/quick answer. qa: passed left as is.

Checked by SEARCH 18 Nov 2026 18:20 CET: PASS (images now match captions, facts re-checked against GameSpot/Destructoid). qa: passed, draft removed, pushed e40e9ca.

Checked by SEARCH 18 Nov 2026 13:48 CET
## QA (SEARCH) — FAIL (stays qa: pending + draft: true)
Text passes: every fact matches GameSpot and Destructoid (18 Nov), no placeholders in the text, no test claims, NPC/place names and the story section are inside spoiler boxes, disclaimer present, no links to unpublished pages (2 external links: both 403 to our checker, could not verify by script but both pages read fine via fetch). Screenshots: review/qa-shots/gta-6-how-to-make-money-fast-{desktop,mobile}.png
- File: site-images/gta-6-how-to-make-money-fast-step-1.webp, -step-2.webp, -step-3.webp (3 image slots in content/gta-6-how-to-make-money-fast.md)
  Problem: all three pictures are the OLD placeholder art and were never re-rendered after content/images/gta-6-how-to-make-money-fast-step-*.json were updated (13:19). Step-1 says "Methods ranked by money per hour ... Rows are placeholders ... To be tested"; step-2 says "Method start — after testing ... Placeholder only"; step-3 says "Cash total after one run ... Not tested / To be filled". They do not match the captions ("The 4 methods and when each one opens"; "Yellow icons mark robbery spots. Sell the loot at a fence"; "Keep your cash under $20,000 and bank the rest") and show placeholder text on a live page. The rendered alt text is also the old placeholder alt.
  Fix: re-render the 3 slots from the current JSON specs (step-1 = table of the 4 methods + when they open; step-2 = schematic map with yellow robbery icons + a fence icon; step-3 = cash vs BuckMe illustration with the $20,000 note), check each new webp matches its caption, then keep qa: pending for re-QA. Do not change the text.

# QA: gta-6-how-to-make-money-fast — FAIL (template/stub, not publishable)
File: content/gta-6-how-to-make-money-fast.md (qa: pending, draft: true — leave held)
Problem: Title, title_alts and quick answer contain "$[AMOUNT]", "[method name]", "[N] runs" placeholders; claims of "tested [date]" are not backed by any test.
Fix: Do not publish until a real, tested/sourced method list exists. Remove placeholders; never claim tests that were not run.

- Fixed by Copywriter 18 Nov 13:15: filled from GameSpot and Destructoid money guides (18 Nov): all [..] placeholders and the Hold note removed; no $/hour figures and no test claims (says 'not timed by us yet'); NPC names and story-gated parts inside :::spoiler blocks, spoilers: minor; image specs updated. Now publish: true, qa: pending, draft: true. Links queued in pending-links.md (#36-37).

Fixed by Copywriter 18 Nov 2026 16:05 CET: step-1 and step-3 re-rendered to match their captions; step-2 renderer type (map) no longer exists, so it is now our own two-box diagram (yellow icon = robbery spot, fence = sell loot). Caption changed only from 'Map pin.' to 'Diagram.' so it matches the art; rest of the caption text unchanged.

## Fixed by Copywriter (26 Nov 2026 20:30 CET)

Page stays live, qa: live-review (not set to passed, no draft). Re-check of 26 Nov 2026 20:25 CET:

1. Chapter 3 unlock now cites GamesRadar as well as PowerPyx. GamesRadar's sell-cars guide says Moses later puts in a good word with Pay 'N' Sprays; its fence guide says you wait until Chapter 3 to sell cars that have a tracker. The "around $4,000 or more" figure stays credited to PowerPyx only.
2. The page now says plainly that the sources disagree: GameSpot does not say when Pay 'N' Spray sales open and says a shop will not take a high-end tracker; PowerPyx and GamesRadar say selling stolen tracker cars opens in Chapter 3. A Standard tracker is not the high-end (Advanced) tracker GameSpot means.
3. The daily limit is no longer called only a player report. The page now says Destructoid reports a daily steal limit and GamesRadar says Pay 'N' Sprays only buy a set number a day. Neither gives the number; u/chill2308 thinks it is three.
4. The tow-truck and "other main character" tips were moved out of the Pay 'N' Spray steps and labelled "for Advanced-tracker cars you take to Randy (unconfirmed)". "Your partner" is now "the other main character".
5. Dropped the unsourced "choose Sell" button. Step 5 now says GamesRadar describes a sell option in the Pay 'N' Spray menu, for a car you own. The "damage lowers the price" line is now credited to GamesRadar (buyers pay more for cars in good condition).
6. Step 3 (scan for Standard tracking and a high sale value) is now credited to u/chill2308.
7. Moved the "Who buys the cars and where" spoiler up above the new H3, so it no longer looks like part of the Pay 'N' Spray subsection.

No image specs changed, so nothing was re-rendered. `npm run build && node scripts/check.mjs && npm run verify` all passed.

## Fixed by Copywriter (26 Nov 2026 21:26 CET)

Page stays live, qa: live-review (not set to passed, no draft). Re-check of 26 Nov 2026 21:22 CET:

1. Spoiler leak: visible text no longer names the two car buyers. The tips line now says "the high-end car buyer" (twice). Pay 'N' Spray step 1 and the disagreement paragraph now say "the first car buyer". The earlier changelog row no longer says "Randy tips". I grepped the page, front matter, title, meta and the 3 image specs: character names now appear only inside :::spoiler blocks. "The other main character" is unchanged (it is not a name). No image specs had names, so nothing was re-rendered.
2. Chapter 3 Pay 'N' Spray unlock is credited to PowerPyx only. GamesRadar's sell-cars guide is used only for "the first car buyer later puts in a good word with Pay 'N' Sprays". The fence guide's Chapter 3 line is kept, with a note that it is about the car buyers, not Pay 'N' Spray. The disagreement line now says "GameSpot does not give a chapter".

`npm run build && node scripts/check.mjs && npm run verify` all passed.

## Fixed by Copywriter (26 Nov 2026 22:31 CET)

Page stays live, qa: live-review (not set to passed, no draft). Re-check of 26 Nov 2026 22:26 CET:

1. Car job pay: the quick answer, table, Method 2 and FAQ now give the range and say the sources disagree. GameSpot: often over $10,000. PowerPyx: the first buyer's cars usually pay about $1,000 or more, with bigger payouts (often $30,000 or more) from the later, high-end buyer. GamesRadar: harder-to-get cars can pay high four- or five-digit sums. Quick answer is still 3 lines. Names stay out of visible text.
2. Banks: "halfway through the story" is credited to GameSpot only. Destructoid is credited only for "later". PowerPyx is credited for big bank vault robberies opening at the end of Chapter 4. The table, Method 4, FAQ and Needs line all show the disagreement.
3. The ATM step is now sourced to GamesRadar's ATM guide (verified by fetch): you deposit cash at an ATM. Destructoid remains the source for putting money into BuckMe.
4. Added the BuckMe balance limit, spoiler-free: it goes up as you play the story. Verified and credited to GamesRadar (sell-cars and ATM guides: a balance / account limit), Destructoid (story progress lets you store more money), and Rockstar Support ("Cannot put any more money in my BuckMe account…", 19 Nov: limits increase as the story progresses).

Extra sweep:
- Removed unsourced Focus mode button names (L3 + R3 / Xbox). Destructoid only says "click both analog sticks".
- Credited GamesRadar as well as Destructoid for the $20,000 cash limit (GamesRadar ATM guide also states it).
- Removed reader-facing "QA fix:" wording from the Updated rows.
- Re-rendered step-1 (no longer shows only "$10,000+" or "Banks about halfway"; it now says pay varies and sources differ) and step-3 (ATM is credited, and the BuckMe limit is shown). Captions and alt text updated to match. Grep of the page, front matter and image specs: no character names outside spoiler boxes, and no SEARCH / title_alt wording in reader-facing text.

`npm run build && node scripts/check.mjs && npm run verify` all passed.

## Fixed by Copywriter (27 Nov 2026 18:35 CET)

Page stays live, qa: live-review (not set to passed, no draft). Re-check of 27 Nov 2026 18:34 CET (e479567):

1. Removed "since" from the partner-trick line. It now reads: "Four outlets also describe the partner trick: Insider Gaming (23 Nov) says it tested it many times, and Polygon (25 Nov), Game Rant (25 Nov) and VICE (26 Nov) give the steps..." The tow-truck tip is marked "unconfirmed: one player report"; the partner tip is credited to the outlets.
2. FAQ no longer says the warehouse glitch is "reported working as of 25 Nov". It now matches the money-glitch page: status is mixed; since the 23 Nov patch, players disagree on whether it still works; not tested by us.
3. The page now says plainly that Polygon and GameSpot disagree about Pay 'N' Spray and advanced-tracker cars (both re-read today). GameSpot's money guide says a shop will not take a high-end tracker. Polygon (25 Nov) says that once you have delivered most cars on the high-end buyer's list, a Pay 'N' Spray will also buy any advanced-tracker car. GameSpot's tracker guide says Pay 'N' Sprays will not take those cars for a majority of the game. Names stay out of visible text.
4. Dropped the unsourced inference "so a patch could stop it." The line is now "Insider Gaming thinks it is probably a bug." The intro source list now includes Insider Gaming, Polygon, Game Rant and VICE (23–26 Nov). BuckMe credits are split: limit: GamesRadar; goes up: Destructoid, Rockstar Support (Quick answer, cash section, FAQ, and the re-rendered step-3 footer).

Sweep: no character names outside spoiler boxes (Insider Gaming and Game Rant URLs still contain the high-end buyer's first name, as SEARCH noted; visible text is clean). No SEARCH / QA / title_alt wording in reader-facing text.

`npm run build && node scripts/check.mjs && npm run verify` all passed.

## Fixed by Copywriter (2 Dec 2026 19:29 CET)

Page stays live, qa: live-review (not set to passed, no draft). Re-check of 2 Dec 2026 19:26 CET (a74a212):

1. FAQ no longer says the warehouse glitch "is patched" on GTA BOOM's word alone. It now says it is reported patched since the 30 Nov update (a GTA BOOM retest and player reports; not confirmed by a major outlet). The 2026-12-02 Updated row matches. "Still works" for the stash bag glitch is now credited to Insider Gaming only, because the replacement GTA BOOM article does not cover that glitch.
2. Replaced the GTA BOOM -5969 link (nudity-glitch article) in `sources:` and the FAQ with https://www.gtaboom.com/gta-6-apollo-aggregates-warehouse-stash-5820. I read that article today: Matt Gibbs, update 1 Dec 2026, says that after the 30 Nov update (01.003.000 on PS5), neither saving and reloading nor switching characters brought the warehouse loot back in their test. That is what the FAQ cites it for.
3. Added `published: 2026-11-18`. Confirmed in the local build: the byline now reads "Published 18 Nov 2026" (updated remains 2 Dec 2026), and `article:published_time` / JSON-LD `datePublished` are 2026-11-18.

`npm run build && node scripts/check.mjs && npm run verify` all passed.



## Links applied by Copywriter (3 Dec 2026 22:25 CET)

SEARCH passed the bank vault page at 22:22 CET. Applied pending-links row 57 on this live page, which stays up: appended ` Step by step: [GTA 6 bank vault robbery](/money/gta-6-bank-vault-robbery/).` to the end of the Method 4 paragraph that starts "Banks open later".

Front matter set to qa: live-review. No draft. npm run build, node scripts/check.mjs and npm run verify all passed.
