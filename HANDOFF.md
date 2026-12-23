# HANDOFF — THE FOUR REALMS


## PRIORITY ORDER (set by the user's assistant, 7:56 PM Dec 23)
1. **SEA, VERIFIED BY EYE.** It is his most-complained-about scene. Any change here must be seen in a
   real browser (see "how to capture the sea" below) before it stays. If one layer breaks, ship the
   layers that survive and say which one was dropped.
2. **THE PLAIN PANELS.** Settings, character, achievements, log and the four world intros still wear
   the old dark-plain look. A player meets them within a minute of pressing ابدأ. One painted backdrop
   per screen, content on top, same treatment as world select.
3. **ANIME MOTION PASS 2.** Coat/sash secondary motion and the turn shuffle.
4. **FULL RE-CHECK before 4 PM.** Walk every screen and flow and list what was actually seen, not
   what the code looks like. Check these five on every screen touched: wrong hero on deck, unlabelled
   icons, elements under the HUD, scrollbars, clipped rows.

## How to capture the sea headlessly (it works - do not skip verification)
rAF in a headless screenshot never ends, so the shot hangs. Cap it before the game script runs:
put `<script>(function(){var n=0;var raf=window.requestAnimationFrame.bind(window);
window.requestAnimationFrame=function(cb){if(n++>420)return 0;return raf(cb);};})();</script>`
in `<head>`, then a driver that does `window.landOnIsland=function(){}` at 150 ms (stops auto-dock) and
`P().pos={x:SEA_SIZE/2,y:SEA_SIZE/2}; sea.dockLock=true; FR.go('pirate')` at 700 ms.
Screenshot with `--headless=new --virtual-time-budget=9000 --window-size=844,390 --force-device-scale-factor=2`.
Two shots at different budgets + a PIL pixel diff on a water-only crop is how "the sea moves" was proven
(25% of water pixels changed with the ship still).

Written for an agent who has never seen this code. Read this before touching anything.

Deadline the user was given: **Thursday 24 Dec 2026, 4:00 PM Cairo** (moved from 9 AM). Quality outranks the clock.

LIVE = pass 145 (md5 41723c7bd193ec9031516fa15588b2ba, 503,285 bytes, commit 3103abb2541c). World select rebuilt: painted cards on all four worlds (card_pirate/sword/arcane/martial.webp), all line glyphs removed from cards, four title-screen runes removed, and the screen now fits 844x390 with no scrollbar and no clipped row (extra buttons + the 'hidden ending' line are hidden under max-height:540px via .wExtra). Asset commit 90de6a7ada95 added assets/card_martial.webp.
LOCAL index.html = identical to live (nothing unpublished).


---

## 1. Where things are

| | |
|---|---|
| Live game | https://ashirfahmed2-lgtm.github.io/four-realms/ |
| Repo | https://github.com/ashirfahmed2-lgtm/four-realms (Pages serves `main` / root) |
| Working file | `/workspace/four-realms/index.html` (single file, no libraries, no network calls) |
| Art | `/workspace/four-realms/assets/` — 91 `.webp` files, loaded by relative path |
| Backups | `index_passNNN.html` next to it, one per published pass |
| This session's live build | pass 129 — **490,091 bytes, md5 `5c538bf15bd3a87650902d5cecaa08c6`** |

**Before you start:** run `md5sum index.html` and `stat -c%s index.html`. If they do not match the two numbers above, someone published after this file was written — read the newest `index_passNNN.html` and the live page before assuming the local file is what is deployed.

The game is Arabic, RTL, mobile-first, landscape, touch. Egyptian colloquial copy. It saves locally in `localStorage`. **No API keys, no AI calls, no subscriptions — the user explicitly refused those.** Keep it that way.

---

## 2. What is built and working

- **Entry moment** — full-bleed painted establishing shot, title, one line, gold button. A gold progress bar with a percentage counts real image loads. Entry image loads first and unlocks the button; the rest streams behind it. Tap skips. 3.6 s on first launch, 1.5 s after (`localStorage.fr_entry`), hard cap 12 s.
- **Hero** — the character the user chose, drawn from generated art, never a placeholder, never rotating. Four-direction walk (down / up / side, side mirrored for left), three stride frames each, hit-reaction frame. Attack frames: wind-up, mid-swing, follow-through, block.
- **Combat** — arena duel uses the drawn frames; turn buttons drive the same swing through `window.__swingUntil` / `__blockUntil`.
- **Open maps** — 3600×2401 tiled worlds, no interior walls, no boundaries. 150 crowd NPCs on the sword map, each walking its own small route (home point → waypoint → pause).
- **Pirate sea** — 10000×10000 painted water (tiled pattern), 50 islands on five rings (`950 + band*880`), each drawn from one of four painted island sprites with a shallow-water halo. 14 roaming pirate ships hunt the player and start a naval battle on contact.
- **Landing** — sailing within 95 px of an island puts the player on it **on foot** in the walkable island scene. No panel, no tabs, no button.
- **Pirate mission chain** — verified end to end (see §5).
- **System panels** — `sysPanel(label, big, rows)`: level up and mission steps appear as a panel with numbers, not a chat line.

