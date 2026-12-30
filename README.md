# Skills

个人可复用 Agent / Antigravity Skills 仓库。  
A collection of reusable Agent / Antigravity Skills.

## Included Skills

| Skill | Description |
| --- | --- |
| [`3d-visual-realism`](./skills/3d-visual-realism/SKILL.md) | 消除 Three.js / WebGL 3D 场景“塑料感 / AI 味”的实战优化流程：在不增加模型面数的前提下，通过联动多通道程序化 PBR（`normalMap` + `roughnessMap` + `metalnessMap`）、明暗对比布光（Chiaroscuro）、按氛围缓存的高对比 HDR PMREM、接触阴影贴花（Contact AO）、体积光束、实时平面水洼反射及电影级镜头后期提升真实感。 |

## Repository Structure

```text
Skill/
├── README.md
└── skills/
    └── 3d-visual-realism/
        ├── SKILL.md
        └── references/
            ├── procedural-pbr-recipes.md
            ├── lighting-shaders-and-postfx.md
            └── verification-checklist.md
```

## Methodology Origin

`3d-visual-realism` distills the core perception principles highlighted in
Bilibili video [`BV1HSSszSEeg`](https://www.bilibili.com/video/BV1HSSszSEeg)
(*Vibecoding 的 3D 作品为啥一股 AI 味？*, referencing Turner Whitted / Microsoft
Research 2001) together with battle-tested Three.js r188+ WebGL shader,
Canvas2D PBR, and headless verification patterns verified in real projects.

## Usage in Antigravity

- **Project scope**: Copy `skills/3d-visual-realism` into your repository's
  `.agents/skills/3d-visual-realism/`.
- **Global scope**: Copy `skills/3d-visual-realism` into
  `~/.gemini/config/skills/3d-visual-realism/` (or import via `skills.json`).
