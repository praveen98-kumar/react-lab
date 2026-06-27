# PRD: react-lab — A Free React Learning Platform

## Problem Statement

New React learners lack a structured, hands-on environment where they can learn concepts through short lessons, immediately practice with coding exercises, and then test their problem-solving skills with standalone challenges — all without signing up for an account or paying for a subscription. Existing platforms either require authentication, charge for advanced features, or lack structural code validation (relying on brittle string matching instead of AST analysis).

## Solution

A free, no-authentication-required React learning platform styled like LeetCode. The app provides two tracks — **Lessons** (paired instructional content + exercises) and **Challenges** (standalone problem-solving tasks) — with a built-in code runner, live component preview, AST-based code validation, and localStorage-based progress tracking. The entire experience runs client-side with no backend.

## User Stories

1. As a learner, I want to browse a list of lessons and challenges on the home page, so that I can choose what to work on.
2. As a learner, I want to see lessons and challenges in separate labelled sections on the home page, so that I can easily distinguish between learning material and practice problems.
3. As a learner, I want lessons listed in a logical learning order, so that I can follow a structured path as a beginner.
4. As a learner, I want challenges tagged with difficulty levels (easy, medium, hard) and filterable by difficulty, so that I can pick problems suited to my skill level.
5. As a learner, I want to click any lesson or challenge card to open it in the playground, so that I can start working on it immediately.
6. As a learner, I want the playground to show the problem description in a readable panel, so that I understand what I need to do.
7. As a learner, I want a code editor based on CodeMirror 6 where I can write and edit my solution, so that I can implement the code.
8. As a learner, I want to toggle the code editor between normal mode and vim mode, so that I can use my preferred editing style.
9. As a learner, I want my in-progress code to be auto-saved to localStorage, so that I can refresh the page without losing my work.
10. As a learner, I want to see a live preview of my React component rendered in real time, so that I can see the visual output of my code.
11. As a learner, I want to run tests against my code and see detailed results (passed, failed, expected vs actual), so that I can verify my solution.
12. As a learner, I want compilation errors to be displayed with the error message and line number, so that I can debug syntax issues.
13. As a learner, I want runtime errors to be displayed with the error message and line number, so that I can debug execution failures.
14. As a learner, I want AST-based validation to check my code structure before tests run, so that I know if I am using the right constructs (e.g. "you must use `useState` here").
15. As a learner, I want to navigate between problems using a sidebar in the playground, so that I can switch problems without returning to the home page.
16. As a learner, I want my progress (completed/attempted/started status) to be persisted and visible on the home page and sidebar, so that I can track what I have done.
17. As a learner, I want the playground panels to be resizable with draggable dividers, so that I can customize my workspace layout.
18. As a learner, I want a top navigation bar in the playground with breadcrumbs and a home link, so that I always know where I am.
19. As a content creator, I want to define problems with markdown descriptions, so that I can write rich instructional content with code blocks and examples.
20. As a content creator, I want to specify AST validation rules for each problem using declarative matchers, so that I can enforce code structure requirements.
21. As a content creator, I want to write complex test cases as functions (not just JSON-based in/out pairs), so that I can verify rendered output, hook behavior, and React component structure.
22. As a content creator, I want to flag whether a problem has a live preview and/or test runner, so that I can create pure-logic exercises or rendering exercises as appropriate.
23. As a learner, I want to use the platform on tablets and smaller laptops with a responsive stacked layout, so that I can learn on different screen sizes.
24. As a platform operator, I want the app to block access on mobile phones (<768px), so that I can guarantee a minimum usable experience.
25. As a learner, I want AST validation results to show specific, human-readable messages, so that I understand exactly what structural change is required.
26. As a learner, I want to see both the sidebar and home page indicate my completion status per problem, so that I know what I have left to do.

## Implementation Decisions

### Content Pipeline
- Problems are authored as individual TypeScript files, one per problem, organized under `problems/lessons/` and `problems/challenges/{difficulty}/`.
- Problems are discovered at build time via Vite's `import.meta.glob`. No registry file is maintained — adding a file adds a problem.
- Each problem file exports a typed object conforming to a shared `Problem` schema.

### Problem Schema
Each problem defines:
- `slug`, `title`, `type` (`'exercise'` | `'challenge'`), `difficulty` (for challenges), `description` (markdown)
- `starterCode`, `solution`
- `hasPreview: boolean`, `hasTests: boolean`
- `astRules: AstRule[]` — declarative rule references
- `testCases: TestCase[]` — array of test functions
- `customValidator?: (ast: ASTNode) => RuleResult` — escape hatch

