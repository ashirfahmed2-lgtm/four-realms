# THE FOUR REALMS — handoff

## START HERE: art generation through Google AI

Ahmed has saved his **Google account login in the vault**, for exactly one purpose: generating game art through Google's AI tools (**AI Studio and Gemini**). He asked for this connection himself, so it is authorised for that use.

Use it through the vault, never by asking him for anything. The first thing generated from it is **the hero's walk cycle** — idle, walk in each direction, attack, hit, death — at high resolution, frames cut, loaded as a sprite sequence under `assets/`. That is the frame-by-frame animation the Mobile Legends / Clash of Clans bar needs. After the hero: island NPC sets, then enemies, then the ship and props.

Rules for generated art:
- Generate only what the game needs.
- Keep one prompt skeleton, one palette and one lighting setup across a set, so frames match.
- Check every generated frame by eye before it goes into the build. One bad frame in a cycle is more visible than no frame at all.
- Load frames as separate files under `assets/`, never inline base64.
- Clip it: a few seconds of the hero walking from the side, turning, settling to idle, recorded from the canvas with ffmpeg, handed over with the pass report.

Written Wednesday 23 December 2026, ~10:55 PM Cairo, by the build agent.

## The date

The deadline is **Saturday 26 December 2026**. The earlier "4 PM Thursday 24 December" date is **dead** and must not be repeated.

Ahmed then said "لو عايز وقت أطول قول خد وقتك كله" — take all the time you need. So the 26th is a **target, not a wall**, and quality of the animation outranks the date. If the frame work will not be good by the 26th, say so to main **before** the 26th with a realistic date, not after.

The extra time is not for more systems. It is for making the frame animation good.

## Standing art direction (top of the list, above panels)

Ahmed's own bar, in his words: characters and objects must move like **Mobile Legends**, and the graphics must sit at the level of **Clash of Clans** — "انا عايز الجرافيك نفس النظام ده".

What that means, and what it does not mean: both games animate with **drawn frames**. A walk cycle is a sequence of painted poses played back at speed; an attack is its own sequence; a hit and a death are their own sequences. The character reads as alive because the **poses change**, not because one shape is deformed with easing curves and sine wobble. Do not soften this into "smoother movement". More easing on a code-drawn shape is not the job.

Order of work:
1. The hero first — idle, walk in each direction, attack, hit, death.
2. Then island NPCs.
3. Then enemies.
4. Then the ship and the props.
5. Where a frame set is too expensive, **cut the figure's roles rather than fake the animation**. Three properly animated people beat twelve that slide.

Keep the painterly look — that part already reads closer to Clash of Clans than anything else in the build. What is missing is the frame count.

## Deliverable change: a clip, not a still

A still cannot show animation. Each pass that touches motion must ship a short clip (mp4 or gif, ffmpeg is available) of the hero **walking from the side, turning, and settling to idle**, at full size. Main promised Ahmed that clip.

## Ahmed's design document — item by item

Status key: DONE / HALF / NOT STARTED.

| Item | Status | Notes |
|---|---|---|
| Four world names | DONE (pass 155) | القراصنة · عشائر السيوف · فنون القتال · علماء السحر |
| Demon world removed | DONE | "شيل عالم الشياطين مش عايزينه". No demon enemies, art, or text. The one sentence that mentioned demons in the sword story screen was rewritten. |
| فنون القتال rename, six schools | HALF | Renamed everywhere. The world still runs its existing school/duel flow; six named schools are not yet surfaced as a structure. |
| عالم عشائر السيوف structure: 7 clans + 3 cities | NOT STARTED | Currently 4 playable clans and one temple map. |
| Five heroes (لوكاس المحارب، ليون الحكيم، دانيال المغامر، ميكائيل الظل، سامي المنقذ) | HALF (pass 155) | Named cast card in every story sheet. They are not yet characters in the world: no faces, no scenes, no missions of their own. |
| Three endings (نهاية البطل، نهاية المحقق، نهاية الأسطورة) | HALF (pass 155) | Shown as named, visible, locked goals in the story sheet. No ending is reachable yet, and the secret that links them stays hidden. |
| Per-world power systems | HALF (pass 155) | Shown as stat chips per world: القراصنة القوة/المهارة/الأسلحة/الأسطورة · السيوف السيف/الدم/الانضباط · فنون القتال القوة/السرعة/التحمل/التقنية · السحر القوة/الماء/النار/الرياح/الأرض/البرق/الظل/النور. They are labels only: nothing levels them yet. |
| 30 missions per world | NOT STARTED | Pirate has 30 main missions; the other worlds have 10-15 each. |
| 30 side missions per world | HALF | Side quests exist per island and per crowd NPC; nowhere near 30 per world. |
| Treasure collection | HALF | Cargo crates, chests, gold on the pirate side. |
| Skill trees and paths | HALF | One path choice per world, no tree. |
| Living world that evolves | HALF | Crowd walks, quests progress, islands change with rank. |
| Secrets per world | NOT STARTED | |
| Hidden island | NOT STARTED | Must not be revealed before it is built. |
| Rare mythical creatures | NOT STARTED | |
| Random events | NOT STARTED | |
| Difficulty modes | NOT STARTED | |
| Tournaments / challenges | HALF | Pirate boss fights, sword rank guards, martial tournament text. |
| Private world, multiplayer, more characters, seasonal content, VR | NOT STARTED | Ahmed's future plans, explicitly not this build. |

