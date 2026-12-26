# Madhu

Grok skills for Indian painting. Each tradition is a closed visual system: a grammar, a list of fakes, and a way to turn that grammar into a film.

Madhubani here means Mithila painting (north Bihar and the Nepal Terai), not a Bengal folk filter. The southern start is Kerala mural, the five-colour temple wall, not Tanjore gold.

## Install

```bash
git clone https://github.com/angshuman/madhu.git ~/madhu
```

In `~/.grok/config.toml`:

```toml
[skills]
paths = ["~/madhu"]
```

Or point one project at the clone:

```bash
mkdir -p .grok
ln -s ~/madhu .grok/skills
```

Grok walks the tree for `SKILL.md`. Invoke a skill by name: `/madhubani`, `/madhubani-animation`, `/kerala-mural`, `/indian-art-research`.

## Skills

| Skill | Use it for |
|---|---|
| `indian-art-research` | Turn a named tradition into a grammar before anyone generates |
| `madhubani` | Stills in Bharni, Kachni, Godna, Kohbar, Tantrik |
| `madhubani-animation` | A Mithila film: vegetable-dye plates, one beat per turning, a sideways scroll |
| `kerala-mural` | Stills on a lime-plaster wall, panchavarna only |
| `kerala-mural-animation` | A temple-wall film in those five colours |
| `indian-art-animation` | The shared film contract the style skills point at |

Animation does not draw the tradition as clip-art. It paints plates in the real materials (for Madhubani: lamp soot, turmeric, kusum, indigo, bel leaf, rice paste), puts the words on a dark card that is not covering a face, and scrolls the plates. The contract is `indian-art-animation/references/plates.md`.

## Layout in a project

Skills stay in this repo. Generated work goes next to them, one folder per tradition:

```
madhubani/{images,videos,animations}
kerala-mural/{images,videos,animations}
```

This repository is the skills only.

These skills are a grammar for inspired digital work. They are not a claim to a handmade GI painting, and they are not a portrait of any living painter.
