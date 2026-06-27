# react-lab

A free, no-authentication React-based learning platform with built-in coding problems, a code runner, test cases, and instant feedback. Progress is stored in localStorage.

## Tech Stack

- **Build tool:** Vite
- **Framework:** React 19 (or latest stable)
- **Routing:** TanStack Router
- **Styling:** Tailwind CSS v4 + shadcn/ui
- **Language:** TypeScript (with some JSX/TSX)
- **Package manager:** pnpm

## Responsiveness

- **Desktop (>1024px):** Full 2×2 grid with sidebar as shown in the Layout section.
- **Tablet / small laptop (768–1024px):** Sidebar collapses to a drawer (shadcn Sheet). The 2×2 grid stacks vertically: Description → Code Editor → Live Preview → Test Runner.
- **Mobile (<768px):** Blocked with a message asking the user to visit on a larger screen.

## Layout

The app has two main screens:

### Home (`/`)
Shows **Lessons** and **Challenges** in separate sections, each in a two-column grid card layout. Items are listed in a logical learning order (for absolute beginners) but the user is free to pick any item.

### Playground (`/play/:type/:slug`)
The main interaction screen. Layout:

```
┌───────────┬──────────────────────┬──────────────────────┐
│  Sidebar  │   Description        │   Code Editor        │
│  (list of ├──────────────────────┴──────────────────────┤
│   items)  │   Live Preview       │   Test Runner        │
└───────────┴──────────────────────┴──────────────────────┘
```

- **Sidebar**: Navigate between items without returning Home.
- **Top nav**: Global navigation (Home, breadcrumbs, etc.).
- **Description**: Lesson text or Challenge statement (markdown).
- **Code Editor**: Where the user writes their solution.
- **Live Preview**: Renders the user's React component output in real time.
- **Test Runner**: Shows test case results (pass/fail/error).

## Glossary

### Lesson
A self-contained unit that teaches a concept then immediately tests understanding with a short **Exercise**. Example: "JavaScript Closures" — explains closures, then asks you to write a function that uses a closure.

### Exercise
A short, scoped coding task embedded inside a **Lesson**. Uses the same runner/test/AST infra as **Challenges**. Completing an Exercise does **not** affect Challenge progress.

### Challenge
A standalone problem designed to test problem-solving, architecture, reasoning, or debugging skills. Not paired with instructional content. Uses the same runner/test/AST infra as **Exercises**. Completing a Challenge does **not** affect Lesson progress.

### Problem
A generic term covering both **Exercises** (inside Lessons) and **Challenges** (standalone). A Problem has a slug, title, description, starter code, hidden/visible test cases, and an AST-validity check.

### Runner (Test Runner)
The execution environment that takes user-submitted code, runs it against the test cases for the current Problem, and returns pass/fail/error feedback. Runs in a sandboxed environment (separate from Live Preview).

### Live Preview
An iframe-based sandbox that renders the user's React component in real time using a client-side compiler (e.g. @babel/standalone). Only shown for Problems where `hasPreview: true`.

### Code Editor
Uses **CodeMirror 6** with a toggle between **Normal mode** and **Vim mode**.

### AST Validity Check
A structural analysis of the user's submitted code (using an AST parser, not string matching) to enforce constraints the problem designer specifies — e.g. "must use a for loop" or "must not use Array.prototype.sort".

### AST Validity Check Rule System
A library of ~15-20 built-in AST matcher functions (e.g. `must-use-hook`, `must-not-use-var`, `must-use-arrow-function`). Problems configure them declaratively. A `customValidator` escape hatch exists for rules the built-in library doesn't cover.

### Test Case Model
Each test case is a function (not JSON) that imports or receives the user's code, executes it (including mounting React components where applicable), and asserts on the result/DOM output.

## Content Pipeline

Problems are stored as one TypeScript file per problem, discovered via Vite `import.meta.glob`. No registry file to maintain.

```
problems/
  lessons/
    01-js-basics/problem.ts
    02-closures/problem.ts
  challenges/
    easy/
      01-debounce/problem.ts
    medium/
      01-event-emitter/problem.ts
    hard/
```

## Problem Schema

Each Problem (Lesson Exercise or Challenge) has a definition that includes:
- `hasPreview: boolean` — whether the Live Preview pane is shown
- `hasTests: boolean` — whether the Test Runner pane is shown
- Both are optional; the playground hides inactive panes.

## Code Sandboxing Strategy

User code (both runner tests and live preview) executes inside isolated iframes with `sandbox="allow-scripts"` (no `allow-same-origin`, no `allow-popups`, no `allow-forms`). Communication happens over `postMessage`.

### Parent–Iframe Protocol

Typed `postMessage` messages:

```ts
// Parent → iframe
{ type: "RUN_CODE", payload: { code: string, testCases: TestCase[] } }
{ type: "PREVIEW_CODE", payload: { code: string } }

// iframe → parent
{ type: "COMPILATION_ERROR", payload: { error: string, line?: number } }
{ type: "RUNTIME_ERROR", payload: { error: string, line?: number } }
{ type: "TEST_RESULTS", payload: { passed: number, failed: number, results: TestResult[] } }
{ type: "PREVIEW_READY" }
```

### Error States (Test Runner)
- **Compilation error** (red) — syntax error, line number shown
- **Runtime error** (red) — thrown during execution
- **Test failure** (red) — expected vs actual shown
- **All pass** (green) — success message

### Error States (Live Preview)
- **Compilation error** — error message overlaid on preview pane
- **Runtime error** — error overlay
- **Normal render** — component renders inside the iframe

## Progress Tracking

Stored in a single localStorage key `react-lab-progress` with a versioned schema:

```ts
{
  version: 1,
  problems: {
    "closures-basics": { status: "completed" | "attempted" | "started", attempts: 2, lastCode: "..." },
    "debounce": { status: "completed", attempts: 5, lastCode: "..." }
  }
}
```

On version mismatch, stale data is treated as absent.
