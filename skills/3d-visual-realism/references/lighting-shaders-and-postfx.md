# Chiaroscuro Lighting, Reflections, Shaders & Filmic Post-FX

## 1. Warm/Cool Chiaroscuro Lighting Rig

Replace flat global fill (`HemisphereLight` ~`0.95+`) with high-contrast
directional separation:

- **`HemisphereLight`**: low fill (`0.26–0.46`) with a **near-black ground color**
  (e.g., `#090606` dusk, `#070b14` moonlit night, `#040508` abyss) so shadow sides
  and undersides retain depth.
- **Key `DirectionalLight`**: strong (`1.65–3.15`), colored per mood (warm amber
  `#ffb56e` vs cool moonlight `#b4d8ff`). Use `THREE.PCFShadowMap` (unified in
  Three.js r188+) with:
  ```js
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFShadowMap;
  keyLight.shadow.mapSize.set(isMobile ? 1024 : 2048, isMobile ? 1024 : 2048);
  keyLight.shadow.bias = -0.0004;
  keyLight.shadow.normalBias = 0.032;
  keyLight.shadow.radius = 2.6;
  ```
- **Rim `DirectionalLight`**: opposite side from key (`1.28–1.55`), complementary
  hue (e.g., cool slate-blue `#5c82bd` behind a warm amber key) to carve crisp
  silhouettes out of dark backgrounds.
- **Mood-reactive stone wetness**: lerp `mat.roughness = baseRoughness * mult`
  for non-mapped or partially mapped stone surfaces. Keep rain multiplier
  **`>= 0.62–0.66`** to prevent distracting silvery sparkle on brick edges.

## 2. Mood-Aware High-Contrast HDR PMREM Light Cards

Do not rely on a flat grey `PMREM` room. Build a dark scene containing a few
bright HDR light cards (values `> 1.0`) matching the key, rim, and practical fire
bounce, and cache one `PMREM` texture per era/mood (always dispose temporary
geometries, materials, and `PMREMGenerator`).

```js
export function createProceduralEnvMap(renderer, palette) {
  const pmrem = new THREE.PMREMGenerator(renderer);
  pmrem.compileEquirectangularShader();

  const envScene = new THREE.Scene();
  envScene.background = new THREE.Color(palette.bg); // e.g. 0x07060a
  const disposables = [];

  // Intense directional key disk for sharp specular kicks
  const keyGeo = new THREE.CircleGeometry(6.2, 24);
  const keyMat = new THREE.MeshBasicMaterial({
    color: new THREE.Color(...palette.key), // e.g. [3.2, 1.45, 0.58]
    side: THREE.DoubleSide,
  });
  const keyCard = new THREE.Mesh(keyGeo, keyMat);
  keyCard.position.set(-7, 9, -14);
  keyCard.lookAt(0, 0, 0);
  envScene.add(keyCard);
  disposables.push(keyGeo, keyMat);

  // Opposite high-contrast rim card + subtle dark fill + low warm bounce + dark ground
  // ...same pattern using PlaneGeometry(18, 12), SphereGeometry(2.4), CircleGeometry(30)

  const rt = pmrem.fromScene(envScene, 0.032);
  pmrem.dispose();
  for (const d of disposables) d.dispose();
  return rt.texture;
}
```

On stylized/organic skin, reduce `envMapIntensity` to `0.72–0.80` so characters
do not look like lacquered figurines.

## 3. Contact AO Grounding Decal

Place soft radial shadow discs underneath feet, pillars, gravestones, chests,
bonfires, and pedestals so objects feel anchored even outside sharp shadow
frustums:

```js
export function createContactAoDecal(aoTex, radius, opacity = 0.55, yOffset = 0.022) {
  const geo = new THREE.PlaneGeometry(radius * 2, radius * 2);
  geo.rotateX(-Math.PI / 2);
  const mat = new THREE.MeshBasicMaterial({
    map: aoTex,
    transparent: true,
    opacity,
    depthWrite: false,
    polygonOffset: true,
    polygonOffsetFactor: -1,
    polygonOffsetUnits: -1,
  });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.position.y = yOffset;
  mesh.renderOrder = 2; // above floor (0) and puddle reflector (1)
  return mesh;
}
```

## 4. Volumetric Light Shafts (Open Tapered Cones)

Use open-ended `CylinderGeometry(topR, botR, h, 18, 1, true)` tilted along the
key light direction (`rotation.set(0.24, 0, -0.20)`), with view-angle Fresnel
edge fade + vertical falloff + drifting fBm dust:

