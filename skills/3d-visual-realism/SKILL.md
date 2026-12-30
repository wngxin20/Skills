---
name: 3d-visual-realism
description: >-
  Eliminates flat, plastic, toy-like, or "AI-generated" aesthetics in Three.js,
  WebGL, and 3D web scenes without adding extra mesh polygons. Use this skill
  when building, upgrading, auditing, or polishing 3D web apps, games, product
  showcases, or dioramas that need coupled multi-channel PBR materials,
  chiaroscuro warm/cool lighting, HDR PMREM reflections, real-time wet-puddle
  planar reflections, contact AO grounding decals, volumetric light shafts, and
  filmic camera post-processing.
---

# 3D Visual Realism (Anti-AI / Anti-Plastic Pipeline)

Turns flat, "vibecoded" WebGL/Three.js scenes into cohesive, grounded, cinematic
3D visuals **without inflating triangle counts**.

## Core Diagnosis

Perception research (Turner Whitted / Microsoft Research 2001, *Measuring the
Perception of Visual Realism in Images*) and film rendering practice (*WALL-E*,
Roger Deakins) show that polygon count, object count, and light count do **not**
make a 3D scene look real. Two axes drive perceived realism:

1. **Coupled surface micro-imperfections**: AI defaults to flat colors plus a
   constant `roughness`/`metalness` scalar, producing plastic toys. Fix by
   coupling `map`, `normalMap`, `roughnessMap`, and `metalnessMap` from shared
   wear, rust, verdigris patina, dust, grain, weave, pore, and wetness masks.
2. **Chiaroscuro lighting, spatial reflections, contact shadows & filmic
   camera**: AI defaults to bright global `HemisphereLight`/`AmbientLight` that
   washes out relief and kills PBR contrast. Fix by cutting flat fill light,
   pairing warm key with cool rim lights, adding contrasty HDR `PMREM` and
   planar reflections, grounding objects with contact AO, and finishing with
   ACES + restrained bloom + filmic split-tone/vignette/grain.

## Guardrails

- **Do not bloat geometry** on existing characters or props; achieve micro-detail
  via coupled PBR maps and normal/roughness separation.
- **Preserve silhouettes and winding orders**, especially `LatheGeometry` and
  custom procedural meshes whose normals were already tuned.
- **Stay offline/CSP-friendly** when the target app avoids CDNs: generate PBR
  maps, env maps, and contact AO discs procedurally on Canvas2D / offscreen
  scenes so zero external network requests are needed.
- **Gate heavy passes gracefully** for mobile / low-GPU tiers (disable planar
  `Reflector`, drop particle counts, skip half-float composer when unsupported).

## 6-Step Workflow

### 1. Baseline Audit
Inspect current materials, light intensities, shadow map type/bias/radius,
`scene.environment`, post-processing stack, and target device/CSP constraints.
Flag:
- Scalar-only `roughness`/`metalness` materials (or `bumpMap`-only surfaces).
- Flat global fill (`HemisphereLight` intensity `> 0.6` or high `AmbientLight`).
- Missing `scene.environment` / missing grounding shadows under props & feet.
- Uncalibrated bloom (`threshold < 0.85`) washing out faces or bright sky bands.

### 2. Coupled Multi-Channel Procedural PBR
Replace flat or `bumpMap`-only materials with coupled `normalMap` +
`roughnessMap` + `metalnessMap` generated from shared deterministic masks.
- **Always set scalar `roughness: 1.0` when assigning `roughnessMap`**, and
  **`metalness: 1.0` when assigning `metalnessMap`** (Three.js multiplies scalar
  by map green/blue channel).
- Drive **scratches, chips, rust, verdigris, ash, seams, and wetness** into all
  channels simultaneously (e.g., a sword scratch darkens height, brightens
  albedo, drops roughness, and raises metalness to bare steel `~252/255`).
- Read exact Canvas2D generator recipes in
  [procedural-pbr-recipes.md](./references/procedural-pbr-recipes.md).

### 3. Organic, Stylized & Architectural Material Calibration
Match micro-detail frequency and `normalScale` to the material family:
- **Stylized/organic skin**: subtle pore `normalMap` (`normalScale: 0.08–0.16`),
  calibrated `roughnessMap` (`0.44–0.80` or matte `~0.88` on faces),
  `envMapIntensity: 0.72–0.80` so characters read softly without greasy sheen.
- **Hair**: strand `normalMap` (`normalScale: ~0.45`) + anisotropic crown sheen
  band painted into both albedo and `roughnessMap` (glossy band vs matte shadow).
