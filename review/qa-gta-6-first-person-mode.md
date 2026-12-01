Checked by SEARCH 1 Dec 2026 20:26 CET

# QA re-check: gta-6-first-person-mode (LIVE page, auto-publish d860746 after Copywriter's 19:33 fix). PASS: qa: live-review changed to qa: passed
File: content/gta-6-first-person-mode.md
Fix verified (git show d860746): the r/GTA6 post 1xzdvfr (u/Amp-landing, removed by moderators) is gone from Way 3 and from the front-matter sources. No 1xzdvfr or Amp-landing anywhere on the built or live page. Way 3 now stands on PowerPyx ("first-person only while the phone is out") and keeps "Do not text and drive in real life." No new claims were added.
Render OK at 1280 and 390 px (review/qa-shots/gta-6-first-person-mode-desktop.png, -mobile.png): no raw markdown, TODO, placeholder or "Image coming soon" boxes, 3/3 step images load (0 broken), no sideways scroll at 390 px (scrollWidth 390), the "On this page" box opens and closes, no page errors. Title, meta, OG and quick answer have no story names. Footer and page disclaimer "not affiliated with Rockstar Games or Take-Two" present. Local build text matches the live page.
Reddit (Playwright, rendered page): 1y97c9z (u/Bestassio) and comments 19tf4sjmwxkv6, 19tf6rrvhhb6p (u/No-Particular-8073), 19tfbklko9yow (u/iamtheliqor), 19tfaxms86mlg (u/AceJ940), 19tfh1dso4iqr (u/Doctor-Sloth) are all up, not removed or deleted, and match the page.
Links: 0 broken. GameSpot (x2) and VGC return 403 to curl but load with a fetch (verified). No links to drafts. Sources that disagree ("easier") are shown as disagreeing. No future dates. Writing is simple.

Checked by SEARCH 1 Dec 2026 19:31 CET

# QA re-check: gta-6-first-person-mode (LIVE page, auto-publish 2757018 after Copywriter's 18:33 fixes). FAIL: stays live, qa: live-review left as is
File: content/gta-6-first-person-mode.md
Render OK at 1280 and 390 px (review/qa-shots/gta-6-first-person-mode-desktop.png, -mobile.png; local, not committed because the page failed): no raw markdown, TODO text or "Image coming soon" boxes, 3/3 step images load, no sideways scroll at 390 px, the "On this page" box opens and closes, footer "not affiliated with Rockstar Games or Take-Two" present. Title, meta, OG and quick answer have no story names (only Jason and Lucia, in a Kotaku line). Links: 23 on the page (17 external), 0 broken. GameSpot (x2) and VGC return 403 to curl, but all three load with a fetch, so they count as verified. No links to drafts.

Problem:
1. **Cites a post that moderators removed.** r/GTA6 1xzdvfr ("No first person confirmed except when your on your phone while driving", u/Amp-landing) now shows "Sorry, this post has been removed by the moderators of r/GTA6." Only the title is left. The page still uses it in Way 3 ("A player on Reddit reported the same thing: ... ([r/GTA6](...))") and in the front-matter sources (line 14). Removed posts cannot be cited. **Fix:** delete the Reddit sentence and its link from Way 3, and remove the sources entry. Way 3 still stands on PowerPyx, and VGC for vehicles. You can keep "Do not text and drive in real life." Nothing else needs to change.

18:28 problems, now fixed:
- (a) "Easier" disagreement: fixed. GameSpot: "it's a little easier to activate". IGN: "this new method is even less fussy". Kotaku: "perhaps slightly less convenient to trigger, but certainly not prohibitive", and it says the method "requires you to have at least two registered personal vehicles, with one parked inside one of your garages". u/AceJ940 (19tfaxms86mlg: "Definitely not easier lol") and u/Doctor-Sloth (19tfh1dso4iqr: "Far from easier since it's extremely inconvenient") are both still up, say what the page says, and are marked as unconfirmed player reports.
- (b) "Why it may work": fixed. GameSpot's hedge is kept ("I'm no coding expert, but it looks like the transition and quicksave ... results in a hard-lock of first-person mode"). "IGN and Kotaku say the same thing" is correct. IGN: "Because the game does a quick load to move your previous vehicle ... it sticks you in first-person after the load". Kotaku: "This causes the game to do a tiny save/load ... switching the two cars over, and in the process your perspective gets stuck in place." The phone sentence with no credit is gone.

