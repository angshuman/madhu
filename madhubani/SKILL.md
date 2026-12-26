---
name: madhubani
description: >
  Generate stills and video in authentic Mithila Madhubani painting (Bharni,
  Kachni, Godna, Kohbar, Tantrik). Use when the user asks for Madhubani,
  Mithila art, kohbar, aripana, or /madhubani. Not Kalighat, not Bengal
  patachitra, not generic Indian folk art.
---

# Madhubani (Mithila)

Authentic Madhubani is **Mithila painting**: villages around Madhubani, Darbhanga, and Sitamarhi in north Bihar, and the Nepal Terai. It is not a Bengal school. Bengal's paintings are Kalighat and patachitra; Bengal's floor art is alpana. Mithila's cousin floor art is *aripana*.

Read `references/grammar.md` before writing any prompt. Read `references/fakes.md` and refuse those looks. Load the `imagine` skill for tool choice (`image_gen` / `image_edit` / `reference_to_video`).

Save stills to `madhubani/images/` and clips to `madhubani/videos/`. Name files `{substyle}-{topic}.{ext}`.

For a living canvas loop (the X/Claude JavaScript pattern), load `madhubani-animation` instead of this video workflow.

## Pick a sub-style

If the user did not name one, pick from the subject:

| Subject | Sub-style |
|---|---|
| Wedding, fertility, lotus pond, bamboo, sun-and-moon pair | **Kohbar** (theme) in Bharni fill |
| Deity, festival, bright narrative, any contemporary scene that should "read as Madhubani" at a glance | **Bharni** |
| Quiet nature study, line virtuosity, monochrome | **Kachni** |
| Tattoo geometry, Raja Salhes, animals in rows, cow-dung ground | **Godna** |
| Mahavidyas, yantra, esoteric goddess | **Tantrik** (use Bharni fill + geometric fields) |

Do not blend sub-styles in one image unless the user asks for a kohbar wall that mixes filled deities with line borders (historically normal).

## Still workflow

1. State the sub-style, the subject, and the support (handmade paper, cow-dung-washed paper, or mud wall).
2. Build the prompt from `grammar.md`: double outline, no empty space, frontal figures, named pigments, named motifs. Lead with `Authentic Mithila Madhubani painting in {sub-style} from Jitwarpur/Ranti, Bihar`.
3. Put the **subject** in the first sentence so the OS can depict a cycle-rickshaw or a kohbar pond with equal confidence.
4. Call `image_gen`. For a series, generate one canonical sheet or one hero still first; derive the rest with `image_edit` so palette and line-weight hold.
5. Verify against the checklist in `grammar.md`. If the result has modelling, perspective, empty sky, Warli triangles, or mandala symmetry, regenerate with a tighter grammar sentence — do not "fix" it toward realism.

## Video workflow

Madhubani motion is a **living painting**, not a live-action scene.

1. Generate or choose a still that already passes the grammar checklist. Pin it as `first_frame`.
2. For a loop, pin the same still as `last_frame`.
3. Prompt in present tense, one motion: fish travel left-to-right along their painted pond; parrots' beaks tap; rain-lines hatch across a Bharni sky; a bamboo stalk sways inside its double outline. Keep every figure flat. The camera may slowly push in; it may not orbit into 3D.
4. Duration 6s. Aspect ratio matches the still.
5. After the clip, reject it if figures grew noses in perspective, if colour turned painterly-oil, or if the background emptied.

## Series and topics

Treat the style as ukiyo-e: the same OS for ritual and for now. Good topic axes: kohbar, river fish, peacock, Chhath, a train, a monsoon bicycle, a market, a mobile phone on a filled courtyard. One topic per still unless the user asked for a wall of panels.
