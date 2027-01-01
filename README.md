# Skills

个人可复用 Agent / Antigravity Skills 仓库。  
A collection of reusable Agent / Antigravity Skills.

## Included Skills

| Category | Skill | Description |
| --- | --- | --- |
| 3D / WebGL | [`3d-visual-realism`](./skills/3d-visual-realism/SKILL.md) | 消除 Three.js / WebGL 3D 场景“塑料感 / AI 味”的实战优化流程：联动多通道程序化 PBR、明暗对比布光（Chiaroscuro）、高对比 HDR PMREM、Contact AO、体积光束、实时平面水洼反射及电影级镜头后期。 |
| Frontend Stack | [`frontend-library-stack`](./skills/frontend-library-stack/SKILL.md) | 精选 React/TS/JS UI 组件与“AI 写页面常漏”的生产级基础库选型指南（`sonner`、`cmdk`、`TanStack Query/Table`、`zod`、`floating-ui`、`dnd-kit`、`uppy`、`Fuse.js`、`cult-ui`、`affectui` 等）。 |
| UI / Design Skills | [`ui-design-skills-directory`](./skills/ui-design-skills-directory/SKILL.md) | 已核验的高星 AI 设计技能包与反“AI 味”工作流路由（`anthropics/skills`、`ui-ux-pro-max-skill`、`awesome-design-md`、`taste-skill`、`impeccable`、`hallmark`、`emilkowalski/skills`、`jakubkrehel/skills`、`gsap-skills`、`stitch-skills`、`logo-design-skill`、`scroll-world`、`dimensional-drawing`）。 |
| Diagrams & Slides | [`diagram-and-slides-skills`](./skills/diagram-and-slides-skills/SKILL.md) | 架构图、编辑级流程图与零依赖 HTML 演示文稿技能路由（`archify`、`diagram-design`、`frontend-slides`）。 |
| Mobile / Web Motion | [`liquid-glass-nav-refs`](./skills/liquid-glass-nav-refs/SKILL.md) | 按平台分级的液态玻璃底部导航与折射动效参考库（Web/React、Android/CMP、iOS/SwiftUI），已过滤低星 Demo。 |

## Repository Structure

```text
Skills/
├── README.md
└── skills/
    ├── 3d-visual-realism/
    │   ├── SKILL.md
    │   └── references/
    │       ├── procedural-pbr-recipes.md
    │       ├── lighting-shaders-and-postfx.md
    │       └── verification-checklist.md
    ├── frontend-library-stack/
    │   ├── SKILL.md
    │   └── references/
    │       ├── ui-components.md
    │       └── essential-react-js-libs.md
    ├── ui-design-skills-directory/
    │   ├── SKILL.md
    │   └── references/
    │       ├── design-and-polish-skills.md
    │       └── brand-and-motion-skills.md
    ├── diagram-and-slides-skills/
    │   └── SKILL.md
    └── liquid-glass-nav-refs/
        └── SKILL.md
```

## X-Share Audit Verdict (2027-01-01)

All external links collected from X were audited via GitHub API before curation:

- **✅ Adopted (high stars, actively maintained, clear value)**:
  - **UI & React/JS stack** (`frontend-library-stack`): `floating-ui`, `TanStack/table`, `TanStack/query`, `colinhacks/zod`, `transloadit/uppy`, `krisk/Fuse`, `clauderic/dnd-kit`, `emilkowalski/sonner`, `dip/cmdk`, `react-dropzone`, `timolins/react-hot-toast`, `davidjerleke/embla-carousel`, `barvian/number-flow`, `nolly-studio/cult-ui`, `bvaughn/react-error-boundary`, `gpbl/react-day-picker`, `guilhermerodz/input-otp`, `evanw/thumbhash` (stable spec), `flohoeller/affectui`.
  - **Design & Agent Skills** (`ui-design-skills-directory`): `anthropics/skills`, `nextlevelbuilder/ui-ux-pro-max-skill`, `VoltAgent/awesome-design-md`, `Leonxlnx/taste-skill`, `pbakaus/impeccable`, `Nutlope/hallmark`, `emilkowalski/skills`, `greensock/gsap-skills`, `google-labs-code/stitch-skills`, `jakubkrehel/skills`, `oso95/scroll-world`, `kaankiziltug/logo-design-skill`, `enesozturk/dimensional-drawing`.
  - **Diagrams & Slides** (`diagram-and-slides-skills`): `tt-a1i/archify`, `cathrynlavery/diagram-design`, `zarazhangrui/frontend-slides`.
  - **Liquid Glass (mature tier)** (`liquid-glass-nav-refs`): `TelegramMessenger/Telegram-iOS`, `bilalgursen/liquid-glass`, `Kyant0/AndroidLiquidGlass`.
- **🟡 Optional / Niche (use only when the stack/need matches)**:
  - `SupremeTechnopriest/react-idle-timer` (1.2k★), `charkour/zundo` (909★, Zustand only), `shayann07/liquidglass` (54★, active CMP), `mikonyaa/LiquidGlassTabBars` (32★, SwiftUI templates).
- **⚠️ Skipped / Not recommended as primary skills (too small, early-stage, or stale)**:
  - `ogabrielalonso/website-cloner` (4★)
  - `rolldot/rolldot` (29★, niche Remotion video templates)
  - `fmonclus/liquid_glass_bottom_bar` (8★, last pushed 2025-09)
  - `dev-okazawa/liquid-glass-nav` (5★)
  - `Kashifstar151/rn-liquid-glass-bottom-tabs` (5★)

## Methodology Origin

`3d-visual-realism` distills the core perception principles highlighted in
Bilibili video [`BV1HSSszSEeg`](https://www.bilibili.com/video/BV1HSSszSEeg)
(*Vibecoding 的 3D 作品为啥一股 AI 味？*, referencing Turner Whitted / Microsoft
Research 2001) together with battle-tested Three.js r188+ WebGL shader,
Canvas2D PBR, and headless verification patterns verified in real projects.

The four curated reference skills distill and filter real GitHub repositories
shared on X (audited via `gh api` on 2027-01-01) without bundling stale
third-party repo clones.

## Usage in Antigravity

- **Project scope**: Copy any folder under `skills/<skill-name>` into your
  repository's `.agents/skills/<skill-name>/`.
- **Global scope**: Copy `skills/<skill-name>` into
  `~/.gemini/config/skills/<skill-name>/` (or import via `skills.json`).