- **Weathered architecture**: keep `normalScale` restrained (`0.65–0.85`) so
  rain/wetness does not turn mortar edges into noisy specular sparkle.
- **Fabrics & leather**: twill weave ultra-matte cloth (`0.78–0.96`) vs pebbled
  burnished leather (`0.42–0.78`).

### 4. Chiaroscuro Lighting, Reflections, Contact AO & Atmosphere
Read exact shader and lighting snippets in
[lighting-shaders-and-postfx.md](./references/lighting-shaders-and-postfx.md):
- **Lighting ratio**: lower `HemisphereLight` to `~0.26–0.46` with deep dark
  ground color; boost directional key (`~1.65–3.15`) against a complementary
  cool/warm rim (`~1.28–1.55`).
- **Shadows**: use `THREE.PCFShadowMap` (with `shadow.radius ~2.4–2.8`,
  `bias ~-0.0004`, `normalBias ~0.032`).
- **Mood-aware HDR `PMREM`**: synthesize high-contrast light cards (key disk,
  opposite rim card, warm bounce, dark ground/zenith) and cache per mood/era.
- **Contact AO grounding**: place soft radial occlusion decals (`depthWrite: false`,
  `polygonOffset: true`) beneath characters, pillars, graves, chests, and bases.
- **Atmospheric depth**: add subtle open-cone volumetric light shafts (view-angle
  fresnel fade + drifting dust fBm) and, on high-tier desktop GPUs only, planar
  wet-puddle `Reflector` layers (`multisample: 0`, distance-culled).

### 5. Filmic Post-Processing
Chain passes in this order:
1. `renderer.toneMapping = THREE.ACESFilmicToneMapping` (tuned `exposure ~1.08–1.14`).
2. `RenderPass(scene, camera)` into a `HalfFloatType` render target.
3. High-threshold `UnrealBloomPass` (e.g., strength `0.32–0.38`, radius `0.45–0.52`,
   threshold `0.94–0.98`) so only flames, emissives, and sun/eclipse coronas bloom.
4. `OutputPass()` (applies tone mapping & linear-to-sRGB).
5. `ShaderPass(FilmicCameraShader)` **after** `OutputPass`: subtle corner
   chromatic aberration, gentle warm/cool split-toning, soft optical vignette,
   and luminance-weighted animated 35mm film grain.

### 6. Automated & Visual Verification
Build the app, capture multi-angle screenshots across lighting moods/eras plus a
character close-up, inspect every image for artifacts, and run regression checks
with zero console warnings/errors. Follow the full audit protocol in
[verification-checklist.md](./references/verification-checklist.md).

## Battle-Tested Pitfalls

| Pitfall | Root Cause | Fix |
| --- | --- | --- |
| Shiny raised ridge around wet puddle edges | Flattening height *before* Sobel creates an artificial height step at shoreline | Keep height map purely dry for Sobel; blend **post-Sobel** normal pixels toward `(128, 128, 255)` via `smoothstep` puddle mask |
| `THREE.WebGLShadowMap: PCFSoftShadowMap has been removed` | Three.js r188+ removed `PCFSoftShadowMap` | Use unified `THREE.PCFShadowMap` paired with `light.shadow.radius` |
| GLSL compile error: redefinition of `cameraPosition` | Three.js injects `uniform vec3 cameraPosition;` into `ShaderMaterial` / `Reflector` fragment shaders | Use `cameraPosition` directly; never redeclare it |
| `Canvas2D: Multiple readback operations using getImageData` warning | Calling `getImageData` (e.g. in Sobel pass) on default context | Pass `{ willReadFrequently: true }` on first `getContext('2d', ...)` of any height/readback canvas |
| Silvery glare noise on wet stone walls in rain | Low roughness multiplier (`<= 0.56`) + high `normalScale` (`>= 0.95`) | Keep wet stone multiplier `>= 0.65` and `normalScale` around `0.65–0.85` |
| Headless CDP screenshot/debug state reads stale frame | `Runtime.evaluate` ignores returned `Promise` by default | Pass `awaitPromise: true` when awaiting `requestAnimationFrame` helpers |
| Face bloom blowout on stylized/anime bosses | Fill `PointLight` too close or bloom threshold too low | Keep portrait fill `> 2.0` units away (`intensity ~2.0`), face roughness `~0.88`, bloom threshold `>= 0.95` |
| Z-fighting between floor, puddle `Reflector`, and contact AO | Coplanar transparent layers sharing depth/order | Layer strictly: floor (`y`), puddle `Reflector` (`y+0.014`, `renderOrder: 1`), contact AO (`y+0.022–0.025`, `renderOrder: 2`), all with `depthWrite: false` and `polygonOffset: true` |