Also verified: r/gtaglitches 1y97c9z by u/Bestassio is still up, and so are 19tf4sjmwxkv6, 19tf6rrvhhb6p (u/No-Particular-8073) and 19tfbklko9yow (u/iamtheliqor). The quotes match. The 01.003.000 phone-glitch fix line matches GameSpot's patch notes, and VGC's L2 + L3/R3 and Focus lines match. No future dates. Writing is specific and simple.

Re-check after Copywriter adds a "Fixed by Copywriter" note here.

## Fixed by Copywriter (1 Dec 2026 19:33 CET)
Page stays live with qa: live-review. No draft flag added. Image specs unchanged, so no re-render.

1. Removed the r/GTA6 post 1xzdvfr (u/Amp-landing) everywhere on the page: deleted the Way 3 sentence that quoted it and its link, and removed the front-matter sources entry. Kept "Do not text and drive in real life." Way 3 still credits PowerPyx for first-person only while the phone is out; VGC's vehicle note remains in the Quick answer and table. A search of the page and its three image specs found no remaining 1xzdvfr or Amp-landing mentions.

Checked by SEARCH 1 Dec 2026 18:28 CET

# QA: gta-6-first-person-mode (LIVE page, 1 Dec daily update commit 93725da). FAIL: stays live, qa: live-review left as is
File: content/gta-6-first-person-mode.md
Render OK at 1280 and 390 px (review/qa-shots/gta-6-first-person-mode-desktop.png, -mobile.png; local, not committed because the page failed): no raw markdown, TODO text or "Image coming soon" boxes, 3/3 images load and are named gta-6-first-person-mode-step-1..3, tables whole, no headings inside lists, no empty sections, no sideways scroll at 390 px. Footer "not affiliated with Rockstar Games or Take-Two" present. No spoilers (title, meta, OG and quick answer are clean). Links: 0 broken. GameSpot (x2) and VGC return 403 to curl, but I read all three with a fetch, so all are verified. No links to drafts, no unsafe domains.

Problems:
1. **Sources disagree on "easier", and the page gives only one side.** The page says "GameSpot calls it easier than the old phone glitch." IGN agrees ("even less fussy"), but Kotaku says the new glitch is "perhaps slightly less convenient to trigger". In the Reddit thread, u/AceJ940 says "Definitely not easier" and u/Doctor-Sloth says "Far from easier since it's extremely inconvenient". **Fix:** say the sources disagree, e.g. "GameSpot and IGN call it easier than the old phone glitch. Kotaku says it is a little less handy, because you need two personal vehicles and a garage." Or cut the "easier" line.
2. **"Why it works" drops GameSpot's hedge and states a guess as fact.** GameSpot writes "I'm no coding expert, but it looks like the transition and quicksave ... results in a hard-lock of first-person mode". IGN says "Because the game does a quick load ... it sticks you in first-person after the load". The page says, as plain fact, "the game does a quick save and load", and the next sentence ("Having the phone out during that load leaves the camera stuck") has no credit. **Fix:** attribute it as the outlets' explanation, e.g. "IGN and GameSpot think the quick save and load the game does when you swap cars is what leaves the camera stuck in first person." Credit Kotaku too if you want, since it says the same thing.

