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
