---
name: liquid-glass-nav-refs
description: >-
  Platform-sorted reference index for Apple/Android/Web "Liquid Glass" bottom
  navigation bars, spring refraction shaders, and morphing tab bar interactions.
  Filters mature, high-signal repositories from tiny unverified demos so AI
  coding agents reference reliable implementations.
---

# Liquid Glass Bottom Navigation & Refraction References

Curated by target platform and verified via GitHub API (2027-01-01). Use the **Recommended** tier as primary engineering references; avoid blindly copying tiny low-star demos.

## Recommended References (Production-Grade / High Signal)

| Platform | Repository | Stars | Last Push | Lang | What It Demonstrates |
| --- | --- | ---: | --- | --- | --- |
| **Web / React** | [`bilalgursen/liquid-glass`](https://github.com/bilalgursen/liquid-glass) | 8,538 | 2026-12-27 | TypeScript | Refracting WebGL lens controls (buttons, switches, sliders) with spring physics. Best starting point for Web/React glass effects. |
| **Android / Compose Multiplatform** | [`Kyant0/AndroidLiquidGlass`](https://github.com/Kyant0/AndroidLiquidGlass) | 5,425 | 2026-12-12 | Kotlin | Mature Compose Multiplatform Liquid Glass effect with spring snap/bounce physics. |
| **iOS (Full App Ref)** | [`TelegramMessenger/Telegram-iOS`](https://github.com/TelegramMessenger/Telegram-iOS) | 9,790 | 2026-12-31 | Swift | Production iOS codebase; inspect tab bar & fluid gesture handling directly rather than copying the whole repo. |

## Optional / Niche Reference Implementations

| Platform | Repository | Stars | Last Push | Lang | Notes |
| --- | --- | ---: | --- | --- | --- |
| **Android / CMP** | [`shayann07/liquidglass`](https://github.com/shayann07/liquidglass) | 54 | 2027-01-01 | Kotlin | Active repo focused on iOS 26/27-style real refraction in Jetpack Compose / CMP; good secondary reference alongside `Kyant0/AndroidLiquidGlass`. |
| **iOS / SwiftUI** | [`mikonyaa/LiquidGlassTabBars`](https://github.com/mikonyaa/LiquidGlassTabBars) | 32 | 2026-10-14 | Swift | Compact SwiftUI templates for native, floating, and morphing tab bar variants. |

## Low-Maturity Demos (Not Recommended as Primary Dependencies)

Do **not** treat these as production dependencies; only skim them if you specifically want a quick CSS/Flutter/RN visual sketch:

- [`fmonclus/liquid_glass_bottom_bar`](https://github.com/fmonclus/liquid_glass_bottom_bar) — 8★, last pushed 2025-09-20 (Flutter frosted pill).
- [`dev-okazawa/liquid-glass-nav`](https://github.com/dev-okazawa/liquid-glass-nav) — 5★, last pushed 2026-08-20 (Vanilla/React CSS tab bar + drawer).
- [`Kashifstar151/rn-liquid-glass-bottom-tabs`](https://github.com/Kashifstar151/rn-liquid-glass-bottom-tabs) — 5★, last pushed 2026-06-23 (React Native).

## Implementation Guardrails

- **Performance first**: Real refraction shaders (WebGL / RenderEffect / Metal) can tank mobile frame rates. Always gate with reduced-motion and low-GPU CSS `backdrop-filter` fallbacks.
- **Accessibility**: Translucent tab bars lose contrast over busy photos/text—enforce a minimum tinted scrim and crisp active-icon luminance contrast.
- **Touch ergonomics**: Keep hit targets ≥ 44×44 pt (`iOS`) / 48×48 dp (`Android`) regardless of floating pill visual size.
