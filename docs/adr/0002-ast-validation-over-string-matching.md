# ADR-0002: AST Validation Over String Matching

## Status

Accepted

## Context

Exercises and Challenges need to verify that the user's submitted code uses specific constructs (e.g. "must use `useState`", "must not use `Array.prototype.sort`", "must use arrow functions"). The naive approach is string matching (regex or `.includes()`), but that is fragile:

- A comment like `// let's not use sort here` would match `not use sort` and incorrectly fail.
- Variable names like `myUseState` would match `useState` and incorrectly pass.
- Code structure violations (e.g. placing the required construct inside a dead code path) are invisible to string matching.

The alternative is to parse the user's code into an AST and walk the tree, which gives precise structural information: what constructs exist, where they appear, and whether they're actually reachable.

## Decision

Parse user-submitted code with a JavaScript AST parser (e.g. `@typescript-eslint/parser` or `acorn` + `acorn-jsx`) and validate it against declarative rules defined per Problem. Ship a built-in library of ~15-20 common matchers covering:

- Hook usage (`must-use-hook`, `must-not-use-hook`)
- Variable declarations (`must-use-const`, `must-not-use-var`)
- Function forms (`must-use-arrow-function`, `must-use-function-declaration`)
- Control flow (`must-use-for-loop`, `must-use-map`, `must-not-use-if`)
- React patterns (`must-use-memo`, `must-use-callback`, `must-not-use-useeffect`)
- Imports (`must-not-import`, `must-import-from`)

For edge cases, a `customValidator(ast: ASTNode): RuleResult` escape hatch accepts arbitrary visitor functions.

Validation runs **before** execution: if AST rules fail, the test runner is not invoked.

## Consequences

**Positive:**
- Accurate enforcement — no false positives from comments, variable names, or string literals.
- Structural awareness — can verify that a hook is called at the top level, not inside a condition.
- Consistent authoring experience — problem creators use a declarative rule API.
- Fail-fast — AST validation runs before the heavier iframe-based test execution.

**Negative:**
- Higher initial cost — need to build the AST matcher library and pick a parser.
- Bundle cost — the parser adds ~100KB gzipped. Can be lazy-loaded since it's only needed on the Playground page.
- Maintenance — new language features or lint rules may require adding matchers.
