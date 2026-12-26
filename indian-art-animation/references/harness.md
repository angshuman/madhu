# Loop and scroll contracts

## Loop

Copy `templates/loop.html`. Keep `rng`, `boil`, `LOOP`, the rAF preview, and Export WebM. Replace only `draw`.

```js
function draw(ctx, t) { /* t in [0, LOOP) */ }
draw(ctx, 0) // must match draw(ctx, LOOP) for every animated value
```

| Knob | Default |
|---|---|
| Size | 1080×1080 |
| Loop | 8 s |
| Boil | `floor(t * 7.5)` |
| Seeded random | `rng(seed)` — never `Math.random` in `draw` |

Closed paths for travel: `x = cx + rx * Math.cos(TAU * t / LOOP)`. Sway: `Math.sin(TAU * t / LOOP)`. Wrap: `(y0 + speed * t) % period`.

After `clip()`, rebuild the path before stroking. Inner drawing calls `beginPath` and will steal the contour.

## Scroll

Copy `templates/scroll.html`. Keep the sticky stage, the eased `s`, and caption windows. Replace the scenes.

```js
s += (goal - s) * (1 - Math.exp(-dt / 120))
// scene i is fully on while s is in [i / n, (i + 1) / n)
// fade only in the last 12% of a scene, outgoing → incoming
// at s = 0, scene 0 opacity is 1 — never fade in from 0 or the first frame is a blank page
apply(s) // call once before rAF so the first paint is not empty
```

Still grammar is in the style's `grammar.md`. Craft (layers, interiors, one-hero, type) is in `craft.md`. If a frozen frame fails either, the piece fails even if the motion is pretty.
