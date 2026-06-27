# Issue 7: AST matcher library

## What to build

Build the library of built-in AST matchers that problem authors can reference by name. Each matcher is a function registered into the engine from Issue 6.

Ship at least these 10 matchers:

| Rule name | What it checks |
|-----------|---------------|
| `must-use-hook` | Code calls a React hook (useState, useEffect, etc.) at the top level |
| `must-not-use-hook` | Code does NOT call any React hook |
| `must-use-state` | Code calls `useState` at least once |
| `must-not-use-var` | No `var` declarations exist |
| `must-use-const` | All `let`/`const` declarations use `const` (warns on `let` if reassignment isn't detected) |
| `must-use-arrow-function` | All function definitions are arrow functions |
| `must-use-function-declaration` | At least one `function` declaration exists |
| `must-use-for-loop` | Code contains a `for` loop |
| `must-use-map` | Code calls `.map()` on an array |
| `must-not-import` | Code does NOT use `import` or `require` |

Each matcher:
- Returns `{ passed: true }` or `{ passed: false, message: string, line?: number }`
- Has its own unit test with known-good and known-bad input code
- Produces human-readable messages like `"Use const instead of let for 'count'"`

## Acceptance criteria

- [ ] All 10 matchers are implemented and registered
- [ ] Each matcher has unit tests (at least one pass case, one fail case)
- [ ] Matchers produce line-numbered error messages where applicable
- [ ] `must-use-hook` correctly identifies hooks inside a component function body
- [ ] `must-not-use-var` ignores `var` in comments or strings
- [ ] `must-use-arrow-function` doesn't fail on class methods or object method shorthands
- [ ] A problem file can reference these rules by name and validation works end-to-end
- [ ] Invalid rule name returns a clear "unknown rule" error

## Blocked by

- Issue 6 (AST parser + core engine)
