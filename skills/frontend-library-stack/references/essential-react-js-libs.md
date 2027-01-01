# Essential React/JS Infrastructure Libraries

Libraries that AI coding agents frequently omit when scaffolding frontend apps. Verified status as of 2027-01-01 via GitHub API.

| Library | Stars | Last Push | Lang | Problem Solved |
| --- | ---: | --- | --- | --- |
| [`TanStack/query`](https://github.com/TanStack/query) | 50,948 | 2027-01-01 | TypeScript | Async server state: caching, deduplication, background refetching, retries, optimistic updates. Replaces fragile `useEffect` + `fetch`. |
| [`colinhacks/zod`](https://github.com/colinhacks/zod) | 44,796 | 2026-12-31 | TypeScript | Runtime schema validation for API responses, env vars, and forms with zero-drift TS type inference. |
| [`transloadit/uppy`](https://github.com/transloadit/uppy) | 31,144 | 2026-12-31 | TypeScript | Full-featured browser file uploader with resumable uploads (TUS), S3 multipart, progress UI, cropping, and webcam plugins. |
| [`krisk/Fuse`](https://github.com/krisk/Fuse) | 20,577 | 2026-12-27 | JavaScript | Zero-dependency client-side fuzzy search for docs, palettes, tables, and filters. |
| [`timolins/react-hot-toast`](https://github.com/timolins/react-hot-toast) | 11,007 | 2026-09-16 | TypeScript | Lightweight toast notifications (good alternative to `sonner`). |
| [`bvaughn/react-error-boundary`](https://github.com/bvaughn/react-error-boundary) | 8,000 | 2026-12-27 | TypeScript | Declarative error boundary with fallback rendering, `resetKeys`, and logging hooks. |
| [`evanw/thumbhash`](https://github.com/evanw/thumbhash) | 4,263 | 2024-05-26 | Swift/JS | Tiny (~28 byte) base64 image placeholder that preserves aspect ratio and alpha better than BlurHash. Algorithm is stable/mature despite low commit churn. |
| [`SupremeTechnopriest/react-idle-timer`](https://github.com/SupremeTechnopriest/react-idle-timer) | 1,212 | 2026-03-20 | TypeScript | User inactivity detection for session expiry prompts, auto-logout, and presence indicators. |
| [`charkour/zundo`](https://github.com/charkour/zundo) | 909 | 2026-01-30 | TypeScript | `<700 bytes` undo/redo middleware for Zustand stores (canvas editors, builders, forms). |

## Practical Adoption Checklist

1. **Fetching API data?** Default to `TanStack Query` rather than manual loading/error/stale-request `useEffect` hooks.
2. **Parsing user input, URL params, or external JSON?** Validate at the boundary with `zod`.
3. **Any complex client widget (charts, editors, rich cards)?** Wrap in `react-error-boundary` so one crash doesn't white-screen the whole app.
4. **Local list filtering with typos?** Add `Fuse.js` before building a backend search index.
5. **Uploads**: Start with `react-dropzone` for simple form attachments; upgrade to `uppy` if files are large, flaky-network, or require multipart/resumable uploads.
6. **Note on `thumbhash`**: The repo is primarily a reference spec with multi-language ports (including JS); don't be put off by the 2024 push date—the math/spec is complete.