```js
export function createVolumetricShaftMaterial() {
  return new THREE.ShaderMaterial({
    transparent: true,
    depthWrite: false,
    blending: THREE.AdditiveBlending,
    side: THREE.DoubleSide,
    uniforms: {
      uTime: { value: 0 },
      uColor: { value: new THREE.Color('#ffaa58') },
      uOpacity: { value: 0.24 },
    },
    vertexShader: `
      varying vec2 vUv;
      varying float vFresnel;
      varying vec3 vWorldPos;
      void main() {
        vUv = uv;
        vec4 mvPos = modelViewMatrix * vec4(position, 1.0);
        vec3 nView = normalize(normalMatrix * normal);
        vFresnel = pow(abs(dot(nView, normalize(-mvPos.xyz))), 2.1);
        vWorldPos = (modelMatrix * vec4(position, 1.0)).xyz;
        gl_Position = projectionMatrix * mvPos;
      }
    `,
    fragmentShader: `
      uniform float uTime;
      uniform vec3 uColor;
      uniform float uOpacity;
      varying vec2 vUv;
      varying float vFresnel;
      varying vec3 vWorldPos;
      // include fbm() helper
      void main() {
        float vFade = smoothstep(0.0, 0.28, vUv.y) * smoothstep(1.0, 0.15, vUv.y);
        float dust = fbm(vec2(vUv.x * 6.0 + uTime * 0.04, vUv.y * 3.8 - uTime * 0.08));
        float mote = fbm(vec2(vWorldPos.x * 0.45 + uTime * 0.05, vWorldPos.y * 0.35 - uTime * 0.12));
        float shimmer = 0.72 + 0.45 * dust + 0.18 * smoothstep(0.62, 0.92, mote);
        float alpha = vFresnel * vFade * shimmer * uOpacity;
        gl_FragColor = vec4(uColor * alpha * 1.15, alpha);
      }
    `,
  });
}
```

## 5. Real-Time Planar Wet-Puddle `Reflector`

Use `Reflector` from `three/examples/jsm/objects/Reflector.js` **only on
high-quality desktop GPUs** (`!isMobile && supportsHalfFloat && qualityMode === 'high'`),
always wrapped in `try/catch`, with `multisample: 0`, `textureWidth: 512`,
`textureHeight: 512`, `clipBias: 0.004`, and distance culling (`dist < 36`).

```js
const refl = new Reflector(new THREE.CircleGeometry(radius, 40), {
  textureWidth: 512,
  textureHeight: 512,
  clipBias: 0.004,
  color: 0xd0dce8,
  multisample: 0,
  shader: createWetPuddleReflectorShader(groundTex.puddleMask),
});
refl.rotation.x = -Math.PI / 2;
refl.position.set(x, floorY + 0.014, z);
refl.material.transparent = true;
refl.material.depthWrite = false;
refl.material.polygonOffset = true;
refl.material.polygonOffsetFactor = -1;
refl.material.polygonOffsetUnits = -1;
refl.renderOrder = 1;
```

Shader notes:
- **Never redeclare `uniform vec3 cameraPosition;`** — Three.js injects it.
- Discard pixels where `smoothstep(0.18, 0.62, mask) * uWetness < 0.01`.
- Perturb `projUv.xy` by gentle wave ripples plus concentric raindrop rings when
  `uRainStrength > 0.05`.
- Drive reflectivity and alpha with grazing-angle Fresnel
  `mix(0.24, 0.88, pow(1.0 - ndv, 3.6))`.
- Keep `#include <tonemapping_fragment>` and `#include <colorspace_fragment>` at
  the end; Three.js makes them no-ops when rendering into linear `EffectComposer`
  targets so double-gamma does not occur.

## 6. Post-`OutputPass` Filmic Camera Shader

Run after `RenderPass` → `UnrealBloomPass(res, 0.34, 0.48, 0.96)` → `OutputPass`:

```js
export const FilmicCameraShader = {
  uniforms: {
    tDiffuse: { value: null },
    uTime: { value: 0 },
    uVignette: { value: 0.28 },
    uGrain: { value: 0.024 },
    uChromatic: { value: 0.0011 },
    uWarmth: { value: 0.14 },
  },
  vertexShader: `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform sampler2D tDiffuse;
    uniform float uTime, uVignette, uGrain, uChromatic, uWarmth;
    varying vec2 vUv;

    float filmHash(vec2 p) {
      return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453123);
    }

    void main() {
      vec2 c = vUv - 0.5;
      float r2 = dot(c, c) * 2.0;

      // Corner-weighted subtle chromatic dispersion (sharp center)
      vec2 ca = c * r2 * uChromatic;
      vec3 col = vec3(
        texture2D(tDiffuse, vUv + ca).r,
        texture2D(tDiffuse, vUv).g,
        texture2D(tDiffuse, vUv - ca).b
      );

      // Gentle warm/cool split-toning & micro S-curve contrast
      float luma = dot(col, vec3(0.2126, 0.7152, 0.0722));
      float shadowMask = 1.0 - smoothstep(0.05, 0.42, luma);
      float highMask = smoothstep(0.55, 1.0, luma);
      vec3 coolShadow = vec3(-0.012, -0.004, 0.018);
      vec3 warmHigh = mix(vec3(-0.012, 0.002, 0.022), vec3(0.024, 0.010, -0.016), uWarmth * 0.5 + 0.5);
      col += coolShadow * shadowMask + warmHigh * highMask * (0.4 + 0.6 * abs(uWarmth));
      col = mix(col, smoothstep(0.0, 1.0, col), 0.09);

      // Soft optical vignette
      col *= 1.0 - uVignette * smoothstep(0.32, 1.18, r2);

      // Luminance-weighted 35mm film grain (cleaner highlights)
      float grain = (filmHash(vUv * 512.0 + fract(uTime * 17.3)) - 0.5) * uGrain;
      col += grain * (1.0 - clamp(luma, 0.0, 1.0) * 0.68);

      gl_FragColor = vec4(clamp(col, 0.0, 1.0), 1.0);
    }
  `,
};
```