### Sandboxed Code Execution
- User code runs in an iframe with `sandbox="allow-scripts"` (no `allow-same-origin`, no `allow-popups`, no `allow-forms`).
- Two iframes: a hidden one for the test runner, a visible one for the live preview.
- Communication uses a typed `postMessage` protocol.
- The iframe includes `@babel/standalone` for JSX/TypeScript compilation before execution.

### AST Validation
- Validation runs before the test runner is invoked.
- A built-in library of ~15-20 AST matchers covers common patterns (hook usage, variable declarations, function forms, control flow, React patterns, imports).
- The parser is `@typescript-eslint/parser` or `acorn` + `acorn-jsx`.
- Matchers produce human-readable error messages with location information.

### Code Editor
- CodeMirror 6 with a vim-mode toggle (`@replit/codemirror-vim` or equivalent).
- The editor's content is synced to localStorage on every change for crash recovery.

### Progress Tracking
- Single localStorage key `react-lab-progress` with a versioned schema.
- Each problem tracks `status` (completed/attempted/started), `attempts` count, and `lastCode`.
- On version mismatch, stale data is treated as absent.

### Routing (TanStack Router)
- `/` — Home page (lesson sections + challenge sections)
- `/play/exercise/:slug` — Playground for a lesson exercise
- `/play/challenge/:slug` — Playground for a challenge

### Layout Components (shadcn/ui)
- `Card` — home page problem cards
- `Badge` — difficulty and topic tags
- `Sheet` — mobile sidebar drawer
- `ScrollArea` — sidebar, description panel
- `Resizable` — draggable pane dividers in the playground
- `Tabs` — within the test runner panel (test results / console)
- `Select` — difficulty filter on the home page
- `Separator` — layout dividers
- `Button` — run tests, navigation

### Responsive Strategy
- Desktop (>1024px): full sidebar + 2×2 grid layout.
- Tablet / small laptop (768–1024px): sidebar collapses to a Sheet drawer; 2×2 grid stacks vertically.
- Mobile (<768px): access blocked with a message asking the user to visit on a larger screen.

## Testing Decisions

### What makes a good test
- Tests should verify external behaviour, not implementation details.
- AST matcher tests should be pure — given a code string, expect pass/fail for each rule.
- Test runner tests should verify the full pipeline: compile → execute → report.
- A good test fails when the user-observable behaviour breaks, not when internal code is refactored.

### Testing seams (highest to lowest)

| Seam | What to test | Rationale |
|------|-------------|-----------|
| **AST matcher unit tests** | Each built-in rule against known-good and known-bad code snippets. | Pure functions, fast, exhaustive. No DOM needed. |
| **Progress hook unit tests** | `useProgress` — read/write/migrate to/from localStorage. | Pure data logic. Easy to mock localStorage. |
| **Iframe protocol integration tests** | `postMessage` send/receive between parent and a mock iframe harness. | Async boundary is the primary risk. |
| **Playground component tests** | Description panel renders markdown; CodeEditor mounts with starter code; TestRunner shows pass/fail/error states. | Render + interaction under one roof. Testing Library. |
| **Critical path E2E (1-2 tests)** | "Browse home → click lesson → see playground → edit code → run tests → see results." | Validates routing, state flow, and iframe communication end-to-end. Playwright. |

### Prior art
- No existing tests in the codebase — this is the initial test suite.
- Follow Testing Library patterns (render, screen, userEvent).
- AST matcher tests follow the same pattern: input code string → expected result.

## Out of Scope

- User authentication or user accounts of any kind.
- Server-side persistence or backend API.
- User-submitted or community-contributed problems (content is authored by the platform maintainer).
- Multiplayer, leaderboards, or competitive features.
- Mobile phone support (<768px).
- Deployment, hosting, or CI/CD configuration.
- Payment or subscription features.
- Dark mode / theme switching (beyond shadcn/ui defaults).
- Accessibility audit (basic ARIA labels expected, but no dedicated pass).

## Further Notes

- The platform is intentionally offline-compatible once loaded — no API calls are made at runtime.
- Content authors define problems in TypeScript, not JSON, because test cases and AST validators are functions.
- The two ADRs (`docs/adr/0001-iframe-sandboxing-for-code-execution.md` and `docs/adr/0002-ast-validation-over-string-matching.md`) contain the rationale for the two most significant architectural decisions.
