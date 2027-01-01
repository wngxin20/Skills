# Brand `DESIGN.md`, Motion, 3D Scroll, Logo & Stitch Skills

Verified status & internal layout as of 2027-01-01 via GitHub API.

## 1. [`VoltAgent/awesome-design-md`](https://github.com/VoltAgent/awesome-design-md) — 150,066★
- **Last push**: 2026-12-21 | **Folder**: `design-md/`
- **Best for**: Picking a real-world brand design system `DESIGN.md` (Apple, Stripe, etc.) and dropping it into a project root so agents keep tokens, spacing, typography, and tone consistent.

## 2. [`greensock/gsap-skills`](https://github.com/greensock/gsap-skills) — 20,855★ (Official)
- **Last push**: 2026-07-29
- **Sub-skills**: `gsap-core`, `gsap-frameworks`, `gsap-performance`, `gsap-plugins`, `gsap-react`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-utils`, plus `llms.txt`.
- **Best for**: Teaching AI agents idiomatic GSAP (`useGSAP`, cleanup, ScrollTrigger pinning/scrubbing, GPU-friendly transforms) so animations don't leak or jank.

## 3. [`google-labs-code/stitch-skills`](https://github.com/google-labs-code/stitch-skills) — 19,250★ (Official)
- **Last push**: 2026-12-22 | **Lang**: TypeScript | **Folder**: `plugins/`
- **Best for**: Teams using the Google Stitch MCP server to turn generated designs into clean React/web code.

## 4. [`oso95/scroll-world`](https://github.com/oso95/scroll-world) — 12,103★
- **Last push**: 2026-07-29 | **Lang**: JavaScript
- **Sub-skills**: `scroll-world`
- **Best for**: Immersive brand storytelling landing pages where scroll drives a 3D camera flythrough. Pair with [`3d-visual-realism`](../../3d-visual-realism/SKILL.md) if WebGL scenes look flat/plastic.

## 5. [`kaankiziltug/logo-design-skill`](https://github.com/kaankiziltug/logo-design-skill) — 10,547★
- **Last push**: 2026-12-07 | **Lang**: HTML
- **Sub-skills**: `logo-design`
- **Best for**: Constructing clean, geometric, scalable SVG marks instead of distorted AI-hallucinated paths.

## 6. [`enesozturk/dimensional-drawing`](https://github.com/enesozturk/dimensional-drawing) — 2,672★
- **Last push**: 2026-10-24 | **Lang**: HTML
- **Sub-skills**: `dimensional-drawing`, `dimensional-drawing-motion`
- **Best for**: Apple-style exploded/isometric technical blueprint drawings for UI components and hardware/product showcases.

## Practical Pairing Recipes

- **New SaaS / App UI**: `awesome-design-md` (1 brand file) + `emilkowalski/skills` (`emil-design-eng`) + `jakubkrehel/skills` (`viewport-audit` before shipping).
- **High-craft Marketing / Landing Page**: `taste-skill` (or `hallmark`) + `gsap-skills` (`gsap-scrolltrigger`, `gsap-react`) + `pbakaus/impeccable` (`critique` & `polish`).
- **3D Showcase Page**: `scroll-world` + local [`3d-visual-realism`](../../3d-visual-realism/SKILL.md).
