# UI Components & Design-Engineer Primitives

Verified status as of 2027-01-01 via GitHub API.

## Core Interaction Primitives

| Library | Stars | Last Push | Lang | When to Use |
| --- | ---: | --- | --- | --- |
| [`floating-ui/floating-ui`](https://github.com/floating-ui/floating-ui) | 33,186 | 2027-01-01 | TypeScript | Low-level positioning for tooltips, popovers, dropdowns, menus, and collision-aware floating panels. |
| [`TanStack/table`](https://github.com/TanStack/table) | 28,928 | 2026-12-28 | TypeScript | Headless tables/datagrids with sorting, filtering, grouping, pagination, and virtualization. |
| [`clauderic/dnd-kit`](https://github.com/clauderic/dnd-kit) | 18,297 | 2026-12-21 | TypeScript | Sortable lists, Kanban columns, grids, and accessible keyboard/pointer drag-and-drop. |
| [`emilkowalski/sonner`](https://github.com/emilkowalski/sonner) | 13,874 | 2026-12-21 | TypeScript | Default toast notification component for modern React/Next.js apps (great defaults, stacking, swipe-to-dismiss). |
| [`dip/cmdk`](https://github.com/dip/cmdk) | 13,621 | 2025-10-29 | TypeScript | Fast, unstyled `⌘K` command menu (VS Code / Raycast style). Note: `pacocoursey/cmdk` redirects here. |
| [`react-dropzone/react-dropzone`](https://github.com/react-dropzone/react-dropzone) | 11,211 | 2026-12-31 | TypeScript | Simple HTML5 file drag-and-drop zone with file-type/size validation and previews. |
| [`davidjerleke/embla-carousel`](https://github.com/davidjerleke/embla-carousel) | 8,734 | 2026-12-28 | TypeScript | Lightweight carousel with fluid physics, infinite loop, and crisp swipe precision. |
| [`barvian/number-flow`](https://github.com/barvian/number-flow) | 8,314 | 2026-12-29 | TypeScript | Smooth rolling-digit animation for KPIs, counters, pricing toggles, and live metrics (React/Vue/Svelte/JS). |
| [`gpbl/react-day-picker`](https://github.com/gpbl/react-day-picker) | 7,008 | 2026-12-28 | TypeScript | Customizable calendar & date-range picker; standard foundation for shadcn/ui Calendar. |
| [`guilhermerodz/input-otp`](https://github.com/guilhermerodz/input-otp) | 3,435 | 2026-09-10 | JavaScript | Accessible, unstyled OTP / verification code input with paste and SMS autofill support. |

## Animated Component Collections & AI Agent UI

| Collection | Stars | Last Push | Lang | Notes |
| --- | ---: | --- | --- | --- |
| [`nolly-studio/cult-ui`](https://github.com/nolly-studio/cult-ui) ([cult-ui.com](https://www.cult-ui.com/)) | 8,313 | 2026-10-29 | TypeScript | 150+ free shadcn/ui animated components built with Tailwind CSS + Motion. Great for copy-pasting polished hero blocks, cards, and micro-interactions. |
| [`flohoeller/affectui`](https://github.com/flohoeller/affectui) | 3,232 | 2026-12-31 | TypeScript | Specialized React components for AI agent interfaces: agent trees, tool calls, execution traces, handoffs, and human-in-the-loop approvals. |

## Selection Tips

- **Toasts**: Use `sonner` for polished stacking/theming out of the box; only swap to `react-hot-toast` if you want a smaller legacy footprint.
- **Popovers/Dropdowns**: If using Radix UI or Base UI, `floating-ui` is usually already under the hood—don't double-install unless building custom floating layers.
- **cult-ui**: Treat it as a copy-paste reference library (like shadcn/ui), not a monolithic runtime dependency.
