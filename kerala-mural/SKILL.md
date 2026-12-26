---
name: kerala-mural
description: >
  Generate stills and video in traditional Kerala temple mural painting
  (panchavarna). Use when the user asks for Kerala mural, Travancore fresco,
  panchavarna, Guruvayur or Mattancherry mural style, or /kerala-mural.
  Not Tanjore gold, not Mysore painting, not Kathakali photography.
---

# Kerala mural

Temple and palace wall painting of Kerala: Mattancherry, Ettumanoor, Padmanabhapuram, Krishnapuram, Guruvayur. A closed five-colour OS, closer to ukiyo-e's exportable strictness than to Tanjore's gold-foil market look.

Read `references/grammar.md` before any prompt. Load the `imagine` skill for tool choice.

Save stills to `kerala-mural/images/` and clips to `kerala-mural/videos/`. Name files `{topic}.{ext}`.

For a living canvas loop (the X/Claude JavaScript pattern), load `kerala-mural-animation` instead of this video workflow.

This is the southern style this repo starts with. Tanjore and Kalamkari wait for their own research pass.

## Still workflow

1. Decide the **guna colouring** of the main figure: sattva green (divine, balanced), rajas red-to-golden-yellow (kings, warriors, passion), tamas black or white (demons, base figures).
2. Lead the prompt with `Traditional Kerala temple mural painting in panchavarna, fresco-secco on lime-plastered laterite, Guruvayur and Mattancherry grammar`.
3. Put the subject in the first sentence (a deity *or* a houseboat, a Kathakali night, a monsoon verandah — same OS).
4. Call `image_gen`. For a series, lock the first still as the palette-and-line reference and derive with `image_edit`.
5. Verify against `grammar.md`. Reject Tanjore gold, oil-painting flesh, blue-grey photographic skies, and anime eyes.

## Video workflow

The mural stays a **wall**. Motion is breath inside the plaster, not a 3D temple walkthrough.

1. Pin a grammar-passing still as `first_frame`. Loop with the same `last_frame`, or push the camera slowly toward the eyes (dvika karma — the eyes are the life of the mural).
2. Allowed motion: jewellery tremble, lamp-flame flicker painted as red-gold dabs, a serpent's body sliding along its own outline, rain as yellow-green hatch on the plaster. Forbidden: live actors, camera orbit that reveals perspective rooms, extra colours outside panchavarna.
3. Duration 6s. Match aspect to the still (16:9 for a palace wall, 1:1 for a single deity).

## Topics

Canonical: Krishna, Hari-Hara, Gajendra Moksham, Ramayana panels, Devi. Contemporary in the same OS: backwater houseboat, Onam feast, Kathakali green-face as mural (not as a photo of a dancer), a modern train under a pancha-mala border. One scene per still.