## 3. What is NOT built (priority order for the deadline)

Work top down. Each line names where the work goes.

1. **Island-freed panel and reputation panel.** `sysPanel` already exists; add calls where the island quest reaches `q = 3` and where `p.rep` changes. Search `st2.q = 3` (two sites: pirate and the shared path) and `p.rep +=`.
2. **Landmarks on the horizon.** In the sea `draw()` and the open-map draw, add distant silhouettes beyond the play area so the world reads bigger than the screen. No new systems.
3. **Mission variety — timed and gathering variants.** `islTalk()` holds the pirate chain as a step machine on `s.q` with `s.net` / `s.crate`. `QTPL` (quest templates) and `QPLACE` already hold name/place pools per world. Add step types there; keep the rule that the world is walked, not tapped.
4. **Depth in the other three worlds.** `AREAS.sword / martial / arcane` are the map definitions; `islTalk()` branches `if (ISL_W !== 'pirate') { areaTalk(n); return; }` — that is where their mission logic lives.
5. **Per-island unique terrain.** All 50 islands land in the same painted island scene today. The island's name, band and quest state are per island; the ground and the people are shared. Making fifty distinct shores is the largest remaining job and needs new art in `assets/`.

Known cosmetic debt: `renderIslandSheet()` (the island description panel) is still reachable from the island list and still uses a drawn illustration plus a visible scrollbar. It is no longer on the landing path.

## 4. Code map — where to look

Search these exact names.

| Thing | Where |
|---|---|
| Entry overlay markup | `<div id="entry">` near the top of `<body>` |
| Entry CSS | `#entry{` in the `<style>` block |
| Preloader + skip logic | IIFE immediately after `function refresh() { render(); }` |
| Level up / XP | `gainXP(world, amount)`, `xpNeed(lvl)` |
| System panel | `sysPanel(lbl, big, rows)` |
| Sea constants | `const SEA_SIZE = 10000;` |
| Sea screen | `function startSea` region — `frame()` and `draw()` inside it; `sea` object holds `foes`, `dockLock`, `battleCool` |
| Island placement | `buildIslands()`, `islands()`, `islandById(i)` |
| Landing | `landOnIsland(i)` — called from the sea frame loop when `bestD < 95` |
| Old island panel | `openIsland(i)` → `renderIslandSheet()` → `paintIslandArt(it)` |
| Walkable island scene | `startIsland()` (big), `drawPerson()`, `arrive(n)`, `islTalk(n)`, `islState()` |
| Map definitions | `const AREAS = {` (tiles, npcs, items, land ellipse, start point) |
| Hero sprites | `const WALK2_SRC =` (4 dirs × 3 frames), `const HURT_SRC =` |
| Attack sprites | `const ATK_SRC =` / `ATK_IMG`, used in `duelBody()` |
| Field-screen hero | `drawHero()` — uses `WALK2` |
| Crowd sprites | `const CROWD_FIG = {}` |
| Painted island sprites | `const ISLE_IMG2 = [1,2,3,4]` → `assets/isle_N.webp` |
| Water texture | `const WATER_IMG` → `assets/sea_water.webp`, tiled via `createPattern` |
| Naval battle | `startSeaBattle(cfg)`, `encounterFor(band)` |
| Test hooks | `window.__isl`, `window.__islData`, `window.__areaInfo`, `window.__areaGo`, `window.__areaFrame`, `window.__skipIntro` |

## 5. How to test

Everything below runs in the **workspace** box (`chrome` lives there; `/memory` and `tools` do not).

**Drive a screen headlessly.** Copy `index.html` to a scratch file, inject a driver `<script>` before `</body>`, and run:

```bash
google-chrome --headless --disable-gpu --no-sandbox \
  --virtual-time-budget=2500 --window-size=844,390 \
  --force-device-scale-factor=2 --screenshot=/downloads/shot.png \
  file:///workspace/four-realms/_test.html
```

