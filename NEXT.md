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

## The hero walk sheet already exists (first thing done)

`assets/hero_walk_sheet_v1.png` (also `/downloads/hero_walk_sheet_v1.png`) is a 6-frame side-view walk cycle of the pirate hero on a flat magenta background, generated 23 Dec 2026 with `tools image create --aspect-ratio 4:1 --image-size 2K --model-mode smart`. It is consistent: same design, palette and rim light in all six frames, coat tails and hat feather lagging the motion.

**The frames are already cut and keyed**: `assets/hero_walk_1.webp` … `assets/hero_walk_6.webp` (commit c8c4b31) are the six side-view poses with the magenta removed, all scaled to a common 220 px height and anchored at the feet. They are not wired into the game yet.

**Before wiring, pad the frames**: each webp keeps its own width (roughly 124-146 px at 220 tall) because the bounding box differs per pose. The game sizes the drawn sprite from each image's own aspect ratio, so unpadded frames make the hero pulse wider and narrower every step. Put all six on one common canvas — max width, 220 tall, feet on the bottom edge, horizontally centred — and save those over the same filenames. That padding is what makes the cycle hold still.

Next steps: drive `assets/hero_walk_1..6.webp` from `WALK2.pirate.s` in `index.html` in place of the current painted walk (mirror the images for the left-facing direction), check the cycle by eye on the live island, then record the clip. Then the other directions (u, d) and the attack, hit and death sets, using the same prompt skeleton with only the pose clause changed.

Prompt skeleton that produced it (keep it identical, change only the pose list):

> Character walk-cycle sprite sheet, side view, 6 evenly spaced frames in one horizontal row, painterly mobile-game art in the style of Clash of Clans with anime manhwa shading. Character: a young pirate captain, late teens, warm brown skin, dark curly hair, long deep-red coat with gold trim and brass buttons, white shirt, wide black belt with gold buckle, dark trousers, tall brown boots, black tricorn hat with a red feather, holding a curved sabre in his right hand. Frames show one full walk cycle from the side facing right: contact, down, passing, up, contact opposite, passing opposite, with the coat tails and the hat feather lagging behind the motion. Identical character design, identical palette, identical rim lighting in every frame. Flat pure magenta background, no shadows on the background, no text, no labels, no borders, no frame lines, full body visible head to boots in every frame.
