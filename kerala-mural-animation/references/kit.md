# Kerala mural drawing kit

Panchavarna only: laterite red `#b33a2b`, laterite yellow `#d4a017`, eravikkara green `#2f6b3a`, soot `#1c120c`, lime `#efe6d0`. Mixes of those five are allowed (olive, ochre). Blue, pink, purple, metallic gold are not.

Prefer **SVG groups** with ids: `mala`, `niche`, `figure`, `jewellery`, `eyes`. Canvas loops paint the same structure.

## Layers (build in this order)

1. **`mala`** — pancha-mala repeating around the panel: vines, birds, or dwarf bhoothas, large enough to read at thumbnail size. Not candy ovals.
2. **`niche`** — ochre/red wash, then a lattice of lotus medallions and vine scrolls. Lime plaster showing at the edges. Rebuild the arch path after `clip()` before stroking it.
3. **`figure`** — voluminous but flat. Body as a waisted contour, not a barrel. Inner tone = the same hue, slightly darker, a second smaller fill. Sattva green / rajas red–gold / tamas black or white. Patterned textile (lotus repeats on the garment).
4. **`jewellery`** — stacked necklace arcs, kundala, armlets, waist pendant as laterite-red and yellow rings. Pendulum `±3deg * sin(TAU * t / LOOP)`.
5. **`eyes`** — elongated lotus almonds with red rims, soot iris, lime highlight. Kirita sits on the hairline. If the crown fill covers the eyes, the mural is dead (*dvika karma*). Lids ease closed once per LOOP in a short window.

Soot contour is the last pass, `lineWidth` 3–5, confident, visible at thumbnail size. Lime grain and crackle are static; cache them.

## Motion (primary one per loop or per scroll scene)

| Motif | Loop |
|---|---|
| Lotus eyes | lids ease closed and open once per LOOP |
| Jewellery | pendulum `±3deg * sin(TAU * t / LOOP)` |
| Mala birds | `offset = (speed * t) % perimeter` |
| Serpent | phase along its own polyline, `t / LOOP` |
| Lamp dabs | opacity `0.55 + 0.45 * sin(...)` |
| Push-in | `scale = 1 + 0.04 * (1 - cos(TAU * t / LOOP))` around centre so it returns |

Forbidden: live-action Kathakali, camera orbit that reveals a room, extra spectrum, Tanjore gem highlights, CSS keyframes, bishop-hat crowns, round smiley eyes.
