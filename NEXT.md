# NEXT — what to do, in order

Target Saturday 26 December 2026. Soft: quality outranks the date. Read HANDOFF.md first.

## 1. Animation, to the Mobile Legends / Clash of Clans bar

Drawn frames, not transforms. Hero first: idle, walk in four directions, attack, hit, death. Then island NPCs, then enemies, then ship and props.

Pirate hero art lives at `assets/im_73_9eb945e351.webp`; the existing walk cycle is `WALK2` in `index.html` and is the pattern to extend. Generate frames with the image tools, chroma-key them, and load them as separate files under `assets/` — never inline base64, the HTML must stay small.

Ship a clip with every motion pass: hero walking from the side, turning, settling to idle, full size, recorded from the canvas, ffmpeg to mp4 or gif. A still cannot prove animation.

## 2. The document's remaining gaps

See the table in HANDOFF.md. The cheap, visible ones first:
- Make فنون القتال read as six schools, and عشائر السيوف as seven clans plus three cities.
- Give the five heroes faces and a scene each in the intro, so they stop being a list.
- Give the power chips something behind them: at least a number that moves as you play.
- Then the expensive ones: 30 missions per world, secrets per world, rare creatures, random events, difficulty modes.

## 3. Faults still open

- NPC clipped under the top-right HUD on the island (the pass 154 fade band softens it, does not fix it).
- Panels: drop THE MANNEQUIN for a painted bust of the pirate hero with tinted clothes; fill the achievements hole; wire `assets/story_pirate.webp` into the pirate story sheet; fix the settings bottom fade that slices a line.
- World select cards still read too dark and muddy. He will notice.

## 4. Do not

- Do not reveal the hidden ending or the link between the worlds. The five heroes' finale stays locked.
- Do not add demon content of any kind.
- Do not publish a build you have not opened yourself at 844x390 and 390x844, then opened again after publishing.
- Do not widen scope into multiplayer, VR or seasonal content.
