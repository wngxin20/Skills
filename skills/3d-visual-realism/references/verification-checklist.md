# Automated & Visual Verification Checklist

Run both telemetry assertions and human/vision screenshot review after applying
3D visual realism upgrades.

## 1. Runtime Telemetry Assertions

Expose a lightweight debug hook (gated behind `?debug=1`) reporting:

- `isPCFShadowMap === true` (`THREE.PCFShadowMap` on r188+)
- `hasEnvMap === true` and `envMapCacheSize` grows per mood/era visited
- `hasFilmicPass === true` and `useComposer === true` (`fboMode === 'half-float'`)
- `hemiIntensity < 0.55` and `keyIntensity >= 1.6` (clear warm/cool contrast)
- Material map counts across `scene.traverse`:
  - `normalMapMaterials` covers architecture, props, metals, weapons, characters
  - `roughnessMapMaterials` paired with scalar `roughness: 1.0`
  - `metalnessMapMaterials` paired with scalar `metalness: 1.0` on oxidized/worn metals
- `puddleReflectorCount` matches expected planar reflectors and toggles `.visible`
  accurately by camera distance and quality tier
- **Zero** console errors or warnings (including WebGL shader compile warnings,
  `PCFSoftShadowMap` deprecation, and Canvas2D `willReadFrequently` hints)
- **Zero** page exceptions, CSP violations, and external network requests (for
  offline/single-HTML builds tested under `connect-src 'none'`)

## 2. Headless Chromium CDP Capture Tips

When running automated verification without a GPU (SwiftShader software WebGL):

```js
const flags = [
  '--headless=new',
  '--no-sandbox',
  '--disable-dev-shm-usage',
  '--disable-gpu-sandbox',
  '--enable-webgl',
  '--enable-unsafe-swiftshader',
  '--use-gl=angle',
  '--use-angle=swiftshader',
  '--ignore-gpu-blocklist',
  '--window-size=1280,720',
];
```

- Always pass `awaitPromise: true` to CDP `Runtime.evaluate` when awaiting a
  `requestAnimationFrame` loop; otherwise assertions run immediately on stale
  camera/reflector states.
- Shut down both the WebSocket and the spawned Chromium process group in a
  `finally` block, and remove temporary `--user-data-dir` folders.

## 3. Multi-Angle Visual Inspection Rubric

Capture at least 4–5 distinct views (default moody hero view, rain/wetness mood,
cool moonlight mood, boss/hero arena view, and tight character + weapon close-up)
and inspect every screenshot for:

1. **Readable silhouettes**: dark shadows have depth without crushing key
   characters or architecture into pure black blobs.
2. **Zero bloom blowout on faces**: bright portrait fills or low bloom thresholds
   must not wash out eyes, blush, or hair edges.
3. **Smooth puddle shorelines**: no bright protruding normal ridge around puddle
   borders; clear inverted reflection of sky, lights, and nearby silhouettes.
4. **Natural wet masonry**: rain lowers stone roughness without turning bricks
   into noisy glittery foil (`normalScale` `0.65–0.85`, rain roughness mult
   `>= 0.65`).
5. **Grounded contact AO**: characters, pillars, graves, chests, and bases sit
   firmly on floors with zero floating gap or z-fighting.
6. **Subtle god rays & grain**: volumetric shafts frame focal points softly
   without fogging out contrast; vignette and 35mm grain remain understated.
