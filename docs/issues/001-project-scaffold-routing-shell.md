# Issue 1: Project scaffold + routing shell

## What to build

Set up the Vite + React + TypeScript project, install all dependencies (TanStack Router, Tailwind v4, shadcn/ui, pnpm), and create the two main routes as empty shells.

The two routes are:
- `/` — Home page (placeholder text for now)
- `/play/:type/:slug` — Playground page showing the sidebar skeleton on the left and the 2×2 grid with empty panel placeholders on the right

Wire up TanStack Router with a root layout containing a top nav bar with a "Home" link and the current page title.

## Acceptance criteria

- [ ] `pnpm dev` starts the dev server with no errors
- [ ] `/` renders with placeholder text
- [ ] `/play/exercise/hello-world` renders the playground shell with sidebar + 2×2 grid placeholder panels
- [ ] Top nav bar shows on both routes with a working "Home" link
- [ ] Tailwind v4 classes work (test with a simple colored div)
- [ ] One shadcn/ui component (`Button`) is installable and renders

## Blocked by

None — can start immediately.
