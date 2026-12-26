---
name: indian-art-research
description: >
  Research an Indian painting or folk-art tradition into a generation-ready
  style skill. Use when adding a new Indian art style, checking authenticity
  versus tourist kitsch, mapping Indian painting traditions, comparing them to
  Japanese styles such as ukiyo-e or anime, or running /indian-art-research.
---

# Indian art research

Turn a named Indian painting tradition into a **closed visual operating system** a generator can obey — the same job "ukiyo-e" and "anime" already do in global image culture.

Read `references/traditions.md` for the map of traditions and which folder they belong in. Read `references/sources.md` before searching. Read `references/japanese-lesson.md` before writing prompt grammar.

Do not generate images from this skill. Hand off to the style skill once the grammar exists.

## Output of a research pass

A new style is done when all of these exist:

1. `skills/<slug>/SKILL.md` — generation workflow for stills and video
2. `skills/<slug>/references/grammar.md` — visual OS (line, fill, palette, space, figure, motifs)
3. `skills/<slug>-animation/SKILL.md` plus `references/kit.md` — loop and scroll story, pointing at `indian-art-animation` / `craft.md`
4. Repo folder `<slug>/{images,videos,animations}/` — generated work lives here
5. One sentence in `references/traditions.md` if the tradition was not already listed

Keep the tree flat. One folder per style. No nested "north/south" or "folk/classical" directories.

## Research protocol

Work in this order. Cite pages you actually opened.

1. **Name and place.** Record the community name, the market name, and the geography. Market names lie: "Madhubani" is Mithila (north Bihar and Nepal Terai), not Bengal. Bengal's own traditions are Kalighat, Bengal Patachitra, and Alpana.
2. **Primary look.** Collect 8–12 works from museums, GI documents, or named living artists. Prefer MAP Academy, museum collections (V&A, British Museum, CSMVS, Sarmaya), state handicraft boards, and GI registry text over shop blogs.
3. **Closed grammar.** Extract rules a model can follow: outline, fill, empty-space policy, palette with sources, figure construction, border, motifs with meanings, sub-styles. If two sources disagree, keep both and mark the dispute.
4. **Fakes.** Write what the tourist, print, and AI-default versions look like. That list becomes the anti-grammar in the style skill.
5. **Subject freedom.** List canonical ritual/myth subjects **and** how the same grammar paints a bus, a phone, a monsoon, a city. Japanese styles went global because the OS applies to any subject.
6. **Motion.** Decide what is allowed to move in video without breaking the still grammar (a fish in the picture plane; a slow camera on a temple wall). Write it into the style skill.

## Authenticity tests

A tradition is ready to generate when:

- A thumbnail is identifiable without reading the caption (ukiyo-e test).
- Neighbouring traditions are named so they cannot be mixed (Madhubani is not Kalighat; Kerala mural is not Tanjore).
- Sub-styles are separate prompt recipes, not adjectives.
- Materials and caste/community lineages are recorded as history, not decoration.

Reject sources that sell "Indian folk art" as one look, or that mix Warli triangles, mandalas, and Madhubani fish in one frame.

## Writing the style skill

The style `SKILL.md` is a prompt for the agent, not an essay. Put history and citations in `references/`. The skill body must contain:

- When to load it, and which neighbouring styles it is not
- Which sub-style to pick (ask only if the user did not)
- How to build the still prompt from `grammar.md`
- How to save files under `<slug>/images/` and `<slug>/videos/`
- How to turn a still into video without leaving the 2D grammar
- How to verify a result (checklist against the grammar, not against "looks Indian")

Prompt craft for the Imagine tools lives in the `imagine` skill. This skill only decides **what the picture must obey**.