## Motion — what is proven and what is only written

- Ship heel, bow wave, wake stretch, breaking crests, sail fill, upright deck hero: **proven by eye** on the live site (passes 151-152).
- Island label clamping, calmer foam in drifting bands: **proven by eye** (pass 152).
- Sea loading veil "جاري التحميل": **proven by eye** (pass 150).
- Hero walking both directions and changing facing without breaking: **proven by eye** (pass 153, joystick-driven on the live island).
- The 0.24 s turn squash, the idle weight shift hip-to-shoulder, the settle spring: **written only**. A 0.24 s event cannot be caught in a still; it needs a video clip before it can be called proven.
- Crowd per-figure beat and pace, hero lean into the run, top HUD fade band: **built in pass 154, not yet confirmed by eye**.
- Everything else on the island and in combat still moves on the old transform system, not drawn frames.

## Fixed tonight (do not re-decide)

- Empty portrait frames in the heroes and endings rows read as broken images. Pass 156 replaced them with plain text rows: name, role, one line each. If portraits come later, they go in as painted images, never as an empty frame.
- Scrollbars on scroll surfaces: hidden globally in pass 155.
- The world renames, the demon removal, the five heroes, the three endings and the power chips are all live and confirmed by eye on the live site.

## Panel work (queued behind the animation, not cancelled)

The story sheets are plain dark panels right now because the skinning was rolled back after it broke the live build. When it comes back: no CSS mask and no backdrop-filter, one step at a time, and open the live site after each step. THE MANNEQUIN stays dropped: the character screen shows the painted pirate hero as a bust with tinted clothes and hair, never a redrawn body and never a portrait per combination.

## Known faults still open

1. An island NPC can stand under the top-right HUD chips and be clipped by the screen edge. Pass 154 adds a dark fade band under the top chrome; that softens it, it does not remove the clip.
2. **Correction to an earlier report**: the mission copy is not garbled. The string is «اجمع 8 شبكة لـ شبّان الحي» and «شبّان الحي» is a real crowd name; the earlier reading of «الجرير» / «شيّان الحي» was a misread of small text in a screenshot. What is real is that the lam-tatweel was glued to the name; pass 154 added the space.
3. Parked panel work: THE MANNEQUIN must be dropped and replaced by a painted bust of the pirate hero with tinted clothes, never a portrait per combination. The achievements screen has a tall empty block. A scrollbar survived on the pirate story sheet (pass 155 hides scrollbars globally, unverified). The pirate story sheet still uses the pirate world card instead of its own painting — `assets/story_pirate.webp` was generated and is not wired. The settings sheet bottom fade slices a line mid-sentence.

## Rules that do not change

- One link, always working: https://ashirfahmed2-lgtm.github.io/four-realms/ — never publish a build you have not opened yourself at 844x390 and 390x844, and opened again after publishing.
- No demon content. The five heroes' hidden finale stays locked. No API keys, no AI calls, no subscriptions in the shipped game.
- Single HTML file plus `assets/`; Arabic RTL, Egyptian colloquial; every visible string real Arabic, no undefined/NaN.
- Publish flow: fresh cloud-browser lease, upload to `/upload/main`, confirm the staged file name is exactly `index.html` before committing (a stale session once committed `index (2).html` instead), commit, poll the live md5 with a cache-buster, open the live URL, report the site outcome, release the lease.
