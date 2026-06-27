# Issue 3: Home page with problem listing

## What to build

Replace the home page placeholder with real content: render lessons and challenges as separate sections, each in a two-column responsive grid of shadcn `Card` components.

Each card shows:
- Title
- Difficulty badge (for challenges: Easy/Medium/Hard in green/yellow/red)
- A small status indicator placeholder (real progress wired in Issue 9)

Add a `<select>` filter for challenge difficulty. Clicking a card navigates to `/play/exercise/:slug` or `/play/challenge/:slug`.

## Acceptance criteria

- [ ] Lessons and challenges render in separate sections with section headings
- [ ] Each section uses a two-column grid layout for cards
- [ ] Challenge cards show a difficulty badge with correct color
- [ ] Difficulty filter (`<select>`) filters challenge cards
- [ ] Clicking a card navigates to the correct playground route
- [ ] Breadcrumb-like top nav shows "Home" on the current page
- [ ] All cards use shadcn `Card` component

## Blocked by

- Issue 2 (problem content pipeline)