Always run from `/workspace/four-realms/` so relative `assets/` paths resolve. Read the shot back with `tools read --file-path /downloads/shot.png`. For state instead of pixels, use `--dump-dom` and set `document.title` to the values you want to read.

Two hazards: headless Chrome sometimes hangs on `--screenshot` with big canvases — wrap it in `timeout 30` and retry once; and virtual time barely advances `requestAnimationFrame`, so motion does not animate in screenshots. Drive the state directly and call `window.__areaFrame()` yourself.

**Island test recipe (this one cost hours — follow it exactly):**

```js
landOnIsland(0);                       // land on island 0
var st = window.__isl;
st.intro = 9;                          // talks are gated on intro > 1.2
st.x = target.x; st.y = target.y;      // target from window.__islData.npcs / .items
st.lastId = '';
for (var i = 0; i < 10; i++) window.__areaFrame();   // let real frames run
document.getElementById('overlay').querySelectorAll('button')[0].click();  // close like a player
```

**The lesson:** `ACT.closeSheet()` hides the box but leaves `sheetOpen` true, so every later conversation is silently refused and the quest looks stuck. Close dialogues by clicking the sheet's button, exactly as a player would. Teleport far away (`start.x+500`) between NPC visits or `st.lastId` will suppress the next talk.

**Full-flow test before every publish** — all of these must report no error:

```js
FR.go('sword'); FR.acts.swClan({dataset:{id:'plum'}}); FR.acts.swFight({dataset:{k:'duel'}});
FR.acts.swFlee(); FR.acts.goArea({dataset:{w:'sword'}});   // crowd must be 150
FR.go('pirate'); landOnIsland(1);
FR.acts.goArea({dataset:{w:'martial'}}); FR.acts.goArea({dataset:{w:'arcane'}});
```

**Verified chain (pass 127):** accept → net → hand-in `q1` (+40) → crate → hand-in `q2` (+60) → foe offers the fight. If a change touches `islTalk`, `arrive` or `islState`, re-run this before publishing.

## 6. How to publish

1. `tools cloud_browser_scheduler acquire --url 'https://github.com/ashirfahmed2-lgtm/four-realms/upload/main' --save-cookies --json` → take `lease_id`. (If a previous lease still holds the saving browser, release it first.)
2. `tools cloud_browser find --lease-id L --tab-id 1 --query 'choose your files file input'` → ref.
3. `tools cloud_browser upload-file --lease-id L --tab-id 1 --ref R --file-path /workspace/four-realms/index.html`. Multiple `upload-file` calls to the same input accumulate into one commit. Assets go to `.../upload/main/assets` the same way.
4. `sleep 9`, find `Commit summary textbox`, `form-input` the summary.
5. Find and click `commit directly to the main branch radio`, then re-find `Commit changes button` and click it.
6. **Verify the live bytes.** Pages lags 45–90 s:

```bash
for i in $(seq 1 9); do M=$(curl -s "https://ashirfahmed2-lgtm.github.io/four-realms/?v=$i$RANDOM" | md5sum | awk '{print $1}');
  echo "$i $M"; [ "$M" = "<local md5>" ] && { echo LIVE_MATCH; break; }; sleep 8; done
```

7. `tools cloud_browser report --lease-id L --website github.com --outcome success --did submitted` and `--website ashirfahmed2-lgtm.github.io --did found`, then release the lease.

**Never publish a build that has not passed the full-flow test.** The link must work at every moment; that is a standing instruction from the user.

**Upload assets before the HTML that references them**, and confirm the asset URLs return 200 before pushing the HTML. Otherwise there is a window where the live page asks for files that are not there yet.

## 7. Working rules that are not negotiable

- The hero must be the character the user chose. No placeholders, nothing code-drawn where painted art is possible — he rejects geometric art outright.
- Animation is drawn frames with the weapon in the hand. Walking moves the body; it does not slide the sprite.
- **No button sheets.** Missions are accepted by walking to a person, items are picked up by touch, delivery is by walking, fights are by swinging. The only optional screen is the inventory.
- Islands are landed on, not described in a panel.
- Arabic RTL, Egyptian colloquial. Never leave Latin tokens inside an Arabic sentence. Re-read every sentence after editing copy.
- Every visible string, name and number must be real Arabic with no `undefined` or `NaN`.
- Test at 844×390 landscape, scale 2, and actually look at the screenshot. Clipped rows, labels under the HUD and duplicates are caught by eye, not by DOM checks.
- The hidden ending and the link between the worlds stay locked. No demon content anywhere.
- Report honestly. If something is unverified, say so — do not claim a feature works because the code looks right.

