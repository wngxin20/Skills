---
name: diagram-and-slides-skills
description: >-
  Curated Agent Skills for generating editorial-quality diagrams, interactive
  codebase/architecture visualizations, and zero-dependency HTML slide decks.
  Routes between archify, diagram-design, and frontend-slides based on the
  deliverable type.
---

# Diagram, Architecture & Frontend Slides Skills

Replace generic, cramped Mermaid boxes or rigid PPTX exports with crisp, self-contained HTML/SVG diagrams and animated web presentations.

## When to Use Which Skill

| Deliverable | Recommended Repo | Stars | Last Push | Why |
| --- | --- | ---: | --- | --- |
| Interactive codebase / plan / architecture diagram | [`tt-a1i/archify`](https://github.com/tt-a1i/archify) | 116,457 | 2027-01-01 | Turns ideas, plans, or codebases into interactive diagrams or one-page visual answers (10 diagram types). |
| Editorial static diagrams & flows (HTML+SVG) | [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design) | 85,045 | 2027-01-01 | 54 editorial diagram types outputting clean, non-templated self-contained HTML+SVG. Great for docs, posts, and specs. |
| Animated web presentation / HTML slide deck | [`zarazhangrui/frontend-slides`](https://github.com/zarazhangrui/frontend-slides) | 35,379 | 2026-06-23 | Zero-dependency HTML slide decks with curated style presets (`STYLE_PRESETS.md`), `animation-patterns.md`, and `viewport-base.css`. |

## Key Notes

- **`archify` vs `diagram-design`**:
  - Use **`archify`** when exploring a codebase, system architecture, or interactive one-pager where users want to click/inspect nodes.
  - Use **`diagram-design`** when embedding crisp, print/article-ready editorial SVGs into READMEs, blogs, or PRDs.
- **`frontend-slides`**: Root already includes a standalone `SKILL.md`, `STYLE_PRESETS.md`, `animation-patterns.md`, `html-template.md`, and `viewport-base.css` — ideal for dropping directly into a deck task.
- **Note on video demos (`rolldot/rolldot`)**: For Remotion product-demo videos, [`rolldot/rolldot`](https://github.com/rolldot/rolldot) exists (29★, active 2026-12-30), though it is still very small/early-stage—treat as optional inspiration rather than a core skill dependency.
