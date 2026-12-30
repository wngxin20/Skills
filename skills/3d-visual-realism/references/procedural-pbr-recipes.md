# Procedural Coupled PBR Recipes (Canvas2D / Zero-Dependency)

All recipes below are deterministic (seeded PRNG + 2D value noise / fBm) and
require zero external textures, keeping single-HTML or strict-CSP (`connect-src 'none'`)
apps 100% offline.

## 1. Sobel Height-to-Normal Converter

Always pass `{ willReadFrequently: true }` when creating any source height canvas
to avoid Chromium Canvas2D readback warnings.

```js
function clamp(v, min = 0, max = 255) {
  return v < min ? min : v > max ? max : v;
}

export function heightToNormalCanvas(heightCanvas, strength = 2.6, tileable = true) {
  const w = heightCanvas.width;
  const h = heightCanvas.height;
  const srcCtx = heightCanvas.getContext('2d', { willReadFrequently: true });
  const src = srcCtx.getImageData(0, 0, w, h).data;
  const outC = document.createElement('canvas');
  outC.width = w;
  outC.height = h;
  const outCtx = outC.getContext('2d', { willReadFrequently: true });
  const outImg = outCtx.createImageData(w, h);
  const dst = outImg.data;

  const sample = (x, y) => {
    const sx = tileable ? ((x % w) + w) % w : Math.max(0, Math.min(w - 1, x));
    const sy = tileable ? ((y % h) + h) % h : Math.max(0, Math.min(h - 1, y));
    return src[(sy * w + sx) * 4] / 255;
  };

  for (let y = 0; y < h; y++) {
    for (let x = 0; x < w; x++) {
      const tl = sample(x - 1, y - 1), t = sample(x, y - 1), tr = sample(x + 1, y - 1);
      const l = sample(x - 1, y),                             r = sample(x + 1, y);
      const bl = sample(x - 1, y + 1), b = sample(x, y + 1), br = sample(x + 1, y + 1);

      const dx = (tr + 2 * r + br - (tl + 2 * l + bl)) * strength;
      const dy = (bl + 2 * b + br - (tl + 2 * t + tr)) * strength;
      const invLen = 1 / Math.hypot(-dx, -dy, 1.0);
      const idx = (y * w + x) * 4;
      dst[idx] = clamp((-dx * invLen * 0.5 + 0.5) * 255);
      dst[idx + 1] = clamp((-dy * invLen * 0.5 + 0.5) * 255);
      dst[idx + 2] = clamp((invLen * 0.5 + 0.5) * 255);
      dst[idx + 3] = 255;
    }
  }
  outCtx.putImageData(outImg, 0, 0);
  return outC;
}
```

> Set `colorSpace = THREE.SRGBColorSpace` **only** on albedo (`map`), never on
> `normalMap`, `roughnessMap`, `metalnessMap`, or masks.

## 2. Coupled Metal Wear & Battle Scratches

When a metal carries oxidation (verdigris patina on bronze, flaky rust on iron),
drive albedo, bump/height, roughness, and metalness from the **exact same**
noise mask, then overlay deterministic scratches across all 4 canvases:

- **Bronze with verdigris patina**:
  - Bare bronze: roughness `58–96` (`0.23–0.38`), metalness `238–250` (`0.93–0.98`).
  - Verdigris oxide: roughness `212–240` (`0.83–0.94`), metalness `14–30` (`0.05–0.12`).
- **Rusted iron / steel**:
  - Bare iron: roughness `42–68` (`0.16–0.27`), metalness `242–252` (`0.95–0.99`).
  - Flaky rust: roughness `220–248` (`0.86–0.97`), metalness `12–28` (`0.05–0.11`).
- **Simultaneous scratch overlay** (18–26 deterministic strokes after `putImageData`):

```js
for (const [ctx, stroke] of [
  [colCtx, 'rgba(232, 198, 134, 0.82)'], // bright exposed bare bronze (or steel #c4cad2)
  [bumpCtx, 'rgba(34, 34, 34, 0.90)'],   // carved groove -> Sobel picks up highlight rim
  [roughCtx, 'rgba(48, 48, 48, 0.92)'],  // low roughness -> sharp glint
  [metalCtx, 'rgba(252, 252, 252, 0.96)'], // pure bare metal conductor
]) {
  ctx.strokeStyle = stroke;
  ctx.lineWidth = lw;
  ctx.lineCap = 'round';
  ctx.beginPath();
  ctx.moveTo(x0, y0);
  ctx.lineTo(x1, y1);
  ctx.stroke();
}
```