## 8. Assets

`assets/` holds 91 webp files. Most are `im_NN_<md5>.webp`, produced by extracting every `data:image/...;base64,` string out of the HTML (the pattern is: regex the base64, name the file by the md5 of that base64, replace the data URI with the relative path). Tiles are `tile_sword_*.webp`. Islands are `isle_1..4.webp`. Water is `sea_water.webp`.

To add art: generate it, chroma-key it to transparency (green → alpha; **cast to float before multiplying, or int16 overflows and the key silently fails**), crop to the alpha bbox, normalise to a common canvas so frames do not jitter, save as webp, drop it in `assets/`, reference it by relative path. Do not embed images in the HTML — the file was 6.7 MB when it did and the user is on mobile data in Egypt.

## Update - pass 135 (2026-12-23 17:33 EET)

Live: pass 136, md5 3e63374f34edf94d5ab39eeda9491775, 497,240 bytes.
(pass 135 = 496,467 bytes, md5 ebad8b1dd9d285c38a164cb43f8dc1b2)
Commit: see git log - "pass 135: pirate hero walks with drawn frames; deck hero fix".

Done this pass:
- Pirate hero now walks with DRAWN frames: assets/walkp_d_1..3.webp (front) and assets/walkp_s_1..3.webp (side).
  Wired in WALK2_SRC.pirate. Root cause of the sliding hero: WALK2_SRC only ever had a 'sword' key.
- Sea deck hero was hardcoded to the sword hero (FIG2.sword.p); now FIG2.pirate.p.
- Pass 136: anime walk timing (contact frame held ~44% of the cycle, passing frame snaps, short beat),
  plus a cross-fade into the next frame and squash/stretch so nothing pops.
- Island ambient life: crowd NPCs walk with stride + idle breathing, drifting cloud shadows, sun dapple, gulls.

Open items, in priority order (parent's order):
1. Anime motion on the walk: timing (hold the contact frame, faster passing frame), in-betweens, secondary
   motion on coat tails / sash / hat feather, direction-change shuffle. Same treatment for crowd NPCs.
2. Sea screen: moving water layers (3 speeds/directions) + foam, ship bob/roll tied to the swell, wake that
   grows with speed, faster base speed (150 -> 250) plus a sail-faster control.
   NOTE: sea-specific edits were written, then reverted before publishing because the sea canvas does not
   render in the headless harness (blank canvas, screenshot hangs). Fix the harness FIRST: FR.go('pirate')
   renders the HUD but the sea canvas never paints in headless; the rAF loop never settles, so wrap the
   screenshot in `setTimeout(()=>{window.requestAnimationFrame=()=>0},1400)` and budget 2200ms.
3. Minimap: replace the dot scatter with a real map (sea shape, island shapes at real positions, ship arrow
   turned to heading). If it cannot read at a glance, remove the panel.
4. Four top-left icon buttons: label them in Arabic or fold into one labelled menu.
5. Joystick side: force LEFT in every scene (it is left on the island, right on the sea).
6. Title screen and world-select: painted art, one painted scene per world card.
7. Mission decline line; X close on every panel and notification.
8. Island water: animated shoreline foam + moving shallows; palm sway.
9. Searching mission variant; depth in the other three worlds; distinct terrain per island.

## Update - passes 137-142 (2026-12-23 19:40 EET)

Live: pass 142, md5 bcd277b1278be7377f1ad4cda538466f.

- 137: ocean motion - 3 scrolling swell layers, drifting foam streaks, ship bob+roll on the swell,
  base speed 150 -> 250 (sails +48 each).
- 138: pirate hero on the deck (FIG2 has NO pirate key - the deck now uses assets/im_73_9eb945e351.webp,
  the same hero he walks with) and the joystick forced to the LEFT on every screen.
- 139: the four sea buttons now carry Arabic words: الحكاية / الجزر / انزل / الميناء.
- 140: minimap moved to the bottom-right so it no longer sits under the joystick.
- 141-142: the minimap is now a LOCAL RADAR around the ship (window +-1200 world units): island shapes,
  white arrow at the centre turned to his heading, compass letter.

VERIFY THE SEA THIS WAY (headless cannot): open the live site in the cloud browser, click ابدأ اللعب,
then كمّل, then the back arrow - that lands on the sea map - and take a screenshot.
