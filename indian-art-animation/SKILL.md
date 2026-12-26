---
name: indian-art-animation
description: >
  Turn an Indian painting tradition into a film: generated plates in the
  real hand of the style, then motion. Use when adding animation to a style,
  or running /indian-art-animation. For a named style, also load that style's
  animation skill (madhubani-animation, kerala-mural-animation).
---

# Indian art animation

The picture is a generated painting. Code sequences it into a film. Do not draw the tradition with canvas or SVG primitives — that output looks like a caricature.

Read `references/craft.md` (the quality bar) and `references/plates.md` (anchor, plates, video, ffmpeg fallback). Load the `imagine` skill before any `image_gen`, `image_edit`, or `reference_to_video` call. Motifs and palette stay in the style's `grammar.md`.

## Which skill

| User asked for | Load |
|---|---|
| Madhubani / Mithila / kohbar | `madhubani-animation` then this skill |
| Kerala mural / panchavarna | `kerala-mural-animation` then this skill |
| A new tradition | research it first (`indian-art-research`), then a new `<slug>-animation` skill that points here |

## Deliverable

- Plates: `<slug>/animations/{topic}/plates/`
- Film: `<slug>/videos/{topic}.mp4`
- Scroll (histories and cities): `<slug>/animations/{topic}/index.html` — the same plates, one beat per scene, type in code

A history is several plates. A single kohbar or a single deity is one plate, set in motion.

## Check

Cover the caption. The frame must name the tradition and look like a photograph of the handmade work. Open the HTML and play the mp4.