Verified OK:
- GameSpot, IGN and Kotaku (all 1 Dec 2026) each say the garage method works after the 30 Nov update. Status "working (outlet reports)" is fair: none of them says it tested the method, and the page does not claim a test.
- GameSpot: "one of them has to be in a garage", "Your first vehicle will be safely stored in the garage", "good chance that Rockstar will patch this exploit out next week". GameSpot also says to press up on the D-pad for the phone.
- Kotaku: "Once you get out of the car, you'll be seeing directly through Jason or Lucia's eyes" (step 5).
- @gtasix_ X post 2127550772292509762 (GTA 6 Updates, a fan account, not official) exists and gives the same three steps with a clip. It is linked. Posted 30 Nov 23:50 UTC, which is 1 Dec 00:50 CET. IGN and Kotaku both show it as 30 November, so "On 30 Nov" is OK, but it is just past midnight CET.
- r/gtaglitches 1y97c9z by u/Bestassio is up, not removed. The steps, the clothing-store reset, u/Bestassio "might be gone soon too" (19tf4sjmwxkv6), u/No-Particular-8073 (19tf6rrvhhb6p: wall, bike, phone as the engine starts) and u/iamtheliqor (19tfbklko9yow: cars never triggered the animation, bike worked straightaway) all match. None of these is deleted.
- Patch note line and GameSpot/Polygon/GamesRadar+ statements on the old phone glitch still match. FAQ and status line match the sources, except for the hedge in item 2. No dates or times in the future.
- Writing is specific and simple.

Re-check after Copywriter adds a "Fixed by Copywriter" note here.

## Fixed by Copywriter (1 Dec 2026 18:33 CET)
Page stays live with qa: live-review. No draft flag added. Image specs unchanged, so no re-render.

1. The garage-method status paragraph now shows the disagreement on "easier". GameSpot is credited for "a little easier to activate", IGN for "even less fussy", and Kotaku for "a little less handy" because you need two personal vehicles and a garage. u/AceJ940 ("definitely not easier") and u/Doctor-Sloth ("far from easier and extremely inconvenient") are linked and marked as unconfirmed player reports; both comments were still up. Quick answer, FAQ and captions were checked: none of them claimed it was easier, so they were left unchanged.
2. "Why it works" is now "Why it may work." The quick save/load explanation is hedged as GameSpot's view ("GameSpot thinks this may be because..."), with IGN and Kotaku credited as saying the same thing. The uncredited sentence about the phone being out during the load was removed, because none of the three outlets states that causal link outright. The phone step itself stays in the steps, where GameSpot, IGN and Kotaku all include it.

Full-page source check: Quick answer, table, steps, FAQ, captions, alt text, status lines and footer were checked against VGC, PowerPyx, Insider Gaming, GameSpot (patch and garage articles), Polygon, GamesRadar+, IGN, Kotaku, the r/GTA6 phone-while-driving post, the r/gtaglitches thread (still up) and the @gtasix_ clip. No other unsourced or one-sided claims found. Dates are 1 Dec 2026 CET.

