---
name: frontend-library-stack
description: >-
  Curated React/TypeScript/JS library selection guide covering battle-tested UI
  primitives (toasts, command palettes, OTP inputs, animated numbers, carousels,
  drag-and-drop, date pickers, dropzones, headless tables, floating positioning,
  shadcn animated blocks) and essential infrastructure libraries AI coding agents
  frequently forget (data fetching, schema validation, error boundaries, fuzzy
  search, image placeholders, uploads, undo/redo, idle timers). Use when choosing
  or recommending frontend dependencies for React/Next.js/Vite web apps.
---

# Frontend Library Stack (Curated React/JS Selection Guide)

Stop reinventing brittle UI primitives or missing production essentials when building React / Next.js / Vite apps. Use this skill to pick mature, actively maintained libraries instead of hand-rolling fragile custom implementations.

## Core Rule: Reuse Before Hand-Rolling

AI coding agents frequently over-build custom toasts, drag-and-drop, date math, fuzzy search, or form validation from scratch. Check the decision matrix below before writing bespoke UI/state infrastructure.

## Quick Decision Matrix

| Need | Recommended Default | Alternative / Notes |
| --- | --- | --- |
| Toast notifications | [`sonner`](https://github.com/emilkowalski/sonner) (13.9k★) | [`react-hot-toast`](https://github.com/timolins/react-hot-toast) (11.0k★) if you prefer ultra-minimal API |
| Command palette (`⌘K`) | [`cmdk`](https://github.com/dip/cmdk) (13.6k★) | Headless & composable; note `pacocoursey/cmdk` redirects to `dip/cmdk` |
| OTP / verification code input | [`input-otp`](https://github.com/guilhermerodz/input-otp) (3.4k★) | Handles paste, autofill, keyboard nav & accessibility |
| Animated numbers / counters | [`number-flow`](https://github.com/barvian/number-flow) (8.3k★) | React, Vue, Svelte, vanilla TS/JS |
| Carousel / slider | [`embla-carousel`](https://github.com/davidjerleke/embla-carousel) (8.7k★) | Lightweight, touch-precise, framework-agnostic core |
| Drag and drop / sortable | [`dnd-kit`](https://github.com/clauderic/dnd-kit) (18.3k★) | Accessible lists, grids, trees, Kanban boards |
| Date picker / calendar | [`react-day-picker`](https://github.com/gpbl/react-day-picker) (7.0k★) | Single, range, multi-select; pairs with shadcn/ui |
| File upload (simple dropzone) | [`react-dropzone`](https://github.com/react-dropzone/react-dropzone) (11.2k★) | Upgrade to [`uppy`](https://github.com/transloadit/uppy) (31.1k★) for resumable/TUS/S3/camera pipelines |
| Tables / datagrids | [`TanStack Table`](https://github.com/TanStack/table) (28.9k★) | Headless sorting, filtering, pagination, virtualization |
| Tooltips / popovers / floating UI | [`floating-ui`](https://github.com/floating-ui/floating-ui) (33.2k★) | Industry standard positioning engine |
| Animated shadcn/ui blocks | [`cult-ui`](https://github.com/nolly-studio/cult-ui) (8.3k★) | 150+ free Tailwind + Motion components ([cult-ui.com](https://www.cult-ui.com/)) |
| AI agent UI components | [`affectui`](https://github.com/flohoeller/affectui) (3.2k★) | Agent trees, tool calls, traces, handoffs & approvals |
| Server state / caching | [`TanStack Query`](https://github.com/TanStack/query) (50.9k★) | Replace manual `useEffect` + `fetch` loading/error state |
| Schema & form validation | [`zod`](https://github.com/colinhacks/zod) (44.8k★) | TypeScript-first runtime validation + static type inference |
| Error boundaries | [`react-error-boundary`](https://github.com/bvaughn/react-error-boundary) (8.0k★) | Clean fallback UI & reset keys |
| Client-side fuzzy search | [`Fuse.js`](https://github.com/krisk/Fuse) (20.6k★) | Zero-dependency local search for small-to-medium datasets |
| Compact image placeholder | [`thumbhash`](https://github.com/evanw/thumbhash) (4.3k★) | Stable algorithm (last push 2024-05); great for blur-up previews |
| Undo / redo state (Zustand) | [`zundo`](https://github.com/charkour/zundo) (909★) | `<700 bytes` middleware for Zustand; use only when Zustand is already present |
| Idle / session timeout | [`react-idle-timer`](https://github.com/SupremeTechnopriest/react-idle-timer) (1.2k★) | Useful for admin/finance dashboards needing auto-logout |

## Detailed References

- UI components & animated blocks: [ui-components.md](./references/ui-components.md)
- Infrastructure & "AI often forgets" libs: [essential-react-js-libs.md](./references/essential-react-js-libs.md)

## Guardrails

- **Don't install duplicates** (e.g., install either `sonner` OR `react-hot-toast`, not both; pick `react-dropzone` for simple uploads OR `uppy` for full upload pipelines).
- **Prefer headless / unstyled primitives** (`cmdk`, `TanStack Table`, `floating-ui`, `react-day-picker`) when the project already uses Tailwind or a custom design system.
- **Keep bundles lean**: check if the project already has a state manager before adding `zundo`, and only add `react-idle-timer` when session-timeout UX is actually needed.
