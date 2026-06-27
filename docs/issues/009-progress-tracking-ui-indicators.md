# Issue 9: Progress tracking + UI indicators

## What to build

Build the `useProgress` hook that manages the localStorage-backed progress store with versioning, then wire it into the playground and home page.

### `useProgress` hook

```ts
interface ProblemProgress {
  status: 'completed' | 'attempted' | 'started'
  attempts: number
  lastCode: string
}

interface ProgressStore {
  version: 1
  problems: Record<string, ProblemProgress>
}

function useProgress(): {
  getProgress(slug: string): ProblemProgress | undefined
  markStarted(slug: string, code: string): void
  markAttempted(slug: string, code: string): void
  markCompleted(slug: string, code: string): void
  getAllProgress(): Record<string, ProblemProgress>
}
```

Key: `react-lab-progress`. On version mismatch, treat stale data as absent.

### Wiring
- **Editor** — calls `markStarted` on first keystroke, updates `lastCode` on every save
- **Run Tests** — if all tests pass, calls `markCompleted`; if some fail or error, calls `markAttempted`
- **Home page** — shows completed/attempted/started badges on each card (green/orange/gray)
- **Playground sidebar** — shows the same status indicators next to each problem name

## Acceptance criteria

- [ ] `useProgress` reads/writes to `react-lab-progress` localStorage key
- [ ] Version mismatch discards stale data cleanly
- [ ] `markStarted` is called on first editor keystroke
- [ ] `lastCode` is updated on editor saves
- [ ] `markCompleted` is called when all tests pass
- [ ] `markAttempted` is called on test failure or error
- [ ] Home page cards show status badges (green checkmark for completed, orange dot for attempted, gray for untouched)
- [ ] Sidebar items show the same status indicators
- [ ] Unit tests for the hook (mock localStorage, verify read/write/migration)

## Blocked by

- Issue 4 (CodeMirror editor — for the keystroke/auto-save integration points)
- Issue 8 (test runner — for the pass/fail integration point)