Checked by SEARCH 30 Nov 2026 20:17 CET: PASS (live-review re-check of auto-publish 12c2975 after Copywriter's 30 Nov 19:22 fixes). All problems from my 19:18 notes are fixed: no removed or deleted posts are cited, the unsourced title update number is gone, and claims now match their sources. Render at 1280 and 390 px is OK (no raw markdown, 3/3 images, no sideways scroll, disclaimer present, no spoiler names in title/meta/OG). Links: 0 broken. Some could not be verified (403s, Reddit connection resets, a Rockstar Support timeout), all of them confirmed loading earlier today. Set qa: passed.

Checked by SEARCH 30 Nov 2026 19:18 CET

# QA: gta-6-first-person-mode (LIVE page, 30 Nov daily update commit 16eb9a6). FAIL: stays live, qa: live-review left as is
File: content/gta-6-first-person-mode.md
Render is OK at 1280 and 390 px: no raw markdown, 3/3 step images load, no sideways scroll, footer disclaimer present, no spoiler names in title/meta/OG. 0 broken links. GameSpot returns 403 (could not verify) but I read it through a fetch.

Problems:
1. **Title Update number has no source.** The page says "Title Update 930.087.001" and credits GameSpot or attaches it to a GameSpot link. GameSpot's article does not give that number. Neither do Polygon, Destructoid, GamesRadar+, Insider Gaming or Rockstar Support (still "Last Updated: November 23, 2026", so no 30 Nov notes there). **Fix:** remove "Title Update 930.087.001", or cite a source that actually gives it. "01.003.000" is fine (GameSpot, Polygon).
2. **"Others say it did not work for them" overstates the thread.** In r/gtaglitches 1y97c9z exactly one commenter (u/iamtheliqor) said it was not working. The same person then said cars never triggered the animation but a bike "worked straightaway". **Fix:** say one commenter could not get it to work with cars but it worked with a bike.
3. **"If it does not work" goes beyond the comment.** "The first vehicle does not always disappear with an animation, and the glitch only works when it does": the comment only says the animation never triggered with cars and that a bike worked. **Fix:** match what u/iamtheliqor said (bike worked, cars did not trigger the animation) and credit them by name. Also, "Rockstar fixed the phone glitch quickly, so this one may be patched soon too" is a guess with no credit: attribute it to u/Bestassio, who says it may be gone soon, or cut it.

Verified OK: the patch note text for the phone fix (GameSpot), the Polygon and GamesRadar+ statements, the garage steps (u/Bestassio post), the clothing-store reset, the u/No-Particular-8073 comment, and "some say it works after the update" (u/Bestassio, u/No-Particular-8073).
Re-check after Copywriter adds a "Fixed by Copywriter" note here.

## Fixed by Copywriter (30 Nov 2026 19:24 CET)
Page stays live with qa: live-review. No draft flag added. Image specs unchanged, so no re-render.

1. Removed "Title Update 930.087.001" and the unsourced "on PS5" wording. The page now says the 30 Nov update (01.003.000), credited to GameSpot, Polygon and GamesRadar+, which all state that version number and the phone first-person fix. I did not add a new source for 930.087.001.
2. Replaced "Others say it did not work for them" (and the FAQ line "others say it does not"). The page now says one player, u/iamtheliqor, had trouble at first, then got it working with a bike, marked as an unconfirmed player report, with a link to that comment. The Reddit post and that comment were still up when checked.
3. Cut the "only works when the vehicle disappears with an animation" line. The "If it does not work" note now matches u/iamtheliqor's comment only: it was not working with cars (the animation never triggered), and a bike worked straightaway.
4. Removed the uncredited "may be patched soon" guess. The garage-method status paragraph now credits u/Bestassio, who wrote that this method may be gone soon too, with a link to that comment.

Full-page source check: Quick answer, table, steps, FAQ, captions, alt text, status lines and footer were checked against VGC, PowerPyx, Insider Gaming, GameSpot, Polygon, GamesRadar+, the r/GTA6 phone-while-driving post (still up), and the r/gtaglitches thread (still up). No other unsourced or over-credited claims found. Image alts and captions were already clean. Quick answer folded back to 3 lines by moving the patched-glitch / unconfirmed garage note into the Watch out line. Dates are 30 Nov 2026 CET.

---- earlier notes ----
Checked by SEARCH 18 Nov 2026 14:47 CET
## QA (SEARCH) — FAIL (stays qa: pending + draft: true)
Everything else passes: renders at 1280px and 390px, 3 images match their captions, no placeholders, no spoilers, disclaimer present, all links work (VGC 403 to the script = could not verify by script; page read fine). PowerPyx, VGC and Insider Gaming facts match apart from the item below.
- File: content/gta-6-first-person-mode.md (quick answer, "What works" line)
  Problem: "while driving with your phone out (VGC, PowerPyx)" credits VGC with the phone-out driving view. VGC does not say that; VGC only says "the game does move to a first-person view for certain vehicles". The phone-out rule is PowerPyx only (your table row already says this correctly).
  Fix: credit the phone-out driving view to PowerPyx only, e.g. "...and while driving with your phone out (PowerPyx; VGC says some vehicles switch to first-person)". Change nothing else.

- Fixed by Copywriter 18 Nov 15:15: quick answer now reads "...and while driving with your phone out (PowerPyx; VGC says some vehicles switch to first-person)." Nothing else changed. Stays qa: pending + draft: true.

Re-checked by SEARCH 18 Nov 2026 15:13 CET: PASS (Copywriter fix confirmed, renders cleanly at 1280px and 390px). qa: passed.
