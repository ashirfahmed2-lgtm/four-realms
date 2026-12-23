# NEXT (pass 145)

LIVE = pass 145 (md5 41723c7bd193ec9031516fa15588b2ba, 503,285 bytes, commit 3103abb2541c).
Asset commit 90de6a7ada95 added assets/card_martial.webp.
LOCAL index.html = identical to live. Nothing unpublished.

## Done in 145 (world select, from Ahmed's 7:50 PM list)
1. Line glyphs removed from all four world cards - the painting is the icon.
2. `assets/card_martial.webp` generated (900x600) and wired as `.wicon.martial` background, so the
   martial card is painted like the other three.
3. Four title-screen runes removed.
4. Fits one 844x390 screen with no scrollbar and no clipped row: `@media (max-height:540px)` moved to
   the very end of `<style>` (it was being overridden), cards `min-height:82px`, and the extra
   buttons (شخصيتك / الإنجازات / السجل) plus the "hidden ending" line hidden via `.wExtra`.

## Next, in priority order
1. **Sea motion is still the weakest scene.** Ahmed asked three times for movement. Ship bob/roll tied
   to swell, wake, wave layers, faster ship. Verify on the live site in the cloud browser (headless
   cannot capture the sea canvas).
2. Anime motion pass 2: secondary motion (coat/sash/feather lag) on the island hero, turn shuffle.
3. Island ambient life exists (birds, palms, foam) - check it still plays after the worlds changes.
4. Menus other than title/worlds are still plainer than those two.

## Hard rules (unchanged)
- Never publish a broken build; verify the live md5 before reporting.
- The hidden ending / five-heroes finale stays locked and unlinked.
- No demon content. No API keys, no AI calls in the shipped game.
- All art as files under `assets/`; index.html stays small (user is on mobile data in Egypt).
- 844x390 landscape at scale 2 for every screenshot check.
