# Issue 10: Responsive layout + polish

## What to build

Make the app work on tablets and smaller laptops, block mobile access, and add the finishing touches.

### Responsive breakpoints
- **Desktop (>1024px):** Full layout as built — sidebar visible, 2×2 grid in playground
- **Tablet / small laptop (768–1024px):**
  - Sidebar collapses to a shadcn `Sheet` drawer (hamburger button top-left)
  - Playground 2×2 grid stacks vertically: Description → Code Editor → Live Preview → Test Runner
  - Each panel is full-width
- **Mobile (<768px):** Render a centered message: "react-lab is designed for tablet and desktop screens. Please visit on a larger device."

### Polish
- **Resizable panels:** Use shadcn `Resizable` component to add draggable dividers between playground panels
- **Error boundaries:** Wrap each playground panel (Description, Editor, Preview, Test Runner) in an `ErrorBoundary` that shows a "Something went wrong" fallback without crashing the whole page
- **Loading states:** Show skeleton placeholders while iframes initialize
- **Empty states:** "No challenges match this filter" when difficulty filter yields zero results

## Acceptance criteria

- [ ] Full layout renders correctly at >1024px
- [ ] Sidebar becomes a Sheet drawer at 768–1024px
- [ ] Playground panels stack vertically at 768–1024px
- [ ] Mobile view (<768px) shows a centered "use a larger device" message, no app content
- [ ] Playground panels are resizable with draggable dividers (on desktop)
- [ ] Error boundaries catch and show fallback per panel without crashing other panels
- [ ] Iframe loading shows a skeleton/spinner placeholder
- [ ] Empty filter state shows a "no results" message
- [ ] No layout shift or content overflow at any supported width

## Blocked by

- Issue 3 (home page)
- Issue 4 (CodeMirror editor)
- Issue 8 (test runner + live preview — the panels being wrapped)
- Issue 9 (progress indicators — sidebar items show status)
