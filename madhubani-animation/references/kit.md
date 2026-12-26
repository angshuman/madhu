# Madhubani drawing kit

Palette: soot `#1c140c`, turmeric `#e0b33a`, kusum `#c43c2c`, palash `#d2651a`, bel `#3f7a3a`, indigo `#2c4d8c`, paper `#f3e4c4`, gobar `#c4a56a`.

Prefer **SVG groups** with those ids: `border`, `field`, `medallion`, `figure`, `ornament`. Canvas loops paint the same structure.

## Double outline

Fill, then a wide soot stroke, then a narrower stroke in the fill colour (or paper). Two soot rails with a hairline of ground.

```js
function paintShape(ctx, pathFn, fill, t, seed) {
  const b = Math.floor(t * 7.5);
  ctx.save();
  ctx.translate(Math.sin(seed + b * 1.7) * 0.45, Math.cos(seed + b * 1.3) * 0.45);
  pathFn();
  if (fill) { ctx.fillStyle = fill; ctx.fill(); }
  ctx.lineJoin = "round";
  ctx.lineCap = "round";
  ctx.strokeStyle = "#1c140c";
  ctx.lineWidth = 6.4;
  ctx.stroke();
  ctx.strokeStyle = fill || "#f3e4c4";
  ctx.lineWidth = 2.4;
  ctx.stroke();
  ctx.restore();
}
```

Wobble a polyline by offsetting each point with `rng(seed + i)` by 0.8–1.6 px. Re-seed from `boil(t)`.

## Layers (build in this order)

1. **`border`** — four to six bands: outer soot, coloured sawtooth, cream rail, soot dots, vine or lotus, inner soot. One triangle row is unfinished.
2. **`field`** — one tiled system: cross-hatch, diamond lattice, or chained vine. Not a jittered scatter of leaves.
3. **`medallion`** — the hero: paired fish around a lotus, a tree of life, a pond. Fish bodies are **sectioned** (indigo / turmeric / kusum panels) with hatch or scales, circular eye, split tail.
4. **`figure`** — frontal disc head, two large circular fish-eyes, soot iris, paper highlight, triangle nose from the forehead, small mouth. Hair as a bun and side masses. Sari or dhoti with drawn bands and dots. Arms with bangles, hands holding a lotus, pot, or fish. Waist. Never a barrel with a smiley.
5. **`ornament`** — sun-with-face, crescent moon, parrot in profile, turtle, bamboo as segmented double-line stalks.

Corner lotus: one petal-group, used four times (named reuse, not four different drawings).

Kachni: skip flood-fill, hatch the interior. Godna: gobar wash, concentric dotted rings.

## Motion (primary one per loop or per scroll scene)

| Motif | Loop |
|---|---|
| Fish | `cx + rx * cos(TAU * t / LOOP + phase)` along the pond |
| Lotus | scale `1 + 0.03 * sin(TAU * t / LOOP)` |
| Parrot | head rotate `±8deg * sin(...)` |
| Bamboo | sway `±2deg` |
| Rain hatch | `(y + speed * t) % span` |
| Godna rings | rotate rings opposite directions, return at LOOP |

Forbidden: 3D water, parallax rooms, Warli stick-people, mandala-wheel as a substitute for fish and vines, gold foil, disc-head barrels, confetti fields.
