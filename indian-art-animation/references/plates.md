# Narrative film

Same process as the mythyl map tours. Different pictures.

The mythyl films (`raj`, `extraction`, `conflicts`, `works`) are one narrative cut into numbered beats. Each beat is one picture and one line of type. The camera drifts. The beats are assembled into a single 1280×720 mp4. Steal that process. Do not steal the ink-map look.

## Beats

Write the story first, as figures:

```
FIG. 01  It began on the Hooghly.     Sutanuti · 1690
FIG. 02  They named it for Kali.      Kalikata
```

One hero per figure. A short story is four to six figures. A then-to-now film is one figure per turning, in time order, about fifteen to twenty plates. Do not crowd a century into one sheet.

## Pictures

Each figure is a photograph of a painting in that tradition’s real materials. For Madhubani that means vegetable dye on handmade paper: lamp soot, turmeric, kusum, indigo, bel leaf, rice paste. The dye sits in the paper tooth. The line is a kalam stroke.

Generate one anchor, then `image_edit` every later figure from it so the hand stays. No words in the paint. The figure card is composited afterwards.

These paintings are the image references for the shots. Pass the plate as `first_frame` (and as an entry in `images` when identity must hold).

## Motion

`reference_to_video`, 16:9, about 6 seconds, 720p.

The camera studies the painting: a slow push-in, or a short drift from one side of the sheet toward the hero. State the move as a change of framing (full sheet → closer on the boats). The dye stays flat. The border holds. Do not turn the painting into a 3D city.

If the video tool returns a storage or zero-data-retention error, stop calling it. Build the drift in ffmpeg instead.

Render at **60 fps**. A 30 fps hold on a still looks like a low frame rate: the encoder repeats frozen frames and the pan steps. A long film is not a stack of crossfaded holds. Lay the plates in a horizontal strip, draw each card on its own plate first, then crop a 1280×720 window that travels the strip for the whole duration. About 7–8 seconds of travel per plate. Constant motion, 60 fps, a high enough bitrate that the glide does not quantize into jumps (`-crf 17`, keyframe every second).

## Type and cut

One card per beat, set in code over the picture. Never paint the words into the plate.

- small label `FIG. 01`
- one sentence
- one short place or year

**Place the card on that painting, not in a fixed corner.** Look at the plate. Mark every face: people, gods, sun, moon, birds, fish, animals. Put the card on the largest quiet patch that is not a face — a lotus field, a border, a band of pattern, open water. A different beat gets a different corner or a different band. The Howrah card sits on the bridge pattern, between the sun and the fish. Kali’s card sits in the lotus field, clear of her face and the figure under her foot.

The card is a dark veil, type in cream, with a small shadow. It is not a light paper box. Start near half strength. If the line does not read on the busiest part of that patch — lotus, fish, foliage — raise the veil toward `rgba(22, 17, 12, 0.84)` and the title toward 26px on a 720p frame. The whole line, the figure label, and the place must sit inside the box with padding. A card that looks elegant and cannot be read has failed.

The history page scrolls **sideways**: one beat per viewport, scroll-snap, the 16:9 plate fitted whole (no cover-crop that slices faces into the card). The same placement is burned into the mp4. Draw the card on the plate **before** the camera drift, so the card is glued to that quiet patch and the pan cannot drag it onto a face. Keep the drift short, about 6% of the width, and keep the card inside the region that stays on screen for the whole shot, or the line slides off the frame.

Write `<slug>/videos/{topic}.mp4` at 60 fps.

When the story names a real person, the name goes on the card. The painting stays a Mithila type — attributes and objects, frontal fish-eyes — not a photographic likeness. Harm is the trace of the event: an empty pot, a locked mill gate, a house cut in two, a boat of bundles. Not a spectacle of bodies. End a long history on the living city, not on the wound.

After the last plate, append a vertical roll on soot: every beat once, sentence then place, scrolling up, then **Thank you** held in the centre. Same cream and turmeric. No new facts.

Plates live in `<slug>/animations/{topic}/plates/`. The sideways scroll is `<slug>/animations/{topic}/index.html`.

## Check

Cover the card. The frame must read as the tradition’s materials, not as a cartoon and not as the mythyl map style. Play the mp4 from the first beat to the last.