## 3. Wet-Puddle Ground With Post-Sobel Normal Flattening

**Key trick**: Do **not** flatten `bumpC` inside puddles before running Sobel.
Doing so creates an artificial step at the puddle border that Sobel turns into
an ugly raised glossy ridge. Instead:

1. Compute `puddleVal` (e.g., `smoothstep(0.47, 0.59, fbm) * ringBand`) and save
   it into a `Float32Array(size * size)`.
2. Darken albedo inside puddles (`1 - puddleVal * 0.44 - dampRim * 0.16`).
3. Leave `bumpC` as pure dry stone height.
4. Smoothly transition roughness using `flatAmt = smoothstep(0.30, 0.72, puddleVal)`:
   - Dry stone/ash: `195–245` (`0.76–0.96`)
   - Damp rim just outside puddle: pull down by `~48`
   - Puddle interior: `18–30` (`0.07–0.12`)
5. Run `normalC = heightToNormalCanvas(bumpC, 2.4, false)`.
6. Blend `normalC` pixels **toward flat tangent normal `(128, 128, 255)`**:

```js
const nCtx = normalC.getContext('2d', { willReadFrequently: true });
const nImg = nCtx.getImageData(0, 0, size, size);
const nd = nImg.data;
for (let i = 0; i < size * size; i++) {
  const f = smoothstep(0.28, 0.72, puddleVals[i]);
  if (f > 0) {
    const idx = i * 4;
    nd[idx] = clamp(nd[idx] * (1 - f) + 128 * f);
    nd[idx + 1] = clamp(nd[idx + 1] * (1 - f) + 128 * f);
    nd[idx + 2] = clamp(nd[idx + 2] * (1 - f) + 255 * f);
  }
}
nCtx.putImageData(nImg, 0, 0);
```

Export `puddleMask` (`ClampToEdgeWrapping`, linear) for the planar `Reflector`
shader.

## 4. Material Recipe Cheat Sheet

| Material | Outputs | Roughness Range | Metalness | Recommended `normalScale` |
| --- | --- | --- | --- | --- |
| Gothic Stone / Flagstone | `map`, `normalMap`, `roughnessMap` (+ `puddleMask`) | `0.76–0.96` dry / `0.07–0.12` puddle | `0.04–0.06` | `0.65–0.85` |
| Basalt Rock | `map`, `normalMap`, `roughnessMap` | `0.78–0.96` | `0.03` | `1.1–1.3` |
| Dead Bark & Lichen | `map`, `normalMap`, `roughnessMap` | `0.80–0.97` | `0.02` | `0.90–1.0` |
| Weathered Wood Planks | `map`, `normalMap`, `roughnessMap` | `0.58–0.95` (seams matte) | `0.04` | `0.65–0.85` |
| Forged Steel Blades | `map`, `normalMap`, `roughnessMap`, `metalnessMap` | `0.15–0.32` honed / `0.50–0.70` oil | `0.71–0.99` | `0.32–0.45` |
| Bronze w/ Verdigris | `map`, `normalMap`, `roughnessMap`, `metalnessMap` | `0.23–0.38` bare / `0.83–0.94` patina | `0.05–0.98` | `0.45–0.75` |
| Rusted Iron Armor | `map`, `normalMap`, `roughnessMap`, `metalnessMap` | `0.16–0.27` bare / `0.86–0.97` rust | `0.05–0.99` | `0.58–0.85` |
| Woven Twill Cloth | `normalMap`, `roughnessMap` | `0.78–0.96` | `0.0` | `0.55–0.65` |
| Pebbled Worn Leather | `normalMap`, `roughnessMap` | `0.42–0.78` | `0.04` | `0.50–0.60` |
| Organic Micro-Pore Skin | `normalMap`, `roughnessMap` | `0.44–0.80` (face matte `~0.88`) | `0.0` | `0.08–0.16` |
| Hair Strands | `map`, `normalMap`, `roughnessMap` | `~0.28` sheen band / `0.64–0.77` base | `0.04` | `0.40–0.50` |
| Contact AO Disc | radial alpha (`128x128`, `clampEdges: true`) | N/A (`MeshBasicMaterial`) | N/A | N/A |

Remember: set `material.roughness = 1.0` when using `roughnessMap`, and
`material.metalness = 1.0` when using `metalnessMap`.
